# Live Plasma desktop configuration

The releng overlay now selects KDE Plasma Wayland through SDDM autologin as `liveuser`. A build-only pacman hook creates the account with a Fish login shell, an empty live password and live-only passwordless sudo; root uses Bash. The upstream final cleanup hook removes build hooks. The installed system must create its own account and must never inherit these live settings.

Graphical target and SDDM replace tty1 root autologin. NetworkManager uses wpa_supplicant and systemd-resolved; the competing releng networkd and standalone iwd services are disabled and masked. PipeWire/WirePlumber and Plasma audio/network controls provide basic live desktop functionality. This is a development live package selection, not a frozen installed-system service manifest.

The project `fastfetch-text` is copied byte-for-byte to `/usr/share/starch/fastfetch-text`. Fastfetch places it above the system modules. Interactive live-user Fish terminals run Fastfetch automatically. Konsole defaults to 110 columns to accommodate the banner; no terminal is forced open at desktop startup. If the top-level artwork changes, refresh the overlay copy; the test checks they match.

SPICE guest integration is included for GNOME Boxes. Clipboard and resizing behavior still require testing under Wayland.

## Validation performed

- All 149 package names resolved using the profile's official core/extra configuration and local sync databases.
- Bash/Fish syntax, ShellCheck for the new account helper, and sudoers parsing passed.
- Fastfetch rendered the configuration using a temporary host preview with the artwork path redirected to the checkout.
- Automated tests check boot/account wiring, network service exclusivity and artwork/package consistency.

No ISO build, live account execution inside a build root, or VM boot has been performed. Those are required before claiming autologin works. The existing build.sh remains a Phase 0 preflight skeleton; it does not build an ISO.

## GNOME Boxes acceptance check

1. Import the next built ISO into Boxes. Start with 4 GiB RAM and 2 CPUs as development test settings, not published minimum requirements.
2. Record the firmware mode, ISO checksum and boot result. Confirm the VM reaches Plasma without a login prompt.
3. In Konsole, check `whoami` is `liveuser`, `echo $XDG_SESSION_TYPE` is `wayland`, and `getent passwd liveuser` ends with `/usr/bin/fish`.
4. Confirm the Starch banner appears and `sudo -n true` succeeds. Run a noninteractive Fish command and verify it emits no banner.
5. Check wired networking and DNS, audio output, display resizing and shutdown. Log out and confirm the session chooser offers no X11 session.
6. If the desktop fails, use a recovery TTY and collect `journalctl -b -u sddm`, the live user's SDDM session log and `systemctl --failed`.

Both BIOS and UEFI remain required; record any mode Boxes cannot exercise as untested.

## Configuration references

SDDM options: https://man.archlinux.org/man/sddm.conf.5.en
Fastfetch configuration schema: https://github.com/fastfetch-cli/fastfetch/blob/dev/doc/json_schema.json
SPICE package files: https://archlinux.org/packages/extra/x86_64/spice-vdagent/files/
These references informed original configuration; no external example code was copied.
