# Nhật ký sử dụng AI trong lập trình và kiểm tra kết quả

**Nhóm 10 · Học máy trong y tế**  
**Đề tài** — Dự báo tái nhập viện trong 30 ngày ở bệnh nhân suy tim từ MIMIC-IV v3.1  
**Công cụ** — ChatGPT (OpenAI), có sử dụng môi trường Python trong một số phiên  
**Cập nhật** — 27/12/2026

Nhật ký này chỉ ghi các hoạt động AI hỗ trợ viết, rà soát, gỡ lỗi mã và kiểm tra kết quả thực nghiệm. Nhóm tổng hợp hồi cứu từ các trao đổi và đầu ra còn lưu. Các yêu cầu trong bảng đã được tóm tắt. Nhóm không xác định được phiên bản mô hình AI hoặc thời điểm chính xác của từng lượt trao đổi.

## 1. Phân công và môi trường thực hiện

- **20233749 và 20233815** đều có tài khoản PhysioNet riêng và quyền truy cập MIMIC-IV v3.1. Cả hai cùng thu thập, tiền xử lý và phân tích khám phá dữ liệu (EDA).
- **20233749** phụ trách viết báo cáo và quản lý GitHub.
- **20233815** phụ trách quản lý dữ liệu (Data Steward), huấn luyện và đánh giá mô hình.
- **ChatGPT** hỗ trợ xây dựng và rà soát mã Python, soạn lệnh PowerShell, giải thích lỗi và đối chiếu số liệu. Một phần thí nghiệm ablation ban đầu đã chạy trong môi trường Python của ChatGPT. Nhóm từng tải tệp dữ liệu đã xử lý lên ChatGPT và cho biết đã xóa tệp. Không xác định được đầy đủ đầu vào và mã thực thi của phiên ablation ban đầu.
- **20233815** chạy các bước kiểm kê dữ liệu, kiểm tra T0, theo dõi huấn luyện và tái lập A3 trên máy cá nhân. Nhóm sử dụng đầu ra thực nghiệm để kiểm tra các nhận xét do AI đề xuất và chịu trách nhiệm về số liệu được chọn để báo cáo.

## 2. Nhật ký hỗ trợ kỹ thuật

