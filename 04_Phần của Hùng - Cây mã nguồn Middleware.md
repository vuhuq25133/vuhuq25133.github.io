# PHẦN CỦA VŨ MẠNH HÙNG (B22DCCN372) – CÂY MÃ NGUỒN & CHI TIẾT TỪNG FILE (MIDDLEWARE + ZALO BRIDGE)

> **Phạm vi tài liệu:** Toàn bộ **48 file mã nguồn** thuộc **Mục `1, 2, 3, 5, 6, 7, 10` và phần hạ tầng Middleware của Mục `12.3`** trong `ptit-gomdon-middleware/` (theo phân công chính thức tại [05_Bản đồ hệ thống, mã nguồn và chia việc.md](<./05_Bản đồ hệ thống, mã nguồn và chia việc.md>)).
> - **Phần Web Hub (`ptit-gomdon-web/` – Mục 12.1 & 12.2)** đã tách riêng tại [04_2_Phần của Hùng - Cây mã nguồn Web Hub.md](<./04_2_Phần của Hùng - Cây mã nguồn Web Hub.md>).
> - **Không liệt kê phần của Tùng (`Mục 4, 8, 9`) và Tuấn (`Mục 11, 13, 14`)**, chỉ ghi ranh giới chuyển mic ở Phần 4.
> - **100% link tương đối** (giữ gọn tên hiển thị `./...` theo từng thư mục gốc để đọc và mở cực nhanh).

---

## PHẦN 1. CÂY THƯ MỤC ĐẦY ĐỦ 48 FILE PHẦN CỦA HÙNG (TÁCH 2 NHÁNH RÕ RÀNG)

### 1.1. Cây chính – Lõi ứng dụng `ptit-gomdon-middleware/middleware/app/` (37 file)

```text
ptit-gomdon-middleware/middleware/app/
├── main.py                                       # [Mục 1, 10, 12] Khởi tạo FastAPI, lifespan (DB/Catalog/MQ), /health (SELECT 1), /static
├── core/                                         # Cấu hình & Hạ tầng lõi dùng chung (5 file)
│   ├── config.py                                 # [Chung] Nạp .env: DB/Redis/MQ, BATCH_CHANNELS, Cut-off (11:30/16:30/21:00), Pacing 0.25s
│   ├── database.py                               # [Mục 10] ThreadedConnectionPool (2-20), db_transaction(advisory_lock_key), ensure_schema_and_catalog()
│   ├── catalog.py                                # [Mục 1, 5, 6] 58 mẫu x 5 size = 290 SKU, tồn khởi tạo deterministic, get_catalog_summary()
│   ├── redis_client.py                           # [Mục 1, 5] Redis client timeout 1s, check_and_set_dedup() 30s (giao tiếp Tuấn: check_rate_limit)
│   └── openapi_builder.py                        # [Mục 12] Hợp nhất OpenAPI Middleware (:8000) + Web BFF (:4000) thành 11 nhóm tại :8000/docs
├── api/                                          # Cổng tiếp nhận Webhook & API nội bộ (5 file)
│   ├── inbound.py                                # [Chung] Router tổng /inbound gom 6 cổng tiếp nhận
│   ├── landing_page.py                           # [Mục 1] GET /inbound/landing-page/catalog (tồn live) & POST /inbound/landing-page
│   ├── facebook.py                               # [Mục 2] GET (Hub Challenge) & POST /inbound/facebook/webhook (lọc is_echo, Bronze FB_{mid})
│   ├── zalo.py                                   # [Mục 3] POST /inbound/zalo/webhook (chặn is_self/oa_send, Bridge & OA, Bronze ZL_{id})
│   └── internal.py                               # [Mục 5, 7] /internal/batches/*, /internal/orders/*/express-push, /internal/draft-context/*
├── schemas/                                      # Pydantic Schemas đầu vào (3 file)
│   ├── order.py                                  # [Mục 1] LandingPageOrderIn, CheckoutItemIn, validate 10 số VN, InboundResponse
│   ├── facebook.py                               # [Mục 2] FacebookWebhookPayload (messaging + standby, is_echo)
│   └── zalo.py                                   # [Mục 3] ZaloWebhookPayload (định dạng phẳng zca-js + lồng Zalo OA)
├── services/                                     # Tầng dịch vụ nghiệp vụ lõi (18 file)
│   ├── bronze_service.py                         # [Mục 10] save_to_bronze() (ON CONFLICT DO NOTHING) & update_bronze_status()
│   ├── facebook_service.py                       # [Mục 2] fetch_facebook_user_profile() (Profile API -> /me/conversations -> Mock)
│   ├── inventory_service.py                      # [Mục 6] Công thức tồn động, pg_advisory_xact_lock(sorted_skus), save_landing_order_with_stock_guard()
│   ├── notification_service.py                   # [Mục 7] build_tracking_message(), find_target_conversation(), gửi FB/Zalo chống trùng, đẩy FIFO
│   ├── chat_extractor/                           # [Mục 5] Bộ bóc tách tiếng Việt Regex Delta (0,41 ms/tin)
│   │   ├── __init__.py                           # extract_message_delta() + _detect_delta_intent() (6 ý định)
│   │   ├── constants.py                          # 34 tỉnh/TP (PROVINCES), regex SĐT/địa chỉ, luật inquiry/cancel/add/modify
│   │   ├── contact_parser.py                     # extract_phone(), extract_city(), extract_address() (cắt trùng tên tỉnh cuối)
│   │   └── item_parser.py                        # extract_items() (290 SKU, 2XL->XXL), bắt size rời & SL rời
│   ├── draft_context_service/                    # [Mục 5] Ngữ cảnh đa lượt Stateful Slot-Filling trên Redis (TTL 24h)
│   │   ├── __init__.py                           # Export API draft_context_service
│   │   ├── storage.py                            # draft_ctx:{channel}:{sender_id}, 4 ô tiến độ, load/save/clear/resolve_conflict, seed Silver
│   │   └── merger.py                             # merge_delta_into_context() (4 luật gộp, đẩy mâu thuẫn vào conflicts), materialize_items_for_silver()
│   ├── batch_dispatcher/                         # [Mục 7] Gom đợt Cut-off, Gộp kiện xuyên kênh & Đẩy Hỏa tốc
│   │   ├── __init__.py                           # Export API batch_dispatcher
│   │   ├── grouping.py                           # normalize_address_key(), get_next_cutoff_info(), build_consolidation_parcels()
│   │   └── dispatch.py                           # get_pending_batch_summary(), dispatch_pending_batch() (SKIP LOCKED -> dispatching), express_push_order()
│   └── silver_service/                           # [Mục 10] Chuẩn hóa & lưu trữ tầng Silver PostgreSQL
│       ├── __init__.py                           # Export các hàm tầng Silver
│       ├── customers.py                          # get_or_create_customer() (Dedup SĐT), link_customer_identity(), get_last_closed_order_time()
│       ├── orders.py                             # create_silver_order(), update_silver_draft_order(), _prepare_order_item(), _recalculate_order_total()
│       └── conversations.py                      # get_or_create_conversation(), save_chat_message() (chống trùng external_message_id), get_recent_customer_messages()
└── workers/                                      # Lập lịch tự động & Worker Handlers (5 file)
    ├── batch_scheduler.py                        # [Mục 7] Lịch tự động 11:30/16:30/21:00 + pg_try_advisory_lock(88002026) chống chạy trùng Worker
    └── handlers/
        ├── __init__.py                           # Package handlers
        ├── landing_page_handler.py               # [Mục 1] Dedup khách -> Silver 'processing' -> gọi push_order_to_vietship() -> Bronze 'processed'
        ├── facebook_handler.py                   # [Mục 2 & 5] LÕI CHUNG process_social_chat_message() (khóa conv:, fallback 6 tin DB, ghi Redis sau commit)
        └── zalo_handler.py                       # [Mục 3 & 5] Wrapper gọi thẳng process_social_chat_message(..., default_channel='zalo')
```

