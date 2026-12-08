# Hybrid-Network-Security-and-Detection-Lab
A segmented hybrid security lab simulating external Kali Linux attacks against a vulnerable web app (DVWA) protected by a SafeLine WAF and pfSense firewall. Integrated Wazuh as a cloud-hosted SIEM to centralize log collection, write custom detection rules, and correlate cross-layer attack activity into actionable alerts.

> **Warning:** DVWA is intentionally vulnerable. Never expose it to the internet outside a controlled, firewalled lab. All credentials, hostnames and addresses in these notes are placeholders or lab-only defaults.

## Target traffic path

```
Kali (10.20.20.0/24) --> pfSense (ATTACKER if) --> pfSense (LAN if) --> SafeLine WAF :80 --> DVWA :4280 (blocked from direct access)
```

## Tasks

| # | Task | File |
|---|------|------|
| 01 | Ubuntu Server VM preparation | [01-ubuntu-vm-prep.md](01-ubuntu-vm-prep.md) |
| 02 | Docker Engine and Compose install | [02-docker-install.md](02-docker-install.md) |
| 03 | Deploy DVWA | [03-dvwa-deploy.md](03-dvwa-deploy.md) |
| 04 | Install SafeLine WAF | [04-safeline-install.md](04-safeline-install.md) |
| 05 | Map the DVWA site in SafeLine | [05-safeline-site-mapping.md](05-safeline-site-mapping.md) |
| 06 | Lock down direct DVWA access | [06-dvwa-port-lockdown.md](06-dvwa-port-lockdown.md) |
| 07 | Phase 1 smoke test | [07-phase1-smoke-test.md](07-phase1-smoke-test.md) |
| 08 | Kali baseline attacks (pre-segmentation) | [08-kali-baseline-attacks.md](08-kali-baseline-attacks.md) |
| 09 | Create the pfSense VM | [09-pfsense-vm.md](09-pfsense-vm.md) |
| 10 | pfSense initial configuration | [10-pfsense-initial-config.md](10-pfsense-initial-config.md) |
| 11 | Move Ubuntu behind pfSense | [11-ubuntu-behind-pfsense.md](11-ubuntu-behind-pfsense.md) |
| 12 | WAN port forward to the WAF | [12-wan-port-forward.md](12-wan-port-forward.md) |
| 13 | Kali attacker network segment | [13-kali-attacker-segment.md](13-kali-attacker-segment.md) |
| 14 | Suricata Deployment | [14-suricata-ids.md](14-suricata-ids.md) |
| 15 | Wazuh Deployment | [15-wazuh-deployment.md](15-wazuh-deployment.md) |

## Boot order

1. pfSense
2. Ubuntu (SafeLine + DVWA)
3. Kali

If Kali reports "no route to host", check that pfSense is running first.

## Environment

| Item | Value |
|------|-------|
| Hypervisor | VirtualBox on Windows 11 Pro |
| Ubuntu VM | Ubuntu Server 26.04 (`resolute`) |
| Firewall | pfSense CE 2.7.2 |
| Attacker | Kali Linux |
| WAF | SafeLine (Community/Personal edition) |

## Conventions

- `<VM-IP>`: the Ubuntu VM's current IP address.
- Files are edited over SSH with `nano`. Pasting multi-line commands into the VirtualBox console mangles `$` and line breaks, so use SSH.



## Troubleshooting
### Symptom
Guests freeze or stall for seconds at a time. The VirtualBox status bar shows a green turtle, and `VBox.log` contains "Snail execution mode" (NEM mode).

### Cause
Windows 11 Pro 25H2 runs Virtualization-Based Security (VBS) with the Hyper-V hypervisor active. VirtualBox falls back to the slow Windows Hypervisor Platform path.

### Fix

1. Open **gpedit.msc**: Computer Configuration > Administrative Templates > System > Device Guard > **Turn On Virtualization Based Security** and set it to **Disabled** (explicitly, not "Not Configured"). Without this, VBS re-enables itself.
2. In an **Administrator** command prompt:

```bat
bcdedit /set hypervisorlaunchtype off
bcdedit /set vsmlaunchtype off
```

3. **Restart** (not Shut down, because Fast Startup keeps the old state).

### Verify

```bat
systeminfo | findstr /i hypervisor
```

It should no longer report a hypervisor in use. Start a VM and confirm that the turtle icon is gone and `VBox.log` has no "Snail" line.

### Notes
- Disabling Hyper-V affects WSL2, Docker Desktop and Windows Sandbox on the host. Revert with `bcdedit /set hypervisorlaunchtype auto` if you need them.
- This was needed even though the host Windows was non-activated, so activation state is not the cause.
