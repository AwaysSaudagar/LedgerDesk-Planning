# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 9)

**Document ID:** `PREFLIGHT-P10-REV9`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Implementation, Schema Migration, Auth/Authorization & Production-Readiness Authorization:** **NOT GRANTED** *(All proposed schema, migration, audit, identity/authorization policy, reconciliation, and implementation items require separate explicit Product Owner approval and written authorization.)*
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`, `DEC-P10-07.2`, `DEC-P10-07.3`, `DEC-P10-07.4`, `DEC-P10-07.5`, `DEC-P10-07.6`, `DEC-P10-07.7`):** **ALL EXPLICITLY OPEN / NOT APPROVED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Historical Preservation, Verified Baselines & Revision History

### 1.1 Preservation Statement
- Revisions 0 through 8 ([Rev0](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Rev1](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Rev2](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), [Rev3](./Phase10-ReadOnly-Preflight-Plan-Rev3.md), [Rev4](./Phase10-ReadOnly-Preflight-Plan-Rev4.md), [Rev5](./Phase10-ReadOnly-Preflight-Plan-Rev5.md), [Rev6](./Phase10-ReadOnly-Preflight-Plan-Rev6.md), [Rev7](./Phase10-ReadOnly-Preflight-Plan-Rev7.md), and [Rev8](./Phase10-ReadOnly-Preflight-Plan-Rev8.md)) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 9 document supersedes Revision 8 solely as the active proposed planning specification resolving the two final P3 Shape B actor-consistency and already-Ready Registry verification review findings.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `39033b8ec7afa7be5cee5458cd3739563931a1af` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev9.md`) |

### 1.3 Revision History (Changes from Revision 8 to Revision 9)
| Correction | Revision 8 Finding Addressed | Resolution in Revision 9 |
|---|---|---|
| **Correction A — Shape B Actor Consistency & Authorization Evidence** | Revision 8 allowed a Shape B retry without specifying what happens when Operator A commits `ProvisionRepairAuthorized`, the process crashes before Registry Tx B, and Operator B retries — risking silent activation under a different actor while leaving ambiguous audit attribution. | Distinguished all 6 actor/audit concepts (actor identifier, identity source, authentication status, authorization mechanism, explicit confirmation, audit attribution); compared **Option A (Same-Actor Retry Required — Recommended)** vs. **Option B (Different-Actor Retry with `ProvisionRepairRetryAuthorized`)** vs. **Option C (Append-Only Cancel & Restart)** across all 8 required dimensions; locked exhaustive 16-point Shape B audit verification; surfaced **`DEC-P10-07.6` (OPEN)**; added all **12 required deterministic tests** (§2.4.2, §5, §6). |
| **Correction B — Already-Ready Registry Recovery Verification** | Revision 8 permitted recognizing an already-Ready Registry row after a crash following Tx B without defining a complete independent 5-domain verification checklist, risking false recovery success if Registry `Ready` lacked valid `ProvisionRepairAuthorized` or consistent company/seed evidence. | Split Phase 2 explicitly into **Branch 1 (`Provisioning`, `is_active = 0`)** and **Branch 2 (`Ready`, `is_active = 1` — strictly read-only post-commit reconciliation)**; defined the complete **5-domain independent verification checklist** (Registry identity, Company DB identity & integrity, Original seed integrity, Exhaustive Shape B recovery authorization audit, Operational consistency); authored the complete **16-row Registry × Audit outcome matrix**; prohibited rerunning transitions, rolling back `Ready -> Provisioning`, or mutating/fabricating audit rows; defined explicit manual-investigation outcome; surfaced **`DEC-P10-07.7` (OPEN)**; analyzed all **5 cross-interaction scenarios (A–E)**; added all **16 required deterministic tests** (§2.4.3, §2.4.6, §5, §6). |

---

## 2. Verified Source Facts, Ownership Design & Hardened P3 Recovery Protocol

### 2.1 Verified Current Application Facts (`C:\LedgerDesk_repo\LedgerDesk` @ `b2fba7a`)
*Every fact below is verified directly against existing source files in `C:\LedgerDesk_repo\LedgerDesk` and is strictly separated from proposed Phase 10 design (§2.2–§6).*

1. **Registry Schema & Read-Only Repository (`docs/database/registry-schema.sql`, `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`):**
   - `companies` (`registry-schema.sql:62-91`) columns: `company_id` (36-char lowercase UUID v4 `PRIMARY KEY`), `company_name` (`NOT NULL`, trimmed length `>= 1`), `database_path` (`NOT NULL UNIQUE`, `CHECK (database_path = 'Companies/' || company_id || '/company.db')`), `created_at`, `updated_at`, `is_active` (`0` or `1`), `last_opened_at` (`NULL`able).
   - `trg_companies_immutable_identity_update` (`L83-91`) makes `company_id`, `database_path`, and `created_at` immutable after insert.
   - `ICompanyRegistryRepository` (`src/LedgerDesk.Application/Abstractions/ICompanyRegistryRepository.cs:7-16`) and `CompanyRegistryRepository` (`src/LedgerDesk.DataAccess/Repositories/CompanyRegistryRepository.cs:14-63`) currently expose read-only probes ONLY (`WorkspaceRootDirectory`, `LogDirectory`, `IsRegistryInitializedAsync`, `GetRegisteredCompanyCountAsync`).
   - `companies` does **not** currently have a `provisioning_state` column in Registry v1 (proposed in Registry Migration `0002` under `DEC-P10-07` Option A — OPEN).
2. **Company Profile & Audit Log Contracts (`ICompanyProfileRepository.cs`, `IAuditLogRepository.cs`, `AuditLogRepository.cs`, `company-schema.sql`):**
   - `company_profile` singleton (`profile_id = 1`, `ICompanyProfileRepository.cs:8-55`) stores `CompanyName`, `TradeName`, `EntityType`, `PriorFyTurnoverBand`, address/state/country, `GstRegistrationType`, `AatoTier`, `Gstin`/`Pan`/`Tan`, currency/FY fields, `CreatedAtUtc`, `UpdatedAtUtc`.
   - `audit_logs` (`company-schema.sql:207-231`, `IAuditLogRepository.cs:6-59`, `AuditLogRepository.cs:12-189`) is strictly append-only (`trg_audit_logs_append_only_update` & `trg_audit_logs_append_only_delete` raise `AUDIT_IMMUTABLE`). Columns: `audit_log_id`, `entity_type`, `entity_id`, `operation` (unconstrained PascalCase `TEXT NOT NULL`), `occurred_at`, `previous_state_json`, `new_state_json`, `reason`, `operator_id`.
