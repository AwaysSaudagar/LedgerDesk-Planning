# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 2)

**Document ID:** `PREFLIGHT-P10-REV2`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Implementation Authorization:** **NOT GRANTED**
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`):** **ALL EXPLICITLY OPEN / NOT APPROVED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Historical Preservation, Baselines & Revision History

### 1.1 Preservation Statement
- [Phase10-ReadOnly-Preflight-Plan-Rev0.md](./Phase10-ReadOnly-Preflight-Plan-Rev0.md) and [Phase10-ReadOnly-Preflight-Plan-Rev1.md](./Phase10-ReadOnly-Preflight-Plan-Rev1.md) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 2 document supersedes Revision 1 solely as the active proposed planning specification addressing the five technical corrections identified during independent review of Revision 1.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `a2c3c1f97220f393f4aacc82acdc4514013e7560` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev2.md`) |

### 1.3 Revision History (Changes from Revision 1 to Revision 2)
| Correction | Revision 1 Defect Identified | Resolution in Revision 2 |
|---|---|---|
| **Correction 1** | Under Registry v1 (`DEC-P10-07` Option B), Revision 1 relied too loosely on caller-supplied `companyId` for Case P3 repair without proving complete safeguards against accidentally resurrecting an intentionally deactivated company, and did not evaluate all three `DEC-P10-07` options uniformly across all 8 required safety dimensions. | Re-evaluated `DEC-P10-07` Options A, B, and C across all 8 mandatory criteria (crash windows, positive identification, deactivation preservation, retry/idempotency, concurrency, cross-DB consistency, abandoned-lock recovery, corrupt/ambiguous failure handling). Explicitly established that `is_active = 0` and an explicit `companyId` alone NEVER prove incomplete provisioning, added strict multi-guard operator-confirmed safeguards for Option B, and clearly documented Option A's trade-offs while keeping `DEC-P10-07` OPEN (§2.2, §6). |
| **Correction 2** | Revision 1's Sub-case 6a/6b seed verification checked only `company_profile`, `accounts`, and `financial_years` before writing/resuming, omitting deterministic verification of all 10 default `document_series` rows, the initial `audit_logs` row, expected identities/relationships, and distinguishing clean-unseeded (`S0`) vs. fully-seeded (`S1`) vs. partial/contradictory/corrupt (`S2`) states. | Defined a complete, schema-grounded 5-group Initial Seed Verification Contract (`company_profile`, system `accounts`, initial `financial_years`, all 10 `DocumentSeriesType` `document_series` rows using verified schema defaults, and initial `audit_logs` row) with exact `S0`/`S1`/`S2` state classification and deterministic retry behavior without inventing unapproved COA codes or document-series prefixes (§2.3). |
| **Correction 3** | Revision 1's ASCII graph showed `P10.1d` branching parallel to `P10.1b`–`c` immediately after `P10.1a`, creating an apparent contradiction with `DEC-P10-01` Option A's sequential execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d`). | Explicitly separated **A. Mandatory Technical Dependencies (DAG)**, **B. Recommended Sequential Execution Order**, and **C. Independent / Parallelizable Work**, aligning the diagram, tables, and `DEC-P10-01` description with zero contradiction (§3, §6). |
| **Correction 4** | Revision 1 §7 Row 3 referred to `"when FY is Open or Reopened"`, implying `Reopened` is a `FinancialYearStatus` enum value when only `Open` and `Locked` exist. | Verified `FinancialYearStatus` (`VoucherEnums.cs:135-139`, `SqlEnumCodec.cs:364-365`, `company-schema.sql:148`, `CompanyCoreAndMasterRepositoriesTests.cs`) defines strictly `Open` and `Locked`. Removed every reference to `Reopened` as a status across the entire document and explicitly distinguished the **historical reopen operation** (recorded in `audit_logs` with `Operation = "Reopen"`) from the **persisted status transition** (`FinancialYearStatus.Locked -> FinancialYearStatus.Open`) (§2.1, §4.2, §4.3, §7). |
| **Correction 5** | Revision 1 promised deterministic sorted property ordering from `System.Text.Json` without specifying how sorting is enforced (ordinary `System.Text.Json` serialization does NOT sort object properties). | Defined a complete 10-point Canonical Audit JSON Serialization Contract for `AuditPayloadSerializer` built on `net10.0` `Utf8JsonWriter` + explicit recursive `StringComparer.Ordinal` property sorting, duplicate-key rejection, array-order preservation, non-finite/unsupported-value rejection, pre-serialization redaction, privacy-safe errors, and byte-for-byte insertion-order-independence tests (§4.1.2, §7). |

---

## 2. Verified Architecture Findings & Provisioning Contracts

### 2.1 Existing Phase 9 Code, Schema & Enum Facts Verified at `b2fba7a`
Direct inspection of `C:\LedgerDesk_repo\LedgerDesk` establishes the authoritative technical baseline:

1. **Authoritative `FinancialYearStatus` Enum & SQLite Constraint (`VoucherEnums.cs:135-139`, `SqlEnumCodec.cs:364-365`, `company-schema.sql:148`):**
   - `FinancialYearStatus` contains **strictly two persisted values**:
     - `FinancialYearStatus.Open = 0` (`"Open"`)
     - `FinancialYearStatus.Locked = 1` (`"Locked"`)
   - SQLite enforces `status TEXT NOT NULL DEFAULT 'Open' CHECK (status IN ('Open', 'Locked'))`.
   - **`Reopened` is NOT an enum value and NOT a persisted status.** Reopening a locked financial year is a privileged Application **operation** (`IFinancialYearService.ReopenAsync`) that transitions the persisted status from `FinancialYearStatus.Locked` back to `FinancialYearStatus.Open`, clears `lock_date` to `NULL`, and appends an immutable `audit_logs` row (`Operation = "Reopen"`, mandatory `Reason` and `OperatorId`).
2. **Authoritative `DocumentSeriesType` & `DocumentSeriesResetPolicy` Enums (`MasterDataEnums.cs:23-45`, `SqlEnumCodec.cs:526-541`, `company-schema.sql:182-205`):**
   - `DocumentSeriesType` defines **exactly 10 values**: `Sale`, `Purchase`, `SalesReturn`, `PurchaseReturn`, `Expense`, `Receipt`, `Payment`, `ContraTransfer`, `StockAdjustment`, `ManualJournal`.
   - `DocumentSeriesResetPolicy` defines **exactly 2 values**: `PerFinancialYear`, `Never`.
   - Schema defaults on `document_series`: `prefix = ''`, `next_number = 1`, `padding_length = 4`, `reset_policy = 'PerFinancialYear'`, `is_default = 1`, `is_active = 1`, `allocated_count = 0`.
3. **Authoritative `AccountClass` & `AccountNormalSide` Enums (`VoucherEnums.cs:76-95`, `SqlEnumCodec.cs:324-334`, `company-schema.sql:415-427`):**
   - `AccountClass`: `Asset`, `Liability`, `Equity`, `Income`, `Expense`.
   - `AccountNormalSide`: `Debit`, `Credit`.
4. **Authoritative `CompanySettingValueType` Enum (`MasterDataEnums.cs:8-18`, `company-schema.sql:135-141`):**
   - `String`, `Integer`, `Boolean`, `Json`.
5. **`workspace_operations_log` Scope in Registry v1 (`docs/database/registry-schema.sql:93-228`, `SqlEnumCodec.cs:554-555`):**
   - `WorkspaceOperationType` defines strictly `Backup` and `Restore`.
   - `registry-schema.sql` hard-enforces Backup/Restore paths (`staging_rel_path`, `pre_restore_rel_path`, `destination_archive_path`, `archive_sha256`) and state transitions via `trg_workspace_ops_insert_guard` and `trg_workspace_ops_transition_guard`.
6. **Phase 9 Lock, Abandoned Recovery, Migration & UoW Boundaries:**
   - `WorkspaceRecoveryService` (`WorkspaceRecoveryService.cs:30, 100-170`) is the **sole** Persistence authority able to acknowledge abandoned lock recovery (`IsAbandonedRecoveryCompleted`). When `registry.db` is absent (`L106-115`), `RecoverWorkspaceAsync(heldLock)` acknowledges recovery without creating `registry.db`. When `registry.db` exists (`L117-169`), it verifies `PRAGMA integrity_check` + `PRAGMA foreign_key_check` first (failing closed with `REGISTRY_CORRUPT` and NOT acknowledging recovery if corrupt), recovers pending Backup/Restore rows, and reports `ManualRecoveryRequiredCompanyIds`.
   - `SqliteMigrationRunner` (`SqliteMigrationRunner.cs:151-182`) and `SqliteUnitOfWorkFactory` (`SqliteUnitOfWorkFactory.cs:352-365, 457-462`) fail closed with `WorkspaceLockUnavailableException` whenever `WasAbandoned && !IsAbandonedRecoveryCompleted`.
   - `SqliteUnitOfWorkFactory` never auto-creates databases, never migrates schemas, and `CreateCompanyUnitOfWorkAsync` validates `companyId` via `WorkspacePathGuard` + `InspectCompanySchemaAsync` without querying `registry.db`.
7. **`DapperRepositoryHelper` & `CompanyRegistryRepository` Registry Gap (`DapperRepositoryHelper.cs:24-36`, `CompanyRegistryRepository.cs:14-63`):**
   - `DapperRepositoryHelper` currently accepts `DatabaseKind.Company` only; `CompanyRegistryRepository` injects only `ISqliteConnectionFactory`. Extending Registry CRUD in `P10.1d` genuinely requires adding `DatabaseKind.Registry` helpers to `DapperRepositoryHelper.cs` and injecting `SqliteUnitOfWorkFactory` alongside `ISqliteConnectionFactory`.
8. **Target Framework & Architecture Matrix (`LedgerDesk.Application.csproj`, `ArchitectureBoundaryTests.cs:202-211`):**
   - `LedgerDesk.Application` targets `net10.0`, references `LedgerDesk.Domain`, `LedgerDesk.Calculations`, and `Microsoft.Extensions.Logging.Abstractions` (zero Persistence/DataAccess/SQLite/Dapper/DI packages).
   - `LedgerDesk.Desktop` intentionally does **not** reference `LedgerDesk.Calculations`.
   - `.NET 10` includes `System.TimeProvider`, `System.Text.Json` (`Utf8JsonWriter`, `JsonDocument`, `JsonElement`), `System.Text.Encodings.Web` (`JavaScriptEncoder`), and `System.Buffers` (`ArrayBufferWriter<byte>`) in the BCL — zero new NuGet packages are needed for `P10.1a`–`P10.1d`.

---

### 2.2 Correction 1 — Company Provisioning Crash Recovery & Deactivation Preservation (`DEC-P10-07`)

#### Why Registry and Company Writes Cannot Share One Atomic SQLite Transaction
`registry.db` and `Companies/<companyId>/company.db` are **two separate SQLite database files** with independent WAL (`-wal`/`-shm`) journals:
- `ISqliteConnectionFactory` strictly isolates single-database connections; `ATTACH DATABASE` is prohibited so every company remains independently migratable, backupable, and restorable.
- SQLite WAL mode does **not** guarantee atomic crash recovery across multiple WAL files.
- Therefore, provisioning MUST be treated as a crash-recoverable cross-database workflow, never as one atomic transaction.

#### Core Safety Invariant: `is_active = 0` and Caller-Supplied `companyId` NEVER Prove Incomplete Provisioning
- In Registry v1 (`registry-schema.sql:79`), `companies.is_active = 0` represents a business-deactivated company.
- **Automatic recovery MUST NEVER treat `is_active = 0` as incomplete provisioning.**
- **An explicit caller-supplied `companyId` alone does NOT prove provisioning was incomplete** — an operator or caller could erroneously pass the UUID of an intentionally deactivated company.

#### Comprehensive Comparison of `DEC-P10-07` Options (All 8 Mandatory Dimensions)

| Evaluation Dimension | Option A *(Recommended)*: Registry Migration `0002` adds `companies.provisioning_state` (`'Provisioning'`, `'Ready'`) | Option B: Registry v1 Unchanged + Operator-Confirmed Company-Targeted Repair With Strict Deactivation Safeguards | Option C: Registry Migration `0002` Extends `workspace_operations_log` with `operation_type = 'Provision'` |
|---|---|---|---|
| **1. Crash Windows & Recoverability** | **P0** (no `company.db`), **P1** (partial migration `< v2`), **P2** (`v2` unseeded / rolled-back seed tx), and **P3** (seeded `v2` committed, crash before final registry activation) are **ALL 100% unambiguously recoverable** via `provisioning_state = 'Provisioning'`. | **P0, P1, P2** are unambiguously identifiable via company-DB inspection (`!exists` / `< v2` / pure unseeded `S0`). **P3** (fully seeded `S1` + `is_active = 0`) is **structurally ambiguous** with an activated, never-opened, intentionally deactivated company unless all strict Option B safeguards hold. | **P0, P1, P2, P3** are all recoverable via the journal state machine (`Staged -> CompanyMigrated -> CompanySeeded -> Completed` / `Failed` / `ManualRecoveryRequired`). |
| **2. How Incomplete Provisioning Is Positively Identified** | Strictly by **`companies.provisioning_state = 'Provisioning'`** in `registry.db` (single authoritative durable flag). | **P0/P1/P2:** `is_active = 0` PLUS company DB is absent, `< v2`, or pure unseeded (`S0`). **P3:** Requires **all** of: explicit operator confirmation flag (`ConfirmInterruptedProvisioningRepair = true`), `last_opened_at IS NULL`, exact `S1` initial seed match, **zero** operational rows, **zero** `CompanyDeactivated` audit rows, and operator `Reason` + `OperatorId`. | Strictly by an active (non-terminal) `workspace_operations_log` row with `operation_type = 'Provision'` and `target_company_id = companyId`. |
| **3. How Intentional Deactivation Is Preserved** | Business deactivation operates strictly on `provisioning_state = 'Ready'` rows (`is_active: 1 -> 0`). Updated `trg_companies_immutable_identity_update` forbids `'Ready' -> 'Provisioning'`. Provisioning repair rejects any `'Ready'` row immediately — **zero risk of resurrecting a deactivated company**. | Automatic repair of `is_active = 0` is **strictly prohibited**. Business `DeactivateCompanyAsync` MUST write an immutable `CompanyDeactivated` `audit_logs` row inside `company.db` BEFORE flipping `companies.is_active = 0`. Repair rejects any company with `last_opened_at IS NOT NULL`, any operational rows, or any `CompanyDeactivated` audit row. *(Residual edge risk: manual/out-of-band deactivation without a `CompanyDeactivated` audit row on a never-opened zero-transaction company.)* | Active journal row exists ONLY during active provisioning and transitions terminally to `Completed` before business use. Deactivated companies have no active `Provision` operation and are never touched by recovery. |
| **4. Retry & Idempotency Behavior** | Re-invoking with same `companyId`: if `Provisioning` -> inspect seed state (`S0` seeds atomically; `S1` skips seed & activates `Ready`/`is_active = 1`; `S2` fails closed). If `Ready` + `is_active = 1` + matching immutable identity -> idempotent no-op return. If `Ready` + `is_active = 0` -> reject (`BusinessRuleViolationException`). | Re-invoking `ProvisionCompanyAsync` on an existing `is_active = 0` row **fails closed** (directs caller to explicit `RepairIncompleteProvisioningAsync`). `RepairIncompleteProvisioningAsync` resumes `P0`/`P1`/`P2` (`S0`) cleanly; for `P3` (`S1`) requires all Option B deactivation safeguards + explicit operator confirmation and writes `Operation = "ProvisionRepairActivated"` to `audit_logs`. | Retry checks `workspace_operations_log` for active `Provision` op for `target_company_id` (`uq_workspace_ops_single_active_per_company` blocks duplicates); `WorkspaceRecoveryService` or `CompanyProvisioningService` resumes from recorded stage idempotently. |
| **5. Concurrent Provisioning Protection** | Exclusive `IWorkspaceLock` serializes all provisioning/migration/backup/restore calls across threads & processes; `companies(company_id)` PK blocks duplicates. | Identical: exclusive `IWorkspaceLock` + `companies(company_id)` PK. | Identical: exclusive `IWorkspaceLock` + `uq_workspace_ops_single_active_per_company` + `companies(company_id)` PK. |
| **6. Registry / Company DB Consistency** | Two-phase durable state: Tx #1 inserts `(is_active = 0, provisioning_state = 'Provisioning')` -> `MigrateCompanyAsync` -> Tx #2 single atomic `company.db` seed -> Tx #3 sets `(is_active = 1, provisioning_state = 'Ready')`. Never relies on cross-file SQLite atomicity. | Tx #1 inserts `(is_active = 0)` -> `MigrateCompanyAsync` -> Tx #2 single atomic `company.db` seed -> Tx #3 sets `(is_active = 1)`. Relies on `company.db` inspection + `CompanyDeactivated` audit guard for P3 disambiguation. | Journal row inserted as `Staged` -> `companies` pre-registered -> `company.db` migrated & seeded -> `companies` activated -> journal transitioned to `Completed`. Highest number of cross-table transitions. |
| **7. Recovery After Abandoned Workspace Locks** | Acquire `IWorkspaceLock` -> if `WasAbandoned`, **mandatory** `IWorkspaceRecoveryService.RecoverWorkspaceAsync(heldLock)` runs FIRST -> fail closed on `REGISTRY_CORRUPT` or non-empty `ManualRecoveryRequiredCompanyIds` -> verify `IsAbandonedRecoveryCompleted` -> then inspect/resume `Provisioning` company. | Identical mandatory abandoned-lock sequence via `IWorkspaceRecoveryService.RecoverWorkspaceAsync(heldLock)` before any DB open or migration. | `WorkspaceRecoveryService` itself processes abandoned locks AND any active `Provision` rows in `workspace_operations_log`, tightly coupling provisioning logic into P9.4 Persistence recovery. |
| **8. Corrupt or Ambiguous Company DB Failure Handling** | Any schema/checksum/corruption error or `S2` (partial/contradictory/modified seed) **fails closed immediately**: zero file deletion, zero overwrite, `companies` row stays `(Provisioning, is_active = 0)` with sanitized error code. | Identical **fail-closed** handling: zero file deletion, zero overwrite, `companies` row stays `is_active = 0`, sanitized diagnostic error returned. | Transitions journal row to `Failed` or `ManualRecoveryRequired` (blocking startup under `DEC-P95-01` until resolved!), which may over-escalate a failed new-company creation into a whole-workspace startup block! |
| **Blast Radius & Trade-Off Summary** | **Recommended:** 100% unambiguous P0–P3 recovery and deactivation safety; zero changes to `workspace_operations_log` or P9.4 `WorkspaceRecoveryService`. *Trade-off:* Adds Registry Migration `0002` (+ `CompanyProvisioningState` enum in `SqlEnumCodec` / `DapperTypeHandlerRegistrar`). | **Zero Registry migration.** *Trade-off:* P3 disambiguation requires explicit operator confirmation + multi-table heuristic checks (`last_opened_at IS NULL`, `CompanyDeactivated` audit guard, zero operational rows) and cannot support safe automatic P3 recovery. | **Not recommended:** Largest touch surface into accepted P9.4/P9.5 `WorkspaceOperationsJournal`, `WorkspaceRecoveryService`, and `registry-schema.sql` triggers; risks escalating a failed new-company creation into workspace-wide `ManualRecoveryRequired`. |

**Decision Status:** `DEC-P10-07` remains **EXPLICITLY OPEN**.

---

### 2.3 Correction 2 — Complete Initial Seed Verification Contract (`P10.1d`)

Every provisioned company database (`Companies/<companyId>/company.db`) is seeded inside **ONE single atomic `BEGIN IMMEDIATE` transaction** (`compUow`) after `MigrateCompanyAsync` confirms schema v2.

#### 2.3.1 Authoritative 5-Group Seed Specification (Zero Invented Defaults)

| # | Seed Group & Table | Verified Expected Count & Identity | Required Relationships & Verified Schema/Enum Constraints |
|---|---|---|---|
| **1** | **Company Profile** (`company_profile`) | Exactly **`1` row**, `profile_id = 1` (`CHECK (profile_id = 1)`). | Caller-supplied validated `company_name` (must match `companies.company_name` in `registry.db`), `entity_type` (`PartyEntityType`), `prior_fy_turnover_band` (`PriorFyTurnoverBand`), `gst_registration_type` (`GstRegistrationType`), `aato_tier` (`AatoTier`); schema-verified defaults (`company-schema.sql:119-130`): `country_code = 'IN'`, `default_currency_code = 'INR'`, `currency_display_scale = 2`, `fy_start_month = 4`, `invoice_display_json = '{}'`. |
| **2** | **System Chart of Accounts** (`accounts`) | Exact count = **`SystemChartOfAccountsManifest.Count`** rows, all `is_system = 1`, `is_active = 1`. | Every account role required by `docs/accounting/accounting-and-fifo-spec.md §3` (Cash, Bank, AR, AP, Sales, Charge Revenue, Inventory Asset, COGS, Freight-In, Output/Input CGST/SGST/IGST/Cess, Input RCM, Output RCM Liability, Discount Allowed/Received, Write-Off Expense/Gain, Round-Off Expense/Income, Purchase Return Variance, TDS/TCS Receivable & Payable, Stock Adjustment Loss/Gain, Opening Balance Equity). **Important — Zero Invented Codes:** Because `docs/` does not yet lock exact numeric `account_code` strings or `account_sub_type` literals, the exact immutable `SystemChartOfAccountsManifest` MUST be explicitly authored and Product-Owner-approved during the `P10.1d` preflight before `P10.1d` implementation. Every row's `account_code` (`UNIQUE`), `account_name`, `account_class` (`AccountClass`), `account_sub_type`, `normal_side` (`AccountNormalSide`), `parent_account_id` (acyclic hierarchy), `is_system = 1`, and `is_active = 1` must match the approved manifest identically. |
| **3** | **Initial Financial Year** (`financial_years`) | Exactly **`1` row** (initial seed). | Caller-supplied `label` (`UNIQUE`), `start_date < end_date` (`YYYY-MM-DD`); persisted `status = FinancialYearStatus.Open` (`"Open"`), `lock_date = NULL`, `is_default = 1` (`true`). Owns all 10 initial default `document_series` rows via `financial_year_id`. |
| **4** | **Ten Default Document Series** (`document_series`) | Exactly **`10` rows** — one per `DocumentSeriesType` enum member (`MasterDataEnums.cs:23-35`). | All 10 verified types: `Sale`, `Purchase`, `SalesReturn`, `PurchaseReturn`, `Expense`, `Receipt`, `Payment`, `ContraTransfer`, `StockAdjustment`, `ManualJournal`. Every row linked to the initial FY's `financial_year_id`. **Verified Schema Defaults (`company-schema.sql:191-198`):** `prefix = ''` *(unless PO approves explicit default prefixes in `P10.1d` preflight — none invented here)*, `next_number = 1`, `padding_length = 4`, `reset_policy = DocumentSeriesResetPolicy.PerFinancialYear`, `is_default = 1`, `is_active = 1`, `allocated_count = 0`. |
| **5** | **Initial Provisioning Audit Entry** (`audit_logs`) | Exactly **`1` row** for `EntityType = "CompanyProvisioning"`, `EntityId = companyId`, `Operation = "ProvisionSeeded"`. | `PreviousStateJson = null`; `NewStateJson` = canonical JSON (via `AuditPayloadSerializer`) capturing `{ companyId, defaultDocumentSeriesCount, initialFinancialYearId, initialFinancialYearLabel, schemaVersion, systemAccountCount }`; `Reason` = non-empty (default `"InitialCompanyProvisioning"`); `OperatorId` = caller-supplied non-empty operator ID; `OccurredAtUtc` = UTC timestamp from `TimeProvider`. |

#### 2.3.2 Atomic Transaction Boundary (`company.db`)
- **All five seed groups MUST execute inside ONE single `BEGIN IMMEDIATE` write transaction** (`IUnitOfWork` opened via `CreateCompanyUnitOfWorkAsync(companyId, heldWorkspaceLock)`).
- Execution order inside that single transaction: (1) verify state `S0` or `S1`, (2) upsert `company_profile`, (3) insert system `accounts` (parent groups before children), (4) create initial `financial_years` row, (5) create all 10 `document_series` rows bound to `initialFinancialYearId`, (6) append initial `audit_logs` row, (7) `COMMIT`.
- Any failure rolls back the entire transaction atomically, leaving `company.db` cleanly in state **`S0`**.

#### 2.3.3 Complete Deterministic Seed-State Classification & Exact Retry Behavior
Before writing anything in Step 6, `CompanyProvisioningService` inspects ALL FIVE seed tables plus operational table counts inside the active transaction and classifies `company.db` into exactly one of three mutually exclusive states:

| State Classification | Exact Verification Predicate | What Constitutes This State | Exact Retry / Repair Behavior |
|---|---|---|---|
| **`S0` — Clean Unseeded Migrated DB** *(Safe to Seed / Resume)* | Schema version == latest (`v2`) AND `company_profile == 0` AND `accounts == 0` AND `financial_years == 0` AND `document_series == 0` AND `audit_logs == 0` AND zero rows in all operational/master tables (`parties`, `items`, `vouchers`, `payments`, `journal_entries`, `stock_movements`, `bank_transfers`, `stock_adjustments`, `withholding_events`). | Normal fresh DB after `MigrateCompanyAsync`, or recovery from **P0**, **P1**, or **P2** (including post-rollback of an aborted Step 6 seeding transaction). | Execute the complete 5-group atomic seeding transaction -> `COMMIT` -> proceed to Step 7 Registry activation. |
| **`S1` — Fully & Identically Seeded DB** *(Fully Provisioned Seed State — Accept Without Duplication)* | Schema version == latest (`v2`) AND **all 6 conditions hold simultaneously**:<br>1. `company_profile` count == `1` (`profile_id = 1`) matching requested immutable identity (`CompanyName`, `EntityType`, `GstRegistrationType`, `AatoTier`, `FyStartMonth`);<br>2. `accounts` count == `manifest.Count`, 100% exact match on every `AccountCode`, `AccountName`, `AccountClass`, `AccountSubType`, `NormalSide`, `ParentAccountId`, `IsSystem = true`, `IsActive = true`;<br>3. `financial_years` count == `1`, `Status == FinancialYearStatus.Open`, `LockDate == null`, `IsDefault == true`, matching requested `Label`, `StartDate`, `EndDate`;<br>4. `document_series` count == `10` covering all 10 `DocumentSeriesType` values bound to that initial FY, each `IsDefault == true`, `IsActive == true`, `NextNumber == 1`, `AllocatedCount == 0`, matching `Prefix`, `PaddingLength`, `ResetPolicy`;<br>5. `audit_logs` has exact 1 `("CompanyProvisioning", companyId, "ProvisionSeeded")` row and zero `CompanyDeactivated` rows;<br>6. Zero rows in all operational/transactional tables. | Crash recovery from **P3** (Step 6 seeding committed cleanly, crash occurred before Step 7 final registry activation) OR idempotent verification of a freshly seeded company. | **Accept without writing or duplicating any `company.db` rows** -> proceed directly to Step 7 Registry activation (subject to `DEC-P10-07` safeguards). |
| **`S2` — Partial, Duplicate, Contradictory, Modified, or Corrupt DB** *(MUST FAIL CLOSED)* | Any condition violating `S0` and `S1`, including:<br>• Schema/checksum/corruption failure during `InspectCompanySchemaAsync`;<br>• Partial seed (e.g., profile present without all 10 series, or COA present without `ProvisionSeeded` audit row — impossible from atomic seeding, proving external tampering);<br>• Duplicate or extra records (e.g., `> 1` FY, `> 10` series, unexpected non-manifest accounts);<br>• Contradictory identity (e.g., existing `company_profile.CompanyName` or FY dates disagree with the retry request);<br>• Modified system-seed data (e.g., altered `AccountClass`/`NormalSide`/`IsSystem`/`IsActive` on any manifest account, or `AllocatedCount > 0`/`NextNumber != 1` on initial series);<br>• Any operational/transactional rows or a `CompanyDeactivated` audit row present. | Corrupt database, externally modified/non-LedgerDesk file, conflicting retry request, or an already-used/deactivated company erroneously targeted for provisioning repair. | **FAIL CLOSED IMMEDIATELY** with sanitized `BusinessRuleViolationException` or `PersistenceException`. Zero deletion, zero overwrite, zero merge-patching, zero registry activation. |

#### 2.3.4 Definition of a Fully Provisioned Company
A company is **fully provisioned** if and only if:
1. `registry.db` contains its canonical `companies` row (`company_id` valid lowercase UUID v4, `database_path = "Companies/" || company_id || "/company.db"`, `is_active = 1`, and `provisioning_state = 'Ready'` under `DEC-P10-07` Option A); AND
2. `Companies/<companyId>/company.db` passes `InspectCompanySchemaAsync` at the latest schema version (`v2`) and satisfies all five initial seed-group invariants (`company_profile`, system `accounts`, initial `financial_years`, 10 default `document_series`, and `ProvisionSeeded` `audit_logs` entry).

---

## 3. Correction 3 — Clarified Milestone Dependencies & Execution Order

To eliminate any ambiguity between technical prerequisites and recommended delivery sequencing, Phase 10 distinguishes **Mandatory Technical Dependencies**, **Recommended Execution Order**, and **Independent Work** explicitly:

### 3.1 A — Mandatory Technical Dependencies (Strict Code/Interface/Schema DAG)

```text
Phase 9 Accepted Baseline (main @ b2fba7a)
   │
   ▼
