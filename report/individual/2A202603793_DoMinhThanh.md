# Day 23 · Báo cáo · nhánh AV

- Họ tên: Đỗ Minh Thành
- MSSV: 2A202603793
- Nhánh chính: AV
- Dùng AI thế nào (nếu có): Tôi dùng Claude (Claude Code) để giải thích đề và code cho từng TODO 1–7 cùng bonus ORU. AI cũng chạy các thí nghiệm A–D, chạy verify và viết bản nháp report này từ `results.json` và `results/*.csv`. Bốn dự đoán A–D là do tôi tự viết trước lần chạy đầu tiên. Tôi đã đọc lại từng hàm và từng con số trong report và tự giải thích được.

Mọi số dưới đây lấy từ `src/av/results.json` và `src/av/results/*.csv`. Nếu không ghi khác thì là trung bình 4 seed.

## 1. TODO

Kết quả `python -m pytest -q tests` (dán dòng cuối): `24 passed in 0.23s`

Một TODO bạn thấy khó nhất, và lỗi đầu tiên bạn mắc ở đó (1–3 câu): TODO 3 (`mahalanobis_cost`) là khó nhất vì phải tính đồng thời cho mọi cặp track × detection, với S = H P Hᵀ + R khác nhau cho từng cặp. Lỗi đầu tiên là sai chiều khi broadcast: phần dư ν có shape (N, M, 2) nhưng S⁻¹ lại tính theo từng track, có shape (N, 2, 2), nên phải chèn thêm một trục trước khi nhân. Sau đó còn phải đặt INF_COST cho các cặp có d² > gate 9.21. <!-- TODO(Thành): sửa lại câu này theo trải nghiệm thật của bạn -->

## 2. Bộ lọc · thí nghiệm A

**Dự đoán ban đầu** (chép nguyên văn `predictions.A.text` trong `results.json`): "Tôi đoán cấu hình có sigma_a và r_scale lớn hơn mặc định sẽ giảm NIS nếu bộ lọc đang quá tự tin. HOTA có thể tăng đến một mức tối ưu rồi giảm, vì tăng nhiễu quá nhiều làm phép đo kém phân biệt giữa các xe ở gần nhau."

| | cấu hình | HOTA tuning | HOTA eval | NIS_mean eval |
|---|---|---:|---:|---:|
| mặc định | σa 1 · σR×1 | 0.429 | 0.511 | 2.630 |
| chọn | σa 8 · σR×3 | 0.642 | 0.625 | 0.450 |

- **NIS của cấu hình chọn so với 2:**
  - Cấu hình chọn có NIS_mean 0.450 (eval, normal), thấp hơn hẳn 2, nên bộ lọc đang **thiếu tự tin**: S lớn hơn sai số thật.
  - Cấu hình mặc định có NIS 2.630 > 2, tức là hơi quá tự tin.
  - Dù vậy HOTA lại cao nhất ở cấu hình chọn. Lý do: phép đo trong mô phỏng có nhiễu không Gauss (outlier, xe rẽ), nên S rộng hơn làm gate 9.21 bớt cắt nhầm các cặp đúng, kéo AssA từ 0.376 lên 0.681 trên tuning.
  - Vì vậy "NIS ≈ 2" (lọc đúng thống kê) và "HOTA cao nhất" (liên kết tốt) không trùng nhau ở đây. Khi chọn cấu hình, tôi dựa vào HOTA tuning như luật yêu cầu.
- **Hai ô có cùng tỉ lệ σa / σR:** so σa 1 · σR×1 với σa 2 · σR×2 (tuning). Cả Q ∝ σa² và R ∝ σR² đều tăng 4 lần.
  - Về lý thuyết, nếu Q và R cùng nhân c thì P cũng nhân c và K không đổi, nên ước lượng vị trí giống hệt. Số đo khớp với điều này: RMSE_pos 0.240 so với 0.239.
  - S nhân 4 nên NIS phải giảm, và thực tế giảm từ 2.760 xuống 1.112. Mức giảm chưa đủ 4 lần (lẽ ra khoảng 0.69), vì gate rộng hơn nhận thêm các cặp có phần dư lớn, làm NIS trung bình tăng lên.
  - HOTA thay đổi rất nhiều, từ 0.429 lên 0.583, và IDSW giảm từ 55 xuống 10.75. Nguyên nhân là chi phí Mahalanobis và gate χ² đều chia cho S. Cùng tỉ lệ thì bộ lọc ước lượng như nhau, nhưng tầng liên kết thì khác.
  - Cặp σa 2 · σR×1 so với σa 4 · σR×2 cho cùng kiểu kết quả: HOTA 0.479 → 0.606, NIS 2.696 → 0.951.
