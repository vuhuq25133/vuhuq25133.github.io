# KỊCH BẢN PHẢN BIỆN HỘI ĐỒNG 10 – CÂU HỎI CHUNG & CHUYÊN SÂU PHẦN CỦA VŨ MẠNH HÙNG

> **Đề tài:** Xây dựng Nền tảng Data Lakehouse gom đơn đa nền tảng
> **Nhóm thực hiện:** Vũ Mạnh Hùng (`B22DCCN372`) – Lê Thanh Tùng (`B22DCCN766`) – Lê Đình Tuấn (`B22DCCN756`)
> **Phạm vi kịch bản này:** Tập trung 100% vào **6 Câu hỏi chung (`C1–C6`)** và **19 Câu hỏi xoáy chuyên sâu vào đúng phần của Hùng (`H1–H19`: Mục `1, 2, 3, 5, 6, 7, 10, 12`)** cùng **3 Vùng mìn & Checklist gặp phản biện**.
> **Tài liệu song hành:** [04_Phần của Hùng - Cây mã nguồn Middleware.md](<./04_Phần của Hùng - Cây mã nguồn Middleware.md>) · [04_2_Phần của Hùng - Cây mã nguồn Web Hub.md](<./04_2_Phần của Hùng - Cây mã nguồn Web Hub.md>) · [05_Bản đồ hệ thống, mã nguồn và chia việc.md](<./05_Bản đồ hệ thống, mã nguồn và chia việc.md>) · [01_Kiến thức kỹ thuật hệ thống.md](<./01_Kiến thức kỹ thuật hệ thống.md>)

---

## PHẦN 1. CHÂN DUNG HỘI ĐỒNG 10 & THỂ THỨC PHẢN BIỆN

- **Lịch gặp GV Phản biện (`GVC.TS. Vũ Văn Thỏa`):** **14h00 Thứ 2 (21/12) tại nhà A2** – vấn đáp trực tiếp 1-1 (~15–30 phút), thầy soi kỹ báo cáo, mở code, chạy Demo offline và góp ý sửa trước khi ra Hội đồng.
- **Lịch Bảo vệ chính thức (Hội đồng 10 – Thứ 6, 25/12, sáng 7h30 / chiều 13h30, 20 đồ án):** **10 phút Slide (Hùng báo cáo)** + **5 phút Demo (Tùng & Tuấn trình bày)** + **3 phút hỏi riêng mỗi SV**.

| STT | Giảng viên | Bộ môn | Vai trò | Sở trường & Góc "Attack" dự kiến | Chiến thuật trả lời |
|---|---|---|---|---|---|
| 1 | **GVC.TS. Vũ Văn Thỏa** (`thoavv@ptit.edu.vn`) | Công nghệ phần mềm | **Chủ tịch HĐ & GV Phản biện** | Đọc kỹ báo cáo nhất; mạnh **CNPM + Thuật toán** (*Toán rời rạc, CTDL&GT, xử lý dữ liệu*). Hay hỏi chữ `Lakehouse`, chứng minh chống Deadlock (DAG), phân biệt 3 loại khóa DB, thuật toán gom kiện, phân công 3 bạn. | Trả lời thẳng vào bản chất thuật toán trong 30–45 giây, mở đúng file code chỉ rõ dòng xử lý. |
| 2 | **TS. Đặng Ngọc Hùng** (`hungdn@ptit.edu.vn`) | Công nghệ phần mềm | **Ủy viên** | Giảng dạy trực tiếp **Nhập môn CNPM** (đúng giáo trình `[2]` trong TLTK), TS Hệ thống thông tin. Soi chặt **tính nhất quán Chương 2 (UML – ERD – Kiểm thử)**, kiến trúc tách lớp BFF/Middleware, SQLi/PII, khả năng dùng thực tế. | Nắm chắc lý do 13 lớp / 10 bảng + 3 View, vì sao 2 bảng đứng độc lập, tách lớp BFF vs Middleware, whitelist SQLi. |
| 3 | **TS. Đỗ Tiến Dũng** (`dungdt@ptit.edu.vn`) | Khoa học máy tính | **Ủy viên thư ký & GV Hướng dẫn** | Nắm rõ quá trình làm của nhóm; thường đặt câu hỏi **mở đường** để nhóm thể hiện luồng mạnh nhất (3 tầng Bronze – Silver – Gold, xử lý xung đột, gom kiện xuyên kênh, nâng cấp Hybrid). | Tận dụng chốt gọn giá trị thực tế và chỉ trực tiếp trên Web Hub / `pgweb :8081`. |

---

## PHẦN 2. 6 CÂU HỎI CHUNG TOÀN HỆ THỐNG (`C1–C6`) – CẢ NHÓM PHẢI THUỘC, HÙNG NẮM ĐẦU TÀU

### C1. Nói nhanh trong 60 giây: App của nhóm làm về gì, core hệ thống gồm những gì?
- **Ai hay hỏi:** Thầy Thỏa mở màn buổi gặp chiều Thứ 2 (21/12) hoặc hỏi chung cả nhóm.
- **Trả lời chuẩn (~50 giây):**
  > *"Thưa thầy, nhóm em xây dựng **Nền tảng Data Lakehouse gom đơn đa nền tảng** cho cửa hàng bán lẻ thời trang (AW Store – 290 SKU, 34 tỉnh/TP) nhằm giải quyết tình trạng đơn hàng rời rạc trên **5 kênh**: Landing Page, Facebook Messenger, Zalo, Shopee và TikTok Shop. Hệ thống có 3 phần lõi:*
  > 1. ***Thu thập hướng sự kiện (Event-Driven):** Cổng FastAPI `:8000` xác thực chữ ký `HMAC-SHA256`, ghi nguyên bản JSON vào tầng **Bronze (`raw_orders`)** chống trùng lặp và đẩy vào **RabbitMQ**, trả `200 OK < 100 ms`; Worker xử lý nền có Retry `1s -> 2s -> 4s` và **DLQ + Replay** chống mất đơn.*
  > 2. ***Chuẩn hóa 3 tầng Lakehouse (Bronze – Silver – Gold Views trên PostgreSQL):** 3 kênh dữ liệu chuẩn (Landing Page, Shopee, TikTok) tự chuẩn hóa SKU, khử trùng khách và đẩy thẳng **VietShip**. 2 kênh hội thoại (FB, Zalo) đi qua **bộ bóc tách tiếng Việt Regex Delta + ngữ cảnh đa lượt Redis (TTL 24h)** dừng ở đơn nháp (`draft`) trên **Web Hub (`:3000` / BFF `:4000`)** để nhân viên xác nhận và xử lý xung đột SĐT/địa chỉ.*
  > 3. ***Tồn kho nguyên tử, Gom kiện xuyên kênh & Luồng ngược 2 chiều:** Khóa tồn kho bằng `pg_advisory_xact_lock` theo thứ tự SKU tăng dần (chống Deadlock); gom đơn FB+Zalo cùng khách và địa chỉ theo khung giờ Cut-off (`11:30 / 16:30 / 21:00`), báo mã vận đơn qua hàng đợi **FIFO**; nhận callback trạng thái VietShip một chiều (`packed -> shipping -> delivered/returned`), tự hoàn tồn khi hoàn hàng và cập nhật KPI tức thì qua **3 Gold SQL Views**."*

---

### C2. Tên đề tài là *"Nền tảng Data Lakehouse"* nhưng hệ thống dùng PostgreSQL chứ không dùng Spark, Delta Lake hay MinIO – có bị "gắn mác" không?
- **Ai hay hỏi:** Thầy Thỏa (đâm thẳng trang bìa, Lời mở đầu tr. 11, Mục 1.1.4.1 tr. 19).
- **Trả lời chuẩn (~45 giây):**
  > *"Thưa thầy, nhóm không triển khai cụm Big Data phân tán mà áp dụng **kiến trúc Lakehouse gọn nhẹ (Lightweight / Operational Lakehouse)** theo chuẩn **Medallion ba tầng (Bronze – Silver – Gold)** trên PostgreSQL kết hợp `JSONB`, phù hợp quy mô cửa hàng SME và bài toán xử lý đơn hàng thời gian thực:*
  > - ***Tầng Bronze (`raw_orders`):** Lưu nguyên vẹn tải trọng bán cấu trúc `JSONB` từ 5 kênh và callback VietShip để truy vết và tái xử lý – đóng vai trò Data Lake.*
  > - ***Tầng Silver (9 bảng quan hệ `orders`, `customers`, `order_items`...):** Dữ liệu đã làm sạch, chuẩn hóa 290 SKU, khử trùng và áp giao dịch ACID, khóa tồn kho – đóng vai trò Data Warehouse.*
  > - ***Tầng Gold (3 SQL Views `v_orders_by_channel`, `v_chat_conversion_rate`, `v_sync_audit_summary`):** Tổng hợp KPI doanh thu, chuyển đổi và đồng bộ theo thời gian thực.*
  >
  > *Trong quá trình làm việc với thầy hướng dẫn, nhóm thống nhất chọn PostgreSQL thay vì Spark/Hadoop để giữ độ trễ tiếp nhận Webhook `< 100 ms` và hỗ trợ khóa giao dịch tồn kho chặt chẽ; khi dữ liệu tăng hàng chục triệu dòng, thiết kế phân tầng sẵn cho phép tách riêng tầng Bronze sang Object Storage/Iceberg mà không đổi luồng nghiệp vụ."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/init_db.sql`](../ptit-gomdon-middleware/middleware/init_db.sql) và `http://localhost:8081` (`pgweb` mục Views).

