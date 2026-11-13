# Current system

The single Archiso image runs Plasma Wayland with systemd and the Arch kernel.
Calamares installs fresh repository packages online, using one of three profiles:

| Profile | Desktop / login | Kernel / init |
| --- | --- | --- |
| KDE Plasma LTS (default) | Plasma Wayland / SDDM | Linux LTS / systemd |
| COSMIC LTS | COSMIC Wayland / COSMIC Greeter | Linux LTS / systemd |
| Starch Lite | Xfce X11 / LightDM | Linux Zen / OpenRC |

LTS profiles use Arch repositories; Lite uses Artix plus Arch extra.
All installations erase the selected disk and use ext4, Limine, and zram.
UEFI boots a unified kernel image; BIOS uses separate kernel/initramfs files.

See the [source overview](../../starch-linux/README.md) and
[profile selection](../../starch-linux/docs/installation-profiles.md).
