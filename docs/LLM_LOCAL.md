# Local LLM — approved provider decision

Date: 2026-11-29. Status: provider selected; integration not yet implemented.

## Measured benchmark (maintainer terminal output)

Hardware: NVIDIA GeForce RTX 3060, 12 GiB VRAM. Ollama model: qwen2.5:14b, ID 7cdf5a0187d5, listed model size 9.0 GB. Runtime reported 11 GB and 100% GPU via ollama ps. Single request, no concurrent load test.

| Metric | Observed |
|---|---:|
| Total duration | 15.316 s |
| Load duration | 9.375 s |
| Prompt tokens | 91 |
| Prompt evaluation | 296.42 tokens/s |
| Generated tokens | 177 |
| Generation duration | 5.632 s |
| Generation rate | 31.43 tokens/s |

Prompt asked for a concise JSON strategy for a simulated network with 150 vehicles queued at entry and 90 at exit, without directly modifying traffic lights. Response was structured JSON but recommendations were generic; no benefit or safety demonstrated. GPU headroom is limited; benchmark is not a real-time guarantee. Local inference avoids per-request cloud API fees, not electricity or hardware costs.

## Advisory service contract

- One shared Ollama model instance; no model per junction. Start with one in-flight request and a bounded queue; benchmark before changing limits. Use short context and output bounds. Batch or coalesce aggregate simulation telemetry rather than requesting advice at each simulation tick.
- Initial provider: local Ollama. Keep the raw service on loopback; distributed agents use a separate authenticated, authorized, rate-limited advisory interface over Yggdrasil. No public inference or simulator endpoint.
- The service receives only synthetic aggregate observations and returns typed advisory data; no tools, shell execution, actuator access or credentials. Treat JSON as untrusted: strict schema, bounded numbers, timestamp, request/scenario correlation and rejection of unknown fields. Never interpret model prose as commands.
- Control timing is independent of inference. On timeout, queue saturation, malformed response, stale response, model outage or network partition, discard advice and continue the deterministic local control/fallback. No cloud fallback. Emergency requests never depend on the model.
- Lean's compiled deterministic decision core remains authoritative; the independent Go watchdog may veto; Rust applies only admissible simulator transitions. No LLM access to TraCI. Simulation only.
- Provider abstraction permits a future OpenAI adapter after explicit approval, with cost and data-handling review. No API key or paid calls by default. No additional model downloads without approval.

## Acceptance gates

After core safety milestones: compare fixed-time and mathematical adaptive baselines with/without advisory mode using identical scenarios and seeds. Record warm/cold p50/p95 latency, throughput, queue drops, GPU/RAM use, valid advisory fraction, advisory usefulness, simulation metrics and repeatability. Inject outage, slow response, malformed JSON and stale requests; verify control path does not wait for inference and no unvalidated command reaches the simulator. Test only synthetic scenarios. Record actual commands/results; no claim of successful integration until tested.

Implementation choices (initial concurrency one, bounded queue, exact timeout and schema to be specified and tested) are design proposals, not measured guarantees.

## Emergency advisory and notification extension

Qwen may draft clearly labeled synthetic incident reports and propose aggregate emergency priority objectives. No authority to alter phases, approve accusations or select real recipients. The independent notification adapter validates and deduplicates events and uses a mock transport by default. Telegram delivery to an approved test channel is a separate optional step. See [EMERGENCY_ALERTS.md](EMERGENCY_ALERTS.md). Inference and notification failures must never delay the Lean control loop.

## Isolation requirement

The inference process has no direct Internet egress, public listener, tool access, or control credentials. Only a constrained authenticated internal advisory interface is allowed. A separate restricted external-data collector may fetch permitted public sources; only validated, minimized data crosses the trust boundary. External text may contain prompt injection and cannot authorize control actions. Software and model updates are a separate reviewed maintenance process. See NETWORK_ISOLATION.md. No cloud fallback.

## Closed advisory action catalog

The model returns a selection from a finite, maintainer-approved advisory action catalog, not arbitrary executable instructions. Implement the contract in FINITE_ACTION_SPACE.md. Strictly validate the output independently of model-side formatting constraints. No shell, tools, signal settings, credentials, external destinations or privilege changes. Discard any invalid or stale output without blocking local control. Use deterministic mocks first.
