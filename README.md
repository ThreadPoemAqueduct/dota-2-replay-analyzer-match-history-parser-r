<div align="center">

<a href="https://threadpoemaqueduct.github.io/dota-2-replay-analyzer-match-history-parser-r/"><img src="assets/hero.svg" alt="DOTA 2 Replay Analyzer Match History Parser R banner" width="880"></a>

# DOTA 2 Replay Analyzer Match History Parser R

**Build orders, Unit counters and Match log in one offline panel.**

[![Version](https://img.shields.io/badge/version-1.0.0-8b5cf6?style=for-the-badge)](https://threadpoemaqueduct.github.io/dota-2-replay-analyzer-match-history-parser-r/) [![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4?style=for-the-badge&logo=windows)](https://threadpoemaqueduct.github.io/dota-2-replay-analyzer-match-history-parser-r/) [![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)  

[![⬇️ Download latest build](https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-LATEST%20BUILD-65a30d?style=for-the-badge&logo=github&logoColor=white&labelColor=18171f)](https://threadpoemaqueduct.github.io/dota-2-replay-analyzer-match-history-parser-r/)

*Free · offline · Windows 10/11 — no account, no telemetry.*

*The archive ships with a short access code, shown on the download page — the hosting provider requires it to serve the file.*

💡 **Good to know:** DOTA 2 Replay Analyzer Match History Parser R works fully offline after the download — your presets stay yours.

</div>

<div align="center">

<a href="#features">Features</a> · <a href="#download">Download</a> · <a href="#faq">FAQ</a> · <a href="#requirements">Requirements</a>

</div>

---

## 📖 Why You Need This

If you spend time in Dota 2, you already know the routine: half the work is remembering what you changed, where and when. This panel keeps that routine in one window, working on your own files without touching anything outside them — reads local files for stats hero performance breakdown shows win and without an internet connection.


<a id="features"></a>

### ⚡ Key Features

| Feature | What it does |
|---|---|
| **Build orders** | Mark entries done or pending with a checkbox; the list counts both sides and shows the ratio at the top of the panel at a glance. |
| **Unit counters** | The file is plain JSON: readable, hand-editable, diffable in git, and readable by any tool you already trust, not locked to this panel. |
| **Match log** | Every change lands in a plain local file the moment you save, and the panel drops a .bak copy of the previous version first, so one bad edit is always one click from being undone. |
| **Economy plan** | Type a value, hit Enter, and it is on disk; the undo buffer keeps the last 20 edits, so a fat-fingered number never costs a session. |
| **Reset history** | Logs every reset with a timestamp, so you can see how often values were cleared and roll the log back if a reset turned out to be a mistake. |
| **Session notes** | A short note attached to each session: what you changed, why, and what to check next time — stored next to the values, not in a separate app. |

<a id="download"></a>

## 📥 Download & Installation

1. **Download** the archive using the button at the top of this page.
2. **Extract** it with WinRAR or 7-Zip using the access code shown on the download page.
3. **Launch** the tool and point it at the folder you work with — it only writes where you choose.
4. **Run as Administrator only if** that folder is protected (e.g. inside Program Files); otherwise the normal start is enough.

Open the utility, set your preferences, and the panel is ready to work. Nothing needs to stay running in the background unless you keep it open.

<a id="faq"></a>

## ❓ FAQ

<details>
<summary><b>Is this safe to use?</b></summary>

Yes. The tool works only with your local files: no code injection, no connection to game servers, nothing leaves your PC. It is the same kind of utility as a save editor or a config manager.
</details>

<details>
<summary><b>Does it work with any Windows setup?</b></summary>

Yes. The tool looks for the Dota 2 folder wherever Windows keeps it, so common install locations are handled the same way; if the auto-detected path is wrong, point it at the folder yourself.
</details>

<details>
<summary><b>Why does Windows Defender flag the download?</b></summary>

New unsigned tools that edit local files are often flagged by heuristic engines as a false positive: the warning is about the missing signature, not about a virus. Add the folder to Defender exclusions if it keeps removing the file.
</details>

<details>
<summary><b>Does it need an internet connection?</b></summary>

No. Every feature works offline — the tool only reads and writes files on your own machine.
</details>

<a id="requirements"></a>

## 🛠️ System Requirements

| | |
|---|---|
| **OS** | Windows 10 (1903+) or Windows 11, 64-bit |
| **RAM** | 2 GB |
| **Storage** | user-writable folder (not Program Files) |
| **Permissions** | admin only for protected folders (e.g. Program Files) |

<div align="center">

<i>© 2026 DOTA 2 Replay Analyzer Match History Parser R · Not affiliated with the game's publisher or developer. · Free offline desktop utility, shipped as-is.</i>

</div>
