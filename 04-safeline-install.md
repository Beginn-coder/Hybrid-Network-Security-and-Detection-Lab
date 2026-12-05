# 04: Install SafeLine WAF

## Goal
SafeLine WAF running as a Docker stack with its management console on port 9443.

## Prerequisites
- [Task 02](02-docker-install.md) complete
- At least 2 GB free RAM for the stack

## Steps

1. Download the official setup script and **read it before running it**:

```bash
curl -fsSL https://waf.chaitin.com/release/latest/setup.sh -o safeline-setup.sh
less safeline-setup.sh
```

2. Run it. The default install directory is `/data/safeline`:

```bash
sudo bash safeline-setup.sh
```

3. Browse to `https://<VM-IP>:9443` and accept the self-signed certificate warning. The console is the Chinese-language "Raychi" Personal Edition UI.

<img width="510" height="413" alt="Screenshot 2026-10-24 223805" src="https://github.com/user-attachments/assets/7c8fb3e4-bd44-4065-8954-db5bcc51224e" />


5. If you missed the admin credentials the installer printed, regenerate them:

```bash
docker exec safeline-mgt resetadmin
```

## Verify

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}' | grep safeline
```

All `safeline-*` containers should be `Up`. The console login page loads on port 9443.

## Notes
- The `safeline-tengine` container uses host networking, so it binds directly to ports on the VM.
- Store the admin credentials in a password manager, not in this repository.
