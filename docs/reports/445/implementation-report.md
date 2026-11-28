# Implementation report: issue 445, rewrite old roots

Clio moved to /home/mcwiz/Projects/Clio. A rewrite tool run from outside this repository (--apply with the CLAUDE.md option) rewrote 17 lines in 8 files (2 CLAUDE.md lines); 11 lines kept; 6 lines held for a person (.claude/commands/zugzwang.md lines 38, 57, 82, 157, 210, 215: old-encoding transcript folder names, left unchanged).

Files: .claude/project.json (3), CLAUDE.md (2), docs/runbooks/30001-development-runbook.md (1), docs/runbooks/30002-chrome-web-store-publish.md (3), docs/runbooks/30003-cloudflare-pages-setup.md (3), tests/e2e/sidebar-walk.spec.js (1), tools/land_test_workflow.py (3), tools/require_test_check.py (1). The agy copy .agents/rules/repo-claude-md.md was regenerated; its check is ok.

Edited by hand after the rewrite: the three share spellings in .claude/project.json (PROJECT_ROOT, TOOLS_DIR, inherit_from) became the plain Ubuntu paths /home/mcwiz/Projects/Clio, /home/mcwiz/Projects/Clio/tools and /home/mcwiz/Projects/AssemblyZero, because Claude Code sessions and generators read that file on Ubuntu only. The file parses (json.tool).

Windows share spellings left in code, which Ubuntu cannot use as paths: tools/land_test_workflow.py:22, :23 (docstring), :48 (AZ_TOOLS), tools/require_test_check.py:63 (AZ_TOOLS), tests/e2e/sidebar-walk.spec.js:19 (comment).

Nothing was restored.
