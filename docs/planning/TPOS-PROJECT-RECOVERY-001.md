# TPOS-PROJECT-RECOVERY-001 — Owner-approved planning recovery

## 2026-12-01 — CURRENT: N-004 FOCUSED_SOURCE_PASS; move toward executable validation

Independent Codex report FOCUSED_SOURCE_PASS for B under supported same-process single-engine operation. N-003 A/C static passes preserved. Actual Windows candidate pins verified: durable_kv.rs A684167CF5FF2A042F3762AD5ED86B268C076B3B1CC9BD0CB7C4FC088F8A27C8 (176419 B); epoch_floor.rs 1C82576A19BA25E842C75F3C1324A4F51DB7F7ECE135DEF8B868851BE866DFE1 (63693 B). Codex reconstructed R4 + increment and compared byte-for-byte with P; R and P unchanged during review. B guard lifetime/order, creation and publication static pass; no new production blocker identified. Compile NOT_VERIFIED, all tests NOT_RUN. Latency/watchdog under contention, Windows and cross-session runtime unverified; pre-existing floor retry and interruption limits unchanged.

Seven N-004 fixture evidence gaps remain: strict NotFound and specific floor failure, acknowledged actual lock contention rather than silence/timeouts, publication and post-COMMIT floor window, explicit gate expiry, liveness while gate remains closed, worker join/cleanup and process isolation after stuck worker. Serial execution; correct only test code before relying on results. No N-005 production correction or broad repeat source review proposed.

Next Owner decision (PROPOSED ONLY): one practical normal-build readiness packet, measure current C/D, identify actual space/dependency/toolchain requirements, use D for generated outputs/cache where appropriate and determine existing normal-build Guardian policy without developing/rerunning Guardian. No deletion of unrelated data or unapproved install/build; if prerequisites cannot be met, identify one concrete remedy. Then authorized test-only fixture tightening and compile/serial regression runs on disposable roots, with production source preserved and actual evidence. No merge, deployment or live data. Last measured C 7.63 GiB; normal >=10 GiB gate still binding, toolchain/dependency readiness and Guardian policy unresolved. UAT relocation COMPLETE. Offline First, Gate-OFF, Policy A/RISK-008 retained; F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 LOCKED; formal successor pending GEMINI_OWNER; Guardian HOLD/STOP_LOOP. Prior notes are history.


## 2026-12-01 — CURRENT: N-004 focused independent review OWNER APPROVED

Owner approved one read-only Codex review of the N-004 increment only (finding B and seven authored regression tests). Prompt TPOS-MP1-CAND-N-004-FOCUSED-REVIEW-CODEX-PROMPT.md issued, SHA-256 86fa3dc9115e7bd861f07c499954f846ac7f47ca397a709ec8180a86c2e2d492. Report pending. Verify actual candidate pins, guard lifetime/order and publication, concrete competing-route schedules, errors, test checkpoint validity, watchdog and process-global lock/parallel test interference. Separate production blockers from test limitations and runtime unknowns. No re-audit of A/C or automatic correction loop. If B source passes, proceed by separate Owner decision to environment readiness and actual regression execution, using serial tests where appropriate. Compile NOT_VERIFIED; tests NOT_RUN. Main f034301 unchanged at remote check; no source edit, build/test, merge, Guardian, UAT or cleanup authorized. UAT relocation COMPLETE; last measured C 7.63 GiB, normal >=10 GiB gate remains blocked; dependency/toolchain and normal-build Guardian policy unresolved. Offline First, Policy A/RISK-008 and Gate-OFF unchanged. F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 LOCKED, formal successor pending GEMINI_OWNER. Prior notes below are history.


## 2026-12-01 — CURRENT: N-004 source delivered; focused independent acceptance pending

