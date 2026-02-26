# Sentinel Data Sources & Onboarding Checklist (Fictional)

**Project:** Riverbend Family Clinic (Fictional) — Microsoft Sentinel SIEM Onboarding  
**Purpose:** Track prioritized connectors, why they matter, and validation steps.

## Prioritized Data Sources (3–5)
| Data Source / Connector | Why it matters | Validation (what “good” looks like) | Owner | Status |
|---|---|---|---|---|
| Microsoft Entra ID (Sign‑in Logs) | Detect risky sign‑ins, brute force, anomalous sign‑in patterns | `SigninLogs` table populates; event counts and last ingestion timestamps confirmed | Cloud Admin | Planned |
| Microsoft Entra ID (Audit Logs) | Detect admin changes, role assignments, policy changes | `AuditLogs` table populates; recent admin actions visible | Cloud Admin | Planned |
| Microsoft Defender for Endpoint Alerts | Endpoint malware/behavioral alerts; high investigation value | Defender alerts visible in Sentinel; entity mapping to device/user | Cloud Admin | Planned |
| Microsoft 365 Unified Audit Log | Mailbox rules, suspicious file sharing, audit trail for cloud activity | M365 audit events visible; searchable for user actions | Cloud Admin | Planned |
| Windows Security Events (AMA + DCR) | Logon failures, new services, privilege use, lateral movement indicators | Security events tables populated; DCR scope validated | Cloud Admin | Planned |

## Validation Notes
- Onboarding order should be risk‑based: **Identity → Endpoint → Cloud audit → Windows events**.
- Capture screenshots or export evidence after each connector is validated.