- **Dự đoán đúng hay sai:**
  - Ý "tăng σa và r_scale thì NIS giảm khi bộ lọc quá tự tin" là **đúng**: NIS mặc định 2.760 > 2 và giảm dần khi tăng cả hai.
  - Ý "HOTA tăng đến tối ưu rồi giảm" chỉ **đúng một phần**:
    - Ở hàng σR×1, HOTA tăng tới σa 4 (0.543) rồi giảm ở σa 8 (0.531), kèm IDSW tăng từ 39.25 lên 83.75. Ở đây Q quá lớn khiến dự đoán vị trí trôi, và các xe gần nhau bị nhầm.
    - Với σR×3 thì HOTA vẫn tăng tới góc lưới σa 8 (0.642). Tối ưu có thể nằm ngoài lưới, nên tôi chưa thấy đoạn giảm theo hướng đó.

## 3. Liên kết · thí nghiệm B

**Dự đoán ban đầu** (chép nguyên văn `predictions.B.text`): "Tôi đoán Mahalanobis sẽ tốt hơn Euclid khi nhiễu đo đã được chỉnh ở A, vì cổng ghép xét đến độ bất định theo khoảng cách. Hungarian có thể giảm ghép sai so với greedy; ByteTrack có thể giúp giữ ID khi xe bị che hoặc detection có điểm thấp. Lợi ích của ByteTrack có thể rõ hơn ở mật độ dense."

| bậc | HOTA eval normal | IDF1 | IDSW | HOTA eval dense |
|---|---:|---:|---:|---:|
| Euclid 2 m · greedy · 1 tầng | 0.613 | 0.690 | 5.25 | 0.564 |
| Mahalanobis · greedy · 1 tầng | 0.615 | 0.699 | 9.5 | 0.563 |
| Mahalanobis · Hungarian · 1 tầng | 0.620 | 0.704 | 6.0 | 0.561 |
| + ByteTrack 2 tầng (chọn) | 0.625 | 0.709 | 7.0 | 0.596 |
| Euclid 2 m · Hungarian · 2 tầng | 0.629 | 0.703 | 3.75 | 0.585 |

(IDF1 và IDSW là eval normal.)

- **Cặp chỉ khác một thành phần tăng HOTA nhiều nhất:** Mahalanobis · Hungarian · 1 tầng → + ByteTrack 2 tầng. HOTA tuning tăng từ 0.605 lên 0.642 (+0.037), HOTA eval dense tăng từ 0.561 lên 0.596 (+0.035).
  - Cơ chế: tầng 2 ghép các detection có điểm thấp (0.1–0.5) vào những track còn trống sau tầng 1. Đó thường là xe bị che một phần hoặc ở xa.
  - Nhờ vậy track không bị mất phép đo, nên không bị xoá rồi sinh ID mới. Trên tuning, FN giảm từ 1122.25 xuống 983.0, DetRe tăng từ 0.572 lên 0.617, AssA tăng từ 0.650 lên 0.681, IDSW giảm từ 6.5 xuống 4.75.
  - Cặp đứng thứ hai là Euclid → Mahalanobis (cùng greedy, 1 tầng), tuning 0.578 → 0.608 (+0.031). Trên eval normal cặp này chỉ được +0.002.
