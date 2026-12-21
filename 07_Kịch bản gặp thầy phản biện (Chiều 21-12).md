# KỊCH BẢN GẶP THẦY PHẢN BIỆN (CHIỀU THỨ 2 – 21/12)

> **Giảng viên phản biện:** `GVC.TS. Vũ Văn Thỏa` (Chủ tịch Hội đồng 10 – Bộ môn Công nghệ phần mềm)
> **Thời gian & Địa điểm:** **14h00 Thứ 2 (21/12/2026) – Nhà A2 (PTIT)**
> **Tính chất buổi gặp:** Gặp phản biện trước ngày bảo vệ chính thức (`25/12`) để thầy xem quyển báo cáo, kiểm tra sản phẩm chạy thật, hỏi nhẹ từng thành viên (xác nhận tự làm) và **góp ý chỉnh sửa báo cáo/slide**. *Chưa bắt buộc có slide hoàn thiện – giữ tâm lý thoải mái, nói rõ bản chất, không cần học vẹt công thức.*

---

## 1. CHECKLIST CHUẨN BỊ LÚC 13h45 (TRƯỚC KHI VÀO PHÒNG)

### A. Đồ mang theo
- **Quyển báo cáo bản cứng** (theo dặn dò của thầy Dũng).
- **Sổ & bút** để ghi lại toàn bộ góp ý của thầy Thỏa về quyển báo cáo và slide.
- Laptop sạc đầy pin + sạc dự phòng (nếu cần).

### B. Khởi chạy sẵn toàn bộ hệ thống (chạy Offline không phụ thuộc mạng trường)
Mở PowerShell tại `d:\a00_ĐỒ ÁN TỐT NGHIỆP` và chạy đúng 1 lệnh:
```powershell
.\ptit-gomdon-middleware\bin\start-all.ps1 -NoTunnel
```
*(Dùng `-NoTunnel` để tắt ngrok, không phụ thuộc Wi-Fi trường nhưng vẫn bật sẵn Zalo Bridge `:5000` nếu cần bắn `/zalo/simulate`.)*

### C. Mở sẵn 5 tab trình duyệt theo đúng thứ tự bấm
1. **Tab 1 – Web Hub (`http://localhost:3000`):** Đăng nhập sẵn bằng tài khoản **`Admin`** (nhớ sẵn cả tài khoản `Staff` để đổi nếu thầy muốn xem phân quyền RBAC).
2. **Tab 2 – Landing Page AW Store (`http://127.0.0.1:8000/`):** Để bấm đặt thử 1 đơn chạy thật tại chỗ.
3. **Tab 3 – Swagger UI (`http://127.0.0.1:8000/docs`):** Mở sẵn để show tài liệu API / `POST /admin/dlq/replay` nếu thầy hỏi.
4. **Tab 4 – Mock VietShip (`http://127.0.0.1:8001/docs`):** Mở sẵn mục `POST /api/v1/orders/{order_id}/advance` để demo trạng thái giao hàng ngược.
5. **Tab 5 – pgweb (`http://localhost:8081`):** Mở sẵn để show 3 tầng dữ liệu `raw_orders` (Bronze) – `orders` (Silver) – `Views` (Gold) nếu thầy hỏi về chữ `Lakehouse`.

### D. Mở sẵn VS Code & Terminal test tự động
- Mở sẵn VS Code tại workspace `d:\a00_ĐỒ ÁN TỐT NGHIỆP`.
- Gõ sẵn lệnh sau vào Terminal (**chưa bấm Enter**, lúc thầy hỏi kiểm thử chỉ bấm Enter chạy ra `15/15 OK` trong ~1 giây):
```powershell
& ".\ptit-gomdon-middleware\middleware\.venv\Scripts\python.exe" -m unittest discover -v -s ".\ptit-gomdon-middleware\other\tests" -p "test_report_*.py"
```

---

## 2. KỊCH BẢN TRÌNH BÀY & DEMO THỰC CHIẾN (~6 PHÚT – KHÔNG CẦN SLIDE)