### 1.2. Cây phụ – Phần còn lại của `middleware/` + `bin/` + `zalo-bridge/` + `other/` (11 file)

```text
ptit-gomdon-middleware/
├── middleware/                                   # Phần ngoài app/: Docker, SQL Lakehouse & Landing Page tĩnh (4 file)
│   ├── docker-compose.yml                        # [Mục 10 & 12.3] Postgres :5432, Redis :6379, RabbitMQ :5672/:15672, pgweb :8081
│   ├── init_db.sql                               # [Mục 10] Lược đồ Lakehouse 3 tầng: 1 Bronze + 9 Silver + 3 Gold SQL Views
│   ├── init_db.py                                # [Mục 10] Script Python nạp init_db.sql & in thống kê bảng/cột
│   └── static/
│       └── landing_page.html                     # [Mục 1] Giao diện Web đặt hàng AW Store 290 SKU (phục vụ tại :8000/)
├── bin/                                          # [Mục 12.3] Vận hành 1 lệnh (2 file)
│   ├── start-all.ps1                             # Bật Docker + 6 tiến trình (dùng -NoTunnel demo offline)
│   └── stop-all.ps1                              # Tắt sạch toàn bộ dịch vụ ứng dụng
├── zalo-bridge/                                  # [Mục 3] Cầu nối Zalo cá nhân zca-js :5000 (2 file)
│   ├── index.js                                  # QR login, credentials.json, chặn isSelf, /zalo/simulate & /zalo/send
│   └── package.json                              # Khai báo zca-js, express
└── other/                                        # Tiện ích dọn dữ liệu & Payload mẫu (3 file)
    ├── scripts/
    │   └── cleanup_vuhung_fb_zalo.py             # [Mục 12.3] Dọn sạch dữ liệu test (PG Bronze+Silver & Redis draft_ctx)
    └── tests/mock_data/
        ├── facebook_webhook_message.json         # [Mục 2] Payload mẫu Webhook Meta Messenger
        └── zalo_webhook_message.json             # [Mục 3] Payload mẫu Webhook Zalo
```

---

## PHẦN 2. TRA CỨU NHANH THEO TỪNG ĐẦU MỤC PHỤ TRÁCH (MỞ CODE TRONG 5 GIÂY)

| Đầu mục | Mở ngay những file này khi thầy hỏi |
|---|---|
| **Mục 1 – Landing Page** | `static/landing_page.html` -> `app/api/landing_page.py` -> `app/schemas/order.py` -> `app/core/catalog.py` -> `app/services/inventory_service.py` -> `app/workers/handlers/landing_page_handler.py` |
| **Mục 2 – Facebook Messenger** | `app/api/facebook.py` -> `app/schemas/facebook.py` -> `app/services/facebook_service.py` -> `app/workers/handlers/facebook_handler.py` |
| **Mục 3 – Zalo Bridge & Webhook** | `zalo-bridge/index.js` -> `app/api/zalo.py` -> `app/schemas/zalo.py` -> `app/workers/handlers/zalo_handler.py` -> `app/workers/handlers/facebook_handler.py` |
| **Mục 5 – Bóc tách TV, Redis & Xung đột** | `app/services/chat_extractor/*` -> `app/services/draft_context_service/*` -> `app/workers/handlers/facebook_handler.py` -> `app/api/internal.py` |
| **Mục 6 – Tồn kho Động & Deadlock** | `app/services/inventory_service.py` + `app/core/catalog.py` *(và phía Web BFF bạn đã nắm: `catalogService.js`, `orderMutationController.js`)* |
| **Mục 7 – Gom đợt Cut-off, Gộp kiện & FIFO** | `app/workers/batch_scheduler.py` -> `app/services/batch_dispatcher/{grouping,dispatch}.py` -> `app/services/notification_service.py` -> `app/api/internal.py` |
| **Mục 10 – Lakehouse 3 tầng (Bronze–Silver–Gold)** | `middleware/init_db.sql` -> `middleware/init_db.py` -> `app/core/database.py` -> `app/services/bronze_service.py` -> `app/services/silver_service/{customers,orders,conversations}.py` |
| **Mục 12.3 – Docker, Swagger & Khởi chạy** | `app/main.py`, `app/core/openapi_builder.py`, `middleware/docker-compose.yml`, `bin/start-all.ps1`, `bin/stop-all.ps1`, `other/scripts/cleanup_vuhung_fb_zalo.py` |

