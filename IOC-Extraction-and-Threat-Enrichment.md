# IOC Extraction & Threat Intelligence

`log-parser` includes an offline, regex-free high-speed parser that scans every cell in your loaded evidence files to extract actionable Indicators of Compromise (IOCs) and enrich rows with MITRE ATT&CK and BEC threat intelligence.

---

## 1. Automated IOC Extraction

The **Extracted IOCs** tab scans imported datasets and categorizes artifacts into five primary groups:

| IOC Category | Description & Pattern Detection |
| :--- | :--- |
| **IP Addresses** | Public IPv4 and IPv6 network endpoints. Automatically detects C2 connections, foreign relays, and external scanning sources. |
| **Domain Names** | Fully Qualified Domain Names (FQDNs). Includes automatic domain extraction from email addresses (`user@domain.com` -> `domain.com`) and URLs. |
| **File Hashes** | Cryptographic signatures: MD5 (32-char hex), SHA-1 (40-char hex), and SHA-256 (64-char hex). |
| **Email Addresses** | Complete email identities involved in phishing, BEC, account impersonation, or credential dumps. |
| **URLs** | Full HTTP, HTTPS, and FTP web addresses used in payload staging, drive-by downloads, or credential harvesting. |

---

## 2. False-Positive Filtering Engine

To keep examiner output high-signal and avoid noisy tables, the extraction engine applies deterministic DFIR filtering:

- **Browser Version Suppression**: Version strings matching quad-digit patterns (e.g. `151.0.0.0`, `131.0.6778.86`) found in Chrome, Edge, and Firefox user-agent headers are detected and rejected.
- **Localhost & Broadcast**: `127.0.0.1`, `0.0.0.0`, `255.255.255.255`, and multicast ranges are separated from external indicators.
- **File Extension & Path Cleansing**: Windows executable extensions (`.exe`, `.dll`, `.sys`) and common scripting paths are filtered out from domain extraction.

---

## 3. Threat Enrichment & Detection Libraries

The **Threat Enrichment** tab scans evidence columns against built-in, offline threat libraries using high-performance Aho-Corasick pattern matching:

1. **MITRE ATT&CK Matrix**:
   - Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Collection, Exfiltration, and Command & Control.
2. **Business Email Compromise (BEC) Library**:
   - Mailbox forwarding rules, executive impersonation keywords, invoice manipulation terms, payroll diversion phrases, and suspicious wire transfer instructions.
3. **Attack Chain Reconstruction**:
   - Groups sequential events across time windows to reconstruct the attacker's multi-stage kill chain.
4. **Statistical Anomaly Hunting**:
   - Identifies high-cardinality outliers, rare process names, and unusual logon frequency bursts.

---

## 4. Exporting & Sharing IOCs

- **Copy All to Clipboard**: Copies formatted, deduplicated indicators ready to paste into MISP, OpenCTI, or ticket trackers.
- **Export IOCs JSON**: Generates a structured JSON file containing category counts, unique indicator lists, and metadata for automated ingestion.
