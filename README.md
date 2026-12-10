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

## Attack Simulation & Detection Results
To validate the layered defense architecture (**pfSense** at Layer 3/4 → **SafeLine WAF** at Layer 7 → **Wazuh 4.14** SIEM on DigitalOcean), four controlled attack scenarios were executed from an isolated **Kali Linux** attacker node (`10.20.20.100`) on the `em2` segment.

### Summary Matrix

| Attack Scenario | Tool / Vector | Perimeter Control | Action Taken | Wazuh Rule ID(s) | Severity | MITRE ATT&CK |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. SYN Flood** | `hping3` (TCP SYN burst on port `8080`) | **pfSense Firewall** (`em2` interface) | Dropped at network boundary | `100300` → `100301` | Level 5 → **Level 10** | `T1046` (Network Service Discovery) |
| **2. SQL Injection** | `curl` (`UNION SELECT` payload to `/vulnerabilities/sqli/`) | **SafeLine WAF** (Reverse Proxy) | Blocked (`HTTP 403 Forbidden`) | `100201` | Level 5 | `T1190` (Exploit Public-Facing Application) |
| **3. Cross-Site Scripting (XSS)** | `curl` (`<script>` payload to `/vulnerabilities/xss_r/`) | **SafeLine WAF** (Reverse Proxy) | Blocked (`HTTP 403 Forbidden`) | `100201` | Level 5 | `T1190` (Exploit Public-Facing Application) |
| **4. HTTP Flood** | `curl` loop (35 rapid requests to `10.20.20.1`) | **SafeLine WAF** (Rate Limiting / Anti-Bot) | Blocked (`HTTP 403` / Throttled) | `100201` (Burst: `100204`) | Level 5 (Burst: **Level 10**) | `T1595` (Active Scanning) |

---

### Scenario Breakdown & Telemetry Proof

#### 1. Layer-3/4 SYN Flood (`pfSense` → `Wazuh`)
* **Simulation:** Fired a rapid burst of TCP SYN packets from `10.20.20.100` toward non-HTTP port `8080` (`sudo hping3 -S -p 8080 -i u100000 -c 15 10.20.20.1`).
* **Defense Behavior:** Because only HTTP/HTTPS (`80`/`443`) is NAT-forwarded to SafeLine WAF, pfSense dropped the unauthorized packets on `em2` and forwarded the CSV `filterlog` events via syslog to `ubuntu-waf`.
* **Wazuh Detection:** Individual drops triggered **Rule `100300`** (*pfSense blocked traffic on the ATTACKER interface*), and exceeding 8 blocks within 10 seconds escalated to **Rule `100301`** (*Level 10 — Possible SYN flood or port scan*), while baseline DNS (`100303`) and local broadcast noise (`100302`) remained suppressed at `level="0"`.

#### 2. SQL Injection (`SafeLine WAF` → `Wazuh`)
* **Simulation:** Sent a URL-encoded `UNION SELECT` credential-dump probe against DVWA (`http://10.20.20`).
* **Defense Behavior:** pfSense passed TCP port `80` to SafeLine WAF (`192.168.56.10`), which intercepted the payload at Layer 7 (`rule_id: m_sqli`, `risk_level: 3`) and returned `HTTP/1.1 403 Forbidden` before the request reached DVWA.
* **Wazuh Detection:** SafeLine's JSON log exporter wrote the event to `/var/log/safeline/events.log`, triggering **Rule `100201`** (*SafeLine blocked `$(url_path)` from `10.20.20.100`*).

#### 3. Reflected Cross-Site Scripting / XSS (`SafeLine WAF` → `Wazuh`)
* **Simulation:** Injected a `<script>alert('XSS_TEST')</script>` payload into DVWA's reflected XSS endpoint (`/vulnerabilities/xss_r/`).
* **Defense Behavior:** SafeLine's semantic analysis engine flagged the script injection (`rule_id: m_xss`) and blocked the request at the proxy edge.
* **Wazuh Detection:** Logged as a verified Layer-7 block under **Rule `100201`** (`MITRE T1190`), capturing the attacker IP (`10.20.20.100`) and targeted URI path for SOC triage.

#### 4. Layer-7 HTTP Flood (`SafeLine WAF` → `Wazuh`)
* **Simulation:** Executed a rapid 35-request HTTP flood loop (`for i in {1..35}; do curl -s -o /dev/null "http://10.20.20' OR 1=1--"; done`) to simulate automated application-layer exhaustion and probing.
* **Defense Behavior:** SafeLine WAF intercepted and blocked the incoming flood requests at the reverse proxy, preventing backend resource exhaustion on DVWA.
* **Wazuh Detection:** Each blocked request generated **Rule `100201`** telemetry 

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
