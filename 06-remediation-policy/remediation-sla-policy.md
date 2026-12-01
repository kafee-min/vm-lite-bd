# Vulnerability Remediation SLA Policy (template)

**Version:** 0.1 (draft) · **Date:** 30 November 2026 · **Owner:** [CISO or IT security lead]
**Applies to:** all servers, container images, applications and network devices of the organisation.

> **What is required and what is my design choice?**
> *Required by Bangladesh Bank:* critical security patches within one month (Cybersecurity Framework clause 4.1.4.12); regular vulnerability assessment (Framework 4.1.8.12; ICT Guideline 6.2.1 and 6.2.2); documented patch management with time frames per patch category (Framework 4.1.8.7; ICT Guideline 5.11.1).
> *My design choices (not regulations):* the scoring weights, the 70 and 50 thresholds, and the 7 / 30 / 90 day deadlines. Adjust them to your organisation and have management approve them.

## 1. Purpose

Define how vulnerabilities are scored, how fast they must be fixed, who is responsible, and how fixes are verified.

## 2. Scoring

Each finding receives a **priority score from 0 to 100**:

`Priority = (CVSS / 10 × 40) + (EPSS × 30) + (Asset criticality / 5 × 30)`

- **CVSS:** technical severity (0 to 10) from the vulnerability database.
- **EPSS:** estimated probability that the vulnerability is exploited in the next 30 days (0 to 1), from FIRST.org.
- **Asset criticality:** 1 (minor) to 5 (outage or breach stops the bank or loses customer money), set in the asset inventory and reviewed regularly (Framework 3.1.1.9).

## 3. Remediation deadlines

| Band | Priority score | Fix within |
|---|---|---|
| URGENT | 70 or more | **7 days** |
| HIGH | 50 to 69.9 | **30 days** |
| NORMAL | below 50 | **90 days** |

**Regulatory cap:** any finding whose vendor severity is CRITICAL must be fixed within **30 days** at most, even if its score puts it in the NORMAL band (Framework 4.1.4.12). In the lab data this tightened 10 findings.

Deadlines run from the date the finding is first reported.

## 4. When no fix exists, or a fix cannot be applied

Patching is not always possible (no vendor patch, end-of-life software, a system that cannot go offline). The finding must then be handled by one of:

1. **Compensating controls** within the same deadline: turn off the affected service, restrict network access with firewall rules, increase monitoring, raise staff awareness (ICT Guideline 6.1.5).
2. **A documented exception** following the patch exception procedure (ICT Guideline 5.11.4), approved by the **risk owner**, with an end date and a re-review (Framework 3.1.4.10 on risk ownership).
3. **Replacement or migration** of end-of-life systems. The ICT Guideline says end-of-life libraries should not be used (6.1.7) and the asset inventory should record end-of-support and end-of-life dates (5.1.2.2).

An exception never changes the score. It only records who accepted the risk and until when.

## 5. Roles

| Role | Responsibility |
|---|---|
| CISO / IT security lead | Runs scans, maintains scores, reports status and KPIs |
| Asset owner | Sets criticality, approves downtime for patching |
| IT operations | Tests and applies fixes (patches are tested before production: Framework 4.1.8.8; ICT Guideline 5.11.2) |
| Management | Approves this policy and any risk acceptance |

## 6. Scanning schedule

| Activity | Frequency | Source |
|---|---|---|
| Internal vulnerability scan | At least every 6 months (**monthly recommended** for small teams using free tools) | ICT Guideline 6.2.2 |
| Scan after significant change | After new systems, topology or firewall changes, upgrades | ICT Guideline 6.2.1 |
| Rescan until high-risk items are resolved | Until closed | ICT Guideline 6.2.2 |
| Independent scan of critical systems | Yearly | ICT Guideline 6.2.3 |
| Penetration test | Yearly and after major change | ICT Guideline 6.2.7; Framework 5.1.2.25 |

## 7. Verification and closure

A finding is **closed only after a rescan shows it is gone**, or after an approved exception is recorded. Keep the rescan output as evidence.

## 8. Reporting and KPIs

Report monthly to management. The Framework names "reduction of critical vulnerabilities over time" as a KPI (clause 7.1.2.4). Suggested measures:

- Open findings by band (URGENT / HIGH / NORMAL)
- Percentage fixed within deadline
- Average days to fix, per band
- Number of active exceptions and their end dates
- Share of assets running unsupported software

## 9. Review

Review this policy at least once a year and after any major incident.
