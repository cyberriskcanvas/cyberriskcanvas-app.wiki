# CSAF Advisories & VEX Export

The EU Cyber Resilience Act (CRA) and current product security standards mandate structured, machine-readable vulnerability disclosures and exploitability exchanges. CyberRisk Canvas provides native support for **CSAF 2.0 (Common Security Advisory Framework)** and **CycloneDX VEX 1.4**.

---

## What is CSAF 2.0?

**CSAF (Common Security Advisory Framework) 2.0** is the OASIS open standard for machine-readable security advisories. It allows manufacturers, CSIRTs, and software vendors to issue automated vulnerability notifications that enterprise customers can ingest into their SIEM, SOAR, or vulnerability scanners.

```mermaid
graph LR
    subgraph CRCCore ["CyberRisk Canvas"]
        Triage["Vulnerability Triage & VEX Status"]
        Profile["CSAF Publisher Profile"]
        Wizard["CSAF Advisory Wizard"]
    end

    subgraph StdOutput ["Standardized Output"]
        CSAFDoc["CSAF 2.0 JSON Advisory (oasis-open)"]
        VEXDoc["CycloneDX VEX 1.4 JSON"]
    end

    subgraph ConsumerSys ["Consumer Systems"]
        SIEM["Enterprise SIEM (e.g. Microsoft Sentinel)"]
        Customer["Customer Vulnerability Management Tool"]
        BSI["BSI / ENISA CSIRT Portals"]
    end

    Triage --> Wizard
    Profile --> Wizard
    Wizard --> CSAFDoc
    Wizard --> VEXDoc

    CSAFDoc --> SIEM
    CSAFDoc --> Customer
    CSAFDoc --> BSI
```

---

## Publisher Profile Configuration

Before generating CSAF advisories, define your organizational publisher identity under **User Profile / Settings**:

* **Publisher Name**: Legal entity issuing the advisory (e.g. `Acme Industrial Systems GmbH`).
* **Publisher Namespace**: Authoritative URI / URL of the publisher (e.g. `https://acme.example.com`).
* **Publisher Category**:
  * `vendor` (Standard equipment/software manufacturer)
  * `coordinator` (CERT / CSIRT coordination body)
  * `discoverer` (Security researcher / finder)
* **Issuing Authority**: Legal statement or certificate authority details.
* **Contact Details**: Security contact email (e.g. `psirt@acme.example.com`) or PGP key URI.

---

## CSAF Advisory Wizard

The **CSAF Advisory** tab inside your project aggregates all vulnerabilities discovered across all versions of the project.

### 5-Step Advisory Creation:
1. **Document Tracking**:
   * Advisory Title (e.g. `Advisory: OpenSSL Vulnerability in Edge Gateway v1.0`).
   * Tracking ID (e.g. `ACME-2025-001`).
   * Release & Update timestamps.
   * Document Status (`draft`, `final`, `interim`).
2. **Product Identification**:
   * Product Name, Version IDs, and PURLs.
3. **Vulnerability Selection**:
   * Select which CVEs / OSV records to include in the disclosure.
4. **VEX Statements & Justifications**:
   * Verify exploitability statuses (`affected`, `not_affected`, `fixed`, `under_investigation`).
   * Attach workarounds, remediation patches, or impact justifications.
5. **Export & Distribution**:
   * Download the validated **CSAF 2.0 JSON** file.
   * Download the accompanying **CycloneDX VEX 1.4 JSON** file.

---

## Programmatic CSAF Export via REST API

You can export CSAF advisories directly in automated release pipelines using the REST API:

```bash
curl -X GET "https://your-instance.example.com/api/projects/PROJECT_ID/csaf" \
  -H "Authorization: Bearer crc_your_api_key" \
  -o csaf-advisory.json
```

See [[REST API & Automation|REST-API-and-Automation]] for details.
