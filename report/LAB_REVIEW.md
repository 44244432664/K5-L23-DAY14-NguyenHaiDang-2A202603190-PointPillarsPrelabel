# Day 14 — Biên bản rà và kiểm tra cuối

## Trạng thái cuối ngày 27/11/2026 (GMT+7)

- Học viên đã trả lời **“Yes, checked and confirmed”** khi được hỏi đã tự kiểm bảy nghi vấn nhãn bên dưới và xác nhận kết luận đối chiếu ở mục 2–3. Đây là xác nhận của học viên; không tạo kết quả peer QC hoặc kết luận kiểm định hình học độc lập.
- Đã bấm **Save** trong job B trên CVAT và đọc lại annotation đã lưu qua API của phiên đăng nhập hiện tại. Xuất đủ 12 frame B bằng cùng phép chuyển `vf_common.cuboid_from_cvat(..., scale_order='lwh')`, chuẩn hóa tên frame và làm tròn bốn chữ số như `vf_cvat.py reference`. Không cần ghi mật khẩu hoặc token ra file nộp.
- Bản export cuối có **151 cuboid, không Track** và khớp hoàn toàn bản `ref_B.json` trước đó. Không có thao tác tự động chỉnh hình học/lớp nhãn trong lượt hoàn thiện.
- Chạy lại `scripts/pp_prelabel.py --data <Data-VF> --frames d14_190/frames_B.txt --config d14_190/best_config.json --gt d14_190/ref_B.json`: GT 151, dự đoán 214, khớp 141, xóa 73, thêm 10, sửa 8, chi phí **35.9**. Không ghi đè `pred_B.json` bằng lần đo này.
- Chạy lại `scripts/pp_compare.py` trên A, lưu ảnh kiểm tra vào `out/final_checks/compare/`: chi phí gốc **23.9**, tune **15.0**, giảm **37%** (37.24% trước làm tròn), từng frame 9.0 → 5.3, 4.3 → 4.5, 10.6 → 5.2. Khớp ảnh compare nộp đã có.
- Chạy `python -m unittest discover -s tests`: **49 tests, OK**.
- Chạy `scripts/pp_selftest.py --data <Data-VF>`: **TẤT CẢ OK**, gồm model/weights, voxelize, rotated IoU và inference s05f40 (35 box).
- Đã kiểm lại lựa chọn frame bằng `select_d14` với ID và SEED từ `.env`: A đủ 3, B đủ 12, danh sách và `seed_tag=393590736f` khớp. Không sửa tay danh sách frame.
- Các JSON đủ frame, lớp hợp lệ, kích thước dương và tọa độ hữu hạn. Tham chiếu khác dự đoán về hình học/lớp hoặc số hộp trên mọi frame. Cấu hình trong `pred_B.json` khớp `best_config.json`; 15 dòng sweep nhất quán về công thức chi phí và cấu hình tốt nhất.
- Mục 1 giữ nguyên nội dung commit `4d01d99`. Ba dòng leave-one-out vẫn ghi rõ là dựng lại từ `sweep.csv`, không giả nhận là log terminal gốc. Hạn chế thiếu quan sát BEV cụ thể trong dự đoán ban đầu được giữ trung thực trong báo cáo.
- Tên repo GitHub đã đổi thành `K5-L23-DAY14-NguyenHaiDang-2A202603190-PointPillarsPrelabel`; cập nhật remote local tương ứng. Repo public để coach đọc được.
- Học viên sẽ **tự nộp LMS** bằng link commit cuối. Không gửi email hoặc tin nhắn cho coach thay học viên.

## Hồ sơ lượt rà ban đầu

Phần dưới ghi lại trạng thái và điểm dừng của lượt rà trước khi học viên xác nhận. Các ghi chú “chưa thực thi”, “còn phải xác nhận” và tên repo cũ bên dưới là lịch sử; trạng thái hiện tại được cập nhật ở mục trên. Bảng nghi vấn và screenshot được giữ để lưu nguồn chứng cứ.

