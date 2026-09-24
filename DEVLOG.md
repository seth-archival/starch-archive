# Starch Linux development log

Starch is an Arch-based KDE Plasma Wayland system in development. The profile includes a first Calamares online installer for a minimal Plasma system. The owner confirms that installation and installed-system boot now succeed (2026-09-12).

**Handoff updated: 2026-09-23. This dev log is the maintained home for current
status, build results, testing, and next actions. Update it after each meaningful
change or test.**

### Baloo defaults and Starch boot splashes — source checks passed, runtime verification pending, 2026-09-23

Recorded the owner's requested changes to disable Baloo indexing by default
and replace the installed system's Arch splash with a small, centered Starch
logo, including support for BIOS installations. These changes were implemented
in the preceding work session and checked against the current source during
this documentation update. The public source repository is currently clean at
`b830de1` (`fixed bluetooth, baloo and arch branding`). This entry documents
the Baloo and splash work; it does not establish Bluetooth runtime results.

**Baloo default.** The profile now supplies
`archiso/profile/airootfs/etc/skel/.config/baloofilerc` with:

```ini
[Basic Settings]
Indexing-Enabled=false
```

The build-time live account receives this setting from `/etc/skel` when its
home is created. `scripts/build/stage-installer.py` also explicitly allowlists
the file into `usr/share/starch-installer/target-overlay`. The bootstrap job
copies that overlay into the installed root before Calamares creates the user,
so new installed accounts inherit the same default. The intent is to avoid
Baloo's automatic file indexing and the memory use reported by the owner.
There has been no before/after memory measurement.

This is a user configuration default, not a package removal or service mask.
Users can enable indexing later. It does not modify existing home directories,
stop an already-running indexer, or purge an existing index. A rebuilt image
is needed to carry the default into future live sessions and installations.
Indexed file/content search will be unavailable while indexing is disabled.

**Installed UEFI splash.** The installer previously generated the Linux LTS
mkinitcpio preset with `--splash /usr/share/systemd/bootctl/splash-arch.bmp`.
`scripts/installer/configure.py` now selects
`--splash /usr/share/starch/splash-starch.bmp`. The tracked bitmap is at
`archiso/profile/airootfs/usr/share/starch/splash-starch.bmp`; staging copies it
into the target overlay before the installed kernel image is generated.

The splash uses the existing official installer logo from
`calamares/branding/starch/starchlinux.png` at its native 64×64 pixel size.
ImageMagick converted it into an uncompressed 24-bit BMP, flattening its
transparency onto black without resizing or redrawing the artwork. The
resulting file is 12,342 bytes. The systemd EFI stub centers the bitmap on the
display; the image itself is small rather than a screen-sized background.
The UKI remains `/boot/efi/EFI/Linux/starch-linux-lts.efi`, launched by Limine.
The installed preset retains the splash path for subsequent kernel rebuilds.
This is the EFI stub's early splash, not a newly added full-boot animation;
its duration and transition to console output or SDDM remain untested.

**Installed BIOS splash.** BIOS boots load the kernel and initramfs directly
through Limine and cannot use the EFI stub's embedded bitmap. The BIOS path
therefore uses Plymouth with a small static Starch theme:

- `scripts/installer/preflight.py` appends `plymouth` to the resolved package
  selection for non-EFI installation, unless already selected. This occurs
  before package resolution and before the selection is saved for pacstrap.
  The shared minimal manifest was not expanded to require Plymouth on UEFI.
- `scripts/installer/configure.py` adds the `plymouth` mkinitcpio hook after
  `kms`, with `systemd` already earlier in the hook list. It runs
  `plymouth-set-default-theme starch` inside the target before `mkinitcpio -P`.
- `scripts/installer/limine.py` adds `quiet splash` to the BIOS kernel command
  line, retaining the root UUID, ext4 root type, kernel and initramfs paths.
- The theme source lives under
  `archiso/profile/airootfs/usr/share/plymouth/themes/starch/` as
  `starch.plymouth` and `starch.script`. Staging copies the theme into the
  target overlay and copies the existing installer PNG into it as `logo.png`.
- The script draws the native-size logo at the horizontal and vertical
  center on black, without animation or scaling. A message callback draws
  messages received from Plymouth below the logo.

Plymouth is selected and enabled through the initramfs only for the BIOS
installation path. UEFI retains the existing EFI-stub mechanism. The live ISO
boot menus were not changed by either splash implementation. Graphical BIOS
rendering depends on a working KMS/framebuffer driver; text fallback and Escape
to reveal boot text still need verification on a booted system. The current
installer does not offer encryption; encrypted-volume prompt behavior is not
covered by this theme work.

**Verification recorded from implementation.** The initial Baloo edit passed
`git diff --check`. After the UEFI splash change, all 20 installer unit tests
passed, the BMP dimensions/format were inspected, and the diff check passed.
After BIOS support was added, all 22 installer tests passed using
`PYTHONDONTWRITEBYTECODE=1 python -m unittest discover -s tests/unit -p test_installer.py`,
and `git diff --check` passed again. Tests cover firmware-dependent Plymouth
selection, theme selection before initramfs generation, hook ordering, BIOS
boot arguments and staging of the theme files with an identical logo payload.
The existing UEFI configuration and installer isolation tests also passed.
These are mocked installer/source checks, not execution of Plymouth or a real
target kernel build. The full unit suite, full ISO build, Plymouth rendering,
and BIOS/UEFI boot tests were not performed as part of these changes. This
documentation update inspected the source but did not rerun those tests.

**Next runtime checks.** Build a fresh ISO and record its run ID and verified
checksum. Confirm Baloo indexing is disabled in the live account and in a new
installed account. Test separate UEFI and BIOS installations with the ISO
detached on reboot: verify the small centered logo, successful transition to
SDDM/Plasma, and absence of the former Arch splash. For BIOS, also confirm
Plymouth is installed, the Starch theme is present in the generated initramfs,
and Escape exposes boot text. Check persistence after a kernel/initramfs
rebuild. Record firmware, display resolution, VM graphics adapter or physical
GPU, exact failures and logs rather than treating source checks as proof of
visual behavior. Older owner-confirmed installation success predates these
defaults and does not validate them.

