# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 1: Technical Corrections)

**Document ID:** `PREFLIGHT-P10-REV1`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Implementation Authorization:** **NOT GRANTED**
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`):** **ALL EXPLICITLY OPEN (Zero Decided on Product Owner's Behalf)**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Revision 0 Preservation & Verified Repository Baselines

### 1.1 Revision 0 Preservation Statement
- [Phase10-ReadOnly-Preflight-Plan-Rev0.md](./Phase10-ReadOnly-Preflight-Plan-Rev0.md) is preserved **byte-for-byte untouched** as a historical planning artifact.
- All prior Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 1 document supersedes Revision 0 solely as the active proposed planning specification addressing the Product Owner's six technical review findings.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `fd5dd8a237af1678224b6801ddd9a181332c87bf` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev1.md`) |

### 1.3 Summary of Corrections Applied from Revision 0 to Revision 1
1. **Company Provisioning Crash Recovery:** Replaced Rev 0's high-level sketch with a complete multi-boundary crash-recovery lifecycle, proving why `registry.db` + `company.db` cannot be one atomic SQLite transaction, proving that Phase 9's `workspace_operations_log` cannot represent `'Provision'` under Registry v1, proving the ambiguity of overloading `companies.is_active = 0` at post-seed/pre-activation crash (**Case P3**), specifying mandatory abandoned-lock recovery via `IWorkspaceRecoveryService`, and surfacing **`DEC-P10-07`** (OPEN).
2. **Redesigned `P10.1` Scope:** Split Rev 0's bundled 16-file `P10.1` into four independently testable, low-risk milestones (`P10.1a` Audited Company Settings -> `P10.1b` Financial-Year Governance -> `P10.1c` Document-Series Governance -> `P10.1d` Company Provisioning Foundation) and justified **`P10.1a`** as the smallest safe first milestone.
3. **Unambiguous Redaction Policy (`DEC-P10-04`):** Removed Rev 0's contradictory wording ("default-redact" described as a denylist) and established strictly unambiguous options: fail-closed **Default-Redact + Explicit Safe-Key Allowlist + Mandatory Sensitive-Key Denylist Override + Explicit Sensitivity Flag** (Option A) vs. **Unconditional Redaction** (Option B) vs. fail-open **Default-Allow + Denylist** (Option C), with a universal prohibition against raw setting values in exceptions or logs.
4. **Corrected Repository Contracts & File Allowlists:** Added previously omitted `tests/LedgerDesk.Desktop.Tests/Composition/CompositionRootAndLoggingTests.cs` (for DI changes) and verified `DapperRepositoryHelper.cs` (currently Company-only at `DapperRepositoryHelper.cs:32`) for `P10.1d`; defined exact `FinancialYearActivitySummaryRecord` contract for `P10.1b`; clearly separated Persistence methods from Application business rules.
5. **Document-Series Governance & Downstream Invocation:** Specified how `IDocumentSeriesService` guards all lifecycle + `AllocateNextNumberAsync` operations (including transactional `IUnitOfWork` overloads consumed by `P10.2`/`P10.4`/`P10.5` posting orchestrators so posting workflows never bypass FY-locked governance) and contrasted Application-level vs. SQLite-trigger protection.
6. **Decision Consistency & Hardened Test Matrix:** Preserved the meaning of `DEC-P10-01`..`DEC-P10-06`, refined `DEC-P10-01` and `DEC-P10-04` explicitly, added `DEC-P10-07` and `DEC-P10-08` (all OPEN), and expanded the test strategy across all ten required verification dimensions.

---

## 2. Corrected Architecture Findings (Verified Against Source at `b2fba7a`)

### 2.1 Existing Phase 9 Infrastructure Constraints Verified in Code
Direct inspection of `LedgerDesk.Persistence` and `LedgerDesk.DataAccess` established six critical constraints that govern Phase 10 design:

1. **`workspace_operations_log` Cannot Store Provisioning in Registry v1 (`docs/database/registry-schema.sql:110, 131-146, 172-221`):**
   - `operation_type TEXT NOT NULL CHECK (operation_type IN ('Backup', 'Restore'))`.
   - `staging_rel_path`, `pre_restore_rel_path`, `destination_archive_path`, `archive_sha256`, and `trg_workspace_ops_transition_guard` hard-enforce strictly `Backup` and `Restore` state machines.
   - Therefore, Phase 9's `WorkspaceOperationsJournal` **cannot** journal a `'Provision'` operation without a Registry schema migration (`0002`) and corresponding Persistence state-machine/enum updates.
2. **`SqliteUnitOfWorkFactory` Never Auto-Creates, Never Migrates, Never Acknowledges Abandoned Locks (`SqliteUnitOfWorkFactory.cs:22, 352-365, 457-462, 470-495`):**
   - Both `CreateRegistryUnitOfWorkAsync(heldLock)` and `CreateCompanyUnitOfWorkAsync(companyId, heldLock)` validate `IsHeld`, workspace root equality, `OwnsActiveHandle`, and reject `WasAbandoned && !IsAbandonedRecoveryCompleted` with `WorkspaceLockUnavailableException`.
   - Both call `VerifySchemaReadyAsync`, throwing `DatabaseNotReadyException` if `CurrentVersion == 0` or `HasPendingMigrations`.
   - `CreateCompanyUnitOfWorkAsync` validates `companyId` via `WorkspacePathGuard.ValidateCompanyId` and checks `InspectCompanySchemaAsync(companyId)`, but does **not** query `registry.db`'s `companies` table. Company active/provisioning eligibility is therefore an Application-layer responsibility.
3. **`WorkspaceRecoveryService` Is the Sole Authority to Acknowledge Abandoned Locks (`WorkspaceRecoveryService.cs:30, 100-170`):**
   - When `registry.db` does **not** exist yet (`WorkspaceRecoveryService.cs:106-115`), `RecoverWorkspaceAsync(heldLock)` safely acknowledges abandoned recovery (`abandonedLockRecovered = true`, `registryWasInitialized = false`) without creating `registry.db`.
   - When `registry.db` **does** exist (`WorkspaceRecoveryService.cs:117-169`), `RecoverWorkspaceAsync(heldLock)` first runs `PRAGMA integrity_check` + `PRAGMA foreign_key_check` (throwing `WorkspaceRecoveryException("REGISTRY_CORRUPT")` **without** acknowledging recovery if corrupt), recovers any non-terminal `Backup`/`Restore` operations, collects `ManualRecoveryRequiredCompanyIds`, and acknowledges abandoned recovery only when `registry.db` is intact (`DEC-P94-04`).
4. **`SqliteMigrationRunner` Enforces Abandoned-Lock Recovery Before Any Migration (`SqliteMigrationRunner.cs:151-182`):**
   - Both `MigrateRegistryAsync(heldLock)` and `MigrateCompanyAsync(companyId, heldLock)` reject `WasAbandoned && !IsAbandonedRecoveryCompleted` with `WorkspaceLockUnavailableException`.
   - `MigrateCompanyAsync` creates `Companies/<companyId>/company.db` (via `OpenCompanyConnectionAsync` -> `ReadWriteCreate` + `WorkspacePathGuard`) and migrates `0 -> 1 -> 2` one atomic step per version with pre-commit and read-only post-commit verification.
