# Scan results

| File | System | Scan |
|---|---|---|
| `core-db-after.json` / `.csv` | Core Banking DB, `mysql:lts` | 30 Nov 2026 (after update) |
| `web-server-after.json` / `.csv` | Internal HR Server, `nginx:stable` | 30 Nov 2026 (after update) |

**Add your original scans here too** (they are on your Mac in this folder):

- `core-db.json` and `core-db.csv` (from `mysql:5.7`, 29 Nov 2026)
- `web-server.json` and `web-server.csv` (from `nginx:1.18`, 30 Nov 2026)

Each file is about 1 to 2 MB. They list only public CVE data about public container images. The `.csv` files have one row per finding, with CVSS from the scanner or, if the scanner gave none, an estimate from the severity label.