Claude report SOURCE_READY_FOR_FOCUSED_REVIEW (implementer verdict). One file changed in isolated candidate: durable_kv.rs 176419 bytes SHA-256 A684167CF5FF2A042F3762AD5ED86B268C076B3B1CC9BD0CB7C4FC088F8A27C8, incremental +678/-14. epoch_floor.rs remains 63693 bytes SHA-256 1C82576A19BA25E842C75F3C1324A4F51DB7F7ECE135DEF8B868851BE866DFE1 per report. ChatGPT decoded Appendix R4 (143711 bytes, SHA-256 562F80EFED056D607ECAABE9F59789F8DA77AA58163F14A62786B9F9FF5DB3FC) and reconstructed reported post-image from exact incremental diff; length/hash match, not independent access to Windows candidate. Main f034301 unchanged per report and remote head check. Existing lock now spans begin decision through domain open, and manifest writers through SQL commit/floor rewrite; seven in-file native route regression tests authored, compile NOT_VERIFIED and all tests NOT_RUN. Minor prompt-read/preflight procedural mismatches disclosed, no reported unintended write. Residual: idempotent COMMITTED retry does not repair a failed floor write (pre-existing), Windows runtime and cross-session assumption unverified.

**Next proposed (pending Owner approval):** one focused independent Codex read-only review of N-004 increment and exact pins, B lock lifetime/order and liveness, seven test assertions/checkpoints including parallel-test interference and timeout behavior. Preserve N-003 A/C without full re-audit; report material blockers separately from test/runtime evidence and existing risks. No automatic fix/review loop. Then normal environment readiness and executable regression validation with separately approved scope. No build/test/merge, Guardian or cleanup authorization. UAT relocation COMPLETE; last C 7.63 GiB (not remeasured), normal 10 GiB gate and toolchain/dependency readiness unresolved. Offline First, Policy A/RISK-008, Gate-OFF retained. F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 LOCKED, formal successor pending GEMINI_OWNER; Guardian HOLD/STOP_LOOP. Prior notes are history.


## 2026-12-01 — CURRENT: N-004 focused concurrency correction OWNER APPROVED

Owner approved one source-only Claude packet in existing isolated candidate, editing only durable_kv.rs. Prompt TPOS-MP1-CAND-N-004-CONCURRENCY-SOURCE-ONLY-CLAUDE-PROMPT.md issued; implementation report pending. N-003 A/C static pass retained, epoch_floor.rs byte-identical; correct B by holding a coherent existing serialization boundary from manifest decision through actual domain open/create and relevant epoch publication, with preserved lock order and liveness. Author deterministic competing native-route regression fixtures, including publication and commit/floor-error semantics; compile NOT_VERIFIED and tests NOT_RUN until separately authorized. No new architecture, risk expansion, Guardian, UAT relocation, broad audit or automatic correction loop. Existing Policy A/RISK-008 and Offline First/Gate-OFF unchanged. After delivery, focused independent acceptance of B, then target regression execution when normal build environment is ready.

Formal successor phase remains pending GEMINI_OWNER; no live workflow trio edits or invented Gemini approval. Main f034301 unchanged; no merge/build/runtime authorization. F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 LOCKED. UAT relocation COMPLETE; latest C 7.63 GiB, normal >=10 GiB gate and toolchain/dependency readiness still blocked; no additional cleanup authorized. Guardian HOLD/STOP_LOOP active. Prior notes are history.


## 2026-11-30 — CURRENT: N-003 independent review FAIL; one focused concurrency blocker

Codex independent report received and read. SOURCE_REVIEW_FAIL (static): A positive absence and C floor/privileged-auth error propagation pass within inspected scope; B has one High same-process concurrency blocker. Final two-file hashes match Claude; main and candidate unchanged during review. Manifest lock is released by epoch_status_from_manifest before begin opens/creates the domain. A competing lease/epoch writer can establish absence then initialize a manifest after begin creates a domain, even in the same engine/process. Normal client ordering reduces exposure; no actual checkout data loss or startup reproduction claimed. Related VERIFYING→COMMITTED publication versus domain-open decision and commit/floor error reporting need bounded coverage. Existing interrupted-first-migration fail-closed availability limitation remains; no policy expansion. Compile NOT_VERIFIED and TM-01–16 NOT_RUN.

