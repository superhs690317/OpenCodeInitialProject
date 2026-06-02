# OpenCodeInitialProject 安裝與轉換紀錄

> 版本：v0.1-opencode
> 更新日期：2026-06-02
> 用途：記錄將 Claude Code / Codex 初始化專案工具工作模式轉換為 OpenCode 原生的完整過程

---

## 任務目標

把 `C:\Users\super\Documents\OpenCode\InitialProject\` 內原本為 Claude Code 設計的「初始化專案工具工作模式」文件，以及已轉換為 Codex 版的對應文件，**重新製作成 OpenCode 原生可用的版本**，並上傳 GitHub 集中管理。

具體交付項目：

1. 在 `C:\Users\super\Documents\OpenCode\` 根目錄建立 OpenCode 工作區規則與 skills
2. 建立獨立的 `OpenCodeInitialProject` GitHub repo，只存放 OpenCode 安裝設定所需檔案
3. 清理 `InitialProject` 資料夾，只保留 OpenCode 相關文件
4. 詳細記錄本次轉換過程與踩坑經驗

---

## 工作環境

| 項目 | 路徑 |
|------|------|
| 工作區根目錄 | `C:\Users\super\Documents\OpenCode` |
| 原始樣板來源 | `C:\Users\super\Documents\OpenCode\InitialProject` |
| OpenCode 設定檔 | `C:\Users\super\Documents\OpenCode\opencode.json` |
| OpenCode Skills 目錄 | `C:\Users\super\Documents\OpenCode\.opencode\skills\` |
| 新 GitHub Repo | `https://github.com/superhs690317/OpenCodeInitialProject` |
| Obsidian Vault | `G:\我的雲端硬碟\2ndBrain` |
| 作業系統 | Windows |
| Git 版本 | 2.53.0.windows.2 |
| Node.js 版本 | v25.9.0 |
| GitHub CLI | 已登入（帳號：superhs690317） |

---

## 原始輸入說明

### 原始 Claude Code 版

檔案：`07-初始化專案工具工作模式(修正).md`

設計重點：
- 建立 Claude Code 專用工作模式
- 依賴 `CLAUDE.md` 作為專案藍圖
- 依賴 `~/.claude-skills/shutdown/SKILL.md` 做收工自動化
- 選配 `~/.claude/settings.json` 的 `SessionEnd` hook 做安全網
- 結合 GitHub、Obsidian、GDrive 的三方同步工作節奏

### 已轉換的 Codex 版

檔案：`07-初始化專案工具工作模式-Codex版.md`

轉換重點：
- `CLAUDE.md` → `AGENTS.md`
- `~/.claude-skills/` → 工作區 `AGENTS.md` 或 Codex skills
- `~/.claude/settings.json` hooks → Codex automation 或人工驗證流程

### OpenCode 原生版本（本次新建）

| 檔案 | 說明 |
|------|------|
| `AGENTS.md` | OpenCode 工作區規則（專案目的、安全規則、收工 SOP） |
| `.gitignore` | 強化版安全防護 |
| `README.md` | 專案說明文件 |
| `.opencode/skills/shutdown/SKILL.md` | OpenCode 原生收工 skill |
| `docs/opencode-初始化指南.md` | OpenCode 版初始化步驟指南 |
| `docs/installation-log.md` | 本安裝紀錄 |

---

## 實際執行過程

### 階段一：分析現狀

#### 步驟 1：讀取 InitialProject 原始檔案

