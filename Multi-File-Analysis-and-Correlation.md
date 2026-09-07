# Multi-File Analysis & Cross-File Correlation

During real-world Digital Forensics and Incident Response (DFIR) investigations, evidence is rarely contained in a single log file. Examiners frequently work with multiple exports covering different time windows, log sources, or hosts (e.g. M365 audit logs, firewall traffic, VPN logs, and Windows Event Logs).

---

## 1. Why Schema-Preserving Correlation Beats Blind Merging

A common impulse in multi-log triage is attempting to concatenate or merge all files into a single flat table. In DFIR, this quickly breaks down because:
- **Disparate Schemas**: An M365 UAL export has 9 SaaS columns (`UserId`, `Operation`, `Workload`, etc.), a firewall export has 30 network columns (`src_ip`, `dst_port`, `bytes_sent`), and a Sysmon export has 50 process execution columns (`Image`, `CommandLine`).
- **Data Sparsity**: Merging disparate schemas into a single table produces a massive, mostly empty table where 80%+ of columns are blank for any given row, confusing examiners and degrading query performance.
- **Context Loss**: Different logs have different semantics. Collapsing them erases the specialized schema structure that makes each log source intelligible.

### The Solution: Parallel Schema-Preserving Cross-Log Correlation
`log-parser` maintains each log file in its own optimized SQLite database with independent column schemas and dedicated FTS5 full-text indexing. It correlates multiple files simultaneously across two dimensions:
1. **Global Entity Pivot Search**: Search any indicator, username, or keyword across all open logs in parallel.
2. **Shared Indicator (IOC) Co-occurrence Matrix**: Detect indicators that appear across 2 or more evidence files.

```mermaid
graph TD
    Query["Pivot Entity: 198.51.100.45"] --> Engine["Parallel Cross-Search Engine"]
    Engine --> F1["Log 1: M365 UAL<br/>(14 matches)"]
    Engine --> F2["Log 2: Firewall<br/>(142 matches)"]
    Engine --> F3["Log 3: VPN Auth<br/>(3 matches)"]
    F1 --> V1["1-Click View in Native Schema"]
    F2 --> V2["1-Click View in Native Schema"]
    F3 --> V3["1-Click View in Native Schema"]
```

---

## 2. Multi-File Workflow & Navigation

1. **Multi-Select Ingestion**: Click **Open File** and select 2, 3, or more `.xlsx`, `.xls`, or `.csv` files simultaneously.
2. **Open Files Scope**: All loaded files are indexed with their row counts and cached databases in the **Multi-File Correlation** tab (`🔗 Multi-File Correlation`).
3. **Active File Switcher**: Use the header **Active:** dropdown or the files list in the correlation tab to switch the active Evidence Grid instantly.

---

## 3. Global Pivot Search (All Open Files)

When you discover an entity of interest—such as an IP address, username, compromised domain, or malware hash:

1. Switch to the **Multi-File Correlation** tab, or click **🌐 Pivot All Files** next to the search box on the Evidence Grid.
2. Enter the search term (e.g., `198.51.100.45` or `alice` or `mimikatz`).
3. Click **Search All Files** (or press Enter).
4. Results appear in sub-second time:
   - Every open file displays a match badge (e.g. `14 matches` or `0 matches`).
   - Snippet previews show the exact row numbers and matching column values without switching tabs.
   - Click **🔍 View in Table** to instantly jump to that file with the search filter pre-applied in that log's native schema.

---

## 4. Shared Indicators (Cross-File Co-occurrence Matrix)

The **Shared Indicators** engine scans all open evidence files and discovers common indicators (IPs, domains, URLs, emails, and user agents) that co-occur across logs:

1. In the **Multi-File Correlation** tab, click **Scan All Files for IOCs**.
2. Indicators are extracted and correlated across all open databases.
3. Review the results:
   - **Shared Only (≥2 files)**: Displays indicators present in multiple logs (e.g. an external IP seen in both cloud login failures and perimeter firewall blocks).
   - **File Distribution Badges**: Shows hit counts per file (e.g. `UAL_TenantActivity.csv: 14 hits`, `Firewall.csv: 142 hits`).
   - **1-Click Drilldown**: Click any file chip on an indicator to switch to that file and filter directly to its occurrences.
4. Export the correlated findings via **📥 Export Overlap** directly to Excel (`.xlsx`), CSV (`.csv`), or structured JSON (`.json`) with full indicator breakdowns, per-file hit counts, and private/VPN classifications.

---

## 5. Summary of Correlation Capabilities

| Feature | Single-File Analysis | Multi-File Correlation |
| :--- | :--- | :--- |
| **Evidence Grid** | Filters within the currently active file | Quick jump between file schemas |
| **Pivot Search** | Searches within active file | Parallel search across 2–10+ files simultaneously |
| **IOC Extraction** | Extracts indicators from active file | Computes co-occurrence matrix across all files |
| **Schema Integrity** | Native columns preserved | Disparate schemas preserved (no empty-column sprawl) |
| **Speed** | Instant (< 5ms) via SQLite FTS5 | Sub-second (< 30ms) across all cached files |
