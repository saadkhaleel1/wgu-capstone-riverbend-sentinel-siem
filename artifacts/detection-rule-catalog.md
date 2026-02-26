# Detection Rule Catalog (Initial Analytics Rules)

**Project:** Riverbend Family Clinic (Fictional) — Microsoft Sentinel  
**Goal:** Convert centralized logs into actionable incidents for triage.

| Rule Name | Threat Focus | Severity | Primary Data Source | Validation Notes |
|---|---|---:|---|---|
| Repeated Failed Sign‑ins | Password spray / brute-force | Medium | Entra ID Sign‑in Logs | Validated (tuned). Threshold + suppression adjusted to reduce false positives. |
| Privileged Role Change | Privilege misuse | High | Entra ID Audit Logs | Validated. Entity mapping includes initiator and target account. |
| Anomalous Sign‑in Pattern | Suspicious identity access | High | Entra ID Sign‑in Logs | Validated using sign‑in telemetry correlation. |
| Defender High‑Severity Alert | Endpoint threat activity | High | Defender for Endpoint | Validated. Alerts forwarded and visible as Sentinel incidents. |
| Multiple User Lockouts | Credential abuse behavior | Medium | Windows Security Events / Identity | Validated. Grouping reduces duplicate incidents. |
