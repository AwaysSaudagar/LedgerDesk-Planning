# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 5)

**Document ID:** `PREFLIGHT-P10-REV5`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Implementation & Migration Authorization:** **NOT GRANTED** *(All proposed schema, migration, and implementation items require separate explicit Product Owner approval and written authorization.)*
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`):** **ALL EXPLICITLY OPEN / NOT APPROVED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Historical Preservation, Verified Baselines & Revision History

### 1.1 Preservation Statement
- [Phase10-ReadOnly-Preflight-Plan-Rev0.md](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Phase10-ReadOnly-Preflight-Plan-Rev1.md](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Phase10-ReadOnly-Preflight-Plan-Rev2.md](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), [Phase10-ReadOnly-Preflight-Plan-Rev3.md](./Phase10-ReadOnly-Preflight-Plan-Rev3.md), and [Phase10-ReadOnly-Preflight-Plan-Rev4.md](./Phase10-ReadOnly-Preflight-Plan-Rev4.md) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 5 document supersedes Revision 4 solely as the active proposed planning specification resolving the three remaining independent-review findings.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `c09f8c38adf6d87b142051057e8ffc67e5648641` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev5.md`) |

### 1.3 Revision History (Changes from Revision 4 to Revision 5)
| Correction | Revision 4 Finding Addressed | Resolution in Revision 5 |
|---|---|---|
| **Correction 1 — Provisioning Manifest Commitment Security** | Revision 4 described unkeyed `provisioning_manifest_sha256` as a "privacy-safe" guarantee without analyzing offline guessing of predictable PII/profile fields, authenticating origin, or evaluating HMAC key-management / backup portability vs. storing no commitment. | Added an explicit **Threat Model** separating **integrity**, **authenticity**, and **confidentiality**; evaluated **Commitment Option 1 (Unkeyed SHA-256, strictly integrity-only & cleared to `NULL` on `Ready`)**, **Option 2 (HMAC-SHA-256 across all 9 key-management/DPAPI/backup dimensions)**, and **Option 3 (No Durable Commitment — caller retry or operator-confirmed P3 inspection)**; removed every over-claim of privacy/confidentiality for unkeyed SHA-256; surfaced **`DEC-P10-07.2` (OPEN)** (§2.3.4, §6). |
| **Correction 2 — Honest SQLite Lifecycle Enforcement & Direct SQL `Provisioning -> Ready` Bypass** | Revision 4 labeled Path 2A "Full SQLite-Enforced Lifecycle", even though direct SQL (`UPDATE companies SET provisioning_state = 'Ready', is_active = 1`) can bypass `company.db` `S1` verification because a `registry.db` trigger cannot verify a separate company database. | Separated guarantees honestly into **(1) SQLite-enforced invariants**, **(2) Application/repository-enforced workflow requirements**, and **(3) Cross-database verification requirements**; documented the exact permitted state-transition table; analyzed the direct SQL `Provisioning -> Ready` bypass explicitly (declaring direct DB modification outside the supported trust boundary); removed the "Full SQLite Enforcement" label from Path 2A; surfaced **`DEC-P10-07.3` (OPEN)**; added all **10 required direct SQL & workflow tests** (§2.4.2–§2.4.4, §7). |
| **Correction 3 — Complete Manifest Reconstruction & 20-Case Recovery Test Matrix** | Revision 4 did not specify field-by-field reconstruction for every committed field (including full COA account definitions & parent codes, all 10 document-series definitions, audit metadata, Unicode normalization, null-vs-empty rules, and canonical array ordering). | Specified the complete **Field-by-Field Reconstruction Inventory** across all 6 manifest sections (Company Profile `20` fields, Initial FY `3` fields, System COA definitions & parent-code resolution, all `10` Document Series definitions, Initial Audit record, and Provisioning Identity), added explicit **Reconstruction Completeness Rules** (including Unicode NFC, strict null-vs-empty, canonical array sorting, manifest version checks, fail-closed `S2`), and specified all **20 required positive & negative recovery tests** (§2.3.5–§2.3.6, §7). |

---

## 2. Verified Architecture Facts, Security Analysis & Provisioning Contracts

### 2.1 Verified Application Facts (`C:\LedgerDesk_repo\LedgerDesk` @ `b2fba7a`)
All Revision 4 source-verified facts remain intact:
1. **`FinancialYearStatus` (`VoucherEnums.cs:135-139`, `SqlEnumCodec.cs:364-365`, `company-schema.sql:148`):** Strictly `Open = 0` (`"Open"`) and `Locked = 1` (`"Locked"`). `Reopened` is NOT an enum value or persisted status; `ReopenAsync` transitions `Locked -> Open`, clears `lock_date = NULL`, and appends `Operation = "Reopen"` to `audit_logs`.
2. **Enums & Drift Guard (`MasterDataEnums.cs`, `VoucherEnums.cs`, `WithholdingEnums.cs`, `SqlEnumCodec.cs`, `DapperTypeHandlersAndEnumCodecTests.cs`):** `CompanySettingValueType` (`4`), `DocumentSeriesType` (`10`), `DocumentSeriesResetPolicy` (`2`), `AccountClass` (`5`), `AccountNormalSide` (`2`), `WorkspaceOperationType` (`2`: `Backup`, `Restore`). `DapperTypeHandlersAndEnumCodecTests.cs:450-536` enforces `60/60` zero drift (`58` company + `2` registry).
3. **Registry Restore Journal & Sole Production `INSERT INTO companies` (`registry-schema.sql:154-228`, `WorkspaceOperationsJournal.cs:817-885`):**
   - `uq_workspace_ops_single_active_per_company` allows at most ONE non-terminal Backup/Restore operation per `target_company_id`.
   - `trg_workspace_ops_transition_guard` enforces strict Restore transitions (`Staged -> Quiesced -> LiveBackedUp -> TargetReplaced -> RegistryCommitted -> Completed`) and freezes terminal states (`Completed`, `RolledBack`, `Failed`, `ManualRecoveryRequired`).
   - `WorkspaceOperationsJournal.CommitRegistryRestoreAsync` (`L825`) is the sole production `INSERT INTO companies`, executing inside `BEGIN IMMEDIATE` while the active `'Restore'` row for `target_company_id = NEW.company_id` is in state `'TargetReplaced'`, immediately before updating that row to `'RegistryCommitted'`.
   - Four existing Phase 9 test files run raw test `INSERT INTO companies` on `registry-schema.sql`: `PersistenceFoundationTests.cs` (`12` sites), `DatabaseSchemaTriggersIntegrationTests.cs` (`3` sites), `WorkspaceBackupAndRestoreTests.cs:1091`, and `DesktopStartupAndSmokeTestTests.cs:1093,1389`.
4. **Migration, Startup & Runtime Boundaries (`MigrationScriptDefinition.cs`, `SqliteMigrationRunner.cs`, `DesktopStartupCoordinator.cs`, `WorkspaceRecoveryService.cs`, `SqliteUnitOfWorkFactory.cs`, `DapperRepositoryHelper.cs`):**
   - `0001_InitialRegistrySchema.sql` and `0001_InitialCompanySchema.sql` are frozen.
   - `DesktopStartupCoordinator` (Case D, `L131-162`) runs mandatory `RecoverWorkspaceAsync(startupLock)` strictly before `MigrateRegistryAsync(startupLock)` and never auto-creates `registry.db` on fresh workspaces (`DEC-P95-02`).
   - `DapperRepositoryHelper` currently accepts `DatabaseKind.Company` only (`L32`).
   - `LedgerDesk.Application` targets `net10.0` (built-in `System.TimeProvider`, `System.UInt128`, `System.Text.Json`, `System.Text.Encodings.Web`, `System.Buffers`, `System.Security.Cryptography.SHA256`, `String.Normalize(NormalizationForm.FormC)`; zero extra packages).

