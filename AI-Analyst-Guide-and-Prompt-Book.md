# AI Analyst Guide & DFIR Prompt Book

`logparser-DFIR` provides contextual artificial intelligence designed specifically for DFIR examiners. Rather than a bloated, generic chatbot tab that consumes memory and produces hallucinated outputs, the AI capabilities are built directly into the investigative workflow:

1. **Master Timeline Incident Narrative**: Automated executive and technical briefing from correlated cross-file events.
2. **Process & Script Deobfuscator**: Inline in the Row Details Drawer to decode PowerShell, Base64, and obfuscated payloads.
3. **AI Evidence Search**: Natural-language query planning over raw log tables.

---

## 1. Architecture: Cloud Gemini & 100% Offline Forensic Mode

Examiners can choose between high-speed cloud intelligence and completely air-gapped local execution via **`⚙ Settings`** in the top toolbar:

```mermaid
graph TD
    User["Examiner Request"] --> Switcher{"Settings Mode"}
    Switcher -->|"Google Gemini API Key Configured"| Cloud["Google Gemini Cloud Models<br/>(Gemini 2.5 Flash / Pro / Flash-Lite / Gemma 3)"]
    Switcher -->|"No API Key / Offline Mode"| Local["100% Offline Forensic Mode<br/>(Local Qwen 2.5 3B GGUF + Deterministic Decoders)"]
    Cloud --> Out["Structured Incident Narrative / Deobfuscation Analysis"]
    Local --> Out
```

### Option A: Google Gemini Cloud Models
Configured in `⚙ Settings` with a personal Google AI Studio API key:
- **`gemini-2.5-flash` (Recommended)**: Exceptional speed, accuracy, and forensic reasoning across 1,000,000+ token context windows.
- **`gemini-2.5-pro`**: Deep analytical reasoning for complex, multi-stage advanced persistent threat (APT) chains.
- **`gemini-2.5-flash-lite`**: Ultra-fast triage and high-throughput summarization.
- **`gemma-3-27b-it`**: Google's premier open-weights instruction model.
- **Dynamic Model Discovery**: When an API key is entered, the settings modal automatically queries the Google AI `v1beta/models` endpoint and populates all models accessible to your key.
- **Data Security**: Keys are stored exclusively in client-side `localStorage`. API calls are dispatched via direct HTTPS requests to Google's official endpoints, permitted through Tauri's Content Security Policy (CSP).

### Option B: 100% Offline Forensic Mode (Air-Gapped Workstations)
If no API key is entered (or the workstation has no Internet connectivity):
- **Zero Network Sockets**: The tool runs completely offline with 0 remote network calls.
- **Embedded Local LLM**: Powered by embedded **Qwen 2.5 3B GGUF** and **all-MiniLM-L6-v2** vector embeddings running directly on your CPU.
- **Deterministic Offline Deobfuscator**: Rule-based decoding of UTF-16LE, Base64, URL percent-encoding, and command caret/backtick stripping.
- **Offline Incident Narrative**: Generates structured markdown executive summaries and attack timelines without external dependencies.

---

## 2. Contextual AI Feature Walkthrough

### 1. Master Timeline Incident Narrative
In the **Targeted Hunt & Forensic Master Timeline** tab, after generating your timeline:
1. Click **`✨ Generate Narrative (Gemini / Offline)`**.
2. The AI analyzes the chronological events across all loaded evidence files and generates a structured four-part report:
   - **Executive Briefing**: High-level impact, timeline boundaries, identified actor accounts, and target systems.
   - **Attack Progression Story**: Step-by-step chronology broken down into kill-chain stages (Initial Access &rarr; Execution &rarr; Persistence &rarr; Lateral Movement &rarr; Exfiltration).
   - **Identified Threat Entities**: Deduped IP addresses, compromised accounts, external domains, and malware hashes.
   - **Mapped MITRE ATT&CK Techniques**: Granular technique IDs and tactical justifications.
3. Use the **Copy Narrative** button to paste findings directly into client reports or ticketing systems.

### 2. Process & Script Deobfuscator
In the **Evidence Grid**, click **`👁️ Details`** on any row containing command-line activity, script blocks, or Base64 payloads:
1. Click **`✨ Deobfuscate / Explain (AI)`**.
2. The engine immediately decodes nested layers of encoding:
   - PowerShell `-EncodedCommand` / `-e` / `-enc` (UTF-16LE Base64).
   - Standard Base64, Hexadecimal, and URL encoding.
   - Caret (`^`) and backtick (``` ` ```) obfuscation.
3. Surfaces extracted secondary IOCs (C2 IPs, drop domains, downloaded filenames) and automatically tags relevant MITRE techniques (`T1059.001`, `T1027`).

---

## 3. Investigative Prompt Cookbook

When using AI Evidence Search or formulating investigative queries, use the proven prompts below:

### A. Credential Theft & Authentication Attacks

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **LSASS Memory Dumping** | `show process access or command line references to lsass.exe or procdump` |
| **SAM / SYSTEM Hive Theft** | `find commands saving or copying SAM, SYSTEM, or SECURITY registry hives or ntds.dit` |
| **Kerberoasting & SPN Queries** | `show Kerberos ticket requests with encryption type RC4 or Event 4769` |
| **AS-REP Roasting** | `find Kerberos pre-authentication failures or Event 4768 with result code 0x18` |
| **DCSync / Replication Calls** | `show directory service replication requests or DRSUAPI calls from non-domain-controller IPs` |
| **Brute Force / Password Spraying** | `show users with more than 5 failed logins followed by a successful login chronologically` |
| **Browser / Vault Credential Dumping** | `find process activity accessing Chrome Login Data, DPAPI, or Vaultcli` |

### B. Execution & LOLBAS Abuse

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **PowerShell Download Cradles** | `find powershell with Net.WebClient, DownloadString, or IEX` |
| **Mshta / Rundll32 Execution** | `show executions of mshta.exe, rundll32.exe, or regsvr32.exe with external URLs or suspicious DLLs` |
| **Certutil File Downloads** | `find certutil with -urlcache, -split, or -f arguments` |
| **WMI Process Spawning** | `show wmic process call create or CommandLineEventConsumer activity` |
| **MSIData / InstallUtil Bypass** | `show msiexec or installutil executing remote scripts or unmanaged DLLs` |

### C. Persistence & Privilege Escalation

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **Scheduled Task Creation** | `show schtasks /create or Event 4698 with non-standard paths or powershell commands` |
| **New Service Installation** | `find service creations or Event 7045 pointing to temp, programdata, or appdata directories` |
| **Registry Run Key Modification** | `show modifications to CurrentVersion\Run or RunOnce keys` |
| **Account Creation / Group Addition** | `show local or domain user creations and additions to Administrators or Remote Desktop Users` |
| **M365 OAuth Application Consent** | `show consent to application or Add service principal credentials in Azure AD audit logs` |
| **Inbox Forwarding Rule (BEC)** | `find New-InboxRule or Set-InboxRule forwarding or deleting incoming emails` |

### D. Lateral Movement & Defense Evasion

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **PsExec / Service-Based Movement** | `show service installations connecting to ADMIN$ or IPC$ shares` |
| **WMI Lateral Movement** | `find process creation where parent is wmiprvse.exe or event 4624 type 3 from internal IPs` |
| **WinRM Remote Execution** | `show wsmprovhost.exe spawning powershell.exe or cmd.exe` |
| **Security Log Tampering** | `find Event 1102 (Security audit log cleared) or wevtutil cl commands` |
| **Defender Tampering** | `show Set-MpPreference with DisableRealtimeMonitoring or ExclusionPath` |
