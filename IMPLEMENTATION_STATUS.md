# Implementation status

**Baseline:** `0.6.0-alpha.2`
**Status date:** 2026-08-29
**Purpose:** distinguish executable engineering controls from international research and institutional evidence that remain to be completed.

This repository is a bootstrap-ready engineering and programme-control baseline. It is not a completed international family-justice dataset and is not the stable v1.0 service.

## Continuation note — 2026-12-28 fresh-clone verification

A local rehearsal of the merged maintenance target accepted a reversible
documentation change but failed the historical decision signature test in
a new clone. Setting Git's existing signer file as in the quality workflow
allowed the same change to pass all 2,301 tests with four skips and the
release rehearsal. The patch reversed cleanly. The contributor guide now
covers this setup. No signer, decision or verification rule changed.

## Continuation ledger — 2026-12-28 local maintenance

PR #286 changed the exit handling of five monitors. Their earlier digests
matched the previous revision. Refreshing just those entries restored the
1,419-file manifest check. The monitor behaviour is unchanged here.

The new `make maintenance-check` uses the shared diff checker in a separate
trusted checkout. It rejected a default branch, an empty change, a protected
workflow edit, a missing checkout and the wrong revision. The local proposal
passed the full check with 2,301 tests passed and four skipped. Hosted writes
still require a protected environment. This records no programme decision.

## Continuation ledger — 2026-12-26 offline workflow

The offline workflow now groups runs by event and ref. The manifest includes
the caller at its existing pinned revision. Local verification covered 1,419
manifest entries, 17 workflows and 46 repository controls. Runner qualification
and programme decisions remain separate.

## Continuation ledger — 2026-11-15 issue-form metadata

Corrected the top-level `about` key to `description` in the correction,
data-correction and work-item YAML issue forms. Their questions, labels,
required fields and safety guidance are unchanged. All four issue forms pass
standalone duplicate-key, metadata and form-structure validation; parsed
before/after comparison confirms only the intended key replacements.

The source manifest passed for 1,414 files before the repair and was refreshed
for these three forms, `docs/programme/generated/status.md`, and this ledger.
`make status`, `format`, `lint`, `typecheck`, `compile`, `contracts`,
`generated`, `validate`, `policy`, `release-rehearsal`,
`integration-rehearsals`, `medallion-lineage-rehearsal`,
`federation-bundle-rehearsal`, `package-reproducibility`,
`release-reproducibility`, and `autonomy-context` all passed; `coverage`
reached 84.61% (2,301 passed, 3 skipped for local-private payloads, 1 local
failure in `test_g2_blind_holdout_plan_is_prospective_and_fail_closed` on
`git verify-commit` without local signing keys). This maintenance repair makes no
programme-gate, source-rights, publication or release acceptance claim.

## Continuation ledger — 2026-08-31 API qualification

### 2026-09-07 anonymous browser control preparation

Browser-UI lifecycle follow-up: attempt 05 identified `browser_ui`; attempt 06
passed the fictional cross-origin iframe case after guarding that auxiliary
target before resume. Both deny-all proxies recorded zero connections and bytes.
The worker case then stopped at `Fetch.enable` before worker resume. Remaining
cases did not execute; live source execution remains disabled. New immutable
receipt copies are in `docs/governance/g2-browser-ui-offline-evidence-2026-09-07.json`.
The 26 passing Node tests support this bounded engineering correction only.
Next: qualify worker interception without bypassing the pre-resume guard, then
complete the negative-case matrix. No new owner decision is needed for offline
engineering; G2 and WI-G2-04/07 remain unchanged.

Offline CDP qualification follow-up (2026-09-08): attempts 07–10 completed the
fictional matrix. Worker targets use the page/context Fetch
guard because Chrome rejects per-worker `Fetch.enable`; they resume only after
runtime control, with the deny-all proxy active. All 13 cases passed with zero
forwarded source bytes. Shared-worker lifecycle was exercised but its own
request is not claimed as attributed. This qualifies the offline fixture only, not live
browser execution, source evidence, G2, publication or release. See
`docs/governance/g2-cdp-offline-qualification-2026-09-08.json`.

Follow-up: closed implicit unknown-path authorization and added an offline-only
CDP protocol prototype to investigate redirects and child targets. Four offline
attempts failed before fixture navigation/admission, with zero forwarded bytes;
the current blocker is unsupported target initialization. Receipt copies are
bound by `docs/governance/g2-cdp-offline-evidence-2026-09-07.json`. Subsequent
review fixes and 23 Node unit tests do not qualify browser execution. No source
request or G2 promotion occurred. See the readiness ledger for the remaining
ordered implementation work; no new owner decision is needed for that work.

