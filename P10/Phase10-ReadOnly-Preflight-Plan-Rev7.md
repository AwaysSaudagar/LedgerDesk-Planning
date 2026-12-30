# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 7)

**Document ID:** `PREFLIGHT-P10-REV7`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Implementation & Migration Authorization:** **NOT GRANTED** *(All proposed schema, migration, policy, and implementation items require separate explicit Product Owner approval and written authorization.)*
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`, `DEC-P10-07.2`, `DEC-P10-07.3`, `DEC-P10-07.4`):** **ALL EXPLICITLY OPEN / NOT APPROVED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Historical Preservation, Verified Baselines & Revision History

### 1.1 Preservation Statement
- Revisions 0 through 6 ([Rev0](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Rev1](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Rev2](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), [Rev3](./Phase10-ReadOnly-Preflight-Plan-Rev3.md), [Rev4](./Phase10-ReadOnly-Preflight-Plan-Rev4.md), [Rev5](./Phase10-ReadOnly-Preflight-Plan-Rev5.md), and [Rev6](./Phase10-ReadOnly-Preflight-Plan-Rev6.md)) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 7 document supersedes Revision 6 solely as the active proposed planning specification resolving the four remaining safety review findings.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `6eb1174e5243dfdda1bfcfba6ac9ea6d6e26d04d` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev7.md`) |

### 1.3 Revision History (Changes from Revision 6 to Revision 7)
| Correction | Revision 6 Finding Addressed | Resolution in Revision 7 |
|---|---|---|
| **Correction A — Strict Pre-Audit Verification Ordering** | Revision 6 placed the P3 `ProvisionRepairActivated` audit write inside Step 5 while fingerprint/confirmation checks appeared in Step 6, risking committing an audit record before all prerequisites passed. | Locked the strict **19-step P3 Phase 2 sequence** ensuring ALL verification, fingerprint comparison, confirmation, identity/authorization checks, and Shape A/B classification complete BEFORE writing `ProvisionRepairActivated` (Step 12–13), followed by connection closure (Step 14) and separate Registry activation (Steps 15–19); documented complete failure/cancellation/crash semantics with zero cross-DB atomicity claims (§2.5.1). |
| **Correction B — Shape A / Shape B Manifest & Fingerprint Semantics** | Revision 6 allowed Shape B (`ProvisionSeeded` + `ProvisionRepairActivated`) without separating original seed-manifest verification from recovery-audit verification and proving fingerprint stability across Shape A and Shape B. | Cleanly separated **(A) Original Seed-Manifest Verification** (5 original seed groups + sole `ProvisionSeeded`, never including `ProvisionRepairActivated`), **(B) Recovery Audit Verification** (exhaustive inspection of ALL `audit_logs` rows allowing strictly Shape A or Shape B), and **(C) Immutable Original-Seed Review Fingerprint** (deterministic canonical hash of the original 6-domain seed manifest, stable across Phase 1 -> Phase 2 -> post-audit crash -> Shape B retry, never persisted in `registry.db` under Option 3); added all **17 required deterministic tests** (§2.5.2, §7). |
| **Correction C — Separate Phase 1 & Phase 2 Workspace-Lock Lifetimes** | Revision 6 did not explicitly separate Phase 1 (review) and Phase 2 (confirmation) lock lifetimes, risking holding an exclusive workspace lock across an unbounded human review interval. | Defined strict **separate lock lifetimes**: Phase 1 acquires `lock #1`, builds `(P3RecoveryReviewSummary, OriginalSeedReviewFingerprint)`, closes all DB connections, and **releases `lock #1` before returning to UI**; zero locks/connections held during human review; Phase 2 acquires a **fresh `lock #2`** and executes full 19-step revalidation; documented all 7 staleness/concurrency scenarios and all **14 required lock-lifetime tests** (§2.5.3, §7). |
| **Correction D — Real Operator Identity & Authorization Boundary** | Revision 6 required an "authorized `OperatorId`" even though LedgerDesk currently has NO authentication, Windows identity integration, user table, or authorization subsystem. | Verified via full codebase inspection that **zero** authentication/user/WindowsIdentity/role/authorization abstractions exist in `src/` (only nullable plain-text `operator_id` on `audit_logs` and `stock_adjustments`); defined 4 distinct identity levels (`AuthenticatedUser`, `WindowsProcessIdentity`, `SelfAttested`, audit actor label); removed all false claims of verified authorization; surfaced **`DEC-P10-07.4` (OPEN)** recommending fail-closed default until trusted authorization exists vs. explicit PO-accepted single-machine unauthenticated limitation; updated audit actor payload semantics, all **11 required identity/authorization tests**, and `+1` file in `P10.1d` allowlist (§2.1, §2.5.4, §5, §6, §7). |

---

## 2. Verified Source Facts, Ownership Design & Hardened P3 Recovery Protocol