讀取 `C:\Users\super\Documents\OpenCode\InitialProject\` 內所有檔案：

- `AGENTS.md` — 原 Codex 版工作區規則（可作為 OpenCode 的基礎）
- `.gitignore` — 安全排除規則（已包含 `.codex/`、`.claude/`）
- `README.md` — 專案說明
- `07-初始化專案工具工作模式(修正).md` — 原始 Claude Code 版教學文件
- `07-初始化專案工具工作模式-Codex版.md` — Codex 改寫版指南
- `docs/installation-log.md` — Codex 版安裝紀錄（含踩坑）

#### 步驟 2：檢查 OpenCode 根目錄現有結構

確認已存在項目：

| 項目 | 狀態 |
|------|------|
| `opencode.json` | ✅ 已設定 NotebookLM、Firebase、GitHub、Obsidian MCP |
| `.opencode/skills/firebase/SKILL.md` | ✅ 已存在 |
| `.opencode/skills/notebooklm/SKILL.md` | ✅ 已存在 |
| `.opencode/.gitignore` | ✅ 已存在 |

確認 OpenCode 設定檔結構正確，MCP 伺服器均為啟用狀態。

---

### 階段二：建立 OpenCode 原生檔案

#### 步驟 3：建立根目錄 `AGENTS.md`

設計原則：
- 保持 OpenCode 原生支援的 `AGENTS.md` 格式
- 加入 Claude / Codex → OpenCode 概念對照表
- 定義清楚的安全規則
- 內建收工 SOP

產出檔案：`C:\Users\super\Documents\OpenCode\AGENTS.md`

內容重點：
- 專案目的：OpenCode 工具整合中樞
- 工作區完整結構圖
- Claude / Codex → OpenCode 概念對照
- 安全規則（安裝前 Security Scan、不外送草稿、不提交 token）
- 收工 SOP 四步驟

#### 步驟 4：建立強化版 `.gitignore`

設計原則：
- 保留原版排除規則（`.codex/`、`.claude/`、`.env`）
- **新增 `.opencode/` 排除**（OpenCode 本機設定含 token 記錄）
- 新增 Python 快取排除（`__pycache__/`、`.pyc`）
- 新增日誌檔排除（`*.log`）

產出檔案：`C:\Users\super\Documents\OpenCode\.gitignore`

#### 步驟 5：建立 `README.md`

產出檔案：`C:\Users\super\Documents\OpenCode\README.md`

內容：專案說明、概念對照、MCP 伺服器清單、相關路徑。

#### 步驟 6：建立收工 Skill

設計原則：
- 遵循 OpenCode skill 格式（YAML frontmatter + markdown body）
- 從 Claude Code 的 shutdown skill 概念轉換而來
- 不依賴 `~/.claude-skills/` 路徑
- 完整的四步驟 SOP：盤點 → 更新筆記 → Git 整理 → 報告

產出檔案：`C:\Users\super\Documents\OpenCode\.opencode\skills\shutdown\SKILL.md`

#### 步驟 7：建立 OpenCode 初始化指南

設計原則：
- 對應 `07-初始化專案工具工作模式-Codex版.md` 的結構
- 把 Claude / Codex 專屬路徑全部替換成 OpenCode 對應
- 加入 opencode.json MCP 設定範例
- 明確定義「最小可用集」

產出檔案：`C:\Users\super\Documents\OpenCode\docs\opencode-初始化指南.md`

---

### 階段三：建立獨立 GitHub Repo

#### 步驟 8：建立 `OpenCodeInitialProject` 目錄

在 `C:\Users\super\Documents\OpenCode\` 下建立新目錄，只存放 OpenCode 安裝設定所需檔案。

選入的檔案：
- `AGENTS.md` — OpenCode 工作區規則
- `.gitignore` — 安全防護
- `README.md` — 專案說明
- `.opencode/skills/shutdown/SKILL.md` — 收工 skill
- `docs/installation-log.md` — 本安裝紀錄
- `docs/opencode-初始化指南.md` — OpenCode 初始化指南

（注意：`opencode.json` 不納入此 repo，因其為 `C:\Users\super\Documents\OpenCode\` 根目錄設定檔，不適合放在子 repo 中重複管理）

#### 步驟 9：清理 `InitialProject`

保留 OpenCode 相關檔案：
- `AGENTS.md` — 工作區規則
- `.gitignore` — 安全防護
- `README.md` — 專案說明
- `07-初始化專案工具工作模式-Codex版.md` — Codex 版指南（可做為 Codex → OpenCode 的橋接參考）
- `docs/installation-log.md` — Codex 版安裝紀錄

移除不相關檔案：
- `07-初始化專案工具工作模式(修正).md` — 原始 Claude Code 版（與 OpenCode 無直接關聯）

#### 步驟 10：git init + GitHub 建立

```bash
cd C:\Users\super\Documents\OpenCode\OpenCodeInitialProject
git init
git add .
git commit -m "初始化 OpenCodeInitialProject

