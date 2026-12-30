# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 12 — Product Owner Decision Record)

**Document ID:** `PREFLIGHT-P10-REV12`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING DECISION RECORD**
**Product Owner Architectural & Policy Decisions (`DEC-P10-01`..`DEC-P10-08`, `DEC-P10-07.2`..`DEC-P10-07.9`):** **APPROVED AS LISTED (§2)**
**Planning Specification Status:** **Pending final independent review**
**Application Implementation / Registry Migration / Company Migration / Authentication Subsystem:** **NOT AUTHORIZED**
**Production-Readiness Approval:** **NOT GRANTED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

> **Approval of decisions is NOT authorization to start coding.** No source code, schema migration, test, or authentication subsystem may be implemented until final independent review completes and separate explicit written implementation authorization is granted.

---

## 1. Historical Preservation, Verified Baselines & Revision History

### 1.1 Preservation Statement
- Revisions 0 through 11 ([Rev0](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Rev1](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Rev2](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), [Rev3](./Phase10-ReadOnly-Preflight-Plan-Rev3.md), [Rev4](./Phase10-ReadOnly-Preflight-Plan-Rev4.md), [Rev5](./Phase10-ReadOnly-Preflight-Plan-Rev5.md), [Rev6](./Phase10-ReadOnly-Preflight-Plan-Rev6.md), [Rev7](./Phase10-ReadOnly-Preflight-Plan-Rev7.md), [Rev8](./Phase10-ReadOnly-Preflight-Plan-Rev8.md), [Rev9](./Phase10-ReadOnly-Preflight-Plan-Rev9.md), [Rev10](./Phase10-ReadOnly-Preflight-Plan-Rev10.md), and [Rev11](./Phase10-ReadOnly-Preflight-Plan-Rev11.md)) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 12 document uses Revision 11 as its authoritative technical starting specification and formally records the Product Owner's 16 approved Phase 10 architectural and policy decisions without authorizing implementation or schema migrations.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `61c7886d7a23faaadb6a6c26ba82bc8fc9e154fa` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev12.md`) |

### 1.3 Revision History (Changes from Revision 11 to Revision 12)
| Change | Summary |
|---|---|
| **1. Formal Product Owner Decision Record (§2)** | Recorded exact Product Owner approvals for all 16 decisions (`DEC-P10-01`..`DEC-P10-08`, `DEC-P10-07.2`..`DEC-P10-07.9`), explicitly preserving exact option labels (**`DEC-P10-07.2`: Option 3** and **`DEC-P10-07.3`: Path 2A**), with zero additional PO comments and zero invented approvals. |
| **2. Locked Security & Operational Consequence of `DEC-P10-07.4` Option A (§2.2)** | Documented that unauthenticated P3 recovery MUST fail closed in v1 (`FailClosedOperatorRecoveryAuthorizationPolicy`), no unauthenticated production fallback may be introduced, and P3 operator-confirmed recovery remains operationally blocked in production until a separately approved and implemented authentication/authorization subsystem exists. |
| **3. Locked Auditability Consequence of `DEC-P10-07.9` Option A (§2.3)** | Recorded explicit Product Owner acceptance that Shape B retry continuation evaluation remains transient (no `ProvisionRepairContinuationChecked` event, no extra audit row, and neither `ProvisionRepairAuthorized` nor Registry `Ready` is durable proof of a later continuation evaluation). |
| **4. Reconfirmed Locked `P10.1d` Allowlist (`29` Files) & Execution Order (§5, §6)** | Locked `P10.1d` proposed allowlist under approved `DEC-P10-07` Option A + `DEC-P10-07.3` Path 2A at exact **`29` files (`18` modified + `11` new)** and preserved milestone execution order `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`. |
| **5. Explicit Open Gates & Non-Authorization Boundary (§2.4, §9)** | Preserved `TAX-GATE-01` as **OPEN**, listed all 5 outstanding implementation-level planning deliverables not automatically approved by high-level decisions, and locked the 8-line explicit authorization boundary. |

