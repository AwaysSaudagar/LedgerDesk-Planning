# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 4)

**Document ID:** `PREFLIGHT-P10-REV4`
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
- [Phase10-ReadOnly-Preflight-Plan-Rev0.md](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Phase10-ReadOnly-Preflight-Plan-Rev1.md](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Phase10-ReadOnly-Preflight-Plan-Rev2.md](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), and [Phase10-ReadOnly-Preflight-Plan-Rev3.md](./Phase10-ReadOnly-Preflight-Plan-Rev3.md) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 4 document supersedes Revision 3 solely as the active proposed planning specification resolving the four technical review findings from Revision 3.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `875782fda0f09e4fe7111f934b758b0ad5fda7fd` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev4.md`) |

### 1.3 Revision History (Changes from Revision 3 to Revision 4)
| Correction | Revision 3 Finding Addressed | Resolution in Revision 4 |
|---|---|---|
| **Correction 1 — Durable `S1` Recovery Manifest** | Revision 3's `S1` verification compared persisted `company_profile`, initial FY, `reason`, and `operator_id` against the caller's in-memory provisioning request, which is unavailable after a crash and process restart. | Defined a privacy-safe, non-PII durable commitment strategy (`provisioning_manifest_sha256` 64-char SHA-256 digest stored on `companies` in proposed Registry Migration `0002`), explicitly partitioned all fields into **(1) Persisted-relationship verifiable**, **(2) Durable-manifest committed**, and **(3) Non-reconstructible (P0–P2)**, and specified deterministic `S1` acceptance/rejection rules for both normal caller retries and post-restart recovery without storing plaintext PII in `registry.db` or logs (§2.3.3). |
| **Correction 2 — Registry Insertion Lifecycle Enforcement** | Revision 3's `trg_companies_provisioning_insert_guard` rejected invalid `Provisioning` rows (`is_active <> 0`) but still permitted direct SQL `INSERT` of a `Ready` row outside the provisioning workflow. | Inspected `WorkspaceOperationsJournal.cs:825-872` and all `INSERT INTO companies` sites across `src/` (`1` production site: P9.4 restore while `workspace_operations_log.state = 'TargetReplaced'`) and `tests/` (`4` existing Phase 9 test files). Documented two honest, code-grounded enforcement paths: **Path 2A** (full SQLite trigger blocking direct `'Ready'` inserts except during an active `'Restore'` in `'TargetReplaced'` state — zero P9.4 production changes, explicit `+4` Phase 9 test-fixture updates) vs. **Path 2B** (partial DB enforcement + strict repository/Application enforcement with honest scope disclosure and zero Phase 9 test-fixture edits), plus full bypass/transition test coverage (§2.4.3, §7). |
| **Correction 3 — Fully Specified JSON Numeric Token Normalization** | Revision 3's JSON numeric parser lacked explicit formulas for `effectiveExponent = explicitExponent - fractionalDigitCount`, trailing-zero adjustment before domain bounds checking, overflow-safe early exponent rejection, and edge cases like `10e-29` == `1e-28` or long-scale trailing-zero tokens. | Fully specified the exact RFC 8259 token normalization algorithm with `effectiveExponent = explicitExponent - fractionalDigitCount`, overflow-safe exponent parsing (`|explicitExponent| <= 1_000`, `MaxNumericTokenLength = 128`), leading/trailing-zero stripping (`normalizedExponent = effectiveExponent + trailingZeroCount`) **prior** to exact `.NET decimal` 96-bit `UInt128` + `scale <= 28` bounds checks, negative-zero normalization, and expanded tests for `10e-29`/`1e-28`, long-scale trailing-zero tokens, extreme exponents, and nested JSON objects/arrays (§4.1.2.C, §7). |
| **Correction 4 — `P10.1d` File Allowlist Recount** | Revision 3 §5.2 stated `+7` files for `DEC-P10-07` Option A while listing `8` files in parentheses. | Recounted and itemized **every single file** (Modified vs. New) across `P10.1a` (`8`), `P10.1b` (`7`), `P10.1c` (`5`), and `P10.1d` (`11` under Option B; `11 + 8 = 19` under Option A + Path 2B; `11 + 8 + 4 = 23` under Option A + Path 2A) with explicit justification for each file (§5). |

---

## 2. Verified Architecture Findings, Provisioning Contracts & Proposed Registry Migration `0002`

### 2.1 Existing Phase 9 Code, Schema, Enum & Restore Evidence Verified at `b2fba7a`
All Revision 3 verified facts remain intact, supplemented by direct inspection of every `INSERT INTO companies` site in `C:\LedgerDesk_repo\LedgerDesk`:

1. **Authoritative `FinancialYearStatus` Enum & SQLite Constraint (`VoucherEnums.cs:135-139`, `SqlEnumCodec.cs:364-365`, `company-schema.sql:148`):**
   - Strictly `FinancialYearStatus.Open = 0` (`"Open"`) and `FinancialYearStatus.Locked = 1` (`"Locked"`). `Reopened` is NOT an enum value or persisted status; `ReopenAsync` transitions `Locked -> Open`, clears `lock_date` to `NULL`, and records `Operation = "Reopen"` in `audit_logs`.
2. **Authoritative Enums & Schema Drift (`MasterDataEnums.cs`, `VoucherEnums.cs`, `WithholdingEnums.cs`, `SqlEnumCodec.cs`, `DapperTypeHandlersAndEnumCodecTests.cs`):**
   - `CompanySettingValueType` (`4`), `DocumentSeriesType` (`10`), `DocumentSeriesResetPolicy` (`2`), `AccountClass` (`5`), `AccountNormalSide` (`2`), `WorkspaceOperationType` (`2`: `Backup`, `Restore`).
   - `DapperTypeHandlersAndEnumCodecTests.cs:450-536` enforces zero drift across all `60` text `CHECK (... IN (...))` columns (`58` company + `2` registry).
3. **Sole Production `INSERT INTO companies` Site (`src/LedgerDesk.Persistence/Backup/WorkspaceOperationsJournal.cs:817-885`):**
   - Inside `CommitRegistryRestoreAsync`, P9.4 executes `INSERT INTO companies (company_id, company_name, database_path, created_at, updated_at, is_active, last_opened_at) VALUES (...) ON CONFLICT(company_id) DO UPDATE SET ...` inside the **same `BEGIN IMMEDIATE` transaction** immediately **before** updating `workspace_operations_log` from `'TargetReplaced'` to `'RegistryCommitted'`.
   - At the exact instant the `BEFORE INSERT ON companies` trigger executes during a legitimate P9.4 restore, `workspace_operations_log` is guaranteed to contain an active row with `operation_type = 'Restore' AND target_company_id = NEW.company_id AND state = 'TargetReplaced'`.
4. **Existing Phase 9 Test Fixtures Using Raw `INSERT INTO companies` (`4` Registry-Schema Test Files):**
   - `tests/LedgerDesk.Integration.Tests/Persistence/PersistenceFoundationTests.cs` (`12` sites)
   - `tests/LedgerDesk.Integration.Tests/Persistence/DatabaseSchemaTriggersIntegrationTests.cs` (`3` sites)
   - `tests/LedgerDesk.Integration.Tests/Persistence/WorkspaceBackupAndRestoreTests.cs` (`1` site: `L1091`)
   - `tests/LedgerDesk.Desktop.Tests/Composition/DesktopStartupAndSmokeTestTests.cs` (`2` sites: `L1093`, `L1389`)
   - *(Note: `WorkspacePathGuardAndConnectionTests.cs:535-537` uses an isolated minimal mock table, not `registry-schema.sql`.)*
5. **Phase 9 Migration, Startup & Runtime Boundaries (`MigrationScriptDefinition.cs`, `SqliteMigrationRunner.cs`, `DesktopStartupCoordinator.cs`, `WorkspaceRecoveryService.cs`, `SqliteUnitOfWorkFactory.cs`, `DapperRepositoryHelper.cs`):**
   - `0001_InitialRegistrySchema.sql` and `0001_InitialCompanySchema.sql` are frozen.
   - `DesktopStartupCoordinator` (Case D, `L131-162`) runs mandatory `RecoverWorkspaceAsync(startupLock)` strictly before `MigrateRegistryAsync(startupLock)` on existing initialized registries and never auto-creates `registry.db` on fresh workspaces (`DEC-P95-02`).
   - `DapperRepositoryHelper` currently accepts `DatabaseKind.Company` only (`L32`), requiring Registry helper additions in `P10.1d`.
   - `LedgerDesk.Application` targets `net10.0` (built-in `System.TimeProvider`, `System.UInt128`, `System.Text.Json`, `System.Text.Encodings.Web`, `System.Buffers`; `System.Security.Cryptography.SHA256`; zero extra NuGet packages).

---

### 2.2 Company Provisioning Recovery vs. Intentional Deactivation (`DEC-P10-07` — Preserved from Rev 2/3, OPEN)

- Separate SQLite files (`registry.db` and `Companies/<uuid>/company.db`) with independent WAL logs cannot share one atomic SQLite transaction (`ATTACH DATABASE` prohibited).
- Neither `companies.is_active = 0` nor an explicit caller-supplied `companyId` proves incomplete provisioning. Automatic recovery MUST NEVER treat `is_active = 0` as incomplete provisioning.

| Dimension | Option A *(Recommended)*: Proposed Registry Migration `0002` adds `companies.provisioning_state` (`'Provisioning'`, `'Ready'`) + `provisioning_manifest_sha256` | Option B: Registry v1 Unchanged + Strict Multi-Guard Operator-Confirmed Repair | Option C: Registry Migration `0002` Extends `workspace_operations_log` with `'Provision'` |
|---|---|---|---|
| **Crash windows (`P0`–`P3`) & post-restart `S1` proof** | All 4 (`P0`–`P3`) 100% unambiguously identified via `provisioning_state = 'Provisioning'`, AND **P3 post-restart `S1` is cryptographically verified** against `provisioning_manifest_sha256` even without the original caller request. | `P0`–`P2` detectable via `company.db`; `P3` (`S1` + `is_active = 0`) is structurally ambiguous without multi-guard operator confirmation AND cannot cryptographically verify caller-supplied `company_profile` fields after restart (no durable manifest column in Registry v1). | All 4 recoverable via journal state machine. |
| **Intentional deactivation preservation** | Deactivation operates strictly on `provisioning_state = 'Ready'`; SQLite trigger permanently blocks `'Ready' -> 'Provisioning'`. Zero accidental resurrection risk. | Automatic repair of `is_active = 0` forbidden; business `DeactivateCompanyAsync` must write `CompanyDeactivated` audit log before flipping `is_active = 0`. *(Residual edge risk on out-of-band deactivation of never-opened zero-activity company.)* | Active journal row exists only during provisioning; deactivated companies untouched. |
| **Concurrency, abandoned locks, corrupt DB** | Serialized by `IWorkspaceLock` + PK; mandatory `RecoverWorkspaceAsync(heldLock)` before any DB open/migration; fail closed on `REGISTRY_CORRUPT`, `ManualRecoveryRequired`, or `S2`. | Identical lock, abandoned-lock recovery, and fail-closed `S2`/corrupt DB handling. | Tightly couples provisioning into P9.4 `WorkspaceRecoveryService`; failed new-company creation risks escalating into workspace-wide `ManualRecoveryRequired` startup block (`DEC-P95-01`). |
| **Trade-off** | **Recommended:** Complete P0–P3 certainty, zero PII in `registry.db`, zero changes to `workspace_operations_log` or P9.4 restore/recovery; adds proposed Registry Migration `0002` (§2.4). | Zero Registry migration; weaker post-restart P3 verification and relies on operator confirmation + multi-table guards. | **Not recommended:** Largest blast radius into accepted P9.4/P9.5 recovery code. |

---

### 2.3 Correction 1 — Exhaustive 30-Table `S0`/`S1`/`S2` Contract & Durable Privacy-Safe `S1` Recovery Manifest (`P10.1d`)

#### 2.3.1 Exhaustive 30-Table Inventory of `docs/database/company-schema.sql` (`L80–L1616`)
| Category | Count | Verified Table Names | `S0` (Pure Unseeded) | `S1` (Fully Seeded) |
|---|---|---|---|---|
| **Category 1 — Schema Metadata** | `1` | `schema_migrations` | Validated contiguous `[1..LatestVersion]` (`v2`) | Validated contiguous `[1..LatestVersion]` (`v2`) |
| **Category 2 — Five Seed Tables** | `5` | `company_profile`, `accounts`, `financial_years`, `document_series`, `audit_logs` | **ALL `5` have `COUNT(*) = 0`** | **ALL `5` match §2.3.2 & §2.3.3 exactly** |
| **Category 3 — All Other Application Tables** | `24` | *Config (1):* `company_settings`<br>*Master Data (8):* `parties`, `units`, `item_categories`, `tax_rates`, `withholding_tax_rules`, `items`, `item_unit_conversions`, `expense_categories`<br>*Transactional & Sub-Ledger (15):* `vouchers`, `voucher_lines`, `voucher_charges`, `voucher_tax_breakups`, `payments`, `payment_allocations`, `stock_movements`, `stock_lots`, `stock_lot_allocations`, `journal_entries`, `journal_lines`, `withholding_events`, `bank_transfers`, `stock_adjustments`, `stock_adjustment_lines` | **ALL `24` have `COUNT(*) = 0`** | **ALL `24` have `COUNT(*) = 0`** |

#### 2.3.2 Exact 5-Group Persisted Seed Invariants (Preserved from Rev 3)
All 5 groups execute inside **ONE atomic `BEGIN IMMEDIATE` transaction** (`compUow`) anchored to a single UTC timestamp `seedUtc`:
1. **`company_profile` (`1` row, all `23` columns):** `profile_id = 1`, `company_name` (matches `registry.companies.company_name`), `trade_name`, `entity_type` (`PartyEntityType`), `prior_fy_turnover_band` (`PriorFyTurnoverBand`, default `Unknown`), `address_line1..2`, `city`, `postal_code`, `state_name`, `state_code`, `country_code` (default `"IN"`), `gst_registration_type` (`GstRegistrationType`), `aato_tier` (`AatoTier`, default `UpTo5Cr`), `gstin`, `pan`, `tan`, `default_currency_code` (default `"INR"`), `currency_display_scale` (default `2`, `0..4`), `fy_start_month` (default `4`, `1..12`), canonicalized `invoice_display_json` (default `"{}"`), valid UTC `created_at` (`seedUtc`), `updated_at == created_at`.
2. **System `accounts` (`SystemChartOfAccountsManifest.Count` rows, all `11` columns):** Exact 1-to-1 bijection on `account_code`, `account_name`, resolved acyclic `parent_account_id`, `account_class`, `account_sub_type`, `normal_side`, `is_system = true`, `is_active = true`, `created_at == seedUtc`, `updated_at == created_at`. *(Exact codes/sub-types NOT invented; authoring and PO-approving immutable `SystemChartOfAccountsManifest` with explicit `ManifestVersion` is a mandatory `P10.1d` preflight deliverable.)*
3. **Initial `financial_years` (`1` row, all `9` columns):** Positive `financial_year_id`, `label`, `start_date < end_date`, `status = FinancialYearStatus.Open`, `lock_date = null`, `is_default = true`, `created_at == seedUtc`, `updated_at == created_at`.
4. **Ten Default `document_series` Rows (`10` rows — all `10` `DocumentSeriesType` values, all `12` columns):** Bound to `initialFy.FinancialYearId`, verified schema defaults (`prefix = ""` unless explicit prefix manifest PO-approved in `P10.1d`, `next_number = 1L`, `padding_length = 4`, `reset_policy = DocumentSeriesResetPolicy.PerFinancialYear`, `is_default = true`, `is_active = true`, `allocated_count = 0L`), `created_at == seedUtc`, `updated_at == created_at`.
5. **Initial `audit_logs` (`1` total row, all `9` columns):** `entity_type = "CompanyProvisioning"`, `entity_id = companyId`, `operation = "ProvisionSeeded"`, `occurred_at == seedUtc`, strictly SQL `NULL` `previous_state_json` (never `""` or `"{}"`), canonical `new_state_json` matching exact UTF-8 output of `AuditPayloadSerializer` for `{ companyId, defaultDocumentSeriesCount, defaultDocumentSeriesManifestVersion, initialFinancialYearEndDate, initialFinancialYearId, initialFinancialYearLabel, initialFinancialYearStartDate, schemaVersion, systemAccountCount, systemCoaManifestVersion }` (zero PII/PAN/GSTIN/TAN/secrets), non-empty `reason`, non-empty `operator_id`.

#### 2.3.3 Correction 1 — Durable, Privacy-Safe `S1` Recovery Manifest Strategy

##### A. Explicit Three-Way Field Classification
| Field Category | Exact Fields Included | How Verified After Crash & Restart (When Original Caller Request Is Unavailable) |
|---|---|---|
| **1. Verifiable From Existing Persisted Relationships & Compiled Manifests** *(No Request Needed)* | • `schema_migrations` (`v2`) & all `24` Category 3 tables (`COUNT(*) = 0`)<br>• `company_profile.profile_id == 1`, `company_profile.company_name == registry.companies.company_name`, valid enum/check domains, canonical `invoice_display_json`, `updated_at == created_at`<br>• All `11` columns of all `SystemChartOfAccountsManifest` `accounts` rows & parent FK graph<br>• `financial_years` count == `1`, `Open`, `lock_date == null`, `is_default == true`, `start_date < end_date`, `created_at == seedUtc`, `updated_at == created_at`<br>• All `12` columns of all `10` `DocumentSeriesType` `document_series` rows bound to `initialFy.FinancialYearId` (`next_number == 1`, `allocated_count == 0`, etc.)<br>• `audit_logs` count == `1`, `("CompanyProvisioning", companyId, "ProvisionSeeded")`, `previous_state_json IS NULL`, `occurred_at == seedUtc`, non-empty `reason`/`operator_id`, canonical `new_state_json` matching persisted FY/manifest metadata | Verified 100% deterministically directly from `company.db`, `registry.db`, and the compiled immutable COA/series manifests. |
| **2. Caller-Supplied Fields Requiring a Durable Privacy-Safe Expected Manifest Commitment** | • All `20` caller-supplied/normalized `company_profile` value columns (`companyName`, `tradeName`, `entityType`, `priorFyTurnoverBand`, `addressLine1`, `addressLine2`, `city`, `postalCode`, `stateName`, `stateCode`, `countryCode`, `gstRegistrationType`, `aatoTier`, `gstin`, `pan`, `tan`, `defaultCurrencyCode`, `currencyDisplayScale`, `fyStartMonth`, canonical `invoiceDisplayJson`)<br>• Initial FY caller inputs (`label`, `startDate`, `endDate`)<br>• Compiled manifest identities/versions (`systemCoaManifestVersion`, `systemAccountCount`, `defaultDocumentSeriesManifestVersion`, all `10` `(documentType, prefix, paddingLength, resetPolicy)` entries)<br>• Initial audit caller inputs (`reason`, `operatorId`)<br>• Target `companyId` & `companySchemaVersion` (`2`) | Verified via a **durable 64-char lowercase SHA-256 commitment (`provisioning_manifest_sha256`)** computed over the canonical UTF-8 JSON (produced by `AuditPayloadSerializer`) of all Category 2 fields and persisted on `registry.db`'s `companies` row during Tx #1 (`Provisioning` insert) **before** `company.db` is created!<br>**Privacy Guarantee:** Because only the one-way SHA-256 digest is stored in `registry.db`, **zero plaintext PII (`pan`, `gstin`, `tan`, `address`, `tradeName`) is duplicated into `registry.db`, `audit_logs`, exceptions, or diagnostic logs!** |
| **3. Fields That Cannot Safely Be Reconstructed From `registry.db` Alone** *(At P0/P1/P2 Crash When Request Is Unavailable)* | All caller-supplied `company_profile` fields (except `company_name`), initial FY `label`/`start_date`/`end_date`, `reason`, and `operator_id` whenever `company.db` is still absent or unseeded (`S0`). | `provisioning_manifest_sha256` is intentionally one-way (non-invertible) to prevent PII exposure. **Never fabricate or guess missing caller inputs.** At P0/P1/P2 without the caller's request, the company remains safely in `(Provisioning, is_active = 0)` until the caller retries with the matching original request (whose canonical manifest SHA-256 MUST equal `companies.provisioning_manifest_sha256`). |

##### B. Explicit Storage Boundary Disclosure
- **Registry v1 (`docs/database/registry-schema.sql` at `b2fba7a`) has NO column to store `provisioning_manifest_sha256`.**
- Under **proposed Registry Migration `0002` (`DEC-P10-07` Option A — separately authorized `P10.1d` schema item)**, `companies` adds BOTH `provisioning_state` AND `provisioning_manifest_sha256 TEXT NULL CHECK (provisioning_manifest_sha256 IS NULL OR (length(provisioning_manifest_sha256) = 64 AND provisioning_manifest_sha256 NOT GLOB '*[^0-9a-f]*'))` (required non-null while `provisioning_state = 'Provisioning'`, `NULL` for migrated v1 rows and P9.4 restored rows).
- Under **Registry v1 unchanged (`DEC-P10-07` Option B)**, no durable manifest commitment exists in `registry.db`; therefore post-restart P3 recovery without the original caller request can verify **only Category 1 invariants** and cannot cryptographically verify that caller-supplied `company_profile` fields match the pre-crash request. This concrete limitation is explicitly documented in `DEC-P10-07`.

##### C. Deterministic `S0`/`S1`/`S2` Acceptance & Rejection Rules (Normal Retry vs. Startup/Post-Restart Recovery)
1. **Normal Caller Retry (Caller Supplies `ProvisionCompanyRequest` + `companyId`):**
   - Compute `requestSha256 = SHA256(AuditPayloadSerializer.SerializeCanonicalUtf8(expectedManifestFromRequest))`.
   - Under `DEC-P10-07` Option A: verify `requestSha256 == companies.provisioning_manifest_sha256`; if unequal -> **FAIL CLOSED** (`PROVISIONING_REQUEST_MISMATCH` — prevents silently mutating provisioning parameters for an in-flight `companyId`).
   - Inspect `company.db` inside ONE `BEGIN IMMEDIATE` `compUow`:
     - **`S0`** (all `24` Category 3 + all `5` Category 2 tables empty): execute 5-group atomic seed -> `COMMIT` -> verify `S1` -> transition Registry to `(Ready, is_active = 1)`.
     - **`S1`** (all `24` Category 3 tables empty + all Category 1 invariants pass + reconstructed manifest from `company.db` has `reconstructedSha256 == requestSha256 == companies.provisioning_manifest_sha256`): accept with **zero writes/duplication** to `company.db` -> transition Registry to `(Ready, is_active = 1)`.
     - **`S2`** (any failure/mismatch/extra row/corrupt DB): **FAIL CLOSED** — zero deletion, zero overwrite, zero activation.
2. **Post-Crash / Post-Restart Recovery (Original Caller Request Unavailable):**
   - **Never** touch any `Ready` row (active or intentionally deactivated `is_active = 0`).
   - Only inspects rows where `provisioning_state = 'Provisioning'` (Option A).
   - If `company.db` is absent, `< v2`, or **`S0`** (P0/P1/P2): **cannot reconstruct Category 3 non-invertible inputs** -> leave safely in `(Provisioning, is_active = 0)` and report as `AwaitingCallerRetry` (never fabricate defaults, never auto-activate).
   - If `company.db` is `v2` with seeded data (candidate P3): inside ONE `BEGIN IMMEDIATE` `compUow`, verify all `24` Category 3 tables empty + all Category 1 invariants + reconstruct canonical manifest from persisted `company.db` rows + compute `reconstructedSha256`:
     - If `reconstructedSha256 == companies.provisioning_manifest_sha256` -> **`S1` cryptographically verified** -> transition Registry atomically to `(Ready, is_active = 1)` (only when invoked via explicit provisioning repair/recovery; never via startup auto-mutation of deactivated companies!).
     - If ANY Category 1 check fails OR `reconstructedSha256 != companies.provisioning_manifest_sha256` -> **`S2` FAIL CLOSED** (zero deletion, zero overwrite, stays `(Provisioning, is_active = 0)`).

---

### 2.4 Correction 2 — Proposed Registry Migration `0002` & Honest Insert-Lifecycle Enforcement (`DEC-P10-07` Option A — PROPOSED, NOT AUTHORIZED)

> **Governance Boundary:** Registry Migration `0002` (`0002_CompanyProvisioningState.sql`) is a **proposed `P10.1d` schema change** strictly gated on Product Owner approval of `DEC-P10-07` Option A and explicit written authorization. **No migration files or schemas are modified in this planning task.**

#### 2.4.1 Proposed Columns & Existing Registry v1 Row Transition
```sql
ALTER TABLE companies
    ADD COLUMN provisioning_state TEXT NOT NULL DEFAULT 'Ready'
    CHECK (provisioning_state IN ('Provisioning', 'Ready'));

