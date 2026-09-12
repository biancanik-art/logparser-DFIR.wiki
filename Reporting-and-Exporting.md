# Multi-Sheet Reporting & Evidence Export

`logparser-DFIR` provides court-ready, auditor-friendly forensic reporting. Rather than capturing ad-hoc screenshots, examiners can generate comprehensive, structured workbooks with a single click.

---

## 1. Forensic Threat Report Structure (XLSX)

Clicking **Threat Report** (or **Generate Forensic Threat Report** in Threat Enrichment) produces a multi-sheet `.xlsx` workbook formatted specifically for incident response handoffs:

| Sheet Name | Content & Forensic Purpose |
| :--- | :--- |
| **General** | Executive case summary: imported file name, timestamp boundaries, total row count, identified accounts, endpoints, and external IP addresses. |
| **Timeline** | Chronological sequence of all security events, normalized to UTC. |
| **Tactic Sheets** | Separate sheets for each detected MITRE ATT&CK tactic (e.g. *Credential Access*, *Lateral Movement*, *Persistence*) and BEC categories. |
| **Ignored Rows** | Transparent audit trail listing every row suppressed by noise rules, citing the exact rule and reason. |
| **AI Audit** | Complete reproducibility log of examiner queries, generated model plans, and validation statuses. |

---

## 2. Forensic Traceability & Chain of Custody

Every row in every generated sheet retains its original `source_row_num`. An examiner or opposing counsel can always map any finding back to the exact physical line of the raw source file.

---

## 3. Fast Data Exports & Native Dialogs

In addition to multi-sheet workbooks, `logparser-DFIR` supports rapid exports directly from the application:

- **Export CSV**: Exports currently filtered and sorted rows in the active table to standard UTF-8 CSV.
- **Export XLSX**: Uses constant-memory streaming via `rust_xlsxwriter` to generate compact Excel files without memory spikes.
- **Export Overlap (Multi-File)**: In the **Multi-File Correlation** tab, exports the co-occurrence matrix to Excel (`.xlsx`), CSV (`.csv`), or structured JSON (`.json`) with per-file hit counts and private/VPN indicator classifications.
- **Export Extracted IOCs**: In the **Extracted IOCs** tab, exports all unique network and host indicators across all evidence columns.

All file export actions trigger native desktop save dialogs to ensure files are written safely to examiner-specified paths.
