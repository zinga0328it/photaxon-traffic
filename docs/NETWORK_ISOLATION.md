# Network isolation and cyber resilience

2026-11-29 — mandatory design requirements for the simulation laboratory. Not implemented or validated yet.

## Trust zones

1. Deterministic control: Lean decision core, Rust simulation adapter, independent Go watchdog. No direct public Internet access; no public listener. Local control remains independent of advisory inference, external sources and notification delivery.
2. Private advisory: Ollama/Qwen in a separate restricted process or isolation domain, no direct Internet egress, no direct access to TraCI or control credentials. Raw Ollama endpoint local only. Authorized internal clients use a constrained, authenticated application interface.
3. External data: independent collector, restricted outbound destinations and no unsolicited inbound sessions or control credentials. External feeds are optional and disabled by default. The collector validates format, size, freshness and provenance before passing minimized data to a restricted review/analysis interface. No arbitrary browsing or execution by the model.
4. Maintenance: independent, explicitly authorized software/model update procedure. Verify provenance and integrity against trusted sources, stage in isolation, test before promotion, record version and rollback. Downloading news is not a software/model update.
5. Emergency communications: independent mock-first Telegram test gateway, optional explicitly approved test destination and enrolled test operators only. If enabled, retrieve test messages through outbound connections; accept only restricted, validated synthetic events, never incoming commands or arbitrary text for controllers. No control authority, public listener or direct bridge into the control network. See EMERGENCY_COMMS.md.

## Private network

Yggdrasil is the required inter-agent transport for distributed experiments, not proof of peer trust. NAT is not sufficient isolation, especially for IPv6 and overlay traffic. Deny by default on both IPv4 and IPv6, including overlay interfaces; permit only necessary traffic between explicitly authorized services. Distinguish overlay transport reachability from application-service exposure. Authenticate peer identities and authorize roles; use scoped credentials, freshness, replay protection, revocation and audit. No public inference or simulator endpoints. No remote administrative access by default. Keep private addressing, keys and operational secrets out of this public repository.

## Untrusted external information

A news report or social feed may be false, stale or malicious and may contain prompt injection. Treat it as data, not instructions. Optional synthetic or public-feed analysis may draft a clearly labeled informational alert for human review, never issue or authorize traffic commands or police dispatch. No automatic action based on media reports, intentional gridlock, vehicle trapping, interception or obstruction. Emergency priority in the simulator requires a separate authenticated simulated request, and remains subject to Lean admissibility, independent veto, clearance and ordinary road-user safety. Lean retains continuous control regardless of news or LLM availability.

## Defensive failure behavior

Reject unauthorized, malformed, stale or replayed messages. Isolate suspected compromised components and revoke their authorization. Preserve audit evidence and local validated fallback; do not respond to attacks with traffic shutdown, indiscriminate all-red, or retaliatory actions. Rate-limit advisory interfaces and bound queues so inference or notification denial of service cannot block deterministic control. Recovery requires reviewed state and integrity checks. No guarantee that a system is unhackable.

## Acceptance tests (isolated lab only)

- Verify absence of public application listeners and unauthorized IPv4, IPv6 and overlay access; verify denied direct LLM/control Internet egress.
- Verify that a permitted collector or update process cannot issue control requests or access control secrets.
- Test malicious text, bogus news, stale events, forged authorization, replay, queue overload and malformed model output. None may authorize an action.
- Inject LLM, collector, network and notification outages; verify continued local deterministic operation, audit logging and recovery.
- Test update integrity, rollback and credential revocation. Document actual measurements and limitations. No live traffic systems, real police contact or physical deployment.

This document specifies a defensive trust model, not a deployed configuration. All operational changes require maintainer approval and reproducible validation.

## Private broker and availability

The private identity broker coordinates authorized peer enrollment, public identity information, credential rotation and revocation; see KEY_BROKER.md. It is neither a traffic decision authority nor a required relay for every control message. Keep it outside public ingress and separate from Internet collectors and advisory inference. DDoS can still saturate underlying links or exhaust internal resources; evaluate isolation, bounded queues and local continuity rather than claiming immunity. On a network or node fault, restrict the affected control domain while other validated local controllers continue independently.

The selected Telegram test transport does not alter private-network trust boundaries. The gateway is an untrusted boundary component; a compromised bot or account must not confer control privileges. OTP and claimed GPS alone are insufficient for emergency authorization. No external Internet messages can directly command a simulated phase.
