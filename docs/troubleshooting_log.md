\# Troubleshooting Log



\## Issue #001: Python not installed

\*\*Date:\*\* 2026-12-07, 10:32 (found) to 11:02 (resolved)

\*\*Component:\*\* Windows host prerequisites

\*\*Symptom:\*\* `python --version` returned "Python was not found; run without arguments to install from the Microsoft Store..."

\*\*Diagnosis:\*\* `py --version` was also not recognised. The python.org launcher was absent, so Python was not installed at all. The message came from the Windows Store alias, a placeholder that only redirects to the Store.

\*\*Resolution:\*\* Installed Python 3.12.10 (64-bit) with "Add python.exe to PATH". Opened a new PowerShell window to load the updated PATH.

\*\*Verification:\*\* `python --version` and `py --version` both returned 3.12.10. `Test-Path` confirmed the executable in `%LOCALAPPDATA%\\Programs\\Python\\Python312`.

\*\*Evidence:\*\* 03-python-verified.png

