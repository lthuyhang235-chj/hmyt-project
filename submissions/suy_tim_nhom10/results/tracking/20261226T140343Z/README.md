# Theo dõi quá trình huấn luyện XGBoost

Ngày 26/12/2026, nhóm chạy bổ sung 400 vòng boosting với seed 42, learning rate 0,03 và độ sâu tối đa 3. Bộ tiền xử lý chỉ học trên Train (fold 2, 3, 4). Validation (fold 1) dùng để theo dõi. Script không tính điểm trên Test và không dừng sớm. Thời gian ghi trong run.json là 43,86 giây cho lần chạy bổ sung, gồm cả tính chỉ số và xuất biểu đồ.

## Kết quả

| Vòng | Log loss Train ↓ | Log loss Validation ↓ | AP Train ↑ | AP Validation ↑ |
|---:|---:|---:|---:|---:|
| 1 | 0,579412 | 0,579543 | 0,367351 | 0,352842 |
| 100 | 0,540113 | 0,546658 | 0,429988 | 0,401442 |
| 200 | 0,534745 | 0,544087 | 0,440074 | 0,405073 |
| 300 | 0,531595 | 0,543214 | 0,446967 | 0,407021 |
| 361 | 0,530025 | **0,543052** | 0,450351 | 0,407227 |
| 400 | **0,529125** | 0,543126 | **0,452548** | **0,407651** |

Nguồn gồm [lịch sử 400 vòng](xgboost_training_history.csv) và [cấu hình chạy](run.json). Với vòng k, xem dòng k + 1 của CSV. AP là Average Precision tính trên dự báo tích lũy đến từng vòng, khác với diện tích dưới đường Precision–Recall tính theo quy tắc hình thang.

![Log loss hai tập](01_learning_curve_logloss.png)

Log loss trên Validation giảm nhanh trong 100 vòng đầu rồi gần như đi ngang từ khoảng vòng 300. Giá trị nhỏ nhất đạt tại vòng 361. Đến vòng 400, log loss trên Validation tăng 0,000074 so với mức nhỏ nhất trong khi log loss trên Train vẫn giảm. Mức tăng này rất nhỏ và chưa cho thấy sai số tăng kéo dài.

![Average Precision hai tập](02_learning_curve_ap.png)

Trong 100 vòng cuối, AP trên Train tăng 0,005580 và AP trên Validation tăng 0,000630. Chênh lệch giữa hai tập ở vòng 400 là 0,044897. Mô hình tiếp tục học tốt hơn trên Train nhưng mức cải thiện trên Validation đã nhỏ. Kết quả gợi ý quá khớp nhẹ ở giai đoạn cuối, chưa có bằng chứng suy giảm mạnh về khả năng xếp hạng trên Validation.

## Kết luận đưa vào báo cáo

Nhóm giữ cấu hình 400 vòng đã chọn trước lần theo dõi bổ sung. AP trên Validation đạt giá trị cao nhất quan sát được ở vòng 400, trong khi log loss thấp nhất ở vòng 361. Hai chỉ số đánh giá các khía cạnh khác nhau của dự báo. Một lần chạy chưa đủ để kết luận 400 vòng là tối ưu cho mọi mẫu. Có thể đánh giá dừng sớm trong các fold huấn luyện ở nghiên cứu tiếp theo. Các kết quả Final Test được giữ nguyên.

## Minh chứng TensorBoard

| Chỉ số | Train | Validation |
|---|---|---|
| Log loss | [Ảnh 03](03_tensorboard_train_logloss.png) | [Ảnh 04](04_tensorboard_validation_logloss.png) |
| AP | [Ảnh 05](05_tensorboard_train_ap.png) | [Ảnh 06](06_tensorboard_validation_ap.png) |

Ảnh 03–06 cùng hiển thị bước 400 và thời gian tương đối của chuỗi sự kiện. Lấy thời gian chạy script từ run.json. AP Validation 0,4076505 làm tròn thành 0,4077. Con số 0,4076 trong bảng tuning cũ được báo cáo riêng theo lần chạy đó.


## Truy vết phiên bản mã nguồn và thực nghiệm

### Thời điểm thực nghiệm và phiên bản Git

Thực nghiệm theo dõi quá trình huấn luyện XGBoost được thực hiện ngày 26/12/2026 trên môi trường cục bộ trước khi mã nguồn theo dõi được bổ sung vào repository.

Tại thời điểm chạy thực nghiệm, Git HEAD của repository là `8bbec6a3113ab05ef2a541f00d6eab05ebb544cf`. Đây là giá trị được script tự động thu thập và lưu trong trường `git_head` của `run.json`.

Sau khi hoàn thành thực nghiệm, mã nguồn theo dõi, lịch sử huấn luyện, biểu đồ Learning Curve và minh chứng TensorBoard được bổ sung vào repository tại commit `e00742f` trên nhánh `gd6-tracking`.

Sự khác biệt giữa hai mã commit xuất phát từ thời điểm thực hiện thực nghiệm và thời điểm đưa mã nguồn cùng kết quả lên GitHub. Nhóm giữ nguyên thông tin Git HEAD đã ghi nhận trong lần chạy ban đầu để bảo đảm tính trung thực của nhật ký thực nghiệm.

### Xác minh tính toàn vẹn của mã nguồn và dữ liệu

Để hỗ trợ truy vết chính xác phiên bản mã nguồn và dữ liệu được sử dụng, script tự động tính và lưu mã kiểm tra SHA-256 trong `run.json`.

| Thành phần | Giá trị SHA-256 |
|---|---|
| Mã nguồn `17_xgboost_training_tracking.py` | `d621692385665ff8766609849a2266cc5ed14ce7359e93d8dca57249ba764e67` |
| Dữ liệu `hf_model_dataset_final.csv.gz` | `e25f1ca4ab818a97a5b90aff2182e6c118792f7c94101196eebcfb707ceb762a` |

Có thể kiểm tra SHA-256 bằng PowerShell từ thư mục `submissions/suy_tim_nhom10` trên máy được cấp quyền truy cập dữ liệu.

```powershell
Get-FileHash -Algorithm SHA256 .\src\17_xgboost_training_tracking.py

Get-FileHash -Algorithm SHA256 "D:\MIMIC_IV_3_1\processed\hf_model_dataset_final.csv.gz"
```

Đối chiếu kết quả lần lượt với trường `script_sha256` và `data_sha256` trong `run.json`, không phân biệt chữ hoa và chữ thường.

Nếu checksum trùng khớp, nội dung tệp được kiểm tra giống với nội dung tệp đã sử dụng trong lần thực nghiệm được ghi nhận. Nếu checksum khác nhau, cần kiểm tra phiên bản tệp, định dạng xuống dòng của mã nguồn hoặc thông tin nén của dữ liệu trước khi đánh giá khả năng tái lập.

Việc bổ sung thông tin truy vết không làm thay đổi cấu hình XGBoost, phương pháp chia tập, lịch sử 400 vòng boosting hoặc kết quả Final Test đã báo cáo.
