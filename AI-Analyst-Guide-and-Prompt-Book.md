# AI Analyst Guide & DFIR Prompt Book

The **AI Analyst** in `logparser-DFIR` brings natural-language query planning and semantic evidence retrieval directly to DFIR examiners on an **air-gapped, fully offline desktop workstation**.

---

## 1. Architecture & Security Guarantee

```mermaid
graph TD
    User["Examiner Plain-Language Request"] --> Planner["Qwen2.5-1.5B (GGUF Q4_K_M)"]
    Planner --> Validator["Strict AST Plan Validator (Rust)"]
    Validator --> Semantic["all-MiniLM-L6-v2 Embeddings"]
    Semantic --> Engine["SQLite Keyset Query Engine"]
    Engine --> Grid["Evidence Grid + Whole-Picture Filter"]
```

### Absolute Offline Guarantee
- **Zero Network Sockets**: The application does not contain runtime networking libraries. No data, log snippets, or queries ever leave your computer.
- **Zero SQL / Code Injection**: The LLM does not write raw SQL or execute scripts. It outputs a restricted, validated Abstract Syntax Tree (AST) representing column comparisons, keyword sets, and chronological sorts.
- **Auditable & Deterministic**: Every matched row carries a `Why matched` provenance explanation showing exactly which column and condition satisfied the query.

---

## 2. Whole-Picture 1-Click Table Filtering

When correlating multi-file or complex multi-keyword timelines (e.g. searching for a user, session ID, and user agent across open logs), the AI Analyst reconstructs the sequence and surfaces the **Whole-Picture Filter Bar**:

```text
🌐 Whole-Picture Filter:
[ 🔍 Filter Evidence Grid to ALL 252 Correlated Events [Office365_Audit.csv] ]
```

### Why This Matters:
Instead of clicking individual row chips or applying generic technique filters that match thousands of unrelated rows:
1. Click the **Whole-Picture Filter** button.
2. The application automatically switches to the matching file (if you are viewing another file).
3. The Evidence Grid is immediately filtered to **all matching rows simultaneously** (`filterGridByIntel("rows", allRows, ...)`).
4. All correlated events are selected and highlighted in their native schema for immediate contextual analysis.
5. If events span across multiple open files, a dedicated whole-picture button is rendered for each file.

---

## 3. Chronological Timelines & Event Rows

When requesting a timeline (e.g. *"chronological timeline for alice@corp.local, 007ab62a-1cbe-2c97, firefox"*):
- **Relative Temporal Offsets**: Each event shows elapsed time since the previous action (`+0s`, `+14s`, `+1h 23m 2s`).
- **Entity Attribution**: Automatically parses actor (`user alice@corp.local`) and host (`on host workstation-1`).
- **File Provenance**: Clearly indicates the source file `[Office365_Audit.csv]`.
- **Single-Click Row Chips**: Clicking `row #188` smoothly scrolls the Evidence Grid to that row and highlights it with an orange flash, without resetting your whole-picture filter.

---

## 4. Multi-Select Suggested Prompts Popover

To accelerate investigation without typing long queries:
1. Click the **`💡 Suggested Prompts`** button in the AI Analyst panel.
2. An interactive popover opens with categorized forensic prompts (Authentication, Execution, Persistence, Lateral Movement, Exfiltration, BEC).
3. **Select Multiple Prompts**: Check multiple checkboxes (e.g. `New-InboxRule creation` + `Foreign IP authentication`).
4. Click **`▶ Run Selected Prompts`**: The AI Analyst combines the selected inquiries and runs a multi-stage correlation across your active files.

---

## 5. Investigative Prompt Cookbook

Below is an extensive collection of real-world DFIR prompts using generic example entities. You can enter these directly into the **AI Analyst** search box:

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

---

### B. Living off the Land Binaries (LOLBins) & Execution

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **CertUtil Abuse** | `show certutil executions containing urlcache, split, or decode flags` |
| **Mshta Remote Execution** | `find mshta.exe running vbscript or javascript URLs` |
| **Rundll32 Arbitrary DLLs** | `show rundll32 executing dlls from AppData, Temp, or Public folders` |
| **Regsvr32 Scrobj Bypass (Squiblydoo)** | `find regsvr32 running with /s /u /i flags pointing to remote URLs or scriptlets` |
| **WMIC Process Creation** | `show wmic process call create commands` |
| **Office Child Process Spawning** | `show WINWORD, EXCEL, or OUTLOOK spawning cmd, powershell, or wscript` |
| **Bitsadmin Job Creation** | `show bitsadmin transfers adding or completing transfer jobs` |

---