| Mã | Yêu cầu của nhóm | AI đã hỗ trợ | Cách kiểm tra và kết quả |
|---|---|---|---|
| 01 | Kiểm tra cách chọn lượt viện và gán nhãn tái nhập viện. | Rà soát mã ICD, điều kiện loại trừ, thứ tự sắp xếp và phép tính khoảng cách giữa hai lượt viện. | Đối chiếu script 01 với kết quả D4. Nhãn dương khi lần nhập viện kế tiếp xảy ra sau xuất viện và cách không quá 30 ngày. Mục 3 nêu giới hạn khi các lượt viện chồng thời gian. |
| 02 | Kiểm tra chia tập và tiền xử lý. | Rà soát kiểm tra trùng bệnh nhân, điền thiếu, chuẩn hóa và mã hóa biến phân loại. | Đối chiếu script 09 với D4. Train có 42.045 lượt, Validation có 14.010 lượt và Test có 14.011 lượt. Script 09 học phép biến đổi trên Train. Việc khảo sát ban đầu tỷ lệ thiếu của 5 biến OMR trên toàn bộ mẫu được phân biệt với bước kiểm tra lại trên Train. |
| 03 | Kiểm tra quy trình chọn mô hình và ngưỡng. | So sánh mã đánh giá Logistic Regression và XGBoost, rà soát cách sử dụng các tập dữ liệu. | Đối chiếu script 03–09. Nhóm giữ ngưỡng 0,30 đã chọn trên Validation khi đánh giá Test. |
| 04 | Kiểm tra các chỉ số phân loại. | Viết phép tính đối chiếu Precision, Sensitivity, Specificity, Accuracy và F1 từ ma trận nhầm lẫn. | Đối chiếu đầu ra script 09 với bảng 95% CI và kết quả A3. Xem phép tính tại mục 4. |
| 05 | Kiểm tra hiệu chuẩn, DCA và hiệu năng theo phân nhóm. | Rà soát cách đọc bảng lợi ích ròng, hiệu chuẩn và mẫu số khi tính độ nhạy. | Đối chiếu đầu ra script 10, 12 và 14. Nhóm `race_UNKNOWN` phát hiện 3 trong 37 lượt dương tính. Không suy diễn nguyên nhân từ tỷ lệ này. |
| 06 | Tìm mã tạo bảng ablation và kiểm tra chênh lệch giữa các lần chạy. | Hỗ trợ xây dựng `15_run_ablation.py`, chạy đối chiếu và so sánh cấu hình đầy đủ với từng cấu hình bỏ nhóm biến. | Trong `ablation_rerun.csv`, bỏ tiền sử nhập viện làm AP Validation giảm từ 0,40742 xuống 0,34295. Chưa xác định được mã tạo bảng gốc lần đầu. |
| 07 | Kiểm tra phép tính cỡ mẫu. | Rà soát tham số đầu vào, ba tiêu chí tính cỡ mẫu và bảng phân tích độ nhạy. | Đối chiếu `formal_sample_size_summary.csv` và `formal_sample_size_sensitivity.csv`. Mốc 15.312 lượt là ước tính hồi cứu theo các giả định đã chọn, chưa xác lập cỡ mẫu tối thiểu riêng cho XGBoost. |
| 08 | Kiểm tra kết quả chọn đặc trưng và độ ổn định. | Hỗ trợ rà soát script 16 và đối chiếu mô hình 41 biến với mô hình 20 biến. | Đọc `comparison.csv` và `stability.csv`. Với seed 42, AP Validation tăng từ 0,40709 lên 0,40752. Với seed 123 và 2026, AP của mô hình 20 biến thấp hơn mô hình đầy đủ. |
| 09 | Theo dõi XGBoost qua 400 vòng boosting. | Hỗ trợ viết script 17 để ghi Log Loss, tính Average Precision (AP) theo từng vòng và xuất biểu đồ TensorBoard. | Đối chiếu `run.json` với 400 dòng trong `xgboost_training_history.csv`. Log Loss Validation thấp nhất ở vòng 361 (0,543052), AP Validation cao nhất ở vòng 400 (0,407651). Script không tính điểm Test. |
| 10 | Dựng lại luồng số mẫu và kiểm tra dữ liệu đầu vào. | Hỗ trợ viết `kiem_tra_D4.py` và đối chiếu số lượt bị loại, tỷ lệ thiếu, nhãn và phân tập. | Từ 546.028 lượt ban đầu còn 70.066 lượt của 28.376 bệnh nhân, gồm 17.522 lượt dương tính. Không phát hiện lệch khóa hoặc nhãn khi dựng lại theo quy tắc gốc. |
| 11 | Kiểm tra thời điểm có kết quả xét nghiệm và các lượt viện chồng thời gian. | Hỗ trợ viết `kiem_tra_T0.py` để tái dựng giá trị xét nghiệm cuối và đối chiếu thời điểm lưu với thời điểm xuất viện. | So sánh với bảng đã xử lý. Cả 11 biến xét nghiệm tái dựng khớp với bảng cuối theo quy tắc ban đầu. Kiểm tra bổ sung phát hiện các giá trị lưu muộn, xem mục 3. |
| 12 | Đo ảnh hưởng của quy tắc chọn xét nghiệm tại T0. | Hỗ trợ viết `so_sanh_T0.py` để huấn luyện lại ba cấu hình dữ liệu với cùng tham số, seed, nhãn, phân tập và ngưỡng. | Đối chiếu F1, ROC-AUC, AP và số lượt đổi cảnh báo với mô hình gốc. Không sử dụng kết quả Test để điều chỉnh ngưỡng. |
| 13 | Chạy lại pipeline từ bản sao Git sạch. | Hỗ trợ viết `chay_A3.py`, xử lý lỗi thiếu thư viện và lỗi đường dẫn dài trên Windows. | Cả 14 script đều trả mã thoát 0. Nội dung CSV sau giải nén trùng bản cũ. Kết quả chính được tái lập tại commit ghi ở mục 4. |
| 14 | Kiểm tra chênh lệch checksum giữa các bảng kết quả. | So sánh từng cột và tính lại phân vị 2,5% và 97,5% từ các mẫu bootstrap bằng Python. | Với mỗi lần chạy, các phân vị tính lại từ 1.000 mẫu bootstrap khớp bảng CI tương ứng. Cả 11 ước lượng và các cận CI giữa hai lần chạy trùng nhau khi làm tròn 6 chữ số thập phân. |
| 15 | Truy vết số liệu và kiểm tra mã tổng hợp. | Hỗ trợ viết `18_collect_results.py` để tổng hợp 21 bảng CSV, lưu nguồn, dòng dữ liệu và SHA-256 sau chuẩn hóa xuống dòng. | Script tạo được `results/results.json`. Bản đã chạy đối chiếu ước lượng chung giữa hai bảng và kiểm tra tổng số lượt từ ma trận nhầm lẫn. Kiểm tra dữ liệu thiếu, thứ tự và miền giá trị của cận CI là đề xuất bổ sung, chưa ghi nhận là đã chạy. |
| 16 | Kiểm tra cấu trúc thư mục và khả năng truy vết kết quả bằng công cụ môn học. | Gợi ý lệnh PowerShell, đọc log của `validate_submission.py` và `review_project.py`, phân tích cảnh báo và đề xuất cách đối chiếu. | Nhóm chạy công cụ trên máy cá nhân. Kết quả của lần kiểm tra trước chỉ áp dụng cho phiên bản đã quét. Cần lưu riêng log và SHA khi kiểm tra lại nhánh sau hợp nhất. |

