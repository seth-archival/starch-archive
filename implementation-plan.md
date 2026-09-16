# Starch Linux — Codex Implementation Plan

Status: implementation handoff  
Baseline date: 2026-09-06  
Primary objective: produce a complete, installable, preconfigured Arch Linux system that is reliable enough for the project owner to use as a daily operating system.

## 1. Purpose of this document

This document is the authoritative implementation handoff for the Starch Linux restart. The older project documents remain useful as product history, but this document resolves their contradictions and supersedes their implementation guidance.

Codex must not preserve or imitate the previous code architecture. Build a new, modular implementation. Do not invent product requirements when this document marks a decision as deferred; stop at the stated approval gate instead.

## 2. Product definition

Starch Linux is an easily installable, preconfigured Arch Linux distribution built with archiso. It is intended for:

- New Linux users who want a graphical installer and a complete desktop.
- Enthusiasts who want a ready-to-use Arch system.
- The project owner, whose successful daily use is the first major release criterion.

Starch is deliberately low-maintenance. It uses Arch repositories directly, avoids a Starch package repository, and relies on established Linux tools. Starch does not add an update-testing or package-staging layer on top of Arch.

## 3. Locked product decisions

### 3.1 Platform and desktop

- Architecture: x86_64 only. “x86 support” does not mean 32-bit i686 support.
- Desktop: KDE Plasma, replacing every older COSMIC requirement.
- Session: Plasma Wayland only.
- Display manager: SDDM.
- Live environment: boot directly into an automatically logged-in Plasma Wayland session.
- Live account: an internal account such as `liveuser`; its visible name is unimportant.
- Live account receives passwordless sudo only inside the live environment.
- Installed users choose their username, display name and password in Calamares.
- Fish is the default interactive and login shell for the live user and installed users.
- Bash remains installed. Root retains Bash for conventional recovery, and all system/build scripts use an explicit Bash shebang.

### 3.2 Kernel, boot and storage

- Installed kernel: Arch `linux-lts` only.
- Bootloader: GRUB.
- Firmware modes: UEFI and legacy BIOS are both supported.
- Installation layout: erase the entire selected disk only.
- Dual boot and install-alongside workflows are not supported.
- Filesystem: ext4.
- Encryption: not offered in the first release.
- Hibernation: not supported in the first release.
- Normal suspend-to-RAM is required.
- Swap partition: none by default.
- zram: enabled by default using the Arch `zram-generator` package and a small explicit configuration file.
- Secure Boot: not supported in the first release.

Automatic layouts:

| Firmware mode | Partition table and partitions |
| --- | --- |
| UEFI | GPT; 512 MiB FAT32 EFI System Partition mounted at `/boot/efi`; remaining usable space as ext4 `/` |
| Legacy BIOS | GPT; small unformatted `bios_grub` partition as required by GRUB; remaining usable space as ext4 `/` |

Calamares must show a conspicuous final warning that every partition on the selected disk will be destroyed. It must not expose install-alongside, partition replacement, encryption or unsupported layouts.

### 3.3 Installation model

- ISO construction: archiso, starting from a vendored copy of the upstream `releng` profile.
- Installer UI: Calamares.
- Installation type: online only.
- Calamares handles locale, keyboard, timezone, user creation, disk selection/partitioning, mounting and configuration.
- A narrowly scoped Starch `pacstrap` integration installs the current target packages from the official Arch repositories.
- Do not copy the live squashfs as the installed root filesystem.
- Internet connectivity and successful Arch repository synchronization are installer preconditions.
- If the network, mirrors, signatures or package transaction fail, stop cleanly, preserve a readable log and do not report success.
- The implementation may study the EndeavourOS online-installer architecture. Do not copy code until its exact source and license have been recorded.
- The timezone is selected or confirmed by the user in Calamares. Starch has no product-level default timezone.

### 3.4 Package sources and updates