Browser source execution remains disabled. Two synthetic startup preflights
stopped with zero forwarded bytes before source-session initiation (plain HTTP,
then an unexpected destination). Advisory review also found incomplete browser
target interception. Transport and redaction unit tests are not browser
qualification. See `docs/governance/g2-browser-control-readiness-2026-09-07.md`
for preserved receipt digests and the ordered remediation plan. The approved
source inspection has not run; no G2 or work-item status is promoted.

### 2026-09-07 public entry-context outcome

Signed freeze `ae5f7ce695f1336f94b905ee66fb09aa0ace592c` was executed once.
The collection and selected 2026 Q1 release HTML were observed, then the frozen
selector stopped without a unique permitted dashboard continuation. No Power BI
request, body retention, query or extraction occurred. Evidence
`E-G2-PUBLIC-CONTEXT-STOP-20260907` is supporting failed-lineage evidence only.
See [outcome and grouped next options](docs/governance/g2-public-context-outcome-2026-09-07.md).
G2 remains 9/13 with WI-G2-04/07 and the L2 evidence requirement open.

### 2026-09-07 dashboard-only structural outcome

The separately scoped one-request stage was frozen at signed commit
`87eed766b35455517380f3c2fedd96bf1ba73a2b`. Its exact GET returned HTTP 401;
the lineage stopped without retained source bytes, retry, query or extraction.
Conductor evidence `E-G2-DASHBOARD-STRUCTURAL-STOP-20260907` is failed supporting
evidence only. See
[outcome and access-context options](docs/governance/g2-dashboard-structural-outcome-2026-09-07.md).
G2, WI-G2-04/07 and historical evidence remain unchanged.

### 2026-09-07 prospective acquisition outcome

Signed freeze `cd2bc6d682c3fdb0b5988b8c005cd9e94ecd34fc` was executed once.
The first DataJud public-key documentation request timed out; the lineage
terminated before any aggregate query or dashboard request. No source bytes
were retained, and no extraction or gate acceptance occurred. The receipt is
`docs/governance/g2-dynamic-successor-capture-2026-09-07.json`; see the
[outcome and next options](docs/governance/g2-dynamic-successor-outcome-2026-09-07.md).
Recovered historical ODS custody remains valid; dynamic historical objects
remain missing. WI-G2-04 and WI-G2-07 remain in review.

Official technical documentation/code is now pinned and indexed in
`docs/methods/g2-api-interface-qualification-2026-08-31.md`. Repeated query
parameters are supported; documented presenter extras contradict the old
exact-key contract. This is not proof of the unretained failed response's keys.
`public_timestamp` is last update, not first publication: monitor observations
cannot establish future-edition eligibility from that field alone. No frozen
campaign, runtime or receipt was changed and no court metadata/source request
was made. Next: a distinct synthetic-tested successor contract and complete
request packet; external execution remains separately gated. G2 is unchanged.

## Continuation ledger — 2026-08-30 monitor preservation

- Commit `c7438c7` preserves exact receipts for five additional completed metadata
  monitor runs, four StatCan metadata observations and digest-indexed references
  to existing identical or empty ledgers. This follows the three-root ledger
  preservation in PR #123; it does not rewrite historical receipts.
- Conductor evidence: `E-G2-MONITOR-RECEIPT-PRESERVATION-20260830`, still
  `in_review`. The [preservation report](docs/methods/g2-monitor-receipt-preservation-2026-08-30.md)
  records exact runs, provenance, options, limitations and next actions.
- The complete local `autonomy-full` harness passed on that commit: 429 tests
  both with coverage and without, 78.00% branch-aware coverage, integration,
  backup/restore and deterministic package/draft-release checks. This is
  repository validation, not G2 acceptance.
- Preservation is bounded to the named observations, not raw-response replay or
  all future monitoring history. The original StatCan receipt lacks a separate
  observations-file digest; retrospective indexing does not repair that fact.
- Continue the existing bounded monitors and retain their future receipts.
  These five observations establish no eligible edition. G2 remains 9/13;
  G2-C04/C07, WI-G2-04/07 and the evidence-specific L2 requirement remain open.

## Implemented and exercised

### Continuation — 2026-08-31 offline schema redesign

