# Upstream baseline record

Inspected 2026-09-05 on the current workspace host.

| Component | Installed | Local repository metadata | Vendored baseline |
| --- | --- | --- | --- |
| archiso | absent | 90-1, extra; GPL-3.0-or-later | none |
| Calamares | absent | not found in configured sync databases | none |

Evidence: `pacman -Q archiso calamares`, `pacman -Si archiso calamares`, and missing `/usr/share/archiso`. Sync metadata is a local observation, not confirmation of current upstream releases. Record exact source commit, rightsholder and license before vendoring; compare the installed releng tree and vendor tree in Phase 1. Calamares acquisition and licensing remain unresolved; do not assume an official Arch binary exists.

## Releng baseline established

Installed `archiso 90-1` now supplies the unmodified releng baseline in `archiso/profile/`. Copied from `/usr/share/archiso/configs/releng` and verified equal for every file's bytes/mode, directory mode and symbolic-link target. See `third-party/archiso-90/` for attribution, license and baseline inventory. No profile customizations or ISO build were performed.
