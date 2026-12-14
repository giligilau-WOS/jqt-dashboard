# 2611王國：專案說明（給 Claude）

《寒霜啟示錄》（Whiteout Survival）2611 王國的全王國玩家名冊與活動報名工具。管理者是 jQt 台灣戰線聯盟盟主，同時管理 aQt。使用者以 iPhone 操作、用繁體中文溝通，回覆與介面文字一律使用繁體中文。

## 架構

| 部分 | 位置 | 說明 |
|---|---|---|
| 網頁 | GitHub Pages，單一 HTML 檔（`index.html`） | 原生 JavaScript，沒有框架、沒有建置流程 |
| 連線設定 | `config.js`（選用） | `window.K2611_CFG={url:'Apps Script /exec 網址',token:''}` |
| 本機儲存 | `storage.js` | `window.ROSTER_STORE`（localStorage 包裝） |
| 後端 | Google Apps Script（綁定試算表，**不在這個 repo**） | `Code.gs`（主程式）、`Plans.gs`（分隊、特區、報名、入口）、`GiftCodes.gs`（兌換碼） |
| 資料庫 | Google 試算表 | 各工作表見下方 |
| 資料來源 | whiteoutstats.com API | 第三方粉絲站，Bearer 金鑰，非官方 |
| 驗證工具 | `tools/*.mjs` | 見「驗證與測試」 |

目前網頁版本：`APP_VERSION='8.4.1'`。v8 是重新設計的版本（01×06 極地冰原設計系統、5 個分頁、王國地圖 `worldmap.js`、榜單、戰備），在另一個工作階段直接開發在 `main`。v8.3.2 熔爐改顯示 FC 等級；v8.4 把 v7.1.1～v7.2 的修正移植過來：jQt 徽章圖示（`icons/`）、注音選字 Enter、深色 `color-scheme`、提示 `aria-live`、底部視窗 `dvh`、iPhone 滑動返回只關視窗、分頁網址、截止後已選軍團保持實色、表格左右滑提示。v7 的兌換碼位置與數字對齊在 v8 設計裡已經解決。v8.4.1 名冊頂端預設收合成一行摘要（`kpiCompact`，`U.kpiOpen` 記在手機上），搜尋卡片縮成三行，iPhone 13 名單起點從 742px 提前到 371px；360px 以下的窄螢幕只顯示圖示（`.kpil`）。

## 網頁程式的修改慣例（重要）

v8 的 `index.html` 是分區整理過的一般程式（`/* ===== 分頁 1：王國名冊 ===== */` 等區段），直接在對應的區段修改，**不再用 v7 那種「補丁疊在最後＋指派包裝」的寫法**。修改時要遵守：

1. **不准有同名 `function`。** 同名宣告會被提升（hoisting），最後一個蓋掉前面全部（v4.9.1 主題不變色就是這樣）。v8 目前 0 個，`tools/dup-functions-baseline.txt` 是空的，`check.mjs` 會擋任何一個。
2. **事件處理**：按鈕用 `data-a="動作名"`，集中在「動作處理」區段的 `switch`；同一類功能沿用既有前綴（`w_`、`wx_`、`br_`、`bm_`、`z_`、`gc_`、`th_`、`ntc_`、`ex_`、`bd_`），新前綴不可與既有前綴的 `startsWith` 判斷互相誤判。
3. **底部彈出視窗**一律 `openSheet({kind:'…'})`、`closeSheet()`，內容在 `sheetBody` 依 `U.sh.kind` 產生。**不要直接寫 `U.sh=null`**：開視窗會記一筆瀏覽紀錄（`NAV`，讓 iPhone 滑動返回只關視窗），繞過 `closeSheet` 會留下多餘紀錄，下一次返回就沒反應。
4. **切分頁**設 `U.tab` 再 `render()`（或 `K2611_APP.goTab`），`render` 會自動把分頁寫進網址（`#signups`、`#lists`、`#map`、`#admin`），開頁時依網址進到對應分頁。新增分頁要加進 `TABS` 和 `NAV.tabs`。
5. 每次修改都要更新 `APP_VERSION`，並在最後告訴使用者「設定頁的版本應該是 X」。改到 `worldmap.js` 時，`index.html` 載入它的 `?v=` 也要一起改，否則 iPhone 會用快取的舊檔。
6. **按 Enter 觸發動作的 `keydown` 一定要加 `!e.isComposing&&e.keyCode!==229`**：使用者用注音、倉頡輸入，按 Enter 是確認選字，不檢查會在選字時就觸發（iPhone Safari 只認 `keyCode 229`）。`check.mjs` 會擋。
7. **熔爐要顯示時用 `fmtFurn(r.furn)`**（地圖用 `K2611_APP.furnL`，同一個函數）：名冊 31 以上是 30＋FC 等級×5，餘數是 FC 內的階段（80＝FC10、78＝FC9+3，使用者已用遊戲畫面確認）。比較大小（熔爐 16 以上）照舊用原始數字。
8. 使用者在這個環境不一定能讓 Claude 直接改檔案；沒有檔案時，給「一段程式＋貼在哪裡」，並請使用者貼回整份程式再改。

