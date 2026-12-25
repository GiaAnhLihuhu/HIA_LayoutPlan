# Nhật ký thay đổi — Kế hoạch level L61–300

Trang xem kế hoạch level L61–300 của Hunt It All (Hole Em All). Số lượng goal, size goal, support s1–s10, timer, bom và growth luôn bám **plan v26**.

## [1.11.0] — 2026-12-25 (bản thử, dựng lại trên 1.10)

Giữ nguyên bố cục và vị trí cụm của 1.10. Chỉ đổi cách chọn và xếp object cho có nghĩa.

- **Đúng theme màn:** đồ phụ chỉ lấy từ theme chính của màn (danh sách ứng viên mới `pool2` trong `data.json`). Không dùng goal làm đồ phụ, không dùng Common / Obstacles làm đồ rải.
- **Mỗi cụm một nhóm đồ:** ưu tiên cùng họ, cùng theme trong một cụm. Dải hai món ưu tiên hai màu của cùng một món. Một loại đồ đã ở cụm này thì không rải sang cụm khác. Hai cụm đối xứng dùng y hệt nhau.
- **Khay, bàn, thùng không đứng một mình:** không còn được rải hàng, chỉ xuất hiện khi có đồ đặt lên hoặc chứa bên trong. Vật chứa chọn lại theo theme. Món bên trong vừa lòng hoặc vừa mặt, lấy từ cụm của vật chứa trước. Không có gì để chứa thì thay bằng đồ cùng size.
- **Thẻ "Đồ phụ theo size"** đếm đúng những gì đang nằm trên map.
- **Ruộng rào (19 màn: 79, 109, 124, 131, 137, 154, 163, 176, 177, 181, 188, 199, 201, 217, 248, 250, 258, 262, 270):** sửa lỗi đè object. Hàng đồ to ngoài mép giờ nối tiếp ra ngoài, không còn chồng lên hàng của nhóm khác. Vòng goal quanh bục giãn theo số món. Ô ruộng không bóp nhỏ khoảng cách khi thiếu chỗ. Đồ dư xếp thành hàng ngay ngắn. Khoảng cách đồ phụ tính theo kích thước thật của object. Số cặp đè giảm từ khoảng 16.000 xuống khoảng 360; phần còn lại phần lớn là hũ mứt đặt trên bục (có chủ đích).
- **Tam giác lớn (11 màn), Ô khung trưng bày (9), Đảo vành trống giữa (10), Biểu tượng khổng lồ (9), Đường mòn (3):** đặt từng nhóm theo kích thước thật. Nhóm nào xếp sát hơn kích thước object thì giãn ra quanh tâm. Nhóm nào đụng đồ đã đặt thì dời cả nhóm tới chỗ trống gần nhất, giữ nguyên hình. Tam giác không bóp khoảng cách mà nới rộng tam giác, xếp lưới so le, đường chéo giới hạn số món. Kiểu sao 6 cánh: cụm ngoài lấp vào khe giữa các cánh rồi mới tới vòng ngoài, để không tạo hồ. Vòng nhỏ ≤ 7 món có bán kính đủ cho số món. Kết quả: Tam giác lớn từ khoảng 4.600 cặp đè xuống 0, Ô khung trưng bày từ khoảng 1.700 xuống 4, Đảo vành trống giữa từ khoảng 1.700 xuống 18, Biểu tượng khổng lồ từ khoảng 1.500 xuống 245.
- **Layout thường (148 màn): sửa đè.** Hình trong cụm không còn bị bóp khoảng cách; khoảng cách theo kích thước thật. Hình nhiều món chuyển sang dạng gọn (hàng dài, chữ thập, vòng quá đông → lưới / tổ ong). Ô goal G1 / G2 nhận thêm đồ phụ làm khung bao quanh goal, đồ phụ chia theo diện tích thật, nên các ô cỡ gần bằng nhau. Cột / hàng rộng theo ô to nhất (đối xứng trái–phải), rồi nén các cặp ô đối xứng về tâm tới khi sát nhau (khe 1,6 u): bỏ khoảng trống thừa, đường đi ngắn hơn. Vòng goal ở ô xuất phát nằm ngoài đồ mở màn. G2 rải từng chiếc né đồ có sẵn. Từ khoảng 214.000 cặp đè còn 22.
- **Kiểu khuôn còn lại:** bật đặt theo kích thước thật cho mọi kiểu (mandala chỉ giãn nhóm, không dời, để giữ hình). Điểm trùng nhau trong nhóm được dời ra chỗ trống. Toàn bộ 248 màn: từ khoảng 270.000 cặp đè còn khoảng 500 (chủ yếu L230, L158, L134, L94 mandala vòng đồng tâm sát nhau, L100, L105, L138).
- ⚠ **Timer:** map to hơn vì đồ đặt đúng kích thước thật. 54 màn có thời gian đi ước tính vượt 0,95 timer v26 (42 màn Hard trở lên). 15 màn bị tách đảo. Cần xử lý tiếp.
- **Xếp gọn hơn (học từ 8 level mẫu trong repo):** cỡ chiếm chỗ của object tính theo hình chữ nhật thật, vật dài coi như được xoay theo hình (trung bình nhân hai cạnh, ≥ 1,05 × cạnh ngắn), thay cho vòng tròn theo cạnh dài. Khe giữa cụm khi nén còn 1,2 u. Nén thêm 2 pha: từng ô tự kéo vào, rồi cụm nào còn cách > 3 u thì dời về cụm gần nhất. Bom luôn sát cụm. Map trung vị 272 → 256 u. Màn vượt 0,95 timer: 54 → 37.
- **Gỡ đè lần cuối khi đã biết ID thật:** món nào còn đè thì dời nhẹ tới chỗ trống gần nhất (≤ 3 lần cỡ của nó). Toàn bộ 248 màn còn 66 cặp đè ở 9 màn (L230 mandala, L257, L245, L237, L102, L105, L267, L283, L288).
- **Ký hiệu chồng có chủ đích:** đồ bỏ vào vật chứa, đồ đặt lên vật đỡ và đồ nằm trên bục / lõi đều có dấu △ trắng. Bục có đồ trên viền xanh. Chú thích mới: "△ Đồ đặt lên / bỏ vào (chồng có chủ đích)".
- **Số lượng:** bục / lõi trong kiểu khuôn trừ vào đồ phụ cùng size. Đồ mở màn không còn bị bỏ khi trùng chỗ hố. Hard trở lên đúng v26; Normal trong 10%.
- **Hồ, đảo:** còn 1 màn tách đảo (L113). Hồ ngoài ý muốn còn ở 32 màn, phần lớn là hồ 1 ô (khoảng 16 u); lớn nhất L228 (12 ô), L252 (8 ô).
- File mới `meta.json`: kích thước, tư thế, họ, theme catalog và gốc tên của object.
- Đã đối chiếu đất với `GroundGenerator.cs` chạy trong Unity (L151 khớp 142/143 điểm lưới; điểm lệch do làm tròn khi xuất).