---

## PHẦN 3. CHI TIẾT TỪNG FILE (XẾP TỪ DỄ NHỚ NHANH ĐẾN CẦN NHỚ LÂU)

> *Cây thư mục ở Phần 1 giữ nguyên theo cấu trúc dự án; riêng Phần 3 sắp xếp lại theo lộ trình học từ **nhớ siêu nhanh -> đọc theo luồng -> cụm dữ liệu Lakehouse (Bronze + Silver liền mạch) -> lõi thuật toán & khóa tranh chấp cần nhớ lâu**.*

---

### MỤC LỚN A. LÕI ỨNG DỤNG `ptit-gomdon-middleware/middleware/app/` (File `1–37`)

> *Gốc đường dẫn hiển thị trong Mục A là `ptit-gomdon-middleware/middleware/app/` (viết gọn thành `./...`), bấm vào link vẫn mở thẳng đúng file trong VS Code.*

#### A.1. Nhóm 1 – Nhớ siêu nhanh (Router, Cấu hình, Danh mục, Schema & Wrapper – File `1–11`)

##### 1. [`./workers/handlers/__init__.py`](../ptit-gomdon-middleware/middleware/app/workers/handlers/__init__.py)
- **Vai trò:** Khai báo package `handlers` của Worker (1 dòng, nhớ trong 2 giây).

##### 2. [`./api/inbound.py`](../ptit-gomdon-middleware/middleware/app/api/inbound.py)
- **Vai trò:** Router tổng `/inbound` gom đúng 6 cổng tiếp nhận: `landing_page`, `facebook`, `zalo` *(Hùng)* và `shopee`, `tiktok`, `vietship` *(Tùng)*.

##### 3. [`./core/config.py`](../ptit-gomdon-middleware/middleware/app/core/config.py)
- **Vai trò:** Đọc toàn bộ biến môi trường từ `middleware/.env` vào singleton `settings` (không hardcode mật khẩu trong code).
- **Thông số quan trọng cần nhớ:**
  - `BATCH_CHANNELS = ("facebook", "zalo")`, `BATCH_CUTOFF_TIMES = ("11:30", "16:30", "21:00")`, `BATCH_TIMEZONE = "Asia/Ho_Chi_Minh"`.
  - `NOTIFY_PACING_SECONDS = 0.25`, `LANDING_RATE_LIMIT_MAX = 20` / `60s`.
  - 7 Routing keys: `order.landing`, `order.facebook.message`, `order.zalo.message`, `order.shopee`, `order.tiktok`, `order.vietship.status`, `notify.outbound`.

##### 4. [`./core/catalog.py`](../ptit-gomdon-middleware/middleware/app/core/catalog.py) *(Mục 1, 5, 6)*
- **Vai trò:** Nguồn chân lý (Single Source of Truth) cho toàn bộ **290 mã SKU chuẩn AW Store**.
- **Chi tiết chính xác (tránh nói nhầm!):**
  - `BASE_PRODUCTS`: **58 mẫu áo gốc** (28 Shirt/Jersey, 23 Hoodie, 4 Longsleeve, 3 Jacket) x `5 size (S, M, L, XL, XXL)` = **290 SKU** (`PRODUCT_CATALOG`).
  - `_default_initial_stock(sku, size)` (L139-L145): Sinh tồn khởi tạo **ổn định theo mã SKU** (`12..40` cho size M/L/XL; `2..19` cho size S/XXL để dễ thấy cảnh báo sắp hết hàng; fallback `20` nếu không có metadata).
  - `get_catalog_summary(sold_map, stock_live)` (L175-L220): Trả JSON 290 SKU giữ nguyên `stock` = `initial_stock` và tính thêm `sold_qty`, `available_stock` để BFF không bị trừ đúp.

##### 5. [`./core/openapi_builder.py`](../ptit-gomdon-middleware/middleware/app/core/openapi_builder.py) *(Mục 12)*
- **Vai trò:** Tự động lấy JSON đặc tả từ Web Hub BFF (`http://127.0.0.1:4000/api/openapi.json`) và ghép với FastAPI Middleware thành **11 nhóm API chuẩn** trên 1 trang Swagger UI duy nhất tại `http://localhost:8000/docs`.

##### 6. [`./main.py`](../ptit-gomdon-middleware/middleware/app/main.py)
- **Vai trò:** Điểm vào khởi tạo ứng dụng FastAPI `:8000`.
- **Điểm chính:**
  - `lifespan()` (L25-L39): Tự khởi tạo `get_db_pool()`, `ensure_schema_and_catalog()` (nạp 290 SKU + 3 Gold Views) và `init_rabbitmq_topology()`.
  - Mount `/static` & `GET /` redirect về `/static/landing_page.html` (L56-L81).
  - Gắn `inbound_router`, `internal_router` và thay `app.openapi` bằng `build_unified_openapi(app)` (L61-L64).
  - `global_exception_handler()` (L67-L78): Che SĐT trong log lỗi bằng `mask_phones_in_text()` và ẩn chi tiết lỗi 500 khi `production`.
  - `GET /health` (L84-L115): Chạy truy vấn `SELECT 1` thực tới PostgreSQL, trả `200 healthy` kèm `db_latency_ms` hoặc `503 degraded`.

##### 7. [`./core/redis_client.py`](../ptit-gomdon-middleware/middleware/app/core/redis_client.py) *(Mục 1, 5)*
- **Vai trò:** Kết nối Redis nhanh (`socket_timeout=1.0s`, `NoBackoff` để không bao giờ treo Worker khi Redis tắt).
- **2 hàm:**
  - `check_and_set_dedup(key, expire_seconds=30)` (L26-L33): Dùng `SET dedup:{key} 1 EX 30 NX` chặn bấm đúp Landing Page (fail-open trả `True` nếu Redis tắt).
  - `check_rate_limit(...)` (L36-L47): Đếm theo cửa sổ cố định `rl:{scope}:{identifier}` *(Tuấn dùng cho phần Bảo mật Rate Limit)*.

