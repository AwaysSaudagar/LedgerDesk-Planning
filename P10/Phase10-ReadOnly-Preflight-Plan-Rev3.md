# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 3)

**Document ID:** `PREFLIGHT-P10-REV3`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Implementation Authorization:** **NOT GRANTED** *(All proposed schema, migration, and implementation items require separate explicit Product Owner approval and written authorization.)*
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`):** **ALL EXPLICITLY OPEN / NOT APPROVED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Historical Preservation, Verified Baselines & Revision History

### 1.1 Preservation Statement
- [Phase10-ReadOnly-Preflight-Plan-Rev0.md](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Phase10-ReadOnly-Preflight-Plan-Rev1.md](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), and [Phase10-ReadOnly-Preflight-Plan-Rev2.md](./Phase10-ReadOnly-Preflight-Plan-Rev2.md) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 3 document supersedes Revision 2 solely as the active proposed planning specification resolving the three remaining technical review findings.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `58c186d6bf6dc8cbbd918100bd0b2eac99aa1a10` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev3.md`) |

### 1.3 Revision History (Changes from Revision 2 to Revision 3)
| Correction | Revision 2 Finding Addressed | Resolution in Revision 3 |
|---|---|---|
| **Correction 1 — Complete & Exact `S0`/`S1`/`S2` Seed Verification** | Revision 2's `S1` predicate omitted several persisted columns of `company_profile` (`PriorFyTurnoverBand`, `CountryCode`, `DefaultCurrencyCode`, `CurrencyDisplayScale`, `InvoiceDisplayJson`, address/tax/timestamp fields), did not verify full `audit_logs` content/null-vs-empty semantics, and used an abbreviated operational-table list for `S0`. | Enumerated **all 30 tables** in `docs/database/company-schema.sql` (`1` migration metadata + `5` seed tables + `24` must-be-empty tables), defined exact column-by-column verification across **all 23 `company_profile` columns**, **all 11 `accounts` columns**, **all 9 `financial_years` columns**, **all 12 `document_series` columns (x10 types)**, and **all 9 `audit_logs` columns** (including exact canonical `NewStateJson` and strict `NULL`-vs-empty semantics), and locked exact `S0`/`S1`/`S2` rules and single-transaction `BEGIN IMMEDIATE` execution (§2.3). |
| **Correction 2 — Canonical Numeric Serialization** | Revision 2 delegated `decimal` serialization to `Utf8JsonWriter.WriteNumberValue(decimal)`, which preserves differing scales (`1.0m` vs `1.00m`) and negative zero (`-0.0m`), and did not unify `JsonElement` numeric token normalization with CLR numerics. | Defined a pure `decimal`/`UInt128` bit-level trailing-zero & negative-zero normalization algorithm (zero `float`/`double`), unified exact RFC 8259 `JsonElement` numeric token parsing/normalization (handling integers, fractions, exponents, negative zero, and fail-closed out-of-range/invalid rejection), and expanded the test matrix with all 8 mandatory numeric determinism cases (§4.1.2, §7). |
| **Correction 3 — Registry Migration `0002` Transition Contract** | Revision 2 recommended `DEC-P10-07` Option A (Registry Migration `0002` adding `companies.provisioning_state`) without specifying exact existing-row transition guarantees, SQLite trigger enforcement for new rows, P9.4 restore compatibility, P9.5 startup Case D ordering, `SqliteMigrationRunner` checksum/snapshot compatibility, and `DapperTypeHandlersAndEnumCodecTests` (`60 -> 61`) schema-drift impact. | Defined the complete proposed **Registry Migration `0002` (`0002_CompanyProvisioningState.sql`) Transition Contract** covering existing Registry v1 row preservation (`DEFAULT 'Ready'`), P9.4 restore compatibility, P9.5 `DesktopStartupCoordinator` Case D recovery-before-migration ordering, `trg_companies_provisioning_insert_guard` + updated `trg_companies_immutable_identity_update` transition constraints, all 5 provisioning crash windows, and explicit non-authorization (`DEC-P10-07` remains OPEN) (§2.4). |

---

## 2. Verified Architecture Findings, Provisioning Contracts & Proposed Registry Migration `0002`

### 2.1 Existing Phase 9 Code, Schema, Enum & Migration Facts Verified at `b2fba7a`
Direct read-only inspection of `C:\LedgerDesk_repo\LedgerDesk` establishes:

1. **Authoritative `FinancialYearStatus` Enum & SQLite Constraint (`VoucherEnums.cs:135-139`, `SqlEnumCodec.cs:364-365`, `company-schema.sql:148`, `CompanyCoreAndMasterRepositoriesTests.cs`):**
   - Strictly two persisted values: `FinancialYearStatus.Open = 0` (`"Open"`) and `FinancialYearStatus.Locked = 1` (`"Locked"`).
   - SQLite constraint: `status TEXT NOT NULL DEFAULT 'Open' CHECK (status IN ('Open', 'Locked'))`.
   - **`Reopened` is NOT an enum value and NOT a persisted status.** `IFinancialYearService.ReopenAsync` is a privileged operation transitioning persisted status `FinancialYearStatus.Locked -> FinancialYearStatus.Open`, clearing `lock_date` to `NULL`, and recording `Operation = "Reopen"` in `audit_logs`.
2. **Authoritative Master & Governance Enums (`MasterDataEnums.cs`, `VoucherEnums.cs`, `WithholdingEnums.cs`, `SqlEnumCodec.cs`):**
   - `CompanySettingValueType`: `String`, `Integer`, `Boolean`, `Json`.
   - `DocumentSeriesType` (`10` exact members): `Sale`, `Purchase`, `SalesReturn`, `PurchaseReturn`, `Expense`, `Receipt`, `Payment`, `ContraTransfer`, `StockAdjustment`, `ManualJournal`.
   - `DocumentSeriesResetPolicy` (`2` exact members): `PerFinancialYear`, `Never`.
   - `AccountClass` (`5` exact members): `Asset`, `Liability`, `Equity`, `Income`, `Expense`.
   - `AccountNormalSide` (`2` exact members): `Debit`, `Credit`.
   - `PartyEntityType`, `PriorFyTurnoverBand`, `GstRegistrationType`, `AatoTier` verified against `company_profile` CHECK constraints (`company-schema.sql:109-123`).
   - `WorkspaceOperationType` (`2` exact members): `Backup`, `Restore` (`registry-schema.sql:110`, `SqlEnumCodec.cs:554-555`).
3. **Migration Infrastructure & Schema Drift Guard (`MigrationScriptDefinition.cs`, `SqliteMigrationRunner.cs`, `SqliteMigrationRunnerTests.cs`, `DapperTypeHandlersAndEnumCodecTests.cs`):**
   - Embedded manifests are strictly contiguous from version `1`, normalized to LF without BOM, stripped of connection-level PRAGMAs, and hashed via lowercase 64-char SHA-256 (`MigrationScriptDefinition.cs:66-170`).
   - `0001_InitialRegistrySchema.sql` and `0001_InitialCompanySchema.sql` are **frozen** (checksums verified by `SqliteMigrationRunnerTests.cs`).
   - `SqliteMigrationRunner` applies strictly one version per atomic `BEGIN IMMEDIATE` transaction with pre-flight history/checksum validation, standalone `DELETE`-mode pre-migration snapshot, pre-commit `PRAGMA integrity_check` + `PRAGMA foreign_key_check`, and independent read-only post-commit verification (with quarantine-and-restore on post-commit verification failure).
   - `DapperTypeHandlersAndEnumCodecTests.cs:450-536` enforces zero drift across **all `60` text `CHECK (... IN (...))` columns** (`58` in `company-schema.sql` + `2` in `registry-schema.sql`).
