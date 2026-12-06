# 13: Kali Attacker Network Segment

## Goal
Kali lives on its own isolated segment (`10.20.20.0/24`) behind pfSense. Its only route to the target is through the firewall, then the WAF.

## Prerequisites
- Tasks 09 to 12 complete, pfSense and Ubuntu running

## Steps

### 1. VirtualBox
- pfSense adapter 3: **Internal Network**, name `attacker-net`
- Kali: a single adapter on **Internal Network** `attacker-net` (remove NAT or bridged adapters, or Kali bypasses pfSense)

### 2. Assign the interface in pfSense
Console option **1) Assign interfaces**: assign the third adapter (`em2`) as **OPT1**. Then in the GUI, **Interfaces > OPT1**:

| Field | Value |
|-------|-------|
| Enable | Yes |
| Description | ATTACKER |
| IPv4 config | Static, `10.20.20.1/24` |
| Block private / bogon | Unticked |

<img width="725" height="278" alt="image" src="https://github.com/user-attachments/assets/4d37acc6-94c5-4f10-87b6-ed0937c39ae9" />


### 3. DHCP for Kali
**Services > DHCP Server > ATTACKER**: enable, range `10.20.20.100` to `10.20.20.200`.

### 4. Firewall rules
On **ATTACKER**, allow only what the lab needs:

| Action | Proto | Source | Destination | Port |
|--------|-------|--------|-------------|------|
| Pass | TCP | ATTACKER subnet | ATTACKER address | 53 and 80 (optional) |
| Pass (log) | TCP | ATTACKER subnet | `192.168.56.10` | 80 |
| Block (log) | any | ATTACKER subnet | LAN subnet | any |

Rules are evaluated top to bottom, so put the specific pass rule above the block rule.

### 5. Port forward for the attacker interface
**Firewall > NAT > Port Forward**: duplicate the WAN rule with Interface **ATTACKER**, destination **ATTACKER address**, TCP 80 to `192.168.56.10:80`, with its associated filter rule and logging on.

## Verify

On Kali:

```bash
ip -4 addr show eth0          # 10.20.20.x
ip route                       # default via 10.20.20.1
curl -I http://10.20.20.1/     # 302 via port forward -> WAF -> DVWA
curl -m 5 http://192.168.56.10:4280/   # blocked
nmap -sT -Pn -p 22,80,4280 10.20.20.1
```

On pfSense: **Status > System Logs > Firewall** shows the passes and blocks. In SafeLine, attack requests from Kali show the real source address `10.20.20.x`.

## Notes
- Boot order: pfSense, Ubuntu, Kali.
- Source attribution is preserved because the port forward does not source-NAT the inbound traffic.

## Next
Telemetry and detection: pfSense log shipping, SafeLine event export, Suricata, Security Onion.
