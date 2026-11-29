# Finite action space — mandatory LLM boundary

2026-11-29. Maintainer-approved architecture principle. Implementation and verification pending. Simulation only.

## Principle

The LLM selects predefined "buttons" authored and approved by the maintainer. It never invents executable actions. The catalog is closed and versioned. An action selection is an untrusted advisory request, not permission to perform an action. Lean is the authoritative deterministic decision core and continues at every simulation control step; Go can independently veto a proposed transition; Rust applies only validated simulation decisions.

## Initial catalog for review

These six advisory categories reflect the agreed design. Exact schemas and eligibility predicates require implementation review; no arbitrary arguments or implicit privileges.

| Identifier | Meaning |
|---|---|
| ANALYZE_CONGESTION | Request analysis of aggregate synthetic queues and capacity |
| REQUEST_EMERGENCY_PRIORITY | Request evaluation of safe priority for an independently authorized simulated emergency event |
| FLAG_ANOMALY | Submit a synthetic anomaly for review |
| SUGGEST_ROUTE | Propose an alternative travel objective for a simulated emergency vehicle, not interception or obstruction |
| REQUEST_RECALCULATION | Ask the deterministic model to reevaluate current synthetic observations |
| DRAFT_NOTIFICATION | Prepare a labeled simulation notification for independent validation and test-only delivery |

A missing or invalid selection is a no-op for the advisory layer. None of these actions directly changes a signal, authorizes an emergency, selects real recipients, or exposes control functions.

## Enforcement requirements

- Use a closed typed enumeration and an explicit dispatch table; no reflection, dynamic tool creation, eval, shell execution, generated code or executable free text.
- Accept only the approved catalog version and exact permitted fields. Validate type, range, scenario membership, freshness, correlation, authorization and resource bounds outside the LLM. Reject unknown fields, unknown identifiers and invalid combinations. A JSON schema or constrained generation alone is not a security boundary.
- Obtain authoritative state and authorization independently of model text. Do not trust model-supplied claims about identity, emergency status, sensor values or permissions.
- Any simulated phase transition requires Lean's deterministic admissibility decision on current trusted state plus independent Go verification. Rust rejects missing, mismatched or stale decisions. An advisory selection cannot bypass this sequence.
- Keep inference and advisory queues separate from deterministic control timing. On timeout, invalid output, overload or network failure, discard advice and continue validated local operation.
- No direct Internet access, simulator endpoint, shell, credentials, key management, arbitrary file access or live messaging for the model. Test notification adapter is separate and mock-first. No physical traffic control, intentional congestion, pursuit interception or vehicle trapping.

## Change control

The maintainer owns the catalog. Copilot must not add a button, loosen validation, increase privileges or activate an external service without explicit approval. Every change requires versioned documentation, review, relevant proof updates and regression tests. Use existing dependencies and the simplest adequate implementation. Begin with deterministic mocks, not a general-purpose autonomous LLM framework.

## Acceptance tests

Test every allowed category and rejection of unknown actions, malformed outputs, extra fields, stale events, unauthorized requests, adversarial text, conflicting simultaneous requests, repeated requests, overload and LLM unavailability. Check that no rejected advisory request causes a simulated transition and that local control continues. Verify model/executable correspondence and independently test safety invariants including timing, clearance and conflicts. Record actual results and limitations. Finite action space reduces attack surface but does not prove system-wide security or physical safety.
