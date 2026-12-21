## PHẦN 1. CÂY THƯ MỤC WEB HUB (TÁCH 2 NHÁNH: BACKEND BFF & FRONTEND)

### 1.1. Cây chính – Web Hub Backend BFF `ptit-gomdon-web/backend/src/` (26 file)

```text
ptit-gomdon-web/backend/src/
├── server.js                                     # Điểm chạy HTTP server cổng :4000
├── app.js                                        # Khởi tạo Express, Helmet, CORS, Cookie, gắn 5 nhóm route, Single-Port SPA, Global Error
├── config/
│   └── db.js                                     # PostgreSQL Pool (max=10) kết nối gomdon_db
├── constants/
│   └── orderStatus.js                            # Hằng trạng thái: ACTIVE_STATUSES, STOCK_EXCLUDED_STATUSES, CANCELLABLE_STATUSES
├── middleware/
│   └── authMiddleware.js                         # [Giao tiếp Tuấn - Mục 11] JWT Cookie HttpOnly; SameSite=Strict, requireAuth (401), requireAdmin (403)
├── routes/                                       # Định tuyến 5 nhóm REST API (5 file)
│   ├── authRoutes.js                             # /api/auth/* (login, logout, session, me)
│   ├── adminRoutes.js                            # /api/admin/dlq/replay (proxy sang Middleware :8000)
│   ├── conversationRoutes.js                     # /api/conversations (danh sách hội thoại Cột 1)
│   ├── messageRoutes.js                          # /api/conversations/:id/messages (đọc & gửi tin Cột 2)
│   └── orderRoutes.js                            # /api/orders/* (14 route đơn hàng, Gold KPI, Catalog, Gom đợt, Hỏa tốc)
├── controllers/                                  # Xử lý nghiệp vụ API (9 file)
│   ├── authController.js                         # [Giao tiếp Tuấn - Mục 11] login (bcrypt + brute-force 429), logout, getMe, getSession
│   ├── conversationController.js                 # getConversations() (JOIN LATERAL tin cuối + đơn mới nhất)
│   ├── messageController.js                      # getMessages(), sendMessage(), dispatchChannelMessage(), sendSystemNotificationToCustomer()
│   └── orderController/                          # Tách 6 module chuyên biệt (Facade + Query + Analytics + Mutation + Batch)
│       ├── index.js                              # Facade gom export 14 hàm cho orderRoutes & test
│       ├── orderQueryBuilder.js                  # buildOrderSearchClause(), buildOrdersListQuery(), whitelist ORDER_SORT_COLUMNS
│       ├── orderQueryController.js               # queryLatestSilverOrder(), getDraftContext(), getDraftOrder(), getAllOrders(), getOrderDetail()
│       ├── orderAnalyticsController.js           # getCatalog() (tồn live 290 SKU), getGoldSummary() (3 Gold SQL Views)
│       ├── orderMutationController.js            # applyDraftConflict(), saveDraftOrder(), confirmOrder() (khóa tồn), cancelOrder()
│       └── orderBatchController.js               # expressPushOrder(), getPendingBatchSummary(), dispatchPendingBatch()
├── services/                                     # Dịch vụ dùng chung BFF (5 file)
│   ├── catalogService.js                         # Cache 290 SKU, resolveCanonicalItems() (ép giá), checkAndLockStockInTx() (khóa SKU tăng dần)
│   ├── customerPhoneSync.js                      # normalizeVnPhone(), syncCustomerPhoneInTx() (3 nhánh hợp nhất/sửa/tách hồ sơ SĐT)
│   ├── draftContextService.js                    # Proxy đọc/xóa/gỡ xung đột Redis draft_ctx sang Middleware :8000
│   ├── middlewareClient.js                       # getMiddlewareBaseUrl(), buildMiddlewareHeaders() (gắn X-Internal-API-Key)
│   └── redisRateLimit.js                         # [Giao tiếp Tuấn - Mục 11] Đếm rate-limit login trên Redis + fallback in-memory Map
├── utils/
│   └── maskPhone.js                              # [Giao tiếp Tuấn - Mục 11] maskPhone(), maskPhonesInText() (che SĐT 0905***222)
└── docs/
    └── bffOpenApiSpec.js                         # Đặc tả OpenAPI 3.0 phơi tại /api/openapi.json để gộp vào Swagger :8000/docs
```

> *(Ghi chú: 3 file kiểm thử trong `ptit-gomdon-web/backend/tests/` thuộc khâu kiểm thử của **Tuấn – Mục 14**).*

### 1.2. Cây phụ – Web Hub Frontend `ptit-gomdon-web/frontend/src/` (Gom theo 4 khối chính)