> **Nguyên tắc:** Không đọc thuộc lòng, vừa nói vừa chỉ thẳng vào quyển báo cáo / màn hình Web Hub. Chia đều cơ hội để cả 3 bạn đều có tiếng nói trước thầy.

### Bước 1 – Mở màn & Giới thiệu tổng quan (~1,5 phút – **Hùng** nói)
Đưa quyển báo cáo bản cứng cho thầy và tóm tắt đúng 3 ý:
1. **Bài toán:** Cửa hàng bán lẻ hiện bán đồng thời trên **5 kênh** (Landing Page, Facebook Messenger, Zalo, Shopee, TikTok Shop). Đơn hàng bị rời rạc, đặc biệt kênh chat có thông tin nằm lẫn trong tin nhắn phi cấu trúc nên nhân viên sao chép tay dễ trùng đơn, sai SKU và lệch tồn kho.
2. **Giải pháp:** Nhóm xây dựng **Nền tảng Data Lakehouse gom đơn đa nền tảng** gồm:
   - Tầng **Middleware hướng sự kiện** (`FastAPI – RabbitMQ – Redis – PostgreSQL`) lưu dữ liệu theo **mô hình Lakehouse gọn nhẹ 3 tầng (Bronze – Silver – Gold Views)**.
   - Giao diện **Web Hub (`React + Node.js BFF`)** để nhân viên quản lý hội thoại, chốt đơn, gom kiện và theo dõi KPI.
   - Đồng bộ 2 chiều với dịch vụ vận chuyển **VietShip**.
3. **Phân công 3 thành viên** *(nói ngắn gọn để thầy nắm ngay ai làm gì)*:
   - **Hùng:** Lõi Middleware (Landing Page, FB/Zalo, bộ bóc tách tiếng Việt & Redis, tồn kho chống deadlock, gom đợt Cut-off, CSDL 3 tầng) và giao diện Web Hub.
   - **Tùng:** Luồng 2 sàn Shopee/TikTok, hạ tầng RabbitMQ (Retry/DLQ/Replay) và đối tác VietShip (đẩy đơn & callback trạng thái ngược).
   - **Tuấn:** Bảo mật 5 lớp (JWT Cookie, RBAC, HMAC-SHA256, Internal Key, PII/SQLi) và toàn bộ bộ kiểm thử tự động (Python + Node.js + đánh giá Hold-out).

---

### Bước 2 – Demo 3 cảnh đắt giá nhất (~4,5 phút)

#### Cảnh 1 – Kênh dữ liệu chuẩn: Landing Page tự động đẩy VietShip *(~1 phút – **Hùng** thao tác)*
1. Chuyển sang **Tab 2 (`:8000/`)** → chọn 1 sản phẩm, điền thông tin và bấm **Đặt hàng**.
2. Chuyển sang **Tab 1 (Web Hub -> Tab Đơn hàng gom)** → chỉ cho thầy thấy đơn vừa đặt tự động nhảy vào với trạng thái **`Đã đẩy VietShip`** và có sẵn mã vận đơn `VNPOST_VS_...`.
3. *Nói kèm 1 câu:* Nếu khách bấm đặt trùng y hệt trong 30 giây, khóa Redis `SETNX` sẽ chặn ngay `HTTP 429` chống click đúp; đồng thời tồn kho được khóa theo mã SKU nên không bao giờ bán âm kho.

#### Cảnh 2 – Kênh hội thoại -> Đơn nháp -> Chốt giữ kho -> Gom đợt / Hỏa tốc *(~2 phút – **Hùng** thao tác)*
1. Tại **Tab 1 (Web Hub -> Tab Hộp thư Chat 3 cột)**:
   - Chỉ Cột 2 (lịch sử tin nhắn 2 chiều) và Cột 3 (Phiếu đơn nháp).
   - Chỉ **4 ô tiến độ (SĐT – Địa chỉ – Sản phẩm – Kích cỡ)** do bộ bóc tách tiếng Việt tự gom qua nhiều lượt nhắn trên Redis, kèm **cảnh báo xung đột** nếu khách nhắn SĐT/địa chỉ mới khác thông tin cũ.
