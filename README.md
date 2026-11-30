# Cashflow Guard（全雲端個人現金流預警系統）

零常駐主機、全 Serverless 運作的個人現金流預警系統，結合 **Google Sheets + 極簡 GAS + Cloudflare Workers (`Hono` + `jose` + Static Assets + Cron) + Gemini API + LINE Messaging API**，用於追蹤多銀行餘額與未來房貸、信貸、信用卡帳單扣款缺口。

## 設計規格與交接文件

完整架構、資料模型、API 設計與驗收計畫請參閱：[docs/PLAN.md](./docs/PLAN.md)。

## 隱私與資安提醒

- 本倉庫**僅存放程式碼、範本設定與測試假資料**，嚴禁提交任何真實銀行餘額、身分證字號、帳單內容或 API 金鑰。
- `.env`、`.dev.vars`、`.clasp.json`、`.clasprc.json` 皆已列入 `.gitignore`。