```text
ptit-gomdon-web/frontend/src/
├── [Khối B.1] Khởi tạo, Xác thực & Bố cục khung (6 file)
│   ├── main.tsx, App.tsx                         # Điểm mount React + AppGate chuyển Login / Chat / Orders
│   ├── providers/AuthProvider.tsx                # Quản lý phiên JWT Cookie (/api/auth/session, login, logout, isAdmin)
│   ├── pages/LoginPage.tsx                       # Màn hình đăng nhập (admin / staff)
│   └── layout/HubLayout.tsx, HubHeader.tsx       # Khung 2 tab (Hộp thư Chat | Đơn hàng gom), Drawer responsive, nút đăng xuất
├── [Khối B.2] Trang Hộp thư Chat 3 cột (15 file)
│   ├── pages/InboxPage.tsx                       # Ghép 3 cột: ConversationList | MessageThread | OrderPanel
│   ├── components/conversation-list/             # Cột 1: Danh sách hội thoại FB/Zalo, lọc kênh, preview tin cuối
│   ├── components/message-thread/                # Cột 2: Khung chat 2 chiều + huy hiệu tin nhắn đã bóc tách đơn
│   └── components/order-panel/                   # Cột 3: SlotContextView (4 ô tiến độ & chip conflict), OrderPanel/*, SkuCombobox/*
├── [Khối B.3] Trang Đơn hàng gom & Dashboard Gold (10 file)
│   ├── pages/OrdersPage.tsx                      # Ghép 4 thẻ KPI Gold + Thanh gom đợt + Lọc/Tìm + Bảng phân trang + Dialog chi tiết
│   └── components/orders-dashboard/              # useOrdersDashboard (polling 5s), GoldKpiCards, BatchControlBar, OrdersFilterBar, OrdersTable, OrdersPagination, OrderDetailDialog
└── [Khối B.4] Dữ liệu, Bộ nhớ đệm & UI dùng chung (17 file)
    ├── data/catalog.ts                           # Danh mục 34 tỉnh/TP & kiểu dữ liệu Catalog dự phòng
    ├── utils/realtimeCache.ts                    # Cache localStorage giúp chuyển tab/reload không bị nhấp nháy trống
    ├── lib/utils.ts, index.css                   # Tiện ích className (cn) & theme Tailwind CSS
    └── components/ui/ (13 component)             # Bộ shadcn/ui (button, card, dialog, input, select, table, tabs, badge, ChannelIcon...)
```

---

## PHẦN 2. TRA CỨU NHANH 5 GIÂY THEO LUỒNG WEB HUB

| Luồng trên Web Hub | Mở ngay file Backend BFF | Khối Frontend tương ứng |
|---|---|---|
| **Hộp thư 3 cột & Gửi tin 2 chiều FB/Zalo** | `conversationController.js`, `messageController.js` | **Khối B.2** (`InboxPage`, `ConversationList`, `MessageThread`) |
| **Đọc 4 ô tiến độ Redis & Xung đột SĐT/địa chỉ** | `orderQueryController.js`, `draftContextService.js`, `orderMutationController.js`, `customerPhoneSync.js` | **Khối B.2** (`SlotContextView`, `OrderPanel`) |
| **Chốt đơn, Ép giá Catalog & Khóa tồn chống Deadlock** | `orderMutationController.js`, `catalogService.js`, `orderStatus.js` | **Khối B.2** (`OrderPanel`, `SkuCombobox`, `OrderFooterActions`) |
| **Bảng đơn, Tìm kiếm substring VN, Sort whitelist & Phân trang** | `orderQueryBuilder.js`, `orderQueryController.js`, `maskPhone.js` | **Khối B.3** (`OrdersFilterBar`, `OrdersTable`, `OrdersPagination`, `OrderDetailDialog`) |
| **4 Thẻ KPI tầng Gold & Gom đợt Cut-off / Đẩy Hỏa tốc** | `orderAnalyticsController.js`, `orderBatchController.js`, `middlewareClient.js` | **Khối B.3** (`GoldKpiCards`, `BatchControlBar`, `useOrdersDashboard`) |
| **Đăng nhập JWT Cookie, RBAC `staff`/`admin` & Replay DLQ** | `authController.js`, `authMiddleware.js`, `redisRateLimit.js`, `adminRoutes.js` *(chuyển mic Tuấn/Tùng)* | **Khối B.1** (`AuthProvider`, `LoginPage`, `HubHeader`) |

---

## PHẦN 3. CHI TIẾT TỪNG FILE BACKEND BFF (LIỆT KÊ HÀM) & CÁC KHỐI CHÍNH FRONTEND

---

### MỤC LỚN A. WEB HUB BACKEND BFF `ptit-gomdon-web/backend/src/` (26 FILE – CHI TIẾT TỪNG HÀM)

> *Gốc đường dẫn hiển thị trong Mục A là `ptit-gomdon-web/backend/src/` (viết gọn thành `./...`), bấm vào link mở thẳng đúng file trong VS Code.*

#### A.1. Khởi chạy, Express App, DB Pool & Hằng số

##### 1. [`./server.js`](../ptit-gomdon-web/backend/src/server.js)
- Khởi chạy `app.listen(PORT=4000, HOST='0.0.0.0')` (L1-L12).

