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