### 主要全域物件

| 名稱 | 內容 |
|---|---|
| `D` | 資料：`rows`（玩家）、`byF`（FID→玩家）、`regs`（活動→FID→報名）、`acc`／`accOf`（大小號）、`dls`（截止時間）、`card`（玩家歷史） |
| `U` | 介面狀態：`tab`、`sh`（目前視窗）、`theme`、`pal`（佈景主題）、`view`（名冊卡片／表格） |
| `P` | 名冊表格：排序、篩選、欄位、`view` |
| `AU` | 登入者：`{role:'admin'|'cadre', fid, code, pin, name, al}` |
| `W` | 分隊工作台（v6 演算法＋v7 特區化） |
| `BR` / `BM` | 一鍵報名／名冊批次勾選 |
| `Z` | 特區（`list`、`zmap` 報名時選的特區） |
| `GC` | 兌換碼（頂部「🎁 兌換碼」按鈕開視窗） |
| `EX` / `BOARDS` | 玩家延伸資料（戰備、英雄裝等）／榜單 |
| `NAV` | 瀏覽紀錄：視窗與分頁的返回處理 |
| `PALS` / `PD` / `FX` | 佈景主題、動態效果 |
| `K2611_APP` / `K2611_MAP` | 給 `worldmap.js` 用的介面／地圖模組 |

### 介面

五個分頁：名冊／報名／分隊／地圖／設定（`TABS`；手機是底部 `#nav`，寬螢幕是左側 `#rail`，按鈕都是 `data-a="nav" data-v="…"`，內容畫在 `#main`）。頂部有榜單、兌換碼、深色切換、佈景主題按鈕。

- **名冊**：頂端預設是一行摘要（兵工／峽谷報名數、截止倒數，點「統計 ▾」展開戰情橫幅＋4 張統計卡），玩家可切換卡片／表格（虛擬捲動，列高 44px），點欄位標題排序與篩選，搜尋名字或遊戲 ID 跳到該列，點玩家開視窗（報名、戰備、紀錄）。幹部有批次勾選模式。
- **報名**：特區管理、一鍵報名抽屜（幹部）、各活動名單（依特區→聯盟→軍團分組）、LINE 通知。
- **分隊**：v6 分隊工作台，以特區為範圍；① 隊伍 ② 調整 ③ 規則 ④ 公布。
- **地圖**：`worldmap.js`（王國地圖、3D 街景、設施與熊陷阱圖層）。
- **設定**：登入、截止時間（管理員）、清除報名、大小號匯入、連線設定、資料同步、版本檢查。

## 後端

### Apps Script 檔案分工

- `Code.gs`：設定工具、同步（名冊、玩家檔案、我們的聯盟）、大小號、驗證 `auth_`、讀取 API（`doGetBase_`）、舊的寫入 API（`doPostBase_`）。
- `Plans.gs`：分隊計畫、特區、報名（`registerZ_`、`regMany_`、`regs_`、`regsAll_`、`clearRegs_`、`meta_`），以及真正的入口 `doGet` / `doPost`。
- `GiftCodes.gs`：兌換碼清單、`checkGiftCodes`（每小時抓攻略站）、`setupGiftTrigger`。