3. **Existing P9.4 Crash Recovery Boundary (`WorkspaceRecoveryService.cs`, `WorkspaceOperationsJournal.cs`, `IWorkspaceRecoveryService.cs`, `WorkspaceBackupContracts.cs`, `IWorkspaceLock.cs`, `DesktopStartupCoordinator.cs`):**
   - `WorkspaceRecoveryService.RecoverWorkspaceAsync(IWorkspaceLockHandle, CancellationToken)` (`L100-177`) verifies `registry.db` integrity read-only first (`REGISTRY_CORRUPT` fails closed without acknowledging abandoned lock), commits each `workspace_operations_log` transition in its own `BEGIN IMMEDIATE` transaction (`WorkspaceOperationsJournal.cs:615-751, 1047`), never mutates `companies` directly during recovery, writes **zero** rows to `company.db` `audit_logs`, and may restore `.pre-restore` or run pending forward company migrations (`L748-750`) during `Restore` recovery.
4. **Verified Absence of Authentication & Authorization Subsystems:**
   - Zero authentication, user/session, role, permission, or Windows-identity abstractions exist anywhere in `src/` or schemas; only nullable plain-text `audit_logs.operator_id` and `stock_adjustments.operator_id` exist.
5. **Preserved Verified Facts (Rev 2–8):**
   - `FinancialYearStatus` strictly `Open = 0` / `Locked = 1`; `DocumentSeriesType` (`10`), `DocumentSeriesResetPolicy` (`2`), `CompanySettingValueType` (`4`), `WorkspaceOperationType` (`2`); `60/60` `CHECK IN` drift guard; `30`-table `company-schema.sql`; `<InternalsVisibleTo>` precedent (`LedgerDesk.Persistence.csproj:23`); 7-project acyclic DAG (`ArchitectureBoundaryTests.cs:202-211`); `4` existing Phase 9 test files using raw `INSERT INTO companies`; `AuditPayloadSerializer` proposed in `P10.1a`.

---

### 2.2 Preserved Provisioning Recovery, Ownership, Commitment & SQLite Boundaries (Rev 5–8)
- Separate SQLite files (`registry.db` and `Companies/<uuid>/company.db`, `ATTACH` prohibited) cannot share one atomic SQLite transaction; automatic recovery NEVER treats `is_active = 0` as incomplete provisioning.
- **`DEC-P10-07` (OPEN):** Option A *(Recommended — Registry Migration `0002` adds `companies.provisioning_state`)* vs. Option B (Registry v1 unchanged) vs. Option C (`workspace_operations_log`, not recommended).
- **`DEC-P10-07.2` (OPEN):** Option 3 *(Recommended — No Durable Commitment)* vs. Option 1 (Unkeyed SHA-256 integrity-only cleared on `Ready`) vs. Option 2 (HMAC-SHA-256, not recommended).
- **`DEC-P10-07.3` (OPEN):** Path 2A (restore-restricted direct `'Ready'` insert guard; `29` files) vs. Path 2B (state-invariant guards only; `25` files). Direct external SQL `UPDATE companies SET provisioning_state = 'Ready', is_active = 1` remains outside the supported trust boundary.
- **Application-Level Ownership Boundary (Rev 6–8):** Public `ICompanyRegistryRepository` exposes read & `Ready`-company lifecycle ONLY; `internal interface ICompanyProvisioningRegistryStore` (`Application`) + `internal sealed class CompanyProvisioningRegistryStore` (`DataAccess`) are wired privately inside `ServiceCollectionExtensions` factory lambda for `ICompanyProvisioningService`, NEVER registered in `IServiceCollection`, and enforced by `ArchitectureBoundaryTests`.
- **Exhaustive 30-Table `S0`/`S1`/`S2` Inventory & P0/P1/P2/P3 Classification:** `1` `schema_migrations` + `5` seed tables + `24` Category 3 tables (`COUNT(*) = 0` in `S0` and `S1`).

---

### 2.3 Preserved Rev 7–8 P3 Safeguards (Lock Lifetimes, Actor-Neutral Phase 1, Fresh Phase 2 Auth & Category A vs. B Boundary)
- **Truthful Recovery Audit Event (`ProvisionRepairAuthorized`):** Committed in `company.db` Tx A *before* separate `registry.db` Tx B; records that P3 eligibility, original seed integrity, explicit company-targeted confirmation, and fresh Phase 2 authorization policy passed and audit preparation committed — **never** claims Registry activation succeeded (`DEC-P10-07.5` OPEN, recommending NO separate `ProvisionRepairCompleted` event).
- **Separate Lock Lifetimes:** Phase 1 (`InspectP3RecoveryCandidateAsync`) acquires `lock #1`, builds immutable non-PII `(P3RecoveryReviewSummary, OriginalSeedReviewFingerprint)`, closes all connections, and releases `lock #1` before returning to UI; zero locks/connections held during human review; Phase 2 (`ConfirmP3RecoveryActivationAsync`) acquires fresh `lock #2` and revalidates everything.
- **Actor-Neutral Phase 1 & Fresh Phase 2 Authorization (`DEC-P10-07.4` OPEN):** Phase 1 does not authenticate, authorize, or bind an operator identity (`OriginalSeedReviewFingerprint` is strictly a change-detection token, never an identity/auth credential). `IOperatorRecoveryAuthorizationPolicy` is evaluated freshly in Phase 2 AFTER `lock #2`, mandatory `RecoverWorkspaceAsync`, and all P3 eligibility/seed/fingerprint checks, and BEFORE inserting `ProvisionRepairAuthorized`.
- **Category A (Mandatory P9.4 Recovery) vs. Category B (P3-Specific Mutations):** Valid Category A `RecoverWorkspaceAsync` mutations (`workspace_operations_log`, `.pre-restore` restore, forward company migrations; zero `audit_logs` writes) are governed strictly by P9.4 and **NEVER rolled back** if subsequent P3 checks fail; zero Category B writes (`ProvisionRepairAuthorized`, Registry `provisioning_state`/`is_active`) occur until every P3 prerequisite passes.

---

### 2.4 Revision 9 Hardening — Shape B Actor Consistency & Already-Ready Verification

#### 2.4.1 Correction A — Distinct Actor Semantics & Shape B Retry Policy Alternatives (`DEC-P10-07.6` — NEW OPEN DECISION)

