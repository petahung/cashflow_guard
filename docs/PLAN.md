# 全雲端現金流預警系統（Cashflow Guard）精簡實作計畫 & 跨機交接規格書

> [!TIP]
> **回家後接續執行的開場指令（直接複製貼給家中電腦的 Antigravity）**
> ```text
> 請閱讀這份 docs/PLAN.md，這是我們已經拍板的「全雲端現金流預警系統（cashflow-guard）」精簡版技術規格。
> 所有架構決策皆已定案，請直接照規格建立專案骨架、實作 worker/ 與 gas/、撰寫 Vitest 單元測試，並透過 MOCK_MODE=true 啟動本機預覽供我驗收。
> ```

---

## Goal Description

本專案（`cashflow-guard`）是一套**零常駐主機、全 Serverless 雲端運作**的個人現金流預警系統，專為台灣多銀行環境（房貸、信貸、跨行信用卡自動扣繳 + Moneybook 餘額追蹤）設計：

- **每日餘額更新（混合模式）**：透過受 Cloudflare Access 保護的手機 PWA，支援快速手動修改餘額，或直接上傳 Moneybook 截圖交由 Gemini Vision 自動 OCR 辨識、人工確認後寫入。
- **Gmail 信用卡帳單自動同步（混合解析）**：由極簡 GAS 每日撈取 Gmail 台灣銀行電子帳單；優先使用銀行 Regex 規則表，解析失敗時交由 Gemini API 結構化備援；若為加密 PDF 則標記 `NEEDS_MANUAL_INPUT` 並推播提醒補填。
- **多日累計現金流試算與 LINE 智慧推播**：由 Cloudflare Cron 每日定時模擬未來 7／14／30 天各銀行帳戶連續扣款後的最低結餘，出現缺口或明日有扣款時，發送 **1 則 LINE Flex Message** 並提供具體跨行轉帳建議，將月推播量控管在 LINE 每月 200 則免費額度內。

---

## Locked-in Decisions（已拍板決策，無須重問）

| 項目 | 定案選擇 |
| :--- | :--- |
| **每日餘額更新** | 混合模式：手機 PWA 手動快改 + 上傳 Moneybook 截圖 Gemini OCR 辨識（需人工確認後寫入） |
| **預警通知管道** | LINE Messaging API（每月 200 則免費額度，條件觸發 + 每日指紋去重） |
| **Gmail 帳單解析** | 混合解析：優先銀行 Regex 規則表，失敗則呼叫 Gemini API Structured JSON 備援 |
| **網頁權限保護** | Cloudflare Access（Zero Trust 免費版，Google 帳號登入）+ Worker 端 `jose` JWT 驗簽 |
| **精簡優化架構** | **單一 Cloudflare Worker（`Hono` + `jose` + Static Assets + Cron Triggers）** 承載全部商業邏輯、PWA、OCR 與 LINE 推播；**GAS 退居極簡資料與 Gmail 抓取層（不超過 200 行）** |
| **加密 PDF 策略** | V1 先標記 `NEEDS_MANUAL_INPUT` 推播提醒於 PWA 補填；預留 V1.1 於瀏覽器端以 `pdfjs-dist` 本地解密抽字（密碼不上雲） |
| **資料隱私原則** | 所有金鑰僅存於 Cloudflare Secrets 與 GAS Script Properties；Repo 內僅含假資料與範本設定 |

---

## Streamlined System Architecture

```mermaid
flowchart TD
    subgraph Mobile["手機端"]
        PWA["Cloudflare PWA (餘額快改 / 截圖 OCR / 預警看板)"]
        LINE["LINE App (Flex 缺口預警與轉帳建議)"]
    end

    subgraph CF["Cloudflare Edge (單一 Worker 專案)"]
        Access["Cloudflare Access (Zero Trust Google 登入)"]
        Worker["Worker: Hono API + jose JWT + Static Assets + 試算引擎"]
        Cron["Cloudflare Cron Trigger (每日 08:30 巡檢)"]
    end

    subgraph Google["Google 雲端 (個人帳號)"]
        Gmail["Gmail 信用卡電子帳單"]
        GAS["極簡 GAS (<200行: 07:30 抓信 + Sheets JSON API)"]
        Sheets["Google Sheets (5 張工作表 SSOT)"]
    end

    subgraph External["外部 API"]
        Gemini["Gemini API (截圖 OCR + 帳單解析備援)"]
        LineAPI["LINE Messaging API"]
    end

    PWA --> Access --> Worker
    Cron --> Worker
    Worker -->|"OCR / 帳單備援解析"| Gemini
    Worker -->|"Flex Message 推播"| LineAPI --> LINE
    Worker -->|"HMAC-SHA256 JSON API"| GAS
    GAS -->|"讀寫資料"| Sheets
    GAS -->|"每日 07:30 抓信"| Gmail
```