- Use Arch repositories directly.
- Do not operate a Starch binary package repository for the first release.
- Enable Flatpak and configure Flathub.
- Do not preinstall applications from Flatpak in the base system.
- Starch-owned utilities and configuration packages are built into each ISO release.
- Installed copies of Starch-owned utilities do not receive a dedicated update channel. New versions appear only on later ISOs.
- This limitation is intentional and must be documented: an older installation can retain an outdated or broken Starch Help Utility.
- The Linux Update Utility is a separate standalone project. Do not merge its source or architecture into Starch Help Utility.
- If the Linux Update Utility is preinstalled, consume it as a separately built, license-cleared artifact; keep its source repository and release process independent.
- Starch does not stage, delay or test Arch updates before users receive them.
- A broken Arch update can result in a broken Starch system. Starch does not promise snapshots, rollback or an additional recovery layer.

### 3.5 Hardware policy

- Goal: best-effort support for x86_64 PCs using Intel, AMD or NVIDIA graphics.
- This is not a guarantee for every historical GPU generation.
- The live environment contains the broadly applicable open graphics stack so it can boot on Intel, AMD and NVIDIA through Mesa/Nouveau where supported.
- GPU detection uses PCI vendor IDs and kernel modalias information, not fragile parsing of human-readable `lspci` text.
- Intel and AMD systems use the appropriate Mesa, Vulkan and video-acceleration packages.
- A supported NVIDIA GPU receives the current official Arch packages appropriate for `linux-lts`, including NVIDIA userspace components.
- A hybrid Intel/AMD plus NVIDIA laptop receives PRIME render-offload support.
- NVIDIA devices unsupported by Arch’s current main NVIDIA driver fall back to Nouveau when viable; they are outside the guaranteed daily-driver matrix.
- Driver package names and compatibility must come from release-time Arch metadata or a small reviewed mapping, never from hard-coded package versions.
- CPU vendor detection installs `amd-ucode` or `intel-ucode` as appropriate.
- Include broad Arch firmware coverage and document any non-redistributable firmware exclusions.

### 3.6 Desktop applications already selected

- Web browser and PDF/image fallback viewer: Firefox.
- Video and music player: VLC.
- Terminal: Konsole.
- Graphical text editor: COSMIC Text Editor. This application choice does not restore the COSMIC desktop.
- Calculator: GNOME Calculator.
- Disk utility: GNOME Disks.
- File manager: Nautilus.
- Archive operations should work through Nautilus; include only the backend/integration packages actually required for those actions.
- Fish and htop remain requirements from the older product baseline.
- Do not add a dedicated PDF viewer, image viewer or archive-manager launcher unless later testing shows the chosen workflow is inadequate.
- The complete optional application list is intentionally deferred. Keep it in a data manifest so choices can change without altering installer or Help Utility code.

### 3.7 Icons and branding

- Use upstream/default application icons.
- Use Breeze as the desktop icon theme and fallback.
- Do not ship the previously reviewed custom third-party application icons.
- Do not recolor, trace or replace third-party product marks merely for theme consistency.
- Starch-owned applications may use original Starch artwork with recorded provenance.
- Generic category artwork may be original or taken from a clearly documented permissive source.
- Make the system recognizably Starch through original branding in `/etc/os-release`, GRUB, SDDM/live wallpaper, installer branding and fastfetch—not by modifying third-party application marks.

## 4. Explicit first-release non-goals

Codex must not quietly add any of the following:

- 32-bit i686 installation media.
- ARM support.
- X11 Plasma session.
- Secure Boot.
- Full-disk encryption.
- Hibernation.
- Dual boot, Windows coexistence or install-alongside partitioning.
- Manual partitioning in the newcomer installation flow.
- Btrfs, snapshots or automatic rollback.
- Offline installation.
- A Starch package repository or staged Arch mirror.
- AUR helper installation by default.
- CachyOS packages or repositories enabled by default.
- A custom application icon theme.
- A monolithic installer script or monolithic Help Utility class.

