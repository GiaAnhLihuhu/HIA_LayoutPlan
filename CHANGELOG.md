# Nhật ký thay đổi — Kế hoạch level L61–300

Trang xem kế hoạch level L61–300 của Hunt It All (Hole Em All). Số lượng goal, size goal, support s1–s10, timer, bom và growth luôn bám **plan v26**.

## [1.13.0] — 2026-12-25
### Tìm lại gốc lỗi đè / vỡ hình (sửa tận gốc, bỏ cách "đẩy gỡ đè")
- **Bỏ bước đẩy gỡ đè từng object** của 1.12 (chính nó làm màn khuôn vỡ thành đống tròn lộn màu).
- **Màn khuôn (100 màn):** mỗi nhóm đặt qua `put()` theo kích thước thật — hình chật hơn đường kính thật thì giãn đều cả hình (giữ dáng); chạm cụm đã đặt thì dời **nguyên khối** tới chỗ trống gần nhất. Goal dùng đúng cỡ thật (bỏ kẹp 1,6 × chuẩn size).
  - Ruộng rào: các hàng đồ to bên ngoài cộng dồn lần lượt trên / dưới (trước đây mọi nhóm bắt đầu cùng một hàng → chồng lên nhau); 1 hàng = 1 món, không xen kẽ lốm đốm.
  - Tam giác lớn: ô tam giác đủ rộng, lưới so le đúng bước, dải chéo không nhồi quá số chỗ.
  - Biểu tượng lớn: viền icon cách đúng nửa cỡ goal + nửa cỡ viền; ít khối vây hơn, gọn.
  - Mandala: đồ chốt kéo sát khối mandala (hết dải đất dài ra góc trống); các mandala / xoắn đôi dựng xong mới dời về chỗ (không bị đẩy lệch lúc dựng).
  - Đo trên code khuôn (ngưỡng 80% tổng bán kính): 20.049 cặp đè → 395; 0 ở sọc, khối, mandala, tam giác, đảo vành; còn ở ruộng rào 131, biểu tượng 106, xoắn ốc 78, đường mòn 72, tiểu cảnh 8.
- **Layout thường:**
  - Lỗi lớn: `supIds` **đổi ID của đồ đã ghép cụm** khi trong ô có lẫn đồ chưa ghép → món to hơn bị gán vào chỗ món nhỏ, màu lộn xộn, đè. Đã chặn: không bao giờ đổi ID đồ đã ghép.
  - Ô mở màn, ô goal, ô chốt, ô hoạ tiết: bán kính ô tính từ số lượng × bước thật (theo món to nhất có thể nhận ở size đó); hình vẽ (vòng, vuông, hoa, sao, xoắn, tia…) **không bao giờ nén bước** — thiếu chỗ thì nới bán kính / thêm vòng ra ngoài. Vòng goal quanh ô mở màn nằm ngoài mép đồ mở màn.
  - Khối hoạ tiết 3×3 rộng theo diện tích thật của goal + đồ lấp.
  - Chốt cuối: mỗi cụm con là khối cứng; chạm goal / khối khác thì dời nguyên khối tới chỗ trống gần nhất.
  - Bước cụm con theo cạnh lớn nhất (dài / rộng) của món; vòng tối thiểu đủ rộng; viền bông hoa không lấn nhuỵ.
### Kiểm lại (cả 248 màn, mọi loại: goal–đồ phụ, đồ phụ–đồ phụ)
- Đè sau cùng (tâm cách < 70% tổng bán kính, cả 248 màn): 669 cặp ở 61 màn (nhiều nhất L300 118; phần lớn là vật mỏng toả tia bị bộ kiểm coi như tròn).
- Timer: 230/248 ≤ 95%; vượt: L285 1,39 · L300 1,26 · L159 1,19 · L199, L288 1,16 · L102 1,13 · L281 1,10 · 11 màn 0,96–1,04. Hồ: L184, L233, L236, L253, L279. Đảo nối cầu: 2 màn.
- Đã xem bằng mắt cả 248 màn qua bảng ảnh thu nhỏ.
- Giống nhau ≥ 0,8: L126–L70, L199–L109, L201–L176, L248–L79 (ruộng rào cùng kiểu).