### 2.1 Verified Current Application Facts (`C:\LedgerDesk_repo\LedgerDesk` @ `b2fba7a`)
All Revision 6 source-verified facts remain intact, plus exhaustive read-only verification of operator identity and authorization capabilities:
1. **Verified Absence of Authentication & Authorization Abstractions (`src/` & `docs/`):**
   - Full source scan across all `.cs` files in `src/` confirms **ZERO** occurrences of `WindowsIdentity`, `IPrincipal`, `ClaimsPrincipal`, `SecurityIdentifier`, `Environment.UserName`, `IAuthentication*`, `IAuthorization*`, `IUser*`, `UserContext`, or `AuditActor`.
   - `registry-schema.sql` (`3` tables) and `company-schema.sql` (`30` tables) contain **NO** user, operator, role, or permission tables.
   - `docs/decisions/v1-scope-and-delivery.md` (`L28`, `L49`) explicitly excludes multi-user concurrency from v1.
   - The **only** operator fields in the entire codebase are nullable plain-text columns/properties:
     - `audit_logs.operator_id` (`company-schema.sql:216` -> `AuditLogRecord.OperatorId` in `IAuditLogRepository.cs:24` -> `AuditLogRepository.cs:24,58`).
     - `stock_adjustments.operator_id` (`company-schema.sql:1558` -> `StockAdjustmentHeaderRecord.OperatorId` in `IStockAdjustmentRepository.cs:26` -> `StockAdjustmentRepository.cs:30,95,112`).
   - **Verified Conclusion:** No authenticated operator identity or authorization mechanism currently exists in LedgerDesk.
2. **Preserved Verified Facts (Rev 2–6):**
   - `FinancialYearStatus` strictly `Open = 0` / `Locked = 1` (`Reopened` is not a persisted status); `DocumentSeriesType` (`10`), `DocumentSeriesResetPolicy` (`2`), `CompanySettingValueType` (`4`), `WorkspaceOperationType` (`2`: `Backup`, `Restore`); `60/60` `CHECK IN` drift guard.
   - `ICompanyRegistryRepository` currently read-only (`ICompanyRegistryRepository.cs:1-17`); `<InternalsVisibleTo>` precedent in `LedgerDesk.Persistence.csproj:23` and internal capability precedent in `WorkspaceMutexLock.AcknowledgeAbandonedRecovery` (`L132-143`); 7-project acyclic DAG in `ArchitectureBoundaryTests.cs:202-211`.
   - Sole production `INSERT INTO companies` in `WorkspaceOperationsJournal.CommitRegistryRestoreAsync` (`L825`) during active `'Restore'`/`'TargetReplaced'`; `4` existing Phase 9 test files using raw `INSERT INTO companies`; P9.5 `DesktopStartupCoordinator` Case D recovery-before-migration ordering and `DEC-P95-02` no-auto-create on fresh startup.

---

### 2.2 Preserved Provisioning Recovery, Commitment Threat Model & SQLite Enforcement Boundaries (Rev 5–6)
- Separate SQLite files (`registry.db` and `Companies/<uuid>/company.db`, `ATTACH` prohibited) cannot share one atomic SQLite transaction. Neither `is_active = 0` nor an explicit `companyId` proves incomplete provisioning; automatic recovery NEVER treats `is_active = 0` as incomplete provisioning.
- **`DEC-P10-07` (OPEN):** Option A *(Recommended)* — proposed Registry Migration `0002` adds `companies.provisioning_state` (`'Provisioning'`, `'Ready'`); Option B — Registry v1 unchanged + multi-guard operator-confirmed repair; Option C *(Not Recommended)* — `workspace_operations_log` `'Provision'` expansion.
- **`DEC-P10-07.2` Commitment Strategy (OPEN):** Option 3 *(Recommended)* — No Durable Commitment (`provisioning_state` only; caller retry or operator-confirmed P3 recovery); Option 1 — Unkeyed SHA-256 (strictly integrity-only, cleared to `NULL` on `Ready`, NOT confidentiality/authenticity); Option 2 *(Not Recommended)* — HMAC-SHA-256 (DPAPI/cross-machine backup fragility).
- **`DEC-P10-07.3` SQLite Insert Guard (OPEN):** Path 2A (restore-restricted direct `'Ready'` insert guard + Application-controlled `Provisioning -> Ready`; `+4` Phase 9 test-fixture edits) vs. Path 2B (SQLite state-invariant guards only + Application/repository-controlled insertion & transition; `0` Phase 9 test edits). Neither is advertised as "full SQLite enforcement" because direct SQL `UPDATE companies SET provisioning_state = 'Ready', is_active = 1` is outside the supported trust boundary.
- **Exhaustive 30-Table `S0`/`S1`/`S2` Inventory & 6-Domain Original Seed Manifest (Preserved from Rev 5–6):** `1` `schema_migrations` + `5` seed tables + `24` Category 3 tables (`COUNT(*) = 0` in both `S0` and `S1`).

---

### 2.3 Preserved Application-Level Transition Ownership Design (Rev 6 Correction A)
- Public `ICompanyRegistryRepository` exposes read & `Ready`-company lifecycle ONLY (zero `CreateProvisioningAsync` or `MarkProvisioningReadyAsync`).
- Dedicated **`internal interface ICompanyProvisioningRegistryStore`** (in `LedgerDesk.Application`) implemented exclusively by **`internal sealed class CompanyProvisioningRegistryStore`** (in `LedgerDesk.DataAccess`), wired privately inside `ServiceCollectionExtensions` factory lambda for `ICompanyProvisioningService` and **NEVER registered in `IServiceCollection`** (`GetService<ICompanyProvisioningRegistryStore>() == null`; `CompanyRegistryRepository` does NOT implement it).
- Enforced via narrow `<InternalsVisibleTo>` on `Application` & `DataAccess` plus an automated Reflection boundary test in `ArchitectureBoundaryTests.cs` (zero reflection/service-locator hacks, zero runtime tokens, preserves exact 7-project DAG).
- For normal provisioning (`ProvisionCompanyAsync` with caller request), the 9-step lock/recovery/`S0`->seed->`S1`/transition/verification sequence from Rev 6 §2.4.3 remains intact, with all P3 operator-confirmed verification & audit ordering governed strictly by §2.4 below.

