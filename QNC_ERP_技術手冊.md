# QNC ERP 技術手冊

QNC ERP，版本依專案現行程式，文件日期 2026-12-19。

**本手冊說明 QNC ERP 的程式結構、資料模型、API、庫存交易與會計過帳方式。**

目前程式是 Flask 單體應用，使用 SQLite 作為本機資料庫；前端為原生 JavaScript 與 HTML/CSS。

1. 系統結構

| 路徑 | 用途 |
|---|---|
| app.py | Flask 路由、登入與角色檢查、SQLite schema 初始化、訂單與會計交易。 |
| templates/index.html | 登入後的應用程式外框與側邊導覽。 |
| templates/login.html | 帳號密碼登入頁。 |
| static/app.js | 呼叫 JSON API、渲染各模組、訂單與管理表單。 |
| static/style.css | 應用程式樣式。 |
| erp.db | 預設 SQLite 資料庫；由程式首次啟動時建立。 |

程式啟動時呼叫 init_db() 建立缺少的資料表、預設會計科目、主要倉庫與第一個管理員。若商品表為空，會載入示範商品、客戶與供應商。

2. 設定與啟動

| 設定 | 預設值 | 說明 |
|---|---|---|
| ERP_DATABASE | 專案目錄/erp.db | 指定 SQLite 資料庫路徑。 |
| ERP_ADMIN_PASSWORD | admin123! | 僅在 users 表沒有帳號時建立 admin 所使用的初始密碼。 |
| ERP_SECRET_KEY | 每次啟動隨機產生 | 設定固定且隨機的值，避免重啟後所有 session 失效。 |
| PORT | 5000 | Flask 服務埠號。 |
| ERP_DEBUG | 關閉 | 設為 1 時開啟 Flask debug；只供本機開發使用。 |

