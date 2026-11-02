# logparser-DFIR — Complete Forensic Examiner User Guide

Welcome to **logparser-DFIR**, a fast, fully offline desktop application designed specifically for Digital Forensics and Incident Response (DFIR) examiners handling large SIEM, EDR, and cloud log exports (KAPE triage outputs, Microsoft Sentinel, Microsoft Defender, CrowdStrike, Azure AD / Entra ID, M365 UAL, Windows Event Logs, EVTX, and generic CSV/TSV/JSON/Excel dumps).

> [!IMPORTANT]
> **The Air-Gapped Privacy Guarantee**:
> Nothing you load into `logparser-DFIR` ever leaves your machine without your explicit consent. In **Offline Forensic Mode**, the application performs zero telemetry, zero cloud API calls, and opens zero network sockets. The embedded AI engine runs 100% locally on your workstation CPU. If an optional Google Gemini API key is configured in `⚙ Settings`, requests use direct, secure HTTPS calls to Google's official Gemini endpoint strictly for selected AI narrative and deobfuscation tasks.

---

## The 5 DFIR Workspace Tools

`logparser-DFIR` organizes investigations into five purpose-built tabs designed for rapid triage, correlation, and deep evidence inspection:

```mermaid
graph TD
    A["1. Evidence Grid<br/>(tab-grid)"] --> B["2. Targeted Hunt & Master Timeline<br/>(tab-correlation)"]
    B --> C["3. Extracted IOCs (Multi-File)<br/>(tab-iocs)"]
    C --> D["4. Threat Enrichment<br/>(tab-enrichment)"]
    D --> E["5. Data Mapping & Rules<br/>(tab-rules)"]
```

1. **[Evidence Grid & Forensic Filtering](Evidence-Grid-and-Filtering)** (`tab-grid`):
   - High-speed virtualized data table with keyset pagination for 100,000+ to 1,000,000+ rows.
   - **Timeline Explorer–Style Inline Column Filters**: Per-column instant filter row supporting `∋ contains`, `!∋ notContains`, `= equals`, `≠ notEquals`, `^ startsWith`, `$ endsWith`, `>`, `<`, `∅ isEmpty`, and `!∅ isNotEmpty`, with prefix shortcuts (`!not`, `=exact`, `!=not_exact`, `^prefix`, `$suffix`).
   - **Slide-Over Row Detail Drawer & AI Deobfuscator**: Inspect all raw source fields and run deterministic offline deobfuscation (Base64, UTF-16LE, PowerShell `-EncodedCommand`, hex, URL, carets/backticks) with MITRE ATT&CK tagging and IOC extraction.
   - Column pinning (`📌`), sorting, FTS5 instant search, and Active Filter Bar with 1-click atomic filter reset (`✕ Clear Filter`).

2. **[Targeted Hunt & Forensic Master Timeline](Multi-File-Analysis-and-Correlation)** (`tab-correlation`):
   - Ingest dozens or hundreds of disparate logs (e.g. 35 KAPE CSVs, M365 UAL, Windows Event Logs, Sysmon, Firewall, VPN) simultaneously without forcing them into a sparse flattened schema.
   - **1. Incident Time Window (UTC)**: Scope investigations with `FROM (UTC)` and `TO (UTC)` time boundaries, dynamic earliest/latest timestamp indicators, and presets (`Full Range`, `Last 1 Hour`, `Last 24 Hours`).
   - **2. Targeted IOC Hunting Set**: Multiline indicator hunting workbench supporting IPs, CIDRs, domains, hashes, usernames, and command keywords with `.txt` / `.csv` bulk import.
   - **3. Master Timeline Output**: Deterministic chronological event correlation across all open files, 1-click viewing in the **Unified Correlated Grid**, multi-sheet forensic workbook export (`.xlsx`), and automated **Incident Narrative Generation** (Gemini AI or Offline).