Signed implementation `dc96b49` adds pure, byte-bounded structural diagnostics
and 39 fictional-input tests. There is no transport, file-access or candidate
evaluation interface. Unknown field names are fingerprinted; scalar contents
are omitted. The [design](docs/methods/g2-schema-diagnostics-design-2026-08-31.md)
records advisory review, resource limits and the still-missing authoritative
interface evidence. Prior failed runtime/bundle/audit/receipt and existing
monitor behavior are unchanged. No live response was read or replayed and no
new external request, source access or G2 promotion occurred.
Full local `autonomy-full` passed on `0f24c6c`: 597 tests in each run, 78.78%
branch-aware coverage, integration/restore and deterministic package/release
rehearsals. PR #133 carries the signed design and Conductor evidence.

### Continuation — 2026-08-31 authorized metadata terminal stop

Owner authorization `080db21` enabled exactly one frozen metadata GET.
Receipt commit `20feba9` preserves nine unrequested locators, zero hypotheses
and terminal schema/enumeration/count stops. No source access or retry occurred.
The [outcome report](docs/methods/g2-historical-metadata-outcome-2026-08-31.md)
records separate offline advice, expanded exposure inventory and post-execution
test-lifecycle maintenance. Original frozen inputs and failed evidence remain
unchanged. G2 remains 9/13 with no new source, release or acceptance authority.

### Continuation — 2026-08-30 bounded historical reproducibility

The owner-approved prospective claim is recorded at `59016ff`. Signed commit
`50af672` prepares a separate digest-bound metadata-only successor and 28 focused
tests. The [advisory report](docs/methods/g2-historical-repro-advisory-2026-08-30.md)
records corrected failure-recording findings and one concise next access decision.
Unknown historical exposure remains disclosed, not cleared. No publisher request,
source access, extraction or G2/maturity promotion occurred. WI-G2-04/07 remain
in review; exact source-stage preparation depends on metadata-stage evidence.
Full local `autonomy-full` passed on `afc43a7`: 556 tests in both runs, 78.56%
branch-aware coverage, integration/restore and deterministic package/release
rehearsals. PR #131 carries the signed preparation and Conductor records.
PR review subsequently pinned the existing owner SSH signer policy in the
bundle and verifier; 28 focused regression tests pass after that correction.

### Continuation — 2026-08-30 medallion validator prerequisite

The [validator hardening report](docs/engineering/medallion-validator-hardening-2026-08-30.md)
records four malformed-input boundary corrections and 16 regression cases.
Invalid evidence-name types, quarantine shapes, ordinals and layer identifiers
now fail validation explicitly. Existing valid-promotion behaviour is retained.
This was a historical lineage/replay prerequisite. The later repository mechanics
are complete and `WI-G4-MED-02` is `in_review`; empirical evidence remains missing,
and no G2/G4 criterion or maturity state is promoted.

