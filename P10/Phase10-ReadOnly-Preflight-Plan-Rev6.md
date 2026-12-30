# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 6)

**Document ID:** `PREFLIGHT-P10-REV6`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Implementation & Migration Authorization:** **NOT GRANTED** *(All proposed schema, migration, and implementation items require separate explicit Product Owner approval and written authorization.)*
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`, `DEC-P10-07.2`, `DEC-P10-07.3`):** **ALL EXPLICITLY OPEN / NOT APPROVED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Historical Preservation, Verified Baselines & Revision History

### 1.1 Preservation Statement
- [Phase10-ReadOnly-Preflight-Plan-Rev0.md](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Phase10-ReadOnly-Preflight-Plan-Rev1.md](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Phase10-ReadOnly-Preflight-Plan-Rev2.md](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), [Phase10-ReadOnly-Preflight-Plan-Rev3.md](./Phase10-ReadOnly-Preflight-Plan-Rev3.md), [Phase10-ReadOnly-Preflight-Plan-Rev4.md](./Phase10-ReadOnly-Preflight-Plan-Rev4.md), and [Phase10-ReadOnly-Preflight-Plan-Rev5.md](./Phase10-ReadOnly-Preflight-Plan-Rev5.md) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 6 document supersedes Revision 5 solely as the active proposed planning specification resolving the two remaining independent-review findings.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `ab3107d61c8ad8bd7b603b2d5aa14c5070a0f312` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev6.md`) |

### 1.3 Revision History (Changes from Revision 5 to Revision 6)
| Correction | Revision 5 Finding Addressed | Resolution in Revision 6 |
|---|---|---|
| **Correction A — Application-Level Ownership of `Provisioning -> Ready`** | Revision 5 placed `MarkProvisioningReadyAsync` on the public DI-registered `ICompanyRegistryRepository`, allowing any unrelated Application service to inject and invoke the transition without performing `S1` verification. | Removed `CreateProvisioningAsync` and `MarkProvisioningReadyAsync` from public `ICompanyRegistryRepository`; introduced a dedicated **`internal interface ICompanyProvisioningRegistryStore`** (in `LedgerDesk.Application`) implemented exclusively by a separate **`internal sealed class CompanyProvisioningRegistryStore`** (in `LedgerDesk.DataAccess`), wired privately inside `ServiceCollectionExtensions` **without registering it in `IServiceCollection`**, paired with narrow `<InternalsVisibleTo>` and an automated Reflection boundary test in `ArchitectureBoundaryTests.cs`; specified the exact 9-step lock/recovery/`S1`/transition/verification sequence and all **13 required ownership & integration tests**; updated `P10.1d` allowlist counts explicitly (§2.5, §5, §7). |
| **Correction B — Operator-Confirmed P3 Recovery Procedure** | Revision 5 recommended `DEC-P10-07.2` Option 3 (No Durable Commitment) with operator-confirmed P3 recovery when the original request is unavailable, but did not specify eligibility prerequisites, operator review summary, durable audit evidence, transaction ordering, crash-after-audit retry, or cancellation/staleness behavior. | Defined the complete two-phase company-targeted P3 recovery protocol (`InspectP3RecoveryCandidateAsync` -> `ConfirmP3RecoveryActivationAsync`) with all **12 fail-closed eligibility prerequisites**, non-PII `P3RecoveryReviewSummary` (boolean PAN/GSTIN/TAN presence indicators, explicit non-cryptographic attestation warning, ephemeral `ReviewStateFingerprint`), durable **`ProvisionRepairActivated`** `audit_logs` record committed strictly **before** registry activation, Shape A/Shape B idempotent crash-after-audit retry (zero duplicate audit rows), cancellation/staleness/repeated-confirmation rules, and all **20 required P3 recovery tests** (§2.6, §7). |

---

## 2. Verified Architecture Facts, Security Analysis, Ownership Design & P3 Recovery

### 2.1 Verified Current Application Code & Architecture (`C:\LedgerDesk_repo\LedgerDesk` @ `b2fba7a`)
All Revision 5 source-verified facts remain intact, supplemented by inspection of project-visibility and capability-scoping conventions:
1. **`ICompanyRegistryRepository` & `CompanyRegistryRepository` (`ICompanyRegistryRepository.cs:1-17`, `CompanyRegistryRepository.cs:14-63`):** Currently strictly read-only (`WorkspaceRootDirectory`, `LogDirectory`, `IsRegistryInitializedAsync`, `GetRegisteredCompanyCountAsync`), registered as a singleton in `ServiceCollectionExtensions.cs:119`.
2. **Existing Narrow Internal Capability Precedent (`LedgerDesk.Persistence.csproj:23`, `WorkspaceMutexLock.cs:132-143`):** LedgerDesk already uses `<InternalsVisibleTo>` (`LedgerDesk.Persistence.csproj` exposes internals solely to `LedgerDesk.Integration.Tests`) and `internal` capability methods (`WorkspaceMutexLock.AcknowledgeAbandonedRecovery`) rather than widening public Application contracts or using runtime authorization tokens.
3. **Existing Project-Reference Matrix (`ArchitectureBoundaryTests.cs:202-211`, `.csproj` files):**
   - `LedgerDesk.Application` -> `[Domain, Calculations]` (`net10.0`, zero Persistence/DataAccess/DI refs, currently zero `<InternalsVisibleTo>`).
   - `LedgerDesk.DataAccess` -> `[Domain, Application, Persistence]` (`net10.0`, currently zero `<InternalsVisibleTo>`).
   - `LedgerDesk.Desktop` -> `[Domain, Application, Persistence, DataAccess, Reporting]` (`ServiceCollectionExtensions.cs` is the sole Composition Root).
   - `ArchitectureBoundaryTests.cs` already performs reflection-based assembly/type/constructor/field/property/method/local dependency scanning (`ARCH-TEST-04`).
