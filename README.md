# VM-Lite BD

**A low-cost, risk-based vulnerability management framework for small Bangladeshi financial institutions.**

> Status: lab-based project using a **fictional bank ("SafeTrust Cooperative Bank")**. All scanning was done on my own machine against containers I ran myself. It has not been validated at a real institution (see [Limitations](#limitations)).

## The problem

Large banks can afford commercial vulnerability management platforms and a full SOC. Many smaller institutions (cooperative banks, NBFIs, microfinance providers) have a 2 to 3 person IT team and almost no tooling budget. They still have to meet Bangladesh Bank's cybersecurity requirements, including the **Cybersecurity Framework v1.0 (March 2026)** and the **ICT Security Guideline v4.0 (2023)**.

Scanners return hundreds of findings. Sorting them by CVSS score alone sends a small team after the wrong things first.

## What this project does

1. Scans two simulated bank systems with free, open-source tools (Trivy).
2. Scores every finding with one explainable formula: **CVSS (40%) + EPSS exploitation probability (30%) + asset criticality (30%)**.
3. Converts the score into a fix deadline (7 / 30 / 90 days), with a 30-day cap for CRITICAL-severity findings taken from Bangladesh Bank Framework clause 4.1.4.12.
4. Maps each finding type to **OWASP Top 10:2025**, **NIST CSF 2.0**, **NIST SP 800-53 Rev. 5**, and **clause numbers in both Bangladesh Bank documents**.
5. Produces a manager-level summary, a remediation SLA policy and a technical report.

## Key results (lab data)

| | |
|---|---|
| Findings | **299** on 2 systems (220 distinct vulnerability IDs) |
| Urgent (fix in 7 days) | **8** findings (5 distinct CVEs) |
| Flagged CVSS 9.0 or higher | 59, but only **3** of them reach "urgent" once exploitation likelihood and asset value are included |
| Urgent findings with CVSS below 9 | 5 of the 8 |
| Findings with a vendor fix available | 266 of 299 (89%) |
| Operating systems no longer supported | Both (Oracle Linux 7, Debian 10) |
| **After updating both images** (`mysql:lts`, `nginx:stable`) | **107 findings (-64%)**, urgent 8 down to 1, total risk points -67% |

The point: **CVSS alone would put 59 findings at the top. A risk-based score narrows that to the few that matter most.** Updating the images then removes most of the problem, but not all of it: what remains needs a rebuilt image or compensating controls. Full numbers and caveats are in the [technical report](07-reports/technical-report.md).

## Repository layout

| Folder | Contents |
|---|---|
| [`01-asset-inventory`](01-asset-inventory/asset-inventory.md) | Asset list with criticality ratings |
| [`02-lab-setup`](02-lab-setup/lab-setup.md) | How the lab was built on a MacBook Air M1 with 8 GB RAM |
| `03-scan-results` | Raw Trivy JSON and CSV outputs |
| [`04-risk-scoring`](04-risk-scoring/methodology.md) | Scoring workbook and methodology |
| [`05-control-mapping`](05-control-mapping/control-mapping.md) | Finding types mapped to OWASP, NIST and Bangladesh Bank clauses |
| [`06-remediation-policy`](06-remediation-policy/remediation-sla-policy.md) | Remediation SLA policy template |
| [`07-reports`](07-reports/) | [Executive summary](07-reports/executive-summary.md), [technical report](07-reports/technical-report.md), evidence screenshots |

## Reproduce it (macOS)

```bash
brew install --cask docker
brew install trivy jq

# Core banking DB (old image, Intel build; the --platform flag is needed on Apple Silicon)
docker pull --platform linux/amd64 mysql:5.7
trivy image --platform linux/amd64 --scanners vuln --severity HIGH,CRITICAL \
  --format json -o core-db.json mysql:5.7

# Internal server (old image)
trivy image --platform linux/amd64 --scanners vuln --severity HIGH,CRITICAL \
  --format json -o web-server.json nginx:1.18

# JSON to CSV: CVSS v3, then v2, then a severity-based estimate if neither exists
jq -r '["CVE","Package","Installed","Fixed","Severity","CVSS"], (.Results[]?.Vulnerabilities[]? | [.VulnerabilityID, .PkgName, .InstalledVersion, (.FixedVersion // "none"), .Severity, (([.CVSS[]? | (.V3Score // .V2Score // empty)] | max) // (if .Severity=="CRITICAL" then 9.5 elif .Severity=="HIGH" then 7.5 else 5 end))]) | @csv' core-db.json > core-db.csv
```

Rescan after updating:

```bash
docker pull mysql:lts && trivy image --scanners vuln --severity HIGH,CRITICAL --format json -o core-db-after.json mysql:lts
docker pull nginx:stable && trivy image --scanners vuln --severity HIGH,CRITICAL --format json -o web-server-after.json nginx:stable
```

Then paste the CSV rows into the **Findings** sheet of the workbook in `04-risk-scoring`, add EPSS scores from [FIRST.org](https://www.first.org/epss/) to the **EPSS** sheet, and pick an asset for each row. Details: [methodology](04-risk-scoring/methodology.md).

Container image tags and vulnerability databases change daily, so a rescan will give different numbers. Mine used the Trivy database of 29 to 30 Nov 2026 and the EPSS file dated 28 Nov 2026.

## Limitations

- Two container images in a lab, not a real institution's estate.
- Weights (40/30/30) and bands (70/50) are design choices that I have **not** yet tested for sensitivity.
- Web application testing (Juice Shop with ZAP/Burp) is **not yet included**.
- The before/after rescan compares old images with **newer major versions** (MySQL 5.7 to the current LTS, nginx 1.18 to stable). It shows the effect of upgrading, not of patching in place.
- Full list in the [technical report](07-reports/technical-report.md#8-limitations).

## Roadmap

- [x] Before/after rescan on updated images (done: see [report section 7](07-reports/technical-report.md#7-remediation-verification-rescan-after-updating))
- [ ] Web application findings from Juice Shop / DVWA
- [ ] Sensitivity analysis of the weights
- [ ] Review by a practitioner or lecturer
- [ ] Short survey of IT staff at small institutions (8 to 15 responses)
- [ ] Whitepaper / preprint

## Ethics and scope

Everything here targets **my own lab containers on my own computer**. Do not scan systems you do not own or have written permission to test. The bank, its assets and its staff are fictional.

## Author

Kafee Bin Mahbub ·(https://www.linkedin.com/in/kafee-bin-mahbub-571424295/) · kafeebin@gmail.com

*Sources: Bangladesh Bank Cybersecurity Framework v1.0 (2026) and Guideline on ICT Security v4.0 (2023), both available from bb.org.bd. The PDFs are not redistributed here.*