**Next proposed Owner decision (not yet authorized):** N-004, one source-only correction in candidate durable_kv.rs, preserve existing lock order and Policy A, cover decision through domain open and relevant epoch publication under a coherent serialization boundary, author deterministic competing-route regression cases (not merely filesystem seams). No rework of A/C or epoch_floor.rs, no Guardian, no broad architecture, no automatic loop. After delivery, focused independent acceptance and real fixture execution when normal build environment is ready; no build/test authorization yet. Existing main f034301, formal phase pending, F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 locked. UAT relocation COMPLETE; latest C 7.63 GiB, normal >=10 GiB and dependency/toolchain readiness remain blocked. Offline First and Gate-OFF retained. Previous notes are history.


## 2026-11-30 — CURRENT: N-003 independent source review OWNER APPROVED

Owner explicitly approved one bounded read-only Codex independent review of the exact two-file final N-003 candidate. Prompt TPOS-MP1-CAND-N-003-INDEPENDENT-REVIEW-CODEX-PROMPT.md issued; report pending. Review actual A/B/C code, lock scope through domain creation, ordinary concurrency, fail-closed and Policy A behavior, direct regressions and fixture coverage. Distinguish source findings from runtime unknowns and existing availability limitations. One report and one next action; no automatic corrective loop. No source writes, build/test, merge, new architecture or Guardian work authorized. Formal successor phase remains pending; live main workflow authority unchanged.

UAT relocation COMPLETE (REV-004); worktrees now on D, old C source/HOLD absent. Do not repeat relocation. Last reported C free 7.63 GiB, normal build BLOCKED below >=10 GiB and dependency/toolchain verification pending; this does not block read-only review. Guardian HOLD/STOP_LOOP active; normal-build Guardian policy unresolved. Offline First permanent; Gate-OFF, F-01/F-02 OPEN, M1 NOT_PASS and MP1.3/MP2/MP3 locked. Prior notes below are history.


## 2026-11-30 — CURRENT: UAT relocation COMPLETE; resume N-003 review

REV-004 confirms old source and HOLD absent, D:\Twinpet-POS\TPOS023-UAT present on My Passport F02C88D4. Both linked worktrees remain registered on D, HEAD/branch/status match prior evidence; main unchanged per report. Remaining read-only files and Windows long path handled within HOLD only; no elevation or ACL changes. C free 8,189,923,328 bytes (7.63 GiB), final round reclaimed 4,770,164,736 bytes (4.44 GiB); D free 992,880,824,320 bytes. Relocation COMPLETE; do not repeat or expand cleanup. Normal build remains BLOCKED: C below 10 GiB (shortfall 2,547,494,912 bytes plus measured headroom), dependencies/dist and toolchain still unverified. Return to N-003 independent source review, pending separate Owner approval. No build/test/merge, no Guardian restart. M1 NOT_PASS, formal phase pending, all existing product gates unchanged.


## 2026-11-30 — UAT relocated; old HOLD deletion PARTIAL

REV-003 reports D copy verified by size/time, all seven internal links remapped including three preserved dangling links; two linked worktrees repaired and three nested repositories verified against prior evidence. Main HEAD/status unchanged per report. Original C path absent; partially deleted HOLD remains at C:\Users\Narachat\TPOS023-UAT-HOLD-RELOCATE-20261130-110001, not an intact backup. Deletion stopped on pack-f28cdd17816f8e073e3f6e6bdd33186f797bab3b.rev with WinError 5. C free 3,811,348,480 bytes (~3.55 GiB), net reclaim 266,874,880 bytes in REV-003. REV-004 continues only remaining authorized HOLD deletion, ordinary read-only attribute handling first, no broad ACL changes or approval bypass, no recopy or repeat repair. N-003 review pending; normal build gate >=10 GiB unchanged; Guardian HOLD.


## 2026-11-30 — UAT relocation REV-002 PARTIAL: preserve pre-existing dangling links

Existing D copy comparison passed (size/time, junction traversal excluded). Three of seven internal links already have missing targets in both copies under src-tauri/target/t. No repair or cutover attempted; both copies retained. REV-003 corrects the overstrict target-exists condition: preserve and remap the three known dangling links without creating targets or discarding evidence, verify other links, repair actual Git worktree registrations, then delete only verified redundant source under existing Owner move authorization. No tool approval bypass, no recopy or synthetic tests. C free 3,550,224,384 bytes (~3.31 GiB); no reclaimed space. N-003 review and normal build gate unchanged; Guardian HOLD.


