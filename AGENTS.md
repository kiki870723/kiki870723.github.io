# AGENTS.md：學習部落格的規則

**任何 AI 助手每次動手前，都要先讀完這份檔案。** 這是這個資料夾唯一的規則來源；`CLAUDE.md` 只負責指向這裡。

這個資料夾是一個 Obsidian 筆記庫，用 Quartz v5 把 `content/` 轉成網站，再由 GitHub Actions 發佈到 GitHub Pages。
**作者專心寫文章；AI 負責整理（標籤、連結、概念頁、檢查）。**

## 一、資料夾用途

| 資料夾 | 放什麼 | 誰可以改 | 公開嗎 |
|---|---|---|---|
| `raw/` | 原始素材：講義、作業說明、截圖、參考資料、PDF | 作者放進來；**AI 只讀不改** | 否 |
| `wiki/` | AI 整理的概念頁，一個概念一頁；`index.md` 是目錄，`log.md` 是整理日誌 | AI | 否 |
| `content/` | 作者寫的文章，會變成網站 | 作者寫；AI 只能補標籤、連結、目錄 | **是** |
| `study-log/` | 作者請 AI 做事的學習紀錄與截圖 | AI | 否 |
| `quartz/`、設定檔 | Quartz 網站程式 | 作者要求時才改 | 程式碼會上傳，但不是文章 |

`content/` 裡的子資料夾：

- `content/index.md`：網站首頁與文章目錄。
- `content/posts/`：文章。
- `content/tags/`：每個標籤的說明頁（檔名 = 標籤名）。
- `content/templates/`：Obsidian 文章範本（不發佈）。
- `content/attachments/`：文章用的圖片。

## 二、檔名規則

- **文章**：英文小寫、單字用連字號，例如 `first-class-notes.md`。中文標題寫在 frontmatter 的 `title`。
- **wiki 概念頁**：同樣英文小寫加連字號，例如 `git-commit.md`，一個概念一頁。
- **標籤頁**：檔名就是標籤本身，例如 `content/tags/課程.md`。
- **圖片**：英文小寫加連字號，例如 `quartz-preview.png`。
- 不用空白、不用大寫、不用特殊符號（`# ? % &`）。

## 三、文章格式

```yaml
---
title: 第一堂課心得
date: 2026-12-14
tags:
  - 課程
  - 筆記
description: 一句話摘要（顯示在預覽和搜尋結果）
draft: false
---
```

- 內文從 `##` 開始（`title` 已經是最大標題）。
- 文章互相連結用 Obsidian 雙向連結：`[[first-class-notes|第一堂課心得]]`。
- 圖片用 `![[圖片.png]]` 引用。

### 標籤（受控詞表）

只能用：`課程`、`筆記`、`工具`、`作業`、`想法`。
每篇 1–4 個；要新增標籤先問作者，同意後同時建立 `content/tags/<標籤>.md`。

### wiki 概念頁

- 每頁寫清楚：概念是什麼、出自哪幾篇文章（用連結）。
- 每次整理後，更新 `wiki/index.md`（目錄）和 `wiki/log.md`（最新的寫在最上面：日期、做了什麼、根據哪篇文章）。

## 四、不能公開的東西

下列東西**不可以**出現在 `content/`，也不可以被 commit：

- `raw/`、`wiki/`、`study-log/` 整個資料夾。
- `draft: true` 的草稿、日記、個人筆記。
- 帳號、密碼、金鑰、token、`.env` 之類的設定檔。
- Obsidian 個人設定（`.obsidian/` 裡的工作區、外掛設定）。
- 沒遮住個資的截圖、作業 PDF。
- 別人的個資（學號、電話、email）。

這些由 `.gitignore` 擋住；但 AI 在 commit 前仍要再看一次清單。

## 五、發文前檢查

公開（push）前，AI 要逐項確認並回報結果：

1. **frontmatter 完整**：有 `title`、`date`、`tags`、`description`、`draft`。
2. **草稿狀態正確**：要公開的文章 `draft: false`。
3. **標籤合規**：只用詞表裡的標籤，每篇 1–4 個。
4. **連結沒斷**：`[[ ]]` 指到的檔案都存在。
5. **沒有機密**：搜尋 `password`、`密碼`、`token`、`key`、`secret`，沒有命中。
6. **commit 清單乾淨**：`git status` 裡只有 `content/` 的文章和必要的設定檔，沒有 `raw/`、`wiki/`、`study-log/`。
7. **本機預覽正常**：`npx quartz build --serve` 能跑，網頁打得開。

## 六、存檔規則（Git）

1. **一個 commit 只做一件事。**
2. **說明用中文**：第一行寫改了什麼，空一行後寫為什麼改。
3. **改壞了用 `git revert`** 產生一筆「反向」存檔，不要用 `reset`、不要刪紀錄重來。
4. **push 前一定先告訴作者**，列出要上傳的 commit，等作者同意。
5. 安裝任何軟體前，先列出要裝什麼、為什麼，等作者同意。

## 七、AI 不可以做的事

- 不改 `raw/` 裡的檔案。
- 不改寫作者的觀點與文字，除非作者明確要求。
- 不刪除文章或標籤頁。
- 不編造作者沒寫過的經歷或事實。
- 不叫作者貼密碼或金鑰；需要登入、授權、按按鈕時，停下來告訴作者怎麼做。

## 八、常用指令

```
npx quartz build --serve     # 本機預覽 http://localhost:8080
git status                   # 看有什麼改動
git log --oneline            # 看存檔紀錄
```
