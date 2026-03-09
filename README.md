# personal-cloud ☁️

My own Dropbox/iCloud replacement, running 24/7 for free on Oracle Cloud.

---

## What it is

A self-hosted [Nextcloud](https://nextcloud.com) instance with HTTPS, automatic SSL renewal, and mobile access from anywhere.

**Live at:** `https://joels-cloud.duckdns.org`

---

## Stack

| Service | What it does |
|---|---|
| Nextcloud 28 | The actual cloud app — files, photos, mobile sync |
| PostgreSQL 16 | Database |
| Redis 7 | Caching and sessions |
| Nginx | Reverse proxy, handles HTTPS |
| Certbot | Free SSL certificates via Let's Encrypt (auto-renews) |

All running in Docker Compose on a free Oracle Cloud ARM instance.

---

## Server

- **Provider:** Oracle Cloud Free Tier (upgraded to PAYG for Chicago region)
- **Shape:** VM.Standard.A1.Flex — 2 OCPU, 12GB RAM
- **OS:** Ubuntu 22.04 ARM64
- **Storage:** 200GB boot volume
- **Domain:** DuckDNS (free subdomain)

---

## Useful commands

```bash
# Check status
docker compose ps

# View logs
docker compose logs -f

# Restart
docker compose restart

# Update to latest images
docker compose pull && docker compose up -d

# Add trusted domain
docker exec -u 33 -it nextcloud php occ config:system:set trusted_domains 1 --value=yourdomain.duckdns.org
```

---

## Lessons learned

- Oracle Cloud free tier in popular regions (Ashburn) has no ARM capacity. Switch to a less popular region like Chicago.
- "Operation timed out" = network/routing issue. "Connection refused" = firewall/service issue. They are not the same thing.
- If you can't SSH into a fresh Oracle instance, check that an Internet Gateway exists on your VCN and that the route table has a rule pointing to it. This is not created by default.
- Nextcloud running behind a reverse proxy needs `overwrite.cli.url` and `overwriteprotocol` set or the mobile OAuth flow will never complete.

---
