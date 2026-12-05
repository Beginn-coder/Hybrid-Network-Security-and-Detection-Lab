# 08: Kali Baseline Attacks (Pre-Segmentation)

## Goal
Prove the WAF detects and blocks common web attacks from Kali, and record a baseline to compare against later.

## Prerequisites
- [Task 07](07-phase1-smoke-test.md) passing
- Kali VM on NAT (or bridged) with a route to the Ubuntu VM

## Steps

Set the target:

```bash
T=http://<VM-IP>
```

Benign request first (expect `302`):

```bash
curl -s -o /dev/null -w '%{http_code}\n' $T/
```

Attack probes (each should return `403` from SafeLine):

```bash
curl -s -o /dev/null -w '%{http_code}\n' "$T/?q=<script>alert(1)</script>"
curl -s -o /dev/null -w '%{http_code}\n' "$T/vulnerabilities/sqli/?id=1'%20OR%20'1'='1&Submit=Submit"
curl -s -o /dev/null -w '%{http_code}\n' "$T/?file=../../../../etc/passwd"
curl -s -o /dev/null -w '%{http_code}\n' "$T/?cmd=;cat%20/etc/passwd"
curl -s -o /dev/null -w '%{http_code}\n' "$T/.git/config"
```

Port scan (TCP connect, no ping):

```bash
nmap -sT -Pn -p 22,80,4280,9443 <VM-IP>
```

Expected: 80 open, 9443 open, 4280 filtered/closed once locked down.

## Reading the SafeLine events

In the console, open the attack log. Key field meanings:

| Field | Value | Meaning |
|-------|-------|---------|
| `attack_type` | 0 | SQL injection |
| | 1 | XSS |
| | 8 | PHP code injection |
| | 9 | Command injection |
| | 11 | File include / traversal |
| | 61 | Timeout |
| `action` | 1 | Blocked |
| | 0 | Allowed (observed only) |
| `risk_level` | 3 | High |

## Verify
- Every attack probe returns `403`, and the matching events appear in the SafeLine attack log.
- Source IP in the log equals Kali's IP.

## Notes
- A loose `grep -E 'WEB_SERVER|403'` filter over tengine logs produced false matches. Filter on the specific request path instead.
- Reaching `<VM-IP>` directly on port 80 is expected (it is the WAF port). Only port 4280 should be blocked.