2. Bấm **Chốt đơn** → đơn chuyển sang `Chờ gom đợt` (`processing`) và trừ giữ tồn kho.
3. Qua **Tab Đơn hàng gom**:
   - Chỉ thanh **Đợt gom vận chuyển (11:30 / 16:30 / 21:00)** và cảnh báo tách kiện nếu 1 khách đặt 2 địa chỉ khác nhau.
   - Bấm **Gom & Đẩy đợt ngay** (hoặc **Đẩy Hỏa tốc**) → hệ thống sinh mã vận đơn VietShip; chỉ vào nhãn **`Gộp 2 đơn`** (cùng khách & cùng địa chỉ giữa FB + Zalo sẽ dùng chung 1 `tracking_code` nhưng vẫn giữ tách doanh thu từng kênh).

#### Cảnh 3 – Luồng ngược VietShip, KPI tầng Gold & Kiểm thử *(~1,5 phút – **Tùng** & **Tuấn** tiếp lời)*
1. **Tùng (Luồng ngược & Gold KPI):**
   - Chỉ **4 thẻ KPI tầng Gold** trên đầu Web Hub (tổng hợp trực tiếp từ 3 SQL Views, cập nhật tức thì).
   - Mở **Tab 4 (Mock VietShip `:8001/docs`)** chạy thử `/advance` chuyển trạng thái 1 đơn sang `shipping` / `returned` → quay về Tab 1 thấy trạng thái cập nhật ngược theo quy tắc một chiều (và nếu `returned`, hệ thống tự hoàn tồn kho + tự trừ doanh thu trên Gold View).
2. **Tuấn (Bảo mật & Kiểm thử):**
   - Nhắc nhanh phân quyền **RBAC**: tài khoản `Staff` chỉ được chat và chốt/hủy đơn nháp; các nút **Gom đợt, Đẩy Hỏa tốc, Replay DLQ** bị chặn `403 Forbidden`, chỉ `Admin` mới chạy được.
   - Chuyển sang **VS Code**, bấm `Enter` chạy bộ test `test_report_*.py` → hiển thị **15/15 PASS trong ~1 giây**.

---

## 3. BẢN ĐỒ MỞ FILE CODE TRONG 3 GIÂY (NẾU THẦY HỎI "CODE CHỖ NÀY ĐÂU?")

| Nếu thầy hỏi về... | Ai trả lời | Mở ngay file này trong VS Code |
|---|---|---|
| **Tồn kho & Chống Deadlock** | **Hùng** | `middleware/app/services/inventory_service.py` (`L28–L48`: `sorted_skus` + `pg_advisory_xact_lock`) |
| **Gom đợt Cut-off & Gộp kiện** | **Hùng** | `middleware/app/workers/batch_scheduler.py` (`pg_try_advisory_lock`) & `middleware/app/services/batch_dispatcher/dispatch.py` (`FOR UPDATE SKIP LOCKED`) |
| **Bóc tách Tiếng Việt & Redis** | **Hùng** | `middleware/app/services/chat_extractor/` & `middleware/app/services/draft_context_service/` |
| **3 tầng Lakehouse (Bronze–Silver–Gold)** | **Hùng** | `middleware/init_db.sql` (10 bảng + 3 Gold Views) hoặc mở Tab 5 `pgweb :8081` |
| **Shopee / TikTok & Cô lập SĐT che** | **Tùng** | `middleware/app/workers/handlers/marketplace_handler.py` & `middleware/app/services/silver_service/phone_sku.py` |
| **RabbitMQ Retry `1s->2s->4s` & DLQ Replay** | **Tùng** | `middleware/app/workers/order_consumer.py` & `middleware/app/core/rabbitmq_client.py` |
| **VietShip Callback 1 chiều** | **Tùng** | `middleware/app/services/vietship_status_service.py` (`can_transition_status`) |
| **Bảo mật JWT Cookie, RBAC, HMAC** | **Tuấn** | `ptit-gomdon-web/backend/src/middleware/authMiddleware.js` & `middleware/app/core/security.py` |
| **Bộ kiểm thử Báo cáo 2.7 & Hold-out** | **Tuấn** | `other/tests/test_report_27*.py` & `other/tests/eval_extractor_holdout.py` |