- 建立 OpenCode 原生 AGENTS.md 工作區規則
- 建立安全防護 .gitignore
- 建立 OpenCode shutdown skill
- 建立 OpenCode 初始化指南文件
- 記錄完整安裝過程與踩坑筆記"
gh repo create OpenCodeInitialProject --public --source=. --push
```

---

## 踩坑紀錄

### 坑 1：路徑認知不一致 — 使用者說 `InitialProjectv` 但實際是 `InitialProject`

**現象：** 使用者第一次指定讀取 `InitialProjectv`，但該資料夾不存在；實際的正確路徑是 `InitialProject`。

**教訓：** 操作前應先確認路徑存在；收到路徑錯誤時直接請使用者確認，不要猜測。

**修正：** 使用者自行更正為正確路徑 `C:\Users\super\Documents\OpenCode\InitialProject`，重新執行。

---

### 坑 2：PowerShell 顯示 UTF-8 檔案時中文字亂碼

**現象：** 用 `Get-Content` 指令讀取 UTF-8 編碼的 markdown 檔案時，PowerShell 終端顯示中文字為亂碼（如 `�M�ץت�`）。

**原因：** Windows PowerShell 5.1 預設使用 Big5 編碼讀取檔案，UTF-8 檔案未被正確解碼。

**修正方式：**
- 用 `Get-Content -Encoding UTF8` 強制指定編碼可解決
- 更可靠的方式是直接用 Read 工具讀取，不受終端編碼影響
- 寫入檔案時使用 Write 工具可確保正確的 UTF-8 編碼

---

### 坑 3：OpenCode 與 Claude Code 的 Skills 機制不同

**現象：** Claude Code 的 skills 放在 `~/.claude-skills/<name>/SKILL.md`，且依賴重啟 Claude 載入。OpenCode 的 skills 則放在工作區的 `.opencode/skills/<name>/SKILL.md`，由 skill tool 動態載入。

**風險：** 若直接把 Claude 的 shutdown skill 複製過來，OpenCode 不會自動吃到它。

**修正方式：**
- 保留 Claude 版關機 skill 的核心邏輯（盤點、更新筆記、Git 同步）
- 改成 OpenCode 格式：YAML frontmatter（name / description）+ markdown body
- 放在正確路徑：`.opencode/skills/shutdown/SKILL.md`
- 使用時透過 skill tool 載入

---

### 坑 4：`AGENTS.md` 的多版本衝突

**現象：** `C:\Users\super\Documents\OpenCode\` 根目錄下原本沒有 `AGENTS.md`，但許多子資料夾（`EnvironmentSetting/`、`Firebase/`、`GitHub/`、`Obsidian/`、`InitialProject/`）各自有自己的 `AGENTS.md`。

**風險：** OpenCode 只會讀取根目錄的 `AGENTS.md`，子資料夾內的版本不會被自動載入，容易造成「以為有設定、實際沒生效」的誤判。

**修正方式：**
- 在根目錄建立唯一的 `AGENTS.md`，涵蓋整個工作區的規則
- 子資料夾的 `AGENTS.md` 保留作為歷史參考，但註明「根目錄 AGENTS.md 為準」

---

### 坑 5：GitHub Repo 名稱與本機目錄名稱的一致性

**現象：** 現有 `InitialProject` 這個目錄名稱對應的是「Codex 初始化專案」，但新 repo 要叫做 `OpenCodeInitialProject`。

**風險：** 若直接在 `InitialProject` 內改 remote 或 rename，會跟現有的 Codex 版 git history 混淆。

**修正方式：**
- 不修改現有 `InitialProject` 的 git history
- 建立全新的 `OpenCodeInitialProject` 目錄作為獨立 repo
- 兩個 repo 並行存在，各有自己的 commit history

---

### 坑 6：`.opencode/` 是否要進 git？

**現象：** `.opencode/` 目錄包含 skills 定義檔，但同時也可能包含本機設定（token、權限記錄）。

**決策：**
- **`.opencode/.gitignore` 已存在**，排除了 `node_modules`、`package.json` 等
- **根目錄 `.gitignore` 新增了 `.opencode/`** 的排除規則
- 但 OpenCodeInitialProject repo 中，`.opencode/skills/shutdown/SKILL.md` 屬於「工作區規則定義」，需要進版控

**折衷方案：**
- 在 OpenCodeInitialProject repo 中將 `.opencode/skills/shutdown/SKILL.md` 加入版控
- 根目錄的 `.gitignore` 仍然排除 `.opencode/`（因為根目錄還包含其他敏感設定）
- 未來可在 OpenCodeInitialProject 的 `.gitignore` 中針對性地排除 `.opencode/.gitignore` 所列項目

---

### 坑 7：`gh repo create` 首次使用注意事項

**現象：** 在沙箱或受限環境中執行 `gh repo create` 可能失敗。

**已知風險：**
- `gh auth status` 在沙箱中可能出現 `Access is denied`（已在先前 Codex 轉換時遇過）
- 需要確保 git `safe.directory` 設定正確

**驗證方式：**
- 事前確認 `gh auth status` 正常
- 確認 git 版本 ≥ 2.35（支援 `safe.directory`）
- 若遇 `dubious ownership` 錯誤，執行 `git config --global safe.directory <路徑>`

---

## 產出清單

### OpenCodeInitialProject GitHub Repo

```
OpenCodeInitialProject/
├── AGENTS.md                              # OpenCode 工作區規則
├── .gitignore                             # 安全防護
├── README.md                              # 專案說明
├── .opencode/
│   └── skills/
│       └── shutdown/
│           └── SKILL.md                   # 收工 skill
└── docs/
    ├── installation-log.md                # 本安裝紀錄
    └── opencode-初始化指南.md               # OpenCode 初始化步驟指南
