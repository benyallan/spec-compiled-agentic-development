# [CARD-ID] [Action Verb + Atomic Feature/Component Name]

> **Methodology:** SCAD (*Spec-Compiled Agentic Development*)  
> **Task Type:** `Feature` | `Adapter` | `Migration` | `QA-Bugfix`  
> **Lifecycle State:** `PRE-PROD` | `PROD` *(Must match `AI_CONTEXT.min.md`)*  
> **Assigned Owner:** [Developer Name + AI Agent Instance]

---

## 1. Dependency Graph & Parallel Safety

* **Blocked By (Prerequisites):** `[CARD-001, CARD-002]` *(or `NONE — Safe to execute immediately in parallel`)*
* **Blocks (Downstream Tasks):** `[CARD-010, CARD-012]` *(or `NONE`)*
* **Isolation Boundary (Files Allowed to Touch):**
  * `CREATE` `src/domain/interfaces/payment_provider.go`
  * `CREATE` `src/infrastructure/adapters/stripe_adapter.go`
  * `CREATE` `src/infrastructure/adapters/stripe_adapter_test.go`
  * `MODIFY` `src/cmd/api/container.go` *(Lines 42–55 only: dependency injection wiring)*
* **Strict Prohibition:** Do NOT modify any file outside the list above. If an unrelated test fails, trigger `SKILL: Pre-Existing Failure Containment Protocol`.

---

## 2. Objective & Business Context

* **Goal:** [1–2 concise sentences stating what this atomic unit delivers and why.]
* **Applicable Rules from `AI_CONTEXT.min.md`:**
  * [e.g., `CONTRACTS: Payment=PaymentProviderInterface -> Adapter:Stripe (NO direct vendor SDK in Domain/App)`]
  * [e.g., `DB_RULES: MultiTenancy=SharedDB/SharedSchema (enforce NOT_NULL tenant_id in repo layer)`]
  * [e.g., `PK_STRATEGY: ULID generated at application layer`]

---

## 3. Embedded Technical Contracts (Zero-Exploration Context)

*Provide exact signatures, schemas, or payloads here so the AI agent does NOT need to scan the repository to figure out how components connect.*

### Input / Interface Contract
```text
// Example Interface / DTO Signature to Implement or Consume:
interface PaymentProviderInterface {
    charge(tenantId: ULID, amountCents: int64, currency: string, idempotencyKey: string) -> Result<PaymentReceipt, DomainError>
    refund(tenantId: ULID, providerTxId: string, amountCents: int64) -> Result<RefundReceipt, DomainError>
    verifyWebhookSignature(rawPayload: bytes, signatureHeader: string) -> Result<WebhookEvent, DomainError>
}
```

### Data / API Schema (If Applicable)
```json
// Example Expected Request / Response or Table Columns:
{
  "tenant_id": "01J5X9K2M4N6P8Q0R2S4T6V8W0",
  "amount_cents": 15000,
  "currency": "BRL",
  "idempotency_key": "ord_01J5X9K2M4N6P8Q0R2S4T6V8W1"
}
```

---

## 4. Acceptance Criteria & Verification

* [ ] **Contract Compliance:** Implementation strictly matches the interface/DTO signatures in Section 3 without leaking vendor SDK types into `Domain` or `Application` layers.
* [ ] **Multi-Tenancy & Security:** `tenant_id` is validated/scoped on every operation; sensitive keys are loaded via environment variables only.
* [ ] **Automated Tests (In-Scope):**
  * [ ] Positive scenario (valid charge/operation succeeds and returns mapped domain receipt).
  * [ ] Negative scenario (declined payment / invalid signature maps to typed `DomainError`).
  * [ ] Edge case (duplicate `idempotency_key` or timeout handled gracefully without double-charging).
* [ ] **Token & CI Hygiene:** Verified via targeted test run (`rtk` / quiet flags) and `git diff --name-only` confirms zero out-of-scope file edits.

---

## 5. QA & Bug Reporting Footer *(Used Only If Returned from Phase IV QA)*

*When Phase IV Deterministic QA or Human QA finds a defect, a new card is created using this template with the section below populated:*

* **Originating QA Layer:** `Deterministic Agent QA` | `Human Sensory QA (UX/UI)`
* **Steps to Reproduce:**
  1. [Step 1]
  2. [Step 2]
* **Expected Behavior:** [What should happen according to `MASTER_SPEC.md`]
* **Observed Behavior / Error Log:** [Actual outcome / console error / visual misalignment]