P10.1a [Audited Company Settings (PO-2) + Shared Governance Primitives:
        ApplicationExceptions, AuditPayloadSerializer, TimeProvider DI]
   │
   ├──────────────────────────┬──────────────────────────┐
   ▼                          ▼                          ▼
P10.1b [FY Governance]     P10.1c [Doc-Series Gov.]   P10.1d [Company Provisioning]
(Deps: P10.1a shared       (Deps: P10.1a shared       (Deps: P10.1a shared
 primitives +               primitives + Phase 9       primitives + Phase 9 repos +
 IFinancialYearRepository)  IDocumentSeriesRepository  DapperRepositoryHelper
                            & IFinancialYearRepository) Registry CRUD)
   │                          │                          │
   └──────────────────────────┴──────────────────────────┘
                              │
                              ▼  (All P10.1a..d complete)
                           P10.2 [Core GL Engine: 11-Step JournalPostingService,
                                  Manual Journals, Opening Balances/Stock & Reversal]
                              │
                              ├──────────────────────────┐
                              ▼                          ▼
                           P10.3 [Remaining Master    P10.4 [Transactional Wave 1:
                                  Data Services]             Vouchers + GST + FIFO]
                              │                          │
                              │                          ▼
                              │                       P10.5 [Transactional Wave 2:
                              │                              Payments, Transfers,
                              │                              StockAdj, Withholding]
                              │                          │
                              └──────────────────────────┘
                                                         │
                                                         ▼
                                                      P10.6 [Final Composition Check,
                                                             E2E Reconciliation & Closeout]