---

### 2.4 Hardened Operator-Confirmed P3 Recovery Protocol (Corrections A, B, C & D)

#### 2.4.1 Correction A — Strict 19-Step P3 Phase 2 Verification, Audit & Activation Ordering
**Hard Invariant:** Every single P3 prerequisite, seed check, fingerprint match, confirmation check, operator identity/authorization check, and Shape A/B audit check MUST succeed **BEFORE** `ProvisionRepairActivated` is written to `company.db`!

| Step | Database / Lock Scope | Exact Operation |
|---|---|---|
| **1** | Workspace Mutex (`lock #2`) | Acquire a **fresh** exclusive `IWorkspaceLockHandle` (`lock #2`, completely separate from Phase 1's released lock). |
| **2** | Workspace Recovery | Complete mandatory abandoned-operation recovery (`IWorkspaceRecoveryService.RecoverWorkspaceAsync(lock #2)` if `WasAbandoned`; assert `!WasAbandoned || IsAbandonedRecoveryCompleted`; fail closed on `REGISTRY_CORRUPT` or non-empty `ManualRecoveryRequiredCompanyIds`). |
| **3** | Registry Read-Only | Verify zero conflicting active/non-terminal Backup/Restore workspace operations (`GetActiveOperationsAsync`) targeting `companyId`. |
| **4** | Registry Read-Only | Inspect `registry.db` row for `companyId`: assert row exists, `company_id == companyId`, `database_path == "Companies/" + companyId + "/company.db"`, `provisioning_state == Provisioning`, `is_active == false`, `last_opened_at == null`. *(If already `Ready` + `is_active == 1`: safe idempotent no-op / reject without duplicate audit; if `Ready` + `is_active == 0`: reject as intentionally deactivated!)* |
| **5** | Company Schema Read-Only | Validate `companyId` (`CompanyIdValidator` + `WorkspacePathGuard`) and run `InspectCompanySchemaAsync(companyId)`: assert exact current supported version (`v2`), zero pending/future versions, zero checksum/history/corruption errors. |
| **6** | `company.db` Tx A (`BEGIN IMMEDIATE`) | Open `CreateCompanyUnitOfWorkAsync(companyId, lock #2)` (`compUow`, `BEGIN IMMEDIATE`). Reconstruct and verify the complete **Original Seed Manifest** (Concept A, §2.4.2.A — 5 original seed groups + sole `ProvisionSeeded`, strictly excluding `ProvisionRepairActivated`). |
| **7** | `company.db` Tx A | Verify all **30 tables** (`1` `schema_migrations`, `5` Category 2 seed tables, and all `24` Category 3 tables with `COUNT(*) = 0`) and all five seed groups field-by-field. |
| **8** | `company.db` Tx A | Verify all P3 eligibility conditions and zero operational activity (`allocated_count == 0`, `next_number == 1`, `updated_at == created_at` across original seed rows, zero `CompanyDeactivated` rows). |
| **9** | `company.db` Tx A | Recompute the current **Immutable Original-Seed Review Fingerprint** (Concept C, §2.4.2.C) and verify byte-for-byte equality with `request.ExpectedReviewStateFingerprint` from Phase 1 (`P3_REVIEW_STALE_DATA_CHANGED` on mismatch). |
| **10** | `company.db` Tx A (Pure Check) | Validate explicit company-targeted confirmation (`ConfirmActivation == true`, `ConfirmedCompanyId == CompanyId`), validated `Reason`, validated actor identity & `AuditActorIdentitySource`, and `IOperatorRecoveryAuthorizationPolicy` evaluation (`DEC-P10-07.4`) — including verifying no authorization revocation or actor mismatch between Phase 1 and Phase 2. |
| **11** | `company.db` Tx A | Inspect ALL rows in `audit_logs` and classify strictly as **Shape A** (`1` valid `ProvisionSeeded`, `0` `ProvisionRepairActivated`) or **Shape B** (`1` valid `ProvisionSeeded`, `1` valid `ProvisionRepairActivated`) per §2.4.2.B. Reject any other state as **`S2`** fail-closed! |
| **12** | `company.db` Tx A *(Write ONLY here)* | **ONLY AFTER Steps 1–11 ALL succeed:** if **Shape A**, append `ProvisionRepairActivated` via `IAuditLogRepository.AppendAsync(compUow, ...)` with truthful actor semantics (§2.4.4.D). If **Shape B**, reuse the existing valid `ProvisionRepairActivated` row — **do NOT insert a duplicate**! |
| **13** | `company.db` Tx A Commit | If Shape A: **`COMMIT` `compUow`**. *(If Shape B: no write was made; rollback/close read-only transaction cleanly.)* |
| **14** | `company.db` Cleanup | Close `company.db` transaction and connection (`await compUow.DisposeAsync()`) while still holding `lock #2`. |
| **15** | `registry.db` Tx B (`BEGIN IMMEDIATE`) | Open separate Registry write UoW (`CreateRegistryUnitOfWorkAsync(lock #2)`, `regUow`, `BEGIN IMMEDIATE`). *(Explicitly separate transaction from `company.db` Tx A — zero cross-database atomicity claimed!)* |
| **16** | `registry.db` Tx B | Execute guarded transition `_provisioningRegistryStore.MarkProvisioningReadyAsync(regUow, companyId, _timeProvider.GetUtcNow(), ct)` (`WHERE company_id = @id AND provisioning_state = 'Provisioning' AND is_active = 0`, asserting exact **`1` affected row**). |
| **17** | `registry.db` Tx B Commit | **`COMMIT` `regUow`** and close `registry.db` write connection (`await regUow.DisposeAsync()`). |
| **18** | `registry.db` Post-Commit Read-Back | Read back `companies` row via `ICompanyRegistryRepository.GetByIdAsync` under held `lock #2` and assert `ProvisioningState == Ready && IsActive == true`. |
| **19** | Workspace Mutex Release | Close any remaining connection and deterministically release `lock #2`. |

**Failure & Cancellation Semantics (Explicitly Non-Atomic Across DBs):**
- *Failure at Steps 1–11:* `audit_logs` is completely unchanged; Registry stays `(Provisioning, 0)`.
- *Cancellation before Step 13 (`ConfirmActivation == false` or token canceled pre-commit):* Zero recovery audit row written; Registry stays `(Provisioning, 0)`.
- *Audit write/commit failure at Steps 12–13:* `company.db` Tx A rolls back; **Registry activation MUST NOT run**; Registry stays `(Provisioning, 0)`.
- *Cancellation or crash AFTER Step 13 audit commit but BEFORE Step 17 Registry commit:* Leaves a clean, valid **Shape B** state in `company.db` and `(Provisioning, 0)` in `registry.db`; subsequent retry repeats Steps 1–11 in full and activates without inserting a duplicate audit row!
- *Registry activation failure at Steps 15–17:* `registry.db` Tx B rolls back; company remains `(Provisioning, 0)` with recoverable Shape B in `company.db`.
- *Post-activation read-back failure at Step 18 after Step 17 committed:* NEVER attempts illegal `'Ready' -> 'Provisioning'`; throws sanitized `ProvisioningPostCommitVerificationException`.

---

#### 2.4.2 Correction B — Independent Separation of Original Seed Manifest, Recovery Audit & Immutable Seed Fingerprint

To guarantee both **stability across Shape A -> Shape B** and **strict tamper detection**, three distinct verification concepts are defined independently:

##### A. Original Seed-Manifest Verification (`OriginalSeedManifest`)
- Verifies all 5 original seed groups (`company_profile` [23 cols], system `accounts` [11 cols vs `SystemChartOfAccountsManifest`], initial `financial_years` [9 cols], `10` default `document_series` [12 cols], and **strictly the single original `ProvisionSeeded` audit row**).
- Verifies `created_at == updated_at == ProvisionSeeded.occurred_at == seedUtc` across all 5 original groups, and all `24` Category 3 tables empty.
- **Strictly excludes `ProvisionRepairActivated` from `OriginalSeedManifest`** so committing `ProvisionRepairActivated` never mutates the original seed manifest.

##### B. Recovery Audit State Verification (`P3AuditShape` — Exhaustive Over ALL `audit_logs` Rows)
Loads **every row** in `audit_logs` (zero silent filtering or ignoring of arbitrary rows!):
- **Shape A (Pre-Recovery Audit):** `audit_logs.Count == 1` — strictly `1` valid `ProvisionSeeded` row and `0` `ProvisionRepairActivated` rows.
- **Shape B (Post-Audit-Commit Crash-Retry):** `audit_logs.Count == 2` — strictly `1` valid `ProvisionSeeded` row AND `1` valid `ProvisionRepairActivated` row where:
  - `entity_type == "CompanyProvisioning"`, `entity_id == companyId`, `operation == "ProvisionRepairActivated"`, `previous_state_json IS NULL`, `occurred_at >= ProvisionSeeded.occurred_at` (valid UTC), non-empty `reason` & `operator_id`;
  - `new_state_json` parses as exact canonical JSON matching `{ actorIdentitySource, authenticationVerified, authorizationMechanism, companyId, companySchemaVersion, defaultDocumentSeriesManifestVersion, originalCallerInputAvailable: false, recoveryClassification: "P3", s1VerificationPassed: true, systemCoaManifestVersion }`, consistent with the original `ProvisionSeeded` row's `companyId`, schema version, and manifest versions!
- **All other states -> `S2` FAIL CLOSED:** `0` rows, `>= 3` rows, duplicate `ProvisionSeeded`, duplicate `ProvisionRepairActivated`, third provisioning audit row, ANY unrelated/unexpected audit row (including `CompanyDeactivated`), malformed JSON, wrong `companyId`, wrong `recoveryClassification`, `s1VerificationPassed != true`, or invalid actor/reason metadata.

##### C. Immutable Original-Seed Review Fingerprint (`OriginalSeedReviewFingerprint`)
- **Exact Construction:** `SHA256(AuditPayloadSerializer.SerializeCanonicalUtf8(OriginalSeedManifest))` — canonical UTF-8 JSON hash covering the complete 6-domain original seed state (Provisioning Identity [`manifestFormatVersion`, `companyId`, `companySchemaVersion`], all `20` `company_profile` value fields, all `3` initial `financial_years` value fields, `SystemChartOfAccountsManifest` version/count/`systemAccounts[]` sorted by `accountCode`, `DefaultDocumentSeriesManifest` version/count/`documentSeries[]` sorted by `documentType`, and original `ProvisionSeeded` audit metadata).
- **Stability Proof Across All Four Lifecycle Points:**
  1. *Phase 1 review (Shape A):* Computed from `OriginalSeedManifest` (after Concept A + Concept B pass).
  2. *Phase 2 confirmation (Shape A, pre-audit-write):* Recomputed from `OriginalSeedManifest` -> **byte-for-byte identical** to Phase 1.
  3. *Crash after Step 13 (`ProvisionRepairActivated` committed -> Shape B):* `OriginalSeedManifest` is unchanged.
  4. *Shape B retry after restart:* Recomputed `OriginalSeedReviewFingerprint` remains **byte-for-byte identical**, while Concept B exhaustively verifies exact Shape B (`2` valid rows, zero unexpected/contradictory audit rows)!
- **Tamper Detection:** Any mutation to original seed data alters `OriginalSeedReviewFingerprint`; any unexpected, duplicate, or malformed audit row fails Concept B's exhaustive `audit_logs` gate.
- **Storage Rule:** Strictly ephemeral in-memory token; **NEVER persisted in `registry.db`** under `DEC-P10-07.2` Option 3.

---

#### 2.4.3 Correction C — Separate Phase 1 & Phase 2 Workspace-Lock Lifetimes

##### Phase 1 — Short-Lived Read-Only Inspection (`InspectP3RecoveryCandidateAsync`)
1. Acquire exclusive `IWorkspaceLockHandle` (`lock #1`).
2. Complete mandatory abandoned-operation recovery (`RecoverWorkspaceAsync(lock #1)` if `WasAbandoned`).
3. Validate Registry row (`Provisioning`, `is_active = 0`, `last_opened_at IS NULL`) and company/database identity.
4. Inspect company schema (`v2`) and all P3 eligibility conditions (including zero active conflicting workspace ops).
5. Verify `OriginalSeedManifest` (Concept A) and `P3AuditShape` (Concept B: Shape A or Shape B).
6. Build immutable non-PII `P3RecoveryReviewSummary`.
7. Build immutable `OriginalSeedReviewFingerprint` (Concept C).
8. Close ALL SQLite transactions and connections (`await using` disposal).
9. **Release `lock #1`** BEFORE returning `(summary, fingerprint)` to the caller/UI!

##### Human Review Interval (Unbounded Duration — Zero Locks / Zero Connections Held)
- **Zero** workspace lock held (other normal workspace operations can acquire `IWorkspaceLock` freely).
- **Zero** SQLite connection or transaction open.
- `OriginalSeedReviewFingerprint` is strictly an ephemeral change-detection token, **NOT** an authorization credential.
- Review summary may become stale; safety NEVER relies on a review timeout alone; zero audit or registry writes occur.

##### Phase 2 — Fresh Lock Acquisition & Full 19-Step Revalidation (`ConfirmP3RecoveryActivationAsync`)
Receives explicit company-targeted confirmation, Phase 1 `OriginalSeedReviewFingerprint`, actor identity/source, authorization evidence (if supported), and reason -> acquires a **fresh `IWorkspaceLockHandle` (`lock #2`)** -> executes the complete **19-step ordering** in §2.4.1 -> closes all connections and releases `lock #2`.

##### Staleness & Concurrency Outcomes Matrix
| Event During Human Review Interval | Exact Phase 2 Outcome |
|---|---|
| **Another process mutates company data** | Step 6/7/9 detects `S2` or fingerprint mismatch (`P3_REVIEW_STALE_DATA_CHANGED`) -> **fail closed**, zero audit/activation. |
| **Another process modifies/deactivates Registry row** | Step 4 detects Registry state != `Provisioning` or identity mismatch -> **fail closed**, zero audit/activation. |
| **Company DB replaced or moved** | Step 5/6/9 detects missing/corrupt DB, different schema/seed, or fingerprint mismatch -> **fail closed**, zero audit/activation. |
| **Backup or Restore starts during review** | Step 3 detects active non-terminal operation for `companyId` -> **fail closed**, zero audit/activation. |
| **Crash / abandoned lock occurs during review** | Step 2 executes mandatory `RecoverWorkspaceAsync(lock #2)` before DB access; fails closed on `REGISTRY_CORRUPT` or `ManualRecoveryRequired`. |
| **Phase 1 fingerprint missing, malformed, or mismatched** | Step 9 rejects (`P3_REVIEW_FINGERPRINT_INVALID` / `P3_REVIEW_STALE_DATA_CHANGED`) -> **fail closed**, zero audit/activation. |
| **Another operator completes recovery / two simultaneous Phase 2 calls** | `lock #2` serializes calls strictly; first commits `ProvisionRepairActivated` + `(Ready, 1)`; second acquires lock afterward, observes `provisioning_state == Ready` at Step 4, and safely terminates/rejects with **zero duplicate audit entries** and zero state mutation. |
| **Phase 2 lock acquisition times out** | Step 1 throws `WorkspaceLockUnavailableException`; zero audit or Registry mutation. |

---

#### 2.4.4 Correction D — Real Operator Identity & Authorization Boundary (`DEC-P10-07.4` — NEW OPEN DECISION)

##### A. Verified Fact: No Authenticated Operator Subsystem Exists Today
As verified in §2.1, LedgerDesk v1 (`b2fba7a`) has **zero** authentication, user table, Windows identity integration, role/permission engine, or authorization service. A non-empty string passed as `OperatorId` is **NOT** verified identity and **NOT** authorization.

##### B. Explicit Four-Level Identity Taxonomy (Never Conflated)
| Level | Enum Value (`AuditActorIdentitySource`) | What It Actually Proves | Exists in LedgerDesk Today? |
|---|---|---|---|
| **1. Authenticated Identity** | `AuthenticatedUser` | Identity established by a trusted authentication subsystem | **No** *(not implemented)* |
| **2. Windows Process Identity** | `WindowsProcessIdentity` | OS account running the desktop process; NOT proof that a specific human approved recovery on an unlocked desktop | **Not wired** *(OS account only; not human auth)* |
| **3. Operator-Entered Identity** | `SelfAttested` | Unauthenticated text typed by whoever is at the keyboard | Plain string only (`audit_logs.operator_id`) |
| **4. Audit Actor Label** | *(Persisted metadata pair: `OperatorId` + `AuditActorIdentitySource` + `AuthenticationVerified`)* | Truthful record of the identity source used — never claims proof beyond that source | Proposed in `P10.1d` |

##### C. Safe Policy Alternatives (`DEC-P10-07.4` — EXPLICITLY OPEN)
No authentication, Windows impersonation, roles, or password storage is implemented in Phase 10. Instead, `CompanyProvisioningService` delegates P3 operator-authorization checks to `IOperatorRecoveryAuthorizationPolicy`:
- **Option A *(Recommended Safer Default — Fail-Closed Until Trusted Authorization Exists)*:** Default registration binds `FailClosedOperatorRecoveryAuthorizationPolicy`, which **rejects** unauthenticated P3 operator-confirmed activation (`P3_OPERATOR_AUTHORIZATION_UNAVAILABLE`) until a separately designed and PO-approved authentication/authorization subsystem is implemented. P3 recovery remains available whenever the caller supplies the original provisioning request (or under a future approved auth milestone). *Guarantees zero unauthenticated bypass and zero false claims of authorization.*
- **Option B *(Explicit PO-Accepted Single-Machine Unauthenticated Limitation)*:** Only if the Product Owner explicitly accepts LedgerDesk v1's single-machine offline trust boundary, binds `SingleMachineExplicitConfirmationPolicy` allowing explicit company-targeted P3 confirmation with a validated non-empty actor label (and optional OS process account capture), **strictly recording `actorIdentitySource = "SelfAttested"` (or `"WindowsProcessIdentity"`), `authenticationVerified = false`, and `authorizationMechanism = "SingleMachineUnauthenticatedExplicitConfirmation"`** — never claiming authenticated identity!

##### D. Truthful Audit Actor Semantics (`ProvisionRepairActivated`)
- `audit_logs.operator_id`: normalized actor identifier (trimmed, NFC; zero passwords/credentials/tokens).
- `audit_logs.reason`: validated non-empty operator-supplied reason.
- `audit_logs.occurred_at`: UTC timestamp from `TimeProvider.GetUtcNow()`.
- `audit_logs.new_state_json` (canonical JSON via `AuditPayloadSerializer`, zero PAN/GSTIN/TAN/address/credentials):
  ```json
  {"actorIdentitySource":"SelfAttested","authenticationVerified":false,"authorizationMechanism":"SingleMachineUnauthenticatedExplicitConfirmation","companyId":"<uuid>","companySchemaVersion":2,"defaultDocumentSeriesManifestVersion":"<v>","originalCallerInputAvailable":false,"recoveryClassification":"P3","s1VerificationPassed":true,"systemCoaManifestVersion":"<v>"}
  ```
  - `authenticationVerified` is **NEVER** `true` for `SelfAttested` or `WindowsProcessIdentity`!
  - Phase 1 and Phase 2 verify actor consistency (rejecting identity mismatch or authorization revocation between Phase 1 and Phase 2).

---

## 3. Milestone Dependencies, Execution Order & `P10.1a`–`P10.1c` Scope (Preserved from Rev 2–6)

- **Mandatory Technical DAG:** `P10.1a` depends only on Phase 9 (`b2fba7a`); `P10.1b`, `P10.1c`, and `P10.1d` each depend on `P10.1a`'s shared primitives (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and Phase 9 repos; `P10.2` depends on `P10.1b` + `P10.1c` + `P10.1d`; `P10.3` depends on `P10.1a`; `P10.4` depends on `P10.1c` + `P10.2` + `P10.3`; `P10.5` depends on `P10.1c` + `P10.2` + `P10.4`; `P10.6` depends on `P10.1a`–`P10.5`.
- **Recommended Sequential Execution Order (`DEC-P10-01` Option A):** `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`.
- **`P10.1a` (`8` files):** `ApplicationExceptions`, `AuditPayloadSerializer` (`net10.0` BCL only, recursive `Ordinal` sorting, duplicate-key rejection, pure `UInt128`/`decimal.GetBits` + unified RFC 8259 `JsonElement` numeric normalization with `effectiveExponent = explicitExponent - fractionalDigitCount`, `|explicitExponent| <= 1_000`, `10e-29 == 1e-28`, zero `float`/`double`), `CompanySettingRedactionPolicy`, `CompanySettingsService` (`PO-2`), Desktop DI & tests.
- **`P10.1b` (`7` files):** `FinancialYearService` (`FinancialYearStatus.Open`/`Locked` only, 7-table `FinancialYearActivitySummaryRecord`, audited `LockAsync`/`ReopenAsync`).
- **`P10.1c` (`5` files under Option A):** `DocumentSeriesService` (FY-locked guard on all 6 lifecycle mutations + transactional `IUnitOfWork` allocation overloads).

---

## 4. Updated & Recounted Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

- **`P10.1a`:** **`8` files** (`2` Modified + `6` New) — unchanged.
- **`P10.1b`:** **`7` files** (`4` Modified + `3` New) — unchanged.
- **`P10.1c` (`DEC-P10-06` Option A):** **`5` files** (`2` Modified + `3` New) — unchanged.
- **`P10.1d` (Recounted: `+1` New file over Rev 6 for Correction D's `OperatorRecoveryIdentityPolicy.cs` — `AuditActorIdentitySource`, `OperatorRecoveryActor`, `IOperatorRecoveryAuthorizationPolicy`, and default fail-closed/explicit policy per `DEC-P10-07.4`):**
  - **Base `P10.1d` (`DEC-P10-07` Option B — Registry v1 unchanged):** Exact **`17` files** (`8` Modified + `9` New):
    - *Modified (`8`):* `LedgerDesk.Application.csproj`, `LedgerDesk.DataAccess.csproj`, `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `DapperRepositoryHelper.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`, `ArchitectureBoundaryTests.cs`.
    - *New (`9`):* `ICompanyProvisioningRegistryStore.cs`, `CompanyProvisioningRegistryStore.cs`, `OperatorRecoveryIdentityPolicy.cs` *(NEW in Rev 7)*, `CompanyIdValidator.cs`, `SystemChartOfAccountsManifest.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs`.
  - **Under `DEC-P10-07` Option A + Insert Path 2B (`+8` core migration/enum files):** Exact **`25` files** (`14` Modified + `11` New).
  - **Under `DEC-P10-07` Option A + Insert Path 2A (`+8` core migration/enum files + `+4` Phase 9 test-fixture updates):** Exact **`29` files** (`18` Modified + `11` New).

---

## 5. Product Owner Decisions (ALL EXPLICITLY OPEN / NOT APPROVED)

- **`DEC-P10-01` (OPEN):** Milestone split & execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d` Option A recommended).
- **`DEC-P10-02` (OPEN):** Extend `ICompanyRegistryRepository` (Option A recommended, keeping transition methods strictly on internal `ICompanyProvisioningRegistryStore`) vs. separate read/write repos (Option B).
- **`DEC-P10-03` (OPEN):** Wiring `LedgerDesk.Calculations` engines (`ApplicationCalculationEngines` facade Option A recommended).
- **`DEC-P10-04` (OPEN):** Unambiguous `company_settings` redaction policy (fail-closed default-redact + safe-key allowlist + mandatory denylist override + `IsSensitive` flag Option A recommended; unconditional redaction Option B; fail-open Option C).
- **`DEC-P10-05` (OPEN):** Financial-year lock with unposted drafts (fail-closed block Option A recommended).
- **`DEC-P10-06` (OPEN):** `document_series` locked-FY enforcement (`DocumentSeriesService` Option A recommended vs. Company Migration `0003` Option B).
- **`DEC-P10-07` (OPEN):** Incomplete company provisioning representation & proposed Registry Migration `0002` (Option A recommended vs. Option B Registry v1 vs. Option C `workspace_operations_log`):
  - **`DEC-P10-07.2` (OPEN — Commitment Strategy):** Option 3 (No Durable Commitment — recommended) vs. Option 1 (Unkeyed SHA-256 integrity-only cleared on `Ready`) vs. Option 2 (HMAC-SHA-256 — not recommended).
  - **`DEC-P10-07.3` (OPEN — SQLite Insert Guard):** Path 2A (restore-restricted direct `'Ready'` insert guard; `29` files) vs. Path 2B (state-invariant guards only; `25` files).
  - **`DEC-P10-07.4` (NEW — OPEN — P3 Operator Identity & Authorization Policy, §2.4.4):** Option A *(Recommended Safer Default)* — fail-closed (`FailClosedOperatorRecoveryAuthorizationPolicy`) keeping operator-confirmed P3 activation blocked until a separately approved authentication/authorization subsystem exists; vs. Option B — explicit Product Owner acceptance of LedgerDesk v1's single-machine unauthenticated limitation, truthfully recording `actorIdentitySource = "SelfAttested"` (or `"WindowsProcessIdentity"`) and `authenticationVerified = false` in `audit_logs`.
- **`DEC-P10-08` (OPEN):** `document_series` lifecycle audit logging (all 6 admin mutations Option A recommended).
- **`TAX-GATE-01` (OPEN):** Mandatory external statutory compliance gate before production release.

---

## 6. Complete Deterministic Test Matrices (Updated for All Four Rev 7 Corrections)

Every milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

| Verification Area | Target Milestone | Required Deterministic Automated Tests |
|---|---|---|
| **1–4. Canonical Numeric/JSON, Audited Settings, FY Governance & Document-Series Governance** | `P10.1a`–`P10.1c` | Preserved in full from Revision 6 (all 8 numeric determinism categories incl. `10e-29 == 1e-28` & extreme exponents; atomic settings + redaction + privacy; 7-table FY shrink & `Open`/`Locked` + `ReopenAsync`; document-series locked-FY + concurrency + convention test). |
| **5. Application Ownership (`13` tests), Direct SQL (`10` tests) & Manifest Reconstruction (`20` tests)** | `P10.1d` | Preserved in full from Revision 6 (§7 Rows 5 & 7). |
| **6. Shape A / Shape B Manifest & Fingerprint Determinism (`17` Tests — Correction B)** | `P10.1d` | **(1)** Shape A valid initial seed; **(2)** Shape B valid seed + one valid `ProvisionRepairActivated`; **(3)** Duplicate `ProvisionSeeded` -> `S2` fail-closed; **(4)** Duplicate `ProvisionRepairActivated` -> `S2` fail-closed; **(5)** Unexpected third provisioning audit -> `S2`; **(6)** Malformed recovery JSON -> `S2`; **(7)** Recovery record with wrong `companyId` -> `S2`; **(8)** Recovery record with wrong `recoveryClassification` -> `S2`; **(9)** Recovery record with `s1VerificationPassed = false` -> `S2`; **(10)** Modified original `ProvisionSeeded` record -> fingerprint mismatch/`S2`; **(11)** Modified `accounts` or `document_series` seed rows -> fingerprint mismatch/`S2`; **(12)** Unrelated unexpected audit entry -> Concept B `S2` fail-closed; **(13)** Fingerprint byte-for-byte identical across Shape A Phase 1 review and Shape B retry after audit commit; **(14)** Fingerprint changes after any original seed data mutation; **(15)** Rejection after unexpected audit data mutation; **(16)** Culture-independent canonical serialization (`en-US`/`de-DE`/`fr-FR`/`tr-TR`); **(17)** Repeated Shape B verification inserts zero duplicate audit rows. |
| **7. Phase 1 / Phase 2 Separate Lock Lifetimes & Staleness (`14` Tests — Correction C)** | `P10.1d` | **(1)** Phase 1 releases `IWorkspaceLockHandle` before returning to UI; **(2)** Zero SQLite connections remain open during human review interval; **(3)** Another normal workspace operation acquires `IWorkspaceLock` cleanly during human review; **(4)** Phase 2 acquires a fresh exclusive `lock #2`; **(5)** Phase 2 revalidates ALL 12 P3 eligibility conditions & 30 tables; **(6)** Company data mutation between Phase 1 and Phase 2 invalidates fingerprint (`P3_REVIEW_STALE_DATA_CHANGED`); **(7)** Registry mutation between phases prevents activation; **(8)** Company DB replacement between phases detected & rejected; **(9)** Backup/Restore conflict started between phases prevents activation; **(10)** Abandoned lock occurring between phases triggers mandatory `RecoverWorkspaceAsync(lock #2)`; **(11)** Missing/malformed fingerprint prevents activation; **(12)** Stale review cannot be reused after recovery state changes; **(13)** Two simultaneous Phase 2 confirmations serialize via `lock #2` with zero duplicate `ProvisionRepairActivated` rows; **(14)** Lock timeout in Phase 2 produces zero audit and zero Registry mutation. |
| **8. Operator Identity & Authorization Boundary (`11` Tests — Correction D)** | `P10.1d` | **(1)** Trusted `AuthenticatedUser` substitute policy succeeds when authorized; **(2)** Missing authenticated identity rejected under Option A; **(3)** Unauthenticated `SelfAttested` identity rejected under Option A default and explicitly labeled `authenticationVerified = false` if Option B enabled; **(4)** `WindowsProcessIdentity` clearly distinguished from verified human identity (`authenticationVerified = false`); **(5)** Unauthorized operator rejected before Step 12 audit write; **(6)** Authorization revoked between Phase 1 and Phase 2 rejected in Phase 2 before Step 12; **(7)** Actor identity mismatch between Phase 1 review and Phase 2 confirmation rejected before Step 12; **(8)** `actorIdentitySource` accurately recorded in `audit_logs.new_state_json`; **(9)** Zero false claim of `authenticationVerified = true` for `SelfAttested`/`WindowsProcessIdentity`; **(10)** Zero password, credential, or sensitive token leakage in audit JSON, exceptions, `Exception.Data`, or `ILogger`; **(11)** Default fail-closed policy behavior verified when no trusted identity mechanism exists (`DEC-P10-07.4` Option A). |
| **9. P3 Strict Ordering, Audit-Before-Activation & Phase 9 Regressions (`20` P3 + `539` Regression Tests)** | `P10.1d` / All | All 20 P3 recovery scenarios (confirming zero audit write on any Step 1–11 failure or pre-commit cancellation, zero activation on Step 12–13 audit failure, Shape B crash-after-audit retry, zero startup auto-activation, intentional deactivation preserved, zero PII leaks) + Desktop DI (`ValidateScopes`, `ValidateOnBuild`) + full `>= 539` Phase 9 regression suite. |

---

## 7. Remaining Limitations & Unresolved Questions

1. **No authenticated user/operator subsystem exists in LedgerDesk v1** (`DEC-P10-07.4` OPEN: fail-closed default vs. explicit PO-accepted single-machine unauthenticated limitation).
2. **Direct external SQL mutation of `registry.db`** (`UPDATE companies SET provisioning_state = 'Ready', is_active = 1`) remains outside the supported trust boundary.
3. **Intra-assembly `internal` boundary** in `LedgerDesk.Application` is enforced by private non-DI Composition-Root wiring + automated `ArchitectureBoundaryTests` reflection scan.
4. **Open decisions & preflight deliverables:** `DEC-P10-01`..`DEC-P10-08` (including `DEC-P10-07.2`, `DEC-P10-07.3`, `DEC-P10-07.4`), `P10.1a` initial safe-key allowlist, `P10.1d` `SystemChartOfAccountsManifest` & default document-series prefix policy, and **`TAX-GATE-01`** all remain **OPEN**.

---

## 8. Explicit Non-Authorization Statement

- **Implementation Authorization:** **NOT GRANTED.**
- **Schema / Migration Authorization:** **NOT GRANTED.**
- **Authentication / Authorization Subsystem Implementation:** **NOT AUTHORIZED.**
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revisions 0 through 6 and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- No implementation may begin until independent review completes, the Product Owner resolves the open decisions, and explicit written authorization is granted.

