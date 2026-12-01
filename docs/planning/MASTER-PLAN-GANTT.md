# Twinpet POS — Master Plan Dependencies (MP0 DRAFT)

## 2026-12-01 — CURRENT: N-004 native validation REV-001, Owner lowers C floor to 5 GiB

Prior approved execution BLOCKED only at storage preflight: C final 8,759,754,752 bytes (8.158 GiB), D 992,880,824,320 bytes (924.692 GiB). Active npx/Chrome DevTools MCP uses _npx; _cacache recent activity uncertain. No deletion, fixture edits, D workspace, toolchain initialization or Cargo; both candidate pins unchanged per report. Compile NOT_VERIFIED, tests NOT_RUN.

Owner explicitly lowers free-space requirement to 5 GB, conservatively implemented as 5 GiB for this isolated native debug validation retry only. Prompt TPOS-MP1-CAND-N-004-NATIVE-VALIDATION-CODEX-PROMPT-REV-001.md issued, SHA256 d514bd4dbfd6ca4eb3d108deb3408dff96331f8baa12d9db9a1be4e81eaa607e. Supersedes prior packet 10 GiB preflight; no cache deletion or MCP/npx termination, no additional cleanup. Use D output/temp/log/backup, existing Cargo/Rustup homes. Ordinary periodic samples, stop owned operation approaching floor (e.g. <=5.5 GiB), no guarantee of continuous protection, actual peak unknown. Continue approved test-only tightening and locked serial native compilation/tests, bounded locked registry fetch if necessary and headroom adequate; no repeat readiness-only inspection. No Guardian development/run; existing no-Guardian approach retained for this scoped retry. Not a general release/full-build policy change or formal successor selection; GEMINI_OWNER remains formal authority. No production edits, frontend, release/merge or live AppData. Offline First, Policy A, Gate-OFF, F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 locked. Guardian HOLD/STOP_LOOP. Prior notes historical.


## 2026-12-01 — CURRENT: N-004 native validation OWNER APPROVED

Owner explicitly approved all six actions and scoped normal-build Guardian exemption in this chat. One Codex execution packet: TPOS-MP1-CAND-N-004-NATIVE-VALIDATION-CODEX-PROMPT.md (SHA256 d08aa0883f2c9ed988f5964f9ba60d08c9cca3956489f14b7cf2e18c94c757ae). Report pending. Reclaim only inactive npm-cache/_cacache and _npx, preserve logs and all other data; projected C ~11.5 GiB, actual reclaim unverified. Normal C >=10 GiB throughout remains binding; ordinary periodic disk checks, stop owned operations if headroom unsafe, no custom Guardian or 500ms experiment. Guardian not required for this isolated normal debug compile/test only; no low-disk exception or broad policy override. D output/temp root TPOS-MP1-CAND-N-004-Validation; existing Cargo/Rustup homes and installed x64 VS toolchain. Tighten only seven N-004 test fixtures and cfg(test) seams in candidate durable_kv.rs, backup and verify accepted production equivalence and unchanged epoch_floor.rs. Compile and serial native tests (n004_, remaining durable_kv and epoch_floor), one bounded locked registry fetch if missing dependencies, preserve evidence. No frontend install/build, packaging, release, GUI, other deletion, main writes, merge or real AppData/cloud. No extra readiness-only loop if prerequisites met. Last C 8.179 GiB, D 924.692 GiB; actual new measurement required. N-003 A/C and N-004 B static pass, compile NOT_VERIFIED/tests NOT_RUN until evidence. Owner narrow authority does not select formal successor; GEMINI_OWNER retains formal authority, live trio unchanged. Offline First, Gate-OFF, Policy A/RISK-008 retained, F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 LOCKED. Guardian HOLD/STOP_LOOP; UAT relocation COMPLETE. Prior notes are history.


## 2026-12-01 — CURRENT: N-004 build readiness BLOCKED; practical execution proposal

