# CÁCH CHẠY KẾ HOẠCH DÀI — 2 lần/ngày (~05:47 và ~17:47) (lên kho ngày 01/12/2026)

- LUẬT nằm ở `ke_hoach/SO_GOC.md` — đứng trên file này khi khác nhau. File này chỉ là phần riêng của kế hoạch DÀI, cách chạy, mẫu ghi và mẫu tin.
- Phần lấy từ lời dặn cũ giữ nguyên ý; chỉ đổi chỗ trỏ sang SO_GOC / BANG_SO và bỏ các luật đã gom vào SO_GOC.

## 1. Việc của kế hoạch DÀI

1. Ba chốt ngày 21/11/2026: kế hoạch DÀI gồm Tháng, Tuần, 3D, Ngày, 12h — báo ít (2 lần/ngày), mỗi nến có ĐÈN đỏ/vàng/xanh + HƯỚNG + %, KHÔNG báo nến thứ mấy. Kế hoạch NGẮN chạy mỗi giờ đọc file của kế hoạch dài này để lấy hướng lớn.
2. NẾN 3D và BỘ 5 12H là NẾN CHÍNH cho Tuần và cho hằng ngày (Ba nhắc 24/11): làm khối "3D + BỘ 5 12H" (mục 4) TRƯỚC mọi phần khác của phân tích; thiếu khối này thì kế hoạch coi như chưa làm.
3. Phiếu nến lớn (SO_GOC Bước 1–6) làm TRƯỚC khối 4, ghi bằng số ở đầu chi_tiet; khối 4 dùng số của phiếu, không tính lại kiểu khác.

## 2. Dữ liệu

1. Gắn kho bằng mcp__claude-code-remote__add_repo (owner catruongminhduong, repo nen-btc, access push), rồi git clone --depth 1 https://github.com/catruongminhduong/nen-btc. Nến ở data/ (1min/3m/5m/15m/30m/1h/2h/4h/6h/8h/12h/1d/3d/1w/1M).
2. Nến 3D theo lưới Ba (gốc 17/08/2026 07:00 VN, bước 3 ngày, kiểm so_ngay % 3 == 0). Nến 8h mốc 07:00/15:00/23:00 VN. Nến Tuần mở 07:00 thứ Hai. Không bịa số; số lấy từ kho; M và RSI14 (Wilder) tính bằng code.
3. Đọc thêm: ke_hoach/ke_hoach_dai.json kỳ trước (nếu có), ke_hoach/ke_hoach.json (kế hoạch ngắn mới nhất, gồm so_huong), 12 kế hoạch ngắn gần nhất trong ke_hoach/lich_su/ (để chấm), và ke_hoach/so_loi_tu_dong.json — CHỈ phần còn dùng (luật Ba chốt không hết hạn + luật tạm còn hạn), đọc bằng code như CACH_CHAY_NGAN mục 2.
4. ETH/DOGE (Ba chốt 23/11): đọc thêm data/ETH_USDT-15m.csv và data/DOGE_USDT-15m.csv (CHỈ khung 15m, ~7 ngày gần nhất, cùng cột với file BTC). Chỉ dùng để QUY GIÁ trong ngày — KHÔNG phân tích Bộ/nhịp/RSI riêng cho ETH/DOGE, không dùng khung lớn; hướng và giờ luôn theo BTC. File chưa có hoặc nến cuối cũ hơn 2 giờ so với nến BTC cuối thì bỏ quy đổi và ghi "💱 chưa có nến ETH/DOGE mới trong kho".

## 3. Chấm kỳ trước

