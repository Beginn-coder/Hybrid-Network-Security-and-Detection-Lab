# 12: WAN Port Forward to the WAF

## Goal
Requests arriving on pfSense's WAN address on TCP 80 are forwarded to the SafeLine WAF on the Ubuntu VM.

## Prerequisites
- [Task 11](11-ubuntu-behind-pfsense.md) complete

## Steps

In **Firewall > NAT > Port Forward**, add a rule:

| Field | Value |
|-------|-------|
| Interface | WAN |
| Protocol | **TCP** (not "Any") |
| Destination | WAN address |
| Destination port range | HTTP (80) |
| Redirect target IP | `192.168.56.10` |
| Redirect target port | HTTP (80) (must be filled in) |
| Filter rule association | Add associated filter rule |
| Description | WAF ingress |

Tick **Log packets that are handled by this rule** on the associated firewall rule, then **Apply Changes**.

> Forward to port **80** (the WAF), never 4280 (DVWA).

## Verify

From a machine on the WAN side (home network):

```bash
curl -I http://<pfSense-WAN-IP>/
```

Expect a `302`. Check **Status > System Logs > Firewall** for the logged pass entry, and the SafeLine attack log for an attack request showing the true client IP.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Form error on save | Protocol set to Any, or redirect port empty | Set TCP and fill in the redirect port |
| Forward ignores traffic | Block private networks still ticked on WAN | Untick it (task 10) |
| Kali gets "no route to host" | pfSense powered off | Boot pfSense first |

## Notes
Never forward this to the public internet unless you intend to. DVWA is intentionally vulnerable even behind a WAF.
