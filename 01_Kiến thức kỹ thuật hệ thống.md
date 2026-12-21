# HỆ THỐNG HÓA KIẾN THỨC KỸ THUẬT & LUỒNG XỬ LÝ ĐẰNG SAU (BẢO VỆ ĐATN PTIT)

> Tài liệu tổng hợp 7 mảng kiến thức kỹ thuật cốt lõi trong Mục 1.1.4 của báo cáo, gắn trực tiếp với **mã nguồn thực tế** và **cách kiểm chứng trực quan trên máy** khi bảo vệ trước Hội đồng.

---

## 1. Chữ ký `HMAC-SHA256` và Khóa băm `SHA-1` *(2 mục đích hoàn toàn khác nhau)*

### 1.1. `HMAC-SHA256` – Xác thực nguồn Webhook (chống giả mạo)
- **Bản chất:** Bên gửi (Facebook, Shopee, TikTok, Zalo Bridge, VietShip) và Middleware cùng chia sẻ một **khóa bí mật (`secret`)**. Trước khi gửi HTTP POST, bên gửi lấy nguyên chuỗi byte JSON (`raw_body`) + `secret` chạy qua hàm `HMAC-SHA256` sinh ra chuỗi chữ ký 64 ký tự hex rồi đặt vào Header:
  - Facebook: `X-Hub-Signature-256` (có tiền tố `sha256=...`)
  - Zalo / Shopee / TikTok / VietShip callback: `X-Webhook-Signature`