---

## 2. Formal Product Owner Decision Record (Recorded `2026-12-30`)

*The Product Owner approved the 16 architectural and policy decisions below from Revision 11 with no additional comments. Approval of these high-level decisions does **NOT** automatically approve detailed implementation contracts, allowlist contents, schemas, or coding.*

### 2.1 Approved Decisions Summary
| Decision ID | Status | Approved Selection | Exact Scope Approved |
|---|---|---|---|
| **`DEC-P10-01`** | **APPROVED** | **Option A** | Phase 10 milestone split and sequential execution order: `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`. |
| **`DEC-P10-02`** | **APPROVED** | **Option A** | Extend public `ICompanyRegistryRepository` for read & `Ready`-company lifecycle ONLY; isolate `Provisioning -> Ready` transition strictly on internal `ICompanyProvisioningRegistryStore` wired privately in Composition Root (never registered in DI). |
| **`DEC-P10-03`** | **APPROVED** | **Option A** | Wire `LedgerDesk.Calculations` engines via `ApplicationCalculationEngines` facade. |
| **`DEC-P10-04`** | **APPROVED** | **Option A** | Fail-closed default-redact + safe-key allowlist + mandatory denylist override + `IsSensitive` flag for `company_settings` audit redaction. *(Exact initial safe-key allowlist remains an open deliverable.)* |
| **`DEC-P10-05`** | **APPROVED** | **Option A** | Fail-closed block financial-year lock when unposted drafts exist. |
| **`DEC-P10-06`** | **APPROVED** | **Option A** | Enforce locked-FY guard on `document_series` inside `DocumentSeriesService` (`5` files; no Company Migration `0003`). |
| **`DEC-P10-07`** | **APPROVED** | **Option A** | Represent incomplete company provisioning via proposed Registry Migration `0002` adding `companies.provisioning_state` (`'Provisioning'`, `'Ready'`). *(Migration execution remains NOT AUTHORIZED until implementation authorization.)* |
| **`DEC-P10-07.2`** | **APPROVED** | **Option 3 — No Durable Commitment** | Do NOT add a SHA-256 or HMAC commitment column to `registry.db`; rely on `companies.provisioning_state` + caller retry or operator-confirmed P3 recovery. *(Explicitly **Option 3**, NOT Option A.)* |
| **`DEC-P10-07.3`** | **APPROVED** | **Path 2A — Stronger SQLite Insert Guard** | Add restore-restricted direct `'Ready'` `INSERT` guard in SQLite (`workspace_operations_log` active `'Restore'` in `'TargetReplaced'` for exact `NEW.company_id`) + Application-controlled `Provisioning -> Ready` transition (`29`-file `P10.1d` allowlist, updating `4` Phase 9 test-fixture files). *(Explicitly **Path 2A**, NOT Option A. Direct SQL `UPDATE` remains outside SQLite trust boundary.)* |
| **`DEC-P10-07.4`** | **APPROVED** | **Option A — Fail-Closed Operator Authorization** | Bind `FailClosedOperatorRecoveryAuthorizationPolicy` as the v1 production policy; reject unauthenticated P3 operator-confirmed activation and retry fail-closed (`P3_OPERATOR_AUTHORIZATION_UNAVAILABLE`). *(See §2.2.)* |
| **`DEC-P10-07.5`** | **APPROVED** | **Option A — No `ProvisionRepairCompleted` Event** | Keep truthful two-transaction protocol (`ProvisionRepairAuthorized` in `company.db` Tx A + authoritative `Ready` state in `registry.db` Tx B); do NOT add a Tx C `ProvisionRepairCompleted` event. |
| **`DEC-P10-07.6`** | **APPROVED** | **Option A — Same Actor and Identity-Source Match** | Shape B retry requires retry `ActorId` (trimmed/NFC `Ordinal`) and `IdentitySource` to match the original immutable `ProvisionRepairAuthorized` row; fail closed (`P3_SHAPE_B_ACTOR_MISMATCH`) on mismatch. |
| **`DEC-P10-07.7`** | **APPROVED** | **Option A — Five-Domain Read-Only Already-Ready Reconciliation** | Allow Branch 2 (`Ready`, `is_active = 1`) to return `ReconciledAlreadyReady` strictly in P3-read-only mode (after mandatory Category A P9.4 recovery succeeds) ONLY after all 5 independent verification domains + valid Shape B + actor/source match + local-policy continuation check pass; fail closed (`P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`) on any gap. |
| **`DEC-P10-07.8`** | **APPROVED** | **Option A — Original Authorization Remains Authoritative** | Original `ProvisionRepairAuthorized` remains the authoritative durable record of the original authorization; Shape B retry performs continuation eligibility evaluation (not a new human authorization) with no second confirmation and no new authorization event. |
| **`DEC-P10-07.9`** | **APPROVED** | **Option A — Transient Continuation Evaluation** | Keep Shape B retry continuation evaluation transient (in-memory only); do NOT add `ProvisionRepairContinuationChecked` or any extra audit row; Product Owner explicitly accepts this evidence limitation. *(See §2.3.)* |
| **`DEC-P10-08`** | **APPROVED** | **Option A** | Audit all 6 `document_series` admin lifecycle mutations in `audit_logs`. |

