# Risk Scoring Methodology

Workbook: `vm-lite-bd-risk-scoring-mapped.xlsx` (about 8 MB, mostly the EPSS sheet).

## Sheets

| Sheet | Purpose |
|---|---|
| Start Here | Instructions |
| Weights | Weights, thresholds and SLA days (editable) |
| Assets | Asset criticality (1 to 5) |
| EPSS | EPSS scores pasted from FIRST.org (file dated 28 Nov 2026) |
| Findings | One row per finding, with automatic scoring and mapping (columns H to Y) |
| Summary | Totals and counts by band and finding type |
| After | Rescan findings (mysql:lts, nginx:stable), scored with the same formulas |
| Before vs After | Counts, bands and total risk points before and after the update |
| Control Mapping | Finding types mapped to standards |
| Package Rules | Keyword rules that sort packages into finding types |

## Formula

`Priority = CVSS/10 × 40 + EPSS × 30 + Criticality/5 × 30` (range 0 to 100)

| Band | Score | Days |
|---|---|---|
| URGENT | 70 or more | 7 |
| HIGH | 50 to 69.9 | 30 |
| NORMAL | below 50 | 90 |

**Final SLA** = the band's days, capped at 30 when the vendor severity is CRITICAL (Framework clause 4.1.4.12).

## Data handling

- Trivy JSON is converted to CSV with `jq`. CVSS uses v3, then v2, then a label-based estimate (HIGH 7.5, CRITICAL 9.5, otherwise 5). One GHSA finding (certifi) has no CVSS and no EPSS; it scores on asset criticality only.
- EPSS is looked up by CVE ID. GHSA identifiers are not CVEs and have no EPSS score.
- Vendor severity labels (from Oracle or Debian) can disagree with CVSS. Both are kept in the workbook.
- **Ranks tie.** Many findings share the same CVSS (for example 9.8), so "Rank: CVSS only" gives them the same rank and the "rank change" column can look dramatic for tied rows. Compare **bands** and **top-N groups** rather than single rank numbers.

## Rescan data

The **After** sheet uses the same formulas. Its CVSS column shows the scanner's score; two rows used a label-based estimate and are marked in the *CVSS source* column. *Total risk points* (the sum of priority scores) is a simple, design-choice measure of total risk load; the average score is not used to judge improvement because it ignores how many findings were removed.

## Why these weights

CVSS says how bad a flaw could be. EPSS says how likely it is to be exploited. Asset criticality says what is at stake. Equal-ish weights with a slight tilt to CVSS keep the model easy to explain to non-technical managers. They are **starting values, not validated**: a sensitivity analysis (changing each weight and checking which findings move band) is planned.