---

## 4. HỎI ĐÁP RÚT GỌN THEO TỪNG MỤC (BẢN DỄ NHỚ – TRẢ LỜI 15–25 GIÂY/Ý)

> *Mẹo: Bản này chia theo đúng mã mục `Chung` + `1, 2, 3, 5, 6, 7, 10, 12` (Hùng) và `4, 8, 9` (Tùng), `11, 13, 14` (Tuấn) giống file `02` và `05`. Thầy hỏi tới đâu trả lời gọn tới đó, không cần tự kể sâu.*

### Câu hỏi chung (`C1–C6` – Cả nhóm cùng nắm)
- **Tóm tắt hệ thống (`C1`):** Thu thập đơn từ 5 kênh bằng Middleware hướng sự kiện (`FastAPI – RabbitMQ – Redis – PostgreSQL`), chuẩn hóa theo 3 tầng Bronze – Silver – Gold Views, quản trị trên Web Hub và đồng bộ 2 chiều với VietShip.
- **Chữ `Lakehouse` (`C2`):** Áp dụng mô hình **Lakehouse gọn nhẹ (Lightweight Lakehouse)** 3 tầng trên PostgreSQL + `JSONB` (Bronze = `raw_orders`, Silver = 9 bảng ACID, Gold = 3 SQL Views) để tối ưu độ trễ thực thi cho cửa hàng SME; khi dữ liệu lớn có thể tách tầng Bronze sang Object Storage/Iceberg mà không đổi nghiệp vụ.
- **Tách 2 server FastAPI `:8000` & BFF `:4000` (`C3`):** Tách tải & trách nhiệm – Python chuyên nhận Webhook, bóc tách tiếng Việt, xử lý Worker; Node.js BFF phục vụ riêng giao diện nhân viên (Cookie JWT, RBAC, lọc/tìm kiếm, che SĐT) để đơn sàn đổ về không làm chậm thao tác nhân viên.
- **Phân công 3 người (`C4`):** Hùng làm lõi Middleware + CSDL 3 tầng + Web Hub; Tùng làm Shopee/TikTok + RabbitMQ/DLQ + VietShip chiều đi/ngược; Tuấn làm bảo mật 5 lớp + toàn bộ kiểm thử Python/Node.js.

### Phần của Hùng – Theo đúng 8 mục (`1 -> 2 -> 3 -> 5 -> 6 -> 7 -> 10 -> 12`)
- **Mục 1 – Landing Page:**
  - Chống F12 sửa giá: Server luôn tự tra giá chuẩn từ danh mục `PRODUCT_CATALOG` (290 SKU), không tin giá client gửi lên.
  - Chống bấm đúp 30s: Khóa Redis `SETNX` theo `SĐT + SKU + số lượng` (trả `429`); nếu Redis tắt thì tự fallback cho qua nhưng vẫn còn chốt chặn `UNIQUE` ở PostgreSQL.
