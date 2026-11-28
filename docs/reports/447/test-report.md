# Test report, issue 447

1. `git grep -n -E 'wsl\.localhost|wsl\$' -- tools/land_test_workflow.py tools/require_test_check.py` printed no lines (0 matches).
2. `git diff --stat`: 2 files changed, 4 insertions, 4 deletions (tools/land_test_workflow.py, tools/require_test_check.py).
3. `/usr/bin/python3 -m py_compile tools/land_test_workflow.py`: exit 0.
4. `/usr/bin/python3 -m py_compile tools/require_test_check.py`: exit 0.
5. `poetry -C /home/mcwiz/Projects/Clio env info --path`: failed, no pyproject.toml. Clio has no Ubuntu poetry environment, so no suite or linter was run. The 2 compile checks stand as the tests.
