# log-parser — User Guide

A short, practical guide to loading an export, letting the tool suggest what it's looking at, asking it questions in plain language, and handing off a report — all without anything leaving your machine.

> **Rule:** nothing you load ever leaves the machine. No telemetry, no cloud lookups, no LLM call for the guided-search box. Every suggestion the tool makes, you confirm or reject before it's trusted.

## Contents

- [Overview](#overview)
- [Installing](#installing)
- [Quick start](#quick-start)
- [Column roles](#column-roles)
- [Timestamps & UTC](#timestamps--utc)
- [Filtering & search](#filtering--search)
- [Suspicious scan](#suspicious-scan)
- [Guided search](#guided-search)
- [Generating a report](#generating-a-report)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)

## Overview

log-parser is a desktop viewer for large SIEM/EDR exports — Sentinel, Taegis, Defender, or any Excel/CSV log with an unpredictable column layout. It detects what's in a file, lets you confirm or correct its guesses, scans for MITRE ATT&CK-mapped indicators, answers plain-language questions about the data, and produces a multi-sheet report an examiner can hand off.

## Installing

Download the installer for your platform from the [Releases page](../../releases).

| Platform | File |
|---|---|
| Windows | `x64-setup.exe` or `.msi` |
| macOS | `aarch64.dmg` (Apple Silicon) or `x64.dmg` (Intel) |
| Linux | `.deb`, `.AppImage`, or `.rpm` |

> **macOS only:** the build isn't code-signed yet, so Gatekeeper will say the app "is damaged" — it isn't. After moving it to Applications, run `xattr -cr /Applications/log-parser.app` once, then open it normally.

## Quick start

1. **Open File** and pick an `.xlsx`, `.xls`, or `.csv` export. Multi-sheet workbooks prompt you to pick a sheet.
2. Review the **column role** suggestions the tool proposes — confirm the ones that look right, reject and re-point the ones that don't.
3. If a **timestamp** role is confirmed and its values have no timezone attached, the tool will ask you for one rather than guess.
4. Click **Scan suspicious** to run the offline MITRE ATT&CK keyword match against your confirmed evidence columns.
5. Type a question into **Ask (offline, no AI)**, review the preview, then click **Run**.

## Column roles

The tool guesses what each column means. You decide whether it's right.

After import, log-parser samples the data and proposes roles: `timestamp`, `user`, `command_line`, `host`, `ip`, `process_name`, `file_name`, `text_evidence`. Each suggestion shows its confidence and the reasoning behind it.

A suggestion stays in *suggested* state — shown but not trusted — until you explicitly confirm it. **Command-line is the one role that everything downstream depends on most**, so review it carefully: a wide export can have several columns that superficially look alike, and the tool will pick a distinct column per role rather than let two roles silently point at the same one.

Once every role has been confirmed or rejected, the review panel gets out of your way automatically. Bring it back any time with **Review column roles** in the sidebar.

## Timestamps & UTC

Every timeline in this tool is sorted by normalized UTC time — never guessed.

Once a timestamp column is confirmed, the tool checks whether its values carry an explicit offset or `Z`. If they do, it normalizes to UTC on its own. If it finds naive timestamps with no timezone information, it stops and asks — supply a fixed offset (`+02:00`) or an IANA zone name (`Europe/Bucharest`), or tell it the values are already UTC.

## Filtering & search

The plain filter sidebar, for when you already know what you're looking for.

The sidebar's **Sort** and **Filters** controls work on any column, with operators including `contains`, `equals`, `starts with`, and numeric/text `>` / `<` comparisons. Comparisons on a timestamp column compare correctly as chronological order — a filter like `TimeGenerated > 2026-06-30T09:00:00Z` narrows to the actual time window, not a coincidental string match.

The plain **Search all columns** box runs a full-text search across every column at once — good for a known marker string, a hostname, or a hash. It does not understand plain-language questions; that's what guided search is for.

## Suspicious scan

One pass against a built-in, offline MITRE ATT&CK keyword library.

Once at least one evidence-bearing role is confirmed (command line, process name, file name, host, or evidence text), **Scan suspicious** runs a single offline pass matching your data against a curated library of MITRE ATT&CK techniques — credential access, discovery, lateral movement, defense evasion, persistence, collection, and exfiltration, among others. Results are grouped by tactic with a row count for each.

The library ships with the app and can be extended with your own categories — nothing is fetched at scan time.

## Guided search

Ask a question in plain language. See what it understood before anything runs.

The **Ask (offline, no AI)** box takes a plain-language request, strips filler words, and matches what's left against the technique library and your confirmed columns — entirely locally, with no language model involved. It always shows a preview of what it understood before running anything, and asks for clarification rather than guessing when it isn't confident.

| Try | What happens |
|---|---|
| `show credential access for alice chronologically` | Alice's activity, filtered to that technique category, sorted by time |
| `mimikatz activity for bob in order` | Specific-keyword match, linked to a user, chronological |
| `find suspicious activity` | The full scan result, sorted by time |
| `shadow credentials attack` *(unrecognized term)* | Asks you to rephrase, rather than silently running a generic scan |

> **Current limits:** it understands technique names, keywords, and "for &lt;user&gt;" phrasing well. It does not yet resolve a bare hostname or IP on its own — filter on those directly in the sidebar for now.

## Generating a report

A structured handoff, not a screenshot of the grid.

**Generate Report** writes a multi-sheet workbook: a **General** sheet summarizing the case (date range, users, hosts, IPs with an offline VPN/hosting check), a **Timeline** sheet of every matched event in chronological order, and one sheet per MITRE tactic that actually had a hit — never an empty one. Every row on every sheet carries the original source row number, so nothing requires going back to the raw file to verify.

## Known limitations

Said plainly, so nothing here is mistaken for more than it is.

- The built-in technique library is **curated, not exhaustive** — worth a skim before relying on it operationally in a real case.
- The VPN/hosting IP dataset is a **static offline snapshot** — it will go stale over time and only covers known commercial ranges. Treat a match as a signal worth checking, not a verdict.
- Guided search does no language-model reasoning — by design, to keep case data fully offline. It's a precise local parser, not a conversational assistant.

## Troubleshooting

The handful of things worth knowing before you ask.

**"log-parser is damaged and should be moved to the Trash" (macOS)**
Not actually damaged — Gatekeeper blocking an unsigned download. Run `xattr -cr /Applications/log-parser.app` once.

**Want to load a different file?**
Use **Remove File** next to Open File to clear the current one, or just open a new file directly — it replaces what's loaded.

**A guided-search phrase didn't work**
If it asks for clarification, that's intentional — it means the phrase didn't map cleanly to something in the library. Try naming the technique or a specific keyword directly (see the examples above).
