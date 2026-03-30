# 640 Integrative Project - Odoo Deployment

Docker Compose deployment for Odoo 19.0 with PostgreSQL and Cloudflare Zero Trust tunnel access.

## Architecture

```
Internet -> Cloudflare Tunnel -> Odoo (localhost:8069) -> PostgreSQL
```

Odoo is only exposed on localhost. All external access goes through the Cloudflare tunnel.

## Prerequisites

- Docker with the Compose plugin
- A Cloudflare domain with Zero Trust configured

## Setup

**1. Generate secrets**

```bash
openssl rand -base64 30 > odoo_pg_pass
```

**2. Configure Odoo**

```bash
cp config/odoo.conf.example config/odoo.conf
# Set admin_passwd in config/odoo.conf
```

**3. Add Cloudflare tunnel token**

Get the token from the Cloudflare Zero Trust dashboard, then:

```bash
echo "your-token" > cloudflare_tunnel_token
```

**4. Start**

```bash
docker compose up -d
```

## Security

- Secrets are passed via Docker secrets (files), not environment variables
- `odoo_pg_pass`, `cloudflare_tunnel_token`, and `config/odoo.conf` are gitignored and must never be committed
