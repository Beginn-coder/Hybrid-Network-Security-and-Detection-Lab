# Hybrid-Network-Security-and-Detection-Lab
A segmented hybrid security lab simulating external Kali Linux attacks against a vulnerable web app (DVWA) protected by a SafeLine WAF and pfSense firewall. Integrated Security Onion for full packet capture, IDS/NSM monitoring, and log analysis to detect, analyze, and mitigate OWASP Top 10 threats across network layers.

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
| 13 | Troubleshooting: hypervisor stalls | [13-troubleshooting-hypervisor-stalls.md](13-troubleshooting-hypervisor-stalls.md) |
| 14 | Kali attacker network segment | [14-kali-attacker-segment.md](14-kali-attacker-segment.md) |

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