## 5. Starch Help Utility

### 5.1 Role

Starch Help Utility is a small, local companion application. It is not the updater and is not a general package manager.

First-release functions:

- Open automatically once at the installed user’s first Plasma login.
- Remain available in the application launcher afterward.
- Present a concise Getting Started guide.
- Display useful system information.
- Present a curated list of applications the project owner uses, with descriptions and controlled installation actions.
- Present an Advanced page describing the optional CachyOS repository path.

The earlier “Gaming,” “Development” and “Content Creation” bundle design is superseded. Use a curated application list rather than fixed bundles. Categories may still organize the list visually.

### 5.2 Technical architecture

Use an architecture similar in spirit to the Linux Update Utility while keeping this project independent:

- Qt 6 Widgets GUI.
- C++17 unless the chosen Arch Qt toolchain requires a later standard for a concrete reason.
- CMake with automatic Qt MOC handling.
- `QProcess`-based execution and captured output.
- Separate GUI, catalog, command construction, process execution and system-information components.
- No package-manager commands embedded throughout widget event handlers.
- No general-purpose “execute arbitrary shell text” API.
- No root GUI process.
- Privileged actions use a narrow, visible elevation path and an allowlisted command/argument model.
- Every command is shown or clearly described before authorization.
- Application catalog lives in versioned JSON or TOML data with a schema and validation tests.
- Catalog entries identify source type (`pacman`, `flatpak`, or informational link), package/application ID and description.
- Detect whether an application is already installed before offering installation.
- The one-time launch uses an XDG autostart entry plus a per-user completion marker. Failure to create the marker must not cause an endless launch loop.

Recommended component boundaries:

```text
starch-help/
├── CMakeLists.txt
├── src/
│   ├── app/
│   ├── ui/
│   ├── catalog/
│   ├── install/
│   ├── process/
│   ├── systeminfo/
│   └── firstrun/
├── data/
│   ├── applications.json
│   └── getting-started/
├── resources/
└── tests/
```

### 5.3 CachyOS advanced page

This requirement must not be lost during implementation.

The page must:

- State that CachyOS repositories are third-party and are not enabled or supported by Starch.
- Warn that enabling them changes the direct-Arch package baseline and can replace system packages.
- Link to the official CachyOS repository-addition project or current official instructions.
- Require deliberate user action; never run during installation, first boot or ordinary Help Utility startup.
- Avoid downloading and executing changing remote code as root.
- Prefer opening current upstream instructions over shipping a stale automation script.

If a future release adds a one-click action, it requires a separate security and license review. The official CachyOS repository-addition script is GPL-licensed, but that fact alone does not grant rights to redistribute every package served by CachyOS or authorize Starch to consume their bandwidth as an integrated repository.

## 6. Repository and build architecture

The build must be movable between machines. It must not depend on `/home/seth`, the current working directory being a particular personal folder, or state left behind by a previous build.

Recommended top-level layout:

```text
starch-linux/
├── README.md
├── build.sh
├── clean.sh
├── docs/
│   ├── architecture.md
│   ├── decisions.md
│   ├── licensing.md
│   ├── testing.md
│   └── release-checklist.md
├── archiso/
│   └── profile/
│       ├── profiledef.sh
│       ├── packages.x86_64
│       ├── pacman.conf
│       └── airootfs/
├── calamares/
│   ├── settings.conf
│   ├── modules/
│   ├── branding/
│   └── scripts/
├── manifests/
│   ├── live-packages.txt
│   ├── base-packages.txt
│   ├── desktop-packages.txt
│   ├── hardware-packages.txt
│   └── applications.json
├── packages/
│   ├── starch-config/
│   └── starch-help/
├── scripts/
│   ├── build/
│   ├── validate/
│   ├── hardware/
│   └── installer/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── vm/
└── build/                 # ignored generated output
```

