# 交易所訂單簿模擬 Order Book Simulator

單一 HTML 檔、零外部依賴的限價訂單簿撮合模擬（繁體中文、手機優先）。

## 功能
- 撮合引擎：價格優先、時間優先（FIFO）、部分成交、成交價 = 掛單方（maker）價格、市價單掃簿、取消委託
- 四類機器人交易員：做市商、動量、雜訊、價值，各有現金/持股帳戶且不透支
- 基本價值隨機漫步 + 新聞衝擊事件
- K 線圖、市場深度圖（canvas）、訂單簿、成交明細（trade tape）
- 使用者虛擬帳戶：市價/限價買賣、未成交委託取消、資產市值

## 免責聲明
教育用途的市場微結構模擬，所有價格與帳戶均為虛擬模擬資料，不構成投資或交易建議。

## 測試
`window.__app` 暴露 `createBook`、`placeOrder`、`createSim`、`stepSim`、`submit` 等核心邏輯，
jsdom 測試見 `~/workspace/tests-tmp/test-stock-exchange-sim.js`。
