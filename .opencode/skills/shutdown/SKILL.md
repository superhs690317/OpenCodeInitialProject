---
name: shutdown
description: 收工同步助手。當使用者說「收工」、「結束了」、「先到這裡」、「準備換電腦」等任何要結束工作並進行三方同步的請求時，請使用此技能。本技能會盤點今日異動、更新 Obsidian 工作筆記（如要求），並完成 Git 整理。
---

# 收工同步助手

對話結束前，把今天的工作完整保存到三個家：
- **GDrive**：自動同步（不用管）
- **Obsidian 工作筆記**：更新工作紀錄（如使用者要求）
- **GitHub**：commit + push

## 收工 SOP（依序執行）

### 步驟 1：盤點今天做了什麼

從對話歷史摘要：完成的檔案、決策、踩到的新坑。

### 步驟 2：更新 Obsidian 工作筆記（如使用者要求）

- 路徑範例：`G:\我的雲端硬碟\2ndBrain\<專案名>\工作筆記.md`
- 更新「⏯️ 上次做到哪」段：最後動作、完成的檔案
- 更新「🗓️ 最近更動紀錄」表格加一行：日期 + 摘要 + ✅✅✅
- 更新「🕳️ 踩坑筆記」（若有新坑）

若 vault 無對應資料夾，提醒使用者，但仍進行 Git 同步。

### 步驟 3：Git 整理

```bash
cd "C:\Users\super\Documents\OpenCode"
git add <今日異動檔案，不加 .opencode/>
git commit -m "<動詞+對象>

- bullet 說明"
git push origin <branch>
```

commit message 寫法：標題行「動詞 + 對象」，正文 3-5 條 bullet。

### 步驟 4：報告同步狀態

給使用者三勾表格：

| 平台 | 內容 | 狀態 |
|------|------|------|
| GDrive | 檔案自動同步 | ✅（自動） |
| Obsidian | 工作筆記更新 | ✅ |
| GitHub | commit + push | ✅ |

## 不該做的事

- ❌ 對「沒實質進度」的對話也跑同步
- ❌ 把 `.opencode/`、`.claude/`、`.codex/` 內的設定檔 commit 進去
- ❌ commit message 寫「更新」、「修改」這種沒資訊的字
