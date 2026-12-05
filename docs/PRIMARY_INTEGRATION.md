# Primary resident router integration

The primary runtime has two resident services with independent admission. This document defines the source-controlled catalog, output policy, queue behavior and deployment contract. Private runtime evidence and historical incident reports are retained separately from published source.

## Effective policy

| Property | Coding | Everyday |
|---|---|---|
| Display name | Daytime (160K) | Nighttime (128K) |
| Model | `qwen3.8-27b-q8_0` | `qwen3.8-27b-abliterated-q6_k` |
| Backend URL | `http://qwen38-daytime:8080` | `http://qwen38-nighttime:8080` |
| Stable service ID | `daytime` (also `local-active`, or omitted model) | `nighttime` |
| Working context | 163840 | 131072 |
| Active generations | 1 | 1 |
| Context admission reserve | 1024 tokens | 1024 tokens |
| Default output / policy maximum | Unrestricted / none | Unrestricted / none |
| Default thinking | Enabled, unlimited budget, template-default effort | Enabled, unlimited budget, template-default effort |
| Explicit efforts | off, default, low, medium, xhigh | off, default, low, medium, xhigh |
| Qualified capabilities | Text, reasoning, tools, images | Text, reasoning, tools, images |

Daytime 160K passed direct and routed 152,147-token retrieval, tool continuation, overflow rejection/recovery and MTP acceptance. Minimum free VRAM was 1188 MiB on the 3090 and 995 MiB on the 4080 SUPER, with no observed CUDA/allocation failure. On the same 133,902-token prompt, 144K versus 160K measured 1146.06 versus 1140.97 prompt tokens/s and 38.05 versus 38.03 generated tokens/s. This is one matched operational comparison, not a repeated benchmark or Harness compaction qualification. The owner explicitly replaced the former 1024 MiB Daytime reserve gate with measured performance and memory stability. Nighttime remains at its separately accepted 128K configuration.

The resident catalog contract accepts any per-request working context up to 1048576 tokens (`RESIDENT_CONTEXT_LIMIT` in `src/model-catalog.js`), with one or two backend slots. That ceiling is a coordinated two-repo number with AI Runtime's `ROUTER_CONTEXT_LIMIT`, and the two halves do not move independently: catalog validation is atomic per read, so a catalog wider than the ceiling the router is pinned to is a 503 `INVALID_MODEL_CATALOG` on every model route while `/health` stays green. The widening half of that hazard does not exist, which is why the release order is router image first and controller second. The native window of the Qwen3.8 models is 262,144; the Qwen4-35B-A3B pack is 1,048,576 with no rope scaling of its own. A publication above a model's trained window is a rope-scaled extension qualified by AI Runtime on the deployment host rather than by this router. `max_active_requests` is the slot count and the router's admission limit for that resident. Each slot has the full window, so `total_context_length` must equal `context_length` times the slots. AI Runtime publishes two only for an exclusive profile that runs two llama.cpp slots. The router does not qualify memory or throughput; AI Runtime owns each profile's launch context and marks unqualified experiments, such as a 256K Daytime profile, with deployment warnings. The table above describes the qualified 160K/128K pair. The former 256K/1 legacy capacity profile remains retired.

Container/DNS names use Daytime and Nighttime; Stable public service IDs `daytime` and `nighttime` resolve through the catalog; canonical API IDs and `local-active` remain compatible. See [Harness compatibility](HARNESS_PORTAL_COMPATIBILITY.md) for alias discovery and consumer validation.

Every effort has null output default and maximum. No request inherits the former 1024/4096/8192/32768 allowances or the former 2048 thinking budget. Boolean `true` selects template-default effort; boolean `false` disables thinking. Compatibility aliases are intentional: `none` → off, `minimal` → low, `high`/`max` → xhigh. Named enabled efforts keep unrestricted thinking unless a caller explicitly sets a thinking budget.

