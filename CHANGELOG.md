# Nhật ký thay đổi — Kế hoạch level L61–300

Trang xem kế hoạch level L61–300 của Hunt It All (Hole Em All). Số lượng goal, size goal, support s1–s10, timer, bom và growth luôn bám **plan v26**.

## [1.4.0] — 2026-12-24
### Thẻ chi tiết màn (làm lại)
- Header gọn: ô số màn theo màu độ khó, tên màn, các nhãn ngắn (độ khó, pillar, timer, số object, kiểu, map); nút trước / sau / đóng dạng biểu tượng.
- Thông tin chia 4 tab thay vì một cột dài: **Goal & đồ phụ**, **Câu chuyện**, **Bố trí & bom**, **Chi tiết LD**.
- Sơ đồ đứng yên bên trái khi cuộn nội dung bên phải.
### Đường đi tối ưu
- Thay ô tick bằng công tắc có biểu tượng, nằm ngay trên sơ đồ.
- Khi bật: hiện khung tóm tắt dưới sơ đồ gồm thời gian ước tính / timer, thanh % thời gian, size hố cuối, đã ăn hết goal chưa. Chữ không còn đè lên sơ đồ.
### Ảnh object (lấy từ Object Catalog)
- Goal card hiện ảnh từng goal theo thứ tự G1 → G4, kèm số lượng, size và vai trò.
- Đồ phụ hiện theo từng size s1–s10: ảnh, số lượng, tên; đánh dấu vật chứa / mặt đỡ.
- Thẻ ngoài trang chính cũng có ảnh goal nhỏ.
- Ảnh gộp thành một tấm `img/atlas.webp` (1306 ô 96 px, 2,7 MB) kèm chỉ mục `img/atlas.json`; trình duyệt tải một lần rồi dùng lại.
### Đồ phụ gán ID thật
- Mỗi size của v26 được gán 1–3 object thật, tổng đúng số lượng v26 ở 240/240 màn.
- Thứ tự ưu tiên: đồ lấp đã ghi trong plan → theme chính → theme mượn → bộ chung. 94% lượt thuộc theme chính hoặc theme mượn.
- Điều kiện: đúng size tag, ăn được ở size đó theo chiều dài thật, không thuộc bộ mùa lễ, không trùng goal, màu khác goal.
- Vật chứa / mặt đỡ trong plan được giữ nguyên số lượng.
- CSV plan thêm cột "Đồ phụ theo size (ID × số lượng)" (53 cột).

## [1.3.0] — 2026-12-24
### Chuyển sang GitHub Pages
- Trang chạy tĩnh từ thư mục repo `HIA_LayoutPlan` (`index.html` + `data.json`), không cần build.
- Thêm file `.nojekyll` để GitHub Pages phục vụ nguyên file.
- Thêm nút **Nhật ký thay đổi** ở đầu trang; nội dung đọc trực tiếp từ file `CHANGELOG.md` này.
- Artifact "Kế hoạch level L61–300" từ nay cập nhật từ thư mục này.

## [1.2.0] — 2026-12-24 (góp ý 10:21)
### Goal
- Thứ tự Goal Card theo v26: size tăng dần, cùng size thì số lượng giảm dần. 240/240 màn đạt.
- Thêm kiểm tra size ăn thật không giảm từ G1 tới G4. Đã đổi goal ở L93, L161.
- Màn kể chuyện: goal chọn hợp cảnh, cho phép dùng chéo theme. Đã đổi thêm L265, L298 cho đồng nhất.
- Màn Hoa văn / Lai: goal cùng họ hoặc khác nhau rõ (màu hoặc độ dài). 0 màn vi phạm.
- Rải goal theo cụm theo số lượng goal, để hố có lý do đi khắp map.
- Giấu / lồng goal theo độ khó: Normal ~10% G2, Hard 20%, Super Hard 30%, Extreme 35%. G1 không giấu.
### Bom
- Vị trí theo cột "Bomb placement" của v26, đã dịch sang tiếng Việt.
- Bom đặt ở khe nền, cách goal ≥ bán kính hố (ở size bom bắt đầu nguy hiểm) + 1,5 m, không nằm trên đường đầu màn.
### Điểm xuất phát và camera
- Hố ở giữa map 69% số màn; còn lại ở mép hoặc góc dưới.
- 12 kiểu pattern quanh hố, không lặp trong 3 màn liền nhau.
- Camera: trong 12 u quanh hố không có vật cao > 2,5 u.
### Trang xem
- Light mode, nền sáng dịu.
- Goal có quầng màu; goal giấu vẽ khung tím nét đứt.
- Nút bật/tắt **Đường đi tối ưu** (ước tính theo growth v26, so với timer).
- Bom vẽ ✕ đỏ kèm nhãn l / m / s.
- Thẻ level có danh sách Goal / Đồ phụ / Bom.
### Sửa lỗi
- Pattern vuông bị méo: nay mỗi vòng có đủ 4(m − 1) điểm, góc cố định, phần dư đặt ở tâm.
- Lưới thiếu hàng cuối được căn giữa.
- Đồ to (s8–s10) không còn tràn ô.

## [1.1.0] — 2026-12-24 (góp ý 09:57)
- Size ăn thật theo chiều dài object. Đã đổi 271 lượt goal; 730/730 goal đạt.
- 240/240 màn dùng nền dịu (đổi 68 map). Bỏ theme mùa lễ (Halloween, Xmas, Easter).
- Mỗi màn có 1 vật chứa + 1 mặt đỡ (ID thật) và 1 cụm đặc biệt (signature).
- Support hiển thị đủ s1–s10.

## [1.0.0] — 2026-12-23
- Bản đầu: 240 màn, 15 chương, phác layout kiểu AIH/SIU.
- Nhãn target pillar theo LD Brief; khối thống kê ở đầu trang.
