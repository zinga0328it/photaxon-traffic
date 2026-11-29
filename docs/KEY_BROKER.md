# Private identity broker and key lifecycle

2026-11-29 — architecture decision for the simulation laboratory; implementation and validation pending.

## Responsibilities

The broker is a private identity and authorization service, separate from Lean control, Go veto, LLM inference and the Internet-facing data collector. It manages approved node enrollment, public identity material, scoped authorization, credential rotation and revocation. It does not own traffic decisions, actuation credentials or LLM tools. Private keys remain on endpoints; do not distribute raw private keys or invent cryptographic algorithms. Use reviewed standard authenticated key establishment and protected transport, with authenticated trust anchors and explicit role checks. Yggdrasil is the inter-agent transport, not a substitute for application authorization.

## Trust and availability

No public application listener or direct Internet access for broker/control/LLM processes. Separate Internet collection and maintenance into restricted domains. Enforce default-deny IPv4/IPv6 and overlay access, least privilege and audited enrollment. NAT alone does not establish trust. Keep secrets and private operational topology outside this public repository.

Avoid a broker dependency on each control tick: valid established sessions may continue only within their reviewed authorization policy; reject new or expired authorization when it cannot be established. Define expiry, revocation propagation, recovery and redundancy explicitly. Never relax authentication because the broker is unavailable. Local deterministic control and validated fallback remain available without network or broker approval.

## DDoS resilience

No claim of immunity: a private overlay may still depend on shared physical links and reachable transport peers, and compromised internal nodes can exhaust resources. Bound queues and resources, separate advisory and control workloads, reject unauthorized requests, and test loss of transport and service availability in the isolated lab. Design redundancy and recovery before claiming resilience. Do not retaliate or interact with external attack targets.

## Smallest independently safe fault domain

For a simulated fault, isolate the affected software node or control domain rather than shutting down the city. Prefer one simulated intersection where safe and independently operable. Do not confuse network isolation with closing a street: a single signal cannot guarantee a safe street closure. Preserve clearance, compatible movements, pedestrian protection and neighbor operation under Lean and independent Go checks. No deliberate obstruction, real traffic manipulation or vehicle trapping. Escalate unresolved safety conditions to simulated human review.

## Acceptance gates

Test authorized and unauthorized enrollment, impersonation, expiry, replay, rotation, revocation, broker restart/unavailability, overload and network partition in a controlled simulation. Confirm no public application exposure, no private-key disclosure, no authority escalation, no bypass of Lean/Go and continued validated local operation. Test isolated controller faults and neighboring simulated intersections. Record actual test results and limitations. No physical deployment or security guarantees until independently validated.