## 2026-11-29 — UAT relocation PARTIAL: verified comparison, cutover pending

REV-001 reports copy on D: (203338 files, 34908 directories, 4.810 GiB), no copy errors and matching size/timestamp comparison; not full-tree hash proof. Internal links still reference old C workspace. Synthetic link-test command rejected by tool approval; no repair, rename or deletion. Both copies preserved. C free 2.04 GiB, D free 924.69 GiB; C decrease unexplained, no reclaimed space. Owner-approved relocation continues with REV-002, reusing existing copy, necessary link and Git repair only, normal tool approval if required, no bypass or synthetic test. Delete old copy only after destination verified. N-003 review pending; no build/Guardian authorization.


## 2026-11-29 — UAT relocation retry BLOCKED: handle inspection unavailable

Prior named processes no longer found by command-line search, but no reliable handle inspection available (openfiles local tracking disabled, Handle absent). No move, copy, repair, deletion or reclaimed space; source size still unmeasured. C 3.56 GiB, D 930.14 GiB, two registered UAT worktrees unchanged per report. Proposed bounded remedy: Microsoft Sysinternals portable Handle for read-only targeted inspection, no handle closure, system tracking change or Guardian work. Tool acquisition/use scope pending Owner decision; do not blindly rerun unchanged preflight. Original move authorization and all deletion/custody checks unchanged. N-003 review pending, M1 NOT_PASS.


## 2026-11-29 — UAT relocation BLOCKED by active workspace use

Codex report TPOS-UAT-RELOCATE-001: BLOCKED before copying or repair; UAT executable, log tail and editor were using source. No process killed, no destination created, no deletion or reclaimed space. C free 3.55 GiB, D free 930.14 GiB (preflight only). Two linked UAT worktrees confirmed. Source size not measured. Next action: Owner closes all source users and reruns the SAME approved packet with fresh preflight; retain initial report using timestamped report suffix. No new prompt/Guardian or broadened approval. N-003 review still pending; M1 NOT_PASS and normal C >=10 GiB gate unchanged.


## 2026-11-29 — CURRENT: Owner-approved UAT storage relocation (one bounded housekeeping packet)

Owner authorized moving the historical TPOS023-UAT workspace from C: to a new D: location under Twinpet-POS to reclaim space. TPOS-UAT-RELOCATE-001 is now the active housekeeping packet; Codex CLI checks actual size, copies all contents and verifies byte/metadata fidelity, repairs only the affected linked-worktree path metadata, confirms repository/worktree identity and then removes only the verified redundant C: original. Stop on unsafe links, active users, custody mismatch, unsupported Git layout, insufficient space or unverified copy. No blanket cleanup, source edits, commit/merge, build/test, live data or Guardian authorization. Prompt TPOS-UAT-RELOCATE-001-CODEX-PROMPT.md; result pending Windows execution. Latest historical C free 3.558 GiB, actual reclaimed amount UNKNOWN; C >=10 GiB normal-build gate unchanged. No main/source or N-003 candidate relocation. Guardian HOLD; normal-build Guardian policy UNDETERMINED.

N-003 delivered, independent source review remains pending separate Owner approval; F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 locked. Formal workflow gate unchanged. Prior notes retained as history. After the relocation report, reconcile planning and Todoist and return to product critical path. No runtime approval inferred.
 

## 2026-11-29 — CURRENT: N-003 source delivered; independent review pending

Claude N-003 report received: SOURCE_READY_FOR_INDEPENDENT_REVIEW (implementer verdict only). Candidate changes reported limited to durable_kv.rs and epoch_floor.rs; original main baseline f034301 unchanged per report. Pre-edit recovery bytes independently decoded from report and matched both original pins. Full candidate diff vs baseline +1016/-134; N-003 increment +926/-145. Reported mechanisms: positive absence classification, in-process manifest lock and exclusive creation, floor/privileged-auth error propagation. Policy A/RISK-008, Offline First and Gate-OFF retained. Tests authored/planned, all NOT_RUN; compile NOT_VERIFIED. Independent source verdict pending; do not close F-01/F-02 or M1.