Codex readiness report: C initial 8,778,502,144 bytes (8.176 GiB), final 8,781,991,936 bytes (8.179 GiB); shortfall ~1.82 GiB vs binding >=10 GiB. D My Passport F02C88D4 free 924.692 GiB. Installed stable MSVC Rust/Cargo 1.98.0, VS2022 x64 tools/SDK present by inspection, not functional compile proof; Windows locked Cargo dependency closure unverified. Debug library tests plausibly need no npm install or dist under existing dev context; not yet compiled. P/R pins unchanged per report. No cleanup/install/build/test performed. Normal-build Guardian policy UNDETERMINED; prior evidence establishes only the low-disk exception, not a general policy.

**Proposed single Owner approval, not yet authorized:** explicitly decide Guardian not required for normal isolated N-004 debug compile/tests with C >=10 GiB throughout; prior low-disk exception not revived. Reclaim only inactive reproducible npm-cache/_cacache (2.174 GiB) and _npx (1.153 GiB), preserve logs and all source/artifacts; estimated C ~11.50 GiB, actual reclaim/headroom required. No R target deletion or other cleanup. In the same bounded execution packet, verify pins and D mount, tighten only seven N-004 test fixtures (production Rust and epoch_floor unchanged), initialize installed x64 developer environment, use fresh D validation root for CARGO_TARGET_DIR and TEMP/TMP, keep existing Cargo/Rustup homes. Offline locked Windows-target debug library tests serially (n004_, remaining durable_kv and epoch_floor); only if locked dependencies missing, one explicitly approved locked crates registry fetch then retry, with sufficient C headroom. Stop on insufficient space, real compile/test failures or stuck worker; retain actual output and distinguish runtime coverage gaps. No fabricated dist, npm install, release, packaging, GUI, Guardian development, production changes, merge or live data. No repeated readiness-only packet if prerequisites satisfied. Owner decision is narrowly scoped, not formal successor selection; GEMINI_OWNER remains formal authority. N-003 A/C and N-004 B static pass; compile NOT_VERIFIED/all tests NOT_RUN until evidence. Offline First, Gate-OFF, Policy A/RISK-008; F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 LOCKED. Guardian HOLD/STOP_LOOP. Prior notes are history.


## 2026-12-01 — CURRENT: N-004 normal-build readiness OWNER APPROVED

Owner approved one practical read-only Codex readiness inspection following FOCUSED_SOURCE_PASS. Prompt TPOS-MP1-CAND-N-004-BUILD-READINESS-CODEX-PROMPT.md issued (SHA-256 48bca027fc489fab623fff42789b3a9e18df2276b3a5de20b079e07b3a9828f1). Report pending. Measure actual C/D free space, targeted generated/cache sizes, candidate dependency and installed toolchain readiness; propose concrete D output/cache layout and smallest space remedy. Distinguish native test prerequisites from full packaging. Establish existing normal-build Guardian policy from authoritative evidence, or explicitly identify the decision needed. No new Guardian development, rerun or low-disk waiver. No deletion/move/install/network/build/test, source edit, Git write, live data or deployment authorized. One report, no intermediate approval loop or repeat source audit. Last C 7.63 GiB; normal >=10 GiB remains binding. UAT relocation COMPLETE, do not reopen. N-004 B and N-003 A/C static pass; compile NOT_VERIFIED, all tests NOT_RUN. Next separately approved validation should tighten only seven N-004 fixtures and execute relevant serial disposable-root regressions with production source preserved. Formal successor pending GEMINI_OWNER, main f034301 unchanged, Offline First, Policy A/RISK-008, Gate-OFF, F-01/F-02 OPEN, M1 NOT_PASS, MP1.3/MP2/MP3 LOCKED, Guardian HOLD/STOP_LOOP. Prior notes are history.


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


## 2026-11-26 — CURRENT OWNER-APPROVED RECOVERY (supersedes earlier proposed next actions)

