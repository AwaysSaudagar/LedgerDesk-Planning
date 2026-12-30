# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 8)

**Document ID:** `PREFLIGHT-P10-REV8`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Implementation, Schema Migration & Auth/Authorization Authorization:** **NOT GRANTED** *(All proposed schema, migration, audit, identity/authorization policy, and implementation items require separate explicit Product Owner approval and written authorization.)*
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`, `DEC-P10-07.2`, `DEC-P10-07.3`, `DEC-P10-07.4`, `DEC-P10-07.5`):** **ALL EXPLICITLY OPEN / NOT APPROVED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Historical Preservation, Verified Baselines & Revision History

### 1.1 Preservation Statement
- Revisions 0 through 7 ([Rev0](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Rev1](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Rev2](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), [Rev3](./Phase10-ReadOnly-Preflight-Plan-Rev3.md), [Rev4](./Phase10-ReadOnly-Preflight-Plan-Rev4.md), [Rev5](./Phase10-ReadOnly-Preflight-Plan-Rev5.md), [Rev6](./Phase10-ReadOnly-Preflight-Plan-Rev6.md), and [Rev7](./Phase10-ReadOnly-Preflight-Plan-Rev7.md)) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 8 document supersedes Revision 7 solely as the active proposed planning specification resolving the three final P3 audit-semantics, actor-binding, and mandatory-recovery-boundary review findings.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `133311151ae1a7c5c6463d28d81885048f6b81d1` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev8.md`) |