5. **`DapperRepositoryHelper` Currently Supports Company UoWs Only (`DapperRepositoryHelper.cs:24-36`):**
   - `GetCompanyTransactionContext` enforces `unitOfWork.DatabaseKind == DatabaseKind.Company && !string.IsNullOrWhiteSpace(unitOfWork.CompanyId)`.
   - `CompanyRegistryRepository` (`CompanyRegistryRepository.cs:14-63`) currently injects **only** `ISqliteConnectionFactory` (not `SqliteUnitOfWorkFactory`) and opens `OpenReadOnlyVerificationConnectionAsync` directly without holding `IWorkspaceLock`.
   - Extending `CompanyRegistryRepository` for Registry CRUD (in `P10.1d`) therefore **genuinely requires** adding Registry UoW / locked read-only helpers to `DapperRepositoryHelper.cs` (using `unitOfWork.DatabaseKind == DatabaseKind.Registry` and `OpenRegistryReadOnlySessionAsync`) and injecting `SqliteUnitOfWorkFactory` alongside `ISqliteConnectionFactory` (preserving `IsRegistryInitializedAsync` without creating `registry.db`).
6. **Strict 7-Project Acyclic Dependency Matrix (`ArchitectureBoundaryTests.cs:202-211`):**
   - `LedgerDesk.Application` references `LedgerDesk.Domain`, `LedgerDesk.Calculations`, and `Microsoft.Extensions.Logging.Abstractions` (NO `LedgerDesk.Persistence`, NO `LedgerDesk.DataAccess`, NO DI NuGet package).
   - `LedgerDesk.Desktop` references `Domain`, `Application`, `Persistence`, `DataAccess`, `Reporting` (NO direct `LedgerDesk.Calculations`).
   - Canonical UUID v4 validation inside `LedgerDesk.Application` cannot reference `WorkspacePathGuard` (`ARCH-TEST-03`); it must use a pure Domain/Application validator matching the exact 36-char lowercase RFC 4122 grammar, while `LedgerDesk.Persistence` enforces OS canonical containment and NTFS reparse-point checks.

---

### 2.2 Complete Company Provisioning Lifecycle & Crash-Recovery Analysis

#### Why Registry and Company Writes Cannot Be One Atomic SQLite Transaction
`registry.db` and `Companies/<companyId>/company.db` are **two separate SQLite database files**, each with its own independent WAL (`-wal`/`-shm`) and transaction log:
- `ISqliteConnectionFactory` enforces isolated, single-database connections; `ATTACH DATABASE` is prohibited so every company database remains independently migratable, backupable, and restorable.
- Even if `ATTACH` were attempted, SQLite's documented WAL behavior does **not** guarantee atomic crash recovery across two WAL-mode database files.
- Consequently, company provisioning is inherently a **multi-step, cross-database workflow** that must be designed for deterministic crash recovery and idempotent retry/repair at every boundary.

#### Evaluation: Can an Inactive Registry Record (`companies.is_active = 0`) Safely Represent Incomplete Provisioning?
**Finding: Partially — NOT unambiguously across all crash windows.**

Inspecting `docs/database/registry-schema.sql:62-81`, `companies` currently has only:
`company_id`, `company_name`, `database_path`, `created_at`, `updated_at`, `is_active IN (0, 1)`, `last_opened_at`.

Because `is_active = 0` already represents a **legitimately provisioned and later business-deactivated company**, overloading `is_active = 0` creates four distinct crash states with unequal ambiguity:

| Crash State | State of `registry.db` | State of `Companies/<uuid>/company.db` | Unambiguously Detectable Under Registry v1 (`is_active = 0`)? |
|---|---|---|---|
| **P0** (Crash after pre-register, before company DB file creation) | Row exists (`is_active = 0`) | File absent (`InspectCompanySchemaAsync` -> `CurrentVersion = 0`) | **Yes** — a deactivated live company always has a migrated DB. |
| **P1** (Crash during company DB migration `0 -> 1 -> 2`) | Row exists (`is_active = 0`) | `CurrentVersion < LatestAvailableVersion` (`0` or `1`) or migration quarantine state | **Yes** — pending migrations / unversioned state proves incomplete setup. |
| **P2** (Crash after `v2` migration, before seeding commit — or mid-seeding rollback) | Row exists (`is_active = 0`) | Migrated `v2`, **zero** `company_profile` rows (`profile_id = 1` absent) and zero seeded COA/FY rows | **Yes** — seeding executes in ONE atomic `BEGIN IMMEDIATE` transaction, so either all seed rows exist or zero exist. |
| **P3** (Crash **after** seeding transaction committed, **before** final `UPDATE companies SET is_active = 1`) | Row exists (`is_active = 0`, `last_opened_at IS NULL`) | Migrated `v2`, **complete** `company_profile`, system COA, initial FY, default `document_series`, initial `audit_logs` | **NO (Ambiguous in Registry v1!)** — structurally identical to a company that was activated, never opened (`last_opened_at IS NULL`), and intentionally deactivated by the user! |

**Design Consequence (Surfaced as Open Decision `DEC-P10-07`):**
- **If Registry stays at v1 (`DEC-P10-07` Option B):** Automatic startup repair MUST **never** blindly flip `is_active = 0 -> 1` on a P3 company (doing so could resurrect an intentionally deactivated company). P0/P1/P2 can be identified unambiguously as incomplete; P3 can be resumed/completed **only** through an explicit, operator/caller-initiated idempotent retry/repair command supplying the specific `companyId` (or after confirming the company was never deactivated).
- **If Registry adds Migration `0002` (`DEC-P10-07` Option A — Recommended):** Adding an explicit `provisioning_state TEXT NOT NULL DEFAULT 'Ready' CHECK (provisioning_state IN ('Provisioning', 'Ready'))` column to `companies` cleanly separates **provisioning lifecycle** (`Provisioning` -> `Ready`) from **business lifecycle** (`is_active = 0 | 1`). Every crash state **P0, P1, P2, and P3** has `provisioning_state = 'Provisioning'`, whereas a deactivated company has `provisioning_state = 'Ready' AND is_active = 0`. Zero ambiguity remains!

#### Complete 8-Step Crash-Safe Provisioning Protocol
Every provisioning or repair call executes under **one caller-held exclusive `IWorkspaceLockHandle`** acquired once at the entry of `CompanyProvisioningService`:

1. **Step 1 — Validate Request & Canonical Company ID (Pre-Lock / Pure):**
   - Validate company profile fields (`CompanyName`, `EntityType`, `GstRegistrationType`, `AatoTier`, `FyStartMonth`, initial FY `Label`/`StartDate`/`EndDate` with `StartDate < EndDate`, `OperatorId`).
   - If caller supplies an explicit `CompanyId` (for idempotent retry/repair), validate exact 36-character lowercase RFC 4122 UUID v4 format (`CompanyIdValidator`); otherwise generate a new canonical lowercase UUID v4.
   - Derive canonical expected relative path `Companies/<companyId>/company.db` (never accept user-supplied paths).
2. **Step 2 — Acquire Exclusive Workspace Lock & Run Mandatory Abandoned-Lock Recovery:**
   - Acquire `IWorkspaceLock.AcquireAsync(lockTimeout, ct)`.
   - **Mandatory abandoned-lock rule:** If `lockHandle.WasAbandoned` is `true`, **before any database open, inspection write, or schema migration**, invoke `IWorkspaceRecoveryService.RecoverWorkspaceAsync(lockHandle, ct)`.
   - Fail closed immediately if:
     - `RecoverWorkspaceAsync` throws `WorkspaceRecoveryException` (e.g., `REGISTRY_CORRUPT` — abandoned recovery is NOT acknowledged), OR
     - `summary.ManualRecoveryRequiredCompanyIds.Count > 0` (workspace is in `ManualRecoveryRequired` state; refuse new mutations until resolved, consistent with `DEC-P95-01`).
   - Confirm `lockHandle.IsAbandonedRecoveryCompleted` (if `WasAbandoned` was `true`) before proceeding.
