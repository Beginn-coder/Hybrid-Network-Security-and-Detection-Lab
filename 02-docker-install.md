# 02: Docker Engine and Compose Install

## Goal
Docker Engine plus the Compose plugin installed from Docker's official apt repository.

## Prerequisites
- [Task 01](01-ubuntu-vm-prep.md) complete

## Steps

1. Install prerequisites and add Docker's GPG key:

```bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

2. Add the repository. Ubuntu 26.04's codename is `resolute`, and the architecture is `amd64`. The values are hardcoded because the usual shell substitutions printed empty strings when pasted:

```bash
printf 'Types: deb\nURIs: https://download.docker.com/linux/ubuntu\nSuites: resolute\nComponents: stable\nArchitectures: amd64\nSigned-By: /etc/apt/keyrings/docker.asc\n' | sudo tee /etc/apt/sources.list.d/docker.sources
```

3. Install:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER
```

Log out and back in so the group change takes effect.

## Verify

```bash
docker run --rm hello-world
docker compose version
```

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Suites:` empty or `Architectures: ARCH` in `docker.sources` | Variable substitution failed on paste | Rewrite the file with the hardcoded `printf` above |
| Heredoc hangs at `>` | Pasted into the VirtualBox console | Use SSH |