`docs/boot-splash.md` in the public source repository records the two boot
paths and the command for regenerating the BMP. Historical GRUB references
below describe older project states; the current installed bootloader is
Limine, with a UKI on UEFI and a kernel/initramfs pair on BIOS. No new ISO
identity or successful runtime result is asserted by this entry.

### Live credentials, development packages and local branding — source checks passed, ISO rebuild pending, 2026-09-18

The live-image account setup now assigns `liveuser` the password `root` with
`chpasswd` instead of deleting its password. This is deliberately limited to
the disposable live environment; installed users still choose their own
credentials, installed sudo still requires authentication, and root remains
locked on installed systems. The live SSH configuration already enables
password authentication. The credential is present as plaintext in
`archiso/profile/airootfs/usr/local/lib/starch/setup-live-user`, so it must be
treated as a public development-image credential rather than a secret. A unit
test now guards the requested live password configuration.

The live profile and installed-system package manifest now explicitly request
`base-devel`, `qt6-base`, `cmake`, `jxrlib`, `libavif`, and `libheif`. Pacman
resolves and installs their transitive dependencies during mkarchiso and
pacstrap respectively. All six package names resolved against the locally
configured package databases. Manifest tests now require the packages in both
environments. This expands the installed system beyond the earlier minimal
runtime package scope and is intentional per owner request.

The new repository-root `starch-branding/` directory is local input and is now
ignored through `/starch-branding/` in `.gitignore`; the rule covers the folder
and all future contents without ignoring similarly named directories elsewhere.

Verification for these changes: all 32 unit tests passed, Bash syntax validation
for the live-user setup passed, package dependency resolution completed, and
`git diff --check` passed. A full ISO rebuild and boot/install test have not yet
been run, so the new live credential and package set remain pending runtime
validation.

The owner later supplied `starch-branding/starchlinux_v2.png` as the official
Starch Linux logo. A 64-by-64 RGBA copy is tracked at
`calamares/branding/starch/starchlinux.png` and is now the Calamares
`productBanner`. Calamares displays this field at the image's native dimensions,
so the installer copy is deliberately resized from the 1000-by-1000 local
source to fit the welcome page. The generated placeholder `banner.svg` was
removed. The ignored `starch-branding/` directory remains the local source-asset
location; the installer copy is tracked and included in profile staging. All 32
unit tests passed after the replacement, including checks for the configured
filename, PNG signature, and 64-by-64 dimensions. The separate Calamares schema
validator could not start in the host environment because its Python
`jsonschema` dependency is absent; a full ISO build remains pending.

An installation attempt then stopped in final target validation with
`Missing or incorrectly installed Linux Update Utility file` for
`usr/local/bin/linux-update-utility.AppImage`. Inspection of the generated
Archiso tree found the file in the installer target overlay at the correct
66,058,744-byte size but mode `0644`; the pre-Archiso staged copy was `0755`.
Archiso applies its default mode to nested overlay files unless they are listed
in `profiledef.sh`, so `shutil.copytree()` propagated a non-executable AppImage
to the installed target. The profile now explicitly preserves `0755` on the
nested target-overlay AppImage, and the bootstrap job defensively reapplies
`0755` after copying the overlay. Target validation continues to require that
exact executable mode. This correction requires a new ISO; the already-built
image retains the faulty nested mode.

### nftables workstation firewall — source checks passed, ISO rebuild pending, 2026-09-18

The live environment and installed system now explicitly include `nftables`,
install the same `/etc/nftables.conf`, and enable `nftables.service`. The
dual-stack `inet` ruleset is a conservative daily-workstation baseline: input
and forwarding default to drop, output defaults to accept, loopback and
established/related traffic are accepted, invalid traffic is dropped, IPv4 and
IPv6 ICMP are accepted for diagnostics, path-MTU discovery and IPv6 control
traffic, and DHCPv4/DHCPv6 client replies are accepted. No unsolicited inbound
application ports are opened. Services such as SSH, KDE Connect, inbound file
sharing, local development servers, VM/container forwarding, or printer
discovery may require deliberate follow-up rules when they are intended.

The ruleset follows the Netfilter workstation pattern and uses one `inet` table
for IPv4 and IPv6. The installer validates the syntax before enabling the
service and again during final target validation. Generated-live validation
requires the ruleset and enabled service link. The ruleset passed `nft --check`
inside an isolated user/network namespace; all 33 unit tests, Python/Bash syntax
checks, package resolution, `./build.sh --check`, and `git diff --check` passed.
A full ISO build and live/installed runtime firewall test remain pending.

### Automatic KDE wallpaper library — source checks passed, 2026-09-18

The repository-root `wallpapers/` directory is now a tracked build input. Every
regular image beneath it with an AVIF, BMP, GIF, JPEG, JXL, PNG, SVG, TIFF, or
WebP extension is converted at staging time into a separate Plasma wallpaper
package under `/usr/share/wallpapers`. Each package contains KDE metadata and a
`contents/images` payload, so it appears in Plasma's standard Image wallpaper
chooser. Source filenames are converted into user-visible wallpaper names;
subdirectories are supported, and a relative-path hash prevents same-named
images from colliding.

Wallpaper packages are written to both the live filesystem and the installer's
explicit target overlay. The installer therefore carries the same KDE library
into the installed system without copying the live account or other live-only
state. `build.sh` snapshots the complete wallpaper input directory before
staging, includes it in the installer source archive, and rejects a symlinked
input root. Image symlinks are rejected by the staging helper. Adding or
replacing an image requires rebuilding the ISO; the automation does not watch
the directory at runtime. No wallpaper is forced as the user's current desktop
background merely by adding it to the library.

