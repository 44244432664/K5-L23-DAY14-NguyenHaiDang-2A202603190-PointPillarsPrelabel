# Báo cáo Day 14 — Nguyễn Hải Đăng — 2A202603190

> Hoàn thiện ngày 27/11/2026 (GMT+7). Mục 1 giữ nguyên từ commit `4d01d99`. AI hỗ trợ tổng hợp số liệu, kiểm tra và diễn đạt báo cáo; học viên đã xác nhận tự rà các nghi vấn nhãn và xác nhận kết luận đối chiếu ở mục 2–3. Kiểm tra cuối: 49 tests đạt, selftest in `TẤT CẢ OK`, danh sách frame khớp ID/SEED, bản xuất B có 12 frame và không Track.

- Mã học viên dùng với `--student`: `190`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`. Tôi dự đoán tăng ngưỡng này so với mức gốc `0.1` sẽ giảm công sửa bằng cách lọc các box có độ tin cậy thấp (nhiễu).
- Vì sao: Tôi kỳ vọng các box có độ tin cậy thấp chứa nhiều dự đoán thừa; tăng `score_thr` sẽ loại bớt các box này, giúp giảm số box phải xóa thủ công. Đây là giả thuyết trước sweep, chưa phải kết luận rằng mọi box có score thấp đều là nhiễu. Nếu ngưỡng quá cao, các vật thật có score thấp cũng có thể bị loại, làm tăng số box phải thêm. Vì chi phí thêm một box là `1.0`, còn xóa một box chỉ là `0.3`, tôi dự đoán việc tăng ngưỡng chỉ giảm tổng công sửa khi số box thừa được loại đủ lớn so với số vật thật bị bỏ sót.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 53 | 4 | 8 | 23.9 |
| `best_config.json` (`score_thr=0.4`, `min_points=5`) | 20 | 6 | 6 | 15.0 |

- Nguồn: `d14_190/sweep.csv` có 15 cấu hình và `best_config.json` đã tồn tại trước lượt hoàn thiện này. `ref_A.json` có 38 cuboid trên 3 frame; `pred_A.json` có 87 cuboid. Các số là chi phí đối chiếu dự đoán với tham chiếu, không phải log thao tác thực tế.
- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 → 0.4`, `min_points: 0 → 5`; các tham số khác giữ cấu hình gốc, gồm `passes=4`, `voxel_size=0.16`, `range_m=50`.
- Leave-one-out dưới đây được dựng lại từ các cột chi phí từng frame trong `sweep.csv`, theo đúng cách chọn của `scripts/pp_sweep.py`; không phải log terminal được lưu từ lần sweep ban đầu và không chạy lại sweep:

```text
s01f11: cấu hình chọn {'score_thr': '0.4', 'min_points': '5'} → 5.3 (tốt nhất có thể 4.4)
s03f06: cấu hình chọn {'score_thr': '0.5', 'min_points': '5'} → 5.9 (tốt nhất có thể 4.3)
s05f21: cấu hình chọn {'score_thr': '0.4', 'min_points': '5'} → 5.2 (tốt nhất có thể 5.0)
```

- Nhận xét: lựa chọn chưa ổn định hoàn toàn. Hai lượt chọn `0.4/5`, một lượt chọn `0.5/5`; khoảng cách tới oracle lần lượt là 0.9, 1.6 và 0.2. Tổng held-out là 16.4, cao hơn tổng oracle từng frame 13.7. Cấu hình `0.4/5` được dùng cho B vì có chi phí tổng trên A thấp nhất (15.0), nhưng chỉ hơn hai cấu hình đứng kế tiếp 0.3 điểm; đây chưa phải bằng chứng tối ưu trên dữ liệu mới.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và đã tune trên s01f11](../../d14_190/compare/s01f11.jpg)

- Chạy lại `scripts/pp_compare.py` ngày 27/11/2026 xác nhận tổng chi phí giảm từ 23.9 xuống 15.0: `(23.9 - 15.0) / 23.9 × 100 = 37.24%`, tương ứng mức làm tròn **37%** của script. Kết quả khớp ảnh `compare/` đã có từ bước 8.

| Frame A | Chi phí gốc | Chi phí tune |
|---|---:|---:|
| s01f11 | 9.0 | 5.3 |
| s03f06 | 4.3 | 4.5 |
| s05f21 | 10.6 | 5.2 |
| Tổng | 23.9 | 15.0 |