---

### 2.2 Provisioning Recovery vs. Intentional Deactivation (`DEC-P10-07` — Preserved, OPEN)
- `registry.db` and `Companies/<uuid>/company.db` are separate SQLite files with independent WAL logs and cannot share one atomic SQLite transaction (`ATTACH DATABASE` prohibited).
- Neither `companies.is_active = 0` nor an explicit caller-supplied `companyId` proves incomplete provisioning; automatic recovery MUST NEVER treat `is_active = 0` as incomplete provisioning.
- **`DEC-P10-07` top-level options (all OPEN):**
  - **Option A *(Recommended)*:** Proposed Registry Migration `0002` adds `companies.provisioning_state` (`'Provisioning'`, `'Ready'`) separating provisioning lifecycle from business deactivation (`is_active`), paired with sub-decisions **`DEC-P10-07.2`** (Commitment strategy) and **`DEC-P10-07.3`** (Insert-guard Path 2A vs. 2B).
  - **Option B:** Registry v1 unchanged (`is_active = 0`) with zero automatic repair of inactive rows and strict multi-guard operator-confirmed repair for P3 (`last_opened_at IS NULL`, `S1` structural match, zero Category 3 rows, zero `CompanyDeactivated` audit rows, explicit confirmation + `Reason`/`OperatorId`).
  - **Option C *(Not Recommended)*:** Registry Migration `0002` extends `workspace_operations_log` with `operation_type = 'Provision'` (high blast radius into P9.4/P9.5 recovery and `ManualRecoveryRequired` startup-block risk).

---

### 2.3 Exhaustive 30-Table `S0`/`S1`/`S2` Inventory, Commitment Security (Correction 1) & Complete Manifest Reconstruction (Correction 3)

#### 2.3.1 Exhaustive 30-Table Inventory (`docs/database/company-schema.sql`, Preserved from Rev 3/4)
- **Category 1 (`1` table — Schema Metadata):** `schema_migrations` — validated contiguous `[1..LatestVersion]` (`v2`).
- **Category 2 (`5` tables — Initial Seed Tables):** `company_profile`, `accounts`, `financial_years`, `document_series`, `audit_logs` — ALL `5` empty (`COUNT(*) = 0`) in **`S0`**; ALL `5` verified field-by-field in **`S1`** inside ONE atomic `BEGIN IMMEDIATE` transaction (`compUow`) anchored to a single UTC timestamp `seedUtc`.
- **Category 3 (`24` tables — MUST Have `COUNT(*) = 0` in BOTH `S0` and `S1`):**
  - *Config (`1`):* `company_settings`
  - *Master Data (`8`):* `parties`, `units`, `item_categories`, `tax_rates`, `withholding_tax_rules`, `items`, `item_unit_conversions`, `expense_categories`
  - *Transactional & Sub-Ledger (`15`):* `vouchers`, `voucher_lines`, `voucher_charges`, `voucher_tax_breakups`, `payments`, `payment_allocations`, `stock_movements`, `stock_lots`, `stock_lot_allocations`, `journal_entries`, `journal_lines`, `withholding_events`, `bank_transfers`, `stock_adjustments`, `stock_adjustment_lines`

#### 2.3.2 Exact 5-Group Seed Invariants (Preserved from Rev 3/4)
1. `company_profile`: `1` row (`profile_id = 1`), all `23` persisted columns verified, `updated_at == created_at == seedUtc`.
2. System `accounts`: exact `SystemChartOfAccountsManifest.Count` rows, all `11` columns verified against PO-approved manifest (mandatory `P10.1d` preflight deliverable; zero invented codes), `is_system = true`, `is_active = true`, `created_at == updated_at == seedUtc`.
3. Initial `financial_years`: `1` row, all `9` columns verified, `status = FinancialYearStatus.Open`, `lock_date = null`, `is_default = true`, `start_date < end_date`, `created_at == updated_at == seedUtc`.
4. Ten default `document_series`: `10` rows (all `10` `DocumentSeriesType` values), all `12` columns verified, bound to `initialFy.FinancialYearId`, verified schema defaults (`prefix = ""` unless PO approves explicit prefix manifest in `P10.1d`, `next_number = 1L`, `padding_length = 4`, `reset_policy = DocumentSeriesResetPolicy.PerFinancialYear`, `is_default = true`, `is_active = true`, `allocated_count = 0L`, `created_at == updated_at == seedUtc`).
5. Initial `audit_logs`: `1` total row, all `9` columns verified, `entity_type = "CompanyProvisioning"`, `entity_id = companyId`, `operation = "ProvisionSeeded"`, `occurred_at == seedUtc`, strictly SQL `NULL` `previous_state_json`, canonical `new_state_json` (zero PII/PAN/GSTIN/TAN/secrets), non-empty `reason` and `operator_id`.

---

#### 2.3.4 Correction 1 — Provisioning Manifest Commitment Threat Model & Alternatives (`DEC-P10-07.2` — OPEN)

##### A. Explicit Threat Model & Distinction Between Integrity, Authenticity & Confidentiality
LedgerDesk v1 is an **offline, single-machine Windows desktop application** storing unencrypted SQLite files (`registry.db` and `Companies/<uuid>/company.db`) inside one `<WorkspaceRoot>` protected by OS user ACLs and disk encryption (ADR-002):

| Security Property | Definition | Provided by Unkeyed SHA-256? | Provided by HMAC-SHA-256? | Provided by No Commitment? |
|---|---|---|---|---|
| **Accidental-Mismatch Integrity** | Detects accidental crash drift, partial/corrupted seeding, or mismatched caller retry parameters | **Yes** | **Yes** (while key is available) | Only when original caller request is supplied |
| **Authenticity / Tamper Resistance** | Proves a commitment was generated by the legitimate application rather than forged by a local attacker | **No** (anyone with write access to `registry.db` can recompute SHA-256) | Only if attacker lacks access to the secret key (NOT on full user/machine compromise) | **N/A** |
| **Confidentiality / Offline-Guessing Resistance** | Prevents an attacker with `registry.db` from testing guessed PII/profile values offline | **NO** — predictable fields (company name, FY dates, state code, candidate PAN/GSTIN) CAN be guessed offline against an unkeyed hash! | **Yes** against a `registry.db`-only leak where the secret key did not leak | **Yes** (no digest of PII exists in `registry.db`) |