- **Mục 2 – Facebook Messenger:**
  - Route Webhook dùng `async def` + `run_in_threadpool` để đọc `await request.body()` kiểm tra chữ ký `X-Hub-Signature-256` mà không block event loop; gọi Graph API lấy tên/avatar đặt **ngoài** `db_transaction` để không giữ khóa DB khi chờ mạng.
  - *(Lưu ý Vùng mìn #1 – ẩn comment chứa SĐT):* Nếu thầy hỏi, trả lời thẳng là báo cáo đã thiết kế luồng cho kênh bài viết/bình luận, nhưng trong bản triển khai hiện tại nhóm tập trung hoàn thiện trước hộp thư Messenger 2 chiều do hạn chế quyền duyệt `pages_manage_engagement` của Meta; kiến trúc Webhook đã tách sẵn nên bổ sung rất nhanh khi có app doanh nghiệp.
- **Mục 3 – Zalo (`zca-js` Bridge `:5000`):**
  - Dùng `zca-js` Bridge thay Zalo OA chính thức vì đồ án sinh viên chưa có GPKD đăng ký OA xác thực doanh nghiệp; chặn vòng lặp tự nhắn (`self-echo`) bằng cờ `isSelf`; có sẵn endpoint `/zalo/simulate` để demo offline không cần mạng.
- **Mục 5 – Bộ bóc tách Tiếng Việt, Redis Slot-Filling & Xung đột:**
  - Chọn **Regex Delta + Redis (TTL 24h)** thay vì LLM vì danh mục đóng `290 SKU`, kết quả tất định, chi phí `0đ`, tốc độ `0,41 ms/tin`, Micro-F1 `92,18%`, ưu tiên Precision (`96,89%`) để không gán nhầm hàng; ca khó nhân viên sửa trực tiếp ở đơn nháp (hướng phát triển: Hybrid Regex + NER/LLM).
  - Nếu Redis tắt giữa chừng: tự fallback đọc lại 6 tin nhắn gần nhất trong PostgreSQL.
  - Xung đột SĐT/địa chỉ mới: không tự ghi đè mà đẩy lên vùng cảnh báo để nhân viên bấm **Áp dụng** (nếu SĐT trùng khách cũ sẽ hợp nhất về đúng 1 hồ sơ khách).
- **Mục 6 – Tồn kho động & Khóa chống Deadlock:**
  - Tính tồn kho động = `tồn khởi tạo - tổng đã bán (trừ draft/cancelled/returned) - đơn Landing Page đang chờ ở raw_orders`, nên khi hủy/hoàn hàng tồn kho **tự động hoàn lại**.
  - Khóa `pg_advisory_xact_lock(hashtext(sku))` theo **từng SKU** (chống 2 người mua cùng món cuối gây bán âm kho, nhưng các SKU khác nhau vẫn chạy song song) và **sắp xếp SKU tăng dần `A -> Z`** trước khi khóa để triệt tiêu vòng chờ (**không bao giờ Deadlock**).
- **Mục 7 – Gom đợt Cut-off, Gộp kiện Xuyên kênh, Hỏa tốc & FIFO:**
  - Phân biệt 3 khóa DB: `pg_advisory_xact_lock` (chờ đến lượt, khóa giao dịch – dùng cho tồn kho/callback), `pg_try_advisory_lock` (không chờ, khóa phiên – chống 2 Worker chạy trùng lịch Cut-off), `FOR UPDATE SKIP LOCKED` (bỏ qua dòng đang bị khóa – chống gom đợt và đẩy Hỏa tốc đụng cùng 1 đơn).
  - Gộp kiện FB + Zalo theo **cùng SĐT khách + cùng địa chỉ đã chuẩn hóa** (khác địa chỉ tự tách kiện tránh giao nhầm), dùng chung 1 `tracking_code` nhưng giữ nguyên 2 dòng `orders` để không lệch doanh thu từng kênh.
  - Nhắn mã vận đơn qua hàng đợi FIFO (`notifications.outbound.queue`) nhịp `0,25s` + `dedup_key` để không bị Meta/Zalo chặn spam và không nhắn trùng 2 lần cho kiện gộp.
  - *(Lưu ý Vùng mìn #3 – VietShip lỗi `503` khi đẩy lô):* Đơn đang ở trạng thái trung gian `dispatching` sẽ được trả về lại `processing` để đợt sau gom tiếp, không bị kẹt đơn.
- **Mục 10 – Nền tảng Lakehouse 3 tầng (Bronze – Silver – Gold Views):**
  - Biểu đồ lớp có 13 lớp nhưng ERD có 10 bảng vật lý vì 3 lớp tổng hợp tầng Gold được cài bằng **3 SQL Views** (tính real-time, không thừa dữ liệu trùng lặp).
  - *(Lưu ý Vùng mìn #2 – 2 bảng `sku_mappings` và `channel_configs` đứng độc lập trên ERD):* Là 2 bảng cấu hình/ánh xạ dùng để tra cứu ở tầng ứng dụng trước khi ghi đơn chuẩn hóa nên cố ý không nối khóa ngoại cứng để dễ thay đổi cấu hình kênh/mã sàn mà không vỡ lịch sử đơn cũ.
- **Mục 12 – Web Hub (React + BFF), Swagger & Khởi chạy:**
  - Tìm kiếm substring (kể cả ngày/giờ VN `12/12`, `17:49`) quy đổi chuẩn múi giờ `Asia/Ho_Chi_Minh`, cột `sortBy` đi qua **whitelist cố định** để chặn hoàn toàn SQL Injection.
  - Dùng Polling 5 giây (thay vì WebSocket) vì đủ mượt cho quy mô cửa hàng SME và giữ kiến trúc đơn giản, ổn định khi mất mạng tạm thời.

### Phần của Tùng (`Mục 4, 8, 9`) & Tuấn (`Mục 11, 13, 14`) – Nhớ nhanh 1 câu để phối hợp
- **Mục 4 (Tùng – Shopee/TikTok):** Chỉ nhận trạng thái sẵn sàng giao (`READY_TO_SHIP` / `AWAITING_SHIPMENT`) trước khi ghi Bronze; cô lập SĐT bị che `*` bằng băm `SHA-1` để không gộp nhầm 2 người lạ; sàn có tem riêng nên đẩy thẳng VietShip, không gộp kiện.
- **Mục 8 (Tùng – VietShip đi & ngược):** Chiều đi gắn `X-Idempotency-Key` chống tạo trùng vận đơn; chiều ngược ký `HMAC-SHA256`, áp máy trạng thái **chuyển tiến 1 chiều** (`pushed -> packed -> shipping -> delivered/returned`), không cho đi lùi và tự hoàn kho khi `returned`.
- **Mục 9 (Tùng – RabbitMQ / Retry / DLQ):** Trả `200 OK < 100 ms` ngay tại Gateway; Worker retry `1s -> 2s -> 4s` giữ heartbeat, lỗi hẳn đẩy sang DLQ (`orders.dlq.queue`) và khôi phục hàng loạt qua `POST /admin/dlq/replay`.
- **Mục 11 (Tuấn – Bảo mật 5 lớp):** Cookie JWT `HttpOnly; SameSite=Strict` + `bcrypt` + RBAC (`Staff` vs `Admin`); chữ ký `HMAC-SHA256` 5 cổng Webhook; `X-Internal-API-Key` giữa BFF–Middleware; Rate Limit Redis; che SĐT PII & whitelist SQLi.
- **Mục 13 & 14 (Tuấn – Kiểm thử):** Bộ test Báo cáo 2.7 độc lập (`15/15 PASS`), 3 bộ test BFF Node.js (`22/22 PASS`) và đánh giá Hold-out 50 kịch bản không rò rỉ dữ liệu (`eval_extractor_holdout.py`).

---

## 5. MỤC TIÊU CUỐI BUỔI & GHI CHÉP GÓP Ý CỦA THẦY THỎA

Trước khi chào thầy về, nhớ chốt lại câu:
> *"Thưa thầy, nhóm em cảm ơn những góp ý của thầy ạ. Nhóm em đã ghi chép đầy đủ và sẽ chỉnh sửa lại quyển báo cáo cùng hoàn thiện slide thật kỹ trước buổi bảo vệ thứ Sáu ngày 25/12 tới ạ."*

**Ghi nhanh góp ý của thầy ngay sau buổi gặp (để xử lý cho 25/12):**
- [ ] Điểm thầy góp ý cần sửa trong **Quyển báo cáo**: `...`
- [ ] Điểm thầy lưu ý cần nhấn mạnh trong **Slide 10 phút**: `...`
- [ ] Phần **Demo / Code** thầy hỏi kỹ nhất cần chuẩn bị thêm: `...`
