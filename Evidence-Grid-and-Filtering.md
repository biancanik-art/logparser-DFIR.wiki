# Evidence Grid & Forensic Filtering

The **Evidence Grid** (`tab-grid`) is the primary investigative workspace of `logparser-DFIR`. Built on a high-performance, virtualized Tabulator engine backed by SQLite and FTS5, it allows examiners to navigate, search, slice, pin, and audit 100,000+ row log exports with zero lag and 100% offline privacy.

---

## 1. Core Architecture & Provenance

Every imported row in `logparser-DFIR` receives an immutable, 1-indexed `#` (`row_num`) corresponding exactly to its physical line position in the source `.xlsx` or `.csv` file. 

- **Deterministic Keyset Pagination**: Instead of slow SQL `OFFSET` queries that degrade as you page through deep logs, the grid uses keyset pagination on `(row_num)` or sorted columns, maintaining smooth 60fps scrolling and instantaneous page turns.
- **Page Size Controls**: Switch between 100, 300, 500, or 1,000 rows per page from the pagination toolbar.
- **No Schema Flattening**: Each imported file retains its exact original columns and headers.

---

## 2. Table Controls & Exploration Tools

### 📌 Column Pinning (Frozen Left Columns)
When analyzing wide logs (e.g. 50+ columns in EDR or cloud audit logs), critical context like timestamps, usernames, and hostnames can scroll out of view:
- Click the **Pin icon** (`📌` / `📍`) on any column header to freeze that column to the left edge of the grid.
- Pinned columns stay visible while you scroll horizontally through the remaining data columns.
- Click the pin icon again (or double-click the header) to unpin.

### 🔀 Keyset Sorting
- Click any column header to sort ascending (`▲`) or descending (`▼`).
- Click the **`#` header** to restore physical source row order.
- Keyset pagination seamlessly handles sorted paging without skipping or duplicating records.

### ⛶ Fullscreen / Maximize Mode
- Click **`⛶ Expand`** in the top right of the grid panel to enter distraction-free fullscreen mode.
- Press **`Esc`** or click **`✕ Minimize`** to return to standard multi-pane view.

### 💡 Visual Row Flashing
- When drilling down to an individual row from the AI Analyst or Multi-File Correlation, the grid automatically scrolls that row into view, selects it, and triggers an orange-yellow highlight flash (`analyst-row-flash`) so your eyes immediately catch the target event.

## 3. Row & Column Hiding (Session Suppression)

During investigations, logs often contain noisy, irrelevant columns or benign heartbeat rows that clutter the screen. `logparser-DFIR` allows examiners to hide unwanted columns and rows non-destructively without modifying the original evidence:

### 🙈 Hiding Columns
- **Instant Hide**: Hold `Alt` and click any column header to hide it immediately.
- **Right-Click Menu**: Right-click any column header and select **Hide Column**.
- **Multi-Column Hide**: Hold `Ctrl` (or `Cmd` on macOS) and click multiple column headers to select them, then press `Delete` to hide all selected columns in one stroke.

### 👁️ Unhiding Columns
- Look at the bottom status bar for the amber pill indicator: **`● N cols hidden`**.
- Click the amber **`● N cols hidden`** indicator to restore all hidden columns to the grid immediately.
- Alternatively, right-click any visible column header and select **Restore Hidden Columns**.

### 🚫 Hiding Rows
- Click a row to select it (or use `Shift + Click` / `Ctrl + Click` to select multiple rows), then press `Delete` or `Backspace`.
- Alternatively, right-click any row and select **Hide Row**.
- Hidden rows are suppressed from the current session view so you can focus strictly on suspicious activity.

### 🔄 Unhiding Rows
- Look at the bottom status bar for the red pill indicator: **`● N hidden`**.
- Click the red **`● N hidden`** indicator (or press `Esc`) to restore all hidden rows immediately.
- Alternatively, right-click any row and select **Restore Hidden Rows**.

---

## 4. Right-Click Context Menus & Shortcuts Cheat Sheet

Both column headers and data rows feature context menus for rapid mouse-driven workflows:

| Target | Menu Options | Description |
| :--- | :--- | :--- |
| **Column Header** | **Hide Column** | Suppresses the column from the grid (`Alt + Click`). |
| | **Pin Column to Left** | Freezes the column for horizontal scrolling. |
| | **Copy Column Name** | Copies the exact SQL/original header name to clipboard. |
| | **Restore Hidden Columns** | Unhides all suppressed columns. |
| **Grid Row** | **Hide Row** | Suppresses the row from view (`Delete` / `Backspace`). |
| | **Inspect Row Details** | Opens slide-over drawer with all raw fields. |
| | **Copy Row JSON** | Copies the row's key-value attributes as formatted JSON. |
| | **Restore Hidden Rows** | Unhides all suppressed rows (`Esc`). |