##### 8. [`./schemas/order.py`](../ptit-gomdon-middleware/middleware/app/schemas/order.py) *(Mục 1)*
- `CheckoutItemIn` (`quantity` từ `1..50`), `LandingPageOrderIn` (validator `must_not_be_blank` và `validate_vn_phone` chuẩn hóa 10 số di động VN `03x/05x/07x/08x/09x` qua `extract_phone`), `InboundResponse`.

##### 9. [`./schemas/facebook.py`](../ptit-gomdon-middleware/middleware/app/schemas/facebook.py) *(Mục 2)*
- Cấu trúc lồng của Meta Messenger: `FacebookWebhookPayload -> FacebookEntry (messaging, standby) -> FacebookMessagingEvent -> FacebookMessageContent (mid, text, is_echo)`.

##### 10. [`./schemas/zalo.py`](../ptit-gomdon-middleware/middleware/app/schemas/zalo.py) *(Mục 3)*
- `ZaloWebhookPayload` hỗ trợ song song field phẳng (`sender_id`, `message_id`, `text`, `is_self`) từ `zalo-bridge` và object lồng (`sender`, `message`) từ Zalo OA.

##### 11. [`./workers/handlers/zalo_handler.py`](../ptit-gomdon-middleware/middleware/app/workers/handlers/zalo_handler.py) *(Mục 3 & 5)*
- **Vai trò:** Wrapper mỏng 6 dòng gọi thẳng `process_social_chat_message(data, default_channel="zalo")` trong `facebook_handler.py` (tái sử dụng 100% lõi bóc tách và gom ngữ cảnh).

---

#### A.2. Nhóm 2 – Nhớ nhanh theo luồng (Cổng Webhook, API nội bộ, Profile & Handler đơn thẳng – File `12–17`)

##### 12. [`./services/facebook_service.py`](../ptit-gomdon-middleware/middleware/app/services/facebook_service.py) *(Mục 2)*
- `fetch_facebook_user_profile(psid)` (L56-L100): Lấy tên thật theo 3 tầng dự phòng: (1) Graph User Profile API -> (2) Fallback `/me/conversations?platform=messenger&user_id={psid}&fields=participants` (hoạt động ngay với quyền `pages_messaging`) -> (3) `MOCK_FACEBOOK_PROFILES` hoặc `Khách Facebook ({6 ký tự cuối})`.

##### 13. [`./api/zalo.py`](../ptit-gomdon-middleware/middleware/app/api/zalo.py) *(Mục 3)*
- `POST /inbound/zalo/webhook` -> `receive_zalo_webhook()` (L14-L95):
  - Xác thực `X-Webhook-Signature` bằng `ZALO_OA_SECRET_KEY`.
  - Chặn lần 2 tin tự gửi (`payload.is_self` hoặc `"oa_send"` trong `event_name` -> `IGNORED_SELF_ECHO`).
  - Chuẩn hóa đọc được cả cấu trúc phẳng từ `zalo-bridge` lẫn cấu trúc lồng từ Zalo OA.
  - Lưu Bronze `ZL_{msg_id}` -> đẩy RabbitMQ `order.zalo.message`.

##### 14. [`./api/facebook.py`](../ptit-gomdon-middleware/middleware/app/api/facebook.py) *(Mục 2)*
- `GET /inbound/facebook/webhook` (L22-L38): Bắt tay Meta Hub Challenge (`hub.mode == "subscribe"` + `hmac.compare_digest` verify token -> trả nguyên `hub.challenge`, sai -> `403`).
- `POST /inbound/facebook/webhook` -> `receive_facebook_webhook()` (L41-L132):
  - **Là route `async def` duy nhất trong Middleware**, dùng `run_in_threadpool` bọc `save_to_bronze` & `publish_order_event` để không block event loop khi đọc raw body xác thực chữ ký `X-Hub-Signature-256`.
  - Duyệt cả `entry.messaging` và `entry.standby`, **bỏ qua `is_echo`** và tin không có văn bản.
  - Lưu Bronze `source_order_id = f"FB_{mid}"` (trùng thì `IDEMPOTENT SKIP`) -> đẩy RabbitMQ `order.facebook.message`.
  - **Vùng mìn #1 (`H3`):** Chưa cài nhánh `entry.changes` / `feed` ẩn bình luận chứa SĐT do Meta yêu cầu App Review quyền `pages_manage_engagement`.

##### 15. [`./api/landing_page.py`](../ptit-gomdon-middleware/middleware/app/api/landing_page.py) *(Mục 1)*
- `GET /inbound/landing-page/catalog` (L22-L28): Gọi `get_live_sold_map(include_pending_bronze=True)` trả 290 SKU kèm tồn khả dụng thực tế.
- `POST /inbound/landing-page` -> `receive_landing_page_order()` (L31-L163):
  1. Qua Rate Limit IP `20 req/60s` (`enforce_landing_rate_limit` – của Tuấn).
  2. Hỗ trợ cả giỏ nhiều món (`items`) lẫn đặt 1 món (`sku` + `quantity`), **ép giá chuẩn từ `PRODUCT_CATALOG`** (chống giả mạo giá F12).
  3. Chống bấm đúp 30 giây bằng Redis `SETNX` (`dedup:{phone}_{sku_signature}` -> trùng trả `429`).
  4. Gọi `save_landing_order_with_stock_guard()` khóa SKU tăng dần + kiểm tra tồn (thiếu trả `409 INSUFFICIENT_STOCK`) + lưu Bronze `'pending'` trong **1 transaction nguyên tử**.
  5. Đẩy RabbitMQ `order.landing`, trả `200 OK < 100 ms` và che SĐT trong log.

##### 16. [`./workers/handlers/landing_page_handler.py`](../ptit-gomdon-middleware/middleware/app/workers/handlers/landing_page_handler.py) *(Mục 1)*
- `handle_landing_page_order()` (L11-L55): Mở `db_transaction(advisory_lock_key=f"order:landing_page:{source_order_id}")` -> `get_or_create_customer()` -> `create_silver_order(..., status="processing")` -> gọi `push_order_to_vietship(order_code)` *(hàm của Tùng)* -> `update_bronze_status(raw_order_id, "processed")`.

