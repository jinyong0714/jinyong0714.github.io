# AGENTS.md：學習部落格的規則

任何 AI agent 在這個資料夾動手前，都要先讀完這份檔案並照做。

## 1. 三個資料夾

| 資料夾 | 用途 | 誰改 | 會公開嗎 |
| --- | --- | --- | --- |
| `raw/` | 原始素材：講義、截圖、指令輸出、網頁摘錄。**只收不改**。 | 我放進來；agent 只讀 | 不會（.gitignore 擋住） |
| `wiki/` | agent 整理的概念頁，一個概念一頁；`index.md` 是目錄，`log.md` 是整理紀錄。 | agent | 不會（.gitignore 擋住） |
| `content/` | 我寫的文章，會變成網站。 | 我寫；agent 只補 frontmatter 和文章間的連結 | 會 |

整個資料夾是一個 Obsidian 筆記庫。

## 2. 檔名規則

- 文章：`content/YYYY-MM-DD-主題.md`，例如 `content/2026-12-14-為什麼要把學習寫出來.md`。
- 概念頁：`wiki/概念名稱.md`，例如 `wiki/Git commit.md`。
- 素材：`raw/YYYY-MM-DD-來源.副檔名`。
- 檔名不要有空白以外的特殊符號（`? * : " < > |`）。

## 3. 文章格式（content）

```yaml
---
title: 文章標題
date: 2026-12-14
tags:
  - 標籤一
  - 標籤二
---
```

- 標籤 2 到 3 個，優先沿用已有的標籤。
- 文章只用 `[[雙中括號]]` 連到 `content/` 裡的其他文章，**不要連到 wiki**（wiki 不上網站，連過去會點不開）。
- 草稿放 `content/drafts/` 或在 frontmatter 加 `draft: true`，都不會公開。

## 4. 概念頁格式（wiki）

- 一個概念一頁：定義、例子、相關概念（可連到其他 wiki 頁）。
- 每頁最後寫「出自：」列出來源文章檔名。
- 新概念開新頁，舊概念補進原來那頁。
- 每次整理都更新 `wiki/index.md`，並在 `wiki/log.md` 最上面記一筆（日期、處理了哪篇、收了哪些概念）。

## 5. 不能公開的東西

- 帳號 ID（GitHub 帳號、網址本身除外）、密碼、金鑰、Token、`.env`。
- Email、電話、客戶或同學的個人資料。
- 沒有遮蔽的截圖（上面可能有帳號、IP、內部網址）。
- `raw/`、`wiki/`、日記、草稿、Obsidian 個人設定（`.obsidian/`）。

## 6. 發文前檢查

1. 文章裡有沒有第 5 節列的東西。
2. 圖片是否已遮蔽敏感資訊。
3. `git status` 列出的檔案裡，不能出現 `raw/`、`wiki/`、`.obsidian/`、草稿或金鑰檔。
4. 文章沒有連到 wiki。

## 7. 存檔規則（Git）

- 一個 commit 只做一件事。
- commit 說明用中文寫清楚：這次改了什麼、為什麼改。
- 改壞了用 `git revert` 回去，不要刪掉紀錄重來（不要用 `reset --hard`、`push --force`）。
- **push 前先告訴我，等我回「OK」才 push。**
