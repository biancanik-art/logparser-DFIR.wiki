# Multi-File Analysis & Cross-File Correlation

During real-world Digital Forensics and Incident Response (DFIR) investigations, evidence is rarely contained in a single log file. Examiners frequently work with multiple exports covering different time windows, log sources, or hosts (e.g. M365 Unified Audit Logs, firewall traffic, VPN authentication, and Windows Event Logs).

---

## 1. Why Schema-Preserving Correlation Beats Blind Merging

A common impulse in multi-log triage is attempting to concatenate or merge all files into a single flat table. In DFIR, this quickly breaks down because:
- **Disparate Schemas**: An M365 UAL export has SaaS columns (`UserId`, `Operation`, `Workload`), a firewall export has network columns (`src_ip`, `dst_port`, `bytes_sent`), and a Sysmon export has process execution columns (`Image`, `CommandLine`).
- **Data Sparsity**: Merging disparate schemas into a single table produces a massive, mostly empty table where 80%+ of cells are blank for any given row, confusing examiners and degrading query performance.
- **Context Loss**: Different logs have different semantics. Collapsing them erases the specialized schema structure that makes each log source intelligible.

### The Solution: Parallel Schema-Preserving Cross-Log Correlation
`logparser-DFIR` maintains each log file in its own optimized SQLite database with independent column schemas and dedicated FTS5 full-text indexing. It correlates multiple files simultaneously across two dimensions:
1. **Global Entity Pivot Search**: Search any indicator, username, or keyword across all open logs in parallel.
2. **Shared Indicator (IOC) Co-occurrence Matrix**: Detect indicators that appear across 2 or more evidence files.

```mermaid
graph TD
    Query["Pivot Entity: 198.51.100.45"] --> Engine["Parallel Cross-Search Engine"]
    Engine --> F1["Log 1: Office365_Audit.csv<br/>(14 matches)"]
    Engine --> F2["Log 2: PaloAlto_Firewall.xlsx<br/>(142 matches)"]
    Engine --> F3["Log 3: Azure_SignIns.csv<br/>(3 matches)"]
    F1 --> V1["1-Click View in Native Schema"]
    F2 --> V2["1-Click View in Native Schema"]
    F3 --> V3["1-Click View in Native Schema"]
```

---

## 2. Multi-File Ingestion & Navigation

1. **Multi-Select Ingestion**: Click **Open File** and select 2, 3, or more `.xlsx`, `.xls`, or `.csv` files simultaneously in the native file picker.
2. **Open Files Scope**: All loaded files appear in the **Multi-File Correlation** tab (`🔗 Multi-File Correlation`) and in the top toolbar's **Active:** dropdown.
3. **Active File Switcher**: Use the toolbar **Active:** dropdown (`[1/3 files]`) or the **Switch** button on any file card in the correlation tab to switch the active Evidence Grid instantly.

> [!IMPORTANT]
> **Initial Indexing Step for Cross-File Operations (Pivot Search, IOC Matrix, Threat Hunting):**  
> When multiple files are opened at once, `logparser-DFIR` loads and indexes the **first file** into its active working database.  
> **Every additional file must be accessed at least once** (by selecting it in the **Active:** dropdown or clicking **Switch** on its file card in the Multi-File Correlation tab) before it can be read by the cross-file correlation engine.  
> 
> **Why?**  
> Switching to a file triggers the backend parsing engine to ingest that specific file's schema into a dedicated local SQLite database with full-text search (FTS5) indexing.  
> - **Unindexed state**: The file card displays *"Imported"* with no row count yet. Unindexed files are skipped during cross-file searches because their SQLite tables do not yet exist on disk.  
> - **Indexed state**: Once switched to, the file card displays its verified row count (e.g. `120,450 rows`). From that moment forward, it is permanently indexed and included in all Global Pivot Searches, Shared IOC matrices, and Unified Timelines across sessions.

---

## 3. Global Pivot Search (All Open Files)

When you discover an entity of interest—such as an external IP address, username, compromised domain, device ID, or malware hash:

1. Switch to the **Multi-File Correlation** tab, or click **🌐 Pivot All Files** next to the search box on the Evidence Grid.
2. Enter the search term (e.g., `198.51.100.45` or `alice@corp.local` or `mimikatz`).
3. Click **Search All Files** (or press `Enter`).
4. Results appear in sub-second time:
   - Every open file displays a match badge (e.g. `14 matches` or `0 matches`).
   - Snippet previews display the exact row numbers and matching column values without leaving the tab.
   - Click **🔍 View in Table** to instantly jump to that file with the search filter pre-applied in that log's native schema.

---

## 4. Shared Indicators (Cross-File Co-occurrence Matrix)

The **Shared Indicators** engine scans all open evidence files and discovers common indicators (IPs, domains, hashes, sessions, device IDs, emails, message IDs) that co-occur across logs:

1. In the **Multi-File Correlation** tab, click **Scan All Files for IOCs**.
2. Indicators are extracted and correlated across all open databases.
3. Review and filter the matrix:
   - **Shared Only (≥2 files)**: Displays indicators present in multiple logs (e.g. an external IP seen in both cloud login failures and perimeter firewall drops).
   - **Type Filters**: Filter by category: `All`, `IPs`, `Domains`, `Hashes`, `Sessions`, `Devices`, `App IDs`, `Tokens`, `Emails`, `Message IDs`, `File IDs`, or `User Agents`.
   - **Filter by Keyword**: Use the instant filter input to search for specific addresses or substrings.
   - **File Distribution Badges**: Shows hit counts per file (e.g. `Office365_Audit.csv: 14 hits`, `PaloAlto_Firewall.xlsx: 142 hits`).
   - **1-Click Drilldown**: Click any file chip on an indicator to switch to that file and filter directly to its occurrences in the Evidence Grid.

### Native Export of Co-occurrence Matrix
Click **📥 Export Overlap** to export the filtered indicator matrix directly to:
- **Excel (`.xlsx`)**: Formatted workbook with columns for Indicator, Type, File Count, Total Occurrences, and File Breakdown.
- **CSV (`.csv`)**: Raw text export for ingestion into SIEMs, TIPs, or SOAR playbooks.
- **JSON (`.json`)**: Structured export for automated pipelines and forensic timelines.

All file exports use native OS save dialogs to ensure file integrity.