##### 17. [`./api/internal.py`](../ptit-gomdon-middleware/middleware/app/api/internal.py) *(Mục 5 & Mục 7)*
- **Bảo vệ chung:** Toàn bộ router gắn `Depends(require_internal_api_key)` (bắt buộc header `X-Internal-API-Key` từ Web Hub BFF).
- **Các endpoint thuộc phần Hùng:**
  - `GET /internal/batches/pending-summary` (L46-L52): Thống kê đơn chờ gom, dự kiến tiết kiệm kiện, cảnh báo khác địa chỉ & đếm ngược Cut-off.
  - `POST /internal/batches/dispatch` (L55-L61): Kích hoạt gom kiện xuyên kênh và đẩy lô sang VietShip.
  - `POST /internal/orders/{order_code}/express-push` (L64-L70, alias `/push-vietship`): Đẩy Hỏa tốc 1 đơn ngoài khung giờ Cut-off.
  - `GET / DELETE /internal/draft-context` & `POST /internal/draft-context/resolve-conflict` (L83-L119): Đọc / xóa phiên nháp Redis và áp dụng hoặc bỏ qua xung đột SĐT/địa chỉ cho Cột 3 Web Hub.
- *(Giao tiếp phần Tùng: `POST /admin/dlq/replay` ở L31-L43).*

---

#### A.3. Nhóm 3 – Cụm dữ liệu Lakehouse 3 tầng (Pool/Tx + Bronze + Silver đi liền 1 mạch – File `18–23`)

> *Đọc liền mạch 6 file này theo đúng luồng dữ liệu: `database.py` (Pool + Transaction + 3 Gold Views) -> `bronze_service.py` (Tầng Bronze `raw_orders`) -> `silver_service/*` (Tầng Silver `customers / orders / conversations`).*

##### 18. [`./core/database.py`](../ptit-gomdon-middleware/middleware/app/core/database.py) *(Mục 10)*
- **Vai trò:** Quản lý Connection Pool, Transaction nguyên tử có advisory lock và khởi tạo schema/catalog/Gold Views tự động.
- **4 hàm cốt lõi:**
  - `get_db_pool()` (L18-L33): Singleton `ThreadedConnectionPool(minconn=2, maxconn=20)` theo mẫu **Double-Checked Locking** bọc `_pool_lock` (tránh nghẽn khi đã khởi tạo & chống tạo trùng Pool lúc startup – xem `H18`).
  - `db_transaction(advisory_lock_key=None)` (L37-L71): Mở 1 transaction nguyên tử + xin khóa `SELECT pg_advisory_xact_lock(hashtext(%s))`, lưu cursor vào `ContextVar` (`_active_tx_cur`) để mọi lời gọi lồng bên trong **tái sử dụng chung 1 cursor & 1 lần `COMMIT`/`ROLLBACK` duy nhất** (xem `H18`).
  - `check_db_health()` (L104-L118): Chạy `SELECT 1` đo `latency_ms`.
  - `ensure_schema_and_catalog()` (L121-L209): Tự bổ sung cột/ràng buộc `external_message_id`, tự nạp **`3.190` dòng `sku_mappings`** (`290 SKU x (5 kênh + 3 alias Shopee + 3 alias TikTok)` ở L144-L152) và `CREATE OR REPLACE VIEW` cả **3 Gold SQL Views** (`v_orders_by_channel`, `v_chat_conversion_rate`, `v_sync_audit_summary` ở L156-L207 – xem `H16`).

##### 19. [`./services/bronze_service.py`](../ptit-gomdon-middleware/middleware/app/services/bronze_service.py) *(Mục 10 – Tầng Bronze)*
- `save_to_bronze(source_channel, source_order_id, raw_payload)` (L6-L35): `INSERT INTO raw_orders ... ON CONFLICT (source_channel, source_order_id) DO NOTHING RETURNING id`. Trả `None` nếu đã `'processed'`; trả lại `id` cũ nếu đang kẹt `'pending'`/`'failed'` để cho phép tái xử lý.
- `update_bronze_status(raw_order_id, status, error_message=None)` (L38-L48): Cập nhật `'processed'` hoặc `'failed'`.

##### 20–23. Package `./services/silver_service/` *(Mục 10 – Tầng Silver, đi liền ngay sau Bronze)*
- **20.** [`./services/silver_service/__init__.py`](../ptit-gomdon-middleware/middleware/app/services/silver_service/__init__.py): Re-export các hàm tầng Silver *(file `phone_sku.py` cùng thư mục thuộc khâu Shopee/TikTok của **Tùng**)*.
- **21.** [`./services/silver_service/customers.py`](../ptit-gomdon-middleware/middleware/app/services/silver_service/customers.py): `get_or_create_customer()` (dedup SĐT), `link_customer_identity()`, `get_customer_id_by_identity()`, `get_last_closed_order_time()` (mốc `since` chặn rò rỉ ngữ cảnh cũ).
- **22.** [`./services/silver_service/orders.py`](../ptit-gomdon-middleware/middleware/app/services/silver_service/orders.py): `_prepare_order_item()`, `_recalculate_order_total()`, `create_silver_order()` (`ON CONFLICT DO NOTHING`), `get_existing_draft_order()`, `get_order_items()`, `update_silver_draft_order()`.
- **23.** [`./services/silver_service/conversations.py`](../ptit-gomdon-middleware/middleware/app/services/silver_service/conversations.py): `get_or_create_conversation()`, `save_chat_message()` (chống trùng `external_message_id`), `get_recent_customer_messages(limit=6, since=...)` (phục vụ fallback khi Redis tắt).

---

#### A.4. Nhóm 4 – Nghiệp vụ trung bình đến sâu (Bóc tách tiếng Việt, Ngữ cảnh Redis & Báo vận đơn FIFO – File `24–31`)