An omitted output allowance is represented internally by null. Public OpenAI interfaces accept positive explicit allowances, never the backend's negative sentinel. Native `options.num_predict: -1` explicitly selects unrestricted behavior. The pinned llama.cpp transport sends `n_predict: -1` and omits `max_tokens` for ordinary requests. A deliberate positive allowance is preserved exactly, including values above historical thresholds, subject to actual context admission. Explicit reasoning effort, thinking off/on and budget controls take precedence over catalog defaults.

The pinned engine resolves request `-1` through the server launch default. Both running backends and the original-Q6 fallback therefore use `--n-predict -1 --reasoning-budget -1 --reasoning-effort default`. The publisher inspects actual Docker argv and stamps a per-container attestation. A missing or capped attestation fails closed. `/props` is supplemental: the pinned build reported request defaults of `-1` even under the formerly capped launch.

## Context, storage and lifetime

Preflight calls the selected embedded chat template and tokenizer with history, tools and reasoning controls. Images additionally pay for projector overhead: llama.cpp counts it with a zero-generation prefill, Strata adds a measured per-image allowance because that engine ignores zero-generation requests. Finite requests require **formatted input + explicit output + 1024 ≤ context** and receive accurate overflow arithmetic without clipping. Unrestricted requests require space for input, the safety reserve and at least one generation token; available context is not sent as a reply quota.

