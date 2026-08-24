# Threat Modeling & TARA

**Threat Analysis and Risk Assessment (TARA)** is the core methodology implemented in CyberRisk Canvas. It enables product security and engineering teams to model system architectures, identify potential attack vectors using **STRIDE**, estimate risk levels, and define actionable security controls.

---

## Visual Architecture Canvas

The visual canvas is an interactive workspace where you model your system topology:

```mermaid
graph LR
    subgraph CloudZone ["Enterprise Cloud Zone"]
        Cloud["Cloud API Server"]
    end

    subgraph ControlZone ["Industrial Control Zone"]
        GW["Edge IoT Gateway"]
        PLC["Programmable Logic Controller"]
    end

    subgraph FieldZone ["Field Device Zone"]
        Sensor["Analog Sensor / Actuator"]
    end

    Cloud <-->|TLS 1.3 / MQTT Conduit| GW
    GW <-->|Modbus TCP Conduit| PLC
    PLC <-->|4-20mA Fieldbus| Sensor
```

### Canvas Elements
* **Components / Nodes**:
  * *Compute & Control*: Microcontroller (MCU), ECU, Industrial PC (IPC), PLC, Edge Gateway.
  * *Cloud & Services*: Cloud Backend, Database, Mobile App, Third-Party API.
  * *Peripherals*: Actuator, Sensor, HMI, Smart Meter.
* **Trust Boundaries & Zones**:
  * Enclose components into logical or physical trust tiers (e.g. *Field Zone*, *Control Zone*, *DMZ*, *Cloud*).
  * Assign **IEC 62443 Security Levels** (SL-Target from SL 1 to SL 4).
* **Data Flows & Conduits**:
  * Connect components and cross trust boundaries.
  * Define protocols (e.g. `HTTPS`, `OPC UA`, `CAN bus`, `BLE`, `MQTT`), encryption status, and authentication mechanisms.

---

## STRIDE Threat Classification

CyberRisk Canvas natively integrates the Microsoft STRIDE threat classification model. Threats can be identified manually, imported from the **Threat Library**, or suggested via **Claude AI (Pro)**:

| STRIDE Category | Security Property Violated | Example System Threat |
| :--- | :--- | :--- |
| **S - Spoofing** | Authenticity | Attacker impersonates an authorized telemetry gateway to inject malicious sensor data. |
| **T - Tampering** | Integrity | Man-in-the-Middle modification of firmware binaries during over-the-air (OTA) updates. |
| **R - Repudiation** | Non-repudiation | An operator disables safety alarms without audit logging, denying the action. |
| **I - Information Disclosure** | Confidentiality | Encryption keys or customer PII transmitted in plaintext over unencrypted Modbus conduits. |
| **D - Denial of Service** | Availability | Flooding industrial network switches with broadcast storms, halting production lines. |
| **E - Elevation of Privilege** | Authorization | Exploiting a buffer overflow in an edge service to gain root shell access on an ECU/PLC. |

---

## Risk Scoring Matrix & Evaluation

CyberRisk Canvas calculates risk using a standardized **Likelihood &times; Impact** matrix, supporting both **Initial Risk** and **Residual Risk** (post-mitigation):

```
+-------------------------------------------------------------+
|                     RISK MATRIX                             |
|                                                             |
| Impact \ Likelihood | Low (1)    | Medium (2) | High (3)    |
| ------------------- | ---------- | ---------- | ----------- |
| Critical (4)        | Medium (4) | High (8)   | Critical(12)|
| High (3)            | Low (3)    | Medium (6) | High (9)    |
| Medium (2)          | Low (2)    | Medium (4) | Medium (6)  |
| Low (1)             | Low (1)    | Low (2)    | Low (3)     |
+-------------------------------------------------------------+
```

### Risk Evaluation Parameters
* **Likelihood Criteria**:
  * *Low*: Requires physical access, specialized laboratory equipment, or zero-day exploits.
  * *Medium*: Attack feasible over local network / adjacent access with known tools.
  * *High*: Remotely exploitable over public internet with automated tooling.
* **Impact Criteria**:
  * *Low*: Minor operational inconvenience, no safety or regulatory impact.
  * *Medium*: Localized denial of service, temporary data inconsistency.
  * *High*: Substantial financial loss, non-compliance with EU CRA / NIS-2.
  * *Critical*: Physical safety hazards, plant shutdown, complete loss of cryptographic root-of-trust.

---

## Risk Treatment & Security Measures

Every identified threat must be assigned a risk treatment strategy:

1. **Mitigate**: Apply technical or organizational security controls to reduce risk to an acceptable residual level.
2. **Accept**: Formally accept the risk with documentation and justification.
3. **Transfer**: Transfer the risk (e.g., cyber insurance, outsourcing component maintenance).
4. **Avoid**: Alter architecture or eliminate features to eradicate the vulnerability source.

### Evidence & Documentation Tracking
* Attach security controls directly from predefined standards (e.g. **IEC 62443-4-2**, **ISO 21434**, **CRA Annex I**).
* Upload and link PDF evidence files (e.g. penetration test reports, code review sign-offs, static analysis exports) directly to measures.

---

## Attack Path Visualization (Pro)

The attack path visualizer automatically analyzes canvas topologies to highlight transitive compromise paths:
* Calculates exposure vectors crossing unauthenticated conduits into high-security zones.
* Identifies single points of failure (SPOFs) in safety-critical partitions.

---

## Threat Library

Teams can build and curate a reusable catalogue of threat patterns:
* Categorize threats by component type (e.g., `Gateway`, `PLC`, `CAN Controller`).
* Link predefined CWE IDs and mitigation recommendations.
* Quickly apply standard threats to new canvas components across projects.