### C. PowerShell & Script-Based Threats

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **Encoded Script Execution** | `show powershell commands containing -enc, -encodedcommand, or frombase64string` |
| **Execution Policy Bypass** | `find powershell executions using -executionpolicy bypass or -ep bypass -noni` |
| **Download Cradles** | `show powershell containing DownloadString, DownloadFile, or Invoke-WebRequest` |
| **Obfuscated Backticks & Ticks** | `find command lines with excessive backticks, carets, or concatenated variables` |
| **Script Block Logging (Event 4104)** | `show script blocks executing reflective assembly loading or Gx` |

---

### D. Lateral Movement & Remote Access

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **PsExec & Remote Execution** | `show PsExec executions, PSEXESVC service creation, or -accepteula flags` |
| **Remote Scheduled Tasks** | `show schtasks commands creating tasks on remote systems using /s` |
| **Admin Share Access (C$, ADMIN$)** | `find network share connections targeting ADMIN$, C$, or IPC$` |
| **Anomalous RDP Logins** | `show successful RDP logins (Logon Type 10) originating from internal workstation subnets` |
| **WinRM / PowerShell Remoting** | `find wsmprovhost process executions or WinRM listener connections` |
| **Pass-the-Hash / Network Logon** | `show network authentications with Logon Type 3 using NTLM instead of Kerberos` |

---

### E. Persistence & Privilege Escalation

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **Scheduled Task Creation** | `show schtasks /create or Event 4698 task creation chronologically` |
| **Registry Run Key Additions** | `find registry modifications under CurrentVersion\Run or RunOnce` |
| **New Windows Service Installation** | `show Event 7045 new service installed with binary paths in Temp or ProgramData` |
| **Privileged Group Modifications** | `find Event 4728 or 4732 adding members to Domain Admins or Local Administrators` |
| **Startup Folder Drops** | `find file creation events inside Start Menu Programs Startup folders` |
| **Accessibility Feature Hijack** | `show modifications to sethc.exe, utilman.exe, or sticky keys debugger registry values` |

---

### F. Defense Evasion & Anti-Forensics

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **Security Log Clearing** | `show Event 1102 or commands running wevtutil cl Security or wevtutil cl System` |
| **Defender / Antivirus Disabling** | `find commands setting DisableRealtimeMonitoring or stopping WinDefend service` |
| **Firewall Rule Modification** | `show netsh advfirewall commands disabling firewall or adding allow rules` |
| **Timestomping Activity** | `find file modification events with creation dates preceding parent directory creation` |
| **Hidden & System Attributes** | `show attrib commands adding +h or +s attributes to files in user profiles` |

---

### G. Ransomware, Stagers & Destructive Impact

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **Shadow Copy Deletion** | `show vssadmin delete shadows, wmic shadowcopy delete, or wbadmin delete catalog` |
| **Recovery Mode Tampering** | `find bcdedit commands setting recoveryenabled no or ignoreallfailures` |
| **Security / Backup Service Killing** | `show net stop or sc stop targeting Veeam, Acronis, Backup, or Sophos services` |
| **Mass File Renames / Extensions** | `find file rename operations with double extensions or known ransomware markers` |
| **Ransom Note Drops** | `show creation of .txt, .html, or .hta files in multiple folders rapidly` |

---

### H. Business Email Compromise (BEC) & SaaS Logs

| Investigation Goal | Recommended Prompt |
| :--- | :--- |
| **Inbox Forwarding Rules** | `show mailbox rule creation with redirect, forwardTo, or delete actions` |
| **Wire Transfer / Invoice Scams** | `find emails containing urgent payment, wire instructions, bank account, or routing number` |
| **Foreign / Impossible Travel IP** | `show user logins originating from IP addresses outside the primary operating country` |
| **OAuth Consent Grants** | `show new application consent grants requesting Mail.Read, Mail.ReadWrite, or Files.ReadWrite` |
| **MFA Tampering / Fatigue** | `find repeated MFA denial events followed by an approved MFA notification` |

---

### I. Microsoft 365 & Cloud Unified Audit Log (UAL) Queries

| Investigation Goal | Recommended Prompt | What It Isolates in the Grid |
| :--- | :--- | :--- |
| **Isolate Malicious Inbox Rules** | `show New-InboxRule` | Filters from all rows directly to mailbox diversion/forwarding rules. |
| **Find Attacker Foreign IP** | `198.51.100.45` | Filters all rows down to actions taken from that specific IP address. |
| **Hidden / RSS Feeds Diversion** | `show RSS Feeds` | Detects rules moving incoming victim mail into RSS or Junk folders. |
| **All User Logins** | `show UserLoggedIn chronologically` | Filters to authentication events sorted by time. |
| **Interception Rule Parameters** | `MarkAsRead` | Isolates rule events configured to silently mark intercepted mail as read. |
| **Legitimate User IP Baseline** | `show 203.0.113.10` | Slices the table to examine the user's normal baseline sessions. |
