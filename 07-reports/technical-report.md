# VM-Lite BD: Technical Report

**Date:** 30 November 2026 · **Author:** Kafee bin Mahbub · **Status:** draft, lab study

## 1. Purpose and scope

Show that a small financial institution can run risk-based vulnerability management with free tools, and map the results to Bangladesh Bank's requirements. Scope: two container images standing in for a fictional bank's **Core Banking DB** (criticality 5) and **Internal HR Server** (criticality 2). Web application and configuration testing are not yet included.

## 2. Method

| Item | Detail |
|---|---|
| Lab | MacBook Air M1, 8 GB RAM, Docker Desktop, own machine only |
| Scanner | Trivy 0.76, vulnerability scanner only, severities HIGH and CRITICAL |
| Core Banking DB | `mysql:5.7`, Oracle Linux 7.9, scanned 29 Nov 2026 |
| Internal HR Server | `nginx:1.18`, Debian 10.9, scanned 30 Nov 2026 |
| Exploitation data | FIRST.org EPSS, file dated 28 Nov 2026 |
| Standards | OWASP Top 10:2025, NIST CSF 2.0, NIST SP 800-53 Rev. 5, Bangladesh Bank Cybersecurity Framework v1.0 (2026), Bangladesh Bank ICT Security Guideline v4.0 (2023) |

Scoring: `Priority = CVSS/10 × 40 + EPSS × 30 + Criticality/5 × 30`. Bands: 70 or more = 7 days, 50 to 69.9 = 30 days, below 50 = 90 days. CRITICAL-severity findings are capped at 30 days. See the [methodology](../04-risk-scoring/methodology.md).

## 3. Results

### 3.1 Overview

| | Core Banking DB | Internal HR Server | Total |
|---|---|---|---|
| Findings | 110 | 189 | **299** |
| Vendor severity CRITICAL / HIGH | 5 / 105 | 42 / 147 | 47 / 252 |
| Band URGENT / HIGH / NORMAL | 3 / 100 / 7 | 5 / 46 / 138 | 8 / 146 / 145 |
| Average priority score | 60.6 | 47.5 | |
| Vendor fix available | 110 | 156 (33 have none) | 266 |

299 rows cover **220 distinct vulnerability IDs** (the same CVE appears under several packages). After the 30-day cap for CRITICAL-severity findings: **8** findings at 7 days, **156** at 30 days, **135** at 90 days. The cap tightened 10 findings.

### 3.2 Findings by type

| Type | Core Banking DB | Internal HR Server |
|---|---|---|
| C1 OS core library | 13 | 62 |
| C2 Cryptography / TLS / auth library | 13 | 43 |
| C3 Network / parsing / media library | 12 | 84 |
| C4 Language runtime / dependency | 72 | 0 |

### 3.3 The 8 urgent findings

| CVE | Package | Asset | CVSS | EPSS | Score | Fix available |
|---|---|---|---|---|---|---|
| CVE-2021-3711 | libssl1.1 | Internal HR Server | 9.8 | 88.6% | 77.8 | Yes |
| CVE-2021-3711 | openssl | Internal HR Server | 9.8 | 88.6% | 77.8 | Yes |
| CVE-2024-2961 | glibc | Core Banking DB | 8.8 | 39.0% | 76.9 | Yes |
| CVE-2024-2961 | glibc-common | Core Banking DB | 8.8 | 39.0% | 76.9 | Yes |
| CVE-2023-50387 | libsystemd0 | Internal HR Server | 7.5 | 100.0% | 72.0 | No |
| CVE-2023-50387 | libudev1 | Internal HR Server | 7.5 | 100.0% | 72.0 | No |
| CVE-2023-44487 | libnghttp2-14 | Internal HR Server | 7.5 | 94.0% | 70.2 | Yes |
| CVE-2025-6965 | sqlite | Core Banking DB | 9.8 | 2.8% | 70.0 | Yes |

### 3.4 CVSS-only versus risk-based