4. **P9.5 Startup Recovery & Pending Migration Ordering (`DesktopStartupCoordinator.cs:71-162`):**
   - Fresh workspace (`registry.db` absent): runs non-mutating `RecoverWorkspaceAsync(startupLock)` and does **NOT** auto-create `registry.db` (`DEC-P95-02`).
   - Existing initialized `registry.db` (`CurrentVersion >= 1`): runs read-only `InspectRegistrySchemaAsync`, then **mandatory `RecoverWorkspaceAsync(startupLock)` FIRST**, stops with exit code `2` on `ManualRecoveryRequired` (`DEC-P95-01`), and ONLY AFTER recovery succeeds calls `MigrateRegistryAsync(startupLock)` when `HasPendingMigrations` is `true` (Case D).
5. **Runtime Lock, UoW & Repository Boundaries (`SqliteUnitOfWorkFactory.cs`, `WorkspaceRecoveryService.cs`, `DapperRepositoryHelper.cs`, `CompanyRegistryRepository.cs`):**
   - `WorkspaceRecoveryService` is the sole Persistence authority able to acknowledge abandoned lock recovery (`IsAbandonedRecoveryCompleted`).
   - `SqliteMigrationRunner` and `SqliteUnitOfWorkFactory` fail closed (`WorkspaceLockUnavailableException`) whenever `WasAbandoned && !IsAbandonedRecoveryCompleted`.
   - `DapperRepositoryHelper` currently accepts `DatabaseKind.Company` only (`DapperRepositoryHelper.cs:32`); `CompanyRegistryRepository` injects only `ISqliteConnectionFactory`. Extending Registry CRUD in `P10.1d` requires `DatabaseKind.Registry` helpers in `DapperRepositoryHelper.cs` plus `SqliteUnitOfWorkFactory` injection.
6. **Target Framework & Dependency Boundaries (`LedgerDesk.Application.csproj`, `ArchitectureBoundaryTests.cs:202-211`):**
   - `LedgerDesk.Application` targets `net10.0` (built-in `System.TimeProvider`, `System.UInt128`, `System.Text.Json`, `System.Text.Encodings.Web`, `System.Buffers`; zero Persistence/DataAccess/SQLite/Dapper/DI packages).
   - `LedgerDesk.Desktop` intentionally has no direct `LedgerDesk.Calculations` reference.

---

### 2.2 Company Provisioning Recovery vs. Intentional Deactivation (`DEC-P10-07` — Preserved from Rev 2, OPEN)

- **Why cross-DB writes cannot be one atomic SQLite transaction:** `registry.db` and `Companies/<companyId>/company.db` are separate SQLite files with independent WAL logs; `ISqliteConnectionFactory` prohibits `ATTACH DATABASE`, and SQLite WAL does not guarantee atomic cross-file crash recovery.
- **Core safety invariant:** Neither `companies.is_active = 0` nor an explicit caller-supplied `companyId` proves incomplete provisioning. Automatic recovery MUST NEVER treat `is_active = 0` as incomplete provisioning.

| Dimension | Option A *(Recommended)*: Proposed Registry Migration `0002` adds `companies.provisioning_state` (`'Provisioning'`, `'Ready'`) | Option B: Registry v1 Unchanged + Strict Multi-Guard Operator-Confirmed Repair | Option C: Registry Migration `0002` Extends `workspace_operations_log` with `'Provision'` |
|---|---|---|---|
| **Crash windows (`P0`–`P3`)** | All 4 (`P0`–`P3`) 100% unambiguously recoverable via `provisioning_state = 'Provisioning'`. | `P0`–`P2` unambiguously detectable via `company.db`; `P3` (`S1` + `is_active = 0`) is structurally ambiguous without multi-guard operator confirmation. | All 4 recoverable via journal state machine. |
| **Positive identification** | Authoritative `companies.provisioning_state = 'Provisioning'`. | `P0`–`P2`: `is_active = 0` + missing/`< v2`/`S0` DB. `P3`: requires `ConfirmInterruptedProvisioningRepair = true`, `last_opened_at IS NULL`, exact `S1`, zero Group C rows, zero `CompanyDeactivated` audit rows, `Reason` + `OperatorId`. | Active non-terminal `workspace_operations_log` row (`operation_type = 'Provision'`). |
| **Intentional deactivation preservation** | Deactivation operates strictly on `provisioning_state = 'Ready'`; SQLite trigger forbids `'Ready' -> 'Provisioning'`. Zero accidental resurrection risk. | Automatic repair of `is_active = 0` forbidden; business `DeactivateCompanyAsync` must write `CompanyDeactivated` audit log before flipping `is_active = 0`. *(Residual edge risk on out-of-band deactivation of never-opened zero-activity company.)* | Active journal row exists only during provisioning; deactivated companies untouched. |
| **Retry & idempotency** | `Provisioning` + `S0` -> seed & activate; `Provisioning` + `S1` -> activate; `Provisioning` + `S2` -> fail closed; `Ready` + `is_active = 1` + matching identity -> idempotent no-op; `Ready` + `is_active = 0` -> reject. | `ProvisionCompanyAsync` fails closed on existing `is_active = 0`; explicit `RepairIncompleteProvisioningAsync` handles `P0`–`P2` and guarded `P3` with `Operation = "ProvisionRepairActivated"`. | Resumes from recorded journal stage; `uq_workspace_ops_single_active_per_company` blocks duplicates. |
| **Concurrency, abandoned locks, corrupt DB** | Serialized by `IWorkspaceLock` + PK; mandatory `RecoverWorkspaceAsync(heldLock)` before any DB open/migration; fail closed on `REGISTRY_CORRUPT`, `ManualRecoveryRequired`, or `S2`. | Identical lock, abandoned-lock recovery, and fail-closed `S2`/corrupt DB handling. | Tightly couples provisioning into P9.4 `WorkspaceRecoveryService`; failed new-company creation risks escalating into workspace-wide `ManualRecoveryRequired` startup block (`DEC-P95-01`). |
| **Trade-off** | **Recommended:** 100% P0–P3 certainty, zero changes to `workspace_operations_log` or P9.4 restore/recovery; adds Registry Migration `0002` (detailed in §2.4). | Zero Registry migration; relies on operator confirmation + multi-table guards for P3. | **Not recommended:** Largest blast radius into accepted P9.4/P9.5 recovery code. |

---

### 2.3 Correction 1 — Complete 5-Group Initial Seed Verification Contract & Exhaustive 30-Table `S0`/`S1`/`S2` Classification (`P10.1d`)

#### 2.3.1 Exhaustive 30-Table Inventory of `docs/database/company-schema.sql` (`L80–L1616`)
Every single `CREATE TABLE` in `company-schema.sql` (`30` tables total) is partitioned into three disjoint categories:

| Category | Exact Count | Verified Table Names | Required State in `S0` (Pure Unseeded) | Required State in `S1` (Fully Seeded) |
|---|---|---|---|---|
| **Category 1 — Schema / Migration Metadata** | `1` | `schema_migrations` | Validated contiguous history `[1..LatestVersion]` (`v2`) via `InspectCompanySchemaAsync` | Validated contiguous history `[1..LatestVersion]` (`v2`) via `InspectCompanySchemaAsync` |
| **Category 2 — Five Initial Seed Tables** | `5` | `company_profile`, `accounts`, `financial_years`, `document_series`, `audit_logs` | **ALL `5` MUST have `COUNT(*) = 0`** | **ALL `5` MUST match the exact complete seed manifest (§2.3.2)** |
| **Category 3 — All Other Application Tables** *(Configuration, Master Data, Transactional & Sub-Ledger)* | `24` | *Config (1):* `company_settings`<br>*Master Data (8):* `parties`, `units`, `item_categories`, `tax_rates`, `withholding_tax_rules`, `items`, `item_unit_conversions`, `expense_categories`<br>*Transactional & Sub-Ledger (15):* `vouchers`, `voucher_lines`, `voucher_charges`, `voucher_tax_breakups`, `payments`, `payment_allocations`, `stock_movements`, `stock_lots`, `stock_lot_allocations`, `journal_entries`, `journal_lines`, `withholding_events`, `bank_transfers`, `stock_adjustments`, `stock_adjustment_lines` | **ALL `24` MUST have `COUNT(*) = 0`** | **ALL `24` MUST have `COUNT(*) = 0`** |

