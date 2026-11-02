# Multi-Sheet Reporting & Evidence Export

`logparser-DFIR` provides court-ready, auditor-friendly forensic reporting. Rather than capturing ad-hoc screenshots, examiners can generate comprehensive, structured workbooks and structured datasets with a single click.

---

## 1. Forensic Multi-File Workbook (`.xlsx`)

When correlating across multiple logs in the **Targeted Hunt & Forensic Master Timeline** tab, clicking **`[ 📥 Export Forensic Workbook (.xlsx) ]`** produces a comprehensive four-sheet workbook formatted specifically for incident response handoffs:

| Sheet Name | Content & Forensic Purpose |
| :--- | :--- |
| **`MASTER_TIMELINE`** | The complete chronological sequence of all correlated events across all loaded logs, normalized to UTC. Includes physical source row numbers, source filenames, actors, hosts, actions, normalized `Details / Parameters` (with parsed HTTP status codes and command arguments), and MITRE tags. |
| **`SEARCHED_IOC_FINDINGS`** | Granular breakdown of every queried threat indicator (IPs, hashes, domains, usernames) showing exactly which evidence files contained hits, hit counts, and matched columns. |
| **`IOC_HUNTING_LIST`** | Transparent manifest of all indicators submitted in the hunting set, establishing the exact query scope of the investigation. |
| **`EVIDENCE_FILES`** | Complete inventory of all loaded evidence files, including file paths, sheets, row counts, column counts, and local cache paths for chain of custody. |

---

## 2. Unified Correlated Grid Export (Multi-Sheet XLSX & CSV)

When viewing the Master Timeline or cross-file findings in the **Evidence Grid** (Unified View):

- **Multi-Sheet Excel Workbook (`.xlsx`)**:
  1. **Primary Unified Timeline Sheet**: Chronological sequence with normalized timestamps, actors, actions, and details.
  2. **Dedicated Raw Evidence Sheets**: A separate sheet is generated for **each participating log file**, preserving **100% of its raw native columns and unedited forensic data**.
- **Unified CSV (`.csv`)**: Flattens the unified timeline into standard UTF-8 CSV including the normalized `Details / Parameters` column for SIEM or data pipeline ingestion.

---

## 3. Threat Intelligence & MITRE ATT&CK Report (XLSX)

In the **Threat Enrichment** tab, clicking **Generate Forensic Threat Report (XLSX)** produces an executive-ready multi-sheet assessment:

| Sheet Name | Content & Forensic Purpose |
| :--- | :--- |
| **General** | Executive case summary: imported file name, timestamp boundaries, total row count, identified accounts, endpoints, and external IP addresses. |
| **Timeline** | Chronological sequence of all security events, normalized to UTC. |
| **Tactic Sheets** | Separate sheets for each detected MITRE ATT&CK tactic (e.g. *Credential Access*, *Lateral Movement*, *Persistence*, *Defense Evasion*) and BEC categories. |
| **Ignored Rows** | Transparent audit trail listing every row suppressed by noise rules, citing the exact rule and reason. |
| **AI Audit** | Complete reproducibility log of examiner queries, generated model plans, and validation statuses. |

---

## 4. Shared Indicator Overlap & Extracted IOC Exports

- **Cross-File Co-occurrence Matrix**: In the **Targeted Hunt** tab, export the indicator matrix to Excel (`.xlsx`), CSV (`.csv`), or structured JSON (`.json`) with per-file hit counts and private/VPN indicator classifications.
- **Bulk IOC Export**: In the **Extracted IOCs (Multi-File)** tab, click **Export All IOCs (.xlsx)** or export active filtered categories (`IPs`, `Domains`, `Hashes`, `Users`, `Tokens`).

---

## 5. Forensic Traceability & Chain of Custody

Every row in every generated sheet retains its original `source_row_num` and `source_file`. An examiner, opposing counsel, or independent auditor can always map any timeline finding back to the exact physical line and byte position in the raw source evidence.

All export operations use constant-memory streaming via `rust_xlsxwriter` and native OS desktop save dialogs to prevent memory exhaustion on million-row datasets.
