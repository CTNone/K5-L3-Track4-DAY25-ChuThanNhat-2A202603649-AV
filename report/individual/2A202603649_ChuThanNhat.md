# Báo cáo Day 25 — Lập kế hoạch và điều khiển — Nhánh AV

- Họ tên: Chu Thân Nhất
- MSSV: 2A202603649
- Repo: https://github.com/CTNone/K5-L3-Track4-DAY25-ChuThanNhat-2A202603649-AV

Lấy số đo từ `results.json` và `results/*.csv`. Với phép tính tay, ghi công thức và tham số đã dùng. Mọi kết quả là mô phỏng trong AV-SIM. Khi so sánh hay xếp hạng, ghi rõ **metric** (CTE rms, `jerk_max_settled`, `completed`...) và **điều kiện** (tốc độ m/s, trễ s).

## 0. Dự đoán so với kết quả

| TN | Dự đoán (chép từ `results.json`) | Kết quả đo | Đúng / sai | Vì sao |
|---|---|---|---|---|
| C | "Minh doan ca 3 bai do deu tim duoc duong hop le, toi dich va khong va cham vi margin 1 o cong voi fillet ban kinh 3 m du rong cho xe dai 4,6 m; neu fillet khong lot o bai hep thi do cong lon nhat co the vuot 0,40 1/m." | 3/3 bài hợp lệ, tới đích, không va chạm; độ cong lớn nhất 0,334 / 0,593 / 0,333 1/m; một bài vượt 0,40 1/m | Đúng một phần | Đúng ở 3/3 hợp lệ và tới đích; đúng ở cảnh báo độ cong: seed thứ hai có 0,593 1/m > 0,40 1/m nên `curvature_ok = false` dù đường vẫn hợp lệ và xe vẫn bám tới đích. |
| A | "Minh doan o 15 va 23 m/s ca hai luat van hoan thanh moi muc tre; o 30 m/s tre 0,3 s (v*tau = 9 m, gan bang l_d = 15 m) pure pursuit se hong truoc vi diem nhan truoc bi tre pha lam dao dong, con Stanley do sai so tai truc truoc nen ban tay lai tre it hon." | Stanley hỏng trước: tại 23 m/s, trễ 0,2 s (CTE rms 0,341 m, `jerk_max_settled` 478,7 m/s³). Tại 23 m/s, trễ 0,2 s pure pursuit vẫn `ok` với CTE rms 0,023 m. | Sai | Tôi bỏ qua việc pure pursuit có khoảng nhìn trước tỉ lệ tốc độ `l_d = 0,5 v`, nên tỉ số `v·τ / l_d = 2τ` chỉ phụ thuộc trễ: phải đến τ = 0,3 s mới bằng 0,6 và hỏng, đúng cho cả 3 tốc độ. Stanley không có khoảng nhìn trước theo tốc độ, chỉ có sai số tại trục trước (1,4 m) và hệ số `k/(v+k_soft)`, nên hỏng khi quãng trễ tuyệt đối `v·τ` vượt khoảng 4,5 m: 23×0,2 = 4,6 m và 30×0,2 = 6,0 m hỏng ngay ở 0,2 s, trong khi 15 m/s chỉ hỏng ở 0,3 s (4,5 m). |
| B | "Mình đoán ở trễ 0,1 s tune sẽ chọn k_lat khoảng 1,5 và k_soft khoảng 2,0 ... sang trễ 0,2 s và 0,3 s Controller dùng Stanley ở 23 m/s sẽ off_road vì quãng v·τ = 4,6-6,9 m lớn hơn khoảng nhìn trước hiệu dụng, sai số ngang tích lũy và dao động." | `tune` chọn `k_lat = 2,5`, `k_soft = 1,0`; trễ 0,1 s hoàn thành 4/4, CTE rms trung vị 0,250 m. Trễ 0,2 s và 0,3 s: 0/4 hoàn thành, tất cả `off_road`. | Đúng một phần | Sai phần tham số: cả 9 tổ hợp đều hoàn thành 4/4 ở 0,1 s nên chỉ còn so CTE rms, và 2,5/1,0 thắng với 0,2498 m (1,5/2,0 được 0,2658 m). Đúng phần cơ chế: quãng `v·τ` = 4,6 m và 6,9 m ở 23 m/s vượt khoảng nhìn trước hiệu dụng của Stanley nên cả 8 lần chạy ở 0,2/0,3 s đều rời đường. |

## 1. Động học và đỗ xe (TN C)