---

### C3. Tại sao phải tách thành 2 tầng máy chủ là FastAPI (Python `:8000`) và Web Hub BFF (Node.js `:4000`) thay vì viết gộp vào 1 backend cho gọn?
- **Ai hay hỏi:** Thầy Hùng & Thầy Thỏa (Chương 1 mục 1.2.2 tr. 26–28, Chương 2 `Hình 2.14`, `2.17`).
- **Trả lời chuẩn:**
  > *"Thưa thầy, nhóm áp dụng mẫu kiến trúc **Backend-for-Frontend (BFF)** tách đôi trách nhiệm rõ ràng:*
  > - ***Tầng Middleware (Python / FastAPI `:8000`):** Chuyên thu thập Webhook đa kênh, bóc tách tiếng Việt, tiêu thụ RabbitMQ Worker, gom đợt và đồng bộ VietShip – tận dụng hệ sinh thái Python mạnh về xử lý chuỗi/NLP và sẵn sàng mở rộng NER/LLM.*
  > - ***Tầng Web Hub BFF (Node.js / Express `:4000`):** Phục vụ riêng giao diện nhân viên (JWT Cookie `HttpOnly`, RBAC, tìm kiếm/lọc/phân trang, che SĐT, gọi Zalo Bridge và proxy thao tác nhạy cảm sang Middleware bằng `X-Internal-API-Key`).*
  > - ***Lợi ích thực tế:** Khi Webhook từ sàn đổ dồn về cổng `:8000`, thao tác chốt đơn của nhân viên trên `:4000` không bị chậm theo; đồng thời kế thừa tự nhiên nền tảng Node.js/React của dự án mở ChatbotX."*

---

### C4. Nhóm có 3 thành viên – phân chia công việc cụ thể ra sao? Nhìn bảng phân công thấy Hùng làm nhiều mục hơn, 2 bạn kia có làm thật không?
- **Ai hay hỏi:** **CHẮC CHẮN** Thầy Thỏa hỏi (vì Hùng là người duy nhất thuyết trình 10 phút Slide và đứng tên nhiều đầu mục trong bảng chia việc!).
- **Trả lời chuẩn (công bằng, bảo vệ cả 2 bạn, tuyệt đối không tỏ vẻ "gánh team"):**
  > *"Thưa thầy, nhóm chia theo 3 trụ cột độc lập có độ khó tương đương chứ không chia đều theo số dòng đầu mục:*
  > - ***Em (Vũ Mạnh Hùng):*** *Thiết kế kiến trúc CSDL Lakehouse 3 tầng, luồng thu thập Landing Page / Facebook / Zalo Bridge, bộ bóc tách tiếng Việt + Redis Slot-Filling, khóa tồn kho chống Deadlock, thuật toán gom đợt Cut-off và giao diện Web Hub.*
  > - ***Bạn Lê Thanh Tùng:*** *Phụ trách trọn vẹn 3 mảng tích hợp và chịu lỗi rất nặng là **2 sàn TMĐT Shopee & TikTok Shop** (cô lập SĐT che `*` bằng `SHA-1`, ánh xạ `sku_mappings`), toàn bộ **hạ tầng hàng đợi RabbitMQ + Worker Retry `1s->2s->4s` + DLQ & Replay**, và toàn bộ **tích hợp 2 chiều VietShip** (Mock `:8001`, luồng ngược callback & máy trạng thái chuyển tiến một chiều).*
  > - ***Bạn Lê Đình Tuấn:*** *Phụ trách toàn bộ **hệ thống Bảo mật 5 lớp** trên cả Middleware lẫn BFF (chữ ký `HMAC-SHA256`, JWT Cookie `HttpOnly`, `bcrypt`, RBAC 2 tầng, `X-Internal-API-Key`, Rate Limit Redis, che SĐT PII) và xây dựng toàn bộ **bộ kiểm thử tự động** gồm 15 ca báo cáo Mục 2.7, 22 ca kiểm thử BFF Node.js và bộ đánh giá độc lập Hold-out 50 kịch bản."*

---

### C5. So với các nền tảng có sẵn (Pancake, Sapo, KiotViet) hay 1 web bán hàng CRUD thông thường, hệ thống của nhóm có hàm lượng kỹ thuật gì?
- **Ai hay hỏi:** Thầy Thỏa & Thầy Hùng (tiêu chuẩn cốt lõi tránh bẫy "web CRUD" tại PTIT).
- **Trả lời chuẩn:**
  > *"Thưa thầy, web CRUD thông thường chỉ lưu form đặt hàng đồng bộ vào DB, còn hệ thống của nhóm giải quyết trực tiếp **5 bài toán kỹ thuật hệ thống phân tán và toàn vẹn dữ liệu**:*
  > 1. ***Kiến trúc Event-Driven tách tiếp nhận và xử lý nền*** *(`< 100 ms`), chịu lỗi bằng Retry Exponential Backoff `1s->2s->4s` + DLQ Replay không mất đơn.*
  > 2. ***Khử trùng 3 lớp chặt chẽ*** *(Bronze `UNIQUE` – Silver `UNIQUE` + advisory lock – VietShip `X-Idempotency-Key`) và cô lập SĐT che `*` của sàn.*
  > 3. ***Bóc tách hội thoại tiếng Việt đa lượt có trạng thái*** *(Regex Delta `0,41 ms/tin` + Redis TTL 24h + fallback đọc PostgreSQL khi Redis tắt + cơ chế cảnh báo xung đột không ghi đè).*
  > 4. ***Bài toán tranh chấp đồng thời (Concurrency) với 3 kiểu khóa PostgreSQL khác nhau*** *(`pg_advisory_xact_lock` theo SKU tăng dần triệt tiêu Deadlock; `pg_try_advisory_lock` cho Cron gom đợt; `FOR UPDATE SKIP LOCKED` + `dispatching` chống đẩy đúp).*
  > 5. ***Đồng bộ ngược 1 chiều & tự hoàn tồn / tự cập nhật KPI thời gian thực*** *trên 3 Gold SQL Views mà không cần batch ETL.*
  > *So với giải pháp thương mại đóng (Pancake/Sapo), nhóm tự chủ hoàn toàn dữ liệu theo chuẩn Lakehouse 3 tầng và hỗ trợ gom kiện xuyên kênh FB + Zalo trong 1 hộp thư chung."*

---

### C6. Mô tả ngắn gọn hành trình 1 đơn hàng đi qua đủ 3 tầng Bronze – Silver – Gold cho tới khi bị hoàn hàng (`returned`).
- **Ai hay hỏi:** Thầy Dũng (câu mở đường) hoặc Thầy Thỏa.
- **Trả lời chuẩn:**
  1. **Bronze (`raw_orders`):** Webhook từ 5 kênh qua xác thực `HMAC-SHA256`, lưu nguyên bản `JSONB` với `process_status='pending'` (`UNIQUE(source_channel, source_order_id)`) và trả `200 OK < 100 ms`.
  2. **Silver (`customers`, `orders`, `order_items`, `conversations`, `messages`):** Worker lấy từ `orders.inbound.queue` -> đơn chuẩn (Landing Page/Shopee/TikTok) đi thẳng `processing` -> đẩy VietShip; đơn chat (FB/Zalo) qua Regex Delta + Redis dựng đơn `draft` -> nhân viên chốt `processing` (khóa tồn `pg_advisory_xact_lock`) -> Admin/Cron gom kiện xuyên kênh đẩy VietShip (`pushed_to_vietship`) -> báo mã vận đơn qua hàng đợi FIFO.
  3. **Luồng ngược & Gold Views:** VietShip gửi callback `returned` có chữ ký `HMAC-SHA256` -> lưu lại vào tầng Bronze (`{tracking_code}:returned`) -> cập nhật đồng loạt mọi đơn chung `tracking_code` sang `returned` -> **tồn kho động tự động cộng lại** (`NOT IN ('draft','cancelled','returned')`) và **3 Gold Views** (`v_orders_by_channel`, `v_chat_conversion_rate`, `v_sync_audit_summary`) tự trừ doanh thu đơn hoàn tức thì trên Dashboard.

---

