# User Management & Collaboration

CyberRisk Canvas is built for multi-user collaboration across product engineering teams, security champions, and cross-functional audit/compliance review boards.

---

## User Roles & Permissions

CyberRisk Canvas implements a two-tier Role-Based Access Control (RBAC) structure at the system and team level:

### System Roles
* **`Admin`**:
  * Full access to system settings, license management, and audit logs.
  * Can create, edit, or delete any user, team, or project across the instance.
  * Access to the cross-project **Security Overview** (`/security`).
* **`User`**:
  * Access to projects belonging to their assigned teams.
  * Can manage their own profile and personal API tokens.

### Team Types & Team Roles
Teams organize users and scope access to projects:

```mermaid
graph TD
    subgraph OrgStructure ["Organization Structure"]
        Admin["System Admin"]
        ProdTeam["Product Team (e.g. Firmware Unit)"]
        RevTeam["Review Team (e.g. Corporate PSIRT / CISO)"]
    end

    subgraph ProjectsSub ["Projects"]
        ProjA["Project: Smart Meter v2"]
        ProjB["Project: Telematics Gateway"]
    end

    Admin --> ProdTeam
    Admin --> RevTeam
    ProdTeam -->|Full Edit & TARA Access| ProjA
    RevTeam -->|Cross-Project Review & Security Overview| ProjA
    RevTeam -->|Cross-Project Review & Security Overview| ProjB
```

* **Product Teams (`type: product`)**:
  * Dedicated to a specific product or engineering division.
  * Members can create, edit, and freeze projects assigned to the team.
* **Review Teams (`type: review`)**:
  * For internal security auditors, compliance officers, and PSIRT teams.
  * Members gain read/review access across projects and access to the global **Security Overview** dashboard for unified vulnerability triage.

| Permission | Admin | Team Lead | Team Member | Non-Member |
| :--- | :---: | :---: | :---: | :---: |
| Instance & License Config | ✅ | ❌ | ❌ | ❌ |
| Create / Delete Users & Teams | ✅ | ❌ | ❌ | ❌ |
| View System Audit Logs | ✅ | ❌ | ❌ | ❌ |
| Access Global Security Overview | ✅ | Review Team Only | Review Team Only | ❌ |
| Create / Edit Team Projects | ✅ | ✅ | ✅ | ❌ |
| Freeze Project Versions | ✅ | ✅ | ✅ | ❌ |
| Manage Team Threat Library | ✅ | ✅ | ✅ | ❌ |

---

## Real-Time Canvas Collaboration

Multiple engineers can collaborate on the same architecture diagram simultaneously in real-time.

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Security Engineer (Alice)
    actor Bob as Systems Architect (Bob)
    participant App as Next.js Web App
    participant WS as Socket.IO + Redis Broker

    Alice->>App: Move Node / Add Trust Boundary
    App->>WS: Broadcast Diagram Action (room: project_id)
    WS-->>Bob: Update Canvas in Real-Time
    Bob->>App: Add STRIDE Threat on Conduit
    App->>WS: Broadcast Threat Creation
    WS-->>Alice: Render Threat Marker & Update Score
```

### Real-Time Features:
* **Live Node & Edge Updates**: Component positions, connections, and metadata update instantly across all active sessions.
* **Presence & Multi-Cursor Awareness**: See who is currently viewing or editing the diagram.
* **Conflict Resolution**: Handled via Redis Pub/Sub room isolation.

---

## Security Audit Logging

For enterprise compliance and ISO 27001 / IEC 62443 audit requirements, all security-sensitive actions are recorded in the immutable `audit_log` table:

* User creation, role modifications, and account deletions.
* Team assignment changes and project ownership transfers.
* License validation and renewal events.
* Version freezing and document deletion.

> [!NOTE]
> Audit log records store snapshot copies of actor emails and IDs so that audit trails remain intact even if a user account is subsequently removed.
