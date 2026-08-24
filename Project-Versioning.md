# Project Versioning & Audit Snapshots

In compliance-driven industries (automotive, medical, industrial automation, critical infrastructure), security assessments must maintain an immutable historical record matching every released hardware and software version.

CyberRisk Canvas implements an explicit **Project Versioning** model designed specifically for EU CRA and IEC 62443 compliance audits.

---

## The Version Lifecycle Model

Each project maintains an active work-in-progress version alongside frozen, immutable historical snapshots:

```text
Project (e.g., "Edge Gateway Pro")
 ├── Version 1 (Frozen) ─── [Released Q1 2025] ── Immutable TARA Canvas + SBOM v1.0.0
 ├── Version 2 (Frozen) ─── [Audit Pass Q3 2025] ─ Immutable TARA Canvas + SBOM v1.1.0
 └── Version 3 (Active) ─── [Work in Progress] ── Live Canvas Editing + SBOM v2.0.0-rc
```

```mermaid
stateDiagram-v2
    [*] --> ActiveVersion: Create Project (v1 Active)
    ActiveVersion --> ActiveVersion: Edit Canvas (TARA)
    ActiveVersion --> ActiveVersion: Upload & Triage SBOM
    ActiveVersion --> ActiveVersion: Attach Evidence & Measures
    
    ActiveVersion --> FrozenVersion: Freeze Version (e.g. "Release 1.0")
    FrozenVersion --> NextActiveVersion: Auto-generate v(n+1) Active
    NextActiveVersion --> NextActiveVersion: Continue iterative engineering
```

---

## Freezing a Version

When a product release reaches an audit milestone or production shipment:

1. Navigate to the top-bar **Versioning** dropdown in your project.
2. Click **Freeze Current Version**.
3. Provide an audit label (e.g. `Release 1.0.0 (CRA Conformity)` or `IEC 62443 SL-2 Final Assessment`).
4. Enter the authorized reviewer's name.
5. Click **Confirm & Freeze**.

### What happens during a Freeze?
* **Immutable Snapshot**: The entire diagram topology, STRIDE threats, risk matrix values, and mitigation controls are serialized and locked into a `DiagramVersion` record.
* **SBOM Lock**: The associated SBOM component list and VEX triage justifications are permanently bound to this version.
* **Read-Only Mode**: Historical frozen versions can be viewed and reviewed at any time by auditors but cannot be modified.
* **Auto-Forking Active Version**: A new active version ($v_{n+1}$) is initialized with a copy of the architecture canvas so engineering can continue without disrupting past audits.

---

## Global vs. Version-Scoped Data

| Data Scope | Version-Scoped (Snapshot per Release) | Project-Scoped (Global Across Versions) |
| :--- | :--- | :--- |
| **Architecture Canvas & Nodes** | ✅ Yes | |
| **STRIDE Threat Modeling** | ✅ Yes | |
| **Risk Matrix & Treatments** | ✅ Yes | |
| **SBOM Components & PURLs** | ✅ Yes | |
| **VEX Vulnerability Triage** | ✅ Yes | |
| **Compliance Evidence Files** | ✅ Yes | |
| **CSAF Security Advisories** | | ✅ Yes (Aggregates history) |
| **Team Members & Permissions** | | ✅ Yes |
| **API Keys & Integrations** | | ✅ Yes |

---

## Audit-Ready PDF Reports (Pro)

Frozen versions can be exported to branded, audit-ready PDF documents containing:
* Executive summary and product classification
* Architecture diagram with trust boundaries and zones
* STRIDE threat catalogue with initial & residual risk ratings
* IEC 62443 / CRA compliance checklist and verification evidence
* Complete SBOM component inventory with VEX justifications
* Company logo and custom header/footer metadata