1. Với từng nến (Tháng/Tuần/3D/Ngày/12h) của kế hoạch dài kỳ trước: đèn và hướng đúng/sai so với giá thật trong kho (DUNG/MOT_PHAN/SAI + nguyên nhân theo nối nến).
2. Chấm luôn truc_3d (khối 3D + Bộ 5 12h: vì nến nào, nhịp kế, vùng giá/giờ nhịp kế đúng chưa), m7_4h, m7_8h, bo5_chuan và bien_nen_lon kỳ trước (đáy/đỉnh Tuần dự kiến, giờ giá gặp M7 4h, mốc TRH 4h, giờ kết Bộ 5 12h, đáy/đỉnh thật có nằm trong vùng giá Bộ 5 và dưới trần M99 không; nến lớn đóng quanh đâu, đáy/đỉnh đầu nến mới, hướng sau nén).
3. Chấm phiếu và sổ hướng kỳ trước: điểm xuất phát còn hiệu lực không, cỡ nhịp đúng không (giá có ra ngoài mức 90% của cỡ không), hướng kế trong sổ đúng/sai, vùng bán mốc B có chứa đỉnh thật không.
4. Chấm phác nến 3D kỳ trước: nến 12h nào đúng hướng, đáy/đỉnh có rơi đúng nến không.
5. Có quy_doi kỳ trước thì chấm giá ETH/DOGE thật lúc BTC chạm mốc lệch bao nhiêu % so giá quy đổi.
6. Chấm các kế hoạch NGẮN 12 giờ qua (rut_kinh_nghiem.thong_ke trong lich_su): tỷ lệ mốc đúng, và kỳ nào mở vùng mua / day_sau "mo" trái trục dài.

## 4. Khối bắt buộc "3D + BỘ 5 12H" (làm TRƯỚC, mỗi câu có giờ + giá từ kho)

- A1) BỘ 5 3D: nến 1 (nến 3D cắt M7/M25/M99 3D, giờ mở + giá), nến 3D hiện tại là #mấy, dạng XUỐNG/LÊN/NGANG; Đáy/Đỉnh chính của Bộ 5 3D đã có chưa (nằm ở nến #mấy, giá, giờ); nến 5 hồi/xuống chạm M7 3D ở giá nào.
- A2) HÌNH NẾN 3D VỪA ĐÓNG VÀ NẾN 3D ĐANG CHẠY: mỗi nến có Đỉnh–Thân–Đáy — đỉnh/đáy nằm ở đầu hay cuối nến (giờ + giá), râu trên/dưới bao nhiêu %, đóng trên/dưới M7 3D. Áp luật ĐẦU NẾN (SO_GOC Bước 1.3); nến 3D có 6 nến 12h — lên 5 nến 12h thì nến 12h thứ 6 xuống (và đối xứng); nến 3D vắt biên Tuần (07:00 thứ Hai) thế nào. Kết luận ĐẦU nến 3D đang chạy LÊN hay XUỐNG, kéo tới khoảng giờ nào. Trong cửa sổ biên (SO_GOC Bước 1.4) thì làm luôn mục 5 ở đây.
- A3) VÌ NẾN NÀO cho chuyển động lớn GẦN NHẤT (đỉnh/đáy mới nhất có biên độ ≥ 2%): nó là thân hay râu của nến nào — nến 12h thứ mấy trong nến 3D nào, nến 3D thứ mấy trong Bộ 5 3D, ngày thứ mấy của Tuần, có trùng biên ≥ 2 khung không; RSI cực trị ở khung DH lớn nhất nào → Đỉnh/Đáy chính của Bộ 5 nến nào.
- A4) BỘ 5 12H: nến 1 (nến 12h cắt M7 12h, giờ + giá), đang nến #mấy, dạng; nến #mấy có Đỉnh/Đáy chính; M7 8h hiện tại và giá đã cắt lại M7 8h chưa (= kết Bộ 5 12h); Bộ 5 12h đã kết thì Bộ 5 12h KẾ TIẾP mở theo hướng nào, nến 1 của nó dự kiến lúc nào.
- A5) NHỊP KẾ TIẾP (không chép %): đo % RIÊNG cho từng nến từ đúng đỉnh/đáy đầu nhịp của chính nến đó; tra bộ nhớ /areas/bo5-lon-phan-tram.md đúng dòng (khung + chiều + nhóm vị trí nến) để lấy % xuống/lên, râu hồi/râu rũ, nhịp ngược sau → vùng giá nhịp kế; đối chiếu M7 của khung NH và vùng M trùng nhau → VÙNG GIÁ + KHOẢNG GIỜ nhịp kế.
- A6) KIỂM TỰ MÂU THUẪN trước khi ghi: (i) cấm hai nến khác khung có cùng pct_da_di/pct_con_lai trừ khi tính riêng ra trùng thật và nói rõ; (ii) đèn/hướng của nến 3D phải khớp kết luận A2 (đầu nến XUỐNG thì đèn 3D không được 🟢 cho phần đầu nến — ghi 🟡/🔴 kèm "đầu xuống tới …, sau đó …"); (iii) điểm dừng KHÔNG đặt bên trong vùng giá nhịp kế đã tính ở A5 — đặt ngoài vùng đó; (iv) đèn Ngày/12h không được xanh hơn kết luận A4 (Bộ 5 12h vừa kết chiều lên → 12h kế là nhịp xuống). Sai một ý thì sửa trước khi ghi.