## 3. Kiểm tra thời điểm dự báo và độ nhạy

T0 là thời điểm xuất viện. Trong 1.281 bản ghi xét nghiệm có `storetime` sau T0, có 1.266 giá trị được giữ trong bảng cuối sau kiểm tra chất lượng, liên quan đến 196 lượt viện của 194 bệnh nhân. Khi thay thế các kết quả muộn, 1.105 ô thay đổi. Khi chọn lại toàn bộ xét nghiệm theo quy tắc nghiêm ngặt, có thêm 97 ô thay đổi. Nhóm tách hai phép so sánh để tránh quy toàn bộ chênh lệch cho thời điểm lưu kết quả.

| Quy tắc xét nghiệm | ROC-AUC Test | AP Test | F1 Test | Lượt đổi trạng thái cảnh báo so với gốc |
|---|---:|---:|---:|---:|
| Quy tắc ban đầu | 0,663254 | 0,414253 | 0,443473 | 0 |
| Chỉ thay các kết quả lưu muộn | 0,663349 | 0,414512 | 0,443149 | 168 |
| Chọn lại xét nghiệm có thời điểm lưu không muộn hơn T0 | 0,663004 | 0,414231 | 0,443276 | 175 |

Chênh lệch chỉ số tổng thể nhỏ, song cảnh báo ở từng lượt có thể thay đổi. Đây là phân tích độ nhạy trên cùng phân tập. Nhóm chưa kiểm chứng thời điểm sẵn có của mọi biến đầu vào.

Kiểm tra lịch sử nhập viện còn phát hiện 3 khoảng cách âm. Nếu thay quy tắc lấy lượt kế tiếp bằng cách tìm lần nhập viện đầu tiên sau khi xuất viện, 6 nhãn sẽ thay đổi. Ba lần chạy trong bảng trên đều giữ nhãn gốc. Kết quả này chưa đo ảnh hưởng của việc đổi nhãn.

## 4. Đối chiếu các lần chạy và giới hạn tái lập

| Lần đánh giá | F1 Test | Căn cứ |
|---|---:|---|
| Ablation ban đầu, cấu hình đầy đủ | 0,4404 | `ablation_results_full.csv`. Chưa rõ mô hình được huấn luyện lại hay nạp từ bản lưu. |
| Chạy lại ablation và chạy riêng script 09 trước A3 | 0,4419 | `ablation_rerun.csv` và `final_test_script09_rerun.csv`. Hai cách chạy cho cùng kết quả trong lần đối chiếu này. |
| Đánh giá chính thức | 0,4435 | `xgboost_final_test_results.csv` và `xgboost_final_test_metrics_95ci.csv`. |
| Chạy lại A3 ngày 27/12/2026 | 0,4435 | Script 01–14 tại commit `8bbec6a3113ab05ef2a541f00d6eab05ebb544cf`. |

A3 dùng bản sao sạch từ commit cục bộ, môi trường Python 3.11.0 có sẵn và các bản sao script đã đổi đường dẫn đầu ra. Lần chạy này loại trừ thay đổi chưa commit. Các script 15–18 được kiểm tra riêng. Việc tái lập kết quả chính ở A3 chưa giải thích được nguyên nhân chênh lệch giữa các lần chạy trước.

Ở ngưỡng 0,30, ma trận nhầm lẫn trên 14.011 lượt Test gồm TN = 5.998, FP = 4.511, FN = 1.219 và TP = 2.283. Tính lại từ bốn ô cho Precision = 2.283 / 6.794 ≈ 33,60%, Sensitivity = 2.283 / 3.502 ≈ 65,19% và F1 = 4.566 / 10.296 ≈ 0,4435.

## 5. Minh chứng kiểm tra

Các gói đầu ra tổng hợp dưới đây được lưu riêng để đối chiếu. Nhật ký không chứa hồ sơ từng lượt, mã bệnh nhân, thông tin đăng nhập hay nội dung hội thoại gốc.

| Nội dung | Tệp đối chiếu |
|---|---|
| Theo dõi huấn luyện | `Ket_qua_TensorBoard.zip` |
| Luồng số mẫu và biến đầu vào | `D4_20261226_215340.zip` |
| Kiểm tra thời gian và phân tích độ nhạy | `T0_20261226_230223.zip`, `So_sanh_T0_20261226_231629.zip` |
| Tái lập và kiểm tra khoảng tin cậy | `A3_20261227_004830.zip`, `A3_kiem_tra_CI.zip` |
