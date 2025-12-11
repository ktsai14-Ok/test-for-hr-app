# 快速開始指南

## 5 分鐘快速部署

### 步驟 1：準備環境變數

1. 獲取 Gemini API Key：
   - 訪問 https://makersuite.google.com/app/apikey
   - 創建新的 API Key
   - 複製 API Key

2. 創建 `.env` 文件：
   ```env
   GEMINI_API_KEY=你的_gemini_api_key
   ```

### 步驟 2：安裝依賴

```bash
npm install
```

### 步驟 3：本地測試

```bash
npm run dev
```

或使用 Vercel CLI：

```bash
vercel dev
```

### 步驟 4：部署到 Vercel

```bash
# 安裝 Vercel CLI（如果還沒有）
npm i -g vercel

# 登入 Vercel
vercel login

# 部署
vercel

# 設置環境變數（在 Vercel Dashboard 或使用 CLI）
vercel env add GEMINI_API_KEY
```

## 測試流程

### 1. 測試申請流程

1. 訪問 `http://localhost:3000/index.html`
2. 填寫申請人資訊：
   - 員工姓名：測試員工
   - 部門：HR
   - Email：test@event.com
   - 直屬主管 Email：manager@event.com
3. 新增費用明細：
   - 類別：差旅交通
   - 日期：選擇今天
   - 金額：1000
   - 說明：測試費用
4. 點擊「提交申請」
5. 檢查 `data/expenses.json` 文件是否創建並包含申請記錄

### 2. 測試審批流程

**方式一：系統內審批**
1. 訪問 `http://localhost:3000/dashboard.html?role=manager`
2. 應該能看到剛才提交的申請
3. 點擊「查看」查看詳情
4. 點擊「通過」或「拒絕」

**方式二：郵件審批（模擬）**
1. 查看控制台輸出，應該能看到郵件內容和審批連結
2. 複製「通過」連結到瀏覽器
3. 應該看到審批成功頁面

### 3. 測試 AI 識別

1. 準備一張發票圖片（JPG 或 PNG）
2. 在申請頁面上傳發票
3. 等待 AI 識別結果
4. 確認日期、金額、商家名稱是否正確識別

**注意**：如果沒有配置 GEMINI_API_KEY，AI 識別會返回模擬數據。

### 4. 測試風險評估

系統會自動評估每筆費用的風險：
- 金額 > NT$ 20,000：風險 +15
- 金額 > NT$ 50,000：風險 +30
- 假日/週末報銷：風險 +20（活動相關類別除外）
- 高風險類別（交際應酬、團隊聚餐）：風險 +10
- 說明過短：風險 +15

## 常見問題

### Q: 數據存儲在哪裡？

A: 數據存儲在 `data/expenses.json` 文件中。生產環境建議替換為數據庫。

### Q: 郵件功能如何啟用？

A: 目前郵件功能僅在控制台輸出日誌。要啟用實際郵件發送：

1. 選擇郵件服務（Resend、SendGrid 等）
2. 獲取 API Key
3. 在 `api/expenses.js` 中取消註釋郵件發送代碼
4. 添加環境變數（如 `RESEND_API_KEY`）

### Q: 如何修改審批流程？

A: 編輯 `api/expenses.js` 中的 `approvals` 數組，可以：
- 添加新的審批階段
- 修改審批順序
- 調整審批角色

### Q: 如何自定義風險評估規則？

A: 編輯 `api/risk/assess.js`，可以：
- 調整風險分數計算邏輯
- 添加新的風險因素
- 修改風險等級閾值

### Q: 如何備份數據？

A: 定期備份 `data/expenses.json` 文件。生產環境建議使用數據庫的自動備份功能。

## 下一步

1. **配置郵件服務**：整合 Resend 或 SendGrid
2. **替換數據存儲**：使用 PostgreSQL、MongoDB 等數據庫
3. **添加用戶認證**：整合身份驗證系統
4. **自定義樣式**：根據公司品牌調整 UI
5. **添加通知**：整合 Slack、Teams 等通知渠道

## 支援

如有問題，請查看 `README.md` 或聯繫開發團隊。

