# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 10)

**Document ID:** `PREFLIGHT-P10-REV10`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Implementation, Schema Migration, Auth/Authorization & Production-Readiness Authorization:** **NOT GRANTED** *(All proposed schema, migration, audit, identity/authorization policy, reconciliation, and implementation items require separate explicit Product Owner approval and written authorization.)*
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`, `DEC-P10-07.2`..`DEC-P10-07.8`):** **ALL EXPLICITLY OPEN / NOT APPROVED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Historical Preservation, Verified Baselines & Revision History

### 1.1 Preservation Statement
- Revisions 0 through 9 ([Rev0](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Rev1](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Rev2](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), [Rev3](./Phase10-ReadOnly-Preflight-Plan-Rev3.md), [Rev4](./Phase10-ReadOnly-Preflight-Plan-Rev4.md), [Rev5](./Phase10-ReadOnly-Preflight-Plan-Rev5.md), [Rev6](./Phase10-ReadOnly-Preflight-Plan-Rev6.md), [Rev7](./Phase10-ReadOnly-Preflight-Plan-Rev7.md), [Rev8](./Phase10-ReadOnly-Preflight-Plan-Rev8.md), and [Rev9](./Phase10-ReadOnly-Preflight-Plan-Rev9.md)) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 10 document supersedes Revision 9 solely as the active proposed planning specification resolving the two remaining review findings on retry authorization semantics and the P3-read-only reconciliation boundary.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `876be6c6163481f723a5b558d747e8d36d26071b` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev10.md`) |

### 1.3 Revision History (Changes from Revision 9 to Revision 10)
| Correction | Revision 9 Finding Addressed | Resolution in Revision 10 |
|---|---|---|
| **Correction A — Original Durable Authorization vs. Fresh Retry Eligibility** | Revision 9 required fresh company-targeted confirmation and fresh `IOperatorRecoveryAuthorizationPolicy` evaluation on Shape B retry without clearly distinguishing whether retry constitutes a *new authorization decision* or *continuation eligibility verification* of the original durable `ProvisionRepairAuthorized` decision, risking implying the original audit row recorded a later evaluation. | Explicitly separated all **7 concepts** (original confirmation, original policy evaluation, original durable evidence, retry actor consistency, fresh retry eligibility evaluation, optional fresh confirmation, and Registry activation authorization); compared **Option A (Original Authorization Remains Authoritative — Recommended)** vs. **Option B (Every Retry Requires a New Authorization Decision + New Event)** across all 9 required dimensions; surfaced **`DEC-P10-07.8` (OPEN)**; added the mandatory **5-row Audit Evidence Semantics Table**; locked the updated 10-step Shape B retry sequence, failure/crash rules, and all **12 deterministic tests** (§2.4.1, §5, §6). |
| **Correction B — P3-Read-Only Already-Ready Branch 2 Boundary (After Mandatory P9.4 Recovery)** | Revision 9 described Branch 2 as "strictly read-only" even though Phase 2 runs mandatory P9.4 `RecoverWorkspaceAsync` beforehand, which may legitimately commit Category A mutations. | Qualified Branch 2 explicitly as **strictly P3-read-only after mandatory Category A P9.4 recovery completes** (never globally read-only across the whole Phase 2 call); verified actual `LedgerDesk.Persistence` held-lock read-only session primitives (`SqliteUnitOfWorkFactory.OpenRegistryReadOnlySessionAsync(heldLock)` and `OpenCompanyReadOnlySessionAsync(companyId, heldLock)` using `SqliteOpenMode.ReadOnly`, `Pooling = false`, `PRAGMA query_only = ON`) proving SQLite-enforced read-only Branch 2 execution with zero new packages/schemas and zero `SqliteConnection` leakage into `Application`; locked the 8-step transaction/connection boundary, all 7 failure cases, all **6 cross-check scenarios (A–F)**, and all **12 deterministic tests** (§2.1, §2.4.2, §2.4.3, §6). |

---

## 2. Verified Source Facts, Ownership Design & Hardened P3 Recovery Protocol

### 2.1 Verified Current Application Facts (`C:\LedgerDesk_repo\LedgerDesk` @ `b2fba7a`)
*Every fact below is verified directly against existing source files in `C:\LedgerDesk_repo\LedgerDesk` and is strictly separated from proposed Phase 10 design (§2.2–§6).*

1. **Existing SQLite Read-Only Session Infrastructure (`ISqliteConnectionFactory.cs`, `SqliteConnectionFactory.cs`, `SqliteUnitOfWorkFactory.cs`, `IUnitOfWorkFactory.cs`, `DapperRepositoryHelper.cs`):**
   - `SqliteConnectionFactory.OpenReadOnlyValidatedAsync` (`SqliteConnectionFactory.cs:243-279`) opens SQLite connections with `Mode = SqliteOpenMode.ReadOnly`, `Pooling = false`, `ForeignKeys = true`, and executes `ReadOnlyVerificationPragmas` (`PRAGMA query_only = ON`; never executes `PRAGMA journal_mode = WAL` and never sets `immutable=1`, ensuring accurate reads of uncheckpointed `-wal` frames). Any write statement on such a connection is rejected by SQLite itself (`SQLITE_READONLY`).
   - `SqliteUnitOfWorkFactory` (`SqliteUnitOfWorkFactory.cs:231-262, 310-340`) already exposes **held-lock** read-only session overloads:
     - `OpenRegistryReadOnlySessionAsync(IWorkspaceLockHandle heldWorkspaceLock, CancellationToken)`
     - `OpenCompanyReadOnlySessionAsync(string companyId, IWorkspaceLockHandle heldWorkspaceLock, CancellationToken)`
     - Both validate caller ownership of `heldWorkspaceLock` (rejecting unrecovered abandoned locks), verify schema readiness, open a non-pooled `SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON` connection, and dispose the connection without releasing the caller's lock.
   - `IUnitOfWorkFactory` (`IUnitOfWorkFactory.cs:7-41`) exposes write-capable `CreateRegistryUnitOfWorkAsync` and `CreateCompanyUnitOfWorkAsync` only (`DEC-P9-03` prohibits SQLite types such as `SqliteLockedReadOnlySession` in `LedgerDesk.Application`).
   - `DapperRepositoryHelper.ExecuteReadOnlyAsync` (`DapperRepositoryHelper.cs:57-82`) calls `OpenCompanyReadOnlySessionAsync(companyId)` (which acquires its **own** lock); therefore, code running under an already-held `IWorkspaceLockHandle` (`lock #2`) MUST NOT call standalone lock-acquiring repository reads (which would self-contend/timeout) and instead MUST execute read-only queries via the held-lock `Open*ReadOnlySessionAsync(heldWorkspaceLock)` overloads inside `LedgerDesk.DataAccess`.
