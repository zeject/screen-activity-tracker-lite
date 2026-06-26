# 📸 Screen Activity Tracker (Lite)

极简屏幕活动追踪——一个命令启动，零配置开箱即用。

## 特点

- 🚀 **零配置**：默认值完备，复制即用
- 📂 **本地存储**：所有数据都在本地 `~/screen-activity/`
- 🤖 **AI 分析**：调用视觉模型自动识别你在做什么
- 📊 **每日总结**：随时查看今天用了哪些应用
- 🔍 **搜索历史**：「我上次用 Figma 是什么时候？」

## 快速开始

### 1. 安装依赖

```bash
npm install -g @steipete/peekaboo
```

### 2. 创建配置

```bash
cd <skill目录>
cp config.example.json config.json
```

默认无需修改。如果你的 MLX 模型地址不同，编辑 `mlx_url`。

### 3. 在 OpenClaw 中说

```
开始追踪屏幕
```

OpenClaw 会自动创建定时任务，每 5 分钟截图分析一次。

## 使用

| 对 OpenClaw 说 | 效果 |
|---|---|
| 「开始追踪屏幕」 | 创建定时任务 |
| 「停止追踪屏幕」 | 暂停追踪 |
| 「今天屏幕活动总结」 | 查看今天的应用使用统计 |
| 「搜索 VS Code」 | 搜索历史记录 |

## 配置

编辑 `config.json`：

```json
{
  "output_dir": "~/screen-activity",
  "mlx_url": "http://192.168.1.198:18000/v1",
  "interval_minutes": 5,
  "keep_days": 7
}
```

| 字段 | 说明 |
|---|---|
| `output_dir` | 数据存储目录 |
| `mlx_url` | 视觉模型 API 地址 |
| `interval_minutes` | 截图间隔（分钟） |
| `keep_days` | 截图保留天数，0 = 永久 |

## 文件结构

```
~/screen-activity/
├── 2026-06-26.md           ← 每日日志
└── screenshots/
    └── 2026-06-26/          ← 当日截图
```

## 系统要求

- macOS（需要屏幕录制权限）
- Python 3.x
- peekaboo CLI
- Qwen3.5-9B-MLX-4bit 或其他兼容视觉模型

## 对比完整版

| | Lite 极简版 | 完整版 |
|---|---|---|
| 配置项 | 4 | 10+ |
| 后端 | 本地 markdown | 本地 + 思源笔记 |
| 分析模式 | simple | simple/category/productivity/custom |
| 闲置检测 | ❌ | ✅ |
| 应用黑名单 | ❌ | ✅ |
| 安装 | 开箱即用 | 需要交互式配置 |

仓库地址：https://github.com/zeject-google/screen-activity-tracker-lite

## License

MIT
