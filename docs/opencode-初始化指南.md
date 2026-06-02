# OpenCode 初始化專案工具工作模式指南

> 版本：v0.1-opencode
> 更新日期：2026-06-02
> 用途：把原本給 Claude Code / Codex 用的初始化流程，改成 OpenCode 可直接採用的工作模式

---

## 這份文件會幫你完成什麼

### 一次性建立

- 工作區 `AGENTS.md` — OpenCode 讀取的工作區規則
- `.gitignore` — 排除 `.opencode/`、`.claude/`、敏感資料
- `opencode.json` — MCP 伺服器集中管理
- `.opencode/skills/` — OpenCode 原生 skills
- 收工 SOP — 三方同步流程

### 和 Claude / Codex 版最大的差異

| 項目 | Claude Code | Codex | OpenCode |
|---|---|---|---|
| 工作區規則 | `CLAUDE.md` | `AGENTS.md` | `AGENTS.md` |
| Skills 路徑 | `~/.claude-skills/` | 工作區或 automation | `.opencode/skills/<name>/SKILL.md` |
| MCP 設定 | 分散管理 | `config.toml` | `opencode.json` 集中管理 |
| Hook/Automation | `settings.json` hooks | automation | `AGENTS.md` + skill SOP |

> 重點是把「OpenCode 真正會讀取的東西」放到正確位置。

---

## 先備條件

- [ ] OpenCode 可正常使用
- [ ] `git --version` 正常
- [ ] `gh auth status` 已登入
- [ ] 已知 Obsidian vault 路徑

本機目前已知可用路徑：

- 工作區：`C:\Users\super\Documents\OpenCode`
- Obsidian Vault：`G:\我的雲端硬碟\2ndBrain`

---

## 安裝步驟

### 步驟 1：建立 `AGENTS.md`

專案根目錄的 `AGENTS.md` 是 OpenCode 讀取工作區規則的唯一位置。

作用：
- 告訴 OpenCode 這個工作區的任務
- 定義安全規則
- 定義收工 SOP

### 步驟 2：建立 `.gitignore`

至少包含：
- `.opencode/` — OpenCode 本機設定，含 token 記錄
- `.claude/`、`.codex/` — 其他 AI agent 設定
- `.env`、`*.key`、`credentials.*` — 敏感資料

### 步驟 3：建立 `opencode.json`

集中管理所有 MCP 伺服器設定：

```json
{
  "mcp": {
    "notebooklm": { "type": "local", "command": ["notebooklm-mcp"], "enabled": true },
    "firebase": { "type": "local", "command": ["npx.cmd", "-y", "firebase-tools@latest", "mcp"], "enabled": true },
    "github": { "type": "remote", "url": "https://api.githubcopilot.com/mcp/", "enabled": true },
    "obsidian": { "type": "local", "command": ["mcpvault.cmd", "G:\\我的雲端硬碟\\2ndBrain"], "enabled": true }
  }
}
```

### 步驟 4：建立 Skills

在 `.opencode/skills/<name>/SKILL.md` 建立 OpenCode 可載入的技能。

### 步驟 5：驗證

1. 確認 `AGENTS.md` 存在且可讀
2. 確認 `.gitignore` 已排除敏感資料
3. 確認 `opencode.json` 中 MCP 設定正確
4. 確認 skills 目錄結構正確

---

## 收工 SOP

1. 盤點今日異動
2. 更新 Obsidian 工作筆記
3. Git add / commit / push
4. 報告三勾同步狀態

---

## 已知限制

- OpenCode 不讀取 `~/.claude-skills/` 或 `~/.claude/settings.json`
- OpenCode skills 必須放在 `.opencode/skills/<name>/SKILL.md`
- 修改 `opencode.json` 後需重新載入 OpenCode 設定

---

## 最小可用集

1. `AGENTS.md`
2. `.gitignore`
3. `opencode.json`
4. `.opencode/skills/shutdown/SKILL.md`

這四個完成後，工作區就是 OpenCode 原生可用的初始化樣板。
