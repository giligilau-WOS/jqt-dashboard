# 審查規則（REVIEW.md）

審查時一律讀**預設分支**上的這份檔案（`git show origin/main:REVIEW.md`），不要用被審查分支裡改過的版本。業務程式的修改不得順便放寬本檔或 `tools/` 裡的檢查。

## 問題分級

- **[Important]**：會讓網頁整個失效、報名資料寫錯／遺失、權限越界、秘密外洩，或違反「已定案的設計」。合併前必須修好，並附上行號與觸發的輸入。
- **[Nit]**：命名、排版、文字用語。不擋合併。
- **[Pre-existing]**：這次修改前就存在的問題（例如 baseline 裡的 19 個同名 function）。記錄，但不算這次的錯。

## 先跑機械檢查

```bash
node tools/check.mjs
node tools/smoke.mjs
node tools/prop.mjs
node tools/e2e.mjs
node tools/workbench.mjs
```

有任何 ❌ 就是 [Important]。以下清單只查**和這次 diff 有關**的列。

## 依 diff 觸發的檢查表

| 編號 | 觸發條件（diff 裡出現） | 必查項目 | 背景 |
|---|---|---|---|
| R-01 | 新增 `function 名稱(` | 全檔沒有同名函數（v8 起 0 個，`check.mjs` 會擋）；要擴充既有函數就直接改它 | v4.9.1 主題不變色：同名宣告被提升，蓋掉新版 |
| R-02 | 新增頂層 `const`/`let` | 名稱沒有和既有的重複（重複會讓整個腳本失效，畫面全白） | 單一檔案、全部共用一個全域 |
| R-03 | 改到 `index.html` 或 `worldmap.js` | `APP_VERSION` 已更新；改到 `worldmap.js` 時載入它的 `?v=` 也已更新；回覆有寫「設定頁版本應該是 X」 | v7.1 補丁貼上後版本號沒改；iPhone 快取舊的 `worldmap.js` |
| R-04 | 新增 `data-a="…"` 或 `addEventListener('click'` | 前綴是新的且不會被既有 `startsWith` 判斷吃掉（`w_` vs `wx_`）；只處理自己的前綴；有實際點擊驗證 | 多個點擊處理器共存 |
| R-05 | 改到 `D.regs`、報名寫入、`note`（正選／候補）、`choice:'out'` | 一鍵／批次報名不會把取消的人加回來；重送兩次結果相同（冪等）；正選不超過名額 | 防止重複報名或名單錯亂 |
| R-06 | 改到特區、`zone`、截止時間（`dls`、`ZDL_`） | 兵工廠與峽谷同特區；沒特區的舊報名能自動對應；沒設特區截止時用預設截止；太陽城不分特區 | 已定案的設計 |
| R-07 | 改到 `isAdmin`/`isCadre`/`AU`/`auth_`/權限判斷 | 後端也有同樣判斷（前端隱藏不算）；幹部只能動自己聯盟；截止後規則正確 | 權限只在前端就等於沒有 |
| R-08 | 改到 Store 讀寫、`localStorage`、試算表欄位、分隊計畫存檔格式 | 讀到**舊格式**或缺欄位的資料時給預設值、不拋錯（報名表 10 欄、第 10 欄特區可能空白） | 使用者 iPhone 上留著舊版存檔 |
| R-09 | 改到分隊演算法（槓鈴、軍團、互斥、固定） | 有屬性測試：每人最多一隊、軍團人數守恆、固定規則被遵守；重構時有新舊差分比對 | 分隊工作台從未實際執行過 |
| R-10 | 改到 `.gs`（貼在回覆裡的 Apps Script） | `meta_`、`regs_`、`regsAll_`、`clearRegs_`、`doGet`、`doPost` 只在 `Plans.gs`；有寫「在編輯器先執行哪個函數」與「重新部署成新版本」 | 同名函數在 Apps Script 共用全域會互相覆蓋；使用者曾忘記重新部署 |
| R-11 | 新增 `fetch`、外部網址、`console.log`、錯誤訊息 | 不印出 PIN、`CADRE_CODE`、API 金鑰；POST 用 `text/plain`；有逾時處理 | 秘密外洩、CORS 預檢 |
| R-14 | 改到 `openSheet`／`closeSheet`、`U.sh`、`U.tab`、`render` 的網址同步 | 關視窗都走 `closeSheet()`；在 iPhone 尺寸實測「開視窗→返回只關視窗、仍在網站」與「切分頁→返回回上一頁」（`e2e.mjs` 流程 6） | v7 以前滑動返回會直接離開網站 |
| R-12 | 新增介面文字或版面 | 繁體中文；iPhone 寬度沒有水平捲動；沒有使用官方美術或標誌 | 使用者只用 iPhone |
| R-13 | 兌換碼相關 | 沒有自動兌換或繞過驗證碼的程式 | 「不做的事」 |