```

### C:\Users\super\Documents\OpenCode 根目錄（既有 + 新增）

| 新增檔案 | 說明 |
|---------|------|
| `AGENTS.md` | OpenCode 工作區規則 |
| `.gitignore` | 強化版安全防護 |
| `README.md` | 專案說明 |
| `docs/installation-log.md` | 本安裝紀錄 |
| `docs/opencode-初始化指南.md` | OpenCode 初始化指南 |
| `.opencode/skills/shutdown/SKILL.md` | 收工 skill |

### InitialProject 清理後保留

| 保留檔案 | 說明 |
|---------|------|
| `AGENTS.md` | 原 Codex 版工作區規則 |
| `.gitignore` | 安全排除規則 |
| `README.md` | 專案說明 |
| `07-初始化專案工具工作模式-Codex版.md` | Codex 改寫版指南 |
| `docs/installation-log.md` | Codex 版安裝紀錄 |

---

## 相關連結

- GitHub Repo：`https://github.com/superhs690317/OpenCodeInitialProject`
- OpenCode 設定檔：`C:\Users\super\Documents\OpenCode\opencode.json`
- Obsidian Vault：`G:\我的雲端硬碟\2ndBrain`
- 原始樣板：`C:\Users\super\Documents\OpenCode\InitialProject\`

---

## 後續建議

1. **Obsidian 工作筆記**：可在 `G:\我的雲端硬碟\2ndBrain\OpenCodeInitialProject\工作筆記.md` 建立對應頁面
2. **GitHub Pages**：可考慮啟用 Pages 作為文件展示頁
3. **模板化**：將此 repo 作為未來新 OpenCode 專案的初始化模板
4. **自動化**：如有需要可補 GitHub Actions 輔助收工流程或文件檢查
