# 待辦清單 Web App

這是在 GitHub Copilot 實戰工作坊中完成的純前端待辦清單 Web App，提供新增、完成、刪除及篩選待辦事項等基本功能，並支援深色模式與瀏覽器資料保存。

## 線上展示

[點此使用待辦清單 Web App](https://baihanlin86-star.github.io/Lin/)

## 功能

- 新增待辦事項
- 將待辦事項標記為完成或未完成
- 刪除個別待辦事項
- 使用「全部」、「未完成」與「已完成」篩選待辦事項
- 顯示目前未完成的待辦事項數量
- 清除所有已完成事項，刪除前會顯示確認對話框
- 沒有已完成事項時停用「清除已完成」按鈕
- 切換淺色與深色模式，並依作業系統設定套用初始主題
- 使用瀏覽器 localStorage 保存待辦事項
- 針對空清單與篩選結果顯示空狀態提示

## 技術

- HTML：建立頁面結構與表單元素
- CSS：負責版面、配色、響應式樣式與深色模式
- 原生 JavaScript：處理待辦事項、新增、刪除、篩選、主題切換與資料保存
- 資料儲存：使用瀏覽器 localStorage
- 不使用任何前端框架、第三方套件或外部 CDN

## 開發方式

本專案透過 GitHub Copilot 實戰工作坊流程進行開發：

- 使用 Agent Mode 輔助建立與修改待辦清單頁面
- 使用 MCP 工具讀取與整理 GitHub issue，並協助建立 Pull Request
- 使用 `.github/copilot-instructions.md` 設定專案技術與程式風格規則
- 使用 `.github/prompts/fix-issue.prompt.md` 定義「讀取 issue → 提出計畫 → 修改 → 驗證 → 提交與開 PR」的 agentic workflow
- 修改會以單一 issue 為範圍，先確認計畫，再建立分支並進行必要的程式變更

## 我學到什麼

- 如何使用提示詞與 Agent Mode 協助從需求逐步產出可運作的前端功能
- 如何透過 MCP 連接 GitHub，在專案中讀取 issue 並建立版本控制流程
- 如何為 AI Agent 設定明確的專案規則，讓 HTML、CSS 與 JavaScript 的修改保持一致
- 如何將重複的修復流程寫成 agentic workflow，以清楚的順序處理 issue
- 如何從使用者操作情境補齊確認提示、空狀態與無障礙資訊
