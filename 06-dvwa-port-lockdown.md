# 06: Lock Down Direct DVWA Access

## Goal
DVWA is reachable only through the WAF. Direct connections to port 4280 from other hosts are dropped, and the rule survives reboots.

## Prerequisites
- [Task 05](05-safeline-site-mapping.md) complete and working

## Why DOCKER-USER
Docker inserts its own iptables rules for published ports, so ufw rules do not filter them. The `DOCKER-USER` chain is evaluated first and is the supported place for custom rules. Matching on the **original** destination port (before Docker's DNAT) is what makes it work:

```bash
sudo iptables -I DOCKER-USER -p tcp -m conntrack --ctorigdstport 4280 --ctdir ORIGINAL -j DROP
```

Traffic from SafeLine's host-networked tengine container reaches DVWA over the local path and is not forwarded through this chain, so the WAF keeps working.

## Make it persistent

```bash
sudo nano /etc/systemd/system/dvwa-lockdown.service
```

```ini
[Unit]
Description=Block direct access to DVWA (port 4280)
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/sh -c 'iptables -C DOCKER-USER -p tcp -m conntrack --ctorigdstport 4280 --ctdir ORIGINAL -j DROP || iptables -I DOCKER-USER -p tcp -m conntrack --ctorigdstport 4280 --ctdir ORIGINAL -j DROP'

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now dvwa-lockdown.service
systemctl status dvwa-lockdown.service
```

The `-C ... ||` check makes the unit idempotent, so it never stacks duplicate rules.

<img width="868" height="260" alt="Screenshot 2026-10-25 134926" src="https://github.com/user-attachments/assets/77d4bb3d-314a-4a9e-a3c5-e4733bcc68e9" />


## Verify

```bash
sudo iptables -L DOCKER-USER -n -v --line-numbers
```

From another machine (Kali):

```bash
curl -m 5 http://<VM-IP>:4280/   # should time out or fail
curl -I http://<VM-IP>/          # 302 via the WAF
```

## Troubleshooting
- If you removed the rule while testing, re-run the `iptables -I` command or restart the service: `sudo systemctl restart dvwa-lockdown.service`.
- Confirm the unit actually ran after a reboot with `systemctl status`.