- **Hungarian so với greedy** (Mahalanobis, 1 tầng): tuning 0.605 so với 0.608 (Hungarian thấp hơn 0.003), eval 0.620 so với 0.615 (cao hơn 0.005). Chênh lệch nằm trong mức dao động giữa các seed.
  - Lý do chênh ít: sau gate χ² 9.21, phần lớn hàng của ma trận chi phí chỉ còn 1 ứng viên hợp lệ. Hiếm khi hai track tranh cùng một detection, nên greedy và Hungarian gần như luôn ra cùng một phép gán.
  - Hungarian chỉ khác greedy khi có xung đột thật, chẳng hạn hai xe đạp đi sát nhau.
- **`dense` có đổi kết luận không:** có, một phần.
  - Ở dense, Mahalanobis không còn hơn Euclid: tuning 0.460 so với 0.458, eval 0.563 so với 0.564.
  - Euclid · Hungarian · 2 tầng thắng ở eval normal (0.629 so với 0.625) nhưng thua ByteTrack-Mahalanobis ở eval dense (0.585 so với 0.596).
  - Kết luận "ByteTrack là thành phần có ích nhất" thì giữ nguyên, và mạnh hơn khi đông xe: ở eval normal ByteTrack chỉ thêm +0.005 so với Mahalanobis · Hungarian, ở dense là +0.035.
  - Dự đoán của tôi về Mahalanobis chỉ đúng trên tuning normal. Ý ByteTrack có ích hơn ở dense là đúng. Ý Hungarian giảm ghép sai thì gần như không thấy.

## 4. Vòng đời · thí nghiệm C

**Dự đoán ban đầu** (chép nguyên văn `predictions.C.text`): "Tôi đoán tăng max_age sẽ giúp giữ ID khi xe bị xe buýt che, nhưng đặt quá cao sẽ giữ track giả lâu hơn. Tăng n_init có thể giảm FP từ bóng ma và biển báo, nhưng quá cao sẽ khiến track thật được xác nhận chậm."

- **Cấu hình chọn so với mặc định (eval):** cấu hình chọn là n_init 1 · max_age 10, mặc định là n_init 3 · max_age 10.

  | | FP | IDSW | HOTA | MOTA |
  |---|---:|---:|---:|---:|
  | mặc định | 22.0 | 7.0 | 0.625 | 0.652 |
  | chọn | 26.0 | 10.5 | 0.657 | 0.682 |

  FP và IDSW đều tăng, nhưng HOTA và MOTA vẫn tăng.
- **Đánh đổi:**
  - **n_init nhỏ thì** track thật được xác nhận ngay từ frame đầu, nên ít FN hơn. Trên tuning, TP tăng từ 1766.25 lên 1875.0 và DetA từ 0.607 lên 0.638. Cái giá là bóng ma hoặc biển báo cũng thành track (FP tuning 3.0 → 22.75), và những track ngắn ngủi gây thêm IDSW (4.75 → 14.0).
  - **n_init lớn thì** ngược lại: n_init 5 · max_age 3 có FP = 0 nhưng HOTA chỉ 0.550.
  - **max_age dài thì** track sống qua quãng bị che lâu hơn, nhưng track "chết" vẫn được predict và dễ ghép nhầm sang xe khác. Với n_init 1, max_age 40 cho FP 56.0, IDSW 33.5 và HOTA 0.640, đều tệ hơn max_age 10.
  - **max_age ngắn (3) thì** track bị xoá sau vài frame mất phép đo và xe sinh ID mới. Với n_init 1, max_age 3 có IDSW 19.5 và HOTA 0.594.
- **Đối chiếu dự đoán:**
  - Ý "max_age quá cao giữ track giả" là đúng.
  - Ý "tăng max_age giúp giữ ID" chỉ đúng khi tăng từ 3 lên 10. Từ 10 lên 40 thì IDSW còn tăng.
  - Ý về n_init (ít FP hơn nhưng xác nhận chậm) là đúng.

## 5. Lỗi còn lại · diagnose và trình xem

Bảng `diagnose` (cấu hình C-chosen, tổng 4 seed tuning, normal):