### 2.2 Mandatory Security & Operational Consequence — `DEC-P10-07.4` Option A (Fail-Closed)
- **Verified Baseline Reality:** The current application baseline (`b2fba7a`) has **no** authentication, user/session, role, permission, or revocation subsystem.
- **Fail-Closed Policy Invariant:** The approved `FailClosedOperatorRecoveryAuthorizationPolicy` MUST NOT treat a `SelfAttested` operator ID or `WindowsProcessIdentity` as cryptographic human authentication. Unauthenticated P3 operator-confirmed recovery (both Shape A activation and Shape B retry) MUST fail closed (`P3_OPERATOR_AUTHORIZATION_UNAVAILABLE`).
- **Prohibited Weakening:** Do **NOT** introduce an unauthenticated fallback in production DI, do **NOT** weaken the fail-closed policy, do **NOT** claim that LedgerDesk v1 supports authenticated operator recovery, and do **NOT** implement an authentication subsystem in Phase 10.
- **Explicit Operational Consequence:** In production LedgerDesk v1, P3 operator-confirmed recovery (when the original provisioning request is unavailable) **remains operationally blocked** until a separately designed, Product Owner-approved, and implemented authentication/authorization capability exists. Caller-driven retry with the original provisioning request remains available, and P3 protocol logic (`Shape A`/`Shape B`/Branch 2) is verified deterministically in `CompanyProvisioningServiceTests` via isolated test-only policy doubles without weakening production DI.

### 2.3 Mandatory Auditability Consequence — `DEC-P10-07.9` Option A (Transient Continuation Evaluation)
- **Product Owner Acceptance Recorded:** The Product Owner explicitly accepted the non-durable continuation evaluation limitation of `DEC-P10-07.9` Option A.
- **Exact Preserved Rules:**
  - Shape B retry continuation evaluation remains **transient** (in-memory only).
  - **No** `ProvisionRepairContinuationChecked` event is added.
  - **No** additional audit row is written on Shape B retry.
  - The original `ProvisionRepairAuthorized` event proves **only** the original Shape A authorization decision at original Tx A commit time.
  - Registry `Ready` (`provisioning_state = 'Ready', is_active = 1`) does **not** independently prove that a later continuation evaluation occurred or passed.
  - Neither `ProvisionRepairAuthorized` nor Registry `Ready` may ever be presented as durable evidence of a later transient continuation evaluation.