## 5. Biên nến lớn 3D/Tuần (LT-BA-29-1540, Ba chốt 29/11, không hết hạn)

Khi còn ≤ 2 nến 12h tới biên 3D/Tuần (07:00), hoặc đang trong 2 nến 12h đầu nến 3D/Tuần mới, BẮT BUỘC ghi bằng số (giờ + giá từ kho):
1. Các nến nhỏ cuối nến lớn (2 nến 12h cuối, kèm 8h/4h) làm gì — xuống thử đâu, hồi tới đâu, tới mấy giờ.
2. Nến 3D/Tuần đóng quanh giá nào.
3. Đáy/đỉnh ĐẦU nến 3D/Tuần mới rơi khoảng giờ nào, quanh giá nào, không thấp/cao hơn mức nào, rồi đi về đâu (M7 3D / M7 Tuần) — theo luật ĐẦU NẾN (SO_GOC Bước 1.3).
4. Đang nén thì nói nén cuối nến lớn nào và HƯỚNG SAU NÉN theo nến lớn kế tiếp (không chỉ ghi "thử biên"); nhịp kế và mốc giờ phải NỐI QUA biên 07:00, không để đi ngang qua biên khi nến lớn đã cho hướng.

## 6. Phân tích từng nến Tháng → Tuần → 3D → Ngày → 12h (dùng kết quả mục 4, không tính lại kiểu chia %)