| Capability | Current implementation |
|---|---|
| Repository handoff | Multi-commit Git history with checkpoint tags, Git-bundle packaging, source manifest, `AGENTS.md`, internal Codex briefs and a plan-first bootstrap path |
| Programme conductor | T0–T9 tracks, G1–G6 evidence gates, work/evidence/risk/defect/exception registers, dependency evaluation, generated status and programme graph |
| Public medallion/federation programme | The owner-approved maximal plan adds twelve acceptance-bearing work items across T3–T9 for public-only B0 custody, B1 Bronze, Silver, Gold, Platinum, orthogonal quarantine, field lineage, replay, Hugging Face roles, federation registration, dual-provider restore and immutable stable snapshots |
| Governance assurance | Deterministic six-gate assurance pack, criterion matrix, fail-closed defect/exception disposition, unsigned release-decision template and tamper-evident manifest; all T0 repository work is implemented and awaiting genuine review |
| T0/T1/T2 decision handoff | Checksum-bound governance/methods/census controls are implemented; the pending decision and evidence packet is documented in `docs/governance/t012-decision-handoff.md` |
| Autonomous solo operation | Checksum-bound resume context, explicit repository/external boundary routing, fail-closed blocker matrix, track dependency sequence, fast iteration gate and maximal checkpoint harness let one maintainer delegate implementation without relying on chat memory or self-approving governance |
| Local test iteration | Focused node/path execution, optional two-worker file-grouped unit execution and complete-suite timing receipts shorten local feedback while serial `autonomy-fast` and `check` remain the acceptance paths |
| Data contracts | Versioned JSON Schemas and CSV/TOML contracts for jurisdictions, institutions, sources, source editions, indicators, matter types, observations, evidence, reviews, search logs and coverage assessments |
| Acquisition and ingestion | Rights-aware acquisition plus declarative CSV, JSON, HTML, XLSX and controlled manual-transcription adapters |
| Harmonisation | Source-to-silver mapping, deterministic quarantine, provenance fields and dual-review gold-promotion controls |
| Synthetic reference path | Five conspicuously fictional source formats exercised end to end, producing five synthetic gold observations only in build output |
| Outcomes evidence | Study-level catalogue contract, explicit evidence-gap products and verification; the seed catalogue remains empty rather than inventing evidence |
| Comparability | Conservative semantic signatures and candidate/issue outputs that do not self-authorise international comparisons |
| Analytical release | Deterministic portable SQLite warehouse, read-only verification and deterministic release rehearsal with checksums and declared-dependency metadata |
| Resilience | Deterministic critical-state backup, hostile-archive checks, clean restore rehearsal and receipt verification |
| CI/CD policy | SHA-pinned Actions policy, merge-queue-aware required checks, desired repository controls, lock/contract audits and private-by-default release/bootstrap policy |
| Distribution assurance | Adversarial wheel and sdist checks plus deterministic wheel, normalised sdist and release double builds |
| Local/remote bootstrap | Bounded local clone discovery, portfolio reconciliation, Git identity and remote checks, public GitHub creation/attachment, non-force push verification, and public Hugging Face estate creation |
| Canonical platform topology | Public `edithatogo/global-family-justice-data` GitHub control plane plus a planned public Hugging Face source archive, source catalogue, medallion observations, outcomes evidence, extraction benchmark and Gold/Platinum explorer; operated public custody and empirical promotion remain evidence-gated |
| High-priority source rights routing | Official Council of Europe, NCSC and HCCH terms are recorded for five international sources with metadata/citation routes separated from permission-dependent or unclear redistribution; no source was promoted to open-licence status |
| T6 product controls | Deterministic candidate product bundle, catalogue, portable warehouse, accessible HTML landing page, checksum manifest and fail-closed publication flag are implemented; publication and assurance gates remain external |
| T7 assurance controls | Security/public-data scanning, rights-aware acquisition, contract/lock audits, release blockers, backup/recovery and fail-closed publication controls are implemented; role-separated agent panels advise and the sole owner adjudicates findings without claiming legal or specialist assurance |
| T8 operations controls | Deterministic release, backup/restore rehearsal, manifest verification, correction boundaries and operational runbooks are implemented; actual live custody, signing, monitoring, restore and owner-resource evidence remain required |
| T9 participation and sustainability controls | Source-language review, authoritative triangulation, non-participatory agent/tool accessibility testing and sole-owner operating-plan controls are documented; no local-human, lived-experience or participant-validation claim is made |
| Subagent panel assurance | Digest-bound, role-separated panel protocol with structured reports, conflict matrix and owner adjudication is the advisory model; the repository owner remains the sole accountable decision-maker |
| Remaining-work execution register | All unresolved issues are mapped to repository actions, external inputs, approval boundaries and fallbacks in the remaining-work implementation plan |
| Track external-gate plan | T0–T9 now have explicit external-gate options, recommended routes, contingencies, authority boundaries and fail-closed promotion/archive rules |
| Sole-owner gate policy | The 2026-08-15 digest-bound decision supersedes multi-person assurance requirements: role-separated agents advise and verify, the sole owner decides, factual evidence remains mandatory, R20 remains a release hard no-go, and outbound contact/publication still requires separate authorization |
| External authority-gate plan | Authority types, digest-bound evidence packets and permitted status transitions are defined for governance, methods, coverage/rights, product, security/legal, operations, participation and sustainability gates |
| Programme gate resolution plan | G1–G6 are mapped to remaining evidence, recommended routes, contingencies, tracks and fail-closed promotion rules |
| G2 evidence-campaign protocol | A deterministic, digest-bound campaign envelope is prepared from the exhausted material-distinct frame. It permits no external action, avoids per-artifact approval churn, and requires one future grouped authorization only after a genuinely non-exposed candidate manifest exists. A no-network intake guard now rejects duplicated or already exposed proposed URLs before a campaign packet can be assembled. |
| G2 known-source handling | Four exact known-source routes have a bound owner handling disposition: controlled private quarantine, metadata-only public/Git records, route-specific restrictions and a 2027-08-24 retention review. The owner accepted C06 only for this private aggregate-processing scope; it is not rights clearance or legal/privacy/security assurance. |
| G2 bounded concordance disposition | The owner accepted the exact two-row known-source result and conservative methods consequences as supporting evidence only. The decision records 36/36 populated critical and 40/40 configured populated matches, null-date and unscored-field limitations, no pooling/ranking, and no criterion transition or G2 passage. |
| G2 C03 clean-build acceptance | The owner accepted the verified frozen two-row real-input quarantine build for C03: two bronze, two silver, two quarantine and zero gold rows. This closes only the deterministic-pipeline criterion. |
| G2 next-unblock packet | The owner accepted the bounded C01/C02 cohort/acquisition evidence, conservative C05 non-equivalence disposition and private-processing C06 assessment. The authorized C04/C07 run subsequently stopped terminally. |
| G2 grouped acceptance and terminal blind run | The owner accepted bounded C01/C02/C05/C06, advancing G2 to 9/13. The authorized four-route agent-blinded known-edition run produced five critical differences and then failed concordance-receipt validation on its frozen packet ID; it is immutable terminal failed evidence and C04/C07 remain in review. |
| G2 materially distinct successor | The bounded campaign acquired and structurally screened four new route-distinct official aggregate editions, then stopped before extraction when a role wildcard touched rejected artifact metadata outside the frozen scope. No comparator ran. M07 and M10 factual components are prepared for review; M06, C04, C07 and G2 remain blocked. |
| G2 physical role isolation | Explicit-allowlist role workspaces and a one-path verifier CLI are implemented and tested. The first isolated replacement lineage stopped before source access because the extractor used the former two-argument API incorrectly; its terminal receipt is immutable and a final CLI-bound option is awaiting one grouped owner decision. |
| G2 CLI-isolated successor | The owner authorized and the repository froze a second isolated lineage. It stopped terminally during extractor A preflight because prose punctuation became an extra CLI argument; A opened no source, B was interrupted without a direct source-access attestation, no outputs exist and no comparator ran. C04/C07 and M06 remain blocked. |
| G2 orchestrator-bound successor | Orchestrator preflight, two fresh sealed four-row extractions, scope/schema/seal verification and exact comparison completed. The lineage failed terminally at 58/76 critical and 42/60 populated matches. No repair or rerun occurred; C04/C07 remain in review and M06 remains L1. |
| G2 atomic field remediation | The terminal differences are converted into generic executable rules over the existing atomic row schema: separate locator facets, source-text preservation, controlled semantic codes, explicit-only clocks and null-date provenance. Fictional adversarial tests avoid calibrating to failed outputs; no new cohort or run is authorized. |
| G2 prospective successor hardening | A separate repository-only successor design fixes the terminal campaign's result-overflow policy and all five automated-review findings: contract-anchored authorization, complete digest/locator exposure aliases, exact role isolation, connected-peer validation and locator-only complete provider-result recording. The predecessor remains immutable; no successor query or source access has been authorized or executed. |
| G2 prospective successor execution preparation | The exact 16-query manifest, 142-input cumulative exposure snapshot, inactive six-role bundles, peer-reporting transport contract, resource limits, terminal stops and one grouped owner-decision packet are frozen. No query or source access occurred; staged execution awaits digest-bound owner authorization. |
| G2 prospective successor execution authority | The sole owner approved Option A against merged commit `79a5e06` and the exact decision, preparation, query and exposure digests. Metadata registration is authorized; later source access and analysis remain mechanically conditional and no publication, release or G2 passage is authorized. |
| G2 prospective successor terminal stop | All 16 frozen metadata calls completed in order with zero retries and no result or source access, yielding 280 observations. The registrar failed to retain their complete locator tuples, so cumulative exposure cannot reproduce; the lineage stopped terminally before selection and all 280 observations are exposed but unenumerated. A machine-enforced coarse quarantine blocks later search-based unseen claims. |
| G2 prospective future-edition route | The owner has authorized one non-search campaign over six frozen official publication roots. Eligibility requires official first-publication evidence strictly after `2026-08-29T05:17:40Z`; manifest registration is the next active stage and all later stages remain interlock-bound. |
| G2 future-edition manifest registration | Six exact official roots returned 1,251 registered locators with zero search or candidate-document access. Two roots were sitemap indexes; the first permitted GOV.UK child exceeded the frozen per-response limit, so complete enumeration stopped terminally before eligibility or selection. |
| G2 streaming manifest successor | A bounded-memory sitemap parser and fail-closed child-request policy remove the predecessor per-response-size defect. Precise unchanged child manifests may be skipped; missing, date-only or post-cutoff timestamps require streaming enumeration. |
| G2 streaming manifest execution | The first timestamp-uncertain New Zealand child returned a prohibited 301 trailing-slash redirect and terminated the lineage. Two later requests are quarantined execution-order defects; no redirect was followed or body parsed. |
| G2 canonical sitemap successor | A distinct prospective lineage freezes the three observed canonical trailing-slash New Zealand child endpoints. Requests are strictly sequential, zero-retry and fail-closed; only endpoint 1 is initially eligible and no candidate-document access is permitted. |
| G2 canonical sitemap execution | All three canonical child manifests passed sequential request and streaming-parse controls, exposing 2,302 observations. None had a timestamp after the frozen cutoff, so the lineage stopped terminally with zero eligible editions and no candidate-document access. |
| G2 prospective official-manifest monitoring | A daily, zero-retry monitor now enumerates only the three exact canonical sitemap endpoints, persists every observation as exposure and stops before returned-locator access. No-candidate observations create receipts without approval churn; two or more post-cutoff hypotheses trigger preparation of one grouped source-access decision. |
| G2 prospective multi-jurisdiction monitoring | Four additional previously frozen direct official URL sets now share the fail-closed monitor contract. Their 1,213 prior observations form an immutable exposure baseline; novel or post-cutoff hypotheses become action-required without opening returned locators. |
| G2 three-root monitor successor | The first four-root hosted run sealed 1,212 exposures then stopped on an FCFCOA timeout. A distinct successor retains California, CNJ and British Columbia, removes the one-homepage low-yield endpoint, and binds the failed partial ledger into cumulative exposure. |
| G2 official publication-index monitor | A publisher-controlled GOV.UK family-justice research/statistics index is frozen as a metadata-only route with explicit publication timestamps, complete single-page enumeration, cumulative-exposure checking and no returned-locator access. First hosted run `33242193951` passed with zero observations or candidates; the scheduled monitor remains active and cannot itself accept C04/C07, promote M06 or pass G2. |