## [1.10.0] — 2026-12-24
### Cụm đồ phụ xếp có chủ đích
- Trước đây: mỗi cụm trên map lấy object theo thứ tự danh sách đồ phụ cho đủ số lượng, nên một cụm hay trộn 5–7 món không liên quan, không có kiểu xếp nào rõ ràng.
- Giờ mỗi cụm được gán một kiểu xếp, chọn theo hình cụm và số cỡ trong cụm:
  - **Đều**: cả cụm một món (hoặc mỗi cỡ một món), xếp đều.
  - **Lồng**: các lớp theo cỡ, to ở tâm, nhỏ ra ngoài, mỗi lớp một món.
  - **Xen kẽ**: hai món cùng cỡ xen nhau trên vòng (chỉ dùng cho mandala, xoắn ốc, vignette và cụm tròn).
  - **Bàn cờ**: hai món xen ô (khối, ô ruộng, cụm lưới).
  - **Khung + lõi**: món A làm khung ngoài, món B làm lõi.
  - **Xen hàng**: mỗi hàng một món, hai món xen hàng.
  - **Vòng mở màn nhiều màu**: mỗi màu của vòng quanh hố là một món.
- Luật: chỉ dải cỡ lớn nhất của cụm mới được xếp 2 món; cụm kề nhau không lặp món; vật chứa / vật đỡ nằm ở lõi cụm, đồ bên trong lấy từ chính cụm đó.
- Kết quả trên 248 màn: 8407 cụm, 97% cụm dùng ≤ 3 món (70% chỉ 1 món).
- Tab "Bố trí & bom" có thẻ **Cụm đồ phụ**: liệt kê từng cụm, kiểu xếp, lý do, các món và số lượng. Bấm một cụm để khoanh nó trên map.
- Nút **Màu object** trên map: tô đồ phụ theo màu thật của object trong catalog để nhìn ra kiểu xếp.
### Danh sách đồ phụ khớp với map
- Số lượng từng món trong danh sách đồ phụ (thẻ màn + CSV) giờ lấy từ số đếm thật trên map. Tổng mỗi size vẫn đúng v26 và số vật chứa giữ nguyên.
- Các món không còn xuất hiện trên map được bỏ khỏi danh sách.
### Sửa
- Vật chứa chỉ lấy đồ từ chỗ đông, cách điểm xuất phát > 40 u, nên không còn chỗ trống biến thành hồ.
- Đường đi tối ưu tính đồ bên trong vật chứa tại đúng chỗ vật chứa. L185 trước đây 96% timer, giờ dưới 95%; cả 248 màn ≤ 94% timer.
- Độ giống nhau: đổi biến thể cho 6 màn (L84, L85, L155, L263, L271, L276); giống nhất còn 79,9% (L102 – L88).

