# IOC Extraction, Entity Identification & Threat Enrichment

`logparser-DFIR` provides two specialized tabs for automated threat intelligence: **Extracted IOCs** (`tab-iocs`) for parsing network/host artifacts and correlation tokens, and **Threat Enrichment** (`tab-enrichment`) for behavioral MITRE ATT&CK mapping and attack chain reconstruction.

---

## 1. Extracted IOCs Tab

The **Extracted IOCs** engine automatically scans all imported evidence columns and extracts both traditional indicators of compromise (IOCs) and high-entropy cloud/system correlation tokens:

### Standard Indicators
- **IP Addresses (IPv4 & IPv6)**: Automatically categorized into public routable, private RFC 1918, and known commercial VPN / proxy ranges.
- **Domain Names**: Extracted from URLs, hostnames, and email addresses, with automated suppression of common telemetry domains and browser version strings.
- **URLs**: Web requests, API endpoints, and download cradles.
- **Email Addresses**: Sender, recipient, and forwarded addresses.
- **Hashes**: MD5 (32 hex), SHA-1 (40 hex), and SHA-256 (64 hex) cryptographic checksums.

### Correlation & High-Entropy Entity Tokens
In modern cloud and enterprise investigations, pivoting across non-standard correlation IDs is critical for tracking adversary activity across sessions:
- **Correlation IDs & Request IDs**: Unique transaction tracking identifiers across distributed services.
- **Session IDs & AADSessionIDs**: Browser sessions, OAuth session tokens, and Active Directory sign-in sessions.
- **Device IDs**: Hardware identifiers and enrolled Intune/Entra device GUIDs.
- **App IDs & ClientAppIDs**: Cloud service principals and registered application GUIDs.
- **Unique Token IDs**: OAuth refresh and access token identifiers.
- **Mailbox GUIDs**: Unique Exchange Online mailbox identifiers.
- **Message IDs**: `InternetMessageId`, `NetworkMessageId`, and standard email message IDs.
- **File IDs**: OneDrive, SharePoint, and cloud storage document handles.

### User-Agent Recognition & Tool Signatures
The parser categorizes User-Agent strings to immediately distinguish legitimate browser traffic from automated tools:
- **Standard Browsers**: Chrome, Edge, Safari, Firefox, Opera.
- **HTTP Libraries**: `python-requests`, `curl`, `wget`, `axios`, `okhttp`, `aiohttp`, `Go-http-client`, `winhttp`.
- **Administrative & Cloud CLIs**: `aws-cli`, `azure-cli`, `gcloud`, `rclone`, `kubectl`, `terraform`, `ansible`, `powershell`.
- **Penetration Testing & Scanners**: `sqlmap`, `nmap`, `masscan`, `nikto`, `dirbuster`, `gobuster`, `ffuf`, `hydra`, `nuclei`.
- **Offensive & C2 Frameworks**: `mimikatz`, `impacket`, `crackmapexec`, `responder`, `metasploit`, `sliver`, `havoc`, `cobaltstrike`, `chisel`.

### 1-Click Investigation Actions
- **Instant Search**: Type in the IOC filter box to narrow down hundreds of indicators instantly.
- **Copy to Clipboard (`📋`)**: Copy any indicator directly to your clipboard.
- **1-Click Table Filter**: Click any indicator value to immediately switch to the **Evidence Grid** filtered to all rows containing that exact indicator.

---

## 2. Threat Enrichment Tab

The **Threat Enrichment** tab maps imported evidence against curated **MITRE ATT&CK Enterprise matrices** and **Business Email Compromise (BEC) heuristics**, reconstructing multi-stage attack chains:

```mermaid
graph LR
    Log["Imported Evidence"] --> AhoCorasick["Aho-Corasick Matcher"]
    AhoCorasick --> Tactics["MITRE Tactics (14)"]
    AhoCorasick --> Techniques["ATT&CK Techniques"]
    AhoCorasick --> Chains["Correlated Attack Chains"]
    Chains --> Drilldown["1-Click Evidence Grid Drilldown"]
```

### Interactive Tactical Drilldown Cards
All statistics and detection cards in Threat Enrichment are interactive:

1. **MITRE ATT&CK Tactics**:
   - Displays tactic badges (e.g. `TA0001 Initial Access`, `TA0003 Persistence`, `TA0009 Collection`, `TA0010 Exfiltration`) with row and match counts.
   - Click **`🔍 View in Table`**: Filters the Evidence Grid directly to records matching that tactic.
   - **Multi-File Routing**: When matches span across multiple files, the tool automatically routes to the **Unified Correlated Grid**, showing all events across all logs chronologically. If matches belong to a single file, it auto-switches to that file first.

2. **MITRE ATT&CK Techniques**:
   - Shows granular technique IDs (e.g. `T1078.004 Valid Accounts: Cloud Accounts`, `T1114.003 Email Forwarding Rule`).
   - Click **`🔍 Filter Grid`**: Isolates all events matching that technique across your evidence.
   - **Multi-File Routing**: Seamlessly opens the **Unified Correlated Grid** when technique hits are distributed across 2+ files.

3. **Correlated Attack Chains**:
   - Links sequential attacker behaviors occurring on the same host or user identity within temporal correlation windows.
   - Visual workflow: `Initial Access ➔ Persistence ➔ Collection ➔ Exfiltration`.
   - Click **`🔍 View Chain`**: Directly views the chronological progression in the Evidence Grid.

### 📊 Forensic Threat Report (XLSX)
Click **`Generate Forensic Threat Report (XLSX)`** to export a comprehensive 5-sheet workbook:
1. **Executive Summary**: Case metrics, detection counts, and temporal span.
2. **Timeline Analysis**: Chronological reconstruction of suspect actions with normalized UTC timestamps.
3. **Attack Story & Chains**: Step-by-step kill chain narrative grouped by actor and host.
4. **MITRE ATT&CK Matrix**: Comprehensive TTP mapping.
5. **Raw Forensic Evidence**: Complete audited evidence tables with highlighted indicator matches.
