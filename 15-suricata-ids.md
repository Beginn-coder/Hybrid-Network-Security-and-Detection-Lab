# 15: Suricata IDS on the Ubuntu VM

## Goal
Suricata 8.x watching the WAF-facing NIC in alert-only (IDS) mode, with ET Open rules and a custom marker rule, writing `eve.json`.

## Prerequisites
- Tasks 01 to 14 complete (Kali attacker segment working)
- Internet access from the VM (through pfSense) for `suricata-update`
- About 2 GB of free RAM (the VM has 8 GB shared with SafeLine)

## Placement
Suricata runs on the Ubuntu VM and sniffs `enp0s3`, the same packets SafeLine sees, with Kali's real source IP. It fills a gap: SafeLine's database export has no query string, headers or payload, while Suricata's `http` events carry the full URI, user-agent and response status.

Alert-only, not inline. Blocking decisions stay with the WAF and the approval workflow.

## Steps

### 1. Install and identify the capture interface

```bash
sudo apt install -y suricata
suricata -V
ip -br a
```

Docker's `br-*`, `safeline-ce` and `veth*` interfaces can be ignored. SafeLine's web server uses host networking, so port 80 traffic arrives on `enp0s3`.

### 2. Configure `/etc/suricata/suricata.yaml`

```bash
sudo systemctl stop suricata
sudo nano /etc/suricata/suricata.yaml
```

**HOME_NET (the setting that matters most).** The default includes `10.0.0.0/8`, which makes the attacker segment (`10.20.20.0/24`) count as inside the network. Most ET web rules are written for `$EXTERNAL_NET -> $HOME_NET`, so they never fire.

```bash
sudo sed -i 's|^\(\s*HOME_NET:\).*|\1 "[192.168.56.0/24]"|' /etc/suricata/suricata.yaml
sudo grep -nE '^\s+(HOME_NET|EXTERNAL_NET):' /etc/suricata/suricata.yaml
```

Expected: `HOME_NET: "[192.168.56.0/24]"` and `EXTERNAL_NET: "!$HOME_NET"`.

**Capture interface.** The first `af-packet` entry must be `enp0s3` (the package default is `eth0`):

```bash
sudo sed -i 's/^\(\s*- interface: \)eth0/\1enp0s3/' /etc/suricata/suricata.yaml
sudo grep -nE '^\s*- interface:' /etc/suricata/suricata.yaml
```

**Log volume.** Under the `eve-log` `types:` list, keep `alert` and `http` (with `extended: yes`). Comment out `mdns`, `stats` and `flow`, which are chatty.

### 3. Load the ET Open rules and test the config

```bash
sudo suricata-update
sudo suricata -T -c /etc/suricata/suricata.yaml -v
sudo systemctl start suricata
sleep 60
systemctl status suricata --no-pager
sudo tail -n 15 /var/log/suricata/suricata.log
free -h
```

Loading about 53,000 rules takes a minute or more. Wait for "Engine started" in `suricata.log`. In the lab, 53,593 rules loaded with 0 failed.

### 4. Add a marker rule to prove the pipeline

```bash
sudo nano /var/lib/suricata/rules/local.rules
```

```
alert http any any -> any any (msg:"LAB test marker"; flow:established,to_server; http.uri; content:"suricata-test"; sid:9000001; rev:1;)
```

Register the file and restart:

```bash
sudo sed -i 's|^\(\s*\)- suricata.rules|&\n\1- local.rules|' /etc/suricata/suricata.yaml
sudo grep -n 'rules$' /etc/suricata/suricata.yaml | head
sudo suricata -T -c /etc/suricata/suricata.yaml && sudo systemctl restart suricata
```

Both `suricata.rules` and `local.rules` should be listed. Wait for "Engine started".

### 5. Test from Kali

```bash
curl -s -o /dev/null "http://10.20.20.1/?x=suricata-test"
```

On Ubuntu:

```bash
sudo grep -a 9000001 /var/log/suricata/eve.json | tail -n 1
```

The alert should show `src_ip` as Kali, `dest_ip` as the WAF (`192.168.56.10`), the URL with its query string, and the HTTP status. `"action":"allowed"` is normal in IDS mode.

### 6. Probe with real attack strings

From Kali (`T=http://10.20.20.1`), with a unique `t=` tag on each request:

```bash
curl -s -o /dev/null -w "%{http_code}\n" "$T/?q=<script>alert(1)</script>&t=S03"
curl -s -o /dev/null -w "%{http_code}\n" "$T/?id=1'%20OR%20'1'='1&t=S04"
curl -s -o /dev/null -w "%{http_code}\n" "$T/?file=../../../../etc/passwd&t=S05"
```

On Ubuntu:

```bash
sudo grep -a '"event_type":"alert"' /var/log/suricata/eve.json | grep -ao '"signature":"[^"]*"' | sort | uniq -c | sort -rn | head
```

## Results recorded in the lab

| Count | Signature | Meaning |
|---|---|---|
| 1 | ET WEB_SERVER Script tag in URI Possible Cross Site Scripting Attempt | XSS probe detected |
| 1 | ET WEB_SERVER /etc/passwd Detected in URI | traversal probe detected |
| 3 | GPL WEB_SERVER 403 Forbidden | the WAF's blocks, seen on the wire |
| 1 | LAB test marker | custom rule |

The SQLi probe produced no ET attack signature, while the WAF blocked it. That is a finding: the layers disagree, and the WAF caught what the IDS missed. Retest with other SQLi strings (for example `id=1 UNION SELECT 1,2`) to see which patterns ET Open covers.

## Verify

| Check | Command | Expected |
|---|---|---|
| Service up | `systemctl is-active suricata` | `active` |
| Capturing | `sudo grep -ao '"event_type":"[a-z_]*"' /var/log/suricata/eve.json \| sort \| uniq -c` | `http` and `alert` events |
| Rules loaded | `sudo grep -c '^alert' /var/lib/suricata/rules/suricata.rules` | tens of thousands |
| Rotation | `sudo logrotate -d /etc/logrotate.d/suricata` | no errors |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `af-packet: eth0: failed to init socket` | Package default interface | Set the interface to `enp0s3` |
| Events written but no ET web alerts | `HOME_NET` includes the attacker range | Set `HOME_NET` to `[192.168.56.0/24]` |
| No alerts right after start | Rules still loading | Wait for "Engine started" |
| Packets captured, still no alerts | NIC offloading on the virtual adapter | `sudo ethtool -K enp0s3 gro off lro off`, then restart |
| `grep` says "binary file matches" | `eve.json` contains non-text bytes | Use `grep -a` |
| Service fails to start | Config error | `sudo journalctl -u suricata -n 30` |

## Known noise (tune later, in Wazuh)

| Signature | Cause |
|---|---|
| `ET INFO GNU/Linux APT User-Agent Outbound` | The VM's own package downloads |
| `SURICATA Ethertype unknown` (sid 2200121) | Layer-2 frames Suricata can't classify, typical on virtual networks |
| `SURICATA HTTP Response excessive header repetition` (sid 2221036) | Fires on DVWA's redirect, probably repeated `Set-Cookie` headers (unconfirmed) |

## Limits
- Suricata cannot see the WAF-to-DVWA hop, because that traffic is local to the VM.
- IDS mode only, so it never blocks.

## Next
Ship `/var/log/suricata/eve.json` to Wazuh through `agent.conf` (JSON format) and write the Suricata rules (100100, 100400, 100402).