Architectural rules:

- Vendor a known upstream `releng` profile into `archiso/profile`; `releng` is a profile, not a command.
- Record the upstream archiso version/commit used as the profile baseline.
- Keep local changes reviewable rather than periodically copying a fresh profile over the project.
- Build from repository-relative paths.
- `build.sh` validates required tools, privileges, profile structure, free space and output paths before invoking `mkarchiso`.
- Generated work, package cache, logs and ISO output stay under `build/` unless an explicit output path is supplied.
- Cleaning scripts may delete only validated generated subdirectories. Never use broad unresolved paths, `$HOME`, `~`, `/`, or workspace-root recursive deletion.
- Prefer a documented clean Arch VM as the reference builder. An optional privileged container workflow may be added only after the normal Arch-host build is reliable.
- Record the archiso, Calamares, kernel and package-manifest versions in every build report.
- Do not commit ISO files, package caches, chroot work trees or secrets.

## 7. Package and service inventory gate

The precise core-service manifest was intentionally not invented during planning. Before freezing `desktop-packages.txt` and `base-packages.txt`, Codex must collect the relevant package/service state from the project owner’s daily-use Arch/CachyOS desktop, then optionally the laptop.

Review at least:

- PipeWire, PipeWire Pulse compatibility and WirePlumber.
- NetworkManager and Plasma integration.
- BlueZ and Bluedevil.
- CUPS, filters and Plasma printer management.
- SANE, sane-airscan, IPP-over-USB and discovery services.
- SDDM.
- CPU microcode.
- fwupd.
- Laptop power-profile service.
- Firewall state.
- zram configuration.

Classify every discovered component as:

1. Standard Arch/Plasma requirement.
2. Useful Starch default.
3. CachyOS-specific behavior that must not be copied automatically.
4. Personal-machine-only customization.

Present the resulting manifest/diff to the owner for one approval before freezing it. This gate does not block repository scaffolding, the releng proof build or VM boot work.

## 8. Licensing and provenance policy

The primary concern is lawful redistribution of third-party components. Choosing a public license for original Starch code is optional and may be deferred.

Default ownership policy:

- Original human-authored Starch code and artwork remain copyrighted by their respective authors.
- In the absence of a public license, original Starch work is all rights reserved.
- Do not claim ownership of third-party or borrowed material.
- AI-assisted output must receive meaningful human review and modification; do not make unsupported claims about copyrightability of purely AI-generated material.

Mandatory rules for Codex:

- Record source URL, version/commit, author/rightsholder and license before copying any third-party code, script, artwork or configuration of meaningful originality.
- Preserve copyright notices, license files and SPDX identifiers.
- Do not use code or artwork with a missing, ambiguous or incompatible license.
- Keep adapted third-party components separated and identifiable.
- If adapting GPL code, satisfy the applicable source and notice obligations for that component and any derivative work.
- Do not assume an Arch package’s availability means its contents can be repackaged freely.
- Prefer packages downloaded by the user directly from official Arch repositories during installation.
- Review every package actually embedded in the live ISO, especially proprietary firmware and graphics components.
- Keep official third-party application icons supplied by their packages. Do not distribute unofficial logo derivatives.
- Respect the Arch Linux trademark policy. Describe Starch truthfully as based on or derived from Arch Linux without implying endorsement.
- Stop and flag uncertain redistribution or trademark status instead of guessing.

Required release outputs:

- Exact live-ISO package/version manifest.
- Exact installed-system package manifest used by pacstrap.
- Third-party notices and source/provenance record for copied project files.
- List of non-free or custom-license components and the reviewed redistribution basis.
- SHA-256 checksum for the ISO.
- A source archive or public source location for components whose licenses require corresponding source.

Do not mark the release license-clean merely because an automated scanner found license strings. Human review is required for exceptions and proprietary components.