ALTER TABLE companies
    ADD COLUMN provisioning_manifest_sha256 TEXT NULL
    CHECK (
        provisioning_manifest_sha256 IS NULL
        OR (length(provisioning_manifest_sha256) = 64
            AND provisioning_manifest_sha256 NOT GLOB '*[^0-9a-f]*')
    );
```
- **Existing Registry v1 rows:** Preserves every existing `company_id`, `company_name`, `database_path`, `created_at`, `updated_at`, `is_active` (`0` or `1`), and `last_opened_at` bit-for-bit; assigns `provisioning_state = 'Ready'` and `provisioning_manifest_sha256 = NULL`, preserving intentional deactivation (`is_active = 0, provisioning_state = 'Ready'`).
- **Frozen `0001_InitialRegistrySchema.sql`:** Preserved byte-for-byte.
- **P9.5 Startup Case D & `SqliteMigrationRunner` compatibility:** `DesktopStartupCoordinator` runs mandatory `RecoverWorkspaceAsync(startupLock)` FIRST (failing closed on `REGISTRY_CORRUPT` or `ManualRecoveryRequired`) and only then executes `MigrateRegistryAsync(startupLock)` inside one atomic `BEGIN IMMEDIATE` transaction with pre-migration snapshot and pre-/post-commit verification.
- **Zero-drift enum guard:** Registers `CompanyProvisioningState` (`Provisioning = 0`, `Ready = 1`) in `SqlEnumCodec` & `DapperTypeHandlerRegistrar`, updating `DapperTypeHandlersAndEnumCodecTests` from `60/60` to **`61/61`** (`58` company + `3` registry).

#### 2.4.2 Resolving the Direct-`Ready` Insertion Bypass — Two Explicit, Honest Design Paths
Revision 3's `trg_companies_provisioning_insert_guard` blocked invalid `Provisioning` rows (`is_active <> 0`) but still allowed arbitrary direct `INSERT` of `'Ready'` rows. Direct inspection of `WorkspaceOperationsJournal.cs:825-872` proves that the **sole production direct-`Ready` insert** is P9.4 `CommitRegistryRestoreAsync`, which executes while `workspace_operations_log` has an active `'Restore'` row in `'TargetReplaced'` state for `target_company_id = NEW.company_id`.

Therefore, Migration `0002` offers two clean, honest enforcement options (explicitly surfaced for PO selection alongside `DEC-P10-07` Option A):

##### Enforcement Path 2A *(Recommended — Full SQLite-Enforced Lifecycle + Zero P9.4 Production Changes)*
- **SQLite `trg_companies_provisioning_insert_guard` (`BEFORE INSERT ON companies`):**
  1. Rejects `NEW.provisioning_state = 'Provisioning' AND (NEW.is_active <> 0 OR NEW.last_opened_at IS NOT NULL OR NEW.provisioning_manifest_sha256 IS NULL)` (`COMPANY_PROVISIONING_INSERT_INVALID`).
  2. **Blocks direct `'Ready'` bypass:** Rejects `NEW.provisioning_state = 'Ready' AND NOT EXISTS (SELECT 1 FROM workspace_operations_log WHERE operation_type = 'Restore' AND target_company_id = NEW.company_id AND state = 'TargetReplaced')` (`COMPANY_PROVISIONING_BYPASS_BLOCKED`).
  3. Rejects `NEW.provisioning_state = 'Ready' AND NEW.provisioning_manifest_sha256 IS NOT NULL` (restore inserts never attach a pending provisioning manifest hash).
- **Recreated `trg_companies_immutable_identity_update` (`BEFORE UPDATE ON companies`):**
  1. Preserves freeze on `company_id`, `database_path`, `created_at` (`COMPANY_IDENTITY_IMMUTABLE`).
  2. Permanently blocks `'Ready' -> 'Provisioning'` (`COMPANY_PROVISIONING_STATE_IMMUTABLE`).
  3. Blocks `NEW.provisioning_state = 'Provisioning' AND (NEW.is_active <> 0 OR NEW.last_opened_at IS NOT NULL)` (`COMPANY_PROVISIONING_ACTIVE_INVALID`).
  4. Freezes `provisioning_manifest_sha256` while `OLD.provisioning_state = 'Provisioning'` (cannot silently alter expected manifest mid-provisioning!).
- **Honest Impact:** Zero changes to P9.4 production code (`WorkspaceOperationsJournal.cs`, `WorkspaceRestoreService.cs`); requires updating **4 existing Phase 9 test-fixture files** (`PersistenceFoundationTests.cs`, `DatabaseSchemaTriggersIntegrationTests.cs`, `WorkspaceBackupAndRestoreTests.cs`, `DesktopStartupAndSmokeTestTests.cs`) that currently run raw test `INSERT INTO companies` without a Restore operation (explicitly included in §5.2's Path 2A file count).

##### Enforcement Path 2B *(Alternative — Partial SQLite Enforcement + Strict Application/Repository Enforcement; Zero Phase 9 Test Edits)*
- **SQLite triggers:** Enforce `Provisioning` invariants (`is_active = 0`, `last_opened_at IS NULL`, non-null `provisioning_manifest_sha256`) and `'Ready' -> 'Provisioning'` immutability, **while explicitly acknowledging that SQLite permits direct SQL `INSERT` of `'Ready'` rows** (leaving P9.4 production code AND all 4 existing Phase 9 test files completely untouched).
- **Application & DataAccess enforcement:** `ICompanyRegistryRepository` exposes ONLY `CreateProvisioningAsync` (hardcoding `provisioning_state = 'Provisioning', is_active = 0, last_opened_at = NULL`, never allowing a caller to pass `Ready`) and `MarkProvisioningReadyAsync` (requiring `WHERE provisioning_state = 'Provisioning'`), plus automated repository/service tests verifying bypass prevention.
- **No Over-Claiming:** Path 2B explicitly states that raw SQL direct `INSERT` of a `'Ready'` row is not blocked by SQLite triggers under Path 2B.

---

## 3. Milestone Dependencies, Execution Order & Independent Work (Preserved from Rev 2/3)

- **Mandatory Technical DAG:** `P10.1a` depends only on Phase 9 (`b2fba7a`); `P10.1b`, `P10.1c`, and `P10.1d` each depend on `P10.1a`'s shared primitives (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and existing Phase 9 repositories (mutually independent at compile time); `P10.2` depends on `P10.1b` + `P10.1c` + `P10.1d`; `P10.3` depends on `P10.1a`; `P10.4` depends on `P10.1c` + `P10.2` + `P10.3`; `P10.5` depends on `P10.1c` + `P10.2` + `P10.4`; `P10.6` depends on `P10.1a`–`P10.5`.
- **Recommended Sequential Execution Order (`DEC-P10-01` Option A):** `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`.
- **Independent Work:** `SystemChartOfAccountsManifest` & default series prefix authoring (`P10.1d`), and `P10.2`–`P10.3` read-only preflight planning can proceed in parallel with zero code contention.

---

## 4. First-Milestone Scope (`P10.1a`), Correction 3 Exact Numeric Normalization & Follow-On Contracts

### 4.1 Recommended First Milestone: `P10.1a` — Audited Company Settings & Governance Primitives

#### 4.1.1 Application Exception Hierarchy (`ApplicationExceptions.cs`)
`ApplicationServiceException` (base, sanitized `ErrorCode`), `ApplicationValidationException`, `BusinessRuleViolationException`, `EntityNotFoundException`, `FinancialYearLockedException`.

#### 4.1.2 Correction 3 — Fully Specified Canonical Audit JSON & Numeric Token Normalization (`AuditPayloadSerializer.cs`)
> **Verified .NET 10 Compatibility:** Uses strictly `net10.0` BCL APIs (`System.UInt128`, `decimal.GetBits(decimal, Span<int>)`, `Utf8JsonWriter.WriteRawValue`, `ArrayBufferWriter<byte>`, `Utf8JsonReader`, `JavaScriptEncoder.Default`). **Zero floating-point conversion (`float`/`double` rejected fail-closed), zero new NuGet packages, 100% `ARCH-TEST-03` compliant.**

##### A. Recursive Object, Array & Primitive Rules (Preserved from Rev 2/3)
- Recursive `StringComparer.Ordinal` property sorting at every object depth (`MaxDepth = 32`), array element order preserved, explicit `null`, lowercase `true`/`false`, UTF-8 compact output via `JavaScriptEncoder.Default` (no BOM), `DateOnly` `"yyyy-MM-dd"`, UTC `DateTimeOffset` `"yyyy-MM-ddTHH:mm:ss.fffffffZ"`, canonical enum string names, duplicate property-name rejection (`AUDIT_JSON_DUPLICATE_PROPERTY`), pre-serialization redaction, and strict zero-leak privacy in exceptions, `Exception.Data`, and logs.

##### B. Exact CLR `decimal` & Integer Normalization (Preserved from Rev 3)
- Extract 96-bit `UInt128 mantissa`, `isNegative`, and `scale` (`0..28`) via `decimal.GetBits(value, stackalloc int[4])`.
- If `mantissa == 0` -> emit **`0`** (normalizes `0m`, `-0m`, `0.0m`, `-0.00m` identically).
- While `scale > 0 && (mantissa % 10) == 0`: `mantissa /= 10; scale--;`.
- Format plain base-10 string via `CultureInfo.InvariantCulture` (zero exponent notation; integer-valued `decimal` shares exact canonical domain with CLR `sbyte`..`ulong`; `float`/`double` rejected fail-closed with `AUDIT_JSON_NON_FINITE_NUMBER` / `AUDIT_JSON_UNSUPPORTED_NUMERIC_TYPE`).
- Write via `Utf8JsonWriter.WriteRawValue(canonicalToken, skipInputValidation: false)`.

##### C. Fully Specified `JsonElement` Numeric Token Normalization Algorithm (Unambiguous!)
Given `ReadOnlySpan<char> raw = element.GetRawText().AsSpan()` (never calling `GetDouble()` or lossy `decimal.TryParse`):

1. **Early Length & Lexical RFC 8259 Validation (DoS & Overflow Protection):**
   - Reject `raw.Length == 0 || raw.Length > 128` (`MaxNumericTokenLength = 128`) -> `AUDIT_JSON_NUMERIC_OUT_OF_RANGE` / `AUDIT_JSON_INVALID_NUMBER`.
   - Parse strictly per RFC 8259 `-? (0 | [1-9][0-9]*) (\.[0-9]+)? ([eE][+-]?[0-9]+)?` into:
     - `bool isNegative`
     - `ReadOnlySpan<char> intSpan` (non-empty ASCII digits; reject leading zero if `intSpan.Length > 1`)
     - `ReadOnlySpan<char> fracSpan` (empty if no `'.'`, non-empty ASCII digits if `'.'` present) -> `int fractionalDigitCount = fracSpan.Length`
     - `bool expNegative` and `ReadOnlySpan<char> expSpan` (empty if no `'e'`/`'E'`, non-empty ASCII digits if `'e'`/`'E'` present)
   - Reject any stray/invalid characters -> `AUDIT_JSON_INVALID_NUMBER`.

2. **Overflow-Safe Explicit Exponent Parsing & Early Magnitude Rejection:**
   - Constant: **`MaxAcceptedExponentMagnitude = 1_000`** (ample margin for any valid token with up to `128` digits shifting into `.NET decimal`'s `[-28, +28]` exponent range, while eliminating any possibility of `Int32`/`Int64` overflow or CPU/memory DoS on extreme exponents such as `1e99999999999999999999999` or `1e-99999999999999999999999`).
   - Parse `expSpan` digit-by-digit into `long expMagnitude = 0`:
     ```csharp
     foreach (char ch in expSpan)
     {
         expMagnitude = (expMagnitude * 10L) + (ch - '0');
         if (expMagnitude > MaxAcceptedExponentMagnitude)
         {
             throw new ApplicationValidationException(
                 "AUDIT_JSON_NUMERIC_OUT_OF_RANGE",
                 "JSON numeric exponent exceeds supported canonical bounds.");
         }
     }
     long explicitExponent = expNegative ? -expMagnitude : expMagnitude;
     ```
   - *(Note: Even zero-valued tokens with absurd exponents like `0e9999999999999999` are rejected early by this bound — zero risk of overflow or ambiguous extreme exponent handling!)*

3. **Unambiguous `effectiveExponent` Formula:**
   $$\text{effectiveExponent} = \text{explicitExponent} - \text{fractionalDigitCount}$$
   - Computed safely in `long` (guaranteed bounded within `[-1128, +1000]`, zero overflow possible).
   - Mathematical invariant: represented value $= (-1)^{\text{isNegative}} \times \text{allDigits} \times 10^{\text{effectiveExponent}}$, where `allDigits` is the concatenation of `intSpan` followed by `fracSpan`.

4. **Zero & Negative-Zero Normalization:**
   - Scan `allDigits` for the first and last non-`'0'` digit (`firstNonZero`, `lastNonZero`).
   - If no non-`'0'` digit exists (covers `0`, `-0`, `0.0`, `-0.00`, `0e100`, `-0.0e-100`): emit exact canonical token **`0`** and return immediately.

5. **Value-Preserving Leading-Zero & Trailing-Zero Stripping (Performed BEFORE `.NET decimal` Bounds Checks!):**
   - `ReadOnlySpan<char> sigDigits = allDigits[firstNonZero..(lastNonZero + 1)]`:
     - **Leading zeros stripped (`firstNonZero` digits removed):** Does **NOT** change the exponent (leading zeros carry zero numerical weight).
     - **Trailing zeros stripped (`int trailingZeroCount = allDigits.Length - 1 - lastNonZero`):** Removing $k$ trailing zeros divides the integer significand by $10^k$, so the exact mathematical value is preserved by adding $k$ to the exponent:
       $$\text{normalizedExponent} = \text{effectiveExponent} + \text{trailingZeroCount}$$
   - **Worked Boundary Examples Proving Exact Equivalence:**
     - `10e-29`: `allDigits = "10"`, `fractionalDigitCount = 0`, `explicitExponent = -29` -> `effectiveExponent = -29`; strip `1` trailing zero -> `sigDigits = "1"`, `normalizedExponent = -29 + 1 = -28` == **`1e-28`** -> emits `"0.0000000000000000000000000001"`!
     - `0.0000000000000000000000000001000` (`31` fractional digits, `3` trailing zeros): `effectiveExponent = 0 - 31 = -31`; strip `28` leading zeros & `3` trailing zeros -> `sigDigits = "1"`, `normalizedExponent = -31 + 3 = -28` -> **representable in `.NET decimal`**, emits `"0.0000000000000000000000000001"`!
     - `100.00e-2`: `allDigits = "10000"`, `fractionalDigitCount = 2`, `explicitExponent = -2` -> `effectiveExponent = -4`; strip `4` trailing zeros -> `sigDigits = "1"`, `normalizedExponent = 0` -> emits `"1"`!

6. **Exact `.NET decimal` Domain Validation (Safe `UInt128` Arithmetic — Exact Iff Criterion):**
   - Constant: `UInt128 DecimalMaxMantissa = 79_228_162_514_264_337_593_543_950_335` ($2^{96} - 1$).
   - Let `int L = sigDigits.Length` (`>= 1`) and `long exp = normalizedExponent`.
   - **Case A (`exp < 0` — fractional):**
     - `long scale = -exp`.
     - If `scale > 28` (e.g., `1e-29`) -> **REJECT** (`AUDIT_JSON_NUMERIC_OUT_OF_RANGE`).
     - If `L > 29` -> **REJECT** (`AUDIT_JSON_NUMERIC_OUT_OF_RANGE`).
     - Accumulate `sigDigits` into `UInt128 mantissa` (`checked` digit-by-digit); if `mantissa > DecimalMaxMantissa` -> **REJECT** (`AUDIT_JSON_NUMERIC_OUT_OF_RANGE`).
   - **Case B (`exp >= 0` — integer):**
     - If `L + exp > 29` (e.g., `1e30`) -> **REJECT** (`AUDIT_JSON_NUMERIC_OUT_OF_RANGE`).
     - Accumulate `sigDigits` into `UInt128 intVal`, then multiply by `10` exactly `exp` times (`checked`); if `intVal > DecimalMaxMantissa` (e.g., `79228162514264337593543950336`) -> **REJECT** (`AUDIT_JSON_NUMERIC_OUT_OF_RANGE`).

7. **Canonical Plain Decimal Emission (Identical to CLR `decimal`):**
   - `exp >= 0`: `(isNegative ? "-" : "") + sigDigits + new string('0', (int)exp)`.
   - `exp < 0` (`int scale = (int)(-exp)`):
     - If `L <= scale`: `(isNegative ? "-" : "") + "0." + new string('0', scale - L) + sigDigits`.
     - Else: `(isNegative ? "-" : "") + sigDigits[..(L - scale)] + "." + sigDigits[(L - scale)..]`.
   - Write via `Utf8JsonWriter.WriteRawValue(canonicalToken, skipInputValidation: false)`.

#### 4.1.3 Audited Company Settings & Follow-On Contracts (`P10.1a`, `P10.1b`, `P10.1c`)
Preserved intact from Revision 3: `CompanySettingsService` (`PO-2` atomic `company_settings` + `audit_logs` + approved `DEC-P10-04` redaction + privacy-safe logging), `FinancialYearService` (`FY-001..002`, `FinancialYearActivitySummaryRecord` across 7 tables, `FinancialYearStatus.Open` / `Locked` only, `ReopenAsync` transitions `Locked -> Open` + `Operation = "Reopen"` audit row), and `DocumentSeriesService` (`UQ-P93B3-02`, wraps all 6 lifecycle methods + transactional `IUnitOfWork` allocation overloads).

---

## 5. Correction 4 — Recounted & Internally Consistent Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

### 5.1 Proposed Exact File Allowlist for Recommended First Milestone (`P10.1a` — `8` Files: `2` Modified + `6` New)
| # | Action | File Path | Justification |
|---|---|---|---|
| 1 | Modify | `src/LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs` | Register `TimeProvider.System` & `ICompanySettingsService`; verify in `VerifySmokeTestComposition` *(conditional on `DEC-P10-01` Option A)* |
| 2 | Modify | `tests/LedgerDesk.Desktop.Tests/Composition/CompositionRootAndLoggingTests.cs` | Verify `TimeProvider` and `ICompanySettingsService` DI resolution under `ValidateScopes = true, ValidateOnBuild = true` with `IUnitOfWork` null |
| 3 | New | `src/LedgerDesk.Application/Abstractions/ApplicationExceptions.cs` | Sanitized Application exception hierarchy (`ApplicationServiceException` + 4 subtypes) |
| 4 | New | `src/LedgerDesk.Application/Services/AuditPayloadSerializer.cs` | Recursive `Ordinal` canonical UTF-8 JSON serializer + unified `decimal`/`JsonElement` numeric normalizer (§4.1.2) |
| 5 | New | `src/LedgerDesk.Application/Services/CompanySettingRedactionPolicy.cs` | Unambiguous redaction/classification policy implementing approved `DEC-P10-04` |
| 6 | New | `src/LedgerDesk.Application/Abstractions/Services/ICompanySettingsService.cs` | Service contract + immutable request/result records |
| 7 | New | `src/LedgerDesk.Application/Services/CompanySettingsService.cs` | Typed validation, atomic `company_settings` + `audit_logs`, pre-serialization redaction |
| 8 | New | `tests/LedgerDesk.Integration.Tests/Application/CompanySettingsServiceTests.cs` | Full integration & canonical numeric/JSON/redaction/privacy/rollback tests |

### 5.2 Projected Allowlists for Follow-On Governance Milestones (Recounted & Verified)

- **`P10.1b` — Financial-Year Governance (`7` files: `4` Modified + `3` New):**
  - *Modified (`4`):* `IFinancialYearRepository.cs`, `FinancialYearRepository.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`.
  - *New (`3`):* `IFinancialYearService.cs`, `FinancialYearService.cs`, `FinancialYearServiceTests.cs`.
- **`P10.1c` — Document-Series Governance (`5` files under `DEC-P10-06` Option A: `2` Modified + `3` New):**
  - *Modified (`2`):* `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`.
  - *New (`3`):* `IDocumentSeriesService.cs`, `DocumentSeriesService.cs`, `DocumentSeriesServiceTests.cs`.

#### Complete Recounted `P10.1d` — Company Provisioning Foundation Allowlist

##### Base `P10.1d` Files (`DEC-P10-07` Option B — Registry v1 Unchanged): Exact **`11` Files (`5` Modified + `6` New)**
| # | Action | File Path | Why Required |
|---|---|---|---|
| 1 | Modify | `src/LedgerDesk.Application/Abstractions/ICompanyRegistryRepository.cs` | Add Registry CRUD contracts (`DEC-P10-02` Option A) |
| 2 | Modify | `src/LedgerDesk.DataAccess/Repositories/CompanyRegistryRepository.cs` | Implement Registry CRUD via `SqliteUnitOfWorkFactory` + `DapperRepositoryHelper` |
| 3 | Modify | `src/LedgerDesk.DataAccess/Repositories/DapperRepositoryHelper.cs` | Add `DatabaseKind.Registry` UoW & locked RO execution helpers (currently Company-only at `L32`) |
| 4 | Modify | `src/LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs` | Register `ICompanyProvisioningService`; verify in `VerifySmokeTestComposition` |
| 5 | Modify | `tests/LedgerDesk.Desktop.Tests/Composition/CompositionRootAndLoggingTests.cs` | Verify `ICompanyProvisioningService` DI resolution |
| 6 | New | `src/LedgerDesk.Application/Services/CompanyIdValidator.cs` | Pure canonical RFC 4122 lowercase UUID v4 validator (preserves `ARCH-TEST-03`) |
| 7 | New | `src/LedgerDesk.Application/Services/SystemChartOfAccountsManifest.cs` | Immutable PO-approved system COA + default document-series manifest definitions |
| 8 | New | `src/LedgerDesk.Application/Abstractions/Services/ICompanyProvisioningService.cs` | Provisioning & repair service contracts |
| 9 | New | `src/LedgerDesk.Application/Services/SystemChartOfAccountsSeeder.cs` | Deterministic COA seeder |
| 10 | New | `src/LedgerDesk.Application/Services/CompanyProvisioningService.cs` | Crash-safe provisioning, abandoned-lock recovery, and `S0`/`S1`/`S2` verification orchestrator |
| 11 | New | `tests/LedgerDesk.Integration.Tests/Application/CompanyProvisioningServiceTests.cs` | Provisioning, crash injection, abandoned-lock recovery, seed verification, bypass & deactivation safety tests |

##### Additional Core Schema, Migration & Enum Files Under `DEC-P10-07` Option A: Exact **`+8` Files (`6` Modified + `2` New)**
*(Total under `DEC-P10-07` Option A + Insert Path 2B = **`19` files**: `11` Modified + `8` New)*

| # | Action | File Path | Why Required |
|---|---|---|---|
| 12 | Modify | `docs/database/registry-schema.sql` | Cumulative v2 Registry schema (`provisioning_state`, `provisioning_manifest_sha256`, triggers) |
| 13 | New | `src/LedgerDesk.Persistence/Migrations/Scripts/Registry/0002_CompanyProvisioningState.sql` | Additive Registry Migration `0002` script |
| 14 | Modify | `src/LedgerDesk.Persistence/Migrations/MigrationScriptDefinition.cs` | Register Registry `0002` contiguously in `LoadBuiltInManifest(DatabaseKind.Registry)` |
| 15 | New | `src/LedgerDesk.Application/Abstractions/CompanyProvisioningState.cs` | Define `CompanyProvisioningState` (`Provisioning = 0`, `Ready = 1`) in Application abstractions (matching `DEC-P94-01`) |
| 16 | Modify | `src/LedgerDesk.Persistence/Mapping/SqlEnumCodec.cs` | Register `CompanyProvisioningState` (`"Provisioning"`, `"Ready"`) |
| 17 | Modify | `src/LedgerDesk.DataAccess/TypeHandlers/DapperTypeHandlerRegistrar.cs` | Register `SqlEnumTypeHandler<CompanyProvisioningState>` |
| 18 | Modify | `tests/LedgerDesk.Integration.Tests/Persistence/DapperTypeHandlersAndEnumCodecTests.cs` | Update Registry `CHECK IN` drift guard from `60/60` to `61/61` (`58` company + `3` registry) |
| 19 | Modify | `tests/LedgerDesk.Integration.Tests/Persistence/SqliteMigrationRunnerTests.cs` | Verify frozen `0001`, Registry `0001 -> 0002` upgrade, existing-row preservation, triggers, and cumulative equivalence vs `registry-schema.sql` |

##### Additional Existing Test-Fixture Files ONLY If Insert-Enforcement **Path 2A** Is Approved: Exact **`+4` Modified Files**
*(Total under `DEC-P10-07` Option A + Insert Path 2A = **`23` files**: `15` Modified + `8` New)*

| # | Action | File Path | Why Required |
|---|---|---|---|
| 20 | Modify | `tests/LedgerDesk.Integration.Tests/Persistence/PersistenceFoundationTests.cs` | Update `12` raw test `INSERT INTO companies` fixtures to `Provisioning -> Ready` setup |
| 21 | Modify | `tests/LedgerDesk.Integration.Tests/Persistence/DatabaseSchemaTriggersIntegrationTests.cs` | Update `3` raw test `INSERT INTO companies` fixtures + add direct-`Ready`-bypass rejection test |
| 22 | Modify | `tests/LedgerDesk.Integration.Tests/Persistence/WorkspaceBackupAndRestoreTests.cs` | Update `1` raw test `INSERT INTO companies` fixture (`L1091`) |
| 23 | Modify | `tests/LedgerDesk.Desktop.Tests/Composition/DesktopStartupAndSmokeTestTests.cs` | Update `2` raw test `INSERT INTO companies` fixtures (`L1093`, `L1389`) + Case D Registry `0001 -> 0002` startup test |

---

## 6. Product Owner Decisions (ALL 8 EXPLICITLY OPEN / NOT APPROVED)

All eight decisions from Revision 3 remain **OPEN / NOT APPROVED**:

1. **`DEC-P10-01` (OPEN):** Governance milestone split, sequential execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d` Option A recommended; Provisioning-first Option B; deferred DI Option C).
2. **`DEC-P10-02` (OPEN):** Extend `ICompanyRegistryRepository` with Registry CRUD (Option A recommended) vs. separate `ICompanyRegistryWriteRepository` (Option B).
3. **`DEC-P10-03` (OPEN):** Wire `LedgerDesk.Calculations` engines via zero-package `ApplicationCalculationEngines` facade (Option A recommended) vs. DI abstractions package in `Application` (Option B) vs. direct Desktop reference (Option C).
4. **`DEC-P10-04` (OPEN):** Unambiguous `company_settings` audit redaction policy — fail-closed default-redact + safe-key allowlist + mandatory denylist override + `IsSensitive` flag (Option A recommended) vs. unconditional redaction (Option B) vs. fail-open default-allow + denylist (Option C). *(Universal invariant: zero raw `SettingValue` in exceptions, `Exception.Data`, or logs.)*
5. **`DEC-P10-05` (OPEN):** Financial-year lock behavior with unposted `Draft`/`Validated` documents — fail-closed block (Option A recommended) vs. allow lock with Application draft guards (Option B).
6. **`DEC-P10-06` (OPEN):** `document_series` locked-FY enforcement — `DocumentSeriesService` only (Option A recommended) vs. adding Company Migration `0003` SQLite triggers (Option B).
7. **`DEC-P10-07` (OPEN):** Incomplete company provisioning representation & durable `S1` manifest commitment — Proposed Registry Migration `0002` adding `companies.provisioning_state` (`'Provisioning'`, `'Ready'`) + `provisioning_manifest_sha256` with **Insert Path 2A** (full DB bypass guard, `23` files) or **Insert Path 2B** (partial DB guard + Application enforcement, `19` files) (Option A recommended, §2.3.3 & §2.4) vs. Registry v1 unchanged with operator-confirmed repair (Option B, `11` files) vs. `workspace_operations_log` `'Provision'` expansion (Option C).
8. **`DEC-P10-08` (OPEN):** `document_series` lifecycle audit logging — audit all 6 administrative lifecycle mutations, not per-document allocation (Option A recommended) vs. high-impact mutations only (Option B) vs. none (Option C).