## [1.12.0] — 2026-12-24
### Bỏ nén — object đúng kích thước thật, cụm không đè nhau (sửa "layout nổ" của 1.11)
- 1.11 giữ ô lưới cỡ cũ nhưng nội dung ghép cụm to hơn 2–5 lần, nên đã **thu khoảng cách object còn ~50%** để nhét vừa → cụm tràn sang nhau, vào Unity sẽ đè / nổ physics. Bỏ hoàn toàn việc nén này.
- Ghép cụm trước (toạ độ thật), rồi xếp ô theo hàng: hàng thẳng, ô gương trái–phải cùng rộng (đối xứng), khe giữa các ô đều nhau 1,6–3 u (màn gấp timer 1,2 u). Đã thử lưới bảng cứng như bản cũ nhưng ô goal bị chừa trống to, sinh hồ và vượt timer nên không dùng.
- **Chia đồ phụ theo diện tích thật** (không theo số lượng): ô đồ to nhận ít món hơn, các ô gần cỡ nhau (trước đây ô bí ngô / máy kéo / silo rộng 80–120 u, ô khác 20 u).
- Xếp cụm con trong ô: tham lam gọn quanh tâm khối (không kéo thành dải); khe giữa cụm con ≥ 1,3 u; hai cụm con cùng món thêm 0,9 u để mắt tách được.
### Cụm con gọn, có hình rõ (bỏ kiểu "rắc confetti")
- Luống tròn = **lưới tổ ong khít** (trước: các vòng lệch nhịp nhìn lộn xộn).
- "Điểm xuyết": món phụ làm **lõi giữa** luống / lõi mỗi khóm (trước: rải theo số thứ tự, nhìn như rắc ngẫu nhiên).
- Mỗi ô 1 tiểu cảnh (≥ 7 lõi mới tách 2); khóm quanh lõi chỉ khi ≥ 12 món, khóm là đĩa khít, cách lõi và cách nhau đủ xa; nửa vòng "chừa mặt trước" chỉ với vật vây to (≥ 2,2 u), nhiều món thì thành nhiều cung; điểm xuyết thành vòng khít.
- Sửa đè trong cụm: viền bông hoa (cách cánh đúng nửa pitch), dây leo thừa → vòng ngoài, tia toả không dồn ở tâm, lưới xen 2 món theo món to hơn, đồ đậu trên đỉnh chỉ khi đủ nhỏ.
- Bỏ biến thể **xoay 45°** (hàng cụm lệch chéo nhìn rối); 19 màn đổi sang biến thể khác (xoay 90°, đổi viền, co / giãn ngang).
- Hồ: chỉ dời cụm con vào hồ khi chỗ mới không đè đồ / goal.
### Bom "cầu kỳ" cho màn Hard+ vì bom (32 màn pressure Bomb / Combo)
- 4 kiểu, xoay vòng trong màn: **trên mặt vật** (ăn vật đỡ là bom rơi xuống) · **trên đỉnh chồng cao** · **khuất sau vật cao** (phía xa camera) · **sát mép cụm goal** (vừa đủ khe né).
- Luật cứng: không đặt trên / chạm goal; mép goal cách bom ≥ bán kính hố lúc bom còn nguy hiểm + 0,6 u (né được); cách hố lúc vào ≥ 14 u; giữ vùng tiến độ a–b của v26.
- Kết quả 201 quả: 139 sát mép goal, 24 khuất sau vật cao, 16 trên mặt vật, 22 quả giữ chỗ khe nền cũ (quanh đó không có chỗ đạt luật); chưa có quả nào đạt điều kiện "đỉnh chồng cao".
- Trên map: ▲ = trên mặt / đỉnh chồng, vòng nét đứt = khuất, chấm dưới = sát goal; thẻ Bom ghi số quả từng kiểu; JSON xuất có y (độ cao) và role `bomb_L_on`…
### Zoom map trong thẻ level
- Cuộn chuột / chụm 2 ngón để zoom quanh con trỏ (tới ×10), kéo để di chuyển, bấm đúp phóng to, nút + − ⤢. Ký hiệu bom giữ cỡ khi zoom.
### Màn khuôn (100 màn: khối, ruộng rào, sọc, mandala, sao…)
- Đoạn xếp riêng của màn khuôn vẫn còn nén kiểu cũ → 74/100 màn có object đè nhau (~17.500 cặp, có cả goal đè đồ phụ). Thêm bước **gỡ đè theo kích thước thật**: đẩy cặp đè ra (goal ít bị đẩy hơn để giữ hình khuôn), đồ trên mặt / trong lòng / tầng chồng đi theo vật đỡ, rồi tính lại đất. Còn 311 cặp ở 8 màn (L79, L154, L176, L131, L199…).
### Không còn cụm lẻ xa
- Ô hoặc nhóm ô cách khối chính > 2 khe được kéo về sát khối chính (không đè ô khác). Trước đây (vd L265) một ô lẻ ở xa khiến GroundGenerator phải nối một dải đất dài, đường đi rất khó.
- Đất vẽ trên trang mô phỏng đúng GroundGenerator của Unity (lưới 16 u, nối đảo bằng BFS).
### Kiểm lại
- 248 màn: 236 màn đường đi ≤ 95% timer; 12 màn vượt (L285 1,29 · L279 1,18 · L161 1,09 · L298 1,07 · L295, L300 1,05 · L294 1,04 · L241 1,01 · L197, L199, L169, L291 0,96–0,98); hồ: L119, L253; không màn nào có đảo rời.
- Giống nhau: 3 cặp màn khuôn cùng kiểu còn ≥ 0,8 (L199–L109 0,85, L217–L258 0,82, L286–L218 0,81).

