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

---

## 3. Instant Search vs. Structured Filters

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

## 4. The Active Filter Bar & Atomic Reset

Whenever any filter is applied—whether from manual search, column filters, Threat Enrichment drilldown, or AI Analyst queries:

1. **Active Filter Bar (`#grid-active-filter-bar`)**:
   - A persistent header appears directly above the grid table:
     `🔍 Evidence (252 rows) | MITRE Technique: T1078.004 | AI Evidence Search`
   - Clearly states what criteria is restricting the view and how many records matched.

2. **Atomic 1-Click Clear (`#grid-clear-filter-btn`)**:
   - Click the **`✕ Clear Filter`** button or press **`Esc`** to instantly wipe all active expressions, search terms, and AI query constraints.
   - The grid resets immediately to the full, unfiltered dataset.

---

## 5. Row Selection & Copying

- Click any row to select it; hold `Shift` or `Ctrl/Cmd` to select multiple rows.
- The selection badge in the bottom toolbar reports: `42 rows selected (Esc to clear)`.
- Press `Esc` to deselect all rows.
