# LedgerDesk — Phase 10 Read-Only Preflight Plan (Revision 11)

**Document ID:** `PREFLIGHT-P10-REV11`
**Date:** `2026-12-30`
**Phase:** Phase 10 — Application Governance Services & Accounting Workflow Engine
**Mode:** **STRICTLY READ-ONLY APPLICATION INSPECTION & EXTERNAL PLANNING REVISION**
**Preflight Plan Status:** **PLANNING ONLY — IMPLEMENTATION, SCHEMA MIGRATION, AUTH/AUTHORIZATION & PRODUCTION-READINESS AUTHORIZATION ARE NOT GRANTED.** *(All proposed contracts, schemas, migrations, policies, reconciliation rules, and implementation items require separate explicit Product Owner approval and written authorization.)*
**Product Owner Decisions (`DEC-P10-01`..`DEC-P10-08`, `DEC-P10-07.2`..`DEC-P10-07.9`):** **ALL EXPLICITLY OPEN / NOT APPROVED**
**Statutory Compliance Gate (`TAX-GATE-01`):** **EXPLICITLY OPEN (Mandatory Before Production Release — Outside Phase 10 Scope)**
**Clean-Room Compliance:** Verified (`C:\REA-Workspace\Vyapar` never accessed; zero external code reused)

---

## 1. Historical Preservation, Verified Baselines & Revision History

### 1.1 Preservation Statement
- Revisions 0 through 10 ([Rev0](./Phase10-ReadOnly-Preflight-Plan-Rev0.md), [Rev1](./Phase10-ReadOnly-Preflight-Plan-Rev1.md), [Rev2](./Phase10-ReadOnly-Preflight-Plan-Rev2.md), [Rev3](./Phase10-ReadOnly-Preflight-Plan-Rev3.md), [Rev4](./Phase10-ReadOnly-Preflight-Plan-Rev4.md), [Rev5](./Phase10-ReadOnly-Preflight-Plan-Rev5.md), [Rev6](./Phase10-ReadOnly-Preflight-Plan-Rev6.md), [Rev7](./Phase10-ReadOnly-Preflight-Plan-Rev7.md), [Rev8](./Phase10-ReadOnly-Preflight-Plan-Rev8.md), [Rev9](./Phase10-ReadOnly-Preflight-Plan-Rev9.md), and [Rev10](./Phase10-ReadOnly-Preflight-Plan-Rev10.md)) are preserved **byte-for-byte untouched** as historical planning artifacts.
- All Phase 9 planning, reconciliation, and acceptance documents remain **byte-for-byte untouched**.
- This Revision 11 document supersedes Revision 10 solely as the active proposed planning specification resolving the remaining material clarifications on the proposed authorization contract status, v1 identity/revocation boundaries, non-durable vs. append-only continuation evidence, and v1-supportable vs. deferred future tests.

### 1.2 Verified Read-Only Git Baselines
| Repository | Path | Branch | Verified `HEAD` | Working Tree & Index |
|---|---|---|---|---|
| **Application** | `C:\LedgerDesk_repo\LedgerDesk` | `main` | `b2fba7a22c84a899ae125f54fb5a8b55aa76736e` | **Clean** (`0` modified, `0` staged, `0` untracked) |
| **Planning** | `C:\LedgerDesk-Planning` | `main` | `12bae01b5cb72010e05e8ca376e6ef405ccf97cc` | Clean prior to writing this additive file (`P10/Phase10-ReadOnly-Preflight-Plan-Rev11.md`) |

### 1.3 Revision History (Changes from Revision 10 to Revision 11)
| Clarification | Revision 10 Finding Addressed | Resolution in Revision 11 |
|---|---|---|
| **1. Proposed Authorization Policy Contract Status** | Revision 10 referenced `IOperatorRecoveryAuthorizationPolicy` in ways that could be misread as an already-available capability. | Explicitly documented in §2.1 & §2.3.1.A that `IOperatorRecoveryAuthorizationPolicy`, `OperatorRecoveryActor`, and `AuditActorIdentitySource` are **proposed future Phase 10 design contracts that do NOT exist** in the `b2fba7a` baseline; their behavior, trust boundary, and implementation remain wholly governed by open PO decisions. |
| **2. Corrected v1 Identity & Revocation Claims** | Revision 10 included phrases such as "fully honored" / "honors revocation" that implied independent human-identity revocation exists in v1. | Removed/qualified all such claims across §2.3.1, §2.3.3, §5, §6, and §7; added an explicit **v1 Inspectable Capabilities vs. v1 Unavailable Capabilities** boundary table (§2.3.1.A) strictly separating local metadata/policy checks from separately approved future authentication/revocation subsystems. |
| **3. Explicit Non-Durable (Transient) Continuation Evaluation** | Revision 10 recommended Option A without explicitly emphasizing that the retry continuation evaluation is transient and unrecorded durably. | Made explicit in §2.3.1.B–D that under `DEC-P10-07.8` Option A + `DEC-P10-07.9` Option A, the retry continuation check is **transient**, writes zero audit events, and neither `ProvisionRepairAuthorized` nor Registry `Ready` is durable proof that a later continuation check occurred or passed; detailed exact locally inspectable checks vs. unavailable checks. |
| **4. New Open PO Decision `DEC-P10-07.9`** | The durability trade-off for continuation evaluation evidence needed an explicit PO decision. | Added **`DEC-P10-07.9` (OPEN)** comparing **Option A (Transient Continuation Evaluation — Recommended for v1)** vs. **Option B (Append-Only `ProvisionRepairContinuationChecked` Event)** across auditability, privacy, retry complexity, crash recovery, and implementation scope, including exact metadata, crash window, Shape B2 idempotency, and strict non-overclaim rules (§2.3.1.D, §5). |
| **5. Partitioned Executable v1 vs. Deferred Future-Subsystem Tests** | Revision 10 mixed revocation/authenticated-identity test language into Phase 10 v1 test rows. | Split §6 cleanly into **Part A (Executable Phase 10 v1 Deterministic Tests)** supportable by local metadata/policy design and **Part B (Deferred Future-Capability Tests)** explicitly marked non-executable in Phase 10 v1 and conditional on a separately approved authentication/revocation subsystem. |

---

## 2. Verified Source Facts, Ownership Design & Hardened P3 Recovery Protocol