3. **[Extracted IOCs (Multi-File)](IOC-Extraction-and-Threat-Enrichment#1-extracted-iocs-tab)** (`tab-iocs`):
   - Automated parsing and deduplication of IPv4, IPv6 (with private/VPN detection), Domains, URLs, Hashes, and Emails.
   - **High-Entropy Correlation Entity Detection**: Device IDs, Session IDs, AADSessionIDs, App IDs, UniqueTokenIDs, Correlation IDs / Request IDs, Mailbox GUIDs, Message IDs, and File IDs.
   - Categorized User-Agent separation (browsers, HTTP libraries, scanners, C2 frameworks, cloud CLIs).
   - One-click bulk export to Excel (`.xlsx`) or filtered views.

4. **[Threat Enrichment & Attack Chains](IOC-Extraction-and-Threat-Enrichment#2-threat-enrichment-tab)** (`tab-enrichment`):
   - Interactive MITRE ATT&CK Tactics and Techniques cards with 1-click Evidence Grid drilldown.
   - Visualized Correlated Attack Chains linking sequential attacker behaviors across temporal windows.
   - Seamless cross-file routing: single-log hits switch to that log; multi-file hits route to the Unified Correlated Grid.
   - One-click Forensic Threat Report generation (`.xlsx`).

5. **[Data Mapping & Custom Ignore Rules](Data-Mapping-and-Ignore-Rules)** (`tab-rules`):
   - Automatic column role inference (`timestamp`, `user`, `host`, `ip`, `command_line`, `operation`, `user_agent`, `status`).
   - UTC timestamp normalization with interactive timezone resolution for naive dates and date convention disambiguation (`MM/DD/YYYY` vs `DD/MM/YYYY`).
   - Custom noise suppression rules to mute repetitive benign background events while preserving 100% raw data integrity in the evidence store.

---

## Quick Start Walkthrough

```mermaid
graph LR
    A["1. Open File / Folder"] --> B["2. Review Roles & Timezone"]
    B --> C["3. Explore Evidence Grid"]
    C --> D["4. Targeted Hunt / Master Timeline"]
    D --> E["5. Export Forensic Workbook"]
```

1. **Import Evidence**: Click **Open File...** to select individual logs, or **Open Folder...** to ingest entire triage directories (e.g. KAPE output folders with 35+ CSVs). The primary file displays immediately while remaining files are auto-indexed in the background with real-time `⏳` status indicators.
2. **Review Data Mapping & Timezones**: The engine automatically samples row data and infers column roles. If naive timestamps or slash-date conventions (`05/06/2026`) are detected, confirm UTC and date order (`MM/DD/YYYY` vs `DD/MM/YYYY`) in **Data Mapping & Rules**.
3. **Filter in the Evidence Grid**: Use the **Timeline Explorer inline filters** directly under column headers or the global search box. Double-click any row to inspect raw attributes or run the inline **Deobfuscate / Explain (AI)** tool.
4. **Targeted Multi-Log Hunt**: Switch to **Targeted Hunt & Master Timeline**, enter your incident timeframe (`FROM` / `TO`), paste known indicators (IPs, hashes, usernames) into the IOC Hunting Set, and click **Search Across All Files & Generate Master Timeline**.
5. **Inspect the Master Timeline**: Click **View Master Timeline in Grid** to review the merged, chronological cross-log sequence. Click any `📄 filename ↗` badge to jump directly into the native log file at that exact physical row.
6. **Export Your Report**: Click **Export Workbook (.xlsx)** to generate a multi-sheet forensic workbook containing the Master Timeline, searched indicator findings, hunting lists, and evidence file manifests.

---

## Keyboard Shortcuts & Power Features

- `F1` or `?`: Open the in-app interactive Keyboard Shortcuts modal (`⌨ Shortcuts`).
- **Inline Column Filter Row**: Click operator badge (`∋`) on any column to pick operators, or type shortcuts (`!term` for not contains, `=exact`, `!=not_exact`, `^prefix`, `$suffix`).
- `Alt + Click` on Header: Instantly hide any column from the Evidence Grid.
- `Ctrl/Cmd + Click` on Headers: Select multiple columns, then press `Delete` to hide them in bulk.
- `Delete` or `Backspace` on Row(s): Suppress selected rows from the active view.
- Click `● N cols hidden`: Instantly restore all hidden columns (bottom status bar).
- Click `● N hidden`: Instantly restore all hidden rows (bottom status bar).
- `Esc`: Clear active grid filters, exit Unified View, restore hidden rows, or dismiss popovers.
- `⛶ Expand`: Toggle full-screen view for the active table.
- `Ctrl/Cmd + F`: Focus the instant search filter box.
- **Sidebar Toggle (`☰`)**: Collapse the left control panel to maximize table viewing width.
- **File Switcher (`Active:`)**: Switch active logs instantly without reloading from disk.
- **Settings (`⚙ Settings`)**: Configure Google Gemini AI models (`gemini-2.5-flash`, `pro`, `flash-lite`, `gemma-3`) or toggle 100% Offline Forensic Mode.
