\# AI Use Log



Partnered work (P1). AI acted as guide and reviewer. All decisions, commands and commits are my own.



\## AI-001: Python version to install

\*\*Date:\*\* 2026-12-07, 10:42

\*\*Task:\*\* Choose a Python version for Fortis

\*\*AI suggestion:\*\* "Download the latest 3.12.x Windows installer."

\*\*Verification:\*\* Checked python.org release pages.

\*\*Outcome:\*\* Rejected. Releases after 3.12.10 are source-only, with no Windows installer. Corrected to 3.12.10.

\*\*Caught by:\*\* AI self-check, before any action was taken.



\## AI-002: Python version alternatives

\*\*Date:\*\* 2026-12-07, 10:46

\*\*Task:\*\* Compare 3.10, 3.11, 3.12 and 3.13

\*\*AI suggestion:\*\* 3.10 is end of life; 3.11 offers no benefit; 3.13 may lack GPU engine packages; 3.12.10 is the best balance.

\*\*Verification:\*\* Python.org release status pages. AI stated that it had not verified which packages dropped 3.10.

\*\*Outcome:\*\* Accepted. Recorded as an engineering decision in Deployment Entry #001.



\## AI-003: Is Docker required?

\*\*Date:\*\* 2026-12-07, 11:03

\*\*AI suggestion:\*\* No. Fortis runs Chroma and llama.cpp in-process.

\*\*Verification:\*\* Read README.md, training/05-setup-guide.md, core/vectorstore.py (`chromadb.PersistentClient`) and engine/llama\_engine.py (`Llama(...)`).

\*\*Outcome:\*\* Accepted. Also surfaced documentation drift (Troubleshooting #002).



\## AI-004: Project location

\*\*Date:\*\* 2026-12-07, 11:21

\*\*AI suggestion:\*\* Check that Documents is not OneDrive-synced, because syncing can lock files during package installs.

\*\*Verification:\*\* `\[Environment]::GetFolderPath("MyDocuments")` returned a local path.

\*\*Outcome:\*\* Accepted. Project kept in Documents.