**Next proposed Owner decision (NOT APPROVED):** one focused read-only Codex review of final two-file candidate diff, old findings A/B/C, actual startup/writer call paths and lock lifetime, exclusive-create and error propagation, regression/fixture coverage, and interrupted-first-migration availability. Assess ordinary concurrency limits (same Windows logon session only; cross-session/external mutation not established), Windows ACL/reparse/exclusive-create semantics as unverified until target testing. Separate material source blockers from runtime evidence and already accepted residual risk. One report, one decision; no Guardian work, no source edits or build/test/install/network/merge/commit authorization.

NORMAL_BUILD_READINESS=BLOCKED: latest Claude point-in-time C free 3.558 GiB (prior Recovery 5.556), normal minimum 10 GiB plus measured headroom; dependencies/dist and compiler/SDK unverified. Normal-build Guardian policy UNDETERMINED; Guardian HOLD/STOP_LOOP active. M1 NOT_PASS; MP1.3/MP2/MP3 LOCKED; main workflow authority unchanged, formal phase pending. Earlier next actions below are historical; no new approval inferred. Report retained separately; no raw report/source published.


## 2026-11-29 — CURRENT: N-003 isolated source-only packet Owner approved

Owner explicitly approved TPOS-MP1-CAND-N-003, the bounded N-002 POS remediation recommended in Recovery report. This narrow Owner adjudication authorizes Claude source-only work in the existing isolated candidate (not main), exactly durable_kv.rs and epoch_floor.rs: positive absence, manifest/startup coherence under stated ordinary concurrency, floor/privileged-auth error propagation. Preserve Policy A/RISK-008, Offline First, official Gate-OFF. Verify named baseline pins before edits, retain reversible pre-edit evidence, stop on custody drift, scope/policy conflict or unresolved authority. Deliver one diff and unexecuted disposable-fixture test design, then separate independent Codex review. Prompt: TPOS-MP1-CAND-N-003-SOURCE-ONLY-CLAUDE-PROMPT.md. No implementation result yet.

RECOVERY_REVIEW=PARTIAL; NORMAL_BUILD_READINESS=BLOCKED (C 5.556 GiB observed vs >=10 GiB; dependency/dist and compiler/SDK gaps); normal-build Guardian policy UNDETERMINED. Guardian HOLD/STOP_LOOP active; no more Guardian design or retries. M1 NOT_PASS; F-01/F-02 OPEN; MP1.3/MP2/MP3 LOCKED. Main live trio and formal phase reconciliation remain unchanged/pending; no new general phase, Gemini approval, compile/test/runtime, Git source commit, integration, merge or release authority. Prior proposed-next-action text below is historical. This planning update records the explicit Owner decision, not an executed implementation.


## 2026-11-27 — CURRENT RECOVERY RESULT / next Owner decision pending

- RECOVERY_REVIEW=PARTIAL; NORMAL_BUILD_READINESS=BLOCKED. Local main and detached candidate baseline matched f034301; two named N-002 Rust file hashes matched; no tracked main changes, limited custody only. Local planning ref absent, formal live-trio adjudication pending. Remote planning documents are not local workflow authorization.
- Environment: C free 5.556 GiB vs mandatory 10 GiB (shortfall 4.444 GiB plus build headroom); D free 930.137 GiB. Candidate node_modules/dist absent, compiler/SDK and dependency integrity unverified. Prior partial provisioning is not usable proof. No cleanup, install, build, migration, or exception authorized. Normal-build Guardian requirement UNDETERMINED; hold G1–G2E/Conditional C, STOP_LOOP active. Resolve policy before execution, not by another Guardian development cycle.
- **Next Owner decision (NOT APPROVED):** resolve scoped authority against live trio; commission one source-only N-002 remediation by Claude in existing isolated candidate, limited to durable_kv.rs and epoch_floor.rs. Correct false absence of dangling/inaccessible ancestors, coherent manifest/startup classification under stated ordinary concurrency model, floor/privileged-auth error flattening (or explicitly bound remaining issues). Preserve Policy A/RISK-008, Offline First, Gate-OFF and original; stop on custody drift, need for broader scope or unresolved authority/model. Deliver bounded diff and disposable-fixture test design, then independent Codex review. No compile/test/runtime/merge/production implied.
- M1 NOT_PASS; F-01/F-02 OPEN; MP1.3/MP2/MP3 locked. Historical recovery instructions below retained as history; do not rerun readiness or Guardian automatically. Source report: TPOS-PROJECT-RECOVERY-001-CODEX-REPORT.md (2026-11-27, retained separately; no raw local evidence published).


