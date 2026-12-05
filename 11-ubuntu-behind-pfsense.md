# 11: Move Ubuntu Behind pfSense

## Goal
The Ubuntu VM sits on the pfSense LAN with a static IP and uses pfSense as its gateway.

## Prerequisites
- [Task 10](10-pfsense-initial-config.md) complete, pfSense running

## Steps

1. Shut down Ubuntu. In VirtualBox, set its adapter to the same **Host-only** network that pfSense's LAN uses. Start pfSense first, then Ubuntu.
2. Stop cloud-init from rewriting the network config:

```bash
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

3. Set the static address in `/etc/netplan/50-cloud-init.yaml` (or a new file in that directory):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.56.10/24
      routes:
        - to: default
          via: 192.168.56.254
      nameservers:
        addresses: [192.168.56.254, 1.1.1.1]
```

```bash
sudo chmod 600 /etc/netplan/*.yaml
sudo netplan apply
```

4. Update SafeLine's upstream to `http://192.168.56.10:4280` (see [task 05](05-safeline-site-mapping.md)).

## Verify

```bash
ip -4 addr show enp0s3
ip route
ping -c 2 192.168.56.254
ping -c 2 1.1.1.1
curl -I http://192.168.56.10/
```

## Troubleshooting
- Netplan permission warnings: fix with the `chmod 600` above.
- Nothing responds: confirm pfSense is running and both VMs share the same host-only network.
