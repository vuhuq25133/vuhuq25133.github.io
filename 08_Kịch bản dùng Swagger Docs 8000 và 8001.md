# KỊCH BẢN DÙNG SWAGGER DOCS `:8000/docs` VÀ MOCK VIETSHIP `:8001/docs` (BẢN LÀM MỚI)

> **Phạm vi:** Tổng hợp và làm mới toàn bộ hướng dẫn thao tác trực tiếp trên **Swagger UI hợp nhất (`http://127.0.0.1:8000/docs`)** và **Mock VietShip Swagger (`http://127.0.0.1:8001/docs`)** từ các tài liệu kiểm thử cũ (`04`, `06`, `07`), đã hiệu đính 100% khớp mã nguồn hiện tại (sửa đúng `/api/health` ở `:8001`, bỏ các file `oldtests/` cũ, ghi rõ toàn bộ quy tắc **Authorize / Cookie / HMAC**).
> **Khởi động trước khi dùng:** Chạy `.\ptit-gomdon-middleware\bin\start-all.ps1 -NoTunnel` (khi demo offline tại nhà A2 / phòng bảo vệ).

---

## PHẦN 1. QUY TẮC VÀNG TRƯỚC KHI BẤM *TRY IT OUT* (NOTE AUTHORIZE, COOKIE & HMAC)

> **Trả lời nhanh câu hỏi "Có cần Authorize trước không?":**
> - **Trên `:8000/docs`:** **TÙY NHÓM API** – có tới **3 cơ chế xác thực khác nhau** (xem bảng dưới). Bấm nhầm kiểu xác thực sẽ dính `401` hoặc `403`!
> - **Trên `:8001/docs` (Mock VietShip):** **KHÔNG CẦN Authorize, KHÔNG CẦN đăng nhập**, gọi thẳng trực tiếp.

| Nhóm API trên Swagger | Máy chủ xử lý | Cần bấm nút `Authorize`? | Cần làm gì TRƯỚC khi bấm *Try it out*? |
|---|---|---|---|
| **Nhóm `11` (`GET /health`, `GET /api/health`)** & **Nhóm `1` (`Landing Page`)** | `:8000` & `:4000` | **Không** | Gọi thẳng được ngay (Landing Page chỉ bị chặn nếu spam quá `20 req/60s` hoặc gửi trùng trong `30s`). |
| **Nhóm `7, 8, 9` (`/api/auth/*`, `/api/conversations/*`, `/api/orders/*`)** | **Web BFF `:4000`** | **Không** *(dùng Cookie JWT)* | **Bắt buộc đăng nhập trước** tại Nhóm `7` -> `POST /api/auth/login` (`admin` / `Admin@2026` hoặc `staff` / `Staff@2026`). Trình duyệt tự lưu Cookie `gomdon_token` (`HttpOnly; SameSite=Strict`). |
| **Nhóm `10` – API nội bộ Middleware (`/admin/dlq/replay`, `/internal/*`)** | **Middleware `:8000`** | **CÓ – BẮT BUỘC** | **Bấm nút `Authorize` (ổ khóa góc trên phải `:8000/docs`)** -> dán đúng giá trị `INTERNAL_API_KEY` trong `ptit-gomdon-middleware/middleware/.env` -> bấm **Authorize** -> **Close**. |
| **Nhóm `2, 3, 4, 5, 6` (Webhook FB, Zalo, Shopee, TikTok, VietShip Callback)** | **Middleware `:8000`** | **Không** *(dùng chữ ký HMAC)* | Yêu cầu header chữ ký **`HMAC-SHA256`** tính trên raw body (`X-Hub-Signature-256` cho FB; `X-Webhook-Signature` cho 4 kênh còn lại). Bấm thẳng không chữ ký sẽ trả **`403 Forbidden`** (rất tiện để demo chống giả mạo Webhook!). |
| **Toàn bộ `:8001/docs` (Mock VietShip)** | **Mock VietShip `:8001`** | **Không** | Gọi thẳng trực tiếp; riêng `/advance` server `:8001` **tự ký `HMAC-SHA256`** rồi bắn callback sang `:8000`. |