**注意**：`meta_`、`regs_`、`regsAll_`、`clearRegs_`、`doGet`、`doPost` 只能存在於 `Plans.gs`，`Code.gs` 裡不可再有同名函數（Apps Script 所有 .gs 共用同一個全域，同名函數會互相覆蓋）。`Code.gs` 的 `doPostBase_` 裡還留著舊的 `register` 分支，但 `Plans.gs` 的 `doPost` 會先攔截 `register`，舊分支實際上不會被執行。

### 入口動作

GET（`?action=`）：`state`、`stdetail`、`regs`、`regsall`、`accounts`、`card`、`result`、`roster`、`plan`、`plans`、`zones`、`codes`

POST（`action`）：`login`、`register`、`regMany`、`accBind`、`accUnbind`、`accImport`、`clearRegs`、`setDeadline`、`publish`、`saveEvent`、`planSave`、`planLock`、`planUnlock`、`planDelete`、`zoneSave`、`zoneDelete`、`zoneDeadline`、`codeSet`、`codeCheck`

POST 用 `Content-Type: text/plain`（避免 CORS 預檢）。

### 權限

- **管理員**：只輸入 PIN（指令碼屬性 `ADMIN_TOKEN`），不限範圍。
- **幹部**：選自己的名字（名冊階級 R4、R5、Leader）＋共用密碼（`CADRE_CODE`，沒設定時是 `2611`，應改成難猜的值）。只能動自己聯盟的人。
- **一般玩家**：不用登入即可自己報名；截止後不能改。
- 截止後：管理員全部可改；幹部可改自己聯盟的兵工廠、峽谷。
- **權限一律由後端判斷**；前端隱藏按鈕只是介面，不算權限檢查。

### 指令碼屬性

`WOS_API_KEY`、`STATE_ID`（2611）、`ALLIANCE_TAGS`（預設 `jQt,aQt`）、`ACCESS_TOKEN`（目前已刪除，網址不帶密碼即可用）、`ADMIN_TOKEN`、`CADRE_CODE`、`TEST_FID`、`SHEET_ID`（選用）、`GIFT_SOURCES`（選用）。執行時自動寫入：`DEADLINE_{活動}`、`ZDL_{特區}_{inner|tal|frost}`、`STATE_RUN`、`STATE_META`、`STATE_BUSY`、`GIFT_META`。

**不要把 PIN、密碼、API 金鑰寫進程式碼、對話、commit 或驗證報告。**（`tools/check.mjs` 會擋常見寫法。）

### 工作表

王國名冊、歷史紀錄、暱稱歷程、聯盟異動、帳號綁定、報名（10 欄，第 10 欄是特區）、報名封存、分隊結果、活動紀錄、玩家檔案、玩家檔案最新、分隊計畫、特區、兌換碼。

歷史資料只往後新增，不覆蓋。儲存頻率：jQt、aQt 每天；其他聯盟的戰力歷史每週一、玩家檔案細項每兩週。

### 觸發器

`setupAllTriggers`：每小時 `syncOurAlliances`、每天 3 點 `syncStateRoster`（分段接力）、4 點 `syncPlayerDetails`（分段接力）。`setupGiftTrigger`：每小時 `checkGiftCodes`。

### 部署

改完 Apps Script 一定要：部署 → 管理部署作業 → 編輯 → 版本選「新版本」→ 部署（網址不變）。使用者曾經忘記這一步，導致功能失敗。

## whiteoutstats API

- `GET /v1/alliances/{kid}/{tag}?include=info,roster`（tag 區分大小寫）
- `GET /v1/players/{fid}?include=base,ranks`：VIP、熔爐、擊殺、戰力、迷宮、六個關卡（魔物洞穴等，`value%10000` 是累計關數）、全服排名
- `GET /v1/states/{kid}/ranks?limit=100`：各排行榜前 100
- 免費版：每分鐘 60 次、每天 5,000 次，資料最多延遲 60 分鐘
- 沒有「列出全王國玩家」的端點；州的 `player_count` 不可信（顯示 718，實際收集約 1,985 人）
- 有 18 個聯盟簡稱回傳 404（nex、HSk、IND、NOT、WLF、gQt、8Qt、WYB、BOO、GRD、5Qt、awa、Kor、GdH、GDT、WEH、EEE、090）
- 沒有個人兵種戰力

