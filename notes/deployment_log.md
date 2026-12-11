\# Deployment \& Environment Log



\## Entry #001: Environment and prerequisite checks

\*\*Date:\*\* 2026-12-07, 10:25–11:02

\*\*OS:\*\* Windows 11

\*\*Hardware:\*\* Intel Core Ultra 7 265 | 64 GB RAM | NVIDIA GeForce RTX 5080 (16 GB VRAM)

\*\*Drivers:\*\* NVIDIA 616.92 (CUDA 13.4)



\### Actions

1\. Checked the GPU with `nvidia-smi`. 16 GB VRAM should fit the Qwen 4B and 9B tiers. GPU acceleration is not yet confirmed (see Watch item).

2\. Confirmed Git 2.51.0.

3\. Found no Python installed (Troubleshooting #001).

4\. Chose Python 3.12.10. It is the last 3.12 release with a Windows installer. Later 3.12 releases are source-only.

&#x20;  - 3.10 rejected: end of life (October 2026).

&#x20;  - 3.11 rejected: older, same frozen-installer status, no benefit.

&#x20;  - 3.13 rejected for now: prebuilt GPU engine packages may not support it.

5\. Checked installer integrity with `Get-FileHash` (MD5 `5EDDB0B6F12C852725DE071AE681DDE4`). It matched the checksum on python.org. This confirms the download is intact. MD5 is weak against deliberate tampering, so it is an integrity check, not proof of origin.



\### Watch item

`setup.ps1` (line 82) installs a llama.cpp build for CUDA 12.4. The RTX 5080 is a newer generation (Blackwell). The engine may fall back to CPU or fail at first inference. To verify during setup.



\*\*Evidence:\*\* 01-nvidia-smi.png, 02-python-hash.png, 03-python-verified.png



\## Entry #002: Fork and clone

\*\*Date:\*\* 2026-12-07, 11:17–11:41

1\. Forked kenobicjj/Fortis to Babajide-deji65/Fortis (public).

2\. Cloned to `C:\\Users\\Baadedeji\\Documents\\COMP5002CW2\\Fortis`. Confirmed Documents is local, not OneDrive-synced, to avoid file locking during package installs.

3\. Confirmed remote points to the fork. Base commit: `20dfe52`.

4\. Set repo-level Git identity.



\*\*Evidence:\*\* 04-fork.png, 05-clone-remote.png