### 3 lưu ý sống còn tránh lỗi vặt khi demo trực tiếp trước thầy
1. **Khớp Host để không bị chặn Cookie `SameSite=Strict`:**
   - Luôn mở trình duyệt bằng **`http://127.0.0.1:8000/docs`** *(khuyên dùng)* và giữ ô **Servers** ở nhóm `7–11` là **`http://127.0.0.1:4000`** (mặc định).
   - Nếu lỡ mở bằng `http://localhost:8000/docs` thì **phải đổi ô Servers** của API nhóm `7–11` sang `http://localhost:4000`, nếu không Cookie sẽ không được gửi kèm và bị trả `401`.
2. **Đường dẫn Replay DLQ trên `:8000/docs`:**
   - Khi demo phục hồi DLQ trên Swagger `:8000/docs`, **hãy dùng `POST /admin/dlq/replay`** (sau khi đã bấm **Authorize** nhập `INTERNAL_API_KEY`).
   - **Không bấm** dòng `POST /api/admin/replay-dlq` trên Swagger (vì đường dẫn thật trên BFF `adminRoutes.js` là `POST /api/admin/dlq/replay`; file spec `bffOpenApiSpec.js` đang ghi lệch tên).
3. **Đơn cũ sau khi khởi động lại Mock VietShip `:8001`:**
   - `DB_ORDERS` trên `:8001` lưu trong RAM. Nếu muốn bấm `/advance` cho 1 đơn đã đẩy từ trước khi restart `:8001`, chỉ cần truyền rõ **`target_status`** trong JSON body (VD: `{"target_status": "packed"}` hoặc `{"target_status": "returned"}`) kèm `order_id` là mã `VS_...` hoặc `VNPOST_VS_...` thì Mock vẫn xử lý và bắn callback ký HMAC bình thường.

---

## PHẦN 2. KỊCH BẢN THAO TÁC TRÊN SWAGGER `:8000/docs` (11 NHÓM)

Mở **`http://127.0.0.1:8000/docs`** *(cũng có thể vào `http://localhost:4000/api-docs`, sẽ tự redirect sang `:8000/docs`)*.

### Kịch bản 8000-A – Kiểm tra sức khỏe hệ thống *(không cần Authorize / Login)*
1. Mở nhóm **`11. Hệ thống (Health)`**:
   - Gọi **`GET /health`** (`:8000`) -> kỳ vọng **`200 OK`**, trả `"db_status": "connected"` và `"db_latency_ms"` (chạy `SELECT 1` thật tới PostgreSQL).
   - Gọi **`GET /api/health`** (`:4000`) -> kỳ vọng **`200 OK`** (`"service": "gomdon-backend"`).
2. *(Tùy chọn demo chịu lỗi)* Tắt tạm Postgres (`docker stop gomdon_postgres`) -> gọi lại `GET /health` trả **`503 degraded`** -> bật lại (`docker start gomdon_postgres`, chờ 5s) -> tự hồi phục **`200 OK`** không cần khởi động lại FastAPI.

---

### Kịch bản 8000-B – Bảo mật `401`, Đăng nhập Cookie JWT, Tìm kiếm / Phân trang, Che PII & RBAC `403`
1. **Chứng minh chặn `401` khi chưa đăng nhập:**
   - Mở nhóm **`9. Web Hub - Đơn hàng, Phân trang & KPI`** -> gọi **`GET /api/orders`** -> kỳ vọng **`401 Unauthorized`**.
2. **Đăng nhập lấy Cookie JWT `HttpOnly; SameSite=Strict`:**
   - Mở nhóm **`7. Web Hub - Xác thực (Auth)`** -> gọi **`POST /api/auth/login`** với:
     ```json
     { "username": "admin", "password": "Admin@2026" }
     ```
   - Kỳ vọng **`200 OK`**, `"role": "admin"`. Gọi tiếp **`GET /api/auth/me`** -> **`200 OK`** (xác nhận Swagger đã tự giữ Cookie qua `withCredentials: true`).