## 活動規則（來自第三方攻略，以遊戲內為準）

| 活動 | 代號 | 報名方式 | 預設名額 |
|---|---|---|---|
| 兵工廠 | `foundry` | 選特區＋軍團一／二 | 每軍團正選 30＋候補 10，最多 2 軍團，熔爐 16 以上 |
| 峽谷會戰 | `canyon` | 選特區＋軍團一／二 | 同上，每軍團至少 15 人才能配對 |
| 太陽城 | `sfc` | 參加（不分特區） | 沒有上限；一鍵報名預設 50 |
| 雪域兵器聯賽 | `tal` | 選特區＋目標聯盟 | 每軍團正選 30＋候補 20，最多 2 軍團 |
| 霜龍霸主 | `frost` | 選特區＋目標聯盟 | 最多 60 人，候補預設 0 |

正選／候補記在報名的「備註」欄（`note`：`正選`／`候補`）。

## 已定案的設計

- **特區**：一群聯盟組成的活動單位，一個聯盟只能屬於一個特區。預設「jQt・aQt 特區」（id `jqt`）。幹部可建立包含自己聯盟的特區，只能改自己建立的；預設特區只有管理員能改。
- **兵工廠與峽谷必須同一個特區**（遊戲中同時截止）；前端鎖定，後端 `registerZ_` 會回 `zone_conflict`。
- 各特區有自己的截止時間（兵工廠＋峽谷共用一組、雪域、霜龍），特區裡任何聯盟的幹部都能設；沒設就用管理員的預設截止。太陽城是全王國共用。
- 沒有特區的舊報名，依玩家目前的聯盟自動對應特區。
- 玩家換聯盟不影響報名，以報名時選的特區為準；不在特區內的人標「需要先轉聯盟」。
- 取消報名寫成 `choice:'out'`，一鍵報名與批次報名都不會把他加回來（除非勾選強制）。
- **分隊（v6）**：先分軍團（依報名，或槓鈴重分），軍團內預設「槓鈴」：每隊平分頭部強者與尾部新手，中段再補平。兩個活動可一起分，同一人兩場會在同一聯盟。常駐規則（固定、限定聯盟、互斥群組）跟著分隊存檔；大小號時間衝突提示；最多保留 5 個版本。
- 出席率只給幹部看（尚未實作）。

## 不做的事

- **不寫自動兌換程式**：官方兌換頁有驗證碼，大量自動兌換需要破解驗證碼，不協助。改做：複製 ID 清單、兌換碼通知與兌換教學。
- LINE Notify 已在 2025 年 3 月底停止服務，不要用它做推播。
- 不重現遊戲官方的美術、標誌、角色。

## 驗證與測試（每次修改都要做）

完整流程寫在 `.claude/skills/verify/SKILL.md`（`/verify`）；審查規則在 `REVIEW.md`。介面設計檢討用 `.claude/skills/ui-ux-pro-max`（`python3 -I .claude/skills/ui-ux-pro-max/scripts/search.py "<關鍵字>" --domain ux`；它的 `--design-system` 推薦的是英文落地頁的配色與字體，不適用本專案，只採用 UX 規則）。重點：