### 2.1 Verified Current Application Facts (`C:\LedgerDesk_repo\LedgerDesk` @ `b2fba7a`)
*Every fact below is verified directly against existing source files in `C:\LedgerDesk_repo\LedgerDesk` and is strictly separated from proposed Phase 10 future design (§2.2–§6).*

1. **Existing SQLite Read-Only Session Infrastructure (`ISqliteConnectionFactory.cs`, `SqliteConnectionFactory.cs`, `SqliteUnitOfWorkFactory.cs`, `IUnitOfWorkFactory.cs`, `DapperRepositoryHelper.cs`):**
   - `SqliteConnectionFactory.OpenReadOnlyValidatedAsync` (`SqliteConnectionFactory.cs:243-279`) opens SQLite connections with `Mode = SqliteOpenMode.ReadOnly`, `Pooling = false`, `ForeignKeys = true`, and executes `ReadOnlyVerificationPragmas` (`PRAGMA query_only = ON`; never executes `PRAGMA journal_mode = WAL` and never sets `immutable=1`, ensuring accurate reads of uncheckpointed `-wal` frames). Any write statement on such a connection is rejected by SQLite itself (`SQLITE_READONLY`).
   - `SqliteUnitOfWorkFactory` (`SqliteUnitOfWorkFactory.cs:231-262, 310-340`) already exposes **held-lock** read-only session overloads (`OpenRegistryReadOnlySessionAsync(IWorkspaceLockHandle, CancellationToken)` and `OpenCompanyReadOnlySessionAsync(string, IWorkspaceLockHandle, CancellationToken)`), validating caller lock ownership and schema readiness while disposing the connection without releasing the caller's lock.
   - `IUnitOfWorkFactory` (`IUnitOfWorkFactory.cs:7-41`) exposes write-capable `CreateRegistryUnitOfWorkAsync` and `CreateCompanyUnitOfWorkAsync` only (`DEC-P9-03` prohibits SQLite types in `LedgerDesk.Application`).
   - `DapperRepositoryHelper.ExecuteReadOnlyAsync` (`DapperRepositoryHelper.cs:57-82`) acquires its **own** lock via `OpenCompanyReadOnlySessionAsync(companyId)`, so code holding `lock #2` MUST use the held-lock `Open*ReadOnlySessionAsync(heldWorkspaceLock)` overloads inside `LedgerDesk.DataAccess` rather than standalone lock-acquiring reads.
2. **Audit Schema, Append-Only Triggers & Repository (`company-schema.sql`, `IAuditLogRepository.cs`, `AuditLogRepository.cs`):**
   - `audit_logs` (`company-schema.sql:207-231`) enforces strict immutability via `trg_audit_logs_append_only_update` and `trg_audit_logs_append_only_delete` (`AUDIT_IMMUTABLE`).
   - `AuditLogRepository.AppendAsync` (`AuditLogRepository.cs:71-92`) requires an active `BEGIN IMMEDIATE` `IUnitOfWork` transaction and executes strictly `INSERT INTO audit_logs`.
