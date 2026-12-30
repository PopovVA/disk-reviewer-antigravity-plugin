# Disk Reviewer — Antigravity Plugin

**Review-first, 100% local macOS disk audit for developers working with AI.**

When you build with AI agents on macOS, Xcode DerivedData, Simulators, Flutter builds, npm/Gradle/pub caches, Android emulators, and leftover AI coding agent worktrees quietly eat tens of gigabytes. Instead of letting an agent run risky `rm -rf` commands, **Disk Reviewer** audits your disk locally using `DiskReviewerCore`'s strict `SafetyPolicy`, classifies every item by risk (`Safe`, `Review`, `Caution`), renders an interactive editorial report inside Antigravity, and hands off to the native **Disk Reviewer** macOS app for Trash-only review and cleanup.

---

## What It Includes

### Read-Only MCP Server (`disk-reviewer-mcp`, Universal macOS `arm64` + `x86_64`)
Zero deletion tools by design — strictly inspection and reporting:

| Tool | Description |
| :--- | :--- |
| `scan_disk_overview` | Startup volume capacity + Home Caches/Logs + all Developer Junk categories. Opens the interactive **Disk Reviewer** side panel in Antigravity. |
| `scan_developer_junk` | Detailed audit of Xcode (`DerivedData`, `ModuleCache`, `.xcarchive`, `DeviceSupport`, `Products`, `Simulators`), `npm`/`npx`, `Gradle`, `pub-cache`, Android system images & AVDs, Flutter build outputs (`build/`, `.dart_tool/`), extra `nvm`/`fvm`/NDK SDK versions, AI agent worktrees (`.claude/worktrees`), and optional CocoaPods specs repos. |
| `scan_large_files` | Bounded whole-Home scan for large regular files (default ≥ 500 MB). Skips symlinks, protected system stores, opaque library bundles, and iCloud placeholders (never triggers cloud downloads). |
| `open_disk_reviewer` | Deep-links into the installed **Disk Reviewer** Mac app (`diskreviewer://section/<section>`) or opens its Mac App Store page if not installed yet. |

### Interactive MCP App UI (`ui://disk-reviewer/report.html`)
- Self-contained single-file HTML bundle (no external network requests, strict CSP compatible)
- Monochrome editorial design matching Disk Reviewer for macOS (automatic Light & Dark mode)
- Clickable section KPI cards, `Safe / Review / Caution` risk filters, live path search, on-demand CocoaPods & Large Files scans, Markdown report copy, and one-click handoff to Disk Reviewer

### Skill & Safety Policy (`skills/disk-review/SKILL.md`, `rules/AGENTS.md`)
- Invoke directly via `/disk-review` or natural language (*"check what's taking up space on my Mac"*)
- Instructs Antigravity to audit safely with Disk Reviewer before touching build caches or worktrees, warn explicitly on `.xcarchive` (`Caution` — contains dSYMs), and never touch credentials (`~/.ssh`, `~/.gnupg`, `~/.android/adbkey`, `~/.npmrc`, `~/.pub-cache/credentials.json`)

---

## Install in Antigravity

### From GitHub / Local Directory
```bash
git clone https://github.com/PopovVA/disk-reviewer-antigravity-plugin.git ~/.gemini/config/plugins/disk-reviewer
```
*(Or install via `agy plugin install https://github.com/PopovVA/disk-reviewer-antigravity-plugin`.)*

---

## Privacy & Pricing

- **100% local:** All scanning happens on your Mac. No file names, paths, sizes, or scan results ever leave your machine.
- **Review first, Trash-only:** This plugin never deletes files. Cleanup happens in **Disk Reviewer for macOS**, where you review every item and every removal goes to the macOS Trash.
- **Pricing:**
  - Antigravity plugin: **Free**
  - **Disk Reviewer for macOS** ([Mac App Store](https://apps.apple.com/app/apple-store/id6793253430?pt=129201965&ct=antigravity_plugin&mt=8)):
    - **Free:** Smart Scan (Caches & Logs), Applications, Similar Photos, and AI Agent (with background notifications and menu bar readout)
    - **Pro ($4.99/year):** Developer Junk and Large Files

---

## Requirements

- macOS 13.0 (Ventura) or newer (`arm64` Apple Silicon or `x86_64` Intel)
- Built by [Apis Systems LLC](https://apissystems.dev) · [diskreviewer.com](https://diskreviewer.com)