Catalog requests and every received backend event are written to private `DATA_DIR/generations/<UUID>.jsonl` files and synchronized before delivery. This archive retains full original roles, history, reasoning, images, tools, output, transitions and terminal state independently of metadata logging and volatile model caches. Files use mode 0600 in a 0700 directory. Authenticated administrators can retrieve an archive through `/admin/api/generation-record?id=<UUID>` while it is retained. Closed archives expire after seven days or earlier when their total size exceeds 1 GiB, oldest first; both limits are configurable in [Persistence](CONFIGURATION.md#persistence). Active journals are protected and require additional disk space. Cleanup runs at startup, after closure and every five minutes; failures are reported through admin status and retried. Journal write failures end the response honestly and stop upstream work. Already committed output remains recoverable within the retention policy. A record without a terminal entry after a process crash is interrupted, never evidence of completion, and becomes eligible for normal retention cleanup after restart.

When an unrestricted conversation exceeds working context, the router retains original system/developer instructions and the latest user task, and fits a quoted excerpt of prior work using the real tokenizer. When generation reaches context, it continues from a fitted tail. The answer includes a visible transition notice; the complete original remains archived subject to retention. This is lossy working-context recovery, not infinite lossless context. Tool-history shortening is refused when it cannot be done safely; DSH manages its durable tool history. Repeated/no-progress recovery, an unfit current task, partial structured output, malformed tool JSON, and reasoning without a visible answer end as incomplete/error with retained output.

Generation has no total-duration timer. A 10-second connection timeout and a default 120-second inactivity watchdog detect failures; actual slot prefill/decode progress and received bytes reset inactivity. Downstream backpressure is not treated as upstream inactivity. Caller cancellation remains immediate. `OLLAMA_UPSTREAM_TIMEOUT_MS=30000` bounds metadata/control operations only. Natural stop, explicit allowance exhaustion, context recovery, missing terminal events, stall and cancellation have distinct terminal states.

## Endpoint behavior

| Endpoint | Primary behavior |
|---|---|
| `/v1/models`, `/api/tags` | Canonical models and all declared aliases, with target-equivalent context/capabilities/health and unrestricted metadata. An alias row is titled with the alias, not the model's title, unless the catalog states one in `alias_display_names` |
| `/api/ps`, admin model lists | Canonical residents only, with each resident's slot count |
| `/v1/router/capabilities`, `/v1/router/events` | Deployment-wide document and push stream: residents, live backend facts, configuration, offline services, admission and load; see [capabilities](CAPABILITIES.md) |
| `/api/show` | Canonical or stable service lookup with the resolved target’s capabilities and context |
| `/v1/chat/completions` | SSE by default; JSON for `stream:false`; preserves finish reasons |
| `/v1/responses`, `/responses` | JSON by default, SSE for `stream:true`; incomplete/error status preserved |
| `/api/chat` | NDJSON by default; JSON for `stream:false`; preserves `done_reason` |
| `/api/generate` | Supported text completion with explicit thinking off; enabled reasoning remains unsupported on this route |
| Embeddings / model management | Unavailable for these profiles |

Unknown models return 404; `daytime`, `local-active` and an omitted model select Daytime; `nighttime` selects Nighttime. While an exclusive configuration runs, the runtime publishes Nighttime under `offline_services` and its IDs return 503 `SERVICE_OFFLINE`. Responses remains stateless: send full history; `previous_response_id` and `store:true` are rejected. Generation archives do not implement Responses ID chaining. Native generation's reasoning limitation is explicit; normal chat clients use `/api/chat`.

Sampling controls on every route (Ollama `options.seed`, `options.stop`, `options.top_k` and similar, or their top-level equivalents) are validated and forwarded to llama.cpp, or rejected with HTTP 400. They are never silently dropped. The mapping, precedence and history fields are in [llama.cpp sampling controls](API.md#llamacpp-sampling-controls).

A busy service queues generation requests in arrival order by resolved backend URL. Aliases and all API routes share that queue; Daytime and Nighttime have independent queues and retain one active generation each. Disconnecting removes queued work. Drain rejects new requests with 503 and lets accepted active and queued requests finish. Runtime state exposes `queued_count`, `queued_by_model`, `queued_by_endpoint`, and `queue_policy: fifo-per-backend`. An unavailable selected service cannot fall through to coding. Both services accept tools and images according to their qualified catalog profiles. Partial tool arguments are retained but cannot execute as a completed call.

Queued streaming requests receive immediate SSE comments or empty, nonterminal Ollama JSON frames, repeated every 15 seconds until admission. These carry no generated content. Native heartbeats are valid JSON because Open WebUI parses every NDJSON line. Validation failures after streaming headers have opened are terminal protocol errors with `x_router.status: incomplete`, not completed replies. JSON requests keep headers pending so final HTTP error codes remain accurate; clients must allow their read/header deadline to cover queue wait plus generation. There is no router queue-wait deadline. Accepted queues are in memory and are not replayed after a crash; routine publication drains them before restart.

## Durable sources and deployment

The catalog's `display_name` supplies the shared human-facing labels. Discovery exposes it as `x_ollama_router.display_name`; the router dashboard and DSH discovery use it directly. Open WebUI's explicitly invoked `align-primary.py` copies labels into canonical/service presentation records and migrates preset base IDs toward `daytime` or `nighttime` using discovery metadata. It preserves preset IDs, names, access grants, prompts and saved parameters, including deliberate finite limits. Router deployment does not run this helper or modify Open WebUI. New presets should store stable service IDs on the existing native Ollama connection `http://ai-router:11434`; see [stable services](STABLE_SERVICES.md).

After an approved Nighttime capacity change, run `align-nighttime-tools.py labels`
inside Open WebUI from a published release. This reads the live context, updates
the canonical/service names and both Nighttime workflow names, and replaces stale
context descriptions. It preserves preset IDs, prompts, parameters, tools and
access grants, verifies Daytime presets remain unchanged, and refreshes the model
listing without restarting Open WebUI.

API `http://192.168.1.4:11434`; admin `http://192.168.1.4:11435`; container API `http://ai-router:11434`.

- Router source: a clean checkout of a published Git revision. The image carries that exact revision in its OCI label; see [release workflow](RELEASE.md). Preserve the previous production checkout and images for recovery.
- Source policy: repository `runtime/primary-model-catalog.json` → `/home/astigmatism/apps/local-ai-primary/model-catalog.json` → publisher → `/home/astigmatism/apps/local-ai-ollama-stack/runtime/router/active-model.json`. The root coding projection and both entries are validated together.
- Publisher: repository `scripts/primary/primary.py` → `/home/astigmatism/apps/local-ai-primary/primary.py`. Server-owned manifests, Compose variants and qualification receipts are preserved.
- Router-only deployment: build the committed source image, then run `scripts/primary/deploy-router-only.py` from that clean checkout. It verifies source/image revision equality, runs the image test suite, backs up privately, drains, waits, replaces only `ai-router` with `--no-deps`, publishes/reloads and checks that both backend container IDs are unchanged. Publication names the container `llm-router` and preserves controller DNS aliases through a persistent Compose override; see [rename and migration notes](RENAMING.md).
- DSH: consumer source, medium client defaults, SDK behavior and update acceptance belong to the Harness repository. Its release must use truthful catalog capabilities and null unrestricted maxima; see [consumer companion requirements](HARNESS_PORTAL_COMPATIBILITY.md). Production Harness updates must use its normal published-source updater; do not patch its production code or writable settings as a shortcut.
- Open WebUI: `/home/astigmatism/apps/open-webui/router-policy-image`, image `local/open-webui:0.11.3-router-unrestricted-v1`, extending the installed folder-scoped knowledge image. `integrations/open-webui` contains reproducible patches, deployment and acceptance scripts. Ollama conversion, persistence and completion events retain incomplete states; partial tools cannot execute. Automatic title/compaction/emoji quotas and the inherited 256 tool-iteration ceiling are removed. Deliberate saved preset limits remain, including the deep-thinking preset's 16384/max choice.

The server owner separately qualified 8192 MiB host prompt cache per service, removed slot-save paths, and selected info logging. These were not causes of the incident. Catalog cache descriptions reflect the corrected server; volatile prompt caches remain separate from durable conversation archives.

## Recovery and historical evidence

`~/primary status` and `~/primary active-check` inspect the pair. The primary boot service and legacy-deploy guard remain enabled. No historical full-server deployment is used to publish router edits. Backend startup failure remains drained for supervised retry.

The original `/home/astigmatism/apps/local-ai-primary/rollback` snapshot is immutable historical evidence. Historical `primary deploy`, programmatic `apply(deploy=True)` and `primary rollback` are retired and reject before any side effect; they cannot overwrite the corrected integration. Ordinary qualified startup remains supported and fails drained. The controller installer enforces executable mode 0755 for wrapper and boot execution. The original-Q6 fallback in the corrected server manifest is separately uncapped and qualified. Never copy historical benchmark argv into production or describe historical capped throughput as unrestricted performance. Private backups may contain secrets and must remain on the server.

## Containerized runtime ownership

After the `local-ai-runtime` migration, `/home/astigmatism/apps/local-ai-primary/runtime-owner.json` marks the ownership boundary. Runtime launch definitions, profile selection, generated manifests, and catalog publication belong to [local-ai-runtime](https://github.com/astigmatism/local-ai-runtime). This supersedes the host-copy deployment instructions above for migrated machines.

The router-only publisher detects the marker, reserves runtime configuration through the controller, drains accepted and direct work, replaces only the router, and asks the controller to republish its current catalog. It never copies the router repository's legacy publisher or catalog over runtime-owned configuration. Context and vision migration helpers refuse to run on a migrated host.

An interrupted router release retains its reservation and drain. Restore or complete the router release, then run `docker exec local-ai-runtime python3 -m runtime router-maintenance-end`. This command verifies the backends and republishes the catalog before reopening admission.

### Publishing to a router on another machine

The general contract for that case — the definition a machine holds, when it publishes, what each answer means — is [runtime integration](RUNTIME_INTEGRATION.md). What follows is how this runtime's publisher applies it.

When the controller and the router are not on the same host, the shared-directory handoff is replaced by an HTTP one, and the release sequence changes only in how it says "here is my catalog" and "hold traffic for my machines":

- Publication: `PUT /admin/api/hosts/<host>/catalog` with `Authorization: Bearer <CATALOG_PUSH_TOKEN>` and the same schema-version-3 catalog the controller writes today, root projection included. The response repeats the accepted revision and models, so the controller confirms the copy being served is the copy it sent; a refusal is the same validation the controller would hit at request time, reported while it still holds the payload.
- Drain: `POST /admin/api/runtime-drain` with `{"enabled": true, "host": "<host>"}` admits no new work whose model runs on that machine, leaves traffic to other machines flowing, and `GET /admin/api/runtime-state` reports when that machine's accepted work has finished. Omit `host` for a router release of the router itself.
- Backend URLs must be reachable from the router, so the launch definition publishes its llama.cpp port on the LAN and the catalog names that address; `ROUTER_EXPECT_ROUTABLE_BACKEND_URLS` reports a loopback claim as `BACKEND_URL_NOT_ROUTABLE`.

The publisher takes three settings in the stack environment and needs no code change: `ROUTER_PUSH_URL` (the router's base, e.g. `http://192.168.1.23:11435`), `CATALOG_PUSH_TOKEN`, and `ROUTER_HOST_ID` (this machine's ID in the router's `ROUTER_HOSTS`). With them set, `primary.py` sends every admin call — drain, idle wait, catalog, verification — to that router with the publisher token, drains only this machine, reads back the revision it published, and verifies only the models it is responsible for. Without them the release is the historical local handoff on this machine's admin port.

Everything else about a release — reservation, verification, republish, reopening admission — is the sequence above. See [multi-host deployments](MULTI_HOST.md).

### Strata trial integration

Strata shares OpenAI generation, `/health`, `/slots`, and `/props`, but does not
provide llama.cpp's `/apply-template` or `/tokenize`. Its adapter counts the actual
formatted prompt through `/v1/messages/count_tokens`, translating text, tool history,
and reasoning controls to the engine's Anthropic frontend. The same context reserve
and output-space checks still apply. Missing or invalid counts fail closed.

Images are counted, not counted out. The count route accepts image blocks but answers
a placeholder for them: a 1400x900 image costs 1037 prompt tokens at the backend and
63 there. The adapter therefore drops image parts from the counted text — the count
request never carries megabytes of base64 — and adds a measured per-image allowance
of **1050 tokens** to the text count. That ceiling covers the largest cost measured
on the resident vision model (+1026 at 1024x1024, +977 at 1400x900, +986 at
2048x1200; the encoder caps the patch grid, so image cost saturates near 1030 total
tokens). Every image in the prompt is allowed for, including images in earlier
turns, so a text-only follow-up in a vision conversation is admitted against the
history it actually sends. A zero-generation prefill cannot replace the allowance:
Strata ignores `n_predict: 0` and `max_tokens: 0` and would generate a full answer
under the single-request lease. A model that publishes `vision_token_allowance` in
its active-model marker overrides the default; publishing `0` removes the allowance
once the engine counts patch tokens in its own token count.

Content with no count representation at all — a part that is neither text nor an
image — is a capability mismatch and returns `400 UNSUPPORTED_PROFILE_CAPABILITY`,
not `503 TOKENIZER_UNAVAILABLE`, which reads as a transient backend outage and
invites client retries. A count request that fails or returns no usable count still
fails closed as `503`.

The runtime's `docker-inspect-env` receipt attests that the engine sets no output
ceiling; the router also checks the live `/props` default. `loaded: false` is not
ready even when the health endpoint answers `status: ok`. llama.cpp retains its
argument-vector verification. An explicitly alias-free trial catalog is valid:
the default must still match its root projection, and any declared compatibility
alias must belong to that default. No alias is added implicitly.
