# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 14 — Error-Code Consistency Correction)

**Document ID:** `PREFLIGHT-P10-REV14`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY PLANNING ERROR-CODE CONSISTENCY CORRECTION**
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`, `DEC-P10-07.2`..`DEC-P10-07.9`):** **APPROVED AS RECORDED IN REVISION 12 (§4)**
**Planning Specification Status:** **Pending final independent review**
**Application Implementation / Registry Schema Migration / Company Schema Migration / Authentication Subsystem Implementation:** **NOT AUTHORIZED**
**Production Readiness:** **NOT GRANTED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **OPEN**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

> **This correction does not authorize `P10.1a` or any other implementation milestone.** Approval of Product Owner decisions does not authorize coding.

---

## 1. Historical Preservation, Verified Baselines & Correction Record

### 1.1 Preservation Statement
- Revisions 0 through 13 ([Rev0](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Rev1](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Rev2](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), [Rev3](./Phase10-ReadOnly-Preflight-Plan-Rev3.md), [Rev4](./Phase10-ReadOnly-Preflight-Plan-Rev4.md), [Rev5](./Phase10-ReadOnly-Preflight-Plan-Rev5.md), [Rev6](./Phase10-ReadOnly-Preflight-Plan-Rev6.md), [Rev7](./Phase10-ReadOnly-Preflight-Plan-Rev7.md), [Rev8](./Phase10-ReadOnly-Preflight-Plan-Rev8.md), [Rev9](./Phase10-ReadOnly-Preflight-Plan-Rev9.md), [Rev10](./Phase10-ReadOnly-Preflight-Plan-Rev10.md), [Rev11](./Phase10-ReadOnly-Preflight-Plan-Rev11.md), [Rev12](./Phase10-ReadOnly-Preflight-Plan-Rev12.md), and [Rev13](./Phase10-ReadOnly-Preflight-Plan-Rev13.md)) are preserved **byte-for-byte untouched**.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- Revision 14 uses Revision 13 as its starting point and applies solely the targeted error-code consistency correction below without altering any behavior, technical design, file allowlist, or Product Owner decision.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `94e18c505ea3c766d53e2ee2294fecab7a22c16b` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev14.md`) |

### 1.3 Revision 14 Error-Code Correction Record
| Field | Exact Record |
|---|---|
| **Incorrect Revision 13 Identifier** | `P3_OPERATOR_AUTHORIZATION_UNAVAILABLE` (used in Revision 13 §2.2 for continuation-policy rejection, inconsistent with Revision 11). |
| **Authoritative Revision 11 Continuation-Policy Identifier** | **`P3_CONTINUATION_POLICY_REJECTED`** (defined in Revision 11 §2.3.1.F & §6 Part A Row 6 for a rejected continuation-policy evaluation). |
| **Corrected Branch 2 Manual-Investigation Outcome** | **`P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`** (defined in Revision 11 §2.3.2 & §2.3.3 where Branch 2 Already-Ready reconciliation must stop and require manual investigation). |
| **Behavioral & Governance Impact** | **None.** Zero new error identifiers were introduced; zero existing Revision 11 identifiers were renamed or altered in meaning; zero technical behavior, failure/recovery guarantees, file allowlists, or Product Owner decisions changed. |

---

## 2. Clarification A — Interaction Between `DEC-P10-07.4` (Fail-Closed Authorization) & `DEC-P10-07.7` (Already-Ready Reconciliation) *(Error Codes Corrected)*

Both approved decisions remain completely unchanged:
- **`DEC-P10-07.4` (APPROVED):** Option A — Fail-Closed Operator Authorization.
- **`DEC-P10-07.7` (APPROVED):** Option A — Five-Domain Read-Only Already-Ready Reconciliation.

### 2.1 Approved Technical Reconciliation Design
- Five-domain Already-Ready reconciliation (Branch 2, `provisioning_state == Ready`, `is_active == 1`) remains the approved technical design from Revision 11.
- Branch 2 MUST independently validate:
  1. All five verification domains (Registry identity, Company DB identity & SQLite integrity/FK/schema, 30-table `OriginalSeedManifest` + `OriginalSeedReviewFingerprint`, 16-point Shape B `ProvisionRepairAuthorized` audit contract, Operational consistency);
  2. Shape B actor/identity-source metadata consistency (`DEC-P10-07.6` Option A); and
  3. Live continuation-policy evaluation (`DEC-P10-07.8` Option A & `DEC-P10-07.9` Option A — transient).
