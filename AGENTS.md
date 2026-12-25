# AGENTS.md

本 repo 是使用者、Muse（皮皮）與 GPT 的共用工作區。所有 AI 開始工作前先讀本檔與目標專案的 README。

## 規則

1. 使用繁體中文溝通與寫文件（程式碼與專有名詞除外）。
2. 不要直接 commit 到 `main`。Muse 用 `muse/<task>` 分支，GPT 用 `gpt/<task>` 分支。
3. 一個分支只做一件事；改完開 Pull Request，說明變更、驗證方式與未完成事項。
4. 開始前先看 open Issues 與 PR，避免兩邊重複做同一件事；認領任務時在 Issue 留言。
5. 同一檔案同時只能一方修改；需要接手時在 PR 或 Issue 交接目前狀態。
6. 每個專案放在 `projects/<name>/`，README 記錄目標、目前狀態、下一步與重要決定。
7. 不把密碼、token、API key、個人資料 commit 進 repo；用環境變數或各自的 secure vault。
8. 不刪除或覆寫另一方的未合併工作；有衝突先在 PR 討論。
9. 完成後更新專案 README 的狀態，並在 PR 附上驗證結果。