### ⌨ Shortcuts Modal (`F1` or `?`)
Click the **`⌨ Shortcuts`** button in the top toolbar (or press `F1` or `?`) to open the interactive keyboard shortcut cheat sheet at any time.

---

## 5. Instant Search vs. Structured Filters

`logparser-DFIR` offers two complementary ways to filter evidence:

### A. Free-Text FTS5 Instant Search
- Enter any string, IP, user, or keyword in the **Search...** box.
- Queries execute in sub-millisecond time via compiled SQLite Full-Text Search (FTS5) indexes.
- Search respects exact phrases when wrapped in quotes (`"New-InboxRule"`).

### B. Multi-Column Structured Filter Builder
In the left sidebar, click **`+ Add Filter`** to construct precise boolean criteria:
- **Column**: Select any column in the imported schema.
- **Operator**:
  - `equals` (`=`): Exact case-insensitive match.
  - `contains`: Substring match anywhere in the cell.
  - `starts_with`: Value prefix match.
  - `ends_with`: Value suffix match.
  - `greater_than` (`>`): Numeric or ISO-8601 temporal comparison.
  - `less_than` (`<`): Numeric or ISO-8601 temporal comparison.
- **Value**: Enter the filter target.
- Add multiple filter rows to create logical `AND` constraints across multiple columns.

---

## 6. The Active Filter Bar & Atomic Reset

Whenever any filter is applied—whether from manual search, column filters, Threat Enrichment drilldown, or AI Analyst queries:

1. **Active Filter Bar (`#grid-active-filter-bar`)**:
   - A persistent header appears directly above the grid table:
     `🔍 Evidence (252 rows) | MITRE Technique: T1078.004 | AI Evidence Search`
   - Clearly states what criteria is restricting the view and how many records matched.

2. **Atomic 1-Click Clear (`#grid-clear-filter-btn`)**:
   - Click the **`✕ Clear Filter`** button or press **`Esc`** to instantly wipe all active expressions, search terms, and AI query constraints.
   - The grid resets immediately to the full, unfiltered dataset.

---

## 7. Resilient Raw & Headerless Log Ingestion

Real-world evidence logs frequently lack formal header rows or consist of single-column raw text/error outputs (e.g. `php-fpm-error.xlsx`, Apache/Nginx error logs, raw syslog lines).

`logparser-DFIR` guarantees forensic resilience:
- **Never Rejects Evidence**: Files lacking headers or containing single-column message streams are never rejected.
- **Synthetic Column Generation**: Automatically assigns clean column definitions (`Column 1`, `raw_record`) while preserving row 1 as authentic forensic data.
- **Audit Warning Notice**: Displays a non-blocking warning notice in the file info bar (`⚠️ No header row detected. Synthetic columns assigned. First row preserved as data`) to maintain a complete chain-of-custody audit trail without interrupting your workflow.

---

## 8. Row Selection & Copying

- Click any row to select it; hold `Shift` or `Ctrl/Cmd` to select multiple rows.
- The selection badge in the bottom toolbar reports: `42 rows selected (Esc to clear)`.
- Press `Esc` to deselect all rows.

---

## 9. Smart Threat Drilldown & Multi-File Routing

When pivoting from **Threat Enrichment** or **Extracted IOCs** via **`🔍 View in Table`** or **`🔍 Filter Grid`**:

1. **Current Active File**: If the detected indicator or MITRE TTP occurrences reside in the currently active log file, the Evidence Grid immediately filters to those rows and displays the active filter pill above the table.
2. **Alternative Single File**: If the occurrences reside exclusively in another open evidence file, `logparser-DFIR` automatically switches the active dataset to that file and applies the filter seamlessly.
3. **Multi-File Occurrences (Unified View)**: If the threat indicator or technique spans **two or more loaded logs**, `logparser-DFIR` automatically transitions into the **Unified Correlated Grid**. This prevents the classic "no rows to show" blank screen that occurs when a single-file filter is applied to a file lacking those specific events. Instead, examiners see all cross-file events interleaved chronologically with normalized timestamps, actions, actors, and the `📋 Details / Parameters` column.

