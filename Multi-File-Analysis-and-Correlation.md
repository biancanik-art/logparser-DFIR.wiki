# Targeted Hunt & Forensic Master Timeline

During real-world Digital Forensics and Incident Response (DFIR) investigations, evidence is rarely contained in a single log file. Examiners frequently triage dozens or hundreds of disparate exports covering different time windows, log sources, or hosts (e.g. KAPE triage packages with 35+ CSVs, M365 Unified Audit Logs, firewall traffic, VPN authentication, and Windows Event Logs).

---

## 1. Why Schema-Preserving Correlation Beats Blind Merging

A common impulse in multi-log triage is attempting to concatenate or merge all files into a single flat table. In DFIR, this breaks down because:
- **Disparate Schemas**: An M365 UAL export has SaaS columns (`UserId`, `Operation`, `Workload`), a firewall export has network columns (`src_ip`, `dst_port`, `bytes_sent`), an `$MFT` export has filesystem columns (`Created0x10`, `ParentPath`), and a Sysmon export has process execution columns (`Image`, `CommandLine`).
- **Data Sparsity**: Merging disparate schemas into a single table produces a massive, mostly empty table where 80%+ of cells are blank, confusing examiners and degrading query performance.
- **Context Loss**: Different logs have different semantics. Collapsing them erases the specialized schema structure that makes each log source intelligible.

### The Solution: Parallel Schema-Preserving Cross-Log Correlation
`logparser-DFIR` maintains each log file in its own optimized SQLite database with independent column schemas and dedicated FTS5 full-text indexing. It correlates multiple files simultaneously across two dimensions:
1. **Targeted Multi-Log Hunting & Forensic Master Timeline**: Query specific timeframes and indicator sets across all open files, producing a unified, chronological master timeline.
2. **Global Entity Pivot Search & IOC Co-occurrence Matrix**: Discover shared indicators (IPs, domains, hashes, sessions, device IDs) that co-occur across logs.

```mermaid
graph TD
    User["Incident Window + IOC Hunting Set"] --> Master["Parallel Multi-Log Correlation Engine"]
    Master --> F1["Log 1: EvtxECmd_Output.csv (543k rows)"]
    Master --> F2["Log 2: MFTECmd_$MFT_Output.csv (1.4M rows)"]
    Master --> F3["Log 3: AutomaticDestinations.csv (1.3k rows)"]
    F1 --> TL["Correlated Forensic Master Timeline (UTC)"]
    F2 --> TL
    F3 --> TL
    TL --> Grid["View Master Timeline in Unified Grid"]
    TL --> Xlsx["Export 4-Sheet Forensic Workbook (.xlsx)"]
    TL --> AI["Generate Executive Narrative (Gemini / Offline)"]
```

---

## 2. Multi-File Ingestion & Automatic Background Indexing

1. **Bulk Evidence Selection**: Click **Open File...** to select multiple files, or click **Open Folder...** to ingest entire triage directories (e.g. KAPE output folders with 35+ CSVs).
2. **Instant Primary Access**: `logparser-DFIR` loads and displays the **first file** immediately in the Evidence Grid, so you can begin inspecting evidence without waiting for the entire batch to finish.
3. **Automatic Background Batch Indexing**: 
   - All remaining files are automatically parsed, schema-analyzed, and indexed into local SQLite databases (`.sqlite3`) in the background.
   - You **do not need to click or switch through every file manually** to enable correlation or timeline generation.
4. **Real-Time Progress & Status Badges**:
   - Files undergoing background ingestion display a `⏳ (indexing...)` badge in the **Active:** file switcher and correlation cards.
   - As each file completes, its verified row count (e.g. `543,050 rows, 27 columns (cached)`) appears automatically.
   - If an individual file in a large batch is malformed, it fails independently with an error badge (`⚠️ (failed)`) without aborting or corrupting the other files in the case.
5. **Active File Switcher**: Use the toolbar **Active:** dropdown (`[1/34 files]`) or the **Switch** button on any file card in the correlation tab to switch between evidence logs instantly.

---

## 3. Targeted Hunt & Master Timeline Workbench (`tab-correlation`)

The **Targeted Hunt & Master Timeline** tab provides a streamlined 3-step investigation workbench:

### Step 1: Incident Time Window (UTC)
Scope your investigation to the relevant incident window:
- **`FROM (UTC)`**: Enter the start timestamp (e.g., `2026-10-31 00:00:00`).
- **`TO (UTC)`**: Enter the end timestamp (e.g., `2026-10-31 23:59:59`).
- **Quick Presets**: Click `[ Full Range ]`, `[ Last 1 Hour ]`, `[ Last 24 Hours ]`, or `[ Clear Window ]`.
- **Dynamic Timeframe Indicator**: Displays the earliest and latest timestamps across all loaded evidence (e.g. `Evidence timeframe: 2026-10-15 04:12:00 to 2026-11-01 18:30:00 UTC`).

### Step 2: Targeted IOC Hunting Set
Paste known threat indicators and target entities into the monospace hunting set box:
- Accepts IPs, CIDR blocks, domain names, file hashes (MD5, SHA1, SHA256), usernames, machine names, and process keywords.
- Separate values with newlines, commas, or spaces.
- **Import TXT / CSV**: Click **Import TXT / CSV** to load external threat intelligence feeds or IOC lists directly.
- Real-time indicator counter confirms parsed indicators (e.g. `14 indicators detected`).