3. **Existing P9.4 Recovery & Registry Contracts (`WorkspaceRecoveryService.cs`, `WorkspaceOperationsJournal.cs`, `registry-schema.sql`, `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `ICompanyProfileRepository.cs`):**
   - `WorkspaceRecoveryService.RecoverWorkspaceAsync(IWorkspaceLockHandle, CancellationToken)` (`L100-177`) verifies `registry.db` integrity read-only first (`REGISTRY_CORRUPT` fails closed without acknowledging abandoned lock), commits each `workspace_operations_log` transition in its own `BEGIN IMMEDIATE` transaction (`WorkspaceOperationsJournal.cs:615-751, 1047`), closes its Registry connection before returning, never mutates `companies` directly, writes **zero** rows to `company.db` `audit_logs`, and may restore `.pre-restore` or execute forward company migrations (`L748-750`) during `Restore` recovery.
   - `companies` (`registry-schema.sql:62-91`) enforces immutable `company_id`, `database_path`, and `created_at`; `ICompanyRegistryRepository` is currently read-only (`IsRegistryInitializedAsync`, `GetRegisteredCompanyCountAsync`); `provisioning_state` does not exist yet in Registry v1.
4. **Verified Absence of Authentication, Authorization, Revocation & Policy Contracts in the Current Baseline:**
   - **Verified:** Zero authentication, user/session, role, permission, revocation, or Windows-identity abstractions exist anywhere in `src/` or database schemas.
   - **Verified:** `IOperatorRecoveryAuthorizationPolicy`, `OperatorRecoveryActor`, `AuditActorIdentitySource`, and `AuditPayloadSerializer` do **NOT** currently exist anywhere in `C:\LedgerDesk_repo\LedgerDesk`; they are strictly **proposed future Phase 10 design contracts**.
   - The **only** operator fields in the current codebase are nullable plain-text `audit_logs.operator_id` and `stock_adjustments.operator_id`.
   - The current application **cannot** authenticate a human operator, establish cryptographically verified identity, prove human continuity, or perform independent human-identity revocation.
5. **Preserved Verified Facts (Rev 2–10):**
   - `FinancialYearStatus` (`Open = 0`, `Locked = 1`); `DocumentSeriesType` (`10`), `DocumentSeriesResetPolicy` (`2`), `CompanySettingValueType` (`4`), `WorkspaceOperationType` (`2`); `60/60` `CHECK IN` drift guard; `30`-table `company-schema.sql`; `<InternalsVisibleTo>` precedent; 7-project acyclic DAG; `4` existing Phase 9 test files with raw `INSERT INTO companies`.

---

### 2.2 Preserved Provisioning Ownership, Recovery Classification, Lock Lifetimes & Commitment Boundaries (Rev 5–10)
- Separate SQLite files (`registry.db` and `Companies/<uuid>/company.db`, `ATTACH` prohibited) cannot share one atomic SQLite transaction; automatic recovery NEVER treats `is_active = 0` as incomplete provisioning.
- **`DEC-P10-07` (OPEN):** Option A *(Recommended — Registry Migration `0002` adds `companies.provisioning_state`)* vs. Option B (Registry v1) vs. Option C (`workspace_operations_log`, not recommended); **`DEC-P10-07.2` (OPEN):** Option 3 *(Recommended — No Durable Commitment)* vs. Option 1 vs. Option 2; **`DEC-P10-07.3` (OPEN):** Path 2A (`29` files) vs. Path 2B (`25` files); direct external SQL `UPDATE companies SET provisioning_state = 'Ready', is_active = 1` remains outside the SQLite trust boundary.
- **Application-Level Ownership Boundary:** Public `ICompanyRegistryRepository` exposes read & `Ready`-company lifecycle ONLY; proposed `internal interface ICompanyProvisioningRegistryStore` (`Application`) + `internal sealed class CompanyProvisioningRegistryStore` (`DataAccess`) are wired privately inside `ServiceCollectionExtensions` factory lambda for `ICompanyProvisioningService`, NEVER registered in `IServiceCollection`, and enforced by `ArchitectureBoundaryTests`.
- **Preserved P3 Safeguards:** Truthful `ProvisionRepairAuthorized` event (`DEC-P10-07.5` OPEN, recommending NO `ProvisionRepairCompleted`); separate Phase 1 (`lock #1`) & Phase 2 (`lock #2`) lock lifetimes; actor-neutral Phase 1 (`OriginalSeedReviewFingerprint` is strictly a change-detection token, never an identity/auth credential); `DEC-P10-07.4` OPEN (Option A fail-closed default vs. Option B PO-accepted single-machine unauthenticated limitation); `DEC-P10-07.6` OPEN (Option A same-actor & identity-source match on Shape B retry); `DEC-P10-07.7` OPEN (Option A 5-domain P3-read-only already-Ready reconciliation); exhaustive 30-table `S0`/`S1`/`S2` & 16-point Shape B contracts.

---

### 2.3 Hardened Retry Authorization Semantics, Continuation Evidence & P3-Read-Only Boundary (Rev 10–11)

#### 2.3.1 Proposed Authorization Contract Status, v1 Capability Boundary & Continuation Semantics

##### A. Explicit Status of Proposed `IOperatorRecoveryAuthorizationPolicy` & v1 Capability Boundary
- **Contract Status (Proposed Future Design Only):** `IOperatorRecoveryAuthorizationPolicy`, `OperatorRecoveryActor`, and `AuditActorIdentitySource` do **NOT** exist in the current `b2fba7a` baseline. They are proposed Phase 10.1d contracts whose behavior, trust boundary, and concrete implementation remain strictly subject to open PO decisions (`DEC-P10-07.4`, `DEC-P10-07.6`, `DEC-P10-07.8`, `DEC-P10-07.9`). Proposed policy checks are **NOT** existing or currently available application capabilities.

| Capability Category | Exact Scope in Proposed Phase 10 v1 Design |
|---|---|
| **What the Proposed v1 Design CAN Inspect** | (1) Recorded `audit_logs.operator_id` and `new_state_json` metadata (`actorIdentitySource`, `authenticationVerified`, `authorizationMechanism`, `companyId`, schema/manifest versions, `recoveryClassification`, `s1VerificationPassed`); (2) Exact trimmed/NFC `Ordinal` string match of retry `ActorId` and exact enum match of `IdentitySource` against the original `ProvisionRepairAuthorized` event (`DEC-P10-07.6` Option A); (3) Configured local policy mode and local rules actually supported by the approved v1 policy implementation (e.g., whether active local DI binds `FailClosedOperatorRecoveryAuthorizationPolicy` under `DEC-P10-07.4` Option A vs. PO-approved `SingleMachineExplicitConfirmationPolicy` under Option B, and whether the recorded `authorizationMechanism`/`actorIdentitySource` is accepted by current local configuration). |
| **What v1 CANNOT Establish *(Requires a Separately Designed, PO-Approved & Implemented Auth/Revocation Subsystem)*** | (1) That the current operator at the keyboard is the same physical human who originally authorized recovery; (2) That any human identity has been cryptographically authenticated; (3) That a human user's authorization has been independently revoked; (4) That an authenticated user session is still active or has not expired/been invalidated; (5) That matching `SelfAttested` identifiers prove continuity of human identity. |

##### B. Seven Distinct Concepts & Non-Durable (Transient) Continuation Semantics
1. **Original Operator Confirmation:** Explicit company-targeted confirmation (`ConfirmActivation == true && ConfirmedCompanyId == CompanyId`) + normalized `Reason` supplied during the original Shape A attempt.
2. **Original Authorization Policy Evaluation:** Proposed `IOperatorRecoveryAuthorizationPolicy` evaluation that passed during the original Shape A attempt before `company.db` Tx A committed.
3. **Original Durable Authorization Evidence:** The immutable `ProvisionRepairAuthorized` row in `company.db` `audit_logs` (`AUDIT_IMMUTABLE`), proving (1) and (2) passed at original Tx A commit time — **never** proving any later retry check or later confirmation.
4. **Retry Actor Consistency:** Syntactic & attribution match (`ActorId` trimmed/NFC `Ordinal` + `IdentitySource` enum) on Shape B retry against the original row (`DEC-P10-07.6` Option A) — **never** proof of the same physical human.
5. **Fresh Retry Continuation Eligibility Evaluation:** A live check run during Shape B retry evaluating locally inspectable metadata and configured local policy rules (whether `ProvisionRepairAuthorized` passes all 16 structural/canonical invariants, whether retry actor/source matches under `DEC-P10-07.6`, and whether the active local policy configuration still accepts the recorded `authorizationMechanism`/`actorIdentitySource` for continuation). **It is NOT a new human approval, and in v1 it does NOT perform cryptographic identity verification or independent human-identity revocation.**
6. **Fresh Retry Confirmation *(Only If Explicitly Required Under `DEC-P10-07.8` Option B)***: Not required under recommended `DEC-P10-07.8` Option A unless product policy explicitly mandates Option B.
7. **Registry Activation Authorization:** Combined satisfaction of durable `ProvisionRepairAuthorized` + intact 30-table `OriginalSeedManifest`/Shape B invariants + passing continuation eligibility check permitting Registry Tx B (`Provisioning -> Ready`).

**Explicit Non-Durable Continuation Properties Under `DEC-P10-07.8` Option A + `DEC-P10-07.9` Option A:**
- The fresh continuation eligibility evaluation is **transient** (in-memory during the retry invocation only).
- **Zero** separate audit event records its execution or outcome.
- The original `ProvisionRepairAuthorized` row does **NOT** prove that a later continuation evaluation occurred or passed.
- A Registry `Ready` state (`provisioning_state = 'Ready', is_active = 1`) does **NOT** independently prove that the transient continuation evaluation passed.
- Neither the original `ProvisionRepairAuthorized` row nor the Registry `Ready` state may ever be presented as durable evidence of the later continuation evaluation.

##### C. Policy Comparison for Retry Semantics (`DEC-P10-07.8` — OPEN)
| Dimension | **Option A — Original Authorization Remains Authoritative *(Recommended Default)*** | **Option B — Every Retry Requires a New Authorization Decision** |
|---|---|---|
| **Meaning of Retry** | Continuation of original `ProvisionRepairAuthorized` after live local-policy eligibility evaluation confirms continuation is permitted under current local policy. | A brand-new operator confirmation and brand-new authorization decision on every retry. |
| **Second Confirmation** | Not required unless explicitly mandated by product policy. | Mandatory on every retry. |
| **Local Policy Config Changes** | Evaluated live before Registry Tx B (e.g., if local policy switched from Option B back to fail-closed Option A or disallows the recorded `authorizationMechanism`, continuation fails closed). *(Independent human-identity revocation is NOT available in v1 and is deferred to a future separately approved auth/revocation subsystem.)* | Evaluated via new policy check before Tx A2 and Tx B *(subject to the exact same v1 limitation: no human-identity revocation exists in v1)*. |
| **Audit Event & Crash Surface** | Zero new authorization events (evidence durability governed separately by **`DEC-P10-07.9`** below); strictly idempotent under `DEC-P10-07.9` Option A. | Requires a new append-only event (`ProvisionRepairRetryAuthorized`) before Tx B (Shape B2), a new Tx A2 crash window, and retry-chain cap rules; requires explicit PO approval. |

##### D. New Open PO Decision: Continuation Evidence Durability Trade-Off (`DEC-P10-07.9` — NEW OPEN DECISION)
When `DEC-P10-07.8` Option A is selected (original `ProvisionRepairAuthorized` remains authoritative and retry performs continuation eligibility evaluation rather than a new human authorization), should the retry continuation evaluation remain transient or be durably recorded?

| Dimension | **Option A — Transient Continuation Evaluation *(RECOMMENDED FOR v1)*** | **Option B — Append-Only Continuation Evidence (`ProvisionRepairContinuationChecked`)** |
|---|---|---|
| **Event Name & Semantics** | **None.** Continuation evaluation runs in-memory during Shape B retry and is not persisted to `audit_logs`. Original `ProvisionRepairAuthorized` records the original decision only. | Adds a new append-only audit event proposed as **`ProvisionRepairContinuationChecked`** committed in `company.db` Tx A2 *before* Registry Tx B. Strictly records that a continuation eligibility check ran and passed — **never falsely claims a new human authorization** and **never claims authenticated identity or independent revocation** unless a separately approved subsystem actually supplies that evidence. |
| **Required Metadata** | N/A (sanitized diagnostic logging via `ILogger` only; zero PII). | `entity_type = "CompanyProvisioning"`, `entity_id = companyId`, `operation = "ProvisionRepairContinuationChecked"`, `previous_state_json = NULL`, `occurred_at = UTC`, `operator_id = normalizedActorId`; canonical `new_state_json` containing: `companyId`, `originalAuthorizationAuditLogId`, `actorComparisonOutcome = "Matched"`, `recordedActorIdentitySource`, `continuationEvaluationOutcome = "Accepted"`, `localPolicyName`, `localPolicyVersion`, `authenticationVerified` (`false` in v1), `revocationCheckPerformed` (`false` in v1). Original `ProvisionRepairAuthorized` stays strictly immutable (`AUDIT_IMMUTABLE`). |
| **Auditability** | **Explicit Limitation:** An offline auditor reviewing `audit_logs` + `registry.db` sees the original `ProvisionRepairAuthorized` row and the final Registry `Ready` state, NOT a durable timestamp/result proving that a subsequent retry continuation check ran. Acceptable in v1 only when this evidence limitation is explicitly acknowledged by PO. | **Higher forensic trail:** Durably records when a retry continuation check passed, which local policy version evaluated it, and that actor/source comparison matched — while explicitly recording `authenticationVerified = false` and `revocationCheckPerformed = false` in v1 so no auditor mistakes it for authenticated revocation. |
| **Privacy** | Zero additional persisted fields (minimal footprint). | Safe if strictly limited to non-PII canonical metadata above (no PAN/GSTIN/TAN/address/credentials); `operator_id` repeats the already-recorded normalized actor identifier. |
| **Crash Window & Retry Idempotency** | **Simplest (`0` extra crash windows):** `company.db` stays Shape B (`2` rows); repeated retries after Registry failures are cleanly idempotent with zero additional `company.db` writes. | **Adds a new crash window** between committing `ProvisionRepairContinuationChecked` (Tx A2) and committing Registry Tx B. Introduces **Shape B2** (`1` `ProvisionSeeded` + `1` `ProvisionRepairAuthorized` + `1` `ProvisionRepairContinuationChecked`): a retry observing an already-valid Shape B2 validates all 3 rows (verifying `originalAuthorizationAuditLogId`, actor/source match, and current local policy acceptance) without inserting a duplicate `ProvisionRepairContinuationChecked` row (capping at `1` continuation check row per recovery, or rejecting duplicates as `S2`). |
| **Implementation Scope** | **Zero additional scope** over Rev 10 (`0` new event types, `0` new shapes, `0` new files). | **Expanded `P10.1d` scope:** new canonical JSON payload contract, Tx A2 write path, Shape B2 exhaustive validator, Branch 2 Shape B2 reconciliation rules, and extra crash/idempotency tests (requires explicit PO approval before authorization). |

- **Recommendation (`DEC-P10-07.9` — OPEN):** **Option A (Transient Continuation Evaluation)** is recommended for LedgerDesk v1 because v1 has no authenticated user/revocation subsystem whose verification would justify adding a Shape B2 audit state and an extra Tx A2 crash window — provided the Product Owner explicitly accepts that the later continuation evaluation is non-durable and never inferred from `ProvisionRepairAuthorized` or Registry `Ready`. If the Product Owner requires a durable audit timestamp for every Shape B retry check even under v1 local-policy metadata, select **Option B (`ProvisionRepairContinuationChecked`)**. Decision remains **OPEN / NOT APPROVED**.

##### E. Exact Audit Evidence Meaning & Limitations Table (Updated for Rev 11)
| Evidence | When Created | What It Proves | What It Does Not Prove |
|---|---|---|---|
| **Original `ProvisionRepairAuthorized`** | Original Shape A `company.db` Tx A | Original P3 eligibility, company-targeted confirmation, and configured local policy decision passed at original Tx A commit time | Later retry confirmation, later continuation evaluation execution/pass, human identity authentication, or human revocation |
| **Shape B actor comparison** | Shape B retry (Branch 1 or Branch 2) | Recorded `operator_id` and `actorIdentitySource` match the retry caller's metadata under `DEC-P10-07.6` Option A | Continuity of the same physical human or authenticated identity |
| **Fresh continuation evaluation (transient under `DEC-P10-07.9` Option A)** | In-memory during Shape B retry | Current configured local policy accepts or rejects continuing the original authorization based on locally inspectable metadata & local config | Durable proof in `audit_logs` (under Option A), cryptographic identity authentication, or independent human-identity revocation in v1 |
| **Optional `ProvisionRepairContinuationChecked` *(only if `DEC-P10-07.9` Option B approved)*** | Shape B retry `company.db` Tx A2 *(not emitted under Option A)* | That a continuation check ran, actor/source matched, and the named local policy version accepted continuation at that UTC timestamp | New human authorization, cryptographic authentication (`authenticationVerified = false` in v1), or human revocation (`revocationCheckPerformed = false` in v1) |
| **Fresh confirmation *(only if `DEC-P10-07.8` Option B approved)*** | Option B retry only *(not required under Option A)* | A new explicit company-targeted confirmation was supplied on retry | That the original `ProvisionRepairAuthorized` event recorded the later confirmation |
| **Registry `Ready` state (`provisioning_state = 'Ready', is_active = 1`)** | Registry Tx B | Registry activation state was durably committed | Complete P3 audit correctness, seed integrity, or that a transient continuation evaluation passed |

##### F. Updated 10-Step Shape B Retry Sequence (Under Recommended `DEC-P10-07.6` / `.07.8` / `.07.9` Option A)
1. Acquire fresh exclusive workspace lock (`lock #2`).
2. Complete mandatory Category A P9.4 recovery (`IWorkspaceRecoveryService.RecoverWorkspaceAsync(lock #2, ct)`).
3. Inspect Registry state and zero active/deferred conflicting P9.4 ops for `companyId`; branch explicitly into **Branch 1 (`Provisioning`, `is_active = 0`)** or **Branch 2 (`Ready`, `is_active = 1`)**.
4. Revalidate company schema (`v2`), SQLite integrity/FK checks, complete 30-table `OriginalSeedManifest`, and `OriginalSeedReviewFingerprint`.
5. Exhaustively validate the existing immutable `ProvisionRepairAuthorized` row against all 16 Shape B invariants.
6. Enforce `DEC-P10-07.6` Option A actor/source metadata match (`ActorId` trimmed/NFC `Ordinal` AND `IdentitySource` exact enum match); fail closed (`P3_SHAPE_B_ACTOR_MISMATCH`) on mismatch.
7. Execute **transient local-policy continuation eligibility evaluation** via proposed `IOperatorRecoveryAuthorizationPolicy` over locally inspectable metadata and configured local policy rules (checking whether active local policy still accepts the recorded `authorizationMechanism`/`actorIdentitySource` and local policy mode); fail closed (`P3_CONTINUATION_POLICY_REJECTED`) if rejected. *(Does not perform unavailable v1 human-identity revocation.)*
8. Treat retry strictly as continuation of the original decision (zero duplicate audit row under `DEC-P10-07.9` Option A; no second confirmation unless `DEC-P10-07.8` Option B is approved).
9. **Branch 1 (`Provisioning`, `is_active = 0`):** Close `company.db` read-only handle, open Registry Tx B (`CreateRegistryUnitOfWorkAsync(lock #2)`), execute guarded `Provisioning -> Ready`, commit Tx B, and read-back verify.
10. **Branch 2 (`Ready`, `is_active = 1`):** Execute strictly P3-read-only 5-domain reconciliation (§2.3.2) with zero P3 writes and return `ReconciledAlreadyReady` or explicit manual-investigation fail-closed outcome.

---

#### 2.3.2 Preserved P3-Read-Only Already-Ready Branch 2 Boundary (After Mandatory P9.4 Recovery)
- **Category A (Mandatory P9.4 Recovery):** Runs at Step 2 (`RecoverWorkspaceAsync(lock #2)`) before Branch 2; governed strictly by P9.4 (`workspace_operations_log` transitions, `.pre-restore` restore, forward company migrations; zero `audit_logs` writes and zero direct `companies` writes); **NEVER rolled back** if later P3 Branch 2 checks fail.
- **Category B (P3 Branch 2 Already-Ready Reconciliation — Strictly P3-Read-Only After Category A):**
  - Entered ONLY after Category A completes cleanly (`RegistryWasInitialized == true`, `!WasAbandoned || IsAbandonedRecoveryCompleted`, `HasManualRecoveryRequired == false`, zero active/deferred ops on `companyId`).
  - Uses ONLY held-lock read-only SQLite sessions (`SqliteUnitOfWorkFactory.OpenRegistryReadOnlySessionAsync(lock #2)` and `OpenCompanyReadOnlySessionAsync(companyId, lock #2)` inside internal `LedgerDesk.DataAccess` methods, enforcing `SqliteOpenMode.ReadOnly` + `Pooling = false` + `PRAGMA query_only = ON`, `DEC-P9-03` compliant, zero write UoWs opened).
  - Performs **zero** P3 audit inserts, **zero** P3 Registry writes, **zero** P3 company DB writes, **zero** activation transitions, **zero** historical audit updates/deletes, and **zero** automatic `Ready -> Provisioning` rollbacks.
  - Verifies all 5 independent domains + Shape B actor metadata match + local-policy continuation eligibility, returning `ReconciledAlreadyReady` or explicit `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`, closing all read-only connections before releasing `lock #2`.
- All 7 failure conditions across the Category A / Branch 2 boundary (from Rev 10 §2.3.2.C) remain intact.

---

#### 2.3.3 Cross-Check Interaction Analysis (Scenarios A–F — Updated for Rev 11)
| Scenario | End-to-End Deterministic Behavior |
|---|---|
| **Scenario A — Shape B Retry With Local Policy Accepting Continuation** | Original `ProvisionRepairAuthorized` exists -> same actor & identity source retry -> Category A P9.4 recovery succeeds -> Branch 1 validates 30-table `OriginalSeedManifest`, fingerprint, and 16-point Shape B -> transient local-policy continuation evaluation accepts -> zero duplicate audit event (under `DEC-P10-07.9` Option A), zero false claim that original event recorded the retry -> guarded Registry Tx B commits `(Ready, 1)` -> read-back confirms success. |
| **Scenario B — Local Policy Configuration Rejects Continuation** | Original `ProvisionRepairAuthorized` exists -> current local policy configuration rejects continuation (e.g., local policy changed to fail-closed `DEC-P10-07.4` Option A or recorded `authorizationMechanism` no longer permitted) -> Registry Tx B is **blocked** -> original audit event stays strictly immutable -> zero fabricated events. *(Independent human-identity revocation is deferred to a future separately approved auth/revocation subsystem.)* |
| **Scenario C — Crash After Original Tx A Commit** | `company.db` holds valid Shape B; Registry stays `(Provisioning, 0)` -> retry acquires fresh `lock #2`, runs Category A recovery, validates original Shape B evidence without duplicating it, runs continuation evaluation per approved `DEC-P10-07.8`/`DEC-P10-07.9`, and completes Registry Tx B. |
| **Scenario D — Registry Already Ready (Post-Tx-B Crash)** | Mandatory Category A P9.4 recovery runs first and valid Category A mutations are preserved -> Step 4 detects `(Ready, 1)` -> enters strictly P3-read-only Branch 2 (`SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON`) -> all 5 domains + Shape B actor match + local-policy continuation check pass -> zero P3 writes -> returns `ReconciledAlreadyReady`. |
| **Scenario E — Category A Recovery Succeeds, Branch 2 Fails** | Step 2 commits valid Category A P9.4 recovery -> Branch 2 fails one or more checks -> **valid Category A mutations remain preserved intact (NEVER rolled back)** -> returns explicit P3 failure / `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED` -> zero P3-specific mutations. |
| **Scenario F — Already-Ready State Lacks Valid Authorization Evidence** | Registry is `(Ready, 1)` while `company.db` has Shape A, malformed Shape B, or unexpected audit -> Branch 2 Domain 4 fails closed -> zero `Ready -> Provisioning` rollback, zero fabricated `ProvisionRepairAuthorized` row -> returns `P3_ALREADY_READY_MANUAL_INVESTIGATION_REQUIRED`. |

---

## 3. Milestone Dependencies, Execution Order & `P10.1a`–`P10.1c` Scope (Preserved from Rev 2–10)

- **Mandatory Technical DAG:** `P10.1a` depends only on Phase 9 (`b2fba7a`); `P10.1b`, `P10.1c`, and `P10.1d` each depend on `P10.1a` (`ApplicationExceptions`, `AuditPayloadSerializer`, `TimeProvider`) and Phase 9 repos; `P10.2` depends on `P10.1b` + `P10.1c` + `P10.1d`; `P10.3` depends on `P10.1a`; `P10.4` depends on `P10.1c` + `P10.2` + `P10.3`; `P10.5` depends on `P10.1c` + `P10.2` + `P10.4`; `P10.6` depends on `P10.1a`–`P10.5`.
- **Recommended Sequential Execution Order (`DEC-P10-01` Option A):** `P10.1a -> P10.1b -> P10.1c -> P10.1d -> P10.2 -> P10.3 -> P10.4 -> P10.5 -> P10.6`.
- **`P10.1a` (`8` files):** `ApplicationExceptions`, `AuditPayloadSerializer` (`net10.0` BCL only, recursive `Ordinal` sorting, duplicate-key rejection, pure `UInt128`/`decimal.GetBits` + unified RFC 8259 `JsonElement` numeric normalization), `CompanySettingRedactionPolicy`, `CompanySettingsService` (`PO-2`), Desktop DI & tests.
- **`P10.1b` (`7` files):** `FinancialYearService` (`FinancialYearStatus.Open`/`Locked` only, 7-table `FinancialYearActivitySummaryRecord`, audited `LockAsync`/`ReopenAsync`).
- **`P10.1c` (`5` files under Option A):** `DocumentSeriesService` (FY-locked guard on all 6 lifecycle mutations + transactional `IUnitOfWork` allocation overloads).

---

## 4. Recounted Proposed File Allowlists (DRAFT — NOT AUTHORIZED)

Under recommended Option A policies (`DEC-P10-07.5`–`DEC-P10-07.9`), Revision 11 adds **zero** files to any allowlist:
- **`P10.1a`:** **`8` files** (`2` Modified + `6` New) — unchanged.
- **`P10.1b`:** **`7` files** (`4` Modified + `3` New) — unchanged.
- **`P10.1c` (`DEC-P10-06` Option A):** **`5` files** (`2` Modified + `3` New) — unchanged.
- **`P10.1d`:**
  - **Base `P10.1d` (`DEC-P10-07` Option B — Registry v1 unchanged):** Exact **`17` files** (`8` Modified + `9` New) — unchanged:
    - *Modified (`8`):* `LedgerDesk.Application.csproj`, `LedgerDesk.DataAccess.csproj`, `ICompanyRegistryRepository.cs`, `CompanyRegistryRepository.cs`, `DapperRepositoryHelper.cs`, `ServiceCollectionExtensions.cs`, `CompositionRootAndLoggingTests.cs`, `ArchitectureBoundaryTests.cs`.
    - *New (`9`):* `ICompanyProvisioningRegistryStore.cs`, `CompanyProvisioningRegistryStore.cs`, `OperatorRecoveryIdentityPolicy.cs`, `CompanyIdValidator.cs`, `SystemChartOfAccountsManifest.cs`, `ICompanyProvisioningService.cs`, `SystemChartOfAccountsSeeder.cs`, `CompanyProvisioningService.cs`, `CompanyProvisioningServiceTests.cs`.
  - **Under `DEC-P10-07` Option A + Insert Path 2B (`+8` core migration/enum files):** Exact **`25` files** (`14` Modified + `11` New) — unchanged.
  - **Under `DEC-P10-07` Option A + Insert Path 2A (`+8` core migration/enum files + `+4` Phase 9 test-fixture updates):** Exact **`29` files** (`18` Modified + `11` New) — unchanged.
  - *Note:* If PO selects `DEC-P10-07.9` Option B (`ProvisionRepairContinuationChecked`) or `DEC-P10-07.8` Option B (`ProvisionRepairRetryAuthorized`), `P10.1d` validation/test scope will be revised explicitly prior to implementation authorization. All existing P9.4 / Persistence connection files remain **strictly excluded**.

---

## 5. Product Owner Decisions (ALL EXPLICITLY OPEN / NOT APPROVED)

- **`DEC-P10-01` (OPEN):** Milestone split & execution order (`P10.1a -> P10.1b -> P10.1c -> P10.1d` Option A recommended).
- **`DEC-P10-02` (OPEN):** Extend `ICompanyRegistryRepository` (Option A recommended, keeping transition methods strictly on internal `ICompanyProvisioningRegistryStore`) vs. separate read/write repos (Option B).
- **`DEC-P10-03` (OPEN):** Wiring `LedgerDesk.Calculations` engines (`ApplicationCalculationEngines` facade Option A recommended).
- **`DEC-P10-04` (OPEN):** `company_settings` redaction policy (Option A fail-closed default-redact + allowlist + denylist + `IsSensitive` recommended).
- **`DEC-P10-05` (OPEN):** Financial-year lock with unposted drafts (Option A fail-closed block recommended).
- **`DEC-P10-06` (OPEN):** `document_series` locked-FY enforcement (Option A `DocumentSeriesService` recommended vs. Option B Migration `0003`).
- **`DEC-P10-07` (OPEN):** Incomplete company provisioning representation & proposed Registry Migration `0002` (Option A recommended vs. Option B Registry v1 vs. Option C `workspace_operations_log`):
  - **`DEC-P10-07.2` (OPEN — Commitment Strategy):** Option 3 *(Recommended — No Durable Commitment)* vs. Option 1 vs. Option 2.
  - **`DEC-P10-07.3` (OPEN — SQLite Insert Guard):** Path 2A (`29` files) vs. Path 2B (`25` files).
  - **`DEC-P10-07.4` (OPEN — P3 Operator Identity & Authorization Policy):** Option A *(Recommended Safer Default — Fail-Closed)* vs. Option B (PO-accepted single-machine unauthenticated limitation); Phase 1 actor-neutral Option A recommended.
  - **`DEC-P10-07.5` (OPEN — Optional Activation-Completion Audit Event):** Option A *(Recommended — No `ProvisionRepairCompleted`)* vs. Option B (Tx C completion event).
  - **`DEC-P10-07.6` (OPEN — Shape B Retry Actor-Consistency Policy):** Option A *(Recommended Default — Same-Actor & Identity-Source Match Required)* vs. Option B (`ProvisionRepairRetryAuthorized`) vs. Option C (`ProvisionRepairAuthorizationCancelled`).
  - **`DEC-P10-07.7` (OPEN — Already-Ready Registry Reconciliation Policy):** Option A *(Recommended — P3-read-only `ReconciledAlreadyReady` ONLY after all 5 verification domains + valid Shape B + actor metadata match + local-policy continuation check pass)* vs. Option B (always escalate already-Ready to manual investigation).
  - **`DEC-P10-07.8` (OPEN — Original Authorization vs. Fresh Retry Semantics):** Option A *(Recommended Default — Original `ProvisionRepairAuthorized` remains authoritative; retry evaluates local-policy continuation eligibility without a second confirmation unless explicitly required)* vs. Option B (every retry requires a new confirmation + new append-only `ProvisionRepairRetryAuthorized` event / Shape B2).
  - **`DEC-P10-07.9` (NEW — OPEN — Continuation Evaluation Evidence Trade-Off, §2.3.1.D):** Option A *(Recommended for v1 — Transient continuation evaluation; zero additional audit event; explicitly accepts non-durable continuation evaluation limitation)* vs. Option B (append-only `ProvisionRepairContinuationChecked` event before Registry Tx B, Shape B2 validation, explicitly recording `authenticationVerified = false` and `revocationCheckPerformed = false` in v1).
- **`DEC-P10-08` (OPEN):** `document_series` lifecycle audit logging (Option A all 6 admin mutations recommended).
- **`TAX-GATE-01` (OPEN):** Mandatory external statutory compliance gate before production release.

---

## 6. Complete Deterministic Test Matrices (Partitioned: Executable v1 vs. Deferred Future Subsystem)

Every Phase 10 milestone must pass `dotnet build LedgerDesk.sln -c Debug /warnaserror` (`0` warnings, `0` errors), `ArchitectureBoundaryTests`, and zero regressions across all `539` existing Phase 9 tests (`2` pre-existing symlink-privilege skips preserved).

### Part A — Executable Phase 10 v1 Deterministic Tests (Supportable by Proposed v1 Metadata & Local-Policy Design)
| Verification Area | Target Milestone | Required Executable v1 Automated Tests |
|---|---|---|
| **1–4. Canonical Numeric/JSON, Audited Settings, FY Governance & Document-Series Governance** | `P10.1a`–`P10.1c` | Preserved in full from Rev 6–10. |
| **5. Core `P10.1d` Ownership, Direct SQL, Manifest, Shape A/B, Lock Lifetimes, Mandatory P9.4 & Already-Ready Suites** | `P10.1d` | Application Ownership (`13`), Direct SQL (`10`), Manifest Reconstruction (`20`), Shape A/B & `OriginalSeedReviewFingerprint` (`17`), Separate Phase 1/2 Lock Lifetimes (`14`), Mandatory P9.4 Category A vs. P3 Category B (`10`), Already-Ready 5-Domain Independent Verification (`16`), P3-Read-Only Branch 2 Boundary (`12`, incl. `SqliteOpenMode.ReadOnly` + `PRAGMA query_only = ON` enforcement and Category A preservation). |
| **6. v1 Actor Metadata, Local-Policy Evaluation & Continuation Evidence (`P10.1d` — Rev 11 Corrected)** | `P10.1d` | **(1)** Actor-neutral Phase 1 makes zero identity or authorization claims; **(2)** Original `ProvisionRepairAuthorized` records original actor/source metadata, `authenticationVerified = false` for `SelfAttested`/`WindowsProcessIdentity`, local policy name, and UTC timestamp; **(3)** Original `ActorId` (trimmed/NFC `Ordinal`) and `IdentitySource` match succeeds on Shape B retry; **(4)** Different `ActorId` or `IdentitySource` fails closed (`P3_SHAPE_B_ACTOR_MISMATCH`); **(5)** Missing, blank, or malformed actor/source/policy metadata fails closed (`S2`); **(6)** Configured local policy acceptance/rejection: default `FailClosedOperatorRecoveryAuthorizationPolicy` (`DEC-P10-07.4` Option A) rejects unauthenticated P3 activation & continuation with zero audit/Registry writes, while PO-approved local policy (`DEC-P10-07.4` Option B) accepts valid metadata and rejects continuation when local policy configuration changes to disallow the recorded mechanism (`P3_CONTINUATION_POLICY_REJECTED`); **(7)** Transient continuation evaluation outcomes under `DEC-P10-07.9` Option A: original `ProvisionRepairAuthorized` remains strictly immutable (`AUDIT_IMMUTABLE`), zero duplicate events inserted, failed continuation blocks Registry Tx B, and neither `ProvisionRepairAuthorized` nor Registry `Ready` claims durable continuation evidence; **(8)** Conditional Option B (`DEC-P10-07.9` Option B, executable ONLY if PO approves Option B): `ProvisionRepairContinuationChecked` records non-PII metadata (`authenticationVerified = false`, `revocationCheckPerformed = false`), leaves original row immutable, and handles crash between Tx A2 and Tx B idempotently via Shape B2 without duplicates; **(9)** Local policy exceptions fail closed with zero sensitive-data/credential leakage in `audit_logs`, exceptions, `Exception.Data`, or `ILogger`; **(10)** Repeated crash/retry cycles across Scenarios A–F remain deterministic and idempotent. |
| **7. End-to-End Scenarios A–F & Phase 9 Regressions** | `P10.1d` / All | Scenarios A–F deterministic tests (v1 local-policy scope) + Desktop DI (`ValidateScopes`, `ValidateOnBuild`) + full `>= 539` Phase 9 regression suite. |

### Part B — Deferred Future-Capability Tests (NOT Executable in Phase 10 v1)
*The following tests **CANNOT** be executed against the Phase 10 v1 baseline because no authentication, user/session, or revocation subsystem exists in `C:\LedgerDesk_repo\LedgerDesk` (`b2fba7a`). They are explicitly **DEFERRED** and conditional on a separately designed, Product Owner-approved, and implemented authentication/revocation subsystem:*

1. **Cryptographically Authenticated Operator Identity (`AuthenticatedUser`):** Verifying that a real authentication subsystem establishes a cryptographically verified operator principal and sets `authenticationVerified = true` only for verified principals.
2. **Actual Human Identity Continuity:** Verifying that the human operator retrying Shape B (or transitioning Phase 1 -> Phase 2) is authenticated as the same human identity rather than matching self-attested strings.
3. **Independent Human-Identity Authorization Revocation:** Verifying that revoking a human operator's role/permission between original Tx A and Shape B retry (or between Phase 1 and Phase 2) blocks activation via a real revocation check (`revocationCheckPerformed = true`).
4. **User Session Expiry or Token Invalidation:** Verifying that an expired or invalidated user session rejects Phase 2 confirmation or continuation.

---

## 7. Remaining Limitations & Unresolved Questions

1. **Proposed `IOperatorRecoveryAuthorizationPolicy` does not yet exist** in the `b2fba7a` baseline, and **no authenticated user, session, role, or revocation subsystem exists in LedgerDesk v1** (`DEC-P10-07.4` OPEN; v1 can inspect local metadata/config only — never cryptographic identity, human continuity, or independent human revocation).
2. **Non-durable continuation evaluation under recommended `DEC-P10-07.9` Option A:** A Shape B retry continuation check is transient and leaves no separate durable audit row; neither `ProvisionRepairAuthorized` nor Registry `Ready` proves that a later continuation check ran (`DEC-P10-07.9` Option B documents the append-only `ProvisionRepairContinuationChecked` alternative).
3. **No cross-database SQLite atomicity** between `company.db` (Tx A `ProvisionRepairAuthorized`) and `registry.db` (Tx B `Provisioning -> Ready`), mitigated via truthful naming, Shape B retry, and SQLite-enforced P3-read-only Branch 2 reconciliation (`DEC-P10-07.6`–`.07.9`).
4. **Direct external SQL mutation of `registry.db`** (`UPDATE companies SET provisioning_state = 'Ready', is_active = 1`) remains outside the supported SQLite trust boundary.
5. **Intra-assembly `internal` boundary** in `LedgerDesk.Application` relies on private non-DI Composition-Root wiring + `ArchitectureBoundaryTests` reflection scan.
6. **Open PO decisions & preflight deliverables:** `DEC-P10-01`..`DEC-P10-08` (including `DEC-P10-07.2`..`DEC-P10-07.9`), Phase 1 actor-neutral Option A confirmation, `P10.1a` initial safe-key allowlist, `P10.1d` `SystemChartOfAccountsManifest` & default series prefix policy, and **`TAX-GATE-01`** all remain **OPEN**.

---

## 8. Explicit Non-Authorization Statement

- **Preflight Plan Only — Implementation Authorization:** **NOT GRANTED.**
- **Schema / Migration Authorization:** **NOT GRANTED.**
- **Authentication / Authorization / Revocation Subsystem Implementation:** **NOT AUTHORIZED.**
- **Production-Readiness Approval:** **NOT GRANTED.**
- Zero files in `C:\LedgerDesk_repo\LedgerDesk` were created, modified, renamed, deleted, staged, committed, or pushed.
- Revisions 0 through 10 and all Phase 9 planning artifacts remain preserved **byte-for-byte**.
- No builds, tests, migrations, or application workflows were executed, and zero Git state was mutated in either repository.
- No implementation may begin until independent review completes, the Product Owner resolves the open decisions, and explicit written authorization is granted.

