# Architecture

`archiso/profile/` will hold a pinned upstream releng profile with identifiable local changes. It is currently empty: no third-party baseline has been copied.

`calamares/` will hold installer configuration and narrowly scoped integration. Installation downloads official Arch packages through pacstrap, never copies the live squashfs. Partitioning, mounting, package installation, configuration, hardware selection, GRUB and target validation remain separate stages.

`manifests/` will hold package data after approval. `packages/starch-config/` and `packages/starch-help/` are reserved for independent local packages. Help will use modular Qt 6 Widgets/C++17 and must remain independent of Calamares and the standalone Linux Update Utility.

`scripts/` contains focused tooling. `tests/` separates unit, integration and VM checks. `build/` is ignored generated output; no source, secrets, ISO or cache belongs in source directories.

Build paths derive from script locations. Phase 0 build tooling validates prerequisites but deliberately cannot invoke a privileged build. Clean operates only on named, non-symlink generated directories beneath this checkout's build directory.