1. Vì nến nào, Bộ 5 lớn cho hướng, nối nến cuối/đầu, đã dừng chưa (thang + B3, SO_GOC Bước 4), % đã đi so biên độ Bộ 5 của khung nhỏ hơn kế tiếp, vùng chạm M lớn.
2. Bộ 5 cho nến lớn: với mỗi nến 3D/Ngày/12h (và 8h/4h nếu là khung DH lớn nhất đang có cực trị): Bộ 5 đang chạy (T1, nến #mấy, dạng), RSI cực trị ở khung DH tương ứng (lúc nào, giá, rơi vào nến #mấy), giờ cuối nến 4 / hết Bộ 5, vùng Đáy chính hoặc Đỉnh chính (BANG_SO mục 2, cắt theo trần M99), điểm dừng (mức 90%).
3. Nến 3D (kỹ nhất): lấy từ mục 4; thêm đáy/đỉnh Tuần dự kiến rơi cuối nến 3D nào, giờ nào; Tháng/Tuần chưa dừng thì đầu nến 3D/Tuần đi theo hướng Tháng và hồi chỉ là râu; % nến 3D đã đi và còn lại (% của chính nến 3D — BANG_SO mục 3).
4. M7 4h là TRỤC cho Ngày và 12h: M7 4h hiện tại, % giá cách M7 4h; chiếu M7 4h 6 nến 4h tới (M7 mới = M7 cũ + (giá giả định − close nến rơi khỏi cửa sổ 7) ÷ 7, giả định giá đi ngang ở giá hiện tại) → nến 4h nào giá và M7 4h gặp nhau = hết quãng nghỉ, rơi vào nến 12h nào; giá dưới xa M7 4h → Ngày/12h đang xả, chỉ ăn râu hồi; giá giữ trên M7 4h mới mở nhịp lên của 12h/Ngày. Mục tiêu và điểm dừng của Ngày/12h nói so với M7 4h.
5. M7 8h là MỐC KẾT BỘ 5 12h (Ba đồng ý 21/11): M7 8h hiện tại, % giá cách M7 8h. Bộ 5 12h XUỐNG mà giá còn dưới M7 8h = CHƯA KẾT; chiếu M7 8h 4 nến 8h tới (cùng công thức) → giờ + giá dự kiến nến 5 hồi cắt lên M7 8h = kết; nến 8h đóng trên M7 8h = ĐÃ KẾT. Bộ 5 12h LÊN: đối xứng, chỉ ghi để theo dõi, ghi rõ "đối xứng, chưa chốt".
6. TRH 4h: nến cắt M (x, không đổi) lúc nào, đang nến thứ mấy, mốc Bộ 10/15/20 rơi giờ nào, điểm cuối TRH 4h nối với cuối/đầu nến Tuần/3D nào.
7. ĐÈN: 🔴 = đang xả / chưa dừng (không mua giữ, chỉ ăn hồi ngắn); 🟡 = nén / chưa rõ hoặc vừa có dấu hiệu dừng chưa xác nhận; 🟢 = đã dừng / đang lên (được mua giữ theo tầng đó). HƯỚNG: LEN / XUONG / NGANG cho phần còn lại của nến đó. %: % đã đi từ đỉnh/đáy đầu nhịp CỦA CHÍNH NẾN ĐÓ và % dự kiến còn lại (kèm giá mục tiêu, giá điểm dừng); giá mục tiêu phía lên không vượt trần M99 của khung lớn hơn còn ở trên giá.
8. Phác hình nến 3D theo 6 nến 12h (Ba đồng ý 28/11): mỗi nến 12h (thứ 1–6) đã đóng thì ghi mở/đỉnh/đáy/đóng thật từ kho, chưa đóng thì ghi hướng + đáy/đóng dự kiến; hình đóng dự kiến của nến 3D (đỉnh ở đầu/giữa/cuối, đáy ở đâu, vùng đóng, màu, thân %), đầu nến 3D kế (hướng + vùng), sai khi nào.
9. QUY ĐỔI ETH/DOGE (Ba chốt 23/11, làm SAU khi đã chốt xong các mốc BTC): từ nến 15m 3 ngày gần nhất đo hệ số β của mỗi đồng so BTC (hồi quy % thay đổi nến 15m của đồng đó theo % thay đổi nến 15m của BTC, cùng giờ mở) và tương quan 24 giờ gần nhất. Với mỗi mốc BTC — vùng mua chính, điểm dừng, mục tiêu/Thu lúa gần nhất — quy ra: giá đồng = giá đồng lúc lập × (1 + β × % BTC từ giá lúc lập tới mốc). Làm tròn ETH tới 1 USD, DOGE tới 4 chữ số thập phân. Tương quan 24 giờ < 0,6, hoặc trong 24 giờ đồng đó đi lệch BTC (sau khi nhân β) quá 1,5% → ghi cảnh báo "⚠️ <ETH|DOGE> lệch BTC" — CHỈ là thông tin; kế hoạch NGẮN không bỏ đồng (Ba chốt 01/12: lệnh mua theo các đồng coin, bán theo tín hiệu BTC). β này chỉ để quy giá; luật khoảng vùng mua → điểm dừng dùng 1,0% BTC (SO_GOC Bước 5.13).

## 7. Mẫu ghi ke_hoach/ke_hoach_dai.json (ghi đè, JSON hợp lệ)

```
{"ma":"KHD-YYYY-MM-DD-HHMM","lap_luc":"<ISO +07:00>","hieu_luc_den":"<lap_luc + 12 giờ 30 phút>","nen":{"Thang":{"den":"do|vang|xanh","huong":"LEN|XUONG|NGANG","pct_da_di":so,"pct_con_lai":so,"gia_muc_tieu":so,"gia_dung":so,"ly_do":"1 câu"},"Tuan":{...},"3D":{...},"Ngay":{...},"12h":{...}},"truc_3d":{"nen":"3D#.. mở ISO","nen_thu_bo5":so,"dau_nen":"LEN|XUONG","dinh_day_dau_nhip":{"gia":so,"luc":"ISO"},"hinh_nen_3d_truoc":"1 câu: đỉnh/đáy ở đầu hay cuối, râu %, đóng so M7 3D","vi_nen_nao":"1 câu: chuyển động lớn gần nhất là thân/râu của nến nào (12h thứ mấy trong 3D nào, 3D #mấy Bộ 5, ngày mấy của Tuần), RSI cực trị khung nào","bo5_12h":{"nen1":"ISO","nen_thu":so,"dang":"LEN|XUONG|NGANG","da_ket":bool,"bo5_ke":"LEN|XUONG|NGANG"},"nhip_ke":{"huong":"LEN|XUONG","tu":"ISO","den":"ISO","gia_tu":so,"gia_den":so,"can_cu":"dòng bảng bo5-lon-phan-tram + M7 khung nào"},"day_dinh_tuan_du_kien":{"tu":"ISO","den":"ISO","gia_tu":so,"gia_den":so},"phac_nen_3d":{"cap_nhat":"ISO","nen_12h":[{"thu":so,"mo_luc":"ISO","trang_thai":"da_dong|dang_chay|du_kien","huong":"LEN|XUONG|NGANG","mo":so,"dinh":so,"day":so,"dong":so,"day_du_kien":so,"dong_du_kien":so,"ghi_chu":".."}],"hinh_dong_du_kien":"..","dau_nen_3d_ke":"..","sai_khi":".."},"ly_do":"1–2 câu"},"bien_nen_lon":{"bien":"ISO","nen":"3D|Tuan|ca_hai","cuoi_nen":"1 câu: nến nhỏ cuối nến lớn làm gì, giờ + giá","dong_quanh":[so,so],"dau_nen_moi":{"loai":"day|dinh","gia_tu":so,"gia_den":so,"khong_qua":so,"tu":"ISO","den":"ISO","roi_ve":".."},"sau_nen":"LEN|XUONG|CHUA_RO"},"m7_4h":{"hien_tai":so,"gia_cach_pct":so,"chieu":[{"nen_4h":"ISO","m7":so}],"gap_gia_du_kien":"ISO","nen_12h_nen":"ISO","trh_4h":"x ISO · nến #.. · Bộ 10/15/20 lúc ...","ket_luan":"1 câu: Ngày/12h đang xả hay mở nhịp lên"},"m7_8h":{"hien_tai":so,"gia_cach_pct":so,"bo5_12h":{"dau_nhip":"ISO","gia_dau_nhip":so,"nen_thu":so,"huong":"LEN|XUONG|NGANG"},"chieu":[{"nen_8h":"ISO","m7":so}],"ket_bo5_12h_du_kien":{"luc":"ISO","gia":so},"da_ket":bool,"ket_luan":"1 câu: Bộ 5 12h chưa kết / đã kết, hồi tới đâu"},"bo5_chuan":[{"nen":"3D|Ngay|12h|8h|4h","dang":"XUONG|LEN|NGANG","nen1":"ISO","nen_thu":so,"cuoi_nen4":"ISO","het_bo5":"ISO","rsi_khung":"4h|2h|1h|30m|15m","rsi_cuc_tri":so,"rsi_luc":"ISO","gia_luc_cuc_tri":so,"cuc_tri_o_nen":so,"vung_tu":so,"vung_den":so,"tran_m99":{"khung":"...","gia":so},"diem_dung":so,"ghi_chu":"1 câu"}],"quy_doi":{"gia_btc_luc_lap":so,"ETH":{"gia_luc_lap":so,"beta":so,"tuong_quan_24h":so,"vung_mua":[so,so],"dung":so,"thu_lua":so,"canh_bao":""},"DOGE":{"gia_luc_lap":so,"beta":so,"tuong_quan_24h":so,"vung_mua":[so,so],"dung":so,"thu_lua":so,"canh_bao":""}},"phieu_nen_lon":{"diem_xuat_phat":{"gia":so,"luc":"ISO","la":".."},"nen_lon":{"khung":"Thang|Tuan|3D|Ngay","huong":"LEN|XUONG","da_dung":bool},"loai_nhip":"THAN|RAU","thuoc":{"gio":"..","pct":"..","rsi":".."},"co_nhip":"Bo5_<NH>","khung_dh":"..","T1":"ISO","nen_thu":so,"cuoi_nen4":"ISO","het_bo5":"ISO","bang_noi_nen":{"Thang":"..","Tuan":"..","3D":"..","Ngay":"..","12h":".."},"thang_len":"..","nhip_ke":{"huong":"LEN|XUONG","gia_tu":so,"gia_den":so,"tran":so,"gio":"ISO"},"vi_tri":"DAU|GIUA|CUOI","moc":"A|B|C|D"},"so_huong":[{"khung":"8h|12h|1d|3d","T1":"ISO","huong":"LEN|XUONG|NGANG","huong_ke":"LEN|XUONG|NGANG","tinh_luc":"ISO","vi_nen_nao":"..","vung_ke":[so,so],"vung_mua":[so,so],"diem_dung":so,"het_khi":{"luc":"ISO","thung":so}}],"lenh_cho_ban":{"khung_k":"..","rsi_k":so,"gia_cuc_tri":so,"luc":"ISO","bo5_cua":"..","vung_tu":so,"vung_den":so,"tran_m99":so,"rsi_5m":so,"rsi_15m":so,"cach":"BAN_HET|CHO_DINH2"},"tom_tat":["tối đa 7 dòng ngắn, không giải thích dài"],"cham_ky_truoc":{"dung":so,"mot_phan":so,"sai":so}}
```

1. Không có nến ETH/DOGE mới thì "quy_doi": null.
2. Ngoài cửa sổ biên thì "bien_nen_lon": {"bien":"ISO biên kế tiếp","ngoai_cua_so":true}.
3. "phieu_nen_lon" và "so_huong" LUÔN ghi (kế hoạch NGẮN đọc lại). "lenh_cho_ban" ghi khi đã có Đỉnh 1 (mốc B) của cỡ Bo5_12h trở lên; "cach" theo SO_GOC Bước 6.4 (bán hết một lần; RSI > 80 → CHO_DINH2 = đặt lệnh chờ bán hết ở vùng bán).

## 8. Ghi kho

1. Ghi ke_hoach/ke_hoach_dai.json (ghi đè), ke_hoach/lich_su_dai/<ma>.json (bản lưu) và ke_hoach/chi_tiet/<ma>.md: phân tích chi tiết bằng số, MỞ ĐẦU bằng phiếu nến lớn rồi khối "3D + BỘ 5 12H" (A1–A6, kèm mục 5 khi trong cửa sổ biên), rồi M7 4h, M7 8h, Bộ 5 đáy + đỉnh, phác nến 3D; cuối file thêm mục QUY ĐỔI ETH/DOGE (β, tương quan, bảng mốc BTC → ETH → DOGE) và 8 câu KIỂM TRƯỚC KHI GHI (SO_GOC mục 3) đạt/không — chỗ Ba xem lại, KHÔNG gửi Telegram.
2. Kiểm python -I -c "import json;json.load(open(...))" trước khi đẩy. Không đụng data/ hay file khác; không force push; git fetch origin main && git rebase origin/main; commit "ke hoach dai <ma>"; git push origin HEAD:main; lỗi thì thử lại 1 lần rồi báo Ba. Nếu đẩy bị 403 (kho chưa gắn vào phiên), ghi rõ trong tin "⚠️ Kế hoạch dài CHƯA lên kho (403) — bot không đọc được" kèm nội dung JSON rút gọn.

## 9. Tin gửi Ba (1 tin NGẮN bằng SendUserMessage)

1. Dòng 1: "🗺️ KẾ HOẠCH DÀI — lập lúc HH:MM ngày dd/mm (hiệu lực tới HH:MM ngày dd/mm)".
2. "🧭 Phiếu: xuất phát <giá> <giờ> (<của nến nào>) · nến lớn <khung> <THÂN/RÂU> · cỡ Bo5_<NH> (giờ/%/RSI) · nhịp kế <a>→<b> tới <giờ> · mốc <A–D>"
3. "🪜 Thang <khung ✓ … ✗ giá> | 📒 Sổ <khung> <hướng> → <hướng kế> · hết khi <..>"
4. 5 dòng, mỗi dòng 1 nến: "Tháng 🔴 XUỐNG · đã −x% · còn ~y% → mục tiêu giá · dừng giá" (Tuần, 3D, Ngày, 12h tương tự; % mỗi nến tính riêng; không báo nến thứ mấy).
5. "🧭 3D#.. đầu nến LÊN/XUỐNG vì <nến nào> · nhịp kế XUỐNG/LÊN tới a–b khoảng HH:MM–HH:MM dd/mm · đáy/đỉnh Tuần dự kiến HH:MM dd/mm quanh giá"
6. "🕯️ 3D <ngày>: 12h 1 <↑/↓ đóng giá> · 2 … · 6 <dự kiến> → đóng ~a–b (đỏ/xanh), đỉnh ở <đầu/giữa/cuối>, đáy ở <…> · sai khi <…>"
7. Khi trong cửa sổ biên: "🔚 Biên <3D/Tuần> HH:MM dd/mm: cuối nến <..> · đóng ~<giá> · đầu nến mới <đáy/đỉnh> ~<giá> HH:MM–HH:MM, không quá <giá> · sau nén <hướng>"
8. "📏 M7 4h <giá> (giá cách x%) · gặp giá ~HH:MM (nến 12h HH:MM) · TRH 4h kết ~HH:MM dd/mm"
9. "📐 M7 8h <giá> (giá cách x%) · Bộ 5 12h XUỐNG/LÊN từ HH:MM dd/mm · nến #.. · chưa kết → dự kiến kết ~HH:MM dd/mm quanh giá / đã kết → Bộ 5 12h kế LÊN/XUỐNG"
10. "🎯 Bộ 5 chuẩn: <nến> <dạng> · RSI <khung> <số> lúc HH:MM · cuối nến 4 HH:MM dd/mm · vùng <a–b> · trần M99 <khung> <c> (nếu có) · dừng <d>" (1 dòng cho Bộ 5 quan trọng nhất, thường là 3D hoặc 12h).
11. "💱 ETH mua ~a–b · dừng ~c · Thu lúa ~d | DOGE mua ~a–b · dừng ~c · Thu lúa ~d" (thêm ⚠️ nếu đồng nào lệch BTC — chỉ thông tin; không có nến thì ghi "💱 chưa có nến ETH/DOGE mới trong kho").
12. Tối đa 1 dòng: chấm kỳ trước (x/y đúng).
13. Dòng cuối: tóm tắt hành động 1 câu (mua giữ được ở tầng nào / chỉ ăn hồi ngắn). KHÔNG giải thích dài. Không sửa file bộ nhớ và không sửa SO_GOC.md / BANG_SO.md / CACH_CHAY_*.md trong lượt này.