## 9. Installation data flow and boundaries

Keep installer responsibilities explicit:

1. Live session establishes networking through NetworkManager.
2. Calamares collects locale, keyboard, timezone, user and selected target disk.
3. Preflight verifies online access, Arch keyring health, mirror availability, target-disk validity and adequate space.
4. Partition module creates only the supported UEFI or BIOS erase-disk layout.
5. Mount module mounts the target consistently.
6. Pacstrap integration installs packages from immutable manifest inputs plus hardware selections.
7. Configuration modules generate fstab, locale, hostname, users, Fish login shell, initramfs and service enablement.
8. Hardware module applies CPU microcode and GPU package selection.
9. GRUB module installs for the detected firmware mode and generates configuration.
10. Starch local packages are installed from reviewed artifacts embedded in the ISO.
11. Validation runs inside the target: package database, kernel/initramfs, GRUB files, user shell, required services and filesystem mounts.
12. Calamares reports success only after validation passes and writes a supportable installation log.

No single shell script may implement all twelve stages. Scripts accept explicit inputs, validate them, produce structured/logged output and fail nonzero on error.

## 10. Phased implementation roadmap

### Phase 0 — Repository foundation and decision snapshot

Deliverables:

- New repository structure.
- This plan copied into `docs/implementation-plan.md`.
- `docs/decisions.md` containing locked decisions and non-goals.
- Safe build/clean script skeletons.
- Upstream-version record for archiso releng and Calamares.
- Third-party provenance ledger template.
- Package/service inventory collection script.

Exit gate:

- A reviewer can distinguish source files, third-party files and generated output.
- Scripts contain no personal absolute paths.
- No implementation from the old project has been copied accidentally.

### Phase 1 — Reproducible releng-based live ISO

Deliverables:

- Vendored releng profile builds using one documented command.
- Stock/minimal Starch-labeled ISO boots in QEMU under UEFI and legacy BIOS.
- Build produces logs, package manifest and SHA-256 checksum.
- Validation catches missing profile files and unsafe output paths.

Exit gate:

- A fresh clean Arch VM can clone the repository and reproduce a bootable ISO using documented prerequisites.
- Re-running the build does not require manual cleanup of unknown host paths.

### Phase 2 — Plasma live desktop

Deliverables:

- Plasma Wayland live session.
- SDDM automatic live login.
- NetworkManager UI and functioning wired/Wi-Fi networking.
- Fish default for live user; Bash root/recovery shell.
- Original Starch identity, wallpaper/branding and fastfetch configuration.
- Calamares launches from the desktop but need not install successfully yet.

Exit gate:

- Live session boots without manual login in UEFI and BIOS VMs.
- Networking can be established before installer launch.
- No X11 session appears in the session selector.

### Phase 3 — Minimal online installation

Deliverables:

- Calamares erase-disk layouts for UEFI and BIOS.
- Online preflight and mirror/keyring validation.
- Small pacstrap integration installing a minimal `linux-lts` Plasma system.
- User creation, Fish shell, fstab, initramfs and GRUB configuration.
- Clear failure logs and no false success.

Exit gate:

- Fresh UEFI and BIOS VMs install, reboot from disk and reach the created user’s Plasma Wayland session.
- Network disconnection and package-download failure produce controlled installer failure.
- The installer never modifies an unselected disk in multi-disk VM tests.

### Phase 4 — Hardware and core daily-driver services

Deliverables:

- Approved package/service manifest from the inventory gate.
- zram configuration.
- CPU microcode selection.
- Intel, AMD, NVIDIA and hybrid-GPU decision logic.
- Audio, Bluetooth, printing, scanning, firmware and power-management services.
- Live fallback graphics boot option if required by physical testing.

Exit gate:

- Hardware-detection unit tests cover mocked Intel, AMD, NVIDIA, hybrid and unknown devices.
- Physical daily-driver candidates pass graphics acceleration, audio, networking and suspend/resume tests.

