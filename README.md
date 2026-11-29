# PHOTAXON TRAFFIC

Research project for distributed, mathematically governed urban traffic simulation.

**Lean 4 commands; LLMs advise.** The project studies executable decision functions with formally verified properties, independent watchdogs and modular agents communicating over Yggdrasil.

## Scope

Simulation only, using Eclipse SUMO and TraCI. First scenario: central Rome, Italy, based on OpenStreetMap data. No interfaces to real traffic lights, roadside controllers or enforcement systems. No license plates or personal identifiers. No claim of certification or guaranteed congestion elimination.

## Architecture

- Lean 4: authoritative deterministic decision model and proof obligations.
- Rust: distributed agent runtime and constrained simulator adapter.
- Go: independently implemented watchdog.
- Python: SUMO scenario generation, sensor emulation, metrics and differential tests.
- Yggdrasil: inter-agent overlay; application authentication and authorization are separate requirements.
- LLM: optional diagnostic and advisory module. Ollama with Qwen2.5 14B is the selected initial local advisory provider; OpenAI remains an optional future alternative. Advisory integration is disabled until its milestone is implemented and tested.

## Start here

- [AGENTS.md](AGENTS.md): mandatory engineering rules.
- [Architecture](docs/ARCHITECTURE.md): system design and safety contract.
- [Roadmap](docs/ROADMAP.md): ordered implementation and acceptance gates.
- [Local LLM decision and benchmark](docs/LLM_LOCAL.md): provider contract and measured performance.
- [Emergency coordination and alerts](docs/EMERGENCY_ALERTS.md): simulated priority and Telegram test-notification contract.
- [City infrastructure inventory](docs/CITY_INFRASTRUCTURE.md): laboratory resources, software modules and preliminary city-scale requirements.
- [Network isolation and cyber resilience](docs/NETWORK_ISOLATION.md): mandatory trust boundaries and defensive tests.
- [Private identity broker](docs/KEY_BROKER.md): peer enrollment, key lifecycle and availability requirements.
- [Emergency communications](docs/EMERGENCY_COMMS.md): Telegram-first test transport, operator authentication and synthetic GPS.
- [Finite action space](docs/FINITE_ACTION_SPACE.md): mandatory closed advisory action catalog and validation contract.
- [Rome experiment](docs/ROME_BASELINE.md): reported reference run and known limitations.

## Status

Design phase. No controller implementation, formal traffic proof, distributed runtime or deployment has been validated yet. Do not use on public roads.

Map data © OpenStreetMap contributors (ODbL). Keep source attribution and data licensing separate from the software license. Software license to be confirmed by the maintainer.
