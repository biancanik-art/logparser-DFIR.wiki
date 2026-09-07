# Threat Enrichment & MITRE ATT&CK Mapping

The **Threat Enrichment** tab transforms raw log rows into an interactive tactical intelligence briefing. Instead of manually grepping through thousands of security events, the engine automatically matches evidence against curated **MITRE ATT&CK Enterprise matrices** and **Business Email Compromise (BEC) cloud heuristics**, reconstructs end-to-end attack chains, and provides 1-click forensic drilldowns directly into the raw evidence.

---

## 1. What is the Threat Enrichment Tab For?

Security logs (such as Microsoft 365 Unified Audit Logs, AWS CloudTrail, Okta System Logs, or Windows Security Event Logs) often contain thousands of routine administrative and user activities. Finding the adversary's footprint manually is like searching for a needle in a haystack.

The **Threat Enrichment** engine answers three critical forensic questions:
1. **What adversary tactics and techniques were executed?** (e.g., Valid Accounts, Mailbox Forwarding Rules, Defense Evasion, Exfiltration).
2. **Where is the smoking gun?** (Differentiating routine background activity from critical attacker persistence and collection).
3. **Did the attacker complete a multi-stage attack chain?** (e.g., Initial Access $\rightarrow$ Persistence $\rightarrow$ Collection $\rightarrow$ Exfiltration).

---

## 2. Understanding Your Threat Enrichment Statistics

When you run Threat Enrichment on a dataset (such as an M365 UAL export), you will see metrics structured like this:

| Metric Card | Forensic Significance |
| :--- | :--- |
| **Scanned Evidence** | Total imported records evaluated by the Aho-Corasick matching engine. |
| **Threat Detections** | Total number of threat indicator hits and the specific rows where they occurred. |
| **MITRE Tactics** | Number of adversary objective categories identified (e.g., *Initial Access*, *Persistence*, *Collection*, *Exfiltration*). |
| **MITRE Techniques** | Specific attack methods identified (e.g., `T1114.003 Email Forwarding Rule`, `T1078 Valid Accounts`). |

### Real-World DFIR Case Study: The M365 BEC Pattern

In an investigation of Microsoft 365 logs (such as `UserLoggedIn` and `New-InboxRule` activity):
```text
Initial Access: 1,910 rows (T1078 Valid Accounts / UserLoggedIn)
Persistence:    1,910 rows (Account Access / Session Token Maintenance)
Collection:         2 rows (T1114.002 / T1114.003 Mailbox Rule Creation)
Exfiltration:       2 rows (ForwardTo / External Redirect)
```

#### Why are the numbers so uneven?
- **1,910 rows of Initial Access / Persistence**: In cloud environments, legitimate users and automated sync jobs log in repeatedly over weeks or months. Every `UserLoggedIn` event technically represents access via valid credentials. This forms the **baseline background activity**.
- **2 rows of Collection & Exfiltration**: **This is the smoking gun!** Out of nearly 2,000 log entries, exactly 2 entries represent the attacker creating an illicit mailbox forwarding rule (`New-InboxRule` with `ForwardTo` directing emails to an external drop inbox).

In a manual review, those 2 rows would be buried under 1,910 benign logins. Threat Enrichment instantly exposes them.

---

## 3. Interactive 1-Click Forensic Drilldown

All statistics and detection cards in the **Threat Enrichment** tab are fully interactive:

### 🎯 MITRE ATT&CK Tactics
- Each detected tactic displays its tactic ID (e.g., `TA0009 Collection`, `TA0010 Exfiltration`), pattern count, and total matching rows.
- Click **`🔍 View in Table`** (or click anywhere on the tactic card): The application immediately switches to the **Evidence Grid** filtered to only the records matching that tactic.

### 🛡️ MITRE ATT&CK Techniques
- Displays granular technique identifiers (e.g., `T1114.003 Email Forwarding Rule`).
- Click **`🔍 Filter Grid`**: Instantly isolates the exact events matching that specific technique in the Evidence Grid.

### ⚡ Correlated Attack Chains
- When sequential attacker actions occur on the same host or user identity within a temporal correlation window, the engine links them into an **Attack Chain**.
- Displays a visual workflow: `Initial Access ➔ Persistence ➔ Collection ➔ Exfiltration`.
- Click **`🔍 View Chain`**: Pulls up the chronological event sequence directly in the Evidence Grid for timeline validation.

### ✕ Resetting Filters
- Whenever you drill down from Threat Enrichment, a prominent button appears above the Evidence Grid: **`✕ Clear Filter (Tactic/Technique Name)`**.
- Clicking it immediately resets the grid back to the full dataset.

---

## 4. Generating the Forensic Threat Report (XLSX)

At the top of the Threat Enrichment tab, click:
```
[ 📊 Generate Forensic Threat Report (XLSX) ]
```

This generates a multi-tab executive workbook (`log-parser-report.xlsx`):
1. **Executive Summary**: High-level incident overview, detection counts, risk scores, and temporal boundaries.
2. **Timeline Analysis**: Chronological reconstruction of suspect actions with normalized UTC timestamps.
3. **Attack Story & Chains**: Step-by-step kill chain narrative grouped by actor and host.
4. **MITRE ATT&CK Matrix**: TTP mapping across the 14 enterprise adversary tactics.
5. **Raw Forensic Evidence**: Complete audited evidence tables with highlighted indicator matches.

---

## 5. Custom Threat Intelligence Rules

You can add your own internal detection rules, threat actor signatures, and BEC patterns by editing or creating:
- Windows: `%LOCALAPPDATA%\log-parser\intel\custom_library.v1.json`
- macOS: `~/Library/Application Support/log-parser/intel/custom_library.v1.json`

Custom libraries are automatically validated against `schemaVersion: 1` upon startup and seamlessly merged with the built-in threat libraries.
