# 02. Hệ Thống Chiến Đấu (Battle System)

> **Mô tả:** Hướng dẫn cơ chế hệ màu thuộc tính, các loại Thẻ Arts, Unique Gauge, Status Icons và kỹ năng đặc biệt.
> **Nguồn tài liệu chính thức:** [https://dblegends.net/help](https://dblegends.net/help)

---

## 📌 DANH SÁCH CÁC MỤC HƯỚNG DẪN (CONTENTS)

* [Quy Tắc Trận Đấu (Battle Rules)](#quy-t-c-tr-n-u-battle-rules)
* [Thuộc Tính Hệ Màu (Elements)](#thu-c-t-nh-h-m-u-elements)
* [Đảo Nguồn Thuộc Tính (Reverse Element)](#o-ngu-n-thu-c-t-nh-reverse-element)
* [Thuộc Tính Thượng Cấp (Superior Elements)](#thu-c-t-nh-th-ng-c-p-superior-elements)
* [Các Loại Thẻ Bài Arts Card](#c-c-lo-i-th-b-i-arts-card)
* [Thanh Năng Lượng Ki (Ki Gauge)](#thanh-n-ng-l-ng-ki-ki-gauge)
* [Sát Thương Trọng Đòn (Heavy Attacks)](#s-t-th-ng-tr-ng-n-heavy-attacks)
* [Yêu Cầu Cấp Độ Arts Boost](#y-u-c-u-c-p-arts-boost)
* [Khoảng Cách Cự Ly Đối Thủ](#kho-ng-c-ch-c-ly-i-th)
* [Đòn Tấn Công Tầm Xa (Ranged Attacks)](#n-t-n-c-ng-t-m-xa-ranged-attacks)
* [Đấu Chưởng Dokabaki Impact](#u-ch-ng-dokabaki-impact)
* [Tuyệt Chiêu Nổ Ngọc (Rising Rush)](#tuy-t-chi-u-n-ng-c-rising-rush)
* [Hiệu Ứng Tăng Chỉ Số (Attribute Upgrade) & Buff](#hi-u-ng-t-ng-ch-s-attribute-upgrade-buff)
* [Hiệu Ứng Giảm Chỉ Số & Trạng Thái Bất Lợi](#hi-u-ng-gi-m-ch-s-tr-ng-th-i-b-t-l-i)
* [Các Dạng Đòn Tấn Công (Attack Types)](#c-c-d-ng-n-t-n-c-ng-attack-types)
* [Phong Cách Chiến Đấu (Battle Style)](#phong-c-ch-chi-n-u-battle-style)
* [Chiêu Tuyệt Kỹ (Special Move)](#chi-u-tuy-t-k-special-move)
* [Biểu Tượng Trạng Thái (Status Icons)](#bi-u-t-ng-tr-ng-th-i-status-icons)
* [Cơ Chế Giáp (Armor) & Phá Giáp (Armor Break)](#c-ch-gi-p-armor-ph-gi-p-armor-break)
* [Chế Độ Tự Động (Auto Mode)](#ch-t-ng-auto-mode)
* [Tốc Độ Rút Thẻ Arts (Card Draw Speed)](#t-c-r-t-th-arts-card-draw-speed)
* [Đòn Đánh Ki & Đòn Đánh Vật Lý](#n-nh-ki-n-nh-v-t-l)
* [Thanh Cơ Chế Riêng (Unique Gauge)](#thanh-c-ch-ri-ng-unique-gauge)
* [Thanh Đồng Bộ (Synchro Gauge)](#thanh-ng-b-synchro-gauge)
* [Thanh Kích Hoạt (Active Gauge)](#thanh-k-ch-ho-t-active-gauge)
* [Trận Đấu Nhanh (Quick Battle)](#tr-n-u-nhanh-quick-battle)
* [Mục Tiêu Áp Dụng Hiệu Ứng Nội Tại](#m-c-ti-u-p-d-ng-hi-u-ng-n-i-t-i)
* [Hiển Thị Sát Thương Kỹ Năng](#hi-n-th-s-t-th-ng-k-n-ng)
* [Kỹ Năng Khởi Đầu Trận Đấu (Starter Ability)](#k-n-ng-kh-i-u-tr-n-u-starter-ability)
* [Hiệu Ứng Nội Tại Rút Thẻ Bài](#hi-u-ng-n-i-t-i-r-t-th-b-i)
* [Giảm Sát Thương Nhận Vào (Giảm Sát Thương Nhận Vào (Sustained CUT))](#gi-m-s-t-th-ng-nh-n-v-o-sustained-cut)
* [Xuyên Giảm Sát Thương (Damage Guard Penetration)](#xuy-n-gi-m-s-t-th-ng-damage-guard-penetration)
* [Đổi Người Đỡ Đòn Đặc Biệt (Special Cover Change)](#i-ng-i-n-c-bi-t-special-cover-change)
* [Khóa Special Cover Change Kẻ Địch](#kh-a-special-cover-change-k-ch)
* [Vô Hiệu Hóa Hành Động Ngắt Combo Địch](#v-hi-u-h-a-h-nh-ng-ng-t-combo-ch)
* [Bảo Vệ Thẻ Bài Tránh Bị Hủy](#b-o-v-th-b-i-tr-nh-b-h-y)
* [Bảo Vệ Ngọc Rồng Tránh Bị Rút](#b-o-v-ng-c-r-ng-tr-nh-b-r-t)
* [Bảo Vệ Thanh Ki Tránh Bị Giảm](#b-o-v-thanh-ki-tr-nh-b-gi-m)
* [Giảm Thời Gian Chờ Khi Đổi Nhân Vật Out](#gi-m-th-i-gian-ch-khi-i-nh-n-v-t-out)
* [Giảm Ngay Thời Gian Chờ Cho Đồng Đội](#gi-m-ngay-th-i-gian-ch-cho-ng-i)
* [Tăng Thời Gian Chờ Đổi Nhân Vật Của Địch](#t-ng-th-i-gian-ch-i-nh-n-v-t-c-a-ch)
* [Gây Tăng Thời Gian Chờ Đổi Tướng Cho Địch](#g-y-t-ng-th-i-gian-ch-i-t-ng-cho-ch)
* [Cướp Ngọc Rồng Của Kẻ Địch](#c-p-ng-c-r-ng-c-a-k-ch)
* [Hiệu Ứng Khóa (Khóa Bài, Khóa Main, Khóa RR)](#hi-u-ng-kh-a-kh-a-b-i-kh-a-main-kh-a-rr)
* [Xóa Bỏ Hiệu Ứng Khóa](#x-a-b-hi-u-ng-kh-a)
* [Khóa Đổi Nhân Vật Địch (Khóa Vĩnh Viễn & Khóa Tạm Thời)](#kh-a-i-nh-n-v-t-ch-kh-a-v-nh-vi-n-kh-a-t-m-th-i)
* [Nội Tại Sống Lại (Endurance)](#n-i-t-i-s-ng-l-i-endurance)
* [Khóa Nội Tại Sống Lại (Nullify Endurance)](#kh-a-n-i-t-i-s-ng-l-i-nullify-endurance)
* [Cơ Chế Hồi Sinh (Revive) & Phá Hồi Sinh](#c-ch-h-i-sinh-revive-ph-h-i-sinh)
* [Nội Tại Thừa Kế Kế Thừa (Succession)](#n-i-t-i-th-a-k-k-th-a-succession)
* [Trạng Thái Bất Tử (Indestructible)](#tr-ng-th-i-b-t-t-indestructible)
* [Cơ Chế Lội Ngược Dòng Hồi Sinh (Comeback)](#c-ch-l-i-ng-c-d-ng-h-i-sinh-comeback)
* [Cơ Chế Đỡ Đòn Cứu Mạng (KO Guard)](#c-ch-n-c-u-m-ng-ko-guard)
* [Đòn Phản Công Cuối Cùng (Final Counter)](#n-ph-n-c-ng-cu-i-c-ng-final-counter)
* [Triệu Hồi Nhân Vật Tri Kỷ / Dự Bị (Summon Backup)](#tri-u-h-i-nh-n-v-t-tri-k-d-b-summon-backup)
* [Đòn Tấn Công Đổi Tướng Liên Hoàn (Switch Attack)](#n-t-n-c-ng-i-t-ng-li-n-ho-n-switch-attack)
* [Đòn Tấn Công Phá Cover Change Địch](#n-t-n-c-ng-ph-cover-change-ch)
* [Cơ Chế Chặn Rising Rush Địch (RR Disrupt)](#c-ch-ch-n-rising-rush-ch-rr-disrupt)
* [Thao Tác Tương Tác Thẻ Arts (Arts Action)](#thao-t-c-t-ng-t-c-th-arts-arts-action)
* [Các Dạng Phản Công Tự Động (Autocounter Types)](#c-c-d-ng-ph-n-c-ng-t-ng-autocounter-types)
* [Các Dạng Hành Động Đỡ Đòn (Guard Action Types)](#c-c-d-ng-h-nh-ng-n-guard-action-types)
* [Các Dạng Hành Động Né Tránh (Evade Action Types)](#c-c-d-ng-h-nh-ng-n-tr-nh-evade-action-types)
* [Triệt Hạ Kỹ Năng Phạm Vi Rộng Địch](#tri-t-h-k-n-ng-ph-m-vi-r-ng-ch)
* [Sát Thương Lan Vào Nhân Vật Dự Bị](#s-t-th-ng-lan-v-o-nh-n-v-t-d-b)
* [Hiệu Ứng Đặc Biệt Khi Đấu Chưởng Dokabaki](#hi-u-ng-c-bi-t-khi-u-ch-ng-dokabaki)
* [Giới Hạn Tối Đa Khả Năng Hồi Máu (Healing Limit)](#gi-i-h-n-t-i-a-kh-n-ng-h-i-m-u-healing-limit)
* [Vô Hiệu Hóa Toàn Bộ Cơ Chế Chống Hạ Gục](#v-hi-u-h-a-to-n-b-c-ch-ch-ng-h-g-c)

---

<a id="quy-t-c-tr-n-u-battle-rules"></a>
### Quy Tắc Trận Đấu (Battle Rules)

Trò chơi này là game ARPG hành động chiến thuật kết hợp thẻ bài lệnh.

Chọn tối đa 3 nhân vật từ đội hình 6 người để chiến đấu đánh bại toàn bộ đối thủ.

Nếu hết giờ thi đấu, bạn sẽ bị tính thua bất kể còn bao nhiêu máu.

*Một số trận đấu Cốt truyện có thể có điều kiện chiến thắng đặc biệt.

*Khi hết giờ trong chế độ PvP, người chơi gây nhiều tổng sát thương hơn sẽ giành chiến thắng.

---

<a id="thu-c-t-nh-h-m-u-elements"></a>
### Thuộc Tính Hệ Màu (Elements)

Mỗi nhân vật đều sở hữu một Thuộc tính (Element / Hệ màu).

Khi tấn công với ưu thế thuộc tính (khắc màu), nhân vật sẽ gây nhiều sát thương hơn.

Nếu bị bất lợi thuộc tính (bị khắc màu), họ sẽ gây ít sát thương hơn.

*Tuy nhiên, các thuộc tính cơ bản sẽ không bị giảm sát thương khi đánh vào hệ DRK (Bóng tối).

[CÁC THUỘC TÍNH CƠ BẢN]

• RED (Đỏ): Khắc YEL (Vàng), Bị khắc bởi BLU (Xanh dương)

• YEL (Vàng): Khắc PUR (Tím), Bị khắc bởi RED (Đỏ)

• PUR (Tím): Khắc GRN (Xanh lá), Bị khắc bởi YEL (Vàng)

• GRN (Xanh lá): Khắc BLU (Xanh dương), Bị khắc bởi PUR (Tím)

• BLU (Xanh dương): Khắc RED (Đỏ), Bị khắc bởi GRN (Xanh lá)

[CÁC THUỘC TÍNH ĐẶC BIỆT]

• DRK (Bóng tối): Khắc tất cả hệ màu cơ bản & thượng cấp, Bị khắc bởi LGT

• LGT (Ánh sáng): Khắc hệ DRK, Không có điểm yếu thuộc tính!

![help_0101_01.png](https://dblegends.net/assets/help/help_0101_01.png)

![help_0101_02.png](https://dblegends.net/assets/help/help_0101_02.png)

---

<a id="o-ngu-n-thu-c-t-nh-reverse-element"></a>
### Đảo Nguồn Thuộc Tính (Reverse Element)

Khi sở hữu hiệu ứng Đảo Nguồn Thuộc Tính (Reverse Element), các thuộc tính ưu thế (khắc màu) của bạn sẽ bị coi là bất lợi (bị khắc) và ngược lại các thuộc tính bất lợi sẽ trở thành ưu thế.

Nhân vật sở hữu hiệu ứng này sẽ hiển thị biểu tượng chữ Reverse (Đảo ngược) nằm kế bên biểu tượng thuộc tính của họ.

Ví dụ: Nếu một nhân vật thuộc tính RED bị đảo thuộc tính, họ sẽ chuyển sang khắc BLU và bị khắc bởi YEL.

*Hiệu ứng Đảo Nguồn Thuộc Tính chỉ ảnh hưởng đến các Thuộc tính cơ bản (RED, YEL, PUR, GRN, BLU). Hiệu ứng này không áp dụng cho hệ DRK và LGT.

Khi hai nhân vật cùng bị đảo thuộc tính đối đầu với nhau, việc đối thủ có bị đảo thuộc tính hay không sẽ không ảnh hưởng và chỉ xét theo thuộc tính gốc ban đầu của họ.

Ví dụ: Nếu nhân vật thuộc tính RED bị đảo thuộc tính, họ sẽ khắc hệ BLU & Reverse BLU, đồng thời bị khắc bởi YEL & Reverse YEL.

![help_0121_01.png](https://dblegends.net/assets/help/help_0121_01.png)

---

<a id="thu-c-t-nh-th-ng-c-p-superior-elements"></a>
### Thuộc Tính Thượng Cấp (Superior Elements)

"Thuộc tính Thượng cấp (Superior Elements) gia tăng thêm lượng sát thương cực lớn so với thuộc tính thông thường khi nhân vật tấn công với ưu thế khắc màu. Tuy nhiên, lượng sát thương nhận vào khi bị bất lợi thuộc tính vẫn giữ nguyên như thuộc tính bình thường.

*Tương tự thuộc tính thường, Thuộc tính Thượng cấp sẽ bị giảm sát thương khi bị bất lợi màu, ngoại trừ khi đánh với hệ DRK.

Mối quan hệ khắc chế giữa các Thuộc tính Thượng cấp hoàn toàn giống hệt với các Thuộc tính thông thường.

Khi văn bản đề cập đến một Thuộc tính thông thường (ví dụ: mục tiêu hiệu ứng nội tại hoặc điều kiện gắn Trang bị), nó cũng tự động áp dụng cho cả Thuộc tính Thượng cấp tương ứng.

[BIỂU TƯỢNG THUỘC TÍNH THƯỢNG CẤP]

・RED+

![help_0163_01.png](https://dblegends.net/assets/help/help_0163_01.png)

・YEL+

![help_0163_02.png](https://dblegends.net/assets/help/help_0163_02.png)

・PUR+

![help_0163_03.png](https://dblegends.net/assets/help/help_0163_03.png)

・GRN+

![help_0163_04.png](https://dblegends.net/assets/help/help_0163_04.png)

・BLU+

![help_0163_05.png](https://dblegends.net/assets/help/help_0163_05.png)

・DRK+

![help_0163_06.png](https://dblegends.net/assets/help/help_0163_06.png)

・LGT+

![help_0163_07.png](https://dblegends.net/assets/help/help_0163_07.png)

---

<a id="c-c-lo-i-th-b-i-arts-card"></a>
### Các Loại Thẻ Bài Arts Card

Có nhiều loại Thẻ Bài Arts Card khác nhau:

• Thẻ Strike (Tấn công cận chiến)

　Lao về phía đối thủ và tung đòn tấn công cận chiến.

![help_0102_01.png](https://dblegends.net/assets/help/help_0102_01.png)

• Thẻ Blast (Tấn công chưởng tầm xa)

　Bắn ra các chưởng Ki từ vị trí hiện tại.

![help_0102_02.png](https://dblegends.net/assets/help/help_0102_02.png)

• Thẻ Special Move (Tuyệt kỹ đặc trưng)

　Tấn công bằng chiêu Tuyệt kỹ đặc trưng của từng nhân vật.

![help_0102_03.png](https://dblegends.net/assets/help/help_0102_03.png)

• Thẻ Special Skill (Kỹ năng đặc biệt - Thẻ Xanh Lá)

　Kích hoạt các hiệu ứng đặc biệt riêng cho từng nhân vật.

![help_0102_04.png](https://dblegends.net/assets/help/help_0102_04.png)

• Thẻ Awakened (Kỹ năng thức tỉnh)

　Kích hoạt đòn tấn công thức tỉnh đặc biệt.

　(Chỉ một số nhân vật sở hữu thẻ bài này.)

![help_0102_05.png](https://dblegends.net/assets/help/help_0102_05.png)

• Thẻ Ultimate (Tuyệt kỹ tối thượng)

　Tấn công bằng tuyệt kỹ tối thượng mạnh hơn cả Special Move.

　(Chỉ một số nhân vật sở hữu thẻ bài này.)

![help_0102_06.png](https://dblegends.net/assets/help/help_0102_06.png)

---

<a id="thanh-n-ng-l-ng-ki-ki-gauge"></a>
### Thanh Năng Lượng Ki (Ki Gauge)

Hiển thị lượng Ki còn lại. Ki bị tiêu tốn khi dùng Thẻ Arts và tự động hồi phục theo thời gian.

---

<a id="s-t-th-ng-tr-ng-n-heavy-attacks"></a>
### Sát Thương Trọng Đòn (Heavy Attacks)

Khi nhân vật sử dụng đòn đánh Arts, có tỷ lệ đòn đánh biến thành Heavy Attack (Đòn Trọng Đòn) gây thêm sát thương.

*Các đòn đánh từ nhân vật khách mời hoặc kẻ địch (ngoại trừ trong TOP và Guild Battle) không thể biến thành Heavy Attack.

Khi đòn Heavy Attack xuất hiện, có cơ hội biến thành Super Heavy Attack gây sát thương cực lớn vượt trội.

*Đòn Heavy Attack / Super Heavy Attack sẽ không xuất hiện trong chế độ PvP.

Nâng cấp chỉ số Heavy Attack của nhân vật thông qua tính năng Arts Boost sẽ gia tăng tỷ lệ kích hoạt đòn Heavy và Super Heavy Attack.

Khi điều khiển nhân vật trong trận đấu, cấp độ chỉ số Heavy Attack sẽ hiển thị ở góc dưới của từng Thẻ Arts.

*Chỉ số này sẽ không hiển thị trong các trận đấu không cho phép xuất hiện đòn Heavy và Super Heavy Attack.

Đòn Heavy và Super Heavy Attack sẽ không áp dụng cho các đòn đánh sau:

• Rising Rush (Tuyệt chiêu nổ ngọc)

• All-Out Rush (Tổng lực tấn công)

• Rising Rush (Tuyệt chiêu nổ ngọc) Z

---

<a id="y-u-c-u-c-p-arts-boost"></a>
### Yêu Cầu Cấp Độ Arts Boost

Một số màn chơi Cốt truyện sẽ có Yêu Cầu Cấp Độ Arts Boost. Nếu cấp độ Arts Boost của nhân vật không đạt mức yêu cầu quy định, các đòn đánh Arts tương ứng sẽ bị giảm sát thương gây ra.

*Nếu đòn đánh không đáp ứng nhiều yêu cầu cùng lúc, chỉ có hiệu ứng giảm sát thương mạnh nhất được áp dụng.

*Nhân vật khách mời không cần đáp ứng Yêu Cầu Cấp Độ Arts Boost.

Nếu màn chơi Cốt truyện có Yêu Cầu Cấp Độ Arts Boost, bạn có thể kiểm tra trực tiếp thông số này trong phần Chi tiết Màn chơi (Story Details).

Các đòn Arts bị ảnh hưởng, cấp độ yêu cầu và tỷ lệ giảm sát thương sẽ thay đổi tùy theo từng màn chơi.

Các đòn tấn công sau đây sẽ bị ảnh hưởng bởi Yêu Cầu Cấp Độ Arts Boost:

• Rising Rush (Tuyệt chiêu nổ ngọc)

• All-Out Rush (Tổng lực tấn công)

• Rising Rush (Tuyệt chiêu nổ ngọc) Z

---

<a id="kho-ng-c-ch-c-ly-i-th"></a>
### Khoảng Cách Cự Ly Đối Thủ

Khoảng cách chiến đấu được chia thành Cự ly Ngắn, Trung Bình và Xa. Mỗi đòn Arts có tầm đánh khác nhau.

---

<a id="n-t-n-c-ng-t-m-xa-ranged-attacks"></a>
### Đòn Tấn Công Tầm Xa (Ranged Attacks)

Các đòn đánh tầm xa hiển thị Vùng Nguy Hiểm màu đỏ dưới chân sẽ không thể né bằng Vanishing Step. Hãy vuốt di chuyển thoát khỏi vùng đỏ.

---

<a id="u-ch-ng-dokabaki-impact"></a>
### Đấu Chưởng Dokabaki Impact

Đấu Chưởng Dokabaki Impact xuất hiện khi 2 đòn Strike có uy lực ngang nhau đâm vào nhau. Nhấn nhanh màn hình để tích lực đè bẹp đối thủ.

*Và một số chiêu Tuyệt Kỹ (Special Move).

---

<a id="tuy-t-chi-u-n-ng-c-rising-rush"></a>
### Tuyệt Chiêu Nổ Ngọc (Rising Rush)

Dùng Thẻ Arts có gắn Ngọc Rồng để nạp vào khay. Tích đủ 7 viên Ngọc Rồng, nút kích hoạt Rising Rush sẽ xuất hiện.

Chạm vào nút để tung ra đòn dứt điểm tổng lực Rising Rush cực kỳ mạnh mẽ!

Chỉ có tối đa 1 hiệu ứng kỹ năng can thiệp vào kết quả đoán thẻ Rising Rush được kích hoạt trong mỗi đòn Rising Rush.

---

<a id="hi-u-ng-t-ng-ch-s-attribute-upgrade-buff"></a>
### Hiệu Ứng Tăng Chỉ Số (Attribute Upgrade) & Buff

Hiệu ứng Buff Effect là gì?

Là hiệu ứng ban tặng một trạng thái đặc biệt cho nhân vật.

Dưới đây là một số ví dụ về hiệu ứng:

• Dragon Ball Protection: Bảo vệ Ngọc Rồng tránh bị cướp/rút

• Hand Protection: Bảo vệ thẻ bài trên tay tránh bị hủy

• Ki Protection: Bảo vệ thanh Ki tránh bị hút/giảm

• Hồi 1 lần vô hiệu hóa hiệu ứng giảm chỉ số (Attribute Downgrade)

• Hồi 1 lần vô hiệu hóa trạng thái bất lợi (Abnormal Condition)

• Vô hiệu hóa Special Cover Change (Đỡ đòn thay đặc biệt) của đối thủ

• Xuyên nội tại Sống lại (Endurance Penetration)

Hiệu ứng Attribute Upgrade (Tăng chỉ số) là gì?

Là hiệu ứng giúp cường hóa các chỉ số cụ thể của nhân vật.

Dưới đây là một số ví dụ về hiệu ứng:

• Tăng sát thương gây ra +10%

• Tăng khả năng giảm sát thương nhận vào +10%

• Giảm lượng Ki tiêu tốn của tất cả Thẻ Arts -5 Ki

• Tăng tỷ lệ xuyên giáp/giảm sát thương của đối thủ +10%

---

<a id="hi-u-ng-gi-m-ch-s-tr-ng-th-i-b-t-l-i"></a>
### Hiệu Ứng Giảm Chỉ Số & Trạng Thái Bất Lợi

Một số kỹ năng có thể gây Trạng thái bất lợi (Abnormal Condition) lên nhân vật.

Các hiệu ứng này sẽ tự động kết thúc sau một khoảng thời gian chờ nhất định.

[DANH SÁCH CÁC TRẠNG THÁI BẤT LỢI]

• Faint (Choáng): Nhân vật bị tê liệt hoàn toàn không thể thao tác

• Poison (Độc): Nhân vật bị rút máu liên tục theo thời gian

• Bleed (Chảy máu): Nhân vật bị mất máu liên tục theo thời gian

Attribute Downgrade (Giảm chỉ số) làm suy yếu năng lực của nhân vật.

Dưới đây là một số ví dụ về hiệu ứng:

• Tăng sát thương nhận vào +10%

• Giảm khả năng hồi phục HP -10%

• Tăng lượng Ki tiêu tốn của tất cả Thẻ Arts +10 Ki

• Giảm uy lực đòn Tuyệt kỹ Special Move -10%

---

<a id="c-c-d-ng-n-t-n-c-ng-attack-types"></a>
### Các Dạng Đòn Tấn Công (Attack Types)

Khi dùng Thẻ Arts để tấn công, có 3 Dạng Đòn Tấn Công: Dạng Strike (Vật lý), Dạng Blast (Bắn chưởng) và Dạng Hỗn hợp (Mixed).

Các chỉ số khác nhau (Strike ATK hoặc Blast ATK) sẽ được dùng để tính toán sát thương gây ra.

Ngay cả khi hai thẻ Arts dùng cùng tham số, sát thương và lượng Ki tiêu tốn vẫn có thể khác nhau tùy theo nhân vật.

Đòn đánh cũng sở hữu 4 Thuộc tính sát thương: Impact (Va đập), Slice (Chém cắt), Pierce (Đâm xuyên), Explode (Bộc phát).

---

<a id="phong-c-ch-chi-n-u-battle-style"></a>
### Phong Cách Chiến Đấu (Battle Style)

Mỗi nhân vật sở hữu một

"Phong Cách Chiến Đấu" (Battle Style)

riêng biệt mang lại cho họ

ưu thế đặc trưng.

Melee Type (Cận Chiến)

 - Vượt trội về tấn công cận chiến

Ranged Type (Tầm Xa)

 - Vượt trội về tấn công tầm xa

Defense Type (Phòng Thủ)

 - Vượt trội về phòng thủ

Support Type (Hỗ Trợ):

 - Vượt trội về tăng/giảm chỉ số

---

<a id="chi-u-tuy-t-k-special-move"></a>
### Chiêu Tuyệt Kỹ (Special Move)

Loại tấn công của Chiêu Tuyệt Kỹ (Special Move) sẽ khác nhau tùy theo kỹ năng.

---

<a id="bi-u-t-ng-tr-ng-th-i-status-icons"></a>
### Biểu Tượng Trạng Thái (Status Icons)

Biểu tượng trạng thái sẽ được hiển thị khi nhân vật của bạn đang chịu hiệu ứng từ kỹ năng.

Các biểu tượng trạng thái được phân loại như sau.

Một số biểu tượng trạng thái tiêu biểu được minh họa trong các hình ảnh dưới đây.

・Attribute Upgrade

Các chỉ số của nhân vật được gia tăng cường hóa:

Icon Trạng Thái | Hiệu Ứng

![BIcn_StrikeAttackParamUp.png](https://dblegends.net/assets/help/BIcn_StrikeAttackParamUp.png)

Tăng Sát Thương Strike (Vật lý) UP

![BIcn_ShotAttackParamUp.png](https://dblegends.net/assets/help/BIcn_ShotAttackParamUp.png)

Tăng Sát Thương Blast (Bắn chưởng) UP

![BIcn_DamageUp.png](https://dblegends.net/assets/help/BIcn_DamageUp.png)

Tăng Sát Thương Gây Ra UP

![BIcn_DamageUp_ArtsStrike.png](https://dblegends.net/assets/help/BIcn_DamageUp_ArtsStrike.png)

Tăng Uy Lực Thẻ Strike UP

![BIcn_DamageUp_ArtsShot.png](https://dblegends.net/assets/help/BIcn_DamageUp_ArtsShot.png)

Tăng Uy Lực Thẻ Blast UP

![BIcn_DamageUp_ArtsSpecial.png](https://dblegends.net/assets/help/BIcn_DamageUp_ArtsSpecial.png)

Tăng Uy Lực Thẻ Special Move UP

![BIcn_ReceiveDamageDown_SuicideExplosion.png](https://dblegends.net/assets/help/BIcn_ReceiveDamageDown_SuicideExplosion.png)

Giảm Sát Thương Tự Nổ DOWN

![BIcn_DamageUp_SuicideExplosione.png](https://dblegends.net/assets/help/BIcn_DamageUp_SuicideExplosione.png)

Self-Destruct Tăng Sát Thương Gây Ra UP

![BIcn_AttributeUp.png](https://dblegends.net/assets/help/BIcn_AttributeUp.png)

Tăng Khắc Chế Thuộc Tính UP

![BIcn_Critical_DamageUp.png](https://dblegends.net/assets/help/BIcn_Critical_DamageUp.png)

Tăng Sát Thương Chí Mạng Tăng Chỉ Số Chí Mạng Critical UP

![BIcn_Critical_RateUp.png](https://dblegends.net/assets/help/BIcn_Critical_RateUp.png)

Tăng Tỷ Lệ Chí Mạng Critical Rate UP

![BIcn_CriticalParamUp.png](https://dblegends.net/assets/help/BIcn_CriticalParamUp.png)

Tăng Chỉ Số Chí Mạng Critical UP

![BIcn_StrikeDefenseParamUp.png](https://dblegends.net/assets/help/BIcn_StrikeDefenseParamUp.png)

Tăng Phòng Thủ Vật Lý Strike DEF UP

![BIcn_ShotDefenseParamUp.png](https://dblegends.net/assets/help/BIcn_ShotDefenseParamUp.png)

Tăng Phòng Thủ Chưởng Blast DEF UP

![BIcn_ReceiveDefenseDown.png](https://dblegends.net/assets/help/BIcn_ReceiveDefenseDown.png)

Sustained Damage CUT

![BIcn_Energy_CostDown_ArtsStrike.png](https://dblegends.net/assets/help/BIcn_Energy_CostDown_ArtsStrike.png)

Giảm Ki Tiêu Tốn Thẻ Strike DOWN

![BIcn_Energy_CostDown_ArtsShot.png](https://dblegends.net/assets/help/BIcn_Energy_CostDown_ArtsShot.png)

Giảm Ki Tiêu Tốn Thẻ Blast DOWN

![BIcn_Energy_CostDown_ArtsSpecial.png](https://dblegends.net/assets/help/BIcn_Energy_CostDown_ArtsSpecial.png)

Giảm Ki Tiêu Tốn Thẻ Special Move DOWN

![BIcn_Energy_CostDown_ArtsExtra.png](https://dblegends.net/assets/help/BIcn_Energy_CostDown_ArtsExtra.png)

Giảm Ki Tiêu Tốn Thẻ Special Skill (Green) DOWN

![BIcn_EnergyRecovery_SpeedUp.png](https://dblegends.net/assets/help/BIcn_EnergyRecovery_SpeedUp.png)

Tăng Tốc Độ Hồi Ki UP

![BIcn_RecoveryEffectUp_Health.png](https://dblegends.net/assets/help/BIcn_RecoveryEffectUp_Health.png)

Tăng Khả Năng Hồi Máu (HP) UP

![BIcn_RecoveryEffectUp_Vanish.png](https://dblegends.net/assets/help/BIcn_RecoveryEffectUp_Vanish.png)

Tăng Tốc Độ Hồi Thanh Né Vanishing UP

![BIcn_AilmentProbDown_Trúng Độc (Poison).png](https://dblegends.net/assets/help/BIcn_AilmentProbDown_Trúng Độc (Poison).png)

Tăng Kháng Độc Trúng Độc (Poison) UP

![BIcn_AilmentProbDown_Chảy Máu (Bleed)ing.png](https://dblegends.net/assets/help/BIcn_AilmentProbDown_Chảy Máu (Bleed)ing.png)

Tăng Kháng Chảy Máu Chảy Máu (Bleed) UP

![BIcn_AilmentProbDown_Choáng Tê Liệt (Faint).png](https://dblegends.net/assets/help/BIcn_AilmentProbDown_Choáng Tê Liệt (Faint).png)

Tăng Kháng Choáng Choáng Tê Liệt (Faint) UP

![BIcn_AilmentProbDown_Paralysis.png](https://dblegends.net/assets/help/BIcn_AilmentProbDown_Paralysis.png)

Tăng Kháng Tê Liệt Tê Liệt (Paralyze) UP

![BIcn_AilmentProbDown_Bind.png](https://dblegends.net/assets/help/BIcn_AilmentProbDown_Bind.png)

Tăng Kháng Khóa Xích Khóa Xích Tê Liệt (Immobilize) UP

![BIcn_AilmentProbDown_Lóa Mắt (Flash).png](https://dblegends.net/assets/help/BIcn_AilmentProbDown_Lóa Mắt (Flash).png)

Tăng Kháng Lóa Mắt Lóa Mắt (Flash) UP

![BIcn_AilmentToleUp_Chảy Máu (Bleed)ing.png](https://dblegends.net/assets/help/BIcn_AilmentToleUp_Chảy Máu (Bleed)ing.png)

Tăng Kháng Chảy Máu Chảy Máu (Bleed) UP

![BIcn_AilmentToleUp_Trúng Độc (Poison).png](https://dblegends.net/assets/help/BIcn_AilmentToleUp_Trúng Độc (Poison).png)

Tăng Kháng Độc Trúng Độc (Poison) UP

![BIcn_AilmentToleUp_Choáng Tê Liệt (Faint).png](https://dblegends.net/assets/help/BIcn_AilmentToleUp_Choáng Tê Liệt (Faint).png)

Tăng Kháng Choáng Choáng Tê Liệt (Faint) UP

![BIcn_AilmentToleUp_Paralysis.png](https://dblegends.net/assets/help/BIcn_AilmentToleUp_Paralysis.png)

Tăng Kháng Tê Liệt Tê Liệt (Paralyze) UP

![BIcn_AilmentToleUp_Bind.png](https://dblegends.net/assets/help/BIcn_AilmentToleUp_Bind.png)

Giảm Thời Gian Bị Khóa Xích DOWN

![BIcn_AilmentToleUp_Lóa Mắt (Flash).png](https://dblegends.net/assets/help/BIcn_AilmentToleUp_Lóa Mắt (Flash).png)

Giảm Thời Gian Bị Lóa Mắt DOWN

![BIcn_ToleUp_Shock.png](https://dblegends.net/assets/help/BIcn_ToleUp_Shock.png)

Tăng Kháng Sát Thương Va Đập Impact UP

![BIcn_ToleUp_Slash.png](https://dblegends.net/assets/help/BIcn_ToleUp_Slash.png)

Tăng Kháng Sát Thương Chém Cắt Slice UP

![BIcn_ToleUp_Stab.png](https://dblegends.net/assets/help/BIcn_ToleUp_Stab.png)

Tăng Kháng Sát Thương Đâm Xuyên Pierce UP

![BIcn_ToleUp_Explosion.png](https://dblegends.net/assets/help/BIcn_ToleUp_Explosion.png)

Tăng Kháng Sát Thương Bộc Phát Explode UP

![BIcn_Choáng Tê Liệt (Faint)_ArtsStrike.png](https://dblegends.net/assets/help/BIcn_Choáng Tê Liệt (Faint)_ArtsStrike.png)

Hiệu ứng thẻ Strike: Gây Choáng (Choáng Tê Liệt (Faint))

![BIcn_SenderAntiCoverDmg.png](https://dblegends.net/assets/help/BIcn_SenderAntiCoverDmg.png)

Xuyên hiệu ứng Giảm sát thương Cover Change của địch

![BIcn_ArtsDmgUp_Special.png](https://dblegends.net/assets/help/BIcn_ArtsDmgUp_Special.png)

Tăng Sát Thương Tuyệt Kỹ Special Move UP

![BIcn_Draw_SpeedUp.png](https://dblegends.net/assets/help/BIcn_Draw_SpeedUp.png)

Tăng Tốc Độ Rút Thẻ Bài Arts UP

![BIcn_Energy_CostDown.png](https://dblegends.net/assets/help/BIcn_Energy_CostDown.png)

Giảm Ki Tiêu Tốn Tất Cả Thẻ Arts DOWN

![BIcn_ChangeCoolTimeDown.png](https://dblegends.net/assets/help/BIcn_ChangeCoolTimeDown.png)

Giảm Thời Gian Chờ Đổi Nhân Vật DOWN

![BIcn_ArtsDmgUp_Strike.png](https://dblegends.net/assets/help/BIcn_ArtsDmgUp_Strike.png)

Tăng Sát Thương Thẻ Strike UP

![BIcn_ArtsDmgUp_Shot.png](https://dblegends.net/assets/help/BIcn_ArtsDmgUp_Shot.png)

Tăng Sát Thương Thẻ Blast UP

・Attribute Downgrade

Các chỉ số của nhân vật bị suy yếu giảm sút:

![help_0112_04.png](https://dblegends.net/assets/help/help_0112_04.png)

![help_0112_05.png](https://dblegends.net/assets/help/help_0112_05.png)

![help_0112_06.png](https://dblegends.net/assets/help/help_0112_06.png)

Icon Trạng Thái | Hiệu Ứng

![BIcn_DamageDown.png](https://dblegends.net/assets/help/BIcn_DamageDown.png)

Giảm Sát Thương Gây Ra DOWN

![BIcn_ReceiveDefenseUp.png](https://dblegends.net/assets/help/BIcn_ReceiveDefenseUp.png)

Tăng Sát Thương Nhận Vào UP

![BIcn_DamageDown_ArtsStrike.png](https://dblegends.net/assets/help/BIcn_DamageDown_ArtsStrike.png)

Giảm Uy Lực Thẻ Strike DOWN

![BIcn_DamageDown_ArtsShot.png](https://dblegends.net/assets/help/BIcn_DamageDown_ArtsShot.png)

Giảm Uy Lực Thẻ Blast DOWN

![BIcn_DamageDown_ArtsSpecial.png](https://dblegends.net/assets/help/BIcn_DamageDown_ArtsSpecial.png)

Giảm Uy Lực Thẻ Special Move DOWN

![BIcn_ReceiveDamageUp_SuicideExplosion.png](https://dblegends.net/assets/help/BIcn_ReceiveDamageUp_SuicideExplosion.png)

Self-Destruct Tăng Sát Thương Nhận Vào UP

![BIcn_DamageDown_SuicideExplosione.png](https://dblegends.net/assets/help/BIcn_DamageDown_SuicideExplosione.png)

Giảm Sát Thương Tự Nổ DOWN

![BIcn_AttributeDown.png](https://dblegends.net/assets/help/BIcn_AttributeDown.png)

Giảm Ưu Thế Thuộc Tính DOWN

![BIcn_Critical_DamageDown.png](https://dblegends.net/assets/help/BIcn_Critical_DamageDown.png)

Giảm Sát Thương Chí Mạng Giảm Chỉ Số Chí Mạng Critical DOWN

![BIcn_Critical_RateDown.png](https://dblegends.net/assets/help/BIcn_Critical_RateDown.png)

Giảm Tỷ Lệ Chí Mạng Critical Rate DOWN

![BIcn_CriticalParamDown.png](https://dblegends.net/assets/help/BIcn_CriticalParamDown.png)

Giảm Chỉ Số Chí Mạng Critical DOWN

![BIcn_StrikeAttackParamDown.png](https://dblegends.net/assets/help/BIcn_StrikeAttackParamDown.png)

Giảm Sức Tấn Công Vật Lý Strike ATK DOWN

![BIcn_StrikeDefenseParamDown.png](https://dblegends.net/assets/help/BIcn_StrikeDefenseParamDown.png)

Giảm Phòng Thủ Vật Lý Strike DEF DOWN

![BIcn_ShotAttackParamDown.png](https://dblegends.net/assets/help/BIcn_ShotAttackParamDown.png)

Giảm Sức Tấn Công Chưởng Blast ATK DOWN

![BIcn_ShotDefenseParamDown.png](https://dblegends.net/assets/help/BIcn_ShotDefenseParamDown.png)

Giảm Phòng Thủ Chưởng Blast DEF DOWN

![BIcn_Energy_CostUp_ArtsStrike.png](https://dblegends.net/assets/help/BIcn_Energy_CostUp_ArtsStrike.png)

Tăng Ki Tiêu Tốn Thẻ Strike UP

![BIcn_Energy_CostUp_ArtsShot.png](https://dblegends.net/assets/help/BIcn_Energy_CostUp_ArtsShot.png)

Tăng Ki Tiêu Tốn Thẻ Blast UP

![BIcn_Energy_CostUp_ArtsSpecial.png](https://dblegends.net/assets/help/BIcn_Energy_CostUp_ArtsSpecial.png)

Tăng Ki Tiêu Tốn Thẻ Special Move UP

![BIcn_Energy_CostUp_ArtsExtra.png](https://dblegends.net/assets/help/BIcn_Energy_CostUp_ArtsExtra.png)

Tăng Ki Tiêu Tốn Thẻ Green UP

![BIcn_EnergyRecovery_SpeedDown.png](https://dblegends.net/assets/help/BIcn_EnergyRecovery_SpeedDown.png)

Giảm Tốc Độ Hồi Ki DOWN

![BIcn_RecoveryEffectDown_Health.png](https://dblegends.net/assets/help/BIcn_RecoveryEffectDown_Health.png)

Giảm Khả Năng Hồi Máu (HP) DOWN

![BIcn_RecoveryEffectDown_Vanish.png](https://dblegends.net/assets/help/BIcn_RecoveryEffectDown_Vanish.png)

Giảm Tốc Độ Hồi Thanh Né Vanishing DOWN

![BIcn_AilmentProbUp_Trúng Độc (Poison).png](https://dblegends.net/assets/help/BIcn_AilmentProbUp_Trúng Độc (Poison).png)

Giảm Kháng Độc Trúng Độc (Poison) DOWN

![BIcn_AilmentProbUp_Chảy Máu (Bleed)ing.png](https://dblegends.net/assets/help/BIcn_AilmentProbUp_Chảy Máu (Bleed)ing.png)

Giảm Kháng Chảy Máu Chảy Máu (Bleed) DOWN

![BIcn_AilmentProbUp_Choáng Tê Liệt (Faint).png](https://dblegends.net/assets/help/BIcn_AilmentProbUp_Choáng Tê Liệt (Faint).png)

Giảm Kháng Choáng Choáng Tê Liệt (Faint) DOWN

![BIcn_AilmentProbUp_Paralysis.png](https://dblegends.net/assets/help/BIcn_AilmentProbUp_Paralysis.png)

Giảm Kháng Tê Liệt Tê Liệt (Paralyze) DOWN

![BIcn_AilmentProbUp_Bind.png](https://dblegends.net/assets/help/BIcn_AilmentProbUp_Bind.png)

Giảm Kháng Khóa Xích Khóa Xích Tê Liệt (Immobilize) DOWN

![BIcn_AilmentProbUp_Lóa Mắt (Flash).png](https://dblegends.net/assets/help/BIcn_AilmentProbUp_Lóa Mắt (Flash).png)

Giảm Kháng Lóa Mắt Lóa Mắt (Flash) DOWN

![BIcn_AilmentToleDown_Chảy Máu (Bleed)ing.png](https://dblegends.net/assets/help/BIcn_AilmentToleDown_Chảy Máu (Bleed)ing.png)

Giảm Kháng Chảy Máu Chảy Máu (Bleed) DOWN

![BIcn_AilmentToleDown_Trúng Độc (Poison).png](https://dblegends.net/assets/help/BIcn_AilmentToleDown_Trúng Độc (Poison).png)

Giảm Kháng Độc Trúng Độc (Poison) DOWN

![BIcn_AilmentToleDown_Choáng Tê Liệt (Faint).png](https://dblegends.net/assets/help/BIcn_AilmentToleDown_Choáng Tê Liệt (Faint).png)

Giảm Kháng Choáng Choáng Tê Liệt (Faint) DOWN

![BIcn_AilmentToleDown_Paralysis.png](https://dblegends.net/assets/help/BIcn_AilmentToleDown_Paralysis.png)

Giảm Kháng Tê Liệt Tê Liệt (Paralyze) DOWN

![BIcn_AilmentToleDown_Bind.png](https://dblegends.net/assets/help/BIcn_AilmentToleDown_Bind.png)

Tăng Thời Gian Bị Khóa Xích UP

![BIcn_AilmentToleDown_Lóa Mắt (Flash).png](https://dblegends.net/assets/help/BIcn_AilmentToleDown_Lóa Mắt (Flash).png)

Tăng Thời Gian Bị Lóa Mắt UP

![BIcn_ToleDown_Shock.png](https://dblegends.net/assets/help/BIcn_ToleDown_Shock.png)

Giảm Kháng Sát Thương Va Đập Impact DOWN

![BIcn_ToleDown_Slash.png](https://dblegends.net/assets/help/BIcn_ToleDown_Slash.png)

Giảm Kháng Sát Thương Chém Cắt Slice DOWN

![BIcn_ToleDown_Stab.png](https://dblegends.net/assets/help/BIcn_ToleDown_Stab.png)

Giảm Kháng Sát Thương Đâm Xuyên Pierce DOWN

![BIcn_ToleDown_Explosion.png](https://dblegends.net/assets/help/BIcn_ToleDown_Explosion.png)

Giảm Kháng Sát Thương Bộc Phát Explode DOWN

![BIcn_ArtsDmgDown_Special.png](https://dblegends.net/assets/help/BIcn_ArtsDmgDown_Special.png)

Giảm Sát Thương Tuyệt Kỹ Special Move DOWN

![BIcn_Draw_SpeedDown.png](https://dblegends.net/assets/help/BIcn_Draw_SpeedDown.png)

Giảm Tốc Độ Rút Thẻ Bài Arts DOWN

![BIcn_Energy_CostUp.png](https://dblegends.net/assets/help/BIcn_Energy_CostUp.png)

Tăng Ki Tiêu Tốn Tất Cả Thẻ Arts UP

![BIcn_ChangeCoolTimeUp.png](https://dblegends.net/assets/help/BIcn_ChangeCoolTimeUp.png)

Tăng Thời Gian Chờ Đổi Nhân Vật UP

・Abnormal Condition

Nhân vật bị dính trạng thái bất lợi (như Choáng, Độc, Chảy máu...):

Icon Trạng Thái | Hiệu Ứng

![BIcn_Bind.png](https://dblegends.net/assets/help/BIcn_Bind.png)

Khóa Xích Tê Liệt (Immobilize)

![BIcn_Chảy Máu (Bleed)ing.png](https://dblegends.net/assets/help/BIcn_Chảy Máu (Bleed)ing.png)

Chảy Máu (Bleed)

![BIcn_Choáng Tê Liệt (Faint).png](https://dblegends.net/assets/help/BIcn_Choáng Tê Liệt (Faint).png)

Choáng Tê Liệt (Faint)

![BIcn_Lóa Mắt (Flash).png](https://dblegends.net/assets/help/BIcn_Lóa Mắt (Flash).png)

Lóa Mắt (Flash)

![BIcn_Paralysis.png](https://dblegends.net/assets/help/BIcn_Paralysis.png)

Tê Liệt (Paralyze)

![BIcn_Trúng Độc (Poison).png](https://dblegends.net/assets/help/BIcn_Trúng Độc (Poison).png)

Trúng Độc (Poison)

・Buff

Nhân vật nhận được các hiệu ứng Buff hỗ trợ trạng thái:

Icon Trạng Thái | Hiệu Ứng

![BIcn_Anti_DebuffAndAilment.png](https://dblegends.net/assets/help/BIcn_Anti_DebuffAndAilment.png)

Kháng Toàn Bội Trạng Thái Bất Lợi

![BIcn_EnergyDeaden_ArtsShot.png](https://dblegends.net/assets/help/BIcn_EnergyDeaden_ArtsShot.png)

Hiệu ứng đòn Blast: Rút Ki của địch

![BIcn_EnergyDeaden_ArtsSpecial.png](https://dblegends.net/assets/help/BIcn_EnergyDeaden_ArtsSpecial.png)

Hiệu ứng đòn Special Move: Rút Ki của địch

![BIcn_EnergyDeaden_ArtsStrike.png](https://dblegends.net/assets/help/BIcn_EnergyDeaden_ArtsStrike.png)

Hiệu ứng đòn Strike: Rút Ki của địch

![BIcn_EnergyDrain.png](https://dblegends.net/assets/help/BIcn_EnergyDrain.png)

Hiệu ứng đánh thường: Hút Ki của địch

![BIcn_EnergyGain_ArtsShot.png](https://dblegends.net/assets/help/BIcn_EnergyGain_ArtsShot.png)

Hiệu ứng đòn Blast: Hồi Ki bản thân

![BIcn_EnergyGain_ArtsSpecial.png](https://dblegends.net/assets/help/BIcn_EnergyGain_ArtsSpecial.png)

Hiệu ứng đòn Special Move: Hồi Ki bản thân

![BIcn_EnergyGain_ArtsStrike.png](https://dblegends.net/assets/help/BIcn_EnergyGain_ArtsStrike.png)

Hiệu ứng đòn Strike: Hồi Ki bản thân

![BIcn_HealthDrain.png](https://dblegends.net/assets/help/BIcn_HealthDrain.png)

Hiệu ứng đánh thường: Hút HP của địch

![BIcn_HealthGain_ArtsShot.png](https://dblegends.net/assets/help/BIcn_HealthGain_ArtsShot.png)

Hiệu ứng đòn Blast: Hồi HP bản thân

![BIcn_HealthGain_ArtsSpecial.png](https://dblegends.net/assets/help/BIcn_HealthGain_ArtsSpecial.png)

Hiệu ứng đòn Special Move: Hồi HP bản thân

![BIcn_HealthGain_ArtsStrike.png](https://dblegends.net/assets/help/BIcn_HealthGain_ArtsStrike.png)

Hiệu ứng đòn Strike: Hồi HP bản thân

![BIcn_IgnoreDisadvantage.png](https://dblegends.net/assets/help/BIcn_IgnoreDisadvantage.png)

Vô hiệu hóa bất lợi khắc màu thuộc tính

![BIcn_Regeneration.png](https://dblegends.net/assets/help/BIcn_Regeneration.png)

Tự động hồi HP liên tục theo thời gian

![BIcn_Anti_Debuff.png](https://dblegends.net/assets/help/BIcn_Anti_Debuff.png)

Kháng Toàn Bộ Hiệu Ứng Giảm Chỉ Số

---

<a id="c-ch-gi-p-armor-ph-gi-p-armor-break"></a>
### Cơ Chế Giáp (Armor) & Phá Giáp (Armor Break)

Giáp (Armor):

Đặc tính này giúp nhân vật không bị ngắt hành động ngay cả khi dính đòn tấn công.

Tuy nhiên, bạn vẫn sẽ nhận sát thương khi bị đánh trúng.

(Ví dụ) Đòn Strike có đặc tính "Blast Armor"

Các chiêu Strike này sẽ không bị gián đoạn

kể cả khi bạn bị trúng đòn Blast của đối thủ.

*Một số kỹ năng nhất định sẽ vô hiệu hóa đặc tính Giáp.

Phá Giáp (Armor Break):

Có thể vô hiệu hóa đặc tính của một số kỹ năng và nội tại giúp nhân vật không bị ngắt hành động khi bị tấn công.

---

<a id="ch-t-ng-auto-mode"></a>
### Chế Độ Tự Động (Auto Mode)

Trận đấu sẽ được tiến hành tự động khi bật nút Chế Độ Tự Động.

Bạn vẫn có thể nhập lệnh chiến đấu bình thường trong lúc Chế Độ Tự Động đang bật và chế độ sẽ tiếp tục hoạt động sau đó.

Chế Độ Tự Động có thể được tắt bất cứ lúc nào trong trận đấu bằng cách chạm lại nút.

*Chế Độ Tự Động không thể sử dụng trong các chế độ có người chơi khác như PvP và Hyperdimensional Co-Op.

---

<a id="t-c-r-t-th-arts-card-draw-speed"></a>
### Tốc Độ Rút Thẻ Arts (Card Draw Speed)

Tốc độ rút Thẻ Arts được chia thành 6 cấp độ.

Thông thường, tốc độ rút thẻ bắt đầu ở cấp 3.

Cấp 6: Siêu Tốc (Super)

Cấp 5: Nhanh 2 (Rapid 2)

Cấp 4: Nhanh 1 (Rapid 1)

Cấp 3: Bình Thường (Standard)

Cấp 2: Chậm (Slow)

Cấp 1: Rất Chậm (Sluggish)

Cấp độ tốc độ rút Thẻ Arts có thể thay đổi bằng các Nội tại tăng hoặc giảm tốc độ rút thẻ.

*Cấp 6 chỉ có tốc độ rút thẻ nhanh hơn Cấp 5 khi đang trong combo.

---

<a id="n-nh-ki-n-nh-v-t-l"></a>
### Đòn Đánh Ki & Đòn Đánh Vật Lý

Các đòn tấn công Arts sử dụng kỹ thuật Ki như bắn năng lượng v.v. được phân loại là Đòn Đánh Ki.

Đòn Đánh Ki có thể bị hấp thụ bởi "Hấp Thu Ki" (Ki Absorption) và các hành động hấp thụ tương tự.

Các đòn tấn công Arts sử dụng vũ khí hoặc đá được phân loại là Đòn Đánh Vật Lý.

Đòn Đánh Vật Lý không bị ảnh hưởng bởi "Hấp Thu Ki" và các hành động hấp thụ tương tự.

---

<a id="thanh-c-ch-ri-ng-unique-gauge"></a>
### Thanh Cơ Chế Riêng (Unique Gauge)

Thanh Unique Gauge là nguồn tài nguyên đặc biệt mà một số nhân vật sử dụng để kích hoạt các hiệu ứng độc quyền.

Có nhiều loại Unique Gauge khác nhau với cách sử dụng và điều kiện kích hoạt hiệu ứng riêng biệt.

![help_0118_04.png](https://dblegends.net/assets/help/help_0118_04.png)

 • Dạng Tấn Công (Attack Type):
Khi sử dụng các Thẻ Arts, thanh Unique Gauge sẽ được nạp đầy dần.

![help_0118_01.png](https://dblegends.net/assets/help/help_0118_01.png)

 • Dạng Nhận Sát Thương (Sustained Damage Type):
Khi nhân vật bị dính đòn tấn công Arts của đối thủ, thanh Unique Gauge sẽ tăng lên.

![help_0118_02.png](https://dblegends.net/assets/help/help_0118_02.png)

 • Dạng Gồng Ki (Charge Type):
Khi nhân vật đang xuất trận trên sân, việc nhấn giữ gồng Ki sẽ nạp đầy thanh Unique Gauge.

![help_0118_11.png](https://dblegends.net/assets/help/help_0118_11.png)

 • Dạng Tiêu Tốn Ki (Ki Consumption Type):
Khi đồng đội sử dụng Thẻ Arts, thanh Unique Gauge sẽ tăng theo lượng Ki đã tiêu tốn.

![help_0118_03.png](https://dblegends.net/assets/help/help_0118_03.png)

 • Dạng Né Tránh (Evade Type):
Khi nhân vật đang trượt di chuyển hoặc đứng yên, họ sẽ tiêu tốn một lượng Unique Gauge nhất định để kích hoạt Né Tránh (Evade) chống lại một số đòn tấn công của đối thủ.

Tùy theo nhân vật, Né Tránh có thể hoạt động như đòn phản công và gây sát thương cho đối thủ.

![help_0118_12.png](https://dblegends.net/assets/help/help_0118_12.png)

 • Dạng Đỡ Đòn (Guard Type):
Khi nhân vật đang trượt di chuyển hoặc đứng yên, họ sẽ tiêu tốn Unique Gauge để Đỡ Đòn (Guard) giảm sát thương từ đối thủ. Sau khi đỡ đòn, nhân vật có thể tung ra chiêu phản công trả đũa.

![help_0118_05.png](https://dblegends.net/assets/help/help_0118_05.png)

 • Dạng Phản Công (Counter Type):
Trong các hành động cụ thể, nhân vật sẽ tiêu tốn một lượng Unique Gauge nhất định để kích hoạt phản đòn chống lại một số đòn tấn công của đối thủ.

Tùy theo nhân vật, đòn phản công này có thể gây sát thương cho đối thủ.

![help_0118_06.png](https://dblegends.net/assets/help/help_0118_06.png)

 • Dạng Thời Gian (Time Type):
Thanh Unique Gauge sẽ tăng dần theo thời gian.

Tùy theo nhân vật, thanh Unique Gauge có thể ngừng nạp hoặc sụt giảm trong một số tình huống nhất định.

![help_0118_07.png](https://dblegends.net/assets/help/help_0118_07.png)

 • Dạng Đổi Tag (Switch Ability Type):
Mỗi lần nhân vật kích hoạt kỹ năng đổi tướng Tag, thanh Unique Gauge sẽ được tích lũy tăng lên.

![help_0118_08.png](https://dblegends.net/assets/help/help_0118_08.png)

• Dạng Ngọc Rồng (Dragon Ball Type):
Thanh Unique Gauge sẽ tăng lên mỗi khi bạn thu thập được 1 viên Ngọc Rồng.

![help_0118_09.png](https://dblegends.net/assets/help/help_0118_09.png)

 • Dạng Cốt Lõi Giải Phóng (Release Type):
Thanh Unique Gauge sẽ sụt giảm dần theo thời gian. Các hiệu ứng tăng cường đặc biệt sẽ được duy trì liên tục cho đến khi thanh cạn kiệt.

![help_0118_10.png](https://dblegends.net/assets/help/help_0118_10.png)

 • Dạng Tiến Hóa (Evolve Type):
Khi đáp ứng đủ điều kiện, cấp độ của Unique Gauge sẽ tăng lên và tiến hóa.

Các nội tại liên quan đến Unique Gauge sẽ được cường hóa theo cấp độ tương ứng.

![help_0118_14.png](https://dblegends.net/assets/help/help_0118_14.png)

 • Dạng Đối Đầu (Confrontation Type):
Mỗi lần đối mặt với nhân vật địch, thanh Unique Gauge sẽ được nạp.

Kiểm tra màn hình chi tiết từng nhân vật để biết thêm thông tin về các hiệu ứng, số lần kích hoạt, v.v.

---

<a id="thanh-ng-b-synchro-gauge"></a>
### Thanh Đồng Bộ (Synchro Gauge)

![help_0127_01.png](https://dblegends.net/assets/help/help_0127_01.png)

Thanh Đồng Bộ (Synchro Gauge):

Một số nhân vật Tag sở hữu "Thanh Đồng Bộ" (Synchro Gauge).

Chạm vào thanh khi đã nạp đầy sẽ kích hoạt các hiệu ứng hoặc hành động đặc biệt.

Kiểm tra màn hình chi tiết nhân vật để biết thêm thông tin về hiệu ứng và điều kiện nạp đầy thanh.

---

<a id="thanh-k-ch-ho-t-active-gauge"></a>
### Thanh Kích Hoạt (Active Gauge)

![help_0128_01.png](https://dblegends.net/assets/help/help_0128_01.png)

Thanh Kích Hoạt (Active Gauge):

Một số nhân vật sở hữu Thanh Kích Hoạt (Active Gauge).

Chạm vào thanh khi đã đáp ứng điều kiện kích hoạt sẽ thực hiện một hành động đặc biệt.

Kiểm tra màn hình chi tiết nhân vật để biết thêm thông tin về hiệu ứng, điều kiện kích hoạt và điều kiện nạp đầy thanh.

---

<a id="tr-n-u-nhanh-quick-battle"></a>
### Trận Đấu Nhanh (Quick Battle)

Bằng cách tích chọn "Trận Đấu Nhanh" trước khi bắt đầu trận,

bạn sẽ được đưa thẳng đến màn hình kết quả.

Trong ZENKAI Rush Battle, kết quả trận đấu được xác định

dựa trên Hệ Nguyên Tố, Máu, Tấn Công Strike, Tấn Công Blast,

Phòng Thủ Strike và Phòng Thủ Blast của các nhân vật bạn chọn.

---

<a id="m-c-ti-u-p-d-ng-hi-u-ng-n-i-t-i"></a>
### Mục Tiêu Áp Dụng Hiệu Ứng Nội Tại

Nếu mục tiêu áp dụng hiệu ứng nội tại không được chỉ định, hiệu ứng sẽ được áp dụng cho "bản thân".

(Ví dụ)

▼Khi Đánh Trúng (On Hit)

• Tăng sát thương gây ra +10%

Trong trường hợp này, khi đòn tấn công đánh trúng, nhân vật của bạn sẽ nhận được 10% tăng sát thương gây ra.

---

<a id="hi-n-th-s-t-th-ng-k-n-ng"></a>
### Hiển Thị Sát Thương Kỹ Năng

Nếu sát thương ghi cho Tuyệt Kỹ (Special Move) hoặc Tuyệt Chiêu (Ultimate Arts) không chỉ định mục tiêu, sát thương sẽ áp dụng cho "kẻ địch".

(Ví dụ)

Sát Thương Cực Lớn (Impact)

Trong trường hợp này, sát thương cực lớn sẽ được gây ra cho kẻ địch.

---

<a id="k-n-ng-kh-i-u-tr-n-u-starter-ability"></a>
### Kỹ Năng Khởi Đầu Trận Đấu (Starter Ability)

Kỹ Năng Khởi Đầu (Starter Ability) là gì?

Là nội tại được kích hoạt ngay khi trận đấu bắt đầu.

---

<a id="hi-u-ng-n-i-t-i-r-t-th-b-i"></a>
### Hiệu Ứng Nội Tại Rút Thẻ Bài

Hiệu Ứng Rút Thẻ Bài (Arts Card Draw Effect) là gì?

Là hiệu ứng cho phép bạn rút thẻ bài từ bộ bài.

*Nếu loại thẻ được chỉ định (như Strike hoặc Blast), thẻ đó sẽ được rút bất kể nội dung bộ bài.

---

<a id="gi-m-s-t-th-ng-nh-n-v-o-sustained-cut"></a>
### Giảm Sát Thương Nhận Vào (Giảm Sát Thương Nhận Vào (Sustained CUT))

"Giảm Sát Thương Nhận Vào" (Sustained Damage Cut) và "Lá Chắn Sát Thương" (Damage Guard) là các nội tại có cùng hiệu ứng.

Chúng giúp giảm lượng sát thương nhận từ kẻ địch.

---

<a id="xuy-n-gi-m-s-t-th-ng-damage-guard-penetration"></a>
### Xuyên Giảm Sát Thương (Damage Guard Penetration)

Xuyên Giảm Sát Thương (Damage Guard Penetration) là gì?

Là hiệu ứng giúp giảm hiệu quả của các hiệu ứng Giảm Sát Thương (Damage Guard) mà kẻ địch kích hoạt.

---

<a id="i-ng-i-n-c-bi-t-special-cover-change"></a>
### Đổi Người Đỡ Đòn Đặc Biệt (Special Cover Change)

Đổi Người Đỡ Đòn Đặc Biệt (Special Cover Change) là gì?

Là hành động ngắt chuỗi combo của đối thủ khi đổi tướng đỡ đòn trước một đòn tấn công cụ thể.

Một số nhân vật có thể nối tiếp bằng đòn Arts sau khi Special Cover Change thành công.

Với một số ngoại lệ, hiệu ứng này có thể kích hoạt khi đang hỗ trợ (Assist).

---

<a id="kh-a-special-cover-change-k-ch"></a>
### Khóa Special Cover Change Kẻ Địch

Khóa Special Cover Change (Special Cover Change Nullification) là gì?

Là hiệu ứng Buff vô hiệu hóa các hành động mà kẻ địch kích hoạt khi đổi tướng đỡ đòn.

---

<a id="v-hi-u-h-a-h-nh-ng-ng-t-combo-ch"></a>
### Vô Hiệu Hóa Hành Động Ngắt Combo Địch

Vô Hiệu Hóa Hành Động Ngắt Combo (Combo-Breaking Action Nullification) là gì?

Là hiệu ứng Buff vô hiệu hóa Phản Công Tự Động (Autocounter), hành động Né Tránh (Evade), hành động Đỡ Đòn (Guard), và các hành động đặc biệt khi đổi tướng đỡ đòn của kẻ địch.

---

<a id="b-o-v-th-b-i-tr-nh-b-h-y"></a>
### Bảo Vệ Thẻ Bài Tránh Bị Hủy

Bảo Vệ Thẻ Bài (Hand Protection) là gì?

Là hiệu ứng Buff vô hiệu hóa hiệu ứng "Hủy Thẻ Bài" (Card Destruction) của kẻ địch.

---

<a id="b-o-v-ng-c-r-ng-tr-nh-b-r-t"></a>
### Bảo Vệ Ngọc Rồng Tránh Bị Rút

Bảo Vệ Ngọc Rồng (Dragon Ball Protection) là gì?

Là hiệu ứng Buff vô hiệu hóa các hiệu ứng của kẻ địch làm giảm số Ngọc Rồng mà bạn sở hữu.

---

<a id="b-o-v-thanh-ki-tr-nh-b-gi-m"></a>
### Bảo Vệ Thanh Ki Tránh Bị Giảm

Bảo Vệ Ki (Ki Protection) là gì?

Là hiệu ứng Buff vô hiệu hóa hiệu ứng "Giảm Ki" (Ki Reduction) của kẻ địch.

---

<a id="gi-m-th-i-gian-ch-khi-i-nh-n-v-t-out"></a>
### Giảm Thời Gian Chờ Khi Đổi Nhân Vật Out

Giảm Thời Gian Chờ Khi Rút Về (Substitution Count Shortening on Switch) là gì?

Là hiệu ứng Tăng Chỉ Số (Attribute Upgrade) giúp giảm thời gian chờ đổi tướng của nhân vật sau khi rút về hàng dự bị.

---

<a id="gi-m-ngay-th-i-gian-ch-cho-ng-i"></a>
### Giảm Ngay Thời Gian Chờ Cho Đồng Đội

Giảm Ngay Thời Gian Chờ (Substitution Count Shortening) là gì?

Là hiệu ứng giảm ngay lập tức thời gian chờ của nhân vật đang đứng dự bị trước khi được phép vào sân.

---

<a id="t-ng-th-i-gian-ch-i-nh-n-v-t-c-a-ch"></a>
### Tăng Thời Gian Chờ Đổi Nhân Vật Của Địch

Tăng Thời Gian Chờ Khi Rút Về (Substitution Count Infliction on Switch) là gì?

Là hiệu ứng Giảm Chỉ Số (Attribute Downgrade) tăng thời gian chờ đổi tướng của nhân vật địch sau khi rút về hàng dự bị.

---

<a id="g-y-t-ng-th-i-gian-ch-i-t-ng-cho-ch"></a>
### Gây Tăng Thời Gian Chờ Đổi Tướng Cho Địch

Gây Tăng Thời Gian Chờ (Substitution Count Infliction) là gì?

Là hiệu ứng tăng ngay lập tức thời gian chờ của nhân vật địch đang đứng dự bị trước khi được phép vào sân.

---

<a id="c-p-ng-c-r-ng-c-a-k-ch"></a>
### Cướp Ngọc Rồng Của Kẻ Địch

Cướp Ngọc Rồng (Dragon Ball Stealing) là gì?

Là nội tại ngoài việc giảm số Ngọc Rồng của đối thủ, còn tăng thêm số Ngọc Rồng cho bạn.

*Bạn không thể cướp nhiều Ngọc Rồng hơn số đối thủ đang sở hữu.

*Nếu nội tại này kích hoạt khi bạn đã có 7 viên Ngọc Rồng, nó sẽ không có hiệu lực.

---

<a id="hi-u-ng-kh-a-kh-a-b-i-kh-a-main-kh-a-rr"></a>
### Hiệu Ứng Khóa (Khóa Bài, Khóa Main, Khóa RR)

Hiệu Ứng Khóa (Sealing) là gì?

Là nội tại ngăn chặn việc sử dụng một thẻ bài nhất định, ô thẻ, Kỹ Năng Chính (Main Ability), hoặc Rising Rush.

Mục tiêu bị khóa sẽ không thể sử dụng trong một khoảng thời gian nhất định.

Ngoài ra, tại bất kỳ thời điểm nào chỉ có 1 ô thẻ bị khóa.

Một số hiệu ứng Khóa nhất định sẽ được hiển thị trong Biểu Tượng Trạng Thái của đội địch.

Các biểu tượng sau có thể xuất hiện.

*Chỉ hiển thị một phần trong số các biểu tượng.

*Các biểu tượng này không hiển thị trong một số chế độ chơi nhất định.

Biểu Tượng Trạng Thái | Hiệu Ứng

![BIcn_ForbiddenMainAbility.png](https://dblegends.net/assets/help/BIcn_ForbiddenMainAbility.png)

Khóa Kỹ Năng Chính (Main Ability Seal)

![BIcn_ForbiddenRR.png](https://dblegends.net/assets/help/BIcn_ForbiddenRR.png)

Khóa Rising Rush (Rising Rush Seal)

---

<a id="x-a-b-hi-u-ng-kh-a"></a>
### Xóa Bỏ Hiệu Ứng Khóa

Xóa Bỏ Khóa (Seal Removal) là gì?

Là nội tại giải trừ hiệu ứng Khóa gây ra bởi hiệu ứng kỹ năng.

*Khóa nhân vật (Character Seal) không thể bị giải trừ.

---

<a id="kh-a-i-nh-n-v-t-ch-kh-a-v-nh-vi-n-kh-a-t-m-th-i"></a>
### Khóa Đổi Nhân Vật Địch (Khóa Vĩnh Viễn & Khóa Tạm Thời)

Khóa Nhân Vật (Character Sealing) là nội tại mà một số nhân vật sở hữu, khóa một nhân vật địch ở hàng dự bị, ngăn chúng vào sân.

Trạng thái bị khóa này gọi là "Bị Khóa Nhân Vật" (Character-Sealed).

Hiệu ứng sẽ được giải trừ khi nhân vật thực hiện khóa bị hạ gục hoặc khi nhân vật bị khóa là người cuối cùng còn lại.

Khóa Tạm Thời (Temporary Sealing) là nội tại mà một số nhân vật sở hữu, khóa nhân vật địch ở hàng dự bị trong một số đếm thời gian nhất định, ngăn chúng vào sân.

Trạng thái bị khóa này gọi là "Bị Khóa Tạm Thời" (Temporarily Sealed).

Hiệu ứng sẽ được giải trừ khi đã hết số đếm thời gian yêu cầu và nhân vật được đưa lên sân chiến đấu, hoặc khi nhân vật trở thành người cuối cùng còn lại.

Hành Động Ngắt Combo và các hành động đặc biệt khác xảy ra khi lên sân sẽ không kích hoạt khi hiệu ứng Khóa được giải trừ.

Hơn nữa, nếu đối thủ đang Khóa Nhân Vật một mục tiêu, mục tiêu đó không thể bị Khóa Tạm Thời.

Dù bị Khóa Nhân Vật hay Khóa Tạm Thời, nhân vật bị khóa không được coi là bị hạ gục và vẫn chịu ảnh hưởng bởi các nội tại nhắm vào đồng đội hoặc toàn bộ kẻ địch.

Nếu đội địch đã có một nhân vật bị khóa, Khóa Nhân Vật hoặc Khóa Tạm Thời sẽ không kích hoạt.

Để biết điều kiện kích hoạt và thông tin chi tiết khác về Khóa, vui lòng kiểm tra chi tiết nhân vật.

---

<a id="n-i-t-i-s-ng-l-i-endurance"></a>
### Nội Tại Sống Lại (Endurance)

Cơ chế Endurance (Sống lại) là gì?

Là nội tại giúp nhân vật khi bị rút cạn máu về 0 sẽ tự động hồi phục một lượng HP và không bị hạ gục (kích hoạt 1 lần).

---

<a id="kh-a-n-i-t-i-s-ng-l-i-nullify-endurance"></a>
### Khóa Nội Tại Sống Lại (Nullify Endurance)

Khóa Sống Lại (Nullify Endurance) là gì?

Là hiệu ứng Buff giúp vô hiệu hóa khả năng Sống lại (Endurance) của kẻ địch khi tấn công.

---

<a id="c-ch-h-i-sinh-revive-ph-h-i-sinh"></a>
### Cơ Chế Hồi Sinh (Revive) & Phá Hồi Sinh

Cơ chế Revive (Hồi sinh) là gì?

Revive là kỹ năng cho phép nhân vật biến hình hồi sinh lại với một lượng máu nhất định khi HP về 0.

*Hầu hết các hiệu ứng hồi máu kích hoạt đồng thời với Hồi Sinh (Revive) sẽ bị vô hiệu hóa.

*Trong một số trường hợp, hiệu ứng này sẽ không kích hoạt bởi đòn Tự Hủy (Self-Destruct) của đối thủ. Vui lòng xem màn hình chi tiết nhân vật cụ thể.

Cơ chế Phá Hồi Sinh (Revive Disruption) là gì?

Phá Hồi Sinh là nội tại kích hoạt khi nhân vật của bạn đánh gục và ép nhân vật hồi sinh của đối thủ phải kích hoạt Revive.

---

<a id="n-i-t-i-th-a-k-k-th-a-succession"></a>
### Nội Tại Thừa Kế Kế Thừa (Succession)

Cơ chế Kế Thừa (Succession) là gì?

Succession là nội tại của một số nhân vật Tag. Khi máu về 0, nhân vật sẽ lập tức chuyển giao quyền chiến đấu cho nhân vật kế thừa với lượng máu mới.

Một số nhân vật còn gây sát thương khi Kế Thừa (Succession) kích hoạt.

*Hầu hết các hiệu ứng hồi máu kích hoạt đồng thời với Kế Thừa sẽ bị vô hiệu hóa.

*Trong một số trường hợp, hiệu ứng này sẽ không kích hoạt bởi đòn Tự Hủy (Self-Destruct) của đối thủ. Vui lòng xem màn hình chi tiết nhân vật cụ thể.

*Hiệu ứng này sẽ không kích hoạt trong Hyperdimensional Co-Op hoặc Full Power Battle.

*Sát thương gây ra bởi Kế Thừa không thể hạ gục nhân vật địch.

---

<a id="tr-ng-th-i-b-t-t-indestructible"></a>
### Trạng Thái Bất Tử (Indestructible)

Cơ chế Indestructible (Bất tử) là gì?

Là nội tại giúp bản thân không thể bị hạ gục trong suốt chuỗi combo của địch.

Hiệu ứng này kéo dài cho đến khi chuỗi combo của đối thủ kết thúc.

Trạng Thái Bất Tử (Indestructible State) là gì?

Là trạng thái giữ nhân vật không thể bị hạ gục khi đáp ứng các điều kiện kỹ năng nhất định.

*Hiệu ứng này sẽ tự động bị hủy khi các điều kiện không còn được đáp ứng.

---

<a id="c-ch-l-i-ng-c-d-ng-h-i-sinh-comeback"></a>
### Cơ Chế Lội Ngược Dòng Hồi Sinh (Comeback)

Cơ chế Comeback (Lội ngược dòng) là gì?

Comeback là nội tại giữ nhân vật không bị hạ gục khi HP về 0, lập tức ngắt chuỗi combo của địch và hồi sinh lại.

*Hiệu ứng này sẽ không kích hoạt trong Hyperdimensional Co-Op hoặc Full Power Battle.

*Hầu hết các hiệu ứng hồi máu kích hoạt đồng thời với Comeback sẽ bị vô hiệu hóa.

*Trong một số trường hợp, hiệu ứng này sẽ không kích hoạt bởi đòn Tự Hủy (Self-Destruct) của đối thủ. Vui lòng xem màn hình chi tiết nhân vật cụ thể.

---

<a id="c-ch-n-c-u-m-ng-ko-guard"></a>
### Cơ Chế Đỡ Đòn Cứu Mạng (KO Guard)

Cơ chế KO Guard (Đỡ đòn cứu mạng) là gì?

Là nội tại giúp ngăn đồng đội bị hạ gục 1 lần duy nhất trong trận đấu.

Nếu bạn nhận đòn tấn công có thể gây hạ gục, chuỗi combo của đối thủ sẽ bị ngắt và bạn sẽ hồi sinh mà không bị hạ gục.

Khi đồng đội khác nhận đòn tấn công có thể gây hạ gục, bạn sẽ ngăn chặn việc hạ gục đó và nhảy vào sân thay thế.

Tuy nhiên, KO Guard sẽ không kích hoạt trong các trường hợp sau:

・Nếu đồng đội đã kích hoạt Bất Tử (Indestructible), Sống Lại (Endurance), Lội Ngược Dòng (Comeback), hoặc nội tại tương tự.

・Nếu đồng đội bị hạ gục do sử dụng Tự Hủy (Self-Destruct).

・Nếu đồng đội và đối thủ bị hạ gục đồng thời qua đòn Special Move phạm vi rộng.

*Khi KO Guard đang kích hoạt, chỉ các hiệu ứng hồi máu của chính nhân vật đó được áp dụng.

*Hầu hết các hiệu ứng hồi máu kích hoạt đồng thời với KO Guard sẽ bị vô hiệu hóa.

*Trong một số trường hợp, hiệu ứng này sẽ không kích hoạt bởi đòn Tự Hủy (Self-Destruct) của đối thủ. Vui lòng xem màn hình chi tiết nhân vật cụ thể.

*Hiệu ứng này sẽ không kích hoạt trong Hyperdimensional Co-Op hoặc Full Power Battle.

---

<a id="n-ph-n-c-ng-cu-i-c-ng-final-counter"></a>
### Đòn Phản Công Cuối Cùng (Final Counter)

Đòn Phản Công Cuối Cùng (Final Counter) là gì?

Là kỹ năng cho phép nhân vật trước khi gục xuống sẽ tung ra đòn phản công kéo máu địch nếu còn đồng đội khác sinh tồn.

*Sát thương từ các đòn tấn công này không thể hạ gục kẻ địch.

*Hiệu ứng này sẽ không kích hoạt trong Hyperdimensional Co-Op hoặc Full Power Battle.

*Hiệu ứng này sẽ không kích hoạt bởi đòn Tự Hủy (Self-Destruct) của đối thủ.

---

<a id="tri-u-h-i-nh-n-v-t-tri-k-d-b-summon-backup"></a>
### Triệu Hồi Nhân Vật Tri Kỷ / Dự Bị (Summon Backup)

Cơ chế Triệu Hồi Backup (Summon Backup) là gì?

Là nội tại cho phép triệu hồi một nhân vật tri kỷ ra sân để trực tiếp chiến đấu thay thế.

Nhân vật dự bị có Tag và chỉ số riêng biệt so với nhân vật triệu hồi.

Nếu nhân vật dự bị đáp ứng yêu cầu Tag, Cốt Truyện (Episode), hoặc Nhân Vật cho một món Trang Bị, nhân vật triệu hồi sẽ có thể sử dụng trang bị đó.

Z Ability và Zenkai Ability áp dụng cho Tag của bất kỳ nhân vật nào sẽ được áp dụng cho cả hai nhân vật.

Ngoài ra, nếu đồng đội hoặc kẻ địch có nội tại tham chiếu số lượng nhân vật nhất định hoặc liệu nhân vật nhất định có trong đội hay không, chỉ nhân vật đang chiến đấu mới được tham chiếu. Nhân vật không đang chiến đấu sẽ không ảnh hưởng đến các nội tại này.

---

<a id="n-t-n-c-ng-i-t-ng-li-n-ho-n-switch-attack"></a>
### Đòn Tấn Công Đổi Tướng Liên Hoàn (Switch Attack)

Đòn Tấn Công Đổi Tướng Liên Hoàn (Switch Attack) là gì?

Là khả năng cho phép đổi nhân vật dự bị vào nối tiếp combo gây sát thương ngay sau khi đồng đội đánh trúng đòn Strike hoặc Blast.

*Không thể thực hiện Cover Change chống lại đòn tấn công này.

*Đòn tấn công này không thể thực hiện sau đòn phản công của đồng đội.

*Đòn tấn công này không thể hạ gục kẻ địch.

*Đòn tấn công này không thể thực hiện trong Hyperdimensional Co-Op hoặc Full Power Battle.

---

<a id="n-t-n-c-ng-ph-cover-change-ch"></a>
### Đòn Tấn Công Phá Cover Change Địch

Đòn Phá Cover Change (Anti-Cover Change Attack) là gì?

Là đòn đánh trừng phạt vô hiệu hóa Special Cover Change của địch khi chúng nhảy vào đỡ đòn, gây sát thương cho cả 2 tướng địch.

Sau khi gây sát thương, nội tại này có thể nối combo vào một số đòn Arts nhắm vào nhân vật vừa nhảy vào sân.

*Sát thương từ đòn tấn công này không thể hạ gục kẻ địch.

*Đòn tấn công này không thể thực hiện trong Hyperdimensional Co-Op hoặc Full Power Battle.

---

<a id="c-ch-ch-n-rising-rush-ch-rr-disrupt"></a>
### Cơ Chế Chặn Rising Rush Địch (RR Disrupt)

Cơ chế Chặn Rising Rush (RR Disrupt) là gì?

RR Disrupt là kỹ năng giúp nhân vật ở hàng dự bị lập tức bay vào chặn đứt đòn Rising Rush của đối thủ nếu bạn đoán sai thẻ bài.

Một số nhân vật còn có thể gây sát thương sau khi chặn đứng Rising Rush.

*Sát thương từ đòn tấn công này không thể hạ gục kẻ địch.

*Nội tại này sẽ không kích hoạt trong Hyperdimensional Co-Op hoặc Full Power Battle.

---

<a id="thao-t-c-t-ng-t-c-th-arts-arts-action"></a>
### Thao Tác Tương Tác Thẻ Arts (Arts Action)

Một số nhân vật có Thao Tác Arts (Arts Action), là các thao tác bổ sung hiển thị trên màn hình trong lúc sử dụng một số đòn Arts nhất định.

Thực hiện đúng các thao tác hiển thị sẽ thay đổi hiệu ứng của đòn Arts.

Kiểm tra màn hình chi tiết nhân vật để biết thêm thông tin về các thao tác cần thực hiện.

---

<a id="c-c-d-ng-ph-n-c-ng-t-ng-autocounter-types"></a>
### Các Dạng Phản Công Tự Động (Autocounter Types)

Dạng "A"
Phản Công Tự Động sẽ kích hoạt chống lại một số đòn tấn công của đối thủ khi ở các trạng thái sau.

[Trạng Thái Kích Hoạt]

・Trượt di chuyển hoặc đứng yên

・Bước sang trái hoặc phải (Sidestep)

・Đang nhận đòn tấn công

*Không bao gồm Trạng Thái Bất Lợi và trạng thái đặc biệt gây ra bởi một số đòn Arts.

Dạng "B"
Phản Công Tự Động sẽ kích hoạt chống lại một số đòn tấn công của đối thủ khi ở các trạng thái sau.

[Trạng Thái Kích Hoạt]

・Trượt di chuyển hoặc đứng yên

・Bước sang trái hoặc phải (Sidestep)

・Đang nhận đòn tấn công

・Đổi tướng đỡ đòn (Cover Change)

*Không bao gồm Trạng Thái Bất Lợi và trạng thái đặc biệt gây ra bởi một số đòn Arts.

*Phản Công Tự Động sẽ không kích hoạt khi đổi tướng đỡ đòn nếu hiệu ứng nội tại đang ngăn nhân vật thực hiện hành động đặc biệt khi đổi tướng.

Một số nhân vật còn gây sát thương cho đối thủ khi thực hiện Phản Công Tự Động.

*Sát thương từ đòn tấn công này không thể hạ gục kẻ địch.

Dạng "C"
Phản Công Tự Động sẽ kích hoạt chống lại một số đòn tấn công của đối thủ khi ở các trạng thái sau.

[Trạng Thái Kích Hoạt]

・Đứng yên

・Đang tấn công, di chuyển, hoặc gồng Ki

・Đang nhận đòn tấn công

・Sau khi đổi tướng

・Đổi tướng đỡ đòn hoặc đang hỗ trợ (Assist)

*Nếu Unique Gauge của nhân vật đã đầy khi đổi tướng đỡ đòn hoặc đang hỗ trợ, Phản Công Tự Động này sẽ được ưu tiên.

*Không bao gồm Trạng Thái Bất Lợi và trạng thái đặc biệt gây ra bởi một số đòn Arts.

Dạng "D"
Phản Công Tự Động sẽ kích hoạt chống lại một số đòn tấn công của đối thủ khi ở các trạng thái sau.

[Trạng Thái Kích Hoạt]

・Đứng yên

・Đang tấn công, di chuyển, hoặc gồng Ki

・Đang nhận đòn tấn công

*Không bao gồm Trạng Thái Bất Lợi và trạng thái đặc biệt gây ra bởi một số đòn Arts.

---

<a id="c-c-d-ng-h-nh-ng-n-guard-action-types"></a>
### Các Dạng Hành Động Đỡ Đòn (Guard Action Types)

Dạng A
Hành Động Đỡ Đòn kích hoạt chống lại một số đòn tấn công của đối thủ khi nhân vật đang trượt di chuyển hoặc đứng yên.

Hành Động Đỡ Đòn sẽ không kích hoạt trong các trường hợp sau:

・Nhân vật không đủ Unique Gauge

・Nhân vật vừa thực hiện Sidestep, tấn công, hoặc hành động tương tự và chưa thể hành động lại

Nhân vật cũng sẽ tung đòn phản công sau khi đỡ thành công một số đòn tấn công nhất định và gây sát thương cho đối thủ.

*Sát thương từ đòn tấn công này không thể hạ gục kẻ địch.

Dạng B
Hành Động Đỡ Đòn kích hoạt chống lại một số đòn tấn công của đối thủ khi nhân vật đang trượt di chuyển, đứng yên, hoặc sau khi đổi tướng (nhưng không khi đổi tướng đỡ đòn Cover Change).

Nhân vật vẫn nhận sát thương khi đang đỡ đòn và sẽ bị hạ gục nếu máu về 0.

Ngoài ra, các Trạng Thái Bất Lợi sẽ bị vô hiệu hóa trong lúc Đỡ Đòn.

Hành Động Đỡ Đòn sẽ không kích hoạt trong các trường hợp sau:

・Nhân vật không đủ Unique Gauge

・Nhân vật vừa thực hiện Sidestep, tấn công, hoặc hành động tương tự và chưa thể hành động lại

Nhân vật cũng sẽ tung đòn phản công sau khi đỡ thành công một số đòn tấn công nhất định và gây sát thương cho đối thủ.

*Sát thương từ đòn tấn công này không thể hạ gục kẻ địch.

---

<a id="c-c-d-ng-h-nh-ng-n-tr-nh-evade-action-types"></a>
### Các Dạng Hành Động Né Tránh (Evade Action Types)

Dạng A
Hành Động Né Tránh kích hoạt chống lại một số đòn tấn công của đối thủ khi nhân vật đang trượt di chuyển hoặc đứng yên.

Hành Động Né Tránh sẽ không kích hoạt trong các trường hợp sau:

・Nhân vật không đủ Unique Gauge

・Nhân vật vừa thực hiện Sidestep, tấn công, hoặc hành động tương tự và chưa thể hành động lại

Dạng B
Hành Động Né Tránh kích hoạt chống lại một số đòn tấn công của đối thủ khi nhân vật đang trượt di chuyển hoặc đứng yên.

Hành Động Né Tránh sẽ không kích hoạt trong các trường hợp sau:

・Nhân vật không đủ Unique Gauge

・Nhân vật vừa thực hiện Sidestep, tấn công, hoặc hành động tương tự và chưa thể hành động lại

Nhân vật cũng sẽ tung đòn phản công sau khi né thành công một số đòn tấn công nhất định và gây sát thương cho đối thủ.

*Sát thương từ đòn tấn công này không thể hạ gục kẻ địch.

---

<a id="tri-t-h-k-n-ng-ph-m-vi-r-ng-ch"></a>
### Triệt Hạ Kỹ Năng Phạm Vi Rộng Địch

Triệt Hạ Kỹ Năng Phạm Vi Rộng (Nullify Wide-Range Special Arts) là gì?

Là hiệu ứng vô hiệu hóa đòn tấn công Special Arts phạm vi rộng của đối thủ khi ở một trong các trạng thái sau:

・Trượt di chuyển hoặc đứng yên

・Bước sang trái hoặc phải (Sidestep)

・Đang nhận đòn tấn công

*Không bao gồm Trạng Thái Bất Lợi và trạng thái đặc biệt gây ra bởi một số đòn Arts.

*Không bao gồm Cover Change.

---

<a id="s-t-th-ng-lan-v-o-nh-n-v-t-d-b"></a>
### Sát Thương Lan Vào Nhân Vật Dự Bị

Sát Thương Lan (Standby Damage) là gì?

Một số đòn tấn công sẽ gây ra một tỷ lệ phần trăm cố định sát thương lên các nhân vật đang đứng dự bị dưới dạng "sát thương lan" (standby damage).

*Sát thương từ các đòn tấn công này không thể hạ gục thành viên dự bị.

*Sát thương từ các đòn tấn công này sẽ không kích hoạt các nội tại của thành viên dự bị vốn kích hoạt khi bị tấn công.

---

<a id="hi-u-ng-c-bi-t-khi-u-ch-ng-dokabaki"></a>
### Hiệu Ứng Đặc Biệt Khi Đấu Chưởng Dokabaki

Hiệu Ứng Đặc Biệt Đấu Chưởng Dokabaki là các hoạt cảnh đặc biệt được phát khi một số nhân vật nhất định kích hoạt Đấu Chưởng Dokabaki đối đầu với một nhân vật cụ thể.

*Mỗi hoạt cảnh chỉ kích hoạt một lần trong mỗi trận đấu cho mỗi cặp đối đầu.

*Không kích hoạt cho các Đấu Chưởng Dokabaki gây ra bởi va chạm giữa các đòn Special Move Arts nhất định, chẳng hạn như Kamehameha.

---

<a id="gi-i-h-n-t-i-a-kh-n-ng-h-i-m-u-healing-limit"></a>
### Giới Hạn Tối Đa Khả Năng Hồi Máu (Healing Limit)

"Giới Hạn Hồi Máu" (Healing Limit) là hiệu ứng đặt mức trần cho lượng máu có thể hồi phục dựa trên máu tối đa của nhân vật. Trừ một số ngoại lệ, khi nhân vật bị giới hạn hồi máu, họ sẽ không thể hồi phục máu vượt quá mức giới hạn.

Tuy nhiên, Giới Hạn Hồi Máu sẽ không áp dụng cho các trường hợp sau:

・Máu từ Hồi Sinh (Revival)

・Hồi phục từ Lội Ngược Dòng (Comeback)

・Máu từ Kế Thừa (Succession)

・Hồi phục từ KO Guard

・Máu được hồi bởi nhân vật hỗ trợ

・Hồi máu được đánh dấu "cố định" (fixed)

・Máu từ việc phá hủy NPC địch

---

<a id="v-hi-u-h-a-to-n-b-c-ch-ch-ng-h-g-c"></a>
### Vô Hiệu Hóa Toàn Bộ Cơ Chế Chống Hạ Gục

Vô Hiệu Hóa Chống Hạ Gục (KO Prevention Nullification) là gì?

Là hiệu ứng Buff vô hiệu hóa toàn bộ hiệu ứng "không thể bị hạ gục" của kẻ địch.

Các hiệu ứng "không thể bị hạ gục" bao gồm:

・Sống Lại (Endurance)

・Hồi Sinh (Revive)

・Bất Tử (Indestructible)

・Trạng Thái Bất Tử (Indestructible State)

・Lội Ngược Dòng (Comeback)

・Kế Thừa (Succession)

・Đỡ Đòn Cứu Mạng (KO Guard)

*Khi hiệu ứng "không thể bị hạ gục" khác ngoài Endurance bị vô hiệu hóa, hầu hết các nội tại của đối thủ kích hoạt cùng hiệu ứng đó cũng sẽ bị vô hiệu hóa.

---