```

**Exact Technical Dependency Justification:**
- **`P10.1a`:** Depends ONLY on Phase 9 (`ICompanySettingsRepository`, `IAuditLogRepository`, `IUnitOfWorkFactory`). Establishes shared `ApplicationExceptions`, `AuditPayloadSerializer`, and `TimeProvider.System` DI registration.
- **`P10.1b`:** Technically depends on `P10.1a` (reuses `ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and extends `IFinancialYearRepository`/`FinancialYearRepository` with `GetActivitySummaryAsync`.
- **`P10.1c`:** Technically depends on `P10.1a` (`FinancialYearLockedException`, `AuditPayloadSerializer`, `TimeProvider`) and existing Phase 9 `IDocumentSeriesRepository` + `IFinancialYearRepository.GetByIdAsync`. It has **no compile-time dependency** on `IFinancialYearService` (`P10.1b`), although `P10.1b` establishes the complete FY Lock/Reopen business semantics that `P10.1c` enforces against.
- **`P10.1d`:** Technically depends on `P10.1a` (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`), existing Phase 9 repos (`ICompanyProfileRepository`, `IAccountRepository`, `IFinancialYearRepository`, `IDocumentSeriesRepository`, `IAuditLogRepository`, `ISchemaMigrationRunner`, `IWorkspaceLock`, `IWorkspaceRecoveryService`, `IUnitOfWorkFactory`), and `DapperRepositoryHelper` Registry CRUD. It has **no compile-time dependency** on `P10.1b` or `P10.1c` because initial seeding runs on a brand-new `Open` FY inside a brand-new DB.
- **`P10.2`:** Technically depends on `P10.1b` (FY lock/date governance), `P10.1c` (`IDocumentSeriesService` transactional `IUnitOfWork` allocation for `ManualJournal`), and `P10.1d` (system COA manifest & provisioned companies).
- **`P10.3`:** Technically depends on `P10.1a` (exceptions/audit/clock) — independent of `P10.2` compile-wise, but `P10.4` depends on `P10.3` (Party/Item/TaxRate/ExpenseCategory services) and `P10.2`.
- **`P10.4` -> `P10.5` -> `P10.6`:** Strictly chained through Voucher/Payment/FIFO/Withholding orchestration and final E2E reconciliation.

### 3.2 B — Recommended Sequential Execution Order (`DEC-P10-01` Option A)
Even though `P10.1b`, `P10.1c`, and `P10.1d` branch technically after `P10.1a`, the **recommended execution order is strictly sequential**:

$$\text{P10.1a} \rightarrow \text{P10.1b} \rightarrow \text{P10.1c} \rightarrow \text{P10.1d} \rightarrow \text{P10.2} \rightarrow \text{P10.3} \rightarrow \text{P10.4} \rightarrow \text{P10.5} \rightarrow \text{P10.6}$$

**Why sequential execution is recommended despite parallel technical branches:**
1. **Zero merge contention** on shared Composition Root files (`ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`).
2. **Lowest risk first:** `P10.1a` (`8` files, single-DB tx, zero schema changes) proves the Phase 10 service, canonical audit JSON, redaction, and DI pattern before `P10.1b` and `P10.1c` build on it, and before `P10.1d` tackles multi-DB crash recovery + potential Registry Migration `0002` (`DEC-P10-07`).
3. **Clean preflight gating:** Gives the Product Owner time to review and lock the exact `SystemChartOfAccountsManifest` and default document-series prefix policy during `P10.1d`'s dedicated preflight while `P10.1a`–`P10.1c` deliver immediate value.

### 3.3 C — Independent / Parallelizable Work
Without violating architecture boundaries or sequential code-integration discipline, the following activities can proceed independently:
- **Planning & Specification Work (Zero Code Contention):** Authoring the `SystemChartOfAccountsManifest` table (`P10.1d`), verifying default document-series prefix conventions (`P10.1d`), and drafting `P10.2`–`P10.3` read-only preflight plans can occur in parallel with `P10.1a`–`P10.1c` review/execution.
- **Technically Reorderable Code Milestones (if PO elects a different order under `DEC-P10-01`):**
  - After `P10.1a` is complete, `P10.1b`, `P10.1c`, and `P10.1d` can technically execute in any relative order (none depends on the others at compile time).
  - After `P10.1a` is complete, `P10.3` (Master-Data Services) is technically independent of `P10.2` (`JournalPostingService`).

---

## 4. First-Milestone Scope (`P10.1a`), Canonical Audit JSON Contract & Follow-On Contracts

### 4.1 Recommended First Milestone: `P10.1a` — Audited Company Settings & Governance Primitives

#### 4.1.1 Application Exception Hierarchy (`ApplicationExceptions.cs`)
- `ApplicationServiceException` (base, carries sanitized `ErrorCode`; zero raw secrets, PII, SQL text, or filesystem paths)
- `ApplicationValidationException`
- `BusinessRuleViolationException`
- `EntityNotFoundException`
- `FinancialYearLockedException`

#### 4.1.2 Correction 5 — Canonical Deterministic Audit JSON Serialization Contract (`AuditPayloadSerializer.cs`)
> **Explicit Fact:** Ordinary `System.Text.Json.JsonSerializer.Serialize(...)` does **NOT** guarantee recursive sorted property ordering (e.g., `Dictionary<string, object?>`, `JsonObject`, or raw JSON payloads emit properties in insertion/source order). `AuditPayloadSerializer` therefore implements an explicit, recursive canonical serializer on top of `net10.0` `Utf8JsonWriter` and `ArrayBufferWriter<byte>` with **zero external packages** (100% compliant with `ARCH-TEST-03`).

**Mandatory 10-Point Canonical Serialization Specification:**
1. **Recursive Deterministic Property Ordering:** Every JSON object at every nesting depth sorts its property names strictly by **`StringComparer.Ordinal`** (culture-invariant UTF-16 code-unit order) before emitting to `Utf8JsonWriter`.
2. **Nested Objects & Arrays:** Recursively canonicalizes nested objects (`IReadOnlyDictionary<string, object?>`, `JsonObject`, `JsonElement` with `ValueKind.Object`, or structured audit DTOs) and nested arrays (`IEnumerable`, `JsonArray`, `JsonElement` with `ValueKind.Array`) to arbitrary depth up to an explicit `MaxDepth = 32` guard.
3. **Array Ordering Semantics:** Preserves exact caller/input element order by default. Array elements are sorted ONLY when a specific domain audit contract explicitly defines a canonical sort key before calling the serializer.
4. **Stable Primitive Representations:**
   - **Boolean:** lowercase `true` / `false`.
   - **Null:** explicit `null` (keys with `null` values are written explicitly so before/after audit diffs have stable structure).
   - **String:** exact UTF-8 JSON string, culture-invariant.
   - **Integers (`sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`):** exact base-10 JSON integers via `Utf8JsonWriter.WriteNumberValue`.
   - **`decimal`:** written via `Utf8JsonWriter.WriteNumberValue(decimal)` (or invariant canonical format where explicitly specified; never converted via `double`/`float`).
   - **`DateOnly`:** canonical ISO-8601 string `"yyyy-MM-dd"` (`CultureInfo.InvariantCulture`).
   - **`DateTimeOffset`:** normalized via `.ToUniversalTime()` and formatted identically as canonical UTC ISO-8601 `"yyyy-MM-ddTHH:mm:ss.fffffffZ"` (`CultureInfo.InvariantCulture`).
   - **Enums:** canonical enum member name string (never raw integer ordinal).
5. **UTF-8 Encoding, Compact Output & Consistent Escaping:**
   - Uses `ArrayBufferWriter<byte>` + `Utf8JsonWriter` with `Indented = false`, `SkipValidation = false`, and explicit `Encoder = JavaScriptEncoder.Default` (deterministic across OS locales; escapes control characters and HTML-sensitive characters `<`, `>`, `&`, `+` consistently).
   - Returns `Encoding.UTF8.GetString(buffer.WrittenSpan)` (no BOM, no trailing newline).
6. **Duplicate Property-Name Rejection:**
   - Because `JsonDocument.Parse` silently accepts duplicate JSON object keys by default, raw JSON parsing and object canonicalization MUST inspect object properties via `Utf8JsonReader` / `HashSet<string>(StringComparer.Ordinal)` per object scope and **reject any duplicate property name** by throwing `ApplicationValidationException("AUDIT_JSON_DUPLICATE_PROPERTY", ...)`.
7. **Unsupported Values & Non-Finite Numbers Rejection:**
   - Rejects `double`/`float` non-finite values (`NaN`, `+Infinity`, `-Infinity`) — and rejects arbitrary unmapped CLR types, cyclic graphs, or nesting deeper than `MaxDepth = 32` — with `ApplicationValidationException`.
8. **Sensitive-Value Redaction Strictly BEFORE Serialization:**
   - `CompanySettingRedactionPolicy` replaces sensitive values with `"[REDACTED]"` **prior** to constructing the audit object passed into `AuditPayloadSerializer`. Plaintext sensitive values never enter the serializer's output buffer.
9. **Insertion-Order Independence:**
   - Any two logically equivalent payloads with differing property insertion orders (at root and/or nested object levels) MUST produce **byte-for-byte identical UTF-8 output**.
10. **Strict Exception & Diagnostic Privacy:**
    - Exceptions raised by `AuditPayloadSerializer` MUST include only sanitized error codes and structural diagnostics (e.g., `"Duplicate JSON property detected"`, `"Non-finite numeric value is not permitted"`, `"Maximum JSON nesting depth exceeded"`). Raw sensitive setting values MUST NEVER appear in exception messages, `Exception.Data`, or `ILogger` calls.

#### 4.1.3 Audited Company Settings (`CompanySettingRedactionPolicy.cs`, `ICompanySettingsService.cs`, `CompanySettingsService.cs`)
- `GetAsync` / `ListAllAsync`: locked read-only via `ICompanySettingsRepository`.
- `UpsertAsync`: validates `SettingKey`, `OperatorId`, `ValueType`, and strict typed value parsing (`Integer` via `long.TryParse(..., InvariantCulture)`, `Boolean` strictly `"true"`/`"false"`, `Json` valid UTF-8 JSON with duplicate-key rejection if applicable, `String` non-null); opens one `BEGIN IMMEDIATE` `IUnitOfWork`, reads existing value, upserts via `ICompanySettingsRepository.UpsertAsync`, redacts before/after payloads per approved `DEC-P10-04`, serializes via `AuditPayloadSerializer`, appends via `IAuditLogRepository.AppendAsync` (`EntityType = "CompanySetting"`, `EntityId = normalizedKey`, `Operation = "Create" | "Update"`), and commits atomically.
- `DeleteAsync`: inside one `BEGIN IMMEDIATE` `IUnitOfWork`, reads existing row; if absent returns `false` with zero `audit_logs`; if present deletes and appends `Operation = "Delete"` (`NewStateJson = null`) atomically.
- Universal privacy invariant across all `DEC-P10-04` options: **zero raw `SettingValue` ever enters exceptions, `Exception.Data`, or `ILogger` output**.

### 4.2 Follow-On Contract: `P10.1b` — Financial-Year Governance (`FinancialYearStatus.Open` / `Locked` Only)
- **Persistence Addition on `IFinancialYearRepository` / `FinancialYearRepository`:**
  - Immutable `FinancialYearActivitySummaryRecord`: `EarliestActivityDate`, `LatestActivityDate`, `UnpostedVoucherCount`, `UnpostedPaymentCount`, `UnpostedBankTransferCount`, `UnpostedStockAdjustmentCount`, `DraftJournalEntryCount`, `DraftWithholdingEventCount`, computed `TotalUnpostedDocumentCount` and `HasAnyActivity`.
  - Dual overloads: `GetActivitySummaryAsync(string companyId, long financialYearId, ct)` and `GetActivitySummaryAsync(IUnitOfWork unitOfWork, long financialYearId, ct)` querying all 7 verified FY-scoped tables (`vouchers`, `payments`, `bank_transfers`, `stock_adjustments`, `stock_movements`, `journal_entries`, `withholding_events`).
- **Application Governance (`IFinancialYearService` / `FinancialYearService`):**
  - Enforces locked-FY metadata immutability (`Status == FinancialYearStatus.Locked`), date-range-shrink protection against `EarliestActivityDate`/`LatestActivityDate`, unposted-document lock policy (`DEC-P10-05`), mandatory `Reason` + `OperatorId` on `LockAsync` and `ReopenAsync`, `lock_date` consistency (`LockAsync` -> `Status = FinancialYearStatus.Locked` + non-null `LockDate`; `ReopenAsync` -> `Status = FinancialYearStatus.Open` + `LockDate = null`), and atomic `audit_logs` write (`Operation = "Lock"` or `"Reopen"`, serialized via `AuditPayloadSerializer`) in the same `BEGIN IMMEDIATE` transaction.
  - **Terminology Consistency:** After `ReopenAsync` succeeds, the persisted row's status is strictly `FinancialYearStatus.Open`; the historical reopen event is recorded exclusively in `audit_logs`.

### 4.3 Follow-On Contract: `P10.1c` — Document-Series Governance (`UQ-P93B3-02`)
- `IDocumentSeriesService` wraps all 6 administrative lifecycle methods (`CreateAsync`, `UpdateMetadataAsync`, `AdvanceNextNumberAsync`, `SetDefaultAsync`, `RetireAsync`, `DeleteIfUnusedAsync`) AND exposes transactional `IUnitOfWork` allocation overloads (`AllocateNextNumberAsync(IUnitOfWork, long seriesId, ct)` and `AllocateNextDefaultNumberAsync(IUnitOfWork, long financialYearId, DocumentSeriesType, ct)`) consumed by downstream `P10.2`/`P10.4`/`P10.5` posting services.
- Every mutation and allocation verifies inside the active `BEGIN IMMEDIATE` transaction that the owning financial year exists and has `Status == FinancialYearStatus.Open` (rejecting `FinancialYearStatus.Locked` with `FinancialYearLockedException`).
- Downstream posting services MUST inject `IDocumentSeriesService` (never `IDocumentSeriesRepository` directly), verified by an automated convention test.
- Application-level enforcement (`DEC-P10-06` Option A, zero schema migrations) vs. SQLite trigger defense-in-depth (Option B, Company Migration `0003` compatible with `Never` cross-FY continuity where an `Open` FY2 updates only its own active row) remains explicitly distinguished.

---

## 5. Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

### 5.1 Proposed Exact File Allowlist for Recommended First Milestone (`P10.1a` — `8` Files)
> Unchanged from Revision 1 (`2` modified + `6` new); zero repository/Persistence/schema changes; includes `CompositionRootAndLoggingTests.cs`.

**Modified Files (`2`):**
1. `src/LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs` *(conditional on `DEC-P10-01` Option A)* — register `TimeProvider.System` & `ICompanySettingsService` and verify in `VerifySmokeTestComposition`.
2. `tests/LedgerDesk.Desktop.Tests/Composition/CompositionRootAndLoggingTests.cs` — verify `TimeProvider` and `ICompanySettingsService` DI resolution under `ValidateScopes = true, ValidateOnBuild = true` with `IUnitOfWork` still null.

**New Files (`6`):**
3. `src/LedgerDesk.Application/Abstractions/ApplicationExceptions.cs`
4. `src/LedgerDesk.Application/Services/AuditPayloadSerializer.cs` *(explicit recursive canonical UTF-8 JSON serializer per §4.1.2)*
5. `src/LedgerDesk.Application/Services/CompanySettingRedactionPolicy.cs`
6. `src/LedgerDesk.Application/Abstractions/Services/ICompanySettingsService.cs`
7. `src/LedgerDesk.Application/Services/CompanySettingsService.cs`
8. `tests/LedgerDesk.Integration.Tests/Application/CompanySettingsServiceTests.cs` *(includes canonical JSON determinism, duplicate-key/non-finite rejection, redaction, privacy & rollback tests)*

### 5.2 Projected Allowlists for Follow-On Milestones (Locked Separately in Each Milestone's Preflight)
- **`P10.1b` (`7` files: `4` modified + `3` new):** `IFinancialYearRepository.cs`, `FinancialYearRepository.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs` + `IFinancialYearService.cs`, `FinancialYearService.cs`, `FinancialYearServiceTests.cs`.
- **`P10.1c` (`5` files under `DEC-P10-06` Option A):** `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs` + `IDocumentSeriesService.cs`, `DocumentSeriesService.cs`, `DocumentSeriesServiceTests.cs` *(+ migration files if Option B)*.
- **`P10.1d` (`11` files under `DEC-P10-07` Option B; `+5` migration/enum files under Option A):** `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `DapperRepositoryHelper.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs` + `CompanyIdValidator.cs`, `SystemChartOfAccountsManifest.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs` *(+ Registry Migration `0002` & `CompanyProvisioningState` enum files if `DEC-P10-07` Option A)*.

---

## 6. Product Owner Decisions (ALL 8 EXPLICITLY OPEN / NOT APPROVED)

Every decision below is preserved from Revision 1 and remains **OPEN / NOT APPROVED**. None has been decided on the Product Owner's behalf.

1. **`DEC-P10-01` — Governance Milestone Split, Execution Order & Desktop DI Cadence *(Clarified per §3)***
   - **Option A (Recommended):** Split into `P10.1a`, `P10.1b`, `P10.1c`, `P10.1d` and execute sequentially (`P10.1a -> P10.1b -> P10.1c -> P10.1d`), registering each milestone's services in Desktop DI (`ServiceCollectionExtensions.cs` + `CompositionRootAndLoggingTests.cs`) within that milestone. *(Preserves technical DAG where `b/c/d` branch after `a`, while avoiding shared-file contention and isolating multi-DB crash recovery into `P10.1d`.)*
   - **Option B:** Split into the same four milestones, but execute Company Provisioning (`P10.1d`) first (after extracting shared primitives) with incremental Desktop DI wiring.
   - **Option C:** Execute `P10.1a -> P10.1b -> P10.1c -> P10.1d`, deferring all Desktop DI wiring to `P10.6`.
2. **`DEC-P10-02` — Company Registry CRUD Contract Design *(Applies to `P10.1d`)***
   - **Option A (Recommended):** Extend `ICompanyRegistryRepository` / `CompanyRegistryRepository` via `DapperRepositoryHelper` Registry helpers (preserving `DEC-P95-02` no-auto-create on startup).
   - **Option B:** Keep `ICompanyRegistryRepository` read-only and introduce separate `ICompanyRegistryWriteRepository`.
3. **`DEC-P10-03` — Wiring `LedgerDesk.Calculations` Engines Without Violating `ArchitectureBoundaryTests` *(Applies to `P10.4`–`P10.5`)***
   - **Option A (Recommended):** Zero-package Application-owned factory/facade (`ApplicationCalculationEngines`) inside `LedgerDesk.Application`.
   - **Option B:** Add `Microsoft.Extensions.DependencyInjection.Abstractions` to `LedgerDesk.Application.csproj` and expose `AddLedgerDeskApplicationServices()`.
   - **Option C:** Direct `LedgerDesk.Desktop -> LedgerDesk.Calculations` reference (not recommended).
4. **`DEC-P10-04` — Unambiguous `company_settings` Audit Redaction Policy *(Applies to `P10.1a`)***
   *(Universal invariant across all options: raw `SettingValue` NEVER enters exceptions, `Exception.Data`, or `ILogger` messages.)*
   - **Option A (Recommended — Fail-Closed):** Default-redact (`"[REDACTED]"`) + explicit code-reviewed safe-key allowlist + mandatory sensitive-key denylist override (tested for zero overlap) + explicit `IsSensitive = true` override.
   - **Option B (Maximum Privacy):** Unconditional redaction of all setting values in `audit_logs`.
   - **Option C (Fail-Open — Not Recommended):** Default-allow + sensitive-key denylist + `IsSensitive` flag.
5. **`DEC-P10-05` — Financial-Year Lock Behavior With Unposted `Draft`/`Validated` Documents *(Applies to `P10.1b`)***
   - **Option A (Recommended):** Fail closed — block `LockAsync` with `BusinessRuleViolationException` reporting per-table unposted counts.
   - **Option B:** Permit locking with unposted drafts present and enforce Application-layer draft guards.
6. **`DEC-P10-06` — `document_series` Locked-FY Enforcement Layer (`UQ-P93B3-02`) *(Applies to `P10.1c`)***
   - **Option A (Recommended):** Enforce in `DocumentSeriesService` inside `BEGIN IMMEDIATE` (zero schema migrations; convention test guards downstream posting services).
   - **Option B:** Add Company Migration `0003` with SQLite `FY_LOCKED` triggers alongside `DocumentSeriesService`.
7. **`DEC-P10-07` — Durable Representation of Incomplete Company Provisioning *(Applies to `P10.1d`; Re-evaluated per §2.2)***
   - **Option A (Recommended):** Registry Migration `0002` adding explicit `companies.provisioning_state` (`'Provisioning'`, `'Ready'`) + immutability trigger preventing `'Ready' -> 'Provisioning'`, cleanly separating provisioning lifecycle from business deactivation (`is_active = 0`) without modifying `workspace_operations_log`.
   - **Option B:** Keep Registry v1 unchanged (`is_active = 0`) with zero automatic repair of inactive rows and strict multi-guard operator-confirmed repair for `P3` (`last_opened_at IS NULL`, `S1` exact match, zero operational rows, zero `CompanyDeactivated` audit rows, explicit confirmation + `Reason`/`OperatorId`).
   - **Option C:** Registry Migration `0002` extending `workspace_operations_log` with `operation_type = 'Provision'` (not recommended due to P9.4 blast radius and `ManualRecoveryRequired` escalation risk).
8. **`DEC-P10-08` — `document_series` Lifecycle Audit Logging Scope *(Applies to `P10.1c`)***
   - **Option A (Recommended):** Audit all administrative lifecycle mutations (`Create`, `UpdateMetadata`, `AdvanceNextNumber`, `SetDefault`, `Retire`, `DeleteIfUnused`), not per-document `AllocateNextNumberAsync`.
   - **Option B:** Audit only `UpdateMetadata`, `Retire`, `DeleteIfUnused`.
   - **Option C:** No `audit_logs` entries on `document_series`.

---

## 7. Detailed Verification & Test Strategy

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `7 / 7` `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1. Canonical Audit JSON Serialization** | `P10.1a` | Byte-for-byte identical UTF-8 output for logically equivalent root objects with differing insertion orders; deeply nested objects (`3+` levels) with differing key orders; array element order preserved while nested object keys inside arrays are sorted; stable `null`/`bool`/`long`/`decimal`/`DateOnly`/`DateTimeOffset` (UTC)/enum output; duplicate property name in raw JSON rejected (`ApplicationValidationException`); `NaN`/`+Infinity`/`-Infinity`, unsupported CLR types, and excessive nesting depth (`> 32`) rejected; pre-serialization redaction verified; zero raw sensitive setting value in exception message, `Exception.Data`, or `ILogger`. |
| **2. Audit Atomicity & Redaction (`PO-2`)** | `P10.1a` | All 4 `CompanySettingValueType` validations; atomic `company_settings` + `audit_logs` on `Create`, `Update`, `Delete`; delete-missing returns `false` with zero audit rows; rollback leaves zero `company_settings` change AND zero `audit_logs` rows; redaction rules per approved `DEC-P10-04` (default-redact, allowlist, denylist override with zero-intersection test, explicit `IsSensitive = true` override); negative assertions on exceptions, `Exception.Data`, and captured `ILogger`. |
| **3. Financial-Year Lock, Reopen & Rollback (`FY-001..002`)** | `P10.1b` | Create & overlap rejection; locked-FY (`FinancialYearStatus.Locked`) metadata edit rejection; date-range-shrink rejection tested individually against all 7 FY-scoped tables; mandatory `Reason` & `OperatorId` on `LockAsync` and `ReopenAsync`; `LockAsync` transitions `Open -> Locked` with non-null `LockDate`; `ReopenAsync` transitions `Locked -> Open` with `LockDate = null` and appends `Operation = "Reopen"` audit row; unposted-draft lock blocking per `DEC-P10-05`; rollback leaves zero `audit_logs`. |
| **4. Document-Series Governance & Concurrency (`UQ-P93B3-02`)** | `P10.1c` | Reject all 6 lifecycle mutations AND transactional `AllocateNextNumberAsync` / `AllocateNextDefaultNumberAsync` when owning FY status is `FinancialYearStatus.Locked`; allow all operations when owning FY status is `FinancialYearStatus.Open` (both initially open and after a privileged `ReopenAsync` transitions a previously `Locked` FY back to `FinancialYearStatus.Open`); concurrent allocations serialized cleanly with unique monotonic numbers; `Never` cross-FY continuity when FY1 is `Locked` and FY2 is `Open`; convention test ensuring posting services inject `IDocumentSeriesService`. |
| **5. Provisioning Crash Injection & Seed Verification** | `P10.1d` | Fault injection at **P0**, **P1**, **P2** (and mid-Step-6 rollback proving atomic rollback to `S0`), and **P3**; complete 5-group seed verification (`S0`, `S1`, `S2`) covering `company_profile`, manifest COA, initial `Open` FY, all 10 `DocumentSeriesType` default series, and `ProvisionSeeded` `audit_logs` row. |
| **6. Abandoned Mutex Recovery** | `P10.1d` | Deterministic rooted-keeper `Mutex` abandonment test proving `CompanyProvisioningService` invokes `IWorkspaceRecoveryService.RecoverWorkspaceAsync(heldLock)` BEFORE any registry migration or DB write; succeeds on uninitialized & intact workspaces; fails closed without acknowledging recovery on `REGISTRY_CORRUPT` or non-empty `ManualRecoveryRequiredCompanyIds`. |
| **7. Partial / Corrupt DB & Deactivation Safety** | `P10.1d` | Corrupt DB, checksum mismatch, partial seed (e.g., 7/10 series, missing `audit_logs`, altered system account), contradictory retry metadata, and intentionally deactivated company (`Ready` + `is_active = 0` under Option A, or `CompanyDeactivated` / `last_opened_at != null` / missing operator confirmation under Option B) ALL fail closed with zero deletion, zero overwrite, and zero accidental resurrection. |
| **8. Idempotent Retry & Cross-Company Isolation** | `P10.1a`–`P10.1d` | Retrying from P0, P1, P2, P3 converges cleanly to one fully provisioned company with exact seed counts and zero duplicates; multi-company isolation tests across Company A and Company B for settings, FY, document series, and provisioning. |
| **9. Desktop DI Resolution & Phase 9 Regression** | Every milestone | `CompositionRootAndLoggingTests` (`ValidateScopes = true, ValidateOnBuild = true`, singleton identity, `IUnitOfWork` null, uninitialized workspace never auto-creates `registry.db`, synchronous `Dispose()`) + full `dotnet test LedgerDesk.sln -c Debug` (`>= 539` passed, `0` failed, `7/7` architecture tests). |

---

## 8. Risks, Unresolved Questions & Compliance Gates

### 8.1 Technical Risks & Mitigations
- **Accidental resurrection of intentionally deactivated companies:** Mitigated structurally by `DEC-P10-07` Option A (`provisioning_state` column + immutable `'Ready'` transition guard) or operationally by Option B's multi-guard operator-confirmed repair contract.
- **Non-deterministic or leaky audit JSON:** Mitigated by `AuditPayloadSerializer`'s explicit recursive `StringComparer.Ordinal` writer, duplicate-key rejection, pre-serialization redaction, and strict negative privacy tests.
- **Unapproved invented seed defaults:** Mitigated by refusing to invent numeric COA codes or document-series prefixes in Rev 2 and gating `P10.1d` on explicit PO approval of `SystemChartOfAccountsManifest` and default series prefixes.

### 8.2 Unresolved Questions Requiring Product Owner Input
1. **Product Owner Decisions `DEC-P10-01` through `DEC-P10-08`** (all OPEN).
2. **Initial Safe-Key Allowlist (`P10.1a`, if `DEC-P10-04` Option A is chosen):** Start empty (strictest fail-closed default) or with a specific small enumerated list of benign accounting/display keys?
3. **Authoritative `SystemChartOfAccountsManifest` & Default Document-Series Prefixes (`P10.1d`):** Exact canonical `account_code` strings, `account_sub_type` literals, parent hierarchy, and whether initial 10 default `document_series` rows use schema-default `prefix = ''` or PO-specified prefixes.
4. **Statutory Compliance Gate (`TAX-GATE-01`):** Remains **EXPLICITLY OPEN**, outside Phase 10 scope, and mandatory prior to any production release.

---

## 9. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- This Revision 2 document is strictly a read-only planning artifact.
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revision 0, Revision 1, and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- No implementation may begin until independent review completes, the Product Owner resolves the open decisions for the target milestone, and explicit written implementation authorization is granted.

