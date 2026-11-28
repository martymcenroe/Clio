# Implementation report, issue 447

Rule: the Windows share spelling of the Ubuntu root becomes the plain Ubuntu path, forward slashes.

| File:line | Old | New |
|---|---|---|
| tools/land_test_workflow.py:22 | `cd \\\\wsl.localhost\\Ubuntu\\home\\mcwiz\\Projects\\AssemblyZero` | `cd /home/mcwiz/Projects/AssemblyZero` |
| tools/land_test_workflow.py:23 | `poetry run python \\\\wsl.localhost\\Ubuntu\\home\\mcwiz\\Projects\\Clio\\tools\\land_test_workflow.py --apply` | `poetry run python /home/mcwiz/Projects/Clio/tools/land_test_workflow.py --apply` |
| tools/land_test_workflow.py:48 | `AZ_TOOLS = Path(r"\\wsl.localhost\Ubuntu\home\mcwiz\Projects\AssemblyZero\tools")` | `AZ_TOOLS = Path("/home/mcwiz/Projects/AssemblyZero/tools")` |
| tools/require_test_check.py:63 | the same `AZ_TOOLS` line | the same new value |

Lines left: none of the 4. Each was read with 5 lines of context first; none is joined with backslashes or passed to a Windows program.
Not in scope and untouched: CLAUDE.md line 8 and tests/e2e/sidebar-walk.spec.js:19.
No script was run.
