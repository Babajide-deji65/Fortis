# Troubleshooting Log



## Issue #001: Python not installed

**Date:** 2026-12-07, 10:32 (found) to 11:02 (resolved)

**Component:** Windows host prerequisites

**Symptom:** `python --version` returned "Python was not found; run without arguments to install from the Microsoft Store..."

**Diagnosis:** `py --version` was also not recognised. The python.org launcher was absent, so Python was not installed at all. The message came from the Windows Store alias, a placeholder that only redirects to the Store.

**Resolution:** Installed Python 3.12.10 (64-bit) with "Add python.exe to PATH". Opened a new PowerShell window to load the updated PATH.

**Verification:** `python --version` and `py --version` both returned 3.12.10. `Test-Path` confirmed the executable in `%LOCALAPPDATA%\Programs\Python\Python312`.

**Evidence:** 03-python-verified.png



## Issue #002: setup.ps1 aborts at line 76 on a fresh install

**Date:** 2026-12-11, 15:34 (found) to 15:49 (resolved)

**Component:** setup.ps1, Step 4 (llama.cpp engine install)

**Symptom:** Setup terminated with "WARNING: Skipping llama_cpp_python as it is not installed" shown as NativeCommandError (setup.ps1:76).

**Diagnosis:** Line 3 sets $ErrorActionPreference = "Stop". In Windows PowerShell 5.1 (confirmed: 5.1.26100), redirected stderr from a native command becomes an error record, so pip's harmless warning aborted the script. The script's own Invoke-Native helper handles this, but was not applied to the three pip uninstall lines (76, 89, 101). An earlier upstream fix (commit 1b59072) reset $LASTEXITCODE after these lines, which could not help because the script stops before reaching them.

**Resolution:** Wrapped the three uninstall calls in Invoke-Native { ... }. git diff confirmed only those three lines changed.

**Verification:** Setup run 2 passed Step 4 and installed the engine.

**Fix commit:** b896336

**Evidence:** setup-run-1.txt, setup-run-2.txt, git diff screenshot



## Issue #003: 10 report tests failed on the first setup run only

**Date:** 2026-12-11, 15:49 (found) to 16:21 (closed)

**Component:** setup.ps1 Step 5 (offline self-tests)

**Symptom:** First setup run: "10 failed, 229 passed". All failures were in report generation and export tests. Setup stopped with "[X] Self-test failed".

**Investigation:**
- Hypothesis 1 (stub gate returns 409 on a fresh install): disproved. The failing test passed when run alone.
- Full suite re-run: 239 passed.
- Three further independent runs (`-p no:cacheprovider`): 239 passed each time.

**Diagnosis:** Not reproducible after the first run, so not a persistent defect. Likely a cold-start effect (first-time imports and antivirus scanning of new files), but this is unconfirmed.

**Contributing weakness:** setup.ps1 (line 140) keeps only the last 15 lines of test output, so the original error details were lost.

**Status:** Closed (not reproducible). Monitor on future runs.