- Bán kính quay tính tay ở `δ_max = 0,55 rad`, trục cơ sở 2,8 m: `R = L / tan(δ_max) = 2,8 / tan(0,55) = 4,567 m`, tức độ cong `1/R = 0,219 1/m`.
- So với bán kính fillet 3 m của `plan_parking` và giới hạn độ cong 0,40 1/m của bài đỗ: fillet 3 m có độ cong `1/3 = 0,333 1/m`, vượt độ cong tối đa xe quay được (0,219 1/m) nhưng vẫn dưới ngưỡng 0,40 1/m của bài. Vì vậy xe không bám chính xác phần cua gắt nhất (CTE lớn nhất 0,342-0,351 m khi bám ở 1,5 m/s) nhưng vẫn tới đích, không va chạm.

| Seed | Hợp lệ | Độ cong lớn nhất (1/m) | Độ dài (m) | Tới đích |
|---|---|---|---|---|
| 5909040342726983757 | Có | 0,334 | 31,99 | Có |
| 12762846750645195129 | Có | 0,593 | 34,39 | Có |
| 7411944985030776149 | Có | 0,333 | 36,34 | Có |

Nhận xét: cả 3 đường đều hợp lệ, tới đích và không va chạm (`n_ok = 3/3`), dài 31,99-36,34 m, thời gian bám 21,25-24,30 s. Tuy nhiên chỉ 2/3 đường có `curvature_ok = true`; đường của seed 12762846750645195129 đạt 0,593 1/m, vượt ngưỡng 0,40 1/m, cho thấy A* cộng fillet 3 m vẫn có thể tạo đoạn cua gắt hơn giới hạn đặt ra dù đường vẫn chạy được ở tốc độ thấp.

## 2. Trễ actuator (TN A)

Bảng `completed` / CTE rms (m), đường trống, seed tuning đầu tiên.

| Luật | Tốc độ (m/s) | τ = 0 s | τ = 0,1 s | τ = 0,2 s | τ = 0,3 s |
|---|---|---|---|---|---|
| pure pursuit | 15 | ok / 0,015 | ok / 0,015 | ok / 0,015 | off_road / 0,371 |
| pure pursuit | 23 | ok / 0,023 | ok / 0,023 | ok / 0,023 | off_road / 0,443 |
| pure pursuit | 30 | ok / 0,028 | ok / 0,027 | ok / 0,027 | off_road / 0,491 |
| Stanley | 15 | ok / 0,048 | ok / 0,048 | ok / 0,048 | off_road / 0,310 |
| Stanley | 23 | ok / 0,069 | ok / 0,069 | off_road / 0,341 | off_road / 0,312 |
| Stanley | 30 | ok / 0,081 | ok / 0,081 | off_road / 0,354 | off_road / 0,344 |

- Luật hỏng trước: Stanley, tại 23 m/s và trễ 0,2 s (CTE rms 0,341 m, `jerk_max_settled` 478,7 m/s³ so với pure pursuit cùng điều kiện 0,023 m và 1,3 m/s³). Tại 15 m/s Stanley chỉ hỏng ở 0,3 s, và tại 30 m/s Stanley hỏng ngay ở 0,2 s.
- Cơ chế. Quãng xe đi trong thời gian trễ `v·τ`:
  - 15 m/s: 1,5 / 3,0 / 4,5 m ở τ = 0,1 / 0,2 / 0,3 s.
  - 23 m/s: 2,3 / 4,6 / 6,9 m.
  - 30 m/s: 3,0 / 6,0 / 9,0 m.
  Khoảng nhìn trước của pure pursuit `l_d = max(4; 0,5 v)` = 7,5 / 11,5 / 15 m, nên tỉ số `v·τ / l_d = 2τ` không phụ thuộc tốc độ: bằng 0,4 ở τ = 0,2 s (còn chạy được) và 0,6 ở τ = 0,3 s (hỏng ở cả 3 tốc độ). Stanley không dùng `l_d` theo tốc độ; nó chỉ có sai số ngang tại trục trước (1,4 m) và mẫu số `v + k_soft`, nên ngưỡng hỏng là quãng trễ tuyệt đối khoảng 4,5 m: 23×0,2 = 4,6 m và 30×0,2 = 6,0 m hỏng ở 0,2 s, còn 15×0,2 = 3,0 m chưa hỏng. Vì vậy cùng trễ 0,2 s, Stanley hỏng ở tốc độ cao trong khi pure pursuit vẫn ổn.
- Độ mượt: so bằng `jerk_max_settled`, không bằng `jerk_max`, vì mọi lần chạy có trễ đều có `jerk_max` khoảng 36-40 m/s³ do bước nhảy đầu tiên của đường trễ. Khi đã hỏng, `jerk_max_settled` tăng vọt (pure pursuit 161,9-412,1; Stanley 135,2-573,5 m/s³), còn khi còn chạy được thì 0,9-8,6 m/s³.

## 3. Controller cao tốc (TN B)