##### 24–27. Package `./services/chat_extractor/` *(Mục 5 – Bộ bóc tách Tiếng Việt Regex Delta, `0,41 ms/tin`)*
- **24.** [`./services/chat_extractor/__init__.py`](../ptit-gomdon-middleware/middleware/app/services/chat_extractor/__init__.py): `extract_message_delta(text)` (L57-L85) trả mảnh Delta; `_detect_delta_intent()` phân loại 6 ý định (`cancel`, `inquiry`, `modify_item`, `add_item`, `order`, `info_only`).
- **25.** [`./services/chat_extractor/constants.py`](../ptit-gomdon-middleware/middleware/app/services/chat_extractor/constants.py): **34 tỉnh/TP** (`PROVINCES`), `PHONE_REGEX`, `STREET_HINT_REGEX`, `is_cancel_or_negative_intent()`, `is_pure_inquiry()` (chặn đơn rác).
- **26.** [`./services/chat_extractor/contact_parser.py`](../ptit-gomdon-middleware/middleware/app/services/chat_extractor/contact_parser.py): `extract_phone()` (chuẩn hóa `+84`/`84`/`0` về 10 số), `extract_city()`, `extract_address()` + `_strip_city_from_address()` (cắt tên tỉnh lặp cuối).
- **27.** [`./services/chat_extractor/item_parser.py`](../ptit-gomdon-middleware/middleware/app/services/chat_extractor/item_parser.py): `extract_items()` (khớp mã `AW-...` hoặc keyword dài nhất trong 58 mẫu, `2XL -> XXL`), `_extract_standalone_size()` và `_extract_standalone_qty()`.

##### 28–30. Package `./services/draft_context_service/` *(Mục 5 – Ngữ cảnh đa lượt trên Redis)*
- **28.** [`./services/draft_context_service/__init__.py`](../ptit-gomdon-middleware/middleware/app/services/draft_context_service/__init__.py): Export API package.
- **29.** [`./services/draft_context_service/storage.py`](../ptit-gomdon-middleware/middleware/app/services/draft_context_service/storage.py): Key `draft_ctx:{channel}:{sender_id}` (`TTL = 86400s`), `compute_slot_status()` (4 ô tiến độ `phone/address/product/size`), `load_draft_context()` (trả `(ctx, redis_ok)` cho nhánh fallback DB), `save/clear/resolve_draft_conflict()`, `seed_context_from_silver_draft()`.
- **30.** [`./services/draft_context_service/merger.py`](../ptit-gomdon-middleware/middleware/app/services/draft_context_service/merger.py): `merge_delta_into_context()` (L30-L139 – 4 luật gộp: `inquiry` vào `inquired_items`, `modify_item` thay món cuối / `add_item` cộng dồn, SĐT/địa chỉ mâu thuẫn không đè mà đẩy vào `conflicts`), `materialize_items_for_silver()`.

##### 31. [`./services/notification_service.py`](../ptit-gomdon-middleware/middleware/app/services/notification_service.py) *(Mục 7)*
- `format_address_line()` (L17-L31): Ghép địa chỉ tự bỏ lặp tên tỉnh (tránh `"Đà Nẵng, Đà Nẵng"`).
- `build_tracking_message()` & `build_status_update_message()` (L34-L95): Soạn tin chuẩn cho đơn lẻ & kiện gộp (1 kiện gộp = 1 tin tổng hợp).
- `dispatch_channel_message()` (L98-L139): Gửi thật ra Facebook Graph API `v20.0/me/messages` hoặc Zalo Bridge `:5000/zalo/send`. Bỏ qua gọi mạng nếu `recipient_id` không phải UID số thật (tránh bắn lỗi vào DLQ khi demo offline); trả `retryable=True` khi gặp `429/5xx`.
- `find_target_conversation()` (L142-L164): Chọn hội thoại FB/Zalo tương tác gần nhất của khách.
- `send_tracking_notification()` (L167-L227) & `enqueue_tracking_notification()` (L230-L237): Chống gửi trùng bằng `external_message_id` (`NOTIFY_TRACK_{tracking_code}`), đẩy `notifications.outbound.queue` (FIFO) và tự fallback gửi trực tiếp nếu RabbitMQ tắt.

---

#### A.5. Nhóm 5 – Lõi "át chủ bài" cần nhớ lâu (3 kiểu khóa Concurrency, Chống Deadlock, Gom kiện & Lõi Social Chat – File `32–37`)

> *Đây là 6 file trọng tâm hội đồng hay xoáy nhất (`H5–H15` trong kịch bản phản biện).*

##### 32. [`./workers/batch_scheduler.py`](../ptit-gomdon-middleware/middleware/app/workers/batch_scheduler.py) *(Mục 7)*
- **Vai trò:** Luồng nền kích gom đợt tự động đúng mốc `11:30 / 16:30 / 21:00` (hoặc `BATCH_DEMO_INTERVAL_SECONDS`).
- **Điểm đắt giá:** `BATCH_SCHEDULER_LOCK_ID = 88002026` + `run_scheduled_dispatch_with_lock()` (L31-L41) dùng **`pg_try_advisory_lock(88002026)`** (khóa **KHÔNG chờ** mức phiên) – mở nhiều Worker song song chỉ đúng 1 Worker chạy, các Worker khác bỏ qua ngay, nhả khóa trong `finally`.