4. **`IWorkspaceLockHandle` Ownership & Lifetime (`IWorkspaceLock.cs`, `WorkspaceMutexLock.cs`, `WorkspaceRecoveryService.cs`, `SqliteUnitOfWorkFactory.cs`):** Dedicated lock-owner thread; `IsHeld` atomic 5-state lifecycle; `WasAbandoned` & `IsAbandonedRecoveryCompleted` read-only properties; `WorkspaceRecoveryService` is the sole Persistence authority calling `AcknowledgeAbandonedRecovery`; `SqliteMigrationRunner` and `SqliteUnitOfWorkFactory` fail closed on unrecovered abandoned locks.
5. **Audit Schema (`company-schema.sql:207-231`, `IAuditLogRepository.cs`):** Strictly append-only (`trg_audit_logs_append_only_update/delete`); columns: `audit_log_id`, `entity_type`, `entity_id`, `operation`, `occurred_at`, `previous_state_json`, `new_state_json`, `reason`, `operator_id`.
6. **Preserved Verified Facts (Rev 2–5):** `FinancialYearStatus` strictly `Open = 0` / `Locked = 1` (`Reopened` is not a status); `DocumentSeriesType` (`10`), `DocumentSeriesResetPolicy` (`2`), `CompanySettingValueType` (`4`), `WorkspaceOperationType` (`2`: `Backup`, `Restore`); `60/60` `CHECK IN` drift guard; P9.4 `WorkspaceOperationsJournal.CommitRegistryRestoreAsync` (`L825`) sole production `INSERT INTO companies` while `workspace_operations_log` is `'Restore'`/`'TargetReplaced'`; `4` existing Phase 9 test files with raw `INSERT INTO companies`; P9.5 `DesktopStartupCoordinator` Case D recovery-before-migration ordering and `DEC-P95-02` no-auto-create on fresh startup.

---

### 2.2 Provisioning Recovery vs. Deactivation & Commitment Threat Model (Preserved from Rev 5)
- `registry.db` and `Companies/<uuid>/company.db` are separate SQLite files (`ATTACH` prohibited); neither `is_active = 0` nor an explicit `companyId` proves incomplete provisioning; automatic recovery NEVER treats `is_active = 0` as incomplete provisioning.
- **`DEC-P10-07` (OPEN):** Option A *(Recommended)* — proposed Registry Migration `0002` adds `companies.provisioning_state` (`'Provisioning'`, `'Ready'`); Option B — Registry v1 unchanged + multi-guard operator-confirmed repair; Option C *(Not Recommended)* — `workspace_operations_log` `'Provision'` expansion.
- **`DEC-P10-07.2` Commitment Strategy (OPEN):**
  - **Option 3 *(Recommended)* — No Durable Commitment:** Zero digest stored in `registry.db` (eliminates offline-guessing surface and key-management complexity); normal retry verifies directly against caller request; post-restart P3 without request uses the explicit operator-confirmed procedure in §2.6.
  - **Option 1 — Unkeyed SHA-256 (`provisioning_manifest_sha256` cleared to `NULL` on `Ready`):** Accidental-mismatch integrity check ONLY — explicitly **NOT** confidentiality, **NOT** offline-guessing resistant while persisted, and **NOT** authenticated.
  - **Option 2 *(Not Recommended)* — HMAC-SHA-256:** Evaluated across key generation, Windows DPAPI/Credential Manager, backup/restore portability, rotation, multi-workspace, and cross-machine recovery; DPAPI machine/user binding breaks offline `.abak` cross-machine restore portability.
- **Exhaustive 30-Table `S0`/`S1`/`S2` Inventory & Complete 6-Domain Manifest Reconstruction (Preserved from Rev 5):** `1` `schema_migrations` + `5` seed tables (`company_profile` [`23` cols], system `accounts` [`11` cols vs PO-approved manifest], initial `financial_years` [`9` cols], `10` default `document_series` [`12` cols], initial `audit_logs` [`9` cols]) + `24` Category 3 tables (`COUNT(*) = 0` in both `S0` and `S1`); NFC Unicode normalization, strict `null`-vs-`""`, canonical `Ordinal` array sorting (`systemAccounts` by `accountCode`, `documentSeries` by `documentType`), and fail-closed `S2` on any mismatch or version drift.

---

### 2.3 Honest SQLite vs. Application Lifecycle Enforcement & Path 2A / 2B (Preserved from Rev 5)
- SQLite triggers in `registry.db` **cannot** verify a separate `company.db` file; direct SQL `UPDATE companies SET provisioning_state = 'Ready', is_active = 1` succeeds in SQLite and is explicitly outside the supported trust boundary. **Neither Path 2A nor Path 2B is advertised as "full SQLite enforcement."**
- **`DEC-P10-07.3` (OPEN):**
  - **Path 2A:** Stronger SQLite insert guard (blocks direct `'Ready'` `INSERT` unless `workspace_operations_log` has an active `'Restore'` in `'TargetReplaced'` for exact `NEW.company_id`, rejecting stale/terminal or unrelated rows) + Application-controlled `Provisioning -> Ready`; zero P9.4 production edits; updates `4` existing Phase 9 test-fixture files.
  - **Path 2B:** SQLite state-invariant guards only (`Provisioning` invariants + `'Ready' -> 'Provisioning'` block) + Application/repository-controlled insertion & transition; zero P9.4 production or Phase 9 test-fixture edits.

---

### 2.4 Correction A — Enforced Application-Level Ownership of `Provisioning -> Ready` (Proposed `P10.1d` Design)

