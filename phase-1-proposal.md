# Proposed Phase 1 work for review

Phase 1 has not begun. First resolve the original error, establish a clean Arch builder, and record provenance before copying releng.

Proposed additions:

```text
archiso/profile/                 pinned upstream releng files and license notices
scripts/build/                  preflight, build report and artifact collection
scripts/validate/               profile and output validation
tests/vm/                       BIOS and UEFI boot procedures
build/work/                     generated mkarchiso work tree
build/cache/                    generated package cache
build/logs/                     build logs
starch-out/                     Per-run ISO, package manifest, report and SHA-256
```

Proposed commands on the reference Arch VM (review before execution):

```bash
sudo pacman -Syu --needed archiso qemu-desktop edk2-ovmf shellcheck
./build.sh --check
# After the Phase 1 wrapper is implemented and reviewed:
sudo ./build.sh
```

The wrapper invokes `mkarchiso` with per-run work and output directories beneath `<project>/build/work` and `<project>/starch-out`. It records archiso, Calamares availability/version, kernel and manifest versions, exact embedded package versions, source baseline and ISO checksum. A failed build must not produce a success report.

Boot the resulting ISO in separate BIOS and UEFI QEMU VMs. Record actual outcomes; both are currently untested. Present the concrete profile and final commands before the first privileged ISO build as required by handoff section 16.

## Owner clarification

The owner confirmed this is a fresh start; historical failure diagnosis is no longer required. Proceed by provisioning the reference build tools. Archiso installation, provenance recording and baseline comparison remain future work; no prior failure blocks them.