- **59 findings** have CVSS 9.0 or higher (43 on the HR server, 16 on the core DB). Their median EPSS is **2.8%**, and 50 of the 59 are below 5%.
- Under the risk-based score only **3 of the 59** are URGENT; 47 are HIGH and 9 are NORMAL.
- **5 of the 8 urgent findings have CVSS below 9** (8.8 and 7.5), driven by very high EPSS values (for example CVE-2023-50387 at 99.99% and CVE-2023-44487 at 94.0%).
- **Asset criticality matters:** the largest upward moves are findings on the core DB with only moderate CVSS (for example CVE-2023-0286 in `cryptography`, CVSS 7.4, moved from CVSS-rank 260 to priority-rank 40). The largest downward moves are CVSS 9.8 findings on the low-criticality HR server with low EPSS (around 2%).

Because of rank ties (see methodology), the band comparison above is more reliable than single rank numbers.

## 4. Control mapping summary

All C1 to C4 findings fall under **OWASP A03:2025 Software Supply Chain Failures** (C2 also A04 Cryptographic Failures). Key Bangladesh Bank references:

| Topic | Framework 2026 | ICT Guideline v4.0 |
|---|---|---|
| Patch within one month (critical) | 4.1.4.12 | 5.11.1, 5.8.4 |
| Vulnerability management plan | 4.1.6.16 | 6.1.1 to 6.1.6 |
| Regular vulnerability assessment | 4.1.8.12 | 6.2.1, 6.2.2 |
| Risk score from threat, vulnerability, likelihood, impact | 3.1.4.6 | 3.2 (ICT risk assessment) |
| End-of-life software | 3.1.1.5, 4.1.4.9 | 5.1.2.2, 6.1.7(b)(x), 6.1.5 |
| KPI: fewer critical vulnerabilities over time | 7.1.2.4(b) | n/a |

Full table: [control mapping](../05-control-mapping/control-mapping.md).

## 5. Findings of special note

1. **Both base operating systems are end-of-life.** Trivy warns detection "may be insufficient", so counts are likely understated.
2. **Two urgent findings have no vendor fix** (CVE-2023-50387 in `libsystemd0` and `libudev1`). They need compensating controls (ICT Guideline 6.1.5).
3. **89% of findings have a vendor fix.** Rebuilding on supported images removed 64% of all findings in the rescan (section 7).
4. **After updating, 71 of the 72 remaining HR-server findings have no vendor fix yet.** They need compensating controls, not patches.

## 6. Recommendations

See the [executive summary](executive-summary.md) and the [SLA policy](../06-remediation-policy/remediation-sla-policy.md).

## 7. Remediation verification (rescan after updating)

### 7.1 Method

Both images were replaced with their current tags and rescanned on 30 Nov 2026 with the same Trivy options and the same scoring (EPSS file of 28 Nov 2026).

| System | Before | After |
|---|---|---|
| Core Banking DB | `mysql:5.7`, Oracle Linux 7.9 (end-of-life), Intel build under emulation | `mysql:lts`, Oracle Linux 9.9, native ARM build, image created 23 Nov 2026 |
| Internal HR Server | `nginx:1.18`, Debian 10.9 (end-of-life), Intel build under emulation | `nginx:stable`, Debian 13.8, native ARM build, image created 24 Nov 2026 |

The scan output of both new images carries no end-of-support flag (the old ones were reported as no longer supported), but confirm this against the distributor's support dates before relying on it.

### 7.2 Results

| Metric | Core DB before | Core DB after | HR server before | HR server after | Total before | Total after | Change |
|---|---|---|---|---|---|---|---|
| Findings | 110 | 35 | 189 | 72 | 299 | **107** | -64% |
| URGENT (7 days) | 3 | 1 | 5 | 0 | 8 | **1** | -88% |
| HIGH (30 days) | 100 | 34 | 46 | 1 | 146 | 35 | -76% |
| NORMAL (90 days) | 7 | 0 | 138 | 71 | 145 | 71 | -51% |
| Total risk points (sum of scores) | 6,663 | 2,128 | 8,980 | 3,088 | 15,643 | **5,216** | -67% |
| Vendor fix available | 110 | 35 | 156 | 1 | 266 | 36 | |
| No vendor fix yet | 0 | 0 | 33 | 71 | 33 | 71 | |

