# Multi-Sheet Reporting & Evidence Export

`log-parser` provides court-ready, auditor-friendly forensic reporting. Rather than capturing ad-hoc screenshots, examiners can generate comprehensive, structured workbooks with a single click.

---

## 1. Multi-Sheet Report Structure

Clicking **Generate Report** produces a multi-sheet `.xlsx` workbook formatted specifically for incident response handoffs:

| Sheet Name | Content & Forensic Purpose |
| :--- | :--- |
| **General** | Executive case summary: imported file name, timestamp boundaries, total row count, identified accounts, endpoints, and external IP addresses. |
| **Timeline** | Chronological sequence of all security events, normalized to UTC. |
| **Tactic Sheets** | Separate sheets for each detected MITRE ATT&CK tactic (e.g. *Credential Access*, *Lateral Movement*, *Persistence*) and BEC categories. |
| **Ignored Rows** | Transparent audit trail listing every row suppressed by noise rules, citing the exact rule and reason. |
| **AI Audit** | Complete reproducibility log of examiner queries, generated model plans, and validation statuses. |

---

## 2. Forensic Traceability

Every row in every generated sheet retains its original `source_row_num`. An examiner or opposing counsel can always map any finding back to the exact physical line of the raw source file.

---

## 3. Fast Data Exports

In addition to multi-sheet workbooks, `log-parser` supports rapid exports directly from the **Evidence Grid**:

- **Export CSV**: Exports currently filtered and sorted rows to standard UTF-8 CSV.
- **Export XLSX**: Uses constant-memory streaming to generate compact Excel files without memory spikes.
- **Export IOCs JSON**: Saves extracted indicators in structured JSON for ingestion into SIEM, SOAR, or threat intelligence platforms.
