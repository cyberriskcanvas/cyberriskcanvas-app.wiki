# Architecture & Tech Stack

CyberRisk Canvas runs on a modular architecture built for self-hosting in security-sensitive environments. All data stays on your own infrastructure.

---

## High-Level System Architecture

```mermaid
graph TB
    subgraph ClientLayer ["Client Layer"]
        Browser["Web Browser (React 19 / Canvas UI)"]
        CLI["CI/CD Pipeline / API Client"]
    end

    subgraph CoreApp ["CyberRisk Canvas Core"]
        NextApp["Next.js 16 Web Application (App Router + Server Actions)"]
        WSServer["Socket.IO Real-Time Server (Collaborative Editing)"]
        API["REST API & OpenAPI 3.1 (/api)"]
    end

    subgraph DataStorage ["Data & Storage Layer"]
        Postgres[("PostgreSQL 17 Database")]
        Redis[("Redis 7 Pub/Sub & Cache")]
        Storage["Document Storage Volume (/data/documents)"]
    end

    subgraph BackgroundServices ["Background Services"]
        CVESidecar["CVE Scan Sidecar (Periodic OSV.dev Re-scan)"]
    end

    subgraph ExternalServices ["External Services (Optional / Pro)"]
        OSV["OSV.dev Vulnerability API"]
        Anthropic["Anthropic Claude API (AI Threat Modeling)"]
        IdP["SSO IdP (OIDC / Microsoft Entra ID)"]
    end

    Browser <-->|HTTP / HTTPS| NextApp
    Browser <-->|WebSockets WSS| WSServer
    CLI <-->|REST API + Bearer Token| API

    NextApp --> Postgres
    WSServer --> Redis
    NextApp --> Redis
    NextApp --> Storage

    CVESidecar -->|Internal HTTP| API
    NextApp -.->|HTTPS - SBOM Triage| OSV
    NextApp -.->|HTTPS - AI Suggestions| Anthropic
    NextApp -.->|OIDC Flow| IdP
```

---

## Technology Stack

| Layer | Component | Technology & Version | Details |
| :--- | :--- | :--- | :--- |
| **Frontend Framework** | UI & Rendering | **Next.js 16 (App Router), React 19** | Server-side rendering, React Server Components, TypeScript. |
| **Styling & Canvas** | UI & Diagrams | **Tailwind CSS, Lucide Icons, Custom Canvas Engine** | Dark/Light mode, high-DPI zoom/pan, custom node types. |
| **Backend & API** | Runtime & API | **Node.js 26 (Alpine), TypeScript** | Route Handlers, Server Actions, OpenAPI 3.1 specs. |
| **Database & ORM** | Relational Store | **PostgreSQL 17, Prisma ORM** | ACID transactions, strict schema constraints, CUID identifiers. |
| **Real-time Sync** | WebSockets | **Socket.IO, Redis 7 Pub/Sub** | Low-latency state broadcast, multi-cursor awareness, room-based isolation. |
| **Authentication** | Auth & SSO | **NextAuth v5 (Auth.js)** | Bcrypt credentials, Generic OIDC, Microsoft Entra ID. |
| **Vulnerability Data** | CVE / OSV Feed | **Google OSV.dev API** | Fast, ecosystem-wide open vulnerability database queries. |
| **AI Threat Engine** | GenAI | **Anthropic Claude 3.5 Sonnet** (Optional) | CWE mapping, threat scenario generation, mitigation recommendations. |
| **Containerization** | Deployment | **Docker, Docker Compose** | Multi-stage production Dockerfile, Alpine base. |

---

## Database & Domain Model

CyberRisk Canvas uses a structured relational model in PostgreSQL managed via Prisma:

```mermaid
erDiagram
    TEAM ||--o{ TEAM_MEMBER : has
    USER ||--o{ TEAM_MEMBER : belongs_to
    USER ||--o{ PROJECT : owns
    TEAM ||--o{ PROJECT : contains
    
    PROJECT ||--o{ PROJECT_VERSION : contains
    PROJECT ||--o{ DIAGRAM : contains
    PROJECT ||--o{ THREAT_LIBRARY_ENTRY : has
    PROJECT ||--o{ CSAF_ADVISORY : creates
    
    DIAGRAM ||--o{ DIAGRAM_VERSION : snapshots
    DIAGRAM ||--o{ SBOM_COMPONENT : maps_to
    
    PROJECT_VERSION ||--o{ PROJECT_SBOM : includes
    PROJECT_VERSION ||--o{ PROJECT_VULNERABILITY : tracks
    
    USER ||--o{ API_KEY : owns
    USER ||--o{ AUDIT_LOG_ENTRY : logs
```

### Key Data Concepts
1. **Projects**: The root workspace containing architecture diagrams, threat models, team memberships, and compliance mappings.
2. **Project Versions (Pro)**: Projects support version states (`active` vs. `frozen`). Freezing locks the TARA canvas snapshot and SBOM state into an immutable audit record.
3. **Diagrams**: Graph of nodes (components, trust boundaries, external systems) and edges (data flows, conduits, network interfaces).
4. **Threats & Measures**: Each threat is categorized under STRIDE, linked to CWE IDs, assigned impact/likelihood ratings, and linked to mitigation measures.
5. **SBOM & Vulnerabilities**: Ingested components linked to diagram assets with VEX triage justifications.
6. **Audit Log**: Immutable chronological record of security-sensitive operations (role changes, license updates, project deletions).

---

## Security & Privacy Architecture

* **Zero Data Leakage**: By default, no project data, architecture diagrams, or credentials ever leave your host infrastructure.
* **Granular Network Isolation**: Internal Docker networks prevent direct public access to PostgreSQL and Redis.
* **Rate Limiting & Brute Force Protection**: In-memory and Redis-backed rate limiting on sensitive auth endpoints.
* **Audit Trail**: Security-relevant actions are tracked in `AuditLogEntry` with actor snapshots that persist even if users are deleted.
* **Stateless API Tokens**: API access uses SHA-256 hashed Bearer tokens (`crc_*`) with prefix identification.
