# Báo cáo Day 14 — Đỗ Anh Hoàng — 2A202604061

- Mã học viên dùng với `--student`: `2a202604061`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` (lên khoảng 0.2 - 0.4) hoặc tăng `min_points` (lên 5 hoặc 10).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ở cấu hình gốc, tổng số thao tác phải xóa lên tới 22 hộp trong khi chỉ có 6 hộp cần thêm và 10 hộp cần sửa. Ảnh BEV cho thấy xuất hiện nhiều hộp thừa có điểm số thấp hoặc cụm LiDAR thưa thớt ở lề đường/bụi rậm. Do đó, việc tăng ngưỡng tin cậy `score_thr` hoặc lọc bỏ các cụm ít điểm `min_points` sẽ giúp mô hình tự động loại bớt các hộp dương tính giả này, từ đó giảm đáng kể số thao tác xóa tay mà không làm mất các xe thật ở gần.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 22 | 6 | 10 | 17.6 |
| `best_config.json` | 20 | 6 | 10 | 17.0 |

- Tham số đã đổi trong `best_config.json`: Đổi `score_thr`: 0.1 → 0.2, giữ nguyên `min_points`: 0.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
```
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s02f30: cấu hình chọn {'score_thr': '0.2', 'min_points': '0'} → 3.9 (tốt nhất có thể 3.2)
  s03f22: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 12.9 (tốt nhất có thể 8.0)
  s04f18: cấu hình chọn {'score_thr': '0.2', 'min_points': '0'} → 5.1 (tốt nhất có thể 4.8)
```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
  Cấu hình `score_thr=0.2, min_points=0` khá ổn định trên frame s02f30 và s04f18 (chi phí đạt hoặc gần sát mức tối ưu). Tuy nhiên, trên frame s03f22 có nhiều vật thể bị che khuất và phức tạp, nếu chọn cấu hình theo 2 frame còn lại (`score_thr=0.5`) thì chi phí ở frame s03f22 sẽ tăng vọt lên 12.9 do bỏ sót nhiều xe thật (mỗi box sót bị phạt 1.0). Vì vậy, mức `score_thr=0.2, min_points=0` là cấu hình dung hòa tốt nhất: giúp giảm 2 box thừa mà không làm phát sinh thêm box sót nào (giữ nguyên add=6), đạt tổng chi phí thấp nhất 17.0 trên cả 3 frame tập A.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2a202604061/compare/s02f30.jpg)

- `scripts/pp_compare.py` báo giảm 3% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:
  Dự đoán ở mục 1 là đúng về hướng: việc tăng `score_thr` từ 0.1 lên 0.2 đã giúp giảm số box cần xóa từ 22 xuống 20 (tiết kiệm được 0.6 công sửa). Tuy nhiên, dự đoán chưa hoàn toàn chính xác về độ lớn của tham số: việc tăng `score_thr` cao hơn (>= 0.3) hoặc tăng `min_points` (>= 5) lại làm tổng chi phí tăng lên (từ 17.0 lên 18.5 - 21.4). Lý do là vì khi lọc quá chặt, mô hình bắt đầu bỏ sót các xe thật ở xa hoặc ít điểm (số box thêm tăng từ 6 lên 8 - 15). Trong công thức chi phí, mỗi box thêm bị phạt 1.0 (nặng hơn nhiều so với xóa chỉ tốn 0.3), nên việc tăng ngưỡng quá cao bị phản tác dụng.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2a202604061/frames_B.txt --config d14_2a202604061/best_config.json --gt d14_2a202604061/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 255 | 17 | 6 | 96.5 |

- Loại box tốn công sửa nhất ở tập B:
  - Nếu xét theo tổng chi phí đóng góp: Box thừa cần xóa chiếm phần lớn nhất với 255 box (tương ứng 255 × 0.3 = 76.5 điểm chi phí, chiếm 79.3% tổng chi phí). Nguyên nhân do mô hình PointPillars dự đoán tới 390 box trên 12 frame, tạo ra rất nhiều box nhiễu ở hai bên đường, vỉa hè hoặc các cụm điểm thưa thớt mà thực tế chỉ có 152 vật thể thật.
  - Nếu xét theo đơn giá thao tác: Box bị sót cần thêm (Add) tốn công nhất (trọng số 1.0/box so với 0.3 của xóa), với 17 box cần thêm đóng góp 17.0 chi phí. Đây chủ yếu là các đối tượng nhỏ như người đi bộ (Pedestrian), xe máy/xe đạp (Cyclist) hoặc xe bị che khuất mà mô hình pre-trained KITTI bỏ sót.

## 5. Giới hạn

- Cỡ mẫu dùng để tune quá nhỏ: Tập A chỉ gồm 3 frame nên dễ dẫn đến hiện tượng quá khớp (overfitting) với ngữ cảnh cụ thể của 3 frame đó, chưa đại diện đầy đủ cho sự đa dạng của các kịch bản giao thông trong tập B (12 frame).
- Khác biệt miền dữ liệu và nhãn lớp: Mô hình PointPillars được pre-trained trên KITTI (LiDAR 64 tia chỉ quét phía trước, chỉ có 3 lớp Car, Cyclist, Pedestrian), trong khi VF LiDAR quét 360° và có thêm xe cỡ lớn (Truck, Bus). Việc phân loại xe lớn phải dựa vào luật kích thước hình học thô, dễ gán nhầm hoặc cắt cụt các phương tiện dài.
- Chi phí sửa chỉ mang tính lý thuyết: Công thức tính chi phí (0.3·xóa + 1.0·thêm + 0.5·sửa) dựa trên IoU BEV để đánh giá nhanh, chưa phản ánh chính xác 100% thời gian thao tác thực tế của con người trên giao diện CVAT 3D (như việc xoay tìm góc nhìn, căn chỉnh cao độ z và độ nghiêng đáy hộp).
