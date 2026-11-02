# Evidence Grid & Forensic Filtering

The **Evidence Grid** (`tab-grid`) is the primary investigative workspace of `logparser-DFIR`. Built on a high-performance, virtualized Tabulator engine backed by SQLite and FTS5, it allows examiners to navigate, search, slice, pin, deobfuscate, and audit 100,000+ to 1,000,000+ row log exports with zero lag and complete privacy.

---

## 1. Core Architecture & Provenance

Every imported row in `logparser-DFIR` receives an immutable, 1-indexed `#` (`row_num`) corresponding exactly to its physical line position in the source `.xlsx`, `.csv`, `.tsv`, or `.evtx` file. 

- **Deterministic Keyset Pagination**: Instead of slow SQL `OFFSET` queries that degrade as you page through deep logs, the grid uses keyset pagination on `(row_num)` or sorted columns, maintaining smooth 60fps scrolling and instantaneous page turns.
- **Page Size Controls**: Switch between 100, 300, 500, or 1,000 rows per page from the pagination toolbar.
- **No Schema Flattening**: Each imported file retains its exact original columns, nested JSON/EVTX fields, and authentic headers.

---

## 2. Timeline Explorer–Style Inline Column Filters

`logparser-DFIR` features an integrated, per-column inline filter row positioned directly below every column header, modeled after Eric Zimmerman's Timeline Explorer.

```
┌─────────────────────────────────┬─────────────────────────────────┬─────────────────────────────────┐
│ #                               │ 🕒 Timestamp (UTC)              │ ⚡ Operation / Action           │
├─────────────────────────────────┼─────────────────────────────────┼─────────────────────────────────┤
│ [ ∋ ] [                     ]   │ [ ∋ ] [ 2026-10-31          ]   │ [ !∋] [ KeepAlive           ]   │
└─────────────────────────────────┴─────────────────────────────────┴─────────────────────────────────┘
```

### Supported Filter Operators
Click the operator symbol button (`[ ∋ ]`) to the left of any column filter input to select an operator from the popup menu:

| Symbol | Operator | Description |
| :---: | :--- | :--- |
| `∋` | **Contains** | Matches rows where the cell contains the specified text (case-insensitive). |
| `!∋` | **!Contains (Not Contains)** | Matches rows where the cell does **not** contain the specified text. |
| `=` | **Equals** | Matches rows where the cell value is exactly equal to the target. |
| `≠` | **Not Equals** | Matches rows where the cell value is not equal to the target (`!=`). |
| `^` | **Starts With** | Matches rows where the cell value begins with the prefix. |
| `$` | **Ends With** | Matches rows where the cell value ends with the suffix. |
| `>` | **Greater Than** | Numeric or ISO-8601 chronological comparison (`val > target`). |
| `<` | **Less Than** | Numeric or ISO-8601 chronological comparison (`val < target`). |
| `∅` | **Is Empty** | Matches rows where the cell is blank, `null`, or undefined. |
| `!∅` | **Is NOT Empty** | Matches rows where the cell contains any non-blank value. |

### Dynamic Shorthand Typing Shortcuts
Examiners do not need to click the operator popup for every filter. You can type intuitive prefix shortcuts directly into the filter text box:

- Type `!term` (e.g. `!healthcheck`) &rarr; Automatically sets operator to **`!∋ !Contains`**.
- Type `=exact` (e.g. `=4624`) &rarr; Automatically sets operator to **`= Equals`**.
- Type `!=term` (e.g. `!=SYSTEM`) &rarr; Automatically sets operator to **`≠ Not Equals`**.
- Type `^prefix` (e.g. `^svchost`) &rarr; Automatically sets operator to **`^ Starts With`**.
- Type `$suffix` (e.g. `$.exe`) &rarr; Automatically sets operator to **`$ Ends With`**.

### Multi-Column Compound Filtering
Combine inline filters across as many columns as needed. The grid status bar immediately updates with compound filter metrics:
`5,230 events matching [Time: 2026-10-31 & 3 column filter(s) & "powershell"] (filtered from 543,050)`

---

## 3. Slide-Over Row Detail Drawer & Forensic Deobfuscator

To inspect complex payloads, JSON attributes, or wide records without losing your place in the grid, click the **`👁️ Details`** button on any row or double-click the row:

1. **Slide-Over Inspector**: A dedicated side drawer opens, displaying every raw field, nested object, and original value from the evidence source.
2. **Searchable Attributes**: Filter drawer fields instantly to find specific parameters (`CommandLine`, `UserAgent`, `TargetUserName`).
3. **Copy to Clipboard**: Copy individual values or export the full record as formatted JSON with a single click.

### ✨ Forensic Deobfuscator & AI Explainer (`[ ✨ Deobfuscate / Explain (AI) ]`)
When analyzing suspicious commands (e.g. PowerShell, Base64 strings, hex encodings, or heavily escaped scripts), click the **`✨ Deobfuscate / Explain (AI)`** button inside the detail drawer:

- **100% Offline Deterministic Decoding**:
  - Automatically detects and decodes **PowerShell `-EncodedCommand` (UTF-16LE Base64)**.
  - Decodes standard RFC 4648 Base64 payloads and hexadecimal strings.
  - URL-decodes percent-encoded queries (`%20`, `%2e%2e%2f`).
  - Strips PowerShell caret (`^`) and backtick (``` ` ```) obfuscation tokens.
- **Threat Extraction & MITRE ATT&CK Mapping**:
  - Automatically identifies extracted secondary IOCs (IPs, domains, malicious dropped executables).
  - Tags identified techniques (e.g., `T1059.001 PowerShell`, `T1027 Obfuscated Files or Information`, `T1105 Ingress Tool Transfer`).
- **Contextual Gemini AI Assistance**: If an optional Google Gemini API key is configured in `⚙ Settings`, examiners can request an in-depth behavioral explanation of the attacker's intent and secondary staging stages.

---

## 4. Date & Time Range Filtering

To isolate events within an incident timeframe:
- **Timestamp Header Double-Click**: Double-click the **`🕒 Timestamp (UTC)`** header to open the quick Date/Time Filter Popover.
- **Preset Boundaries**: Select from presets (`Last 1 Hour`, `Last 24 Hours`, `Full Range`) or enter explicit `From` and `To` UTC timestamps.
- **Epoch Normalization**: Dates entered in ISO-8601 (`2026-10-31 14:00:00`) or standard date formats are converted to UTC epoch milliseconds and evaluated with microsecond precision.

---

## 5. Table Controls & Exploration Tools

### 📌 Column Pinning (Frozen Left Columns)
When analyzing wide logs (e.g. 30–80 columns in Defender, Sentinel, or KAPE `$MFT` outputs):
- Click the **Pin icon** (`📌`) on any column header to freeze that column to the left edge of the grid.
- Pinned columns stay visible while you scroll horizontally through the remaining data columns.
- Click the pin icon again to unpin.

### 🔀 Keyset Sorting
- Click any column header to sort ascending (`▲`) or descending (`▼`).
- Click the **`#` header** to restore physical source row order.
- Keyset pagination handles sorted paging without skipping or duplicating records.

### ⛶ Fullscreen / Maximize Mode
- Click **`⛶ Expand`** in the top right of the grid panel to enter distraction-free fullscreen mode.
- Press **`Esc`** or click **`✕ Minimize`** to return to standard multi-pane view.

### 💡 Visual Row Flashing
- When drilling down to an individual row from Threat Enrichment or the Master Timeline, the grid automatically scrolls that row into view, selects it, and triggers an orange highlight flash (`analyst-row-flash`) so your eyes immediately locate the target event.

---

## 6. Row & Column Hiding (Session Suppression)

During investigations, logs often contain noisy, irrelevant columns or benign heartbeat rows that clutter the screen. `logparser-DFIR` allows examiners to hide unwanted columns and rows non-destructively without modifying the original evidence:

### 🙈 Hiding Columns
- **Instant Hide**: Hold `Alt` and click any column header to hide it immediately.
- **Right-Click Menu**: Right-click any column header and select **Hide Column**.
- **Multi-Column Hide**: Hold `Ctrl` (or `Cmd` on macOS) and click multiple column headers to select them, then press `Delete` to hide all selected columns in one stroke.

### 👁️ Unhiding Columns
- Look at the bottom status bar for the amber pill indicator: **`● N cols hidden`**.
- Click the amber indicator to restore all hidden columns to the grid immediately.
- Alternatively, right-click any visible column header and select **Restore Hidden Columns**.

### 🚫 Hiding Rows
- Click a row to select it (or use `Shift + Click` / `Ctrl + Click` to select multiple rows), then press `Delete` or `Backspace`.
- Alternatively, right-click any row and select **Hide Row**.
- Hidden rows are suppressed from the current session view so you can focus strictly on suspicious activity.

### 🔄 Unhiding Rows
- Look at the bottom status bar for the red pill indicator: **`● N hidden`**.
- Click the red indicator (or press `Esc`) to restore all hidden rows immediately.

---

## 7. The Active Filter Bar & Atomic Reset

Whenever any filter is applied—whether from inline column filters, FTS5 instant search, Threat Enrichment drilldown, or time windows:

1. **Active Filter Bar (`#grid-active-filter-bar`)**:
   - A persistent banner appears directly above the grid table:
     `🔍 Evidence (252 rows) | MITRE Technique: T1078.004 | 2 column filter(s)`
   - Clearly states what criteria is restricting the view and how many records matched.

2. **Atomic 1-Click Clear (`#grid-clear-filter-btn`)**:
   - Click the **`✕ Clear Filter`** button or press **`Esc`** to instantly wipe all active expressions, inline column filters, search terms, and query constraints.
   - The grid resets immediately to the full, unfiltered dataset.

---

## 8. Resilient Raw & Headerless Log Ingestion

Real-world evidence logs frequently lack formal header rows or consist of single-column raw text/error outputs (e.g. `php-fpm-error.xlsx`, Apache/Nginx error logs, raw syslog lines).

`logparser-DFIR` guarantees forensic resilience:
- **Never Rejects Evidence**: Files lacking headers or containing single-column message streams are never rejected.
- **Synthetic Column Generation**: Automatically assigns clean column definitions (`Column 1`, `raw_record`) while preserving row 1 as authentic forensic data.
- **Audit Warning Notice**: Displays a non-blocking warning notice in the file info bar (`⚠️ No header row detected. Synthetic columns assigned. First row preserved as data`) to maintain a complete chain-of-custody audit trail without interrupting your workflow.

---

## 9. Smart Threat Drilldown & Multi-File Routing

When pivoting from **Threat Enrichment** or **Extracted IOCs** via **`🔍 View in Table`** or **`🔍 Filter Grid`**:

1. **Current Active File**: If the detected indicator or MITRE TTP occurrences reside in the currently active log file, the Evidence Grid immediately filters to those rows and displays the active filter pill above the table.
2. **Alternative Single File**: If the occurrences reside exclusively in another open evidence file, `logparser-DFIR` automatically switches the active dataset to that file and applies the filter seamlessly.
3. **Multi-File Occurrences (Unified View)**: If the threat indicator or technique spans **two or more loaded logs**, `logparser-DFIR` automatically transitions into the **Unified Correlated Grid**. Examiners see all cross-file events interleaved chronologically with normalized timestamps, actions, actors, and the `📋 Details / Parameters` column.
