# Platform and installation

The [supported scope](../../starch-linux/docs/decisions.md) and
[profile table](../../starch-linux/docs/installation-profiles.md) define the current platform.

Calamares separates preflight, partitioning, pacstrap, target configuration,
bootloader setup, and validation. It installs repository packages rather than
copying the live filesystem. Profile validation runs before disk operations.

`manifests/minimal-packages.txt` supplies the baseline;
`scripts/installer/profiles.py` applies profile-specific package and repository
selection. `configure.py` dispatches target configuration to the shared,
COSMIC, and Lite helpers. Build staging bundles the installer and Lite packages.