## [1.11.0] — 2026-12-24
### Cụm con có nghĩa, có tư thế (thay cho "lấp đủ cụm")
- Trước đây: mỗi ô xếp hết món này tới món kia cho đủ số (vd L97 vườn trà: 15 hoa rồi tới ghế đẩu, sushi set nằm chung hàng với hoa).
- Giờ mỗi ô (148 màn layout mặc định, 1.605 ô) được chia thành 1–5 **cụm con**, mỗi cụm con có ý nghĩa riêng:
  - **Tiểu cảnh**: món to làm lõi; món nhỏ có liên quan vây vòng / khóm 3–4 / nửa vòng, đậu trên đỉnh, tựa nghiêng, toả tia, bay vòng phía trên.
  - **Vật mang đồ**: ghế, khay, bàn, thùng… mỗi chiếc đặt đồ nhỏ trên mặt (y = mặt) hoặc trong lòng (y = đáy lòng).
  - **Viền bao luống**: món to xếp viền quanh luống tròn món nhỏ cùng họ.
  - **Ghép hình** (học từ level mẫu): cây ghép (nửa quả chồng làm thân, miếng / lát xoè làm tán chúc xuống 25°), bông hoa (5–6 cánh lấp đầy, viền quả nhỏ, nhuỵ là cột chồng), arch lật ngửa làm nôi / dựng nghiêng thành vòm (khi màn có arch).
  - **Chồng**: cột (≤ 8 tầng), tháp xoắn, kim tự tháp — chỉ với vật mặt phẳng chồng được.
  - Kiểu đơn: luống tròn / khóm điểm xuyết, cụm nhỏ, đường cong, chữ V, vòng đồng tâm, lưới so le, lưới xen 2 món, hàng song song cùng hướng.
- **Chọn món theo nghĩa**: mỗi object được gắn họ (hoa, chim, đồ trà, sushi, gia súc, nông cụ…) và cảnh (vườn, trà đạo, biển, nông trại…). Mỗi khu câu chuyện có họ ưu tiên (vd "hồ cá" → sinh vật biển, "đình trà" → đồ trà + sushi, "đồi hoa" → hoa / cây / trang trí vườn). Một ô không trộn cảnh không hợp nhau; cụm kề không lặp món.
- **Tư thế object**: mỗi object có độ cao y, hướng xoay ry, lật rx, nghiêng rz. Vật dài nằm theo hướng (tia, hàng); vật bay lơ lửng (y ≈ 2,5–5 u); dụng cụ tựa 22°; đồ trên mặt / trong lòng đúng độ cao vật đỡ.
- Trên map: vật dài vẽ thành thanh theo hướng xoay, vật bay có bóng + viền chấm, đồ trên mặt viền trắng, chồng ≥ 3 tầng có nhãn ×n. Thẻ "Cụm đồ phụ" liệt kê từng cụm con và mô tả tư thế.
- Nút **Tải JSON bố trí** (tab Bố trí): xuất id, x, y (cao), z, rx, ry, rz theo toạ độ Unity (hố ở gốc) để dựng màn.
### Kiểm xếp chồng / vật chứa
- Vật chứa chỉ chứa đồ vừa lòng (cạnh ngắn ≤ cạnh ngắn lòng, cạnh dài ≤ cạnh dài lòng), tối đa 2 lớp; vật đỡ phải có mặt phẳng; đồ bay không làm đồ bên trong; vật chứa không dùng làm đồ lấp rỗng.
- Chồng chỉ với vật mặt phẳng; chấm trùng chỗ ở layout lớn: cùng món chồng được thì thành chồng thật, còn lại dời ra.
- Kết quả: 663 chồng, 1.000 đồ trên mặt, 2.656 đồ trong lòng đã kiểm; còn ~75 trường hợp lẻ (ghi trong trả lời).
### Danh sách đồ phụ = map
- Roster (thẻ màn + CSV) lấy thẳng từ object đã ghép trên map, tổng mỗi size đúng v26.
### Kiểm lại
- 248 màn: đường đi ≤ 94,1% timer, không hồ, không đảo rời. Giống nhất 0,799. Đổi biến thể cho L92, L128, L141, L145, L185, L221, L268, L281, L298, L299, L300.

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
