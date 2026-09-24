# logparser-DFIR — Complete Forensic Examiner User Guide

Welcome to **logparser-DFIR**, a fast, fully offline desktop application designed specifically for Digital Forensics and Incident Response (DFIR) examiners handling large SIEM, EDR, and cloud log exports (Microsoft Sentinel, Secureworks Taegis, Microsoft Defender, CrowdStrike, Azure AD / Entra ID, M365 UAL, and generic CSV/Excel dumps).

> [!IMPORTANT]
> **The Air-Gapped Privacy Guarantee**:
> Nothing you load into `logparser-DFIR` ever leaves your machine. No telemetry, no cloud API calls, and no remote LLM requests. The application contains zero network sockets during analysis. The embedded AI Analyst runs entirely on your local CPU.

---

## The 6 DFIR Workspace Tools

`logparser-DFIR` organizes investigations into six specialized tabs designed for rapid triage, correlation, and deep evidence inspection:

```mermaid
graph TD
    A["1. Evidence Grid<br/>(tab-grid)"] --> B["2. Multi-File Correlation<br/>(tab-correlation)"]
    B --> C["3. AI Analyst<br/>(tab-analyst)"]
    C --> D["4. Extracted IOCs<br/>(tab-iocs)"]
    D --> E["5. Threat Enrichment<br/>(tab-enrichment)"]
    E --> F["6. Data Mapping & Rules<br/>(tab-rules)"]
```

1. **[Evidence Grid & Forensic Filtering](Evidence-Grid-and-Filtering)**:
   - High-speed virtualized data table with keyset pagination for 100,000+ rows.
   - Column pinning (`📌`), sorting, FTS5 instant search, and multi-column filter builders.
   - Active Filter Bar with 1-click atomic filter reset (`✕ Clear Filter`).

2. **[Multi-File Analysis & Cross-File Correlation](Multi-File-Analysis-and-Correlation)**:
   - Load 2 to 10+ disparate log exports simultaneously without forcing them into a sparse flattened schema.
   - **Global Pivot Search**: Parallel search across all open tables with instant row snippet previews.
   - **Shared Indicator Co-occurrence Matrix**: Detect indicators found in 2+ files and export the overlap matrix to Excel, CSV, or JSON.

3. **[AI Analyst Guide & DFIR Prompt Book](AI-Analyst-Guide-and-Prompt-Book)**:
   - On-device local LLM (Qwen2.5-1.5B GGUF) and semantic embeddings (all-MiniLM-L6-v2).
   - **Whole-Picture Action Bar (`🌐 Whole-Picture Filter`)**: 1-click isolation of all correlated events in the Evidence Grid.
   - Chronological timeline reconstruction with relative time offsets (`+3m 12s`) and single-click row chips (`row #42`).
   - Suggested Prompts Popover with multi-select checkboxes for combined inquiries.

4. **[Extracted IOCs & Entity Identification](IOC-Extraction-and-Threat-Enrichment#1-extracted-iocs-tab)**:
   - Automated parsing of IPv4, IPv6 (with private/VPN detection), Domains, URLs, Hashes, and Emails.
   - **Correlation & High-Entropy Entity Detection**: Device IDs, Session IDs, AADSessionIDs, App IDs, UniqueTokenIDs, Correlation IDs / Request IDs, Mailbox GUIDs, Message IDs, and File IDs.
   - Intelligent User-Agent separation (browsers, HTTP libraries, scanners, C2 frameworks, cloud CLIs).

5. **[Threat Enrichment & Attack Chains](IOC-Extraction-and-Threat-Enrichment#2-threat-enrichment-tab)**:
   - Interactive MITRE ATT&CK Tactics and Techniques cards with 1-click Evidence Grid drilldown.
   - Visualized Correlated Attack Chains linking sequential attacker behaviors.
   - One-click Forensic Threat Report generation (`.xlsx`).

6. **[Data Mapping & Custom Ignore Rules](Data-Mapping-and-Ignore-Rules)**:
   - Automatic column role inference (`timestamp`, `user`, `host`, `ip`, `command_line`, `operation`, `user_agent`, `status`).
   - UTC timestamp normalization with interactive timezone resolution for naive dates.
   - Custom noise suppression rules to mute repetitive benign background events while preserving 100% raw data integrity.

---

## Quick Start Walkthrough

```mermaid
graph LR
    A["1. Open File (.xlsx, .csv)"] --> B["2. Review Roles & Timezone"]
    B --> C["3. Explore Evidence Grid"]
    C --> D["4. Query AI Analyst"]
    D --> E["5. Generate Multi-Sheet Report"]
```

1. **Import Evidence**: Click **Open File** to load one or more `.xlsx`, `.xls`, or `.csv` exports (including bulk imports of 100+ files). The first file opens immediately while remaining files are auto-indexed in the background with real-time `⏳` progress indicators.
2. **Review Data Mapping**: The engine automatically samples row data and infers column roles. Confirm or adjust them in **Data Mapping & Rules**.
3. **Resolve Timezone**: If your timestamp column lacks an explicit UTC offset (`Z`), select your timezone from the prompt.
4. **Ask the AI Analyst**: Switch to **AI Analyst**, enter an investigative question (e.g. *"show failed logins followed by powershell execution for alice, chronologically"*), or use the multi-select suggested prompts popover.
5. **Isolate Correlated Events**: Use the **🌐 Whole-Picture Filter** button to filter the Evidence Grid directly to all correlated rows in 1 click.
6. **Export Your Report**: Click **Threat Report** or **Generate Report** to produce an executive and technical multi-sheet `.xlsx` workbook with full line-by-line provenance.

---

## Keyboard Shortcuts & Power Features

- `F1` or `?`: Open the in-app interactive Keyboard Shortcuts modal (`⌨ Shortcuts`).
- `Alt + Click` on Header: Instantly hide any column from the Evidence Grid.
- `Ctrl/Cmd + Click` on Headers: Select multiple columns, then press `Delete` to hide them in bulk.
- `Delete` or `Backspace` on Row(s): Suppress selected rows from the active view.
- Click `● N cols hidden`: Instantly restore all hidden columns (bottom status bar).
- Click `● N hidden`: Instantly restore all hidden rows (bottom status bar).
- `Esc`: Clear active grid filters, restore hidden rows, dismiss fullscreen expansion, or deselect rows.
- `⛶ Expand`: Toggle full-screen view for the active table.
- `Ctrl/Cmd + F`: Focus the instant search filter box.
- **Sidebar Toggle (`☰`)**: Collapse the left control panel to maximize table viewing width.
- **File Switcher (`Active:`)**: Switch active logs instantly without reloading from disk.
