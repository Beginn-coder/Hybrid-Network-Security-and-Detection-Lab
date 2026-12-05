# 13: Troubleshooting: VirtualBox Guest Stalls on Windows 11

## Symptom
Guests freeze or stall for seconds at a time. The VirtualBox status bar shows a green turtle, and `VBox.log` contains "Snail execution mode" (NEM mode).

## Cause
Windows 11 Pro 25H2 runs Virtualization-Based Security (VBS) with the Hyper-V hypervisor active. VirtualBox falls back to the slow Windows Hypervisor Platform path.

## Fix

1. Open **gpedit.msc**: Computer Configuration > Administrative Templates > System > Device Guard > **Turn On Virtualization Based Security** and set it to **Disabled** (explicitly, not "Not Configured"). Without this, VBS re-enables itself.
2. In an **Administrator** command prompt:

```bat
bcdedit /set hypervisorlaunchtype off
bcdedit /set vsmlaunchtype off
```

3. **Restart** (not Shut down, because Fast Startup keeps the old state).

## Verify

```bat
systeminfo | findstr /i hypervisor
```

It should no longer report a hypervisor in use. Start a VM and confirm that the turtle icon is gone and `VBox.log` has no "Snail" line.

## Notes
- Disabling Hyper-V affects WSL2, Docker Desktop and Windows Sandbox on the host. Revert with `bcdedit /set hypervisorlaunchtype auto` if you need them.
- This was needed even though the host Windows was non-activated, so activation state is not the cause.
