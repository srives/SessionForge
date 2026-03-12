# SessionForge (sf) v5.0.0

A unified visual session manager for Claude Code CLI, OpenAI Codex CLI, GitHub Copilot CLI, and OpenCode CLI with fork/continue workflows and background watermarks.

| Platform | Status | Terminal Support | CLI Support |
|----------|--------|------------------|-------------|
| **Windows** | ✅ Stable | Windows Terminal | Claude Code, Codex, Copilot, OpenCode |
| **Linux** | 🚧 In Progress | Kitty, Konsole, WSL | Claude Code, Codex, Copilot, OpenCode |

---

## Windows Version
A unified session manager for Claude Code, Codex, Copilot, and OpenCode CLI on Windows Terminal.
Download **[SessionForge.exe](https://github.com/srives/SessionForge/releases)**

> **Unified session management for Claude Code, Codex, Copilot, and OpenCode CLI**
> Never lose track of your conversations. See all Claude, Codex, Copilot, and OpenCode sessions in one menu, fork with confidence, track your costs.


![Main Menu](docs/MainMenu.png)

---

## 🎯 The Problem

Working with multiple Claude Code, Codex, Copilot, and OpenCode sessions across different projects? Can't remember which terminal is which? No visual way to track your conversations? Wondering how much you're spending on API calls across all four CLIs?

## ✨ The Solution

**SessionForge** gives you a unified dashboard for all your AI coding sessions:
- 🔀 **Unified multi-CLI dashboard** -- see all Claude, Codex, Copilot, and OpenCode sessions in one menu
- 📋 See all sessions at a glance with sortable columns and color-coded Src column
- 🍴 Fork conversations with custom Windows Terminal backgrounds
- 💰 Track costs per session with detailed analytics (all four CLIs)
- 🌿 Git branch awareness in every session
- ⚡ Lightning-fast arrow-key navigation
- 🎨 Custom backgrounds showing session context (works for Claude, Codex, Copilot, and OpenCode)

![Session with Watermark](docs/screenshot_watermark.png)
*Each forked session gets a unique background: session name, parent, git branch, and model*

---

## 🚀 Quick Install

### Option 1: Installer (Recommended)
1. Download **[SessionForge.exe](https://github.com/srives/SessionForge/releases)**
2. Run the installer
3. Launch "SessionForge" from your desktop

### Option 2: Manual Install
```powershell
# Create directory
New-Item -ItemType Directory -Path "$env:USERPROFILE\.claude-menu" -Force

# Copy script
Copy-Item "Claude-Menu.ps1" "$env:USERPROFILE\.claude-menu\"

# Create desktop shortcut
$WshShell = New-Object -ComObject WScript.Shell
$Shortcut = $WshShell.CreateShortcut("$env:USERPROFILE\Desktop\SessionForge.lnk")
$Shortcut.TargetPath = "powershell.exe"
$Shortcut.Arguments = "-ExecutionPolicy Bypass -File `"$env:USERPROFILE\.claude-menu\Claude-Menu.ps1`""
$Shortcut.Save()
```

**Requirements:**
- Windows 10/11
- PowerShell 5.1+
- Windows Terminal
- Claude Code CLI
- OpenAI Codex CLI (optional -- for unified Codex session management)
- GitHub Copilot CLI (optional -- for unified Copilot session management)
- OpenCode CLI (optional -- for unified OpenCode session management)
- Python (optional -- required on Windows for Codex and OpenCode SQLite reading)

---

## 💡 Key Features

### Session Management
- **All Sessions Visible** - Scans your entire drive for Claude, Codex, Copilot, and OpenCode sessions
- **Fork with Context** - Branch conversations with custom Windows Terminal profiles
- **Archive & Notes** - Tag sessions with notes, archive old conversations
- **Rename Anytime** - Rename sessions and update all references automatically

### Visual Intelligence
- **Custom Backgrounds** - Each Claude, Codex, Copilot, or OpenCode fork gets a unique background showing:
  - Session name
  - Parent session (if forked)
  - Git branch
  - AI model (Opus/Sonnet/Haiku)
  - Project directory
- **Activity Markers** - See which sessions are active at a glance
- **Git Integration** - Automatically detects and displays git branches

### Cost & Token Tracking
- **Token Totals Front & Center** - Header shows per-platform cost and token total (e.g., `Cost: $1,485.63, Tokens: 2.7B`)
- **Per-Session Costs** - See exactly how much each conversation costs
- **Token Analytics** - Track input, output, and cache usage
- **Cache Hit Rates** - Monitor prompt caching effectiveness
- **Persistent Cost History** - Cost snapshots survive session purging via `costing.json`; lifetime totals in cost analysis

### Professional UX
- **Arrow Navigation** - Instant keyboard navigation with ↑↓ keys
- **Dynamic Columns** - Customize which columns appear (11 configurable columns)
- **Pagination** - Handle hundreds of sessions with screen-aware pagination
- **Universal Defaults** - Press Enter for default action in any menu
- **Silent Validation** - 382 automated tests protect against bugs (results copyable to clipboard)

---

## ⌨️ Quick Start

### Launch & Navigate
```
Launch → See all Claude, Codex, Copilot, and OpenCode sessions → Use ↑↓ to navigate → Press Enter
```

---

## 🔧 Advanced Features

### Column Configuration
Press **G** to customize which columns appear.
Press 1, 2, 3, etc. to sort by the Nth visible column.

### Purge Dead Sessions
Press **P** to scan for sessions whose conversation files no longer exist on disk. Dead sessions show a skull (☠) in the Active column. Purge lets you bulk archive or bulk delete them.

### co$t Menu
Press **$** to toggle the cost column on/off. Hiding costs skips all .jsonl parsing for instant load. When ON, costs and token totals are calculated with a progress bar, cached, and displayed per platform in the header (e.g., `Cost: $1,485.63, Tokens: 2.7B`).

### Validation System
Built-in self-protection with 382 automated tests (copy results to clipboard)

---

## 🐛 Troubleshooting

**Sessions not appearing?**
- Press `R` to refresh
- Enable debug mode with `D`
- Check `~\.claude-menu\debug.log`
  Under Debug, you can notepad the debug.log

**Background images not showing?**
- Open Windows Terminal Settings
- Select your Claude profile
- Check Background Image path and opacity (30%)
- Disable Acrylic effects if enabled

**Script won't run?**
```powershell
powershell -ExecutionPolicy Bypass -File "Claude-Menu.ps1"
```

**Need more help?**
- Check [Full Documentation](docs/README-FULL.md)
- Review [Changelog](docs/CHANGELOG.md)
- Open an issue on GitHub

---

## 💎 What Makes This Special

### Visual Watermarks on Every Session

Each Windows Terminal profile gets a **custom background watermark** showing:
- **Session name** (large, readable at a glance)
- **Parent session** (if forked)
- **Git branch** (always know which branch you're on)
- **AI model** (Opus/Sonnet/Haiku)
- **Directory path** (never lose context)

![Watermark Example](docs/screenshot_watermark.png)
*Subtle watermark keeps you oriented without obscuring your work*

### Professional Quality
- **Enterprise-grade UX** - Arrow navigation, silent input handling, universal defaults
- **382 Automated Tests** - Self-validating code protects against regressions (results copyable to clipboard)
- **Comprehensive Error Handling** - Graceful recovery from failures
- **Performance Optimized** - Caching, pagination, instant response; co$t menu ($) toggles cost column for instant load when off

### Unique Features
- **Only unified session manager for Claude Code, Codex, Copilot, and OpenCode** -- one menu for all your AI coding sessions
- **Cost tracking** per session (know exactly what each conversation costs, all four CLIs)
- **Visual fork tracking** with custom watermark backgrounds
- **Windows Terminal deep integration** (profiles, backgrounds, management)
- **Git branch awareness** in every session
- **Context limit warnings** before auto-compaction

### Built with AI
This tool was created with Claude Code's help - **a meta tool for managing Claude itself!**

Demonstrates AI-assisted development achieving professional-grade quality in less than a week instead of months.

---

## 🤝 Contributing

Issues, suggestions, and contributions welcome!


---

## 🔀 Multi-CLI Integration

SessionForge provides unified session management across **three AI coding CLIs**: Claude Code, OpenAI Codex, and GitHub Copilot. Each platform is auto-detected -- only installed CLIs appear in the menu.

- **Src column** shows `C` (Claude, blue), `X` (Codex, magenta), or `P` (Copilot, green) for each session
- **Continue** dispatches to the appropriate CLI: `claude --resume`, `codex resume`, or `copilot --resume=`
- **Fork** dispatches to `claude --resume --fork-session` or `codex fork` (Copilot has no native fork -- a message is shown)
- **New Session** prompts for platform selection when multiple CLIs are installed
- **Cost & token display** shows per-platform cost and token totals in the header
- **WT Profiles & Watermarks** for all platforms (`Claude-`, `Codex-`, `Copilot-` prefix profiles with background images)
- **Color-coded stats** -- session stats line split by CLI source (Claude in blue, Codex in magenta, Copilot in green), each with cost and token totals
- **Permission toggle** (Q/C) chains through all three platforms: Claude quiet mode, Codex dangerously-bypass, Copilot YOLO mode
- **Graceful degradation** -- only installed CLIs are shown; works with any combination

### Codex Details
- Sessions discovered from `~/.codex/state_*.sqlite` via Python
- Cost calculated using blended token rate

### Copilot Details
- Sessions discovered from `~/.copilot/session-state/` directories (`events.jsonl` + `workspace.yaml`)
- Subscription-based pricing: shows token count in Cost column (no dollar amount)
- YOLO mode via `--yolo` flag for auto-approval

> **Note:** On Windows, Python is required for reading Codex's SQLite database. On Linux, the built-in `sqlite3` command is used. Copilot requires no additional dependencies.

---

## 🐧 Linux Version (In Progress)

A Linux port is under development with support for both Claude Code and Codex CLI sessions:

- **Terminal Emulators:** Kitty, Konsole
- **WSL Support:** Direct mode for WSL environments without GUI
- **Shell Support:** Bash, Fish (Python core)
- **Image Generation:** ImageMagick or Pillow

### Quick Start (Linux/WSL)

```bash
cd linux/
bash install.sh
claude-menu
```

### WSL Notes

In WSL without a display server, the manager runs in "direct mode" - sessions run in your current terminal. Background watermarks require GUI support (WSLg on Windows 11, or X server on Windows 10) with Kitty installed.

See **[Linux Documentation](linux/LINUX.md)** for full details.

**Status:** Core functionality working. Session discovery, debug logging, and WSL path detection being refined.

---

## 📝 License

Created by S. Rives, 2026
See [LICENSE](docs/LICENSE) for details.

---

## 🔗 Links

- **[GitHub Repository](https://github.com/srives/SessionForge)**
- **[Releases](https://github.com/srives/SessionForge/releases)**
- **[Claude Code Documentation](https://claude.com/claude-code)**
- **[Windows Terminal Docs](https://aka.ms/terminal)**

---

**⭐ Star this repo if it makes your Claude Code, Codex, and Copilot workflow better!**
