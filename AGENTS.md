# Mandatory instructions for Copilot and contributors

Simulation-only research. Never implement or connect to real traffic infrastructure, enforcement, cameras or roadside actuators. Do not publish credentials, private host addresses or personal data.

## Authority and safety
Lean 4 is the authoritative decision model. All normal and emergency proposals must pass the same verified transition rules; no LLM, remote agent or watchdog can bypass them. Use a compiled deterministic Lean function at runtime, not repeated interactive theorem proving. The independent Go watchdog may veto, never grant an unverified transition. Rust owns the simulator adapter and rejects missing, stale, malformed or mismatched decisions. Prove properties of the model, then test correspondence to execution; do not call the whole system verified merely because Lean accepts a theorem.

Never skip minimum green, yellow, clearance or compatible movement constraints. Do not treat yellow as an unconditional emergency command. Speed events in simulation trigger evaluation, not punishment or abrupt red. Reject any proposal that violates modeled stopping/clearance constraints. Network failure must not require remote approval for local safe operation. Do not assume that all-red is universally safe: specify fallback and test it. No live deployment.

## Workflow
Read docs/ARCHITECTURE.md and docs/ROADMAP.md first. Start with a minimal local simulation and a Lean state machine. Work on small reviewable branches and PRs; no automatic merge or deployment. Keep interfaces versioned. Pin toolchains/dependencies and record commands and test outputs. No sorry, admit, sorryAx, or unreviewed custom axioms in accepted proofs. Report all assumptions and failed tests. Do not invent test results. Add negative and fault-injection tests. Do not modify baseline inputs silently.

LLM provider remains undecided; default off. Do not add provider credentials, paid API calls or downloads of large models without maintainer approval. Yggdrasil communication between distributed agents must use authenticated peers, authorization and replay protection; overlay encryption alone is insufficient. Local simulation adapters may use loopback only. Do not expose simulator control ports publicly.
