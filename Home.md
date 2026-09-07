# log-parser — DFIR User Guide & Documentation

Welcome to **log-parser**, a fast, fully offline desktop application designed specifically for Digital Forensics and Incident Response (DFIR) examiners handling large SIEM, EDR, and cloud log exports (Microsoft Sentinel, Secureworks Taegis, Microsoft Defender, CrowdStrike, and generic CSV/Excel dumps).

> [!IMPORTANT]
> **The Air-Gapped Privacy Guarantee**:
> Nothing you load into `log-parser` ever leaves your machine. No telemetry, no cloud API calls, and no remote LLM requests. The application contains zero network sockets during analysis. The embedded AI Analyst runs entirely on your local CPU.

---

## What's New in v0.2.7

- **5-Tab DFIR Workspace**: Switch between Evidence Grid, AI Analyst, Extracted IOCs, Threat Enrichment, and Data Mapping & Rules.
- **Local AI Analyst**: Ask plain-language questions powered by embedded Qwen2.5-1.5B (GGUF) and all-MiniLM-L6-v2 embeddings directly on CPU.
- **Fullscreen Table Expansion**: Maximize any data table with the `⛶ Expand` toggle to inspect wide logs comfortably.
- **Multi-File Switcher**: Load multiple log exports and switch between them instantly from the header dropdown.
- **Automated IOC Extraction**: High-speed extraction of IP addresses, domain names (with email/URL parsing), file hashes, emails, and URLs.
- **Zero Default Noise Rules**: Built-in noise rules cleared (0 active) so no evidence is hidden by default.

---

## Documentation Index

Explore the dedicated documentation guides:

1. **[AI Analyst Guide & DFIR Prompt Book](AI-Analyst-Guide-and-Prompt-Book)**
   - Complete architectural overview of the local Qwen + MiniLM engine.
   - Comprehensive prompt cookbook for ransomware, credential dumping, LOLBins, lateral movement, persistence, and BEC.
   - Best practices for custom prompt engineering.

2. **[Multi-File Analysis & Cross-File Correlation](Multi-File-Analysis-and-Correlation)**
   - Multi-file ingestion and header File Switcher in v0.2.7.
   - Cross-file IOC cross-referencing and timeline alignment techniques.
   - Roadmap specification for unified multi-file merged timelines.

3. **[IOC Extraction & Threat Intelligence](IOC-Extraction-and-Threat-Enrichment)**
   - Automatic extraction of IPs, Domains, Hashes, Emails, and URLs.
   - Built-in false-positive suppression (filtering browser versions and telemetry).
   - MITRE ATT&CK, BEC detection, and attack chain correlation.

3. **[Data Mapping & Custom Ignore Rules](Data-Mapping-and-Ignore-Rules)**
   - Automated column role detection and manual overrides.
   - UTC timestamp normalization and ambiguous timezone resolution.
   - Per-case noise suppression with full audit traceability.

4. **[Reporting & Multi-Sheet Export](Reporting-and-Exporting)**
   - Generating court-ready multi-sheet Excel workbooks.
   - Original source row number retention on every sheet.
   - High-speed CSV and streaming XLSX exports.

---

## Quick Start Walkthrough

```mermaid
graph LR
    A["1. Open File (.xlsx, .csv)"] --> B["2. Review Roles & Timezone"]
    B --> C["3. Explore Evidence Grid"]
    C --> D["4. Query AI Analyst"]
    D --> E["5. Generate Multi-Sheet Report"]
```

1. **Import Evidence**: Click **Open File** to load an `.xlsx`, `.xls`, or `.csv` export. If loading an Excel workbook with multiple sheets, pick your target sheet.
2. **Review Data Mapping**: The tool automatically samples row data and suggests column roles (`timestamp`, `user`, `host`, `ip`, `command_line`). Confirm or adjust them in the **Data Mapping & Rules** tab.
3. **Resolve Timezone**: If your timestamp column does not carry an explicit timezone (`Z` or offset), choose your timezone from the prompt.
4. **Ask the AI Analyst**: Switch to the **AI Analyst** tab, select a quick prompt chip or type your own question (e.g. *"show failed logins followed by powershell execution for alice"*).
5. **Inspect IOCs & Threats**: Switch to **Extracted IOCs** to copy or export all network and host indicators, or view MITRE ATT&CK matches in **Threat Enrichment**.
6. **Export Your Report**: Click **Generate Report** to produce an executive and technical `.xlsx` workbook with full line-by-line provenance.

---

## Keyboard Shortcuts & Power Features

- `Esc`: Exit fullscreen expanded view on any data table.
- `⛶ Expand`: Toggle full-screen view for the active grid.
- `Ctrl/Cmd + F`: Focus the instant search filter.
- **Sidebar Toggle**: Click `☰` to collapse the left control panel for maximum grid space.
