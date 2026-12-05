# 05: Map the DVWA Site in SafeLine

## Goal
SafeLine listens on port 80 and reverse-proxies to DVWA.

## Prerequisites
- [Task 03](03-dvwa-deploy.md) and [task 04](04-safeline-install.md) complete

## Steps

1. In the SafeLine console, open the site management page and add a site:

| Field | Value |
|-------|-------|
| Domain | `*` (any host) |
| Port | `80` |
| SSL | Off (HTTP only) |
| Upstream | `http://<VM-LAN-IP>:4280` |

2. Save. Without a saved site, nothing listens on port 80, and the port looks "filtered" from outside.

## Key problem: loopback upstream rejected
SafeLine's validator rejects `127.0.0.1` and `localhost` as upstreams. Attempts that did not work:

- `http://172.17.0.1:4280` (Docker bridge gateway): the container was not reachable that way
- Rebinding DVWA to a single LAN IP: nothing listened there

What worked: publish DVWA on all interfaces (`"4280:80"`) and use the VM's LAN IP as the upstream. [Task 06](06-dvwa-port-lockdown.md) then blocks direct external access.

## Verify

```bash
curl -I http://<VM-IP>/
docker logs safeline-tengine --tail 20
```

Expect a `302` from DVWA via the WAF. A `502` means the upstream is unreachable.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Port 80 "filtered" in nmap, 9443 open | No site saved in SafeLine (not a firewall issue) | Save the site |
| "invalid upstream" | Loopback address entered | Use the VM's LAN IP |
| 502 from Kali | Upstream not reachable or wrong port | Confirm DVWA is on `4280`, test with curl from the VM |