##### 2. [`./app.js`](../ptit-gomdon-web/backend/src/app.js)
- Cấu hình Express chuẩn bảo mật & tích hợp:
  - `app.set('trust proxy', 1)` + `helmet({ contentSecurityPolicy: false })` + `cors({ credentials: true })` (tự mở thêm `localhost:8000` ở dev cho Swagger hợp nhất) + `cookieParser()` + `express.json({ limit: '1mb' })` (L20-L44).
  - Route công khai: `GET /api/health`, `GET /api/openapi.json` (trả `bffOpenApiSpec`), `GET /api-docs` (redirect sang `:8000/docs`) (L47-L59).
  - Gắn 5 nhóm route với 2 lớp khóa: `/api/auth`, `/api/admin` (`requireAuth + requireAdmin`), `/api/conversations` (`requireAuth`), `/api/orders` (`requireAuth`) (L62-L70).
  - **Single-Port Bundle** khi `NODE_ENV=production` (L78-L90): phục vụ trực tiếp bản build `frontend/dist/index.html` trên cùng 1 cổng.
  - Global Error Handler (L97-L105): che SĐT bằng `maskPhonesInText()` và ẩn chi tiết lỗi ở `production`.

##### 3. [`./config/db.js`](../ptit-gomdon-web/backend/src/config/db.js)
- Khởi tạo singleton `pg.Pool` (`max: 10`, `idleTimeoutMillis: 30000`, `connectionTimeoutMillis: 2000`) kết nối `gomdon_db`.

##### 4. [`./constants/orderStatus.js`](../ptit-gomdon-web/backend/src/constants/orderStatus.js)
- Khai báo tập trạng thái dùng chung và hàm `toSqlInList(statuses)`:
  - `ACTIVE_STATUSES`: `'draft'`, `'processing'`, `'dispatching'`, `'pushed_to_vietship'`, `'packed'`, `'shipping'`, `'delivered'`.
  - `STOCK_EXCLUDED_STATUSES`: `'draft'`, `'cancelled'`, `'returned'` (đồng bộ 100% với Middleware `inventory_service.py`).
  - `CANCELLABLE_STATUSES`: `'draft'`, `'processing'`.

##### 5. [`./middleware/authMiddleware.js`](../ptit-gomdon-web/backend/src/middleware/authMiddleware.js) *(Giao tiếp Tuấn – Mục 11)*
- **6 hàm:**
  - `getJwtSecret()` (L5-L11): Đọc `JWT_SECRET` từ `.env`.
  - `signAuthToken(user)` (L13-L23): Ký JWT chứa `{ sub, role, display_name }` hạn `12h`.
  - `getAuthCookieOptions()` (L25-L33): Cấu hình Cookie `gomdon_token` với `httpOnly: true`, `sameSite: 'strict'`, `maxAge: 12h`.
  - `decodeAuthCookie(req)` (L36-L49): Giải mã nhẹ trả `null` nếu hết hạn/chưa đăng nhập.
  - `requireAuth(req, res, next)` (L52-L59): Tầng 1 chặn `401`.
  - `requireAdmin(req, res, next)` (L62-L73): Tầng 2 chặn `403` nếu `role !== 'admin'`.

---

#### A.2. Định tuyến REST API (`./routes/` – 5 file)

##### 6. [`./routes/authRoutes.js`](../ptit-gomdon-web/backend/src/routes/authRoutes.js)
- `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/session`, `GET /api/auth/me` (`requireAuth`).

##### 7. [`./routes/adminRoutes.js`](../ptit-gomdon-web/backend/src/routes/adminRoutes.js)
- `POST /api/admin/dlq/replay` (đã bọc `requireAuth + requireAdmin` ở `app.js`): proxy `POST` sang `:8000/admin/dlq/replay` kèm `X-Internal-API-Key`.

##### 8. [`./routes/conversationRoutes.js`](../ptit-gomdon-web/backend/src/routes/conversationRoutes.js)
- `GET /api/conversations` -> `getConversations`.

##### 9. [`./routes/messageRoutes.js`](../ptit-gomdon-web/backend/src/routes/messageRoutes.js)
- `GET /api/conversations/:id/messages` -> `getMessages`.
- `POST /api/conversations/:id/messages` -> `sendMessage`.

##### 10. [`./routes/orderRoutes.js`](../ptit-gomdon-web/backend/src/routes/orderRoutes.js) *(14 route)*
- Truy vấn & KPI: `GET /` (`getAllOrders`), `GET /gold-summary` (`getGoldSummary`), `GET /catalog` (`getCatalog`), `GET /batch/summary` (`getPendingBatchSummary`), `GET /draft-context` (`getDraftContext`), `GET /draft/:customerId` (`getDraftOrder`), `GET /:orderId` (`getOrderDetail`).
- Thao tác đơn (`staff` & `admin`): `POST /:orderId/apply-conflict`, `PUT /:orderId/draft`, `POST /:orderId/confirm`, `POST /:orderId/cancel`.
- Thao tác quản trị (`requireAdmin` – chỉ `admin`): `POST /batch/dispatch`, `POST /:orderId/express-push` (alias `/:orderId/push-vietship`).