The workbook sheets **After** and **Before vs After** reproduce these numbers with live formulas. After the 30-day cap for CRITICAL-severity findings, the after-scan deadlines are: 1 finding at 7 days, 35 at 30 days, 71 at 90 days.

### 7.3 What remains

**Core Banking DB (35 findings).** The operating system packages are clean (0 findings). All 35 are in bundled components:

- 26 in the `gosu` helper binary (built with Go 1.24.6)
- 9 in Python libraries inside MySQL Shell (`urllib3` 4, `cryptography` 3, `certifi` 1, `pyOpenSSL` 1)

All have a fixed version available upstream, but fixing them needs a rebuilt image from the publisher or your own build, not an operating system update. 28 of the 35 were also in the "before" scan. The one urgent item is **CVE-2025-68121** (Go `stdlib`, CVSS 10.0, EPSS 0.9%, score 70.3). It clears the 70 threshold because of its CVSS and the asset's criticality, not because of exploitation likelihood.

**Internal HR Server (72 findings, 30 distinct CVEs).** None of the 189 earlier findings appear again; these are all newer CVEs (69 of 72 have 2026 IDs). 71 have no vendor fix yet (63 marked "affected", 7 "fix deferred", 1 "will not fix"). The highest score is 51.4 (CVE-2026-6653 in `libxml2`, CVSS 9.8, no fix).

### 7.4 Interpretation

- Updating removes the operating-system-level findings and takes the urgent list from 8 to 1.
- It does **not** remove all risk. Bundled components need rebuilt images, and the 71 findings without a fix need **compensating controls or an approved exception** (SLA policy section 4; ICT Guideline 6.1.5).
- The **average** score is a poor measure of improvement here: for the Core DB it moved from 60.6 to 60.8 because the findings that remain are high-severity ones on a critical asset. Use counts, bands and total risk points instead.

### 7.5 Caveats

- This is an **upgrade to newer major versions**, not a patch in place. A real bank would have to test application compatibility first.
- The "before" scans used Intel builds and the "after" scans used native ARM builds, and the vulnerability database is a few days newer. Counts can differ slightly for these reasons.
- Image tags such as `lts` and `stable` move over time. Record the digest if you need to reproduce the result.
- "No vendor fix" reflects the distribution's status on the scan date and can change.
- Two after-scan findings had no CVSS score, so a label-based estimate was used (9.5 for CRITICAL, marked in the **After** sheet).

### 7.6 Reproduce

```bash
docker pull mysql:lts
trivy image --scanners vuln --severity HIGH,CRITICAL --format json -o core-db-after.json mysql:lts
docker pull nginx:stable
trivy image --scanners vuln --severity HIGH,CRITICAL --format json -o web-server-after.json nginx:stable
```

## 8. Limitations

1. **Lab only.** Two container images and a fictional bank. Not validated at a real institution.
2. **Findings are not unique vulnerabilities.** 299 rows are 220 distinct IDs; shared libraries are counted per package.
3. **Weights and thresholds are untested design choices.** No sensitivity analysis yet.
4. **CVSS source.** v3 first, then v2, then a label-based estimate. Rows scored exactly 7.5 or 9.5 may be estimates. One GHSA finding has no CVSS.
5. **Vendor severity labels sometimes disagree with CVSS** (for example HIGH with CVSS 9.8).
6. **End-of-life detection gaps.** Trivy warns coverage may be incomplete for unsupported distributions.
7. **EPSS is a probability estimate**, a snapshot of 28 Nov 2026, not proof of exploitation.
8. **Image scanning finds package CVEs only.** Misconfigurations and web application flaws are not covered yet.
9. **Criticality ratings were assigned by the author**, not by a business owner.
10. **Rank ties.** Many findings share a CVSS value, so single rank changes are less reliable than band comparisons.
11. **Clause mapping is by finding type**, not individually audited per finding.
12. **The rescan is an upgrade, not an in-place patch**, and used different CPU architectures and a newer vulnerability database than the first scan (section 7.5).

## 9. Next steps

Add web findings from Juice Shop and DVWA; run a weight sensitivity analysis; get practitioner feedback; then consider a short whitepaper or preprint.