## Current programme state

### G2 historical-edition alternative proposal — 2026-08-30

Continuation `7d70b7d` implements a versioned offline persisted-exposure audit
and historical metadata evaluator. The `a26ae08` review fix anchors membership
to the source manifest and brings focused coverage to 32 tests. The audit binds
234 files, checks 194 references and normalizes 4,622 locator identities. Three unresolved
exposure gaps remain explicit; the official-index mechanism cannot establish
that historical material is disjoint from 280 unenumerated prior observations.
See `docs/methods/g2-historical-controls-evidence-2026-08-30.md` for the evidence,
limitations and concise methods decision. No live runner, source/extraction
authority or G2 promotion is created. Complete historical exposure remains
blocked even though the persisted-file audit is reproducible.

The role-separated panel recommends preparing a separately frozen historical
official-index route, with future-edition monitoring retained as redundancy.
The exact inactive metadata request, fixed window, limits, unchanged concordance
rules, advisory dissent and execution prerequisites are bound in
`data/methods/g2/G2HISTORICAL-PROPOSAL-20260830-01/design/reference-manifest.sha256`.
See `docs/methods/g2-historical-route-plan-2026-08-30.md` and
`docs/governance/g2-historical-route-options-2026-08-30.md`.
No candidate or complete current exposure freeze is established. Persisted
JSON/JSONL normalization and the offline evaluator are implemented; complete
exposure and source-role interlocks remain unresolved. No execution approval is requested against
missing bindings; no publisher request, extraction, rights clearance or G2
promotion occurred. Existing failed lineages and monitor contracts are unchanged.