## PHẦN 3. 19 CÂU HỎI XOÁY CHUYÊN SÂU THEO ĐÚNG 8 MỤC CỦA HÙNG (`1 -> 2 -> 3 -> 5 -> 6 -> 7 -> 10 -> 12`)

| Thứ tự mục | Tên mảng phụ trách (khớp File `05`) | Câu hỏi thuộc mục | Vùng mìn | File code mở nhanh |
|---|---|---|---|---|
| **Mục 1** | Landing Page | `H1` *(xem thêm tồn kho LP tại `H10–H11`)* | – | `landing_page.py`, `redis_client.py`, `landing_page.html` |
| **Mục 2** | Facebook Messenger | `H2–H3` | **Mìn #1 (`H3`)** | `api/facebook.py`, `facebook_service.py`, `facebook_handler.py` |
| **Mục 3** | Zalo (`zca-js` Bridge + Webhook) | `H4` | – | `zalo-bridge/index.js`, `api/zalo.py`, `zalo_handler.py` |
| **Mục 5** | Bộ bóc tách Tiếng Việt, Redis Slot-Filling & Xung đột | `H5–H9` | – | `chat_extractor/*`, `draft_context_service/*`, `facebook_handler.py`, `customerPhoneSync.js` |
| **Mục 6** | Tồn kho Động & Khóa Chống Deadlock | `H10–H11` | – | `inventory_service.py`, `catalog.py`, `catalogService.js` |
| **Mục 7** | Gom đợt Cut-off, Gộp kiện Xuyên kênh, Hỏa tốc & FIFO | `H12–H15` | **Mìn #3 (`H14`)** | `batch_scheduler.py`, `batch_dispatcher/*`, `notification_service.py` |
| **Mục 10** | Nền tảng Lakehouse 3 tầng (Bronze – Silver – Gold Views) | `H16–H18` | **Mìn #2 (`H17`)** | `init_db.sql`, `database.py`, `bronze_service.py`, `silver_service/*` |
| **Mục 12** | Web Hub (React + BFF), Swagger & Hạ tầng Khởi chạy | `H19` | – | `orderQueryBuilder.js`, `openapi_builder.py`, `start-all.ps1` |

---

### MỤC 1. LANDING PAGE

#### H1. Làm sao chống khách mở F12 sửa giá sản phẩm trên Landing Page hoặc Web Hub? Và khóa chống bấm đúp 30 giây (`SETNX`) hoạt động thế nào nếu Redis tắt?
- **Ai hay hỏi:** **TS. Đặng Ngọc Hùng**.
- **Trả lời chuẩn:**
  > *"Thưa thầy:*
  > - ***Chống giả mạo giá (`K5`):*** *Cả `receive_landing_page_order()` trên Middleware lẫn `resolveCanonicalItems()` trên Web Hub BFF đều **bỏ qua hoàn toàn `unit_price` từ client gửi lên**, chỉ nhận danh sách `(sku, quantity)` rồi tự tra đơn giá chuẩn từ `PRODUCT_CATALOG` phía server để tính `total_amount`.*
  > - ***Chống bấm đúp 30s (`SETNX`):*** *Khi khách gửi đơn, hệ thống tạo chữ ký `{phone}_{SKU1xQ1_...}` và chạy lệnh nguyên tử `SET dedup:{key} 1 EX 30 NX` trên Redis (`redis_client.py`); nếu đã tồn tại trả ngay `429 Too Many Requests`. Nếu Redis tạm mất kết nối, hàm thiết kế **fail-open** (ghi cảnh báo và trả `True`) để không làm chết chức năng đặt hàng của cửa hàng, trong khi lớp khóa tồn kho PostgreSQL vẫn bảo vệ an toàn bên dưới."*