Ngày rà: 27/11/2026 (GMT+7). Học viên: Nguyễn Hải Đăng — 2A202603190, ID `190`.

## Phạm vi và điểm dừng

Đã đọc 10 file Markdown của lab: `README.md`, `K5-L23-Day14-PointPillars-Prelabel.md`, `RULES.md`, `SUBMISSION.md`, `RUBRIC.md`, `CHECKPOINTS.md`, `docs/GUIDELINE.md`, `bonus/README.md`, mẫu báo cáo và báo cáo cá nhân. Đã xem luồng script chọn frame, prelabel, CVAT reference, sweep, compare, công thức chi phí và dựng ảnh. Dùng đường dẫn dữ liệu, ID, seed_tag và thông tin lệnh CVAT trong `.env`; không thực thi toàn bộ `.env` vì file này còn chứa lệnh xuất nhãn cuối.

Theo yêu cầu, lượt này **không Save CVAT, không sync/xuất lại reference, không chạy validation/selftest/checker, không commit bài nộp, không push và không nộp LMS**. Không tạo ZIP. Các file dự đoán, tham chiếu, sweep, cấu hình và ảnh compare có sẵn được giữ nguyên.

## Sản phẩm đã có trước lượt này

| Giai đoạn | Bằng chứng hiện có | Trạng thái quan sát |
|---|---|---|
| Cài đặt và chạy thử | `.venv`, upstream/weights, `out/lec.json`, `out/lec_filtered.json`, hai bộ 6 ảnh | Có môi trường và kết quả; không chạy lại selftest theo điểm dừng |
| Chọn frame | `d14_190/frames_A.txt`, `frames_B.txt` | A: 3 frame; B: 12 frame; giữ nguyên file và seed_tag |
| A | `pred_A.json`, `ref_A.json`, `png_A/`; task/job 20 | 87 dự đoán, 38 tham chiếu; live CVAT có 13/15/10 cuboid, không có Track |
| Dự đoán 5b | Commit `4d01d99`, 26/11/2026 18:35 GMT+7 | Mục 1 đã commit; nhánh local theo dõi `origin/main` ở cùng SHA. Không kiểm tra remote live hoặc push lại ở lượt này |
| Sweep | `sweep.csv`, `best_config.json`, thời gian file 18:37 ngày 26/11 | 15 cấu hình; chọn `score_thr=0.4`, `min_points=5`; không chạy lại |
| Compare | `compare/s01f11.jpg`, `s03f06.jpg`, `s05f21.jpg` | Chi phí A 23.9 → 15.0, giảm 37.24%; s03f06 tăng 0.2 |
| B | `pred_B.json`, `ref_B.json`; task/job 21 | 214 dự đoán, 151 tham chiếu trên đủ 12 frame; live CVAT có cùng số lượng từng frame, không Track |

Số lượng khớp không tự chứng minh hình học từng hộp giống nhau hoặc nhãn đã đạt chất lượng cuối. Thời điểm sửa file `ref_B.json` là 27/11/2026 01:20 GMT+7; không có log lịch sử đủ để chứng nhận toàn bộ lượt sửa thủ công trước đó.

## Đã thực hiện trong lượt này

- Điền số liệu khách quan vào mục 2–5 của báo cáo cá nhân; giữ nguyên mục 1 từ commit 5b.
- Dựng lại ba dòng leave-one-out từ `sweep.csv` và ghi rõ nguồn hồi cứu; không giả nhận là log terminal gốc.
- Sửa đường dẫn ảnh compare trong báo cáo, bổ sung phân tích thay đổi chi phí, bảng từng frame B và các giới hạn.
- Tính tạm chi phí B bằng hàm `correction_cost` trên hai JSON hiện có: xóa 73, thêm 10, sửa 8, tổng 35.9. Không chạy lệnh đo cuối hoặc inference lại.
- Dựng ảnh 7 camera/BEV từ các tham chiếu đã có trong `out/review_existing_refs/`, xem đủ 3 frame A và 12 frame B. Ảnh dựng là bằng chứng hỗ trợ rà, không phải screenshot CVAT hoặc bằng chứng sửa tay.
- Chụp screenshot thật của CVAT vào `report/evidence/`, không ZIP; xem danh mục bên dưới.
- Ghi nhận QC chéo: **không tìm được peer phù hơp để QC chéo**. Bộ guide không yêu cầu một peer-check riêng; không tạo đánh giá peer giả.
- Ghi rõ nội dung AI hỗ trợ và các phần học viên phải tự xác nhận theo `RULES.md`.

