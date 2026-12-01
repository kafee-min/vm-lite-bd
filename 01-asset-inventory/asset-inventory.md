# Asset Inventory (fictional SafeTrust Cooperative Bank)

Criticality: **5** = outage or breach stops the bank or loses customer money, **3** = important with workarounds, **1** = minor impact.

| Asset | What it is | Criticality | Exposure | Scan source |
|---|---|---|---|---|
| Core Banking DB | Customer accounts and balances database | 5 | Internal | mysql:5.7 (Trivy) |
| Internet Banking Portal | Customer web banking | 5 | Internet-facing | Juice Shop (ZAP/Burp) |
| ATM/POS Switch | Card transaction routing | 5 | Internal | old image (Trivy) |
| Mobile Banking Backend | API behind the mobile app | 4 | Internet-facing | old image (Trivy) |
| Agent Banking Portal | Rural agent transactions | 4 | Internet-facing | DVWA (ZAP/Burp) |
| Internal HR Server | Staff records | 2 | Internal | old image (Trivy) |

## Scanned so far

| Asset in this project | Lab stand-in | Scan date | Findings |
|---|---|---|---|
| Core Banking DB | `mysql:5.7` (Oracle Linux 7.9 base) | 29 Nov 2026 | 110 |
| Internal HR Server | `nginx:1.18` (Debian 10.9 base) | 30 Nov 2026 | 189 |

The other four assets are defined but not yet scanned.

## Alignment

The Cybersecurity Framework (2026) asks for an inventory of assets, software platforms and applications (3.1.1.1, 3.1.1.5) and for prioritising them by classification and criticality (3.1.1.7). The ICT Guideline (5.1.2.2) asks for end-of-support and end-of-life dates in the inventory. **Add those two columns before using this template in a real organisation.**