### 安全通訊流程

```mermaid
sequenceDiagram
    participant Phone as 手機 PWA
    participant Access as Cloudflare Access
    participant Worker as Cloudflare Worker (Hono + jose)
    participant GAS as 極簡 GAS Web App

    Phone->>Access: 存取 PWA / API
    Access-->>Phone: 驗證個人 Google 帳號並簽發 Cf-Access-Jwt-Assertion
    Phone->>Worker: 請求攜帶 CF Access JWT
    Worker->>Worker: jose 驗證 JWKS (RS256) 與 AUD
    Worker->>GAS: POST JSON (action + payload + timestamp + HMAC-SHA256)
    GAS->>GAS: 驗簽與 ±5 分鐘防重放檢查
    GAS-->>Worker: 回傳 Sheets 資料 / 寫入結果
    Worker-->>Phone: 回傳試算看板與轉帳建議
```

---

## Google Sheets 資料模型（5 張工作表）

| 工作表 | 用途 | 欄位設計 |
| :--- | :--- | :--- |
| `Accounts` | 銀行帳戶與最新餘額 | `bank_code`, `bank_name`, `alias_keywords`, `current_balance`, `safety_buffer`, `is_primary_funding`, `last_updated_at` |
| `RecurringBills` | 房貸、信貸、固定支出 | `bill_id`, `name`, `category` (`MORTGAGE`/`LOAN`/`FIXED`), `bank_code`, `day_of_month`, `amount`, `weekend_rule` (`NEXT_BUSINESS_DAY`/`EXACT`), `active` |
| `CreditCardBills` | 信用卡帳單（區分發卡行與扣繳行） | `record_id`, `gmail_message_id`, `bank_code`, `card_name`, `billing_month`, `due_date`, `amount`, `autopay_bank_code`, `status` (`PENDING`/`NEEDS_MANUAL_INPUT`/`PAID`), `parse_source`, `raw_snippet` |
| `BankRules` | 台灣常見銀行信件 Regex 規則 | `bank_code`, `bank_name`, `sender_domains`, `subject_keywords`, `amount_regex`, `due_date_regex`, `default_autopay_bank_code` |
| `AlertLogs` | LINE 推播紀錄與防洗版指紋 | `log_id`, `sent_at`, `alert_date`, `severity`, `fingerprint`, `summary`, `status` |

---

## Proposed Project Structure

```text
cashflow-guard/
├── .github/workflows/ci.yml       # 自動 typecheck + Vitest + wrangler dry-run
├── .gitignore                     # 嚴格排除 .dev.vars / .env / .clasprc.json / .clasp.json
├── README.md                      # 專案總覽與本機 MOCK_MODE 啟動指南
├── docs/
│   ├── PLAN.md                    # 本份實作計畫與交接規格書
│   └── HOME_DEPLOYMENT.md         # 家中私人電腦 15 分鐘上線逐步手冊
├── gas/                           # 極簡 Google Apps Script（零複雜打包，直接 clasp push）
│   ├── appsscript.json            # Asia/Taipei + 最小必要 OAuth Scopes
│   └── Code.gs                    # <200 行：setupSampleSheets / 每日抓信 / HMAC doPost API
└── worker/                        # Cloudflare Worker 主專案（Hono + jose + Static Assets + Cron）
    ├── package.json
    ├── tsconfig.json
    ├── wrangler.jsonc             # Static Assets + Cron Trigger (0 30 0 * * * UTC = 08:30 台北)
    ├── .dev.vars.example          # 本機假資料預覽環境變數範本
    ├── public/                    # 手機優先 PWA（零編譯純靜態資源，載入極快）
    │   ├── index.html
    │   ├── styles.css
    │   ├── app.js
    │   └── manifest.webmanifest
    ├── src/
    │   ├── index.ts               # Hono 路由 + scheduled() Cron 入口
    │   ├── types.ts               # 核心資料型別
    │   ├── auth.ts                # jose 驗證 Cloudflare Access JWT（含本機 DEV_BYPASS）
    │   ├── forecast.ts            # 現金流展開、月底／週末順延、最低結餘與轉帳調度演算法
    │   ├── billParser.ts          # 台灣常見銀行 Regex 規則 + Gemini 帳單解析備援
    │   ├── geminiOcr.ts           # Moneybook 截圖 Gemini Vision Structured JSON OCR
    │   ├── line.ts                # LINE Flex Message 產生器、指紋去重與 Push Client
    │   ├── gasClient.ts           # HMAC-SHA256 呼叫 GAS（支援 MOCK_MODE 記憶體模式）
    │   └── sampleData.ts          # 完整假資料集（4 銀行、房貸、信貸、跨行卡費、加密帳單）
    └── test/
        ├── forecast.test.ts       # 日期夾擠、順延、跨行歸戶、多帳戶轉帳建議測試
        ├── billParser.test.ts     # 台灣銀行格式（含民國年／千分位／加密 PDF）解析測試
        ├── line.test.ts           # 去重指紋、200 則省額度觸發條件與 Flex JSON 測試
        └── api.test.ts            # Hono 路由、JWT 驗證失敗攔截與 MOCK_MODE API 測試
```