### Phase 5 — Complete desktop application profile

Deliverables:

- Selected default applications and archive integration.
- Flatpak installed and Flathub configured without preinstalled Flatpaks.
- Default MIME associations matching the selected browser/media/file workflows.
- Fonts, codecs and everyday desktop integration from the approved manifest.
- Linux Update Utility integrated only as an external standalone artifact if approved and license-cleared.

Exit gate:

- Firefox opens web content, PDFs and common image formats as intended.
- VLC handles common audio/video formats.
- Nautilus supports the required archive operations.
- Flatpak installation from Flathub works after first boot.

### Phase 6 — Starch Help Utility

Deliverables:

- Modular Qt application and tests.
- Getting Started, System Information, Recommended Applications and Advanced pages.
- Data-driven application catalog.
- Narrow pacman/Flatpak install execution with visible output and authorization.
- One-time first-login startup.
- CachyOS third-party warning and upstream link.

Exit gate:

- No UI class contains raw package installation scripts.
- Invalid catalog entries are rejected before release.
- Cancelled or failed privilege elevation is handled safely.
- CachyOS repositories remain untouched unless the user independently follows upstream instructions.

### Phase 7 — Compliance, hardening and release tooling

Deliverables:

- Package/license manifests and third-party notices.
- Static script checks and unit/integration test runner.
- ISO checksum and release metadata.
- Installation-log privacy review.
- User documentation covering online-only installation, destructive disk erase and unsupported features.
- Release checklist with explicit pass/fail results.

Exit gate:

- No unidentified copied files.
- No failed required test.
- No undocumented non-free component.
- A clean machine can follow the build and installation documentation.

### Phase 8 — Daily-driver pilot

Deliverables:

- Installation on a noncritical physical test disk first.
- Daily use on the project owner’s representative desktop/laptop hardware.
- Issue log categorized as release blocker, hardware limitation or deferred enhancement.
- A release candidate ISO rebuilt from a clean environment after blocker fixes.

Exit gate for first daily-driver release:

- The project owner can install, boot, update, browse, play media, manage files, use Flatpak, suspend/resume and complete ordinary work reliably.
- Known hardware limitations and Arch rolling-release risks are documented honestly.

## 11. Test matrix

### Automated and VM tests

- Static validation of every manifest and Calamares configuration file.
- ShellCheck or equivalent for maintained shell scripts.
- Unit tests for hardware detection, command construction and Help Utility catalog parsing.
- QEMU UEFI boot and install.
- QEMU legacy BIOS boot and install.
- Virtio and emulated SATA/NVMe disk targets.
- Single-disk and multi-disk destructive-install safety tests.
- Network unavailable before installer start.
- Network interruption during pacstrap.
- Invalid/missing package and signature failure.
- Low disk space.
- Non-ASCII username/display name where Calamares permits it.
- First-login Help Utility launch and second-login non-launch.

### Physical tests

At minimum, use the project owner’s available AMD desktop and AMD laptop. Add access to Intel and NVIDIA systems before claiming broad tested support.

For each system record:

- CPU, GPU(s), storage controller, Wi-Fi, Bluetooth and firmware mode.
- Live boot result.
- Installation result and duration.
- GRUB boot.
- Correct graphics driver and hardware acceleration.
- Display arrangement and scaling.
- Audio input/output.
- Wired and Wi-Fi networking.
- Bluetooth pairing.
- Suspend/resume.
- Printing/scanning when hardware is available.
- Full `pacman -Syu` and Flatpak update.
- Relevant logs and any manual intervention.

Never convert “not tested” into “supported.” Use “best effort” for configurations outside the recorded matrix.

## 12. Release policy

