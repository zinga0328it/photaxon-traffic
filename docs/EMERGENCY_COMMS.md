# Emergency communications — Telegram-first prototype

2026-11-29. Design decision: Telegram is the initial external communication transport for the simulation prototype. No live bot or operational emergency connection is authorized or implemented.

## Module boundary

An isolated Rust gateway exposes a transport-independent test-event contract. Telegram is the initial candidate adapter; mock transport is the default and must work offline. Future adapters may include SMS/GSM, radio or a separately reviewed Photaxon protocol. All adapters have the same authorization, validation and failure-isolation obligations. No public application listener or direct routing to Ollama, Lean, Go, TraCI or the private broker. Internet-facing connectivity, if separately approved for a test channel, stays in the gateway. Internal agent communication uses authenticated Yggdrasil interfaces.

## Simulated emergency workflow

An enrolled test operator uses mock OTP authentication and shares a synthetic location for a simulated ambulance or other emergency vehicle. The gateway validates the test identity, independent role authorization, scenario membership, message freshness and synthetic location quality. OTP alone is not proof of vehicle identity, emergency status or GPS authenticity. Invalid, stale, duplicated or unauthorized requests are rejected. No real person, vehicle, live GPS stream, police recipient or dispatch service is involved.

Qwen may asynchronously assess aggregate synthetic traffic and suggest alternative travel objectives. Its output cannot operate signals or authorize an emergency. Lean continues deterministic control at every simulation step, admitting only safe modeled transitions; the independent Go watchdog can veto. Rust applies only validated simulation decisions. Emergency passage is conditional on compatibility, clearance, pedestrian safety and downstream capacity; green is not guaranteed. No pursuit interception, targeted obstruction or deliberate congestion.

## Security and reliability

Use a separate test enrollment and authorization process; OTP secrets and bot credentials must stay outside Git and outside model prompts. Use reviewed authentication mechanisms, bounded attempt rates, replay rejection, expiry and revocation. Do not treat the Telegram account, claimed location or message text as a trusted instruction. Telegram bot messages are not end-to-end encrypted; do not transmit sensitive or operational data. No claim of guaranteed availability or superior security. Keep notifications and request processing asynchronous; loss of Telegram, GPS, LLM, network or broker must not interrupt validated local traffic control. Mock-first, opt-in test activation, no real recipients.

## Acceptance

Test mock authentication, incorrect and expired OTP, unauthorized roles, invalid and stale synthetic locations, duplicates, forged requests, conflicting emergency priorities, gateway outages and transport replacement. Verify that no input bypasses Lean or Go, no external endpoint exposes private services, and local deterministic operation continues without the gateway. Compare simulated emergency travel time, ordinary traffic delay and safety invariants against the baseline. Record measured results before enabling any optional test-channel integration. Real-road deployment is outside scope.