## [1.9.3] — 2026-12-24
### Khu câu chuyện bật / tắt được
- Lớp khu câu chuyện trên map (ô khu tô xen, đường nét đứt nối các khu, số + tên khu) mặc định ẩn, cả ở thẻ nhỏ ngoài danh sách.
- Mở tab "Câu chuyện" trong thẻ màn thì lớp này tự hiện; chuyển tab khác thì tự ẩn. Có thêm nút "Khu câu chuyện" trên thanh công cụ của map để bật / tắt tay.

## [1.9.2] — 2026-12-24
### Phân trang theo level
- Danh sách chia trang 50 màn theo thứ tự level (5 trang: L53–102, L103–152, L153–202, L203–252, L253–300). Cuối danh sách là hàng nút trang ghi khoảng màn, bấm thẳng; vẫn có ‹ ›.
- Khi tìm / lọc: kết quả cũng chia 50 màn mỗi trang.
- Thanh tên chương ở trên: bấm là mở đúng trang có chương đó và cuộn tới tiêu đề chương; các chương thuộc trang đang xem được tô đậm.
- Hàng nút trang có ở cả đầu và cuối danh sách (đỡ phải kéo lên xuống).

## [1.9.1] — 2026-12-24
### Phân trang dễ bấm hơn
- Cuối danh sách là hàng nút đủ 16 chương (tên + khoảng màn), bấm thẳng vào chương bất kỳ; nút ‹ › vẫn còn ở hai đầu. Khi tìm / lọc thì hàng nút là số trang.
- Đầu danh sách chỉ còn dòng "Chương x/16 · L…–L…"; thanh tên chương ở trên cùng vẫn bấm được.

## [1.9.0] — 2026-12-24
### Vật chứa / vật đỡ có đồ thật
- Trước đây plan chỉ ghi bằng chữ "mỗi cái chứa 3 dâu…", danh sách đồ phụ có nhãn chứa / đỡ nhưng không nói món bên trong là object nào, và map chỉ vẽ vật chứa trống.
- Giờ mọi vật chứa / vật đỡ (496 cái ở 248 màn) đều được gán món bên trong: một object size 1 của chính màn, số lượng theo plan (đã tính trong số đồ phụ size 1, không cộng thêm).
  - Thẻ màn: dưới vật chứa ghi "chứa 4× [ảnh]", dưới vật đỡ ghi "đỡ 5× [ảnh]".
  - Map: vật chứa là ô vuông viền tím, vật đỡ viền xanh, đồ bên trong vẽ ngay trong / trên vật. Bấm vào vật chứa thì thấy cả món bên trong.
  - CSV: cột đồ phụ ghi `[chứa: mỗi cái 4× ID]` / `[đỡ: mỗi cái 5× ID]`.