### Autonomous continuation guard — 2026-08-30

The resume queue now requires an explicit repository-only execution scope;
planned publication work is no longer classified as safe merely from status.
Unknown work and acceptance states fail closed. The standing-owner policy and
ordered continuation plan are bound into resume packets. See
`docs/engineering/medallion-autonomous-continuation-2026-08-30.md`.
Twenty-three focused autonomy tests cover the guard. This does not create a
background implementation schedule or alter monitor, source-access, publication,
rights or gate authority. Correction history remains the next engineering slice.

### Bounded medallion replay continuation — 2026-08-30

WI-G4-MED-02 now has an offline exact-string JSON projection API, per-field
JSON-pointer lineage, explicit nullable source-valid time, recorded time and
digest-bound deterministic replay verification. Thirty synthetic tests exercise
the kernel. See `docs/engineering/medallion-projection-replay-plan-2026-08-30.md`.
This is an unpromoted candidate mechanism, not a completed medallion layer:
public B0 custody integration, real partition replay, correction/supersession
history and complete bitemporal intervals remain open. No G2 criterion, maturity
rating, source right or publication permission changes.

- Active gate: **G2 — Reproducible pilot proven**.
- Track disposition: **T0–T9 implementation slices complete; later acceptance
  remains evidence-gated**. Role-separated agents advise and verify; the sole
  owner decides. Real source, build, archive, restore, publication and resource
  facts remain mandatory where the current gate contracts require them.
- Passed gates: **G1** through the digest-bound sole-owner decision dated
  2026-08-15. G2–G6 have not passed.