| seed | id_changes | swap_0gap | gap_2_10 | gap_11plus | bike | car/bus | pair_bikes | after_occlusion |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 823100 | 10 | 8 | 0 | 2 | 8 | 2 | 4 | 0 |
| 235735 | 15 | 5 | 9 | 1 | 12 | 3 | 3 | 0 |
| 511132 | 9 | 4 | 4 | 1 | 9 | 0 | 4 | 0 |
| 905859 | 32 | 17 | 10 | 5 | 30 | 2 | 1 | 0 |
| **tổng** | **66** | **34** | **23** | **9** | **59** | **7** | **12** | **0** |

- **Loại đổi ID nhiều nhất:** `swap_0gap`, 34 trên 66 lần.
  - Đây là đổi ID mà không có quãng mất phép đo: hai track hoán đổi detection ngay trong một frame.
  - Gần như toàn bộ là xe đạp (59 trên 66 lần; riêng xe đạp có 32 lần ở gap 0–1 bước).
  - Lý do: xe đạp nhỏ, đi sát nhau và đổi hướng nhanh. Với σa 8 và σR×3, vùng bất định S của hai xe đạp gần nhau chồng lên nhau, nên cả hai cặp chéo đều lọt gate và chi phí Mahalanobis gần bằng nhau. Chỉ cần nhiễu đo nhỏ là phép gán bị đảo.
  - after_occlusion = 0, tức là không có lần đổi ID nào do xe buýt che.
- **Một ví dụ cụ thể** (từ `results/diagnose_tuning_events.csv`): seed 823100, giây 3.7, xe con (actor 6) đổi ID 5 → 10, gap_steps = 30.
  - Xe mất phép đo 30 bước (1.5 s ở 20 Hz), lâu hơn max_age = 10, nên track 5 bị xoá. Khi xe xuất hiện lại thì sinh track 10.
  - Ví dụ thứ hai thuộc loại hay gặp nhất: seed 823100, giây 9.5, xe đạp actor 18 đổi ID 1 → 9 với gap 1 bước, và pair_bike = True. Hai xe đạp đi cặp tráo ID cho nhau.
  - <!-- TODO(Thành): mở trình xem (seed 823100, giây 3.7 và 9.5) để tự xác nhận và mô tả cảnh -->
- **Tracker cần thêm thông tin gì:**
  - Với swap giữa các xe đạp: cần đặc trưng ngoại hình hoặc re-ID (kích thước hộp, màu, embedding) đưa vào chi phí, để hai xe gần nhau vẫn phân biệt được khi vị trí không đủ. Thêm hướng di chuyển hoặc vận tốc vào chi phí cũng giúp, vì hai xe đi cặp thường có vận tốc khác nhau.
  - Với gap dài: cần bộ nhớ re-ID cho track đã xoá (so ngoại hình khi xe xuất hiện lại), hoặc max_age dài hơn chỉ áp dụng cho track đã được xác nhận lâu.

## 6. Thí nghiệm D (mở)

- **Giả thuyết** (chép `predictions.D.text`): "Tôi đoán bật ORU sẽ cải thiện nối ID sau khi xe vừa thoát che khuất, nhất là với khoảng mất dấu ngắn. Hiệu quả có thể giảm nếu xe đổi hướng trong lúc bị che, vì ORU nội suy chuyển động giữa hai phép đo."
- **Các lần thử trên tuning:** chỉ có 1 lần thử, nhãn `oru` (bật ORU, giữ nguyên cấu hình C-chosen). HOTA tuning normal 0.654, dense 0.546.
  - Tôi chọn nhãn này để chạy `--final` vì nó kiểm tra đúng giả thuyết đã viết và là lần thử duy nhất.
  - Kết quả tuning đã cho thấy ORU không giúp, nhưng tôi vẫn chạy final để báo cáo trung thực, không đổi giả thuyết sau khi thấy số.
- **Thay đổi** (nội dung `configs/my.json`): `{"oru": true}`

| | HOTA tuning normal | HOTA tuning dense | HOTA eval normal | HOTA eval dense | IDSW eval normal |
|---|---:|---:|---:|---:|---:|
| C-chosen | 0.656 | 0.550 | 0.657 | 0.622 | 10.5 |
| của bạn (`oru`) | 0.654 | 0.546 | 0.655 | 0.624 | 10.25 |

