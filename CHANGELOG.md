# Nhật ký thay đổi — Kế hoạch level L61–300

Trang xem kế hoạch level L61–300 của Hunt It All (Hole Em All). Số lượng goal, size goal, support s1–s10, timer, bom và growth luôn bám **plan v26**.

## [1.5.0] — 2026-12-24
### Layout lớn / độc lạ (98 màn)
- Thêm 10 kiểu layout rút từ ảnh mẫu: Sọc dài (13), Ruộng rào (12), Khối dày (11), Ô khung trưng bày (11), Mandala vòng tròn (11), Tam giác lớn (10), Đảo vành trống giữa (10), Xoắn ốc (7), Biểu tượng khổng lồ (7), Đường mòn dẫn vào sân (6).
- Chọn màn đổi:
  - Relief: cả 53 màn, ưu tiên đẹp, lạ và dễ ăn;
  - Normal: 2 màn mỗi chương (31 màn);
  - Hard trở lên: tối đa 1 màn mỗi chương (14 màn), chỉ ở màn mà layout mặc định dùng ≤ 60% timer.
- Cùng một kiểu cách nhau ≥ 6 màn; hai màn liền nhau không cùng kiểu. Kiểu độc lạ (biểu tượng, xoắn ốc) tối đa 7 màn.
- Kiểu được chọn theo theme và pillar: ruộng rào cho vườn, sân thể thao; ô trưng bày cho quầy hàng; sọc dài cho kệ, văn phòng; tam giác cho tiệc; đường mòn cho màn Exploration.
### Map trống giữa (25 màn)
- Tính theo công thức sinh đất của Unity (GroundGenerator): lưới 16 u; một điểm thành đất nếu cách object hoặc điểm xuất phát gần nhất ≤ 16 u.
- Lòng trống giữa các object ≥ 72 u thì Unity sinh biển ở giữa. Hố luôn đặt trên vành, vì điểm xuất phát cũng tính là đất.
- Gồm: đảo vành, khối dày và ô khung 12 ô bỏ trống khối 2×2 giữa, sọc dài có lòng trống. Màn: 88, 108, 109, 124, 126, 150, 159, 182, 203, 219, 223, 229, 230, 232, 242, 244, 245, 257, 262, 263, 270, 278, 279, 288, 290.
- Trên sơ đồ, đất được vẽ đúng theo ô 16 u, nền xanh nhạt là biển.
### Số lượng
- Relief: không bám sát plan. Tổng giảm 11–15%; số lượng làm tròn theo hình (bội số 4 / 8); 1/3 đồ phụ size ≥5 chuyển xuống size 2–3 cho dễ ăn.
- Normal: làm tròn theo bội số của hình, lệch ≤ 10% (thực tế ±1%).
- Hard trở lên: giữ đúng v26.
- Goal card hiện số dựng, kèm số v26 khi có khác.
- CSV plan thêm 5 cột (58 cột): Layout lớn (kiểu), Map trống giữa, Mô tả layout lớn, Số lượng dựng, Ghi chú điều chỉnh.
### Kiểm tra
- 98/98 màn đặt đủ đúng số object.
- Đường đi tối ưu ước tính: trung bình 51% timer, cao nhất 94%. Màn nào vượt timer đã được đổi sang kiểu gọn hơn.
- Bom vẫn theo v26 (loại, size nguy hiểm, % tiến trình, cạnh goal).
### Trang xem
- Thẻ có nhãn ◆ tên kiểu layout. Bộ lọc thêm "Layout lớn / độc lạ" và "Map trống giữa".
- Thẻ chi tiết có mục Layout lớn (mô tả, điểm xuất phát, ghi chú điều chỉnh số lượng).
- Tấm ảnh ghép cập nhật 1321 object (thêm đồ phụ mới).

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
