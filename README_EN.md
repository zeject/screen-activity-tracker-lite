# 📸 Screen Activity Tracker (Lite)

Minimal screen activity tracking — one command, zero config.

## What It Does

- Takes a screenshot every N minutes using Peekaboo
- Analyzes the screenshot with a VL model (e.g., Qwen3.5-9B)
- Logs a one-line description to a local markdown file
- Generates daily summaries and supports activity search

## Quick Start

### 1. Install

```
In OpenClaw, say: "Install screen-activity-tracker-lite skill"
```

### 2. Configure (optional)

Edit `config.json` (defaults work out of the box):

```json
{
  "output_dir": "~/screen-activity",
  "mlx_url": "http://192.168.1.198:18000/v1",
  "interval_minutes": 5,
  "keep_days": 7
}
```

### 3. Start Tracking

In OpenClaw, say:

| Command | What it does |
|---|---|
| "Start screen tracking" | Creates a cron job |
| "Stop screen tracking" | Disables the cron job |
| "Today's summary" | Shows daily activity report |
| "Search for VS Code" | Searches activity history |

## How It Works

```
Every 5 minutes:
  peekaboo screenshot → VL model analysis → ~/screen-activity/YYYY-MM-DD.md
```

Example log entry:
```markdown
- **22:30** VS Code 正在编辑 screen-activity.sh 文件
  ![screenshot](screenshots/2026-06-26/223000.png)
```

## Daily Summary

```
📊 2026-06-26 屏幕活动总结
━━━━━━━━━━━━━━━━━━━━━━━━━━
⏱ 应用统计：
  VS Code       ████████████ 12 次
  Safari        ██████ 6 次
  Terminal      ███ 3 次

📝 活动时间线：
  09:00 VS Code 开始工作
  09:30 Safari 查阅文档
  ...
```

## Requirements

- macOS (Peekaboo screenshot tool)
- Python 3
- A VL-capable model endpoint (MLX, Ollama, etc.)
- OpenClaw

## Dependencies

| Tool | Purpose | Install |
|---|---|---|
| Peekaboo | Screenshot | `npm install -g @steipete/peekaboo` |
| Python 3 | Scripts | System/brew |

## File Structure

```
~/screen-activity/
├── 2026-06-26.md          # Daily activity log
├── 2026-06-27.md
└── screenshots/
    └── 2026-06-26/
        ├── 223000.png
        └── 223500.png
```

## Configuration

| Field | Default | Description |
|---|---|---|
| `output_dir` | `~/screen-activity` | Where logs & screenshots are saved |
| `mlx_url` | `http://192.168.1.198:18000/v1` | VL model API endpoint |
| `interval_minutes` | `5` | Screenshot frequency (set in cron) |
| `keep_days` | `7` | Screenshot retention (0 = forever) |

Repository: https://github.com/zeject-google/screen-activity-tracker-lite

## License

MIT