- **Active:** [TPOS-PROJECT-RECOVERY-001](TPOS-PROJECT-RECOVERY-001.md) — one bounded read-only Codex Windows readiness assessment. Guardian G1–G2E and Conditional C blueprint **HOLD/DEFERRED**, STOP_LOOP active; source defects open, no runtime approval. Do not rerun G1.5 or expand Guardian.
- Return to product MP1: verify local candidate and normal build environment, C >=10 GiB unchanged, determine any mandatory Guardian dependency from authority, and propose smallest N-002 source remediation. D capacity alone is not proof. No source, build, tests, dependency provisioning, cloud, merge or production authorization. Formal workflow trio on main unchanged; M0 formal phase pending, M1 NOT_PASS; MP1.3/MP2/MP3 locked.
- **Single next action:** run the approved recovery readiness packet, produce a decision-ready report; no automatic next packet. Historical text below is retained evidence, not current instructions. Git/Todoist reconciliation required after each completed packet.


**Prepared / updated:** 2026-11-22. Candidate N-001 remains BLOCKED_DESIGN_CONFLICT; Owner accepted Policy A and approved Candidate N-002 source-only work in the existing isolated clone. Claude implemented two-file source-only changes; latest independent Codex STATIC_REVIEW_FINDINGS requires a consolidated startup-integrity Owner design decision. Cargo/build/tests NOT_RUN and >=10 GiB build gate unchanged. Main/Cloud/merge/release still forbidden.

```mermaid
flowchart LR
    P["MP0: Rebaseline existing plan"] --> M0{"M0: Product Owner / Gemini decision"}
    M0 -->|Not yet| HOLD["HOLD: Planning only"]
    M0 -->|Approved| P1["MP1: Preserve UAT + source reconciliation"]
    P1 --> M1{"M1: Source identity + independent review"}
    M1 -->|PASS| P2["MP2: Native Offline E2E UAT"]
    M1 -->|BLOCKED| FIX1["Owner-scoped fix; no automatic expansion"]
    FIX1 --> M1
    P2 --> M2{"M2: Cashier operational acceptance"}
    M2 -->|PASS| P3["MP3: Release Readiness / Upgrade"]
    M2 -->|BLOCKED| FIX2["Owner-scoped remediation"]
    FIX2 --> M2
    P3 --> M3{"M3: Owner GO / NO-GO"}
    M3 -->|No-Go| HOLD
    M3 -->|Go + separate authorization| R["Production rollout packet"]
    T["U1/B1-R evidence retained"] -. "Reopen only if relevant to candidate" .-> M2
    F["Return/Refund / Android / EV-2"] -. "Future, separately authorized" .-> HOLD
```

## MP0 tentative planning checkpoint (not deadline)
```mermaid
gantt
    title Twinpet POS — MP0 planning proposal ONLY
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section MP0
    Reconcile workflow and evidence :mp01, 2026-11-23, 3d
    Identify critical path and risks :mp02, after mp01, 1d
    Owner planning review (proposed) :milestone, m0, 2026-11-27, 0d
```

| Gate | Acceptance evidence | Current status |
|---|---|---|
| MP0/M0 | Approved Goal, phase, priorities, roles, lock list, authority reconciliation | SCOPED_READ_ONLY; FORMAL_PHASE_PENDING |
| MP1/M1 | UAT baseline and commit/build identity, reviewed integration delta | G1 compile-only DONE; G1.5 COMBINED attempt BLOCKED_READONLY_BOUNDARY: concurrent POS git/rg command before Prompt boundary check, 0/12 D hashes, source A–F NOT_ASSESSED. Owner decision pending for ONE clean retry of same read-only combined packet, not G2/npm/Cargo/POS Build. M1 OPEN, MP1.3 LOCKED |
| MP2/M2 | Safe native offline E2E + cashier critical path on controlled build | LOCKED |
| MP3/M3 | Installer/upgrade proof and explicit Owner decision | LOCKED |

No MP1–MP3 delivery dates until formal successor phase decision. UAT cleanup finished at its bounded safe scope; N-002 **was attempted but BLOCKED at disk preflight** with no clone/code/tests, and later observed capacity remains under its 10 GiB threshold. No auto-retry/merge/Cloud. This does not close M1 or authorise other implementation phases. An approved evidence-only MP1.1/1.2 task does not authorize implementation. Todoist mirrors this proposal, not vice versa.
