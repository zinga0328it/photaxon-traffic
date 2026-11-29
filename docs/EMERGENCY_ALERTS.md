# Emergency coordination and notification module

2026-11-29 — design requirements for simulation research only. Implementation and proof status: pending.

## Authority and continuous control

Lean is the authoritative deterministic decision function at every simulation control step. It balances ordinary traffic, congestion recovery and eligible emergency priority subject to invariants. An asynchronous LLM may propose priority objectives from aggregate synthetic observations and draft messages, but cannot command phases, dispatch emergency services or bypass the independent Go veto. Rust owns the constrained simulator adapter. Distributed agent coordination uses authenticated, authorized messages over Yggdrasil. Loss of LLM, Telegram or overlay connectivity must not stop validated local operation.

## Emergency priority

Study simulated police, ambulance and fire-service priority, including concurrent emergency requests and synthetic pursuit-related incident scenarios, without implementing interception or vehicle trapping. Prefer safe passage for emergency vehicles where compatible with other movements and downstream capacity. Green is a conditional objective, never an unconditional guarantee. Maintain yellow, clearance, pedestrian protection and minimum timing requirements. No abrupt red/yellow changes, intentional congestion, roadblocks or targeted obstruction. Reject stale or conflicting requests, maintain exclusive controller ownership and recover ordinary traffic flow after expiry. Do not infer emergency authorization from an LLM or speed measurement.

## Alerts and Telegram

A separate notification module handles synthetic suspected violations and anomalies (e.g., modeled speeding, unsafe crossing, simulator faults). Deterministic event classification and validation precede optional LLM summarization. Clearly mark every message as SIMULATION / TEST; distinguish observations from suspected violations; do not infer guilt. Include only synthetic event ID, simulation time, simulated zone, event category, confidence/uncertainty and status. No plates, identities, personal information or real-time tracking of actual vehicles.

Use mock transport and local audit records by default. Telegram is the selected first external test transport, restricted to an explicitly approved test channel with credentials stored outside Git. No automated messages to real police or emergency services; no actual enforcement integrations. Review, deduplication, throttling and retry limits belong to the notification module. Delivery failure is isolated from traffic control. No token or recipient identifiers in public commits.

## Acceptance gates

- Model and prove preservation of safety invariants for all allowed normal and emergency transitions; no proof holes. Test executable/model correspondence and independent veto.
- Evaluate synthetic emergency travel delay, ordinary traffic delay, queues, throughput, conflicting requests, fairness, safe recovery and missed deadlines; compare against identical no-LLM scenarios.
- Inject invalid, duplicate, expired and conflicting requests, network loss, LLM timeout, and notification failures. Verify that the deterministic controller continues within measured timing budgets and no invalid action reaches SUMO.
- Validate notification labels, schema, deduplication, false positives and absence of personal data with mock delivery. Human review before any Telegram test-channel activation.

No real-world deployment or claim of physical safety. Any future public-road project would require a separate professional safety, legal and authorization process.

## Local fault containment

For simulated controller or communication faults, limit isolation to the smallest independently safe controller domain, preferably one intersection if modeled conditions permit. Keep neighboring intersections operating under validated local policies; assess pedestrian safety, clearance and downstream effects. A single signal is not a guaranteed means of isolating a street. This is fault containment, not deliberate street closure, pursuit interception or vehicle trapping. Escalate to simulated human review if safe local operation cannot be established.

## Simulated operator requests

The communication gateway may receive synthetic position and priority requests from enrolled test operators. It cannot relay arbitrary messages or commands to internal services. Independent authorization, freshness and position validation are required; OTP is not proof of vehicle identity or location accuracy. Refer to EMERGENCY_COMMS.md. No unconditional green, physical tracking, pursuit control or deliberate obstruction.