## Các điểm nhãn cần học viên rà trước khi chốt

Đây là nghi vấn từ ảnh camera/BEV tổng hợp, chưa phải quyết định thêm/xóa/đổi nhãn. Không tự suy ra kích thước hoặc tọa độ chính xác chỉ từ ảnh camera. Chưa chỉnh nhãn CVAT hoặc thay JSON tham chiếu trong lượt này.

| Frame | Loại nghi vấn | Vị trí/quan sát | Việc cần làm trên CVAT |
|---|---|---|---|
| s02f12 | UNCERTAIN_CLASS / LOW_VISIBILITY | Xe màu xanh kiểu van/minibus ở phía trái và phía sau, rõ ở cam05/cam06/cam09; export chỉ có Car, Cyclist, Pedestrian | Xác định xe chở khách hay chở hàng; kiểm có cuboid bao đủ thân và đúng lớp Car/Bus/Truck, không dựa riêng luật kích thước của model |
| s03f43 | UNCERTAIN_SCOPE | Cam09 thấy hai người đi xe hai bánh gần nhau phía sau; export chỉ có một Cyclist | Đối chiếu cloud, đo tâm trong 50 m và tách riêng mỗi xe có người lái nếu đủ bằng chứng |
| s04f18 | UNCERTAIN_SCOPE / LOW_VISIBILITY | Người đứng/đi phía lề phải trong cam08; export không có Pedestrian | Kiểm khoảng cách tâm và số điểm/che khuất; thêm Shape nếu thuộc phạm vi và đủ căn cứ |
| s04f55 | UNCERTAIN_SCOPE | Người mặc áo phản quang gần lề trong cam09; export không có Pedestrian | Đo phạm vi 50 m và kiểm có cần bổ sung Pedestrian |
| s05f13 | LOW_VISIBILITY / ATTRIBUTE_CHECK | Nhiều xe hai bánh/người quanh giao lộ, một phần bị hàng cây/xe che | Rà riêng các góc camera, tránh bỏ sót và kiểm occluded khi có vật khác che |
| s05f29 | LOW_VISIBILITY / ATTRIBUTE_CHECK | Các hộp phía đối diện bị hàng cây che trong camera | Đối chiếu điểm LiDAR, không xóa chỉ vì hình chiếu nằm trên cây; kiểm độ khít và occluded |
| s05f46 | UNCERTAIN_CLASS | Van màu xanh gần phía trước-phải: tham chiếu #6, tâm khoảng (-3.91, -8.14), lớp Car; L/W/H khoảng 4.79/2.35/2.18 m | Xác nhận van chở người hay chở hàng, kiểm lớp và độ khít trên Top/Side/Front |

Ảnh tổng hợp không đủ để chứng nhận tất cả các hộp đạt sai số ±5%/±10%, đầu/đuôi đúng hoặc đáy sát mặt đường. Vì còn các nghi vấn trên, không đánh dấu toàn bộ nhãn “đã hoàn tất QC”.

## Việc học viên còn phải tự xác nhận