### 2.4 Open Gates & Outstanding Planning Deliverables (NOT APPROVED)
High-level approval of the 16 decisions in §2.1 does **NOT** approve statutory compliance, production readiness, or the detailed implementation-level deliverables below:
- **`TAX-GATE-01`:** **EXPLICITLY OPEN** *(Mandatory external statutory compliance verification before production release; outside Phase 10 scope).*
- **Outstanding Implementation-Level Planning Deliverables (All OPEN / Pending Separate Review):**
  1. Initial safe-key allowlist for `P10.1a` `CompanySettingRedactionPolicy`.
  2. Complete `SystemChartOfAccountsManifest` definition for `P10.1d`.
  3. Default `document_series` prefix policy for `P10.1d`.
  4. Detailed implementation contracts and test specifications per milestone (`P10.1a`..`P10.6`).
  5. Production-readiness approval.

---

## 3. Preserved Verified Source Facts & Technical Specification (Carried Forward from Revision 11)

### 3.1 Verified Current Application Facts (`C:\LedgerDesk_repo\LedgerDesk` @ `b2fba7a`)
*All facts verified directly from source in Revisions 2–11 remain unchanged:*
1. **Existing SQLite Read-Only Session Infrastructure:** `SqliteConnectionFactory.OpenReadOnlyValidatedAsync` (`SqliteConnectionFactory.cs:243-279`) enforces `SqliteOpenMode.ReadOnly`, `Pooling = false`, `ForeignKeys = true`, and `PRAGMA query_only = ON` (without `immutable=1`, preserving `-wal` reads). `SqliteUnitOfWorkFactory` (`SqliteUnitOfWorkFactory.cs:231-262, 310-340`) already exposes held-lock `OpenRegistryReadOnlySessionAsync(IWorkspaceLockHandle)` and `OpenCompanyReadOnlySessionAsync(string, IWorkspaceLockHandle)` (kept strictly inside `LedgerDesk.DataAccess` per `DEC-P9-03`; callers holding `lock #2` must not invoke standalone lock-acquiring reads).
2. **Append-Only Audit & Existing P9.4 Recovery Boundary:** `audit_logs` (`company-schema.sql:207-231`) enforces `AUDIT_IMMUTABLE` via triggers; `WorkspaceRecoveryService.RecoverWorkspaceAsync(IWorkspaceLockHandle, CancellationToken)` (`L100-177`) checks `registry.db` integrity read-only first, commits each `workspace_operations_log` transition in its own `BEGIN IMMEDIATE` transaction (`WorkspaceOperationsJournal.cs:615-751, 1047`), closes its Registry connection before returning, never mutates `companies` directly, writes **zero** rows to `company.db` `audit_logs`, and may restore `.pre-restore` or execute forward company migrations (`L748-750`) during `Restore` recovery.
3. **Verified Absence of Auth/Authorization/Policy Contracts in `b2fba7a`:** Zero authentication, user/session, role, permission, revocation, or Windows-identity abstractions exist in `src/` or schemas; `IOperatorRecoveryAuthorizationPolicy`, `OperatorRecoveryActor`, `AuditActorIdentitySource`, and `AuditPayloadSerializer` do **not** yet exist in `b2fba7a` (proposed Phase 10 contracts only); only nullable plain-text `audit_logs.operator_id` and `stock_adjustments.operator_id` exist.
4. **Domain & Persistence Facts:** `FinancialYearStatus` (`Open = 0`, `Locked = 1`); `DocumentSeriesType` (`10`), `DocumentSeriesResetPolicy` (`2`), `CompanySettingValueType` (`4`), `WorkspaceOperationType` (`2`); `60/60` `CHECK IN` drift guard (`61/61` after proposed `CompanyProvisioningState`); `30`-table `company-schema.sql`; `<InternalsVisibleTo>` precedent; 7-project acyclic DAG; `4` existing Phase 9 test files with raw `INSERT INTO companies`.

