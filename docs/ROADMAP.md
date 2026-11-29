# Roadmap

0. Preserve Rome baseline and validate network warnings; inventory unique controllers and programs separately. Use a small synthetic intersection with known conflict matrix first.
1. Lean: model states, timing, admissibility and total decision function; prove invariant preservation and rejection of invalid transitions. Add explicit counterexamples. Pin Lean version, run compiler and inspect axioms. Acceptance: no proof holes.
2. Python/SUMO: build reproducible simulation-only adapter and fixed-time reference; compare same seeds, demand, horizon and termination policies. Validate phase mapping and exclude unresolved unsafe plans.
3. Rust: local agent runtime with constrained decision interface; Go independent veto; differential testing against Lean. Test malformed inputs and failures. No real actuator drivers.
4. Distributed simulation over Yggdrasil: authenticated peers, exclusive ownership, stale/replayed messages, partition/recovery tests. No remote takeover when ownership is uncertain. Test local fallback.
5. Evaluate synthetic speeding and congestion scenarios, emergency coordination, fairness and downstream spillback. Compare delay, throughput, queue lengths, completed trips, teleports, collisions, unsafe transitions and computation cost. Report failures, not only averages.
6. Optional LLM provider experiment after user decision: local versus OpenAI versus disabled. No LLM authority; no credentials in repository.

Each milestone requires reproducible evidence and human review before progression. First Copilot task: milestone 1 on a minimal synthetic model, not citywide control. No automatic deployment.