1. Rà các nghi vấn và từng hộp trên Top/Side/Front theo guideline. Các thay đổi sau này sẽ làm số đo hiện tại hết hiệu lực.
2. Tự viết/xác nhận kết luận được chấm ở mục 2–3 và nhận xét công sửa. `RULES.md` quy định dự đoán 5b và kết luận đối chiếu do học viên thực hiện; phần bổ sung hiện là bản nháp AI hỗ trợ để duyệt.
3. Mục 1 chưa nêu một quan sát BEV cụ thể. Giữ lịch sử trung thực; không sửa dự đoán hồi cứu sau sweep. Chưa xác nhận live thời điểm push 5b.
4. Kiểm tra quy ước tên repo: remote hiện tại dùng `K5-L23-Day14-NguyenHaiDang-2A202603190-PointPillars-Prelabel`, còn `SUBMISSION.md` nêu `K5-L23-DAY14-HoVaTen-MSSV-PointPillarsPrelabel`. Không đổi tên remote/repo ở lượt này.

## Bước cuối để lại theo yêu cầu — chưa thực thi

Sau khi học viên duyệt nhãn và kết luận: Save trong CVAT, xuất reference B bằng `scripts/vf_cvat.py reference --student "190" --task B --host "http://localhost:8080" --user "Luma"`, đo lại bằng `scripts/pp_prelabel.py` với `--config d14_190/best_config.json --gt d14_190/ref_B.json`, cập nhật báo cáo, chạy kiểm tra được yêu cầu, rồi commit/push các file đúng `SUBMISSION.md` và tự nộp link commit SHA lên LMS. Repo Day 14 không có subcommand `sync`; `reference` là bước xuất nhãn tương ứng. Không có `check_student.py` trong repo học viên; rubric nói coach dùng checker riêng.

Không làm bonus vì phần bắt buộc còn chờ học viên duyệt/chốt; hướng dẫn bonus yêu cầu hoàn thành phần bắt buộc trước.

## Screenshot và ảnh hỗ trợ

- Đã lưu **16 screenshot PNG thật**: một trang chi tiết task B, ba frame A và đủ 12 frame B. Screenshot là trạng thái nhãn có sẵn, không phải bằng chứng đã sửa hoặc Save trong lượt này.

| Tập | Frame | Items | Screenshot CVAT |
|---|---|---:|---|
| A | s01f11 | 13 | [Mở ảnh](evidence/day14_A_s01f11.png) |
| A | s03f06 | 15 | [Mở ảnh](evidence/day14_A_s03f06.png) |
| A | s05f21 | 10 | [Mở ảnh](evidence/day14_A_s05f21.png) |
| B | s02f12 | 17 | [Mở ảnh](evidence/day14_B_s02f12.png) |
| B | s02f27 | 9 | [Mở ảnh](evidence/day14_B_s02f27.png) |
| B | s02f46 | 6 | [Mở ảnh](evidence/day14_B_s02f46.png) |
| B | s03f23 | 13 | [Mở ảnh](evidence/day14_B_s03f23.png) |
| B | s03f43 | 8 | [Mở ảnh](evidence/day14_B_s03f43.png) |
| B | s03f59 | 9 | [Mở ảnh](evidence/day14_B_s03f59.png) |
| B | s04f18 | 22 | [Mở ảnh](evidence/day14_B_s04f18.png) |
| B | s04f38 | 12 | [Mở ảnh](evidence/day14_B_s04f38.png) |
| B | s04f55 | 9 | [Mở ảnh](evidence/day14_B_s04f55.png) |
| B | s05f13 | 21 | [Mở ảnh](evidence/day14_B_s05f13.png) |
| B | s05f29 | 15 | [Mở ảnh](evidence/day14_B_s05f29.png) |
| B | s05f46 | 10 | [Mở ảnh](evidence/day14_B_s05f46.png) |

[Trang chi tiết task B](evidence/cvat_task_B.png) cho thấy 5 nhãn và job 12 frame.

- Ảnh compare bắt buộc: `d14_190/compare/*.jpg`; báo cáo sử dụng `s01f11.jpg`.
- Ảnh tham chiếu 7 camera/BEV hỗ trợ rà: `out/review_existing_refs/*.jpg` (được `.gitignore` bỏ qua; không phải bộ file nộp bắt buộc).
- Không tạo file ZIP và không đưa `.env`, mật khẩu, dữ liệu gốc hoặc raw SEED vào báo cáo.
