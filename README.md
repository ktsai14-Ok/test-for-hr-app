# Event 報銷申請系統

一個完整的報銷申請與審批系統，專為 Event 公司設計，支援多層級審批、AI 發票識別、風險評估和郵件審批功能。

## 功能特色

### ✨ 核心功能

1. **員工報銷申請**
   - 支援手機操作，響應式設計
   - 發票上傳與 AI 自動識別（Gemini API）
   - Event 公司專用報銷類別分類
   - 自動風險評估

2. **多層級審批流程**
   - 直屬主管 → HR → 老闆 → 財務
   - 支援系統內審批
   - 支援郵件連結審批（無需登入）

3. **審批儀表板**
   - 待審批列表
   - 統計數據（待審數量、已審數量、待支付金額）
   - 多角色篩選（主管、HR、老闆、財務）

4. **我的申請**
   - 查看個人申請記錄
   - 審批進度追蹤
   - 狀態篩選

## 報銷類別

根據 Event 公司特性，系統包含以下報銷類別：

- **活動製作**：硬體搭建、AV設備、印刷輸出、道具製作
- **場地租賃**：場地租金、水電費、場地保證金
- **行銷公關**：廣告投放、KOL費用、媒體禮品
- **演藝人員/工讀**：主持人、表演者、臨時工讀生
- **差旅交通**：計程車、高鐵、機票、住宿
- **交際應酬**：客戶餐敘、禮品（需附出席名單）
- **團隊聚餐**：內部會議餐飲、慶功宴
- **辦公/軟體**：辦公用品、軟體訂閱
- **其他**：其他費用

## 技術架構

- **前端**：純 HTML/CSS/JavaScript，無需構建工具
- **後端**：Vercel Serverless Functions
- **數據存儲**：JSON 文件（可替換為數據庫）
- **AI 識別**：Google Gemini API
- **郵件服務**：可整合 Resend、SendGrid 等

## 安裝與部署

### 1. 安裝依賴

```bash
npm install
```

### 2. 環境變數配置

創建 `.env` 文件（或使用 Vercel 環境變數）：

```env
# Gemini API Key（用於發票識別）
GEMINI_API_KEY=your_gemini_api_key_here

# 郵件服務配置（可選）
# RESEND_API_KEY=your_resend_api_key
# SENDGRID_API_KEY=your_sendgrid_api_key

# 應用 URL（用於生成郵件連結）
VERCEL_URL=https://your-app.vercel.app
```

### 3. 獲取 Gemini API Key

1. 前往 [Google AI Studio](https://makersuite.google.com/app/apikey)
2. 創建新的 API Key
3. 將 API Key 添加到環境變數

### 4. 部署到 Vercel

```bash
# 安裝 Vercel CLI
npm i -g vercel

# 部署
vercel
```

或直接連接 GitHub 倉庫到 Vercel 進行自動部署。

## 使用說明

### 員工申請報銷

1. 訪問 `index.html`
2. 填寫申請人資訊
3. 新增費用明細：
   - 選擇類別
   - 上傳發票（AI 自動識別）
   - 確認或修改識別結果
   - 填寫專案代碼（選填）
4. 提交申請
5. 系統自動發送審批通知給直屬主管

### 主管審批

**方式一：系統內審批**
1. 訪問 `dashboard.html?role=manager`
2. 查看待審批列表
3. 點擊「查看」查看詳情
4. 點擊「通過」或「拒絕」

**方式二：郵件審批**
1. 收到審批郵件
2. 點擊郵件中的「立即審批」連結
3. 在頁面上點擊「通過」或「拒絕」
4. 完成審批（無需登入系統）

### HR 複核

1. 訪問 `dashboard.html?role=hr`
2. 查看待複核申請
3. 重點關注高風險申請（風險分數 > 70）
4. 進行複核

### 查看我的申請

1. 訪問 `my-expenses.html?email=your@email.com`
2. 查看所有申請記錄
3. 追蹤審批進度

## 風險評估規則

系統會自動評估每筆費用的風險分數（0-100）：

- **低風險（0-39）**：正常費用
- **中風險（40-69）**：需要關注
- **高風險（70-100）**：需要重點審核

評估因素：
- 金額大小（> NT$ 20,000 加分）
- 假日/週末報銷（非活動相關類別加分）
- 類別風險（交際應酬、團隊聚餐加分）
- 說明完整性（說明過短加分）
- 異常金額模式（整數大額加分）

## 數據存儲

目前使用 JSON 文件存儲（`data/expenses.json`），生產環境建議替換為：

- PostgreSQL
- MongoDB
- Supabase
- Firebase

修改 `api/expenses.js` 和 `api/expenses/[id]/approve.js` 中的數據讀寫邏輯即可。

## 郵件服務整合

系統預留了郵件發送接口，可整合以下服務：

### Resend（推薦）

```javascript
// 在 api/expenses.js 中
await fetch("https://api.resend.com/emails", {
  method: "POST",
  headers: {
    "Authorization": `Bearer ${process.env.RESEND_API_KEY}`,
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    from: "noreply@event.com",
    to: [to],
    subject: subject,
    html: html
  })
});
```

### SendGrid

```javascript
const sgMail = require('@sendgrid/mail');
sgMail.setApiKey(process.env.SENDGRID_API_KEY);
await sgMail.send({ to, from: "noreply@event.com", subject, html });
```

## 文件結構

```
.
├── index.html              # 報銷申請頁面
├── dashboard.html          # 審批儀表板
├── my-expenses.html        # 我的申請
├── approve.html            # 審批詳情頁
├── api/
│   ├── expenses.js        # 申請列表/創建
│   ├── expenses/
│   │   └── [id]/
│   │       └── approve.js # 審批操作
│   ├── ai/
│   │   └── recognize.js   # AI 發票識別
│   ├── risk/
│   │   └── assess.js      # 風險評估
│   └── email-approve.js   # 郵件審批端點
├── data/
│   └── expenses.json       # 數據文件（自動生成）
└── package.json
```

## 注意事項

1. **API Key 安全**：請勿將 API Key 提交到版本控制系統
2. **數據備份**：定期備份 `data/expenses.json`
3. **郵件服務**：需要配置郵件服務才能發送審批通知
4. **生產環境**：建議使用數據庫替代 JSON 文件存儲

## 開發與測試

### 本地開發

```bash
# 安裝依賴
npm install

# 啟動開發服務器
npm run dev

# 或使用 Vercel CLI
vercel dev
```

### 測試流程

1. 提交測試申請
2. 檢查數據是否正確保存
3. 測試審批流程
4. 測試郵件審批連結（需要配置郵件服務）

## 授權

MIT License

## 支援

如有問題或建議，請聯繫開發團隊。

