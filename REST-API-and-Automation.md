# REST API & Automation

CyberRisk Canvas Pro exposes a REST API and OpenAPI 3.1 interface. DevSecOps teams can use it to automate SBOM ingestion from CI/CD pipelines, trigger audit freezes on release tags, sync triage decisions with SIEM or ticketing tools, and export CSAF 2.0 advisories.

---

## Authentication & API Tokens

All REST API endpoints require a valid Pro license and Bearer token authentication:

```http
Authorization: Bearer crc_<your-api-key>
```

### Generating an API Key:
1. Log in to CyberRisk Canvas.
2. Navigate to **Settings → API Keys**.
3. Click **+ Generate New Key**, assign a recognizable name (e.g. `GitHub Actions CI Release Pipeline`), and copy the key.
4. Keys are prefixed with `crc_` followed by high-entropy random bytes. The raw key is never stored in plaintext (only its SHA-256 hash).

---

## OpenAPI 3.1 Specification & Interactive UI

* **Interactive Swagger/OpenAPI UI**: Accessible directly on your instance at:
  ```
  https://<your-instance-domain>/api/api-docs
  ```
* **Raw OpenAPI 3.1 Spec (JSON)**:
  ```
  https://<your-instance-domain>/api/openapi.json
  ```

---

## Key Endpoints & Workflow

```mermaid
graph LR
    subgraph CICD ["CI/CD Release Job"]
        Build["Build Container & Binaries"]
        GenSBOM["Generate CycloneDX SBOM"]
        Upload["POST /api/projects/{id}/sbom"]
        Freeze["POST /api/projects/{id}/versions/{vid}/freeze"]
        CSAF["GET /api/projects/{id}/csaf"]
    end

    Build --> GenSBOM
    GenSBOM --> Upload
    Upload --> Freeze
    Freeze --> CSAF
```

### 1. Upload Software Bill of Materials (SBOM)
Uploads an SBOM (CycloneDX 1.2–1.6 or SPDX 2.x) to the active project version and triggers automated OSV.dev vulnerability detection.

```bash
curl -X POST "https://canvas.example.com/api/projects/cldxyz123abc/sbom" \
  -H "Authorization: Bearer crc_your_api_token" \
  -F "file=@target/release/bom.cyclonedx.json"
```

### 2. List Versions of a Project
Retrieve all active and frozen versions with their SBOM and vulnerability counts:

```bash
curl -X GET "https://canvas.example.com/api/projects/cldxyz123abc/versions" \
  -H "Authorization: Bearer crc_your_api_token"
```

### 3. List Vulnerabilities
Fetch vulnerabilities for the active version or a specific frozen version:

```bash
# Active version vulnerabilities
curl -X GET "https://canvas.example.com/api/projects/cldxyz123abc/vulnerabilities" \
  -H "Authorization: Bearer crc_your_api_token"

# Historical frozen version 1 vulnerabilities
curl -X GET "https://canvas.example.com/api/projects/cldxyz123abc/vulnerabilities?version=1" \
  -H "Authorization: Bearer crc_your_api_token"
```

### 4. Triage Vulnerability (Set VEX Status)
Set the exploitability status and justification for an identified finding:

```bash
curl -X PATCH "https://canvas.example.com/api/projects/cldxyz123abc/vulnerabilities/clvuln456" \
  -H "Authorization: Bearer crc_your_api_token" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "not_affected",
    "justification": "code_not_reachable",
    "comment": "Vulnerable parser is not used in production configuration."
  }'
```

### 5. Freeze Version (Milestone Audit Lock)
Freezes the active version and automatically creates the next incremented active version:

```bash
curl -X POST "https://canvas.example.com/api/projects/cldxyz123abc/versions/clver789/freeze" \
  -H "Authorization: Bearer crc_your_api_token" \
  -H "Content-Type: application/json" \
  -d '{
    "label": "Release v2.4.0-GA",
    "frozenByName": "Release Bot / CI Pipeline"
  }'
```

### 6. Export CSAF 2.0 & CycloneDX VEX
Generate complete CSAF 2.0 JSON advisories across project versions:

```bash
curl -X GET "https://canvas.example.com/api/projects/cldxyz123abc/csaf" \
  -H "Authorization: Bearer crc_your_api_token" \
  -o csaf-advisory.json
```

---

## GitHub Actions CI/CD Integration Example

Automate SBOM ingestion on every release tag:

```yaml
name: Product Security & SBOM Pipeline

on:
  push:
    tags:
      - 'v*'

jobs:
  security-canvas-sync:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Generate CycloneDX SBOM
        run: |
          # Example using syft or cdxgen
          syft packages dir:. -o cyclonedx-json=sbom.json

      - name: Upload to CyberRisk Canvas
        run: |
          curl -s -f -X POST "${{ secrets.CRC_URL }}/api/projects/${{ secrets.CRC_PROJECT_ID }}/sbom" \
            -H "Authorization: Bearer ${{ secrets.CRC_API_TOKEN }}" \
            -F "file=@sbom.json"
```