#### 2.4.1 Evaluation of Ownership Alternatives
| Alternative | Mechanism | Pros | Cons / Limitations | Verdict |
|---|---|---|---|---|
| **Alternative 1 *(Recommended)***: Dedicated `internal interface ICompanyProvisioningRegistryStore` + Separate `internal sealed class CompanyProvisioningRegistryStore` + Private Composition-Root Factory Wiring (NOT Registered in DI) + Automated Architecture Test | Split public `ICompanyRegistryRepository` (read & `Ready`-company lifecycle ONLY) from `internal interface ICompanyProvisioningRegistryStore` (`CreateProvisioningAsync`, `MarkProvisioningReadyAsync`). Implement exclusively in a separate `internal sealed class CompanyProvisioningRegistryStore` in `LedgerDesk.DataAccess`. Grant narrow `<InternalsVisibleTo>` from `Application` -> `DataAccess`/`Desktop`/tests and `DataAccess` -> `Desktop`/tests. In `ServiceCollectionExtensions`, instantiate `new CompanyProvisioningRegistryStore(...)` **privately inside the `ICompanyProvisioningService` factory lambda** — NEVER register `ICompanyProvisioningRegistryStore` in `IServiceCollection`. Enforce via automated `ArchitectureBoundaryTests` scan. | • Public Application API exposes **zero** transition methods.<br>• `serviceProvider.GetService<ICompanyProvisioningRegistryStore>()` is **`null`** (unrelated services cannot inject it!).<br>• `ICompanyRegistryRepository` does NOT implement it (cannot downcast!).<br>• Zero reflection hacks, zero service-locator tricks, zero forgeable DB/runtime tokens, zero circular project dependencies (preserves exact 7-project MSBuild DAG).<br>• Architecture test fails build immediately if any other type in `Application`, `DataAccess`, `Desktop`, `Persistence`, or `Reporting` references it. | Because `CompanyProvisioningService` and other Application services share the `LedgerDesk.Application` assembly, C# `internal` visibility alone cannot block an intra-assembly constructor parameter at compile time (though DI cannot resolve it, and `ArchitectureBoundaryTests` fails immediately if added). | **Recommended** — strongest practical enforcement compatible with the 7-project Clean Architecture DAG. |
| **Alternative 2**: Public `ICompanyProvisioningRegistryRepository` registered in DI + Architecture Test Only | Separate public interface registered in `IServiceCollection`, relying solely on a test to forbid other consumers. | No `<InternalsVisibleTo>` edits to `.csproj` files. | Exposes transition API publicly and makes it injectable from DI across the entire application; weaker encapsulation than Alternative 1. | Not recommended. |
| **Alternative 3**: Move provisioning orchestration into `LedgerDesk.Persistence` or `LedgerDesk.DataAccess` | Hide transition completely inside infrastructure assembly. | Compile-time hidden from `LedgerDesk.Application`. | Violates `ADR-002` Clean Architecture (business orchestration, COA seeding, profile/FY validation belong in `LedgerDesk.Application`, not Persistence/DataAccess). | Rejected. |

#### 2.4.2 Explicit Limitation & Enforcement Contract (Alternative 1)
- **Honest architectural limitation:** Within `LedgerDesk.Application`, C# `internal` access is assembly-scoped rather than single-class-scoped, so compile-time visibility alone cannot stop another class inside `LedgerDesk.Application` from naming `ICompanyProvisioningRegistryStore`.
- **Strongest practical multi-layer enforcement applied:**
  1. **Zero public API exposure:** Public `ICompanyRegistryRepository` contains zero provisioning-creation or `Provisioning -> Ready` transition methods.
  2. **Zero DI container availability:** `ICompanyProvisioningRegistryStore` is **never registered** in `IServiceCollection`; `ServiceCollectionExtensions` passes a privately constructed `CompanyProvisioningRegistryStore` solely to `CompanyProvisioningService`.
  3. **No downcast bypass:** `CompanyRegistryRepository` does **not** implement `ICompanyProvisioningRegistryStore`.
  4. **Explicit persistence disclaimer:** `ICompanyProvisioningRegistryStore` XML docs and contract explicitly state it performs narrow `registry.db` persistence ONLY and does **not** independently prove `company.db` `S1` state.
  5. **Automated Reflection Architecture Gate (`ArchitectureBoundaryTests.cs`):** Fails CI/tests if ANY type in `Application` other than `CompanyProvisioningService`, ANY type in `DataAccess` other than `CompanyProvisioningRegistryStore`, ANY type in `Desktop` other than `ServiceCollectionExtensions`, or ANY type in `Domain`/`Calculations`/`Persistence`/`Reporting` references `ICompanyProvisioningRegistryStore` or exposes a public `MarkProvisioningReady*` method.

#### 2.4.3 Exact 9-Step Lock, Verification & Transition Sequence
All steps execute sequentially under **one caller-held exclusive `IWorkspaceLockHandle`** acquired once at `CompanyProvisioningService` entry and released strictly in Step 9 after every SQLite connection is closed:

