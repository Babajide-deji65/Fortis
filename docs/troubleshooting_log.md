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