---

## Key Implementation Details

### 1. Cloudflare Worker 核心模組（`worker/src/`）
- **套件精簡**：僅相依 `hono`、`jose`，搭配開發期 `wrangler`、`typescript`、`vitest`。
- **API 端點**：
  - `GET /api/dashboard?days=14`：取得帳戶、待扣款清單、試算結果與轉帳建議。
  - `POST /api/balances`：批次更新銀行餘額（手動或 OCR 核對確認後寫入）。
  - `POST /api/ocr-balance`：上傳 Moneybook 截圖 → Gemini Vision 回傳對照表預覽（含與舊餘額差異，**不直接寫入**）。
  - `POST /api/bills/update`：手動補填加密 PDF 帳單金額或標記「已繳」。
  - `POST /api/sync-bills`：手動觸發 GAS 掃描 Gmail，並由 Worker 針對 Regex 未解出之信件執行 Gemini 備援解析。
- **LINE 省額度推播條件（`scheduled()` Cron 每日 08:30 執行）**：
  - 正常且明日無扣款：**不推播（0 則）**。
  - 僅於出現以下條件時合併為 **1 則 Flex Message** 並寫入 `AlertLogs` 去重：
    1. 🔴 未來 7 天內有帳戶預期餘額 `< 0` 或低於 `safety_buffer`（附具體轉帳調度建議）
    2. 🟡 新增 `NEEDS_MANUAL_INPUT` 加密 PDF 帳單
    3. 🔵 明日有房貸／信貸／信用卡扣款（附扣款後預估餘額）

### 2. 極簡 GAS 層（`gas/Code.gs`）
- **`setupSampleSheets()`**：一鍵建立 5 張工作表、欄位標題、常見台灣銀行（國泰、中信、玉山、台新、富邦、聯邦）規則範本。
- **`installDailyGmailTrigger()`**：建立每日 07:30 抓信觸發器，搜尋近 7 天符合 `BankRules` 的信件，跳過已記錄的 `gmail_message_id`，先以 Regex 解析，無法解出則保留去敏純文字摘要與狀態 `NEEDS_AI_PARSE` / `NEEDS_MANUAL_INPUT` 供 Worker 處理。
- **`doPost(e)`**：以 `Utilities.computeHmacSha256Signature` 驗證 Worker 簽章並加上 `LockService.getScriptLock()` 防併發寫入。

---

## Verification Plan

### Automated Tests（本機與 GitHub Actions CI）
於 `worker/` 執行：
1. `npm run typecheck`（`tsc --noEmit`）
2. `npm test`（Vitest 全套單元測試）
3. `npx wrangler deploy --dry-run`（確認 Worker 與 Static Assets 打包正常）

### Manual Verification
1. **本機假資料互動驗收（零個資）**：複製 `.dev.vars.example` 為 `.dev.vars`（`MOCK_MODE=true`、`DEV_BYPASS_ACCESS=true`），執行 `npm run dev`，以瀏覽器手機寬度檢視所有互動流程。
2. **家中正式上線驗收（依 `docs/HOME_DEPLOYMENT.md`）**：
   - 建立個人 Google Sheet 執行 `setupSampleSheets()`，推送 GAS 並部署 Web App
   - 設定 Cloudflare Secrets（`GAS_WEBAPP_URL`、`GAS_API_SECRET`、`GEMINI_API_KEY`、`LINE_CHANNEL_ACCESS_TOKEN`、`LINE_USER_ID`、`CF_ACCESS_TEAM_DOMAIN`、`CF_ACCESS_AUD`）並 `wrangler deploy`
   - 於 Cloudflare Zero Trust 建立僅允許個人 Google Email 的 Access Policy
   - 手動觸發一次 Cron 測試確認手機 LINE 收到 Flex Message，且手機瀏覽器登入 Cloudflare Access 可正常操作 PWA