##### A. Six Distinct Actor & Audit Concepts (Never Conflated)
| Concept | Contract / Storage Field | Exact Semantic Meaning |
|---|---|---|
| **1. Actor Identifier** | `OperatorRecoveryActor.ActorId` -> `audit_logs.operator_id` | Normalized non-empty string (trimmed, Unicode NFC, bounded length, zero credentials/passwords/tokens) naming the claimed or resolved actor. |
| **2. Actor Identity Source** | `OperatorRecoveryActor.IdentitySource` (`AuditActorIdentitySource`) -> `new_state_json.actorIdentitySource` | Explicit provenance: `AuthenticatedUser`, `WindowsProcessIdentity`, or `SelfAttested`. |
| **3. Authentication Status** | `new_state_json.authenticationVerified` (`bool`) | `true` **ONLY** when verified by a future trusted authentication subsystem (`AuthenticatedUser`); **ALWAYS `false`** for `SelfAttested` and `WindowsProcessIdentity`. |
| **4. Authorization Mechanism** | `new_state_json.authorizationMechanism` (`string`) | Exact policy that approved Phase 2 (e.g., future authenticated RBAC policy vs. `SingleMachineUnauthenticatedExplicitConfirmation` if `DEC-P10-07.4` Option B approved; default Option A fails closed). |
| **5. Explicit Confirmation** | `ConfirmActivation == true && ConfirmedCompanyId == CompanyId` + validated normalized `Reason` | Fresh, company-targeted Phase 2 confirmation supplied by the caller on every attempt/retry. |
| **6. Audit Attribution** | Immutable `audit_logs` row (`trg_audit_logs_append_only_*`) | Permanent, truthful record attributing `ProvisionRepairAuthorized` to the exact actor identifier, identity source, authentication status, authorization mechanism, reason, and UTC timestamp evaluated at commit time. |

*Non-Overclaim Rule:* A `SelfAttested` label is **NEVER** represented as authenticated identity, and matching two `SelfAttested` strings across retries proves syntactic/audit-attribution consistency only — **NEVER** that the same physical human sat at the keyboard.

##### B. Policy Comparison When Operator B Retries After Operator A Committed `ProvisionRepairAuthorized`
| Dimension | **Option A — Same-Actor Retry Required *(RECOMMENDED DEFAULT)*** | **Option B — Different-Actor Retry Allowed With Additional Audit Evidence** | **Option C — Cancel & Restart Recovery Authorization** |
|---|---|---|---|
| **Exact Mechanism** | Shape B retry requires retry `ActorId` (exact `Ordinal` match after trim+NFC) AND `IdentitySource` (exact enum match) to equal the existing `ProvisionRepairAuthorized` row. If either differs -> **fail closed** (`P3_SHAPE_B_ACTOR_MISMATCH`) with zero audit/Registry mutation. | Original `ProvisionRepairAuthorized` stays strictly immutable. Operator B must independently confirm, pass fresh `IOperatorRecoveryAuthorizationPolicy`, and commit a **new** append-only `ProvisionRepairRetryAuthorized` row in `company.db` Tx A2 *before* Registry Tx B, recording both original (`originalAuthorizationAuditLogId`, `originalOperatorId`, `originalActorIdentitySource`) and retry actor/source/auth metadata. | Original `ProvisionRepairAuthorized` stays strictly immutable (cannot delete/update due to `AUDIT_IMMUTABLE`). Requires a new append-only `ProvisionRepairAuthorizationCancelled` event committed first, followed by a brand-new `ProvisionRepairAuthorized` event by Operator B, then Registry Tx B. |
| **Audit Integrity** | **Highest & cleanest:** exact 1:1 attribution (`1` `ProvisionSeeded` + `1` `ProvisionRepairAuthorized`); zero ambiguity and zero extra audit event types. | Preserves both actors truthfully without mutating history, but introduces a third audit event (`ProvisionRepairRetryAuthorized`) and Shape B2 chain validation. | Preserves full history but turns `audit_logs` into a multi-step event-sourced state machine (`Authorized -> Cancelled -> Re-Authorized`). |
| **Actor Attribution** | 100% unambiguous — the single `ProvisionRepairAuthorized` row names the sole actor who authorized and retried activation. | Truthful dual attribution (original authorizer + retry authorizer) provided both events are validated together. | Truthful multi-event attribution, but increases audit complexity for human reviewers. |
| **Offline Single-Machine Limitations** | Honestly scoped to single-machine v1: enforces syntactic consistency without falsely claiming self-attested strings prove human identity. | Same v1 unauthenticated limitation applies to both Operator A and Operator B unless `AuthenticatedUser` exists. | Same v1 unauthenticated limitation; adds state-machine surface without adding cryptographic human identity. |
| **Crash Recovery** | Simplest: single Shape B state; repeated same-actor retries are cleanly idempotent with zero new audit writes. | Adds new crash window after `ProvisionRepairRetryAuthorized` commit (Shape B2); requires capping retry chain (`<= 1` retry event or same-retry-actor rule) to prevent unbounded duplicate events. | Adds TWO new crash windows (after `Cancelled` before new `Authorized`, and after new `Authorized` before Registry Tx B). |
| **Retry Idempotency** | Strictly idempotent (zero additional writes on retry). | Requires exact Shape B2 detection so Operator B retrying after a second crash does not insert duplicate `ProvisionRepairRetryAuthorized` rows. | Requires exact multi-cycle state reconstruction (`Cancelled` vs active `Authorized`) to remain idempotent. |
| **Implementation Complexity** | **Lowest** (`0` new audit event types, `0` new shapes, `0` new files). | **Medium-High** (new event schema, Shape B2 validator, chain cap, dual-actor DTOs; requires explicit PO approval). | **Highest** (two new event schemas, cancellation workflow, Shapes C/D, multi-cycle validator; requires explicit PO approval). |
| **Testing Burden** | Compact, deterministic (`12` focused tests). | Large combinatorial matrix (Shape B -> B2, B2 retry, duplicate B2, third actor C, malformed chain). | Largest combinatorial matrix (cancel crash, double cancel, re-authorize crash, cycle cap). |
| **Historical Audit Preservation** | 100% append-only; original row untouched. | 100% append-only; original row untouched. | 100% append-only; original row untouched. |