3. **Test Phân trang, Sắp xếp whitelist & Tìm kiếm Substring trên `GET /api/orders`:**

   | Ca test | Tham số nhập trên Swagger | Kết quả kỳ vọng |
   |---|---|---|
   | **Phân trang** | `page=1`, `limit=5` (rồi đổi `page=2`) | Trả đúng 5 đơn/trang, không trùng `id`, đủ `total` / `totalPages`, SĐT bị che dạng `0915***322`. |
   | **Sắp xếp** | `sortBy=total_amount`, `sortDir=asc`, `limit=10` | Đơn sắp tăng dần theo tổng COD (whitelist `ORDER_SORT_COLUMNS` chống SQLi). |
   | **Tìm ngày/giờ VN** | `q=12/12` hoặc `q=17:49`, `searchBy=date` (hoặc `all`) | Khớp chính xác đơn theo giờ Việt Nam (`Asia/Ho_Chi_Minh`). |
   | **Tìm mã / SKU / vận đơn** | `q=AW-HOOD` (`sku`) hoặc `q=VNPOST` (`tracking`) | Lọc chính xác chuỗi con không phân biệt hoa/thường. |
   | **Lọc kết hợp** | `channel=facebook`, `status=pushed_to_vietship` | Trả đúng đơn FB đã đẩy VietShip, `total` cập nhật theo bộ lọc. |

4. **Đối chiếu Che SĐT danh sách vs Hiện đủ chi tiết đơn:**
   - Lấy 1 `id` từ kết quả `GET /api/orders` (SĐT đang bị che `0915***322`) -> gọi **`GET /api/orders/{orderId}`** -> kỳ vọng **`200 OK`**, trả **đủ 10 số điện thoại**.
5. **Đối chiếu KPI Tầng Gold:**
   - Gọi **`GET /api/orders/gold-summary`** -> trả đủ `totals` (từ `v_orders_by_channel`), `chat_conversion` (từ `v_chat_conversion_rate`), `vietship_sync` (từ `v_sync_audit_summary`) và `unique_customers`.
6. **Chứng minh phân quyền RBAC (`staff` bị `403 Forbidden`):**
   - Gọi **`POST /api/auth/logout`**, sau đó gọi **`POST /api/auth/login`** bằng `staff` / `Staff@2026`.
   - Gọi thử **`POST /api/orders/batch/dispatch`** hoặc **`POST /api/orders/{orderId}/express-push`** -> kỳ vọng **`403 Forbidden`**.
   - Đăng xuất và đăng nhập lại bằng **`admin` / `Admin@2026`** sau khi test xong.

---

### Kịch bản 8000-C – Khóa nội bộ `X-Internal-API-Key` (`401` -> bấm Authorize -> `200`)
1. Mở nhóm **`10. Nội bộ & Quản trị (Admin / Internal)`** -> khi **CHƯA bấm Authorize**, gọi **`GET /internal/batches/pending-summary`** -> kỳ vọng **`401 Unauthorized`** (`Thiếu hoặc sai khóa X-Internal-API-Key`).
2. Bấm nút **Authorize** ở góc trên phải trang `:8000/docs` -> dán giá trị `INTERNAL_API_KEY` (lấy trong `ptit-gomdon-middleware/middleware/.env`) -> bấm **Authorize** -> **Close**.
3. Gọi lại **`GET /internal/batches/pending-summary`** -> kỳ vọng **`200 OK`** kèm số đơn chờ gom, dự kiến số kiện tiết kiệm và đồng hồ đếm ngược Cut-off (`11:30 / 16:30 / 21:00`).

---

### Kịch bản 8000-D – Chứng minh chặn Webhook giả mạo (`403 Forbidden`)
1. Mở bất kỳ cổng nào ở Nhóm `4` (**`POST /inbound/shopee/webhook`**), Nhóm `5` (**`POST /inbound/tiktok/webhook`**) hoặc Nhóm `6` (**`POST /inbound/vietship/status`**).
2. Bấm **Try it out -> Execute** với payload mẫu mặc định (không có header `X-Webhook-Signature` hợp lệ).
3. **Kỳ vọng:** Trả ngay **`403 Forbidden`** (`Chữ ký ... không hợp lệ`), tuyệt đối không ghi rác vào tầng Bronze `raw_orders`.

