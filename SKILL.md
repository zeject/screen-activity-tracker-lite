---
name: screen-activity-tracker-lite
description: Lightweight screen activity tracker. Capture periodic screenshots, analyze with VL model, and log to local markdown files. Trigger when user asks to track screen activity, record screen usage, start/stop tracking, view daily summary, or search activity history.
version: "1.0.0"
license: "MIT"
author: "zeject"
homepage: "https://github.com/zeject-google/screen-activity-tracker-lite"
metadata:
  openclaw:
    emoji: "📸"
    os: ["darwin"]
    requires:
      bins: ["peekaboo", "python3"]
    install:
      - kind: "npm-global"
        pkg: "@steipete/peekaboo"
        bins: ["peekaboo"]
        label: "Install Peekaboo (npm)"
      - id: "python3"
        kind: "system"
        label: "Python 3.x required"
---

# Screen Activity Tracker (Lite)

Zero-config screen activity tracking. One command to start, works immediately.

## ⚠️ Mandatory Rules (CRITICAL — READ BEFORE ANY ACTION)

**Rule 1: Use ONLY `cron` tool for start/stop tracking**

When user says "start tracking" / "开始追踪" / "record screen" / "开始记录", you **MUST** call the `cron` tool with `operation: "add"`.

**Rule 2: NEVER use `skill_workshop` tool**

Do NOT call `skill_workshop` under any circumstances. This skill does NOT need skill registration, task creation, or proposal submission via skill_workshop. The `skill_workshop` tool will reject your call with validation errors.

**Rule 3: ONLY these 2 tools are allowed for this skill**

| Purpose | Tool | When |
|---------|------|------|
| Start/stop/change/list tracking jobs | `cron` | User asks to start/stop tracking |
| Run summary/search/one-shot scripts | `bash` (or shell command) | User asks for summary, search, or single screenshot |

**Rule 4: No verbal promises**

You do NOT have background threads. Saying "I'll start tracking for you" without calling `cron` tool is a LIE. Always create the actual cron job first, then confirm.

---

## Quick Start (3 steps)

### Step 1: Write default config (one-time)

Read `<SKILL_DIR>/config.example.json`. If `<SKILL_DIR>/config.json` doesn't exist, copy it:

```bash
cp <SKILL_DIR>/config.example.json <SKILL_DIR>/config.json
```

User only needs to edit `mlx_url` if their MLX server is not at the default address.

### Step 2: Create cron job

Use the **`cron` tool** with this JSON:

```json
{
  "operation": "add",
  "name": "屏幕活动记录",
  "command": "sh -lc '/bin/bash <SKILL_DIR>/scripts/screen-activity.sh'",
  "cron": "*/5 * * * *",
  "timeoutSeconds": 90,
  "description": "每5分钟截图分析屏幕活动，记录到本地markdown文件"
}
```

Replace `<SKILL_DIR>` with the actual skill directory path. Get the interval from config.json: if `interval_minutes` is 5 → `*/5 * * * *`, if 10 → `*/10 * * * *`.

### Step 3: Confirm

Tell the user:
- ✅ Cron job created (job ID: `<id>`)
- 📂 Records saved to: `~/screen-activity/`
- ⏱ Running every `<interval>` minutes

---

## Stop / Enable / Change Interval

Use the `cron` tool:

```json
// Stop
{ "operation": "edit", "jobId": "<id>", "enabled": false }

// Resume
{ "operation": "edit", "jobId": "<id>", "enabled": true }

// Change interval
{ "operation": "edit", "jobId": "<id>", "cron": "*/10 * * * *" }

// List all
{ "operation": "list" }
```

---

## Daily Summary & Search

Run via Bash tool:

```bash
# Today's summary
python3 <SKILL_DIR>/scripts/activity-analyzer.py summary

# Summary for a specific date
python3 <SKILL_DIR>/scripts/activity-analyzer.py summary 2026-06-25

# Search history
python3 <SKILL_DIR>/scripts/activity-analyzer.py search "Figma"
```

---

## Configuration (config.json)

Only 3 fields, all have sensible defaults:

| Field | Default | Description |
|---|---|---|
| `output_dir` | `~/screen-activity` | Where logs and screenshots go |
| `mlx_url` | `http://192.168.1.198:18000/v1` | VL model API endpoint |
| `interval_minutes` | `5` | How often to capture |
| `keep_days` | `7` | Screenshot retention (0 = forever) |

---

## File Structure

```
~/screen-activity/
├── 2026-06-26.md          ← Daily log with embedded screenshots
├── 2026-06-27.md
└── screenshots/
    ├── 2026-06-26/
    │   ├── 20260626_143000.png
    │   └── 20260626_143500.png
    └── 2026-06-27/
```

---

## Requirements

- **macOS** with Screen Recording permission
- **peekaboo**: `npm install -g @steipete/peekaboo`
- **MLX VL model**: Qwen3.5-9B-MLX-4bit or any OpenAI-compatible VL API
- **Python 3.x**

---

## Quick Reference

| User says | Action |
|-----------|--------|
| "开始追踪屏幕" | Create cron job via `cron` tool |
| "停止追踪屏幕" | Disable cron job |
| "今天屏幕活动总结" | Run `activity-analyzer.py summary` |
| "搜索 Figma" | Run `activity-analyzer.py search "Figma"` |

---

## License

MIT