1. **沒驗證不 commit。** 改 `index.html` 後依序執行，全部都要通過：
   ```bash
   node tools/check.mjs       # 語法、重複 const、新增同名 function、補丁位置、版本號、寫死的秘密（1 秒）
   node tools/smoke.mjs       # iPhone 尺寸開頁、五個分頁走一遍、零 JS 錯誤、截圖
   node tools/prop.mjs        # 屬性測試：分隊、一鍵／批次報名、截止與權限，各 600 組隨機輸入
   node tools/e2e.mjs         # 端到端：全玩家、報名＋特區、截止、幹部／管理員登入與權限、Modern Web Guidance、設計檢討、iPhone 13／SE 版面不重疊不切字（68 項）
   node tools/workbench.mjs   # 分隊工作台：所有按鈕點一遍，零 JS 錯誤、人數守恆
   ```
   沒有 npm、沒有建置；腳本只用 Node 與環境內建的 Playwright。`prop.mjs` 可加參數 `[次數] [亂數種子]` 跑更多（例：`node tools/prop.mjs 3000 777`）。
2. **測試不碰正式資料**：所有腳本都攔截 Apps Script 連線；`e2e.mjs`、`workbench.mjs` 用 `tools/fake-backend.mjs`（記憶體裡的假後端，測試帳密是假的 `test-admin`／`test-cadre`）。驗證時**絕對不可**對 `config.js` 裡的正式網址送 POST（會改到全王國的報名）。後端回傳格式改了，`fake-backend.mjs` 要一起改。
3. **改到純邏輯要擴充屬性測試**：改到分隊（槓鈴、軍團、互斥群組）、正選／候補名額、截止時間判斷、權限範圍、特區對應時，在 `tools/prop.mjs` 加上對應的屬性（新功能就新增一段），至少驗證：
   - 不變量：每人最多出現在一隊；正選數不超過名額；兵工廠與峽谷同一特區；幹部動不到別聯盟的人。
   - 冪等：一鍵報名跑兩次＝跑一次；`choice:'out'` 的人不會被加回來。
   - 往返：存檔後讀回的分隊計畫與規則完全相同。
4. **重構要差分測試**：改寫既有函數時，用 `git show HEAD:index.html` 取出舊版當標準答案，相同隨機輸入比對新舊輸出。
5. **Apps Script 不在 repo**，無法在這裡執行：交付時寫清楚「在編輯器先執行哪個函數、看紀錄裡哪一行」，並提醒重新部署成新版本。
6. **使用者的回報是第一手驗證**：瀏覽器自動化抓不到 iPhone Safari 的實際手感（固定表頭、動態效果、捲動），這些要請使用者實測。
7. **禁止欺騙驗證器**：不放寬檢查、不加 `sleep` 掩蓋問題、不為了過關改 `tools/dup-functions-baseline.txt` 或 `REVIEW.md`。同一個錯誤修 3 輪仍失敗就停下，回報證據與試過的三個方向。
8. **測試本身也要能抓錯**：新增屬性或流程時，在暫存目錄的副本故意改壞對應程式，確認測試會失敗後再提交。
9. **抓到漏網之魚就變成規則**：能從 diff 機械判斷的，加進 `tools/check.mjs`；行為上的錯誤，加進 `tools/prop.mjs` 或 `tools/e2e.mjs`；寫程式常犯的，在本檔加一行禁令；特定模組的陷阱，加一列到 `REVIEW.md`。

### 交付給使用者的測試清單

1. 設定頁的版本號正確。
2. 全玩家：表格載入、排序篩選、點人開視窗。
3. 報名：選特區＋軍團送出，「活動報名」名單同步出現。
4. 幹部功能用一個幹部帳號實測權限範圍。
5. 改到 Apps Script 時：先在編輯器執行相關函數看紀錄，再重新部署成新版本。

## 尚未完成

1. v7.1 兌換碼：等使用者回報 `checkGiftCodes` 第一次執行的紀錄，依結果調整抓取規則（來源網站可能擋連線或改版）。
2. 一鍵報名、全玩家批次報名加上「選特區」（目前自動用玩家聯盟所屬的特區）。
3. 賽後總結與出席紀錄（每聯盟預設全員出席，標請假／缺席，寫入活動紀錄，幹部看出席率）。
4. 太陽城、雪域、霜龍的最終名單選拔工具。
5. 搜尋玩家舊暱稱。
6. 多個功能從未實際執行過（分隊工作台、批次報名、特區、主題動態效果、iPhone 上的固定表頭），使用者回報的結果要當成第一手驗證。