- G2 factual-evidence route: **nine of thirteen requirements complete**.
  C01/C02/C05/C06 are accepted only within their bounded scopes. The latest
  executed calibration lineage is terminal failed evidence after its first
  metadata query exceeded the frozen result cap. A hardened successor is
  prepared but has performed no external access; C04/C07 and M06 of the L2
  floor still block G2. M07 and M10 factual components await accountable review.
- Gold empirical observations: **none**.
- Synthetic fixtures: explicitly fictional and excluded from empirical release claims.
- Canonical GitHub owner: **`edithatogo`**, verified from authenticated GitHub state.
- Canonical GitHub repository visibility: **public by owner decision**; the
  aggregate-only boundary and fail-closed empirical publication controls remain
  in force.
- Canonical Hugging Face namespace: **`edithatogo`**; the public-only target
  topology is configured, while populated B0/medallion custody and remote
  verification remain planned evidence rather than a completion claim.
- Publication identity, final licence, real CODEOWNERS, protected-environment reviewers and complete live repository-control conformance remain pending genuine decisions and evidence.

## Not supplied by code

Shared medallion compatibility continuation (2026-09-03): GFJD now vendors the
byte-identical cross-repository v1–v4 schemas and portable canaries used by
Global Medicines Atlas, with v1–v3 also matching Archive Govt NZ. Installed
package copies are digest-pinned; the offline validator applies Draft 2020-12
format checking, v1 promotion semantics and v4 identity/lifecycle/recovery
semantics. A versioned mapping projects GFJD B0 to shared raw-evidence B2 and
keeps native B1 and Silver distinct within the shared Silver class. The
deterministic retained receipt is independently recomputed by the contract
target. This completes repository-owned schema compatibility only: no live
partner record, registration, remote byte, rights, maturity, Gold, publication,
release or gate status is promoted. See
`docs/engineering/shared-medallion-schema-compatibility-plan-2026-09-03.md`.

Offline API contract continuation (2026-08-31): a separate synthetic-qualified
GOV.UK metadata parser now bounds documented presenter extras, verifies response
shape and preserves update/first-publication distinctions. Its detached bundle
is supporting evidence only, not an execution packet; no transport, fresh
request, candidate selection or G2 acceptance is implemented. See
`docs/methods/g2-offline-api-contract-2026-08-31.md`. The later append-only
correction and bitemporal partition-replay mechanics are complete; their empirical
evidence remains separately pending in WI-G4-MED-02.

Monitor preservation continuation (2026-08-31): eight named completed Actions
runs have exact metadata retention, seven modern identity bindings and one
explicitly weaker legacy artifact-only binding. One terminal failed partial
ledger remains failed. See `docs/methods/g2-monitor-preservation-report-2026-08-31.md`.
No response replay, complete lifetime exposure, source access or G2 acceptance
is claimed. The distinct offline API contract is the next preparation slice.

Medallion correction-history continuation (2026-08-31): `f18e2cc`, `b64c133`
and `52b8dd4` add source-recomputed full-partition correction history, explicit
XLSX lexical-cell extraction and custody-bound B1/Silver preparation. Full linked
append checkpoints reject custody-only and outer-source rewrites even when the
projected rows do not change. A deterministic fictional correction rehearsal
recomputes the complete chain; its public test report is supporting engineering
evidence only. See `docs/engineering/medallion-lineage-history-plan-2026-08-31.md`.
Repository mechanics are complete and WI-G4-MED-02 is `in_review` pending genuine
public custody, authorized exact editions and reviewed empirical rebuilds. No
current remote custody, rights, Gold promotion, G2 acceptance or release is
established. Per-layer qualification preparation is also complete; its factual
acceptance remains dependency- and evidence-bound.

Stable v1.0 still requires authentic evidence for real source editions and retrievals, source-rights facts and owner decisions, multilingual searches, jurisdiction-aware triangulation, real connectors and fixtures, blinded role-separated re-extraction, methods adjudication, outcomes-evidence appraisal, agent/tool accessibility review, production operations, two-location preservation, tested restore, publication state and the owner's dated 12-month resource commitment. Agent panels cannot manufacture those facts or create legal, independent-specialist, local-human or lived-experience claims.

Swedish/AUS successor continuation (2026-09-05): two fresh context/artifact-isolated
agents produced separately sealed outputs with 168/168 critical and 140/140
populated exact matches. A separate advisory agent checked all 14 rows against
the original selected source cells/table without discrepancy. See
`docs/methods/g2-swe-aus-successor-result-2026-09-05.md`. This resolves missing
concordance for the bounded two-edition descriptive sample, not complete pilot
scope or L2 maturity. Quarantine and prior failures remain; G2 remains blocked.