- Đối chiếu đã được học viên xác nhận: kết quả tổng trên A phù hợp với hướng dự đoán tăng `score_thr`, đồng thời có thêm tác động của `min_points=5`. Số xóa giảm 53 → 20, số thêm tăng 4 → 6 và số sửa giảm 8 → 6. Tiết kiệm do bớt xóa là `33 × 0.3 = 9.9`; phải thêm hai hộp nữa làm tăng 2.0, còn bớt hai hộp sửa làm giảm 1.0; chênh lệch ròng là 8.9. Không kết luận mọi score thấp đều là nhiễu: riêng s03f06 có chi phí tăng 4.3 → 4.5. Hình s01f11 vẫn có hộp xanh dương bị sót sau lọc.
- Mục 1 giữ nguyên, không bổ sung quan sát BEV hồi cứu vào dự đoán trước sweep. Phần lý do ban đầu còn mang tính kỳ vọng, chưa nêu rõ một quan sát BEV cụ thể; không thể sửa bằng chứng trước sweep sau khi đã có kết quả.

## 4. Tập B

Số đo cuối được kiểm lại sau khi bấm Save CVAT và xuất lại đủ 12 frame B ngày 27/11/2026. Bản xuất cuối khớp bản tham chiếu trước đó (151 cuboid, không Track). Đã chạy lệnh đo bước 9 với `best_config.json` và `--gt d14_190/ref_B.json`; đối chiếu độc lập bằng hàm `correction_cost` trên `pred_B.json` và bản tham chiếu cuối cho cùng kết quả.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 73 | 10 | 8 | 35.9 |

- `pred_B.json`: 214 cuboid; `ref_B.json`: 151 cuboid trên đủ 12 frame; 141 cặp ghép trong phạm vi 50 m. Có thay đổi về hình học/lớp hoặc số hộp ở mọi frame so với dự đoán; điều này không tự chứng minh chất lượng nhãn.

| Frame B | Hộp tham chiếu | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|
| s02f12 | 17 | 4 | 0 | 1 | 1.7 |
| s02f27 | 9 | 7 | 0 | 0 | 2.1 |
| s02f46 | 6 | 13 | 0 | 0 | 3.9 |
| s03f23 | 13 | 5 | 0 | 1 | 2.0 |
| s03f43 | 8 | 6 | 0 | 1 | 2.3 |
| s03f59 | 9 | 11 | 1 | 1 | 4.8 |
| s04f18 | 22 | 2 | 1 | 0 | 1.6 |
| s04f38 | 12 | 1 | 1 | 0 | 1.3 |
| s04f55 | 9 | 0 | 0 | 1 | 0.5 |
| s05f13 | 21 | 5 | 2 | 2 | 4.5 |
| s05f29 | 15 | 9 | 1 | 0 | 3.7 |
| s05f46 | 10 | 10 | 4 | 1 | 7.5 |
| Tổng | 151 | 73 | 10 | 8 | 35.9 |

- Loại sửa chiếm chi phí quy ước lớn nhất là xóa hộp thừa: `73 × 0.3 = 21.9`, tiếp đến thêm hộp sót 10.0 và sửa hộp ghép 4.0. Một lần thêm vẫn có trọng số cao nhất (1.0). s05f46 có chi phí cao nhất (7.5), gồm 4 hộp cần thêm. Không có telemetry để xác định loại nào tốn nhiều thời gian thực nhất.
- Đã có lượt rà ảnh 7 camera/BEV bằng AI trên cả 3 frame A và 12 frame B. Học viên đã xác nhận tự rà bảy nghi vấn: lớp van/minibus ở s02f12 và s05f46; phạm vi/sót Cyclist ở s03f43; phạm vi/sót Pedestrian ở s04f18 và s04f55; che khuất/occluded ở s05f13 và s05f29. Không có thay đổi hình học giữa bản export B trước và sau xác nhận; xác nhận của học viên không phải kết quả QC độc lập.
- QC chéo: bỏ qua — **không tìm được peer phù hợp để QC chéo**.

## 5. Giới hạn

- Chỉ có 3 frame tune. Leave-one-out thay đổi cấu hình ở một lượt; kết quả giảm 37% chỉ áp dụng cho A và bộ tham chiếu hiện tại.
- Model học KITTI với 3 lớp và LiDAR khác VF; Truck/Bus được suy ra theo kích thước, không phải lớp được model học trực tiếp. Người đi bộ, xe hai bánh, vật xa hoặc bị che vẫn dễ bị sót.
- Chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` là công thức quy ước, không phải số giờ công hay thời gian tiết kiệm được đo.
- Ghép BEV chỉ chấm tâm trong 50 m và yaw theo chu kỳ π; đáy hộp và đầu/đuôi xe vẫn phải được kiểm trên CVAT dù công thức không phản ánh đầy đủ.
- Tham chiếu cá nhân có thể còn sai/sót; chưa QC chéo. Học viên đã xác nhận rà các nghi vấn, nhưng kiểm tra cấu trúc và số đo không chứng nhận độc lập mọi cuboid đạt sai số guideline.
