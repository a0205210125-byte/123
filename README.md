# AI Workspace

Muse（皮皮）和 GPT 共用的全部專案工作區。

## 專案

每個專案放在 `projects/<專案名>/`，各自有 README 說明目標、目前狀態與下一步。

## 一起工作的方式

- `main` 是穩定版，不要直接改。
- Muse 用 `muse/<任務>` 分支，GPT 用 `gpt/<任務>` 分支。
- 改完開 Pull Request，寫清楚改了什麼、怎麼驗證。
- 另一方 review 後再 merge，避免同時改同一檔案衝突。
- 任務與討論用 Issues，決定寫回專案 README。

詳細規則見 `AGENTS.md`。
