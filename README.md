# WGU Capstone (C769) — Riverbend Family Clinic (Fictional)
## Microsoft Sentinel SIEM Onboarding + Detection Engineering (GRC‑Focused)

### Overview
This repository contains my **WGU IT Capstone** work for **C769** using a **fictional healthcare organization**: **Riverbend Family Clinic**.
The capstone is structured as a **post‑assessment remediation project** that implements **Microsoft Sentinel (SIEM)** to centralize security monitoring, deploy baseline detections, and establish a repeatable incident triage workflow.

> **Academic / Fictional Notice:** This project is fictional and contains **no real patient data, no employer data, and no restricted information**.

### Problem Statement
Riverbend lacked centralized security log collection and correlation across identity, endpoints, and cloud activity. This increased investigation time, reduced visibility into suspicious behavior, and increased risk to operational continuity and ePHI handling.

### Proposed / Implemented Solution
- Enable **Microsoft Sentinel** in a Log Analytics workspace
- Configure **RBAC** using least privilege
- Onboard **priority data sources** (identity, endpoint, cloud, Windows security events)
- Deploy **baseline analytics rules** aligned to common healthcare threats
- Validate detections through controlled test scenarios and tune noise
- Deliver an incident triage **runbook/checklist** and basic reporting approach

### Key Documents
- **Task 1 (Topic Approval):** `docs/WGU_Task1_Topic_Approval_Form.pdf`
- **Task 2 (Proposal):** `docs/WGU_Task2_IT_Proposal.pdf`
- **Task 3 (Post‑Implementation Report):** `docs/WGU_Task3_Capstone_Report.pdf`

### Skills Demonstrated (GRC + Security Operations)
- Risk‑based remediation planning and documentation
- Security monitoring governance and audit‑ready artifacts
- SIEM onboarding strategy (Sentinel + Log Analytics)
- Detection engineering fundamentals (analytics rules + validation)
- Incident triage workflow design and handoff documentation

### Repository Layout
- `docs/` — WGU Task PDFs
- `artifacts/` — Implementation checklists, detection catalog, runbook excerpts, outcomes
- `references/` — Source list (APA‑style)

### Disclaimer
This repository is for academic/portfolio purposes. Do not use it to access or test systems without written authorization.