3. **Step 3 — Explicit Registry Initialization / Migration (Preserving `DEC-P95-02`):**
   - Startup (`DesktopStartupCoordinator`) still never auto-creates `registry.db`. Only explicit user/application provisioning initializes a fresh workspace:
   - Call `ISchemaMigrationRunner.InspectRegistrySchemaAsync(ct)`.
   - If `CurrentVersion == 0` or `HasPendingMigrations`: call `ISchemaMigrationRunner.MigrateRegistryAsync(lockHandle, ct)`.
   - If `InspectRegistrySchemaAsync` throws corruption/incompatible-version/checksum-mismatch, fail closed immediately without touching files.
4. **Step 4 — Check Existing Registry Entry & Pre-Register Company (`registry.db` Tx #1):**
   - Open `CreateRegistryUnitOfWorkAsync(lockHandle, ct)` and begin `BEGIN IMMEDIATE`.
   - Query `ICompanyRegistryRepository.GetByIdAsync(regUow, companyId, ct)`:
     - **If absent (new provisioning):** Insert `companies` row with `is_active = 0` (and `provisioning_state = 'Provisioning'` under `DEC-P10-07` Option A) and `database_path = "Companies/" + companyId + "/company.db"`. Commit `regUow`.
     - **If already active / Ready (`is_active = 1`, or `provisioning_state = 'Ready'`):**
       - On `ProvisionCompanyAsync` with explicit retry key: treat as **idempotent already-completed** (return existing provisioned result without mutating anything) or fail with `BusinessRuleViolationException` if conflicting metadata is supplied.
       - On `RepairIncompleteProvisioningAsync`: reject — company is already provisioned (`Ready`); never touch a ready/deactivated company!
     - **If incomplete (`provisioning_state = 'Provisioning'`, or `is_active = 0` in repair mode under v1):** Proceed to Step 5 to inspect and resume idempotently.
   - Dispose `regUow` (closing connection while still holding `lockHandle`).
5. **Step 5 — Inspect & Safely Migrate Company Database (`company.db`):**
   - Call `ISchemaMigrationRunner.InspectCompanySchemaAsync(companyId, ct)`.
   - **Safe handling of partially initialized / corrupted company DBs:**
     - If `InspectCompanySchemaAsync` throws `MigrationHistoryInvalidException`, `MigrationChecksumMismatchException`, `IncompatibleSchemaVersionException`, or `SqliteCorruptionException`: **FAIL CLOSED immediately** (never delete or overwrite an unrecognized/corrupt database file automatically; leave registry record inactive/Provisioning and surface sanitized diagnostic error).
     - If `CurrentVersion == 0` or `HasPendingMigrations`: call `ISchemaMigrationRunner.MigrateCompanyAsync(companyId, lockHandle, ct)`.
6. **Step 6 — Atomic Single-Transaction Company Seeding (`company.db` Tx #2):**
   - Open `CreateCompanyUnitOfWorkAsync(companyId, lockHandle, ct)` and begin ONE `BEGIN IMMEDIATE` transaction.
   - **Idempotency & partial-initialization safety check BEFORE writing:**
     - Read `ICompanyProfileRepository.GetAsync(compUow, ct)`, `IAccountRepository.ListAllAsync(compUow, includeInactive: true, ct)`, and `IFinancialYearRepository.ListAllAsync(compUow, ct)`.
     - **Sub-case 6a (Clean unseeded DB — P0/P1/P2):** `profile == null && accounts.Count == 0 && financialYears.Count == 0`:
       1. Upsert singleton `company_profile` (`profile_id = 1`).
       2. Run `SystemChartOfAccountsSeeder.SeedAsync(compUow, nowUtc, ct)` inserting all mandatory `is_system = 1` accounts required by `accounting-and-fifo-spec.md §3`.
       3. Create initial `Open`, `IsDefault = true` financial year via `IFinancialYearRepository.CreateAsync`.
       4. Seed default `document_series` rows for all 10 `DocumentSeriesType` values for that initial FY via `IDocumentSeriesRepository.CreateAsync`.
       5. Append initial `audit_logs` row (`entity_type = "CompanyProvisioning"`, `entity_id = companyId`, `operation = "ProvisionSeeded"`, `operator_id`, `reason`).
       6. Commit `compUow` atomically! *(If ANY step throws, SQLite rolls back ALL five writes cleanly back to clean P2 state!)*
     - **Sub-case 6b (Already cleanly seeded — P3 crash resume):** `profile != null`, all required system COA codes exist, initial FY exists, default document series exist: skip seeding without duplicating rows and proceed to Step 7!
     - **Sub-case 6c (Inconsistent partial seed — e.g., externally tampered DB with partial accounts and no profile):** **FAIL CLOSED** with `BusinessRuleViolationException` (never blindly overwrite or delete existing data!).
   - Dispose `compUow` (closing connection while still holding `lockHandle`).
7. **Step 7 — Final Registry Activation (`registry.db` Tx #3):**
   - Open `CreateRegistryUnitOfWorkAsync(lockHandle, ct)` and begin `BEGIN IMMEDIATE`.
   - Activate company (`is_active = 1`, `updated_at = nowUtc`, and `provisioning_state = 'Ready'` under `DEC-P10-07` Option A).
   - Commit `regUow` and dispose `regUow`.
8. **Step 8 — Release `IWorkspaceLockHandle`:**
   - Deterministic `await using` disposal releases the OS mutex only after every SQLite connection is closed.

#### Crash & Failure Recovery Matrix Across Every Boundary
| Failure / Crash Point | Resulting Disk / DB State | Recovery / Retry Behavior |
|---|---|---|
| **Crash before Step 3 commit** (uninitialized workspace) | No `registry.db` (or rolled-back migration 0001) | Next call sees `WasAbandoned = true` -> runs `RecoverWorkspaceAsync` (acknowledges uninit workspace) -> cleanly initializes `registry.db` from scratch. |
| **Crash during Step 4** (before registry `INSERT` commit) | `registry.db` intact with zero row for `companyId`; no `Companies/<uuid>/` | Clean rollback; retry creates everything cleanly. |
| **Crash between Step 4 and Step 5 (P0)** | `companies` row exists (`is_active = 0` / `Provisioning`); no `company.db` | Abandoned recovery runs -> retry with same `companyId` detects existing incomplete row -> creates & migrates `company.db` -> seeds -> activates. |
| **Crash mid-Step 5 (P1)** | `companies` row exists (`is_active = 0` / `Provisioning`); `company.db` at v0 or v1 (or rolled back by `SqliteMigrationRunner`) | Abandoned recovery runs -> `InspectCompanySchemaAsync` validates history -> `MigrateCompanyAsync` finishes remaining versions (or fails closed if corrupt). |
| **Crash between Step 5 and Step 6, or mid-Step 6 (P2)** | `companies` row exists (`is_active = 0` / `Provisioning`); `company.db` at v2 with **zero** seed rows (Step 6 rollback guarantees all-or-nothing) | Abandoned recovery runs -> retry verifies v2 + zero profile/COA/FY -> executes Step 6 atomically -> Step 7 activates. |
| **Crash between Step 6 and Step 7 (P3)** | `companies` row exists (`is_active = 0` / `Provisioning`); `company.db` at v2 with **complete** seed rows | Under `DEC-P10-07` Option A: `provisioning_state = 'Provisioning'` unambiguously identifies P3 -> retry verifies complete seed (Sub-case 6b) -> Step 7 flips `provisioning_state = 'Ready', is_active = 1`. Under Option B: explicit `RepairIncompleteProvisioningAsync(companyId)` completes Step 7 only when caller explicitly targets that `companyId` (never auto-activating arbitrary `is_active = 0` rows). |
| **Failure on corrupt/tampered `company.db`** | Unrecognized tables, checksum mismatch, or inconsistent partial seed | **Fail closed** — zero destructive deletion; registry record remains inactive/`Provisioning`; operator receives sanitized failure code. |

---

## 3. Revised Milestone Dependency Graph (Splitting `P10.1`)

Revision 0 bundled four distinct subsystems into a single 16-file `P10.1` milestone. Splitting governance into four focused, independently testable sub-milestones drastically reduces review surface, isolates multi-DB crash recovery from single-DB governance, and establishes reusable Application primitives first:

```text
P10.1a (Audited Company Settings [PO-2] + ApplicationExceptions + AuditPayloadSerializer + TimeProvider DI)
   │
   ├──► P10.1b (Financial-Year Governance [FY-001/FY-002] + FinancialYearActivitySummaryRecord)
   │       │
   │       └──► P10.1c (Document-Series Governance [UQ-P93B3-02] + Transactional Allocation Facade)
   │
   └──► P10.1d (Company Provisioning Foundation + System COA Seeder + Registry CRUD + Crash Recovery)
           │
           ▼  (P10.1a..d complete)
        P10.2 (11-Step JournalPostingService, Manual Journals, Opening Balances/Stock & Controlled Reversal)
           │
           ├──► P10.3 (Remaining Master-Data Services: Accounts, Parties, Items, TaxRates, ExpenseCategories, WHT Rules, Profile)
           │
           ├──► P10.4 (Transactional Wave 1: Vouchers + GST + Rounding + Landed Cost + FIFO + GL)
           │       │
           │       └──► P10.5 (Transactional Wave 2: Payments/Settlements, Bank Transfers, Stock Adjustments, Withholding)
           │               │
           └───────────────┴──► P10.6 (Final Composition Verification, E2E Accounting Reconciliation & Phase 10 Closeout)
```

### 3.1 Dependency & Risk Comparison of the Four Governance Sub-Milestones
| Sub-Milestone | Depends On | Touch Surface | Multi-DB Crash Recovery? | Schema Migration? | Why Ordered Here |
|---|---|---|---|---|---|
| **`P10.1a` Audited Company Settings (`PO-2`)** | Phase 9 baseline only | **Smallest (`8` files)** | **No** (single `company.db` tx) | **No** | **Recommended smallest safe first milestone:** closes Phase 9's deferred `PO-2`, introduces reusable `ApplicationExceptions`, `AuditPayloadSerializer`, and `TimeProvider.System` DI wiring with zero multi-DB or schema risk. |
| **`P10.1b` Financial-Year Governance (`FY-001..002`)** | `P10.1a` (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) | Small (`~7` files) | **No** (single `company.db` tx) | **No** | Establishes FY `Open`/`Locked` governance and `FinancialYearActivitySummaryRecord` needed before Document-Series locking and GL posting. |
| **`P10.1c` Document-Series Governance (`UQ-P93B3-02`)** | `P10.1a`, `P10.1b` | Small (`~6` files) | **No** (single `company.db` tx) | **No** *(Option A)* / `0003` *(Option B)* | Wraps all `document_series` lifecycle & allocation calls with FY-`Open` checks before `P10.2`/`P10.4`/`P10.5` posting services consume it. |
| **`P10.1d` Company Provisioning & System COA Seeder** | `P10.1a` (and uses `IFinancialYearRepository` / `IDocumentSeriesRepository` + `ICompanyRegistryRepository`) | Medium (`~11–14` files) | **Yes** (cross-DB `registry.db` + `company.db` + abandoned lock) | Depends on **`DEC-P10-07`** (`0002` Registry vs. v1) | Isolates the highest-risk cross-DB state machine into its own dedicated, rigorously fault-injected milestone once single-DB governance primitives are proven! |

*(Alternative ordering — starting with `P10.1d` Company Provisioning first — is preserved as an explicit choice under **`DEC-P10-01`** so the Product Owner retains full control.)*

---

## 4. Corrected First-Milestone Scope (`P10.1a`) & Follow-On Governance Specifications

### 4.1 Recommended First Milestone: `P10.1a` — Audited Company Settings & Application Governance Primitives
**Scope:**
1. **Sanitized Application Exception Hierarchy (`ApplicationExceptions.cs`):**
   - `ApplicationServiceException` (abstract/base, carries sanitized `ErrorCode` — never raw secrets, PII, SQL, or paths)
   - `ApplicationValidationException`
   - `BusinessRuleViolationException`
   - `EntityNotFoundException`
   - `FinancialYearLockedException` (pre-defined cleanly for `P10.1b`/`P10.1c`/`P10.2+`)
2. **Canonical Audit Payload Serializer (`AuditPayloadSerializer.cs`):**
   - Deterministic `System.Text.Json` serialization helper (sorted/stable property order, camelCase, zero indentation bloat) for `audit_logs.previous_state_json` and `audit_logs.new_state_json`.
3. **Company Setting Redaction & Classification Policy (`CompanySettingRedactionPolicy.cs`):**
   - Implements whichever option the Product Owner approves for **`DEC-P10-04`** (default-redact + explicit safe-key allowlist + mandatory sensitive-key denylist override + explicit `IsSensitive` metadata flag, OR unconditional redaction).
   - Enforces the universal privacy invariant: **raw `SettingValue` NEVER appears in exceptions or `ILogger` messages**.
4. **Typed, Audited Company Settings Service (`ICompanySettingsService` / `CompanySettingsService`):**
   - `GetAsync(companyId, settingKey, ct)` and `ListAllAsync(companyId, ct)` (locked read-only via `ICompanySettingsRepository`).
   - `UpsertAsync(companyId, request, ct)`:
     - Validates `SettingKey` (non-empty trimmed, canonical length/charset), `OperatorId` (non-empty), `ValueType` (`Enum.IsDefined`), and strict value parsing:
       - `CompanySettingValueType.Integer`: `long.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out _)`
       - `CompanySettingValueType.Boolean`: exact `"true"` or `"false"` (lowercase canonical boolean)
       - `CompanySettingValueType.Json`: valid UTF-8 JSON via `JsonDocument.Parse`
       - `CompanySettingValueType.String`: non-null string
     - Opens one `IUnitOfWork` (`CreateCompanyUnitOfWorkAsync`), begins `BEGIN IMMEDIATE`:
       - Reads existing row (`GetByKeyAsync(uow, key)`),
       - Executes `ICompanySettingsRepository.UpsertAsync(uow, record)`,
       - Appends `AuditLogRecord` (`EntityType = "CompanySetting"`, `EntityId = normalizedKey`, `Operation = existing is null ? "Create" : "Update"`, `OccurredAtUtc = _timeProvider.GetUtcNow()`, redacted `PreviousStateJson` / `NewStateJson`, `Reason`, `OperatorId`) via `IAuditLogRepository.AppendAsync(uow, audit)`,
       - Commits atomically! *(If either write fails, rollback leaves zero `company_settings` mutation and zero `audit_logs` rows!)*
   - `DeleteAsync(companyId, settingKey, reason, operatorId, ct)`:
     - Inside one `BEGIN IMMEDIATE` transaction, loads existing row; if absent, returns `false` with zero `audit_logs`; if present, deletes via `ICompanySettingsRepository.DeleteAsync(uow, key)` and appends `Operation = "Delete"` `audit_logs` with redacted `PreviousStateJson` and `NewStateJson = null`, then commits atomically.
5. **Desktop DI Registration & Composition Test Update:**
   - Register `TimeProvider.System` (singleton) and `ICompanySettingsService` -> `CompanySettingsService` (singleton, stateless) in `ServiceCollectionExtensions.cs` and verify in `VerifySmokeTestComposition` and `CompositionRootAndLoggingTests.cs` (per `DEC-P10-01`).

### 4.2 Exact Contract Specification for `P10.1b` — Financial-Year Governance (`IFinancialYearRepository` + `IFinancialYearService`)
Verified against `docs/database/company-schema.sql` (`FY_DATE_RANGE` triggers and `status` CHECK constraints on all 7 FY-scoped tables):

- **New Immutable Persistence Record (in `IFinancialYearRepository.cs`):**
  ```csharp
  public sealed record FinancialYearActivitySummaryRecord
  {
      public DateOnly? EarliestActivityDate { get; init; }
      public DateOnly? LatestActivityDate { get; init; }
      public int UnpostedVoucherCount { get; init; }
      public int UnpostedPaymentCount { get; init; }
      public int UnpostedBankTransferCount { get; init; }
      public int UnpostedStockAdjustmentCount { get; init; }
      public int DraftJournalEntryCount { get; init; }
      public int DraftWithholdingEventCount { get; init; }

      public int TotalUnpostedDocumentCount =>
          UnpostedVoucherCount
          + UnpostedPaymentCount
          + UnpostedBankTransferCount
          + UnpostedStockAdjustmentCount
          + DraftJournalEntryCount
          + DraftWithholdingEventCount;

      public bool HasAnyActivity => EarliestActivityDate.HasValue || LatestActivityDate.HasValue;
  }
  ```
- **New Persistence-Only Repository Methods (on `IFinancialYearRepository` / `FinancialYearRepository`):**
  - `Task<FinancialYearActivitySummaryRecord> GetActivitySummaryAsync(string companyId, long financialYearId, CancellationToken cancellationToken = default);`
  - `Task<FinancialYearActivitySummaryRecord> GetActivitySummaryAsync(IUnitOfWork unitOfWork, long financialYearId, CancellationToken cancellationToken = default);`
  - *Exact SQL coverage (7 tables, 100% schema-verified):*
    - Dates (`MIN`/`MAX`): `vouchers.voucher_date`, `payments.payment_date`, `bank_transfers.transfer_date`, `stock_adjustments.adjustment_date`, `stock_movements.movement_date`, `journal_entries.entry_date`, `withholding_events.withholding_recognition_date`.
    - Unposted counts: `vouchers` (`status IN ('Draft', 'Validated')`), `payments` (`status IN ('Draft', 'Validated')`), `bank_transfers` (`status IN ('Draft', 'Validated')`), `stock_adjustments` (`status IN ('Draft', 'Validated')`), `journal_entries` (`status = 'Draft'`), `withholding_events` (`status = 'Draft'`).
- **Strict Persistence vs. Business-Rule Separation:**
  - `FinancialYearRepository` returns factual SQL aggregates only and enforces zero business policy.
  - `FinancialYearService` enforces: locked-FY metadata immutability, date-range-shrink guard (`newStartDate <= EarliestActivityDate && newEndDate >= LatestActivityDate`), mandatory non-empty `reason` + `operator_id` on `LockAsync` and `ReopenAsync`, `lock_date` consistency (`Locked` requires non-null `lock_date`; `Open` clears `lock_date` to `null`), unposted-document policy (`DEC-P10-05`), and atomic `audit_logs` write in the same `BEGIN IMMEDIATE` transaction.

### 4.3 Document-Series Governance & Downstream Invocation (`P10.1c`)
**How Every Lifecycle & Allocation Operation Enforces Locked-FY Rules:**
1. **`IDocumentSeriesService` Wraps ALL 7 Write/Allocation Methods on `IDocumentSeriesRepository`:**
   - Standalone company-scoped methods (open their own `BEGIN IMMEDIATE` UoW):
     - `CreateAsync`, `UpdateMetadataAsync`, `AdvanceNextNumberAsync`, `SetDefaultAsync`, `RetireAsync`, `DeleteIfUnusedAsync`.
   - **Transactional `IUnitOfWork` overloads (specifically designed for downstream posting orchestrators in `P10.2`, `P10.4`, `P10.5`):**
     - `AllocateNextNumberAsync(IUnitOfWork unitOfWork, long seriesId, CancellationToken cancellationToken = default)`
     - `AllocateNextDefaultNumberAsync(IUnitOfWork unitOfWork, long financialYearId, DocumentSeriesType documentType, CancellationToken cancellationToken = default)`
2. **Mandatory Pre-Mutation FY Guard Inside the Active `BEGIN IMMEDIATE` Transaction:**
   - For `CreateAsync`: load `IFinancialYearRepository.GetByIdAsync(uow, request.FinancialYearId)` -> throw `EntityNotFoundException` if missing, throw `FinancialYearLockedException` if `fy.Status == FinancialYearStatus.Locked`.
   - For `UpdateMetadataAsync`, `AdvanceNextNumberAsync`, `SetDefaultAsync`, `RetireAsync`, `DeleteIfUnusedAsync`, and `AllocateNextNumberAsync`: load `IDocumentSeriesRepository.GetByIdAsync(uow, seriesId)` -> load its owning `IFinancialYearRepository.GetByIdAsync(uow, series.FinancialYearId)` -> throw `FinancialYearLockedException` if `fy.Status == FinancialYearStatus.Locked`.
   - Because `BEGIN IMMEDIATE` holds the SQLite write lock (and `IWorkspaceLock` holds the workspace mutex), the FY status cannot transition from `Open` to `Locked` between the FY check and the `document_series` mutation.
3. **Preventing Downstream Posting Services from Bypassing Governance:**
   - `P10.2` (`JournalPostingService`), `P10.4` (`VoucherPostingService`), and `P10.5` (`PaymentPostingService`, `BankTransferPostingService`, `StockAdjustmentPostingService`) MUST inject **`IDocumentSeriesService`** (NEVER `IDocumentSeriesRepository` directly!) for number allocation inside their posting `BEGIN IMMEDIATE` transactions.
   - An automated architecture/convention test in Phase 10 can verify that no Application posting service under `LedgerDesk.Application.Services` (outside `DocumentSeriesService` and `CompanyProvisioningService`) takes a constructor dependency on `IDocumentSeriesRepository`.
4. **Clear Distinction — Application-Level Protection vs. SQLite-Trigger Protection (`DEC-P10-06`):**
   - **Application-level (`DocumentSeriesService`, Option A):** Blocks all mutations & allocations on locked FYs for every caller going through Application services, requires **zero** schema migrations (`company.db` stays at v2), and produces rich `FinancialYearLockedException` errors. *Limitation:* A caller invoking `IDocumentSeriesRepository` directly (or raw SQL) is not blocked by SQLite itself.
   - **SQLite-trigger defense-in-depth (Company Migration `0003`, Option B):** Adds `BEFORE INSERT` / `BEFORE UPDATE` / `BEFORE DELETE` `FY_LOCKED` triggers on `document_series`, blocking even direct repository or raw SQL writes on locked FYs. *Trade-off:* Adds migration `0003` (`docs/database/company-schema.sql`, `0003_*.sql`, `MigrationScriptDefinition.cs`, migration tests), and must be designed carefully so `Never` reset-policy cross-FY synchronization (where allocating in an **open** FY2 updates `next_number` only on the active target FY2 row — verified in `DocumentSeriesRepository` Rev 6 — and never writes to retired/locked FY1 rows) is never broken by the trigger!

---

## 5. Corrected Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

### 5.1 Proposed Exact File Allowlist for Recommended First Milestone (`P10.1a` — `8` Files)
> Zero repository changes, zero Persistence changes, zero schema migrations, includes `CompositionRootAndLoggingTests.cs` for DI verification.

**Modified Files (`2`):**
| # | File Path | Layer | Scope |
|---|---|---|---|
| 1 | `src/LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs` | Desktop | Register `TimeProvider.System` (singleton) and `ICompanySettingsService` -> `CompanySettingsService` (singleton); verify both in `VerifySmokeTestComposition` *(conditional on `DEC-P10-01` Option A)* |
| 2 | `tests/LedgerDesk.Desktop.Tests/Composition/CompositionRootAndLoggingTests.cs` | Desktop.Tests | Assert `TimeProvider` and `ICompanySettingsService` resolve cleanly under `ValidateScopes = true, ValidateOnBuild = true` with singleton identity and `IUnitOfWork` still null |

**New Files (`6`):**
| # | File Path | Layer | Scope |
|---|---|---|---|
| 3 | `src/LedgerDesk.Application/Abstractions/ApplicationExceptions.cs` | Application | Sanitized `ApplicationServiceException`, `ApplicationValidationException`, `BusinessRuleViolationException`, `EntityNotFoundException`, `FinancialYearLockedException` |
| 4 | `src/LedgerDesk.Application/Services/AuditPayloadSerializer.cs` | Application | Canonical deterministic JSON serializer for `audit_logs` payloads |
| 5 | `src/LedgerDesk.Application/Services/CompanySettingRedactionPolicy.cs` | Application | Unambiguous redaction/classification policy implementing approved `DEC-P10-04` option |
| 6 | `src/LedgerDesk.Application/Abstractions/Services/ICompanySettingsService.cs` | Application | Service contract + immutable request/result records (`CompanySettingUpsertRequest`, etc.) |
| 7 | `src/LedgerDesk.Application/Services/CompanySettingsService.cs` | Application | Typed validation, atomic `company_settings` + `audit_logs` orchestration, redacted audit payloads, privacy-safe logging |
| 8 | `tests/LedgerDesk.Integration.Tests/Application/CompanySettingsServiceTests.cs` | Integration.Tests | Full real-SQLite integration tests (all 4 value types, atomic audit on Create/Update/Delete, rollback -> zero `audit_logs`, redaction policy, zero raw-value leak in exceptions & captured `ILogger`, cross-company isolation) |

### 5.2 Projected Allowlists for Subsequent Governance Milestones (For Complete PO Visibility)
- **`P10.1b` — Financial-Year Governance (`7` files: `4` modified + `3` new):**
  - *Modified:* `IFinancialYearRepository.cs` (add `FinancialYearActivitySummaryRecord` + `GetActivitySummaryAsync` overloads), `FinancialYearRepository.cs` (implement parameterized 7-table SQL query), `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`.
  - *New:* `IFinancialYearService.cs`, `FinancialYearService.cs`, `FinancialYearServiceTests.cs`.
- **`P10.1c` — Document-Series Governance (`5` files under `DEC-P10-06` Option A: `2` modified + `3` new):**
  - *Modified:* `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`.
  - *New:* `IDocumentSeriesService.cs`, `DocumentSeriesService.cs`, `DocumentSeriesServiceTests.cs`.
  - *(If `DEC-P10-06` Option B is chosen, also modifies `docs/database/company-schema.sql`, `MigrationScriptDefinition.cs`, `SqliteMigrationRunnerTests.cs` and adds `0003_DocumentSeriesFyLockGuards.sql`.)*
- **`P10.1d` — Company Provisioning Foundation (`11` files under `DEC-P10-07` Option B; `+4` migration/schema files under Option A):**
  - *Modified:* `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `DapperRepositoryHelper.cs` *(verified required for `DatabaseKind.Registry` UoW & locked RO execution!)*, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`.
  - *New:* `CompanyIdValidator.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs` (including crash injection & abandoned-lock recovery), plus `CompanyRegistryRepositoryTests.cs` (or combined).
  - *(If `DEC-P10-07` Option A is chosen: additionally modifies `docs/database/registry-schema.sql`, `MigrationScriptDefinition.cs`, `SqliteMigrationRunnerTests.cs` and adds `0002_CompanyProvisioningState.sql` + `SqlEnumCodec.cs`/`DapperTypeHandlerRegistrar.cs` if `CompanyProvisioningState` enum is registered.)*

### 5.3 Persistence vs. Application Boundary Verification Table
| Existing / Proposed Contract | Layer | Persistence Responsibility ONLY | Application Business Rule Responsibility |
|---|---|---|---|
| `ICompanySettingsRepository` *(existing — unchanged)* | DataAccess | Parameterized CRUD on `company_settings`; zero `audit_logs` | `CompanySettingsService`: typed value parsing, atomic `audit_logs`, redaction policy, privacy-safe logging |
| `IAuditLogRepository` *(existing — unchanged)* | DataAccess | Append-only `INSERT` / read queries on `audit_logs` | Calling services construct canonical redacted JSON payloads, mandatory `reason`/`operator_id`, UTC timestamp |
| `IFinancialYearRepository` *(+`GetActivitySummaryAsync` in `P10.1b`)* | DataAccess | CRUD + factual `MIN`/`MAX` dates & unposted counts across 7 tables | `FinancialYearService`: locked-FY immutability, shrink guard, `lock_date` invariant, unposted-draft policy, audited Lock/Reopen |
| `IDocumentSeriesRepository` *(existing — unchanged)* | DataAccess | CRUD, `Never` sequence sync, collision & overflow checks, `allocated_count` | `DocumentSeriesService`: mandatory FY `Open` check before every mutation/allocation; optional lifecycle audit logging |
| `ICompanyRegistryRepository` *(CRUD added in `P10.1d`)* | DataAccess | Parameterized CRUD on `companies` via Registry UoW / locked RO session | `CompanyProvisioningService`: lock + abandoned recovery, registry migration, UUID validation, crash-safe multi-step seeding, idempotent repair, activation |

---

## 6. Product Owner Decisions (ALL 8 EXPLICITLY OPEN)

All six Revision 0 decisions are reviewed for consistency (none silently altered) and two newly surfaced technical decisions (`DEC-P10-07`, `DEC-P10-08`) are added. **All eight remain OPEN.**

### `DEC-P10-01` — Governance Milestone Split, Execution Order & Desktop DI Cadence *(Refined for Rev 1 Split)*
- **Option A (Recommended):** Split governance into `P10.1a` (Audited Company Settings) -> `P10.1b` (Financial-Year Governance) -> `P10.1c` (Document-Series Governance) -> `P10.1d` (Company Provisioning Foundation), registering each milestone's services in `LedgerDesk.Desktop` (`ServiceCollectionExtensions.cs` + `CompositionRootAndLoggingTests.cs`) within that milestone.
- **Option B:** Split into the same four milestones, but execute **Company Provisioning (`P10.1d`) first** before settings/FY/document-series governance (with incremental Desktop DI wiring).
- **Option C:** Split into the same four milestones (`P10.1a` first), but defer all Desktop DI wiring to `P10.6`.

### `DEC-P10-02` — Company Registry CRUD Contract Design *(Applies to `P10.1d`; Preserved from Rev 0)*
- **Option A (Recommended):** Extend existing `ICompanyRegistryRepository` / `CompanyRegistryRepository` with Registry CRUD methods (`CreateAsync`, `GetByIdAsync`, `ListAllAsync`, `UpdateMetadataAsync`, `SetActiveAsync`, `TouchLastOpenedAsync`) via `DapperRepositoryHelper` Registry helpers while strictly preserving `DEC-P95-02` (no auto-create on startup).
- **Option B:** Keep `ICompanyRegistryRepository` strictly read-only and introduce a separate `ICompanyRegistryWriteRepository`.

### `DEC-P10-03` — Wiring `LedgerDesk.Calculations` Engines Without Violating `ArchitectureBoundaryTests` *(Applies to `P10.4`–`P10.5`; Preserved from Rev 0)*
- **Option A (Recommended):** Zero-package Application-owned factory/facade (`ApplicationCalculationEngines`) inside `LedgerDesk.Application` keeping constructors injectable for tests and `LedgerDesk.Application.csproj` untouched.
- **Option B:** Add `Microsoft.Extensions.DependencyInjection.Abstractions` to `LedgerDesk.Application.csproj` and expose `AddLedgerDeskApplicationServices()`.
- **Option C:** Add direct `LedgerDesk.Calculations` reference to `LedgerDesk.Desktop` and modify `ArchitectureBoundaryTests` (not recommended).

### `DEC-P10-04` — Unambiguous `company_settings` Audit Redaction Policy *(REVISED — Eliminates Rev 0 Ambiguity; Applies to `P10.1a`)*
*(Universal invariant across ALL options: raw `SettingValue` NEVER enters exceptions, `Exception.Data`, or `ILogger` messages.)*
- **Option A (Recommended — Fail-Closed Default-Redact + Safe-Key Allowlist + Mandatory Denylist Override + Explicit Sensitivity Flag):**
  1. **Default is REDACT (`"[REDACTED]"`):** Any key NOT explicitly present in a code-reviewed `SafeAuditKeyAllowlist` is redacted automatically (fail-closed).
  2. **Explicit Safe-Key Allowlist:** Only explicitly approved, known benign accounting/display keys (maintained in one central list) may emit plaintext values in `audit_logs`.
  3. **Mandatory Sensitive-Key Denylist Override:** Any key matching sensitive patterns (`secret`, `password`, `passphrase`, `token`, `apikey`, `api_key`, `credential`, `privatekey`, `private_key`, `certificate`, `pfx`, `pin`, `auth`, `webhook`, `smtp`, `oauth`, `bearer`, `salt`, `hash`, `encryption`, `key`) is **always** redacted, overriding the allowlist (verified by automated test proving zero overlap).
  4. **Explicit Classification Override:** Any call/metadata specifying `IsSensitive = true` is **always** redacted regardless of key name.
- **Option B (Maximum Privacy — Unconditional Redaction of All Setting Values):**
  - Every `company_settings` audit row redacts values unconditionally (storing `"[REDACTED]"` or recording only key, value type, operation, value-changed indicator, timestamp, reason, operator). Zero plaintext setting values ever enter `audit_logs`.
- **Option C (Fail-Open — Default-Allow with Sensitive-Key Denylist + `IsSensitive` Flag):**
  - Unrecognized keys are logged in plaintext unless matched by the denylist or flagged `IsSensitive = true`. *Explicit warning:* Fails open on unanticipated secret key names; **not recommended**.

### `DEC-P10-05` — Financial-Year Lock Behavior With Unposted `Draft`/`Validated` Documents *(Applies to `P10.1b`; Preserved from Rev 0)*
- **Option A (Recommended):** Fail closed — block `LockAsync` with `BusinessRuleViolationException` (reporting per-table unposted counts) until all `Draft`/`Validated` rows in that FY are posted or deleted.
- **Option B:** Permit locking with unposted drafts present and rely on Application-layer FY-locked checks on all Draft edits/deletes.

### `DEC-P10-06` — `document_series` Locked-FY Enforcement Layer (`UQ-P93B3-02`) *(Applies to `P10.1c`; Preserved from Rev 0)*
- **Option A (Recommended for `P10.1c`):** Enforce inside `DocumentSeriesService` within the active `BEGIN IMMEDIATE` transaction (zero schema migrations; `company.db` stays v2), with convention test ensuring downstream posting services inject `IDocumentSeriesService`.
- **Option B:** Add Company Migration `0003` with SQLite `FY_LOCKED` triggers on `document_series` in addition to `DocumentSeriesService` enforcement.

### `DEC-P10-07` — Durable Representation of Incomplete Company Provisioning *(NEW — Surfaced by Rev 1 Crash-Recovery Analysis; Applies to `P10.1d`)*
- **Option A (Recommended for Unambiguous P0–P3 Recovery):** Add Registry Migration `0002` adding `provisioning_state TEXT NOT NULL DEFAULT 'Ready' CHECK (provisioning_state IN ('Provisioning', 'Ready'))` to `companies`. Completely separates provisioning lifecycle from business deactivation (`is_active = 0`), making all four crash boundaries (`P0`, `P1`, `P2`, `P3`) 100% unambiguous without modifying `workspace_operations_log`.
- **Option B (Zero Registry Schema Migration):** Keep `registry.db` at v1 using `is_active = 0` during provisioning. P0/P1/P2 are unambiguously detectable via company-DB inspection (`!exists` / `< v2` / `company_profile == null`), while P3 (post-seed/pre-activation crash) is recoverable **only** via explicit caller-supplied `RepairIncompleteProvisioningAsync(companyId)` and is never auto-activated blindly.
- **Option C (Full Journal Unification):** Add Registry Migration `0002` expanding `workspace_operations_log` with `operation_type = 'Provision'` and integrating provisioning recovery into `WorkspaceRecoveryService`. Provides centralized startup recovery at the cost of modifying P9.4 recovery infrastructure and state-machine triggers.

### `DEC-P10-08` — `document_series` Lifecycle Audit Logging Scope *(NEW — Applies to `P10.1c`)*
- **Option A (Recommended):** Append `audit_logs` rows atomically for all `document_series` administrative lifecycle mutations (`Create`, `UpdateMetadata`, `AdvanceNextNumber`, `SetDefault`, `Retire`, `DeleteIfUnused`), while **not** writing separate series audit rows on routine `AllocateNextNumberAsync` (whose issued document is itself persisted and audited).
- **Option B:** Audit only high-impact lifecycle changes (`UpdateMetadata`, `Retire`, `DeleteIfUnused`).
- **Option C:** No `audit_logs` entries for `document_series` mutations (rely solely on `updated_at` and `allocated_count`).

---

## 7. Detailed Verification & Test Strategy

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), all `7 / 7` `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1. Audit Atomicity & Redaction** | `P10.1a` | All 4 `CompanySettingValueType` validations (valid & invalid inputs); atomic `company_settings` + `audit_logs` on `Create`, `Update`, `Delete`; delete-missing returns `false` with zero audit rows; injected failure / rollback leaves zero `company_settings` change AND zero `audit_logs` rows; default-redact on unknown key, plaintext on allowlisted key (under Option A), denylist override even if key appears benign/overlaps (zero allowlist/denylist intersection test), explicit `IsSensitive = true` override, and negative assertions proving raw `SettingValue` NEVER appears in thrown exception text or captured `ILogger` log events. |
| **2. Financial-Year Lock, Reopen & Rollback** | `P10.1b` | Create & overlap rejection; locked-FY metadata edit rejection; date-range-shrink rejection tested individually against each of the 7 FY-scoped tables (`vouchers`, `payments`, `bank_transfers`, `stock_adjustments`, `stock_movements`, `journal_entries`, `withholding_events`); mandatory `reason` & `operator_id` on Lock/Reopen; `lock_date` set on Lock and cleared on Reopen; unposted-draft lock blocking (per `DEC-P10-05`) with accurate per-table counts; atomic `audit_logs` on Lock/Reopen and rollback verification proving zero `audit_logs` written on failure. |
| **3. Document-Series Governance & Concurrency** | `P10.1c` | Reject `Create`, `UpdateMetadata`, `AdvanceNextNumber`, `SetDefault`, `Retire`, `DeleteIfUnused`, and transactional `AllocateNextNumberAsync` / `AllocateNextDefaultNumberAsync` when owning FY is `Locked`; allow all operations when FY is `Open` or `Reopened`; concurrent allocation tasks serialized cleanly via `IWorkspaceLock` + `BEGIN IMMEDIATE` with strictly unique monotonic numbers; `Never` cross-FY continuity preserved when FY1 is `Locked` and FY2 is `Open`; convention test asserting downstream posting services do not bypass `IDocumentSeriesService`. |
| **4. Crash Injection During Company Provisioning** | `P10.1d` | Deterministic fault-injection hooks testing crashes at every boundary: **P0** (after registry pre-register, before `company.db` creation), **P1** (after partial migration), **P2** (after v2 migration, before seeding commit, and mid-seeding rollback proving zero partial rows), and **P3** (after seeding commit, before final registry activation). |
| **5. Abandoned Mutex Recovery** | `P10.1d` | Using the deterministic rooted-keeper `Mutex` abandonment helper from P9.4/P9.5: verify provisioning acquires abandoned mutex, invokes `IWorkspaceRecoveryService.RecoverWorkspaceAsync(heldLock)` BEFORE any registry migration or DB write, succeeds on both uninitialized workspace and intact existing workspace, and fails closed without acknowledging recovery on `REGISTRY_CORRUPT` or when workspace has `ManualRecoveryRequired` companies. |
| **6. Partial Company Initialization** | `P10.1d` | Verify partially seeded / tampered company DB (e.g., corrupted file, checksum mismatch, or partial COA without `company_profile`) fails closed without destructive deletion or overwrite, leaving registry record inactive/`Provisioning`. |
| **7. Idempotent Retry & Repair** | `P10.1d` | Retry provisioning / repair with identical `companyId` from P0, P1, P2, and P3 -> converges cleanly to one active `Ready` company with exact expected system COA count, single `company_profile` (`profile_id = 1`), single initial default FY, exact 10 default `document_series` rows, zero duplicates; retrying an already-`Ready` or intentionally business-deactivated company never duplicates data and never resurrects a deactivated company. |
| **8. Cross-Company Isolation** | `P10.1a`–`P10.1d` | Provision two companies (`A` and `B`); verify settings, audit logs, FY locks, document-series numbering, and rollbacks in Company `A` have zero effect on Company `B` and cannot cross company boundaries. |
| **9. Desktop DI Resolution** | `P10.1a`–`P10.1d` | `CompositionRootAndLoggingTests` with `ValidateScopes = true, ValidateOnBuild = true`: resolve all registered services, verify singleton/transient lifetimes, verify `IUnitOfWork` remains null (`DEC-P95-05`), verify fresh uninitialized workspace still never auto-creates `registry.db` (`DEC-P95-02`), and verify synchronous `ServiceProvider.Dispose()`. |
| **10. Existing Phase 9 Regression Suite** | Every milestone | Full `dotnet test LedgerDesk.sln -c Debug` confirming all `>= 539` existing tests pass with `0` failures and `7 / 7` `ArchitectureBoundaryTests` pass. |

---

## 8. Risks & Unresolved Questions

### 8.1 Key Technical Risks & Mitigations
| Risk | Severity | Mitigation |
|---|---|---|
| **Resurrecting an intentionally deactivated company during provisioning recovery (Case P3)** | High | Resolved cleanly by `DEC-P10-07` Option A (`provisioning_state` column in Registry v2) or strictly guarded by explicit caller-targeted repair under Option B (never auto-activating `is_active = 0`). |
| **Bypassing `IWorkspaceRecoveryService` on an abandoned lock during provisioning** | High | `SqliteMigrationRunner` and `SqliteUnitOfWorkFactory` already fail closed if `WasAbandoned && !IsAbandonedRecoveryCompleted`; `CompanyProvisioningService` explicitly invokes `RecoverWorkspaceAsync(lockHandle)` immediately after acquisition and aborts on `REGISTRY_CORRUPT` or `ManualRecoveryRequired`. |
| **Accidental leakage of sensitive `company_settings` into `audit_logs`, exceptions, or Serilog** | High | `DEC-P10-04` Option A (fail-closed default-redact + allowlist + mandatory denylist override + explicit flag) or Option B (unconditional redaction), backed by negative exception/logger/audit-JSON tests. |
| **Downstream posting services bypassing `DocumentSeriesService` FY-locked guard** | Medium | Provide transactional `IUnitOfWork` allocation overloads on `IDocumentSeriesService` and enforce via architecture/convention test (plus optional SQLite triggers under `DEC-P10-06` Option B). |
| **Scope bloat / unreviewable multi-subsystem diffs** | Medium | Resolved by splitting `P10.1` into four bounded milestones (`P10.1a` -> `P10.1b` -> `P10.1c` -> `P10.1d`), starting with the 8-file `P10.1a` milestone. |

### 8.2 Unresolved Questions Requiring Product Owner Input
1. **Decisions `DEC-P10-01` through `DEC-P10-08`** (Section 6 — all currently OPEN).
2. **Initial Safe-Key Allowlist for `DEC-P10-04` Option A:** If Option A is approved, confirm whether `P10.1a` should start with an **empty** safe-key allowlist (strictest fail-closed default until concrete accounting settings keys are defined in `P10.2+`) or a small initial enumerated set of non-sensitive accounting/display keys (e.g., `accounting.rounding_mode`, `accounting.rounding_precision`, `invoice.default_due_days`).
3. **System Chart of Accounts Seed List (`P10.1d`):** Before locking `P10.1d`, confirm the exact canonical account codes/names/hierarchy for `SystemChartOfAccountsSeeder` against `docs/accounting/accounting-and-fifo-spec.md §3`.
4. **Statutory Compliance Gate (`TAX-GATE-01`):** Remains **EXPLICITLY OPEN** and mandatory before any production release.

---

## 9. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- This Revision 1 document is a strictly read-only technical planning revision.
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` have been created, modified, renamed, deleted, staged, committed, or pushed.
- Revision 0 (`P10/Phase10-ReadOnly-Preflight-Plan-Rev0.md`) and all prior Phase 9 planning artifacts remain byte-for-byte preserved.
- Implementation of `P10.1a` (or whichever first milestone the Product Owner selects under `DEC-P10-01`) may begin **only** after the Product Owner resolves the open decisions, approves a locked milestone plan/allowlist, and grants explicit written implementation authorization.

