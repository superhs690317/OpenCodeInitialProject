# OpenCode 工具整合中樞

將原本為 Claude Code / Codex 設計的初始化流程與工具工作模式，轉換為 **OpenCode** 原生可用的版本。

## 這個 repo 包含什麼

- `AGENTS.md` — OpenCode 工作區規則、安全規範、收工 SOP
- `.gitignore` — 排除 `.opencode/`、`.claude/`、敏感資料與暫存檔
- `opencode.json` — MCP 伺服器集中設定（NotebookLM、Firebase、GitHub、Obsidian）
- `.opencode/skills/` — OpenCode skills（firebase、notebooklm、shutdown）
- `docs/` — 技術文件與安裝紀錄

## 概念對照

| Claude Code | OpenCode |
|---|---|
| `CLAUDE.md` | `AGENTS.md` |
| `~/.claude-skills/` | `.opencode/skills/<name>/SKILL.md` |
| `~/.claude/settings.json` | `opencode.json` |
| MCP 分散設定 | `opencode.json` 統一管理 |

## 使用方式

1. 先讀 `AGENTS.md` 了解工作區規則
2. 確認 `opencode.json` 中的 MCP 設定符合需求
3. 使用 skills 管理工具任務（firebase、notebooklm 等）
4. 收工時，依 shutdown skill 或 AGENTS.md 的 SOP 同步

## 已安裝的 MCP 伺服器

- **NotebookLM** — 生成式 AI 筆記本管理
- **Firebase** — Firestore 資料庫操作
- **GitHub** — GitHub API 整合
- **Obsidian** — Obsidian vault 存取

## 相關路徑

- 工作區：`C:\Users\super\Documents\OpenCode`
- Obsidian Vault：`G:\我的雲端硬碟\2ndBrain`
