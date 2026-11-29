# Copilot instructions

Follow [AGENTS.md](../AGENTS.md), [architecture](../docs/ARCHITECTURE.md) and [roadmap](../docs/ROADMAP.md). Implement only the current approved milestone. Lean is the decision authority, LLM advisory only. Simulation only. Do not bypass proofs or the independent safety gate, including during emergencies. Preserve existing datasets and baseline results. Write tests and document limitations; do not claim tests were run unless they were. Use local Ollama with `qwen2.5:14b` for the approved future advisory milestone; follow [local LLM contract](../docs/LLM_LOCAL.md). Keep integration disabled until tested. OpenAI is a future opt-in alternative, never a silent fallback. Do not implement LLM integration ahead of the core safety milestones.

Read [emergency and alert requirements](../docs/EMERGENCY_ALERTS.md). Keep emergency priority under Lean at every control step. Implement only in the simulator, after core safety milestones; Telegram mock first, no live police integration or intentional obstruction.

Consult [city infrastructure inventory](../docs/CITY_INFRASTRUCTURE.md) for resource planning and module boundaries. No procurement or physical deployment; the current deliverables remain simulation-only.

Read [network isolation requirements](../docs/NETWORK_ISOLATION.md) before designing any module interface. Deny direct public access and LLM Internet access; segregate external ingestion and updates. No external news or message may authorize a simulated traffic action. Add defensive isolation tests to each relevant milestone.

Read [private identity broker requirements](../docs/KEY_BROKER.md). Design peer identity and key lifecycle separately from decision authority. Keep endpoint private keys local, no public broker endpoint, and no new mandatory online dependency for Lean. Test local fault containment in SUMO only.

Follow [emergency communications](../docs/EMERGENCY_COMMS.md): Telegram-first, mock-first, synthetic GPS, test-only OTP and authorization, interchangeable transport. Do not enable real recipients or live location collection. No transport may command signal phases or block local control.

MANDATORY: read [finite action space](../docs/FINITE_ACTION_SPACE.md). Implement a closed, versioned advisory enum, strict validation and explicit dispatch; never dynamic execution or a general-purpose agent tool interface. No new action types or privilege escalation without maintainer approval. Build Lean and its safety proofs first; use deterministic mocks before connecting Qwen.