**2026-11-26 | ACTIVE: recovery/readiness assessment only | Guardian: HOLD / DEFERRED**

## Decision and scope
Owner approved reprioritizing toward the actual POS product, updating planning Git and Todoist, and preparing a bounded Codex readiness packet. This supersedes earlier *proposed next actions* for G1.5/G2 corrective work and Conditional C blueprint. Preserve all Guardian and historical evidence. Do not implement another Guardian or mark its findings closed. Do not change the official workflow trio on main, source, approved safety limits, or Offline First. No merge, build, install, tests, cloud, production, or runtime approval is implied.

## Evidence as of this decision
- G2E independent static audit: source exit BLOCKED_BY_SOURCE_DEFECT, eight open source findings. Focused design report 003 completed, 7/7 focused pins matched; Conditional C recommended but not adopted. Historical report 002 95/95 custody PASS; not remeasured in report 003. Guardian G2 runtime NOT_AUTHORIZED, ABI UNVERIFIED. STOP_LOOP remains active for Guardian.
- Original N-002 POS patch is two Rust files in an isolated candidate; independent review found dangling ancestor false-absence, startup manifest interleavings and pre-existing absence-check limitations. F-01/F-02 OPEN, M1 NOT_PASS. No source fix or runtime proof in this recovery approval.
- Normal POS build preflight C: >=10 GiB remains binding; D: capacity does not prove C: readiness. Prior low-disk exception is closed. Guardian was introduced for guarded low-disk/provisioning work, not a delivered POS feature. Whether any current normal-build gate requires Guardian must be established from authoritative policy, not assumed.
- main baseline f034301c46dd9e08190f869cc85dbb140ac28a3c; prior planning head 2a7fba124502a470e397856af2c7dd3f6a2bdab2. Stage056/058/061–065 source drift and native offline E2E remain unresolved.

## One next work packet
Codex CLI, read-only Windows readiness assessment, one report. Verify current local Git identity/known candidate diff, current C:/D: free space and actual build/toolchain inputs, normal build policy and whether separate Guardian is mandatory, and identify smallest POS source remediation packet. Use existing evidence instead of rehashing all Guardian files. No fetch/checkout/commit, dependency install, build or runtime, cleanup, cloud or real AppData access. If C: is below the normal minimum, report the exact shortfall and a concrete environment option; no exception or bypass. Return a single recommended next Owner decision even if environment is blocked. Do not launch another agent.

## Product critical path (proposal, not unlocked)
1. Recovery readiness and bounded environment decision.
2. Resolve N-002 product source findings and independent review in an approved isolated candidate; normal build and synthetic checks only after separate approval.
3. MP1 source reconciliation (Stage056 delta, identity, Gate-OFF, ledger/privileged atomicity) and reviewed integration; formal workflow reconciliation remains pending.
4. MP2 native offline sale/restart/reconnect exactly once, shift close and cashier scenarios.
5. MP3 upgrade/data preservation and Owner release GO/NO-GO.

M0 formal successor pending; M1 NOT_PASS; MP1.3/MP2/MP3 locked. Return/Refund activation, Android, EV-2 and production remain separately gated.

## Operating rule
Each approved packet has one measurable deliverable and one next decision. ChatGPT maintains planning and approvals; Claude implements approved scope; Codex reviews/tests and reports. At completion, reconcile Git planning documents and Todoist with verified results before proposing the next packet. Never treat a task, planning commit, or report as new runtime or merge authorization. Do not publish secrets, local personal details or raw operational evidence to the public repo. Local and remote Git may differ; no silent reset or merge.