- **Recommendation (`DEC-P10-07.6` — OPEN):** **Option A (Same-Actor Retry Required)** is recommended as the default policy because it preserves strict, unambiguous 1:1 audit attribution, zero extra event types, minimal crash surface, and complete append-only immutability. Under Option A, a mismatch fails closed cleanly (`P3_SHAPE_B_ACTOR_MISMATCH`) and requires either the original actor to retry or a separately designed, PO-approved operator-assisted recovery procedure. Neither Option B (`ProvisionRepairRetryAuthorized`) nor Option C (`ProvisionRepairAuthorizationCancelled`) may be introduced without explicit Product Owner approval.

##### C. Exact Selected Shape B Retry Sequence (Under Recommended Option A)
1. Acquire a fresh exclusive workspace lock (`lock #2`).
2. Complete mandatory P9.4 workspace recovery (`IWorkspaceRecoveryService.RecoverWorkspaceAsync(lock #2, ct)`).
3. Inspect Registry state and branch explicitly into **Branch 1 (`Provisioning`, `is_active = 0`)** or **Branch 2 (`Ready`, `is_active = 1`)** (§2.4.2).
4. Revalidate ALL P3 eligibility conditions, company schema (`v2`), SQLite integrity/FK checks, 30-table `OriginalSeedManifest`, and byte-for-byte `OriginalSeedReviewFingerprint`.
5. Exhaustively validate the existing `ProvisionRepairAuthorized` event against all **16 Shape B invariants** (§2.4.1.D below).
6. Enforce **Option A actor consistency:** verify `string.Equals(normalizedRetryActorId, existing.OperatorId, StringComparison.Ordinal)` AND `retryActor.IdentitySource == existingPayload.ActorIdentitySource` (failing closed with `P3_SHAPE_B_ACTOR_MISMATCH` on any mismatch).
7. Validate fresh explicit company-targeted confirmation (`ConfirmActivation == true && ConfirmedCompanyId == CompanyId`), validated `Reason`, and freshly evaluate `IOperatorRecoveryAuthorizationPolicy` (honoring any revocation since the original commit).
8. Under **Branch 1:** close `company.db` without inserting any duplicate `ProvisionRepairAuthorized` row, execute guarded Registry Tx B (`Provisioning -> Ready`), commit, and read-back verify. Under **Branch 2:** run the read-only reconciliation checklist (§2.4.2) with zero writes.

##### D. Exhaustive 16-Point Shape B Verification Contract
Loads **every row** in `audit_logs` (zero silent filtering):
1. `audit_logs.Count == 2` under recommended Option A (strictly `1` valid `ProvisionSeeded` + `1` valid `ProvisionRepairAuthorized`; zero extra/unrelated/contradictory rows).
2. `ProvisionSeeded` passes complete `OriginalSeedManifest` verification (unchanged from Rev 7/8).
3. `ProvisionRepairAuthorized.EntityType == "CompanyProvisioning"`.
4. `ProvisionRepairAuthorized.EntityId == companyId` (exact canonical UUID v4 match).
5. `ProvisionRepairAuthorized.Operation == "ProvisionRepairAuthorized"`.
6. `ProvisionRepairAuthorized.PreviousStateJson IS NULL`.
7. `ProvisionRepairAuthorized.OccurredAtUtc >= ProvisionSeeded.OccurredAtUtc` (valid UTC timestamp).
8. `ProvisionRepairAuthorized.OperatorId` is non-null, non-whitespace, trimmed/NFC normalized, within length bounds, and contains zero credentials/tokens.
9. `ProvisionRepairAuthorized.Reason` is non-null, non-whitespace, trimmed/NFC normalized, and within length bounds.
10. `ProvisionRepairAuthorized.NewStateJson` parses cleanly and equals its canonical `AuditPayloadSerializer` representation (zero malformed JSON, zero extra/missing properties).
11. `new_state_json.companyId == companyId` and matches `ProvisionSeeded.new_state_json.companyId`.
12. `new_state_json.companySchemaVersion`, `systemCoaManifestVersion`, and `defaultDocumentSeriesManifestVersion` match `ProvisionSeeded` and current verified schema/manifests.
13. `new_state_json.recoveryClassification == "P3"` and `originalCallerInputAvailable == false`.
14. `new_state_json.s1VerificationPassed == true`.
15. `new_state_json.actorIdentitySource` is a valid `AuditActorIdentitySource` literal; `authenticationVerified` is consistent (`false` for `SelfAttested`/`WindowsProcessIdentity`); `authorizationMechanism` is non-empty and consistent with `actorIdentitySource` & `authenticationVerified`.
16. Zero duplicate `ProvisionSeeded` rows, zero duplicate `ProvisionRepairAuthorized` rows, and `OriginalSeedManifest` / `OriginalSeedReviewFingerprint` remain completely independent of `ProvisionRepairAuthorized`.

---

#### 2.4.2 Correction B — Two-Branch Phase 2 Registry Handling & Independent Already-Ready Verification (`DEC-P10-07.7` — NEW OPEN DECISION)

##### A. Explicit Phase 2 Registry Branches (Step 4)
After acquiring `lock #2`, completing mandatory P9.4 `RecoverWorkspaceAsync(lock #2)` (Step 2), and verifying zero active/deferred conflicting workspace ops for `companyId` (Step 3), Phase 2 inspects the `registry.db` `companies` row and branches explicitly:

- **Branch 1 — Registry Is Still `Provisioning` (`provisioning_state == Provisioning`, `is_active == 0`, `last_opened_at IS NULL`):**
  - Proceeds through full P3 eligibility verification, `OriginalSeedManifest` & 30-table check, `OriginalSeedReviewFingerprint` match, fresh Phase 2 confirmation + `IOperatorRecoveryAuthorizationPolicy`, Shape A (`ProvisionRepairAuthorized` Tx A insert + commit) or Shape B (same-actor verification, zero duplicate insert), connection close, guarded Registry Tx B (`Provisioning -> Ready`, `is_active = 1`), Tx B commit, and Step 18 read-back verification.
- **Branch 2 — Registry Is Already `Ready` (`provisioning_state == Ready`, `is_active == 1`):**
  - Treated strictly as a **read-only post-commit recovery/reconciliation branch** — **NEVER** as automatic proof that P3 recovery succeeded!
  - Succeeds (`ReconciledAlreadyReady`) **ONLY** after ALL FIVE independent verification domains below pass completely.

