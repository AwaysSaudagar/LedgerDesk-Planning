# LedgerDesk — Phase 10 Read-Only Technical Preflight & Proposed Plan (Revision 0)

**Document ID:** `PREFLIGHT-P10-REV0`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Services, Financial-Year Controls, Audited Company Settings & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & PROPOSED PLANNING**
**Implementation Authorization:** **NOT GRANTED**
**Product Owner Decisions:** **ALL OPEN (None Decided on Product Owner's Behalf)**
**Statutory Compliance Gate (`TAX-GATE-01`):** **OPEN (Mandatory Before Production Release — Outside Phase 10 Engineering Approval)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Verified Repository Baselines

Inspected strictly read-only prior to drafting this plan:

| Repository | Path | Branch | Verified `HEAD` Commit | Verified Parent (`HEAD^`) | Working Tree & Index Status |
|---|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | `f2c929afb40625f15094a2f83eb37cc8cd7ed0d0` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `967d3f62676b278584b4431784a01b63e4dab975` | `158d6f01980aaed6599be759bfceed953a5c1584` | **Clean prior to creating additive artifacts** (`P9.5-Post-Commit-Reconciliation.md` and this Rev 0 plan are new untracked files; zero historical files modified) |

---

## 2. Phase 9 Completion Baseline

Phase 9 (`P9.1`–`P9.5`) is engineering-complete and committed cleanly on `main` at `b2fba7a22c84a899ae125f54fb5a8b55aa76736e`, with P9.5 formally recorded as **`ACCEPTED WITH LIMITATIONS`** in [P9.5-Formal-Acceptance-and-Phase9-Closeout.md](../P9.5/P9.5-Formal-Acceptance-and-Phase9-Closeout.md) and reconciled post-commit in [P9.5-Post-Commit-Reconciliation.md](../P9.5/P9.5-Post-Commit-Reconciliation.md).

### 2.1 Verified Automated Baseline at `b2fba7a`
- **Build (`/warnaserror`):** `10` projects, `0` warnings, `0` errors.
- **Architecture Boundary Tests (`ARCH-TEST-01..06` + Acyclic MSBuild DAG):** `7 / 7` passed.
- **Calculations Unit Tests (`LedgerDesk.Calculations.Tests`):** `261` passed, `0` failed, `0` skipped.
- **Persistence & DataAccess Integration Tests (`LedgerDesk.Integration.Tests`):** `255` passed, `0` failed, `2` skipped (pre-existing Windows symlink-privilege skips).
- **Desktop Integration & Smoke Tests (`LedgerDesk.Desktop.Tests`):** `23` passed, `0` failed, `0` skipped.
- **Full Solution Total:** **`539` passed, `0` failed, `2` skipped (`541` total)**.

### 2.2 Carried Non-Blocking Baseline Notes
- Eight documented non-blocking P9.5 audit limitations remain preserved as-is (`P9.5-Formal-Acceptance-and-Phase9-Closeout.md §2`).
- Deferred Phase 9 business-logic items explicitly routed to Phase 10 during P9.3b-3 / P9.3c planning:
  1. `company_settings` audit tracking and sensitive-value redaction (`PO-2`, recorded in `ICompanySettingsRepository.cs:21` and `P9.3b-3 Rev8 §419`).
  2. Financial-year `Locked` status enforcement on `document_series` lifecycle operations (`UQ-P93B3-02`, `P9.3b-3 Rev8 §420`).
  3. All accounting workflow orchestration (double-entry GL posting, FIFO lot consumption/restoration, voucher/payment/transfer/stock-adjustment/withholding posting, controlled reversals, and audited FY lock/reopen).
- **`TAX-GATE-01`** remains **OPEN** and mandatory before production release.

---

## 3. Current Architecture & Relevant Existing Implementations

Direct inspection of `C:\LedgerDesk_repo\LedgerDesk` establishes the exact starting foundation available for Phase 10:

### 3.1 Strict 7-Project Acyclic Dependency Matrix (`ArchitectureBoundaryTests.cs:202-211`)

| Project | Verified `ProjectReference` Edges | Automated Boundary Guard |
|---|---|---|
| `LedgerDesk.Domain` | *(none)* | `ARCH-TEST-01`, `ARCH-TEST-05` (no `float`/`double`) |
| `LedgerDesk.Calculations` | `LedgerDesk.Domain` | `ARCH-TEST-02`, `ARCH-TEST-05` (no `float`/`double`) |
| `LedgerDesk.Application` | `LedgerDesk.Domain`, `LedgerDesk.Calculations` *(+ `Microsoft.Extensions.Logging.Abstractions` only; NO DI package)* | `ARCH-TEST-03` (zero Persistence/DataAccess/Reporting/UI/SQLite/Dapper) |
| `LedgerDesk.Persistence` | `LedgerDesk.Domain`, `LedgerDesk.Application` | Enforced by MSBuild DAG check |
| `LedgerDesk.DataAccess` | `LedgerDesk.Domain`, `LedgerDesk.Application`, `LedgerDesk.Persistence` | Enforced by MSBuild DAG check |
| `LedgerDesk.Reporting` | `LedgerDesk.Domain`, `LedgerDesk.Calculations`, `LedgerDesk.Application` | `ARCH-TEST-06` (zero DataAccess/Persistence/Desktop/Dapper/SQLite) |
| `LedgerDesk.Desktop` | `LedgerDesk.Domain`, `LedgerDesk.Application`, `LedgerDesk.Persistence`, `LedgerDesk.DataAccess`, `LedgerDesk.Reporting` *(NOTE: NO direct `LedgerDesk.Calculations` reference!)* | `ARCH-TEST-04` (Views/ViewModels never touch Persistence/DataAccess/SQLite/Dapper) |

> **Key Architectural Observation:** `LedgerDesk.Desktop` deliberately does **not** reference `LedgerDesk.Calculations`, and `LedgerDesk.Application` deliberately has **no** `Microsoft.Extensions.DependencyInjection` package reference. Wiring pure `LedgerDesk.Calculations` engines into Phase 10 Application services must respect this exact DAG without weakening `ArchitectureBoundaryTests` (see **DEC-P10-03**).

### 3.2 Existing Application Layer (`src/LedgerDesk.Application/`)
- **Services (`1` file only):** `WorkspaceDiagnosticsService` (`IWorkspaceDiagnosticsService`). **Zero** business, accounting, company-lifecycle, master-data, FY-control, or settings-audit services exist.
- **Persistence & Operational Abstractions:**
  - `IUnitOfWorkFactory` (Registry & Company write UoWs with `BEGIN IMMEDIATE`, standalone locked read-only sessions, and caller-held `IWorkspaceLockHandle` overloads)
  - `IUnitOfWork` (`DatabaseKind`, `CompanyId`, `IsCompleted`, `CommitAsync`, `RollbackAsync`)
  - `IWorkspaceLock`, `IWorkspaceLockHandle`
  - `ISchemaMigrationRunner` (`InspectRegistrySchemaAsync`, `InspectCompanySchemaAsync`, `MigrateRegistryAsync`, `MigrateCompanyAsync`)
  - `IWorkspaceBackupService`, `IWorkspaceRestoreService`, `IWorkspaceRecoveryService`
  - `PersistenceExceptions` (`PersistenceException`, `SqliteConstraintException`, `SqliteConcurrencyException`, `SqliteCorruptionException`, `WorkspaceLockTimeoutException`, `WorkspaceSecurityException`, etc.)
- **Registry Repository (`1` read-only interface):** `ICompanyRegistryRepository` — exposes **only** `IsRegistryInitializedAsync` and `GetRegisteredCompanyCountAsync`.
- **Company Repositories (`20` stateless interfaces, all registered as singletons in `LedgerDesk.Desktop`):**
  - *Core & Governance (`4`):* `ICompanyProfileRepository`, `ICompanySettingsRepository`, `IFinancialYearRepository`, `IAuditLogRepository`
  - *Master Data (`9`):* `IAccountRepository`, `IDocumentSeriesRepository`, `IPartyRepository`, `IItemCategoryRepository`, `IItemRepository`, `IUnitRepository`, `ITaxRateRepository`, `IExpenseCategoryRepository`, `IWithholdingTaxRuleRepository`
  - *Transactional (`7` aggregate repositories covering `15` tables):* `IVoucherRepository`, `IPaymentRepository`, `IBankTransferRepository`, `IStockAdjustmentRepository`, `IJournalEntryRepository`, `IStockLedgerRepository`, `IWithholdingEventRepository`
- **Reporting Query (`1`):** `IApplicationHealthReportQuery` (implemented by `ApplicationHealthReportQuery`).

### 3.3 Existing Pure Calculation Engines (`src/LedgerDesk.Calculations/`)
All six pure, deterministic, `decimal`/integer-scaled engines are implemented and tested (`261` unit tests), **none** are wired into Application services or Desktop DI yet:
1. `IRoundingPolicyEngine` / `RoundingPolicyEngine`
2. `ILandedCostAllocator` / `LargestRemainderLandedCostAllocator`
3. `IGstCalculationEngine` / `GstCalculationEngine`
4. `ISettlementCalculationEngine` / `SettlementCalculationEngine`
5. `IStockValuationStrategy` / `FifoStockValuationEngine`
6. `IWithholdingCalculationEngine` / `WithholdingCalculationEngine`

### 3.4 Existing SQLite Schema Guarantees (`docs/database/registry-schema.sql` v1 & `company-schema.sql` v2)
- **`registry.db` (v1):** `schema_migrations`, `companies` (UUID v4 + canonical `database_path` + immutable identity trigger), `workspace_operations_log` (11-state crash-recoverable journal).
- **`company.db` (v2):** `22` operational/master/core tables + `schema_migrations`, `54` triggers including append-only `audit_logs` (`trg_audit_logs_append_only_update/delete`), non-overlapping `financial_years` (`trg_financial_years_no_overlap_insert/update`), strict `FY_LOCKED` guards on transactional tables, balanced GL enforcement (`JRN_MIN_LINES`, `JRN_UNBALANCED`), immutable FIFO lots (`DB-02`), and `document_series` lifecycle tracking (`0002_DocumentSeriesLifecycle.sql`).

---

## 4. Code-Verified Business Workflow Gaps

Every gap below is grounded directly in source inspection of `C:\LedgerDesk_repo\LedgerDesk` at `b2fba7a`:

### Area A — Application Services, Orchestration & DI Composition
1. **Absence of Application Service Layer:** Only `WorkspaceDiagnosticsService` exists in `src/LedgerDesk.Application/Services/`. None of the accounting, master-data, governance, or company-provisioning use cases defined in `docs/decisions/v1-scope-and-delivery.md` (Milestone M4) or `docs/accounting/accounting-and-fifo-spec.md` exist.
2. **Unwired Calculation Engines:** All six `LedgerDesk.Calculations` engines are unreferenced by `LedgerDesk.Application` services and unregistered in `LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs`.
3. **No Time-Source Abstraction (`TimeProvider` / `IClock`):** Repositories accept explicit `DateTimeOffset` timestamps from callers (`CreatedAtUtc`, `UpdatedAtUtc`, `OccurredAtUtc`, `PostedAtUtc`), which is ideal for testability, but Application services have no standardized UTC clock abstraction yet (`.NET 10` provides built-in `System.TimeProvider`, requiring zero extra packages).
4. **No Standardized Application Validation / Domain-Rule Exception Taxonomy:** Persistence defines sanitized `PersistenceException` subtypes, while Application has no dedicated validation/business-rule exception or structured result convention for deterministic failure reporting without leaking PII, secret settings, SQL text, or file paths.
5. **Missing Company Lifecycle / Registry CRUD:** `ICompanyRegistryRepository` is strictly read-only (`IsRegistryInitializedAsync`, `GetRegisteredCompanyCountAsync`). There is currently no Application or DataAccess contract to initialize a fresh workspace registry, register a new company row in `companies`, list/get/rename/deactivate/update `last_opened_at` for companies, or provision a new company database (migrate `0 -> 2`, seed `company_profile`, seed required system Chart of Accounts, create initial `financial_years`, and seed default `document_series`).

### Area B — Financial-Year Controls (`FY-001`, `FY-002` & SQLite Trigger Coverage Gaps)
Direct audit of all `54` triggers in `docs/database/company-schema.sql` reveals a critical split between database-enforced and unguarded FY operations:

| Table / Operation | Protected by SQLite `FY_LOCKED` Trigger? | Verified Gap Requiring Application Enforcement |
|---|---|---|
| `vouchers` (`INSERT`, `UPDATE`), `payments` (`INSERT`, `UPDATE`, `DELETE`), `payment_allocations` (all), `stock_movements` (`INSERT`, `UPDATE`), `stock_lots` (all), `stock_lot_allocations` (`INSERT`), `journal_entries` (`INSERT`, `UPDATE`), `withholding_events` (`INSERT`, `UPDATE`), `bank_transfers` (all), `stock_adjustments` (`INSERT`, `UPDATE`) | **Yes** (`FY_LOCKED` trigger present) | Application should also pre-validate FY status cleanly before doing multi-step work, so callers receive structured Application errors rather than raw SQLite constraint rejections. |
| **`financial_years` (`UpdateMetadataAsync`, `SetStatusAsync`, `SetDefaultAsync`)** | **No** *(only date overlap + `start_date < end_date` + single default checked)* | 1. Nothing prevents editing `label`, `start_date`, or `end_date` on a **`Locked`** FY.<br>2. Nothing prevents shrinking an **`Open`** FY's `[start_date, end_date]` so already-persisted vouchers, payments, bank transfers, stock adjustments, stock movements, journal entries, or withholding events fall outside the FY date range.<br>3. `SetStatusAsync` accepts `Locked`/`Open` with arbitrary/null `lock_date`, zero mandatory `reason`, zero `operator_id`, and writes **no** `audit_logs` record.<br>4. Locking an FY does not check for lingering `Draft`/`Validated` unposted operational documents (requires PO policy decision **DEC-P10-05**). |
| **`document_series` (`Create`, `UpdateMetadata`, `AdvanceNextNumber`, `SetDefault`, `Retire`, `DeleteIfUnused`, `AllocateNextNumber`)** | **No** *(explicitly deferred via `UQ-P93B3-02` in P9.3b-3 Rev8)* | All `document_series` mutations on a **`Locked`** FY are currently unblocked at both DB and repository layers; Application services must reject mutations on locked FYs. |
| **Draft child rows & Draft deletes on Locked FY** (`voucher_lines`, `voucher_charges`, `voucher_tax_breakups`, `journal_lines`, `stock_adjustment_lines`; Draft `DELETE` on `vouchers` / `stock_adjustments`) | **Partial** *(child triggers check parent `Posted`/`Reversed`, not parent FY `Locked`; `vouchers`/`stock_adjustments` `BEFORE DELETE` checks non-Draft, not FY `Locked`)* | If an unposted Draft document remains in a locked FY, deleting the Draft header or mutating its child lines is not blocked by `FY_LOCKED` triggers alone; Application services must enforce FY `Open` status on all Draft mutations and deletions (and locking policy must govern unposted Drafts). |

### Area C — Company Settings Audit (`PO-2` Deferred from P9.3b-3)
- `ICompanySettingsRepository.cs:21` explicitly documents: *"Audit tracking and value redaction remain deferred to Phase 10 Application services."*
- `CompanySettingsRepository` performs pure persistence CRUD on `company_settings` (`setting_key`, `setting_value`, `value_type`, `updated_at`) and intentionally writes **zero** `audit_logs` rows.
- `audit_logs` (`company-schema.sql:207-231`) and `IAuditLogRepository` already provide the exact append-only schema required (`entity_type`, `entity_id`, `operation`, `occurred_at`, `previous_state_json`, `new_state_json`, `reason`, `operator_id`) protected by `trg_audit_logs_append_only_update` and `trg_audit_logs_append_only_delete`.
- **No new audit table or schema migration is required.**
- **Verified Gaps:**
  1. No `ICompanySettingsService` / `CompanySettingsService` orchestrates `ICompanySettingsRepository` + `IAuditLogRepository` atomically inside a single `IUnitOfWork` (`BEGIN IMMEDIATE`) transaction.
  2. No typed value validation enforces that `SettingValue` conforms to `CompanySettingValueType` (`Integer` parses cleanly, `Boolean` is canonical, `Json` parses cleanly).
  3. No redaction/classification policy protects sensitive setting keys (e.g., future credentials, API tokens, passwords, passphrases, encryption secrets, or PII-bearing configuration) from appearing in `audit_logs.previous_state_json` / `new_state_json`, exception messages, or Serilog diagnostics (requires PO decision **DEC-P10-04**).

### Area D — Accounting Workflow Readiness (Master Data & Transactional Posting)
All 20 company repositories are complete and verified as **strictly persistence-only** boundaries (explicitly documented in XML remarks on `IJournalEntryRepository`, `IVoucherRepository`, `IPaymentRepository`, `IStockLedgerRepository`, `IBankTransferRepository`, `IStockAdjustmentRepository`, and `IWithholdingEventRepository`). Consequently, the entire business orchestration layer is absent:

1. **Company Provisioning & Chart of Accounts Seeding:** No seeder creates the mandatory system accounts (`is_system = 1`) required by `docs/accounting/accounting-and-fifo-spec.md §3` (Cash, Bank, Accounts Receivable, Accounts Payable, Sales, Purchase, Inventory Asset, COGS, Output/Input CGST/SGST/IGST/Cess, RCM Liability/Input Credit, Discount Allowed/Received, Bad Debts/Write-Off, Round-Off, TDS Payable/Receivable, TCS Payable/Receivable, Stock Adjustment Gain/Loss, Opening Balance Equity).
2. **11-Step Atomic `JournalPostingService` (`ACCT-RULE-02`) & Controlled Reversal (`JRN-001..004`):** No service enforces the 11-step `BEGIN IMMEDIATE` protocol (idempotency via `posting_key`, FY `Open` + date-in-range check, active posting-account validation, debit/credit balance, `>= 2` lines, atomic `CreateDraft` → `ReplaceDraftLines` → `MarkPosted`, `audit_logs` write) or controlled mirror-entry reversal (`PostingAction.Reverse`, `ReversedEntryId`, mandatory `reason` + `operator_id`).
3. **Master-Data Governance Services:** Direct repositories exist for `parties`, `items`/`item_categories`/`item_unit_conversions`, `units`, `accounts`, `tax_rates`, `expense_categories`, `document_series`, and `withholding_tax_rules`, but no Application services coordinate cross-table validation (e.g., validating `document_series` against FY `Locked` status, auditing sensitive master changes, validating GSTIN/PAN/state-code rules, or coordinating `items` base-unit conversion changes).
4. **Voucher Posting & Reversal Orchestrator (`Sale`, `Purchase`, `SalesReturn`, `PurchaseReturn`, `Expense`):** No service composes `IDocumentSeriesRepository.AllocateNextNumberAsync`, `IRoundingPolicyEngine`, `ILandedCostAllocator`, `IGstCalculationEngine`, `FifoStockValuationEngine`, `IStockLedgerRepository` (3-step `DB-02` write order + `items.cached_stock_quantity_scaled` sync), `IVoucherRepository`, `IJournalEntryRepository`, `IWithholdingEventRepository`, and `IAuditLogRepository` in one atomic `BEGIN IMMEDIATE` transaction.
5. **Payment, Settlement & Advance Orchestrator (`PAY-001..003`, `DEC-P9-05`):** No service composes `ISettlementCalculationEngine`, `IPaymentRepository` (including zero-cash `SettlementAdjustment`), `IVoucherRepository.UpdateSettlementCacheAsync`, `IWithholdingEventRepository`, and `IJournalEntryRepository`.
6. **Bank Contra Transfer, Stock Adjustment, Opening Balances/Stock & Event-Date Withholding Orchestrators (`STK-001..004`):** No services orchestrate `IBankTransferRepository`, `IStockAdjustmentRepository`, opening stock lot creation, or `WithholdingCalculationEngine` -> `IWithholdingEventRepository` posting.

### Area E — Architecture & Service-Level Testing Gaps
1. **Zero Application Service Test Suite:** Existing tests cover `LedgerDesk.Domain` & `LedgerDesk.Calculations` (`261` unit tests), `LedgerDesk.Persistence` & `LedgerDesk.DataAccess` (`255` integration tests), and `LedgerDesk.Desktop` (`23` startup/composition/architecture tests). There are **zero** tests for Application business workflows (`JRN-001..004`, `PAY-001..003`, `STK-001..004`, `FY-001..002`, audited `company_settings`, or company provisioning).
2. **Test Infrastructure Reuse:** `LedgerDesk.Integration.Tests` already provides proven temporary-workspace, migrated SQLite DB, `SqliteUnitOfWorkFactory`, and `WorkspaceMutexLock` patterns that can be reused for real end-to-end Application service tests against real SQLite triggers, while `LedgerDesk.Calculations.Tests` (or a new test folder / project if approved) can host pure mocked unit tests.
3. **Privacy / Sensitive-Data Logging Verification:** Existing tests verify PII-free repository exceptions and privacy-safe persistence logs; Phase 10 must extend this discipline to Application services (proving redacted `company_settings` values, party PII, and SQL/paths never leak into `audit_logs`, exceptions, or `ILogger` messages).

---

## 5. Proposed Phase 10 Scope & Explicit Exclusions

### 5.1 Proposed Phase 10 Scope (Application Business Logic & Accounting Engine)
Phase 10 builds the complete, pure-Application business service layer on top of Phase 9's Persistence/DataAccess foundation and `LedgerDesk.Calculations`:
1. **Governance & Workspace Lifecycle (`P10.1`):** Company registry CRUD + company workspace provisioning (DB creation, migration, initial profile, system Chart of Accounts seeding, initial FY, default document series), Financial-Year lifecycle controls (audited Lock/Reopen, locked-FY immutability, date-range-shrink protection, `document_series` locked-FY guard), and Audited Company Settings (`PO-2` atomic `audit_logs` + typed validation + sensitive-value redaction).
2. **Core GL Engine (`P10.2`):** 11-step atomic `JournalPostingService` (`ACCT-RULE-02`), manual journals, opening balance / opening stock posting, and controlled reversal engine (`JRN-001..004`).
3. **Master-Data Application Services (`P10.3`):** Application services for Accounts, Parties, Items/Categories/Units/Conversions, Tax Rates, Expense Categories, Withholding Tax Rules, and FY-guarded Document Series management.
4. **Transactional Posting Orchestrators — Wave 1 (`P10.4`):** Voucher draft/validate/post/reverse services (`Sale`, `Purchase`, `SalesReturn`, `PurchaseReturn`, `Expense`) integrating GST, rounding, landed-cost allocation, FIFO inventory lots, document-series numbering, and GL posting.
5. **Transactional Posting Orchestrators — Wave 2 (`P10.5`):** Payment/Receipt/Zero-Cash Settlement Adjustment posting & reversal, Bank Contra Transfer posting & reversal, Stock Adjustment posting & reversal, and event-date TDS/TCS withholding orchestration.
6. **Phase 10 Composition Wiring, End-to-End Accounting Reconciliation & Closeout (`P10.6`):** Desktop DI registration of all Phase 10 services, full acceptance verification (`JRN-001..004`, `PAY-001..003`, `STK-001..004`, `FY-001..002`), architecture tests, and Phase 10 closeout documentation.

### 5.2 Explicit Exclusions (Strictly Outside Phase 10)
1. **WPF UI Screens, ViewModels, Dialogs & Navigation Shell** (deferred to Phase 11 / Milestone M5+ Presentation).
2. **Reporting Queries, QuestPDF Invoice/Report Layouts, ClosedXML Excel Exports & GSTR-1/3B JSON/CSV Exports** (deferred to Reporting / M6b; `ReportExportCoordinator.cs` remains untouched in Phase 10).
3. **Deferred v1.1+ Features Locked by Prior PO Decisions:** Cheques/PDC (`PO-1`), Cash Flow Statement (`PO-2`), Legacy Data Migration (`PO-4`).
4. **`TAX-GATE-01` Statutory Rate Approval / Production Statutory Rate Seeding:** Phase 10 will wire the generic, rule-driven `WithholdingCalculationEngine` and `IWithholdingTaxRuleRepository` / `IWithholdingEventRepository` without hardcoding unapproved statutory rate tables or claiming `TAX-GATE-01` closure.
5. **Redesigning or Weakening Phase 9 Persistence / Security Guarantees:** No changes to `WorkspacePathGuard`, `WorkspaceMutexLock`, `SqliteConnectionFactory`, `SqliteMigrationRunner`, `WorkspaceBackupService`, `WorkspaceRestoreService`, `WorkspaceRecoveryService`, or `DesktopStartupCoordinator` startup safety contracts.
6. **Silent Schema Mutations:** No unapproved SQLite schema or migration changes.

---

## 6. Dependency-Aware Phase 10 Milestone Breakdown

```text
P10.1 (Company Provisioning, COA Seeding, FY Controls, Audited Company Settings & App Core Plumbing)
  │
  ├──► P10.2 (11-Step JournalPostingService, Manual Journals, Opening Balances/Stock & Controlled Reversal)
  │      │
  │      ├──► P10.4 (Voucher Posting & Reversal: Sale, Purchase, Returns, Expense + GST + FIFO + Landed Cost)
  │      │      │
  │      │      └──► P10.5 (Payments/Settlements, Bank Transfers, Stock Adjustments & Event-Date Withholding)
  │      │             │
  └──► P10.3 (Master-Data Services & FY-Guarded Document Series) ──┘
                                                                   │
                                                                   ▼
                                           P10.6 (Desktop DI Wiring, E2E Accounting Reconciliation & P10 Closeout)
```

| Milestone | Scope | Primary Dependencies | Schema Migration Needed? |
|---|---|---|---|
| **P10.1** | Application governance foundation: `ApplicationExceptions`, `TimeProvider` usage, `ICompanyRegistryRepository` CRUD expansion, `CompanyProvisioningService` + `SystemChartOfAccountsSeeder`, `FinancialYearService` (audited Lock/Reopen, locked-FY edit guard, date-range-shrink guard), `CompanySettingsService` (`PO-2` atomic `audit_logs` + typed validation + redaction), `DocumentSeriesService` (FY-locked guard `UQ-P93B3-02`), and Desktop DI registration for P10.1 services | Phase 9 baseline (`b2fba7a`) | **No** *(uses existing `registry.db` v1 and `company.db` v2 tables & triggers)* |
| **P10.2** | Core Accounting Engine: 11-step atomic `JournalPostingService` (`ACCT-RULE-02`), idempotency via `posting_key`, manual journal posting, controlled mirror reversal (`JRN-001..004`), opening balance & opening stock posting | `P10.1` (system COA, FY validation, audit conventions) | **No** *(to be re-verified in P10.2 preflight)* |
| **P10.3** | Master-Data Application Services: `AccountService`, `PartyService`, `ItemCatalogService` (categories, units, items, atomic base-unit/conversion changes), `TaxRateService`, `ExpenseCategoryService`, `WithholdingTaxRuleService`, `CompanyProfileService` | `P10.1` | **No** *(to be re-verified in P10.3 preflight)* |
| **P10.4** | Transactional Orchestrators Wave 1: `VoucherPostingService` (Sale, Purchase, SalesReturn, PurchaseReturn, Expense; Forward & RCM GST; Largest-Remainder landed-cost allocation; FIFO lot creation/consumption/restoration & `cached_stock_quantity_scaled` sync; GL posting; controlled reversal) | `P10.1`, `P10.2`, `P10.3`, `LedgerDesk.Calculations` | **No** *(to be re-verified in P10.4 preflight)* |
| **P10.5** | Transactional Orchestrators Wave 2: `PaymentPostingService` (Receipt, Payment, zero-cash `SettlementAdjustment`, advances, voucher cache updates), `BankTransferPostingService`, `StockAdjustmentPostingService`, `WithholdingService` (event-date TDS/TCS) | `P10.2`, `P10.4`, `LedgerDesk.Calculations` | **No** *(to be re-verified in P10.5 preflight)* |
| **P10.6** | Complete Phase 10 Desktop DI wiring, calculation-engine composition verification, full end-to-end accounting reconciliation tests (`JRN-001..004`, `PAY-001..003`, `STK-001..004`, `FY-001..002`), and Phase 10 engineering closeout documentation | `P10.1`–`P10.5` | **No** |

---

## 7. Proposed Implementation Sequence (First Bounded Milestone: `P10.1`)

`P10.1` is proposed as the first strictly bounded, independently testable Phase 10 milestone because every downstream accounting engine (`P10.2`–`P10.5`) depends on provisioned companies with seeded system accounts, guarded financial years, audited settings, and FY-locked document-series enforcement:

1. **Step 1 — Application Error & Audit Serialization Contracts:** Define sanitized `ApplicationValidationException`, `BusinessRuleViolationException`, `EntityNotFoundException`, and `FinancialYearLockedException` (derived from a common `ApplicationServiceException` base) plus a deterministic canonical audit JSON helper with redaction support.
2. **Step 2 — Registry CRUD & Company Provisioning (`registry.db` + `company.db`):** Extend registry access (subject to **DEC-P10-02**) to support initializing `registry.db` when requested explicitly, registering a canonical UUID v4 company row, listing/reading/updating company metadata (`company_name`, `is_active`, `last_opened_at`), and implementing `CompanyProvisioningService` (acquires `IWorkspaceLock` once, initializes/migrates `registry.db` if needed, registers company in `registry.db`, creates & migrates `Companies/<uuid>/company.db` to v2, seeds `company_profile`, seeds system COA via `SystemChartOfAccountsSeeder`, creates initial open default FY, seeds default `document_series`, and appends initial `audit_logs` entry — rolling back/cleaning up safely on failure).
3. **Step 3 — Financial-Year Governance (`FinancialYearService`):** Implement create, update-metadata, set-default, lock, and privileged reopen workflows inside `BEGIN IMMEDIATE` transactions:
   - Reject metadata edits (`label`, `start_date`, `end_date`) on `Locked` FYs.
   - Reject date-range shrinking when any persisted `vouchers`, `payments`, `bank_transfers`, `stock_adjustments`, `stock_movements`, `journal_entries`, or `withholding_events` in that FY falls outside the proposed `[start_date, end_date]` (via read-only range check or dedicated query).
   - Require non-empty `reason` and `operator_id` on both `LockAsync` and `ReopenAsync`, enforce `lock_date` invariants (`Locked` sets `lock_date`, `Reopen` clears `lock_date`), apply the PO-approved unposted-draft policy (**DEC-P10-05**), and write an atomic `audit_logs` record in the same transaction.
4. **Step 4 — Audited Company Settings (`CompanySettingsService` — `PO-2`):** Implement `GetAsync`, `GetAllAsync`, `UpsertAsync`, and `DeleteAsync`:
   - Validate key format and strict value-type parsing (`String`, `Integer`, `Boolean`, `Json`).
   - Execute `ICompanySettingsRepository` mutation + `IAuditLogRepository.AppendAsync` inside one `BEGIN IMMEDIATE` transaction (recording `Create`/`Update`/`Delete`, `previous_state_json`, `new_state_json`, `reason`, `operator_id`).
   - Apply the PO-approved redaction policy (**DEC-P10-04**) so sensitive values are replaced with `[REDACTED]` in `audit_logs`, exceptions, and logs.
5. **Step 5 — FY-Locked Document Series Service (`DocumentSeriesService` — `UQ-P93B3-02`):** Wrap `IDocumentSeriesRepository` lifecycle mutations (`Create`, `UpdateMetadata`, `AdvanceNextNumber`, `SetDefault`, `Retire`, `DeleteIfUnused`, `AllocateNextNumber`) with mandatory `IFinancialYearRepository` `Open`-status verification inside the active transaction, plus optional `audit_logs` recording on retirement/prefix changes.
6. **Step 6 — Desktop DI Wiring & Comprehensive Integration/Unit Tests:** Register the `P10.1` services (and `TimeProvider.System`) in `LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs`, update `VerifySmokeTestComposition` & `CompositionRootAndLoggingTests`, and add focused integration tests covering every invariant, rollback, redaction, and privacy requirement.

---

## 8. Proposed Exact File Allowlist for `P10.1` (DRAFT — NOT AUTHORIZED)

> **Status:** Proposed allowlist only, subject to Product Owner review and resolution of `DEC-P10-01`..`DEC-P10-06`. Exact file count (`16` files: `5` modified + `11` new) will be locked in a subsequent P10.1 preflight revision once PO decisions are confirmed.

### Proposed Modified Files (`5`)
| # | File Path | Proposed Scope |
|---|---|---|
| 1 | `src/LedgerDesk.Application/Abstractions/ICompanyRegistryRepository.cs` | Add `CompanyRegistryRecord` and registry CRUD methods *(or keep read-only if **DEC-P10-02** chooses Option B)* |
| 2 | `src/LedgerDesk.DataAccess/Repositories/CompanyRegistryRepository.cs` | Implement registry CRUD via `IUnitOfWorkFactory` / `ISqliteTransactionContext` (preserving `WorkspacePathGuard` containment and `DEC-P95-02` no-auto-create startup rule) |
| 3 | `src/LedgerDesk.Application/Abstractions/Repositories/IFinancialYearRepository.cs` | Add read-only helper `GetTransactionalDateBoundsAsync(IUnitOfWork, long financialYearId, ...)` (checking min/max persisted dates across FY-scoped tables for range-shrink protection) |
| 4 | `src/LedgerDesk.DataAccess/Repositories/FinancialYearRepository.cs` | Implement `GetTransactionalDateBoundsAsync` using parameterized SQL over the 7 FY-scoped transactional tables + unposted-draft count query |
| 5 | `src/LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs` | Register `TimeProvider.System` and P10.1 Application services (`ICompanyProvisioningService`, `IFinancialYearService`, `ICompanySettingsService`, `IDocumentSeriesService`) and verify in `VerifySmokeTestComposition` |

### Proposed New Files (`11`)
| # | File Path | Proposed Scope |
|---|---|---|
| 6 | `src/LedgerDesk.Application/Abstractions/ApplicationExceptions.cs` | Sanitized Application validation, business-rule, not-found, and FY-locked exception types |
| 7 | `src/LedgerDesk.Application/Abstractions/Services/ICompanyProvisioningService.cs` | Company registration, listing, workspace provisioning, and status/last-opened management contracts |
| 8 | `src/LedgerDesk.Application/Abstractions/Services/IFinancialYearService.cs` | Financial-year create, metadata update, default switch, audited lock, and audited privileged reopen contracts |
| 9 | `src/LedgerDesk.Application/Abstractions/Services/ICompanySettingsService.cs` | Typed, audited, redacted company-settings read/upsert/delete contracts (`PO-2`) |
| 10 | `src/LedgerDesk.Application/Abstractions/Services/IDocumentSeriesService.cs` | FY-locked guarded document-series lifecycle & allocation service contracts (`UQ-P93B3-02`) |
| 11 | `src/LedgerDesk.Application/Services/SystemChartOfAccountsSeeder.cs` | Deterministic seeder for mandatory `is_system = 1` Chart of Accounts rows aligned with `accounting-and-fifo-spec.md §3` |
| 12 | `src/LedgerDesk.Application/Services/CompanyProvisioningService.cs` | Workspace-locked company creation/migration/seeding orchestrator |
| 13 | `src/LedgerDesk.Application/Services/FinancialYearService.cs` | Audited FY lifecycle & date-range-shrink/locked-FY enforcement |
| 14 | `src/LedgerDesk.Application/Services/CompanySettingsService.cs` | Atomic `company_settings` + `audit_logs` + redaction + typed validation |
| 15 | `src/LedgerDesk.Application/Services/DocumentSeriesService.cs` | FY-status guarded wrapper over `IDocumentSeriesRepository` |
| 16 | `tests/LedgerDesk.Integration.Tests/Application/Phase10GovernanceServicesTests.cs` | End-to-end integration tests for provisioning, COA seeding, FY controls, audited/redacted settings, FY-locked document series, and rollback atomicity |

*(Note: `tests/LedgerDesk.Desktop.Tests/Composition/CompositionRootAndLoggingTests.cs` will also need a small assertion update if P10.1 services are wired into Desktop DI in `P10.1` vs. deferred to `P10.6`; see **DEC-P10-01**.)*

---

## 9. Database & Schema Implications

**Result of Read-Only Schema Audit:** **ZERO database schema changes or migrations are required for `P10.1`** (and none are currently anticipated for `P10.2`–`P10.6`).

Verification against `docs/database/registry-schema.sql` (v1) and `docs/database/company-schema.sql` (v2):
- `registry.db` v1 already defines `companies` (UUID v4 `company_id`, canonical `database_path`, `company_name`, `created_at`, `updated_at`, `is_active`, `last_opened_at`) and immutable identity triggers.
- `company.db` v2 already defines `company_profile`, `company_settings`, `financial_years`, `document_series` (with `allocated_count` from migration `0002`), `audit_logs` (append-only triggers), `accounts` (`is_system`, `is_posting_account`, `account_type`, `normal_balance`), and all 15 transactional tables with `54` triggers.
- Neither `0001_InitialRegistry.sql`, `0001_InitialCompany.sql`, nor `0002_DocumentSeriesLifecycle.sql` needs modification or checksum changes.
- Any future Phase 10 finding that would require a schema migration (e.g., if the PO later elects to add a SQLite trigger blocking `document_series` writes on locked FYs rather than Application-layer enforcement) would require explicit Product Owner approval in a dedicated migration plan.

---

## 10. Required Product Owner Decisions (ALL EXPLICITLY OPEN)

No decision below has been made on the Product Owner's behalf. Each must be explicitly resolved before locking the P10.1 implementation plan:

### `DEC-P10-01` — Phase 10 Milestone Pacing & Desktop DI Wiring Cadence
- **Question:** Should Phase 10 execute incrementally in bounded milestones (`P10.1` through `P10.6`), and should Desktop DI registration occur incrementally per milestone or centrally in `P10.6`?
- **Option A (Recommended):** Execute incrementally (`P10.1`–`P10.6`), registering each milestone's newly introduced Application services in `LedgerDesk.Desktop/Composition/ServiceCollectionExtensions.cs` within that same milestone (with `CompositionRootAndLoggingTests` updated alongside). *Pros:* No dead/unwired services, continuous smoke-test verification, bounded reviewable diffs. *Cons:* Touches `ServiceCollectionExtensions.cs` once per milestone.
- **Option B:** Execute `P10.1`–`P10.5` purely inside Application/DataAccess/Tests and defer all Desktop DI wiring to `P10.6`. *Pros:* Zero Desktop diffs until `P10.6`. *Cons:* Services remain unwired in the real composition root until the end.

### `DEC-P10-02` — Company Registry CRUD Contract Design
- **Question:** How should registry write/list operations (`companies` table in `registry.db`) be exposed?
- **Option A (Recommended):** Extend the existing `ICompanyRegistryRepository` and `CompanyRegistryRepository` with `CreateAsync`, `GetByIdAsync`, `ListAllAsync`, `UpdateMetadataAsync`, `SetActiveAsync`, and `TouchLastOpenedAsync`, keeping `IsRegistryInitializedAsync` and `GetRegisteredCompanyCountAsync` unchanged and strictly preserving `DEC-P95-02` (startup never auto-creates `registry.db`; creation occurs only via explicit `CompanyProvisioningService`). *Pros:* Single cohesive repository per table matching all 20 company repositories. *Cons:* Modifies an existing P9.1 interface/class.
- **Option B:** Keep `ICompanyRegistryRepository` strictly read-only and introduce a separate `ICompanyRegistryWriteRepository`. *Pros:* Zero edits to existing P9.1 interface. *Cons:* Splits one 7-column table across two interfaces, diverging from the single-repository pattern used across the codebase.

### `DEC-P10-03` — Wiring `LedgerDesk.Calculations` Engines Without Violating `ArchitectureBoundaryTests`
- **Question:** `LedgerDesk.Desktop` intentionally does **not** reference `LedgerDesk.Calculations`, and `LedgerDesk.Application` currently has no `Microsoft.Extensions.DependencyInjection` dependency. How should Phase 10 (`P10.4`–`P10.5`) wire the six stateless calculation engines into Application services?
- **Option A (Recommended):** Create a lightweight, zero-package `ApplicationCalculationEngines` / factory facade inside `LedgerDesk.Application` (providing default stateless instances of all 6 engines while keeping constructors injectable for unit tests). *Pros:* Zero new NuGet packages in `LedgerDesk.Application`, zero `.csproj` edits, `ARCH-TEST-01..06` and MSBuild DAG remain 100% unchanged. *Cons:* Slightly less idiomatic than `IServiceCollection` extension methods.
- **Option B:** Add `Microsoft.Extensions.DependencyInjection.Abstractions` to `LedgerDesk.Application.csproj` and expose `services.AddLedgerDeskApplicationServices()` inside `LedgerDesk.Application`. *Pros:* Standard .NET DI module pattern; keeps `Desktop` free of `Calculations` reference. *Cons:* Adds one NuGet abstraction package to `LedgerDesk.Application.csproj` (must confirm `ARCH-TEST-03` still passes — it does, since `Microsoft.Extensions.DependencyInjection.Abstractions` is not in the forbidden list).
- **Option C:** Add a direct `ProjectReference` from `LedgerDesk.Desktop` to `LedgerDesk.Calculations` and update `ArchitectureBoundaryTests`. *Pros:* Direct registration in `ServiceCollectionExtensions`. *Cons:* Weakens the authoritative project-reference matrix.

### `DEC-P10-04` — `company_settings` Sensitive-Value Redaction Policy (`PO-2`)
- **Question:** How should `CompanySettingsService` classify sensitive setting keys for redaction in `audit_logs`, exceptions, and diagnostic logs?
- **Option A (Recommended):** Explicit **conservative default-redact / allowlist + denylist hybrid**: maintain a case-insensitive denylist of sensitive key substrings (`secret`, `password`, `passphrase`, `token`, `apikey`, `api_key`, `credential`, `privatekey`, `private_key`, `certificate`, `pfx`, `pin`, `auth`, `webhook`) **plus** an explicit optional `isSensitive` flag / key-registry classification; whenever a key matches, store `"[REDACTED]"` (never the plaintext value, and optionally a non-reversible indicator that the value changed) in `audit_logs.previous_state_json` / `new_state_json`, and never log any setting value (sensitive or non-sensitive) to Serilog or exception messages. *Pros:* Fail-safe against accidental secret leakage while preserving full auditability for non-sensitive accounting settings (e.g., rounding mode, default print template, GST invoice prefix preferences). *Cons:* Requires maintaining the key classification list as new settings are introduced.
- **Option B:** Redact **all** `company_settings` values in `audit_logs` unconditionally (logging only key name, value type, operation, timestamp, operator, and reason). *Pros:* Zero risk of leaking any setting value into `audit_logs`. *Cons:* Auditors cannot inspect before/after values of benign accounting configuration changes (such as rounding policy changes).

### `DEC-P10-05` — Financial-Year Lock Behavior When Unposted `Draft`/`Validated` Documents Exist
- **Question:** When a user invokes `IFinancialYearService.LockAsync(companyId, financialYearId, reason, operatorId)`, what should happen if unposted `Draft` or `Validated` rows still exist in `vouchers`, `payments`, `bank_transfers`, `stock_adjustments`, `journal_entries`, or `withholding_events` for that FY?
- **Option A (Recommended):** **Fail closed — block locking** with a `BusinessRuleViolationException` reporting counts by document type until all `Draft`/`Validated` documents in that FY are either posted or deleted/cancelled. *Pros:* Prevents stranded uneditable drafts inside a locked FY and closes the Draft-child-trigger gap completely. *Cons:* Operator must clean up or post drafts before closing a year.
- **Option B:** Allow locking even with `Draft`/`Validated` documents present, and enforce Application-level `FY_LOCKED` checks on all Draft mutations/deletes. *Pros:* Permits locking immediately without touching drafts. *Cons:* Leaves orphaned unposted drafts in a locked FY.

### `DEC-P10-06` — `document_series` Locked-FY Enforcement Layer (`UQ-P93B3-02`)
- **Question:** Should `document_series` mutations on a `Locked` financial year be enforced in `DocumentSeriesService` (Application layer) only, or also via a new SQLite company migration (`0003`)?
- **Option A (Recommended for `P10.1`):** Enforce in `DocumentSeriesService` (Application layer) inside the active `BEGIN IMMEDIATE` transaction, keeping `company.db` at schema v2 with zero migrations in `P10.1`. *Pros:* Preserves frozen v2 schema and avoids migration churn during Application-layer rollout. *Cons:* Direct low-level repository calls bypassing `DocumentSeriesService` are not DB-trigger blocked.
- **Option B:** Add Company Migration `0003` with SQLite `FY_LOCKED` triggers on `document_series` alongside `DocumentSeriesService` enforcement. *Pros:* Defense-in-depth at DB layer. *Cons:* Adds migration scope and expands allowlist into `LedgerDesk.Persistence` and `docs/database/company-schema.sql`.

---

## 11. Required Test Strategy, Acceptance Criteria, Risks & Non-Authorization

### 11.1 Required Test Strategy (for `P10.1` and Subsequent Phase 10 Milestones)
1. **Build Gate:** `dotnet build LedgerDesk.sln -c Debug /warnaserror` — `0` warnings, `0` errors.
2. **Architecture Gate:** All `7 / 7` `ArchitectureBoundaryTests` (`ARCH-TEST-01..06` + Acyclic MSBuild DAG) must remain green.
3. **Real-SQLite Integration Tests (`LedgerDesk.Integration.Tests`):**
   - Company provisioning end-to-end (fresh workspace -> `registry.db` + `Companies/<uuid>/company.db` v2 + `company_profile` + system COA + default open FY + default document series + initial `audit_logs`), plus rollback/cleanup on injected failure and cross-company isolation.
   - Financial-year governance (`FY-001`, `FY-002`): overlap rejection, locked-FY metadata edit rejection, date-range-shrink rejection when transactional dates exist, mandatory `reason` & `operator_id` on Lock/Reopen, `lock_date` invariants, atomic `audit_logs` verification, rollback leaving zero `audit_logs`, and unposted-draft lock policy per `DEC-P10-05`.
   - Company settings audit (`PO-2`): typed validation across all 4 `CompanySettingValueType` values, atomic `company_settings` + `audit_logs` write on Create/Update/Delete, rollback producing zero `audit_logs`, sensitive-key redaction per `DEC-P10-04`, and zero value leakage in exceptions or captured `ILogger` messages.
   - Document series FY-locked guard (`UQ-P93B3-02`): rejecting create, metadata update, advance, default switch, retire, delete, and number allocation when the target FY is `Locked`, while allowing them when `Open` or `Reopened`.
4. **Composition & Smoke Tests (`LedgerDesk.Desktop.Tests`):** Verify every newly registered service resolves cleanly and `IUnitOfWork` remains unregistered (`DEC-P95-05`), plus full solution regression suite (`>= 539` existing tests passing with `0` regressions).

### 11.2 Acceptance Criteria for Entering `P10.1` Implementation
Implementation of `P10.1` may begin **only** after:
1. Product Owner reviews this Rev 0 preflight plan and resolves `DEC-P10-01` through `DEC-P10-06`.
2. A finalized `P10.1` preflight plan locks the exact file allowlist and test matrix reflecting those decisions.
3. Product Owner grants explicit written implementation authorization for `P10.1`.

### 11.3 Key Risks & Mitigations
| Risk | Impact | Mitigation |
|---|---|---|
| **Partial company provisioning failure** (e.g., `registry.db` row committed, then company DB creation/seeding fails) | Orphaned `companies` row or unmigrated `company.db` | Hold `IWorkspaceLock` for the entire provisioning sequence; create/migrate/seed `company.db` or validate atomically before finalizing `companies` row (or compensate/clean up failed company directory on error) and test injected failures. |
| **Sensitive settings leaking into `audit_logs` or logs** | Privacy/security breach | Enforce `DEC-P10-04` redaction before serializing `audit_logs` JSON; never log raw `SettingValue` to `ILogger` or exception text; prove via negative log/audit assertions. |
| **FY date-range shrinking orphaning posted transactions** | Corrupted period reporting & trigger mismatch | Run parameterized transactional date-bounds query across all 7 FY-scoped tables inside the same `BEGIN IMMEDIATE` transaction before updating `financial_years`. |
| **Breaking `ARCH-TEST-01..06` or MSBuild DAG** | Architecture boundary regression | Keep `LedgerDesk.Application` free of Persistence/DataAccess/SQLite/Dapper; resolve Calculation-engine wiring via `DEC-P10-03` Option A or B; run `ArchitectureBoundaryTests` on every milestone. |
| **Premature statutory compliance claims** | Regulatory risk | Keep `TAX-GATE-01` explicitly OPEN across all Phase 10 milestones; never hardcode unapproved production TDS/TCS rate tables. |

### 11.4 Mandatory Compliance & Non-Authorization Statement
- **`TAX-GATE-01` Status:** **EXPLICITLY OPEN.** Chartered Accountant / statutory practitioner review remains mandatory prior to any production release of LedgerDesk.
- **Implementation Authorization:** **NOT GRANTED.** This Revision 0 document is a strictly read-only technical preflight and proposed plan. Zero application files have been created, modified, staged, committed, or pushed.

