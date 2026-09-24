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

## 2. Multi-File Ingestion & Automatic Background Indexing

1. **Bulk Evidence Selection**: Click **Open File** and select 2, 10, or dozens/hundreds of `.xlsx`, `.xls`, or `.csv` files (e.g. 145 CSV dumps) simultaneously in the native file picker.
2. **Instant Primary Access**: `logparser-DFIR` loads and displays the **first file** immediately in the Evidence Grid, so you can begin inspecting evidence without waiting for the entire batch to finish.
3. **Automatic Background Batch Indexing**: 
   - All remaining files are automatically parsed, schema-analyzed, and indexed into local SQLite databases in the background.
   - You **do not need to click or switch through every file manually** to enable correlation or pivot search.
4. **Real-Time Progress & Status Badges**:
   - Files undergoing background ingestion display a `⏳ (indexing...)` badge in the **Active:** file switcher and correlation cards.
   - As each file completes, its verified row count (e.g. `120,450 rows`) appears automatically.
   - If an individual file in a large batch is malformed, it fails independently with an error badge (`⚠️ (failed)`) without aborting or corrupting the other files in the case.
5. **Active File Switcher**: Use the toolbar **Active:** dropdown (`[1/145 files]`) or the **Switch** button on any file card in the correlation tab to switch between evidence logs instantly.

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

---

## 5. Unified Correlated Grid & Multi-Sheet Excel Export

When exploring multi-file hunt findings or cross-log attack timelines, `logparser-DFIR` can merge all matching events from disparate logs into a single, unified chronological view:

### 🌐 The Unified Correlated Grid
- **Cross-File Chronology**: Displays events from multiple logs interleaved chronologically in UTC.
- **Source File Jump**: Click any `📄 filename ↗` badge in the table to jump directly to that row in its native file's schema.
- **Context Preservation & Safe Return**: 
  - Click **`↩ Return to Unified View`** (or press `Alt + Left` or `Esc`) to restore your exact scroll position and filter context in the unified timeline.
  - The **`🎯 Last Inspected`** button remembers your jump history so you can move back and forth between deep single-log inspection and high-level correlation.
- **Row Details Drawer**: Click **`👁️ Details`** or double-click any row to open the side inspector drawer displaying every raw column and value from the source file.

### 📋 Normalized Details & Forensic Parameters
When investigating web server logs (Apache, Nginx, IIS W3C, PHP access/error logs, cloud proxy logs), simply knowing that a `POST` occurred is not enough. The Unified Correlated Grid provides a dedicated **`📋 Details / Parameters`** column that automatically normalizes and highlights crucial forensics metadata:

- **Color-Coded HTTP Status Badges**:
  - `🟢 [200 OK]`, `[201 Created]`, `[204 No Content]`: Successful requests and executions.
  - `🔵 [301 Moved]`, `[302 Found]`, `[304 Not Modified]`: Redirections and cache hits.
  - `🟠 [400 Bad Request]`, `[401 Unauthorized]`, `[403 Forbidden]`, `[404 Not Found]`: Client errors, permission drops, and missing resources.
  - `🔴 [500 Internal Server Error]`, `[502 Bad Gateway]`, `[503 Service Unavailable]`: Server faults and crash conditions.
  - **IIS Substatus Codes**: Automatically parsed and rendered cleanly (e.g. `[403.3 Forbidden]` for IIS Write Access Forbidden, `[401.1 Unauthorized]`).
- **Normalized Actions**:
  - Automatically synthesizes web requests into legible actions like `POST /wp-content/uploads/shell.php` instead of generic `POST` or blank entries.
- **Parameter Badges**:
  - Query parameters (e.g. `query=cmd=whoami&action=upload`)
  - Payload transfer sizes (e.g. `bytes=5420`)
  - User-Agents (e.g. `agent=curl/7.68.0`)
  - Structured JSON payloads flattened into readable forensic tags (`key=val`).
- **Instant Search & Triage Filtering**:
  - The search box above the Unified Grid matches directly against `details`, allowing examiners to search for `shell.php`, `200`, `403`, `cmd=`, `eval`, or `upload` across all logs simultaneously.

#### 🕵️ Webshell Investigation Walkthrough
To verify whether a suspected webshell was successfully uploaded or blocked:
1. Search `shell.php` or `upload` in the Unified Search bar.
2. Check the **Action** and **Details / Parameters** columns:
   - If the row displays `POST /uploads/shell.php` with a green `🟢 [200 OK]` badge and non-zero transfer `bytes=...`, the upload succeeded.
   - If the row displays `POST /uploads/shell.php` with an orange `🟠 [403 Forbidden]` or `[404 Not Found]` badge, the attempt was rejected or blocked by access controls.
   - Subsequent `GET /uploads/shell.php?cmd=whoami` with `🟢 [200 OK]` confirms active command execution.

### 📥 Multi-Sheet Excel & CSV Export (.xlsx / .csv)
Export the entire unified correlated investigation into an executive-ready workbook or structured text file:
- In the Unified View, click **📥 Export Excel** or **📥 Export CSV**.
- `logparser-DFIR` generates:
  1. **Unified Timeline Sheet (`.xlsx`)**: The primary cross-file chronological sequence containing:
     - `Physical Row #`
     - `Source File`
     - `Normalized Timestamp (UTC)`
     - `Epoch (ms)`
     - `User / Identity`
     - `Host / IP`
     - `Action / Operation`
     - `📋 Details / Parameters` (with formatted HTTP status codes, query strings, and payload metrics)
     - `MITRE ATT&CK TTPs`
  2. **Individual Source File Sheets (`.xlsx`)**: Dedicated sheets for each participating log file, preserving **100% of their raw native columns and unmodified forensic fields**.
  3. **CSV Export (`.csv`)**: Flattens the unified timeline into a single CSV including the new `Details / Parameters` column for easy pipeline ingestion.
- All exports operate 100% offline via native desktop file dialogs.


