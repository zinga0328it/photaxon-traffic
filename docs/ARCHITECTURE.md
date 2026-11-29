# Architecture and safety contract

## Modular responsibilities

Sensors (synthetic SUMO observations) -> Rust agent -> deterministic Lean decision core -> independent Go veto -> constrained TraCI simulation adapter. Python manages experiments and metrics. Optional LLM supplies advisory suggestions only, never commands or authoritative state. Inter-agent messages travel over Yggdrasil in distributed experiments. Single-host development can use an explicitly labeled loopback test transport.

Each simulated intersection has one logical owner; no remote takeover unless exclusive authority is established. If ownership is uncertain, reject remote changes and retain the validated local fallback. Define message freshness, sequence, version and authentication; test loss, replay, delay, partitions and restart. No public control endpoints.

## Decision model

Modes: normal adaptive flow, speed-event evaluation, congestion recovery, degraded operation and emergency coordination. Synthetic speed events request evaluation of a coordinated slowdown zone; do not abruptly force red or yellow. Any candidate must preserve conflict-free movements, clearance, modeled braking constraints and pedestrian phases. No automatic punishment or identification of vehicles. Congestion recovery uses queue/downstream-capacity observations and bounded fairness; compare max-pressure and fixed-time reference policies. Do not claim universal traffic elimination.

Lean owns the admissibility predicate and executable choice among admissible actions. Define total behavior for invalid observations and timeouts. Model all transition constraints including yellow and clearance. Emergency events use the same admissibility checks, with priority only among admissible choices. Prevalidated fallback is local and independent of network/LLM. Explicitly model assumptions, sensor uncertainty and time discretization. Go independently checks outputs and can veto; Rust cannot bypass either gate. Preserve deterministic audit traces.

## Verification boundaries

Prove initial-state validity and invariant preservation for every modeled transition, including faults and emergency requests. Verify executable output against the formal model with differential tests and counterexamples. Validate simulator phase mappings independently; existing Rome network contains unsafe phase warnings and must not be assumed valid. No assertion of physical safety from simulation proofs.

## LLM decision pending

Compare no-LLM baseline, local inference and OpenAI API only after maintainer approval. Metrics: latency, cost, privacy, availability, useful advisory quality, reproducibility. Provider adapter is optional and disabled by default. No personal data, raw credentials or direct control capability. All suggestions untrusted and checked by Lean. No live infrastructure integration.
