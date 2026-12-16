---
title: 用 Quartz 與 GitHub Pages 發佈網站
date: 2026-12-14
order: 4
tags:
  - 工具
  - 筆記
description: 把 Obsidian 筆記轉成 HTML 網站，並用 GitHub Pages 自動發佈的完整流程。
draft: false
---

## Quartz 是什麼

Quartz 是一個靜態網站產生器，專門把 Obsidian 風格的 Markdown 筆記轉成網站。它原生支援 `[[雙向連結]]`、標籤頁、反向連結、關係圖和全文搜尋，所以我在 Obsidian 裡整理好的結構，不需要額外設定就能呈現在網頁上。

## 發佈流程

1. **安裝環境**：安裝 Node.js、Git，並把 Quartz 專案放進我的專案資料夾。
2. **設定網站**：在 `quartz.config.ts` 設定網站名稱、語言（繁體中文）和網址，並讓 Quartz 忽略 `templates` 資料夾，範本不會被發佈。
3. **本機預覽**：執行 `npx quartz build --serve`，在 `http://localhost:8080` 檢查網頁。
4. **建立 GitHub repo 並推送**：把整個專案推送到 GitHub。
5. **開啟 GitHub Pages**：在 repo 的 Settings → Pages，把 Source 設成 GitHub Actions。
6. **自動部署**：之後每次推送，GitHub Actions 就會自動執行 `npx quartz build` 並更新網站。

## 日常更新只要三步

1. 在 Obsidian 寫或修改文章。
2. 請 AI 依 [[posts/llm-wiki|規則]] 檢查標籤與連結。
3. 執行 `npx quartz sync`，推送後網站幾分鐘內就會更新。

## 輸出 PDF 繳交

網站完成後，我用瀏覽器的「列印 → 另存為 PDF」，或用 Obsidian 的「匯出為 PDF」產生繳交用的檔案。這份 PDF 的內容就是我部落格裡的文章。

「建立 GitHub repo 並推送」這一步的 Git 指令細節，見 [[posts/first-blog-post|Blog 第一篇：Git 八步驟]]。
