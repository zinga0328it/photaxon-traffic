# Roadmap

0. Preserve Rome baseline and validate network warnings; inventory unique controllers and programs separately. Use a small synthetic intersection with known conflict matrix first.
1. Lean: model states, timing, admissibility and total decision function; prove invariant preservation and rejection of invalid transitions. Add explicit counterexamples. Pin Lean version, run compiler and inspect axioms. Acceptance: no proof holes.
2. Python/SUMO: build reproducible simulation-only adapter and fixed-time reference; compare same seeds, demand, horizon and termination policies. Validate phase mapping and exclude unresolved unsafe plans.
3. Rust: local agent runtime with constrained decision interface; Go independent veto; differential testing against Lean. Test malformed inputs and failures. No real actuator drivers.
4. Distributed simulation over Yggdrasil: authenticated peers, exclusive ownership, stale/replayed messages, partition/recovery tests. No remote takeover when ownership is uncertain. Test local fallback.
5. Evaluate synthetic speeding and congestion scenarios, emergency coordination, fairness and downstream spillback. Compare delay, throughput, queue lengths, completed trips, teleports, collisions, unsafe transitions and computation cost. Report failures, not only averages.
6. Optional advisory experiment: local Ollama `qwen2.5:14b` (selected), versus disabled baseline. Implement the bounded asynchronous adapter and validate schema, timeouts, stale responses, overload and failure isolation; see [LLM_LOCAL.md](LLM_LOCAL.md). OpenAI comparison only with separate approval. No LLM authority; no credentials in repository. Do not proceed before milestones 0–5 pass review.

Each milestone requires reproducible evidence and human review before progression. First Copilot task: milestone 1 on a minimal synthetic model, not citywide control. No automatic deployment.

7. Emergency coordination and notifications: following review of the core safety milestones, implement simulated emergency-vehicle priority and mock alert delivery, then evaluate the selected Telegram test-channel transport with maintainer approval, using mock OTP and synthetic GPS first (see EMERGENCY_COMMS.md). See [EMERGENCY_ALERTS.md](EMERGENCY_ALERTS.md). Test simultaneous conflicting requests, loss of communication, false positives, clearance, downstream congestion, expiry, recovery and notification failures. No real-world police messaging or infrastructure integration.

## Cross-cutting cyber-resilience gate

Apply NETWORK_ISOLATION.md from milestone 1 onward. Before enabling distributed or advisory interfaces, verify default-deny ingress/egress, IPv4/IPv6 and overlay authorization, local-only inference, separation of external data and updates, message validation, and recovery from compromised or unavailable modules. Record reproducible defensive tests; do not enable live infrastructure connectivity.

## Identity broker gate

Before distributed experiments, implement and test the private broker contract in KEY_BROKER.md: authenticated enrollment, rotation, revocation, expiry, broker unavailability, internal overload and isolation of an affected simulated controller. Prove and test that broker loss cannot bypass safety gates or interrupt validated local control. No real-road integration.

## Finite action space gate

At milestone 1, specify and review the model-side admissibility boundary and proofs for allowed simulated transitions; at milestone 6, implement the closed advisory catalog in FINITE_ACTION_SPACE.md with deterministic mocks first. Validate every catalog entry, invalid selections, unauthorized context, concurrent proposals, stale responses and outage behavior before connecting Qwen. No catalog expansion without maintainer approval. Keep milestones small; no unrelated features or services.