- Đường đi tối ưu tính đồ bên trong là bị khoá tới khi hố ≥ size vật chứa − 1 (đúng như game). L143, L185, L203 giảm còn 3 món mỗi vật để giữ đường đi trong timer; L185 vẫn 96% timer (cần xem lại).
### Không dùng object theme Common
- Bỏ Clock, Energy, FogShroom, MagnifyingGlass, ReverseMushroom, SpeedBoost, golden_* khỏi mọi màn (trước có ở 38 màn). Bom vẫn dùng bình thường.
- Đồ phụ cũng không dùng đồ cảnh (nhà, máy bán hàng, đèn giao thông, hòm thư…) và object không có ảnh trong catalog.
### Sửa ảnh bị mất
- Tấm ảnh ghép (atlas) thêm 42 object còn thiếu (Biscuits, Cream, Cheesecake_Mini…). Mọi object trong trang đều có ảnh.
### Phân trang danh sách màn
- Danh sách thẻ màn chia trang theo chương (16 trang); khi tìm / lọc thì 24 màn mỗi trang. Thanh tên chương ở trên nhảy thẳng tới chương, nút chương trước / sau ở đầu và cuối danh sách.
- Bỏ phân trang đồ phụ trong thẻ màn (hiện đủ s1–s10).

## [1.8.0] — 2026-12-24
### Thêm L53–60 (chương mới "Tiệm bánh ngọt & quầy ăn nhanh")
- Trang giờ có **248 màn, 16 chương** (L53–300). L61–300 giữ nguyên hoàn toàn (đã so từng màn).
- Kiểm 8 màn L53–60 đã dựng (bản v21, `LevelGen/out/Level_5x_unity.json`) so với plan v26: **cả 8 màn lệch**.
  - Size goal thấp hơn v26 1 bậc ở 7/8 màn.
  - Số lượng goal lệch: L53 G1 164 so với v26 128, L56 G1 114 so với 68.
  - Đồ phụ theo size lệch, thiếu size 7–8; timer lệch (L55 85 s so với 100 s).
  - Tỉ lệ hố dưới đích (L55 chỉ 1,00); corndog (L57) và hotdog (L58) dài ~10 u nên chỉ ăn được ở size 10–11.
- Plan mới cho L53–60 theo v26: giữ câu chuyện của bản đã dựng, đổi goal cho đúng size v26 và size ăn được thật, màu tách nền, map mỗi màn một nền.
  - Hard (L55) đúng số lượng v26. Normal lệch ≤ 10%. Relief (L53, L56, L60) chỉnh tự do cho dễ ăn.
- Layout lớn: L53 sọc dài, L56 ô khung, L58 khối dày, L60 mandala; L54, L55, L57, L59 bố cục lưới cụm. L58 theo layout mặc định cần 111% timer, đổi sang khối dày còn 55%.
- Kiểm: không hồ / đảo rời, đường đi 23–80% timer, 24–60 object trong khung hình đầu màn, giống màn khác tối đa 78%.
- Đồ phụ không dùng nhà, máy bán hàng, đèn giao thông… làm đồ lấp (luật v4: công trình chỉ 1–4 cái).
- Trạng thái L53–60: "Đã dựng bản v21 — cần dựng lại theo plan v26". Chưa sửa asset Unity.
- CSV mới: `Planning/Level_Story_Plan_L53-300_v26.csv` (248 dòng). File L61–300 cũ giữ nguyên.

## [1.7.0] — 2026-12-24
### Xem vị trí từng object trên map
- Trong thẻ màn, bấm vào một goal, một đồ phụ hoặc một loại bom: map chỉ làm nổi các vị trí của object đó (viền hồng), mọi thứ khác mờ đi. Thanh phía trên map ghi tên object và số vị trí; bấm "Hiện tất cả" hoặc bấm lại object để bỏ chọn.
- Đồ phụ: layout chỉ biết size của từng chấm, nên trang gán object cụ thể theo tỉ lệ số lượng trong cùng size, mỗi object một vùng liền. Đây là **vị trí dự kiến**, khi dựng màn có thể khác.
### Phân trang đồ phụ
- Danh sách đồ phụ chia trang theo nhóm size (tối đa 3 size hoặc 9 object mỗi trang), có nút ‹ › và nút nhảy tới nhóm size.
### Vùng camera lúc vào màn
- Nút "Camera đầu màn": tô tối phần ngoài khung hình, để sáng phần người chơi thấy ngay khi vào màn, kèm ô phóng to ở góc map.
- Tính từ `Gameplay Camera Settings.asset` trong project: camera cách hố (0, 33,5, −20,5), nghiêng 58,5°, FOV dọc 26° ở size 1; màn hình dọc 9:19,5. Vùng thấy được trên mặt đất là hình thang khoảng 8–10 u ngang × 22 u dọc (từ 9 u phía dưới hố tới 12 u phía trên).

