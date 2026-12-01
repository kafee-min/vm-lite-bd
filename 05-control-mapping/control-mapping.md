# Control Mapping

Each finding type is mapped to external standards. Clause numbers for the Bangladesh Bank documents come from:

- **Cybersecurity Framework, Version 1.0 (2026)**, Bangladesh Bank
- **Guideline on ICT Security, Version 4.0 (2023)**, Bangladesh Bank

Both are available at bb.org.bd and are not redistributed here. Other references: OWASP Top 10:2025, NIST CSF 2.0, NIST SP 800-53 Rev. 5.

| ID | Finding type | OWASP Top 10:2025 | NIST CSF 2.0 | NIST SP 800-53 Rev.5 | BB Cybersecurity Framework 2026 | BB ICT Guideline v4.0 |
|---|---|---|---|---|---|---|
| C1 | OS core library flaw | A03 Software Supply Chain Failures (was A06:2021 Vulnerable & Outdated Components) | ID.RA-01, ID.RA-05, PR.PS-02 | RA-5, SI-2, RA-3 | 3.1.4.2 (document asset vulnerabilities); 3.1.4.6 (risk score); 4.1.4.12 (critical patches within one month); 4.1.8.7 (patch categorisation and prioritisation); 4.1.8.12 (regular VA) | 5.11.1 (patch categories and time frames); 5.4.3.5 (install patches in timely fashion); 6.1.1 (risk rating); 6.2.2 (rescan until high-risk resolved) |
| C2 | Cryptography / TLS / auth library flaw | A03 Software Supply Chain Failures (was A06:2021 Vulnerable & Outdated Components); also A04 Cryptographic Failures | ID.RA-01, PR.DS-02, PR.PS-02 | RA-5, SI-2, SC-13, SC-8 | 4.1.4.12 (critical patches within one month); 4.1.5.19 (strong cryptography, secure protocol versions); 4.1.8.7 (patch management); 3.1.4.2 | 5.11.1; 5.18.1 (strong cryptography for admin access: SSH, VPN, TLS); 5.18.11 (monitor cryptanalysis advances and update); 6.1.1 |
| C3 | Network / parsing / media library flaw | A03 Software Supply Chain Failures (was A06:2021 Vulnerable & Outdated Components) | ID.RA-01, PR.PS-02, PR.IR-01 | RA-5, SI-2, SC-7 | 4.1.4.12; 4.1.8.7; 4.1.8.12 (VA of ICT environment); 3.1.4.2 | 5.11.1; 5.5 Network Security Management; 6.2.1 (scan after significant change); 6.1.1 |
| C4 | Language runtime / dependency flaw | A03 Software Supply Chain Failures (was A06:2021 Vulnerable & Outdated Components) | ID.RA-01, GV.SC-07, PR.PS-02 | RA-5, SI-2, SR-3 | 4.1.4.12; 4.1.4.1 (inventory of authorised software); 3.1.1.5 (inventory software platforms and applications); 3.1.6.1 (supply chain risk management processes) | 5.11.1; 5.8.4 (patch promptly); 6.1.7(b)(x) (no End-of-Life libraries); 3.1.1.3 (supply chain risk management) |
| C5 | End-of-life operating system / software | A03 Software Supply Chain Failures (was A06:2021 Vulnerable & Outdated Components) (unsupported components) | ID.AM-08, PR.PS-02, ID.RA-05 | SA-22, CM-8, SI-2 | 3.1.1.5 (inventory software platforms); 3.1.1.7 (prioritise by criticality); 4.1.4.9 (support agreement for production software); 4.1.4.12 | 5.1.2.2 (inventory must record End of Support and End of Life); 6.1.7(b)(x) (should not use EOL library); 6.1.5 (if no patch: turn off services, add firewall rules, monitor more); 5.1.3.2 (vendor support agreement) |
| C6 | Injection (SQLi, XSS) | A05 Injection | ID.RA-01, PR.PS-06 | SI-10, SA-11, RA-5 | 4.1.8.12 (VA of web systems must cover SQL injection and XSS); 5.1.1.11 (public-facing web apps protected); 4.1.8.14 (formal risk analysis for internet-facing apps) | 6.1.7(b)(i) and (vi) (injection, XSS); 6.2.4 (public-facing web apps); 10.6 Software Security Requirements |
| C7 | Broken access control | A01 Broken Access Control | PR.AA-05 | AC-3, AC-6 | 4.1.2.2 (restrict access per policy); 4.1.2.5 (least privilege, separation of duties); 4.1.2.16 (regular access reviews) | 6.1.7(b)(vii) (improper access control); 8.1.3 (access by role); 8.2.4 (need-to-have basis) |
| C8 | Authentication failures | A07 Authentication Failures | PR.AA-03 | IA-2, IA-5, AC-7 | 4.1.2.12 (MFA for admin and remote access); 4.1.2.13 (lockout after failed attempts); 4.1.2.15 (strong passwords) | 8.2.1 (password policy); 8.2.5 (lockout); 8.2.7 (11+ characters if no MFA); 5.8.2 (MFA where possible); 6.1.7(b)(ix) |
| C9 | Security misconfiguration | A02 Security Misconfiguration | PR.PS-01 | CM-6, CM-7 | 4.1.8.10 (secure configuration policy); 4.1.8.6 (baseline standards); 4.1.6.2 (baseline configuration); 3.1.4.5 (configuration assessments) | 5.4.3.1 to 5.4.3.4 (server hardening: remove unneeded services, change default accounts, enable only required ports); 5.9.9 (harden database) |
| C10 | Logging and monitoring gaps | A09 Security Logging & Alerting Failures | DE.CM-01, DE.AE-02 | AU-2, AU-6, SI-4 | 3.1.9.1 (log user activity and security events); 3.1.9.9 (what to log); 5.1.2.3 (collect audit logs); 5.1.2.9 (review logs at least weekly) | 5.17.1 (centralised log management); 5.17.4 (integrate with SIEM); 5.17.6 (retention) |
| C11 | Unclassified | A03 Software Supply Chain Failures (was A06:2021 Vulnerable & Outdated Components) | ID.RA-01 | RA-5 | 3.1.4.2 (identify and document asset vulnerabilities) | 6.1.1 (identify vulnerabilities and assign a risk rating) |