- Branch 2 MUST remain strictly **P3-read-only after mandatory Category A P9.4 recovery** completes cleanly (enforced via held-lock `SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON` sessions, zero P3 audit/Registry/company writes, zero re-transitions, zero rollbacks of Category A P9.4 mutations).

### 2.2 Production v1 Authorization Limitation & Branch 2 Outcome *(Aligned With Revision 11 Error Codes)*
- The current application baseline (`b2fba7a`) has **no** authenticated human identity, user/session, role, permission, or revocation subsystem.
- Under approved `DEC-P10-07.4` Option A:
  - Production DI binds **`FailClosedOperatorRecoveryAuthorizationPolicy`** exclusively and rejects unauthenticated P3 activation **and** unauthenticated P3 continuation (returning **`P3_CONTINUATION_POLICY_REJECTED`** for a rejected continuation-policy evaluation per Revision 11).
  - `SelfAttested` identifiers and `WindowsProcessIdentity` MUST NOT be treated as cryptographic human authentication.
  - Matching actor strings across attempts do NOT establish that the same physical human is present.
  - Production v1 MUST NOT provide an unauthenticated fallback.
- **Direct Runtime Consequence for Already-Ready Branch 2 in Production v1:**
  - Because Branch 2 requires the continuation-policy evaluation to pass before declaring recovery complete, **an unauthenticated P3 Already-Ready reconciliation attempt CANNOT return `ReconciledAlreadyReady` in production v1** when `FailClosedOperatorRecoveryAuthorizationPolicy` rejects continuation.
  - Instead, it MUST fail closed with **`P3_CONTINUATION_POLICY_REJECTED`** (when continuation-policy evaluation is rejected) or **`P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`** (where Branch 2 reconciliation must stop and require manual investigation), with:
    - Zero P3-specific writes on failed Branch 2 reconciliation;
    - Zero Registry activation or transition on failed reconciliation; and
    - Zero rollback of valid Category A P9.4 recovery mutations.
  - Unauthenticated P3 activation, Shape B retry continuation, and Already-Ready reconciliation all remain operationally blocked in production v1 until a separately designed, Product Owner-approved, and implemented authentication/authorization subsystem exists.

### 2.3 Strict Three-Way Test Separation (Zero Production Fallback)
Phase 10.1d verification MUST cleanly separate three distinct test categories:
1. **Deterministic Technical Reconciliation Tests (Isolated Test-Only Policy Doubles):**
   - Construct `CompanyProvisioningService` directly in unit/integration tests with an explicit test-only `IOperatorRecoveryAuthorizationPolicy` double to verify Branch 2's 5-domain checks, 16-point Shape B validation, actor/source match, `SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON` enforcement, and `ReconciledAlreadyReady` / fail-closed mechanics.
   - Test-only policy doubles MUST remain strictly inside test assemblies, MUST NEVER be registered in production DI, MUST NEVER be interpreted as a production authorization capability, and MUST NEVER create a production fallback.
2. **Production DI Exclusivity Tests (`CompositionRootAndLoggingTests` / `ArchitectureBoundaryTests`):**
   - Verify against the real Desktop Composition Root (`ServiceCollectionExtensions`) that `FailClosedOperatorRecoveryAuthorizationPolicy` is the **exclusively registered** production implementation of `IOperatorRecoveryAuthorizationPolicy` (and that zero test doubles or unauthenticated permissive policies exist in production assemblies or DI).
3. **Production Fail-Closed Tests:**
   - Execute `CompanyProvisioningService` resolved from the real production DI container to prove that unauthenticated P3 activation, unauthenticated Shape B retry continuation (`P3_CONTINUATION_POLICY_REJECTED`), **and** unauthenticated Already-Ready Branch 2 continuation (`P3_CONTINUATION_POLICY_REJECTED` / `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`) **cannot succeed** in production v1 (returning fail-closed with zero P3 audit/Registry writes and preserving any valid Category A P9.4 mutations).