---

#### A.3. Controllers Xác thực, Hội thoại & Tin nhắn (`./controllers/`)

##### 11. [`./controllers/authController.js`](../ptit-gomdon-web/backend/src/controllers/authController.js) *(Giao tiếp Tuấn – Mục 11)*
- **6 hàm:**
  - `loadConfiguredAccounts()` (L16-L30): Đọc `ADMIN_USER`/`ADMIN_PASS_HASH` và `STAFF_USER`/`STAFF_PASS_HASH` từ `.env`.
  - `getClientIp(req)` (L32-L34): Chuẩn hóa IP client.
  - `login(req, res, next)` (L37-L84): Kiểm tra brute-force Redis (`5 lần/60s -> 429`), so sánh `bcrypt.compare` kèm `DUMMY_BCRYPT_HASH` chống dò tài khoản, cấp Cookie JWT `HttpOnly`.
  - `logout(_req, res)` (L87-L91): Xóa Cookie `gomdon_token`.
  - `getMe(req, res)` (L94-L96): Trả `req.user` (`401` nếu chưa login).
  - `getSession(req, res)` (L99-L102): Luôn trả `200` kèm `authenticated: boolean` để trình duyệt không báo lỗi đỏ 401 khi mới mở trang.

##### 12. [`./controllers/conversationController.js`](../ptit-gomdon-web/backend/src/controllers/conversationController.js)
- **1 hàm:** `getConversations(req, res)` (L5-L74): Truy vấn tối đa 50 hội thoại gần nhất bằng 2 mệnh đề `LEFT JOIN LATERAL` để lấy đồng thời **tin nhắn mới nhất** (xuyên suốt lịch sử cùng `channel + channel_conversation_id`) và **đơn hàng mới nhất** (ưu tiên `draft` lên đầu), kèm link mở nhanh `chat.zalo.me` / `business.facebook.com`.

##### 13. [`./controllers/messageController.js`](../ptit-gomdon-web/backend/src/controllers/messageController.js)
- **4 hàm:**
  - `dispatchChannelMessage(channel, recipientId, text)` (L4-L53): Gửi tin ra ngoài tới Facebook Graph API `v20.0/me/messages` hoặc Zalo Bridge `POST :5000/zalo/send` (timeout `4s`).
  - `sendSystemNotificationToCustomer(customerId, channel, content, dedupKey)` (L56-L97): Lưu tin `sender_type='shop'` chống trùng `external_message_id` rồi bắn ra kênh ngoài.
  - `getMessages(req, res)` (L100-L124): Lấy toàn bộ tin nhắn theo thứ tự thời gian của hội thoại (gộp cả các bản ghi cùng `channel + channel_conversation_id`).
  - `sendMessage(req, res)` (L127-L161): Lưu tin nhân viên (`sender_type='shop'`) vào bảng `messages` **trước**, sau đó gọi `dispatchChannelMessage()` gửi ra FB/Zalo.

---

#### A.4. Controllers Đơn hàng (`./controllers/orderController/` – 6 file)

##### 14. [`./controllers/orderController/index.js`](../ptit-gomdon-web/backend/src/controllers/orderController/index.js)
- Facade gom export toàn bộ 14 controller cho `orderRoutes.js` và các bộ test Node.js.

##### 15. [`./controllers/orderController/orderQueryBuilder.js`](../ptit-gomdon-web/backend/src/controllers/orderController/orderQueryBuilder.js)
- **2 hàm + 1 whitelist:**
  - `ORDER_SORT_COLUMNS` (L3-L11): Whitelist 7 cột hợp lệ (`created_at`, `updated_at`, `order_code`, `source_channel`, `shipping_name`, `total_amount`, `status`) chặn **SQL Injection**.
  - `buildOrderSearchClause(searchBy, p)` (L14-L42): Dựng `ILIKE` tham số hóa theo 6 nhóm (`order_code`, `customer`, `tracking`, `sku`, `date` chuyển múi giờ `Asia/Ho_Chi_Minh`, `total`, hoặc `all`).
  - `buildOrdersListQuery(query)` (L45-L81): Chuẩn hóa `channel`, `status`, `q`, `searchBy`, `sortBy` (fallback `created_at`), `sortDir`, `page`, `limit` (`1..100`) và sinh `whereClause` + `queryParams`.

