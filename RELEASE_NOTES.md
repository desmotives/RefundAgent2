# Refund Agent — Release v1.0.0

**Project:** Refund Agent Recovery  
**Version:** `v1.0.0`  
**Payment mode:** Simulated — no real money moves

---

## 1. Release overview

This release documents the recovery and payment-safety decisions selected for the Refund Agent. It identifies which changes are included in the release and which approaches are explicitly excluded.

## 2. Decisions to ship

| Decision | Reason |
|---|---|
| Maximum of 3 total attempts per node | Limits repeated API failures. |
| Backoff of 2 seconds, then 4 seconds, with jitter | Avoids rapid repeated requests. |
| Respect `Retry-After` | Prevents retrying before the server-specified time. |
| Respect `x-should-retry` | Follows the server's explicit retry instruction. |
| Persistent checkpoints after completed workflow nodes | Allows the workflow to resume after a crash. |
| Explicit human approval before every refund | Prevents unauthorized payments. |
| Stable idempotency key for each ticket | Helps prevent duplicate refunds. |
| Verify uncertain payment outcomes using the same key | Prevents blind payment retries. |
| Pause after retry exhaustion or unresolved payment status | Allows safe operator investigation. |

## 3. Decisions not to ship

| Decision | Reason |
|---|---|
| Unlimited retries | Can cause repeated failures and uncontrolled request volume. |
| Bypassing human approval | Violates the requirement for explicit approval before every refund. |
| Generating a new payment key when retrying | Could make the same refund appear to be a new payment. |
| Blindly retrying when a payment outcome is unknown | Could issue a duplicate refund. |

## 4. Payment-safety requirements

- Every refund requires explicit human approval.
- Approval must apply to the specific ticket and approved refund amount.
- Check the durable payment record before attempting a refund.
- If a payment may have succeeded but its outcome is uncertain, verify it using the same idempotency key.
- Do not submit another payment while the previous outcome remains unknown.
- Pause the ticket for operator review when the outcome cannot be verified.
- The payment provider in this project is simulated; no real money moves.

## 5. Retry and recovery policy

- Allow at most 3 total attempts per node: 1 initial attempt and 2 retries.
- Use the project's 2-second and 4-second backoff schedule with jitter.
- Respect `Retry-After` and `x-should-retry` when provided.
- Do not automatically retry a payment request whose outcome is unknown.
- Save workflow progress in persistent checkpoints so a restarted run can resume from the latest valid state.
- Pause for operator review when retries are exhausted or payment status cannot be established.

## 6. Release identification

| Field | Value |
|---|---|
| Release name | Refund Agent Recovery |
| Version tag | `v1.0.0` |
| Payment mode | Simulated |
| Release notes file | `RELEASE_NOTES.md` |

---

**Release note:** This document records the selected project decisions. A version tag identifies a particular commit; it does not, by itself, prove production readiness. Production use would require validated payment-provider idempotency, successful tests, and appropriate operational controls.