- **Mã nguồn thực tế:** `verify_hmac_sha256()`, `verify_facebook_signature()`, `make_webhook_signature_verifier()` trong [`ptit-gomdon-middleware/middleware/app/core/security.py` (L43-L106)](../ptit-gomdon-middleware/middleware/app/core/security.py#L43-L106).
  - FastAPI đọc đúng byte thô `await request.body()`, tự tính lại `HMAC-SHA256` bằng `secret` trong `.env`.
  - So sánh bằng `hmac.compare_digest()` *(so sánh thời gian hằng – constant-time để chống tấn công đo thời gian / timing attack)*.
  - Nếu thiếu header hoặc sai dù chỉ 1 ký tự trong JSON -> chặn ngay **`403 Forbidden`**.
- **Lưu ý bảo vệ:** Đây là lý do khi bấm thử `/inbound/tiktok/webhook` hoặc `/inbound/shopee/webhook` trực tiếp trên Swagger (không kẹp chữ ký) sẽ bị chặn `403 Forbidden` – chứng minh cơ chế bảo vệ hoạt động thật.

### 1.2. `SHA-1` – Cô lập SĐT bị che dấu sao (`*`) của sàn Shopee/TikTok
- **Lưu ý quan trọng:** `SHA-1` trong đồ án **KHÔNG dùng để ký bảo mật hay băm mật khẩu**, mà dùng để tạo khóa định danh cô lập khách hàng sàn TMĐT.
- **Vấn đề thực tế:** Shopee và TikTok che SĐT thành dạng `098****777`. Bảng `customers` có ràng buộc `phone UNIQUE`. Nếu 2 người hoàn toàn khác nhau vô tình cùng có đầu `098` và đuôi `777`, hệ thống sẽ **gộp nhầm 2 khách thành 1 hồ sơ**.
- **Mã nguồn thực tế:** `normalize_or_isolate_phone()` trong [`ptit-gomdon-middleware/middleware/app/services/silver_service/phone_sku.py` (L17-L34)](../ptit-gomdon-middleware/middleware/app/services/silver_service/phone_sku.py#L17-L34).
  - Khi phát hiện ký tự `*`, hệ thống ghép `external_ref|full_name|raw_phone` rồi băm `SHA-1` lấy 9 ký tự hex đầu tạo khóa dạng `TT*777#A1B2C3D4E` (tối đa 20 ký tự, khớp cột `VARCHAR(20)`).
  - Khác `buyer_user_id` hoặc khác tên -> mã băm khác -> không gộp nhầm khách; cùng một tài khoản sàn đặt lại đơn thứ hai -> vẫn cho ra cùng mã khóa để nhận diện lại đúng khách đó.

---

## 2. Retry Exponential Backoff, `DLQ` (Dead Letter Queue) và `Replay`

### 2.1. Luồng xử lý khi gặp lỗi
1. Cổng FastAPI lưu tầng Bronze (`raw_orders`) rồi đẩy gói tin vào **Exchange chính** (`EXCHANGE_NAME`) -> rơi vào hàng đợi đơn hàng (`QUEUE_NAME`).
2. Worker ở [`ptit-gomdon-middleware/middleware/app/workers/order_consumer.py` (L51-L98)](../ptit-gomdon-middleware/middleware/app/workers/order_consumer.py#L51-L98) tiêu thụ từng tin (`prefetch_count=1`).
3. Nếu handler phát sinh lỗi (VD: VietShip tắt, DB chập chờn, thiếu mapping SKU), Worker **không vứt đơn đi**, mà thử lại **3 lần** với độ trễ tăng theo hàm mũ: **1 giây -> 2 giây -> 4 giây** (`RETRY_DELAYS = [1, 2, 4]`), dùng `_sleep_preserving_heartbeat()` để duy trì nhịp tim (Heartbeat) tránh bị RabbitMQ ngắt kết nối.
4. Nếu cả 4 lượt (1 lần đầu + 3 lần retry) đều thất bại: Worker cập nhật `raw_orders.process_status = 'failed'` và gọi `ch.basic_nack(..., requeue=False)`.

### 2.2. Hàng đợi lỗi `DLQ` hoạt động thế nào?
- Khi khởi tạo hạ tầng RabbitMQ ở [`ptit-gomdon-middleware/middleware/app/core/rabbitmq_client.py` (L34-L85)](../ptit-gomdon-middleware/middleware/app/core/rabbitmq_client.py#L34-L85), các queue chính đã gắn tham số `"x-dead-letter-exchange": DLX_EXCHANGE_NAME`.
- Ngay khi Worker trả `basic_nack(requeue=False)`, **RabbitMQ tự động chuyển gói tin lỗi sang `DLX` -> đẩy vào hàng đợi `DLQ`**, giữ nguyên payload gốc và tự gắn header `x-death` lưu lại `routing_key` ban đầu. Dữ liệu không bao giờ bị thất lạc.

### 2.3. Cơ chế phát lại `Replay`
- Khi quản trị viên khắc phục xong sự cố và gọi `POST /admin/dlq/replay` (qua Swagger kèm `X-Internal-API-Key` hoặc qua BFF `POST /api/admin/dlq/replay`):
- Hàm `replay_dlq_messages()` ở [`ptit-gomdon-middleware/middleware/app/core/rabbitmq_client.py` (L130-L186)](../ptit-gomdon-middleware/middleware/app/core/rabbitmq_client.py#L130-L186) chạy vòng lặp `basic_get` rút từng tin từ `DLQ` -> đọc lại `routing_key` gốc trong header `x-death` -> `basic_publish` ngược về **Exchange chính** -> `basic_ack` xóa khỏi `DLQ`.
- Worker đang trực sẵn ở queue chính tự động nhặt lên xử lý lại.

### 2.4. Cách xem trực quan trên máy
- Mở **RabbitMQ Management UI**: `http://localhost:15672`
- Đăng nhập: `admin` / `RabbitAdmin@2026` (cấu hình trong [`ptit-gomdon-middleware/middleware/docker-compose.yml` (L39-L48)](../ptit-gomdon-middleware/middleware/docker-compose.yml#L39-L48))
- Vào tab **Queues and Streams** để xem số lượng gói tin trong queue chính, queue thông báo và `DLQ`; bấm vào tên `DLQ` -> **Get Message(s)** để đọc nguyên JSON gói tin lỗi.

---

## 3. `Gold Views` – Xem ở đâu ngoài Web Hub?

- **Bản chất:** `View` trong PostgreSQL là **bảng ảo** lưu sẵn câu truy vấn `SELECT` tổng hợp (không nhân bản dữ liệu tốn bộ nhớ). Mỗi khi truy vấn View, PostgreSQL tính trực tiếp trên dữ liệu mới nhất ở tầng Silver.
- **3 Gold Views thực tế trong [`ptit-gomdon-middleware/middleware/init_db.sql` (L127-L173)](../ptit-gomdon-middleware/middleware/init_db.sql#L127-L173):**
  1. `v_orders_by_channel`: Tổng đơn, phân rã theo trạng thái và doanh thu thuần của 5 kênh.
  2. `v_chat_conversion_rate`: Số hội thoại Facebook/Zalo, số hội thoại tạo thành đơn và tỷ lệ chuyển đổi (%).
  3. `v_sync_audit_summary`: Tổng lượt đồng bộ VietShip, số thành công/thất bại và tỷ lệ thành công (%).
- **2 cách xem trực tiếp ngoài Web Hub:**
  - **Cách 1 (Web UI `pgweb` chạy sẵn trong Docker):** Mở **`http://localhost:8081`** -> cột trái chọn mục **Views** -> bấm vào từng view để xem bảng số liệu.
  - **Cách 2 (Dòng lệnh `psql`):**
    ```powershell
    docker exec -it gomdon_postgres psql -U postgres -d gomdon_db -c "SELECT * FROM v_orders_by_channel;"
    docker exec -it gomdon_postgres psql -U postgres -d gomdon_db -c "SELECT * FROM v_chat_conversion_rate;"
    docker exec -it gomdon_postgres psql -U postgres -d gomdon_db -c "SELECT * FROM v_sync_audit_summary;"
    ```

---

## 4. Cơ chế `Conflict` (xung đột SĐT / Địa chỉ) – Nhãn và dữ liệu nằm ở đâu?

- **Trên giao diện Web Hub:** Khung cảnh báo màu vàng (Amber) ở Cột 3 có dòng *"Khách vừa nhắn SĐT mới / Địa chỉ mới"* cùng 2 nút **`[Bỏ qua]`** và **`[Áp dụng]`** chính là nhãn conflict – hiển thị bởi component `ConflictBanner` trong [`ptit-gomdon-web/frontend/src/components/order-panel/SlotContextView.tsx` (L101-L160)](../ptit-gomdon-web/frontend/src/components/order-panel/SlotContextView.tsx#L101-L160).
- **Luồng xử lý đằng sau:**
  1. Phiên ngữ cảnh đơn nháp lưu trên **Redis** theo key `draft_ctx:<channel>:<sender_id>` (TTL 24 giờ, xem [`ptit-gomdon-middleware/middleware/app/services/draft_context_service/storage.py` (L18-L38)](../ptit-gomdon-middleware/middleware/app/services/draft_context_service/storage.py#L18-L38)).
  2. Khi khách nhắn SĐT hoặc địa chỉ **khác** với giá trị đã ghi nhận trước đó, `merge_delta_into_context()` ở [`ptit-gomdon-middleware/middleware/app/services/draft_context_service/merger.py` (L52-L74)](../ptit-gomdon-middleware/middleware/app/services/draft_context_service/merger.py#L52-L74) **không tự ghi đè**, mà đẩy vào mảng `ctx["conflicts"]`:
     ```json
     {
       "field": "address",
       "current": "45 Lê Duẩn, Hải Châu, Đà Nẵng",
       "incoming": "88 Nguyễn Văn Linh, Hải Châu, Đà Nẵng",
       "incoming_city": "Đà Nẵng",
       "message": "đổi địa chỉ qua 88 Nguyễn Văn Linh..."
     }
     ```
  3. Nhân viên bấm **`Áp dụng`** -> gọi `POST /api/orders/:orderId/apply-conflict` ([`ptit-gomdon-web/backend/src/controllers/orderController/orderMutationController.js` (L27-L88)](../ptit-gomdon-web/backend/src/controllers/orderController/orderMutationController.js#L27-L88)) cập nhật `orders` & `customers` (nếu đổi SĐT trùng khách cũ còn tự gộp hồ sơ khách) rồi xóa mục đó khỏi `ctx["conflicts"]` trên Redis. Bấm **`Bỏ qua`** thì chỉ gỡ khỏi Redis.
- **Cách xem dữ liệu gốc `conflicts`:**
  - Qua **Redis CLI**:
    ```powershell
    docker exec -it gomdon_redis redis-cli -a RedisPass@2026 KEYS "draft_ctx:*"
    docker exec -it gomdon_redis redis-cli -a RedisPass@2026 GET "draft_ctx:zalo:<sender_id>"
    ```
  - Qua trình duyệt: `F12` -> tab **Network** -> xem response JSON của `GET /api/orders/draft-context`.

---

## 5. Khóa tồn kho nguyên tử chống bán vượt tồn (`pg_advisory_xact_lock` + chống Deadlock)

- **Bài toán (Race Condition / Overselling):** Áo `SKU_A` còn đúng **1 chiếc**. Cùng một mili-giây, khách A đặt trên Landing Page và nhân viên B bấm Chốt đơn trên Web Hub. Nếu không khóa, cả hai cùng thấy còn 1 chiếc rồi cùng lưu -> **bán âm kho (2 chiếc / 1 tồn)**.
- **Hai cửa vào cùng áp dụng 1 cơ chế khóa:**
  - Landing Page: `check_stock_with_lock_in_cur()` trong [`ptit-gomdon-middleware/middleware/app/services/inventory_service.py` (L28-L81)](../ptit-gomdon-middleware/middleware/app/services/inventory_service.py#L28-L81).
  - Chốt đơn Web Hub: `checkAndLockStockInTx()` trong [`ptit-gomdon-web/backend/src/services/catalogService.js` (L71-L122)](../ptit-gomdon-web/backend/src/services/catalogService.js#L71-L122).
- **3 kỹ thuật cốt lõi bên trong Transaction PostgreSQL:**
  1. **Khóa tư vấn cấp giao dịch `pg_advisory_xact_lock(hashtext(sku))`:**
     - PostgreSQL cấp khóa logic gắn với mã băm của từng `sku`. Giao dịch nào lấy khóa trước sẽ tính tồn và ghi nhận trước; giao dịch đến sau phải **chờ tuần tự** tới khi giao dịch trước `COMMIT` hoặc `ROLLBACK`.
     - Chữ `xact` đảm bảo khóa **tự động giải phóng** khi kết thúc giao dịch -> không bao giờ bị kẹt khóa vĩnh viễn dù ứng dụng sập đột ngột.
  2. **Sắp xếp danh sách SKU tăng dần để chống Deadlock:**
     - Nếu Đơn 1 mua `[SKU_A, SKU_B]` và Đơn 2 mua `[SKU_B, SKU_A]` mà không sắp xếp: Đơn 1 giữ `A` chờ `B`, Đơn 2 giữ `B` chờ `A` -> **Deadlock (khóa chết)**.
     - Khi **cả hai đều sắp xếp tăng dần** thành `[SKU_A, SKU_B]`: cả hai cùng xin khóa `A` trước -> 1 giao dịch lấy trọn `A` rồi `B` xong nhả khóa, giao dịch kia mới chạy tiếp -> **triệt tiêu 100% Deadlock**.
  3. **Tính tồn động & tự động hoàn tồn:**
     - Công thức: `Tồn khả dụng = Tồn gốc (Catalog) - SUM(order_items của đơn có status NOT IN ('draft', 'cancelled', 'returned')) - SUM(đơn Landing Page đang 'pending' ở raw_orders)`.
     - Thiếu hàng -> `ROLLBACK` và trả **`HTTP 409 Conflict`** nêu rõ mã SKU thiếu.
     - Đơn ở `draft` chưa trừ tồn; chốt sang `processing` lập tức giữ tồn; khi đơn bị Hủy (`cancelled`) hoặc VietShip báo Hoàn hàng (`returned`), điều kiện `NOT IN` tự động loại đơn đó ra -> **tồn kho hồi lại ngay lập tức mà không lo cộng/trừ nhầm hai lần**.

---

## 6. Khóa chống chạy trùng Gom đợt, `FOR UPDATE SKIP LOCKED` & Hàng đợi thông báo `FIFO`

### 6.1. Khóa chống chạy trùng tiến trình (`pg_try_advisory_lock`)
- **Mã nguồn:** `run_scheduled_dispatch_with_lock()` trong [`ptit-gomdon-middleware/middleware/app/workers/batch_scheduler.py` (L10-L41)](../ptit-gomdon-middleware/middleware/app/workers/batch_scheduler.py#L10-L41).
- **Cơ chế:** Khi mở nhiều Worker song song, đến giờ cắt đợt (11:30 / 16:30 / 21:00) tất cả Worker cùng kiểm tra lịch. Mỗi Worker gọi `SELECT pg_try_advisory_lock(88002026)`.
  - Khác với khóa chờ ở mục 5, `pg_try_advisory_lock` là **không chờ (non-blocking)**: Worker đầu tiên nhận `True` và thực thi gom đợt; các Worker còn lại nhận `False` và bỏ qua luôn. Chạy xong giải phóng bằng `pg_advisory_unlock(88002026)` trong khối `finally`.

### 6.2. Khóa hàng chờ không chặn `FOR UPDATE SKIP LOCKED` + trạng thái `dispatching`
- **Mã nguồn:** `dispatch_pending_batch()` và `express_push_order()` trong [`ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py` (L112-L137)](../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py#L112-L137).
- **Cơ chế:**
  - Nếu Scheduler đang gom đợt mà Admin bấm "Gom ngay" hoặc nhân viên bấm "Đẩy Hỏa tốc" cùng lúc: `FOR UPDATE SKIP LOCKED` khóa ngay các dòng `processing` được chọn, luồng kia sẽ **bỏ qua các dòng đang khóa** nên không bao giờ đẩy trùng đơn.
  - Ngay trong transaction ngắn đó, hệ thống chuyển đơn sang trạng thái trung gian **`dispatching`** rồi `COMMIT` để nhả khóa DB trước khi gọi HTTP sang VietShip *(tránh giữ khóa DB suốt thời gian chờ mạng)*. VietShip thành công -> cập nhật `pushed_to_vietship`; VietShip lỗi -> trả lại `processing`.

### 6.3. Hàng đợi thông báo `FIFO` có điều tiết nhịp (Pacing)
- **Mã nguồn:** `_start_notify_consumer_thread()` trong [`ptit-gomdon-middleware/middleware/app/workers/order_consumer.py` (L101-L155)](../ptit-gomdon-middleware/middleware/app/workers/order_consumer.py#L101-L155) và `send_tracking_notification()` trong [`ptit-gomdon-middleware/middleware/app/services/notification_service.py` (L34-L237)](../ptit-gomdon-middleware/middleware/app/services/notification_service.py#L34-L237).
- **Cơ chế:**
  - Sau khi đẩy VietShip thành công, hệ thống đẩy job thông báo vào hàng đợi riêng **`notifications.outbound.queue`** *(tách biệt với hàng đợi đơn hàng theo mô hình Bulkhead để không làm chậm luồng nhận đơn)*.
  - Một luồng Worker riêng lắng nghe với **`prefetch_count=1`** -> tiêu thụ tuần tự từng tin theo đúng thứ tự **FIFO** (đặt trước báo trước).
  - Sau mỗi tin nhắn, luồng nghỉ nhịp `NOTIFY_PACING_SECONDS` (Pacing) để tránh bị Facebook/Zalo giới hạn tần suất (Rate Limit).
  - Kiện gộp nhiều đơn -> hàm `build_tracking_message()` gom thành **duy nhất 1 tin nhắn tổng hợp** gửi vào hội thoại tương tác gần nhất (`find_target_conversation`), chống gửi trùng bằng khóa `NOTIFY_TRACK_<tracking_code>` lưu vào cột `messages.external_message_id` (`UNIQUE`).

---

## 7. Cơ chế `bcrypt`, `JWT` trong Cookie `HttpOnly`, phân quyền RBAC và `X-Internal-API-Key`

### 7.1. Băm mật khẩu `bcrypt` & chống Brute-force
- **Mã nguồn:** `login()` trong [`ptit-gomdon-web/backend/src/controllers/authController.js` (L14-L70)](../ptit-gomdon-web/backend/src/controllers/authController.js#L14-L70).
- `.env` chỉ lưu chuỗi băm `$2b$10$...` (không bao giờ lưu mật khẩu gốc). `bcrypt` tự trộn muối ngẫu nhiên (*salt*) và chạy nhiều vòng lặp tốn chi phí (*cost factor = 10*) để chống dò mật khẩu.
- Khi đăng nhập, kiểm tra bằng `bcrypt.compare()`. Kể cả khi nhập sai `username`, hệ thống vẫn chạy `bcrypt.compare` với `DUMMY_BCRYPT_HASH` (dòng 59) để giữ thời gian phản hồi đồng nhất (chống dò tên tài khoản tồn tại), kết hợp Redis giới hạn sai tối đa **5 lần / 60 giây** (`429 Too Many Requests`).

### 7.2. `JWT` lưu trong Cookie `HttpOnly` + Phân quyền 2 vai trò (RBAC)
- **Mã nguồn:** [`ptit-gomdon-web/backend/src/middleware/authMiddleware.js` (L1-L74)](../ptit-gomdon-web/backend/src/middleware/authMiddleware.js#L1-L74).
- Đăng nhập thành công -> BFF ký **JWT** (`Header.Payload.Signature`) chứa `{ sub: username, role: 'admin' | 'staff', exp: 12h }` bằng `JWT_SECRET`.
- Gắn JWT vào Cookie **`gomdon_token`** thay vì `localStorage`, kèm 2 cờ bảo mật:
  - `httpOnly: true`: JavaScript trên trình duyệt (`document.cookie`) không đọc được -> **chống tấn công XSS đánh cắp token**.
  - `sameSite: 'strict'`: Trình duyệt không tự gửi kèm cookie từ tên miền lạ -> **chống tấn công CSRF**.
- Khi gọi API Web Hub:
  - Tầng 1 (`requireAuth`): xác thực chữ ký JWT bằng `jwt.verify`, thiếu hoặc hết hạn -> **`401 Unauthorized`**.
  - Tầng 2 (`requireAdmin`): các thao tác nhạy cảm (**Gom đợt**, **Đẩy hỏa tốc**, **Replay DLQ**) yêu cầu `role === 'admin'`; tài khoản `staff` gọi vào -> **`403 Forbidden`**.

### 7.3. Khóa nội bộ `X-Internal-API-Key`
- **Mã nguồn:** `require_internal_api_key()` trong [`ptit-gomdon-middleware/middleware/app/core/security.py` (L70-L78)](../ptit-gomdon-middleware/middleware/app/core/security.py#L70-L78).
- Middleware (`:8000`) không quản lý phiên đăng nhập người dùng. Sau khi BFF (`:4000`) đã kiểm tra JWT và `requireAdmin`, BFF gọi sang Middleware (`/internal/*`, `/admin/dlq/replay`) có kẹp header `X-Internal-API-Key`. Ai gọi thẳng cổng `8000` bỏ qua BFF sẽ bị chặn **`401 Unauthorized`**.

### 7.4. Cách xem trực quan trên máy
- Đăng nhập Web Hub -> bấm `F12` -> tab **Application** -> **Cookies** -> `http://localhost:3000` -> kiểm tra cookie `gomdon_token` có dấu tích ở cột **HttpOnly** và **SameSite = Strict**.
