# 01: Ubuntu Server VM Preparation

## Goal
A patched Ubuntu Server VM reachable over SSH, hosting the WAF and the vulnerable app.

## Prerequisites
- VirtualBox installed on the host
- Ubuntu Server 26.04 ISO

## Steps

1. Create the VM: 2+ vCPUs, 6-8 GB RAM, 40+ GB disk. Network adapter 1 set to **Bridged** for now (it moves behind pfSense in [task 11](11-ubuntu-behind-pfsense.md)).
2. Install Ubuntu Server and tick **Install OpenSSH server** in the installer.
3. First boot, update the system:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

4. Find the IP and connect from the host:

```bash
ip -4 addr show
ssh <user>@<VM-IP>
```

## Why SSH instead of the VM console
The VirtualBox console mangles `$` and multi-line pastes. Heredocs pasted there hang at the `>` prompt. Use SSH and `nano` for anything beyond one line.

## Verify

```bash
lsb_release -a
ip -4 addr show
```

## Notes
- If `ubuntu-pro-client` upgrades appear, they are safe to accept.
- Shut the VM down cleanly (`sudo shutdown now`) rather than powering it off from VirtualBox.
