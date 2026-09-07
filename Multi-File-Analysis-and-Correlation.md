# Multi-File Analysis & Cross-File Correlation

During real-world Digital Forensics and Incident Response (DFIR) investigations, evidence is rarely contained in a single log file. Examiners frequently work with multiple exports covering different time windows, log sources, or hosts (e.g. M365 audit logs, firewall traffic, VPN logs, and Windows Event Logs).

---

## 1. Multi-File Workflow in v0.2.7

In `log-parser` v0.2.7, you can open and manage multiple evidence files within a single application window:

1. **Multi-Select Ingestion**: Click **Open File** and select 2, 3, or more `.xlsx`, `.xls`, or `.csv` files simultaneously.
2. **Header File Switcher**: All loaded files are indexed in the header **File Switcher** dropdown with their file names and row counts.
3. **Instant Context Switching**: Switching between files instantly swaps the active Evidence Grid, IOC tables, and Threat Enrichment views while maintaining fast memory caching.

---

## 2. Correlating Across Files in v0.2.7

While each file maintains its own isolated database schema, examiners can perform effective cross-file correlation today using the following techniques:

### A. Cross-File IOC Correlation
1. Open **File 1** (e.g. Cloud / SaaS Audit Log).
2. Switch to the **Extracted IOCs** tab and click **Export IOCs JSON** (or **Copy All to Clipboard**).
3. Switch to **File 2** (e.g. Perimeter Firewall Log) or **File 3** (e.g. Endpoint Log) via the header dropdown.
4. Search the second file for key indicators discovered in the first (such as an external IP `198.51.100.45` or an anomalous domain `example-corp.com`).
5. This verifies whether an external compromise pivoted into internal network activity.

### B. Chronological Sequence Alignment
Because `log-parser` normalizes all timestamps to standard UTC epoch milliseconds, examiners can directly compare event timestamps across different exports without timezone skew or guessing.

---

## 3. Planned Feature: Unified Multi-File Merged Timeline

To streamline complex multi-source investigations, an upcoming release will introduce **Combined Multi-File Correlation**:

```mermaid
graph TD
    F1["File 1: Cloud Audit Log (M365)"] --> Merger["Unified Ingestion Engine"]
    F2["File 2: Perimeter Firewall / VPN"] --> Merger
    F3["File 3: Windows Endpoint Logs"] --> Merger
    Merger --> DB["Single Merged SQLite Table + _source_file Tag"]
    DB --> AI["Cross-File AI Analyst & Attack Chain Detection"]
```

### Key Capabilities of the Unified Mode:
- **Automatic Provenance Tagging**: Every row is tagged with a `_source_file` column preserving the exact origin file and row number.
- **Cross-File AI Queries**: Ask questions that span the entire investigation:
  - `"Show all activity for alice across all loaded files chronologically"`
  - `"Find any event referencing IP 198.51.100.45 in any file"`
  - `"Correlate cloud authentication in File 1 with process execution in File 2"`
- **End-to-End Attack Chains**: Automatically reconstruct multi-stage kill chains from initial phishing access through lateral movement to data exfiltration across disparate log sources.
