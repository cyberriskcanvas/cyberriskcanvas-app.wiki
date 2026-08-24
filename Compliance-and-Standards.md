# Compliance & Standards

CyberRisk Canvas connects technical threat modeling to cybersecurity regulations and industrial standards, with built-in mappings, assessment checklists, and structured exports for the EU Cyber Resilience Act (CRA), IEC 62443, NIS-2, and BSI Technical Guidelines.

---

## EU Cyber Resilience Act (CRA)

The EU Cyber Resilience Act mandates baseline cybersecurity requirements for all *Products with Digital Elements* (PDE) placed on the European market.

```mermaid
graph TD
    subgraph CRALifecycle ["CRA Lifecycle Requirements"]
        AnnexI["CRA Annex I Essential Requirements"]
        VulnMgmt["Vulnerability Handling & Disclosure"]
        SecDoc["Technical Documentation & SBOM"]
    end

    AnnexI -->|Mapped in Canvas| Measures["Security Measures & Evidence"]
    VulnMgmt -->|Handled in Operations| OSV["OSV.dev Triage & VEX"]
    SecDoc -->|Auto-Generated| CSAF["CSAF 2.0 & OSCAL Export"]
```

### Supported CRA Capabilities:
* **Annex I Section 1: Cybersecurity Properties**:
  * Default secure configurations, protection against unauthorized access, integrity protection, data confidentiality, minimized attack surfaces.
* **Annex I Section 2: Vulnerability Handling Requirements**:
  * Mandatory software bill of materials (SBOM) maintenance, periodic vulnerability remediation, secure update delivery, and zero-day disclosure mechanisms.
* **CRA Conformity Assessment Workflow**:
  * Track requirement fulfillment status (`Implemented`, `In Progress`, `Not Applicable`).
  * Link design artifacts, test reports, and verification documents as formal compliance evidence.
* **`security.txt` Generator (RFC 9116)**:
  * Generate standardized `security.txt` files defining security contact emails, PGP keys, vulnerability reporting policies, and hiring information.

---

## IEC 62443 (Industrial Automation & Control Systems)

CyberRisk Canvas natively implements the core concepts of **IEC 62443-3-2** (Risk Assessment & System Design) and **IEC 62443-4-2** (Technical Security Requirements for IACS Components).

### 1. Zone & Conduit Model
* **Zones**: Group system components with identical security requirements into defined security zones.
* **Conduits**: Model all communication pathways crossing zone boundaries, specifying network protocols, filtering firewalls, and encryption.

### 2. Security Levels (SL)
Each zone is assigned a **Target Security Level (SL-T)** from 1 to 4:
* **SL 1**: Protection against casual or coincidental violation.
* **SL 2**: Protection against intentional violation using simple means with low resources.
* **SL 3**: Protection against intentional violation using sophisticated means with moderate resources (hacktivists, industrial espionage).
* **SL 4**: Protection against intentional violation using sophisticated means with extended resources (state-sponsored APTs).

### 3. Foundational Requirements (FR 1 – FR 7)
Maps technical controls to the seven IEC 62443 foundational pillars:
1. **FR 1: Identification & Authentication Control (IAC)**
2. **FR 2: Use Control (UC)**
3. **FR 3: System Integrity (SI)**
4. **FR 4: Data Confidentiality (DC)**
5. **FR 5: Restricted Data Flow (RDF)**
6. **FR 6: Timely Response to Events (TRE)**
7. **FR 7: Resource Availability (RA)**

---

## BSI Technical Guidelines

CyberRisk Canvas integrates German Federal Office for Information Security (BSI) guidance:
* **BSI TR-03183 / TR-03183-2**: Technical guideline for Software Bill of Materials (SBOM) quality, validation, and vulnerability management.
* **BSI TR-03185**: Guidelines for secure software development life cycle (SDLC) in compliance with European regulations.

---

## NIST OSCAL Export

CyberRisk Canvas allows exporting compliance mappings and system security plans into the **NIST Open Security Controls Assessment Language (OSCAL)** format (JSON). This facilitates automated ingestion into governance, risk, and compliance (GRC) tools and continuous compliance pipelines.
