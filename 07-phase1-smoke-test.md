# 07: Phase 1 Smoke Test

## Goal
Confirm the full Phase 1 chain works from the browser before adding a firewall.

## Prerequisites
- Tasks 01 to 06 complete

## Checks

| # | Check | Command or action | Expected |
|---|-------|-------------------|----------|
| 1 | Containers up | `docker ps` | DVWA, DB and all `safeline-*` containers `Up` |
| 2 | WAF to app | `curl -I http://<VM-IP>/` | `302` to `login.php` |
| 3 | Direct bypass blocked | `curl -m 5 http://<VM-IP>:4280/` from another host | Timeout |
| 4 | Lockdown persistent | Reboot the VM, repeat check 3 | Still blocked |
| 5 | Console reachable | `https://<VM-IP>:9443` | Login page |
| 6 | Reboot survival | `sudo reboot`, wait, repeat checks 1-3 | All pass |

## Notes
- Log in to DVWA through port 80 and use **Setup / Reset DB** once if the login page shows database errors.
- `docker0` shown as DOWN with no containers on the default bridge is normal.