```text
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

服務只監聽 127.0.0.1。requirements.txt 限定 Flask 3.x。登入密碼以 Werkzeug password hash 儲存，不以明文寫入資料庫。

3. 身分驗證與權限

登入端點驗證 users.active 與 password_hash，成功後將 user_id、username、role 寫入 Flask session。Cookie 設為 HttpOnly 與 SameSite=Lax。所有受保護路由由 before_request 的 require_login_and_role 驗證 session 與角色；缺少登入的 API 回傳 401，無權限的 API 回傳 403。

| 角色 | 伺服器端允許的主要端點 |
|---|---|
| admin | 全部 API；可新增使用者與倉庫、建立商品/客戶/供應商/訂單。 |
| sales | 儀表板、商品/客戶/銷售清單、建立客戶與銷售、發票、修改自己的密碼。 |
| inventory | 儀表板、商品/供應商/採購/倉庫、建立商品/供應商/採購、修改自己的密碼。 |
| accounting | 儀表板、銷售/採購清單、發票、總帳、修改自己的密碼。 |

目前沒有管理員停用或變更既有使用者角色的介面，沒有登入失敗鎖定、密碼重設流程或雙因素驗證。應以 HTTPS 部署並設定 ERP_SECRET_KEY。表單尚未配置 CSRF token，公開網路部署前應補上 CSRF 防護、登入節流與稽核紀錄。

4. 資料表與關聯

| 資料表 | 用途與重要欄位 |
|---|---|
| users | username 唯一、password_hash、role、active。 |
| products | SKU、名稱、售價、總庫存 stock、安全庫存。stock 維持各倉庫數量的合計。 |
| warehouses | 倉庫名稱、位置與啟用狀態。 |
| product_stocks | 商品與倉庫的複合主鍵，以及該倉庫 quantity。數量不可小於 0。 |
| customers / suppliers | 銷售客戶與採購供應商主檔。 |
| sales_orders / sales_order_items | 銷售單頭、customer_id、warehouse_id、total；明細保存品名快照、數量與 unit_price。 |
| purchase_orders / purchase_order_items | 採購單頭與收貨倉庫；明細保存品名快照、數量與 unit_cost。 |
| invoices | 每張銷售訂單一筆內部發票；sales_order_id 唯一。 |
| accounts | 預設科目代碼與名稱。 |
| journal_entries / journal_lines | 傳票單頭及借貸行。借貸欄位不可同時為正。 |

啟動時以 ALTER TABLE 為舊版銷售與採購表加上 warehouse_id；原本的 products.stock 會匯入第一個倉庫的 product_stocks。舊訂單 warehouse_id 保持 NULL，舊訂單不會自動補開發票或補登會計分錄。

5. API 端點

| 方法與路徑 | 功能 | 角色 |
|---|---|---|
| GET /login, POST /login | 登入頁與帳密驗證。 | 公開 |
| POST /logout, POST /api/password | 登出與修改自己的密碼。 | 已登入 |
| GET /api/session, /api/dashboard | 登入者資訊與總覽統計。 | 已登入 |
| GET /api/products, POST /api/products | 商品清單與新增商品。 | 查詢：admin/sales/inventory；新增：admin/inventory |
| DELETE /api/products/{id} | 刪除商品。 | admin/inventory |
| GET, POST /api/customers | 客戶資料與新增。 | admin/sales |
| GET, POST /api/suppliers | 供應商資料與新增。 | admin/inventory |
| GET, POST /api/sales | 銷售訂單清單與建立。 | 讀取：admin/sales/accounting；新增：admin/sales |
| GET, POST /api/purchases | 採購收貨清單與建立。 | 讀取：admin/inventory/accounting；新增：admin/inventory |
| GET, POST /api/warehouses | 倉庫及分倉庫存、新增倉庫。 | admin/inventory |
| GET /api/invoices | 內部銷售發票清單。 | admin/sales/accounting |
| GET /api/ledger | 科目彙總與傳票明細。 | admin/accounting |
| GET, POST /api/users | 使用者清單與新增帳號。 | admin |

### 建立訂單 JSON 範例

```text
{
  "customer_id": 1,
  "warehouse_id": 1,
  "items": [
    {"product_id": 1, "quantity": 2, "unit_price": 590}
  ]
}
```

採購 API 將 customer_id 換成 supplier_id，並可在每個明細傳 unit_cost。未指定單價時後端採用商品 price 作為預設值。

6. 訂單交易與庫存一致性

1. create_order(kind) 取得 JSON items，確認至少一列商品與有效倉庫。未傳 warehouse_id 時使用第一個啟用倉庫。
2. 逐列確認商品存在、數量為正整數並計算總額。銷售按商品與 warehouse_id 檢查 product_stocks.quantity；重複商品列以累加數量檢查。
3. 建立單頭及明細，保存品名快照與單價。
4. 銷售以負數更新分倉數量，採購以正數更新。同步更新 products.stock 總數。SQLite CHECK constraint 阻止庫存負值。
5. 銷售建立 invoices 與兩行總帳；採購建立兩行總帳。所有寫入在同一 db() context 的 commit/rollback 中完成。

> 目前沒有倉間調撥、盤點調整、退貨、取消訂單或反向沖銷。product_stocks 與 products.stock 雙寫，後續新增庫存流程時必須維持兩者相等。

7. 會計與發票規則

| 交易 | 借方 | 貸方 |
|---|---|---|
| 銷售訂單 | 1000 應收帳款，銷售總額 | 4000 銷貨收入，銷售總額 |
| 採購收貨 | 1200 存貨，採購總額 | 2000 應付帳款，採購總額 |

預設科目另含 5000 進貨成本，但目前交易尚未使用此科目，也沒有銷貨成本計算。帳務金額以 Python float 和 SQLite REAL 儲存；正式帳務宜改用整數最小貨幣單位或 Decimal，並實作稅額、匯率、期別與傳票鎖定。

invoice_no 由時間戳記產生，狀態預設「已開立」。發票列印為前端瀏覽器建立的簡化內部憑證，沒有官方電子發票序號、載具、稅額、字軌或財政部平台 API。

8. 維護與已知限制

1. 備份前停止服務，再複製 erp.db；恢復時將備份放回 ERP_DATABASE 指定位置。多使用者正式環境應使用 SQLite backup API，避免複製正在寫入的資料庫。
2. 資料庫沒有版本化 migration framework；目前 init_db 只處理 warehouse_id 欄位、預設倉庫/科目/使用者與庫存回填。新增 schema 變更應建立明確版本號及可重複執行的 migration。
3. 預設 Flask host 僅為 127.0.0.1，適用本機使用。多使用者部署需 WSGI server、HTTPS、固定 secret key、CSRF、權限/稽核政策與定期備份。
4. 舊系統建立的訂單仍可列出；其 warehouse 欄位可能為空。升級不會補建舊發票或日記帳。

整體資料流與主要交易分支請參考「QNC ERP 流程圖」。
