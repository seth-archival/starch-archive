# Preliminary host inventory review

Captured 2026-09-05 under ignored `build/inventory/`; this host is not yet confirmed as the representative daily-use desktop. No manifest is frozen.

| Observed component | Proposed classification | Follow-up |
| --- | --- | --- |
| PipeWire, pipewire-audio, pipewire-pulse, WirePlumber | Standard Arch/Plasma requirement | Verify running user services |
| NetworkManager and Qt integration | Standard Arch/Plasma requirement | Verify Plasma network applet and active service |
| BlueZ and Bluedevil | Useful Starch default | Verify Bluetooth service/hardware |
| Avahi | Useful Starch default | Review printing/scanning discovery need |
| libcups only | Dependency; not a complete printing setup | Inventory CUPS server, filters and UI on daily desktop |
| amd-ucode | Useful Starch default selected by hardware | Do not copy AMD selection to Intel machines |
| nftables | Useful Starch default candidate | Installed package does not prove active firewall policy |
| zram-generator | Useful Starch default; product requirement | Review explicit configuration independently |
| CachyOS keyring and mirrorlists | CachyOS-specific | Do not copy into Starch baseline |
| qemu-audio-pipewire | Personal-machine-only build/test tooling | Exclude from desktop defaults unless separately justified |

SDDM, SANE/sane-airscan, IPP-over-USB, fwupd and laptop power-profile packages were not found in the targeted inventory search. Their absence here does not remove product requirements or select a replacement.

System and user service queries failed in this environment; see captured stderr/status files. Service activation and effective firewall state remain unknown. Complete inventory on the representative desktop, classify the remaining relevant dependencies, and present one concrete package/service diff for owner approval before freezing manifests.

A request to repeat the collector outside the sandbox was declined. No host service state has been inferred from the partial capture.