Verification: all 34 unit tests passed, including live/installed package
generation from a nested mixed-case image filename; Python and Bash syntax,
`./build.sh --check`, and `git diff --check` also passed. The source directory
contains no wallpaper images yet, so chooser display and a real image package
remain pending the next ISO/VM test.

### Installer presentation update — package built; ISO/VM test pending, 2026-09-12

The Calamares welcome and installation pages now have Starch-branded content
areas backed by editable HTML files in `calamares/branding/starch/`, including
project news and a website link. The welcome banner and stylesheet add visual
structure, and all user-visible “test installer” wording has been removed. The
website target is centralized as `https://starchlinux.org/` in `branding.desc`.

Whole-disk erase is now the initial partitioning choice, and its existing drive
selector is displayed immediately below the erase action. This changes no
device model, selected-disk state or partition jobs: mounted, read-only, small
and otherwise unsafe targets remain rejected, and the Starch preflight and
single-disk job guards remain in place. The completion page inherits the clean
`Starch Linux` product name. `calamares-starch 3.3.14-3` built successfully,
including all patched Qt sources and package checks. The staged offscreen
installer launch remained open for its full smoke-test window and loaded the
branding and installer modules; its expected isolated-chroot warnings are
retained in `build/calamares/smoke.log`. Package SHA-256:
`28172c1f4d2492fc137b6da0eb4d23a1481922eedfba94bc6217f611f6be8d9d`.
A new ISO and interactive VM test are still pending.

Verification completed for this change: the ordered patch stack applied cleanly,
all 20 unit tests passed, all 12 maintained module configurations validated
against the pinned 3.3.14 schemas, ShellCheck and Bash syntax checks passed, and
`./build.sh --check` passed. The offscreen launch cannot confirm visual spacing,
link activation or interaction with a real multi-disk device model; retain those
checks for the next VM run.

## Current status — end-to-end workflow owner-confirmed, 2026-09-12

The owner reports that everything is working: the live environment, Calamares installation, installed-system boot and desktop are successful. This supersedes the earlier active boot-failure status. The exact contributing boot fix has not been isolated; do not attribute success solely to the machine-ID change, D-Bus package selection, KWin setting or autologin correction.

The installed-system SDDM configuration explicitly selects the modern Plasma `breeze` greeter, matching the live environment. The previous target configuration omitted a theme and therefore used SDDM's older default. The owner confirms the updated result works.

The latest and sole retained output is [`starch-out/run-AUxgJmDk/starch-linux-2026.09.12-x86_64.iso`](starch-out/run-AUxgJmDk/starch-linux-2026.09.12-x86_64.iso). Its recorded SHA-256 is `bba9619fad792441998d5f73b7c1ceedab8346217159a856c354e5625fe41b2c` (read from the checksum file, not recomputed during this documentation update). The [build log](build/logs/run-AUxgJmDk.log) records successful ISO creation and live/installer filesystem validation; the build report lists `calamares-starch 3.3.14-2`. The owner did not explicitly name the tested run or restate firmware mode, so association of this report with the latest retained image is not independently confirmed.

The complete tested workflow is owner-confirmed working. The exact tested ISO/run, firmware mode and itemized checklist results were not restated, so the broad report is recorded without inventing those details. The existing ISO build report's “VM boot remains untested” line is a build-time statement; this dev log records the later owner result. Older dated sections below preserve investigation history and their then-pending checks, not current status.

## Historical investigation and build records

### Package-copy build failure corrected — 2026-09-10

`build/logs/compile-n00ExOCz.log` shows Calamares `3.3.14-2` compiled and packaged successfully, then the helper tried to copy a hard-coded `3.3.14-1` filename. The helper now discovers exactly one numeric-version main package and rejects missing or ambiguous results; debug packages are excluded. Outer package selection also excludes debug packages, and the cache input hash now includes the chroot helper so helper fixes invalidate cached builds.

ShellCheck, Bash syntax checks, all 19 unit tests, and isolated copy checks (release 2, debug exclusion, missing package, multiple packages) passed. The full build has not been rerun after this correction. Resume with `./build.sh --build`; the previous failed attempt did not produce a new ISO.

### D-Bus investigation and candidate remediation — 2026-09-10

The failed-boot screenshot establishes system-bus connection refusal during SDDM autologin and a failed logind CreateSession call. It does not contain the broker's own failure reason. Multi-user boot and console login work. Therefore the D-Bus cause and whether it is the sole cause of the black screen remain unconfirmed; the previous KWin-only rebuild did not resolve it.

Compared the exact cached Arch D-Bus packages and pinned Calamares 3.3.14 machineid implementation with online documentation:

- [systemd machine-id manual](https://man.archlinux.org/man/machine-id.5.en) recommends populating the ID during installation for a machine-specific installation. Empty IDs are supported and initialized at boot, so the former blank setting is not by itself proof of a bug. The D-Bus ID may link to `/etc/machine-id`.
- [Arch's D-Bus broker announcement](https://archlinux.org/news/making-dbus-broker-our-default-d-bus-daemon/) recommends dbus-broker. Keep it rather than switching implementations based on anecdotal reports.
- Cached package inspection confirms `dbus-broker-units` supplies system and user `dbus.service` aliases; the vendor `sockets.target.wants/dbus.socket` link supplies socket activation. `dbus.socket` reports `static` in the retained generated filesystem. A disabled broker install alias alone would not establish that activation is broken.
- Calamares `systemd-style: uuid` calls `systemd-machine-id-setup --root=<target>`; its D-Bus symlink code runs `ln -sf /etc/machine-id /var/lib/dbus/machine-id` inside the target. Source inspection confirms this initializes the installed target rather than copying the live ID.

Implemented a candidate remediation and prerequisite checks: changed the target machineid style from blank to uuid; explicitly requested `dbus-broker-units`; added validation of a nonzero 32-character hexadecimal ID, the expected D-Bus ID symlink and target-side equality, broker packages/executables, D-Bus user/group, vendor service/socket activation files, and socket enablement. These checks do not start a bus in the installer or prove runtime service health. No speculative service ordering overrides or daemon replacement were added.

Verification: all 19 unit tests pass, including invalid/blank/all-zero machine-ID and missing-link rejection. Build preflight passes. The changed option matches the pinned upstream schema enum; the full upstream schema validator could not run because the host lacks `jsonschema`. No new ISO or Calamares binary was built for these changes. The login-only and Fastfetch corrections below are also still pending rebuild and VM testing.

Next evidence from the working VM console (read-only): `systemctl status dbus.service dbus.socket systemd-logind.service --no-pager -l` and `sudo journalctl -b -1 -u dbus.service -u dbus-broker.service -u systemd-logind.service --no-pager -n 100`. If the next installation still fails, preserve these logs plus the installer logs before making further changes. Do not report this candidate as a confirmed boot fix until a new installation reaches the login screen and Plasma.

### Login policy and Fastfetch correction — 2026-09-10

Installed systems must require login; autologin is reserved for the live environment. The installer previously defaulted its autologin checkbox to unchecked but still allowed it to be selected. The new Calamares patch hides that checkbox and sets it false. Target configuration clears SDDM autologin in `/etc/sddm.conf`, and validation rejects an autologin user or automatic relogin. The package recipe is now `3.3.14-2`, with the new patch checksum recorded, so the next build will rebuild Calamares. Live `liveuser` autologin remains enabled.

Removed the custom “Starch Linux • Live desktop” Fastfetch line from the shared config used by both environments; the artwork remains unchanged. All 18 unit tests pass, including clearing preexisting installed autologin settings and retaining live autologin. The upstream UI patch passes a dry-run application check. These changes have not yet been built into an ISO or tested in the VM; the retained September 9 ISO predates them.

The owner reports the KWin-fix ISO still reaches a black screen after installation. Booting with `systemd.unit=multi-user.target` succeeds and permits login. The failed boot screenshot shows SDDM autologin authentication succeeding, system-bus connection refusal and a failed session-creation call; VirtIO GPU initialization is visible. The graphical startup failure remains unresolved, pending D-Bus/logind logs. Enforcing login is a policy correction, not a confirmed fix for that failure.

### Latest fix and rebuild — 2026-09-09

The owner reports that the installed system passes GRUB and displays normal boot messages, then stops at a black screen with `_`; switching to a TTY did not work. Source review found that installed SDDM selected Wayland but omitted `CompositorCommand`, leaving the package default `weston --shell=kiosk` despite Weston not being requested. The live ISO explicitly uses KWin. This is the leading candidate, not a log-confirmed diagnosis; the TTY symptom remains unexplained.

The installer now sets `CompositorCommand=kwin_wayland --drm --no-lockscreen --no-global-shortcuts --locale1`, matching the live profile, and target validation requires `/usr/bin/kwin_wayland` to be executable. A regression test checks the installed compositor setting against the live profile without copying live autologin settings. All 18 unit tests and build preflight passed.

At the owner's request, `starch-out/run-vqrj35cW` was cleared. The sole retained ISO is now:

- ISO: [`starch-out/run-bAyhx2G6/starch-linux-2026.09.09-x86_64.iso`](starch-out/run-bAyhx2G6/starch-linux-2026.09.09-x86_64.iso) (2.2 GB).
- SHA-256: `ed433a0fa0bdbfb0a04874ce86e546ffb5d7c1c3909cbc8a69a51f6e6f981cc3`, independently verified.
- Log: [`build/logs/run-bAyhx2G6.log`](build/logs/run-bAyhx2G6.log). Build, generated live/installer filesystem validation, and BIOS/UEFI boot-catalog inspection passed. Both modified installer modules match the generated image inputs byte-for-byte.
- The existing first-mirror failure recovered through another mirror; missing-firmware and SquashFS POSIX ACL warnings remain logged. Calamares's verified package was reused; custom installer modules were staged afresh.
- A fresh VM installation and reboot are pending owner testing. Preserve installer logs before shutdown and test with the ISO detached. Earlier image references and boot-failure assumptions below are historical.

### Earlier rebuild — 2026-09-09 (output subsequently removed)

At the owner's request, the previous `starch-out/run-0zFWNPOp` output was cleared and a fresh ISO built without installer or profile code changes. This image has since been replaced by the fixed build above:

- Removed ISO: `starch-out/run-vqrj35cW/starch-linux-2026.09.09-x86_64.iso` (2.2 GB).
- SHA-256: `b7939e616d09f274dd24da67127bdc5e3d8da42fd9fd14a3cbfb8c5619535f27`, independently verified.
- Log: [`build/logs/run-vqrj35cW.log`](build/logs/run-vqrj35cW.log). Build and generated live/installer filesystem validation passed; ISO catalog inspection confirmed bootable BIOS and UEFI entries.
- Reused verified `calamares-starch 3.3.14-1`; current live packages include Linux `7.2.4.arch1-2` and Plasma workspace `6.7.5-1`. The first mirror failed and another succeeded. Missing-firmware and SquashFS POSIX ACL warnings remain in the log.
- VM installation and boot are pending owner testing; the previously reported installed-system boot failure remains undiagnosed. Select Arch Linux in Boxes for UEFI/Q35, preserve the live installer logs before shutdown, and record the exact boot symptom with the ISO detached.

The [owner-approved implementation plan](docs/implementation-plan.md) remains authoritative for product requirements and approval gates. Older phase/status documents describe historical checkpoints and may be stale. Third-party provenance and license records remain under `docs/third-party/`.

## Start here — current handoff

The owner confirms the previous ISO boots to the desktop with the custom Fastfetch. The current branded installer ISO is built and retained:

- ISO: [`starch-out/run-0zFWNPOp/starch-linux-2026.09.07-x86_64.iso`](starch-out/run-0zFWNPOp/starch-linux-2026.09.07-x86_64.iso) (2.2 GB).
- Exact directory on this machine: `/home/seth/starch-linux/starch-out/run-0zFWNPOp/`. Build scripts remain repository-relative.
- SHA-256: `62b672479288d59fbea9ad7765c5528665f1f9fedd1cf4bee0162f25f251958a` — independently verified.
- Build log: [`build/logs/run-0zFWNPOp.log`](build/logs/run-0zFWNPOp.log).
- Build, generated live/installer filesystem checks, and BIOS/UEFI boot-catalog inspection passed. The live image contains 883 packages, including `calamares-starch 3.3.14-1`.
- The final Calamares GUI stayed open in an isolated offscreen launch check and loaded all configured modules. This check had no usable disk or running system bus; it did not install anything.
- The owner reported that the preceding ISO's installer completed but its virtual disk did not boot. The VM was confirmed to use legacy BIOS because Boxes created unrecognized media with its BIOS fallback template; that BIOS failure remains undiagnosed.
- Run `run-0zFWNPOp` has the `STARCH_202609` volume label, Starch publisher/application IDs and Starch-only live identity/boot-menu text. Its ISO catalog contains bootable BIOS and UEFI entries; its live UEFI boot and branding are owner-confirmed.
- The owner manually selected **Arch Linux** as Boxes' host-side template for `run-0zFWNPOp`. Boxes then created a UEFI/Q35 VM; the ISO booted in UEFI and displayed the new Starch branding correctly. Installation again appeared to complete, but the installed virtual disk produced the same non-booting result. The failure therefore reproduces under BIOS and UEFI and is not explained by Boxes' original BIOS fallback. Exact post-reboot text and installer logs were not preserved in this handoff.

The installer uses Calamares 3.3.14 built from pinned upstream source in an isolated official-Arch build root. It installs packages with pacstrap instead of copying the live filesystem. The live desktop has an **Install Starch Linux** shortcut and application-menu entry.

The target is deliberately small: `linux-lts`, GRUB, Plasma Wayland, SDDM, NetworkManager, PipeWire/WirePlumber, Fish, Firefox, Nautilus, Konsole, Fastfetch and zram. The exact requested list is [minimal-packages.txt](manifests/minimal-packages.txt). CPU-vendor microcode is added when recognized. This is the Phase 3 test manifest, not the final daily-driver service manifest. Printing, scanning, Bluetooth, proprietary NVIDIA selection, optional applications, Flatpak, Help and the separate updater remain later work.

Only whole-disk erase is offered. UEFI uses GPT with a 512 MiB FAT32 ESP at `/boot/efi` and ext4 root. BIOS uses GPT with an 8 MiB unformatted BIOS Boot partition and ext4 root. There is no disk swap, encryption, manual partitioning, install-alongside or X11 Plasma session. The user chooses account credentials, hostname, keyboard and timezone. Root remains Bash and locked; sudo requires the created user's password. Installed systems require login; automatic login is reserved for the live environment.

The sequence and module APIs were reviewed against pinned upstream source, including a delegated partition/GRUB review. A small recorded Calamares patch hides unsupported partition choices, rejects jobs touching multiple disks, binds BIOS GRUB to the selected disk, and supplies the BIOS Boot partition missing from this upstream release's default GPT layout. Preflight verifies the disk is unmounted, writable and large enough, synchronizes official repositories and resolves the target manifest before partitioning. Package signature/download errors stop installation. Final validation checks accounts, home ownership, locale, mounts, required services, LTS kernel/initramfs and GRUB artifacts before success.

## Next actions, in order

1. Record the successful test's exact ISO/run, firmware mode and VM configuration when available.
2. Verify BIOS and UEFI separately; the broad success report does not establish both modes.
3. Continue multi-disk isolation and network/package failure tests before broader rollout.

Installer logs are `/var/log/starch-installer.log` and `/root/.cache/calamares/session.log` in the live session. A successful target retains logs, requested packages and installed package versions under `/var/log/starch-installer/`. Preserve live logs before shutting down after failure. Logs are local and root-readable; automatic uploading is disabled.

## Current live desktop

- SDDM is configured to log directly into Plasma Wayland as `liveuser`; the owner confirms the existing desktop boots.
- Fish is the live user's shell; root uses Bash. The live account has an empty password and passwordless sudo, for this disposable live environment only.
- Konsole/Fish are configured to show the owner-provided Starch Fastfetch banner above system information in interactive live-user terminals. The banner is not configured for scripts or root shells; no terminal is forced open at desktop startup.
- The initial Plasma profile selects Breeze Dark and pins Firefox, Nautilus and Konsole to the task manager in that order; the owner broadly confirms the desktop works.
- NetworkManager manages networking with Plasma controls; PipeWire/WirePlumber provide audio.
- SPICE guest integration is included for GNOME Boxes; resizing and clipboard behavior require VM testing.
- The profile is based on upstream archiso 90 releng and retains its live kernel and required internal mechanisms. User-visible boot menus identify Starch. The installer separately configures LTS/GRUB in the target, and installed-system boot is now owner-confirmed.

## Build

For a quiet build with only the ISO placed directly in `starch-out`, run:

```bash
./compile
```

Run as your regular user. Each ISO filename includes a unique run ID; existing
outputs are preserved. Supporting artifacts remain in `build/work/run-XXXXXXXX/artifacts/`
and logs in `build/logs/`. The command still performs the installer build and
filesystem validation, prints the final ISO path on success, and shows the last
30 log lines on failure. Use `./build.sh --build` for the full release output below.

Use an Arch Linux build host with at least 20 GiB free as an initial development allowance:

```bash
sudo pacman -Syu --needed base-devel archiso arch-install-scripts grub qemu-desktop edk2-ovmf shellcheck python python-yaml
./build.sh --check
./build.sh --build
```

Archiso 90 supports a regular-user build using user namespaces. This host has subordinate UID/GID mappings and passed the namespace check. The successful installer ISO used the regular-user namespace path. The complete new Calamares-plus-ISO workflow has not been validated when invoked through sudo; use the tested regular-user command above.

For a new host, verify `unshare --map-auto --map-root-user -- id` succeeds and that its account has appropriate subordinate UID/GID mappings. Do not copy this machine's mappings blindly. `--check` checks tools, paths, profile presence and space; it does not test namespace support, network availability or package resolution. The actual build performs the namespace check before creating a run directory.

GNOME Boxes is the owner's chosen VM interface. Install `gnome-boxes` on the test machine if needed; QEMU and OVMF are build/test infrastructure, not a requirement to switch to command-line VM testing.

The wrapper first builds or verifies the cached Calamares package using `scripts/build/calamares.sh --ensure`. That tool installs official Arch build dependencies into `build/calamares/chroot`, not the host. It records source checksums, patches, licenses and the build environment. The wrapper then resolves paths from its own location, stages the installer into a profile snapshot, and creates a fresh work directory for each ISO attempt. Only the snapshot receives the generated cache path. Official core/extra repositories supply the live and target packages. A temporary file repository supplies only the locally built Calamares package to the ISO snapshot; it is never enabled in the installed system.

Output locations:

- `starch-out/run-XXXXXXXX/starch-linux-YYYY.MM.DD-x86_64.iso`
- `starch-out/run-XXXXXXXX/SHA256SUMS`
- The same output directory contains live package versions, live/target requested manifests, a profile source archive, installer source archive, Calamares upstream source/notices and build report.
- `build/logs/run-XXXXXXXX.log` contains the full build log.
- `build/work/run-XXXXXXXX/` contains the snapshot and generated filesystem; packages are cached in `build/cache/`.

Failed attempts keep their logs and work trees for diagnosis. A build is successful only when the wrapper reports `ISO ready`; an ISO left by a failed validation is not a verified build. ISO generation does not prove that the desktop boots.

## Test with GNOME Boxes

1. Create a Boxes VM from the generated ISO. Start with 4 GiB RAM and 2 CPUs as development settings.
2. Record ISO checksum and firmware mode. Confirm it reaches Plasma without asking for a login.
3. Open Konsole. Confirm the Starch banner appears. `whoami` should print `liveuser`, `echo $XDG_SESSION_TYPE` should print `wayland`, and `getent passwd liveuser` should end with `/usr/bin/fish`.
4. Run `sudo -n true`. Test network/DNS, audio, resizing and shutdown.
5. Log out and confirm no X11 desktop session appears. Check a noninteractive Fish command produces no banner.
6. If graphical startup fails, collect `journalctl -b -u sddm`, `systemctl --failed` and the live user's `.local/share/sddm/wayland-session.log` from a recovery TTY.

The live image has now booted under UEFI after manually selecting Arch Linux in Boxes. Installations reached apparent completion under both BIOS and UEFI, but neither installed virtual disk booted. No physical installation is authorized by these tests.

Recovery TTY login: use `liveuser` with an empty password, then sudo as needed. Copy relevant logs out before shutting down the live VM. SDDM autologin is configured for the first login only (`Relogin=false`); logging out may show the greeter.

When recording results, include the exact ISO/run, firmware, VM resources, whether login was automatic, actual session type, banner appearance, networking/DNS, audio, resize/clipboard behavior, logout and shutdown. Include any manual workaround so a partial pass is not mistaken for a clean boot.

## Validation and progress

```bash
python3 -m unittest discover -s tests/unit -v
shellcheck build.sh clean.sh scripts/build/*.sh scripts/validate/calamares-smoke.sh archiso/profile/airootfs/usr/local/bin/starch-install archiso/profile/airootfs/usr/local/lib/starch/setup-live-user
```

Before the first build: seven automated tests, Bash/Fish syntax checks, sudoers parsing and a Fastfetch preview passed. All 149 manifest entries resolved in local official Arch repository metadata. The build uses upstream-supported user namespaces. `scripts/validate/built-live.py` checks the generated account/shells, home ownership, desktop binaries, sudoers ownership/mode and build-hook removal. For `run-0zFWNPOp`, all 17 current unit tests, ShellCheck, generated live/installer filesystem validation, SHA-256 verification and BIOS/UEFI boot-catalog inspection passed. These checks did not catch the installed-system boot failure.

On 2026-09-06, both Fastfetch artwork copies were synchronized to the owner's stacked “Starch Linux” version. All seven unit tests and build preflight passed. Run `run-dee94II9` then completed, passed generated-filesystem validation and produced its recorded checksum. The owner subsequently reported that this ISO works great in a VM; detailed checklist results and firmware mode were not recorded.

Later on 2026-09-06, the saved package manifest added Firefox and Nautilus, the initial Plasma profile was set to Breeze Dark with Firefox, Nautilus and Konsole pinned, and future artifact output moved to `starch-out`. All eight source tests passed. Fresh run `run-j3tW8CJd` used the saved manifest, resolved 875 packages, passed generated-filesystem validation and checksum verification, and produced the previous live-only ISO, later removed during cleanup. Detailed VM results for that run were not recorded.

The top-level `fastfetch-text` is the owner's artwork source; refresh its byte-identical copy in `archiso/profile/airootfs/usr/share/starch/fastfetch-text` after editing it.

## Cleanup and inventory

```bash
./clean.sh --dry-run work
sudo ./clean.sh work
./scripts/collect-inventory.sh
```

Clean accepts only `work`, `cache`, `logs` or `inventory` beneath this project's build directory. Each name removes **all runs in that category**, not just the most recent run. ISO artifacts under `starch-out` are managed separately. Preserve build evidence before cleaning. Rootless work trees can contain subordinate-user-owned files; ordinary-user cleanup may fail, so use the documented sudo command when necessary. Inventory stays local under `build/inventory/`; inspect it before sharing. The installed-system package/service manifest still requires the owner's inventory review.

## Scope and provenance

The owner-provided [implementation handoff](docs/implementation-plan.md) records the long-term requirements. The current implementation adds the first Calamares online installer. It does not implement Help or freeze the daily-driver package/service list.

The vendored releng baseline is GPL-3.0-or-later; original comparison data, author list and license text are in [archiso notices](docs/third-party/archiso-90/README.md). Original Starch work has no selected public license. The user supplied the Fastfetch artwork; public redistribution provenance remains a release-review item. This development ISO is not a license-reviewed public release.

## Source map for the next contributor

| Path | Responsibility |
| --- | --- |
| `archiso/profile/packages.x86_64` | Live packages, including the owner's Fastfetch addition |
| `archiso/profile/profiledef.sh` | ISO metadata, boot modes and overlay ownership/permissions |
| `archiso/profile/pacman.conf` | Official repository selection; build injects cache path into snapshot only |
| `archiso/profile/airootfs/etc/sddm.conf.d/10-starch-live.conf` | Wayland, autologin and hidden X11 session directory |
| `archiso/profile/airootfs/etc/systemd/system/` | Graphical target, SDDM/network service links and competing-network masks |
| `archiso/profile/airootfs/etc/NetworkManager/conf.d/10-starch-live.conf` | NetworkManager backend and resolved DNS integration |
| `archiso/profile/airootfs/etc/pacman.d/hooks/90-starch-live-user.hook` | Build-time account setup trigger; removed by releng's final cleanup hook |
| `archiso/profile/airootfs/usr/local/lib/starch/setup-live-user` | Creates live account inside build root; never run on the host |
| `archiso/profile/airootfs/etc/sudoers.d/10-starch-live` | Live-only passwordless sudo |
| `fastfetch-text` | Owner's original text artwork |
| `archiso/profile/airootfs/etc/fastfetch/config.jsonc` | Banner position and displayed modules |
| `archiso/profile/airootfs/etc/fish/conf.d/10-starch-live.fish` | Interactive live-user Fastfetch startup |
| `archiso/profile/airootfs/usr/share/konsole/Starch Live.profile` | Fish command and wide terminal dimensions |
| `build.sh`, `scripts/build/paths.sh` | Preflight, snapshot, build and artifact paths |
| `scripts/validate/built-live.py`, `tests/unit/` | Generated-filesystem checks and source/tooling tests |
| `calamares/` | Installer sequence, module configuration, branding and official target repositories |
| `scripts/installer/` | Separate preflight, pacstrap, target configuration and validation jobs |
| `manifests/minimal-packages.txt` | Minimal Phase 3 installation package requests |
| `packages/calamares/`, `scripts/build/calamares*.sh` | Pinned source package, recorded patches and isolated build |
| `scripts/build/stage-installer.py` | Stages installer and allowlisted target defaults into each profile snapshot |
| `packages/starch-help/`, `packages/starch-config/` | Reserved for later packaged utilities/configuration |

## Installer maintenance and test handoff

Edit `calamares/`, `scripts/installer/`, the source profile or `manifests/minimal-packages.txt`, then run `./build.sh --build`. Do not edit `build/work/` or the extracted ISO to make a lasting fix: each build snapshots source and stages the custom modules afresh. `scripts/build/stage-installer.py` creates their `module.desc` and Python entry points and copies an explicit allowlist of desktop defaults into the target overlay. It intentionally excludes the live account, live sudoers, rescue services and installer launchers.

The execution sequence is maintained in `calamares/settings.conf`:

1. Preflight checks erase/no-swap selection, the selected disk (at least 21 GiB), live keyring presence, repository synchronization and package resolution. It rechecks mounted/busy state before returning. This does not pre-download or verify every package signature before erasure; those checks occur during pacstrap.
2. Calamares partitions and mounts only the selected target. The patched partition module publishes `starchTargetDisk` while constructing jobs, before preflight executes.
3. Bootstrap runs pacstrap with a fresh target keyring and the official-only configuration, then seeds desktop defaults **before user creation**.
4. Upstream modules configure machine ID, fstab, locale, keyboard, users and SDDM. Starch configuration sets identity, zram, initramfs, GRUB defaults and service enablement.
5. GRUB installation precedes target validation. The final unmount module also has emergency cleanup enabled. An interrupted installation is not rolled back; retain the logs and use a fresh erase attempt on the test disk.

`packages/calamares/` contains the pinned recipe and three patches: system pybind11 compatibility, erase-only/BIOS-GPT/selected-disk enforcement, and disabling existing-OS probing. Preserve those policies when updating upstream. `scripts/build/calamares.sh --ensure` reuses a package only when its recorded package-directory input hash and output checksums match. Use `./scripts/build/calamares.sh --build` to force a package rebuild after changing build helpers or other inputs outside that directory. The builder uses a copied resolver configuration with `arch-chroot -N -r`; removing that handling previously broke DNS. The local repository name must match `starch.db`. The hidden upstream launcher override belongs in `usr/local/share/applications`, not the package-owned `usr/share/applications` path.

The retained package/build root is under `build/calamares/`; `clean.sh` does not manage it. Preserve the successful ISO, checksum, package/source manifests and logs before cleanup. No physical installation or daily-driver rollout has been validated by this handoff.

Record the next VM test directly in this dev log using these fields:

| Test detail | Result to record |
| --- | --- |
| Image identity | Run ID and verified SHA-256 |
| VM | Firmware mode, RAM, CPUs, disk sizes and selected disk |
| Live launch | Autologin, Wayland, networking, installer opens |
| Installer | Selected locale/keyboard/timezone, completion or exact failing stage; omit passwords |
| Reboot with ISO detached | GRUB, LTS kernel, created account, Plasma Wayland |
| Installed behavior | Fish/Fastfetch, password-required sudo, network/DNS, audio, zram |
| Safety/failure cases | Unselected second disk unchanged, network loss before erase and during download, invalid package |
| Evidence | Saved logs, exact error text and any workaround |

For a live installer failure, open Konsole and read `sudo tail -n 100 /var/log/starch-installer.log` and `sudo tail -n 100 /root/.cache/calamares/session.log`. If the launcher itself fails before those logs exist, run `/usr/local/bin/starch-install` from Konsole and retain its terminal output. Copy logs out of the VM before shutting it down. A passing build or offscreen launch does not close the BIOS/UEFI installation, multi-disk or failure-recovery test gates.

## Known issues and limits

- Build components: archiso `90-1`, live kernel `7.2.3.arch1-3`, Plasma workspace `6.7.4-3`, SDDM `0.21.0-7`, Fastfetch `2.68.1-1`.
- The first mirror, `arch.mirror.marcusspencer.us:4443`, failed; pacman recovered using other mirrors. Official repository packages retain signature verification. The locally built Calamares package has a scoped unsigned-package exception in the temporary `[starch]` file repository; that repository is absent from the target. The live-image build still consumes the host's Arch mirror list, so mirror availability can differ on another host.
- Initramfs generation warned about missing firmware for some modules. SquashFS reported unrecognised POSIX ACL attributes. Both warnings are retained in the log; their effect on relevant hardware/access rules has not been assessed in a booted VM. Do not describe all hardware or ACL behavior as validated.
- Run `run-0zFWNPOp` contains the new Starch media label, boot-menu text, live `os-release`, hostname and console identity. Internal `archiso` implementation names remain where required and do not represent the distribution to users.
- GNOME Boxes identifies media through the host's libosinfo database. Starch is not currently registered there, so a correctly branded new ISO may still appear as “Operating System not found” until a Starch libosinfo definition is installed on the host or accepted upstream.
- Manually choosing Arch Linux in Boxes successfully produces a UEFI/Q35 VM and boots the Starch live ISO. This is a host configuration workaround, not evidence that the installed target boots.
- Earlier BIOS and UEFI installation attempts failed to reach the desktop. The owner confirms successful installation and boot on 2026-09-12; separate firmware-mode retests and exact root-cause attribution remain unrecorded.
- The live image still inherits releng's suspend/lid-ignore settings. Suspend policy must be revisited and tested before claiming the product's suspend requirement is met.
- Builds fetch current Arch metadata/packages; a new run is not promised to reproduce this image byte-for-byte. Exact versions are recorded for diagnosis.
- The profile archive captures the consumed profile, including generated local cache/repository paths. The separate installer source archive captures the build wrapper and installer sources as they stood at build time; its embedded README predates final result recording. Neither archive is a tagged whole-project release, corresponding source for every embedded package, or a completed license audit. This working-tree dev log is the current handoff.

## Locked product direction and deferred decisions

The target product is x86_64, Plasma Wayland with SDDM and Fish; root retains Bash. Future installed systems use `linux-lts`, GRUB, ext4, erase-disk-only online installation, official Arch repositories and zram. BIOS and UEFI are required. Do not silently add dual boot, manual partitioning, encryption, hibernation, Secure Boot, an X11 desktop, snapshots, an AUR helper or a Starch package repository.

The owner must approve the core-service manifest after inventory review. The current capture is partial: host service access was declined and the representative daily desktop has not been confirmed. Do not infer defaults from installed CachyOS packages. Optional applications, updater inclusion, final artwork/release provenance and release signing remain deferred. The Linux Update Utility stays a separate project; Starch Help has not been implemented.

Keep future progress and handoff changes in this dev log. Preserve the implementation plan and third-party records as reference material; do not overwrite the upstream comparison baseline or erase user changes while updating status.

## Installer references and review evidence

Configuration and API behavior were checked against the exact [Calamares 3.3.14 source](https://github.com/calamares/calamares/tree/v3.3.14), including its module schemas, partition job construction, users and bootloader modules. [Calamares partition documentation](https://calamares.io/docs/partitions/) describes the supported upstream modes; Starch restricts them. The pacstrap command flags follow the [Arch manual](https://man.archlinux.org/man/pacstrap.8.en). Source attribution and patch origins are recorded in [Calamares notices](docs/third-party/calamares-3.3.14/README.md).

Final source checks: 17 unit tests, all maintained shell scripts through ShellCheck, and 12 upstream module schema validations passed. The upstream partition schema omits the documented `defaultPartitionTableType` key; the validator checks its source-level implementation and validates its value explicitly as GPT. The tests cover branding identity, rejected busy/read-only/small disks, invalid target roots, malformed manifests, failed synchronization/commands, pipeline ordering and isolation of the target overlay. These are source checks, not evidence that a VM installed or rebooted successfully. The package build log is `build/logs/calamares-build.log` for the initial build; the latest ISO build log is `build/logs/run-0zFWNPOp.log`. The package recipe, patches, source archive and `build/calamares/repo/build-environment-packages.txt` retain the package build inputs and environment. The final launch log is `build/calamares/smoke.log`. The keyboard preview is disabled because optional `ckbcomp` is not included; layout selection and configuration remain available. Installed-system boot is owner-confirmed as of 2026-09-12; separate firmware coverage, multi-disk and interrupted-network testing remain outstanding.

Earlier output directories, including `run-1GPi07LS`, `run-83goEfQL` and `run-BNJuOaAb`, were explicitly cleared before the current build; historical logs under `build/logs/` remain. `run-0zFWNPOp` was the retained output at that historical checkpoint; the current output is listed at the top of this dev log. The first configured mirror failed and pacman recovered through another mirror. Initramfs missing-firmware warnings and SquashFS POSIX-ACL warnings remain recorded in its successful build log.
# starch-linux
