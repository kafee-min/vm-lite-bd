# Lab Setup

**Machine:** MacBook Air, Apple M1, 8 GB RAM. The lab is deliberately light: no full vulnerability scanner VM, because x86 emulation and OpenVAS are too heavy for 8 GB.

## Tools

| Tool | Use |
|---|---|
| Docker Desktop | Runs and pulls the old container images |
| Trivy | Scans images for known CVEs (no need to run the container) |
| jq | Converts Trivy JSON to CSV |
| Excel | Scoring workbook |
| OWASP Juice Shop, DVWA, ZAP, Burp Community | Planned for web application testing |

```bash
brew install --cask docker
brew install trivy jq
```

## Docker resource limits (Settings > Resources)

| Setting | Value |
|---|---|
| CPU | 4 |
| Memory | 3 GB |
| Swap | 1 GB |
| Virtual disk | 30 to 40 GB |

Turn off "Start Docker Desktop when you sign in" to save memory. Run `docker stats` to watch usage.

## Scans

```bash
docker pull --platform linux/amd64 mysql:5.7
trivy image --platform linux/amd64 --scanners vuln --severity HIGH,CRITICAL --format json -o core-db.json mysql:5.7
trivy image --platform linux/amd64 --scanners vuln --severity HIGH,CRITICAL --format json -o web-server.json nginx:1.18
```

## Rescan after updating

On Apple Silicon the current tags are multi-architecture, so no `--platform` flag is needed:

```bash
docker pull mysql:lts
trivy image --scanners vuln --severity HIGH,CRITICAL --format json -o core-db-after.json mysql:lts
docker pull nginx:stable
trivy image --scanners vuln --severity HIGH,CRITICAL --format json -o web-server-after.json nginx:stable
```

Trivy scans the image directly, so the vulnerable containers never need to run. That keeps memory use low and keeps the lab isolated.

## Problems I hit and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| `no matching manifest for linux/arm64/v8` | `mysql:5.7` has no ARM build | Add `--platform linux/amd64` |
| `short read ... unexpected EOF` while pulling | Interrupted download | Run the same `docker pull` again; finished layers are kept |
| Trivy downloaded about 960 MB of Java DB | First-run database download | One time only; it is cached |
| `OS no longer supported` warning | Base images are end-of-life | Recorded as a finding (type C5) |
| Findings looked blank in the workbook | Only the first column was pasted from the CSV | Select all 6 columns (A2 to the last row) before copying |
| `#N/A` in rank columns | One finding had no CVSS score | Rank formulas now ignore rows without a score |

## Safety

Only scan your own lab. Do not point scanners at systems you do not own or have written permission to test.