### 3.2 Preserved Hardened P3 Recovery Protocol, Capability Boundary & Category A / B Rules (Rev 11 §2.2–§2.3)
- **v1 Inspectable vs. Unavailable Capabilities (Preserved from Rev 11 §2.3.1.A):** Proposed v1 design can inspect recorded `audit_logs` metadata, exact `Ordinal` trimmed/NFC `ActorId` + `IdentitySource` match, and configured local policy mode (`FailClosedOperatorRecoveryAuthorizationPolicy` under approved `DEC-P10-07.4` Option A). v1 **cannot** establish cryptographic human authentication, human identity continuity, independent human-identity revocation, or session expiry/invalidation (all require a separately designed, PO-approved, and implemented auth/revocation subsystem).
- **Truthful Audit & Shape A / Shape B Contracts:**
  - **Shape A:** Strictly `1` valid `ProvisionSeeded` row (`0` `ProvisionRepairAuthorized`).
  - **Shape B:** Strictly `1` valid `ProvisionSeeded` row + `1` valid `ProvisionRepairAuthorized` row passing all 16 invariants (zero duplicates, zero unrelated rows, `OriginalSeedManifest` & `OriginalSeedReviewFingerprint` strictly independent of `ProvisionRepairAuthorized`).
  - **Audit-Before-Activation Ordering:** `company.db` Tx A (`ProvisionRepairAuthorized`) -> commit -> close `company.db` -> separate `registry.db` Tx B (guarded `Provisioning -> Ready`) -> commit -> read-back verify (zero cross-DB atomicity claimed; no `ProvisionRepairCompleted` per approved `DEC-P10-07.5` Option A).
  - **Actor-Neutral Phase 1 & Separate Lock Lifetimes:** Phase 1 acquires `lock #1`, builds `(P3RecoveryReviewSummary, OriginalSeedReviewFingerprint)`, closes all connections, and releases `lock #1` before returning to UI (zero locks/connections held during review; zero identity/auth claim in Phase 1). Phase 2 acquires fresh `lock #2` and revalidates everything.
- **Category A (Mandatory P9.4 Recovery) vs. Category B (P3-Specific Operations):**
  - Category A `RecoverWorkspaceAsync(lock #2)` runs first at Step 2 under existing P9.4 guarantees and is **NEVER rolled back** when later P3 checks fail.
  - **Branch 1 (`Provisioning`, `is_active = 0`, `last_opened_at IS NULL`):** Full P3 verification + `OriginalSeedManifest`/30-table check + `OriginalSeedReviewFingerprint` + approved `DEC-P10-07.4`/`07.6`/`07.8`/`07.9` Option A policy & continuation checks -> guarded Registry Tx B.
  - **Branch 2 (`Ready`, `is_active = 1` — Strictly P3-Read-Only After Category A):** Entered ONLY after Category A succeeds cleanly; executes exclusively through held-lock SQLite read-only sessions (`SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON`, zero write UoWs); verifies all 5 independent domains + 16-point Shape B + actor/source match + transient continuation policy; performs **zero** P3 audit/Registry/company writes, zero re-transitions, zero rollbacks, and returns `ReconciledAlreadyReady` or explicit `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`.
- **All 6 Cross-Check Scenarios (A–F) & All 16 Registry × Audit Matrix Cases (Rev 9–11):** Preserved intact, with production v1 runtime additionally enforcing `DEC-P10-07.4` Option A fail-closed rejection (`P3_OPERATOR_AUTHORIZATION_UNAVAILABLE`) for unauthenticated P3 activation/continuation.

---

## 4. Approved Milestone Dependencies & Execution Order (`DEC-P10-01` Option A)