- Tham số chọn trên seed tuning ở trễ 0,1 s: `k_lat = 2,5`, `k_soft = 1,0`. Lý do (theo `tune.csv`): cả 9 tổ hợp đều hoàn thành 4/4 nên tiêu chí còn lại là CTE rms trung vị; 2,5/1,0 đạt 0,2498 m, tốt hơn 1,5/1,0 (0,2642 m), 1,5/2,0 (0,2658 m) và 0,8/1,0 (0,3055 m). Trong nhóm `k_lat = 2,5`, tăng `k_soft` làm CTE xấu dần: 0,2498 m (1,0) → 0,2506 m (2,0) → 0,2525 m (4,0).
- Seed eval ở trễ 0 (trung vị 4 seed):

| Metric | Đo được | Ngưỡng | Đạt |
|---|---|---|---|
| Hoàn thành | 4/4 | 4/4 | Có |
| CTE rms (m) | 0,251 | ≤ 0,30 | Có |
| `jerk_max_settled` (m/s³) | 6,12 | ≤ 8 | Có |
| Gia tốc ngang lớn nhất (m/s²) | 1,02 | ≤ 3,0 | Có |
| Thời gian hoàn thành (s) | 51,875 | | |

- Ở trễ 0,1 / 0,2 / 0,3 s: 4/4 hoàn thành với CTE rms trung vị 0,250 m ở 0,1 s; sau đó 0/4 hoàn thành ở cả 0,2 s và 0,3 s, tất cả `off_road`, CTE rms trung vị 1,027 m và 0,816 m, `jerk_max_settled` 244,8 và 251,9 m/s³, gia tốc ngang 59,79 và 66,42 m/s². Vì sao: controller dùng Stanley ở `v_set = 23 m/s`, nên đúng cơ chế mục 2 — `v·τ` = 4,6 m ở 0,2 s và 6,9 m ở 0,3 s vượt khoảng nhìn trước hiệu dụng; thêm `k_lat = 2,5` (chọn để tối ưu CTE ở 0,1 s) khuếch đại hiệu chỉnh ngang bị trễ, làm bánh lái bão hòa và xe rời đường. Đây là lý do chọn tham số chỉ có giá trị ở trễ ≤ 0,1 s.
- Lưu ý trung thực: ngưỡng chất lượng dùng trung vị nên đạt, nhưng một seed eval có CTE rms 0,430 m (lớn hơn 0,30 m); trung vị 0,251 m che seed xấu này. Không có va chạm, `min_gap` nhỏ nhất 1,5 m.

## 4. Giới hạn

1. Toàn bộ kết quả là mô phỏng AV-SIM 20 Hz với mô hình xe đạp, giao thông kịch bản không phản ứng và nhiễu cảm biến cố định; không suy ra được cho xe thật hay cho điều kiện giao thông khác.
2. TN A chỉ quét 3 tốc độ × 4 mức trễ trên đường trống, seed không đổi vì không có giao thông; kết luận "luật nào hỏng trước" chỉ đúng trong lưới này, không nội suy cho trễ 0,15 s hay tốc độ khác. Ngoài ra `jerk_max` toàn run bị nhiễu bởi bước nhảy đầu của đường trễ, nên xếp hạng độ mượt phải dùng `jerk_max_settled`.
3. Controller được chọn trên 4 seed tuning ở đúng trễ 0,1 s rồi báo trên 4 seed eval; chất lượng chỉ đạt ở trễ 0-0,1 s, còn 0,2-0,3 s hỏng 8/8 lần. Trung vị 4 seed đạt ngưỡng nhưng vẫn còn một seed eval có CTE rms 0,430 m, nên không thể nói mọi seed đều đạt.

Thảo luận diffusion planner: planner học từ dữ liệu chỉ tạo quỹ đạo tham chiếu; xe vẫn cần controller bám quỹ đạo đó. TN A cho thấy sai số do trễ phụ thuộc `v·τ` so với khoảng nhìn trước của luật lái, không phụ thuộc planner, nên một planner tốt hơn không làm thay đổi thứ hạng pure pursuit và Stanley ở cùng tốc độ/trễ. Muốn cải thiện phải làm planner xuất tham chiếu có tính đến trễ (giảm tốc hoặc bù trễ) hoặc dùng controller bù trễ; nếu không, kết quả TN A giữ nguyên.

## Ghi nhận hỗ trợ

Tôi dùng trợ lý AI (opencode) để gợi ý cấu trúc hàm trong `solution.py`, rà lại TODO 1-7, kiểm tra kết quả `pytest` và soạn khung báo cáo; mọi số liệu trong báo cáo được đối chiếu lại từ `results.json`, `results/*.csv` và `verify.py`. Ngoài ra dùng tài liệu `README.md`, `RULES.md`, `RUBRIC.md`, `docs/READING.md` của bài.
