# AI Analyst Guide & DFIR Prompt Book

The **AI Analyst** in `log-parser` brings natural-language query planning and semantic evidence retrieval directly to DFIR examiners on an **air-gapped, fully offline desktop workstation**.

---

## 1. Architecture & Security Guarantee

```mermaid
graph TD
    User["Examiner Plain-Language Request"] --> Planner["Qwen2.5-1.5B (GGUF Q4_K_M)"]
    Planner --> Validator["Strict AST Plan Validator (Rust)"]
    Validator --> Semantic["all-MiniLM-L6-v2 Embeddings"]
    Semantic --> Engine["SQLite Keyset Query Engine"]
    Engine --> Grid["Evidence Grid + 'Why Matched' Traceability"]
```

### Absolute Offline Guarantee
- **Zero Network Sockets**: The application does not contain runtime networking libraries. No data, log snippets, or queries ever leave your computer.
- **Zero SQL / Code Injection**: The LLM does not write raw SQL or execute scripts. It outputs a restricted, validated Abstract Syntax Tree (AST) representing column comparisons, keyword sets, and chronological sorts.
- **Auditable & Deterministic**: Every matched row carries a `Why matched` provenance explanation showing exactly which column and condition satisfied the query.

---

## 2. Investigative Prompt Cookbook

Below is an extensive collection of real-world DFIR prompts organized by threat actor tactic and investigative objective. You can enter these directly into the **AI Analyst** search box.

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

Cloud audit exports (Azure AD, Exchange Online, SharePoint) have different schemas from Windows endpoint event logs. When analyzing M365 UAL exports:

| Investigation Goal | Recommended Prompt | What It Isolates in the Grid |
| :--- | :--- | :--- |
| **Isolate Malicious Inbox Rules** | `show New-InboxRule` | Filters from all rows directly to mailbox diversion/forwarding rules. |
| **Find Attacker Foreign IP** | `217.216.105.113` *(or any foreign IP)* | Filters all rows down to actions taken from that specific IP address. |
| **Hidden / RSS Feeds Diversion** | `show RSS Feeds` | Detects rules moving incoming victim mail into RSS or Junk folders. |
| **All User Logins** | `show UserLoggedIn chronologically` | Filters to authentication events sorted by time. |
| **Interception Rule Parameters** | `MarkAsRead` | Isolates rule events configured to silently mark intercepted mail as read. |
| **Legitimate User IP Baseline** | `show 68.57.203.140` *(user's home IP)* | Slices the table to examine the user's normal baseline sessions. |

---

## 3. Understanding the Two AI Modes: Triage vs. Table Search

A common source of confusion is the difference between **Triage Summary** and **Table Search**:

### Mode 1: Triage Summary (Heuristic Card)
- **Triggered by**: Prompts like *"what is in this file?"*, *"map to MITRE"*, *"find anomalies"*, *"make a report"*.
- **What it does**: Runs an automated statistical scan over the file (counting unique users, hosts, and scanning for Windows endpoint tactics).
- **Note**: If your file is a cloud log (e.g. 153 M365 events for 1 user), this scan will report `1 user, 153 rows, 0 MITRE findings` every time you click it, because there are no Windows endpoint executables in a cloud log.

### Mode 2: Table Search & Slicing (Dynamic LLM Filter)
- **Triggered by**: Specific evidence queries like *"show New-InboxRule"*, *"show 217.216.105.113"*, *"show UserLoggedIn chronologically"*.
- **What it does**: Activates the local Qwen2.5-1.5B query planner, automatically switches to the **Evidence Grid** tab, and **filters the 153 rows down to only the matching rows** (e.g. dropping 153 rows down to the 1 critical attack row)!
- **How to verify**: Look at the bottom status bar (`1 matching row` vs `153 matching rows`), and read the `Why matched` column. Click **"Clear AI search"** to restore all rows.

---

## 4. Formulating Effective Custom Prompts

To get the most accurate results from the AI Analyst, follow these guidelines:

1. **Be Specific About Entities**: Mention usernames (`for hannah`), hostnames (`on DC01`), or IP addresses directly.
2. **Request Chronological Order**: Include `chronologically`, `in order`, or `by time` when timeline sequence matters.
3. **Specify Multiple Conditions**: You can combine logic naturally:
   - *"Show failed logins followed by successful logins for admin"*
   - *"Find command lines running powershell where the parent process is excel"*
   - *"Show connections to port 445 or port 3389 from 192.168.1.50"*
4. **Use Technique Names**: The engine recognizes MITRE technique terminology (e.g. *credential dumping*, *lateral movement*, *defense evasion*, *persistence*).
5. **Inspect the Why Matched Column**: After running any AI query, review the `Why matched` column in the Evidence Grid to audit the exact condition that matched each row.