### Step 3: Master Timeline Execution & Actions
Click **`🎯 Search Across All Files & Generate Master Timeline`**:
- The correlation engine queries all open SQLite databases in parallel.
- Evaluates full-text search (FTS5) indexes and exact indicator matches within the requested time boundaries.
- When no indicators are entered, it builds a complete chronological baseline across all evidence files.

#### Dedicated Action Bar
Once the Master Timeline is generated, three primary actions become available:

1. **`[ 🌐 View Master Timeline in Grid ]`**:
   - Opens the **Unified Correlated Grid** in Tab 1, displaying all cross-file events interleaved chronologically with normalized timestamps, actions, actors, and details.
2. **`[ 📥 Export Forensic Workbook (.xlsx) ]`**:
   - Generates an executive-ready multi-sheet forensic workbook containing:
     - `MASTER_TIMELINE`: Chronological events across all files.
     - `SEARCHED_IOC_FINDINGS`: Hits per searched indicator with file provenance.
     - `IOC_HUNTING_LIST`: Complete manifest of queried indicators.
     - `EVIDENCE_FILES`: Full inventory of participating evidence files and row counts.
3. **`[ ✨ Generate Narrative (Gemini / Offline) ]`**:
   - Automatically synthesizes the timeline into an executive briefing, attack progression story, identified threat entities, and MITRE ATT&CK mappings. Runs via Google Gemini AI when configured, or using the deterministic offline narrative engine.
4. **`[ 🔄 Refresh ]`**:
   - Located in the tab header to instantly re-query all files and refresh the Master Timeline.

---

## 4. Deterministic Master Timeline Querying (Forensic Reproducibility)

In digital forensics, **two examiners analyzing the same evidence must achieve bit-for-bit identical results**.

In `logparser-DFIR`:
- When generating a Master Timeline without keywords, the engine queries the raw `rows` table directly (`SELECT row_num FROM rows ORDER BY row_num ASC LIMIT 500`).
- **Zero Hidden Filter Persistence**: Background threat scans or previous in-grid filter sessions will **never silently restrict** your Master Timeline to a subset of events.
- To ensure full consistency between colleagues:
  1. Confirm the same primary timestamp column under **Data Mapping & Rules**.
  2. Confirm `UTC` and explicit date conventions (`MM/DD/YYYY` vs `DD/MM/YYYY`) during timestamp normalization.
  3. Ensure all files show `(cached)` before triggering correlation.

---

## 5. The Unified Correlated Grid

When exploring the Master Timeline or multi-file hunt findings:

### 🌐 Cross-File Chronological Interleaving
- Events from disparate logs (Windows Security events, firewall drops, SaaS logins, `$MFT` file creations) are sorted strictly by normalized UTC epoch milliseconds.
- Pinned `#` column preserves sequential ordering.

### 📄 Source File Jumping & Native Inspection
- Every row displays a **`📄 filename ↗`** badge.
- Click the badge to immediately jump to that source file in the Evidence Grid, focused at that **exact physical row number in its native schema**.

### ↩ Context Preservation & Safe Return
- Click **`↩ Return to Unified View`** (or press `Alt + Left` or `Esc`) to restore your exact scroll position and filter context in the unified timeline.
- The **`Row #N`** quick-nav badge remembers your last inspected location.

### 📋 Normalized Details & Forensic Parameters
When investigating web server logs (Apache, Nginx, IIS W3C, PHP access/error logs, cloud proxy logs), the Unified Correlated Grid provides a dedicated **`📋 Details / Parameters`** column that automatically normalizes and highlights crucial forensics metadata:

- **Color-Coded HTTP Status Badges**:
  - `🟢 [200 OK]`, `[201 Created]`, `[204 No Content]`: Successful requests.
  - `🔵 [301 Moved]`, `[302 Found]`, `[304 Not Modified]`: Redirections and cache hits.
  - `🟠 [400 Bad Request]`, `[401 Unauthorized]`, `[403 Forbidden]`, `[404 Not Found]`: Client errors and access drops.
  - `🔴 [500 Internal Server Error]`, `[502 Bad Gateway]`, `[503 Service Unavailable]`: Server crash conditions.
  - **IIS Substatus Codes**: Automatically parsed (e.g. `[403.3 Forbidden]` for Write Access Forbidden).
- **Normalized Actions & Parameters**:
  - Synthesizes web requests into legible actions like `POST /wp-content/uploads/shell.php`.
  - Parses query strings (`query=cmd=whoami&action=upload`), transfer bytes (`bytes=5420`), and User-Agents (`agent=curl/7.68.0`).

#### 🕵️ Webshell Investigation Walkthrough
1. Search `shell.php` or `upload` in the Unified Search bar or inline column filter.
2. Check the **Action** and **Details / Parameters** columns:
   - `POST /uploads/shell.php` with `🟢 [200 OK]` and non-zero `bytes=...` confirms a successful upload.
   - Subsequent `GET /uploads/shell.php?cmd=whoami` with `🟢 [200 OK]` confirms active command execution.

---

## 6. Global Pivot Search & Indicator Co-occurrence Matrix

In addition to the Master Timeline, examiners can pivot on individual entities:
1. Open the **"Or search a single quick term across all files"** accordion.
2. Enter any search term (e.g. `198.51.100.45`, `alice@corp.local`, `mimikatz`).
3. Results display per-file hit counts and instant snippet previews with 1-click drilldown into the native log file.