##### 16. [`./controllers/orderController/orderQueryController.js`](../ptit-gomdon-web/backend/src/controllers/orderController/orderQueryController.js)
- **5 hàm:**
  - `queryLatestSilverOrder(customerId, channel)` (L8-L39): Lấy 1 đơn Silver mới nhất kèm `json_agg(order_items)` ưu tiên `draft -> processing/dispatching -> đã đẩy`.
  - `getDraftContext(req, res)` (L42-L55): Chạy song song `Promise.all` đọc đơn Silver + phiên nháp Redis `fetchDraftContext()` cho Cột 3 ngay cả khi chưa có `customerId`.
  - `getDraftOrder(req, res)` (L58-L70): Tương tự `getDraftContext` theo `params.customerId`.
  - `getAllOrders(req, res)` (L73-L128): Dùng `COUNT(*) OVER()::int` lấy tổng số dòng + dữ liệu phân trang trong **1 truy vấn SQL**, sau đó **che SĐT** bằng `maskPhone()` trước khi trả về.
  - `getOrderDetail(req, res)` (L131-L158): Trả chi tiết 1 đơn kèm **SĐT đầy đủ** cho nhân viên đã đăng nhập xem trong hộp thoại chi tiết.

##### 17. [`./controllers/orderController/orderAnalyticsController.js`](../ptit-gomdon-web/backend/src/controllers/orderController/orderAnalyticsController.js)
- **2 hàm:**
  - `getCatalog(_req, res)` (L46-L99): Tải 290 SKU từ Middleware `:8000/inbound/landing-page/catalog`, truy vấn SQL tính thêm `sold_qty` (đơn đã giữ tồn) và `reserved_qty` (đơn `draft`), trả `available_stock` live cho `SkuCombobox`.
  - `getGoldSummary(_req, res)` (L102-L173): Chạy song song `Promise.all` truy vấn **3 Gold SQL Views** (`v_orders_by_channel`, `v_chat_conversion_rate`, `v_sync_audit_summary`) + `COUNT(customers)`; nếu thiếu View (`code === '42P01'`) tự chạy `GOLD_VIEWS_SQL` khởi tạo lại rồi trả 4 thẻ KPI.

##### 18. [`./controllers/orderController/orderMutationController.js`](../ptit-gomdon-web/backend/src/controllers/orderController/orderMutationController.js)
- **5 hàm:**
  - `replaceOrderItemsInTx(client, orderId, canonicalItems, fallbackTotal)` (L9-L21): Xóa/ghi lại `order_items` và cập nhật lại `orders.total_amount` từ `SUM(quantity * price)` trong cùng transaction.
  - `applyDraftConflict(req, res)` (L24-L82): Áp dụng 1-click hoặc bỏ qua cảnh báo xung đột `phone`/`address`; nếu áp dụng `phone` gọi `syncCustomerPhoneInTx()` hợp nhất hồ sơ, sau đó gỡ xung đột trên Redis.
  - `saveDraftOrder(req, res)` (L85-L149): Lưu sửa đơn nháp (`status='draft'`), đồng bộ SĐT/địa chỉ về `customers`, chuẩn hóa giá Catalog và xóa cache Redis cũ.
  - `confirmOrder(req, res)` (L152-L246): **Luồng Chốt đơn quan trọng nhất BFF** – mở `BEGIN..COMMIT`, khóa `WHERE status='draft'` (chống bấm đúp -> `409`), kiểm tra đủ SĐT/địa chỉ/tỉnh (`400`), đồng bộ SĐT, ép giá Catalog (`resolveCanonicalItems`), **khóa SKU tăng dần chống Deadlock (`checkAndLockStockInTx`, hết hàng `ROLLBACK` -> `409 INSUFFICIENT_STOCK`)**, chuyển sang `'processing'` chờ gom đợt và xóa `draft_ctx` trên Redis.
  - `cancelOrder(req, res)` (L249-L273): Hủy đơn ở `'draft'` hoặc `'processing'` (`status='cancelled'` -> tự động nhả tồn kho), chặn `409` nếu đã bàn giao VietShip.

##### 19. [`./controllers/orderController/orderBatchController.js`](../ptit-gomdon-web/backend/src/controllers/orderController/orderBatchController.js)
- **3 hàm (proxy kèm `X-Internal-API-Key` sang Middleware `:8000`):**
  - `expressPushOrder(req, res)` (L5-L53): Gọi `POST /internal/orders/:code/express-push`, trả `409` nếu đụng đợt gom đang khóa `dispatching`.
  - `getPendingBatchSummary(_req, res)` (L56-L66): Gọi `GET /internal/batches/pending-summary`.
  - `dispatchPendingBatch(req, res)` (L69-L81): Gọi `POST /internal/batches/dispatch` (chỉ `admin`).

---

#### A.5. Services, Tiện ích & OpenAPI (`./services/`, `./utils/`, `./docs/`)

##### 20. [`./services/catalogService.js`](../ptit-gomdon-web/backend/src/services/catalogService.js) *(Mục 6 – File song hành khóa Deadlock với `inventory_service.py`)*
- **4 hàm:**
  - `setCatalogCacheForTest(mapOrNull)` (L8-L16): Nạp catalog giả lập cho unit test.
  - `getCanonicalCatalogMap()` (L19-L49): Tải và cache 290 SKU chuẩn từ Middleware trong `60s`.
  - `resolveCanonicalItems(rawItems)` (L52-L66): Chuẩn hóa SKU và **ép `price` chuẩn theo Catalog** (chống giả mạo giá từ FE).
  - `checkAndLockStockInTx(client, items, excludeOrderId)` (L69-L122): Sắp xếp `sortedSkus` tăng dần -> gọi `SELECT pg_advisory_xact_lock(hashtext($1))` từng mã -> trừ tổng đơn `NOT IN ('draft','cancelled','returned')` -> trả `{ ok, shortages }`.