### 1.3 Revision History (Changes from Revision 7 to Revision 8)
| Correction | Revision 7 Finding Addressed | Resolution in Revision 8 |
|---|---|---|
| **Correction A — Truthful P3 Recovery Audit Event Semantics** | Revision 7 committed an event named `ProvisionRepairActivated` in `company.db` Tx A *before* Registry Tx B transitioned `Provisioning -> Ready`, causing a crash/failure after Tx A to leave an audit row falsely claiming activation succeeded. | Renamed the pre-activation recovery audit event consistently to **`ProvisionRepairAuthorized`** (justifying it over `ProvisionRepairPrepared`); retained the audit-before-activation two-transaction ordering (`company.db` Tx A -> close -> `registry.db` Tx B -> read-back) with zero cross-DB atomicity claims; updated **Shape A** (`1` valid `ProvisionSeeded`) and **Shape B** (`1` valid `ProvisionSeeded` + `1` valid `ProvisionRepairAuthorized`) everywhere while keeping `OriginalSeedManifest` & `OriginalSeedReviewFingerprint` independent of `ProvisionRepairAuthorized`; documented all 7 crash/retry boundaries and the 7-step Shape B retry sequence; evaluated optional `ProvisionRepairCompleted` and recommended the simpler two-transaction design (**`DEC-P10-07.5` OPEN**) (§2.4.1–§2.4.3). |
| **Correction B — Phase 1 / Phase 2 Actor Identity & Authorization Binding** | Revision 7 required Phase 2 to detect actor mismatch and authorization revocation between Phase 1 and Phase 2 without specifying whether Phase 1 captures an actor or evaluates authorization. | Cleanly separated **Recovery review identity** vs. **Recovery authorization** (fingerprint is never an identity/auth credential); compared **Option A (Actor-Neutral Phase 1 — Recommended)** vs. **Option B (Phase 1 captures proposed actor context)** across complexity, security, audit semantics, and testing; locked the exact Phase 2 `IOperatorRecoveryAuthorizationPolicy` evaluation point (after fresh lock #2, after mandatory recovery, after all P3 eligibility & seed checks, before inserting `ProvisionRepairAuthorized`, never reusing stale Phase 1 state); preserved `DEC-P10-07.4` OPEN; added all **12 required deterministic tests** (§2.4.4, §6). |
| **Correction C — Accurate Failure Guarantees Around Mandatory Abandoned-Operation Recovery** | Revision 7's blanket claim ("failures in Steps 1–11 leave the audit table unchanged and Registry at `(Provisioning, 0)`") was overbroad because Step 2 executes mandatory P9.4 `RecoverWorkspaceAsync`, which may legitimately mutate `workspace_operations_log` or restore/backup files before P3 verification begins. | Distinguished **Category A (Mandatory P9.4 workspace recovery mutations)** from **Category B (P3-specific recovery activation mutations)**; replaced the blanket claim with **8 precise failure guarantees** explicitly forbidding rollback of valid P9.4 recovery mutations when later P3 checks fail; documented the exact source-verified `RecoverWorkspaceAsync` boundary (entry point, per-transition `BEGIN IMMEDIATE` commits, `registry.db` vs. `company.db` mutation scope, zero `audit_logs` writes, blocking vs. non-blocking outcomes, and idempotent retry semantics); added all **10 required deterministic tests** (§2.4.5, §6). |

---

## 2. Verified Source Facts, Ownership Design & Hardened P3 Recovery Protocol

### 2.1 Verified Current Application Facts (`C:\LedgerDesk_repo\LedgerDesk` @ `b2fba7a`)
*Every fact in this subsection is directly verified from existing source files in `C:\LedgerDesk_repo\LedgerDesk` (distinct from proposed Phase 10 future design in §2.2–§6).*

1. **Audit Storage & Operation Naming Conventions (`company-schema.sql`, `IAuditLogRepository.cs`, `AuditLogRepository.cs`):**
   - `audit_logs` (`docs/database/company-schema.sql:207-231`) is strictly append-only (`trg_audit_logs_append_only_update` & `trg_audit_logs_append_only_delete` raise `AUDIT_IMMUTABLE`).
   - Columns: `audit_log_id`, `entity_type TEXT NOT NULL`, `entity_id TEXT NOT NULL`, `operation TEXT NOT NULL`, `occurred_at TEXT NOT NULL`, `previous_state_json TEXT NULL`, `new_state_json TEXT NULL`, `reason TEXT NULL`, `operator_id TEXT NULL`.
   - `IAuditLogRepository` (`src/LedgerDesk.Application/Abstractions/Repositories/IAuditLogRepository.cs:6-59`) and `AuditLogRepository` (`src/LedgerDesk.DataAccess/Repositories/AuditLogRepository.cs:12-189`) map `operation` directly to `AuditLogRecord.Operation` with no SQLite `CHECK` constraint or enum restriction; existing tests use PascalCase action names.
   - `AuditPayloadSerializer` does **not** exist yet (proposed in `P10.1a`); `System.TimeProvider` is standard .NET 10 BCL.
2. **Existing P9.4 Crash Recovery Boundary (`IWorkspaceRecoveryService.cs`, `WorkspaceBackupContracts.cs`, `WorkspaceRecoveryService.cs`, `WorkspaceOperationsJournal.cs`, `IWorkspaceLock.cs`, `DesktopStartupCoordinator.cs`):**
   - `IWorkspaceLockHandle` (`IWorkspaceLock.cs:32-63`) exposes `WasAbandoned`, `IsHeld`, and `IsAbandonedRecoveryCompleted` (set exclusively by `WorkspaceRecoveryService` via internal `WorkspaceMutexLock.AcknowledgeAbandonedRecovery`).
   - `WorkspaceRecoveryService.RecoverWorkspaceAsync(IWorkspaceLockHandle, CancellationToken)` (`WorkspaceRecoveryService.cs:100-177`):
     - If `!_connectionFactory.RegistryDatabaseExists()` (`L106-115`): makes zero DB writes, acknowledges abandoned lock if applicable, and returns `RegistryWasInitialized = false`.
     - Otherwise runs strictly read-only `VerifySqliteIntegrityAndForeignKeysAsync` (`L121-126`); on failure throws `WorkspaceRecoveryException("REGISTRY_CORRUPT", ...)` **without** acknowledging abandoned recovery (`DEC-P94-04`).
     - Opens a short-lived `registry.db` write connection (`OpenExistingRegistryWriteConnectionAsync`, `L137-139`), reads non-terminal `workspace_operations_log` rows (`L141-143`), and processes each `Backup` (`L196-508`) and `Restore` (`L510-855`) operation.
     - Each `WorkspaceOperationsJournal.TransitionOperationAsync` (`WorkspaceOperationsJournal.cs:615-670`) and `EscalateToManualRecoveryPreservingDetailsAsync` (`L692-751`) executes in its own atomic `BEGIN IMMEDIATE` transaction (`L1047`) and commits immediately.
     - **Verified:** `WorkspaceRecoveryService` writes **ZERO** rows to `company.db` `audit_logs` and never inserts/updates `registry.db` `companies` directly (`CommitRestoreRegistryAsync` at `WorkspaceOperationsJournal.cs:804-895` runs only during live `WorkspaceRestoreService`, never during `RecoverWorkspaceAsync`).
     - **Verified:** During `Restore` recovery, `RecoverWorkspaceAsync` may restore `.pre-restore` back to the live `company.db` file (for `LiveBackedUp`/`TargetReplaced`/`RollbackInProgress`, `L589-705`), or execute pending forward company schema migrations via `_migrationRunner.MigrateCompanyAsync` (for `RegistryCommitted`, `L748-750`, updating `company.db` schema and `schema_migrations`), and delete/quarantine `.staging`, `.pre-restore`, `.abak`, or `.part` files.
     - Returns `WorkspaceRecoverySummary` (`WorkspaceBackupContracts.cs:334-367`) carrying `RegistryWasInitialized`, `AbandonedLockRecovered`, `Items`, `ManualRecoveryRequiredCompanyIds` (`HasManualRecoveryRequired`), and `DeferredOperationUuids` (`HasDeferredOperations`).
     - `DesktopStartupCoordinator` (`DesktopStartupCoordinator.cs:80-163`) enforces `DEC-P95-01` (stop on `HasManualRecoveryRequired`) and `DEC-P95-02` (no auto-create fresh registry; recovery before registry migration).
3. **Verified Absence of Authentication & Authorization Subsystems (`src/` & `docs/`):**
   - Zero occurrences in `src/` of `WindowsIdentity`, `IPrincipal`, `ClaimsPrincipal`, `SecurityIdentifier`, `Environment.UserName`, `IAuthentication*`, `IAuthorization*`, `IUser*`, `UserContext`, or `AuditActor`.
   - `registry-schema.sql` (`3` tables) and `company-schema.sql` (`30` tables) contain zero user, operator, role, or permission tables; `docs/decisions/v1-scope-and-delivery.md` (`L28`, `L49`) excludes multi-user concurrency from v1.
   - Only operator columns/properties in the codebase are nullable plain-text `audit_logs.operator_id` and `stock_adjustments.operator_id`.
   - **Verified Conclusion:** No authenticated operator identity or authorization mechanism currently exists in LedgerDesk.
4. **Preserved Verified Domain & Persistence Facts (Rev 2–7):**
   - `FinancialYearStatus` strictly `Open = 0` / `Locked = 1` (`Reopened` is not a persisted status); `DocumentSeriesType` (`10`), `DocumentSeriesResetPolicy` (`2`), `CompanySettingValueType` (`4`), `WorkspaceOperationType` (`2`: `Backup`, `Restore`); `60/60` `CHECK IN` drift guard.
   - `ICompanyRegistryRepository` currently read-only (`ICompanyRegistryRepository.cs:1-17`); `<InternalsVisibleTo>` precedent (`LedgerDesk.Persistence.csproj:23`); 7-project acyclic DAG (`ArchitectureBoundaryTests.cs:202-211`); `4` existing Phase 9 test files using raw `INSERT INTO companies`.

---

### 2.2 Preserved Provisioning Recovery, Commitment Threat Model & SQLite Enforcement Boundaries (Rev 5–7)
- Separate SQLite files (`registry.db` and `Companies/<uuid>/company.db`, `ATTACH` prohibited) cannot share one atomic SQLite transaction. Neither `is_active = 0` nor an explicit `companyId` proves incomplete provisioning; automatic recovery NEVER treats `is_active = 0` as incomplete provisioning.
- **`DEC-P10-07` (OPEN):** Option A *(Recommended)* — proposed Registry Migration `0002` adds `companies.provisioning_state` (`'Provisioning'`, `'Ready'`); Option B — Registry v1 unchanged + multi-guard operator-confirmed repair; Option C *(Not Recommended)* — `workspace_operations_log` `'Provision'` expansion.
- **`DEC-P10-07.2` Commitment Strategy (OPEN):** Option 3 *(Recommended)* — No Durable Commitment (`provisioning_state` only; caller retry or operator-confirmed P3 recovery); Option 1 — Unkeyed SHA-256 (strictly integrity-only, cleared to `NULL` on `Ready`, NOT confidentiality/authenticity); Option 2 *(Not Recommended)* — HMAC-SHA-256 (DPAPI/cross-machine backup fragility).
- **`DEC-P10-07.3` SQLite Insert Guard (OPEN):** Path 2A (restore-restricted direct `'Ready'` insert guard + Application-controlled `Provisioning -> Ready`; `+4` Phase 9 test-fixture edits) vs. Path 2B (SQLite state-invariant guards only + Application/repository-controlled insertion & transition; `0` Phase 9 test edits). Direct external SQL `UPDATE companies SET provisioning_state = 'Ready', is_active = 1` remains outside the supported trust boundary.
- **Exhaustive 30-Table `S0`/`S1`/`S2` Inventory & P0/P1/P2/P3 Classification (Preserved from Rev 5–7):** `1` `schema_migrations` + `5` seed tables (`company_profile`, `accounts`, `financial_years`, `document_series`, `audit_logs`) + `24` Category 3 tables (`COUNT(*) = 0` in `S0` and `S1`).

---

### 2.3 Preserved Application-Level Transition Ownership Design (Rev 6–7)
- Public `ICompanyRegistryRepository` exposes read & `Ready`-company lifecycle ONLY (zero `CreateProvisioningAsync` or `MarkProvisioningReadyAsync`).
- Dedicated **`internal interface ICompanyProvisioningRegistryStore`** (`LedgerDesk.Application`) implemented exclusively by **`internal sealed class CompanyProvisioningRegistryStore`** (`LedgerDesk.DataAccess`), wired privately inside `ServiceCollectionExtensions` factory lambda for `ICompanyProvisioningService` and **NEVER registered in `IServiceCollection`** (`GetService<ICompanyProvisioningRegistryStore>() == null`; `CompanyRegistryRepository` does NOT implement it).
- Enforced via narrow `<InternalsVisibleTo>` on `Application` & `DataAccess` plus an automated Reflection boundary test in `ArchitectureBoundaryTests.cs` (preserves exact 7-project DAG).
- Normal caller-driven provisioning (`ProvisionCompanyAsync`) retains its Rev 6/7 9-step lock/recovery/`S0`->seed->`S1`/transition/read-back flow; operator-confirmed P3 recovery is governed strictly by §2.4 below.

---

### 2.4 Hardened Operator-Confirmed P3 Recovery Protocol (Rev 8 Corrections A, B & C)

#### 2.4.1 Correction A — Truthful P3 Recovery Audit Event (`ProvisionRepairAuthorized`), Ordering & Crash/Retry Semantics

##### A. Chosen Event Name & Rationale
- **Chosen Event Name:** **`ProvisionRepairAuthorized`** *(selected over alternative `ProvisionRepairPrepared`)*.
- **Rationale:** Matches LedgerDesk's existing PascalCase `audit_logs.operation` convention (`ProvisionSeeded`, `CompanyDeactivated`) and states the **exact truth** at `company.db` Tx A commit time:
  1. All P3 recovery eligibility conditions were verified under an exclusive workspace lock.
  2. Complete 30-table `S1` original seed integrity and `OriginalSeedReviewFingerprint` match were verified.
  3. Explicit company-targeted operator confirmation (`ConfirmActivation == true`, `ConfirmedCompanyId == CompanyId`) passed.
  4. The configured `IOperatorRecoveryAuthorizationPolicy` evaluation passed freshly in Phase 2.
  5. Recovery audit preparation was durably committed to `company.db`.
  6. Registry activation (`Provisioning -> Ready`, `is_active = 1`) is the next intended operation and has **NOT** yet been confirmed.
- Compared with `ProvisionRepairPrepared`, `ProvisionRepairAuthorized` conveys both verification readiness **and** the passed operator-confirmation / authorization-policy gate, while **never falsely claiming** that Registry activation has occurred or succeeded.

##### B. Strict Audit-Before-Activation Two-Transaction Sequence (Phase 2 — 19 Steps)
*No cross-database atomicity is claimed across `company.db` (Tx A) and `registry.db` (Tx B).*

| Step | Scope / Transaction | Exact Operation |
|---|---|---|
| **1** | Workspace Mutex (`lock #2`) | Acquire a **fresh** exclusive `IWorkspaceLockHandle` (`lock #2`, strictly separate from Phase 1's released `lock #1`). |
| **2** | **Category A** — Mandatory P9.4 Recovery | Invoke `IWorkspaceRecoveryService.RecoverWorkspaceAsync(lock #2, ct)`. Verify `summary.RegistryWasInitialized == true`, `!lock #2.WasAbandoned || lock #2.IsAbandonedRecoveryCompleted`, and `summary.HasManualRecoveryRequired == false`. *(See §2.4.5 for exact Category A vs. Category B boundary!)* |
| **3** | Registry Read-Only | Call `GetActiveOperationsAsync(ct)` and verify **zero** non-terminal / deferred P9.4 Backup or Restore operations target `companyId`. |
| **4** | Registry Read-Only | Inspect `registry.db` row for `companyId`: assert row exists, `company_id == companyId`, `database_path == "Companies/" + companyId + "/company.db"`, `provisioning_state == Provisioning`, `is_active == false`, `last_opened_at == null`. *(If already `(Ready, is_active = 1)`: inspect remaining invariants and recognize already-completed activation cleanly without inserting any audit row; if `(Ready, is_active = 0)`: reject fail-closed as intentionally deactivated!)* |
| **5** | Company Schema Read-Only | Validate `companyId` (`CompanyIdValidator` + `WorkspacePathGuard`) and run `InspectCompanySchemaAsync(companyId)`: assert exact current supported version (`v2`), zero pending/future versions, zero checksum/history/corruption errors. |
| **6** | **`company.db` Tx A** (`BEGIN IMMEDIATE`) | Open `CreateCompanyUnitOfWorkAsync(companyId, lock #2)` (`compUow`). Reconstruct and verify the complete **`OriginalSeedManifest`** (5 original seed groups + sole `ProvisionSeeded`, strictly excluding `ProvisionRepairAuthorized`). |
| **7** | `company.db` Tx A | Verify all **30 tables** (`1` `schema_migrations`, `5` Category 2 seed tables, and all `24` Category 3 tables with `COUNT(*) = 0`) and all five original seed groups field-by-field. |
| **8** | `company.db` Tx A | Verify all P3 eligibility conditions and zero operational activity (`allocated_count == 0`, `next_number == 1`, `updated_at == created_at == seedUtc` across original seed rows, zero `CompanyDeactivated` rows). |
| **9** | `company.db` Tx A | Recompute **`OriginalSeedReviewFingerprint`** from `OriginalSeedManifest` and verify byte-for-byte equality with `request.ExpectedReviewStateFingerprint` from Phase 1 (`P3_REVIEW_STALE_DATA_CHANGED` on mismatch; `P3_REVIEW_FINGERPRINT_INVALID` if missing/malformed). |
| **10** | `company.db` Tx A *(Pure Policy Gate)* | Validate explicit company-targeted confirmation (`ConfirmActivation == true`, `ConfirmedCompanyId == CompanyId`), validated `Reason`, validated Phase 2 actor context (`OperatorRecoveryActor`), and **evaluate `IOperatorRecoveryAuthorizationPolicy` freshly here** (§2.4.4.C — AFTER lock #2, mandatory recovery, and all P3 eligibility & seed checks; BEFORE any `audit_logs` write). |
| **11** | `company.db` Tx A | Load ALL rows from `audit_logs` and classify strictly as **Shape A** (`1` valid `ProvisionSeeded`, `0` `ProvisionRepairAuthorized`) or **Shape B** (`1` valid `ProvisionSeeded`, `1` valid `ProvisionRepairAuthorized`) per §2.4.2. Reject any other state as **`S2`** fail-closed. |
| **12** | `company.db` Tx A *(Category B Write)* | **ONLY AFTER Steps 1–11 ALL succeed:** if **Shape A**, insert exactly one **`ProvisionRepairAuthorized`** row via `IAuditLogRepository.AppendAsync(compUow, ...)` with truthful actor metadata (§2.4.4.D). If **Shape B**, verify and reuse the existing valid `ProvisionRepairAuthorized` row — **NEVER insert a duplicate**. |
| **13** | `company.db` Tx A Commit | If Shape A: **`COMMIT` `compUow`**. *(If Shape B: zero writes occurred; close read-only transaction cleanly.)* |
| **14** | `company.db` Connection Close | Dispose `compUow` and close the `company.db` connection completely while still holding `lock #2`. |
| **15** | **`registry.db` Tx B** (`BEGIN IMMEDIATE`) | Open separate Registry write UoW (`CreateRegistryUnitOfWorkAsync(lock #2)`, `regUow`). |
| **16** | `registry.db` Tx B *(Category B Write)* | Execute guarded transition `_provisioningRegistryStore.MarkProvisioningReadyAsync(regUow, companyId, _timeProvider.GetUtcNow(), ct)` (`WHERE company_id = @id AND provisioning_state = 'Provisioning' AND is_active = 0`, asserting exact **`1` affected row**). |
| **17** | `registry.db` Tx B Commit | **`COMMIT` `regUow`** and close `registry.db` write connection (`await regUow.DisposeAsync()`). |
| **18** | `registry.db` Post-Commit Read-Back | Read back `companies` row via `ICompanyRegistryRepository.GetByIdAsync` under held `lock #2` and verify `ProvisioningState == Ready && IsActive == true`. |
| **19** | Workspace Mutex Release | Close any remaining connection and deterministically release `lock #2`. |

##### C. Exact Crash & Retry Behavior Across Every Transaction Boundary
| Failure Point | Expected Durable State & Required Behavior |
|---|---|
| **Before `company.db` Tx A commits (Steps 1–12)** | Zero Category B P3 `ProvisionRepairAuthorized` event written; Registry remains `(Provisioning, is_active = 0)`. *(Note: legitimate Category A P9.4 recovery mutations from Step 2 remain durably committed per §2.4.5!)* |
| **`company.db` Tx A rolls back (Step 12–13 failure)** | Zero `ProvisionRepairAuthorized` event persisted; **Registry Tx B MUST NOT execute**; Registry remains `(Provisioning, is_active = 0)`. |
| **`company.db` Tx A commits, then process crashes before Registry Tx B (between Steps 13 and 15)** | `company.db` is in valid **Shape B** (`1` `ProvisionSeeded` + `1` `ProvisionRepairAuthorized`); Registry remains `(Provisioning, is_active = 0)`. Retry is safe and idempotent. |
| **`registry.db` Tx B fails / rolls back (Steps 15–17)** | `company.db` remains in valid **Shape B**; Registry remains `(Provisioning, is_active = 0)`. Retry is safe and idempotent. |
| **`registry.db` Tx B commits, then process crashes before read-back (between Steps 17 and 18)** | Registry may already be `(Ready, is_active = 1)` while `company.db` is Shape B. Retry MUST inspect actual Registry state at Step 4: if already `(Ready, is_active = 1)` and remaining invariants are consistent, recognize completed activation without inserting a duplicate audit row or re-running the guarded transition. |
| **Read-back confirms `(Ready, is_active = 1)` (Step 18 succeeds)** | P3 recovery activation is durably complete. |
| **Read-back fails after Tx B commit (Step 18 I/O or transient failure)** | **NEVER** attempt illegal `Ready -> Provisioning` rollback; throw sanitized `ProvisioningPostCommitVerificationException`. |

##### D. Mandatory 7-Step Shape B Retry Procedure
A retry encountering Shape B (`1` `ProvisionSeeded` + `1` `ProvisionRepairAuthorized`) MUST:
1. Acquire a fresh exclusive workspace lock (`lock #2`).
2. Complete mandatory P9.4 workspace recovery (`RecoverWorkspaceAsync(lock #2)`).
3. Revalidate ALL P3 eligibility, 30-table `S1` original seed integrity, `OriginalSeedReviewFingerprint`, explicit confirmation, and fresh Phase 2 authorization policy conditions.
4. Verify the existing `ProvisionRepairAuthorized` event exhaustively (payload schema, `companyId`, schema/manifest versions, `recoveryClassification == "P3"`, `s1VerificationPassed == true`, valid actor/reason/timestamp/authorization metadata).
5. Insert **zero** duplicate `ProvisionRepairAuthorized` events.
6. Execute the guarded Registry `Provisioning -> Ready` transition (Tx B) **only if** Registry is still `(Provisioning, is_active = 0)`.
7. Safely recognize already-completed activation if Registry is already `(Ready, is_active = 1)` and remaining invariants are consistent.
- **Hard Rule:** **NEVER** interpret the presence of `ProvisionRepairAuthorized` in `company.db` alone as proof that Registry activation completed; `registry.db` (`companies.provisioning_state = 'Ready'` and `is_active = 1`) is the sole authoritative record of activation completion.

##### E. Evaluation of Optional Separate `ProvisionRepairCompleted` Event (`DEC-P10-07.5` — NEW OPEN DECISION)
Should Phase 10 add a second recovery event (`ProvisionRepairCompleted`) in `company.db` after Registry Tx B commits?
1. **Atomic write with Registry activation:** **Impossible** — `registry.db` and `company.db` are separate SQLite files (`ATTACH` forbidden).
2. **Cross-database durability:** Would require a **third** transaction (`company.db` Tx C) after `registry.db` Tx B commits, opening a new asymmetric crash window where Registry is already `(Ready, is_active = 1)` (and immediately open to normal accounting traffic) while `ProvisionRepairCompleted` was never written.
3. **Crash recovery for `Ready`-without-completion:** Because `Ready -> Provisioning` rollback is forbidden, recovery would either leave permanent "authorized-without-completed" gaps or require post-hoc backfill logic that complicates Shape invariants and audit immutability — without adding authoritative state.
4. **Audit value:** Minimal — `ProvisionRepairAuthorized` (in `company.db`) already records full authorization/verification evidence, while `registry.db` `companies(provisioning_state = 'Ready', is_active = 1, updated_at)` is already the durable authoritative completion state.
5. **Additional scope:** Extra canonical JSON contract, Tx C write path, Shape C / backfill handling, and a new matrix of post-activation crash tests.
- **Recommendation (`DEC-P10-07.5` — OPEN):** **Option A *(Recommended)* — Do NOT introduce `ProvisionRepairCompleted`**; keep the simpler, truthful two-transaction protocol (`ProvisionRepairAuthorized` in Tx A + authoritative `Ready` state in Tx B). Option B (optional best-effort Tx C `ProvisionRepairCompleted`) remains an open PO alternative if an explicit external audit requirement emerges.

---

#### 2.4.2 Corrected Shape A / Shape B Audit Classification & Immutable Original Seed Fingerprint

Three independent concepts are preserved and updated consistently for `ProvisionRepairAuthorized`:
1. **Concept A — `OriginalSeedManifest` Verification:** Verifies all 5 original seed groups (`company_profile`, system `accounts`, initial `financial_years`, `10` default `document_series`, and strictly the single original `ProvisionSeeded` audit row), `created_at == updated_at == ProvisionSeeded.occurred_at == seedUtc`, and all `24` Category 3 tables empty. **Strictly excludes `ProvisionRepairAuthorized`.**
2. **Concept B — Exhaustive `P3AuditShape` Verification (Over ALL `audit_logs` Rows):**
   - **Shape A:** `audit_logs.Count == 1` — strictly `1` valid `ProvisionSeeded` row and `0` `ProvisionRepairAuthorized` rows.
   - **Shape B:** `audit_logs.Count == 2` — strictly `1` valid `ProvisionSeeded` row AND `1` valid `ProvisionRepairAuthorized` row where:
     - `entity_type == "CompanyProvisioning"`, `entity_id == companyId`, `operation == "ProvisionRepairAuthorized"`, `previous_state_json IS NULL`, `occurred_at >= ProvisionSeeded.occurred_at` (valid UTC), non-empty validated `reason` & `operator_id`;
     - `new_state_json` parses as exact canonical JSON matching `{ actorIdentitySource, authenticationVerified, authorizationMechanism, companyId, companySchemaVersion, defaultDocumentSeriesManifestVersion, originalCallerInputAvailable: false, recoveryClassification: "P3", s1VerificationPassed: true, systemCoaManifestVersion }`, matching the original `ProvisionSeeded` row's `companyId`, schema version, and manifest versions.
   - **All other states -> `S2` FAIL CLOSED:** `0` rows, `>= 3` rows, duplicate `ProvisionSeeded`, duplicate `ProvisionRepairAuthorized`, unexpected third provisioning row, any unrelated/contradictory audit row (including `CompanyDeactivated`), malformed JSON, wrong `companyId`, wrong `recoveryClassification`, `s1VerificationPassed != true`, or invalid actor/reason/timestamp/authorization metadata.
3. **Concept C — Immutable `OriginalSeedReviewFingerprint`:** `SHA256(AuditPayloadSerializer.SerializeCanonicalUtf8(OriginalSeedManifest))` over the 6 original seed domains. Byte-for-byte identical across Shape A Phase 1 -> Shape A Phase 2 -> post-Tx-A crash -> Shape B retry; strictly ephemeral in-memory change-detection token (**NEVER** persisted in `registry.db` under `DEC-P10-07.2` Option 3, and **NEVER** an identity or authorization credential).

---

#### 2.4.3 Preserved Separate Phase 1 & Phase 2 Workspace-Lock Lifetimes (Rev 7 Correction C)
- **Phase 1 (`InspectP3RecoveryCandidateAsync`):** Acquires `lock #1` -> runs mandatory `RecoverWorkspaceAsync(lock #1)` -> validates Registry row, zero conflicting active workspace ops, company schema (`v2`), `OriginalSeedManifest`, and `P3AuditShape` (Shape A or Shape B) -> builds immutable non-PII `P3RecoveryReviewSummary` + `OriginalSeedReviewFingerprint` -> closes ALL SQLite connections -> **releases `lock #1` before returning to UI**.
- **Human Review Interval:** Zero workspace lock held, zero SQLite connections open, zero audit/Registry writes.
- **Phase 2 (`ConfirmP3RecoveryActivationAsync`):** Acquires a **fresh `lock #2`** -> executes the complete **19-step ordering** (§2.4.1.B) -> closes all connections and releases `lock #2`.
- All 8 staleness/concurrency outcomes from Rev 7 §2.4.3 (external company mutation, Registry mutation/deactivation, DB replacement, concurrent Backup/Restore, abandoned lock during review, missing/invalid fingerprint, concurrent Phase 2 serialization, and Phase 2 lock timeout) remain intact and enforced.

---

#### 2.4.4 Correction B — Phase 1 / Phase 2 Actor Identity & Authorization Binding

##### A. Strict Separation of Two Concepts
- **Recovery Review Identity:** The identity context, if any, associated with requesting a human-readable Phase 1 review summary.
- **Recovery Authorization:** The actual security/policy decision permitting P3 recovery activation (`ProvisionRepairAuthorized` + Registry `Provisioning -> Ready`).
- **Hard Invariant:** `OriginalSeedReviewFingerprint` is strictly a data-integrity / change-detection token — it is **NEVER** an identity token, authentication credential, or authorization credential.

##### B. Design Comparison: Option A (Recommended) vs. Option B
| Dimension | **Option A — Phase 1 Is Actor-Neutral *(Recommended)*** | **Option B — Phase 1 Captures Proposed Actor Context** |
|---|---|---|
| **Phase 1 Behavior** | Inspects recovery eligibility, verifies `OriginalSeedManifest` & `P3AuditShape`, builds immutable `(P3RecoveryReviewSummary, OriginalSeedReviewFingerprint)`, closes connections, and releases `lock #1`. Does **NOT** accept/authenticate an actor, does **NOT** evaluate authorization, and binds **zero** operator identity. | Accepts a proposed actor label + `AuditActorIdentitySource` purely for UI display in `P3RecoveryReviewSummary`, explicitly labeled `IsAuthenticationVerified = false` / `IsAuthorizationDecision = false`; still performs **zero** authentication or authorization in Phase 1. |
| **Phase 2 Behavior** | Receives explicit confirmation, `OriginalSeedReviewFingerprint`, `Reason`, and current Phase 2 `OperatorRecoveryActor`; acquires fresh `lock #2`; runs full revalidation; evaluates `IOperatorRecoveryAuthorizationPolicy` freshly at Step 10; writes `ProvisionRepairAuthorized` (Tx A) and activates Registry (Tx B). | Performs everything in Option A **plus** compares the Phase 1 proposed actor context against the Phase 2 actor context and rejects any mismatch before Step 12 — while still never treating Phase 1 capture as proof of human identity. |
| **Implementation Complexity** | **Lower & cleaner:** eliminates fictitious Phase 1-to-Phase 2 authorization comparisons, extra DTO fields, and misleading "actor binding" state on an unauthenticated read-only inspection call. | **Higher:** requires passing/carrying proposed actor metadata through Phase 1 DTOs and UI review state even though Phase 1 cannot authenticate or authorize it. |
| **Security Properties** | **Stronger clarity (zero false security):** makes it structurally impossible to mistake Phase 1 review for authentication/authorization or to cache/reuse a stale Phase 1 authorization result. | Carries a risk of callers misunderstanding Phase 1 proposed-actor capture as pre-authorization unless strictly constrained and revalidated in Phase 2. |
| **Audit Semantics** | `ProvisionRepairAuthorized` records the exact verified/labeled Phase 2 actor + `AuditActorIdentitySource` + `authenticationVerified` + `authorizationMechanism` evaluated at activation time. | Same truthful Phase 2 audit semantics; Phase 1 proposed actor is purely display-only unless matched. |
| **Testing Requirements** | Proves actor-neutral Phase 1 makes zero identity/auth claims, Phase 2 evaluates fresh authorization under `lock #2`, revocation before Phase 2 blocks activation, and zero stale Phase 1 state is reused. | Requires all Option A tests **plus** deterministic tests verifying Phase 1-vs-Phase 2 proposed actor mismatch rejection before Step 12. |

- **Recommendation:** Adopt **Option A (Actor-Neutral Phase 1)** unless a concrete future Desktop UI requirement demonstrates a need to display a proposed operator name inside the Phase 1 review summary (in which case Option B's non-auth display + strict Phase 2 mismatch rejection applies).

##### C. Exact Phase 2 `IOperatorRecoveryAuthorizationPolicy` Evaluation Point
`IOperatorRecoveryAuthorizationPolicy.AuthorizeAsync(...)` MUST be invoked at **Step 10** of Phase 2 (`ConfirmP3RecoveryActivationAsync`):
1. **AFTER** acquiring fresh exclusive Phase 2 `lock #2` (Step 1).
2. **AFTER** mandatory P9.4 workspace recovery `RecoverWorkspaceAsync(lock #2)` completes cleanly (Step 2).
3. **AFTER** Registry verification, active-op check, company schema verification, full 30-table `OriginalSeedManifest` verification, P3 eligibility checks, and `OriginalSeedReviewFingerprint` comparison succeed (Steps 3–9).
4. **BEFORE** inserting `ProvisionRepairAuthorized` (Step 12) or opening Registry Tx B (Step 15).
- **No Stale State:** The policy NEVER reads or reuses any cached or Phase 1 authorization state. When a future PO-approved authentication/authorization subsystem is added, Phase 2 performs a fresh live authorization check and honors revocation occurring before Step 10.
- **Verified v1 Baseline & `DEC-P10-07.4` (OPEN):** Because LedgerDesk v1 (`b2fba7a`) has zero user/session/role/permission tables or services, a `SelfAttested` label is never authenticated identity and `WindowsProcessIdentity` is never proof of human approval. **`DEC-P10-07.4` remains OPEN:**
  - **Option A *(Recommended Safer Default)*:** `FailClosedOperatorRecoveryAuthorizationPolicy` rejects unauthenticated P3 operator-confirmed activation (`P3_OPERATOR_AUTHORIZATION_UNAVAILABLE`) until a separately approved authentication/authorization subsystem exists.
  - **Option B *(Explicit PO-Accepted Single-Machine Unauthenticated Limitation)*:** `SingleMachineExplicitConfirmationPolicy` permits explicit company-targeted confirmation on the single-machine offline trust boundary while strictly recording `actorIdentitySource = "SelfAttested"` (or `"WindowsProcessIdentity"`), `authenticationVerified = false`, and `authorizationMechanism = "SingleMachineUnauthenticatedExplicitConfirmation"`.

##### D. Truthful `ProvisionRepairAuthorized` Audit Payload
- `audit_logs.entity_type = "CompanyProvisioning"`, `entity_id = companyId`, `operation = "ProvisionRepairAuthorized"`, `previous_state_json = NULL`, `occurred_at = TimeProvider.GetUtcNow()`, `operator_id = normalizedActorId`, `reason = validatedReason`.
- `audit_logs.new_state_json` (canonical JSON via `AuditPayloadSerializer`; zero PAN/GSTIN/TAN/address/passwords/tokens):
  ```json
  {"actorIdentitySource":"SelfAttested","authenticationVerified":false,"authorizationMechanism":"SingleMachineUnauthenticatedExplicitConfirmation","companyId":"<uuid>","companySchemaVersion":2,"defaultDocumentSeriesManifestVersion":"<v>","originalCallerInputAvailable":false,"recoveryClassification":"P3","s1VerificationPassed":true,"systemCoaManifestVersion":"<v>"}
  ```
- `authenticationVerified` is **NEVER** `true` for `SelfAttested` or `WindowsProcessIdentity`.

---

#### 2.4.5 Correction C — Mandatory P9.4 Recovery vs. P3-Specific Mutation Boundary & Failure Guarantees

##### A. Explicit Two-Category Mutation Taxonomy
- **Category A — Mandatory Workspace Recovery Mutations (Existing P9.4 Contract):**
  - Legitimate durable mutations executed by `IWorkspaceRecoveryService.RecoverWorkspaceAsync` (Step 2 of Phase 1 and Step 2 of Phase 2) **before** P3-specific verification begins.
  - Governed **exclusively** by the verified P9.4 crash-recovery safety contract (`WorkspaceRecoveryService.cs` & `WorkspaceOperationsJournal.cs`).
- **Category B — P3-Specific Recovery Activation Mutations (Proposed P10.1d Scope):**
  - Inserting `ProvisionRepairAuthorized` into `company.db` `audit_logs` (Step 12–13).
  - Changing `registry.db` `companies.provisioning_state` (`Provisioning -> Ready`) and `is_active` (`0 -> 1`) (Step 16–17).
  - Any P3-specific activation or completion event (none if `DEC-P10-07.5` Option A is approved).
  - **Strictly forbidden** until EVERY P3 verification, confirmation, fingerprint, Shape A/B, and Phase 2 authorization check (Steps 1–11) has passed.

##### B. Eight Precise Failure Guarantees (Replacing Revision 7's Overbroad Blanket Claim)
1. A failure in Phase 1 or Phase 2 **may occur after** legitimate Category A mandatory P9.4 recovery mutations have already been committed in Step 2.
2. Category A mandatory recovery mutations are governed exclusively by the existing P9.4 recovery contract (zero P9.4 redesign or behavioral alteration).
3. **Zero** Category B `ProvisionRepairAuthorized` audit rows may be inserted before every P3 prerequisite (Steps 1–11) passes.
4. **Zero** Category B P3 Registry activation (`Provisioning -> Ready`, `is_active = 1`) may occur before `ProvisionRepairAuthorized` is durably committed in `company.db` Tx A (or verified as existing valid Shape B).
5. Mandatory recovery failure (`WorkspaceRecoveryException` / `REGISTRY_CORRUPT` / unacknowledged abandoned lock) or `summary.HasManualRecoveryRequired` **blocks all P3 verification and activation** (zero Category B writes).
6. Registry remains `(Provisioning, is_active = 0)` unless a separately verified prior operation has already changed it.
7. Every Phase 2 retry always begins with a fresh workspace lock (`lock #2`), fresh mandatory P9.4 recovery (`RecoverWorkspaceAsync`), and full P3 revalidation.
8. **NEVER roll back valid Category A P9.4 recovery mutations** merely because subsequent P3 verification, confirmation, or authorization fails.

##### C. Source-Verified `RecoverWorkspaceAsync` Boundary (`WorkspaceRecoveryService.cs` & `WorkspaceOperationsJournal.cs`)
| Boundary Aspect | Source-Verified Behavior (`C:\LedgerDesk_repo\LedgerDesk` @ `b2fba7a`) |
|---|---|
| **Entry Point** | Called at Step 2 of Phase 1 (`lock #1`) and Step 2 of Phase 2 (`lock #2`) via `IWorkspaceRecoveryService.RecoverWorkspaceAsync(heldLock, ct)` (`WorkspaceRecoveryService.cs:100-177`). |
| **Transaction / Commit Boundaries** | First runs strictly read-only `VerifySqliteIntegrityAndForeignKeysAsync` (`L121-126`). Then opens a short-lived Registry write connection (`L137-139`) and commits each individual `workspace_operations_log` transition in its own atomic `BEGIN IMMEDIATE` transaction (`WorkspaceOperationsJournal.TransitionOperationAsync` `L615-670`, `EscalateToManualRecoveryPreservingDetailsAsync` `L692-751`, `L1047`) — strictly separate from any P3 transaction. |
| **`registry.db` Mutation Scope** | Mutates **`workspace_operations_log` only** (`state`, `details_json`, `updated_at`, optional `archive_sha256`). Does **NOT** directly mutate `companies` rows (`CommitRestoreRegistryAsync` at `L804` is invoked only by `WorkspaceRestoreService`, never by `WorkspaceRecoveryService`). |
| **`company.db` & Filesystem Scope** | **Backup recovery (`L196-508`):** zero `company.db` mutations; only verifies/promotes/quarantines/deletes `.abak`, `.part`, `.staging`. **Restore recovery (`L510-855`):** may quarantine partial live `company.db` & restore `.pre-restore` (`L589-705`), or run pending forward schema migrations via `_migrationRunner.MigrateCompanyAsync` (`L748-750`, updating `company.db` schema & `schema_migrations`), and clean `.pre-restore`/`.staging`. |
| **P9.4 Audit Events Written** | **Zero rows written to `company.db` `audit_logs`** (verified across all of `WorkspaceRecoveryService.cs` & `WorkspaceOperationsJournal.cs`). Durable P9.4 recovery trail resides strictly in `registry.db` `workspace_operations_log` (`state` + `details_json` diagnostic codes) and `ILogger` telemetry. |
| **Outcomes That BLOCK P3 Processing** | (1) `RecoverWorkspaceAsync` throws (`WorkspaceRecoveryException` e.g. `REGISTRY_CORRUPT`, malformed pre-swap metadata, unsafe backup path, `PersistenceException`); (2) `lock.WasAbandoned && !lock.IsAbandonedRecoveryCompleted`; (3) `summary.RegistryWasInitialized == false`; (4) `summary.HasManualRecoveryRequired == true` (fail-closed workspace-wide consistent with `DEC-P95-01`); (5) any remaining non-terminal/deferred op (`DeferredDestinationUnavailable`, `DeferredCleanupRetryRequired`, or active row from `GetActiveOperationsAsync`) targeting `companyId`. |
| **Outcomes That ALLOW P3 Processing** | `RecoverWorkspaceAsync` completes without exception, `RegistryWasInitialized == true`, `!lock.WasAbandoned || IsAbandonedRecoveryCompleted`, `HasManualRecoveryRequired == false`, AND zero remaining non-terminal/deferred ops target `companyId` (prior completed/rolled-back/failed/quarantined P9.4 recoveries, or a deferred external-volume backup strictly for an unrelated company, do not block P3 for `companyId`). |
| **Safe Retry After P9.4 Recovery Succeeds + P3 Fails** | Category A P9.4 transitions remain durably committed (never rolled back). On retry, Phase 1 or Phase 2 acquires a fresh lock, re-runs idempotent `RecoverWorkspaceAsync` (which observes the previously recovered P9.4 ops are now terminal and performs zero duplicate work), and runs full P3 verification cleanly. |

---

## 3. Milestone Dependencies, Execution Order & `P10.1a`–`P10.1c` Scope (Preserved from Rev 2–7)

- **Mandatory Technical DAG:** `P10.1a` depends only on Phase 9 (`b2fba7a`); `P10.1b`, `P10.1c`, and `P10.1d` each depend on `P10.1a` (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and Phase 9 repos; `P10.2` depends on `P10.1b` + `P10.1c` + `P10.1d`; `P10.3` depends on `P10.1a`; `P10.4` depends on `P10.1c` + `P10.2` + `P10.3`; `P10.5` depends on `P10.1c` + `P10.2` + `P10.4`; `P10.6` depends on `P10.1a`–`P10.5`.
- **Recommended Sequential Execution Order (`DEC-P10-01` Option A):** `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`.
- **`P10.1a` (`8` files):** `ApplicationExceptions`, `AuditPayloadSerializer` (`net10.0` BCL only, recursive `Ordinal` sorting, duplicate-key rejection, pure `UInt128`/`decimal.GetBits` + unified RFC 8259 `JsonElement` numeric normalization with `effectiveExponent = explicitExponent - fractionalDigitCount`, `|explicitExponent| <= 1_000`, `10e-29 == 1e-28`, zero `float`/`double`), `CompanySettingRedactionPolicy`, `CompanySettingsService` (`PO-2`), Desktop DI & tests.
- **`P10.1b` (`7` files):** `FinancialYearService` (`FinancialYearStatus.Open`/`Locked` only, 7-table `FinancialYearActivitySummaryRecord`, audited `LockAsync`/`ReopenAsync`).
- **`P10.1c` (`5` files under Option A):** `DocumentSeriesService` (FY-locked guard on all 6 lifecycle mutations + transactional `IUnitOfWork` allocation overloads).

---

## 4. Recounted Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

All three Revision 8 corrections fit cleanly inside the existing Revision 7 `P10.1d` files (`CompanyProvisioningService.cs`, `ICompanyProvisioningService.cs`, `OperatorRecoveryIdentityPolicy.cs`, `CompanyProvisioningServiceTests.cs`) with **zero additional files required** under recommended `DEC-P10-07.5` Option A (no `ProvisionRepairCompleted` event) and Option A actor-neutral Phase 1:

- **`P10.1a`:** **`8` files** (`2` Modified + `6` New) — unchanged from Rev 7.
- **`P10.1b`:** **`7` files** (`4` Modified + `3` New) — unchanged from Rev 7.
- **`P10.1c` (`DEC-P10-06` Option A):** **`5` files** (`2` Modified + `3` New) — unchanged from Rev 7.
- **`P10.1d`:**
  - **Base `P10.1d` (`DEC-P10-07` Option B — Registry v1 unchanged):** Exact **`17` files** (`8` Modified + `9` New) — unchanged from Rev 7:
    - *Modified (`8`):* `LedgerDesk.Application.csproj`, `LedgerDesk.DataAccess.csproj`, `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `DapperRepositoryHelper.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`, `ArchitectureBoundaryTests.cs`.
    - *New (`9`):* `ICompanyProvisioningRegistryStore.cs`, `CompanyProvisioningRegistryStore.cs`, `OperatorRecoveryIdentityPolicy.cs`, `CompanyIdValidator.cs`, `SystemChartOfAccountsManifest.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs`.
  - **Under `DEC-P10-07` Option A + Insert Path 2B (`+8` core migration/enum files):** Exact **`25` files** (`14` Modified + `11` New) — unchanged from Rev 7.
  - **Under `DEC-P10-07` Option A + Insert Path 2A (`+8` core migration/enum files + `+4` Phase 9 test-fixture updates):** Exact **`29` files** (`18` Modified + `11` New) — unchanged from Rev 7.
  - *Note:* Existing P9.4 files (`WorkspaceRecoveryService.cs`, `WorkspaceOperationsJournal.cs`, `WorkspaceBackupContracts.cs`, and all P9.4 tests) are **explicitly excluded** from all Phase 10 allowlists and remain completely untouched.

---

## 5. Product Owner Decisions (ALL EXPLICITLY OPEN / NOT APPROVED)

- **`DEC-P10-01` (OPEN):** Milestone split & execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d` Option A recommended).
- **`DEC-P10-02` (OPEN):** Extend `ICompanyRegistryRepository` (Option A recommended, keeping transition methods strictly on internal `ICompanyProvisioningRegistryStore`) vs. separate read/write repos (Option B).
- **`DEC-P10-03` (OPEN):** Wiring `LedgerDesk.Calculations` engines (`ApplicationCalculationEngines` facade Option A recommended).
- **`DEC-P10-04` (OPEN):** Unambiguous `company_settings` redaction policy (fail-closed default-redact + safe-key allowlist + mandatory denylist override + `IsSensitive` flag Option A recommended; unconditional redaction Option B; fail-open Option C).
- **`DEC-P10-05` (OPEN):** Financial-year lock with unposted drafts (fail-closed block Option A recommended).
- **`DEC-P10-06` (OPEN):** `document_series` locked-FY enforcement (`DocumentSeriesService` Option A recommended vs. Company Migration `0003` Option B).
- **`DEC-P10-07` (OPEN):** Incomplete company provisioning representation & proposed Registry Migration `0002` (Option A recommended vs. Option B Registry v1 vs. Option C `workspace_operations_log`):
  - **`DEC-P10-07.2` (OPEN — Commitment Strategy):** Option 3 *(Recommended — No Durable Commitment)* vs. Option 1 (Unkeyed SHA-256 integrity-only cleared on `Ready`) vs. Option 2 (HMAC-SHA-256 — not recommended).
  - **`DEC-P10-07.3` (OPEN — SQLite Insert Guard):** Path 2A (restore-restricted direct `'Ready'` insert guard; `29` files) vs. Path 2B (state-invariant guards only; `25` files).
  - **`DEC-P10-07.4` (OPEN — P3 Operator Identity & Authorization Policy, §2.4.4):** Option A *(Recommended Safer Default — Fail-Closed)* keeping operator-confirmed P3 activation blocked until a separately approved authentication/authorization subsystem exists; vs. Option B — explicit PO acceptance of LedgerDesk v1's single-machine unauthenticated limitation (`actorIdentitySource = "SelfAttested"` / `"WindowsProcessIdentity"`, `authenticationVerified = false`). *(Also note Phase 1 actor binding: Option A actor-neutral Phase 1 is recommended over Option B display-only proposed actor capture.)*
  - **`DEC-P10-07.5` (NEW — OPEN — Optional Activation-Completion Audit Event, §2.4.1.E):** Option A *(Recommended)* — No separate `ProvisionRepairCompleted` event; rely on truthful `ProvisionRepairAuthorized` (Tx A) + authoritative `registry.db` `companies(Ready, is_active = 1)` (Tx B); vs. Option B — Add separate post-activation `ProvisionRepairCompleted` event in Tx C with explicit handling for `Ready`-without-completion crashes.
- **`DEC-P10-08` (OPEN):** `document_series` lifecycle audit logging (all 6 admin mutations Option A recommended).
- **`TAX-GATE-01` (OPEN):** Mandatory external statutory compliance gate before production release.

---

## 6. Complete Deterministic Test Matrices (Updated for All Three Rev 8 Corrections)

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1–4. Canonical Numeric/JSON, Audited Settings, FY Governance & Document-Series Governance** | `P10.1a`–`P10.1c` | Preserved in full from Rev 6–7 (all 8 numeric determinism categories incl. `10e-29 == 1e-28` & extreme exponents; atomic settings + redaction + privacy; 7-table FY shrink & `Open`/`Locked` + `ReopenAsync`; document-series locked-FY + concurrency + convention test). |
| **5. Application Ownership (`13` tests), Direct SQL (`10` tests) & Manifest Reconstruction (`20` tests)** | `P10.1d` | Preserved in full from Rev 6–7. |
| **6. Shape A / Shape B Manifest, `ProvisionRepairAuthorized` & Fingerprint Determinism (`17` Tests — Rev 8 Correction A)** | `P10.1d` | **(1)** Shape A valid initial seed; **(2)** Shape B valid seed + one valid `ProvisionRepairAuthorized`; **(3)** Duplicate `ProvisionSeeded` -> `S2`; **(4)** Duplicate `ProvisionRepairAuthorized` -> `S2`; **(5)** Unexpected third provisioning audit -> `S2`; **(6)** Malformed recovery JSON -> `S2`; **(7)** Recovery record with wrong `companyId` -> `S2`; **(8)** Wrong `recoveryClassification` -> `S2`; **(9)** `s1VerificationPassed = false` -> `S2`; **(10)** Modified original `ProvisionSeeded` -> fingerprint mismatch/`S2`; **(11)** Modified `accounts`/`document_series` seed rows -> fingerprint mismatch/`S2`; **(12)** Unrelated unexpected audit entry -> Concept B `S2`; **(13)** `OriginalSeedReviewFingerprint` byte-for-byte identical across Shape A Phase 1 and Shape B retry after `ProvisionRepairAuthorized` commit; **(14)** Fingerprint changes after any original seed mutation; **(15)** Rejection after unexpected audit mutation; **(16)** Culture-independent canonical serialization (`en-US`/`de-DE`/`fr-FR`/`tr-TR`); **(17)** Repeated Shape B retry inserts zero duplicate `ProvisionRepairAuthorized` rows and never treats `ProvisionRepairAuthorized` alone as proof of Registry activation. |
| **7. Phase 1 / Phase 2 Separate Lock Lifetimes & Staleness (`14` Tests — Preserved from Rev 7)** | `P10.1d` | All 14 lock-lifetime, zero-open-connection during review, external mutation/Registry mutation/DB replacement/Backup-Restore conflict/abandoned lock during review, fingerprint validation, concurrent Phase 2 serialization (zero duplicate `ProvisionRepairAuthorized`), and Phase 2 lock timeout tests. |
| **8. Phase 1 / Phase 2 Actor Binding & Fresh Authorization Evaluation (`12` Tests — Rev 8 Correction B)** | `P10.1d` | **(1)** Actor-neutral Phase 1 returns zero authenticated identity claim; **(2)** Actor-neutral Phase 1 performs zero authorization decision; **(3)** Phase 2 obtains current actor context; **(4)** Phase 2 evaluates `IOperatorRecoveryAuthorizationPolicy` AFTER acquiring fresh `lock #2`, mandatory recovery, and all P3 eligibility/seed checks; **(5)** Authorization failure produces zero `ProvisionRepairAuthorized` event; **(6)** Authorization revocation before Phase 2 prevents activation; **(7)** Phase 1 proposed actor mismatch is rejected before Step 12 if Option B is selected; **(8)** `SelfAttested` identity never becomes authenticated identity (`authenticationVerified = false`); **(9)** `WindowsProcessIdentity` never becomes authenticated human identity (`authenticationVerified = false`); **(10)** Audit actor metadata (`operator_id`, `actorIdentitySource`, `authenticationVerified`, `authorizationMechanism`) accurately records the source; **(11)** Zero stale authorization result is reused from Phase 1; **(12)** Authorization policy exceptions fail closed with zero sensitive-data/credential leakage in audit JSON, exceptions, `Exception.Data`, or `ILogger`. |
| **9. Mandatory P9.4 Recovery vs. P3 Mutation Guarantees (`10` Tests — Rev 8 Correction C)** | `P10.1d` | **(1)** Mandatory `RecoverWorkspaceAsync` (Step 2) can perform a legitimate Category A mutation (e.g., rolling back an interrupted unrelated backup/restore op in `workspace_operations_log`) before P3 verification; **(2)** Subsequent P3 verification/authorization failure does NOT roll back valid Category A P9.4 recovery mutations; **(3)** Mandatory recovery failure (`REGISTRY_CORRUPT` / exception / unrecovered abandoned lock) prevents ALL Category B P3 audit writes and activation; **(4)** `ManualRecoveryRequired` prevents ALL P3 processing; **(5)** Registry activation (Tx B) cannot occur before `ProvisionRepairAuthorized` (Tx A) commits; **(6)** P3 audit write/commit failure rolls back Tx A and prevents Registry Tx B activation; **(7)** Retry after successful P9.4 recovery + P3 failure repeats idempotent P9.4 recovery and full P3 verification cleanly; **(8)** `ProvisionRepairAuthorized` and Registry state remain consistent across all 7 documented crash boundaries (including crash between Tx B commit and Step 18 read-back); **(9)** Zero P3-specific events are ever recorded as P9.4 `workspace_operations_log` events (and zero P9.4 events are written to `audit_logs`); **(10)** All existing P9.4 recovery tests and contracts remain completely unchanged and passing. |
| **10. P3 Full Crash/Retry Scenarios & Phase 9 Regressions (`20` P3 + `539` Regression Tests)** | `P10.1d` / All | All 20 P3 recovery & crash/retry scenarios (including Tx B commit + pre-read-back crash retry recognizing already-`Ready` state, post-commit read-back failure never rolling back `Ready -> Provisioning`, zero startup auto-activation, intentional deactivation preserved, zero PII leaks) + Desktop DI (`ValidateScopes`, `ValidateOnBuild`) + full `>= 539` Phase 9 regression suite. |

---

## 7. Remaining Limitations & Unresolved Questions

1. **No authenticated user/operator subsystem exists in LedgerDesk v1** (`DEC-P10-07.4` OPEN: fail-closed default vs. explicit PO-accepted single-machine unauthenticated limitation).
2. **No cross-database atomicity** between `company.db` (Tx A `ProvisionRepairAuthorized`) and `registry.db` (Tx B `Provisioning -> Ready`); truthful event naming + idempotent Shape B retry + authoritative Registry read-back manage the crash window (`DEC-P10-07.5` OPEN on whether any optional completion event is ever desired).
3. **Direct external SQL mutation of `registry.db`** (`UPDATE companies SET provisioning_state = 'Ready', is_active = 1`) remains outside the supported SQLite trust boundary.
4. **Intra-assembly `internal` boundary** in `LedgerDesk.Application` is enforced by private non-DI Composition-Root wiring + automated `ArchitectureBoundaryTests` reflection scan.
5. **Open PO decisions & preflight deliverables:** `DEC-P10-01`..`DEC-P10-08` (including `DEC-P10-07.2`, `DEC-P10-07.3`, `DEC-P10-07.4`, `DEC-P10-07.5`), Phase 1 actor-neutral Option A confirmation, `P10.1a` initial safe-key allowlist, `P10.1d` `SystemChartOfAccountsManifest` & default document-series prefix policy, and **`TAX-GATE-01`** all remain **OPEN**.

---

## 8. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- **Schema / Migration Authorization:** **NOT GRANTED.**
- **Authentication / Authorization Subsystem Implementation:** **NOT AUTHORIZED.**
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revisions 0 through 7 and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- No builds or tests were executed, and zero Git state was mutated in either repository.
- No implementation may begin until independent review completes, the Product Owner resolves the open decisions, and explicit written authorization is granted.

