# Deployment & Configuration

This guide covers deploying, configuring, securing, and maintaining CyberRisk Canvas in staging and production.

---

## Environment Variables Reference

Below is the complete configuration matrix for the application (`.env` file):

### Database & Cache

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `POSTGRES_PASSWORD` | ✓ | - | Password for the PostgreSQL database user `cyberrisk`. |
| `DATABASE_URL` | ✓ | `postgresql://cyberrisk:...@db:5432/cyberrisk` | PostgreSQL connection string. In Docker Compose, host is `db`. |
| `REDIS_URL` | ✓ | `redis://redis:6379` | Redis connection URL for pub/sub real-time collaboration. |

### Authentication & Security

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `NEXTAUTH_SECRET` | ✓ | - | High-entropy random secret for session encryption (`openssl rand -base64 32`). |
| `AUTH_SECRET` | ✓ | - | Same as `NEXTAUTH_SECRET` (used by NextAuth v5). |
| `APP_URL` | ✓ | `http://localhost:3000` | Publicly accessible base URL (e.g. `https://canvas.example.com`). |
| `AUTH_URL` | ✓ | `http://localhost:3000` | Public URL for auth callbacks. |
| `AUTH_TRUST_HOST` | | `true` | Set to `true` when running behind a reverse proxy (Nginx / Traefik). |

### Initial Administrator Account

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `ADMIN_EMAIL` | ✓ | - | Email address for the first bootstrap administrator account. |
| `ADMIN_PASSWORD` | ✓ | - | Initial password for the first admin user. |
| `ADMIN_NAME` | | `Admin` | Display name for the administrator. |

### Single Sign-On (SSO, Pro)

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `OIDC_ISSUER` | | - | Generic OIDC provider issuer URL (e.g. `https://keycloak.example.com/realms/corp`). |
| `OIDC_CLIENT_ID` | | - | OIDC OAuth2 Client ID. |
| `OIDC_CLIENT_SECRET` | | - | OIDC OAuth2 Client Secret. |
| `OIDC_NAME` | | `Enterprise SSO` | Button label displayed on login screen. |
| `ENTRA_ID_CLIENT_ID` | | - | Microsoft Entra ID (Azure AD) Application Client ID. |
| `ENTRA_ID_CLIENT_SECRET` | | - | Microsoft Entra ID Client Secret. |
| `ENTRA_ID_TENANT_ID` | | - | Microsoft Entra ID Directory Tenant ID. |

### AI & CVE Monitoring

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `ANTHROPIC_API_KEY` | | - | API key for Anthropic Claude 3.5 (enables AI threat scenario generation). |
| `CVE_SCAN_SECRET` | | - | Shared secret for internal CVE re-scan endpoint (`openssl rand -base64 32`). |
| `CVE_SCAN_INTERVAL_SECONDS` | | `21600` | Periodic re-scan interval in seconds (default: 6 hours). |

### File Storage & System

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `DOCUMENTS_DIR` | | `/data/documents` | Absolute container path where uploaded project PDFs/evidence are stored. |
| `PORT` | | `3000` | Port the Node.js server listens on. |
| `NODE_ENV` | | `production` | Node runtime environment. |

---

## Production Reverse Proxy Setup (Nginx)

When deploying behind Nginx with SSL/TLS termination and WebSocket support:

```nginx
server {
    listen 443 ssl http2;
    server_name canvas.your-company.com;

    ssl_certificate /etc/letsencrypt/live/canvas.your-company.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/canvas.your-company.com/privkey.pem;

    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        # WebSocket support (Socket.IO)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Standard Proxy Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## Backup & Restore

A complete backup of CyberRisk Canvas requires backing up both the **PostgreSQL database** and the **documents storage volume**:

### 1. Database Backup
```bash
# Create timestamped SQL dump
docker compose exec db pg_dump -U cyberrisk cyberrisk | gzip > "backup_crc_db_$(date +%Y%m%d_%H%M%S).sql.gz"
```

### 2. Document Storage Backup
```bash
# Archive evidence files and uploaded PDFs
tar -czvf "backup_crc_documents_$(date +%Y%m%d_%H%M%S).tar.gz" -C /var/lib/docker/volumes/cyberriskcanvas_documents_data/_data .
```

### 3. Restoring Data
```bash
# Restore PostgreSQL
gunzip < backup_crc_db_20250101.sql.gz | docker compose exec -T db psql -U cyberrisk cyberrisk

# Apply any pending schema migrations
docker compose exec app yarn prisma:migrate-deploy
```

---

## Health Checks & Maintenance

* **Health Endpoint**: `GET /api/health` returns HTTP 200 and system readiness status.
* **Updating to Latest Version**:
  ```bash
  docker compose pull
  docker compose up -d
  ```