##### B. Complete 5-Domain Independent Verification Checklist for Branch 2 (Already-Ready)
1. **Domain 1 — Registry Identity & Consistency:**
   - Registry row exists with `company_id == companyId` (exact canonical lowercase UUID v4).
   - `database_path == "Companies/" + companyId + "/company.db"` and resolves via `WorkspacePathGuard` (canonical containment + zero NTFS reparse points) to the exact company database file.
   - Zero conflicting `companies` row shares the company identity or database path.
   - `provisioning_state == Ready` and `is_active == 1`.
   - `created_at <= updated_at` (valid UTC ISO-8601); if `last_opened_at != null`, `last_opened_at >= created_at` *(and any subsequent operational writes are caught by Domain 3's 30-table check)*.
   - `companies.company_name == company_profile.company_name` (exact identity match with company DB).
2. **Domain 2 — Company Database Identity & Integrity:**
   - Company database file exists and opens cleanly in read-only mode.
   - SQLite `PRAGMA integrity_check` and `PRAGMA foreign_key_check` both pass with zero violations.
   - `InspectCompanySchemaAsync(companyId)` confirms exact supported schema version (`v2`), zero pending/future migrations, and zero checksum/history errors.
   - Singleton `company_profile` (`profile_id = 1`) exists, matches Registry `company_name`, and has zero partial or contradictory seed state.
3. **Domain 3 — Original Seed Integrity:**
   - All 5 original seed groups (`company_profile`, system `accounts`, initial `financial_years`, `10` default `document_series`, and sole `ProvisionSeeded`) match the complete `OriginalSeedManifest`.
   - All `30` tables satisfy P3 `S1` inventory rules (`1` `schema_migrations`, `5` seed tables, all `24` Category 3 tables `COUNT(*) = 0`, `allocated_count == 0`, `next_number == 1`, `created_at == updated_at == seedUtc`).
   - Exactly `1` valid `ProvisionSeeded` audit row exists with complete, consistent metadata.
   - `OriginalSeedReviewFingerprint` is reconstructed and verified byte-for-byte against `request.ExpectedReviewStateFingerprint` (when provided in Phase 2).
4. **Domain 4 — Exhaustive Recovery Authorization Audit (Shape B):**
   - Exhaustive scan of ALL `audit_logs` rows passes all **16 Shape B invariants** (§2.4.1.D): strictly `1` valid `ProvisionSeeded` + `1` valid `ProvisionRepairAuthorized`, valid `CompanyProvisioning` entity type, exact `companyId`, `recoveryClassification == "P3"`, `s1VerificationPassed == true`, valid `actorIdentitySource`, truthful `authenticationVerified`, valid `authorizationMechanism`, valid `reason` & `occurred_at`, exact canonical JSON, zero duplicates/unrelated/contradictory rows.
   - Approved Shape B actor policy (`DEC-P10-07.6`, recommended Option A same actor & source) is satisfied AND fresh Phase 2 confirmation + `IOperatorRecoveryAuthorizationPolicy` pass.
5. **Domain 5 — Operational Consistency:**
   - Zero unresolved P3 provisioning state remains.
   - Zero active/deferred conflicting `workspace_operations_log` rows target `companyId` and `summary.HasManualRecoveryRequired == false`.
   - Zero evidence indicates that the `Ready` Registry row originated from another workflow (e.g., normal provisioning without P3 repair audit, a restored backup lacking P3 authorization, or external direct SQL) or a different company database.
- **Hard Fail-Closed Rule:** If ANY single check above fails or cannot be completed, **NEVER** infer success; fail closed immediately!

##### C. Complete Registry State × Audit State Outcome Decision Matrix (16 Explicit Cases)
| # | Registry State (`companies`) | Company DB / Audit State | Required Deterministic Outcome |
|---|---|---|---|
| **1** | `Provisioning`, `is_active = 0`, `last_opened_at IS NULL` | Valid **Shape A** (`1` `ProvisionSeeded`) | **Branch 1:** Continue normal P3 flow (verify -> auth -> insert `ProvisionRepairAuthorized` Tx A -> guarded Tx B -> read-back). |
| **2** | `Provisioning`, `is_active = 0`, `last_opened_at IS NULL` | Valid **Shape B** (`1` `ProvisionSeeded` + `1` `ProvisionRepairAuthorized`) | **Branch 1 (Retry):** Apply approved Shape B actor policy (`DEC-P10-07.6`); if same actor & fresh auth pass -> skip Tx A write -> guarded Tx B -> read-back; if actor/source mismatch -> fail closed (`P3_SHAPE_B_ACTOR_MISMATCH`). |
| **3** | `Ready`, `is_active = 1` | Valid **Shape B** + ALL 5 domains pass + actor policy & fresh auth pass | **Branch 2 (Read-Only Reconciliation):** Return `ReconciledAlreadyReady` with **zero writes** to `company.db` or `registry.db`. |
| **4** | `Ready`, `is_active = 1` | Valid **Shape B** + **Actor / IdentitySource mismatch** (Option A) | **Fail closed** (`P3_SHAPE_B_ACTOR_MISMATCH`); zero writes; do not claim reconciliation success. |
| **5** | `Ready`, `is_active = 1` | **Shape A** (only `ProvisionSeeded`, zero `ProvisionRepairAuthorized`) | **Fail closed** (`P3_ALREADY_READY_MISSING_AUTHORIZATION_AUDIT` — manual investigation required); activation evidence missing; never infer authorization. |
| **6** | `Ready`, `is_active = 1` | **Malformed Shape B** (bad JSON, wrong classification/schema/actor, `s1VerificationPassed != true`) | **Fail closed** (`P3_ALREADY_READY_INVALID_AUDIT_EVIDENCE` — manual investigation required). |
| **7** | `Ready`, `is_active = 1` | **Operational Activity / S2** (`Category 3 > 0`, `allocated_count > 0`, or extra business audit rows) | **Fail closed** (`P3_ALREADY_READY_OPERATIONAL_OR_S2` — manual investigation required; cannot verify pristine P3 recovery). |
| **8** | `Ready`, `is_active = 0` | Any | **Fail closed** (`P3_REGISTRY_INTENTIONALLY_DEACTIVATED_OR_INCONSISTENT`); preserve intentional deactivation; zero writes. |
| **9** | `Provisioning`, `is_active = 1` | Any | **Fail closed** (`P3_REGISTRY_INCONSISTENT_STATE`); illegal Registry state; manual investigation required. |
| **10** | **Missing Registry row** | Any | **Fail closed** (`P3_REGISTRY_ROW_MISSING`); NEVER silently recreate a Registry row. |
| **11** | **Wrong company identity** (`company_id` or `company_name` mismatch) | Any | **Fail closed** (`P3_COMPANY_IDENTITY_MISMATCH`); zero writes. |
| **12** | **Database path mismatch** (unexpected relative path or canonical/reparse violation) | Any | **Fail closed** (`P3_DATABASE_PATH_MISMATCH`); zero writes. |
| **13** | Any | **Unsupported / pending / corrupt company schema** (`!= v2`, checksum/history error) | **Fail closed** (`P3_UNSUPPORTED_OR_CORRUPT_SCHEMA`); zero writes. |
| **14** | Any | **Duplicate or unexpected audit records** (`>= 3` rows, duplicate seed/auth, unrelated row) | **Fail closed** (`P3_AUDIT_INVARIANT_VIOLATION` / `S2`); zero writes. |
| **15** | `Ready`, `is_active = 1` | **Missing authorization audit** (no valid Shape B of any kind) | **Fail closed** (`P3_ALREADY_READY_MISSING_AUTHORIZATION_AUDIT`); never infer authorization or fabricate audit row. |
| **16** | Any | **SQLite integrity/FK failure OR P9.4 `ManualRecoveryRequired` / active op on `companyId`** | **Fail closed** immediately (`P3_BLOCKED_BY_INTEGRITY_OR_RECOVERY`); zero P3 writes. |

##### D. Strictly Read-Only Reconciliation Rules & Manual-Investigation Next Step
For Branch 2 (Already-Ready), Phase 2 MUST NEVER:
- Re-run the `Provisioning -> Ready` transition;
- Attempt `Ready -> Provisioning` rollback;
- Overwrite, delete, or rewrite any historical `audit_logs` row;
- Insert a duplicate or backfilled `ProvisionRepairAuthorized` row;
- Declare recovery success before all 5 verification domains pass;
- Modify `company.db` or `registry.db` merely to make audit history appear consistent.
- **Manual-Investigation Outcome (`P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`):** When Registry is `(Ready, 1)` without valid Shape B, return an explicit fail-closed manual-investigation result (leaving both DBs completely untouched, logging only sanitized failure code + `companyId` with zero PII). **Safe next step:** operator inspects `registry.db` (`companies` & `workspace_operations_log`) against `company.db` (`company_profile`, `schema_migrations`, `audit_logs`), determines whether the company was legitimately activated via normal provisioning/restore vs. modified externally, takes a read-only backup copy before any manual remediation, and escalates through an explicitly authorized support procedure.

---

#### 2.4.3 Cross-Scenario Interaction Analysis (Scenarios A–E)

| Scenario | Sequence & Exact Deterministic Behavior |
|---|---|
| **Scenario A — Same Actor Retries** | Operator A commits `ProvisionRepairAuthorized` in Tx A -> crash before Registry Tx B -> Operator A retries -> acquires fresh `lock #2` -> runs mandatory P9.4 `RecoverWorkspaceAsync` -> Branch 1 sees `(Provisioning, 0)` -> validates `OriginalSeedManifest`, fingerprint, and all 16 Shape B invariants -> Option A actor/source match passes -> fresh confirmation + `IOperatorRecoveryAuthorizationPolicy` pass -> skips Tx A insert (zero duplicate audit row) -> executes guarded Registry Tx B -> commits -> Step 18 read-back confirms `(Ready, 1)` -> succeeds cleanly. |
| **Scenario B — Different Actor Retries** | Operator A commits `ProvisionRepairAuthorized` in Tx A -> crash before Registry Tx B -> Operator B retries -> acquires fresh `lock #2` -> runs mandatory P9.4 recovery -> validates Shape B -> **Option A (Recommended):** detects `OperatorB != OperatorA` (or source mismatch) BEFORE Registry Tx B and fails closed (`P3_SHAPE_B_ACTOR_MISMATCH`) with zero Registry/audit write; original attribution to Operator A remains intact. *(If PO later explicitly approves Option B instead: Operator B must independently confirm, pass fresh auth, and commit `ProvisionRepairRetryAuthorized` referencing Operator A's immutable row before Registry Tx B — never silently attributing Operator A's event to Operator B.)* |
| **Scenario C — Registry Tx B Commits, Process Crashes Before Read-Back** | Company DB has valid Shape B; Registry Tx B commits `(Ready, 1)`; process crashes before Step 18 read-back -> retry acquires fresh `lock #2` -> runs mandatory P9.4 recovery -> Step 4 enters **Branch 2 (Already-Ready)** -> executes all 5 independent verification domains + Option A actor check + fresh auth -> zero Registry transition re-execution and zero audit write -> returns `ReconciledAlreadyReady`. |
| **Scenario D — Registry Ready Without Valid Authorization Evidence** | Registry shows `(Ready, 1)` while `company.db` has Shape A, malformed Shape B, or inconsistent/missing audit -> Step 4 enters **Branch 2** -> Domain 4 fails -> **fails closed** (`P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`) with zero rollback, zero fabricated audit row, and zero DB mutation -> manual investigation required. |
| **Scenario E — Mandatory P9.4 Recovery Mutates State Before P3 Verification** | Step 2 `RecoverWorkspaceAsync(lock #2)` legitimately transitions an interrupted P9.4 backup/restore operation in `workspace_operations_log` (Category A mutation, zero `audit_logs` writes) -> full P3 Branch 1 or Branch 2 verification runs afterward -> if P3 later fails (e.g., `P3_SHAPE_B_ACTOR_MISMATCH` or `P3_ALREADY_READY_MISSING_AUTHORIZATION_AUDIT`), valid Category A P9.4 mutations are **preserved intact and NEVER rolled back**, and Category A recovery is never confused with Category B P3 authorization or activation. |

---

## 3. Milestone Dependencies, Execution Order & `P10.1a`–`P10.1c` Scope (Preserved from Rev 2–8)

- **Mandatory Technical DAG:** `P10.1a` depends only on Phase 9 (`b2fba7a`); `P10.1b`, `P10.1c`, and `P10.1d` each depend on `P10.1a` (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and Phase 9 repos; `P10.2` depends on `P10.1b` + `P10.1c` + `P10.1d`; `P10.3` depends on `P10.1a`; `P10.4` depends on `P10.1c` + `P10.2` + `P10.3`; `P10.5` depends on `P10.1c` + `P10.2` + `P10.4`; `P10.6` depends on `P10.1a`–`P10.5`.
- **Recommended Sequential Execution Order (`DEC-P10-01` Option A):** `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`.
- **`P10.1a` (`8` files):** `ApplicationExceptions`, `AuditPayloadSerializer` (`net10.0` BCL only, recursive `Ordinal` sorting, duplicate-key rejection, pure `UInt128`/`decimal.GetBits` + unified RFC 8259 `JsonElement` numeric normalization with `effectiveExponent = explicitExponent - fractionalDigitCount`, `|explicitExponent| <= 1_000`, `10e-29 == 1e-28`, zero `float`/`double`), `CompanySettingRedactionPolicy`, `CompanySettingsService` (`PO-2`), Desktop DI & tests.
- **`P10.1b` (`7` files):** `FinancialYearService` (`FinancialYearStatus.Open`/`Locked` only, 7-table `FinancialYearActivitySummaryRecord`, audited `LockAsync`/`ReopenAsync`).
- **`P10.1c` (`5` files under Option A):** `DocumentSeriesService` (FY-locked guard on all 6 lifecycle mutations + transactional `IUnitOfWork` allocation overloads).

---

## 4. Recounted Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

Under the recommended policies (`DEC-P10-07.5` Option A no completion event, `DEC-P10-07.6` Option A same-actor Shape B retry, `DEC-P10-07.7` Option A read-only 5-domain already-Ready reconciliation, actor-neutral Phase 1), both Revision 9 corrections fit cleanly within the existing Revision 8 `P10.1d` files (`ICompanyProvisioningService.cs`, `OperatorRecoveryIdentityPolicy.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs`) with **zero additional files**:

- **`P10.1a`:** **`8` files** (`2` Modified + `6` New) — unchanged from Rev 8.
- **`P10.1b`:** **`7` files** (`4` Modified + `3` New) — unchanged from Rev 8.
- **`P10.1c` (`DEC-P10-06` Option A):** **`5` files** (`2` Modified + `3` New) — unchanged from Rev 8.
- **`P10.1d`:**
  - **Base `P10.1d` (`DEC-P10-07` Option B — Registry v1 unchanged):** Exact **`17` files** (`8` Modified + `9` New) — unchanged from Rev 8:
    - *Modified (`8`):* `LedgerDesk.Application.csproj`, `LedgerDesk.DataAccess.csproj`, `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `DapperRepositoryHelper.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`, `ArchitectureBoundaryTests.cs`.
    - *New (`9`):* `ICompanyProvisioningRegistryStore.cs`, `CompanyProvisioningRegistryStore.cs`, `OperatorRecoveryIdentityPolicy.cs`, `CompanyIdValidator.cs`, `SystemChartOfAccountsManifest.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs`.
  - **Under `DEC-P10-07` Option A + Insert Path 2B (`+8` core migration/enum files):** Exact **`25` files** (`14` Modified + `11` New) — unchanged from Rev 8.
  - **Under `DEC-P10-07` Option A + Insert Path 2A (`+8` core migration/enum files + `+4` Phase 9 test-fixture updates):** Exact **`29` files** (`18` Modified + `11` New) — unchanged from Rev 8.
  - *Note:* Existing P9.4 files (`WorkspaceRecoveryService.cs`, `WorkspaceOperationsJournal.cs`, `WorkspaceBackupContracts.cs`, and all P9.4 tests) remain **strictly excluded**. *(If PO selects `DEC-P10-07.6` Option B or C requiring new retry/cancel events, `P10.1d` audit validator/test scope will be revised explicitly prior to authorization.)*

---

## 5. Product Owner Decisions (ALL EXPLICITLY OPEN / NOT APPROVED)

- **`DEC-P10-01` (OPEN):** Milestone split & execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d` Option A recommended).
- **`DEC-P10-02` (OPEN):** Extend `ICompanyRegistryRepository` (Option A recommended, keeping transition methods strictly on internal `ICompanyProvisioningRegistryStore`) vs. separate read/write repos (Option B).
- **`DEC-P10-03` (OPEN):** Wiring `LedgerDesk.Calculations` engines (`ApplicationCalculationEngines` facade Option A recommended).
- **`DEC-P10-04` (OPEN):** Unambiguous `company_settings` redaction policy (fail-closed default-redact + safe-key allowlist + mandatory denylist override + `IsSensitive` flag Option A recommended; unconditional redaction Option B; fail-open Option C).
- **`DEC-P10-05` (OPEN):** Financial-year lock with unposted drafts (fail-closed block Option A recommended).
- **`DEC-P10-06` (OPEN):** `document_series` locked-FY enforcement (`DocumentSeriesService` Option A recommended vs. Company Migration `0003` Option B).
- **`DEC-P10-07` (OPEN):** Incomplete company provisioning representation & proposed Registry Migration `0002` (Option A recommended vs. Option B Registry v1 vs. Option C `workspace_operations_log`):
  - **`DEC-P10-07.2` (OPEN — Commitment Strategy):** Option 3 *(Recommended — No Durable Commitment)* vs. Option 1 (Unkeyed SHA-256 integrity-only) vs. Option 2 (HMAC-SHA-256, not recommended).
  - **`DEC-P10-07.3` (OPEN — SQLite Insert Guard):** Path 2A (restore-restricted direct `'Ready'` insert guard; `29` files) vs. Path 2B (state-invariant guards only; `25` files).
  - **`DEC-P10-07.4` (OPEN — P3 Operator Identity & Authorization Policy):** Option A *(Recommended Safer Default — Fail-Closed)* vs. Option B (explicit PO-accepted single-machine unauthenticated limitation); Phase 1 actor-neutral Option A recommended.
  - **`DEC-P10-07.5` (OPEN — Optional Activation-Completion Audit Event):** Option A *(Recommended — No `ProvisionRepairCompleted`)* vs. Option B (post-activation Tx C completion event).
  - **`DEC-P10-07.6` (NEW — OPEN — Shape B Retry Actor-Consistency Policy, §2.4.1):** Option A *(Recommended Default — Same-Actor & Identity-Source Match Required; mismatch fails closed)* vs. Option B (different-actor retry via new append-only `ProvisionRepairRetryAuthorized` event) vs. Option C (append-only cancel + restart via `ProvisionRepairAuthorizationCancelled`).
  - **`DEC-P10-07.7` (NEW — OPEN — Already-Ready Registry Reconciliation Policy, §2.4.2):** Option A *(Recommended — Allow strictly read-only `ReconciledAlreadyReady` ONLY after all 5 independent verification domains + valid Shape B + actor policy + fresh auth pass; fail closed on any gap)* vs. Option B (always escalate any already-Ready Registry row to manual investigation during P3 recovery).
- **`DEC-P10-08` (OPEN):** `document_series` lifecycle audit logging (all 6 admin mutations Option A recommended).
- **`TAX-GATE-01` (OPEN):** Mandatory external statutory compliance gate before production release.

---

## 6. Complete Deterministic Test Matrices (Updated for Revision 9 Corrections A & B)

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1–4. Canonical Numeric/JSON, Audited Settings, FY Governance & Document-Series Governance** | `P10.1a`–`P10.1c` | Preserved in full from Rev 6–8 (all 8 numeric determinism categories incl. `10e-29 == 1e-28` & extreme exponents; atomic settings + redaction + privacy; 7-table FY shrink & `Open`/`Locked` + `ReopenAsync`; document-series locked-FY + concurrency + convention test). |
| **5. Application Ownership (`13`), Direct SQL (`10`), Manifest Reconstruction (`20`), Shape A/B Fingerprint (`17`), Lock Lifetimes (`14`), Phase 1/2 Actor & Auth (`12`), Mandatory P9.4 vs. P3 (`10`)** | `P10.1d` | Preserved in full from Rev 6–8 (`96` deterministic tests across all prior verified suites). |
| **6. Shape B Actor Consistency & Authorization Evidence (`12` Tests — Rev 9 Correction A)** | `P10.1d` | **(1)** Shape A creates exactly one `ProvisionRepairAuthorized` event; **(2)** Shape B retry by the same actor and identity source inserts zero duplicate events and activates Registry; **(3)** Different actor identifier is rejected fail-closed (`P3_SHAPE_B_ACTOR_MISMATCH`) under Option A; **(4)** Different identity source is rejected fail-closed (`P3_SHAPE_B_ACTOR_MISMATCH`) under Option A; **(5)** Matching `SelfAttested` labels are never represented as authenticated human identity (`authenticationVerified = false`); **(6)** Fresh `IOperatorRecoveryAuthorizationPolicy` is evaluated on every Shape B retry; **(7)** Revoked authorization prevents Registry activation on retry; **(8)** Original `ProvisionRepairAuthorized` event remains strictly immutable (`AUDIT_IMMUTABLE`, byte-for-byte unchanged); **(9)** Malformed original actor metadata fails closed; **(10)** Duplicate `ProvisionRepairAuthorized` events fail closed as `S2`; **(11)** Crash after original `ProvisionRepairAuthorized` Tx A commit remains safely retryable under Option A; **(12)** If alternative retry policy (Option B/C) is ever selected by PO, both original and subsequent actor evidence are preserved immutably without overwriting history. |
| **7. Already-Ready Registry Independent Verification (`16` Tests — Rev 9 Correction B)** | `P10.1d` | **(1)** `Ready` + `is_active = 1` + valid Shape B + complete 5-domain invariants + actor/auth match succeeds (`ReconciledAlreadyReady`); **(2)** `Ready` + Shape A fails closed (`P3_ALREADY_READY_MISSING_AUTHORIZATION_AUDIT`); **(3)** `Ready` + malformed Shape B fails closed; **(4)** `Ready` + duplicate `ProvisionRepairAuthorized` fails closed; **(5)** `Ready` + wrong company ID fails closed; **(6)** `Ready` + Registry/database path mismatch fails closed; **(7)** `Ready` + unsupported/pending/corrupt company schema fails closed; **(8)** `Ready` + invalid `OriginalSeedManifest` fails closed; **(9)** `Ready` + invalid authorization metadata fails closed; **(10)** `Ready` + wrong actor/source under selected Shape B policy fails closed; **(11)** `Ready` + unexpected/unrelated audit event fails closed; **(12)** `Ready` + unresolved conflicting workspace operation (or `ManualRecoveryRequired`) fails closed; **(13)** Branch 2 never executes a second `Provisioning -> Ready` transition; **(14)** Branch 2 never rewrites/mutates/inserts historical audit records; **(15)** Branch 2 never rolls Registry state backward (`Ready -> Provisioning`); **(16)** Missing Registry row fails closed and never triggers silent Registry recreation. |
| **8. Cross-Scenario P3 Crash/Retry & Phase 9 Regressions (`20` P3 + `539` Regression Tests)** | `P10.1d` / All | Scenarios A–E end-to-end deterministic tests + Desktop DI (`ValidateScopes`, `ValidateOnBuild`) + full `>= 539` Phase 9 regression suite (zero regressions). |

---

## 7. Remaining Limitations & Unresolved Questions

1. **No authenticated user/operator subsystem exists in LedgerDesk v1** (`DEC-P10-07.4` OPEN: fail-closed default vs. explicit PO-accepted single-machine unauthenticated limitation; matching `SelfAttested` labels in Option A never prove the same physical human).
2. **No cross-database atomicity** between `company.db` (Tx A `ProvisionRepairAuthorized`) and `registry.db` (Tx B `Provisioning -> Ready`), mitigated via truthful naming, Shape B actor-consistent retry (`DEC-P10-07.6`), and 5-domain read-only already-Ready reconciliation (`DEC-P10-07.7`).
3. **Direct external SQL mutation of `registry.db`** (`UPDATE companies SET provisioning_state = 'Ready', is_active = 1`) remains outside the SQLite trust boundary; Branch 2 catches missing `ProvisionRepairAuthorized` on P3 recovery and fails closed to manual investigation, but cannot stop external DB editors from modifying `registry.db` directly.
4. **Intra-assembly `internal` boundary** in `LedgerDesk.Application` relies on private non-DI Composition-Root wiring + `ArchitectureBoundaryTests` reflection scan.
5. **Open PO decisions & preflight deliverables:** `DEC-P10-01`..`DEC-P10-08` (including `DEC-P10-07.2`, `DEC-P10-07.3`, `DEC-P10-07.4`, `DEC-P10-07.5`, `DEC-P10-07.6`, `DEC-P10-07.7`), Phase 1 actor-neutral Option A confirmation, `P10.1a` initial safe-key allowlist, `P10.1d` `SystemChartOfAccountsManifest` & default series prefix policy, and **`TAX-GATE-01`** all remain **OPEN**.

---

## 8. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- **Schema / Migration Authorization:** **NOT GRANTED.**
- **Authentication / Authorization Subsystem Implementation:** **NOT AUTHORIZED.**
- **Production-Readiness Approval:** **NOT GRANTED.**
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revisions 0 through 8 and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- No builds or tests were executed, and zero Git state was mutated in either repository.
- No implementation may begin until independent review completes, the Product Owner resolves the open decisions, and explicit written authorization is granted.