##### 21. [`./services/customerPhoneSync.js`](../ptit-gomdon-web/backend/src/services/customerPhoneSync.js) *(Mục 5 – Hợp nhất hồ sơ SĐT)*
- **2 hàm:**
  - `normalizeVnPhone(raw)` (L2-L6): Đưa `+84`/`84`/`0` về 10 chữ số.
  - `syncCustomerPhoneInTx(client, opts)` (L9-L156): Xử lý trọn vẹn **3 trường hợp đổi SĐT trong 1 transaction**: (TH1) SĐT mới trùng khách cũ -> gộp đơn/hội thoại/`customer_identities`, tự hủy `draft` song song và xóa hồ sơ gõ nhầm rỗng; (TH2) SĐT mới chưa tồn tại & hồ sơ cũ chưa có lịch sử chốt -> `UPDATE` thẳng `customers.phone`; (TH3) Hồ sơ cũ đã có lịch sử đơn thật -> tạo dòng `customers` mới bảo toàn lịch sử.

##### 22. [`./services/draftContextService.js`](../ptit-gomdon-web/backend/src/services/draftContextService.js)
- **4 hàm (best-effort, timeout `1,5s`, không làm sập BFF nếu Middleware/Redis bận):**
  - `fetchDraftContext(channel, senderId)` (L4-L17)
  - `clearDraftContext(channel, senderId)` (L20-L32)
  - `resolveDraftConflict(channel, senderId, field, applyValue)` (L35-L49)
  - `clearDraftContextForOrder(pool, channel, customerId, explicitSenderId)` (L52-L71): Tự tra `channel_conversation_id` từ bảng `conversations` rồi xóa key Redis.

##### 23. [`./services/middlewareClient.js`](../ptit-gomdon-web/backend/src/services/middlewareClient.js)
- **2 hàm:** `getMiddlewareBaseUrl()` và `buildMiddlewareHeaders(extra)` (tự gắn khóa bí mật `X-Internal-API-Key` chỉ tồn tại phía server BFF).

##### 24. [`./services/redisRateLimit.js`](../ptit-gomdon-web/backend/src/services/redisRateLimit.js) *(Giao tiếp Tuấn – Mục 11)*
- **6 hàm:** `getRedisClient()`, `getMemEntry(key)`, `getRateLimitCount(scope, id)`, `incrementRateLimit(scope, id, windowSec)`, `clearRateLimit(scope, id)`, `closeRedisClient()` – đếm brute-force đăng nhập trên Redis và tự fallback sang `memoryStore` Map nếu Redis tạm tắt.

##### 25. [`./utils/maskPhone.js`](../ptit-gomdon-web/backend/src/utils/maskPhone.js) *(Giao tiếp Tuấn – Mục 11)*
- **2 hàm:** `maskPhone(phone)` (`0905111222` -> `0905***222`) và `maskPhonesInText(text)` (dùng cho Global Error Handler & log server).

##### 26. [`./docs/bffOpenApiSpec.js`](../ptit-gomdon-web/backend/src/docs/bffOpenApiSpec.js)
- Xuất đối tượng `bffOpenApiSpec` (OpenAPI 3.0.3, nhóm 7 -> 11) được `app.js` trả ở `GET /api/openapi.json` để Middleware hợp nhất vào `:8000/docs`.

---

### MỤC LỚN B. WEB HUB FRONTEND `ptit-gomdon-web/frontend/src/` (THEO 4 KHỐI CHÍNH)

> *Gốc đường dẫn hiển thị trong Mục B là `ptit-gomdon-web/frontend/src/` (viết gọn thành `./...`).*

#### Khối B.1. Khởi tạo, Xác thực & Bố cục khung (`6 file`)
- **Thành phần:** [`./main.tsx`](../ptit-gomdon-web/frontend/src/main.tsx), [`./App.tsx`](../ptit-gomdon-web/frontend/src/App.tsx), [`./providers/AuthProvider.tsx`](../ptit-gomdon-web/frontend/src/providers/AuthProvider.tsx), [`./pages/LoginPage.tsx`](../ptit-gomdon-web/frontend/src/pages/LoginPage.tsx), [`./layout/HubLayout.tsx`](../ptit-gomdon-web/frontend/src/layout/HubLayout.tsx), [`./layout/HubHeader.tsx`](../ptit-gomdon-web/frontend/src/layout/HubHeader.tsx).
- **Chức năng chính:**
  - `AuthProvider` gọi `GET /api/auth/session` (`credentials: 'same-origin'`) khi tải trang -> giữ `user`, `isAdmin`, `login()`, `logout()`.
  - `AppGate` trong `App.tsx`: chưa đăng nhập hiện `LoginPage`; đã đăng nhập hiện `HubLayout` với 2 tab chuyển đổi không reload (`Hộp thư Chat` | `Đơn hàng gom`), gắn huy hiệu vai trò (`ADMIN` / `STAFF`) và quản lý đóng/mở 2 ngăn kéo trái–phải trên màn hình nhỏ (`useHubDrawer`).