2. **Audit Schema, Append-Only Triggers & Repository (`company-schema.sql`, `IAuditLogRepository.cs`, `AuditLogRepository.cs`):**
   - `audit_logs` (`company-schema.sql:207-231`) enforces strict immutability via `trg_audit_logs_append_only_update` and `trg_audit_logs_append_only_delete` (`AUDIT_IMMUTABLE`).
   - `AuditLogRepository.AppendAsync` (`AuditLogRepository.cs:71-92`) requires an active `BEGIN IMMEDIATE` `IUnitOfWork` transaction (`requireActiveTransaction: true`) and executes strictly `INSERT INTO audit_logs`.
3. **Existing P9.4 Recovery & Registry Contracts (`WorkspaceRecoveryService.cs`, `WorkspaceOperationsJournal.cs`, `registry-schema.sql`, `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `ICompanyProfileRepository.cs`):**
   - `WorkspaceRecoveryService.RecoverWorkspaceAsync(IWorkspaceLockHandle, CancellationToken)` (`L100-177`) checks `registry.db` integrity read-only first (`REGISTRY_CORRUPT` fails closed without acknowledging abandoned lock), commits each `workspace_operations_log` transition in its own `BEGIN IMMEDIATE` transaction (`WorkspaceOperationsJournal.cs:615-751, 1047`), closes its Registry connection before returning, never mutates `companies` directly, writes **zero** rows to `company.db` `audit_logs`, and may restore `.pre-restore` or execute forward company migrations (`L748-750`) during `Restore` recovery.
   - `companies` (`registry-schema.sql:62-91`) enforces immutable `company_id`, `database_path`, and `created_at`; `ICompanyRegistryRepository` is currently read-only (`IsRegistryInitializedAsync`, `GetRegisteredCompanyCountAsync`); `provisioning_state` does not exist yet in Registry v1.
4. **Verified Absence of Authentication & Authorization Subsystems (`src/` & schemas):**
   - Zero authentication, user/session, role, permission, or Windows-identity abstractions exist anywhere in `src/` or schemas; only nullable plain-text `audit_logs.operator_id` and `stock_adjustments.operator_id` exist.
5. **Preserved Verified Facts (Rev 2–9):**
   - `FinancialYearStatus` (`Open = 0`, `Locked = 1`); `DocumentSeriesType` (`10`), `DocumentSeriesResetPolicy` (`2`), `CompanySettingValueType` (`4`), `WorkspaceOperationType` (`2`); `60/60` `CHECK IN` drift guard; `30`-table `company-schema.sql`; `<InternalsVisibleTo>` precedent; 7-project acyclic DAG; `4` existing Phase 9 test files with raw `INSERT INTO companies`; `AuditPayloadSerializer` proposed in `P10.1a`.

---

### 2.2 Preserved Provisioning Ownership, Recovery Classification, Lock Lifetimes & Commitment Boundaries (Rev 5–9)
- Separate SQLite files (`registry.db` and `Companies/<uuid>/company.db`, `ATTACH` prohibited) cannot share one atomic SQLite transaction; automatic recovery NEVER treats `is_active = 0` as incomplete provisioning.
- **`DEC-P10-07` (OPEN):** Option A *(Recommended — Registry Migration `0002` adds `companies.provisioning_state`)* vs. Option B (Registry v1) vs. Option C (`workspace_operations_log`, not recommended); **`DEC-P10-07.2` (OPEN):** Option 3 *(Recommended — No Durable Commitment)* vs. Option 1 vs. Option 2; **`DEC-P10-07.3` (OPEN):** Path 2A (`29` files) vs. Path 2B (`25` files); direct external SQL `UPDATE companies SET provisioning_state = 'Ready', is_active = 1` remains outside the SQLite trust boundary.
- **Application-Level Ownership Boundary:** Public `ICompanyRegistryRepository` exposes read & `Ready`-company lifecycle ONLY; `internal interface ICompanyProvisioningRegistryStore` (`Application`) + `internal sealed class CompanyProvisioningRegistryStore` (`DataAccess`) are wired privately inside `ServiceCollectionExtensions` factory lambda for `ICompanyProvisioningService`, NEVER registered in `IServiceCollection`, and enforced by `ArchitectureBoundaryTests`.
- **Preserved P3 Safeguards:** Truthful `ProvisionRepairAuthorized` event (`DEC-P10-07.5` OPEN, recommending NO `ProvisionRepairCompleted`); separate Phase 1 (`lock #1`) & Phase 2 (`lock #2`) lock lifetimes; actor-neutral Phase 1 (`OriginalSeedReviewFingerprint` is strictly a change-detection token, never an identity/auth credential); `DEC-P10-07.4` OPEN (Option A fail-closed default vs. Option B PO-accepted single-machine unauthenticated limitation); `DEC-P10-07.6` OPEN (Option A same-actor & identity-source match on Shape B retry); `DEC-P10-07.7` OPEN (Option A 5-domain already-Ready reconciliation); exhaustive 30-table `S0`/`S1`/`S2` & 16-point Shape B contracts.

---

### 2.3 Revision 10 Hardening — Retry Authorization Semantics & P3-Read-Only Branch 2 Boundary

#### 2.3.1 Correction A — Original Durable Authorization vs. Fresh Retry Eligibility (`DEC-P10-07.8` — NEW OPEN DECISION)

##### A. Seven Distinct Concepts (Never Conflated)
| # | Concept | Exact Role & Lifecycle Meaning |
|---|---|---|
| **1** | **Original Operator Confirmation** | Explicit company-targeted confirmation (`ConfirmActivation == true && ConfirmedCompanyId == CompanyId`) + normalized `Reason` supplied during the original Shape A attempt. |
| **2** | **Original Authorization Policy Evaluation** | `IOperatorRecoveryAuthorizationPolicy` evaluation that executed and passed during the original Shape A attempt before `company.db` Tx A committed. |
| **3** | **Original Durable Authorization Evidence** | The immutable `ProvisionRepairAuthorized` row in `company.db` `audit_logs` (`AUDIT_IMMUTABLE`), proving (1) and (2) passed at original Tx A commit time — **never** claiming to record any later retry evaluation or confirmation. |
| **4** | **Retry Actor Consistency** | Syntactic & attribution check on Shape B retry verifying that retry `ActorId` (trimmed/NFC `Ordinal`) and `IdentitySource` match the original `ProvisionRepairAuthorized` row (`DEC-P10-07.6` Option A) — **never** proof of the same physical human when `SelfAttested`. |
| **5** | **Fresh Retry Eligibility Evaluation** | Live `IOperatorRecoveryAuthorizationPolicy` continuation check on Shape B retry determining whether the **original** authorization remains valid and usable under current policy (actor still eligible, not revoked under any future auth subsystem, policy configuration still permits the recorded mechanism/source) — **NOT** a new human approval. |
| **6** | **Fresh Retry Confirmation *(Only If Required)*** | A second explicit operator confirmation supplied on retry; **NOT** required under recommended Option A unless product policy explicitly selects Option B (new decision per retry). |
| **7** | **Registry Activation Authorization** | Combined satisfaction of durable `ProvisionRepairAuthorized` + intact 30-table `OriginalSeedManifest`/Shape B invariants + passing retry eligibility check authorizing Registry Tx B (`Provisioning -> Ready`). |

*Non-Conflation Rule:* A policy re-evaluation on retry is NEVER conflated with a new human approval, and the original immutable `ProvisionRepairAuthorized` audit row NEVER implies that a later retry evaluation or confirmation was recorded inside it.

##### B. Policy Comparison: Option A (Recommended) vs. Option B
| Dimension | **Option A — Original Authorization Remains Authoritative *(RECOMMENDED DEFAULT)*** | **Option B — Every Retry Requires a New Authorization Decision** |
|---|---|---|
| **Semantic Meaning of Retry** | Continuation of the original durably recorded `ProvisionRepairAuthorized` decision after live policy re-verification confirms it remains valid and eligible. | A brand-new operator confirmation and brand-new authorization decision executed on retry. |
| **Second Confirmation** | **Not required** on retry unless product policy explicitly mandates one; avoids falsely implying the original audit row recorded a second confirmation. | **Mandatory** on every retry; explicitly represents a new human approval to resume activation. |
| **Audit Event Impact** | **Zero new audit events** on retry; `company.db` remains clean Shape B (`1` `ProvisionSeeded` + `1` `ProvisionRepairAuthorized`). | Original row stays strictly immutable (`AUDIT_IMMUTABLE`); requires a **new append-only event** (e.g., `ProvisionRepairRetryAuthorized` — requires explicit PO approval) committed in `company.db` Tx A2 *before* Registry Tx B, recording original event ID/actor/source AND retry actor/source/auth/reason/timestamp. |
| **Audit Truthfulness** | **Exact:** original row proves original confirmation + policy approval; live continuation check proves current policy still accepts that decision; zero implied phantom evidence. | Truthful **only if** the new append-only event is committed before Tx B (introduces Shape B2). |
| **Original Authorization Preservation** | 100% preserved and immutable. | 100% preserved and immutable. |
| **Retry Idempotency** | **Strictly idempotent:** repeated retries after further crashes insert zero duplicate events. | **Complex:** introduces Shape B2 (`1` seed + `1` original auth + `1` retry auth); requires retry-chain cap / Shape B2 deduplication rules to prevent unbounded duplicate retry events across repeated crashes. |
| **Revocation & Policy Changes** | **Fully honored:** live continuation check evaluates whether original authorization is still valid, actor remains eligible, authorization was revoked (in future auth), or policy config changed (e.g., `DEC-P10-07.4` switched to fail-closed Option A); if rejected -> fails closed before Registry Tx B. | Fully honored via new authorization evaluation before Tx A2 and Tx B. |
| **Offline Single-Machine Identity Limitations** | Honestly distinguishes policy evaluation over recorded `SelfAttested` metadata (e.g., checking policy still permits `SingleMachineUnauthenticatedExplicitConfirmation`) from authenticated user revocation (which does not exist in v1). | Same v1 unauthenticated limitation; adds extra event complexity without adding cryptographic human identity. |
| **Crash Recovery** | Simplest (no new Tx A2 crash window; Shape B -> Branch 1 Tx B or Branch 2 reconciliation). | Adds a new crash window after Tx A2 commit before Tx B; requires exhaustive Shape B2 validation. |
| **Implementation Complexity & Test Burden** | **Lowest** (`0` new event types, `0` new shapes, `0` new files; clean `12` tests). | **High** (new event schema, Tx A2 path, Shape B2 validator, duplicate-cap rules, expanded crash matrix; requires explicit PO approval). |

- **Recommendation (`DEC-P10-07.8` — OPEN):** **Option A (Original Authorization Remains Authoritative)** is recommended because it is 100% audit-truthful, honors revocation and policy configuration changes live before Registry activation, keeps Shape B strictly idempotent with zero new audit event types or crash windows, and cleanly separates original authorization evidence from live continuation eligibility. Option B (`ProvisionRepairRetryAuthorized` / Shape B2) must NOT be introduced without explicit Product Owner approval.

##### C. Exact Audit Evidence Meaning & Limitations Table
| Evidence | When Created | What It Proves | What It Does Not Prove |
|---|---|---|---|
| **Original `ProvisionRepairAuthorized`** | Original Shape A `company.db` Tx A | Original P3 eligibility, company-targeted confirmation, and configured policy decision passed at original Tx A commit time | Later retry confirmation or current policy eligibility at a later retry time |
| **Shape B actor comparison** | Shape B retry (Branch 1 or Branch 2) | Recorded `operator_id` and `actorIdentitySource` match the retry caller's actor fields under `DEC-P10-07.6` Option A | That the same physical human is present (especially for `SelfAttested` or `WindowsProcessIdentity`) |
| **Fresh policy evaluation (continuation eligibility)** | Shape B retry (Branch 1 or Branch 2) | Current configured `IOperatorRecoveryAuthorizationPolicy` accepts or rejects continuing the original authorization (including policy config changes or future revocation) | Authenticated user identity unless a real PO-approved authentication subsystem exists |
| **Fresh confirmation *(if required under Option B)*** | Option B retry only *(not required under Option A)* | A new explicit company-targeted confirmation was supplied on retry (and durably recorded only if a separate Option B retry event is committed) | That the original `ProvisionRepairAuthorized` event recorded the later confirmation |
| **Registry `Ready` state (`provisioning_state = 'Ready', is_active = 1`)** | Registry Tx B | Registry activation state was durably committed | Complete P3 audit correctness, seed integrity, or authorization validity by itself |

##### D. Updated 10-Step Shape B Retry Sequence (Under Recommended Option A + `DEC-P10-07.6` Option A)
1. Acquire fresh exclusive workspace lock (`lock #2`).
2. Complete mandatory Category A P9.4 recovery (`IWorkspaceRecoveryService.RecoverWorkspaceAsync(lock #2, ct)`).
3. Inspect Registry state and zero active/deferred conflicting P9.4 ops for `companyId`; branch explicitly into **Branch 1 (`Provisioning`, `is_active = 0`)** or **Branch 2 (`Ready`, `is_active = 1`)**.
4. Revalidate company schema (`v2`), SQLite integrity/FK checks, complete 30-table `OriginalSeedManifest`, and `OriginalSeedReviewFingerprint`.
5. Exhaustively validate the existing immutable `ProvisionRepairAuthorized` row against all 16 Shape B invariants.
6. Enforce `DEC-P10-07.6` Option A actor consistency (`ActorId` exact `Ordinal` match after trim+NFC AND `IdentitySource` exact enum match); fail closed (`P3_SHAPE_B_ACTOR_MISMATCH`) on mismatch.
7. Execute **fresh continuation eligibility evaluation** via `IOperatorRecoveryAuthorizationPolicy` verifying whether the original authorization remains valid, actor remains eligible, no revocation occurred (in future auth), and current policy configuration still accepts the recorded authorization mechanism/source; fail closed (`P3_CONTINUATION_POLICY_REJECTED`) if rejected.
8. Do **NOT** present the retry as a new authorization decision, do **NOT** require a second confirmation unless product policy explicitly mandates Option B, and insert **zero** duplicate audit rows.
9. **Branch 1 (`Provisioning`, `is_active = 0`):** Close `company.db` read-only/verification handle, open Registry Tx B (`CreateRegistryUnitOfWorkAsync(lock #2)`), execute guarded `Provisioning -> Ready`, commit Tx B, and read-back verify.
10. **Branch 2 (`Ready`, `is_active = 1`):** Execute strictly P3-read-only 5-domain reconciliation (§2.3.2) with zero writes and return `ReconciledAlreadyReady` or explicit manual-investigation fail-closed outcome.

##### E. Failure & Crash Behavior Rules
- Original `ProvisionRepairAuthorized` row remains strictly immutable (`AUDIT_IMMUTABLE`).
- Failed continuation policy evaluation or failed actor comparison **blocks Registry activation** (zero Category B writes).
- Retry inserts **zero** audit events under Option A (no event is ever fabricated to make a failed retry appear successful).
- Crash after original Tx A commit remains safely recoverable via Branch 1 Shape B retry; crash after Registry Tx B commit enters Branch 2 reconciliation.

---

#### 2.3.2 Correction B — Precise P3-Read-Only Already-Ready Branch 2 Boundary (After Mandatory P9.4 Recovery)

##### A. Explicit Category A vs. Category B Boundary
*Precision Rule:* Phase 2 is **NOT** globally read-only because Step 2 runs mandatory P9.4 recovery first. Rather, **P3 Branch 2 reconciliation itself is strictly P3-read-only AFTER Category A mandatory P9.4 recovery completes cleanly.**

- **Category A — Mandatory P9.4 Workspace Recovery (Pre-Branch 2, Existing P9.4 Contract):**
  - Runs at Step 2 (`IWorkspaceRecoveryService.RecoverWorkspaceAsync(lock #2, ct)`).
  - Source-verified (`WorkspaceRecoveryService.cs:100-855`, `WorkspaceOperationsJournal.cs:615-751`): may commit legitimate per-operation `BEGIN IMMEDIATE` transitions to `registry.db` `workspace_operations_log`, may restore `.pre-restore` or execute pending forward company schema migrations (`L748-750`) or clean `.staging`/`.pre-restore`/`.quarantine`; writes **zero** rows to `company.db` `audit_logs` and never mutates `companies` directly; closes its Registry connection before returning.
  - Preserves all existing P9.4 crash-recovery guarantees and is **NEVER rolled back** merely because subsequent P3 Branch 2 verification fails.
- **Category B — P3 Branch 2 Already-Ready Reconciliation (Strictly P3-Read-Only):**
  - Entered **only after** Category A completes cleanly (`RegistryWasInitialized == true`, `!WasAbandoned || IsAbandonedRecoveryCompleted`, `HasManualRecoveryRequired == false`, zero active/deferred ops on `companyId`).
  - Revalidates Registry & company DB state, runs all 5 verification domains (Registry identity, Company DB identity/integrity, 30-table `OriginalSeedManifest` + fingerprint, 16-point Shape B `ProvisionRepairAuthorized` + actor consistency, Operational consistency) plus Correction A continuation eligibility evaluation, and returns `ReconciledAlreadyReady` or explicit `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED` / fail-closed outcome.
  - **Hard Zero-Write Guarantees Inside Branch 2:**
    - Zero P3-specific audit inserts (`audit_logs`).
    - Zero P3-specific Registry writes (`companies` / `workspace_operations_log`).
    - Zero P3-specific company database writes.
    - Zero `Provisioning -> Ready` activation transitions.
    - Zero historical audit updates or deletes.
    - Zero automatic `Ready -> Provisioning` rollbacks.

##### B. Exact 8-Step Transaction & Connection Boundary + SQLite Read-Only Enforcement
1. **Step 1 — Phase 2 Lock Acquisition:** Acquire fresh exclusive `IWorkspaceLockHandle` (`lock #2`).
2. **Step 2 — Mandatory Category A P9.4 Recovery:** Invoke `IWorkspaceRecoveryService.RecoverWorkspaceAsync(lock #2, ct)`.
3. **Step 3 — Completion of All Category A Operations:** Confirm `RecoverWorkspaceAsync` returned without error (its internal Registry write connection is already closed), `RegistryWasInitialized == true`, `!lock #2.WasAbandoned || lock #2.IsAbandonedRecoveryCompleted`, and `HasManualRecoveryRequired == false`.
4. **Step 4 — Revalidation of Registry & Active Operations (Read-Only):** Open a held-lock read-only Registry session via existing `SqliteUnitOfWorkFactory.OpenRegistryReadOnlySessionAsync(lock #2, ct)` (`SqliteOpenMode.ReadOnly`, `Pooling = false`, `PRAGMA query_only = ON`) inside internal `LedgerDesk.DataAccess` store methods to verify zero active/deferred ops for `companyId` and inspect the `companies` row. If `(Ready, is_active = 1)` -> enter **Branch 2**.
5. **Step 5 — Entry into P3-Read-Only Branch 2 Boundary:** Branch 2 NEVER calls `IUnitOfWorkFactory.CreateRegistryUnitOfWorkAsync` or `CreateCompanyUnitOfWorkAsync` (zero write UoWs opened). All Registry and company DB reads flow exclusively through held-lock read-only sessions (`SqliteUnitOfWorkFactory.OpenRegistryReadOnlySessionAsync(lock #2)` and `OpenCompanyReadOnlySessionAsync(companyId, lock #2)` inside `LedgerDesk.DataAccess`, plus read-only `InspectCompanySchemaAsync` and `PRAGMA integrity_check` / `PRAGMA foreign_key_check` on `SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON` connections).
   - *Architectural Enforcement (Zero New Packages / Zero Schema Changes / `DEC-P9-03` Compliant):* Because `SqliteConnectionFactory.OpenReadOnlyValidatedAsync` (`SqliteConnectionFactory.cs:243-279`) enforces both OS/driver `SqliteOpenMode.ReadOnly` AND `PRAGMA query_only = ON`, **SQLite itself physically blocks any accidental write (`SQLITE_READONLY`)** throughout Branch 2, while keeping `SqliteLockedReadOnlySession` strictly inside `LedgerDesk.DataAccess` (zero SQLite types leaked to `LedgerDesk.Application`, zero self-deadlock from standalone lock-acquiring reads).
6. **Step 6 — Completion of All Five Verification Domains + Continuation Policy Check:** Verify Domains 1–5, Shape B actor consistency, and Correction A continuation eligibility inside the read-only boundary, disposing all read-only sessions deterministically (`await using`).
7. **Step 7 — Return Deterministic Outcome:** Return `ReconciledAlreadyReady` (if all checks pass) or explicit fail-closed / `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED` (zero compensating P3 writes).
8. **Step 8 — Lock Release:** Close any remaining read-only connection first, then deterministically release `lock #2`.

##### C. Exact Failure Semantics Around the Category A / Branch 2 Boundary
| Failure Condition | Exact Deterministic Outcome |
|---|---|
| **P9.4 recovery fails (`REGISTRY_CORRUPT`, exception, unacknowledged abandoned lock, `ManualRecoveryRequired`)** | Blocks entry into Branch 2 completely; fails closed; zero P3 reads/writes. |
| **P9.4 recovery completes (with or without Category A mutations), then Branch 2 verification fails** | **Preserve all valid Category A P9.4 mutations intact (NEVER roll back)**; return explicit P3 fail-closed / manual-investigation result; zero P3 writes. |
| **Registry state changes between recovery and Branch 2 verification** | Detected at Step 4/6 revalidation (e.g., `Ready, is_active = 0`, missing row, `company_name` mismatch, or unexpected state) -> fails closed; zero P3 writes. |
| **Company DB is replaced or modified before Branch 2 verification** | Detected by Domain 2 (integrity/FK/schema/profile) and Domain 3 (`OriginalSeedManifest` + `OriginalSeedReviewFingerprint` mismatch) -> fails closed; zero P3 writes. |
| **Conflicting active/deferred workspace operation appears** | Detected at Step 4 / Domain 5 -> fails closed; zero P3 writes. |
| **Required `ProvisionRepairAuthorized` audit event is missing (Shape A) or malformed** | Detected at Domain 4 -> returns explicit `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`; zero rollback, zero fabricated audit row, zero compensating writes. |

---

#### 2.3.3 Cross-Check Interaction Analysis (Scenarios A–F)

| Scenario | End-to-End Deterministic Behavior |
|---|---|
| **Scenario A — Shape B Retry With Original Authorization Still Valid** | Original `ProvisionRepairAuthorized` exists -> same actor & identity source retry -> Category A P9.4 recovery succeeds -> Branch 1 validates 30-table `OriginalSeedManifest`, fingerprint, and 16-point Shape B -> live `IOperatorRecoveryAuthorizationPolicy` continuation check accepts -> zero duplicate audit event, zero false claim that original event recorded the retry -> guarded Registry Tx B commits `(Ready, 1)` -> read-back confirms success. |
| **Scenario B — Original Authorization No Longer Valid** | Original `ProvisionRepairAuthorized` exists -> live continuation check rejects (policy config changed or future revocation) -> Registry Tx B is **blocked** -> original audit event stays strictly immutable -> zero fabricated events; any new authorization event would require explicit PO approval under Option B. |
| **Scenario C — Crash After Original Tx A Commit** | `company.db` holds valid Shape B; Registry stays `(Provisioning, 0)` -> retry acquires fresh `lock #2`, runs Category A recovery, validates original Shape B evidence without inserting a duplicate, applies approved Option A continuation policy deterministically, and completes Registry Tx B. |
| **Scenario D — Registry Already Ready (Post-Tx-B Crash)** | Mandatory Category A P9.4 recovery runs first and any valid Category A mutations are preserved -> Step 4 detects `(Ready, 1)` -> enters strictly P3-read-only Branch 2 (`SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON`) -> all 5 domains + Shape B actor check + continuation policy pass -> zero P3 writes -> returns `ReconciledAlreadyReady`. |
| **Scenario E — Category A Recovery Succeeds, Branch 2 Fails** | Step 2 commits valid Category A P9.4 recovery -> Branch 2 fails one or more checks -> **valid Category A mutations remain preserved intact (NEVER rolled back)** -> returns explicit P3 failure / `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED` -> zero P3-specific mutations. |
| **Scenario F — Already-Ready State Lacks Valid Authorization Evidence** | Registry is `(Ready, 1)` while `company.db` has Shape A, malformed Shape B, or unexpected audit -> Branch 2 Domain 4 fails closed -> zero `Ready -> Provisioning` rollback, zero fabricated `ProvisionRepairAuthorized` row -> returns `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`. |

---

## 3. Milestone Dependencies, Execution Order & `P10.1a`–`P10.1c` Scope (Preserved from Rev 2–9)

- **Mandatory Technical DAG:** `P10.1a` depends only on Phase 9 (`b2fba7a`); `P10.1b`, `P10.1c`, and `P10.1d` each depend on `P10.1a` (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and Phase 9 repos; `P10.2` depends on `P10.1b` + `P10.1c` + `P10.1d`; `P10.3` depends on `P10.1a`; `P10.4` depends on `P10.1c` + `P10.2` + `P10.3`; `P10.5` depends on `P10.1c` + `P10.2` + `P10.4`; `P10.6` depends on `P10.1a`–`P10.5`.
- **Recommended Sequential Execution Order (`DEC-P10-01` Option A):** `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`.
- **`P10.1a` (`8` files):** `ApplicationExceptions`, `AuditPayloadSerializer` (`net10.0` BCL only, recursive `Ordinal` sorting, duplicate-key rejection, pure `UInt128`/`decimal.GetBits` + unified RFC 8259 `JsonElement` numeric normalization with `effectiveExponent = explicitExponent - fractionalDigitCount`, `|explicitExponent| <= 1_000`, `10e-29 == 1e-28`, zero `float`/`double`), `CompanySettingRedactionPolicy`, `CompanySettingsService` (`PO-2`), Desktop DI & tests.
- **`P10.1b` (`7` files):** `FinancialYearService` (`FinancialYearStatus.Open`/`Locked` only, 7-table `FinancialYearActivitySummaryRecord`, audited `LockAsync`/`ReopenAsync`).
- **`P10.1c` (`5` files under Option A):** `DocumentSeriesService` (FY-locked guard on all 6 lifecycle mutations + transactional `IUnitOfWork` allocation overloads).

---

## 4. Recounted Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

Under the recommended Option A policies (`DEC-P10-07.5`–`DEC-P10-07.8`), both Revision 10 corrections fit cleanly inside the existing Revision 9 `P10.1d` files (`ICompanyProvisioningRegistryStore.cs`, `CompanyProvisioningRegistryStore.cs`, `OperatorRecoveryIdentityPolicy.cs`, `ICompanyProvisioningService.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs`) using existing `SqliteUnitOfWorkFactory.Open*ReadOnlySessionAsync(heldWorkspaceLock)` overloads — **zero additional files, zero new packages, zero schema changes**:

- **`P10.1a`:** **`8` files** (`2` Modified + `6` New) — unchanged from Rev 9.
- **`P10.1b`:** **`7` files** (`4` Modified + `3` New) — unchanged from Rev 9.
- **`P10.1c` (`DEC-P10-06` Option A):** **`5` files** (`2` Modified + `3` New) — unchanged from Rev 9.
- **`P10.1d`:**
  - **Base `P10.1d` (`DEC-P10-07` Option B — Registry v1 unchanged):** Exact **`17` files** (`8` Modified + `9` New) — unchanged from Rev 9:
    - *Modified (`8`):* `LedgerDesk.Application.csproj`, `LedgerDesk.DataAccess.csproj`, `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `DapperRepositoryHelper.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`, `ArchitectureBoundaryTests.cs`.
    - *New (`9`):* `ICompanyProvisioningRegistryStore.cs`, `CompanyProvisioningRegistryStore.cs`, `OperatorRecoveryIdentityPolicy.cs`, `CompanyIdValidator.cs`, `SystemChartOfAccountsManifest.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs`.
  - **Under `DEC-P10-07` Option A + Insert Path 2B (`+8` core migration/enum files):** Exact **`25` files** (`14` Modified + `11` New) — unchanged from Rev 9.
  - **Under `DEC-P10-07` Option A + Insert Path 2A (`+8` core migration/enum files + `+4` Phase 9 test-fixture updates):** Exact **`29` files** (`18` Modified + `11` New) — unchanged from Rev 9.
  - *Note:* All existing P9.4 files (`WorkspaceRecoveryService.cs`, `WorkspaceOperationsJournal.cs`, `WorkspaceBackupContracts.cs`, `SqliteConnectionFactory.cs`, `SqliteUnitOfWorkFactory.cs`, and all P9.4 tests) remain **strictly excluded**.

---

## 5. Product Owner Decisions (ALL EXPLICITLY OPEN / NOT APPROVED)

- **`DEC-P10-01` (OPEN):** Milestone split & execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d` Option A recommended).
- **`DEC-P10-02` (OPEN):** Extend `ICompanyRegistryRepository` (Option A recommended, keeping transition methods strictly on internal `ICompanyProvisioningRegistryStore`) vs. separate read/write repos (Option B).
- **`DEC-P10-03` (OPEN):** Wiring `LedgerDesk.Calculations` engines (`ApplicationCalculationEngines` facade Option A recommended).
- **`DEC-P10-04` (OPEN):** `company_settings` redaction policy (Option A fail-closed default-redact + allowlist + denylist + `IsSensitive` recommended).
- **`DEC-P10-05` (OPEN):** Financial-year lock with unposted drafts (Option A fail-closed block recommended).
- **`DEC-P10-06` (OPEN):** `document_series` locked-FY enforcement (Option A `DocumentSeriesService` recommended vs. Option B Migration `0003`).
- **`DEC-P10-07` (OPEN):** Incomplete company provisioning representation & proposed Registry Migration `0002` (Option A recommended vs. Option B Registry v1 vs. Option C `workspace_operations_log`):
  - **`DEC-P10-07.2` (OPEN — Commitment Strategy):** Option 3 *(Recommended — No Durable Commitment)* vs. Option 1 vs. Option 2.
  - **`DEC-P10-07.3` (OPEN — SQLite Insert Guard):** Path 2A (`29` files) vs. Path 2B (`25` files).
  - **`DEC-P10-07.4` (OPEN — P3 Operator Identity & Authorization Policy):** Option A *(Recommended Safer Default — Fail-Closed)* vs. Option B (PO-accepted single-machine unauthenticated limitation); Phase 1 actor-neutral Option A recommended.
  - **`DEC-P10-07.5` (OPEN — Optional Activation-Completion Audit Event):** Option A *(Recommended — No `ProvisionRepairCompleted`)* vs. Option B (Tx C completion event).
  - **`DEC-P10-07.6` (OPEN — Shape B Retry Actor-Consistency Policy):** Option A *(Recommended Default — Same-Actor & Identity-Source Match Required)* vs. Option B (`ProvisionRepairRetryAuthorized`) vs. Option C (`ProvisionRepairAuthorizationCancelled`).
  - **`DEC-P10-07.7` (OPEN — Already-Ready Registry Reconciliation Policy):** Option A *(Recommended — P3-read-only `ReconciledAlreadyReady` ONLY after all 5 verification domains + valid Shape B + actor policy + continuation eligibility pass)* vs. Option B (always escalate already-Ready to manual investigation).
  - **`DEC-P10-07.8` (NEW — OPEN — Original Authorization vs. Fresh Retry Semantics, §2.3.1):** Option A *(Recommended Default — Original `ProvisionRepairAuthorized` remains authoritative; retry evaluates live continuation eligibility with zero duplicate audit event and no second confirmation unless explicitly required)* vs. Option B (every retry requires a new confirmation + new append-only `ProvisionRepairRetryAuthorized` event / Shape B2).
- **`DEC-P10-08` (OPEN):** `document_series` lifecycle audit logging (Option A all 6 admin mutations recommended).
- **`TAX-GATE-01` (OPEN):** Mandatory external statutory compliance gate before production release.

---

## 6. Complete Deterministic Test Matrices (Updated for Revision 10 Corrections A & B)

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1–4. Canonical Numeric/JSON, Audited Settings, FY Governance & Document-Series Governance** | `P10.1a`–`P10.1c` | Preserved in full from Rev 6–9. |
| **5. Preserved `P10.1d` Core Suites (`124` Tests from Rev 6–9)** | `P10.1d` | Application Ownership (`13`), Direct SQL (`10`), Manifest Reconstruction (`20`), Shape A/B Fingerprint (`17`), Lock Lifetimes (`14`), Phase 1/2 Actor & Auth (`12`), Mandatory P9.4 vs. P3 (`10`), Shape B Actor Consistency (`12`), Already-Ready Independent Verification (`16`). |
| **6. Original Authorization vs. Fresh Retry Eligibility (`12` Tests — Rev 10 Correction A)** | `P10.1d` | **(1)** Original `ProvisionRepairAuthorized` records the original policy result & timestamp; **(2)** Shape B retry never falsely claims the original event recorded a later policy evaluation; **(3)** Same actor & identity source validated cleanly; **(4)** Different actor or source fails closed (`P3_SHAPE_B_ACTOR_MISMATCH`); **(5)** Current policy rejects continuation after revocation or relevant policy configuration change (`P3_CONTINUATION_POLICY_REJECTED`); **(6)** Current policy accepts continuation only when all original evidence remains valid; **(7)** No second confirmation is required under Option A unless explicitly configured by product policy; **(8)** Option B (if ever enabled/tested as an alternative) immutably records new authorization evidence without mutating the original row; **(9)** Original `ProvisionRepairAuthorized` audit row is never modified (`AUDIT_IMMUTABLE`); **(10)** Repeated crash & retry cycles remain strictly idempotent (zero duplicate rows); **(11)** Zero Registry activation occurs after failed continuation policy evaluation; **(12)** `SelfAttested` labels are never represented as proof of the same physical human. |
| **7. P3-Read-Only Already-Ready Branch 2 Boundary (`12` Tests — Rev 10 Correction B)** | `P10.1d` | **(1)** Mandatory P9.4 `RecoverWorkspaceAsync` performs legitimate Category A mutations before Branch 2 enters; **(2)** Category A mutations remain completely intact (never rolled back) after Branch 2 P3 verification fails; **(3)** Branch 2 performs zero P3-specific audit writes; **(4)** Branch 2 performs zero P3-specific Registry writes; **(5)** Branch 2 performs zero P3-specific company DB writes (enforced by `SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON`); **(6)** Branch 2 never executes `Provisioning -> Ready` transition; **(7)** Branch 2 never executes `Ready -> Provisioning` rollback; **(8)** Branch 2 never rewrites historical `audit_logs` records; **(9)** Failed 5-domain verification returns explicit fail-closed / `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`; **(10)** Registry or company DB change between recovery and Branch 2 verification is detected and rejected; **(11)** Read-only reconciliation deterministically closes all SQLite connections before releasing `lock #2`; **(12)** Category A recovery failure (`REGISTRY_CORRUPT` / `ManualRecoveryRequired` / exception) prevents entry into Branch 2 completely. |
| **8. Cross-Scenario A–F End-to-End & Phase 9 Regressions (`20` P3 + `539` Regression Tests)** | `P10.1d` / All | Scenarios A–F end-to-end deterministic tests + Desktop DI (`ValidateScopes`, `ValidateOnBuild`) + full `>= 539` Phase 9 regression suite. |

---

## 7. Remaining Limitations & Unresolved Questions

1. **No authenticated user/operator subsystem exists in LedgerDesk v1** (`DEC-P10-07.4` OPEN; offline v1 continuation checks evaluate policy configuration/recorded metadata, NOT cryptographic user revocation; matching `SelfAttested` labels never prove the same human).
2. **No cross-database atomicity** between `company.db` (Tx A `ProvisionRepairAuthorized`) and `registry.db` (Tx B `Provisioning -> Ready`), mitigated via truthful event naming, Option A continuation retry (`DEC-P10-07.6`, `DEC-P10-07.8`), and SQLite-enforced P3-read-only 5-domain Branch 2 reconciliation (`DEC-P10-07.7`).
3. **Direct external SQL mutation of `registry.db`** (`UPDATE companies SET provisioning_state = 'Ready', is_active = 1`) remains outside the supported SQLite trust boundary.
4. **Intra-assembly `internal` boundary** in `LedgerDesk.Application` relies on private non-DI Composition-Root wiring + `ArchitectureBoundaryTests` reflection scan.
5. **Open PO decisions & preflight deliverables:** `DEC-P10-01`..`DEC-P10-08` (including `DEC-P10-07.2`..`DEC-P10-07.8`), Phase 1 actor-neutral Option A confirmation, `P10.1a` initial safe-key allowlist, `P10.1d` `SystemChartOfAccountsManifest` & default series prefix policy, and **`TAX-GATE-01`** all remain **OPEN**.

---

## 8. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- **Schema / Migration Authorization:** **NOT GRANTED.**
- **Authentication / Authorization Subsystem Implementation:** **NOT AUTHORIZED.**
- **Production-Readiness Approval:** **NOT GRANTED.**
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revisions 0 through 9 and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- No builds or tests were executed, and zero Git state was mutated in either repository.
- No implementation may begin until independent review completes, the Product Owner resolves the open decisions, and explicit written authorization is granted.