- **Total verified:** `1 + 5 + 24 = 30` tables (zero omitted tables; child tables such as `voucher_lines`, `voucher_charges`, `voucher_tax_breakups`, `payment_allocations`, `stock_lots`, `stock_lot_allocations`, `journal_lines`, `stock_adjustment_lines`, and `item_unit_conversions` are checked explicitly alongside their parent tables and verified by `PRAGMA foreign_key_check`).

#### 2.3.2 Exact Field-by-Field Verification Manifest for All 5 Seed Groups (`S1`)

All timestamps written during initial seeding share a single transaction UTC timestamp `seedUtc` (`Offset == TimeSpan.Zero`, sourced from `TimeProvider.GetUtcNow()`).

##### Group 1 — `company_profile` (All 23 Persisted Columns Verified Against `company-schema.sql:105-133`)
- **Expected row count:** Exactly **`1`** row (`profile_id = 1`).
- **Exact field comparison (every column checked):**
  1. `profile_id` == `1` (`PRIMARY KEY CHECK (profile_id = 1)`).
  2. `company_name` == validated caller `request.CompanyName.Trim()` (non-empty; MUST also match `companies.company_name` in `registry.db`).
  3. `trade_name` == normalized caller `request.TradeName` (`null` if omitted/blank).
  4. `entity_type` == caller `request.EntityType` (`PartyEntityType`; schema default `Company` when caller uses default).
  5. `prior_fy_turnover_band` == caller `request.PriorFyTurnoverBand` (`PriorFyTurnoverBand`; schema default `Unknown` when omitted).
  6. `address_line1` == caller `request.AddressLine1` (schema default `""`, non-null).
  7. `address_line2` == caller `request.AddressLine2` (schema default `""`, non-null).
  8. `city` == caller `request.City` (schema default `""`, non-null).
  9. `postal_code` == caller `request.PostalCode` (schema default `""`, non-null).
  10. `state_name` == caller `request.StateName` (schema default `""`, non-null).
  11. `state_code` == caller `request.StateCode` (schema default `""`, non-null).
  12. `country_code` == caller `request.CountryCode` (schema default `"IN"`, non-null).
  13. `gst_registration_type` == caller `request.GstRegistrationType` (`GstRegistrationType`; schema default `Regular`).
  14. `aato_tier` == caller `request.AatoTier` (`AatoTier`; schema default `UpTo5Cr`).
  15. `gstin` == normalized caller `request.Gstin` (`null` if omitted).
  16. `pan` == normalized caller `request.Pan` (`null` if omitted).
  17. `tan` == normalized caller `request.Tan` (`null` if omitted).
  18. `default_currency_code` == caller `request.DefaultCurrencyCode` (schema default `"INR"`, non-null).
  19. `currency_display_scale` == caller `request.CurrencyDisplayScale` (schema default `2`, `0..4`).
  20. `fy_start_month` == caller `request.FyStartMonth` (schema default `4`, `1..12`).
  21. `invoice_display_json` == canonicalized caller `request.InvoiceDisplayJson` (schema default `"{}"`, canonicalized via `AuditPayloadSerializer` before write and compared identically during `S1` verification).
  22. `created_at` == valid UTC `DateTimeOffset` (`Offset == TimeSpan.Zero`, non-default; establishes the transaction's `seedUtc` anchor).
  23. `updated_at` == `created_at` (proves zero post-seed modification).

##### Group 2 — System `accounts` (All 11 Persisted Columns Verified Against `company-schema.sql:415-427`)
- **Mandatory `P10.1d` preflight prerequisite:** `docs/accounting/accounting-and-fifo-spec.md §3` defines all required v1 system account roles, but exact numeric `account_code` strings, `account_sub_type` literals, and parent hierarchy are NOT yet locked in `docs/`. Revision 3 does **NOT** invent them; authoring and PO-approving the immutable `SystemChartOfAccountsManifest` is a **mandatory `P10.1d` preflight deliverable**.
- **Expected row count:** Exactly **`SystemChartOfAccountsManifest.Count`** rows (`0` extra non-manifest accounts, `0` missing manifest accounts, `0` duplicates).
- **Exact field comparison for EVERY row:**
  1. `account_id`: positive integer PK (used to verify parent FK resolution).
  2. `account_code`: exact 1-to-1 bijection with `manifest.AccountCode` (`UNIQUE`).
  3. `account_name`: exact ordinal match to `manifest.AccountName`.
  4. `parent_account_id`: `null` if `manifest.ParentAccountCode is null`; otherwise MUST equal the persisted `account_id` of the manifest row whose `account_code == manifest.ParentAccountCode` (acyclic hierarchy verified).
  5. `account_class`: exact match to `manifest.AccountClass` (`AccountClass`).
  6. `account_sub_type`: exact ordinal match to `manifest.AccountSubType`.
  7. `normal_side`: exact match to `manifest.NormalSide` (`AccountNormalSide`).
  8. `is_system`: strictly `true` (`1`).
  9. `is_active`: strictly `true` (`1`).
  10. `created_at`: valid UTC timestamp equal to `company_profile.created_at`.
  11. `updated_at`: strictly equal to `created_at`.

##### Group 3 — Initial `financial_years` (All 9 Persisted Columns Verified Against `company-schema.sql:143-154`)
- **Expected row count:** Exactly **`1`** row.
- **Exact field comparison:**
  1. `financial_year_id`: positive integer PK (ownership anchor for all 10 `document_series` rows and `audit_logs.new_state_json`).
  2. `label`: exact match to validated caller `request.InitialFinancialYear.Label.Trim()` (`UNIQUE`).
  3. `start_date`: exact match to caller `request.InitialFinancialYear.StartDate` (ISO `YYYY-MM-DD`, strictly `< end_date`).
  4. `end_date`: exact match to caller `request.InitialFinancialYear.EndDate` (ISO `YYYY-MM-DD`).
  5. `status`: strictly `FinancialYearStatus.Open` (`"Open"`).
  6. `lock_date`: strictly `null` (`SQL NULL`).
  7. `is_default`: strictly `true` (`1`).
  8. `created_at`: valid UTC timestamp equal to `company_profile.created_at`.
  9. `updated_at`: strictly equal to `created_at`.

##### Group 4 — Ten Default `document_series` Rows (All 12 Persisted Columns Verified Against `company-schema.sql:182-205` & `MasterDataEnums.cs:23-45`)
- **Expected row count:** Exactly **`10`** rows — a 1-to-1 bijection over all 10 `DocumentSeriesType` enum values (`Sale`, `Purchase`, `SalesReturn`, `PurchaseReturn`, `Expense`, `Receipt`, `Payment`, `ContraTransfer`, `StockAdjustment`, `ManualJournal`).
- **Zero invented prefixes:** Uses verified schema defaults (`prefix = ""`, `next_number = 1`, `padding_length = 4`, `reset_policy = DocumentSeriesResetPolicy.PerFinancialYear`, `is_default = true`, `is_active = true`, `allocated_count = 0`) unless a dedicated default-prefix table is explicitly PO-approved during `P10.1d` preflight.
- **Exact field comparison for EVERY one of the 10 rows:**
  1. `series_id`: positive integer PK.
  2. `financial_year_id`: strictly equal to initial FY's `financial_year_id` (FK ownership verified).
  3. `document_type`: exact `DocumentSeriesType` enum value (each of the 10 appears exactly once).
  4. `prefix`: exact ordinal match to expected manifest/schema default `""` (strictly non-null).
  5. `next_number`: strictly `1L` (proves zero counter advancement before activation).
  6. `padding_length`: strictly `4` (verified schema default `BETWEEN 0 AND 12`).
  7. `reset_policy`: strictly `DocumentSeriesResetPolicy.PerFinancialYear`.
  8. `is_default`: strictly `true` (`1`).
  9. `is_active`: strictly `true` (`1`).
  10. `allocated_count`: strictly `0L` (proves zero allocations before activation).
  11. `created_at`: valid UTC timestamp equal to `company_profile.created_at`.
  12. `updated_at`: strictly equal to `created_at`.

##### Group 5 — Initial `audit_logs` Entry (All 9 Persisted Columns Verified Against `company-schema.sql:207-217` & `IAuditLogRepository.cs`)
- **Expected total row count in `audit_logs`:** Exactly **`1`** row (zero other audit rows, zero `CompanyDeactivated` rows).
- **Exact field comparison:**
  1. `audit_log_id`: positive integer PK.
  2. `entity_type`: strictly `"CompanyProvisioning"`.
  3. `entity_id`: strictly canonical lowercase 36-char UUID v4 `companyId`.
  4. `operation`: strictly `"ProvisionSeeded"`.
  5. `occurred_at`: valid UTC timestamp equal to `company_profile.created_at`.
  6. `previous_state_json`: strictly **`null`** (`SQL NULL` — NOT `""`, NOT `"{}"`).
  7. `new_state_json`: strictly non-null, **byte-for-byte identical** to the canonical UTF-8 JSON produced by `AuditPayloadSerializer` (§4.1.2) for:
     ```json
     {"companyId":"<uuid>","defaultDocumentSeriesCount":10,"initialFinancialYearEndDate":"YYYY-MM-DD","initialFinancialYearId":<fyId>,"initialFinancialYearLabel":"<label>","initialFinancialYearStartDate":"YYYY-MM-DD","schemaVersion":2,"systemAccountCount":<manifestCount>}
     ```
     *(No sensitive values, no PAN/GSTIN/TAN/secrets, strictly ordinal-sorted keys.)*
  8. `reason`: exact match to validated caller `request.Reason` (or canonical default `"InitialCompanyProvisioning"`); strictly non-null and non-empty (never `""` or whitespace).
  9. `operator_id`: exact match to validated caller `request.OperatorId`; strictly non-null and non-empty (never `""` or whitespace).

#### 2.3.3 Final `S0` / `S1` / `S2` Classification Rules, Algorithm & Transaction Boundary
- **Transaction boundary:** Both verification and seeding execute inside **ONE single `BEGIN IMMEDIATE` transaction** (`compUow`) on `company.db` while holding the exclusive `IWorkspaceLockHandle`.
- **Verification algorithm inside `compUow`:**
  1. Confirm `InspectCompanySchemaAsync(companyId)` succeeded at latest version (`v2`) prior to opening `compUow` (any history/checksum/version/corruption error immediately classifies as **`S2`** -> fail closed).
  2. Query row counts of all **24 Category 3 tables** in one parameterized read-only SQL query: if ANY Category 3 table has `COUNT(*) > 0` -> classify as **`S2`** -> abort & fail closed immediately!
  3. Query all **5 Category 2 seed tables** (`company_profile`, `accounts`, `financial_years`, `document_series`, `audit_logs`):
     - If ALL 5 have `COUNT(*) = 0` -> classify as **`S0` (Pure Unseeded)** -> execute the 5-group atomic seed sequence in order (`company_profile` -> `accounts` -> `financial_years` -> 10 `document_series` -> `audit_logs`) using single `seedUtc` -> `COMMIT` -> proceed to Registry activation.
     - Else verify **every single column & relationship of all 5 groups** against §2.3.2:
       - If **100% of predicates pass** -> classify as **`S1` (Fully & Identically Seeded)** -> rollback/close read-only without mutating `company.db` (zero duplication!) -> proceed to Registry activation (subject to `DEC-P10-07`).
       - If **ANY single field, count, FK, timestamp equality, canonical `NewStateJson`, or flag mismatches** -> classify as **`S2` (Partial / Duplicate / Altered / Contradictory / Corrupt)** -> rollback & **FAIL CLOSED immediately** with sanitized `BusinessRuleViolationException`. **Zero destructive cleanup, zero overwrite, zero silent repair.**

---

### 2.4 Correction 3 — Proposed Registry Migration `0002` Transition Contract (`DEC-P10-07` Option A — PROPOSED, NOT AUTHORIZED)

> **Governance Boundary:** Registry Migration `0002` (`0002_CompanyProvisioningState.sql`) is a **proposed `P10.1d` schema change** strictly gated on Product Owner approval of `DEC-P10-07` Option A and explicit written implementation authorization. **No migration files or schemas are modified in this planning task.**

#### 2.4.1 Proposed Migration Script & Artifacts (`P10.1d` Only If `DEC-P10-07` Option A Approved)
- **Frozen v1 script preserved:** `0001_InitialRegistrySchema.sql` remains **byte-for-byte untouched** (checksum invariant preserved).
- **Proposed embedded script:** `src/LedgerDesk.Persistence/Migrations/Scripts/Registry/0002_CompanyProvisioningState.sql` (registered contiguously as version `2` in `MigrationScriptDefinition.LoadBuiltInManifest(DatabaseKind.Registry)` with LF-normalized, no-BOM, no-connection-PRAGMA SQL and deterministic 64-char SHA-256 checksum).
- **Cumulative schema & enum drift alignment:**
  - `docs/database/registry-schema.sql` updated to match the exact cumulative v2 structure (verified by structural equivalence test `0001 -> 0002` vs `docs/database/registry-schema.sql` in `SqliteMigrationRunnerTests.cs`).
  - New persisted enum `CompanyProvisioningState` (`Provisioning = 0`, `Ready = 1`) registered in `SqlEnumCodec` and `DapperTypeHandlerRegistrar`, expanding `DapperTypeHandlersAndEnumCodecTests` zero-drift coverage from `60/60` (`58` company + `2` registry) to **`61/61`** (`58` company + `3` registry).

#### 2.4.2 Existing Registry v1 Row Transition Rules
Proposed SQL core:
```sql
ALTER TABLE companies
    ADD COLUMN provisioning_state TEXT NOT NULL DEFAULT 'Ready'
    CHECK (provisioning_state IN ('Provisioning', 'Ready'));
```
- **Exact transition guarantees for all existing Registry v1 rows:**
  1. Preserves every existing `company_id`, `company_name`, `database_path`, `created_at`, `updated_at`, `is_active` (`0` or `1`), and `last_opened_at` **bit-for-bit**.
  2. Assigns `provisioning_state = 'Ready'` to every pre-existing v1 row.
  3. **Why treating existing v1 rows as `'Ready'` is safe and justified:** Prior to `P10.1d`, `CompanyProvisioningService` did not exist. Every `companies` row in a valid Registry v1 database was created either by P9.4 `WorkspaceRestoreService` (which writes to `companies` ONLY at `RegistryCommitted` *after* validating archive hashes, SQLite integrity, foreign keys, and schema compatibility) or as an already-registered company. Existing inactive rows (`is_active = 0`) therefore transition to `(is_active = 0, provisioning_state = 'Ready')`, **strictly preserving intentional deactivation** and never misclassifying an existing company as incomplete provisioning.
  4. **P9.4 `WorkspaceRestoreService` compatibility:** Existing P9.4 restore `INSERT INTO companies (company_id, company_name, database_path, created_at, updated_at, is_active)` omits `provisioning_state`, so SQLite applies `DEFAULT 'Ready'` automatically — **zero modifications to P9.4 restore or recovery code are needed**.
  5. **Transactionality, pre-flight validation & P9.5 startup compatibility:**
     - `DesktopStartupCoordinator` (Case D, `DesktopStartupCoordinator.cs:131-162`) runs mandatory `WorkspaceRecoveryService.RecoverWorkspaceAsync(startupLock)` **FIRST** (catching `REGISTRY_CORRUPT` and stopping on `ManualRecoveryRequired` BEFORE migration) and only then runs `MigrateRegistryAsync(startupLock)`.
     - `SqliteMigrationRunner` verifies `schema_migrations` contiguity (`[1]`) and `0001` SHA-256 checksum, takes a verified `DELETE`-mode pre-migration snapshot, executes `0002` inside one atomic `BEGIN IMMEDIATE` transaction, runs pre-commit `PRAGMA integrity_check` + `PRAGMA foreign_key_check`, and runs independent read-only post-commit verification (restoring snapshot on any failure).

#### 2.4.3 New-Company Lifecycle & SQLite Trigger Enforcement
Proposed `0002_CompanyProvisioningState.sql` enforces the new-company state machine at the SQLite layer via two triggers:
1. **`CREATE TRIGGER trg_companies_provisioning_insert_guard BEFORE INSERT ON companies`:**
   - Rejects `NEW.provisioning_state = 'Provisioning' AND (NEW.is_active <> 0 OR NEW.last_opened_at IS NOT NULL)` with `RAISE(ABORT, 'COMPANY_PROVISIONING_INSERT_INVALID: A company inserted in Provisioning state must be inactive with null last_opened_at.')`.
2. **Recreate `trg_companies_immutable_identity_update BEFORE UPDATE ON companies`** (`DROP TRIGGER` + `CREATE TRIGGER` inside `0002`):
   - Preserves existing immutability of `company_id`, `database_path`, and `created_at` (`COMPANY_IDENTITY_IMMUTABLE`).
   - **One-way state transition lock:** Rejects `OLD.provisioning_state = 'Ready' AND NEW.provisioning_state <> 'Ready'` with `RAISE(ABORT, 'COMPANY_PROVISIONING_STATE_IMMUTABLE: A Ready company cannot revert to Provisioning.')`.
   - **Provisioning activation guard:** Rejects `NEW.provisioning_state = 'Provisioning' AND (NEW.is_active <> 0 OR NEW.last_opened_at IS NOT NULL)` with `RAISE(ABORT, 'COMPANY_PROVISIONING_ACTIVE_INVALID: A company cannot be active or opened while in Provisioning state.')`.

**Resulting 5-Step New-Company Lifecycle:**
1. Insert `companies` row with `provisioning_state = 'Provisioning'`, `is_active = 0`, `last_opened_at = NULL` (Tx #1 in `registry.db`).
2. Create & migrate `Companies/<companyId>/company.db` to latest version (`v2`) via `ISchemaMigrationRunner.MigrateCompanyAsync(companyId, heldLock)`.
3. Seed all 5 seed groups atomically inside ONE `BEGIN IMMEDIATE` transaction in `company.db` (Tx #2) and verify `S1` state.
4. Transition `companies` atomically (`UPDATE companies SET provisioning_state = 'Ready', is_active = 1, updated_at = @utc WHERE company_id = @id AND provisioning_state = 'Provisioning'`) (Tx #3 in `registry.db`).
5. Subsequent business deactivation/reactivation modifies ONLY `is_active` (`1 <-> 0`) while `provisioning_state` remains permanently `'Ready'`.

#### 2.4.4 Crash-Window & Recovery Behavior Under Registry Migration `0002`
| Crash Window | `registry.db` State | `company.db` State | Recovery / Retry Behavior (Including Abandoned Lock & Corrupt DB) |
|---|---|---|---|
| **1. Registry row created, `company.db` absent (`P0`)** | `(Provisioning, is_active = 0)` | File absent | Acquire `IWorkspaceLock` -> if `WasAbandoned`, run mandatory `RecoverWorkspaceAsync(heldLock)` (fail closed on `REGISTRY_CORRUPT` or `ManualRecoveryRequired`) -> retry/repair finds `Provisioning` -> `MigrateCompanyAsync` creates & migrates v2 -> `S0` atomic seed -> sets `(Ready, is_active = 1)`. |
| **2. `company.db` created/migrated, unseeded (`P1`/`P2`)** | `(Provisioning, is_active = 0)` | `v0`/`v1` or `v2` (`S0`) | Same abandoned-lock recovery -> `InspectCompanySchemaAsync` validates history (fails closed if corrupt) -> finishes pending migrations if `< v2` -> verifies `S0` -> atomic 5-group seed -> sets `(Ready, is_active = 1)`. |
| **3. Partial / interrupted / tampered initialization (`S2`)** | `(Provisioning, is_active = 0)` | Partial seed, modified seed, unexpected Category 3 rows, checksum mismatch, or corruption | **Fail closed immediately.** Zero file deletion, zero overwrite, zero activation; row remains `(Provisioning, is_active = 0)` with sanitized diagnostic code for manual operator investigation. |
| **4. Fully seeded `company.db` (`S1`), registry still `Provisioning` (`P3`)** | `(Provisioning, is_active = 0)` | Exact `S1` match across all 5 seed groups + zero Category 3 rows | Same abandoned-lock recovery -> verifies exact `S1` without duplicating rows -> atomically transitions `(Provisioning, 0) -> (Ready, 1)`. |
| **5. Registry `Ready` transition committed** | `(Ready, is_active = 1)` *(or `(Ready, is_active = 0)` if later deactivated)* | Fully provisioned live company | If `Ready` + `is_active = 1` + matching immutable identity on idempotent retry -> no-op return. If `Ready` + `is_active = 0` -> **rejected as intentionally deactivated**; automatic recovery NEVER touches it! |

---

## 3. Milestone Dependencies, Execution Order & Independent Work (Preserved from Rev 2)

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
                            & IFinancialYearRepository) Registry CRUD [+ Reg 0002 if Opt A])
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

### 3.2 B — Recommended Sequential Execution Order (`DEC-P10-01` Option A)
$$\text{P10.1a} \rightarrow \text{P10.1b} \rightarrow \text{P10.1c} \rightarrow \text{P10.1d} \rightarrow \text{P10.2} \rightarrow \text{P10.3} \rightarrow \text{P10.4} \rightarrow \text{P10.5} \rightarrow \text{P10.6}$$
Sequential execution avoids merge contention in shared Composition Root files (`ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`), proves single-DB governance primitives first (`P10.1a`–`c`), and isolates multi-DB crash recovery + potential Registry Migration `0002` into `P10.1d`.

### 3.3 C — Independent / Parallelizable Work
- Planning & manifest authoring (`SystemChartOfAccountsManifest`, default document-series prefix policy, `P10.2`–`P10.3` read-only preflights) can proceed independently without code contention.
- Technically, once `P10.1a` lands, `P10.1b`, `P10.1c`, and `P10.1d` have no compile-time dependency on one another, and `P10.3` is compile-time independent of `P10.2`.

---

## 4. First-Milestone Scope (`P10.1a`), Correction 2 Canonical Numeric Contract & Follow-On Contracts

### 4.1 Recommended First Milestone: `P10.1a` — Audited Company Settings & Governance Primitives

#### 4.1.1 Application Exception Hierarchy (`ApplicationExceptions.cs`)
`ApplicationServiceException` (base with sanitized `ErrorCode`), `ApplicationValidationException`, `BusinessRuleViolationException`, `EntityNotFoundException`, `FinancialYearLockedException`.

#### 4.1.2 Correction 2 — Canonical Audit JSON & Exact Numeric Normalization Contract (`AuditPayloadSerializer.cs`)
> **Verified Runtime Compatibility:** `LedgerDesk.Application` targets **`net10.0`** with zero external serialization packages (`System.UInt128`, `decimal.GetBits(decimal, Span<int>)`, `Utf8JsonWriter.WriteRawValue`, `ArrayBufferWriter<byte>`, `JsonDocument`/`Utf8JsonReader`, and `JavaScriptEncoder.Default` are all built into the .NET 10 BCL; zero NuGet additions and 100% `ARCH-TEST-03` compliant).

##### A. Recursive Object, Array & Primitive Canonicalization Rules (Preserved from Rev 2)
1. **Recursive `StringComparer.Ordinal` Property Sorting** at every object nesting depth (`MaxDepth = 32` guard).
2. **Array-Order Preservation:** Preserves caller/input array element order unless a specific domain audit contract explicitly defines a canonical sort key prior to serialization; recursively canonicalizes objects/numbers inside arrays.
3. **Explicit Primitive Representations:**
   - `null` -> literal `null` (never silently omitted).
   - `bool` -> lowercase `true` / `false`.
   - `string` -> exact UTF-8 JSON string via `JavaScriptEncoder.Default` (`Indented = false`, no BOM, no trailing newline).
   - `DateOnly` -> ISO-8601 `"yyyy-MM-dd"` (`CultureInfo.InvariantCulture`).
   - `DateTimeOffset` -> `.ToUniversalTime()` formatted as `"yyyy-MM-ddTHH:mm:ss.fffffffZ"` (`CultureInfo.InvariantCulture`).
   - Enums -> canonical enum member name string (never raw integer ordinal).
4. **Duplicate Property-Name Rejection:** Explicit per-object `HashSet<string>(StringComparer.Ordinal)` validation via `Utf8JsonReader` rejects duplicate JSON object keys with `ApplicationValidationException("AUDIT_JSON_DUPLICATE_PROPERTY", ...)`.
5. **Pre-Serialization Redaction & Strict Exception/Log Privacy:** `CompanySettingRedactionPolicy` redacts sensitive values to `"[REDACTED]"` *before* constructing the payload passed to `AuditPayloadSerializer`. Raw sensitive setting values MUST NEVER enter exception messages, `Exception.Data`, or `ILogger` calls.

##### B. Exact CLR `decimal` Normalization Algorithm (ZERO Floating-Point Conversion!)
Ordinary `Utf8JsonWriter.WriteNumberValue(decimal)` preserves input scale (`1.0m` -> `1.0`, `1.00m` -> `1.00`) and negative zero (`-0.0m` -> `-0.0`). `AuditPayloadSerializer` therefore implements exact bit-level base-10 canonicalization using `decimal.GetBits` + `UInt128`:

1. Extract the exact 96-bit unsigned mantissa, sign bit, and base-10 scale (`0..28`):
   - `Span<int> bits = stackalloc int[4]; decimal.GetBits(value, bits);`
   - `UInt128 mantissa = ((UInt128)(uint)bits[2] << 64) | ((UInt128)(uint)bits[1] << 32) | (uint)bits[0];`
   - `bool isNegative = (bits[3] & unchecked((int)0x80000000)) != 0;`
   - `int scale = (bits[3] >> 16) & 0x7F;`
2. **Zero & Negative-Zero Policy:** If `mantissa == 0`, emit exact ASCII token **`0`** (`0m`, `-0m`, `0.0m`, `0.00m`, `-0.00m` ALL normalize identically to `0`).
3. **Exact Trailing-Zero Removal:** While `scale > 0 && (mantissa % 10) == 0`, perform `mantissa /= 10; scale--;`.
4. **Plain Decimal Formatting (Zero Exponent Notation, Culture-Invariant):**
   - Format `string digits = mantissa.ToString(CultureInfo.InvariantCulture);`
   - **Integer-valued decimal (`scale == 0`):** Emit `(isNegative ? "-" : "") + digits`. Thus `1m`, `1.0m`, `1.00m`, `(int)1`, and `1L` ALL emit exact byte token **`1`**; `decimal.MaxValue` emits `79228162514264337593543950335`; `decimal.MinValue` emits `-79228162514264337593543950335` with **zero overflow** and **zero exponent notation**.
   - **Fractional decimal (`scale > 0`):**
     - If `digits.Length <= scale`: emit `(isNegative ? "-" : "") + "0." + new string('0', scale - digits.Length) + digits` (e.g., `0.0500m` -> `0.05`).
     - Else: emit `(isNegative ? "-" : "") + digits[..(digits.Length - scale)] + "." + digits[(digits.Length - scale)..]` (e.g., `12.3400m` -> `12.34`).
5. **Write Canonical Token:** Emit via `Utf8JsonWriter.WriteRawValue(canonicalToken, skipInputValidation: false)`.
6. **CLR Integer & Floating-Point Policy:**
   - All CLR signed/unsigned integer types (`sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`) fit losslessly within `decimal`'s 28-29 digit exact integer range (`ulong.MaxValue < decimal.MaxValue`) and emit identical canonical plain base-10 integer tokens (sharing one unified numeric domain with integer-valued `decimal`!).
   - **`float` / `double` Policy:** Reject ALL `float`/`double` inputs fail-closed with privacy-safe `ApplicationValidationException`: non-finite values (`NaN`, `+Infinity`, `-Infinity`) throw `"AUDIT_JSON_NON_FINITE_NUMBER"`, and finite `float`/`double` throw `"AUDIT_JSON_UNSUPPORTED_NUMERIC_TYPE"` (enforcing LedgerDesk's financial zero-floating-point discipline consistently with `ARCH-TEST-05`).

##### C. Unified `JsonElement` Numeric Token Normalization (Identical Domain to CLR `decimal`)
To guarantee that JSON numeric tokens (`JsonElement` with `ValueKind == JsonValueKind.Number`) and CLR numerics NEVER produce divergent canonical bytes:
1. Extract raw RFC 8259 numeric lexeme via `element.GetRawText()` (never call `GetDouble()`).
2. Parse the exact RFC 8259 grammar (`-? (0 | [1-9][0-9]*) (\.[0-9]+)? ([eE][+-]?[0-9]+)?`) into `(bool isNegative, string rawDigits, int exponent)` using pure string/integer arithmetic (no `double`, no lossy `decimal.TryParse` silent rounding!):
   - Reject malformed tokens with `ApplicationValidationException("AUDIT_JSON_INVALID_NUMBER", ...)`.
   - Strip leading `'0'`s and trailing `'0'`s from `rawDigits`, adjusting `exponent` accordingly.
   - **Zero & Negative-Zero:** If no non-zero digit remains (covers `0`, `-0`, `0.0`, `-0.00`, `0e10`, `-0.0e-5`), emit exact **`0`**.
3. **Exact Domain & Overflow Validation (Unified with `.NET decimal`):**
   - Let `sigDigits` be the stripped significant digit string (length `L`), and `exp` be the adjusted base-10 exponent (`value = sigDigits * 10^exp`).
   - Required fractional scale `scale = exp < 0 ? -exp : 0`; integer trailing zeros `intZeros = exp > 0 ? exp : 0`.
   - **Fail-closed bounds checks:**
     - If `scale > 28` (exceeds `.NET decimal` fractional precision, e.g., `1e-29`) -> reject with `ApplicationValidationException("AUDIT_JSON_NUMERIC_OUT_OF_RANGE", ...)`.
     - If `L + intZeros > 29` (exceeds `.NET decimal` 96-bit integer magnitude, e.g., `1e30`) -> reject with `ApplicationValidationException("AUDIT_JSON_NUMERIC_OUT_OF_RANGE", ...)`.
     - Construct the exact unscaled integer `UInt128` for `sigDigits` followed by `intZeros` `'0'`s and verify `<= 79228162514264337593543950335` (`decimal.MaxValue` 96-bit ceiling); if greater -> reject with `ApplicationValidationException("AUDIT_JSON_NUMERIC_OUT_OF_RANGE", ...)`.
4. **Canonical Plain Decimal Formatting (Identical to §4.1.2.B):**
   - Format the validated `(isNegative, sigDigits, exp)` with **zero exponent notation** and **zero trailing fractional zeros**:
     - `1e2`, `100`, `100.0`, `100.00m`, `100L` -> **`100`**
     - `1.50e-2`, `0.0150`, `0.015m` -> **`0.015`**
     - `100e-2`, `1.0`, `1.00`, `1.0m`, `1.00m`, `1L` -> **`1`**
     - `-0`, `-0.0`, `-0.0e5`, `-0.0m`, `0` -> **`0`**
   - Emit via `Utf8JsonWriter.WriteRawValue(canonicalToken, skipInputValidation: false)`.
5. **Privacy Guarantee:** Error messages for out-of-range, non-finite, or invalid numeric tokens report ONLY the sanitized error code and structural failure kind — never echoing raw sensitive payloads into exceptions, `Exception.Data`, or logs.

#### 4.1.3 Audited Company Settings (`P10.1a` — Preserved from Rev 2)
- `CompanySettingsService` orchestrates typed validation (`String`, `Integer`, `Boolean`, `Json`), pre-serialization redaction (`CompanySettingRedactionPolicy` per approved `DEC-P10-04`), canonical JSON serialization (`AuditPayloadSerializer`), and atomic `ICompanySettingsRepository` + `IAuditLogRepository` writes inside one `BEGIN IMMEDIATE` `IUnitOfWork`.

### 4.2 Follow-On Governance Contracts (`P10.1b`, `P10.1c` — Preserved from Rev 2)
- **`P10.1b` (Financial-Year Governance):** Adds `FinancialYearActivitySummaryRecord` + `GetActivitySummaryAsync` (`companyId` & `IUnitOfWork` overloads across all 7 FY-scoped tables) to `IFinancialYearRepository`/`FinancialYearRepository`. `FinancialYearService` enforces locked-FY immutability (`FinancialYearStatus.Locked`), date-range-shrink protection, unposted-document lock policy (`DEC-P10-05`), `LockAsync` (`Open -> Locked`, non-null `LockDate`), `ReopenAsync` (`Locked -> Open`, `LockDate = null`), mandatory `Reason` & `OperatorId`, and atomic `audit_logs` (`Operation = "Lock" | "Reopen"`).
- **`P10.1c` (Document-Series Governance):** `IDocumentSeriesService` wraps all 6 lifecycle mutations AND transactional `IUnitOfWork` allocation overloads (`AllocateNextNumberAsync`, `AllocateNextDefaultNumberAsync`), verifying owning FY `Status == FinancialYearStatus.Open` inside the active `BEGIN IMMEDIATE` transaction. Downstream posting services inject `IDocumentSeriesService` (guarded by convention test).

---

## 5. Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

### 5.1 Proposed Exact File Allowlist for Recommended First Milestone (`P10.1a` — `8` Files)
> Zero repository changes, zero Persistence changes, zero schema migrations, zero NuGet additions.

**Modified Files (`2`):**
1. `src/LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs` *(conditional on `DEC-P10-01` Option A)* — register `TimeProvider.System` & `ICompanySettingsService` and verify in `VerifySmokeTestComposition`.
2. `tests/LedgerDesk.Desktop.Tests/Composition/CompositionRootAndLoggingTests.cs` — verify `TimeProvider` and `ICompanySettingsService` DI resolution under `ValidateScopes = true, ValidateOnBuild = true` with `IUnitOfWork` still null.

**New Files (`6`):**
3. `src/LedgerDesk.Application/Abstractions/ApplicationExceptions.cs`
4. `src/LedgerDesk.Application/Services/AuditPayloadSerializer.cs` *(recursive `Ordinal` canonical UTF-8 JSON serializer + unified `decimal`/`JsonElement` numeric normalizer per §4.1.2)*
5. `src/LedgerDesk.Application/Services/CompanySettingRedactionPolicy.cs`
6. `src/LedgerDesk.Application/Abstractions/Services/ICompanySettingsService.cs`
7. `src/LedgerDesk.Application/Services/CompanySettingsService.cs`
8. `tests/LedgerDesk.Integration.Tests/Application/CompanySettingsServiceTests.cs`

### 5.2 Projected Allowlists for Follow-On Milestones (Locked Separately in Each Milestone's Preflight)
- **`P10.1b` (`7` files):** `IFinancialYearRepository.cs`, `FinancialYearRepository.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs` + `IFinancialYearService.cs`, `FinancialYearService.cs`, `FinancialYearServiceTests.cs`.
- **`P10.1c` (`5` files under `DEC-P10-06` Option A):** `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs` + `IDocumentSeriesService.cs`, `DocumentSeriesService.cs`, `DocumentSeriesServiceTests.cs`.
- **`P10.1d` (`11` files under `DEC-P10-07` Option B; `+7` schema/migration/enum files under Option A):** `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `DapperRepositoryHelper.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs` + `CompanyIdValidator.cs`, `SystemChartOfAccountsManifest.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs` *(+ under `DEC-P10-07` Option A: `docs/database/registry-schema.sql`, `0002_CompanyProvisioningState.sql`, `MigrationScriptDefinition.cs`, `CompanyProvisioningState` enum, `SqlEnumCodec.cs`, `DapperTypeHandlerRegistrar.cs`, `DapperTypeHandlersAndEnumCodecTests.cs` [`61/61`], `SqliteMigrationRunnerTests.cs`)*.

---

## 6. Product Owner Decisions (ALL 8 EXPLICITLY OPEN / NOT APPROVED)

All eight decisions from Revision 2 are preserved intact and remain **OPEN / NOT APPROVED**:

1. **`DEC-P10-01` (OPEN):** Governance milestone split, sequential execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d` Option A recommended; Provisioning-first Option B; deferred DI Option C).
2. **`DEC-P10-02` (OPEN):** Extend `ICompanyRegistryRepository` with Registry CRUD (Option A recommended) vs. separate `ICompanyRegistryWriteRepository` (Option B).
3. **`DEC-P10-03` (OPEN):** Wire `LedgerDesk.Calculations` engines via zero-package `ApplicationCalculationEngines` facade (Option A recommended) vs. DI abstractions package in `Application` (Option B) vs. direct Desktop reference (Option C).
4. **`DEC-P10-04` (OPEN):** Unambiguous `company_settings` audit redaction policy — fail-closed default-redact + safe-key allowlist + mandatory denylist override + `IsSensitive` flag (Option A recommended) vs. unconditional redaction (Option B) vs. fail-open default-allow + denylist (Option C). *(Universal invariant: zero raw `SettingValue` in exceptions, `Exception.Data`, or logs.)*
5. **`DEC-P10-05` (OPEN):** Financial-year lock behavior with unposted `Draft`/`Validated` documents — fail-closed block (Option A recommended) vs. allow lock with Application draft guards (Option B).
6. **`DEC-P10-06` (OPEN):** `document_series` locked-FY enforcement — `DocumentSeriesService` only (Option A recommended) vs. adding Company Migration `0003` SQLite triggers (Option B).
7. **`DEC-P10-07` (OPEN):** Incomplete company provisioning representation — Proposed Registry Migration `0002` `companies.provisioning_state` (`'Provisioning'`, `'Ready'`) (Option A recommended, detailed in §2.4) vs. Registry v1 with strict multi-guard operator-confirmed repair (Option B) vs. `workspace_operations_log` `'Provision'` expansion (Option C).
8. **`DEC-P10-08` (OPEN):** `document_series` lifecycle audit logging — audit all 6 administrative lifecycle mutations, not per-document allocation (Option A recommended) vs. high-impact mutations only (Option B) vs. none (Option C).

---

## 7. Detailed Verification & Test Strategy

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `7 / 7` `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1. Canonical Numeric & Audit JSON Serialization** | `P10.1a` | **All 8 mandatory numeric determinism cases:**<br>(1) `1.0m` vs `1.00m` -> byte-for-byte identical (`1`);<br>(2) Equivalent decimals across multiple scales (`12.3m`, `12.30m`, `12.3000m`, `0.050m`, `0.050000m`) -> byte-for-byte identical;<br>(3) Positive & negative zero (`0m`, `-0m`, `0.0m`, `-0.00m`, `0L`, JSON `0`, `-0`, `-0.0e5`) -> all byte-for-byte identical (`0`);<br>(4) Integer-valued decimals vs equivalent integer inputs (`42m`, `42.00m`, `42`, `42L`, `42UL`) -> byte-for-byte identical (`42`);<br>(5) Equivalent `JsonElement` numeric tokens (`100`, `100.0`, `100.00`, `1e2`, `1.00e+2`, `1000e-1`; and `0.015`, `1.5e-2`, `1.500e-2`) -> byte-for-byte identical;<br>(6) Nested numeric values inside deeply nested objects (`3+` levels) and arrays (element order preserved, nested object keys sorted by `Ordinal`);<br>(7) Culture invariance under `en-US`, `de-DE` (comma decimal separator), `fr-FR`, and `tr-TR` current cultures;<br>(8) `decimal` boundary values (`decimal.MinValue`, `decimal.MaxValue`, `0.0000000000000000000000000001m`, `-0.0000000000000000000000000001m`) plus fail-closed rejection of out-of-range JSON tokens (`1e30`, `1e-29`, `> decimal.MaxValue`), invalid tokens, `float`/`double` (`NaN`, `+/-Infinity`, finite), duplicate JSON keys, unsupported CLR types, and depth `> 32` — with zero raw sensitive values in exceptions, `Exception.Data`, or logs. |
| **2. Audit Atomicity & Redaction (`PO-2`)** | `P10.1a` | All 4 `CompanySettingValueType` validations; atomic `company_settings` + `audit_logs` on `Create`, `Update`, `Delete`; delete-missing returns `false` with zero audit rows; rollback -> zero `company_settings` change AND zero `audit_logs`; approved `DEC-P10-04` redaction tests + zero-overlap allowlist/denylist check + negative exception/`Exception.Data`/`ILogger` privacy assertions. |
| **3. Financial-Year Governance (`FY-001..002`)** | `P10.1b` | Overlap rejection; locked-FY (`FinancialYearStatus.Locked`) metadata immutability; date-range-shrink rejection across all 7 FY-scoped tables; `LockAsync` (`Open -> Locked`, non-null `LockDate`), `ReopenAsync` (`Locked -> Open`, `LockDate = null`, `Operation = "Reopen"` audit row); mandatory `Reason`/`OperatorId`; unposted-draft lock blocking (`DEC-P10-05`); rollback -> zero `audit_logs`. |
| **4. Document-Series Governance & Concurrency** | `P10.1c` | Reject all 6 lifecycle mutations + transactional `AllocateNextNumberAsync` / `AllocateNextDefaultNumberAsync` when owning FY is `FinancialYearStatus.Locked`; allow when owning FY is `FinancialYearStatus.Open` (including after `ReopenAsync` transitions `Locked -> Open`); concurrent allocation serialization; `Never` cross-FY continuity when FY1 is `Locked` and FY2 is `Open`; convention test blocking direct `IDocumentSeriesRepository` injection in posting services. |
| **5. Complete 5-Group Seed Verification & Exhaustive `S0`/`S1`/`S2`** | `P10.1d` | Verify `S0` detection across all 30 tables (injecting 1 row into ANY of the 24 Category 3 tables triggers `S2` fail-closed); verify `S1` exact field-by-field checks across all 23 `company_profile` columns, all 11 `accounts` columns, all 9 `financial_years` columns, all 12 `document_series` columns (x10 types), and all 9 `audit_logs` columns (including canonical `NewStateJson` and strict `NULL` `previous_state_json`); verify `S2` fail-closed with zero deletion/overwrite on single-field drift, partial seed, extra row, or corruption. |
| **6. Registry Migration `0002`, Crash Injection & Abandoned Lock Recovery** | `P10.1d` | *(If `DEC-P10-07` Option A)*: frozen `0001` SHA-256 preserved, contiguous Registry manifest `[1, 2]`, `0001 -> 0002` upgrade preserves active & intentionally deactivated (`is_active = 0`) rows as `provisioning_state = 'Ready'`, structural equivalence vs `docs/database/registry-schema.sql`, `61/61` enum drift guard, SQLite trigger rejections (`Provisioning` + `is_active = 1`, `Ready -> Provisioning`, `Provisioning` + `last_opened_at != NULL`), P9.4 restore compatibility, and P9.5 startup Case D recovery-before-migration test; plus P0–P3 fault injection, rooted-keeper abandoned-mutex recovery, idempotent retry, and deactivation preservation. |
| **7. Cross-Company Isolation, Desktop DI & Phase 9 Regression** | Every milestone | Multi-company isolation (Company A vs Company B); `CompositionRootAndLoggingTests` (`ValidateScopes = true, ValidateOnBuild = true`, `IUnitOfWork` null, uninitialized workspace never auto-creates `registry.db`, synchronous `Dispose()`); full `dotnet test LedgerDesk.sln -c Debug` (`>= 539` passed, `0` failed, `7/7` architecture tests). |

---

## 8. Unresolved Questions, Limitations & Statutory Gate

1. **Product Owner Decisions `DEC-P10-01` through `DEC-P10-08`:** All eight remain **OPEN / NOT APPROVED**.
2. **Initial Safe-Key Allowlist (`P10.1a`, if `DEC-P10-04` Option A selected):** Confirm empty initial allowlist (strictest fail-closed default) vs. an explicit enumerated starter list of benign accounting/display keys.
3. **Authoritative `SystemChartOfAccountsManifest` & Default Document-Series Prefixes (`P10.1d`):** Mandatory `P10.1d` preflight deliverable — exact canonical `account_code` strings, `account_sub_type` literals, parent hierarchy, and whether the 10 initial default `document_series` rows retain verified schema default `prefix = ""` or PO-specified prefixes.
4. **Statutory Compliance Gate (`TAX-GATE-01`):** Remains **EXPLICITLY OPEN**, strictly outside Phase 10 engineering scope, and mandatory prior to any production release of LedgerDesk.

---

## 9. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- **Schema / Migration Authorization:** **NOT GRANTED.** Registry Migration `0002` (§2.4) is strictly a proposed `P10.1d` design pending Product Owner resolution of `DEC-P10-07` and separate explicit authorization.
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revision 0, Revision 1, Revision 2, and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- Implementation may begin **only** after independent review completes, the Product Owner resolves the open decisions for the target milestone, and explicit written implementation authorization is granted.

