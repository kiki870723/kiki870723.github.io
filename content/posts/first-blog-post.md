---
title: Blog 第一篇：從零開始把筆記放上 GitHub
date: 2026-12-15
order: 7
tags:
  - 工具
  - 筆記
description: 從安裝程式、和 AI 溝通，到用 Git 八步驟把文章上傳 GitHub 的完整流程。
draft: false
---

## 一、大局觀

1. **環境**：下載、安裝需要的程式，註冊需要的帳號。
2. **思考**：思考自己想看到什麼，把想法轉換成文字，再跟 AI 溝通作法。
3. **內容**：把要放上 Blog 的內容準備好，請 AI 做成可以放上 Blog 的文章。
4. **檢查（commit）**：檢查 AI 交出來的文章，確認沒有任何不該出現的東西，才存檔。
5. **上傳（push）**：請 AI 把文章上傳到 GitHub。

## 二、如何實踐

1. 註冊 Claude 帳號，並學習如何有效地跟它溝通。
2. 下載、安裝、註冊所需要的程式及帳號。
3. 開始寫作吧！！！！！
4. Git 八步驟：

| 步驟 | 要做的事                                      | 指令 / 動作                                       |
|------|-----------------------------------------------|---------------------------------------------------|
| 1    | 安裝 Git 命令列                               | 到 Git 官網下載安裝                               |
| 2    | 登入 GitHub 帳號                              | 在網頁登入，準備好要放文章的 repository           |
| 3    | 把本地資料夾變成 Git 專用資料夾               | `git init`                                        |
| 4    | 指定要上傳的檔案（可以一次指定多個）          | `git add 檔名1 檔名2`                             |
| 5    | 這次上傳先到這裡為止，寫一句註解              | `git commit -m "註解"`                            |
| 6    | 連到 GitHub 的 repository<br>（第一次才需要） | `git remote add origin <網址>`                    |
| 7    | 把打包好的 commit 上傳到 repository           | `git push -u origin main`（第一次）<br>`git push` |
| 8    | 到 GitHub 網頁上檢查檔案                      | 打開 repository 頁面確認                          |

相關文章：[[posts/first-class-notes|第一堂課心得]]、[[posts/class-notes-week1|第一堂課上課筆記]]、[[posts/llm-wiki|我的 LLM wiki]]、[[posts/quartz-github-pages|用 Quartz 與 GitHub Pages 發佈網站]]。