- **Mandatory Technical DAG:** `P10.1a` depends only on Phase 9 (`b2fba7a`); `P10.1b`, `P10.1c`, and `P10.1d` each depend on `P10.1a` (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and Phase 9 repos; `P10.2` depends on `P10.1b` + `P10.1c` + `P10.1d`; `P10.3` depends on `P10.1a`; `P10.4` depends on `P10.1c` + `P10.2` + `P10.3`; `P10.5` depends on `P10.1c` + `P10.2` + `P10.4`; `P10.6` depends on `P10.1a`–`P10.5`.
- **Approved Sequential Execution Order (`DEC-P10-01` Option A):**
  `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`
- **Milestone Summaries (Unchanged from Rev 11):**
  - **`P10.1a` (`8` files):** `ApplicationExceptions`, `AuditPayloadSerializer` (`net10.0` BCL only, recursive `Ordinal` sorting, duplicate-key rejection, pure `UInt128`/`decimal.GetBits` + unified RFC 8259 `JsonElement` numeric normalization), `CompanySettingRedactionPolicy` (`DEC-P10-04` Option A), `CompanySettingsService` (`PO-2`), Desktop DI & tests.
  - **`P10.1b` (`7` files):** `FinancialYearService` (`FinancialYearStatus.Open`/`Locked` only, 7-table `FinancialYearActivitySummaryRecord`, `DEC-P10-05` Option A unposted-draft lock guard, audited `LockAsync`/`ReopenAsync`).
  - **`P10.1c` (`5` files — `DEC-P10-06` Option A & `DEC-P10-08` Option A):** `DocumentSeriesService` (FY-locked guard on all 6 lifecycle mutations, audit logging for all 6 admin mutations, transactional `IUnitOfWork` allocation overloads).
  - **`P10.1d` (`29` files — `DEC-P10-07` Option A + `DEC-P10-07.2` Option 3 + `DEC-P10-07.3` Path 2A + `DEC-P10-07.4`–`.07.9` Option A):** Company provisioning & recovery service, internal `ICompanyProvisioningRegistryStore` boundary, proposed Registry Migration `0002` with Path 2A restore-restricted `'Ready'` insert guard, fail-closed `FailClosedOperatorRecoveryAuthorizationPolicy`, and full test suite.

---

## 5. Reconfirmed Proposed File Allowlists (DRAFT — NOT AUTHORIZED FOR IMPLEMENTATION)

No allowlist was expanded or reduced from Revision 11. Selecting approved `DEC-P10-07` Option A + `DEC-P10-07.3` Path 2A locks the proposed `P10.1d` allowlist cleanly to its exact **`29`-file (`18` Modified + `11` New)** configuration:

- **`P10.1a`:** Exact **`8` files** (`2` Modified + `6` New) — unchanged.
- **`P10.1b`:** Exact **`7` files** (`4` Modified + `3` New) — unchanged.
- **`P10.1c` (`DEC-P10-06` Option A):** Exact **`5` files** (`2` Modified + `3` New) — unchanged.
- **`P10.1d` (Locked Configuration: `DEC-P10-07` Option A + `DEC-P10-07.2` Option 3 + `DEC-P10-07.3` Path 2A + `DEC-P10-07.4`–`.07.9` Option A):** Exact **`29` files** (`18` Modified + `11` New):
  - **Base `P10.1d` (`17` files: `8` Modified + `9` New):**
    - *Modified (`8`):* `src/LedgerDesk.Application/LedgerDesk.Application.csproj`, `src/LedgerDesk.DataAccess/LedgerDesk.DataAccess.csproj`, `src/LedgerDesk.Application/Abstractions/ICompanyRegistryRepository.cs`, `src/LedgerDesk.DataAccess/Repositories/CompanyRegistryRepository.cs`, `src/LedgerDesk.DataAccess/Repositories/DapperRepositoryHelper.cs`, `src/LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs`, `tests/LedgerDesk.Desktop.Tests/CompositionRootAndLoggingTests.cs`, `tests/LedgerDesk.Desktop.Tests/ArchitectureBoundaryTests.cs`.
    - *New (`9`):* `ICompanyProvisioningRegistryStore.cs`, `CompanyProvisioningRegistryStore.cs`, `OperatorRecoveryIdentityPolicy.cs`, `CompanyIdValidator.cs`, `SystemChartOfAccountsManifest.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs`.
  - **Registry Migration `0002` & Enum Registration (`+8` files: `6` Modified + `2` New):**
    - *Modified (`6`):* `docs/database/registry-schema.sql`, `src/LedgerDesk.Persistence/Migrations/MigrationScriptDefinition.cs`, `src/LedgerDesk.Persistence/Mapping/SqlEnumCodec.cs`, `src/LedgerDesk.DataAccess/TypeHandlers/DapperTypeHandlerRegistrar.cs`, `tests/LedgerDesk.Integration.Tests/Persistence/DapperTypeHandlersAndEnumCodecTests.cs` (`61/61`), `tests/LedgerDesk.Integration.Tests/Persistence/SqliteMigrationRunnerTests.cs`.
    - *New (`2`):* `src/LedgerDesk.Persistence/Migrations/Scripts/Registry/0002_CompanyProvisioningState.sql`, `src/LedgerDesk.Application/Abstractions/CompanyProvisioningState.cs`.
  - **Path 2A Phase 9 Test-Fixture Updates (`+4` files: `4` Modified):**
    - *Modified (`4`):* `tests/LedgerDesk.Integration.Tests/Persistence/PersistenceFoundationTests.cs`, `tests/LedgerDesk.Integration.Tests/Persistence/DatabaseSchemaTriggersIntegrationTests.cs`, `tests/LedgerDesk.Integration.Tests/Persistence/WorkspaceBackupAndRestoreTests.cs`, `tests/LedgerDesk.Desktop.Tests/DesktopStartupAndSmokeTestTests.cs`.
  - **Strict Exclusions:** All existing P9.4 production files (`WorkspaceRecoveryService.cs`, `WorkspaceOperationsJournal.cs`, `WorkspaceBackupContracts.cs`, `SqliteConnectionFactory.cs`, `SqliteUnitOfWorkFactory.cs`) remain **strictly excluded**.

---

## 6. Preserved Deterministic Test Matrices (Partitioned: Executable v1 vs. Deferred Future Subsystem)

Every Phase 10 milestone (once separately authorized) must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

### Part A — Executable Phase 10 v1 Deterministic Tests (Supportable by Approved v1 Design)
| Verification Area | Target Milestone | Required Executable v1 Automated Tests |
|---|---|---|
| **1–4. Canonical Numeric/JSON, Audited Settings (`DEC-P10-04` Option A), FY Governance (`DEC-P10-05` Option A) & Document-Series Governance (`DEC-P10-06`/`08` Option A)** | `P10.1a`–`P10.1c` | Preserved in full from Rev 6–11. |
| **5. Core `P10.1d` Ownership (`13`), Path 2A Direct-SQL (`10`), Manifest (`20`), Shape A/B Fingerprint (`17`), Lock Lifetimes (`14`), Mandatory P9.4 vs. P3 (`10`), Already-Ready 5-Domain (`16`), P3-Read-Only Branch 2 (`12`)** | `P10.1d` | Preserved in full from Rev 6–11 (`112` deterministic tests, including Path 2A restore-restricted `'Ready'` insert guard rejection of stale/unrelated restore rows, `SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON` enforcement in Branch 2, and Category A P9.4 preservation). |
| **6. Approved v1 Fail-Closed Policy (`DEC-P10-07.4` Option A), Shape B Actor Metadata (`DEC-P10-07.6` Option A) & Transient Continuation (`DEC-P10-07.8`/`.07.9` Option A)** | `P10.1d` | **(1)** Production DI binds `FailClosedOperatorRecoveryAuthorizationPolicy` and rejects all unauthenticated P3 activation/continuation attempts (`P3_OPERATOR_AUTHORIZATION_UNAVAILABLE`) with zero audit or Registry writes; **(2)** Actor-neutral Phase 1 makes zero identity/auth claims; **(3)** Using isolated test-only policy stubs (never wired in production DI): original `ProvisionRepairAuthorized` records original metadata + `authenticationVerified = false` for `SelfAttested`/`WindowsProcessIdentity`; **(4)** Matching `ActorId` (trimmed/NFC `Ordinal`) + `IdentitySource` passes Shape B retry; **(5)** Mismatched `ActorId` or `IdentitySource` fails closed (`P3_SHAPE_B_ACTOR_MISMATCH`); **(6)** Missing/malformed actor/policy metadata fails closed (`S2`); **(7)** Local policy configuration rejecting continuation blocks Registry Tx B (`P3_CONTINUATION_POLICY_REJECTED`) leaving original audit immutable; **(8)** Transient continuation evaluation (`DEC-P10-07.9` Option A) inserts zero additional audit rows, preserves `ProvisionRepairAuthorized` immutably (`AUDIT_IMMUTABLE`), and makes zero durable continuation claims; **(9)** Policy exceptions fail closed with zero sensitive-data/credential leakage; **(10)** End-to-end Scenarios A–F deterministic and idempotent. *(Note: `DEC-P10-07.9` Option B `ProvisionRepairContinuationChecked` tests are NOT active because PO approved Option A.)* |
| **7. Desktop DI & Phase 9 Regressions** | All | Desktop DI (`ValidateScopes`, `ValidateOnBuild`) + full `>= 539` Phase 9 regression suite. |

### Part B — Deferred Future-Capability Tests (NOT Executable in Phase 10 v1)
*Explicitly **DEFERRED** and conditional on a separately designed, Product Owner-approved, and implemented authentication/revocation subsystem:*
1. Cryptographically authenticated operator identity (`AuthenticatedUser` setting `authenticationVerified = true`).
2. Actual human identity continuity across Phase 1 / Phase 2 / Shape B retry.
3. Independent human-identity authorization revocation between original Tx A and retry (or between Phase 1 and Phase 2).
4. Authenticated user session expiry or token invalidation.

---

## 7. Remaining Limitations & Open Risks (Preserved from Revision 11)

1. **Operational Block on Unauthenticated P3 Recovery (`DEC-P10-07.4` Option A):** Because LedgerDesk v1 has no authentication/authorization subsystem and fail-closed authorization is approved, unauthenticated P3 operator-confirmed recovery remains blocked in production until a separately approved and implemented auth subsystem exists.
2. **Non-Durable Continuation Evaluation (`DEC-P10-07.9` Option A — PO-Accepted):** Shape B retry continuation checks are transient; no separate durable audit row records them, and neither `ProvisionRepairAuthorized` nor Registry `Ready` proves that a later continuation check ran.
3. **No Cross-Database SQLite Atomicity:** `company.db` (Tx A) and `registry.db` (Tx B) cannot share a single SQLite transaction; mitigated via `ProvisionRepairAuthorized`, Shape B same-actor retry, and P3-read-only 5-domain Branch 2 reconciliation.
4. **Direct External SQL Mutation of `registry.db`:** External `UPDATE companies SET provisioning_state = 'Ready', is_active = 1` remains outside the SQLite trust boundary even under Path 2A (`INSERT` guard).
5. **Intra-Assembly `internal` Boundary:** Enforced by private non-DI Composition-Root wiring + `ArchitectureBoundaryTests` reflection scan.
6. **Open Deliverables & Statutory Gate:** `TAX-GATE-01` (OPEN) plus the 5 implementation-level deliverables in §2.4 remain pending before implementation/release.

---

## 8. Explicit Authorization Boundary

- **Product Owner architectural and policy decisions:** **APPROVED as listed (§2.1).**
- **Planning specification:** **pending final independent review.**
- **Application implementation:** **NOT AUTHORIZED.**
- **Registry schema migration:** **NOT AUTHORIZED.**
- **Company schema migration:** **NOT AUTHORIZED.**
- **Authentication subsystem implementation:** **NOT AUTHORIZED.**
- **Production-readiness approval:** **NOT GRANTED.**
- **`TAX-GATE-01`:** **OPEN.**

> **Approval of decisions is NOT authorization to start coding.** Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed; Revisions 0 through 11 remain byte-for-byte unchanged; zero builds, tests, migrations, or Git mutations were executed.