- Releases are produced when useful; no fixed cadence is promised.
- Use an unambiguous date-based ISO version such as `YYYY.MM.DD` plus an optional revision.
- Every ISO is built from a tagged or otherwise immutable source revision in a clean reference environment.
- Publish the ISO, SHA-256 checksum, package manifests, known issues, source/provenance information required by licenses and concise installation warnings.
- Cryptographic signing may be added once the owner has a safely managed release key; do not fabricate or commit keys.
- A newer ISO does not upgrade or reinstall existing Starch-owned utilities on older systems.

## 13. Known risks accepted by the product owner

- Direct Arch rolling updates can break an installed system.
- Starch does not provide rollback or staged updates.
- The online installer depends on live network, mirrors, keys and current package metadata.
- A custom Calamares pacstrap integration creates some maintenance burden despite the low-maintenance goal.
- Wayland-only operation narrows compatibility with some older graphics hardware and applications.
- Older NVIDIA hardware may receive only Nouveau support.
- Starch Help Utility may become stale on old installations because it has no update channel.
- Package names and recommended applications can change after an ISO is released.
- Enabling CachyOS repositories moves the system outside Starch’s supported baseline.

These are documented constraints, not defects to hide through broad exception handling or unsupported promises.

## 14. Codex working rules

Codex must:

- Implement one phase at a time and report the exit-gate evidence.
- Start with inspection and scaffolding, not application code.
- Keep generated output outside source directories.
- Prefer small focused scripts/modules with explicit inputs and tests.
- Avoid global mutable state shared across installer stages.
- Never couple Help Utility internals to Calamares or the ISO builder.
- Never couple Starch to the Linux Update Utility source tree.
- Preserve user changes and avoid destructive cleanup outside validated build directories.
- Treat package manifests and application catalogs as data, not duplicated source-code lists.
- Pin or record third-party source revisions and licenses.
- Ask before changing a locked product decision.
- Ask at an explicit approval gate instead of inventing a deferred preference.
- Do not begin the daily-driver pilot until VM destructive-disk safety tests pass.

## 15. Deferred choices and approval gates

The following do not block Phase 0 or Phase 1:

- Exact core-service package list: resolve through the owner-system inventory gate.
- Exact optional/recommended application catalog: owner will select applications later.
- Whether original Starch code receives a public license: optional; no license means no public redistribution permission for original Starch work.
- Whether the separate Linux Update Utility is preinstalled or merely recommended: confirm before Phase 5 freeze.
- Final wallpaper, logo and other original visual assets: placeholders may be used only inside development builds and must have recorded provenance.
- Formal minimum supported GPU generations: derive from physical testing and current Arch driver support before release claims.
- Release signing: deferred until a real key-management process exists.

## 16. Immediate next action for Codex

Begin Phase 0 only:

1. Create the repository skeleton.
2. Add decision, architecture, licensing and testing documents derived from this plan.
3. Add a safe package/service inventory collector.
4. Determine why `mkarchiso`/releng failed on the intended build system using the exact error output; do not work around an unknown failure blindly.
5. Record the installed archiso version and compare its releng profile with the vendored baseline.
6. Present the proposed Phase 1 file tree and commands before performing the first privileged ISO build.

Do not start Help Utility implementation, custom Calamares code or broad package selection during Phase 0.

## 17. Primary upstream references

- Archiso and `mkarchiso`: https://man.archlinux.org/man/extra/archiso/mkarchiso.1.en
- Calamares partitioning: https://calamares.io/docs/partitions/
- EndeavourOS online-installer architecture: https://endeavouros-team.github.io/EndeavourOS-Development/
- Arch trademark policy: https://terms.archlinux.org/docs/trademark-policy/
- CachyOS repository-addition project: https://github.com/CachyOS/cachyos-repo-add-script
- Mozilla trademark guidelines: https://www.mozilla.org/en-US/foundation/trademarks/policy/
- Microsoft trademark guidelines: https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks
- Simple Icons legal disclaimer: https://github.com/simple-icons/simple-icons/blob/develop/DISCLAIMER.md