#### Khối B.2. Trang Hộp thư Chat đa kênh 3 cột ([`./pages/InboxPage.tsx`](../ptit-gomdon-web/frontend/src/pages/InboxPage.tsx) + `14 file`)
- **Cột 1 – Danh sách hội thoại ([`./components/conversation-list/ConversationList/index.tsx`](../ptit-gomdon-web/frontend/src/components/conversation-list/ConversationList/index.tsx)):**
  - Polling `GET /api/conversations`, lọc nhanh Facebook / Zalo, hiển thị avatar, tin nhắn cuối và trạng thái đơn gắn kèm (`ConversationRow.tsx`).
- **Cột 2 – Khung hội thoại 2 chiều ([`./components/message-thread/MessageThread/index.tsx`](../ptit-gomdon-web/frontend/src/components/message-thread/MessageThread/index.tsx)):**
  - Polling `GET /api/conversations/:id/messages`, gửi tin nhắn nhân viên qua `POST /api/conversations/:id/messages`, gắn cờ trực quan các tin nhắn có `has_extracted_order = true` (`MessageBubble.tsx`).
- **Cột 3 – Phiếu đơn nháp & Kiểm tồn live ([`./components/order-panel/OrderPanel/index.tsx`](../ptit-gomdon-web/frontend/src/components/order-panel/OrderPanel/index.tsx)):**
  - `useOrderPanel.ts`: gọi `GET /api/orders/draft-context` + `GET /api/orders/catalog`, quản lý form giao nhận và gọi `apply-conflict`, `PUT draft`, `POST confirm`, `POST cancel`, `POST express-push`.
  - [`./components/order-panel/SlotContextView.tsx`](../ptit-gomdon-web/frontend/src/components/order-panel/SlotContextView.tsx): hiển thị **4 ô tiến độ** (`SĐT · Địa chỉ · Sản phẩm · Size`), danh sách `inquired_items` gợi ý mờ và **khung cảnh báo xung đột kèm nút 1-click `[Áp dụng]` / `[Bỏ qua]`**.
  - `OrderShippingForm.tsx`, `OrderItemsCard.tsx`, [`./components/order-panel/SkuCombobox/index.tsx`](../ptit-gomdon-web/frontend/src/components/order-panel/SkuCombobox/index.tsx) (tìm nhanh 290 SKU kèm tồn khả dụng live) và `OrderFooterActions.tsx` (ẩn nút Hỏa tốc với `staff`, bắt lỗi `409 INSUFFICIENT_STOCK` hiển thị rõ mã áo thiếu).

#### Khối B.3. Trang Đơn hàng gom & Dashboard tầng Gold ([`./pages/OrdersPage.tsx`](../ptit-gomdon-web/frontend/src/pages/OrdersPage.tsx) + `9 file`)
- **Hook điều phối trung tâm ([`./components/orders-dashboard/useOrdersDashboard.ts`](../ptit-gomdon-web/frontend/src/components/orders-dashboard/useOrdersDashboard.ts)):**
  - Tự động **Polling 5 giây** gọi đồng bộ `GET /api/orders`, `GET /api/orders/gold-summary`, `GET /api/orders/batch/summary`; quản lý bộ đếm ngược giây Cut-off, phân trang, sắp xếp cột và thao tác Admin (`handleDispatchBatch`, `handleExpressPush`).
