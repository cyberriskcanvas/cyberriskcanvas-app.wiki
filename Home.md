# Welcome to the CyberRisk Canvas Wiki

**CyberRisk Canvas** is an open-source cybersecurity engineering platform for product security teams, engineers, and risk managers. It combines Threat Analysis & Risk Assessment (TARA), SBOM and vulnerability triage, compliance mapping for EU CRA, IEC 62443, and NIS-2, and machine-readable advisory exports (CSAF 2.0 / CycloneDX VEX) in a self-hosted, collaborative workspace.

---

## Documentation Overview

Explore the documentation sections to get started, understand core concepts, or configure enterprise integrations:

```mermaid
graph TD
    A["CyberRisk Canvas"] --> B["Threat Modeling & TARA"]
    A --> C["Compliance & Standards"]
    A --> D["SBOM & Vulnerability Ops"]
    A --> E["Security Advisories & VEX"]
    A --> F["Enterprise & Platform"]

    B --> B1["Visual Canvas & STRIDE"]
    B --> B2["Risk Matrix & Treatment"]
    B --> B3["Attack Path Visualization"]

    C --> C1["EU CRA Annex I & Conformity"]
    C --> C2["IEC 62443 Zones & SL 1-4"]
    C --> C3["NIS-2 & BSI TR-03183/85"]

    D --> D1["CycloneDX & SPDX Ingestion"]
    D --> D2["OSV.dev Automated Triage"]
    D --> D3["Continuous CVE Monitoring"]

    E --> E1["CSAF 2.0 Advisory Wizard"]
    E --> E2["CycloneDX VEX 1.4 Export"]

    F --> F1["Project Versioning & Audit Snapshots"]
    F --> F2["Real-Time Collaboration & Teams"]
    F --> F3["SSO & REST API"]
```

---

## Core Navigation

### Getting Started & Architecture
* **[[Getting Started|Getting-Started]]**: Step-by-step setup using Docker Compose, initial administration, and creating your first project.
* **[[Architecture & Tech Stack|Architecture-and-Tech-Stack]]**: Deep dive into the platform architecture, Next.js 16, PostgreSQL 17, Redis 7, Socket.IO, and sidecars.
* **[[Deployment & Configuration|Deployment-and-Configuration]]**: Production deployments, environment variables, reverse proxies, and backup strategies.

### Threat Modeling & Compliance
* **[[Threat Modeling & TARA|Threat-Modeling-and-TARA]]**: Building architectural threat models, STRIDE categorization, CWE linkage, risk scoring, measures, and evidence tracking.
* **[[Compliance & Standards|Compliance-and-Standards]]**: Managing regulatory requirements under the EU Cyber Resilience Act (CRA), IEC 62443 zone/conduit models, NIS-2, and BSI technical guidelines.
* **[[Project Versioning & Audit|Project-Versioning]]**: Immutable release snapshots, freezing TARA and SBOM states, and maintaining audit trails.

### Vulnerability Management & Operations
* **[[SBOM & Vulnerability Management|SBOM-and-Vulnerability-Management]]**: Ingesting SBOMs (CycloneDX & SPDX), OSV.dev lookup, VEX triage justifications, and periodic CVE monitoring.
* **[[CSAF Advisories & VEX Export|CSAF-Advisories-and-VEX]]**: Creating machine-readable CSAF 2.0 advisories and CycloneDX VEX files for disclosure and customer distribution.

### Enterprise & Administration
* **[[User & Team Management|User-Management-and-Collaboration]]**: Role-based access control (RBAC), Product Teams vs. Review Teams, real-time collaboration, and audit logs.
* **[[Single Sign-On (SSO)|Single-Sign-On-SSO]]**: Connecting enterprise identity providers via generic OIDC (Keycloak, Okta, Auth0) or Microsoft Entra ID.
* **[[REST API & Automation|REST-API-and-Automation]]**: Automating workflows with API tokens (`crc_*`), OpenAPI 3.1 docs, and CI/CD pipelines.

---

## Open Core Model

CyberRisk Canvas is built on an **Open Core** model:
- **Community (Free & Open Source)**: Complete visual architecture canvas, STRIDE threat modeling, risk assessment, IEC 62443 control mapping, real-time team collaboration, and self-hosted privacy.
- **Pro**: Project versioning & audit snapshots, SBOM import & OSV.dev triage, continuous CVE monitoring, cross-project Security Overview, CSAF 2.0 & VEX export, AI-assisted threat analysis (Claude), White-label PDF export, Single Sign-On (OIDC / Entra ID), and REST API automation.
