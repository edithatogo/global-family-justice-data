# Contributing

## Contributions welcomed

- new or updated official sources;
- corrections to source metadata or released observations;
- jurisdiction profiles and institutional maps;
- original-language definitions and reviewed translations;
- acquisition, validation and release code;
- proposed indicator crosswalks and methods evidence;
- documented negative findings and inaccessible-source evidence;
- accessibility, documentation and reproducibility improvements.

## Evidence standard

Every factual data contribution must include a source ID and exact provenance:

- PDF: page, table/figure and row/column where possible;
- spreadsheet: sheet and cell/range;
- HTML: table/section and retrieval date;
- dashboard/API: filters/query parameters, endpoint/view and retrieval date;
- narrative report: precise section/page and original wording.

Preserve original labels and definitions. Add English translation and harmonised mapping as separate fields.

## Workflow

1. Open the appropriate issue or correction record.
2. Add/amend the relevant register or extraction.
3. Include source edition, rights status, retrieval metadata and exact locator.
4. Run local validation and tests.
5. Request review from a different contributor.
6. Resolve or record mapping/translation disagreement.
7. Gold-layer promotion requires an authorised second reviewer and all quality gates.
8. Released values are corrected through a new version, never by silently replacing history.

Run:

```bash
make check
```

## Local maintenance proposals

Use an approved public task with a defined file scope and acceptance test. The
read-only conflict observer never edits a PR. An authorized local agent can
prepare changes in a fresh worktree without granting an Actions job a write
token or requesting a paid review.

1. Fetch the current public default branch. In a trusted checkout of
   [repository-standards](https://github.com/edithatogo/repository-standards),
   create a separate worktree with
   `git worktree add --detach ../standards-check 06cbb4d763719f0ef00ea22b519c9f496482b8de`.
   Set `REPOSITORY_STANDARDS` to its absolute path.

2. Use a full Git clone of Global Family Justice Data. The gate verifies a
   historical signed decision. Check the approved signer policy before any
   edits. If Git has no signer configuration, run the same setup as CI in
   the trusted Global Family Justice Data clone.

   ```sh
   git config --local gpg.ssh.allowedSignersFile config/ssh_allowed_signers
   ```

   Preserve an existing trusted configuration. Stop if the signer policy
   changes or verification fails. Keep signature verification enabled.

3. In this repository, use `git worktree add -b agent/task-id ../gfjd-task origin/main`
   with a unique task name. Use the locked environment there. Check the starting
   manifest and follow `AGENTS.md` before editing. Give the local worker only
   the authorized files and public context.
4. Review each changed path. After freezing the source, refresh the manifest
   with `python -m gfjd.manifest --write` and verify the precise digest changes.
   Run `make maintenance-check` before committing. The target checks the
   proposal with the pinned standards tool, then runs the autonomy checks and
   full local gate. A failed check blocks submission.
5. The integrator reviews the diff, rechecks the current branch and PR heads,
   and submits the approved changes through the normal signed PR process.
   Keep release, rights, issue closure and programme decisions with their
   designated owners. Never put a sensitive finding into the public patch.

## Change expectations

- Small, reviewable pull requests are preferred.
- Method/schema changes include an impact note and migration implications.
- Breaking public-contract changes are allowed during 0.x but must be documented.
- From 1.0 onward, follow `docs/standards/versioning-and-deprecation.md`.
- New connectors include fixtures, failure handling and ownership/runbook notes.
- New indicators include definition, unit, clock/cohort/denominator rules and intended use.

## Prohibited contributions

Do not commit:

- identifiable or linkable case records;
- sealed or protected material;
- credentials, tokens, cookies or private keys;
- unlawfully redistributed documents;
- data that could expose children or families;
- values without exact provenance;
- mappings that erase original legal/source wording.

Sensitive security or privacy issues must follow `SECURITY.md`, not a public issue.