- **Kết luận và cơ chế:** ORU **không cải thiện**. HOTA thay đổi −0.002 (tuning normal), −0.004 (tuning dense), −0.002 (eval normal) và +0.002 (eval dense), đều nằm trong mức dao động. IDSW eval chỉ giảm từ 10.5 xuống 10.25.
  - Theo diagnose, ORU gần như không có chỗ để tác động:
    1. ORU chỉ chạy khi một track được ghép lại sau quãng gap ≥ 2 bước. Nhưng 34 trên 66 lần đổi ID là `swap_0gap`, không có gap nào để nội suy.
    2. 9 lần là `gap_11plus`, lâu hơn max_age = 10. Track đã bị xoá trước khi ORU kịp chạy.
    3. ORU sửa trạng thái *sau khi* đã ghép lại. Nó không thay đổi chính quyết định ghép gây ra đổi ID, mà chỉ giúp các frame sau, trong khi lỗi chính là hoán đổi giữa các xe đạp đi cặp.
    4. after_occlusion = 0: kịch bản "xe bị che rồi xuất hiện lại" mà giả thuyết nhắm tới không phải nguồn gây lỗi với cấu hình này.
  - Ngoài ra NIS tăng nhẹ (tuning normal 0.435 → 0.453), RMSE_pos gần như không đổi (0.272 → 0.275). Vận tốc nội suy thẳng không tốt hơn vận tốc cũ khi xe đạp đổi hướng trong quãng mất dấu, đúng với vế thứ hai của giả thuyết.

## 7. Metric

Chỗ MOTA và IDF1/HOTA kể hai câu chuyện khác nhau là thí nghiệm C (tuning, normal): n_init 1 · max_age 3 so với mặc định n_init 3 · max_age 10.

| | MOTA | IDF1 | HOTA | IDSW |
|---|---:|---:|---:|---:|
| n_init 1 · max_age 3 | 0.641 | 0.652 | 0.594 | 19.5 |
| mặc định | 0.640 | 0.754 | 0.642 | 4.75 |

- MOTA của hai cấu hình gần như bằng nhau, nhưng IDF1 kém nhau hơn 0.10 và HOTA kém nhau 0.048.
- Lý do: MOTA = 1 − (FN + FP + IDSW)/GT, và mỗi lần đổi ID chỉ bị trừ 1. Ở đây tăng 14.75 IDSW được bù bởi việc giảm khoảng 29 FN (983.0 → 953.75). Trên tổng GT 2749.25 thì gần như không đổi.
- IDF1 và AssA (trong HOTA) đo xem *bao nhiêu phần quỹ đạo* mang đúng một ID. Khi max_age 3 cắt một xe thành nhiều đoạn ngắn, mỗi đoạn chỉ khớp một phần với ID thật, nên IDF1 giảm mạnh: IDTP 1706.25 → 1487.75, AssA 0.681 → 0.577.
- Nếu chỉ nhìn MOTA, sẽ tưởng hai cấu hình tương đương.

## 8. Bonus (không bắt buộc) · ORU (oru_reupdate)

Đã cài `oru_reupdate` trong `av_lab/solution.py` (test bonus pass). Cách làm:

1. Khi track được ghép lại sau `gap` bước chỉ predict, quay về trạng thái `x_last`, `P_last` đã lưu ngay sau lần update cuối.
2. Chạy lại `gap` bước, mỗi bước gồm `kf_predict` rồi `kf_update` với phép đo ảo `z_i = z_last + (z_new − z_last)·i/gap`, với i = 1..gap. Bước cuối chính là `z_new`.

Nhờ vậy vận tốc sau quãng bị che được tính lại từ hai phép đo thật, thay vì giữ vận tốc cũ đã trôi. Kết quả đo được nằm ở mục 6: trong kịch bản này ORU không cải thiện HOTA hay IDSW, vì phần lớn lỗi đổi ID không có gap (swap giữa các xe đạp) hoặc có gap dài hơn max_age.
