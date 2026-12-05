# 09: Create the pfSense VM

## Goal
A pfSense CE 2.7.2 VM installed with three network adapters.

## Prerequisites
- pfSense CE **offline installer** ISO (not the netinstall image)
- Host has hardware virtualisation available to VirtualBox (see [task 13](13-troubleshooting-hypervisor-stalls.md) if the VM stalls)

## VM settings

| Setting | Value |
|---------|-------|
| Type / Version | BSD / FreeBSD (64-bit) |
| RAM | 2 GB |
| Disk | 16 GB |
| EFI | **Off** |
| Adapter 1 | Host-only (lab LAN) |
| Adapter 2 | Bridged (WAN) |
| Adapter 3 | Internal Network `attacker-net` (enabled in [task 14](14-kali-attacker-segment.md)) |

The console's interface assignment follows adapter order (`em0`, `em1`, `em2`). Confirm each interface's MAC against the VirtualBox adapter MAC when assigning.

## Steps

1. Attach the ISO and boot.
2. Accept defaults through the installer: **Install**, keymap, **Auto (ZFS)** or **Auto (UFS)**, whole disk.
3. When asked, reboot and eject the ISO.

<img width="763" height="428" alt="Screenshot 2026-10-25 164026" src="https://github.com/user-attachments/assets/6a8fba68-61d9-42b4-ab0d-fb98e2236612" />


## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| "This CPU doesn't support long mode" | VM type set to 32-bit | Change type to FreeBSD (64-bit) |
| "Cannot connect to installer daemon" | Online installer can't reach the network | Use the offline CE ISO |
| Won't boot after install | EFI enabled | Turn EFI off |
| Restart dialog during install | Normal | Complete the reboot, then remove the ISO from the boot order |

## Verify
The pfSense console menu appears with interface assignments listed.