---

### Kịch bản 8000-E – Demo Trọn vòng DLQ & Replay trên `:8000/docs` *(Phối hợp với Tùng)*
1. **Dọn sạch DLQ cũ (nếu cần):** Vào RabbitMQ UI (`http://localhost:15672` – `admin` / `RabbitAdmin@2026`) -> Queues -> `orders.dlq.queue` -> **Purge Messages** (`Ready = 0`).
2. **Bắn 1 đơn Shopee có SKU lạ (`SP-TEST-DLQ-999`) để ép lỗi `UNMAPPED_SKU`:**
   Chạy trong PowerShell tại `d:\a00_ĐỒ ÁN TỐT NGHIỆP\ptit-gomdon-middleware\middleware`:
   ```powershell
   .\.venv\Scripts\python.exe -c "
   import json, hmac, hashlib, urllib.request
   from app.core.config import settings
   body = json.dumps({
       'shop_id': 10001, 'order_sn': 'SP_DLQ_DEMO_01', 'order_status': 'READY_TO_SHIP',
       'buyer_user': {'name': 'Nguyen Test DLQ', 'phone': '0905123456'},
       'recipient_address': {'full_address': '12 Chua Boc, Dong Da', 'city': 'Ha Noi'},
       'item_list': [{'item_name': 'Ao Test DLQ', 'item_sku': 'SP-TEST-DLQ-999', 'model_quantity_purchased': 1, 'model_discounted_price': 850000}],
       'total_amount': 850000
   }).encode('utf-8')
   sig = 'sha256=' + hmac.new(settings.SHOPEE_WEBHOOK_SECRET.encode(), body, hashlib.sha256).hexdigest()
   req = urllib.request.Request('http://127.0.0.1:8000/inbound/shopee/webhook', data=body, headers={'Content-Type': 'application/json', 'X-Webhook-Signature': sig})
   print(urllib.request.urlopen(req).read().decode('utf-8'))
   "
   ```
3. **Quan sát (~7 giây):**
   - Terminal Worker chạy Retry `1s -> 2s -> 4s` rồi đẩy sang `orders.dlq.queue`.
   - RabbitMQ UI: `orders.dlq.queue` có `Ready = 1` *(muốn soi JSON bên trong, chọn **Get messages** với Ack mode **`Nack message requeue true`** để không mất tin)*.
   - pgweb (`http://localhost:8081`): `raw_orders` có `process_status = 'failed'` kèm `error_message` báo rõ `UNMAPPED_SKU`.
4. **Sửa nguyên nhân gốc trên pgweb (tab Query):**
   ```sql
   INSERT INTO sku_mappings (source_channel, source_sku, standard_sku)
   VALUES ('shopee', 'SP-TEST-DLQ-999', 'AW-HOOD-WWLH-L')
   ON CONFLICT (source_channel, source_sku) DO UPDATE SET standard_sku = EXCLUDED.standard_sku;
   ```
5. **Bấm Replay ngay trên Swagger `:8000/docs`:**
   - Đảm bảo đã bấm **Authorize** (`INTERNAL_API_KEY`).
   - Mở Nhóm `10` -> **`POST /admin/dlq/replay`** -> **Try it out -> Execute**.
   - **Kỳ vọng:** Trả `200 OK` (`replayed_count: 1`, `replayed_items: ["10001:SP_DLQ_DEMO_01"]`); `orders.dlq.queue` về `0`; `raw_orders` chuyển `'processed'`; đơn xuất hiện trên Web Hub với SKU chuẩn `AW-HOOD-WWLH-L` và mã vận đơn `VNPOST_VS_...`.
