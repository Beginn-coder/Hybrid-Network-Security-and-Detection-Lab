# 10: pfSense Initial Configuration

## Goal
pfSense routes between a WAN (home network) and a lab LAN, with the web GUI reachable.

## Prerequisites
- [Task 09](09-pfsense-vm.md) complete

## Steps

1. At the console menu choose **1) Assign interfaces** and map WAN and LAN to the correct adapters (match MACs). Leave the third adapter unassigned for now.
2. Choose **2) Set interface(s) IP address**:

| Interface | Setting |
|-----------|---------|
| WAN | DHCP |
| LAN | `192.168.56.254/24`, no DHCP on LAN (Ubuntu uses a static IP) |

3. From a host on the LAN, open the GUI at `https://192.168.56.254` and run the setup wizard. Change the default admin password immediately.
4. Under **Interfaces > WAN**, untick **Block private networks** and **Block bogon networks**. The WAN is a private home network in this lab, so the defaults would block everything.
5. **Back up the configuration** (Diagnostics > Backup & Restore) after the wizard.

## Verify
- GUI loads, WAN shows an address from the home router
- `ping 1.1.1.1` works from Diagnostics > Ping

## Notes
- Do not commit `config.xml` backups to the repository. They contain password hashes and keys.