## [1.6.0] — 2026-12-24
### Đất và đường đi đúng như Unity
- Đã đọc `GroundGenerator.cs`, `LevelBehavior.cs`, `PlayerBehavior.cs` trong project. Đất tính giống hệt game:
  - lưới 16 u, nới 20 u quanh object;
  - một điểm là đất nếu cách object gần nhất ≤ 16 u; bom và điểm xuất phát cũng tính;
  - các đảo được nối bằng đường BFS.
- Vẽ đất theo tile dual-grid: một góc đất là góc bo lồi, hai góc là cạnh thẳng, ba góc là góc lõm. Áp cho cả layout mặc định (trước đây vẽ theo ô cụm).
- **Hố không đi qua biển:** tile mép đất có collider tường lớp `PlayerWall`, và `PlayerBehavior` đẩy hố lùi lại. Đường đi tối ưu giờ tìm đường trên lưới đất (Dijkstra, 8 hướng), không còn nối thẳng băng qua biển.
- Tường và rào được tính là prop (sinh đất). Rào ruộng có chừa cổng phía đường.
- Sân đường mòn xếp thành 3 cột cho kín, không còn hồ trong sân.
### Không để layout giống nhau
- Chỉ số giống nhau giữa hai màn = 55% phần nhìn + 45% khung bố cục. Có so cả bản lật trái–phải.
  - Phần nhìn gồm hình đất, mật độ đồ, vị trí goal và hướng nét, trên lưới 40×40.
  - Khung bố cục gồm kiểu, chế độ và góc xoay; với layout mặc định là viền map và góc xoay.
- Lọc lần lượt L61 → L300: màn trước giữ nguyên; màn sau giống ≥ 80% thì thử biến thể, chọn cái ít giống nhất mà vẫn không hồ, không tách đảo, đường đi ≤ 95% timer. Hết biến thể thì đổi sang kiểu layout khác.
- Biến thể mới:
  - mandala 4 tâm / 3 tâm / hình quạt, vòng vuông / lục giác / bát giác;
  - xoắn đôi, xoắn vuông, 3–4 nhánh;
  - tam giác ngôi sao 6 cánh;
  - sọc toả tia;
  - khối / ô / ruộng xếp so le;
  - xoay 30–135°, giãn ngang ×1,3;
  - layout mặc định đổi viền, xếp lại cụm, xoay 45° / 90°.
- Kết quả: 120 màn đổi biến thể. Giống nhất giữa hai màn bất kỳ 80%, trung vị 71%.
- Thẻ chi tiết có mục "Độ khác biệt": màn giống nhất, tỷ lệ phần trăm và biến thể đã áp. CSV thêm cột "Biến thể chống trùng" (59 cột).
### Layout lớn sau khi lọc
- 96 màn, gồm: Ruộng rào (19), Khối dày (13), Tam giác lớn (11), Sọc dài (10), Đảo vành trống giữa (10), Biểu tượng khổng lồ (9), Ô khung trưng bày (8), Xoắn ốc (7), Mandala vòng tròn (6), Đường mòn dẫn vào sân (3).
- 21 map trống giữa: 88, 102, 143, 150, 182, 203, 218, 229, 232, 234, 242, 244, 245, 257, 259, 266, 282, 283, 285, 286, 288.
- L263 và L293 giữ layout mặc định, vì các kiểu lớn làm 2 màn này vượt timer.
### Kiểm tra (240 màn)
- Không màn nào có đường đi trên đất vượt 95% timer (trung bình 57%, cao nhất 94%).
- Không hồ ngoài ý muốn, không tách đảo. Các màn kiểu mới đặt đủ đúng số object.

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