6. **SQL dọn sạch bản ghi test sau khi demo (chạy trên pgweb nếu cần):**
   ```sql
   DELETE FROM sync_audit_logs WHERE order_id IN (SELECT id FROM orders WHERE source_order_id = '10001:SP_DLQ_DEMO_01');
   DELETE FROM orders WHERE source_order_id = '10001:SP_DLQ_DEMO_01';
   DELETE FROM raw_orders WHERE source_order_id = '10001:SP_DLQ_DEMO_01';
   DELETE FROM sku_mappings WHERE source_channel = 'shopee' AND source_sku = 'SP-TEST-DLQ-999';
   ```

---

## PHẦN 3. KỊCH BẢN THAO TÁC TRÊN MOCK VIETSHIP `:8001/docs` (LUỒNG NGƯỢC 2 CHIỀU)

Mở **`http://127.0.0.1:8001/docs`** *(không cần Authorize, không cần đăng nhập)*.

### Danh sách 5 endpoint thực tế trên `:8001/docs`
| Endpoint | Tác dụng |
|---|---|
| `GET /api/health` | Kiểm tra Mock VietShip đang sống *(chú ý là `/api/health`, không phải `/health`)* |
| `GET /api/v1/orders` | Xem danh sách toàn bộ vận đơn VietShip đang giữ trên RAM (`vietship_order_id`, `tracking_code`, `status`, `status_history`) |
| `POST /api/v1/orders` | Nhận đẩy đơn lẻ từ Middleware (`X-Idempotency-Key` chống tạo trùng) |
| `POST /api/v1/orders/batch` | Nhận đẩy lô gom kiện từ Middleware (`X-Idempotency-Key = batch_id`) |
| **`POST /api/v1/orders/{order_id}/advance`** | **Nút demo chính:** đẩy trạng thái tiến 1 chặng (`packed -> shipping -> delivered`) hoặc ép sang `target_status` (`returned`) và **tự ký `HMAC-SHA256` bắn callback ngược về `:8000/inbound/vietship/status`** |

---

### Kịch bản 8001-V1 – Đẩy trạng thái ngược tuần tự (`packed -> shipping -> delivered`)
1. Lấy mã `VS_...` (hoặc `VNPOST_VS_...`) của 1 đơn ở trạng thái `Đã đẩy VietShip` từ Web Hub `:3000` (hoặc từ `GET /api/v1/orders` ngay trên `:8001/docs`).
2. Mở **`POST /api/v1/orders/{order_id}/advance`** -> **Try it out** -> dán `order_id`, body để `{}` hoặc `{"note": "Đang giao giờ hành chính"}` -> bấm **Execute** **3 lần liên tiếp** (và thử lần 4):
   - Lần 1: `pushed_to_vietship -> packed` (`callback_http_status: 200`).
   - Lần 2: `packed -> shipping`.
   - Lần 3: `shipping -> delivered`.
   - Lần 4: trả `"status": "already_terminal"`.
3. **Mở Web Hub (`http://localhost:3000`) kiểm chứng đồng bộ 4 vị trí:**
   - Tab **Đơn hàng gom:** Badge đổi `Đã đóng gói -> Đang giao hàng -> Đã giao`.
   - Tab **Hộp thư Chat (Cột 1 & Cột 2, nếu đơn FB/Zalo):** Badge cập nhật & tin nhắn báo trạng thái tự hiện trong khung chat (không lặp tin).
   - **Cột 3 (Phiếu đơn hàng):** Khóa form không cho nhân viên sửa tay đơn đã bàn giao VietShip.

---

### Kịch bản 8001-V2 – Đồng bộ ngược kiện gộp (`BATCH_...` nhiều đơn chung `tracking_code`)
1. Trên Web Hub (`admin`), gom 2 đơn FB + Zalo cùng khách & cùng địa chỉ thành 1 kiện (`Gộp 2 đơn`, dùng chung 1 `vietship_order_id` `VS_...`).
2. Trên `:8001/docs`, gọi **`POST /api/v1/orders/{vs_id}/advance`** 1 lần (`packed`) -> thêm 1 lần (`shipping`).
3. **Kỳ vọng:** **Cả 2 đơn** đều đổi trạng thái đồng loạt trên bảng; khách chỉ nhận **đúng 1 tin nhắn tổng hợp** cho mỗi chặng (`Kiện gộp 2 đơn hàng (ORD_..., ORD_...)`).

