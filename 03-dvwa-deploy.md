# 03: Deploy DVWA

## Goal
DVWA and its MariaDB backend running under Docker Compose, listening on port 4280.

> DVWA is intentionally vulnerable. Keep it isolated.

## Prerequisites
- [Task 02](02-docker-install.md) complete

## Steps

1. Create the project directory:

```bash
mkdir -p ~/lab/dvwa && cd ~/lab/dvwa
nano compose.yaml
```

2. Contents (replace the placeholder passwords with lab-only values):

```yaml
services:
  dvwa:
    image: ghcr.io/digininja/dvwa:latest
    environment:
      - DB_SERVER=db
    depends_on:
      - db
    ports:
      - "4280:80"
    networks:
      - dvwa
    restart: unless-stopped

  db:
    image: mariadb:10
    environment:
      - MYSQL_ROOT_PASSWORD=<root-password>
      - MYSQL_DATABASE=dvwa
      - MYSQL_USER=dvwa
      - MYSQL_PASSWORD=<db-password>
    volumes:
      - dvwa-db:/var/lib/mysql
    networks:
      - dvwa
    restart: unless-stopped

networks:
  dvwa:

volumes:
  dvwa-db:
```

3. Start it:

```bash
docker compose up -d
docker compose ps
```

4. In a browser, open `http://<VM-IP>:4280/setup.php` and click **Create / Reset Database**, then log in with DVWA's documented default credentials.

<img width="821" height="955" alt="Screenshot 2026-10-25 144809" src="https://github.com/user-attachments/assets/8cf4432b-ee80-40db-8cc9-dcfc0d057dcf" />


## Verify

```bash
curl -I http://<VM-IP>:4280/
```

Expect a `302` redirect to the login page.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `invalid restart policy: unless-restart` | Typo | `sed -i 's/unless-restart/unless-stopped/' compose.yaml` |
| `setup.php` fails to load | Database not initialised yet | Wait for MariaDB to finish starting, then reload |

## Notes
Port `4280` is published on all interfaces here because SafeLine later needs a non-loopback upstream. [Task 06](06-dvwa-port-lockdown.md) closes direct access.
