# Renovate configuration migration — 17 December 2026

This continuation repairs the generated-file and source-manifest drift in
[PR #271](https://github.com/edithatogo/global-family-justice-data/pull/271),
as part of [repository-standards #2](https://github.com/edithatogo/repository-standards/issues/2).
The starting candidate is `615db6ac43659815459f3afd2c28decb9f3a6947`, based on
`b661af849381e6922f479b290959d305d3832b2a`.

## Bounded source changes

The existing bot change expresses `dependencyDashboard` as `{ "enabled": true }`
in `.github/renovate.json5`; the inherited preset and other settings are retained.
The native `make status` generator refreshes the status timestamp and changes
the overdue-risk warning count from 14 to 19. The declared G2 gate, all gate
readiness and work-item states, programme graph and work indexes are unchanged.
The source manifest is regenerated after this continuation record and the
generated output are frozen.

Dependabot remains configured. This configuration migration does not establish
complete hosted Renovate coverage, updater retirement, programme acceptance,
source rights, publication or release authority. No programme input, evidence
record, approval or policy threshold is changed.

## Execution and baseline

The isolated checkout retains the existing Git history and matching `origin`.
The startup prompts were read, the non-mutating bootstrap plan and preflight
were executed, and the native autonomy context was built and inspected.
GitHub CLI authentication and the Hugging Face CLI were unavailable locally;
bootstrap apply, repository creation and provider/settings changes were outside
this repair. The existing GitHub repository was independently read through the
authenticated connector.

`uv sync --frozen --all-extras` installed the committed lock with CPython 3.12.16
and uv 0.13.15. The initial manifest check found only the expected Renovate
configuration checksum mismatch. The complete baseline `uv run make -k check`
reported 2,300 passed, two failed and three declared private-input skips.
One failure was the manifest mismatch. The other required historical signed
commit `5a685484ca09c954ed8dbb8227a6fc9b3f6a82ff`, absent from the single-branch
clone. Fetching that exact existing commit and using the tracked
`config/ssh_allowed_signers`, as the native workflow does, verified its signature
and restored the focused guard test without changing source or weakening it.
The baseline also reproduced the stale generated status.

Baseline formatting and lint passed for 306 files; strict typing passed for 120
source files. The repository security/public-data command returned success
with zero reported errors or warnings. The three skips require local-private
evidence or B0 payloads absent from this checkout; no replacement evidence was
created.

## Repaired-candidate qualification

The native manifest verifier passes for 1,415 files, generated conductor status
and work-index checks pass, and `git diff --check` passes. The remaining
manifest deltas are exactly the existing Renovate change, generated status and
this continuation record.

`uv run make -k autonomy-fast` reports 1,619 unit tests passed, two declared
private-input skips and 684 deselections. The target returns exit 2 because
`validate-strict` rejects 36 warnings: 17 stale-source observations and 19
overdue risk reviews. These factual and review boundaries are preserved.

Two complete `autonomy-full` attempts return exit 2 after coverage and full-test
subprocesses are killed with exit 137. No completed full-suite or coverage pass
is claimed for the repaired candidate. The first attempt also exhausted shared
temporary storage, causing package construction to fall back inside the checkout
and fail recursively. Its logs are retained. Only verified, finished GFJD test
fixtures were removed before the bounded retry.

The retry used explicit temporary and cache directories beneath ignored
`build/`, with no test selection or threshold changes. It completed formatting,
lint, strict typing, contract verification, normal validation, generated checks,
workflow/repository policy, lock audit, synthetic data and evidence integrations,
warehouse, backup/restore, governance, medallion/federation rehearsals,
wheel/source-distribution inspection, package and release double-build
reproducibility, and autonomy-context verification. Its coverage and full-test
processes still exited 137, so the complete target remains unqualified.

```bash
TMPDIR="$PWD/build/tmp" MYPY_CACHE_DIR=build/mypy-cache \
  PYTEST_ADDOPTS='--basetemp=build/pytest-temp -o cache_dir=build/pytest-cache' \
  uv run make -k autonomy-full
```

The strict-validation failure and incomplete full-suite/coverage receipts are
not waived. Fresh exact-head hosted qualification and resolution of the existing
review remain required before reception. None of these source repairs retire
Dependabot or accept a programme gate.

Local command logs and bootstrap/autonomy receipts are retained under ignored
`build/`. Exact published-candidate native checks and independent source review
remain separate receiving requirements; earlier hosted results do not qualify
new bytes. Git history must be preserved without squash, reset or force push.
