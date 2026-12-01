# 📚 Book Monitor 新書監控系統

自動監控出版社網站的商品頁面，當出現符合關鍵字的新書時寄送 Email 通知，並提供網頁管理介面。

目前支援的來源：[台灣角川](https://www.kadokawa.com.tw/products)

## 功能

- **新書抓取**：抓取出版社商品頁面，解析書名與連結
- **關鍵字過濾**：只保留書名包含任一關鍵字的書籍
- **去重機制**：以 JSON 檔記錄已發現的書籍，同一本書只通知一次
- **Email 通知**：透過 Gmail 寄送新書清單
- **管理介面**：在瀏覽器中管理關鍵字、手動掃描、查看已發現的書籍

## 技術棧

| 部分 | 使用技術 |
| --- | --- |
| 監控程式 | Node.js（ES Modules）、[Cheerio](https://cheerio.js.org/)、[Nodemailer](https://nodemailer.com/)、[dotenv](https://github.com/motdotla/dotenv) |
| 管理介面 | [Nuxt 4](https://nuxt.com/)、Vue 3、[Tailwind CSS](https://tailwindcss.com/) |
| 資料儲存 | 本機 JSON 檔案 |

## 運作流程

```
抓取商品頁面 → 解析書籍 → 關鍵字過濾 → 比對 seen.json → 寫入紀錄 → 寄送通知
```

## 專案結構

```
book-monitor/
├── src/                    # 監控程式
│   ├── index.js            # 進入點，串接整個流程
│   ├── config.js           # 讀取關鍵字
│   ├── store.js            # 讀寫已發現書籍紀錄
│   ├── notifier.js         # 寄送 Email
│   └── parsers/
│       └── kadokawa.js     # 台灣角川頁面解析器
├── data/
│   ├── keywords.json       # 追蹤關鍵字
│   └── seen.json           # 已發現的書籍
├── web/                    # Nuxt 管理介面
│   ├── app/app.vue         # 主頁面
│   └── server/api/         # 後端 API
├── .env                    # 環境變數（需自行建立，不納入版控）
└── package.json
```

## 開始使用

### 環境需求

- Node.js `^22.12.0`、`^24.11.0` 或 `>=26.0.0`
- npm
- 用來寄信的 Gmail 帳號，並已取得[應用程式密碼](https://support.google.com/accounts/answer/185833)

### 1. 安裝套件

監控程式與管理介面各有獨立的相依套件，需分別安裝：

```bash
# 監控程式（於專案根目錄）
npm install

# 管理介面
cd web
npm install
```

### 2. 設定環境變數

在**專案根目錄**建立 `.env` 檔案：

```env
GMAIL_USER=your-account@gmail.com
GMAIL_PASS=your-app-password
NOTIFY_TO=receiver@example.com
```

| 變數 | 說明 |
| --- | --- |
| `GMAIL_USER` | 寄件用的 Gmail 帳號 |
| `GMAIL_PASS` | Gmail 應用程式密碼（不是登入密碼） |
| `NOTIFY_TO` | 接收通知的信箱 |

### 3. 設定關鍵字

編輯 `data/keywords.json`，或啟動管理介面後在網頁上新增、刪除：

```json
[
  "義妹生活",
  "史萊姆"
]
```

比對方式為「書名包含關鍵字」，英文字母區分大小寫。過短的關鍵字（例如純數字）容易比對到不相關的書籍。

## 使用方式

### 執行監控程式

在專案根目錄執行：

```bash
npm start
```

發現新書時，終端機會列出書名與連結，並寄出通知信：

```
抓取中...
發現 1 本新書！

[新書] 關於我轉生變成史萊姆這檔事 (23)（特裝版）
  → https://www.kadokawa.com.tw/products/4711289630869

通知信已寄出！
```

若想讓已記錄的書籍重新被視為新書，將 `data/seen.json` 的內容改為 `{}` 即可。

### 啟動管理介面

```bash
cd web
npm run dev
```

開啟瀏覽器前往 <http://localhost:3000>。

> [!IMPORTANT]
> 管理介面的 API 以相對於執行目錄的路徑（`../data`、`../src`）存取檔案，請務必在 `web/` 目錄下啟動。

> [!WARNING]
> 管理介面沒有任何身分驗證，任何能連上的人都可以修改關鍵字並觸發寄信。請僅在本機使用，勿直接部署到公開網路。

### 定期自動執行

專案本身不含排程功能，`npm start` 每次只掃描一次。如需定期監控，請搭配系統排程工具。

**Windows（工作排程器）**，每小時執行一次，路徑請改為實際的專案位置：

```powershell
schtasks /Create /TN "BookMonitor" /SC HOURLY /TR "node C:\path\to\book-monitor\src\index.js"
```

**Linux / macOS（cron）**，每小時執行一次：

```cron
0 * * * * cd /path/to/book-monitor && /usr/bin/node src/index.js >> monitor.log 2>&1
```

`node` 的實際路徑可用 `which node` 查詢。

## API

管理介面提供以下端點：

| 方法 | 路徑 | 說明 | 請求內容 |
| --- | --- | --- | --- |
| `GET` | `/api/keywords` | 取得關鍵字清單 | — |
| `POST` | `/api/keywords` | 新增關鍵字 | `{ "keyword": "..." }` |
| `DELETE` | `/api/keywords` | 刪除關鍵字 | `{ "keyword": "..." }` |
| `GET` | `/api/books` | 取得已發現的書籍 | — |
| `POST` | `/api/scan` | 執行一次掃描並回傳輸出 | — |

## 新增其他出版社

1. 在 `src/parsers/` 新增解析器，匯出 `parse(html)` 函式，回傳以下格式的陣列：

   ```js
   {
     id: '4711289630869',   // 該來源內的唯一識別碼
     title: '書名',
     url: 'https://...',    // 商品頁完整網址
     source: 'publisher',   // 來源代號
   }
   ```

2. 修改 `src/index.js`，加入該來源的網址與解析器。目前進入點只處理台灣角川，需自行改為逐一處理多個來源。

去重鍵值為 `{source}_{id}`，因此不同來源的 ID 不會互相衝突。

## 已知限制

- 只抓取商品列表網址回傳的單一頁面，不會翻頁。兩次掃描之間若上架數量超過一頁，可能漏掉部分書籍。
- 解析器依賴網站的 HTML 結構（`li.List-item a`）。若終端機出現「未解析到任何商品」警告，代表網站可能已改版。
- 書籍會在寄信**之前**寫入 `seen.json`，若寄信失敗，下次掃描不會重新通知。
- 網頁手動掃描失敗時，若程式已有輸出，介面只會顯示該輸出（例如「抓取中...」），詳細錯誤請查看執行管理介面的終端機。