- **Lưu ý liên thông Mục 6:** Nếu thầy hỏi tiếp về chống bán vượt tồn và kẽ hở khi đơn Landing Page đang chờ ở `raw_orders(pending)` -> trả lời ngay bằng **`H10–H11`** ở Mục 6.
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/api/landing_page.py` (L50-L85)](../ptit-gomdon-middleware/middleware/app/api/landing_page.py#L50-L85), [`ptit-gomdon-middleware/middleware/app/core/redis_client.py` (L26-L33)](../ptit-gomdon-middleware/middleware/app/core/redis_client.py#L26-L33).

---

### MỤC 2. FACEBOOK MESSENGER

#### H2. Tại sao `POST /inbound/facebook/webhook` là route `async def` duy nhất trong Middleware và phải gọi `run_in_threadpool`? Tại sao gọi Graph API lấy tên khách lại đặt NGOÀI `db_transaction`?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa** (khi kiểm tra kiến trúc đồng thời FastAPI).
- **Trả lời chuẩn:**
  > *"Thưa thầy, đây là hai tối ưu hiệu năng có chủ đích:*
  > 1. ***`async def` + `run_in_threadpool` ở `api/facebook.py`:*** *Các route khác dùng `def` đồng bộ để FastAPI tự chạy trên threadpool; riêng Facebook Webhook nhóm viết `async def` và bọc các lệnh I/O đồng bộ (`save_to_bronze`, `publish_order_event`) trong `await run_in_threadpool(...)` để **không bao giờ block event loop chính** của Uvicorn khi nhận đồng thời nhiều Webhook từ Meta.*
  > 2. ***Gọi Graph API ngoài `db_transaction` ở `facebook_handler.py` (L97-L101):*** *Gọi HTTP ra `graph.facebook.com` có thể mất vài trăm mili-giây đến 4 giây timeout. Nếu đặt trong transaction DB, kết nối từ pool và khóa `pg_advisory_xact_lock` sẽ bị giữ chặt suốt thời gian chờ mạng. Đưa ra ngoài giúp transaction DB chỉ kéo dài vài mili-giây; đồng thời hàm `fetch_facebook_user_profile()` có sẵn fallback sang `/me/conversations?platform=messenger` để lấy được tên thật ngay với quyền `pages_messaging`."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/api/facebook.py` (L41-L115)](../ptit-gomdon-middleware/middleware/app/api/facebook.py#L41-L115), [`ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py` (L96-L108)](../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py#L96-L108), [`ptit-gomdon-middleware/middleware/app/services/facebook_service.py` (L56-L100)](../ptit-gomdon-middleware/middleware/app/services/facebook_service.py#L56-L100).

---

#### H3 *(VÙNG MÌN #1)*. Báo cáo (`Hình 2.3`, `Bảng 2.5 bước 5`, `Hình 2.13`) có nhắc tới **tự động ẩn bình luận Facebook chứa SĐT** – mở mã nguồn cho thầy xem chỗ nào gọi API ẩn bình luận?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa** hoặc **TS. Đặng Ngọc Hùng** (khi đối chiếu báo cáo với `api/facebook.py`).
- **Điểm yên tâm về báo cáo:** Toàn bộ quyển báo cáo chỉ nhắc đúng 1 câu điều kiện ở pha phân tích Chương 2 (`Bảng 2.5` bước 5: *"Nếu là bình luận công khai..."*, nhánh `<<Extend>>` `Hình 2.3`, khối `opt` `Hình 2.13`), **không hề khai khống ở Chương 3 hay Phần Kết luận**.
- **Cách trả lời trung thực (~35 giây – tuyệt đối KHÔNG vòng vo):**
  > *"Thưa thầy, em xin báo cáo thẳng thắn: trên pha phân tích Use Case và nhánh tùy chọn (`opt`/`<<Extend>>`) ở Chương 2, nhóm có thiết kế kịch bản tự ẩn bình luận chứa SĐT vì đây là nhu cầu thực tế rất phổ biến trên Facebook. Tuy nhiên khi tích hợp Webhook thật trên **Meta Developers** bằng tài khoản sinh viên, Meta chỉ mở sẵn quyền **`pages_messaging`** cho luồng tin nhắn trực tiếp Messenger (`entry.messaging` và `entry.standby`), nên nhóm đã cài đặt chạy thật 2 chiều toàn bộ luồng Messenger; còn để nhận sự kiện **`feed`** bình luận công khai và gọi API ẩn bình luận (`POST /{comment_id}?is_hidden=true`), Meta bắt buộc quyền **`pages_manage_engagement`** qua **Business App Review kèm xác minh doanh nghiệp**. Vì vậy ở bản cài đặt hiện tại trong `api/facebook.py`, nhóm hoàn thiện luồng Messenger chạy thật, còn bộ nhận diện SĐT (`extract_phone`, `mask_phones_in_text`) đã sẵn sàng gắn nhánh `entry.changes` ngay khi có quyền ạ."*
- **Gỡ 2 câu thầy vặn tiếp (nếu thầy xoáy sâu hơn):**
  1. **Nếu thầy hỏi: *"Thế sao không ghi chú rõ luôn trong báo cáo là phần này chưa cài?"***
     > *"Dạ, góp ý của thầy rất xác đáng ạ. Trong sơ đồ nhóm để ở nhánh mở rộng `opt`/`<<Extend>>` và ở Chương 3 cũng chỉ báo cáo đúng kết quả luồng Messenger đã cài, nhưng đúng là ở `Bảng 2.5` nhóm thiếu một dòng chú thích rõ rào cản quyền `pages_manage_engagement` của Meta. Nhóm em xin ghi nhận để bổ sung chú thích chặt chẽ hơn ạ."*
  2. **Nếu thầy hỏi: *"Vậy nếu giờ có quyền thật thì em sửa ở đâu, gọi API nào?"*** *(nói trúng đúng 3 file dưới đây là ghi điểm ngược lại ngay!)*
     - [`ptit-gomdon-middleware/middleware/app/schemas/facebook.py`](../ptit-gomdon-middleware/middleware/app/schemas/facebook.py): thêm trường `changes` vào `FacebookEntry` để đọc sự kiện `field="feed"`, `item="comment"`, `verb="add"`.
     - [`ptit-gomdon-middleware/middleware/app/api/facebook.py` (L55-L67)](../ptit-gomdon-middleware/middleware/app/api/facebook.py#L55-L67): đọc `comment_id` và `message`, lưu Bronze (`FB_CMT_{comment_id}`) rồi đẩy vào RabbitMQ giống tin Messenger.
     - [`ptit-gomdon-middleware/middleware/app/services/facebook_service.py`](../ptit-gomdon-middleware/middleware/app/services/facebook_service.py): kiểm tra `extract_phone(text)` khác `None` thì gọi `POST https://graph.facebook.com/v20.0/{comment_id}` với body `{"is_hidden": True}` kèm `FB_PAGE_ACCESS_TOKEN`.

---

### MỤC 3. ZALO (`zca-js` BRIDGE + WEBHOOK)

#### H4. Tại sao Zalo lại dùng cầu nối `zca-js` Bridge (`:5000`) thay vì Zalo OA chính thức? Làm sao chặn vòng lặp vô hạn (self-echo) và demo offline khi không có mạng?
- **Ai hay hỏi:** **TS. Đặng Ngọc Hùng** & **GVC.TS. Vũ Văn Thỏa**.
- **Trả lời chuẩn:**
  > *"Thưa thầy, Zalo OA chính thức yêu cầu hồ sơ đăng ký kinh doanh đã xác thực và gói trả phí để mở Webhook hai chiều, vượt phạm vi tài khoản sinh viên; trong khi thực tế nhiều shop nhỏ tại Việt Nam cũng bán hàng trực tiếp qua Zalo cá nhân. Vì vậy nhóm tách riêng 1 cầu nối `zalo-bridge` (`:5000`) dùng `zca-js` đăng nhập QR (lưu `credentials.json`), đồng thời thiết kế `api/zalo.py` hỗ trợ **song song cả định dạng phẳng của Bridge lẫn định dạng lồng của Zalo OA chuẩn** để sau này nâng cấp không phải sửa lõi.*
  > - ***Chặn vòng lặp self-echo 3 lớp:*** *`new Zalo({ selfListen: false })` + `if (message.isSelf) return` trên Bridge + chặn lần nữa `payload.is_self` và `"oa_send"` trong `api/zalo.py`.*
  > - ***Demo offline 100%:*** *Bridge tích hợp sẵn cổng `POST :5000/zalo/simulate` tự ký `HMAC-SHA256` bắn tin sang FastAPI, còn chiều gửi `/zalo/send` tự chạy `mode: "simulator"` khi chưa quét QR."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/zalo-bridge/index.js` (L123-L180, L208-L270)](../ptit-gomdon-middleware/zalo-bridge/index.js#L123-L180), [`ptit-gomdon-middleware/middleware/app/api/zalo.py` (L20-L35)](../ptit-gomdon-middleware/middleware/app/api/zalo.py#L20-L35).

---

### MỤC 5. BỘ BÓC TÁCH TIẾNG VIỆT, REDIS SLOT-FILLING & XUNG ĐỘT

#### H5. Tại sao không dùng AI/LLM (GPT/Gemini) hay PhoBERT bóc tách tin nhắn mà dùng Regex Delta + Redis? Khi Redis sập giữa cuộc hội thoại thì sao?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa** & **TS. Đỗ Tiến Dũng** (Mục 1.1.4.2 tr. 20–22, `Bảng 1.2`).
- **Trả lời chuẩn:**
  > *"Thưa thầy, với danh mục đóng 290 SKU thời trang, nhóm chọn **Rule-based Regex Delta + Redis Slot-Filling** vì 4 lý do:*
  > 1. ***Tất định & không ảo giác:*** *Cùng đầu vào luôn ra cùng kết quả, tuyệt đối không tự bịa mã SKU ngoài danh mục.*
  > 2. ***Tốc độ và chi phí:*** *Thực đo trung bình **`0,41 ms/tin`** (`p95 = 0,82 ms`), chạy 100% nội bộ, chi phí API bằng `0đ` và không gửi SĐT/địa chỉ khách (PII) ra bên thứ ba.*
  > 3. ***Độ chính xác thực đo độc lập (tập Hold-out 50 kịch bản mới):*** *Đạt **Micro-Precision `96,89%`, Micro-F1 `92,18%`** *(riêng 40 ca trong đặc tả đạt Micro-F1 `96,68%`, SKU Precision `100%`)*, **0 đơn rác** trên 10/10 câu hỏi tư vấn – nhóm chủ động ưu tiên Precision cao hơn Recall vì thà để trống 1 ô cho nhân viên điền trên Web Hub còn hơn gán sai áo.*
  > 4. ***Chịu lỗi khi Redis tắt:*** *Trong `_hydrate_context()` ở `facebook_handler.py` (L64-L68), nếu `load_draft_context()` báo `redis_ok = False`, Worker lập tức đọc lại tối đa **6 tin nhắn gần nhất của khách trong PostgreSQL** (kể từ mốc đơn đóng gần nhất) để tái dựng ngữ cảnh không mất dữ liệu."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py` (L42-L72)](../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py#L42-L72), [`ptit-gomdon-middleware/middleware/app/services/chat_extractor/__init__.py`](../ptit-gomdon-middleware/middleware/app/services/chat_extractor/__init__.py).

---

#### H6. Nếu khách nhắn 4–5 tin dồn dập trong 1 giây, làm sao tránh race condition ghi đè đơn nháp? Và nếu PostgreSQL lỗi rollback giữa chừng thì Redis có bị dính dữ liệu lệch không?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa**.
- **Trả lời chuẩn:**
  > *"Thưa thầy, trong `process_social_chat_message()` ở `facebook_handler.py`, nhóm xử lý cả hai rủi ro này rất chặt:*
  > 1. ***Khóa tuần tự theo từng hội thoại:*** *Toàn bộ bước đọc khách/đơn nháp, gộp ngữ cảnh, tạo/cập nhật đơn nháp, lưu `messages` và đánh dấu Bronze đều nằm trong `with db_transaction(advisory_lock_key=f"conv:{channel}:{sender_id}")` (L108) -> các tin nhắn đến sát nhau của cùng 1 khách luôn xếp hàng chạy tuần tự, không bao giờ ghi đè nhau.*
  > 2. ***Chống lệch dữ liệu giữa PostgreSQL và Redis:*** *Lệnh `save_draft_context(channel, sender_id, ctx)` được đặt **bên ngoài và sau khi khối `with db_transaction(...)` đã COMMIT thành công** (L227-L229). Nếu DB có bất kỳ lỗi nào dẫn tới `ROLLBACK`, Worker ném ngoại lệ để RabbitMQ retry và **tuyệt đối không ghi trạng thái hỏng lên Redis**."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py` (L108, L226-L230)](../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py#L108-L230).

---

#### H7. Vì sao khi khách nhắn SĐT hoặc địa chỉ mới khác với đơn nháp đang mở, hệ thống không tự ghi đè luôn? Khi nhân viên bấm `[Áp dụng]` SĐT mới mà SĐT đó trùng khách đã có trong DB thì xử lý sao?
- **Ai hay hỏi:** **TS. Đỗ Tiến Dũng** & **GVC.TS. Vũ Văn Thỏa**.
- **Trả lời chuẩn:**
  > *"Thưa thầy, thực tế bán hàng online rất hay gặp khách nhắn hộ SĐT người nhận giùm hoặc hỏi ship 2 địa chỉ khác nhau. Tự ghi đè âm thầm có thể làm hỏng hồ sơ gốc và giao nhầm hàng. Vì vậy tại `merger.py` (L52-L74), nhóm giữ nguyên giá trị cũ trên đơn nháp, đẩy giá trị mới vào mảng `conflicts` trên Redis và hiện chip `[Áp dụng]` / `[Bỏ qua]` cho nhân viên xác nhận (Human-in-the-loop).*
  > *Khi nhân viên bấm `[Áp dụng]` SĐT mới (hoặc sửa tay SĐT trên đơn nháp), hàm `syncCustomerPhoneInTx()` bên BFF xử lý đủ 3 nhánh trong 1 transaction:*
  > - ***Nhánh 1 (SĐT mới B đã thuộc khách `targetId`):*** *Hợp nhất đơn nháp, hội thoại và `customer_identities` sang `targetId`; tự hủy đơn `draft` song song nếu `targetId` đang mở 1 draft khác trên cùng kênh; xóa hồ sơ gõ nhầm cũ nếu hoàn toàn rỗng.*
  > - ***Nhánh 2 (SĐT B chưa tồn tại & hồ sơ A chưa từng có đơn chốt cũ):*** *`UPDATE` thẳng `customers.phone` từ A sang B.*
  > - ***Nhánh 3 (Hồ sơ A đã có lịch sử đơn thật):*** *Tạo bản ghi khách hàng mới cho B để bảo toàn nguyên vẹn lịch sử giao dịch của A."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/services/draft_context_service/merger.py` (L52-L74)](../ptit-gomdon-middleware/middleware/app/services/draft_context_service/merger.py#L52-L74), [`ptit-gomdon-web/backend/src/services/customerPhoneSync.js` (L9-L156)](../ptit-gomdon-web/backend/src/services/customerPhoneSync.js#L9-L156).

---

#### H8. Khách quen đã chốt đơn hôm qua, hôm nay quay lại hỏi *"áo này mấy tiền?"* hoặc đặt đơn mới mà không nhắn lại SĐT – hệ thống tránh sinh đơn rác và tránh dính món cũ bằng cách nào?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa**.
- **Trả lời chuẩn:**
  > *"Thưa thầy, nhóm xử lý triệt để bằng 3 chốt chặn:*
  > 1. ***Chặn đơn rác từ câu hỏi tư vấn:*** *`is_pure_inquiry()` ở `constants.py` nhận diện câu có dấu `?` hoặc từ khóa hỏi (`giá sao`, `bao nhiêu`, `còn không`...) không kèm động từ mua -> phân loại `intent = "inquiry"`, chỉ lưu gợi ý mờ vào `inquired_items`, tuyệt đối không tạo hay sửa bảng `orders`.*
  > 2. ***Ngăn rò rỉ ngữ cảnh đơn đã chốt cũ:*** *Trong `_hydrate_context()` (`facebook_handler.py` L55-L68), nếu `ctx["order_id"]` trên Redis khác với đơn `draft` đang mở (do đơn cũ đã chốt sang `processing` hoặc hủy), hệ thống lập tức làm sạch ngữ cảnh sang chu kỳ đơn mới; còn ở nhánh fallback PostgreSQL thì lọc tin nhắn bằng mốc `since = get_last_closed_order_time()`.*
  > 3. ***Tự điền lại SĐT khách quen:*** *Do bảng `customer_identities` đã ánh xạ sẵn `(channel, sender_id) -> customer_id`, khi khách quen nhắn mua món mới, `_hydrate_context()` tự nạp `existing_cust["phone"]` vào `ctx["phone"]` để dựng đơn nháp mới mà không bắt khách đọc lại SĐT."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/services/chat_extractor/constants.py` (L75-L89)](../ptit-gomdon-middleware/middleware/app/services/chat_extractor/constants.py#L75-L89), [`ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py` (L55-L72)](../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py#L55-L72).

---

#### H9. Nếu nâng cấp bộ bóc tách lên mô hình Hybrid (Regex + NER/LLM) như phần Hướng phát triển đã nêu thì có phải viết lại kiến trúc không?
- **Ai hay hỏi:** **TS. Đỗ Tiến Dũng** (câu mở đường).
- **Trả lời chuẩn:**
  > *"Thưa thầy, hoàn toàn không phải sửa kiến trúc. Do bộ bóc tách được đóng gói độc lập trong module `chat_extractor` trả về một cấu trúc `delta` chuẩn hóa trước khi vào `merge_delta_into_context()`, nhóm chỉ cần gắn thêm 1 lớp dự phòng (fallback) gọi NER tiếng Việt hoặc LLM nhỏ **khi và chỉ khi** tầng Regex trả về `items` rỗng hoặc thiếu khe thông tin trên các câu viết tắt/tiếng lóng khó. Khoảng 85% hội thoại rõ nghĩa vẫn đi qua Regex với độ trễ `< 1 ms` và chi phí bằng `0`."*

---

### MỤC 6. TỒN KHO ĐỘNG & KHÓA CHỐNG DEADLOCK

#### H10. Chứng minh cơ chế chống bán vượt tồn kho (Overselling) và tại sao sắp xếp danh sách SKU tăng dần lại triệt tiêu được Deadlock?
- **Ai hay hỏi:** **CHẮC CHẮN** **GVC.TS. Vũ Văn Thỏa** (Mục 1.1.4.3 tr. 22, `Bảng 2.4`, `Bảng 2.7`, `Hình 2.11` & `2.14`).
- **Trả lời chuẩn:**
  > *"Thưa thầy, bán vượt tồn xảy ra khi hai giao dịch (khách đặt trên Landing Page và nhân viên chốt đơn trên Web Hub) cùng đọc tồn khả dụng trước khi ghi đơn. Để chặn triệt để, **cả hai cửa vào** (`inventory_service.py` và `catalogService.js`) đều mở PostgreSQL Transaction và xin khóa `pg_advisory_xact_lock(hashtext(sku))` cho từng mã SKU trước khi tính tồn:*
  > 1. ***Tính nguyên tử:** Giao dịch vào trước giữ khóa, tính tồn khả dụng rồi mới ghi đơn và `COMMIT` (PostgreSQL tự nhả khóa kể cả khi app sập). Giao dịch đến sau phải đợi, đọc lại tồn mới; nếu thiếu lập tức `ROLLBACK` và trả `409 Conflict (INSUFFICIENT_STOCK)`.*
  > 2. ***Chứng minh chống Deadlock (góc Toán rời rạc / Đồ thị chờ):** Deadlock chỉ phát sinh khi đồ thị chờ (Wait-for Graph) tồn tại **chu trình** – ví dụ Giao dịch 1 mua `[A, B]` giữ `A` chờ `B`, còn Giao dịch 2 mua `[B, A]` giữ `B` chờ `A`. Khi nhóm bắt buộc **sắp xếp `sorted_skus` theo thứ tự từ điển tăng dần** trước khi gọi khóa, mọi cạnh trong đồ thị chờ đều đi theo một chiều duy nhất `SKU_nhỏ -> SKU_lớn`, biến đồ thị thành **đồ thị có hướng không chu trình (DAG)** nên triệt tiêu 100% Deadlock."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/services/inventory_service.py` (L28-L81)](../ptit-gomdon-middleware/middleware/app/services/inventory_service.py#L28-L81) và [`ptit-gomdon-web/backend/src/services/catalogService.js` (L69-L122)](../ptit-gomdon-web/backend/src/services/catalogService.js#L69-L122).

---

#### H11. Tại sao không lưu cột `stock_remaining` trong DB mà phải tính tồn kho động? Tồn khởi tạo 290 SKU lấy ở đâu, và nếu đơn Landing Page còn nằm ở `raw_orders(pending)` chưa qua Worker thì có bị hở tồn không?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa** & **TS. Đặng Ngọc Hùng**.
- **Trả lời chuẩn:**
  > *"Thưa thầy:*
  > 1. ***Tại sao tính tồn kho động thay vì trừ trực tiếp cột `stock_remaining`:*** *Trừ/cộng tay rất dễ lệch số nếu gặp bug rollback hoặc callback hoàn hàng gửi lặp. Tính động theo công thức `Tồn gốc - SUM(order_items có orders.status NOT IN ('draft','cancelled','returned'))` đảm bảo khi nhân viên hủy đơn (`cancelled`) hoặc VietShip báo hoàn hàng (`returned`), số tồn **tự động cộng trả tức thì, không bao giờ lệch**.*
  > 2. ***Tồn khởi tạo 290 SKU:*** *Sinh ổn định (deterministic) trong `_default_initial_stock(sku, size)` tại `catalog.py` (`12..40` cho size M/L/XL và `2..19` cho size S/XXL để dễ quan sát cảnh báo hết hàng).*
  > 3. ***Chặn kẽ hở độ trễ giữa Bronze và Silver của Landing Page:*** *Vì Landing Page trả 200 OK sau khi ghi `raw_orders(pending)` rồi mới để Worker ghi Silver, trong `inventory_service.py` (L51-L65) nhóm **cộng trừ luôn số lượng sản phẩm của các đơn Landing Page đang ở `raw_orders(process_status='pending')`** ngay trong cùng transaction với `save_landing_order_with_stock_guard()`, nên triệt tiêu hoàn toàn cửa sổ bán lố giữa lúc chờ Worker."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/services/inventory_service.py` (L51-L65, L121-L150)](../ptit-gomdon-middleware/middleware/app/services/inventory_service.py#L51-L65), [`ptit-gomdon-middleware/middleware/app/core/catalog.py` (L139-L145)](../ptit-gomdon-middleware/middleware/app/core/catalog.py#L139-L145).

---

### MỤC 7. GOM ĐỢT CUT-OFF, GỘP KIỆN XUYÊN KÊNH, HỎA TỐC & NHẮN VẬN ĐƠN FIFO

#### H12. Hệ thống dùng tới 3 kiểu khóa PostgreSQL (`pg_advisory_xact_lock`, `pg_try_advisory_lock`, `FOR UPDATE SKIP LOCKED`) – phân biệt tại sao mỗi chỗ dùng đúng 1 kiểu đó?
- **Ai hay hỏi:** **CHẮC CHẮN** **GVC.TS. Vũ Văn Thỏa** (Mục 1.1.4.3 tr. 22–23, `Bảng 2.9`, `Hình 2.15`).
- **Trả lời chuẩn:**
  > *"Thưa thầy, mỗi kiểu khóa giải quyết đúng một bản chất tranh chấp khác nhau:*
  > 1. **`pg_advisory_xact_lock` (Khóa CHỜ theo giao dịch):** Dùng khi cần **xếp hàng tuần tự, không bỏ sót yêu cầu nào** – áp dụng cho khóa tồn kho theo `sku` (`inventory_service.py` & `catalogService.js`), khóa hội thoại theo `conv:{channel}:{sender_id}` (`facebook_handler.py`), và khóa callback VietShip theo `vs_track:{tracking_code}`.*
  > 2. **`pg_try_advisory_lock(88002026)` (Khóa KHÔNG CHỜ mức phiên):** Dùng cho lịch cắt đợt tự động (`batch_scheduler.py` L31-L41). Nếu chạy song song 3 Worker cùng thức dậy lúc 11:30, Worker đầu nhận `True` thực thi gom đợt, 2 Worker kia nhận `False` bỏ qua ngay chứ không đứng đợi chạy lặp đợt thứ hai.*
  > 3. **`SELECT ... FOR UPDATE SKIP LOCKED` + trạng thái trung gian `dispatching`:** Dùng cho gom đợt & đẩy Hỏa tốc (`dispatch.py` L112-L137). Hai luồng cùng quét bảng `orders` sẽ tự bỏ qua các dòng đang bị khóa thay vì đứng treo chờ; đồng thời chuyển sang `dispatching` rồi `COMMIT` nhả khóa DB **trước khi gọi HTTP sang VietShip**, không bao giờ ôm lock DB khi chờ mạng."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/workers/batch_scheduler.py` (L31-L41)](../ptit-gomdon-middleware/middleware/app/workers/batch_scheduler.py#L31-L41), [`ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py` (L112-L137)](../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py#L112-L137).

---

#### H13. Thuật toán gom kiện xuyên kênh FB + Zalo gom theo tiêu chí nào? Nếu cùng SĐT nhưng khác địa chỉ thì sao? Doanh thu từng kênh ở tầng Gold có bị lệch không?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa** & **TS. Đỗ Tiến Dũng** (Mục 1.1.4.3 tr. 23, `Bảng 2.9`, `Hình 3.8–3.11`).
- **Trả lời chuẩn:**
  > *"Thưa thầy, `build_consolidation_parcels()` ở `grouping.py` (L76-L129) nhóm các đơn `processing` của Facebook/Zalo theo khóa 3 thành phần: **`(customer_id, normalize_address_key(address, city), normalize_text(city))`**. Địa chỉ được bỏ dấu tiếng Việt (NFD + `đ -> d`), viết thường, thu gọn dấu câu và cắt trùng tên tỉnh ở cuối chuỗi (`'15 Trần Hưng Đạo, Hoàn Kiếm, Hà Nội'` khớp với `'15 tran hung dao hoan kiem'`).*
  > - ***Cùng khách nhưng khác địa chỉ:*** *Sinh ra 2 khóa khác nhau -> **tự tách thành 2 kiện riêng** và bật dải cảnh báo màu vàng `different_address_warnings` trên thanh điều phối Web Hub để tránh giao nhầm.*
  > - ***Đơn sàn Shopee/TikTok:*** *Có tem vận đơn riêng nên luôn khóa đơn lẻ `("single", order_id)`.*
  > - ***Doanh thu tầng Gold tuyệt đối không lệch:*** *Khi gộp 1 đơn Facebook và 1 đơn Zalo thành 1 kiện gửi VietShip, cả 2 dòng trong bảng `orders` chỉ **cập nhật chung `tracking_code` và `vietship_order_id`**, còn `source_channel`, `total_amount` và `order_items` gốc của từng đơn được giữ nguyên nên `v_orders_by_channel` luôn cộng chính xác doanh thu từng kênh."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/grouping.py` (L18-L30, L76-L129)](../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/grouping.py#L76-L129).

---

#### H14 *(VÙNG MÌN #3)*. Đúng lúc Cron 11:30 đang gom đợt mà Admin lại bấm Đẩy Hỏa tốc cùng 1 đơn thì sao? Nếu VietShip trả lỗi `503` khi đẩy lô thì đơn có bị kẹt ở `dispatching` không – và tại sao khác với nhánh Retry/DLQ trên `Hình 2.7`?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa** & **TS. Đặng Ngọc Hùng**.
- **Trả lời chuẩn:**
  > *"Thưa thầy:*
  > - ***Chống tranh chấp Gom đợt vs Hỏa tốc:*** *Nhờ `FOR UPDATE SKIP LOCKED` kết hợp trạng thái trung gian `dispatching`, nếu Cron vừa đánh dấu đơn sang `dispatching`, thao tác Hỏa tốc ở `express_push_order()` (L191-L215) lập tức phát hiện và trả **`409 Conflict` ("Đơn đang được gom đợt vận chuyển")**, tuyệt đối không tạo 2 vận đơn trùng.*
  > - ***Khi VietShip lỗi `503` (và giải thích `Hình 2.7` – Vùng mìn #3):*** *Ở pha phân tích Use Case (`Hình 2.7`), nhóm gọi chung cơ chế chịu lỗi đẩy VietShip là Retry/DLQ. Sang pha cài đặt ở `dispatch.py` (L143-L149, đã mô tả chuẩn tại `Bảng 2.9 Ngoại lệ 4`), vì thao tác gom đợt có thể bấm đồng bộ từ giao diện Admin nên khi gọi VietShip lỗi, hệ thống **hoàn ngay trạng thái từ `dispatching` về lại `processing`** và ghi `sync_audit_logs('failed')` – nhân viên thấy ngay đơn quay về hàng chờ gom để đẩy lại, không bao giờ bị treo đơn; còn `orders.dlq.queue` đảm nhiệm lưu lỗi cho toàn bộ tiến trình bất đồng bộ chạy ngầm trong Worker."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py` (L143-L149, L182-L215)](../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py#L143-L215).

---

#### H15. Tại sao phải gửi tin nhắn mã vận đơn về khung chat khách qua hàng đợi FIFO riêng (`notifications.outbound.queue`) với nhịp `0,25s`? Làm sao kiện gộp 2 đơn không bị nhắn 2 lần?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa**.
- **Trả lời chuẩn:**
  > *"Thưa thầy, có 3 lý do kỹ thuật:*
  > 1. ***Cô lập tải (Bulkhead Pattern) & Không treo giao diện:*** *Khi đẩy 1 đợt 50 kiện, gọi tuần tự API gửi tin FB/Zalo ngay trong request HTTP sẽ làm treo giao diện Admin. Tách sang hàng đợi `notifications.outbound.queue` với luồng tiêu thụ riêng giúp giao diện phản hồi ngay lập tức và không bao giờ cản luồng nhận đơn mới `orders.inbound.queue`.*
  > 2. ***Điều tiết nhịp (FIFO + Pacing `0,25s`):*** *Đảm bảo khách đặt trước nhận tin trước và tránh bị Meta/Zalo giới hạn tần suất (Rate Limit `429`).*
  > 3. ***1 kiện gộp = 1 tin tổng hợp & chống nhắn trùng:*** *`build_tracking_message()` gom danh sách `order_codes` vào 1 tin duy nhất, `find_target_conversation()` chọn đúng hội thoại FB/Zalo khách tương tác gần nhất, và gắn khóa `external_message_id = NOTIFY_TRACK_{tracking_code}` (`UNIQUE(conversation_id, external_message_id)`) nên kể cả khi Replay DLQ cũng không bao giờ gửi lặp 2 tin."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/services/notification_service.py` (L34-L59, L142-L213)](../ptit-gomdon-middleware/middleware/app/services/notification_service.py#L142-L213).

---

### MỤC 10. NỀN TẢNG LAKEHOUSE 3 TẦNG (BRONZE – SILVER – GOLD VIEWS)

#### H16. Tại sao Biểu đồ lớp (`Hình 2.10`, tr. 58) có 13 lớp nhưng ERD (`Hình 2.18`, tr. 65) chỉ có 10 bảng vật lý? Tại sao tầng Gold dùng SQL View thay vì tạo bảng vật lý? 3 View này tính chính xác những gì khi mở trên `pgweb`?
- **Ai hay hỏi:** **TS. Đặng Ngọc Hùng** (chuyên soi tính nhất quán UML – ERD Chương 2) & **GVC.TS. Vũ Văn Thỏa** (khi xem trực tiếp 3 Gold Views trên `pgweb`).
- **Trả lời chuẩn (lý do thiết kế):**
  > *"Thưa thầy, trong 13 lớp thực thể ở `Hình 2.10`, 10 lớp đầu ánh xạ 1–1 xuống 10 bảng vật lý tầng Bronze – Silver (`raw_orders` + 9 bảng Silver); còn **3 lớp thống kê (`ChannelOrderStat`, `ChatConversionStat`, `SyncAuditSummaryStat`)** được hiện thực hóa bằng **3 SQL Views tầng Gold** (`v_orders_by_channel`, `v_chat_conversion_rate`, `v_sync_audit_summary`) tại `init_db.sql` và `database.py`.*
  > *Nhóm chọn SQL View thay vì tạo bảng tổng hợp vật lý vì ở quy mô SME (vài nghìn đến vài trăm nghìn đơn), View **không nhân bản dữ liệu**, **không bao giờ bị lệch số (stale data)** khi đơn vừa chuyển trạng thái hoặc hoàn hàng `returned`, và không cần viết job ETL đồng bộ. Khi dữ liệu lên hàng triệu dòng trong tương lai, chỉ cần đổi đúng 1 câu lệnh SQL sang `MATERIALIZED VIEW` kèm `REFRESH CONCURRENTLY`."*
- **Chi tiết 3 Gold Views (lưu ý tránh nhầm cột khi mở `pgweb`):**
  1. **`v_orders_by_channel` (`database.py` `L156-L168`):** Gom nhóm bảng `orders` theo **5 kênh** (`landing_page`, `facebook`, `zalo`, `shopee`, `tiktok`), tách số đơn theo 4 nhóm trạng thái (`draft_orders`, `processing_orders`, `pushed_orders`, `cancelled_orders`) và tổng doanh thu `gross_revenue` (**đã loại trừ** đơn `cancelled` và `returned`).
  2. **`v_chat_conversion_rate` (`database.py` `L172-L189`):** `LEFT JOIN conversations` với `orders` cho 2 kênh hội thoại (`facebook`, `zalo`), trả về tổng hội thoại (`total_conversations`), số hội thoại đã chuyển đổi có ít nhất 1 đơn hợp lệ không hủy/hoàn (`converted_conversations`), tổng đơn từ chat (`total_orders_from_chat`) và tỷ lệ chuyển đổi (`conversion_rate_pct`).
  3. **`v_sync_audit_summary` (`database.py` `L193-L207`):** **Đếm số lượt đồng bộ 2 chiều trong `sync_audit_logs` gom theo cột `action`** (không phải đếm số đơn đơn thuần): dòng `push_to_vietship` là lượt đẩy đơn/kiện đi, dòng `vietship_status_callback` là lượt nhận phản hồi cập nhật trạng thái ngược từ VietShip – mỗi chiều gồm `total_attempts`, `success_count`, `failed_count`, `success_rate_pct` và `last_sync_at`.
- **Câu nói chốt 15 giây khi show trực tiếp trên `pgweb`:**
  > *"Thưa thầy, tầng Gold gồm 3 SQL Views đọc trực tiếp từ tầng Silver theo thời gian thực: `v_orders_by_channel` thống kê sản lượng đơn và doanh thu sạch (đã loại đơn hủy/hoàn) cho cả 5 kênh; `v_chat_conversion_rate` đo tỷ lệ chuyển đổi từ hội thoại thành đơn hàng của Facebook và Zalo; còn `v_sync_audit_summary` giám sát độ tin cậy đồng bộ 2 chiều với VietShip, tách rõ từng chiều đẩy đơn đi (`push_to_vietship`) và chiều nhận phản hồi trạng thái về (`vietship_status_callback`)."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/core/database.py` (L156-L207)](../ptit-gomdon-middleware/middleware/app/core/database.py#L156-L207), [`ptit-gomdon-middleware/middleware/init_db.sql` (L128-L173)](../ptit-gomdon-middleware/middleware/init_db.sql#L128-L173) và [`ptit-gomdon-web/backend/src/controllers/orderController/orderAnalyticsController.js` (L104-L118)](../ptit-gomdon-web/backend/src/controllers/orderController/orderAnalyticsController.js#L104-L118).

---

#### H17 *(VÙNG MÌN #2)*. Trên ERD (`Hình 2.18`), tại sao 2 bảng `sku_mappings` và `channel_configs` đứng độc lập không có đường khóa ngoại nối với bảng nào?
- **Ai hay hỏi:** **TS. Đặng Ngọc Hùng** & **GVC.TS. Vũ Văn Thỏa**.
- **Trả lời chuẩn:**
  > *"Thưa thầy, đây là thiết kế có chủ đích:*
  > 1. ***Với `sku_mappings`:** Là bảng từ điển tra cứu `(source_channel, source_sku) -> standard_sku` trong pha chuyển đổi của Worker (được `ensure_schema_and_catalog()` nạp sẵn `3.190` dòng ánh xạ cho 290 SKU). Các đơn Landing Page, Facebook, Zalo dùng thẳng SKU chuẩn không đi qua bảng này; ngược lại nếu sàn Shopee/TikTok thay đổi mã hoặc xóa dòng mapping cũ thì lịch sử `order_items` đã bán **vẫn phải bất biến**, nên không buộc FK cứng từ `order_items` sang `sku_mappings`.*
  > 2. ***Với `channel_configs` (Vùng mìn #2):** Bảng này được thiết kế sẵn trong lược đồ để mở rộng đa cửa hàng (Multi-tenant) cho phép cấu hình động nhiều Fanpage/Shop mà không cần khởi động lại máy chủ; còn bảng `raw_orders` phải nhận cả sự kiện từ `vietship` (luồng callback ngược) nên không khóa FK sang `channel_configs`. Ở phạm vi demo 1 cửa hàng hiện tại, khóa bí mật đọc từ `.env` qua `config.py` để tách thông tin nhạy cảm khỏi DB."*
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/init_db.sql` (L98-L114)](../ptit-gomdon-middleware/middleware/init_db.sql#L98-L114), [`ptit-gomdon-middleware/middleware/app/core/database.py` (L144-L152)](../ptit-gomdon-middleware/middleware/app/core/database.py#L144-L152).

---

#### H18. Giải thích cơ chế `get_db_pool()` (`L18–L33`) và `db_transaction()` nhánh lồng nhau (`L37–L43`) trong `database.py`? Và `bronze_service.py` xử lý thế nào nếu bản ghi cũ bị lỗi `failed` gửi lại?
- **Ai hay hỏi:** **GVC.TS. Vũ Văn Thỏa** (khi mở `database.py` hoặc `bronze_service.py` kiểm tra code trực tiếp).
- **Trả lời chuẩn:**
  1. **Đoạn `get_db_pool()` (`database.py` `L18–L33`) – Mẫu Double-Checked Locking Singleton cho Connection Pool:**
     - **Vì sao dùng `ThreadedConnectionPool(minconn=2, maxconn=20)`:** Thay vì mở mới kết nối TCP + bắt tay xác thực PostgreSQL cho từng request (tốn 20–50 ms và dễ làm sập DB khi Webhook đổ về đồng loạt), Pool giữ sẵn tối thiểu `2` kết nối ấm và tối đa `20` kết nối tái sử dụng an toàn đa luồng.
     - **Vì sao kiểm tra `if _db_pool is None:` tới 2 lần bọc quanh `with _pool_lock:`?**
       - *`if _db_pool is None:` lần 1 (ngoài khóa, `L21`):* Tối ưu tốc độ – khi Pool đã khởi tạo xong, mọi request về sau trả về `_db_pool` ngay mà **không phải xếp hàng chờ `_pool_lock`** (tránh nghẽn cổ chai).
       - *`with _pool_lock:` + `if _db_pool is None:` lần 2 (trong khóa, `L22–L23`):* Chống tranh chấp (race condition) lúc mới khởi động – nếu 2 luồng A và B cùng đi qua `L21` khi `_db_pool` còn `None`, luồng A vào khóa tạo xong Pool trước; khi luồng B bước vào, `if` lần 2 thấy `_db_pool` đã khác `None` nên **không khởi tạo trùng Pool thứ hai** gây rò rỉ kết nối.
  2. **Đoạn `db_transaction()` nhánh `if existing is not None:` (`database.py` `L37–L43`) – Giao dịch lồng nhau (Re-entrant Transaction) qua `ContextVar`:**
     - Biến `_active_tx_cur` là `ContextVar` lưu cursor PostgreSQL của transaction đang mở trên **riêng luồng/ngữ cảnh hiện tại** (mặc định `None`).
     - Khi hàm cha đã mở `with db_transaction(...)`, nếu hàm con bên trong tiếp tục gọi lồng `with db_transaction(...)` (hoặc `with get_db()`), nó thấy `existing is not None` nên **tái sử dụng ngay cursor `existing` của transaction cha** thay vì mượn thêm kết nối thứ 2 từ Pool (tránh nguy cơ cạn Pool 20 kết nối hoặc tự Deadlock chính mình giữa 2 kết nối cùng luồng).
     - Nếu nhánh lồng bên trong có truyền `advisory_lock_key`, nó chạy `SELECT pg_advisory_xact_lock(hashtext(%s))` **ngay trên transaction `existing`** để khóa tự nhả theo giao dịch cha; rồi `yield existing` và `return` sớm – **tuyệt đối không `COMMIT`/`ROLLBACK` sớm** ở hàm con, toàn bộ quyền `COMMIT`/`ROLLBACK` và trả kết nối `putconn` thuộc duy nhất về khối `db_transaction` ngoài cùng.
  3. **Tái xử lý bản ghi Bronze lỗi (`bronze_service.py`):** Trong `save_to_bronze()`, lệnh `INSERT ... ON CONFLICT (source_channel, source_order_id) DO NOTHING` chỉ trả `None` (bỏ qua trùng) khi `process_status == 'processed'`; nếu bản ghi cũ đang kẹt `'pending'` hoặc `'failed'`, hàm trả lại `id` cũ để cho phép đẩy lại vào RabbitMQ phục hồi đơn.
- **Mở chứng minh:** [`ptit-gomdon-middleware/middleware/app/core/database.py` (L18-L71)](../ptit-gomdon-middleware/middleware/app/core/database.py#L18-L71), [`ptit-gomdon-middleware/middleware/app/services/bronze_service.py` (L6-L35)](../ptit-gomdon-middleware/middleware/app/services/bronze_service.py#L6-L35).

---

### MỤC 12. WEB HUB (REACT + BFF), SWAGGER & HẠ TẦNG KHỞI CHẠY

#### H19. Tính năng tìm kiếm substring (kể cả ngày/giờ VN `12/12`, `17:49`), sắp xếp và phân trang hoạt động thế nào để vừa đúng múi giờ Việt Nam vừa chống SQL Injection ở `sortBy`? Tại sao dùng Polling 5 giây thay vì WebSocket?
- **Ai hay hỏi:** **TS. Đặng Ngọc Hùng**.
- **Trả lời chuẩn:**
  > *"Thưa thầy:*
  > 1. ***Tìm kiếm ngày/giờ VN & Chống SQLi ở `orderQueryBuilder.js`:*** *PostgreSQL lưu `TIMESTAMPTZ` (UTC), nên khi tìm kiếm ngày giờ nhóm ép múi giờ tường minh `to_char(o.created_at AT TIME ZONE 'Asia/Ho_Chi_Minh', 'HH24:MI:SS DD/MM/YYYY') ILIKE $p` kết hợp truy vấn tham số hóa (`$1, $2...`) cho toàn bộ 6 nhóm cột (mã đơn, khách/SĐT, vận đơn, SKU, ngày/giờ, tổng tiền). Riêng tham số `sortBy` không truyền được qua bind parameter SQL nên nhóm chặn bằng **bảng trắng `ORDER_SORT_COLUMNS`** (L3-L11) – mọi giá trị lạ như `DROP TABLE orders` đều tự fallback an toàn về `created_at`.*
  > 2. ***Tại sao chọn Polling 5s kết hợp `realtimeCache.ts` thay vì WebSocket:*** *Với quy mô đội trực 2–10 nhân viên của cửa hàng SME, Polling 5 giây kèm `COUNT(*) OVER()` phân trang server-side cực nhẹ, tự phục hồi mượt khi đứt Wi-Fi hoặc đi qua reverse proxy mà không cần duy trì hàng loạt kết nối stateful WebSocket; khi mở rộng quy mô lớn có thể thay lớp đọc này bằng Server-Sent Events (SSE) hoặc WebSocket.*
  > 3. ***Swagger hợp nhất 11 nhóm tại `:8000/docs`:*** *`openapi_builder.py` tự fetch `/api/openapi.json` từ BFF `:4000` ghép cùng FastAPI `:8000` để hội đồng và kiểm thử viên test trọn vẹn toàn hệ thống trên 1 giao diện duy nhất."*
- **Mở chứng minh:** [`ptit-gomdon-web/backend/src/controllers/orderController/orderQueryBuilder.js` (L3-L60)](../ptit-gomdon-web/backend/src/controllers/orderController/orderQueryBuilder.js#L3-L60), [`ptit-gomdon-middleware/middleware/app/core/openapi_builder.py`](../ptit-gomdon-middleware/middleware/app/core/openapi_builder.py).

---

## PHẦN 4. TÓM GỌN 3 "VÙNG MÌN" (CẢ 3 ĐỀU Ở PHẦN HÙNG) & CHECKLIST TRƯỚC 14H00 CHIỀU NAY (21/12)

### 4.1. Thuộc lòng 3 "Vùng mìn" để không bao giờ đứng hình
1. **Mìn #1 – Ẩn bình luận Facebook chứa SĐT (`H3` – Mục 2):** Có trong thiết kế `Hình 2.3`, `Bảng 2.5`, `Hình 2.13`; chưa cài nhánh `entry.changes`/`feed` trong `api/facebook.py` do Meta yêu cầu Business App Review quyền `pages_manage_engagement`.
2. **Mìn #2 – Bảng `channel_configs` (`H17` – Mục 10):** Đã tạo schema đầy đủ trong `init_db.sql` cho mở rộng Multi-tenant; bản chạy 1 cửa hàng hiện nạp khóa bí mật từ `.env` qua `config.py`.
3. **Mìn #3 – Nhánh lỗi đẩy lô `Hình 2.7` (`H14` – Mục 7):** Use Case vẽ gộp Retry/DLQ; code thực tế `dispatch.py` hoàn đơn từ `dispatching` về `processing` + ghi `sync_audit_logs('failed')` (khớp `Bảng 2.9 Ngoại lệ 4`) để giao diện Admin thấy ngay đơn quay lại hàng chờ, còn `orders.dlq.queue` phục vụ Worker bất đồng bộ.

### 4.2. Checklist mở sẵn 5 phút trước giờ gặp Thầy Thỏa (14h00 ngày 21/12 tại nhà A2)
1. **Khởi động 100% Offline không cần Wi-Fi:** Chạy `.\bin\start-all.ps1 -NoTunnel` (tắt thử Wi-Fi kiểm tra trước từ sáng).
2. **Mở sẵn 5 cửa sổ trình duyệt (zoom `125%`):**
   - Web Hub (`http://localhost:3000`): đăng nhập sẵn `admin`, có sẵn dữ liệu 5 kênh + **2 đơn FB/Zalo cùng địa chỉ đang ở `Chờ gom đợt`**.
   - Landing Page (`http://localhost:8000`): sẵn sàng đặt 1 đơn thử trừ tồn kho.
   - Swagger (`http://localhost:8000/docs`) & Mock VietShip (`http://localhost:8001/docs`): sẵn sàng bấm `/advance` chuyển `returned` hoàn tồn.
   - `pgweb` (`http://localhost:8081`): mở sẵn mục **Views** chứng minh 3 Gold Views thật.
   - RabbitMQ UI (`http://localhost:15672` – `admin` / `RabbitAdmin@2026`): mở sẵn tab **Queues** chỉ 3 hàng đợi.
3. **VS Code mở sẵn 4 file "át chủ bài" phần của Hùng:**
   - [`ptit-gomdon-middleware/middleware/init_db.sql`](../ptit-gomdon-middleware/middleware/init_db.sql) (Lakehouse 3 tầng + 3 Gold Views)
   - [`ptit-gomdon-middleware/middleware/app/services/inventory_service.py`](../ptit-gomdon-middleware/middleware/app/services/inventory_service.py) (`pg_advisory_xact_lock` + `sorted_skus` chống Deadlock)
   - [`ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py`](../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py) (lõi FB/Zalo + khóa `conv:` + fallback 6 tin DB + ghi Redis sau commit)
   - [`ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py`](../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py) (`FOR UPDATE SKIP LOCKED` + `dispatching` + gom kiện + FIFO notify)
4. **Mang theo:** Laptop sạc đầy + sạc + chuột + **sổ tay & bút** ghi chép đầy đủ góp ý của thầy Thỏa để hoàn thiện Slide & chốt cho Thứ 6 (25/12).