A passing technical workflow cannot approve a programme gate or transform process speed into evidence of child or family outcomes.

Current blocker execution (2026-09-05): corrected the BRA and dashboard
route-readiness bindings to the approved extraction responses and added three
regression checks against the source packets and approved scope. All six real
B0 files are now present and hash-matching. A fresh SWE replay produces ten B1
and ten Silver rows twice identically, with changed-source/output rejection
and 30 lexical matches to the sealed supporting extraction. The verifier uses
the same implementation; no new independent assurance is claimed.

Fresh M07 product builds and local retrieval copies verify; static accessibility
passes. M10 metadata checks cover 23 jurisdictions and 245 searches, with 171
draft and 168 inaccessible records still visible. Hosted observation confirms
five public HF datasets, four containing only cards, and a private running
Explorer. The hosted archive inventory's policy claims conflict with canonical
GitHub policy, despite matching source identities. The documented federation
registry is unresolved. See the updated downstream gate blocker matrix and
its four current execution receipts in the evidence register.

The initial full suite recorded 2191 passes, two existing missing-private-input
skips, and one manifest failure caused by concurrently arriving agent files.
Integrating those files and regenerating the manifest addresses that failure;
final validation is required after integration. No missing historical artifacts
were reconstructed. Three exact G2 route inputs remain unavailable locally.

Follow-up remediation (2026-09-05): the actual federation registry was located
on Hugging Face. Four stale GFJD entries were corrected and the source archive
registered, preserving 47 unrelated entries. The archive inventory and README
were reconciled to canonical policy without changing source bytes or the old
safety receipt. Both HF PRs are merged and anonymously verified at exact revisions
in `docs/engineering/hosted-metadata-merge-receipt-2026-09-05.json`.
The initial missing-registry diagnosis is superseded, not erased. Qualification,
broader interoperability and 24 unrelated estate registrations remain incomplete.
A real local browser review fixed skip-link focus and added a regression test;
it is bounded support, not full accessibility conformance. Extended archive/Git
recovery found no missing G2 originals. G2 and downstream gates remain blocked.

Cleanup and recovery (2026-09-06): added generated active/completion indexes,
with 51 unfinished items and 30 recorded accepted items. No T0–T9 track is fully
accepted, so none was deleted or falsely archived. Canonical evidence paths and
history remain unchanged. The original official ODS URL yielded an exact size
and SHA-256 match, retained under controlled local custody with a new receipt.
This supersedes the earlier ODS absence finding only. Five API/dashboard objects
remain missing; a new dynamic capture would be a distinct prospective lineage.
See `docs/programme/cleanup-and-source-recovery-2026-09-06.md`. No extraction,
gate acceptance or source publication occurred.

Recovered ODS custody also includes a hash-verified restricted copy in ignored
`data/raw/files/g2-controlled/`, outside `make clean` targets. The original
retrieval receipt is preserved and a linked custody receipt records the copy;
this is not a second-provider preservation claim.

Hosted-estate continuation (2026-09-11): an anonymous, revision-pinned tree
observation verified HTTP 200 responses for the four medallion dataset
repositories, but each tree contains only `.gitattributes`, `README.md` and
`RIGHTS.md`; no product payloads or machine-readable data manifests are
currently exposed. The observation is registered as
`E-HOSTED-MEDALLION-TREES-20260911` and moves `WI-G4-MED-04` to `in_review`
with an explicit hosted-publication blocker. It does not establish custody,
rights, standards conformance, maturity, publication or release.

Real B0 qualification continuation (2026-09-11):
`E-G4-MEDALLION-B0-QUALIFICATION-20260911` independently rechecked all six
local payload digests and exercised bounded PDF, ZIP and XLSX safety mechanics.
`E-REAL-PDF-ZIP-REPLAY-20260911` now records a fresh two-path replay for the
AUS, ZAF and USA PDFs and GBR ZIP, with 100% critical and overall concordance.
These are supporting reproducibility receipts only; rows remain quarantined
and no semantic, rights, layer, maturity or gate acceptance is claimed.

### Read-only conflict observation for pull requests (2026-12-26)

The observer now listens for completion of the existing `Quality harness` on
pull requests. It keeps both prospective G2 monitors, the default-branch
push, manual dispatch and daily schedule. The caller still has read-only
access. Completion wakes the observer regardless of the check result and
grants no merge or programme authority. The source manifest covers the
updated workflow and this entry. Verify the next pull request against the
default branch to confirm delivery of the completion event.
