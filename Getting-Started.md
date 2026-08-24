# Getting Started with CyberRisk Canvas

This guide covers everything needed to get CyberRisk Canvas running locally or on your server using Docker Compose, configure the initial administrator account, and create your first threat modeling and risk assessment project.

---

## Prerequisites

Before installing, ensure your host environment meets the following requirements:
* **Docker Engine** (version 24.0 or newer)
* **Docker Compose** (version 2.20 or newer)
* **OpenSSL** (for generating secure secrets)
* **Hardware Requirements**:
  * Minimum: 2 CPU cores, 4 GB RAM, 10 GB disk space
  * Recommended: 4 CPU cores, 8 GB RAM, SSD storage

---

## Quick Start (Docker Compose)

### 1. Download Configuration Files
Fetch the official `docker-compose.yml` and `.env.example` templates:

```bash
# Create application directory
mkdir -p cyberriskcanvas && cd cyberriskcanvas

# Download compose and env files
curl -O https://raw.githubusercontent.com/cyberriskcanvas/cyberriskcanvas-app/main/docker-compose.yml
curl -O https://raw.githubusercontent.com/cyberriskcanvas/cyberriskcanvas-app/main/.env.example

# Create production environment file
cp .env.example .env
```

### 2. Configure Environment Variables
Edit your `.env` file and supply the mandatory secrets:

```bash
# Generate a secure 32-byte base64 secret for sessions
NEXTAUTH_SECRET=$(openssl rand -base64 32)
AUTH_SECRET=$NEXTAUTH_SECRET

# Set your PostgreSQL password and admin credentials
POSTGRES_PASSWORD="your-strong-db-password"
ADMIN_EMAIL="admin@your-organization.com"
ADMIN_PASSWORD="your-secure-admin-password"
ADMIN_NAME="Administrator"

# Set public application URL
APP_URL="http://localhost:3000"
AUTH_URL="http://localhost:3000"
```

### 3. Launch Services
Start all containers in detached mode:

```bash
docker compose up -d
```

Docker Compose will start:
1. **`app`**: The Next.js 16 core web application and WebSocket server.
2. **`db`**: PostgreSQL 17 database storing all diagram nodes, TARA matrices, vulnerabilities, and teams.
3. **`redis`**: Redis 7 in-memory cache and pub/sub message broker for real-time collaboration.

### 4. Access the Application
Open your browser and navigate to:
```
http://localhost:3000
```
Log in using the credentials defined in `ADMIN_EMAIL` and `ADMIN_PASSWORD`.

---

## Enabling Periodic CVE Monitoring (Pro)

To enable automatic scheduled vulnerability scans for all imported SBOMs:

1. Generate a secret in `.env`:
   ```bash
   CVE_SCAN_SECRET=$(openssl rand -base64 32)
   CVE_SCAN_INTERVAL_SECONDS=21600 # 6 hours
   ```
2. Start Docker Compose with the `cve-scan` profile:
   ```bash
   docker compose --profile cve-scan up -d
   ```

---

## First Steps in CyberRisk Canvas

### 1. Activating a Pro License (Optional)
If you have a Pro license key:
1. Log in as an Administrator.
2. Go to **Settings → License**.
3. Paste your license key and click **Save & Validate**.

### 2. Setting Up Teams & Members
1. Go to **Settings → Teams**.
2. Create a **Product Team** (e.g. `Automotive Gateway Team` or `Industrial IoT Fleet`).
3. Add members by email and assign roles (**Lead** or **Member**).

### 3. Creating a Project
1. Navigate to the **Dashboard** (`/dashboard`).
2. Click **+ New Project**.
3. Choose a template (e.g., *Industrial Edge Gateway (IEC 62443)*, *Smart Meter Gateway (BSI TR-03109)*, or *Empty Canvas*).
4. Assign the project to your team.

```mermaid
sequenceDiagram
    autonumber
    actor User as Security Engineer
    participant App as Web App UI
    participant Canvas as Threat Modeling Canvas
    participant SBOM as Operations / SBOM
    participant Export as CSAF / Reports

    User->>App: Create Project from Template
    User->>Canvas: Draw Architecture, Zones & Conduits
    User->>Canvas: Classify STRIDE Threats & Link CWEs
    User->>Canvas: Assign Risk Treatment & Controls
    User->>SBOM: Upload CycloneDX SBOM & Triage Vulns
    User->>Export: Generate Audit PDF & CSAF 2.0 Advisory
```

---

## Next Steps
- Learn how to build threat models: [[Threat Modeling & TARA|Threat-Modeling-and-TARA]]
- Learn about compliance mapping: [[Compliance & Standards|Compliance-and-Standards]]
- Explore enterprise authentication: [[Single Sign-On (SSO)|Single-Sign-On-SSO]]
