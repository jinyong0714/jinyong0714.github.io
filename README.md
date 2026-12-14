# 柏翔的學習部落格

網站：https://jinyong0714.github.io

在電腦上用 Obsidian 寫 Markdown，請 AI agent 整理與檢查，推到 GitHub 後由 GitHub Actions 用 Quartz 自動建成網站，發布在 GitHub Pages。

## 資料夾

| 位置 | 用途 | 上網站嗎 |
| --- | --- | --- |
| `raw/` | 原始素材，只收不改 | 不會 |
| `wiki/` | AI 整理的概念頁，`index.md` 目錄、`log.md` 紀錄 | 不會 |
| `content/` | 我寫的文章 | 會 |
| `AGENTS.md` | 給 AI 的規則，每次動手前先讀 | 只在 GitHub |
| `.gitignore` | 擋住不能公開的檔案 | 只在 GitHub |
| `quartz.config.yaml` | 網站設定（標題、語系、網址） | 只在 GitHub |
| `.github/workflows/deploy.yml` | 自動建置與發布 | 只在 GitHub |

## 怎麼用

1. 用 Obsidian 開啟這個資料夾（「開啟資料夾作為筆記庫」）。
2. 在 `content/` 寫文章，檔名 `YYYY-MM-DD-主題.md`。
3. 把 Prompt B（發文）貼給 AI agent，填上檔名。它會補標籤、加連結、整理 wiki、做公開前檢查，然後 commit，但先不 push。
4. 看它的報告，用下面的指令檢查：

   ```powershell
   git status
   git log
   git diff HEAD~1
   ```

5. 要改就直接說，它會再存一個 commit；沒問題就回「OK」，它才 push。
6. 約 1 到 2 分鐘後，GitHub Actions 跑完，網站就更新了。

## 常用 Git 指令

| 指令 | 做什麼 |
| --- | --- |
| `git status` | 看哪些檔案改了、還沒存 |
| `git log` | 看存檔紀錄（按 `q` 離開） |
| `git diff` | 看改了哪幾行 |
| `git pull` | 把 GitHub 上的新存檔拉回電腦 |
| `git revert <編號>` | 新增一格「撤回」，回到之前的內容，不刪紀錄 |

## 驗收清單

| 要打開哪裡 | 看到什麼才算建好 |
| --- | --- |
| PowerShell：`git status` | 顯示 `nothing to commit, working tree clean` |
| PowerShell：`git log` | 有中文說明清楚的存檔紀錄 |
| GitHub 倉庫首頁 | 有 `content`、`AGENTS.md`、`.gitignore`、`README.md`，**沒有** `raw`、`wiki` |
| GitHub 的 Actions 分頁 | 最新一次執行是綠色勾勾 |
| GitHub 的 Settings → Pages | Source 是 GitHub Actions，顯示網站網址 |
| https://jinyong0714.github.io | 打得開，標題是「柏翔的學習部落格」 |
| 網站上的搜尋、標籤頁、關係圖 | 都能用 |
| 網站上找得到 raw、wiki 的內容嗎 | 找不到才對 |
