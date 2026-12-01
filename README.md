# Inventory and Profitability Simulator

A Python command-line project that compares inventory replenishment policies under a shared storage limit.

- [Submission](submission/) contains the application, test suite, sample data and results, design note, and five-minute presentation. Follow the [project README](submission/README.md) to install and run it.
- [Team materials](team_materials/) contains the assignment, rehearsal guides, and ten-minute presentation.

With the dependencies installed, run the test suite from the repository root using these two commands.

```sh
cd submission
python -m tests.run_tests
```

## Windows demo

From `submission/`, prepare a fresh demo in PowerShell.

```powershell
$DEMO_DIR = Join-Path $env:TEMP ([guid]::NewGuid().ToString())
New-Item -ItemType Directory -Path $DEMO_DIR | Out-Null
Copy-Item -Path "inventory_student_sample_files/config", "inventory_student_sample_files/data" -Destination $DEMO_DIR -Recurse
$CONFIG = Join-Path $DEMO_DIR "config/storage.toml"
```

Run these commands one at a time in the same terminal.

```powershell
python -m inventory_simulator --config "$CONFIG" import
python -m inventory_simulator --config "$CONFIG" import
python -m inventory_simulator --config "$CONFIG" run
Invoke-Item (Join-Path $DEMO_DIR "results/storage/policy_comparison.csv")
```