---

### Kịch bản 8001-V3 – Chứng minh Máy trạng thái 1 chiều (chặn đi lùi & chặn trùng)
1. Với 1 đơn đang ở trạng thái **`shipping`**, gọi `POST /api/v1/orders/{vs_id}/advance` với body:
   ```json
   { "target_status": "packed", "note": "Test gui lui trang thai" }
   ```
2. **Kỳ vọng:**
   - Nếu `packed` đã từng nhận trước đó: tầng Bronze chặn ngay bằng `DUPLICATE_SKIPPED` (`< 10 ms`).
   - Nếu nhảy thẳng `pushed_to_vietship -> shipping` rồi mới bắn `packed`: hàm `can_transition_status()` bỏ qua chuyển trạng thái, đơn giữ nguyên `shipping` và không gửi tin nhắn sai cho khách.

---

### Kịch bản 8001-V4 – Hoàn hàng (`returned`) tự động nhả tồn kho & trừ doanh thu Gold
1. Mở Landing Page (`http://127.0.0.1:8000/`), chọn 1 SKU và ghi nhớ số tồn khả dụng hiện tại (VD: `Còn 18 sản phẩm`), đặt mua **2 cái** -> tồn giảm ngay còn `16`, đơn lên `pushed_to_vietship` kèm mã `VS_...`, thẻ KPI `gross_revenue` tăng `+X`.
2. Trên `:8001/docs`, gọi **`POST /api/v1/orders/{vs_id}/advance`** với body:
   ```json
   { "target_status": "returned", "note": "Khach khong nhan hang - test hoan ton" }
   ```
3. **Kỳ vọng (ăn điểm cực mạnh khi demo trước thầy!):**
   - Web Hub (`http://localhost:3000`): Đơn chuyển badge đỏ **`Hoàn hàng`**, thẻ KPI **`gross_revenue` tự trừ đúng `-X`** (cập nhật ngay trên Gold View `v_orders_by_channel`).
   - Tải lại Landing Page (`F5` tại `http://127.0.0.1:8000/`): tồn khả dụng của SKU đó **tự động cộng trả lại đúng `+2` (về lại `18`)**.
   - `pgweb` (`http://localhost:8081` -> View `v_sync_audit_summary`): thấy rõ lượt `vietship_status_callback` tăng lên.

---

## PHẦN 4. LỆNH CHẠY BỘ KIỂM THỬ TỰ ĐỘNG HIỆN HÀNH (ĐÃ BỎ `oldtests/`)

Chạy nhanh từ thư mục gốc `d:\a00_ĐỒ ÁN TỐT NGHIỆP` (khi thầy yêu cầu kiểm chứng tự động):

```powershell
# 1. Bộ 15 ca Báo cáo Mục 2.7 (độc lập 100%, 15/15 PASS)
& ".\ptit-gomdon-middleware\middleware\.venv\Scripts\python.exe" -m unittest discover -s ".\ptit-gomdon-middleware\other\tests" -p "test_report_27*.py" -v

# 2. Bộ đánh giá độc lập Hold-out 50 kịch bản (Micro-Precision 96,89% / Micro-F1 92,18% / 0,41 ms/tin)
& ".\ptit-gomdon-middleware\middleware\.venv\Scripts\python.exe" ".\ptit-gomdon-middleware\other\tests\eval_extractor_holdout.py"

# 3. Bộ 22 ca kiểm thử Web Hub BFF (Node.js - 22/22 PASS)
node ".\ptit-gomdon-web\backend\tests\test_p2_security.js"
node ".\ptit-gomdon-web\backend\tests\test_changB_vietship_notify.js"
node ".\ptit-gomdon-web\backend\tests\test_p0_phone_sync.js"
```
