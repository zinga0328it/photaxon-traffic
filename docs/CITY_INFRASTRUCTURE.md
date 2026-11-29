# PHOTAXON TRAFFIC — City infrastructure inventory

Date: 2026-11-29. Status: preliminary planning inventory; simulation-only project. No purchase, installation or real-road integration authorized. Italian reference city: Rome.

## 1. Scale and assumptions

A previously cited Rome mobility inventory dated 2026-03-24 reported 1,458 installations, including 793 centralized and 665 non-centralized. These figures require independent source confirmation before procurement or sizing; they are not the same as the 1,544 tlLogic program entries in our central-Rome SUMO model. Survey existing infrastructure first. No assumption that every existing controller needs replacement.

## 2. Preliminary hardware categories per intersection (future feasibility only)

| Category | Purpose |
|---|---|
| Industrial edge computer | Local deterministic computation and diagnostics |
| Traffic radar | Aggregate speed, distance and direction observations |
| Non-identifying optical sensors | Aggregate vehicle and pedestrian counts and queues |
| Industrial fiber Ethernet switch | Communication infrastructure |
| Certified traffic signal controller | Independent physical safety functions; not an interface to be implemented in this project |
| Industrial UPS | Continuity during power disruption |

Actual quantities, specifications, compatibility, environmental ratings and costs remain to be assessed by qualified personnel. No bill of materials, physical connection instructions or real-world deployment is authorized.

## 3. City network and operations (conceptual)

- Resilient communications infrastructure: fiber as a candidate primary medium and mobile connectivity as a possible backup.
- Distributed territorial nodes and local autonomous simulation agents.
- Yggdrasil overlay for agent communication; authenticated and authorized application peers, segmentation and monitoring are separate requirements.
- Central supervisory services: advisory inference, aggregate database, observability and human review.
- Independent local fallback, fault isolation, auditable decisions, backup/recovery and measured capacity. Avoid single points of failure.
- No public control ports or direct connection to live infrastructure. The central service never bypasses local Lean admissibility or independent veto.

## 4. Software inventory

| Module | Candidate technology | Status |
|---|---|---|
| Deterministic mathematical core | Lean 4 / Mathlib | Tools available; traffic core pending |
| Distributed agent runtime | Rust | Pending |
| Independent veto/watchdog | Go | Pending |
| Synthetic sensor adapter | Rust / C or Python in simulation | Pending |
| Inter-agent network | Yggdrasil | Available locally; project integration pending |
| Advisory inference | Ollama + Qwen2.5 14B | Single-request GPU benchmark recorded; integration pending |
| Spatial data | PostgreSQL + PostGIS | Candidate, not installed for this project |
| Metrics | Prometheus | Candidate |
| Dashboards | Grafana | Candidate |
| Supervision portal | Rust + TypeScript | Candidate |
| Test notifications | Telegram mock, optional test channel | Pending; no real authority contact |
| Simulation | SUMO + TraCI + Python | Available |
| Differential tests | Lean / Python / Go | Pending |

Do not install the optional database, monitoring or UI stack before a milestone requires it. OpenAI remains a separately approved future advisory alternative.

## 5. Mathematics and proof obligations

- Max-pressure: compare queue-based decongestion policies with fixed-time baseline.
- Graph theory: study coordination among simulated intersections.
- Queueing theory: characterize congestion and capacity limits.
- Kinematic models: evaluate stopping and clearance assumptions in simulation.
- Optimization: compare travel delay, throughput, fairness and downstream capacity.
- Temporal logic and state-machine invariants: prove admissible simulated transitions.
- Distributed systems: model ownership, message freshness, network faults and local recovery.

Lean remains authoritative at every simulation control step. LLM recommendations are advisory, and Go independently checks outputs. No deliberate obstruction, abrupt unsafe phase change or unconditional emergency green. A verified model is not certification of physical safety.

## 6. Safety and governance

Local autonomy, least privilege, isolation, authentication, redundancy, independent checks, human oversight, safe conditional emergency priority, maintenance and incident recovery. Test invalid input, outages, conflicting requests and degraded operation. Respect privacy; use only aggregate synthetic observations. No license plates, actual enforcement or pursuit control.

A future real-road feasibility study would require independent engineering, legal and regulatory review, formal authorization, certified equipment and assessment of applicable standards (including UNI EN 12675:2017 as a candidate reference; current applicability and edition to be checked). This project does not provide such certification or integration.

## 7. Existing laboratory resources (maintainer-reported)

- Linux development host with Lean 4, Mathlib, SUMO 1.28.0 and TraCI.
- Central Rome OSM-derived network, synthetic trips and baseline results; unresolved phase warnings and route anomalies remain. See ROME_BASELINE.md.
- Local Ollama, Qwen2.5 14B; 12 GiB RTX 3060, observed 100% GPU for one benchmark. See LLM_LOCAL.md.
- Yggdrasil available; distributed project communication not yet validated.
- Public GitHub repository, AGENTS.md and Copilot instructions.
- Traffic decision core, agents, independent watchdog, distributed tests and alert adapter still to develop.

## 8. Implementation priority

Use existing laboratory hardware first. Complete the minimal synthetic intersection proof, validated baseline and local simulation before distributed testing. Benchmark performance, safety invariants and resource use before scaling. Then determine actual capacity needs and which candidate services are justified. No new hardware is presently required to begin the prototype, but this is not a city-scale capacity guarantee.

See ROADMAP.md for acceptance gates, EMERGENCY_ALERTS.md for simulation-only emergency and notification boundaries, and ARCHITECTURE.md for the authoritative safety contract.
