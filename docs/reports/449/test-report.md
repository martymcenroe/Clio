# Test report: issue 449

Data-only change: one Markdown runbook, `config/old-root-stays.json` (data read only by the rewrite tool) and these reports. No test suite was run.

R1 check, the dry run after the apply and the stays entry:

`DRY RUN: 0 lines in 0 files would change; 18 lines kept; 0 CLAUDE.md lines; 9 held for a person; 2 share lines left as written`

The dry run before: `DRY RUN: 4 lines in 2 files would change; 17 lines kept; 0 CLAUDE.md lines; 9 held for a person; 2 share lines left as written`.

R2: no `.agents` file in the diff (0 CLAUDE.md lines changed), so no regeneration.