**Concrete Threat Scenarios:**
1. **Attacker obtains `registry.db` alone (without `company.db`):** Can read `company_id`, `company_name`, `database_path`, timestamps, `is_active`, and `provisioning_state`. If an unkeyed SHA-256 of the provisioning manifest is persisted in `registry.db`, offline guessing of low-entropy or partially known fields (e.g., confirming a hypothesized PAN/GSTIN/TAN) is **realistic**.
2. **Attacker obtains `company.db` as well (full workspace copy / local disk compromise):** All `company_profile` PII (`pan`, `gstin`, `tan`, address, trade name) and accounting records are already readable directly in plaintext SQLite `company.db`.
3. **Attacker inspects application binaries/configuration:** Canonicalization rules, manifest schema, and compiled COA/series manifests are public (Kerckhoffs's principle — zero security from obscurity).
4. **Attacker has write access to `registry.db`:** Can alter rows, recompute any unkeyed hash, or run direct SQL bypassing application workflows. **Local write access to SQLite files is outside LedgerDesk's adversarial trust boundary.**
5. **Intended purpose of any provisioning commitment:** Strictly **non-adversarial consistency & crash-mismatch detection** (NOT confidentiality, NOT encryption, NOT adversarial tamper prevention).

##### B. Evaluation of Commitment Alternatives (`DEC-P10-07.2` — ALL OPEN)

- **Commitment Option 1 — Unkeyed SHA-256 (`provisioning_manifest_sha256`), Explicitly Classified as Integrity-Only & Cleared to `NULL` Upon Transition to `Ready`:**
  - *What it proves:* Byte-for-byte deterministic equivalence between the pre-crash canonical manifest and either (a) a retry request or (b) the reconstructed `company.db` seed state at P3.
  - *What it does NOT prove:* **Does NOT provide confidentiality**, **does NOT protect against offline guessing** while persisted, and **does NOT authenticate** the provisioning requester.
  - *Mitigation of residual exposure:* Atomically clear `provisioning_manifest_sha256 = NULL` when `provisioning_state` transitions `'Provisioning' -> 'Ready'` so steady-state `registry.db` retains **zero** manifest digests after normal provisioning completes (exposure window exists only during an in-flight or crashed `Provisioning` row).
  - *Key lifecycle & backup portability:* Zero secret keys; 100% portable across backups, restores, and cross-machine migrations; if commitment is `NULL`/missing on a `Provisioning` row, fail closed (`S2` — never activate).

- **Commitment Option 2 — HMAC-SHA-256 (Keyed MAC) *(Evaluated & NOT Recommended for Offline Single-Machine v1)*:**
  - *Secret-key generation:* 256-bit CSPRNG key (`RandomNumberGenerator.Fill`).
  - *Windows key storage & access restrictions:* Windows DPAPI (`ProtectedData`, `CurrentUser` or `LocalMachine`) or Credential Manager — protects against a standalone `registry.db` file leak, **but** any malware/attacker running under the same Windows user account can still unprotect the key AND read `company.db` directly.
  - *Backup, restore & cross-machine portability (Critical Failure Mode):* DPAPI keys are bound to the originating Windows user profile/machine SID. Restoring a workspace onto a different Windows machine or fresh OS install renders the key **inaccessible** (stranding any interrupted `Provisioning` row unless operator fallback exists). Bundling the HMAC key inside a backup archive eliminates its separation from `registry.db`.
  - *Key rotation, versioning & multi-workspace:* Requires storing a `key_version` alongside the MAC, managing per-workspace vs. machine-wide key stores, and defining missing/corrupt-key fallback (which still requires operator-assisted recovery!).
  - *Verdict:* Introduces fragile key-management and cross-machine restore failure modes disproportionate to the single-machine offline threat model.

- **Commitment Option 3 — No Durable Commitment (`provisioning_state` Only — Zero Manifest Digest Stored in `registry.db`) *(Recommended When Minimizing Registry Exposure Is Prioritized)*:**
  - *Design:* Proposed Registry Migration `0002` adds **only** `provisioning_state` (`'Provisioning'`, `'Ready'`) — **zero** hash/MAC column in `registry.db`.
  - *Normal retry (caller supplies original request):* Compares all 5 persisted seed groups directly against the caller's request (`S0`/`S1`/`S2` 100% exact).
  - *Post-restart P3 recovery (original caller request unavailable):* Independently verifies all Category 1 invariants (`schema_migrations` v2, all `24` Category 3 tables empty, exact `SystemChartOfAccountsManifest`, exact `10` `DocumentSeriesType` defaults, `company_profile.company_name == registry.companies.company_name`, `updated_at == created_at`, exact `ProvisionSeeded` `audit_logs` canonical `new_state_json`), and **requires explicit operator confirmation** (presenting the persisted profile/FY summary read from `company.db`) rather than unattended activation.
  - *What it proves / trade-off:* Completely eliminates any guessable digest in `registry.db` and eliminates all key-management complexity; trades away unattended post-restart P3 verification of caller-supplied `company_profile` fields when the original request is absent.

##### C. Recommendation (`DEC-P10-07.2` — OPEN)
- **Recommended for LedgerDesk's offline single-machine architecture:** **Commitment Option 3 (No Durable Commitment — `provisioning_state` only, caller-request retry or operator-confirmed P3 inspection)** as the cleanest, zero-guessing-risk, zero-key-management design; **OR Commitment Option 1 (Unkeyed SHA-256 cleared to `NULL` on `Ready`, strictly labeled integrity-only — never privacy)** if the Product Owner specifically requires unattended deterministic P3 verification without operator confirmation.
- **Explicitly NOT recommended:** Commitment Option 2 (HMAC-SHA-256) due to DPAPI/cross-machine restore fragility and key-lifecycle complexity.
- **Sub-decision `DEC-P10-07.2` remains EXPLICITLY OPEN.**

---

#### 2.3.5 Correction 3 — Complete Field-by-Field Manifest Reconstruction Inventory
*(Applies whenever Commitment Option 1 is selected under `DEC-P10-07.2`, AND defines the exact canonical comparison model used during normal caller retries under ALL `DEC-P10-07` options!)*

| Section & Field | Original Input Source | Normalization Rule | Persisted DB Column / Compiled Source | Reconstruction Method | Null vs. Empty Rule | Canonical Representation | Reconstructible After Restart (at P3)? |
|---|---|---|---|---|---|---|---|
| **Provisioning Identity** | | | | | | | |
| `manifestFormatVersion` | Compiled constant (`1`) | Positive integer | Compiled constant (`1`) + `audit_logs.new_state_json` | Read & verify `== 1` | Non-null int | JSON integer `1` | Yes |
| `companyId` | Generated or caller UUID v4 | Lowercase 36-char RFC 4122 (`CompanyIdValidator`) | `registry.companies.company_id` & `audit_logs.entity_id` | Verify equality across both | Non-null non-empty | JSON string `"<uuid>"` | Yes |
| `companySchemaVersion` | `ISchemaMigrationRunner` latest (`2`) | Positive integer | `schema_migrations` max version (`2`) & `audit_logs.new_state_json` | Verify `InspectCompanySchemaAsync` == `2` | Non-null int | JSON integer `2` | Yes |
| **Company Profile (`20` value fields)** | | | | | | | |
| `companyName` | Caller required | Trim + NFC, non-empty | `company_profile.company_name` & `registry.companies.company_name` | Read & verify equality across both | Non-null non-empty | JSON string | Yes |
| `tradeName` | Caller optional | Trim + NFC; blank -> `null` | `company_profile.trade_name` | Read column directly | Nullable (`null` if blank, never `""`) | JSON string or `null` | Yes |
| `entityType` | Caller (`PartyEntityType`) | Valid defined enum | `company_profile.entity_type` | Parse via `SqlEnumCodec` | Non-null enum | Canonical SQL enum string | Yes |
| `priorFyTurnoverBand` | Caller (default `Unknown`) | Valid defined enum | `company_profile.prior_fy_turnover_band` | Parse via `SqlEnumCodec` | Non-null enum | Canonical SQL enum string | Yes |
| `addressLine1` | Caller optional (default `""`) | Trim + NFC; `null` -> `""` | `company_profile.address_line1` | Read column directly | Non-null (`""` when omitted, never `null`) | JSON string | Yes |
| `addressLine2` | Caller optional (default `""`) | Trim + NFC; `null` -> `""` | `company_profile.address_line2` | Read column directly | Non-null (`""` when omitted) | JSON string | Yes |
| `city` | Caller optional (default `""`) | Trim + NFC; `null` -> `""` | `company_profile.city` | Read column directly | Non-null (`""` when omitted) | JSON string | Yes |
| `postalCode` | Caller optional (default `""`) | Trim + NFC; `null` -> `""` | `company_profile.postal_code` | Read column directly | Non-null (`""` when omitted) | JSON string | Yes |
| `stateName` | Caller optional (default `""`) | Trim + NFC; `null` -> `""` | `company_profile.state_name` | Read column directly | Non-null (`""` when omitted) | JSON string | Yes |
| `stateCode` | Caller optional (default `""`) | Trim + NFC; `null` -> `""` | `company_profile.state_code` | Read column directly | Non-null (`""` when omitted) | JSON string | Yes |
| `countryCode` | Caller (default `"IN"`) | Trim + NFC, non-empty | `company_profile.country_code` | Read column directly | Non-null non-empty | JSON string | Yes |
| `gstRegistrationType` | Caller (`GstRegistrationType`) | Valid defined enum | `company_profile.gst_registration_type` | Parse via `SqlEnumCodec` | Non-null enum | Canonical SQL enum string | Yes |
| `aatoTier` | Caller (default `UpTo5Cr`) | Valid defined enum | `company_profile.aato_tier` | Parse via `SqlEnumCodec` | Non-null enum | Canonical SQL enum string | Yes |
| `gstin` | Caller optional | Trim + NFC; blank -> `null` | `company_profile.gstin` | Read column directly | Nullable (`null` if blank, never `""`) | JSON string or `null` | Yes |
| `pan` | Caller optional | Trim + NFC; blank -> `null` | `company_profile.pan` | Read column directly | Nullable (`null` if blank, never `""`) | JSON string or `null` | Yes |
| `tan` | Caller optional | Trim + NFC; blank -> `null` | `company_profile.tan` | Read column directly | Nullable (`null` if blank, never `""`) | JSON string or `null` | Yes |
| `defaultCurrencyCode` | Caller (default `"INR"`) | Trim + NFC, non-empty | `company_profile.default_currency_code` | Read column directly | Non-null non-empty | JSON string | Yes |
| `currencyDisplayScale` | Caller (default `2`, `0..4`) | Int range `0..4` | `company_profile.currency_display_scale` | Read column directly | Non-null int | JSON integer | Yes |
| `fyStartMonth` | Caller (default `4`, `1..12`) | Int range `1..12` | `company_profile.fy_start_month` | Read column directly | Non-null int | JSON integer | Yes |
| `invoiceDisplayJson` | Caller (default `"{}"`) | Canonical JSON via `AuditPayloadSerializer` (§4.1.2) | `company_profile.invoice_display_json` | Parse & re-canonicalize; reject non-canonical/invalid | Non-null JSON object string | Canonical JSON object | Yes |
| **Initial Financial Year (`3` value fields)** | | | | | | | |
| `label` | Caller required | Trim + NFC, non-empty | `financial_years.label` (sole row) | Read sole FY row; verify `Open`, `lock_date IS NULL`, `is_default = 1` | Non-null non-empty | JSON string | Yes |
| `startDate` | Caller required (`DateOnly`) | ISO `"yyyy-MM-dd"`, `< endDate` | `financial_years.start_date` | Read & verify valid `DateOnly` | Non-null date | JSON string `"yyyy-MM-dd"` | Yes |
| `endDate` | Caller required (`DateOnly`) | ISO `"yyyy-MM-dd"`, `> startDate` | `financial_years.end_date` | Read & verify valid `DateOnly` | Non-null date | JSON string `"yyyy-MM-dd"` | Yes |
| **System Chart of Accounts** | | | | | | | |
| `systemCoaManifestVersion` | Compiled `SystemChartOfAccountsManifest.Version` | Non-empty canonical version tag | `audit_logs.new_state_json` & compiled manifest | Read from `audit_logs.new_state_json` & verify `== compiled.Version` | Non-null non-empty | JSON string | Yes |
| `systemAccountCount` | `manifest.Accounts.Count` | Exact integer count | `COUNT(*)` on `accounts` | Verify exact count == `manifest.Count` | Non-null int | JSON integer | Yes |
| `systemAccounts[]` *(every account definition)* | Compiled `SystemChartOfAccountsManifest` | Sorted strictly by `accountCode` (`Ordinal`); NFC strings | All rows in `accounts` | Load all rows, map `parent_account_id -> parent.account_code` (or `null`), sort by `accountCode` (`Ordinal`), project `{ accountClass, accountCode, accountName, accountSubType, isActive, isSystem, normalSide, parentAccountCode }` | `parentAccountCode` nullable (`null` for root); all others non-null | Canonical JSON array of objects | Yes |
| **Document Series (`10` default definitions)** | | | | | | | |
| `defaultDocumentSeriesManifestVersion` | Compiled `DefaultDocumentSeriesManifest.Version` | Non-empty canonical version tag | `audit_logs.new_state_json` & compiled manifest | Read from `audit_logs.new_state_json` & verify `== compiled.Version` | Non-null non-empty | JSON string | Yes |
| `defaultDocumentSeriesCount` | `10` (`Enum.GetValues<DocumentSeriesType>().Length`) | Exact integer `10` | `COUNT(*)` on `document_series` | Verify exact count == `10` & all bound to `initialFy.FinancialYearId` | Non-null int | JSON integer `10` | Yes |
| `documentSeries[]` *(all 10 types)* | Verified schema defaults / PO-approved manifest | Sorted strictly by `documentType` (`Ordinal`); NFC `prefix` | All rows in `document_series` | Load all rows, sort by `documentType` (`Ordinal`), project `{ allocatedCount, documentType, isActive, isDefault, nextNumber, paddingLength, prefix, resetPolicy }` | `prefix` non-null (`""` default, never `null`); all others non-null | Canonical JSON array of 10 objects | Yes |
| **Initial Audit Record** | | | | | | | |
| `auditEntityType` | Constant `"CompanyProvisioning"` | Exact ordinal string | `audit_logs.entity_type` (sole row) | Verify sole row matches `"CompanyProvisioning"` | Non-null non-empty | JSON string | Yes |
| `auditEntityId` | `companyId` | Lowercase UUID v4 | `audit_logs.entity_id` | Verify `== companyId` | Non-null non-empty | JSON string | Yes |
| `auditOperation` | Constant `"ProvisionSeeded"` | Exact ordinal string | `audit_logs.operation` | Verify `== "ProvisionSeeded"` | Non-null non-empty | JSON string | Yes |
| `auditReason` | Caller (default `"InitialCompanyProvisioning"`) | Trim + NFC, non-empty | `audit_logs.reason` | Read sole row; reject null/blank | Non-null non-empty | JSON string | Yes |
| `auditOperatorId` | Caller required | Trim + NFC, non-empty | `audit_logs.operator_id` | Read sole row; reject null/blank | Non-null non-empty | JSON string | Yes |
| *(Excluded ephemeral timestamps)* | `seedUtc` (`TimeProvider.GetUtcNow()`) | UTC (`Offset == Zero`) | `created_at`/`updated_at`/`occurred_at` across all 5 seed tables | **Not hashed** (ephemeral per execution), **but verified** for exact equality (`created_at == updated_at == occurred_at == seedUtc`)! | Non-null UTC | Verified structurally | Yes |

*(Note: At **P0, P1, or P2** when `company.db` is absent or `S0` [empty], caller-supplied fields cannot be reconstructed from `company.db` — caller retry with the original request is required; values are never fabricated.)*

#### 2.3.6 Reconstruction Completeness & Fail-Closed Rules
1. **Exact field-set equality:** Reconstructed manifest object MUST contain the exact committed field set above — zero missing fields, zero extra fields.
2. **Duplicate / missing entry rejection:** Reject duplicate JSON keys (`AUDIT_JSON_DUPLICATE_PROPERTY`), duplicate `accountCode`, duplicate `documentType`, missing `DocumentSeriesType`, or missing manifest accounts.
3. **Enum, date & numeric normalization:** Enums strictly via `SqlEnumCodec` canonical names; `DateOnly` as `"yyyy-MM-dd"`; all JSON/numeric fields (`invoiceDisplayJson`, `newStateJson`) via `AuditPayloadSerializer` (§4.1.2).
4. **Unicode normalization policy:** Every caller-supplied text field is normalized with **`NormalizationForm.FormC` (NFC)** (and rejected if containing NUL `\0` or invalid UTF-16 surrogates) prior to persistence, commitment computation, and reconstruction so canonically equivalent Unicode strings never drift.
5. **Strict `null` vs. `""` distinction:** Nullable fields (`tradeName`, `gstin`, `pan`, `tan`, `parentAccountCode`, `previousStateJson`) normalize blank -> `null`; non-null optional fields (`addressLine1..2`, `city`, `postalCode`, `stateName`, `stateCode`, `prefix`) normalize `null` -> `""`; required fields reject null/blank.
6. **Canonical array ordering:** `systemAccounts` sorted strictly by `accountCode` (`StringComparer.Ordinal`); `documentSeries` sorted strictly by `documentType` (`StringComparer.Ordinal`); caller arrays inside `invoiceDisplayJson` preserve caller order.
7. **Manifest version compatibility:** Any mismatch in `manifestFormatVersion`, `systemCoaManifestVersion`, or `defaultDocumentSeriesManifestVersion` immediately classifies the database as **`Unverified / S2`** and fails closed without activating.
8. **Fail-closed invariant:** Whenever reconstruction fails, is ambiguous, or fails commitment comparison (under Commitment Option 1) -> classify as **`S2` (Unverified)** and **NEVER activate the company**.

---

### 2.4 Correction 2 — Honest SQLite vs. Application Lifecycle Enforcement & Direct SQL Bypass Analysis (`DEC-P10-07` Option A — PROPOSED, NOT AUTHORIZED)

> **Critical Honesty Principle:** SQLite triggers in `registry.db` **CANNOT** inspect or verify the contents of a separate `Companies/<companyId>/company.db` file. Therefore, **neither Path 2A nor Path 2B is "full SQLite lifecycle enforcement."** Direct SQL modification of `registry.db` is explicitly outside LedgerDesk's supported trust boundary.

#### 2.4.1 Explicit Three-Layer Enforcement Matrix
| Layer | What Is Actually Enforced | What Can Be Bypassed by Direct SQL Access to `registry.db` |
|---|---|---|
| **1. SQLite-Enforced Invariants (`registry.db` Schema & Triggers)** | • Column domains (`provisioning_state IN ('Provisioning', 'Ready')`, `is_active IN (0, 1)`, UUID v4 `company_id`, exact `database_path`, 64-char hex commitment if Option 1)<br>• Identity immutability (`company_id`, `database_path`, `created_at` frozen)<br>• `Provisioning` row invariants (cannot insert/update `Provisioning` with `is_active <> 0` or `last_opened_at IS NOT NULL`; commitment frozen while `Provisioning` if Option 1)<br>• One-way state lock: `'Ready' -> 'Provisioning'` permanently blocked<br>• *(Path 2A only)*: Blocks direct `INSERT` of `'Ready'` unless `workspace_operations_log` has an active `'Restore'` row in `'TargetReplaced'` state for that exact `target_company_id` | **Direct SQL `UPDATE` bypass:** `UPDATE companies SET provisioning_state = 'Ready', is_active = 1, updated_at = '...' WHERE company_id = '...';` **SUCCEEDS in SQLite** without verifying `company.db`! *(Under Path 2B, direct SQL `INSERT` of `'Ready'` also succeeds.)* Additionally, an attacker with direct file write access can drop triggers or replace `registry.db` entirely. |
| **2. Application & Repository-Enforced Workflow Requirements** | • `ICompanyRegistryRepository` exposes ONLY narrow lifecycle methods: `CreateProvisioningAsync` (hardcodes `Provisioning`, `is_active = 0`, `last_opened_at = NULL`), `MarkProvisioningReadyAsync` (`WHERE provisioning_state = 'Provisioning'`, clearing commitment to `NULL` if Option 1), `SetActiveAsync` (`WHERE provisioning_state = 'Ready'`), `TouchLastOpenedAsync` (`WHERE provisioning_state = 'Ready' AND is_active = 1`)<br>• `CompanyProvisioningService` is the sole Application caller of `MarkProvisioningReadyAsync`<br>• `CompanyLifecycleService` owns authorized deactivation/reactivation of `Ready` companies | Bypassable only by executing raw SQL outside Application/DataAccess abstractions (outside supported trust boundary). |
| **3. Cross-Database Verification Requirements** | • `CompanyProvisioningService` holds exclusive `IWorkspaceLockHandle`, runs mandatory abandoned-lock recovery (`RecoverWorkspaceAsync`), migrates `company.db` to v2, seeds all 5 groups in ONE `BEGIN IMMEDIATE` transaction, verifies exhaustive 30-table `S1` state (and manifest reconstruction/commitment if Option 1), and ONLY THEN invokes `MarkProvisioningReadyAsync` | Cannot be enforced inside SQLite triggers across two independent SQLite files (`ATTACH` prohibited). |

#### 2.4.2 Analysis of the Direct SQL `Provisioning -> Ready` Bypass
- Executing `UPDATE companies SET provisioning_state = 'Ready', is_active = 1 WHERE company_id = @id;` directly against `registry.db` **cannot be safely blocked by SQLite** without either:
  1. Breaking legitimate `MarkProvisioningReadyAsync` (which executes that exact SQL transition), OR
  2. Introducing a forgeable in-DB "authorization token" table/column inside `registry.db` (which anyone with direct SQL write access can trivially insert/forge too — security theater!).
- **Honest architectural conclusion:**
  - SQLite alone **cannot** guarantee the full cross-database provisioning workflow.
  - `LedgerDesk.Application` (`CompanyProvisioningService` + narrow `ICompanyRegistryRepository` contracts) owns the controlled `Provisioning -> Ready` transition after proving `company.db` `S1` verification.
  - Direct external SQL mutation of `registry.db` is explicitly **outside the supported trust boundary**.
  - **Neither Path 2A nor Path 2B is advertised as "full SQLite enforcement."**

#### 2.4.3 Exact Permitted State Transitions Specification
| Transition | Preconditions | Required Transaction | Repository / Application Owner | SQLite Constraint / Trigger | Audit Requirement | Failure Behavior |
|---|---|---|---|---|---|---|
| **1. New Company Creation (`-> Provisioning`)** | Validated request, valid UUID v4, exclusive `IWorkspaceLock`, abandoned recovery completed, `registry.db` migrated, no existing `company_id` | Registry `BEGIN IMMEDIATE` (`Tx #1`) | `CompanyProvisioningService` -> `ICompanyRegistryRepository.CreateProvisioningAsync` | `trg_companies_provisioning_insert_guard` enforces `is_active = 0`, `last_opened_at IS NULL` (+ non-null commitment if Option 1) | Logged in `company.db` once Step 6 seeds (`ProvisionSeeded`) | Tx rolled back; zero registry row created |
| **2. Seed Verified (`Provisioning -> Ready`)** | `company.db` at v2, complete 30-table `S1` verification passed (+ commitment match under Option 1, or operator confirmation under Option 3 post-restart) | Registry `BEGIN IMMEDIATE` (`Tx #3`, strictly after `company.db` `Tx #2` commit) | `CompanyProvisioningService` -> `ICompanyRegistryRepository.MarkProvisioningReadyAsync` | `WHERE provisioning_state = 'Provisioning'`; `trg_companies_immutable_identity_update` allows one-way `'Provisioning' -> 'Ready'` + `is_active = 1` (+ clears commitment to `NULL` if Option 1) | `ProvisionSeeded` already committed in `company.db` (plus `ProvisionRepairActivated` on explicit repair) | Remains `(Provisioning, 0)` for safe retry; never activates on `S2` |
| **3. Intentional Deactivation (`Ready: is_active 1 -> 0`)** | Company exists with `provisioning_state = 'Ready'` and `is_active = 1`, exclusive `IWorkspaceLock` | Company `BEGIN IMMEDIATE` audit write -> Registry `BEGIN IMMEDIATE` update | Authorized business lifecycle service -> `ICompanyRegistryRepository.SetActiveAsync(..., false)` | `provisioning_state` remains `'Ready'`; `trg_companies_immutable_identity_update` preserves `'Ready'` | Append `CompanyDeactivated` (`Reason`, `OperatorId`) in `company.db` `audit_logs` | Fail closed; `is_active` unchanged on failure |
| **4. Authorized Reactivation (`Ready: is_active 0 -> 1`)** | Company exists with `provisioning_state = 'Ready'` and `is_active = 0`, company DB passes schema readiness, exclusive `IWorkspaceLock` | Company `BEGIN IMMEDIATE` audit write -> Registry `BEGIN IMMEDIATE` update | Authorized business lifecycle service -> `ICompanyRegistryRepository.SetActiveAsync(..., true)` | `provisioning_state` remains `'Ready'`; `WHERE provisioning_state = 'Ready'` prevents activating a `'Provisioning'` row | Append `CompanyReactivated` (`Reason`, `OperatorId`) in `company.db` `audit_logs` | Fail closed; `is_active` stays `0` |
| **5. P9.4 Restore (`-> Ready` insert or existing-row upsert)** | Verified `.abak` archive, `workspace_operations_log` active `'Restore'` row in `'TargetReplaced'` state for `target_company_id = company_id` | P9.4 `CommitRegistryRestoreAsync` `BEGIN IMMEDIATE` | `WorkspaceRestoreService` -> `WorkspaceOperationsJournal.CommitRegistryRestoreAsync` | `DEFAULT 'Ready'`, `commitment = NULL`; *(Path 2A)* `trg_companies_provisioning_insert_guard` verifies active `'Restore'` + `'TargetReplaced'` for exact `NEW.company_id` | Recorded in `workspace_operations_log` (`RegistryCommitted -> Completed`) | Transaction rolled back; P9.4 recovery handles rollback |
| **6. Prohibited (`Ready -> Provisioning`)** | **Never permitted** (no v1 workflow) | N/A | None | **Blocked by SQLite** (`trg_companies_immutable_identity_update` raises `COMPANY_PROVISIONING_STATE_IMMUTABLE`) | N/A | Aborted by SQLite trigger |

#### 2.4.4 Revised Honest Comparison — Path 2A vs. Path 2B (`DEC-P10-07.3` — OPEN)
| Criterion | Path 2A: Stronger SQLite Insert Guard (Restore-Restricted Direct `Ready` Insert) + Application-Controlled `Provisioning -> Ready` | Path 2B: SQLite State-Invariant Guards Only + Application/Repository-Controlled Insertion & Transition |
|---|---|---|
| **SQLite-enforced protections** | Blocks invalid `Provisioning` inserts, blocks direct `Ready` inserts outside an active `'Restore'` (`state = 'TargetReplaced'`) for exact `target_company_id` (rejecting stale/terminal or unrelated restore rows!), blocks `'Ready' -> 'Provisioning'`, blocks active/opened `Provisioning` rows. | Blocks invalid `Provisioning` inserts, blocks `'Ready' -> 'Provisioning'`, blocks active/opened `Provisioning` rows. Does **NOT** block direct SQL `INSERT` of `'Ready'`. |
| **Workflow guarantees remaining Application-controlled** | **`Provisioning -> Ready` transition** and cross-database `company.db` `S1` verification (SQLite cannot verify `company.db`). | Both **`Provisioning`-first creation** AND **`Provisioning -> Ready` transition** + cross-database `S1` verification. |
| **P9.4 Restore production code impact** | **Zero** changes to `WorkspaceOperationsJournal.cs` or `WorkspaceRestoreService.cs`. | **Zero** changes to `WorkspaceOperationsJournal.cs` or `WorkspaceRestoreService.cs`. |
| **Existing Phase 9 test-fixture impact** | Requires updating **4** existing Phase 9 test files (`+4` files -> `23` total in `P10.1d`) that currently execute raw test `INSERT INTO companies` without a Restore operation. | **Zero** edits to existing Phase 9 test files (`19` total in `P10.1d`). |
| **Additional schema objects beyond `companies` column(s) & 2 triggers?** | **No** (reuses existing `workspace_operations_log` table & `trg_companies_*` triggers). | **No**. |

---

## 3. Milestone Dependencies, Execution Order & Independent Work (Preserved from Rev 2–4)

- **Mandatory Technical DAG:** `P10.1a` depends only on Phase 9 (`b2fba7a`); `P10.1b`, `P10.1c`, and `P10.1d` each depend on `P10.1a`'s shared primitives (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and existing Phase 9 repositories (mutually independent at compile time); `P10.2` depends on `P10.1b` + `P10.1c` + `P10.1d`; `P10.3` depends on `P10.1a`; `P10.4` depends on `P10.1c` + `P10.2` + `P10.3`; `P10.5` depends on `P10.1c` + `P10.2` + `P10.4`; `P10.6` depends on `P10.1a`–`P10.5`.
- **Recommended Sequential Execution Order (`DEC-P10-01` Option A):** `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`.
- **Independent Work:** `SystemChartOfAccountsManifest` & default series prefix authoring (`P10.1d`) and `P10.2`–`P10.3` read-only preflight planning.

---

## 4. First-Milestone Scope (`P10.1a`), Canonical Numeric/JSON Contract & Follow-On Contracts (Preserved from Rev 4)

- **`P10.1a` — Audited Company Settings & Governance Primitives:**
  - `ApplicationExceptions.cs` (`ApplicationServiceException` + 4 sanitized subtypes).
  - `AuditPayloadSerializer.cs` (`net10.0` BCL only, zero external packages, `ARCH-TEST-03` compliant): recursive `StringComparer.Ordinal` key sorting (`MaxDepth = 32`), array-order preservation, duplicate-key rejection (`AUDIT_JSON_DUPLICATE_PROPERTY`), CLR `decimal` pure `UInt128`/`decimal.GetBits` trailing-zero & negative-zero normalization (zero `float`/`double`), unified RFC 8259 `JsonElement` numeric normalization (`MaxNumericTokenLength = 128`, overflow-safe `|explicitExponent| <= 1_000`, `effectiveExponent = explicitExponent - fractionalDigitCount`, leading/trailing-zero stripping `normalizedExponent = effectiveExponent + trailingZeroCount` before exact 96-bit `UInt128` + `scale <= 28` bounds checks, `10e-29 == 1e-28`), pre-serialization redaction, and strict zero-leak privacy in exceptions, `Exception.Data`, and logs.
  - `CompanySettingRedactionPolicy.cs`, `ICompanySettingsService.cs`, `CompanySettingsService.cs` (`PO-2` atomic `company_settings` + `audit_logs`).
- **`P10.1b` — Financial-Year Governance:** `FinancialYearActivitySummaryRecord` across 7 FY-scoped tables, `FinancialYearStatus.Open` / `Locked` only, `ReopenAsync` (`Locked -> Open`, `LockDate = null`, `Operation = "Reopen"` audit row), date-range-shrink guard, unposted-draft lock policy (`DEC-P10-05`).
- **`P10.1c` — Document-Series Governance:** `IDocumentSeriesService` guards all 6 lifecycle mutations + transactional `IUnitOfWork` allocation overloads against `FinancialYearStatus.Locked`, preventing bypass by downstream posting services.

---

## 5. Proposed File Allowlists (DRAFT — NOT AUTHORIZED; Verified & Consistent)

- **`P10.1a` (Recommended First Milestone):** **`8` files** (`2` Modified [`ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`] + `6` New [`ApplicationExceptions.cs`, `AuditPayloadSerializer.cs`, `CompanySettingRedactionPolicy.cs`, `ICompanySettingsService.cs`, `CompanySettingsService.cs`, `CompanySettingsServiceTests.cs`]).
- **`P10.1b`:** **`7` files** (`4` Modified + `3` New).
- **`P10.1c` (`DEC-P10-06` Option A):** **`5` files** (`2` Modified + `3` New).
- **`P10.1d` (Complete Itemized Counts Matching All `DEC-P10-07` Sub-Options):**
  - **`DEC-P10-07` Option B (Registry v1 unchanged):** **`11` files** (`5` Modified + `6` New: `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `DapperRepositoryHelper.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs` + `CompanyIdValidator.cs`, `SystemChartOfAccountsManifest.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs`).
  - **`DEC-P10-07` Option A + Insert Path 2B (Commitment Option 1 [Unkeyed SHA-256] OR Option 3 [No Commitment]):** **`19` files** (`11` base + **`8`** core migration/enum delta [`docs/database/registry-schema.sql`, `0002_CompanyProvisioningState.sql`, `MigrationScriptDefinition.cs`, `CompanyProvisioningState.cs`, `SqlEnumCodec.cs`, `DapperTypeHandlerRegistrar.cs`, `DapperTypeHandlersAndEnumCodecTests.cs` (`61/61`), `SqliteMigrationRunnerTests.cs`] = `11` Modified + `8` New).
  - **`DEC-P10-07` Option A + Insert Path 2A (Commitment Option 1 OR Option 3):** **`23` files** (`11` base + **`8`** core migration/enum delta + **`4`** Phase 9 test-fixture updates [`PersistenceFoundationTests.cs`, `DatabaseSchemaTriggersIntegrationTests.cs`, `WorkspaceBackupAndRestoreTests.cs`, `DesktopStartupAndSmokeTestTests.cs`] = `15` Modified + `8` New).
  - *(Note: Commitment Option 2 [HMAC-SHA-256] is not recommended and is NOT included in any allowlist; if ever chosen, it would require a separate key-management & backup-portability preflight.)*

---

## 6. Product Owner Decisions (ALL 8 EXPLICITLY OPEN / NOT APPROVED)

All eight decisions remain **OPEN / NOT APPROVED**:
1. **`DEC-P10-01` (OPEN):** Governance milestone split & execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d` Option A recommended; Provisioning-first Option B; deferred DI Option C).
2. **`DEC-P10-02` (OPEN):** Extend `ICompanyRegistryRepository` with Registry CRUD (Option A recommended) vs. separate `ICompanyRegistryWriteRepository` (Option B).
3. **`DEC-P10-03` (OPEN):** Wire `LedgerDesk.Calculations` engines via zero-package `ApplicationCalculationEngines` facade (Option A recommended) vs. DI abstractions package in `Application` (Option B) vs. direct Desktop reference (Option C).
4. **`DEC-P10-04` (OPEN):** Unambiguous `company_settings` audit redaction policy — fail-closed default-redact + safe-key allowlist + mandatory denylist override + `IsSensitive` flag (Option A recommended) vs. unconditional redaction (Option B) vs. fail-open default-allow + denylist (Option C). *(Universal invariant: zero raw `SettingValue` in exceptions, `Exception.Data`, or logs.)*
5. **`DEC-P10-05` (OPEN):** Financial-year lock behavior with unposted `Draft`/`Validated` documents — fail-closed block (Option A recommended) vs. allow lock with Application draft guards (Option B).
6. **`DEC-P10-06` (OPEN):** `document_series` locked-FY enforcement — `DocumentSeriesService` only (Option A recommended) vs. adding Company Migration `0003` SQLite triggers (Option B).
7. **`DEC-P10-07` (OPEN):** Incomplete company provisioning representation & proposed Registry Migration `0002` — Option A (Recommended: `companies.provisioning_state` in proposed Registry Migration `0002`) vs. Option B (Registry v1 unchanged + operator-confirmed repair) vs. Option C (`workspace_operations_log` `'Provision'` expansion, not recommended), together with two explicit OPEN sub-decisions under Option A:
   - **`DEC-P10-07.2` (OPEN — Commitment Strategy, §2.3.4):** Option 3 (No durable commitment; caller retry or operator-confirmed P3 inspection — recommended for zero registry digest exposure) vs. Option 1 (Unkeyed SHA-256 integrity-only digest cleared to `NULL` on `Ready` — explicitly NOT confidentiality/authenticity) vs. Option 2 (HMAC-SHA-256 — not recommended due to DPAPI/cross-machine restore fragility).
   - **`DEC-P10-07.3` (OPEN — SQLite Insert Guard, §2.4.4):** Path 2A (Restore-restricted direct `Ready` insert guard; `23` files) vs. Path 2B (State-invariant guards only + Application/repository-controlled insertion; `19` files).
8. **`DEC-P10-08` (OPEN):** `document_series` lifecycle audit logging — audit all 6 administrative lifecycle mutations (Option A recommended) vs. high-impact only (Option B) vs. none (Option C).

---

## 7. Detailed Verification & Test Strategy

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `7 / 7` `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1. Canonical Numeric & Audit JSON Serialization** | `P10.1a` | All 8 numeric determinism categories from Rev 4: `1.0m` vs `1.00m`; multi-scale decimals; `+/-0`; integer-valued decimals vs integers; `100`/`1e2`/`10e-29 == 1e-28`/`0.0000000000000000000000000001000 == 1e-28`; nested JSON objects (`3+` levels) & arrays; multi-culture invariance (`en-US`, `de-DE`, `fr-FR`, `tr-TR`); `decimal` boundaries + fail-closed rejection of extreme exponents (`1e1001`, `1e-1001`, `1e9999999999999999999999`, `0e9999999999999999`), out-of-range/invalid tokens, `float`/`double`, duplicate keys, unsupported CLR types, depth `> 32` with privacy-safe errors. |
| **2. Audit Atomicity & Redaction (`PO-2`)** | `P10.1a` | All 4 `CompanySettingValueType` validations; atomic `company_settings` + `audit_logs` on `Create`/`Update`/`Delete`; rollback -> zero `audit_logs`; approved `DEC-P10-04` redaction + zero-overlap allowlist/denylist check + negative exception/`Exception.Data`/`ILogger` privacy assertions. |
| **3. Financial-Year Governance (`FY-001..002`)** | `P10.1b` | Overlap rejection; `FinancialYearStatus.Locked` immutability; date-range-shrink rejection across all 7 FY-scoped tables; `LockAsync` (`Open -> Locked`, non-null `LockDate`), `ReopenAsync` (`Locked -> Open`, `LockDate = null`, `Operation = "Reopen"` audit row); mandatory `Reason`/`OperatorId`; unposted-draft lock blocking (`DEC-P10-05`); rollback -> zero `audit_logs`. |
| **4. Document-Series Governance & Concurrency** | `P10.1c` | Reject all 6 lifecycle mutations + transactional `AllocateNextNumberAsync`/`AllocateNextDefaultNumberAsync` on `FinancialYearStatus.Locked`; allow on `FinancialYearStatus.Open` (including after `ReopenAsync`); concurrent allocation serialization; `Never` cross-FY continuity; convention test blocking direct `IDocumentSeriesRepository` injection in posting services. |
| **5. Complete 20-Case Manifest Reconstruction & Recovery Matrix** | `P10.1d` | **Positive & negative tests covering all 20 required cases:**<br>(1) Every one of the `20` committed `company_profile` value fields;<br>(2) Each initial FY field (`label`, `startDate`, `endDate`);<br>(3) Every system COA manifest definition & resolved `parentAccountCode` relationship;<br>(4) All `10` default `document_series` definitions (`documentType`, `prefix`, `paddingLength`, `resetPolicy`, `nextNumber`, `allocatedCount`, `isDefault`, `isActive`);<br>(5) Initial `audit_logs` `reason`, `operatorId`, `entityType`, `entityId`, `operation`, `previousStateJson IS NULL`, canonical `newStateJson`;<br>(6) `companyId` & `companySchemaVersion`;<br>(7) Strict `null` vs. `""` semantics;<br>(8) Enum & `DateOnly`/UTC timestamp + Unicode NFC normalization;<br>(9) Canonical JSON (`invoiceDisplayJson`) & numeric normalization;<br>(10) Missing committed field rejection;<br>(11) Extra committed/unexpected field rejection;<br>(12) Altered persisted field in ANY seed table (single-field drift -> `S2`);<br>(13) Duplicate manifest entries (duplicate `accountCode`, `documentType`, or JSON key);<br>(14) Wrong `manifestFormatVersion` / `systemCoaManifestVersion` / `defaultDocumentSeriesManifestVersion`;<br>(15) Commitment mismatch (`reconstructedSha256 != storedSha256` under Option 1);<br>(16) Commitment unavailable (`NULL`) or invalid on a `Provisioning` row (under Option 1 -> fail closed);<br>(17) Post-restart recovery without original caller input (P3 succeeds only per approved `DEC-P10-07.2` rules; P0–P2 stays `Provisioning`);<br>(18) Recovery with matching original caller input (P0–P3 converges cleanly without duplicates);<br>(19) Recovery with a different caller request for the same `companyId` (rejected fail-closed);<br>(20) Assert **zero activation** (`provisioning_state` remains `Provisioning`, `is_active = 0`) following EVERY failed verification case! |
| **6. All 10 Required Direct SQL & Lifecycle Enforcement Tests** | `P10.1d` | Explicitly distinguishing **SQLite-blocked** vs. **Application-rejected**:<br>(1) Direct SQL `INSERT` of invalid `Provisioning` row (`is_active = 1`, non-null `last_opened_at`, or null commitment under Option 1) -> **blocked by SQLite trigger**;<br>(2) Direct SQL `INSERT` of `Ready` outside verified restore -> **blocked by SQLite trigger under Path 2A** (explicitly documented as unblocked in SQLite / blocked at repository boundary under Path 2B);<br>(3) Direct SQL `UPDATE companies SET provisioning_state = 'Ready', is_active = 1` without Application workflow -> **explicitly verified & documented as NOT blocked by SQLite** (outside trust boundary), while Application/repository APIs cannot invoke `MarkProvisioningReadyAsync` without prior `S1` verification;<br>(4) Direct SQL activation while `Provisioning` (`UPDATE ... SET is_active = 1` keeping `Provisioning`) -> **blocked by SQLite trigger**;<br>(5) Direct SQL `Ready -> Provisioning` -> **blocked by SQLite trigger**;<br>(6) Direct SQL modification of `provisioning_manifest_sha256` while `Provisioning` (under Option 1) -> **blocked by SQLite trigger**;<br>(7) Intentional deactivation of a `Ready` company (`is_active: 1 -> 0`) -> **permitted**, preserves `provisioning_state = 'Ready'`, records `CompanyDeactivated` audit row, never resurrected by recovery;<br>(8) Reactivation through authorized business workflow -> **permitted** only on `Ready` company, records `CompanyReactivated` audit row;<br>(9) Restore insertion through actual P9.4 `WorkspaceOperationsJournal.CommitRegistryRestoreAsync` (`TargetReplaced` -> `RegistryCommitted`) -> **permitted** with zero P9.4 code edits;<br>(10) Attempted direct `Ready` insert referencing a **stale/terminal** (`Completed`/`RolledBack`/`Failed`/`ManualRecoveryRequired`), **earlier-stage** (`Staged`/`Quiesced`/`LiveBackedUp`), or **unrelated-company** (`target_company_id <> NEW.company_id`) restore journal row -> **blocked by SQLite trigger under Path 2A**! |
| **7. Exhaustive `S0`, Abandoned Lock, Isolation, DI & Phase 9 Regression** | Every milestone | `S0` across all `30` tables (1 row in ANY of the `24` Category 3 tables triggers `S2`); rooted-keeper abandoned-mutex recovery + P9.5 startup Case D pending-migration test; Company A vs. B isolation; `CompositionRootAndLoggingTests` (`ValidateScopes`, `ValidateOnBuild`, `IUnitOfWork` null, uninitialized workspace never auto-creates `registry.db`, sync `Dispose`); full `dotnet test LedgerDesk.sln -c Debug` (`>= 539` passed, `0` failed, `7/7` architecture tests). |

---

## 8. Unresolved Technical Questions & Statutory Compliance Gate

1. **Product Owner Decisions `DEC-P10-01`..`DEC-P10-08` (including `DEC-P10-07.2` Commitment Strategy and `DEC-P10-07.3` Insert Path 2A vs. 2B):** All explicitly **OPEN / NOT APPROVED**.
2. **Initial Safe-Key Allowlist (`P10.1a`, if `DEC-P10-04` Option A approved):** Empty initial list vs. small enumerated benign starter list.
3. **Authoritative `SystemChartOfAccountsManifest` & Default Document-Series Prefixes (`P10.1d`):** Exact canonical `account_code` strings, `account_sub_type` literals, parent hierarchy, manifest version tag, and whether the 10 default `document_series` rows retain verified schema default `prefix = ""` or PO-specified prefixes.
4. **Residual Security Risk (if `DEC-P10-07.2` Option 1 selected):** Unkeyed SHA-256 during an interrupted `Provisioning` crash window remains vulnerable to offline guessing of predictable profile/PII fields if `registry.db` leaks alone (mitigated by clearing to `NULL` on `Ready`, or eliminated entirely by choosing Option 3).
5. **Statutory Compliance Gate (`TAX-GATE-01`):** Remains **EXPLICITLY OPEN**, strictly outside Phase 10 scope, and mandatory prior to any production release.

---

## 9. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- **Schema / Migration Authorization:** **NOT GRANTED.** Registry Migration `0002` (§2.4) is strictly a proposed `P10.1d` design pending Product Owner resolution of `DEC-P10-07` (`DEC-P10-07.2`, `DEC-P10-07.3`) and separate explicit written authorization.
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revisions 0, 1, 2, 3, and 4 and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- No implementation may begin until independent review completes, the Product Owner resolves the open decisions, and explicit written authorization is granted.