### 2.4 No Scope Expansion
- No authentication subsystem is introduced in Phase 10.
- No new production authorization policy options or new P3 error identifiers are added.
- None of the 16 approved Product Owner decisions or existing file allowlists (`P10.1d = 29` files) are altered.

---

## 3. Clarification B — Document Authority Relationship (`Rev 11`, `Rev 12`, `Rev 13`, `Rev 14`)

To prevent any ambiguity or unintended weakening of detailed technical specifications, the Phase 10 planning baseline operates under the following explicit four-document authority model:

### 3.1 Authority of Revision 11 ([Phase10-ReadOnly-Preflight-Plan-Rev11.md](./Phase10-ReadOnly-Preflight-Plan-Rev11.md))
Revision 11 remains the **mandatory, authoritative detailed technical companion specification** for:
1. Detailed provisioning ownership (`ICompanyProvisioningRegistryStore`) and lifecycle contracts.
2. Registry Migration `0002` and SQLite enforcement requirements (including Path 2A restore-restricted `'Ready'` insert guard and direct-SQL trust-boundary limitations).
3. P3 recovery protocol, audit-before-activation ordering, and separate Phase 1 / Phase 2 workspace-lock lifetimes.
4. Shape A, Shape B (16-point contract), `OriginalSeedManifest` (30 tables / 5 seed groups), and `OriginalSeedReviewFingerprint` requirements.
5. Five-domain P3-read-only Already-Ready reconciliation (after mandatory Category A P9.4 recovery) and exact P3 error identifiers (`P3_CONTINUATION_POLICY_REJECTED`, `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`, `P3_SHAPE_B_ACTOR_MISMATCH`).
6. Recovery interaction scenarios A–F and the 16-case Registry × Audit outcome matrix (via Rev 9–11 lineage).
7. Detailed verification requirements and partitioned deterministic test matrices (Part A v1 executable vs. Part B deferred future-subsystem).
8. Exact technical constraints, canonical JSON/numeric rules (`P10.1a`), and Category A vs. Category B failure behavior.
9. File allowlists and strict P9.4 exclusions, as narrowed by the approved selections recorded in Revision 12.