##### 33–35. Package `./services/batch_dispatcher/` *(Mục 7 – Gom đợt Cut-off, Gộp kiện & Đẩy Hỏa tốc)*
- **33.** [`./services/batch_dispatcher/__init__.py`](../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/__init__.py): Export API package.
- **34.** [`./services/batch_dispatcher/grouping.py`](../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/grouping.py): `normalize_text()` & `normalize_address_key()` (bỏ dấu NFD + `đ -> d`, cắt tỉnh lặp cuối), `get_next_cutoff_info()` (`11:30 / 16:30 / 21:00` VN), `build_consolidation_parcels()` (L76-L129 – gom FB/Zalo theo `(customer_id, address_key, city)` giữ FIFO; khác địa chỉ tự tách kiện; sàn Shopee/TikTok khóa đơn lẻ).
- **35.** [`./services/batch_dispatcher/dispatch.py`](../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py): `get_pending_batch_summary()` (tính `saved_parcels` + cảnh báo `different_address_warnings`), `dispatch_pending_batch()` (L102-L179 – 3 pha: `FOR UPDATE SKIP LOCKED` -> `dispatching` + `COMMIT` -> gọi VietShip -> cập nhật chung `tracking_code` giữ nguyên dòng gốc để Gold không lệch; lỗi `503` hoàn về `processing` + ghi `sync_audit_logs('failed')` – **Vùng mìn #3**), `express_push_order()` (L182-L249 – trả `409` nếu đụng đợt gom).

##### 36. [`./workers/handlers/facebook_handler.py`](../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py) *(Mục 2, 3 & 5 – Lõi chung Social Chat cho cả FB & Zalo)*
- **5 bước bền vững trong `process_social_chat_message()` (L84-L231):**
  1. Gọi `extract_message_delta(text)` và `fetch_facebook_user_profile(sender_id)` **NGOÀI transaction DB** (không ôm khóa khi chờ mạng Graph API).
  2. Mở `db_transaction(advisory_lock_key=f"conv:{channel}:{sender_id}")` khóa tuần tự từng hội thoại chống race condition.
  3. `_hydrate_context()` (L42-L72): Đọc Redis; reset khi sang chu kỳ đơn mới; **nếu `redis_ok == False` tự fallback đọc tối đa 6 tin gần nhất từ PostgreSQL**.
  4. `merge_delta_into_context()`: `inquiry`/`cancel` không đụng bảng `orders`; chưa có SĐT giữ tạm trên Redis; xung đột SĐT/địa chỉ không đè; đủ điều kiện tạo/cập nhật đơn `draft` + lưu `messages` + đánh dấu Bronze `'processed'`.
  5. **Chỉ gọi `save_draft_context()` lên Redis SAU KHI DB đã commit** (L227-L229 – chống lệch dữ liệu khi rollback).

##### 37. [`./services/inventory_service.py`](../ptit-gomdon-middleware/middleware/app/services/inventory_service.py) *(Mục 6 – File "át chủ bài" chống Overselling & Deadlock!)*
- `STOCK_EXCLUDED_STATUSES = ("draft", "cancelled", "returned")` (L6): 3 trạng thái **không giữ tồn kho**.
- `check_stock_with_lock_in_cur(cur, items, include_pending_bronze=True)` (L28-L81):
  1. Gom số lượng theo SKU -> **sắp xếp `sorted_skus = sorted(requested.keys())`** -> xin `SELECT pg_advisory_xact_lock(hashtext(sku))` theo thứ tự tăng dần (**đồ thị chờ trở thành DAG không chu trình -> triệt tiêu 100% Deadlock**).
  2. Tính `sold_qty` từ `order_items JOIN orders WHERE status NOT IN ('draft','cancelled','returned')` cộng thêm đơn Landing Page đang `'pending'` ở `raw_orders`.
  3. Thiếu hàng -> ném `InsufficientStockError(shortages)` (API trả `409 Conflict`).
- `get_live_sold_map()` (L84-L118) & `save_landing_order_with_stock_guard()` (L121-L150): Khóa tồn + ghi `raw_orders` nguyên tử trong **cùng 1 transaction**.

---

### MỤC LỚN B. PHẦN CÒN LẠI CỦA `ptit-gomdon-middleware/` (`middleware/` ngoài `app/` + `bin/` + `zalo-bridge/` + `other/` – File `38–48`)

> *Gốc đường dẫn hiển thị trong Mục B là `ptit-gomdon-middleware/` (viết gọn thành `./...`), bấm vào link mở thẳng file trong VS Code.*

#### B.1. Nhóm 1 – Nhớ siêu nhanh (Payload mẫu, Script dọn dữ liệu, Khởi chạy & Docker – File `38–43`)

##### 38–39. [`./other/tests/mock_data/facebook_webhook_message.json`](../ptit-gomdon-middleware/other/tests/mock_data/facebook_webhook_message.json) & [`./other/tests/mock_data/zalo_webhook_message.json`](../ptit-gomdon-middleware/other/tests/mock_data/zalo_webhook_message.json) *(Mục 2 & 3)*
- 2 file JSON payload mẫu chuẩn Meta Messenger và Zalo dùng cho thử nghiệm Webhook.

##### 40. [`./other/scripts/cleanup_vuhung_fb_zalo.py`](../ptit-gomdon-middleware/other/scripts/cleanup_vuhung_fb_zalo.py) *(Mục 12.3)*
- Script CLI dọn sạch dữ liệu thử nghiệm của 1 khách hàng trên FB & Zalo trước khi demo (mặc định `Vũ Hùng` / `0933951366`), hỗ trợ `--dry-run`, `-y`; xóa đúng thứ tự khóa ngoại PostgreSQL và quét xóa luôn key `draft_ctx:{channel}:*` trên Redis.

##### 41–42. [`./bin/start-all.ps1`](../ptit-gomdon-middleware/bin/start-all.ps1) & [`./bin/stop-all.ps1`](../ptit-gomdon-middleware/bin/stop-all.ps1) *(Mục 12.3)*
- Khởi động / tắt sạch toàn bộ hệ thống bằng 1 lệnh; nhận `-NoTunnel` (bắt buộc khi demo offline tại nhà A2 / phòng bảo vệ), `-NoZalo`, `-NoBrowser`.
- Tự kiểm tra `docker info`, chạy `docker compose up -d`, đợi cổng `5432/6379/5672` rồi bật tuần tự 6 tiến trình (`:8000`, `:8001`, Worker, `:5000`, `:4000`, `:3000`).

##### 43. [`./middleware/docker-compose.yml`](../ptit-gomdon-middleware/middleware/docker-compose.yml) *(Mục 10 & 12.3)*
- Dựng 4 container hạ tầng (~515 MB RAM tổng):
  1. `gomdon_postgres` (`postgres:16-alpine`, `:5432`, DB `gomdon_db`, mount `./init_db.sql`).
  2. `gomdon_redis` (`redis:7-alpine`, `:6379`, `--appendonly yes`, pass `RedisPass@2026`).
  3. `gomdon_rabbitmq` (`rabbitmq:3.13-management-alpine`, AMQP `:5672`, Web UI `:15672`, `admin` / `RabbitAdmin@2026`).
  4. `gomdon_pgweb` (`sosedoff/pgweb`, `:8081` – mở trực tiếp 3 Gold SQL Views khi bảo vệ).

---

#### B.2. Nhóm 2 – Cần nhớ kỹ cho Demo & Phản biện (Landing Page UI, Zalo Bridge & Lược đồ Lakehouse SQL – File `44–48`)

##### 44. [`./middleware/static/landing_page.html`](../ptit-gomdon-middleware/middleware/static/landing_page.html) *(Mục 1)*
- Giao diện Web AW Store 290 SKU phục vụ tại `http://localhost:8000/`.
- Gọi 2 API về Middleware: L509 `fetch('/inbound/landing-page/catalog')` (nạp tồn live) và L574 `fetch('/inbound/landing-page', { method: 'POST' })` (đặt hàng Checkout, bắt `409`/`429`).

##### 45–46. [`./zalo-bridge/index.js`](../ptit-gomdon-middleware/zalo-bridge/index.js) & [`./zalo-bridge/package.json`](../ptit-gomdon-middleware/zalo-bridge/package.json) *(Mục 3)*
- Cầu nối Zalo cá nhân chạy cổng `:5000` (`zca-js` + Express):
  - `loadZaloWebhookSecret()` & `signWebhookPayload()` (L12-L38): Ký `HMAC-SHA256` (`X-Webhook-Signature`) trước khi gọi `POST :8000/inbound/zalo/webhook`.
  - 4 Route: `GET /zalo/status`, `GET /zalo/qr` (quét QR lưu `credentials.json`), `POST /zalo/send` (gửi thật qua `zaloApi.sendMessage()` hoặc `mode: "simulator"` khi offline), `POST /zalo/simulate` (**cổng demo offline**).
  - **Chốt chặn kép chống lặp self-echo** (L208, L256-L270): `new Zalo({ selfListen: false })` + `if (message.isSelf) return;` + chỉ nhận `ThreadType.User` dạng text.

##### 47–48. [`./middleware/init_db.sql`](../ptit-gomdon-middleware/middleware/init_db.sql) & [`./middleware/init_db.py`](../ptit-gomdon-middleware/middleware/init_db.py) *(Mục 10)*
- Khai báo toàn bộ **Lightweight Lakehouse 3 tầng (Medallion: Bronze – Silver – Gold Views)** trên PostgreSQL (10 bảng vật lý + 3 SQL Views):
  - **Bronze (L2-L14 – 1 bảng):** `raw_orders` (`JSONB`, `UNIQUE(source_channel, source_order_id)`).
  - **Silver (L17-L125 – 9 bảng ACID):** `customers`, `customer_identities`, `orders`, `order_items`, `conversations`, `messages`, `sync_audit_logs`, `sku_mappings` *(đứng riêng để bảo toàn lịch sử `order_items`)*, `channel_configs` *(đứng riêng cho Multi-tenant; runtime đọc `.env` – **Vùng mìn #2**)*.
  - **Gold (L128-L173 – 3 SQL Views thời gian thực):** `v_orders_by_channel`, `v_chat_conversion_rate`, `v_sync_audit_summary`.
- **Câu thầy Thỏa hay hỏi:** Trả lời theo **C2, H16, H17** ở [02_Kịch bản phản biện hội đồng.md](<./02_Kịch bản phản biện hội đồng.md>).

---

## PHẦN 4. 4 ĐƯỜNG CHẠY CODE TỪ ĐẦU ĐẾN CUỐI & RANH GIỚI CHUYỂN MIC SANG TÙNG / TUẤN

### 4.1. 4 đường chạy code Hùng cần thuộc thứ tự mở file
1. **Landing Page -> Tồn kho -> Silver:**
   `landing_page.html` -> `api/landing_page.py` -> `inventory_service.py` *(khóa `sorted_skus` + ghi Bronze)* -> *(RabbitMQ của Tùng)* -> `landing_page_handler.py` -> `silver_service/customers.py` + `orders.py` -> *(VietShip của Tùng)*.
2. **Chat FB/Zalo -> Bóc tách -> Redis -> Đơn nháp:**
   `api/facebook.py` *(hoặc `zalo-bridge/index.js` -> `api/zalo.py`)* -> `bronze_service.py` -> *(RabbitMQ của Tùng)* -> `facebook_handler.py` (`conv:` lock) -> `chat_extractor/*` + `draft_context_service/*` -> `silver_service/*`.
3. **Gom đợt Cut-off / Gộp kiện / Hỏa tốc -> Báo vận đơn FIFO:**
   `batch_scheduler.py` (`pg_try_advisory_lock`) *hoặc* `api/internal.py` -> `batch_dispatcher/dispatch.py` (`FOR UPDATE SKIP LOCKED -> dispatching`) + `grouping.py` -> *(Mock VietShip của Tùng)* -> `notification_service.py` *(đẩy `notifications.outbound.queue`)*.
4. **Lakehouse 3 tầng (Bronze -> Silver -> Gold Views):**
   `init_db.sql` + `core/database.py` (`ensure_schema_and_catalog`) -> `bronze_service.py` (`raw_orders`) -> `silver_service/*` (9 bảng) -> `pgweb :8081` (3 SQL Views: `v_orders_by_channel`, `v_chat_conversion_rate`, `v_sync_audit_summary`).

### 4.2. Ranh giới chuyển mic đẹp mắt khi gặp câu ngoài phần của Hùng
- **Thầy hỏi về Shopee/TikTok (`SHA-1`, `sku_mappings`), Retry `1s->2s->4s` / DLQ / Replay, hoặc luồng ngược VietShip (`mock_vietship.py`, máy trạng thái 1 chiều):**
  -> *"Dạ, phần Shopee/TikTok – RabbitMQ DLQ – luồng ngược VietShip là khâu bạn **Lê Thanh Tùng** phụ trách cài đặt chi tiết, em xin phép để bạn Tùng mở code trình bày trực tiếp ạ."*
- **Thầy hỏi sâu về Bảo mật (`HMAC-SHA256`, `JWT Cookie`, `bcrypt`, `RBAC`, Rate Limit, che PII) hoặc 15 test 2.7 / 22 test BFF / bộ Hold-out:**
  -> *"Dạ, phần bảo mật 5 lớp và toàn bộ bộ kiểm thử tự động do bạn **Lê Đình Tuấn** phụ trách chính, em xin phép để bạn Tuấn trình bày và chạy kiểm thử trực tiếp ạ."*