## Typical examples, fixes and verification

| ID | Typical examples | Fix | How to verify |
|---|---|---|---|
| C1 | glibc, libc6, systemd, ncurses, perl in the MySQL and nginx images | Rebuild on a supported base image; apply vendor patches | Rescan with Trivy: the CVE no longer appears |
| C2 | openssl, libssl, gnutls, libssh2, krb5, python cryptography, certifi | Update the library; confirm TLS settings and CA bundle are current | Rescan; test TLS on your own lab (nmap --script ssl-enum-ciphers) |
| C3 | curl, libxml2, expat, zlib, libwebp, libtiff, freetype, libx11 | Update the component; restrict who can reach the service | Rescan; confirm the service is reachable only from allowed networks |
| C4 | Go stdlib, runc, python, setuptools | Update the dependency and rebuild; keep a software inventory (SBOM) | Rescan the rebuilt image; compare the SBOM before and after |
| C5 | Oracle Linux 7 (mysql:5.7), Debian 10 (nginx:1.18). Trivy warns the OS is no longer supported | Migrate to a supported OS and version. If impossible: isolate it and add compensating controls (ICT Guideline 6.1.5) | Trivy shows no 'OS no longer supported' warning |
| C6 | Juice Shop / DVWA findings from ZAP or Burp | Validate and encode input; use parameterised queries | Re-test the same payload in Burp or ZAP |
| C7 | Accessing other users' data in the portal | Enforce server-side authorisation and least privilege | Re-test with two different user accounts |
| C8 | Weak passwords, no MFA, no lockout | Enforce MFA, strong password policy and lockout | Test login with weak credentials and repeated attempts |
| C9 | Default accounts, verbose errors, open ports | Harden the configuration; remove defaults and unneeded services | Config review; nmap shows only expected ports |
| C10 | No alert on repeated failed logins | Log security events and alert on suspicious activity | Trigger a test event and confirm an alert fires |
| C11 | Anything that does not fit above | Classify manually, then update the 'Package Rules' sheet | n/a |

## Notes

- Types C1 to C4 come from package scans (Trivy). Packages are sorted into types by keyword rules in the workbook sheet *Package Rules*, so some assignments are approximate.
- **C5 (end-of-life software)** is an asset-level finding: Trivy warned that the Oracle Linux 7 and Debian 10 base images are no longer supported.
- **C6 to C11** are prepared for web application and configuration findings. No findings of these types are in the dataset yet.
- OWASP's 2025 list renamed "Vulnerable and Outdated Components" to **A03:2025 Software Supply Chain Failures**.
- Check NIST and OWASP identifiers against the official sources before citing them.
