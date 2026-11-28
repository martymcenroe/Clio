# Implementation report: issue 449

Re-spell new-root lines by their reader (Ubuntu root where Ubuntu reads them).

## What changed

- 3 lines in 1 file, `docs/runbooks/30003-cloudflare-pages-setup.md` (lines 149, 183, 201): the share spelling `//wsl.localhost/Ubuntu/home/mcwiz/Projects/<name>` became `/home/mcwiz/Projects/<name>`. Each sits in a bash fence that names no Windows shell.
- 0 CLAUDE.md lines changed. 9 lines held for a person and 2 share lines (`CLAUDE.md:8`, `tests/e2e/sidebar-walk.spec.js:19`) left as written.

## Kept by an entry

The tool also matched `docs/runbooks/30001-development-runbook.md:155` (`python //wsl.localhost/Ubuntu/home/mcwiz/Projects/Clio/tools/generate_icons.py --transparent`). Its fence is a Git Bash command (the line before it uses a `/c/Users` path), so a Windows shell reads it and the share spelling stays. It is kept by an entry in the new `config/old-root-stays.json`.

## Tests

Data-only: Markdown runbook, one JSON data file the tool reads, and these reports. No suite run.
