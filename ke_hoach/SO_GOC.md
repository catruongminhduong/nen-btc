# SỔ GỐC — luật kế hoạch Đ7 (Ba duyệt nạp ngày 01/12/2026)

- Đọc ĐẦU TIÊN mỗi kỳ, đọc HẾT. Khi khác với lời dặn hay file bộ nhớ thì theo sổ này.
- Cùng thư mục `ke_hoach/`: `BANG_SO.md` (số) · `CACH_CHAY_NGAN.md` / `CACH_CHAY_DAI.md` (cách chạy, ý nghĩa trường, mẫu ghi, mẫu tin). Bảng % nhịp theo vị trí: bộ nhớ `/areas/bo5-lon-phan-tram.md`. Các file bộ nhớ khác là kho mẫu cũ, chỉ mở khi cần.
- Trần khoảng **16–20KB**. Ba chốt luật mới = SỬA đúng dòng ở đúng bước, không chép thêm đoạn theo ngày.
- Luật tạm còn hạn trong `so_loi_tu_dong.json` đứng DƯỚI sổ này: chỉ siết cách tính trong khuôn sổ này; mâu thuẫn với sổ này thì theo sổ này và ghi lại trong chi_tiet.

## 0. CÁCH NHÌN: CON DỐC

1. RSI = độ dốc của giá trên 14 nến của chính khung · M = địa hình. RSI khung X đi cặp M7 khung gấp đôi: 15m ↔ M7 30m · 1h ↔ M7 2h · 2h ↔ M7 4h · 4h ↔ M7 8h.
2. M99 của khung = sườn. Giá dưới M99: sườn xuống, RSI thấp lúc này mới là cực trị thật. RSI cao mà giá dưới M99 = gờ nhỏ, không tính. Phía đỉnh đối xứng.
3. Cụm M trùng = trần / bến đỗ: M7 12h ≈ M25 2h ≈ M99 30m · M25 1h ≈ M7 4h ≈ M99 15m.
4. Một nến = một BẬC · Bộ 5 = một CON DỐC · nến lớn = con dốc thu gọn. Mọi quyết định hỏi: nến này là bậc thứ mấy, trên dốc của NẾN NÀO, đang ở chân, sườn hay đỉnh?
5. Vị trí trên dốc = nến # Bộ 5: chân #1 (đóng cắt M7) · sườn gắt #2–3 (RSI cực trị) · đỉnh/đáy chính #3–5 (giá đi tiếp, RSI không cực trị hơn) · kết #5 chạm M7 (RSI ~50).
6. Đi ngang = BẬC NGHỈ (Bộ 5 NGANG, % ít) = quãng nối 2 nến hoặc đang tạo nến Đj. Nghỉ giữa sườn (#2–4 dốc lớn) → thoát theo sườn lớn. Nghỉ ở đỉnh/đáy sau khi hết Bộ 5 → dễ đảo.
7. Dốc ngắn đổi chiều trước: đỉnh RSI khung nhỏ tới trước đỉnh giá → Đỉnh 2 = giá cao hơn, RSI thấp hơn (đáy đối xứng).
8. Ưu tiên giờ gần ĐIỂM NỐI 2 nến (cuối nến trước / đầu nến sau). Ưu tiên xét 1/3 thời gian: nhịp lên xét 1/3 cho phần lên, nhịp xuống ngược lại.

## 1. NỀN (không đổi)

1. Phương pháp Minh Dương: Bộ Ba Tam Giác NH → TRH → DH · Bộ 5/10/15/20 · Nhịp 40 · nối nến 333/666. Chỉ SMA M7/M25/M99 + RSI14 Wilder. x = nến cắt M, đặt rồi không đổi. Nến 1 = nến ĐÃ ĐÓNG cắt M dứt khoát.
2. Luôn từ TRÊN xuống: Tháng → Tuần → 3D → Ngày → 12h → … Nến 3D là CHÍNH, tính cho Tuần và Ngày.
3. Bộ 5 theo khung DH có RSI cực trị: 1m→15m · 3m→1h · 5m→2h · 15m→4h · 30m→8h · 1h→12h · 2h→Ngày · 4h→3D · 6h→Tuần.
4. Thang điểm dừng: Tháng ← RSI Ngày · Tuần ← RSI 12h (8h) · 3D ← RSI 4h · Ngày ← RSI 2h · 12h ← RSI 1h.

## 2. MỖI KỲ LÀM ĐÚNG THỨ TỰ

Phiếu nến lớn 6 ô = Bước 1–6: ① xuất phát · ② thân/râu (Bước 1) · ③ cỡ · ④ bảng nối nến + thang (Bước 2, 4) · ⑤ nhịp kế + sổ hướng (Bước 3) · ⑥ 4 mốc mỗi Bộ 5 (trường `moc`): **A** nến 1 cắt M dứt khoát · **B** RSI cực trị = Đỉnh 1 / Đáy 1 (Bước 4.5, 5–6) · **C** nến #4–5: đỉnh mới + RSI thấp hơn + biên nến lớn → bán (đáy đối xứng → mua) · **D** hết Bộ 5 → hướng Bộ 5 kế lấy từ sổ hướng.

### Bước 1 — Nến lớn và nến trước → `phieu_nen_lon`, `truc_dai.cuoi_dau_3d_tuan`

1. ĐIỂM XUẤT PHÁT = đỉnh/đáy CÒN HIỆU LỰC của khung lớn nhất (đi Tháng → 12h). Ghi giờ, giá, là của những nến nào. Gọi đúng tên nến, cấm ghi "đáy/đỉnh toàn cục", "giằng co".
2. Nến lớn bao ngoài đã dừng chưa (thang + B3)? Nhịp cùng hướng, hoặc nến lớn đã dừng = THÂN. Nhịp ngược nến lớn chưa dừng = RÂU.
3. ĐẦU NẾN [Ba chốt ngày 01/12, thay mẫu 24/11 "đầu nến mới dễ rũ lại"]: một nến lên nối tới giờ cuối của nến đó thì qua nến sau thường ngược lại (có thể lên nhẹ đầu nến sau rồi đảo xuống); xuống thì đối xứng.
   - Cuối nến trước đi LÊN → đầu nến sau tìm ĐỈNH trước.
   - Cuối nến trước đi XUỐNG tới cuối nến → đầu nến sau tìm ĐÁY trước.
   - Đỉnh/đáy đó của nến nào → tính bằng RSI cực trị (Bước 2.1).
   - ĐỈNH NỐI ĐẦU NẾN — CỦA NẾN NÀO [Ba chốt ngày 02/12, mọi khung]: cuối nến L trước lên tới giờ cuối + nến NH đầu của L lên nối, lập đỉnh mới CAO HƠN đỉnh của nến L trước + RSI cao:
     1. K = khung lớn nhất RSI > 60 và giá trên M99; khung kế trên đóng dưới M99 (râu qua rồi đóng lại) = TRẦN → đỉnh Bộ 5 NH(K) đúng bảng 1.3 (5m → Bộ 5 2h, không gọi 1h).
     2. Nến NH chứa đỉnh ĐÓNG cắt xuống M7 NH = nến 1 Bộ 5 NH XUỐNG. Nến 1–4 = THÂN XUỐNG của nến L mở ở đỉnh (4 nến 15m = 1h · 1h = 4h · 2h = 8h · 6h = Ngày; khung khác: cuối nến 4 = T1 + 4 × NH, xem rơi biên nào). [đo] Đáy hay ở nến #2 hoặc #4 (BANG_SO mục 8); nến 5 = đầu nến L kế → hồi.
     3. Từ ĐỈNH tới hết nến 4: không gọi rũ giữa sườn Bộ 5 lên, không đặt vùng mua hồi sát dưới đỉnh. Vùng mua theo Bước 5.7 (% Bộ 5 NH xuống từ đỉnh + cửa sổ nến #2–4 + B3 khung K). Lệnh đang giữ → bán.
     4. [đo] Nến NH đầu đóng TRÊN M7 NH = chưa xác nhận (đỉnh chỉ giữ ~⅓) → bỏ mục 3, tính lại, giá có thể còn lên.
     5. Đáy nối đầu nến đối xứng. Đỉnh không cao hơn đỉnh nến L trước = không phải mẫu này → Bước 5.7. Mẫu 02/12 ở BANG_SO mục 8.
4. BIÊN 3D/TUẦN (LT-BA-29-1540, không hết hạn): còn ≤ 2 nến 12h tới biên, hoặc trong 2 nến 12h đầu nến mới → ghi `cuoi_dau_3d_tuan`: nến nhỏ cuối nến lớn làm gì, đóng ở đâu, đỉnh/đáy đầu nến mới.
5. Kế hoạch DÀI: phác nến 3D theo 6 nến 12h (dòng 🕯️), kỳ sau chấm phác kỳ trước.

### Bước 2 — Dốc nào đang chạy → `truc_dai.bo5_2h`, `bo5_8h`, `bo5_12h_30m`, `nhip_lon`

1. Quét RSI các khung DH. Cực trị chỉ tính khi RSI TRÊN 60 (đỉnh) / DƯỚI 40 (đáy); 40–60 là bậc nghỉ [Ba chốt ngày 01/12]. Nhiều khung cùng có cực trị đúng phía M99 → K = khung LỚN NHẤT mà % đi từ điểm xuất phát đã tới tv của dạng (BANG_SO mục 1); giờ là thước thứ 3, chỉ xác nhận thêm (không dùng giờ để chọn khung) → đỉnh/đáy của Bộ 5 nến NH(K). Khung kế trên còn ở bên kia M99 = trần/sàn: nến lớn hơn chưa đổi hướng.
   - MỘT NẾN [ngày 02/12, làm rõ Bước 3.1 / 5.2]: nến đang xây = NH(K) của cực trị MỚI NHẤT (có cực trị mới thì đổi theo, không giữ nến của kỳ trước). Giờ (cửa sổ, Bước 3.3), % (Bước 3.1), điểm dừng (Bước 4) và nến # đều lấy của CÙNG nến NH(K) này → ghi trường `mot_nen`. Ô nào lấy của nến khác → làm lại ô đó.
2. Mỗi Bộ 5 ghi: T1 · nến #mấy · cuối nến 4 · hết Bộ 5 · DẠNG · XÂY NẾN NÀO. Ghi ĐỦ các khung 15m → Ngày. DH 1h – TRH 4h – nến 3D là một bộ.
   - THẲNG (lên/xuống) = % cao, đang xây nến lớn nào.
   - NGANG = % ít, quãng nối 2 nến hoặc nến Đj.
3. Cỡ nhịp Bo5_<NH> đo bằng 3 thước: giờ · % · RSI. ≥ 2 thước trùng thì chốt. % vượt mức 75% của dạng → lên nến lớn hơn.
4. Chiều kế hoạch NGẮN = chiều Bộ 5 THẲNG đang xây nến lớn. Không giữ một đáy cũ cả ngày.
5. Nén: ~5 nến K kẹp M7–M25. Hướng thoát theo nến U kế tiếp (đang ở nến #mấy, cắt M7 U) + vị trí đóng cuối nén. Phải nói nén của nến nào.

### Bước 3 — Đi bao nhiêu %, tới giờ nào → `so_huong`, `lo_trinh`

1. % là của CHÍNH NẾN ĐANG XÂY, đo từ đỉnh/đáy đầu nhịp của nến đó (bảng % Bộ 5, đúng dòng, đúng dạng).
2. Giá đích = cụm M trùng nằm trong vùng tv → 75% của đúng tầng + dạng; không quá trần M99 khung DH kế tiếp.
3. BẢNG GIỜ (LT-BA-30-1445): giờ Bộ 5 của 15m · 30m · 1h · 2h · 4h · 6h · 8h · 12h · Ngày. CỬA SỔ = chỗ nhiều khung trùng cuối nến 4 / nến 5; ưu tiên trùng biên 07:00 / 19:00, biên 3D / Tuần. Mốc giờ hay gặp: 10h · 20h · 40h · 60h từ đỉnh/đáy.
4. NHỊP NẰM GỌN (LT-BA-30-1524): từ hướng → điểm dừng + 1/3 thời gian + lúc xuất phát → nến hiện tại nằm gọn trong quãng nào; phần còn lại là râu hoặc nối qua nến sau.
5. SỔ HƯỚNG (2h → Ngày, mỗi khung 1 dòng; `huong_ke` / `vung_ke` = của Bộ 5 KẾ TIẾP, sau khi Bộ 5 đang chạy kết): đọc sổ kỳ trước, chép lại. HẾT HIỆU LỰC khi: hết Bộ 5 kế · thủng điểm dừng · có đáy/đỉnh MỚI đúng tầng sau `tinh_luc` → tính lại SỐ (hướng có thể giữ).

### Bước 4 — Dừng ở đâu

1. B3: lần chạm sau giá ≤ Đáy 1 + ~0,5% (hoặc thấp hơn) mà RSI KHÔNG thấp hơn = dừng (dốc thoải). Hồi giữa hai đáy chưa ĐÓNG trên M99 khung lớn kế tiếp thì vẫn so Đáy 1 cũ. RSI so ở đúng khung DH của tầng. Không chờ nến xanh.
2. Điểm dừng phải là của CHÍNH NẾN ĐANG XÂY (thang mục 1.4). Cực trị khung nhỏ ở nến #1–2 = mở nhịp, chưa phải dừng — nến # đếm theo Bộ 5 của chính NH(K), không đếm theo nến khác.
3. Chốt ĐÁY CHÍNH = điểm dừng + trong cửa sổ + cuối/đầu nến lớn. Không đếm cứng Đáy 2/3/4.
4. Tầng trên chưa dừng → tầng dưới vẫn mua ĂN HỒI (B4). Chuỗi điểm dừng leo khung (5m → 15m → 1h → 2h) tới đúng khung thang của nến lớn = nến lớn đã dừng.
5. ĐỈNH 1: RSI cực trị cao ở khung X khi giá TRÊN M99 khung X → nến NH(X) đã có đỉnh.
6. Có ĐÁY hoặc ĐỈNH MỚI → kỳ kế BẮT BUỘC tính lại vùng, giờ, điểm dừng, đích. Không chép số cũ.
7. THANG TỪ ĐÁY LÊN: 1h qua M99 1h → 2h qua M99 2h → Ngày qua M7 Ngày → 12h qua M25 12h → 4h qua M99 4h → 3D qua M7 3D → Tuần qua M7 Tuần. Từ đỉnh xuống đối xứng. Đóng qua M99 khung lớn hơn = dốc lan lên; chỉ râu qua rồi đóng lại = đỉnh dốc nhỏ.

### Bước 5 — Mua → `vung_mua_btc`, `lenh_cho`, `mua_ngay`

1. CHƯA CÓ ĐÁY (RSI khung DH lớn nhất còn làm cực trị mới thấp hơn) → không vùng mua đáy, không lệnh chờ, không mua ngay. Chỉ ghi giá + giờ đáy dự kiến.
2. MUA CHÍNH = điểm dừng + trong cửa sổ + cuối/đầu nến lớn. Vùng = giá lúc RSI cực trị → mức 75% bảng Đáy của đúng khung (8h trở lên đặt phần thấp) + cụm M trùng. Lệnh chờ ghi `gio_tu`/`gio_den` = cửa sổ đáy, không lấy giờ lập.
3. ĐÁY 1 (điểm dừng ngoài cửa sổ, hoặc chạm trước cửa sổ) → chỉ ăn hồi, đích = đáy + ½ phần xả. Ưu tiên giờ gần cuối/đầu các nến, không ép cứng (không chặn theo giờ).
4. KHÔNG MUA ở Đỉnh 1. Đỉnh nến nhỏ không cấm mãi: nến lớn hơn còn lên thì mua lại ở quãng nghỉ.
5. MUA THEO XU HƯỚNG — đủ 4: hướng thuận · còn tới đích đúng cỡ ≥ 0,6% VÀ ≥ khoảng tới điểm dừng (~1,5%) · chưa quá ½ quãng đáy → đích · RSI khung nhỏ không đang cực trị trên M99.
6. Quá ½ quãng → chờ QUÃNG NGHỈ cỡ 1h (chỉ cỡ 1h), đủ 4: chạm cụm M25 1h ≈ M7 4h · lùi 38–62% đoạn chân → đỉnh nhỏ · RSI 15m ≥ 40, RSI 1h trên ~50 · còn ≥ 0,6% tới đỉnh cũ. RSI 15m < 40 hoặc thủng chân dốc = dốc gãy → chờ đáy mới.
7. SAU ĐỈNH ĐỔI CÁCH MUA: vùng mua / lệnh chờ tính trước đỉnh hết hiệu lực. Tính lại theo nến của đỉnh đó: giá = râu rũ / nhịp ngược sau đo từ đỉnh + cụm M · giờ = cuối nến 4, cửa sổ, biên · điểm dừng mới theo B3. Vùng mới cao hay thấp hơn đều được, miễn tính từ đỉnh. Sổ hướng nhịp kế XUỐNG → vùng mua ở đích nhịp xuống, không ở mép trên. Điểm dừng của lệnh nằm dưới đích rũ.
8. Lệnh chờ đặt đúng mức chạm, không giữa đường; ghi đủ `khung_dh` (bot dùng làm khung nhỏ của đồng, Bước 5.12). Mức đã nêu trong trục/lộ trình mà đủ điều kiện thì phải có lệnh chờ.
9. MUA NGAY: kỳ trước sai, giá đang lên (có đáy, cắt lên M7), còn ≥ 0,6% tới mục tiêu tính từ ĐÁY THẬT.
10. LỌC PHÍ 0,6% (không phải cổng): mọi vùng mua / lệnh chờ / mua ngay phải còn ≥ 0,6% tới mục tiêu đúng nến, đã cắt theo trần M99 gần nhất.
11. Nén 15m/30m biên < 1%: không mua giữa biên; chỉ mua khi rũ thủng biên dưới mà RSI 1m/3m không thấp hơn đáy trước.
12. VỐN [Ba chốt ngày 01/12]: mỗi lần mua dùng HẾT VỐN, không chia (`von` luôn "HET"). Đồng đang giữ lệnh thì không mua thêm. CẶP: lệnh mua theo các đồng coin — `cap` luôn gồm ETH và DOGE; BÁN theo tín hiệu BTC. Cảnh báo "lệch BTC" của kế hoạch DÀI chỉ là thông tin, không bỏ đồng.
   - GIỜ VÀO LỆNH THEO KHUNG NHỎ CỦA TỪNG ĐỒNG [Ba chốt ngày 01/12, thay "khớp thẳng" 23/11]: khung lớn lấy BTC (kế hoạch: vùng mua, giờ, điểm dừng, `khung_dh`). BTC trong vùng + trong giờ → bot xét RSI14 nến ĐÃ ĐÓNG của CHÍNH ETH / DOGE ở khung `khung_dh` (1m–30m; lớn hơn 30m dùng 30m; thiếu dùng 15m): dưới 40 = có tín hiệu. Đồng nào có trước mua đồng đó, hết vốn; cùng phút → đồng RSI thấp hơn. Hết giờ / thủng điểm dừng (BTC đóng 1m ≤ điểm dừng) mà chưa đồng nào có → không mua; BTC xuống dưới mép dưới vùng mà còn trên điểm dừng → vẫn chờ [Ba chọn A ngày 02/12]. Kế hoạch kỳ sau ghi lại CÙNG id → bot lấy vùng / điểm dừng / `khung_dh` / giờ mới; BỎ id → bot đóng cửa chờ. Kế hoạch KHÔNG tự đổi gì vì luật này (vẫn đặt vùng + giờ + `khung_dh` theo BTC).
13. VÙNG MUA → ĐIỂM DỪNG [Ba chốt ngày 01/12]: bot cắt khi ETH/DOGE lỗ −1,5% gồm phí (≈ −1,3% giá), mà lúc rơi ETH/DOGE rơi mạnh hơn BTC (~1,3 lần, BANG_SO mục 6). Nên từ MÉP TRÊN vùng mua / lệnh chờ xuống `diem_dung_btc` không quá **1,0% BTC**. Xa hơn thì hạ vùng xuống gần đáy dự kiến — không nới cắt lỗ, không bỏ vùng. (β hồi quy trong `quy_doi` kế hoạch DÀI đo lúc bình thường, ~1,0 — KHÔNG dùng cho luật này.)

### Bước 6 — Bán → `lenh_cho_ban`, `muc_tieu_hoi_pct`, `kieu_hoi`

1. Bán theo ĐÚNG CỠ: mua ở điểm dừng cỡ nào thì bán theo cỡ đó (bảng Bước 7).
2. VÙNG BÁN: K = khung lớn nhất có RSI cao nhất khi giá trên M99 → giá lúc cực trị + trung vị → mức 75% bảng ĐỈNH của K. Không cao hơn TRẦN = M99 của khung DH lớn hơn ĐẦU TIÊN mà giá còn DƯỚI (đi lên từng khung từ khung kế tiếp của K; khung nào giá đã đóng trên M99 thì bỏ qua). Râu qua trần rồi đóng lại dưới = ĐỈNH, bán ngay.
3. % chốt GIÁ (râu hồi đúng nến + cụm M + trần M99) · 1/3 thời gian chốt GIỜ (hết 1/3 thời gian thì phần lên chính đã xong).
4. BÁN HẾT MỘT LẦN ở đó. RSI cực trị > 80: không bán ở Đỉnh 1, đặt lệnh chờ bán hết ở vùng bán.
5. Hết 1/3 thời gian mà mới đi < 40% quãng = hồi yếu → bán sớm hoặc hạ đích xuống cỡ nhỏ hơn.
6. LỆNH ĐANG GIỮ: mỗi kỳ tính lại cách bán theo cỡ. Nâng đích chỉ khi giá ĐÓNG qua trần M99.
7. Bán hồi (lệnh `giua_quang`, bot tự làm): chưa chạm M99 5m thì không bán; chạm rồi RSI 1m giảm 8 điểm từ đỉnh hoặc ≥ 85 thì bán.

### Bước 7 — Ăn hồi hay ăn dài

| Điểm dừng ở | Nến đã dừng | Ăn được |
|---|---|---|
| RSI 5m | Bộ 5 2h | hồi ~1%, vài giờ |
| RSI 15m / 30m | 4h / 8h | hồi 2–4%, ~1 ngày |
| RSI 1h | 12h | hồi ~3%, ~2 ngày |
| RSI 2h | Ngày | râu hồi ~5%, 2–3 ngày |
| RSI 4h trở lên | 3D / Tuần / Tháng | ăn dài (thân nến lớn) |

1. Nến lớn chưa dừng → chỉ ăn hồi đúng cỡ nến nhỏ, không ôm lệnh.
2. ĂN DÀI chỉ khi chuỗi điểm dừng đã leo tới khung thang của nến lớn. Giữ qua Đỉnh 1 nhỏ. Mua thêm ở đáy nghỉ cao dần khi còn tới đích nến lớn ≥ mức lỗ. Bán hết khi đỉnh tới đúng khung thang của nến lớn + Đỉnh 2. Đoạn cuối nhích chậm là bình thường, không bán hoảng.
3. HỒI THÀNH LÊN THẬT: giá vượt đích % của cỡ + RSI cực trị dịch lên khung lớn hơn → tính lại cỡ, đích, thời gian theo khung lớn. Phải qua các bậc M của thang từ đáy lên.
4. Đi ngang: chỉ ăn biên – biên.

### Bước 8 — Sửa sai, cắt lỗ, vốn

1. Mỗi giờ thấy sai thì sửa ngay: giá ở ĐẦU nhịp xuống của một nến xác định → bán khẩn cấp; giá đang lên → mua ngay.
2. Cắt lỗ trần −1,5% đã gồm phí (≈ −1,3% giá). Điểm dừng dưới mức 90% đúng nến.
3. BTC THỦNG ĐIỂM DỪNG kế hoạch của lệnh đang giữ → BÁN NGAY, lấy BTC làm chính [Ba chốt ngày 01/12]. Trần −1,5% vẫn giữ, cái nào tới trước thì bán. Thủng = gọi nhầm nến → làm lại Bước 1 với nến lớn hơn.
4. Chỉ mua theo kế hoạch (D7_KH). 4 lối mua tự động D7 / D7_DAYDUNG / D7_HOI / DAY_CHUAN luôn = false.
5. Chống lỳ: 2 kỳ liền sai vì giá đi ngược → không giữ chiều cũ (trừ đáy/đỉnh nến lớn đã đóng), hạ tự tin.

### Bước 9 — Chấm (2B, 2C) → `rut_kinh_nghiem_12h`

1. Chấm LỆNH THẬT trước, giá sau. Sai thì ghi SAI Ở BƯỚC MẤY của sổ này + mã lỗi, sửa ngay kỳ này.
2. Rút kinh nghiệm 12 giờ: đúng → phát huy; sai ≥ 2 lần → tự sửa theo hướng SIẾT cách tính.
3. Luật tạm chỉ SIẾT cách tính, không nới vùng mua, KHÔNG thêm luật chặn, KHÔNG ghi cứng % hay giờ của một nến cố định (% và giờ luôn của nến đang xây, Bước 2.1). Sai thì tìm đúng gốc mà sửa — gốc thường là bỏ thứ tự từ trên xuống.

## 3. KIỂM TRƯỚC KHI GHI (8 câu, sai câu nào thì làm lại bước đó)

1. Điểm xuất phát có phải đỉnh/đáy còn hiệu lực của khung LỚN NHẤT không? (Bước 1)
2. Đã nói nến trước đóng thế nào và đầu nến tìm đỉnh hay đáy trước chưa? Đỉnh/đáy nối đầu nến là của Bộ 5 nến nào (đúng bảng 1.3), nến 1–4 là thân của nến L nào? (Bước 1.3)
3. Mỗi Bộ 5 đã ghi dạng + xây nến nào, đủ khung chưa? Bộ 5 % cao có bị gọi là "rũ ngang" không? (Bước 2)
4. % đích có phải % của chính nến đang xây, không quy đổi từ khung khác? (Bước 3)
5. Điểm dừng có phải của chính nến đang xây, đúng khung thang? (Bước 4)
6. Có đáy/đỉnh mới sau `tinh_luc` không? Nếu có, đã tính lại số chưa? (Bước 4)
7. Có vùng mua nào đặt ở Đỉnh 1, ở mép trên khi nhịp kế là xuống, khi chưa có đáy, cách điểm dừng quá 1,0% BTC, hoặc giờ / giá / điểm dừng không cùng một nến (`mot_nen`) không? (Bước 2.1, 5)
8. Đã ghi cách bán theo đúng cỡ cho từng lệnh đang giữ chưa? (Bước 6)

## 4. CHỜ BOT (luật đã chốt, bot chưa làm)

- Hiện không còn việc nào. Bước 8.3, Bước 5.12 (không mua thêm, giờ vào lệnh theo RSI khung nhỏ từng đồng) bot đã chạy thật (ngày 01–02/12).