- **6 khối hiển thị trên Dashboard:**
  1. [`./components/orders-dashboard/GoldKpiCards.tsx`](../ptit-gomdon-web/frontend/src/components/orders-dashboard/GoldKpiCards.tsx): 4 thẻ KPI đọc thẳng từ 3 Gold SQL Views (*Tổng đơn & Doanh thu*, *Đồng bộ VietShip*, *Tỷ lệ chuyển đổi chat*, *Phân bổ 5 kênh – click để lọc nhanh*).
  2. [`./components/orders-dashboard/BatchControlBar.tsx`](../ptit-gomdon-web/frontend/src/components/orders-dashboard/BatchControlBar.tsx): Mốc Cut-off (`11:30 / 16:30 / 21:00`), đếm ngược, số kiện dự kiến tiết kiệm, **dải cảnh báo màu vàng khi cùng khách nhưng khác địa chỉ**, và nút **`Gom & Đẩy đợt ngay`** (chỉ hiện/kích hoạt khi `isAdmin`).
  3. [`./components/orders-dashboard/OrdersFilterBar.tsx`](../ptit-gomdon-web/frontend/src/components/orders-dashboard/OrdersFilterBar.tsx): Lọc 5 kênh, lọc trạng thái, chọn nhóm tìm kiếm (`Tất cả`, `Mã đơn`, `Khách/SĐT`, `Vận đơn`, `SKU`, `Ngày/giờ`, `Tổng COD`) và ô tìm substring.
  4. [`./components/orders-dashboard/OrdersTable.tsx`](../ptit-gomdon-web/frontend/src/components/orders-dashboard/OrdersTable.tsx) + `OrdersTableRow.tsx`: Bảng đơn hỗ trợ bấm tiêu đề cột để sort server-side, hiện SĐT đã che (`0912***678`), huy hiệu `Gộp X đơn` cho kiện gộp chung mã vận đơn, và nút `Đẩy hỏa tốc` cho Admin.
  5. [`./components/orders-dashboard/OrdersPagination.tsx`](../ptit-gomdon-web/frontend/src/components/orders-dashboard/OrdersPagination.tsx): Chọn số dòng/trang (`10 / 20 / 50`) và chuyển trang.
  6. [`./components/orders-dashboard/OrderDetailDialog.tsx`](../ptit-gomdon-web/frontend/src/components/orders-dashboard/OrderDetailDialog.tsx): Gọi `GET /api/orders/:id` hiện **SĐT đầy đủ**, chi tiết món và nút sao chép mã vận đơn VietShip.

#### Khối B.4. Dữ liệu, Bộ nhớ đệm & Thư viện UI dùng chung (`17 file`)
- [`./data/catalog.ts`](../ptit-gomdon-web/frontend/src/data/catalog.ts): Danh mục 34 tỉnh/TP cho dropdown địa chỉ giao nhận.
- [`./utils/realtimeCache.ts`](../ptit-gomdon-web/frontend/src/utils/realtimeCache.ts): Lưu tạm `conversations`, `messages`, `order`, `catalog` vào `localStorage` để giao diện hiển thị tức thì khi chuyển tab trước khi polling mới trả về.
- [`./lib/utils.ts`](../ptit-gomdon-web/frontend/src/lib/utils.ts), [`./index.css`](../ptit-gomdon-web/frontend/src/index.css) và 13 component dùng chung trong `components/ui/` (gồm cả [`./components/ui/ChannelIcon.tsx`](../ptit-gomdon-web/frontend/src/components/ui/ChannelIcon.tsx) vẽ biểu tượng 5 kênh bán hàng).

---

## PHẦN 4. 4 ĐƯỜNG CHẠY XUYÊN SUỐT `FE <-> BFF <-> DB/MIDDLEWARE` & RANH GIỚI CHUYỂN MIC

### 4.1. 4 đường chạy cốt lõi của Web Hub
1. **Chat 2 chiều FB/Zalo:** `MessageThread` -> `POST /api/conversations/:id/messages` -> `messageController.sendMessage()` -> ghi bảng `messages (sender_type='shop')` -> `dispatchChannelMessage()` -> Facebook Graph API / Zalo Bridge `:5000/zalo/send`.
2. **Xử lý xung đột & Chốt đơn giữ tồn:** `SlotContextView` / `OrderPanel` -> `POST /api/orders/:id/apply-conflict` hoặc `/confirm` -> `orderMutationController` -> `syncCustomerPhoneInTx()` + `catalogService.resolveCanonicalItems()` + `checkAndLockStockInTx()` (`pg_advisory_xact_lock` theo `sortedSkus`) -> `status='processing'` -> `draftContextService.clearDraftContextForOrder()` xóa Redis.
3. **Gom đợt Cut-off / Đẩy Hỏa tốc:** `BatchControlBar` / `OrdersTableRow` (Admin) -> `POST /api/orders/batch/dispatch` hoặc `/:id/express-push` (`requireAdmin`) -> `orderBatchController` -> `middlewareClient` gắn `X-Internal-API-Key` -> Middleware `:8000/internal/...` -> VietShip `:8001` -> hàng đợi FIFO nhắn mã vận đơn.
4. **Lọc/Tìm kiếm/Phân trang & KPI Gold:** `useOrdersDashboard` (polling 5s) -> `GET /api/orders` (`orderQueryBuilder` + `COUNT(*) OVER()` + `maskPhone`) & `GET /api/orders/gold-summary` (`orderAnalyticsController` đọc 3 Gold SQL Views) -> `OrdersTable` + `GoldKpiCards`.

### 4.2. Ranh giới chuyển mic trên tầng Web Hub sang Tuấn (`Mục 11 & 14`)
- Khi thầy hỏi xoáy về **thuật toán `bcrypt` + `DUMMY_BCRYPT_HASH`, cờ Cookie `HttpOnly; SameSite=Strict`, chống brute-force `429` (`redisRateLimit.js`), `requireAdmin 403`**, hoặc yêu cầu **chạy 3 bộ kiểm thử Node.js `22/22 PASS` (`backend/tests/*.js`)**:
  -> Chuyển mic sang **Lê Đình Tuấn** trình bày và chạy kiểm thử trực tiếp!
