# Architecture and safety contract

## Modular responsibilities

Sensors (synthetic SUMO observations) -> Rust agent -> deterministic Lean decision core -> independent Go veto -> constrained TraCI simulation adapter. Python manages experiments and metrics. Optional LLM supplies advisory suggestions only, never commands or authoritative state. Inter-agent messages travel over Yggdrasil in distributed experiments. Single-host development can use an explicitly labeled loopback test transport.

Each simulated intersection has one logical owner; no remote takeover unless exclusive authority is established. If ownership is uncertain, reject remote changes and retain the validated local fallback. Define message freshness, sequence, version and authentication; test loss, replay, delay, partitions and restart. No public control endpoints.

## Decision model

Modes: normal adaptive flow, speed-event evaluation, congestion recovery, degraded operation and emergency coordination. Synthetic speed events request evaluation of a coordinated slowdown zone; do not abruptly force red or yellow. Any candidate must preserve conflict-free movements, clearance, modeled braking constraints and pedestrian phases. No automatic punishment or identification of vehicles. Congestion recovery uses queue/downstream-capacity observations and bounded fairness; compare max-pressure and fixed-time reference policies. Do not claim universal traffic elimination.

Lean owns the admissibility predicate and executable choice among admissible actions. Define total behavior for invalid observations and timeouts. Model all transition constraints including yellow and clearance. Emergency events use the same admissibility checks, with priority only among admissible choices. Prevalidated fallback is local and independent of network/LLM. Explicitly model assumptions, sensor uncertainty and time discretization. Go independently checks outputs and can veto; Rust cannot bypass either gate. Preserve deterministic audit traces.

## Verification boundaries

Prove initial-state validity and invariant preservation for every modeled transition, including faults and emergency requests. Verify executable output against the formal model with differential tests and counterexamples. Validate simulator phase mappings independently; existing Rome network contains unsafe phase warnings and must not be assumed valid. No assertion of physical safety from simulation proofs.

## LLM provider decision (2026-11-29)

The maintainer selected local Ollama with `qwen2.5:14b` as the initial advisory provider. One shared inference service, outside the deterministic control path, serves agents asynchronously via an authenticated application interface over Yggdrasil for distributed experiments. Keep Ollama bound to loopback behind the service; never expose its raw endpoint publicly. OpenAI remains an optional, separately approved alternative; no automatic cloud fallback. The advisory module is disabled until its implementation and tests pass. Compare against no-LLM baseline; measure latency, resource use, availability, advisory usefulness and reproducibility. All suggestions are untrusted, bounded, validated and subject to Lean admissibility and independent Go veto before any simulated action. No direct control, credentials, personal data or live infrastructure integration. See [LLM_LOCAL.md](LLM_LOCAL.md).

## Continuous emergency coordination and notifications

Lean's deterministic executable control loop remains active during normal traffic, congestion and simulated emergencies. Rust agents exchange authenticated simulated priority requests over Yggdrasil; Go independently vetoes inadmissible changes. Qwen may analyze aggregate conditions, suggest safe priority objectives and draft notification text asynchronously, but cannot pilot phases or trigger a police intervention. A separate notification module handles synthetic suspected violations, with deduplication and review, initially via a mock Telegram adapter. See [EMERGENCY_ALERTS.md](EMERGENCY_ALERTS.md). No deliberate congestion or real pursuit control; emergency priority is conditional on safety and available capacity.

## Infrastructure planning

See [CITY_INFRASTRUCTURE.md](CITY_INFRASTRUCTURE.md) for the preliminary hardware, software, mathematical-model and operational inventory. The laboratory uses existing resources first; any city-scale physical infrastructure is a separate feasibility assessment, not a deployment plan or authorization.

## Mandatory network trust boundaries

See [NETWORK_ISOLATION.md](NETWORK_ISOLATION.md). Separate the deterministic control zone, private advisory zone, and external-data/update zone. No public application endpoints; no direct LLM Internet access. Authenticated application communication over Yggdrasil, explicit IPv4/IPv6 filtering, least privilege and local fallback remain mandatory. Treat external news and notifications as untrusted, never as authorization for traffic intervention. The lab does not implement intentional congestion or physical enforcement.

## Identity broker and smallest safe fault domain

A separate private broker manages node identity and authorization lifecycle over the private network. Endpoint private keys stay local; authenticated peers establish protected sessions using reviewed standard protocols. Lean and Go remain independent of broker availability during local operation. Prefer one simulated intersection as the fault-containment domain where its safety assumptions hold; do not assume that one signal can close a street. See KEY_BROKER.md.

## Interchangeable emergency communication gateway

Telegram is the selected first test transport for synthetic emergency-vehicle requests and notifications. The isolated gateway authenticates enrolled test operators, validates OTP and synthetic position data, and forwards only narrowly scoped simulation events through an authorized interface. Qwen may suggest travel objectives; Lean decides admissibility and Go may veto. No public access to either model or control service. SMS/GSM, radio and other transports are future candidates under the same contract. See EMERGENCY_COMMS.md.

## Finite action space — approved design

Qwen can select only a maintainer-approved advisory action from a closed, versioned catalog; deterministic validation and authorization precede dispatch. Lean remains the continuous authority over simulated transitions, independently checked by Go. An advisory action is never a signal command. No generated code, dynamic tools, arbitrary destinations or runtime modification of the catalog. See FINITE_ACTION_SPACE.md.
