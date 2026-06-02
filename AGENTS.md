# AGENTS.md

## 專案目的

這個工作區是 OpenCode 的「**工具整合中樞**」，統一管理所有輔助工具的 MCP 設定、skills、工作流程與收工 SOP。
目標是把原本為 Claude Code / Codex 設計的初始化流程與工具工作模式，轉換為 OpenCode 原生可用的版本。

## 工作區結構

```
C:\Users\super\Documents\OpenCode\
├── AGENTS.md              ← 本檔案：工作區規則與 SOP
├── .gitignore              ← 安全防護：排除敏感資料
├── README.md               ← 專案說明
├── opencode.json           ← OpenCode MCP 設定主檔
├── .opencode/
│   ├── .gitignore
│   └── skills/
│       ├── firebase/       ← Firebase MCP skill
│       ├── notebooklm/     ← NotebookLM MCP skill
│       └── shutdown/       ← 收工 skill
├── docs/                   ← 技術文件與安裝紀錄
├── EnvironmentSetting/     ← 環境設定相關
├── Firebase/               ← Firebase 專案
├── GitHub/                 ← GitHub 相關
├── InitialProject/         ← 原始初始化專案樣板
├── LinkGemini/             ← Gemini 串接
├── MCP/                    ← MCP 伺服器設定
├── NoteBookLM/             ← NotebookLM 產出
└── Obsidian/               ← Obsidian 筆記
```

## 工作模式

- 所有 MCP 伺服器設定統一放在 `opencode.json`，不做分散管理。
- Skills 放在 `.opencode/skills/<name>/SKILL.md`，由 OpenCode 動態載入。
- 初始化／轉換任務：先讀 `InitialProject/` 內的原始文件，再建立對應的 OpenCode 版本。
- 收工時：依 `shutdown` skill 的 SOP 執行三方同步（Git + Obsidian + GDrive）。

## Claude / Codex → OpenCode 概念對照

| Claude Code | Codex | OpenCode 對應 |
|---|---|---|
| `CLAUDE.md` | `AGENTS.md` | `AGENTS.md`（本檔案） |
| `~/.claude-skills/...` | 工作區 `AGENTS.md` 或 skills | `.opencode/skills/<name>/SKILL.md` |
| `~/.claude/settings.json` hooks | Codex automation | 寫入 `AGENTS.md` 或 skill SOP 中 |
| MCP 分散設定 | `config.toml` | `opencode.json` 統一管理 |

## 安全規則

- 安裝任何外部套件、skill、MCP 前，先做 Security Scan。
- 對外訊息先出草稿，不直接送出。
- 不可把 `.opencode/`、token、帳密、憑證檔提交到版本庫。
- `.gitignore` 已排除 `.codex/`、`.claude/`、`.env`、`*.key`、`credentials.*`。

## 收工 SOP

有實質檔案異動時，收尾應依序執行：

1. **盤點今日異動**：從對話歷史摘要完成的檔案、決策、踩坑。
2. **更新 Obsidian 工作筆記**（如使用者有要求）：更新「上次做到哪」與「最近更動紀錄」。
3. **Git 整理**：提供對應的 Git add / commit / push 指令，或直接完成 git 狀態整理（不含 `.opencode/` 內敏感檔）。
4. **報告同步狀態**：給使用者三勾表格（GDrive / Obsidian / GitHub）。