### 3.2 Authority of Revision 12 ([Phase10-ReadOnly-Preflight-Plan-Rev12.md](./Phase10-ReadOnly-Preflight-Plan-Rev12.md))
Revision 12 remains **authoritative** for:
1. All 16 Product Owner decision selections (exact labels, including `DEC-P10-07.2` Option 3 and `DEC-P10-07.3` Path 2A).
2. Approved versus open decision and gate statuses (`TAX-GATE-01` OPEN; 5 implementation-level deliverables OPEN).
3. Approved milestone execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`).
4. Explicit security (`DEC-P10-07.4` Option A) and auditability (`DEC-P10-07.9` Option A) trade-offs and PO acceptance.
5. Authorization boundaries.

### 3.3 Authority of Revision 13 ([Phase10-ReadOnly-Preflight-Plan-Rev13.md](./Phase10-ReadOnly-Preflight-Plan-Rev13.md)) & Revision 14
- **Revision 13:** Establishes Clarification A (`DEC-P10-07.4` × `DEC-P10-07.7` interaction) and Clarification B (document authority relationship).
- **Revision 14 Narrow Superseding Scope:** Revision 14 supersedes Revision 13 **only** for the error-code consistency correction in §1.3 & §2.2–§2.3 (`P3_CONTINUATION_POLICY_REJECTED` and `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`).
- **No Silent Weakening:** Abbreviated summaries in Revision 12, Revision 13, or Revision 14 MUST NEVER silently replace, weaken, or remove any detailed technical requirement in Revision 11. Wherever a summary is abbreviated, the full detailed requirement in Revision 11 remains binding under the approved Revision 12 choices.
- **Conflict Resolution Rule:** Any genuine technical conflict MUST be identified explicitly and resolved through a documented planning revision before implementation authorization is granted.
- **Historical Preservation:** Revisions 0 through 13 and all Phase 9 planning documents remain strictly untouched byte-for-byte.

---

## 4. Carried-Forward Approved Product Owner Decisions, Open Gates, Execution Order & Allowlists

### 4.1 Exact 16 Approved Decisions (Unchanged from Revision 12)
- `DEC-P10-01`: **APPROVED — Option A** (Milestone split & sequential execution order)
- `DEC-P10-02`: **APPROVED — Option A** (Extend `ICompanyRegistryRepository` for read/`Ready` lifecycle; internal `ICompanyProvisioningRegistryStore`)
- `DEC-P10-03`: **APPROVED — Option A** (`ApplicationCalculationEngines` facade)
- `DEC-P10-04`: **APPROVED — Option A** (Fail-closed default-redact + safe-key allowlist + denylist override + `IsSensitive`)
- `DEC-P10-05`: **APPROVED — Option A** (Fail-closed block FY lock with unposted drafts)
- `DEC-P10-06`: **APPROVED — Option A** (Locked-FY guard in `DocumentSeriesService`; `5` files)
- `DEC-P10-07`: **APPROVED — Option A** (Proposed Registry Migration `0002` `companies.provisioning_state`)
- `DEC-P10-07.2`: **APPROVED — Option 3 — No Durable Commitment**
- `DEC-P10-07.3`: **APPROVED — Path 2A — Stronger SQLite Insert Guard**
- `DEC-P10-07.4`: **APPROVED — Option A — Fail-Closed Operator Authorization**
- `DEC-P10-07.5`: **APPROVED — Option A — No `ProvisionRepairCompleted` Event**
- `DEC-P10-07.6`: **APPROVED — Option A — Same Actor and Identity-Source Match**
- `DEC-P10-07.7`: **APPROVED — Option A — Five-Domain Read-Only Already-Ready Reconciliation**
- `DEC-P10-07.8`: **APPROVED — Option A — Original Authorization Remains Authoritative**
- `DEC-P10-07.9`: **APPROVED — Option A — Transient Continuation Evaluation**
- `DEC-P10-08`: **APPROVED — Option A** (Audit all 6 `document_series` admin lifecycle mutations)

### 4.2 Approved Execution Order & Unchanged Proposed Allowlists
- **Approved Execution Order (`DEC-P10-01` Option A):** `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`.
- **Proposed Allowlists (Unchanged from Revisions 11–13; NOT Authorized for Implementation):**
  - `P10.1a`: `8` files (`2` Modified + `6` New)
  - `P10.1b`: `7` files (`4` Modified + `3` New)
  - `P10.1c`: `5` files (`2` Modified + `3` New)
  - **`P10.1d`:** Exact **`29` files** (**`18` Modified + `11` New** under approved `DEC-P10-07` Option A + `DEC-P10-07.3` Path 2A; exact file list preserved in Revision 12 §5; all P9.4 production files strictly excluded).

### 4.3 Gates & Implementation-Level Planning Deliverables Remaining OPEN
- **`TAX-GATE-01`:** **EXPLICITLY OPEN** (mandatory external statutory compliance gate before production release).
- **Outstanding Planning Deliverables (All OPEN / NOT Approved):**
  1. Initial safe-key allowlist (`P10.1a`).
  2. `SystemChartOfAccountsManifest` definition (`P10.1d`).
  3. Default document-series prefix policy (`P10.1d`).
  4. Detailed implementation contracts and test specifications.
  5. Production-readiness approval.

---

## 5. Explicit Authorization Boundary

- **Product Owner decisions:** **APPROVED as recorded in Revision 12.**
- **Planning specification:** **Pending final independent review.**
- **Application implementation:** **NOT AUTHORIZED.**
- **Registry schema migration:** **NOT AUTHORIZED.**
- **Company schema migration:** **NOT AUTHORIZED.**
- **Authentication subsystem implementation:** **NOT AUTHORIZED.**
- **Production readiness:** **NOT GRANTED.**
- **`TAX-GATE-01`:** **OPEN.**

> **This correction does not authorize `P10.1a` or any other implementation milestone.** Zero files in `C:\LedgerDesk_repo\LedgerDesk` were modified; Revisions 0 through 13 and all Phase 9 artifacts remain preserved byte-for-byte; zero builds, tests, migrations, commits, or pushes occurred.

