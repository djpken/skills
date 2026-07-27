# Skills

繁體中文 · [English](./README.en.md)

一套供 Claude Code 與其他相容 Agent-Skills 標準 harness 使用的 agent skills(slash commands 與行為)集合。

## 目錄結構

Skills 放在 `skills/<bucket>/<skill-name>/SKILL.md` 下。Bucket 分類:

- `engineering/` — 日常程式碼工作
- `productivity/` — 日常非程式碼工作流程工具
- `misc/` — 保留但很少用,不列入推廣
- `personal/` — 綁定個人環境設定,不列入推廣
- `in-progress/` — 草稿,尚未準備好上線
- `deprecated/` — 已不再使用

`engineering/` 與 `productivity/` 是**推廣中**的 bucket——裡面每個 skill 都會登錄在這份 README 與 `.claude-plugin/plugin.json` 裡。完整慣例請見 `CLAUDE.md`。

## 本機開發

```bash
scripts/link-skills.sh
```

把 `skills/` 底下每個 skill 都 symlink 到 `~/.claude/skills` 與 `~/.agents/skills`,方便本機測試。新增、刪除或重新命名 skill 後要重新執行。

## 參考

Skills 以一個軸線區分:由誰呼叫。**User-invoked(使用者呼叫)** 只有輸入時才會觸發,負責編排流程。**Model-invoked(模型呼叫)** 可由你呼叫,也可在情境符合時由 agent 自動觸發。User-invoked skill 可以呼叫 model-invoked skill,但不能呼叫另一個 user-invoked skill。目前這個 repo 裡所有推廣中的 skill 都是 user-invoked。

## Skills

- [`/git-fork-remotes`](./skills/engineering/git-fork-remotes/SKILL.md) — Fork 一個 repo 之後,設定好 fork/upstream remote,並修正 branch tracking。
- [`/neat-freak`](./skills/engineering/neat-freak/SKILL.md) — 知識與治理收尾:讓專案文件、rule 檔案、經授權的 agent memory、workspace 殘留物,對齊程式碼與 runtime 實際的現況。
- [`/writing-router-skill`](./skills/engineering/writing-router-skill/SKILL.md) — 詢問這個 repo 裡哪個 skill 適合你目前的情況,整個 skill 集合的路由器。
- [`/hv-analysis`](./skills/productivity/hv-analysis/SKILL.md) — 執行橫縱分析法——一套深度研究框架,追蹤主題完整的歷史脈絡,並與同期競品做系統性比較——最後產出排版精美的 PDF 報告。
- [`/storage-analyzer`](./skills/productivity/storage-analyzer/SKILL.md) — 唯讀的 macOS/Windows 儲存空間分析工具,掃描磁碟用量、依風險分級標出可清理項目,並產出可一鍵清理的互動式 HTML 報告。
- [`/translating-skill-docs`](./skills/productivity/translating-skill-docs/SKILL.md) — 幫每個 skill 加上翻譯後的 `SKILL.<locale>.md` 兄弟檔,不改變 runtime 行為。