| Step | Action | Transaction / Lock State | Expected Row / Concurrency & Failure Behavior |
|---|---|---|---|
| **1. Acquire Exclusive Workspace Lock** | `_workspaceLock.AcquireAsync(lockTimeout, ct)` (`await using`) | Exclusive cross-process & in-process OS mutex held through Step 9 | Timeout or OS ACL failure -> `WorkspaceLockUnavailableException`; zero DB writes. |
| **2. Mandatory Abandoned Recovery & Conflict Check** | If `lockHandle.WasAbandoned`, call `IWorkspaceRecoveryService.RecoverWorkspaceAsync(lockHandle, ct)` FIRST; verify `!WasAbandoned || IsAbandonedRecoveryCompleted`; check `ManualRecoveryRequiredCompanyIds.Count == 0` and zero active/deferred Backup/Restore operations targeting `companyId` | Under held `lockHandle`; zero company writes before recovery completes | `REGISTRY_CORRUPT`, `ManualRecoveryRequired`, unacknowledged abandoned lock, or active conflicting Backup/Restore -> **fail closed** immediately; zero mutations. |
| **3. Inspect & Validate Registry Row** | Read-only `InspectRegistrySchemaAsync` (migrate registry if `CurrentVersion == 0` ONLY during explicit `ProvisionCompanyAsync`, never during repair/recovery); open `CreateRegistryUnitOfWorkAsync(lockHandle)` (`BEGIN IMMEDIATE`): insert `(Provisioning, is_active = 0, last_opened_at = NULL)` via `_provisioningRegistryStore.CreateProvisioningAsync` on new creation, OR verify existing row is `(Provisioning, is_active = 0, last_opened_at = NULL)` with exact `database_path` on retry/repair; `COMMIT` & dispose `regUow` | Registry `BEGIN IMMEDIATE` (Tx #1); connection closed before opening `company.db` | PK conflict / invalid state / `Ready` deactivated company -> rollback & fail closed. `Ready` + active + matching idempotent retry -> return idempotently without mutation. |
| **4. Open & Validate Target Company Database** | Validate `companyId` via `CompanyIdValidator` + `WorkspacePathGuard` (in Persistence); call `InspectCompanySchemaAsync(companyId)` -> migrate via `MigrateCompanyAsync(companyId, lockHandle)` on `ProvisionCompanyAsync`/P0–P1 retry (for P3 operator confirmation, `CurrentVersion` MUST already equal `LatestVersion` — no auto-migration) | Under held `lockHandle` | Corrupt DB, checksum mismatch, incompatible/unsupported schema version -> **fail closed**, leaving Registry `(Provisioning, 0)`. |
| **5. Exhaustive 30-Table `S1` Seed Verification** | Open `CreateCompanyUnitOfWorkAsync(companyId, lockHandle)` (`BEGIN IMMEDIATE`, Tx #2): verify all `24` Category 3 tables empty (`COUNT(*) = 0`) and inspect all `5` Category 2 seed tables (`S0` -> atomic 5-group seed + `COMMIT`, then verify `S1`; `S1` -> pass; `S2` -> rollback & **fail closed**). *(For P3 operator-confirmed recovery, commit `ProvisionRepairActivated` audit entry in Tx #2 strictly AFTER `S1` passes and BEFORE Step 7 — see §2.5.4!)* Dispose `compUow`. | Single atomic Company `BEGIN IMMEDIATE` (Tx #2); closed before Step 7 | Any `S2` failure or audit-write failure rolls back Tx #2 -> **Registry stays `(Provisioning, 0)`** (zero activation!). Crash after Tx #2 commit leaves a cleanly recoverable P3 `Provisioning` row! |
| **6. Commitment / Caller-Request Verification** | Under `DEC-P10-07.2` Option 1: reconstruct canonical 6-domain manifest and verify `SHA256 == companies.provisioning_manifest_sha256` (and caller request if present). Under recommended Option 3: compare directly against caller request on normal retry, or verify operator confirmation & `ReviewStateFingerprint` on P3 recovery (§2.5). | Under held `lockHandle` | Mismatch or missing/invalid commitment -> **fail closed (`S2`)**, leaving Registry `(Provisioning, 0)`. |
| **7. Controlled Registry Transition (`Provisioning -> Ready`)** | Open `CreateRegistryUnitOfWorkAsync(lockHandle)` (`BEGIN IMMEDIATE`, Tx #3); call `_provisioningRegistryStore.MarkProvisioningReadyAsync(regUow, companyId, _timeProvider.GetUtcNow(), ct)` executing `UPDATE companies SET provisioning_state = 'Ready', is_active = 1, updated_at = @utc [, provisioning_manifest_sha256 = NULL] WHERE company_id = @id AND provisioning_state = 'Provisioning' AND is_active = 0;`; assert **exact `1` affected row**; `COMMIT` & dispose `regUow`. | Registry `BEGIN IMMEDIATE` (Tx #3); serialized by `lockHandle` | Affected rows `!= 1` (stale/duplicate/already-Ready/missing) -> rollback & fail safely (`PROVISIONING_TRANSITION_CONFLICT`). |
| **8. Verify Final Registry State** | Read `companies` row back via `ICompanyRegistryRepository.GetByIdAsync` under held `lockHandle` and assert `ProvisioningState == Ready && IsActive == true` (and `Commitment == null` if Option 1). | Read-only under held `lockHandle` | **If Step 7 committed but Step 8 read-back fails (e.g., transient I/O):** Do **NOT** attempt `'Ready' -> 'Provisioning'` (forbidden by trigger) and do **NOT** falsely report pre-activation failure; throw sanitized `ProvisioningPostCommitVerificationException` directing caller to re-query registry state (subsequent idempotent check observes committed `(Ready, 1)` cleanly). |
| **9. Release Exclusive Workspace Lock** | `await using` disposes `lockHandle` strictly after all connections are closed. | Lock released | Guaranteed deterministic release even on exception. |

**Invariant:** Any failure, exception, cancellation, or incomplete `S1` verification in Steps 1–6 leaves the registry row strictly in **`Provisioning` and `is_active = 0`**.

---

### 2.5 Correction B — Operator-Confirmed P3 Recovery Procedure (When Original Provisioning Request Is Unavailable)

> **Explicit Governance Principle:** Under recommended `DEC-P10-07.2` Option 3 (No Durable Commitment), when a process crashes at **P3** (after `company.db` seeding committed, before final registry activation) and restarts, the in-memory original provisioning request is unavailable. **Operator confirmation is a human-authorized recovery decision — it is NOT cryptographic proof that persisted values match the original caller request.** P3 companies are **NEVER** auto-activated at startup.

#### 2.5.1 All 12 Fail-Closed P3 Eligibility Prerequisites
Both Phase 1 (`InspectP3RecoveryCandidateAsync`) and Phase 2 (`ConfirmP3RecoveryActivationAsync`) verify ALL **12** prerequisites inside the held `IWorkspaceLockHandle` — **any single unmet prerequisite fails closed immediately** (company ID existence alone is NEVER proof of completion):

1. **Registry state:** `companies` row exists for `companyId` with `provisioning_state == CompanyProvisioningState.Provisioning`, `is_active == false`, and `last_opened_at == null`.
2. **Cross-DB identity agreement:** Valid lowercase UUID v4 `companyId` matches `registry.companies.company_id`, `database_path == "Companies/" + companyId + "/company.db"`, `audit_logs.entity_id == companyId`, and `company_profile.company_name == registry.companies.company_name`.
3. **Supported company schema version:** `InspectCompanySchemaAsync(companyId)` passes with exact current latest schema version (`v2`) — zero pending migrations, zero future version, zero checksum/history errors.
4. **Exhaustive 30-table `S1` verification:** All `24` Category 3 tables have `COUNT(*) = 0`, and all `5` Category 2 seed tables pass field-by-field `S1` checks.
5. **Approved compiled manifest conformance:** `accounts` matches `SystemChartOfAccountsManifest` 1-to-1 (`is_system = 1, is_active = 1`, resolved parent FK graph), all `10` `DocumentSeriesType` default `document_series` rows match schema/manifest defaults (`next_number = 1`, `allocated_count = 0`, `is_default = 1`, `is_active = 1`), and `audit_logs` contains valid `ProvisionSeeded` (Shape A: `1` row; or Shape B post-audit-commit crash retry: `2` rows [`ProvisionSeeded` + `ProvisionRepairActivated`]).
6. **Zero operational activity:** All `24` Category 3 tables empty, zero document-series allocations (`allocated_count == 0`, `next_number == 1`), and `updated_at == created_at` across all seed tables.
7. **Zero partial, duplicate, altered, or contradictory seed data:** Any `S2` anomaly fails closed immediately with zero destructive cleanup.
8. **Zero intentional-deactivation misclassification:** `provisioning_state` is strictly `'Provisioning'` (never `'Ready'`), `last_opened_at IS NULL`, and zero `CompanyDeactivated` rows exist in `audit_logs`.
9. **No conflicting workspace operation:** Zero active/non-terminal Backup or Restore rows (and zero `ManualRecoveryRequired` rows) targeting `companyId` in `workspace_operations_log`.
10. **Exclusive workspace lock held:** Active owned `IWorkspaceLockHandle` for the workspace.
11. **Mandatory abandoned-operation recovery completed:** If `lockHandle.WasAbandoned`, `IWorkspaceRecoveryService.RecoverWorkspaceAsync(lockHandle)` completed and `lockHandle.IsAbandonedRecoveryCompleted == true`.
12. **Authorized operator identity:** Non-empty, trimmed, NFC-normalized `OperatorId` passing Application operator-authorization validation.

#### 2.5.2 Operator Confirmation Experience (Phase 1 Review Summary — Non-PII, Company-Targeted)
`ICompanyProvisioningService.InspectP3RecoveryCandidateAsync(companyId, operatorId, ct)` returns an immutable `P3RecoveryReviewSummary` displayed to the operator before confirmation:
- **Displayed Fields:**
  1. `CompanyId` (exact canonical UUID v4)
  2. `CompanyName` and `TradeName`
  3. **Sensitive-ID presence indicators ONLY:** `HasPan` (`bool`), `HasGstin` (`bool`), `HasTan` (`bool`) — does **NOT** unnecessarily expose full raw PAN, GSTIN, TAN, or full street address in review summaries, diagnostics, or logs!
  4. `StateName`, `StateCode`, and `CountryCode`
  5. Initial Financial Year `Label`, `StartDate`, and `EndDate`
  6. System COA verification result (`Passed`, `SystemCoaManifestVersion`, `VerifiedAccountCount`)
  7. Document-series verification result (`Passed`, `DefaultDocumentSeriesManifestVersion`, `VerifiedSeriesCount = 10`)
  8. Initial audit-record verification result (`Passed`, `SeededAtUtc`, `SeededByOperatorId`)
  9. Registry `ProvisioningState` (`Provisioning`) and `IsActive` (`false`)
  10. `OriginalRequestUnavailableReason` (exact factual reason why original caller input is unavailable)
  11. Explicit `NonCryptographicAttestationNotice`: *"Original provisioning request input is unavailable after restart and cannot be independently reconstructed or cryptographically authenticated. Confirming activation records your explicit operator recovery decision based on the persisted seed summary above."*
  12. Ephemeral `ReviewStateFingerprint` (in-memory SHA-256 of the reconstructed canonical 6-domain manifest read during Phase 1 — NEVER persisted in `registry.db` — passed back in Phase 2 to detect any data change between review and confirmation!).
- **Company-targeted confirmation requirement:** Phase 2 (`ConfirmP3RecoveryActivationAsync`) requires the operator to submit **`ConfirmedCompanyId == CompanyId`** (rejecting generic or mismatched confirmations so another company can never be accidentally activated!), explicit `ConfirmActivation == true`, `ExpectedReviewStateFingerprint`, validated `OperatorId`, and validated non-empty `Reason`.

#### 2.5.3 Durable Audit Evidence (`ProvisionRepairActivated`) & Crash-Safe Transaction Ordering
- **Compatible with existing `audit_logs` schema (`company-schema.sql:207-231` — zero schema changes required):**
  - `EntityType`: `"CompanyProvisioning"`
  - `EntityId`: canonical lowercase UUID v4 `companyId`
  - `Operation`: `"ProvisionRepairActivated"`
  - `OccurredAtUtc`: `_timeProvider.GetUtcNow()` (UTC)
  - `PreviousStateJson`: strictly `null` (`SQL NULL`)
  - `NewStateJson`: canonical UTF-8 JSON produced by `AuditPayloadSerializer` (§4.1.2) containing **zero PAN, GSTIN, TAN, address, or sensitive profile values**:
    ```json
    {"companyId":"<uuid>","companySchemaVersion":2,"defaultDocumentSeriesManifestVersion":"<v>","originalCallerInputAvailable":false,"recoveryClassification":"P3","s1VerificationPassed":true,"systemCoaManifestVersion":"<v>"}
    ```
  - `Reason`: validated non-empty operator-supplied reason (trimmed, NFC-normalized)
  - `OperatorId`: validated non-empty operator identity (trimmed, NFC-normalized)
- **Mandatory Audit-Before-Activation Transaction Ordering & Crash Behavior:**
  1. **Tx A (`company.db` `BEGIN IMMEDIATE`):** Revalidate ALL 12 P3 prerequisites + `ReviewStateFingerprint`. Inspect `audit_logs`:
     - **Shape A (normal P3 — exact `1` `ProvisionSeeded` row):** Insert `ProvisionRepairActivated` via `IAuditLogRepository.AppendAsync` -> **`COMMIT` Tx A** -> close `compUow`. *(If Tx A fails or rolls back: ZERO audit row written, **activation MUST NOT occur**, registry remains `(Provisioning, 0)`!)*
     - **Shape B (retry after crash *between* Tx A audit commit and Tx B registry commit — exact `2` rows: `1` `ProvisionSeeded` + `1` `ProvisionRepairActivated` for `companyId` with `s1VerificationPassed = true` and `recoveryClassification = "P3"`):** Verify all other `S1` invariants + unchanged fingerprint and **skip inserting a duplicate `ProvisionRepairActivated` row** -> close `compUow` -> proceed to Tx B!
  2. **Tx B (`registry.db` `BEGIN IMMEDIATE`):** Invoke `_provisioningRegistryStore.MarkProvisioningReadyAsync(regUow, companyId, _timeProvider.GetUtcNow(), ct)` -> assert exact `1` row updated -> `COMMIT` -> verify final `(Ready, is_active = 1)` state -> release `IWorkspaceLockHandle`.

#### 2.5.4 Confirmation, Cancellation, Staleness & Idempotency Rules
- **Explicit cancellation (`ConfirmActivation == false`):** Immediate no-op; zero audit rows written; registry stays `(Provisioning, is_active = 0)`.
- **Invalid/missing `OperatorId` or `Reason`:** Rejected with `ApplicationValidationException`; zero audit writes; zero activation.
- **Wrong `ConfirmedCompanyId`:** Rejected with `ApplicationValidationException("P3_CONFIRMATION_COMPANY_MISMATCH")`; zero audit writes; zero activation.
- **Changed data after Phase 1 review:** Phase 2 revalidates complete `S1` AND compares freshly reconstructed fingerprint against `ExpectedReviewStateFingerprint`; any drift throws `BusinessRuleViolationException("P3_REVIEW_STALE_DATA_CHANGED")` — invalidating the prior review with zero audit writes and zero activation!
- **Repeated confirmation after activation:** Registry is already `Ready`; Phase 2 sees `provisioning_state == 'Ready'` and rejects/terminates safely with **zero duplicate `ProvisionRepairActivated` audit rows** and **zero mutation to `is_active`** (preserving intentional deactivation!).
- **Startup behavior:** `DesktopStartupCoordinator` NEVER auto-activates P3 companies.

---

## 3. Milestone Dependencies & Execution Order (Preserved from Rev 2–5)

- **Mandatory Technical DAG:** `P10.1a` depends only on Phase 9 (`b2fba7a`); `P10.1b`, `P10.1c`, and `P10.1d` each depend on `P10.1a`'s shared primitives (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and Phase 9 repositories; `P10.2` depends on `P10.1b` + `P10.1c` + `P10.1d`; `P10.3` depends on `P10.1a`; `P10.4` depends on `P10.1c` + `P10.2` + `P10.3`; `P10.5` depends on `P10.1c` + `P10.2` + `P10.4`; `P10.6` depends on `P10.1a`–`P10.5`.
- **Recommended Sequential Execution Order (`DEC-P10-01` Option A):** `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`.

---

## 4. First-Milestone Scope (`P10.1a`) & Follow-On Contracts (Preserved from Rev 4/5)

- **`P10.1a` (`8` files):** `ApplicationExceptions.cs`, `AuditPayloadSerializer.cs` (`net10.0` BCL only, recursive `Ordinal` sorting, duplicate-key rejection, pure `UInt128`/`decimal.GetBits` + unified RFC 8259 `JsonElement` numeric normalization with `effectiveExponent = explicitExponent - fractionalDigitCount`, `|explicitExponent| <= 1_000`, `10e-29 == 1e-28`, zero `float`/`double`), `CompanySettingRedactionPolicy.cs`, `ICompanySettingsService.cs`, `CompanySettingsService.cs` (`PO-2` atomic `company_settings` + `audit_logs`), Desktop DI & `CompositionRootAndLoggingTests.cs`.
- **`P10.1b` (`7` files):** `FinancialYearService` (`FinancialYearStatus.Open`/`Locked` only, `FinancialYearActivitySummaryRecord` across 7 tables, audited `LockAsync` & `ReopenAsync`).
- **`P10.1c` (`5` files under Option A):** `DocumentSeriesService` (FY-locked guard across all 6 lifecycle mutations + transactional `IUnitOfWork` allocation overloads).

---

## 5. Updated & Recounted Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

- **`P10.1a`:** **`8` files** (`2` Modified + `6` New) — unchanged.
- **`P10.1b`:** **`7` files** (`4` Modified + `3` New) — unchanged.
- **`P10.1c` (`DEC-P10-06` Option A):** **`5` files** (`2` Modified + `3` New) — unchanged.

### Updated `P10.1d` Allowlist (Accounting Explicitly for Correction A's Internal Ownership Boundary: `+5` Files Over Rev 5 Base)

#### Base `P10.1d` (`DEC-P10-07` Option B — Registry v1 Unchanged): Exact **`16` Files (`8` Modified + `8` New)**
| # | Action | File Path | Why Required |
|---|---|---|---|
| 1 | Modify | `src/LedgerDesk.Application/LedgerDesk.Application.csproj` | Add narrow `<InternalsVisibleTo>` (`DataAccess`, `Desktop`, `Desktop.Tests`, `Integration.Tests`) for internal `ICompanyProvisioningRegistryStore` |
| 2 | Modify | `src/LedgerDesk.DataAccess/LedgerDesk.DataAccess.csproj` | Add narrow `<InternalsVisibleTo>` (`Desktop`, `Desktop.Tests`, `Integration.Tests`) for internal `CompanyProvisioningRegistryStore` |
| 3 | Modify | `src/LedgerDesk.Application/Abstractions/ICompanyRegistryRepository.cs` | Public Registry read & `Ready`-company lifecycle contracts ONLY (zero provisioning transition methods) |
| 4 | Modify | `src/LedgerDesk.DataAccess/Repositories/CompanyRegistryRepository.cs` | Implement public `ICompanyRegistryRepository` ONLY (does NOT implement `ICompanyProvisioningRegistryStore`) |
| 5 | Modify | `src/LedgerDesk.DataAccess/Repositories/DapperRepositoryHelper.cs` | Add `DatabaseKind.Registry` UoW & locked RO execution helpers |
| 6 | Modify | `src/LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs` | Wire `CompanyProvisioningService` with private `CompanyProvisioningRegistryStore` instance (NEVER register `ICompanyProvisioningRegistryStore` in DI) |
| 7 | Modify | `tests/LedgerDesk.Desktop.Tests/Composition/CompositionRootAndLoggingTests.cs` | Verify `ICompanyProvisioningService` resolves and `GetService<ICompanyProvisioningRegistryStore>()` is `null` |
| 8 | Modify | `tests/LedgerDesk.Desktop.Tests/Architecture/ArchitectureBoundaryTests.cs` | Automated reflection boundary test enforcing sole ownership of `ICompanyProvisioningRegistryStore` |
| 9 | New | `src/LedgerDesk.Application/Abstractions/ICompanyProvisioningRegistryStore.cs` | Internal narrow persistence interface (`CreateProvisioningAsync`, `MarkProvisioningReadyAsync`) |
| 10 | New | `src/LedgerDesk.DataAccess/Repositories/CompanyProvisioningRegistryStore.cs` | Internal sealed implementation in `LedgerDesk.DataAccess` |
| 11 | New | `src/LedgerDesk.Application/Services/CompanyIdValidator.cs` | Pure canonical lowercase RFC 4122 UUID v4 validator |
| 12 | New | `src/LedgerDesk.Application/Services/SystemChartOfAccountsManifest.cs` | Immutable PO-approved system COA + default document-series manifest definitions |
| 13 | New | `src/LedgerDesk.Application/Abstractions/Services/ICompanyProvisioningService.cs` | Provisioning + `InspectP3RecoveryCandidateAsync` / `ConfirmP3RecoveryActivationAsync` + `P3RecoveryReviewSummary` contracts |
| 14 | New | `src/LedgerDesk.Application/Services/SystemChartOfAccountsSeeder.cs` | Deterministic COA seeder |
| 15 | New | `src/LedgerDesk.Application/Services/CompanyProvisioningService.cs` | 9-step crash-safe provisioning, abandoned-lock recovery, `S0`/`S1`/`S2` verification & two-phase P3 operator recovery |
| 16 | New | `tests/LedgerDesk.Integration.Tests/Application/CompanyProvisioningServiceTests.cs` | Ownership/ordering tests (`13`), manifest reconstruction tests (`20`), and P3 operator-recovery tests (`20`) |

- **Under `DEC-P10-07` Option A + Insert Path 2B (`+8` core migration/enum files):** Exact **`24` files** (`14` Modified + `10` New — adding `docs/database/registry-schema.sql`, `0002_CompanyProvisioningState.sql`, `MigrationScriptDefinition.cs`, `CompanyProvisioningState.cs`, `SqlEnumCodec.cs`, `DapperTypeHandlerRegistrar.cs`, `DapperTypeHandlersAndEnumCodecTests.cs` [`61/61`], `SqliteMigrationRunnerTests.cs`).
- **Under `DEC-P10-07` Option A + Insert Path 2A (`+8` core migration/enum files + `+4` Phase 9 test-fixture updates):** Exact **`28` files** (`18` Modified + `10` New — additionally updating `PersistenceFoundationTests.cs`, `DatabaseSchemaTriggersIntegrationTests.cs`, `WorkspaceBackupAndRestoreTests.cs`, `DesktopStartupAndSmokeTestTests.cs`).

---

## 6. Product Owner Decisions (ALL EXPLICITLY OPEN / NOT APPROVED)

All decisions remain **OPEN / NOT APPROVED**:
- **`DEC-P10-01` (OPEN):** Milestone split & execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d` Option A recommended).
- **`DEC-P10-02` (OPEN):** Extend `ICompanyRegistryRepository` (Option A recommended, keeping transition methods strictly on internal `ICompanyProvisioningRegistryStore`) vs. separate read/write repos (Option B).
- **`DEC-P10-03` (OPEN):** Wiring `LedgerDesk.Calculations` engines (`ApplicationCalculationEngines` facade Option A recommended).
- **`DEC-P10-04` (OPEN):** Unambiguous `company_settings` redaction policy (fail-closed default-redact + safe-key allowlist + mandatory denylist override + `IsSensitive` flag Option A recommended; unconditional redaction Option B; fail-open Option C).
- **`DEC-P10-05` (OPEN):** Financial-year lock with unposted drafts (fail-closed block Option A recommended).
- **`DEC-P10-06` (OPEN):** `document_series` locked-FY enforcement (`DocumentSeriesService` Option A recommended vs. Company Migration `0003` Option B).
- **`DEC-P10-07` (OPEN):** Proposed Registry Migration `0002` `companies.provisioning_state` (Option A recommended) vs. Registry v1 unchanged (Option B) vs. `workspace_operations_log` `'Provision'` (Option C):
  - **`DEC-P10-07.2` (OPEN — Commitment Strategy):** Option 3 (No Durable Commitment + operator-confirmed P3 recovery §2.5 — recommended) vs. Option 1 (Unkeyed SHA-256 integrity-only digest cleared on `Ready`) vs. Option 2 (HMAC-SHA-256 — not recommended).
  - **`DEC-P10-07.3` (OPEN — Insert Guard):** Path 2A (Restore-restricted direct `Ready` insert guard; `28` files) vs. Path 2B (State-invariant guards only + Application-controlled insertion; `24` files).
- **`DEC-P10-08` (OPEN):** `document_series` lifecycle audit logging (all 6 admin mutations Option A recommended).
- **`TAX-GATE-01` (OPEN):** Mandatory external statutory compliance gate before production release.

---

## 7. Complete Verification & Test Strategy (Including All New Ownership & P3 Tests)

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1–4. Canonical Numeric/JSON, Audited Settings, FY Governance & Document-Series Governance** | `P10.1a`–`P10.1c` | Preserved in full from Revision 5 (all 8 numeric determinism categories incl. `10e-29 == 1e-28` & extreme exponents; atomic settings + redaction + privacy; 7-table FY shrink & `Open`/`Locked` + `ReopenAsync`; document-series locked-FY + concurrency + convention test). |
| **5. All 13 Application Ownership & Transition-Ordering Tests (Correction A)** | `P10.1d` | **(1)** Architecture test proves only `CompanyProvisioningService` owns `ICompanyProvisioningRegistryStore` in `Application`; **(2)** Unrelated Application service cannot inject `ICompanyProvisioningRegistryStore` (`GetService<ICompanyProvisioningRegistryStore>() == null` and `ICompanyRegistryRepository` does not implement it); **(3)** Public Application assembly surface exposes zero unrestricted `Provisioning -> Ready` transition methods; **(4)** Negative architecture-test assertion proving a synthetic/unauthorized consumer is detected; **(5)** Service cannot call `MarkProvisioningReadyAsync` before `S1` verification completes; **(6)** Any `S1` failure prevents transition; **(7)** Missing or expired/disposed `IWorkspaceLockHandle` prevents transition; **(8)** Unrecovered abandoned lock prevents transition until `RecoverWorkspaceAsync` completes; **(9)** Transition checks exact `companyId` and `provisioning_state == Provisioning`; **(10)** Stale or duplicate transition (`affected != 1`) fails safely; **(11)** Crash after company DB commit leaves recoverable `(Provisioning, 0)` row; **(12)** Successful verification + transition yields `(Ready, is_active = 1)`; **(13)** Any failure before activation leaves company inactive (`is_active = 0`). |
| **6. All 20 Operator-Confirmed P3 Recovery Tests (Correction B)** | `P10.1d` | **(1)** Eligible P3 with successful company-targeted operator confirmation -> `ProvisionRepairActivated` committed before Registry `(Ready, 1)`; **(2)** Eligible P3 with cancellation (`ConfirmActivation = false`) -> stays `(Provisioning, 0)`, zero audit rows; **(3)** Missing/blank `OperatorId` -> rejected; **(4)** Missing/blank/invalid `Reason` -> rejected; **(5)** Wrong `ConfirmedCompanyId` -> rejected (`P3_CONFIRMATION_COMPANY_MISMATCH`); **(6)** `S1` failure -> rejected; **(7)** Missing seed group -> rejected; **(8)** Extra or altered seed rows -> rejected; **(9)** Operational activity in ANY of 24 Category 3 tables -> rejected; **(10)** Unsupported/outdated/future company schema version -> rejected; **(11)** Conflicting active Backup/Restore or `ManualRecoveryRequired` workspace op -> rejected; **(12)** Workspace lock unavailable -> rejected; **(13)** Injected `audit_logs` write failure -> rolled back, zero activation; **(14)** Crash after `ProvisionRepairActivated` audit commit but before Registry activation -> leaves `(Provisioning, 0)` with 1 `ProvisionRepairActivated` row; **(15)** Retry after that crash (Shape B) -> succeeds without inserting a duplicate `ProvisionRepairActivated` audit row; **(16)** Repeated confirmation after already `Ready` -> safely rejected/idempotent, zero duplicate audit rows; **(17)** Data modified in `company.db` after Phase 1 review -> Phase 2 rejects stale `ReviewStateFingerprint` (`P3_REVIEW_STALE_DATA_CHANGED`); **(18)** Startup (`DesktopStartupCoordinator`) NEVER auto-activates a P3 `Provisioning` company; **(19)** Intentionally deactivated company (`Ready`, `is_active = 0`) is NEVER misclassified as P3; **(20)** Negative privacy assertions proving zero PAN, GSTIN, TAN, or full address leak into `audit_logs.new_state_json`, exceptions, `Exception.Data`, or captured `ILogger` logs. |
| **7. Manifest Reconstruction (`20` cases) & Direct SQL (`10` cases) + Phase 9 Regressions** | `P10.1d` / All | Preserved in full from Revision 5 (§7 Rows 5, 6, 7), including stale/unrelated restore-row rejection under Path 2A, rooted-keeper abandoned-mutex recovery, P9.5 Case D pending-migration test, cross-company isolation, Desktop DI (`ValidateScopes`, `ValidateOnBuild`), and full `>= 539` Phase 9 regression suite. |

---

## 8. Remaining Limitations & Unresolved Questions

1. **Intra-assembly `internal` boundary limitation:** Because `CompanyProvisioningService` resides in `LedgerDesk.Application` alongside other Application services, compile-time `internal` visibility is backed by non-DI private wiring (`GetService<ICompanyProvisioningRegistryStore>() == null`) AND an automated `ArchitectureBoundaryTests` reflection scan rather than a separate assembly.
2. **Direct SQL trust boundary:** SQLite alone cannot block direct SQL `UPDATE companies SET provisioning_state = 'Ready', is_active = 1`; direct external database editing remains outside the supported trust boundary.
3. **Operator confirmation epistemic limit:** Under recommended `DEC-P10-07.2` Option 3, operator confirmation is a documented human recovery decision, not cryptographic proof of the unavailable original caller request.
4. **Open decisions & preflight deliverables:** All 8 PO decisions (`DEC-P10-01`..`DEC-P10-08`, plus `DEC-P10-07.2` & `DEC-P10-07.3`), `P10.1a` initial safe-key allowlist (if `DEC-P10-04` Option A), `P10.1d` `SystemChartOfAccountsManifest` & default document-series prefix policy, and **`TAX-GATE-01`** remain **OPEN**.

---

## 9. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- **Schema / Migration Authorization:** **NOT GRANTED.**
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revisions 0, 1, 2, 3, 4, and 5 and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- Implementation may begin **only** after independent review completes, the Product Owner resolves the open decisions, and explicit written authorization is granted.