---

## 7. Detailed Verification & Test Strategy

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `7 / 7` `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1. Canonical Numeric & Audit JSON Serialization** | `P10.1a` | **(1)** `1.0m` vs `1.00m` (`1`); **(2)** Multi-scale decimals (`12.3m`/`12.30m`/`12.3000m`, `0.050m`/`0.050000m`); **(3)** Positive & negative zero (`0m`, `-0m`, `0.0m`, `-0.00m`, `0L`, JSON `0`, `-0`, `-0.0e5` -> `0`); **(4)** Integer-valued decimals vs integers (`42m`/`42.00m`/`42`/`42L`/`42UL` -> `42`); **(5)** Equivalent JSON numeric tokens (`100`/`100.0`/`1e2`/`1.00e+2`/`1000e-1`; `0.015`/`1.5e-2`/`1.500e-2`; **`10e-29` == `1e-28`**; **long-scale trailing-zero token `0.0000000000000000000000000001000` == `1e-28`**); **(6)** Equivalent numeric tokens inside deeply nested JSON objects (`3+` levels) and arrays (element order preserved, nested object keys `Ordinal`-sorted); **(7)** Multi-culture invariance (`en-US`, `de-DE`, `fr-FR`, `tr-TR`); **(8)** Boundary values (`decimal.MinValue`, `decimal.MaxValue`, `+/-1e-28`) AND fail-closed rejection of **extremely large positive/negative exponents** (`1e1001`, `1e-1001`, `1e9999999999999999999999`, `1e-9999999999999999999999`, `0e9999999999999999`), out-of-range tokens (`1e30`, `1e-29`, `79228162514264337593543950336`), invalid tokens, `float`/`double` (`NaN`, `+/-Infinity`, finite), duplicate JSON keys, unsupported CLR types, and depth `> 32` — with zero raw sensitive values in exceptions, `Exception.Data`, or logs. |
| **2. Audit Atomicity & Redaction (`PO-2`)** | `P10.1a` | All 4 `CompanySettingValueType` validations; atomic `company_settings` + `audit_logs` on `Create`/`Update`/`Delete`; rollback -> zero `audit_logs`; approved `DEC-P10-04` redaction + zero-overlap allowlist/denylist check + negative exception/`Exception.Data`/`ILogger` privacy assertions. |
| **3. Financial-Year Governance (`FY-001..002`)** | `P10.1b` | Overlap rejection; `FinancialYearStatus.Locked` metadata immutability; date-range-shrink rejection across all 7 FY-scoped tables; `LockAsync` (`Open -> Locked`, non-null `LockDate`), `ReopenAsync` (`Locked -> Open`, `LockDate = null`, `Operation = "Reopen"` audit row); mandatory `Reason`/`OperatorId`; unposted-draft lock blocking (`DEC-P10-05`); rollback -> zero `audit_logs`. |
| **4. Document-Series Governance & Concurrency** | `P10.1c` | Reject all 6 lifecycle mutations + transactional `AllocateNextNumberAsync` / `AllocateNextDefaultNumberAsync` when owning FY is `FinancialYearStatus.Locked`; allow when owning FY is `FinancialYearStatus.Open` (including after `ReopenAsync`); concurrent allocation serialization; `Never` cross-FY continuity; convention test blocking direct `IDocumentSeriesRepository` injection in posting services. |
| **5. Durable `S1` Manifest, Exhaustive `S0`/`S1`/`S2` & Crash Recovery** | `P10.1d` | Verify `S0` across all 30 tables (1 row in ANY of the 24 Category 3 tables triggers `S2`); verify `S1` via `provisioning_manifest_sha256` on BOTH normal caller retry AND post-restart recovery without the original caller request (proving zero PII in `registry.db` or logs); verify P0/P1/P2 without caller request remains safely `(Provisioning, 0)` without fabricating values; verify conflicting retry parameters fail closed (`PROVISIONING_REQUEST_MISMATCH`); verify single-field drift in any of the 23 `company_profile` columns, 11 `accounts` columns, 9 `financial_years` columns, 12 `document_series` columns (x10), or 9 `audit_logs` columns triggers `S2` fail-closed with zero deletion/overwrite. |
| **6. Registry Migration `0002`, Insert-Bypass & Transition Enforcement** | `P10.1d` | Frozen `0001` SHA-256 preserved; `0001 -> 0002` upgrade preserves active & intentionally deactivated (`is_active = 0`) rows as `Ready`; `61/61` enum drift guard; **direct SQL `INSERT` tests** (invalid `Provisioning` with `is_active = 1` or non-null `last_opened_at` or null hash rejected; direct `Ready` insert outside active `TargetReplaced` restore rejected under Path 2A, permitted during P9.4 restore); **invalid transition tests** (`Ready -> Provisioning` rejected; activating while `Provisioning` rejected; mutating `provisioning_manifest_sha256` while `Provisioning` rejected); **workflow-bypass tests** proving Application/repository APIs cannot skip `Provisioning -> Ready`; intentional deactivation preserved; rooted-keeper abandoned-mutex recovery + P9.5 startup Case D pending-migration test. |
| **7. Cross-Company Isolation, Desktop DI & Phase 9 Regression** | Every milestone | Company A vs Company B isolation; `CompositionRootAndLoggingTests` (`ValidateScopes = true, ValidateOnBuild = true`, `IUnitOfWork` null, uninitialized workspace never auto-creates `registry.db`, synchronous `Dispose()`); full `dotnet test LedgerDesk.sln -c Debug` (`>= 539` passed, `0` failed, `7/7` architecture tests). |

---

## 8. Unresolved Questions & Compliance Gate

1. **Product Owner Decisions `DEC-P10-01`..`DEC-P10-08`:** All eight remain **OPEN / NOT APPROVED** (including **Path 2A vs. Path 2B** insert-bypass enforcement preference if `DEC-P10-07` Option A is approved).
2. **Initial Safe-Key Allowlist (`P10.1a`, if `DEC-P10-04` Option A selected):** Empty initial allowlist vs. specific starter list of benign keys.
3. **Authoritative `SystemChartOfAccountsManifest` & Default Document-Series Prefixes (`P10.1d`):** Exact canonical `account_code` strings, `account_sub_type` literals, parent hierarchy, manifest version identifier, and whether the 10 default `document_series` rows retain verified schema default `prefix = ""` or PO-specified prefixes.
4. **Statutory Compliance Gate (`TAX-GATE-01`):** Remains **EXPLICITLY OPEN**, strictly outside Phase 10 scope, and mandatory prior to any production release.

---

## 9. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- **Schema / Migration Authorization:** **NOT GRANTED.** Registry Migration `0002` (§2.4) is strictly a proposed `P10.1d` design pending Product Owner approval of `DEC-P10-07` and separate explicit written authorization.
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revision 0, Revision 1, Revision 2, Revision 3, and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- No implementation may begin until independent review completes, the Product Owner resolves the open decisions, and explicit written authorization is granted.

