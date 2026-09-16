# Build diagnosis

The workspace initially contained only the implementation handoff and empty protected metadata directories. No previous build logs or profile were present.

On 2026-09-05, `command -v mkarchiso` found no executable, `pacman -Q archiso calamares` reported both absent, and `/usr/share/archiso` did not exist. Pacman's local log contained no archiso/mkarchiso/releng matches. QEMU is available. ShellCheck is absent.

These observations establish missing prerequisites on this host. They do not diagnose the previously reported failure. The original command, exact stderr and originating host have been requested from the owner. Do not invent a workaround. `releng` is a profile directory, not an executable.

Installed-to-vendored comparison is blocked: neither tree exists. No privileged build has been attempted.

## Owner clarification

The owner confirmed this is a fresh start; historical failure diagnosis is no longer required. Proceed by provisioning the reference build tools. Archiso installation, provenance recording and baseline comparison remain future work; no prior failure blocks them.
