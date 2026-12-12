# Microsoft 365 Administrator Training

Training materials, study notes, hands-on labs, and knowledge checks for the **Microsoft 365 Administrator Training** program.

- **Format:** Concepts, Portal Walkthroughs, and Hands-On Labs
- **Duration:** 30 minutes per session, 3 days per week
- **Session Flow:** `Concept -> Portal Demo -> Scenario -> Question`
- **Ground Rule:** Use dedicated lab tenants only — **never test in production**.

---

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── CONTRIBUTING.md
├── slides/
│   └── Microsoft-365-Administrator-Training.pptx
├── docs/
│   ├── 01-cloud-and-licensing.md
│   ├── 02-identity-and-admin-centers.md
│   ├── 03-collaboration-and-security.md
│   ├── 04-intune-endpoint-management.md
│   └── knowledge-check.md
└── labs/
    └── lab-guide.md
```

---

## Program Agenda

| Module | Topic | Key Focus Areas | Notes |
| :--- | :--- | :--- | :--- |
| 1 | Cloud Fundamentals | Cloud types, IaaS, PaaS, SaaS, shared responsibility | [Cloud & Licensing](docs/01-cloud-and-licensing.md) |
| 2 | M365 Subscription Plans | Business, Enterprise, Frontline, and Office 365 plans | [Cloud & Licensing](docs/01-cloud-and-licensing.md) |
| 3 | Users, Groups & Roles | User/group types, dynamic membership, RBAC, PIM | [Identity & Admin Centers](docs/02-identity-and-admin-centers.md) |
| 4 | Microsoft Entra ID | App Registrations vs. Enterprise Apps, AuthN/AuthZ, device states | [Identity & Admin Centers](docs/02-identity-and-admin-centers.md) |
| 5 | Microsoft 365 Admin Center | Central hub, Service Health, Message Center, reports | [Identity & Admin Centers](docs/02-identity-and-admin-centers.md) |
| 6 | Exchange Admin Center | Recipients, shared mailbox permissions, SPF/DKIM/DMARC, Message Trace | [Collaboration & Security](docs/03-collaboration-and-security.md) |
| 7 | SharePoint & OneDrive | Team sites vs. personal work files, quotas, external sharing | [Collaboration & Security](docs/03-collaboration-and-security.md) |
| 8 | Teams Admin Center | Channels, External Access vs. Guest Access, policies | [Collaboration & Security](docs/03-collaboration-and-security.md) |
| 9 | Defender & Purview | Incidents, EDR, triage workflow, DLP, sensitivity labels, eDiscovery | [Collaboration & Security](docs/03-collaboration-and-security.md) |
| 10 | Intune Fundamentals | Supported OS, MDM vs. MAM, groups & assignment filters | [Intune Endpoint Management](docs/04-intune-endpoint-management.md) |
| 11 | Intune Practical Admin | Autopilot, ADE, policies, Update Rings, Win32 apps, remote actions | [Intune Endpoint Management](docs/04-intune-endpoint-management.md) |

---

## Quick Reference: Common Misconceptions

- **License != Admin Role:** Assigning a Microsoft 365 license gives a user access to services, not administrative permissions.
- **Entra Join != Intune Enrolled:** A device can be registered or joined in Microsoft Entra ID without being enrolled in Intune MDM (unless automatic MDM enrollment is configured).
- **M365 Group != Security Group:** Microsoft 365 Groups are for collaboration (Teams, SharePoint, shared mailbox); Security Groups are used for permissions, Conditional Access, and Intune policy targeting.

---

## Getting Started

1. Download or clone this repository.
2. Open [`slides/Microsoft-365-Administrator-Training.pptx`](slides/Microsoft-365-Administrator-Training.pptx) for the presentation deck.
3. Follow the step-by-step exercises in [`labs/lab-guide.md`](labs/lab-guide.md) using a dedicated lab tenant.
4. Test your understanding with [`docs/knowledge-check.md`](docs/knowledge-check.md).
