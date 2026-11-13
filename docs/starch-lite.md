# Starch Lite development

The supported Lite profile is Xfce, LightDM, Linux Zen, and Artix OpenRC.
See [user guidance](../../starch-linux/docs/starch-lite.md).

- `scripts/installer/profiles.py`: packages, repositories, and bundle verification.
- `scripts/installer/lite.py`: target services and session configuration.
- `packages/starch-lite/`: integration package and desktop defaults.
- `calamares/pacman-lite.conf`: Artix repositories followed by Arch extra.
- `scripts/build/starch-lite.sh --ensure`: build or reuse the bundled packages.

Normal `./build.sh --build` includes Lite. Before release, install it in a fresh
VM and verify OpenRC boot, LightDM/Xfce login, networking, audio, zram, updates,
and UEFI/BIOS boot. Automated checks alone do not establish desktop readiness.
