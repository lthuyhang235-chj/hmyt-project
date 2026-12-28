# TỔNG HỢP BÀI KIỂM TRA LẦN 1, 2 VÀ 3 — N10 — `suy_tim`

**Đề tài:** Dự báo tái nhập viện trong 30 ngày sau xuất viện ở người trưởng thành mắc suy tim từ bệnh án điện tử (MIMIC-IV v3.1)  
**Nhóm:** N10 (`20233815` – `20233749`)

## Mục lục

- [PHẦN 1: Bài kiểm tra lần 1 (KT1)](#phần-1-bài-kiểm-tra-lần-1-kt1)
- [PHẦN 2: Bài kiểm tra lần 2 (KT2)](#phần-2-bài-kiểm-tra-lần-2-kt2)
- [PHẦN 3: Bài kiểm tra lần 3 (KT3)](#phần-3-bài-kiểm-tra-lần-3-kt3)

---

# PHẦN 1: Bài kiểm tra lần 1 (KT1)

## PHẦN I. PROBLEM STATEMENT AND RISK-COST ANALYSIS

### Câu 1.1. Phát biểu bài toán lâm sàng và không gian dữ liệu

**1. Tập bệnh nhân mục tiêu**  
Đề tài tập trung vào bệnh nhân trưởng thành mắc suy tim trong MIMIC-IV v3.1. Cohort suy tim được xác định bằng mã ICD-9 `428*` hoặc ICD-10 `I50*` (trong bản PDF ghi `150*`). Chỉ giữ bệnh nhân từ 18 tuổi trở lên, sống khi xuất viện và có thời gian nằm viện từ 1 ngày trở lên.

**2. Không gian đầu vào X**  
Đầu vào gồm dữ liệu bảng EHR: tuổi, giới tính, chủng tộc, bảo hiểm, thời gian nằm viện, loại nhập viện, tiền sử nhập viện, số lần nhập viện do suy tim, bệnh đồng mắc, thủ thuật, nhóm thuốc và các xét nghiệm như Creatinine, BUN, Sodium, Potassium, Hemoglobin, Glucose...  
Ban đầu có 46 đặc trưng ứng viên trước mã hóa; các biến OMR có tỷ lệ thiếu quá cao được loại sau EDA.

**3. Nhãn đầu ra Y**
- $Y=1$: bệnh nhân tái nhập viện trong vòng 30 ngày sau xuất viện.
- $Y=0$: không tái nhập viện trong vòng 30 ngày.

Đây là bài toán **Supervised Learning - Binary Classification**.

### Câu 1.2. Phân tích chi phí rủi ro và lựa chọn độ đo

**1. So sánh FP và FN**  
False Negative nguy hiểm hơn False Positive.
- **FN:** mô hình dự báo bệnh nhân nguy cơ thấp nhưng thực tế tái nhập viện trong 30 ngày. Bệnh nhân có thể không được theo dõi hoặc can thiệp kịp thời.
- **FP:** mô hình cảnh báo nguy cơ cao nhưng bệnh nhân thực tế không tái nhập viện. Hậu quả chủ yếu là tăng theo dõi, tái khám và sử dụng nguồn lực không cần thiết.

Vì vậy cần ưu tiên giảm FN.

**2. Độ đo đánh giá**  
Độ đo ưu tiên là **Recall/Sensitivity**, vì cần phát hiện càng nhiều bệnh nhân thực sự có nguy cơ càng tốt.

Ngoài ra sử dụng:
- **AUPRC:** phù hợp khi lớp dương ít hơn lớp âm.
- **AUROC:** đánh giá khả năng phân biệt tổng thể.
- **Precision, F1-score và Specificity** dùng bổ sung.

Dữ liệu hiện tại có 17.522 ca tái nhập viện trên 70.066 admissions, tức khoảng 25%, nên Accuracy đơn thuần không đủ.

## PHẦN II. DEEP LITERATURE REVIEW

### Câu 2.1. Thiết kế và thẩm định bảng ma trận y văn

**1. Điều kiện lựa chọn bài báo**  
10 bài chính phải:
- Thuộc tạp chí SJR Q1 hoặc Q2 tại năm xuất bản.
- Xuất bản trong giai đoạn 2020-2026.

Bài hội nghị chỉ sử dụng từ các hội nghị uy tín như MICCAI, MLHC, NeurIPS và số lượng nên hạn chế. Bài arXiv/preprint có thể dùng tham khảo nhưng không tính thay cho 10 bài báo chính đã qua phản biện.

**2. Tám trường thông tin bắt buộc**
1. Tác giả và năm xuất bản.
2. DOI.
3. Dataset và cỡ mẫu N.
4. Giao thức phân chia dữ liệu.
5. Mô hình chính.
6. Kết quả thực nghiệm.
7. Phương pháp giải thích/XAI.
8. Hạn chế của nghiên cứu.

**3. Traceability**  
Mọi số liệu như AUROC, Recall, Accuracy, cỡ mẫu... phải truy ngược được về bài gốc. Trong ma trận cần ghi rõ vị trí lấy số liệu như Table, Figure, Section hoặc số trang, tránh ghi số liệu không kiểm chứng được.

### Câu 2.2. Khoảng trống nghiên cứu và baseline

**1. Khoảng trống nghiên cứu**
- Khoảng trống thứ nhất là nguy cơ rò rỉ dữ liệu. Nhiều nghiên cứu chia ngẫu nhiên theo admission; một bệnh nhân có nhiều lần nhập viện nên có thể xuất hiện ở cả Train và Test, làm kết quả quá lạc quan.
- Khoảng trống thứ hai là khả năng giải thích còn hạn chế. Một số nghiên cứu chỉ báo cáo feature importance toàn cục mà chưa giải thích dự đoán cho từng bệnh nhân.
- Khoảng trống thứ ba là một số nghiên cứu tập trung Accuracy/AUROC nhưng chưa ưu tiên Recall và AUPRC trong bài toán có chi phí FN cao.

**2. Baseline**  
Hai baseline chính:
- Logistic Regression
- Random Forest

Sau đó so sánh với các mô hình mạnh hơn như XGBoost và LightGBM.

### Câu 2.3. Quản lý trích dẫn và chống ảo giác

**1. Single Source of Truth - SSOT**  
Tất cả bài báo được trích dẫn phải lưu PDF gốc trong một thư mục nguồn duy nhất. Có thể đặt tên:  
`Year_FirstAuthor_ShortTitle.pdf`  
Mỗi bài trong ma trận phải liên kết được với PDF gốc và DOI tương ứng. Không sử dụng số liệu chỉ lấy từ bản tóm tắt hoặc từ nguồn thứ cấp nếu chưa kiểm tra bài gốc.

**2. Chế tài**  
Nếu bài báo không có PDF nguồn để kiểm chứng hoặc số liệu trong ma trận không khớp bài gốc thì bài đó được xem là không hợp lệ và không được tính. Số liệu bịa đặt hoặc không truy xuất được nguồn bị xem là vi phạm quy tắc chống ảo giác và có thể bị 0 điểm phần liên quan theo quy định môn học.

## PHẦN III. EXPLORATORY DATA ANALYSIS – EDA

### Câu 3.1. Đặc tả dữ liệu và thiên vị dịch tễ

**1. Thông số bộ dữ liệu**  
Dataset sử dụng là MIMIC-IV Clinical Database v3.1, dữ liệu bệnh án điện tử từ Beth Israel Deaconess Medical Center, truy cập qua PhysioNet và yêu cầu credentialed access.

Sau tiền xử lý thu được:
- 28.376 bệnh nhân suy tim
- 70.066 lượt nhập viện
- 17.522 lượt tái nhập viện $\le 30$ ngày
- Tỷ lệ tái nhập viện: 25,01%
- 46 đặc trưng ứng viên ban đầu.

Đây là dữ liệu bảng EHR nên không có số kênh và tần số lấy mẫu cố định như ECG; dữ liệu được ghi nhận theo các sự kiện lâm sàng.

**2. Phân bố nhân khẩu học**  
Tuổi trung vị là 75 tuổi; nam khoảng 53,2%, nữ 46,8%. Thống kê tuổi và giới tính giúp phát hiện mất cân bằng nhân khẩu học. Nếu một nhóm tuổi hoặc giới tính chiếm ưu thế, mô hình có thể học tốt hơn cho nhóm đó và tổng quát kém với nhóm ít đại diện.

**3. Correlation matrix**  
Vì đề tài sử dụng dữ liệu bảng nên sử dụng ma trận tương quan Pearson để quan sát quan hệ tuyến tính giữa các đặc trưng và phát hiện các biến có khả năng dư thừa.  
Ví dụ:
- Prior admissions và Prior HF admissions: $r \approx 0,81$.
- Correlation chỉ phản ánh liên hệ thống kê, không chứng minh quan hệ nhân quả.

### Câu 3.2. Các thách thức dữ liệu y tế

**1. Mất cân bằng lớp**  
Ở mức admission:
- No readmission: 52.544
- Readmission $\le 30$ ngày: 17.522
- Tỷ lệ lớp dương: 25,01%, khoảng 3:1.

Ở mức patient:
- Có ít nhất một lần readmission: 8.622 bệnh nhân
- Không có readmission: 19.754 bệnh nhân

Hai mức này khác nhau vì một bệnh nhân có thể có nhiều admissions.

**2. Missing và chất lượng dữ liệu**  
Dữ liệu EHR có nhiều dạng vấn đề:
- `eGFR` thiếu 100%.
- `SBP`/`DBP` thiếu khoảng 92,9%.
- `BMI` thiếu khoảng 62,7%.
- `Weight` thiếu khoảng 61,6%.
- `days_since_last_discharge` thiếu khoảng 24,6% nhưng đây chủ yếu là thiếu có cấu trúc do bệnh nhân chưa từng nhập viện trước.
- Có thể xuất hiện giá trị xét nghiệm bất thường, bản ghi trùng hoặc dữ liệu không nhất quán.

Các biến thiếu trên 60% được loại khỏi mô hình đầu tiên; các lab thiếu ít được giữ lại và xử lý trên tập Train.

**3. Mã nguồn EDA**  
EDA phải có notebook/code chạy được end-to-end, từ đọc dataset tới sinh bảng và biểu đồ. Nếu báo cáo không có liên kết mã nguồn hoặc mã nguồn không chạy được thì bị trừ hoặc không được tính điểm phần EDA theo quy định.

## PHẦN IV. PREPROCESSING AND ZERO DATA LEAKAGE

### Câu 4.1. Tiền xử lý dữ liệu EHR

Với dữ liệu bảng EHR, quy trình tiền xử lý gồm:
- Xử lý missing bằng Median/MICE/KNN Imputer tùy loại biến.
- Biến phân loại được One-Hot Encoding.
- Biến số được chuẩn hóa Z-score/StandardScaler khi mô hình yêu cầu.
- Loại các biến có tỷ lệ thiếu quá cao.
- Kiểm tra outlier, duplicate và tính nhất quán.

Trong đề tài, các bước phụ thuộc dữ liệu như imputation, scaling và encoding chưa được fit trên toàn bộ dataset, mà sẽ chỉ fit trên Train.

### Câu 4.2. Zero Data Leakage

**1. Independent-Unit Splitting**  
Không được chia ngẫu nhiên theo từng admission vì một bệnh nhân có thể có nhiều admissions. Nếu admission của cùng một bệnh nhân xuất hiện ở Train và Test, mô hình đã gián tiếp nhìn thấy thông tin bệnh nhân trong quá trình học, làm kết quả đánh giá cao giả tạo.

Do đó phải chia theo `subject_id`. Tất cả admissions của cùng một bệnh nhân chỉ thuộc một tập.

Có thể sử dụng:  
`StratifiedGroupKFold (groups = subject_id)`  
để vừa giữ bệnh nhân độc lập vừa cân bằng tương đối tỷ lệ nhãn.

**2. Fit-on-Train-Only**  
Thứ tự đúng:  
`Split dữ liệu → Fit preprocessing trên Train → Transform Validation/Test`  
Imputer, Scaler, Encoder và Feature Selection chỉ được fit trên Train.

Nếu sử dụng SMOTE thì:  
`Split trước → preprocessing Train → SMOTE chỉ trên Train`  
Không bao giờ áp dụng SMOTE lên Validation hoặc Test.

**3. Assertion Code**

```python
train_ids = set(train["subject_id"])
val_ids = set(val["subject_id"])
test_ids = set(test["subject_id"])
assert train_ids.isdisjoint(val_ids)
assert train_ids.isdisjoint(test_ids)
assert val_ids.isdisjoint(test_ids)
```

Nếu cả 3 lệnh assert đều không báo lỗi thì không có bệnh nhân nào xuất hiện đồng thời trong Train, Validation và Test.

---

# PHẦN 2: Bài kiểm tra lần 2 (KT2)

# Bài kiểm tra lần 2 — N10 — suy\_tim

Fork: https://github.com/lthuyhang235-chj/hmyt-project · Nhánh: gd5-proposed-model

Thành viên (MSSV hoặc alias) và vai trò:

| MSSV | Vai trò chính | Công việc phụ trách |
| --- | --- | --- |
| 20233815 | Phát triển mã nguồn và thực nghiệm | Xây dựng bộ dữ liệu suy tim, tạo nhãn tái nhập viện 30 ngày và trích xuất đặc trưng. Chia tập theo bệnh nhân, huấn luyện và so sánh bốn mô hình, tối ưu XGBoost và chọn ngưỡng cảnh báo. Thực hiện các phân tích đánh giá và xuất bảng kết quả. |
| 20233749 | Tổng quan y văn và báo cáo khoa học | Tìm kiếm, sàng lọc và so sánh các bài báo. Biên soạn báo cáo IEEE, diễn giải kết quả và đối chiếu với y văn. Chuẩn bị slide, danh mục tài liệu tham khảo và minh chứng cho FAIR, TRIPOD+AI, PROBAST+AI. |

## A. Literature Review và research gaps

### A1. Chiến lược tìm kiếm

|Nguồn (PubMed, Scopus, IEEE Xplore, Google Scholar…)|Từ khóa / truy vấn|Khoảng năm|Số kết quả|Số bài giữ lại|
|-|-|-|-|-|
|PubMed|`("Heart failure" OR "HF") AND ("Readmission" OR "30-day") AND ("Machine learning" OR "XGBoost")`|2018–2026, ưu tiên 2023–2026|142|5|
|IEEE Xplore|"heart failure" AND readmission AND "machine learning"|2018–2026|29|0|
|Google Scholar|`("Heart failure" OR "HF") ("30-day readmission") ("Machine learning" OR "XGBoost" OR "SHAP")`|2018–2026, ưu tiên 3–5 năm gần nhất|Khoảng 3.970|6|

Ngày tìm kiếm: 26/10/2026.

Tiêu chí chọn / loại bài:

* Chọn nghiên cứu liên quan đến suy tim, tái nhập viện, tử vong hoặc phân tầng nguy cơ có giá trị phương pháp cho bài toán.
* Ưu tiên nghiên cứu dự báo tái nhập viện 30 ngày ở bệnh nhân suy tim.
* Ưu tiên các nghiên cứu 3–5 năm gần nhất, nhưng giữ một số bài cũ có giá trị nền tảng hoặc so sánh trực tiếp.
* Ưu tiên nghiên cứu sử dụng dữ liệu bệnh án điện tử, dữ liệu lâm sàng và các mô hình Logistic Regression, Random Forest, XGBoost, LightGBM hoặc mô hình học máy có thể so sánh.
* Ưu tiên bài có báo cáo AUROC/AUC, AUPRC/PR-AUC, sensitivity, specificity, F1 hoặc calibration.
* Ưu tiên bài có SHAP/XAI, phân tích khả năng khái quát hóa hoặc kiểm định ngoài.
* Loại nghiên cứu không liên quan đến suy tim hoặc không có bài toán dự báo nguy cơ.
* Loại bài không có thông tin hiệu năng đủ để phục vụ đối chiếu.
* Loại bản trùng lặp của cùng một nghiên cứu.

### A2. Ma trận y văn (≥ 10 bài, ưu tiên 3–5 năm gần nhất)

|#|Bài (tác giả, năm)|DOI / link|Dataset (n, nguồn)|Phương pháp|Kết quả chính (metric, giá trị)|Kiểm định ngoài? (có / không)|Hạn chế chính|
|---|---|---|---|---|---|---|---|
|1|van Es et al., 2025, ESC Heart Failure|10.1002/ehf2.15395|N=65 bệnh nhân sau ADHF; 426 chuỗi theo dõi 21 ngày bằng cảm biến đeo|Cosinor + LSTM; LOOCV|AUC=0.74; Sens=74%; Spec=73%; NPV=97%; PPV=20%; F1=31%; AUPRC=0.21|Không|Cỡ mẫu rất nhỏ; mất cân bằng lớp; PPV thấp; 24% dữ liệu mất do không đeo thiết bị; thiếu kiểm định ngoài|
|2|Zhai et al., 2026, BMC Medical Informatics and Decision Making|10.1186/s12911-026-03682-z|MIMIC-IV N=1.308; eICU-CRD N=365|37 biến; MICE; SMOTE-Tomek; LR/RF/LightGBM/XGBoost/MLP/KNN|Nội bộ XGB: AUC=0.968, Acc=90.6%, F1=90.6%, Recall=91.7%; ngoại viện AUC=0.718, Acc=76.3%, Recall=38.3%|Có|Hiệu năng giảm mạnh khi sang eICU; minh họa rõ distribution shift giữa bệnh viện|
|3|Wang et al., 2025, Frontiers in Cardiovascular Medicine|10.3389/fcvm.2025.1673159|N=870 bệnh nhân cao tuổi có T2DM và HF|Stacking Ensemble + SHAP|AUC=0.867 cho tái nhập viện 30 ngày|Không|Quần thể rất đặc thù: cao tuổi + T2DM + HF; khó khái quát sang HF chung|
|4|Maese-Calvo et al., 2026, Medical \& Biological Engineering \& Computing|10.1007/s11517-026-03657-2|Registry nông thôn kéo dài 20 năm, N≈5.000|RF, XGBoost, SVM so với Logistic Regression|RF AUC=0.812; baseline LR AUC=0.686|Không|Dữ liệu kéo dài 20 năm có nguy cơ thay đổi phác đồ/case-mix; cần kiểm định ngoài|
|5|Zhang et al., 2024, iScience|10.1016/j.isci.2024.110281|N=2.232 bệnh nhân acute HF; readmission 30 ngày 6.72%|VIF + feature selection + 5-fold CV; LR/RF/CatBoost/LightGBM/XGBoost; SHAP|XGBoost AUC=0.763 (95% CI 0.703–0.824); Acc=70.9%; Sens=66.0%; Spec=71.3%; Brier=0.197|Không|Một trung tâm; chỉ 150 biến cố; nguy cơ leakage ở preprocessing/feature selection chưa được loại trừ rõ; chưa external validation|
|6|Golas et al., 2018, BMC Medical Informatics and Decision Making|10.1186/s12911-018-0620-z|20.301 admissions từ 10.052 bệnh nhân HF, EMR|DNN so với RF, Logistic Regression và LACE|DNN AUC=0.705; Acc=65.4%; Sens=63.8%; Spec=67.1%; Precision=44.8%; LR AUC=0.664|Không|DNN phức tạp nhưng cải thiện AUC nhỏ so với LR; thiếu explainability|
|7|Awan et al., 2019, ESC Heart Failure|10.1002/ehf2.12419|N=10.757 bệnh nhân ≥65 tuổi; readmission/death 30 ngày 23.6%|Class-balanced MLP; Weighted RF/SVM; Logistic Regression|MLP AUC=0.62; AUPRC=0.46; Sens=48%; Spec=70%; LR AUC=0.58|Không|Sensitivity thấp; nhiều FN; chủ yếu dữ liệu hành chính/ICD; thiếu marker lâm sàng sâu|
|8|Pikatza-Huerga et al., 2025, Postgraduate Medical Journal|10.1093/postmj/qgaf102|Bệnh nhân acute HF; 16% readmission, 84% non-readmission|Ensemble ML; SMOTE; so với Cox và Logistic Regression|Ensemble AUC=0.81; Cox AUC=0.58; LR AUC=0.50|Không|Phụ thuộc SMOTE; thiếu tập kiểm định độc lập|
|9|Luo et al., 2024, Scientific Reports|10.1038/s41598-024-67844-7|N=8.396 bệnh nhân HF cao tuổi; 73 đặc trưng|XGBoost/LASSO/RF feature selection + CatBoost + SHAP|AUC=0.836; F1=0.735; Brier=0.165|Không|Một bệnh viện; nguy cơ overfitting; dự báo 1 năm khác bài toán 30 ngày|
|10|Soliman et al., 2023, Journal of Medical Internet Research|10.2196/46934|N=15.612 admissions HF; readmission 35.85%|Deep Learning so với explainable shallow ML + feature engineering|Explainable ML đạt hiệu năng tương đương deep learning và vượt các thang điểm lâm sàng truyền thống|Không|Dự báo 100 ngày, không phải 30 ngày; feature engineering thủ công phức tạp|
|11|Shakya et al., 2025, JMIR Medical Informatics|10.2196/73020|MIMIC-IV; HF; tuổi TB≈73; readmission 30 ngày≈19%|Code-based embeddings vs text-based embeddings; LR/XGBoost/ANN|Code-based embeddings AUROC≈0.65; one-hot baseline≈0.54|Không|Chưa kiểm định đa cơ sở; cần temporal/graph/multimodal modeling; cohort và feature representation khác dự án nhóm|

### A3. Research gaps

|Mã|Khoảng trống (1–2 câu)|Bằng chứng (số # trong A2)|Dự án của nhóm giải quyết bằng cách nào|
|-|-|-|-|
|G1|Khả năng khái quát hóa ra ngoài cơ sở phát triển còn hạn chế; hiệu năng nội bộ cao có thể giảm đáng kể khi chuyển bệnh viện.|#2, #4, #5, #8, #9, #11|Nhóm em giữ Test độc lập ở mức bệnh nhân, báo cáo rõ đây chỉ là internal held-out evaluation và không tuyên bố external validation; nêu external/temporal validation là hướng phát triển.|
|G2|Nhiều mô hình có khả năng dự báo nhưng thiếu khả năng giải thích, đặc biệt giải thích từng bệnh nhân.|#1, #6, #7, #11|Nhóm em dùng SHAP toàn cục bằng bar/beeswarm và SHAP cục bộ bằng waterfall cho TP/FP/FN/TN.|
|G3|Mất cân bằng lớp khiến Accuracy/AUROC đơn thuần có thể gây hiểu nhầm; sensitivity, AUPRC và FN cần được chú ý.|#1, #7, #8|Nhóm em ưu tiên PR-AUC, Sensitivity, F1 và phân tích chi phí FN; threshold được chọn trên Validation thay vì dùng mặc định 0.5.|
|G4|Việc chia dữ liệu và tiền xử lý không chặt chẽ có thể gây leakage, đặc biệt khi một bệnh nhân có nhiều admissions; nhiều bài trong review không mô tả rõ patient-level separation.|#5, #6, #11|Nhóm em chia Train/Validation/Test theo `subject_id`; mọi admission của cùng bệnh nhân chỉ thuộc một tập; imputation/scaling/OHE chỉ fit trên Train.|
|G5|Phần lớn nghiên cứu tập trung discrimination; calibration, uncertainty, subgroup fairness, error analysis và clinical utility ít được báo cáo đồng thời.|#1–#11; #5 và #9 có báo Brier nhưng chưa thấy nghiên cứu nào trong ma trận đánh giá đầy đủ fairness + error analysis + DCA|Nhóm em báo cáo bootstrap 95% CI, calibration curve/intercept/slope, Brier, fairness theo gender/age/race, error analysis và Decision Curve Analysis.|

### A4. Thẩm định 1 bài quan trọng nhất trong A2 bằng PROBAST+AI

**Bài được thẩm định:** Zhang et al. (2024), *Explainable machine learning for predicting 30-day readmission in acute heart failure patients*, bài số 5 trong bảng A2.

Nhóm chọn bài này vì hai nghiên cứu cùng sử dụng XGBoost và SHAP để dự báo tái nhập viện trong 30 ngày. Zhang và cộng sự nghiên cứu bệnh nhân suy tim cấp với kết cục tái nhập viện ngoài kế hoạch. Nghiên cứu của nhóm xét các lượt nhập viện có chẩn đoán suy tim và ghi nhận tái nhập viện do mọi nguyên nhân. Vì vậy, nhóm đối chiếu các chỉ số ở mức mô tả.

|Miền|Nguy cơ sai lệch (thấp / cao / không rõ)|Căn cứ (trích dẫn hoặc số trang trong bài)|
|-|-|-|
|Người tham gia và nguồn dữ liệu|Thấp|2.232 bệnh nhân AHF, tiêu chí chọn/loại và thời gian thu thập 2013–2021 được mô tả rõ.<br />STAR Methods, tr.11|
|Biến dự báo|Thấp|Predictors gồm nhân khẩu học, tiền sử, thuốc, xét nghiệm và siêu âm tim; biến thiếu <30% được giữ và điền bằng KNN.<br />STAR Methods, tr.12|
|Kết cục|Không rõ|Outcome là tái nhập viện ngoài kế hoạch trong 30 ngày; có 150/2.232 ca tái nhập viện (6,72%). Tuy nhiên bài chưa làm rõ cách ghi nhận readmission ngoài hệ thống.<br />Results, tr.2|
|Phân tích|Cao|Chỉ có 150 biến cố nhưng còn 43 predictors; bài không nói rõ KNN imputation và feature selection có chỉ thực hiện trên Train hay không. SMOTE + 5-fold CV cũng chưa mô tả đủ để loại trừ leakage.<br />STAR Methods, tr.12|

Nguy cơ sai lệch tổng thể: CAO, chủ yếu do miền Phân tích.

Tính áp dụng cho bài toán của nhóm em: Khá cao vì cùng dự báo tái nhập viện 30 ngày, cùng dùng XGBoost và SHAP. Tuy nhiên không thể so sánh trực tiếp vì bài nghiên cứu acute HF, tỷ lệ readmission chỉ 6,72%, bộ biến khác và chưa có external validation. Tác giả cũng thừa nhận khả năng khái quát hóa cần được kiểm chứng thêm.

## B. Kết quả thực nghiệm

### B1. Kết quả hiện có

**So sánh trên cùng tập Validation**

| Mô hình | ROC-AUC | PR-AUC | F1 tại ngưỡng đã chọn |
| --- | ---: | ---: | ---: |
| Logistic Regression | 0,6586 | 0,4063 | 0,4424 |
| XGBoost sau tối ưu | 0,6577 | 0,4076 | 0,4430 |

Trên cùng tập Validation, XGBoost cao hơn Logistic Regression 0,0013 về PR-AUC và 0,0006 về F1. Logistic Regression cao hơn XGBoost 0,0009 về ROC-AUC. Như vậy, hiệu năng của hai mô hình rất gần nhau. Nhóm chọn XGBoost để phân tích sâu vì ưu tiên PR-AUC và có thể dùng TreeSHAP để giải thích từng dự đoán. Nếu ưu tiên mô hình đơn giản, dễ triển khai và dễ diễn giải hệ số, Logistic Regression cũng là một lựa chọn phù hợp.

|Mô hình|Tập đánh giá (cách chia, n)|Metric chính (giá trị, 95% CI nếu có)|Metric phụ|Nguồn số liệu (file / notebook / W\&B)|
|-|-|-|-|-|
|Baseline 1 (Mốc 2) — Logistic Regression|Validation; patient-level split; n=14.010 admissions, 5.745 patients; prevalence≈25.0%|ROC-AUC=0.6586; 95% CI: chưa tính cho baseline|PR-AUC=0.4063; tại threshold 0.50: Sens=0.0991, Spec=0.9762, Precision=0.5812, F1=0.1693; best F1 tại threshold 0.21: Sens=0.6957, Spec=0.5167, F1=0.4424|`03_train_baseline.py`; kết quả Validation|
|Mô hình đề xuất (Mốc 3) — Tuned XGBoost|Final Test; patient-level holdout; n=14.011 admissions, 5.727 patients; prevalence=24.99%; threshold=0.30 khóa từ Validation|ROC-AUC=0.6633 \[0.6492–0.6772]; PR-AUC=0.4143 \[0.3831–0.4459]|Sens=0.6519 \[0.6282–0.6746]; Spec=0.5707 \[0.5569–0.5852]; Precision=0.3360; NPV=0.8311; F1=0.4435; Accuracy=0.5910; Brier=0.1791; calibration slope=1.0102; intercept=-0.3749|`07_tune_xgboost.py`, `09_final_test_xgboost.py`, `10_evaluate_ci_calibration.py`; `xgboost_final_test_metrics_95ci.csv`|

### B2. Ablation (Mốc 3)

**Trạng thái: Đã hoàn thành.** Nhóm huấn luyện lại XGBoost cho cấu hình đầy đủ 41 biến và 6 cấu hình lần lượt bỏ một nhóm đặc trưng. Tất cả cấu hình dùng cùng tập Train, bộ siêu tham số và ngưỡng cảnh báo 0,30. Danh sách biến bị loại trong từng cấu hình được ghi ở cột `removed_columns` của tệp `ablation_rerun.csv`.

**Bảng B2. Kết quả ablation trên tập Validation trong lần chạy lại**

| Cấu hình | Số biến trước mã hóa | ROC-AUC | AP | Δ AP | F1 ở ngưỡng 0,30 |
|---|---:|---:|---:|---:|---:|
| Đầy đủ | 41 | 0,6572 | 0,4074 | — | 0,4394 |
| Bỏ tiền sử nhập viện | 34 | 0,6245 | 0,3429 | −0,0645 | 0,4262 |
| Bỏ xét nghiệm | 30 | 0,6495 | 0,4008 | −0,0066 | 0,4370 |
| Bỏ nhân khẩu học | 36 | 0,6540 | 0,4055 | −0,0019 | 0,4383 |
| Bỏ bệnh đồng mắc | 34 | 0,6576 | 0,4070 | −0,0004 | 0,4419 |
| Bỏ thông tin nhập/xuất viện | 35 | 0,6495 | 0,3988 | −0,0086 | 0,4360 |
| Bỏ thuốc | 36 | 0,6578 | 0,4076 | +0,0002 | 0,4410 |

AP là Average Precision. Δ AP bằng AP của cấu hình bỏ nhóm trừ AP của cấu hình đầy đủ trong cùng lần chạy, tính trước khi làm tròn.

**Nhận xét.** Tiền sử nhập viện là nhóm có mức giảm AP lớn nhất khi bị loại bỏ (−0,0645). Hai nhóm có mức giảm lớn tiếp theo là thông tin nhập/xuất viện (−0,0086) và xét nghiệm (−0,0066).

**Đối chiếu với lần đánh giá chính thức.** Trong lần ablation ban đầu, cấu hình đầy đủ đạt AP 0,4070 trên Validation và F1 0,4404 trên Test. Các số liệu tương ứng của lần đánh giá chính thức là 0,4076 và 0,4435. Do không còn mã nguồn của phiên ablation ban đầu, nhóm chưa xác định được dòng `Full model` khi đó được tạo bằng cách nào hoặc vì sao có chênh lệch.

Trong lần chạy lại được trình bày ở bảng B2, nhóm huấn luyện lại cả cấu hình đầy đủ. Khi đối chiếu trên Test, cấu hình này và script `09_final_test_xgboost.py` chạy riêng cho cùng F1 = 0,4419 tại ngưỡng 0,30.

**Minh chứng:** `15_run_ablation.py`, `ablation_rerun.csv` và `final_test_script09_rerun.csv`.

#### B2.1. Phân tích và lựa chọn đặc trưng bổ sung (Feature Selection)

**Trạng thái: Đã hoàn thành thực nghiệm bổ sung.**

Sau khi thực hiện Ablation Study theo từng nhóm đặc trưng, nhóm tiếp tục khảo sát mức độ đóng góp của từng biến đầu vào và khả năng rút gọn bộ đặc trưng của mô hình XGBoost. Mục tiêu của thực nghiệm là giảm số lượng biến cần thu thập, đơn giản hóa mô hình và duy trì hiệu năng dự báo nguy cơ tái nhập viện trong 30 ngày.

Các phương pháp được khảo sát bao gồm phân tích tương quan Spearman, đánh giá sự thay đổi hiệu năng khi loại từng biến, loại nhóm biến chỉ báo sử dụng thuốc và lựa chọn đặc trưng dựa trên mức độ quan trọng của SHAP.

Trong toàn bộ quá trình thực nghiệm, nhóm giữ nguyên bộ dữ liệu, cách chia tập theo bệnh nhân, bộ siêu tham số XGBoost đã lựa chọn và ngưỡng cảnh báo 0,30. Việc tính hệ số tương quan và xếp hạng SHAP được thực hiện trên tập Train. Các cấu hình ứng viên được đánh giá trên Validation trước khi thực hiện so sánh bổ sung trên Test.

##### B2.1.1. Phân tích tương quan giữa các đặc trưng

Nhóm sử dụng hệ số tương quan Spearman để khảo sát mối liên hệ đơn điệu giữa 34 biến dạng số và nhị phân trên tập Train, tương ứng với 561 cặp đặc trưng. Ngưỡng xác định tương quan mạnh được lựa chọn là $|\rho| \ge 0,8$.

Kết quả ghi nhận hai cặp đặc trưng có hệ số tương quan tuyệt đối vượt ngưỡng đã lựa chọn. Trong mỗi cặp, nhóm ưu tiên giữ lại đặc trưng có giá trị Mean Absolute SHAP cao hơn trên tập Train.

| Đặc trưng được giữ lại | Đặc trưng bị loại | Hệ số Spearman (ρ) |
|---|---|---:|
| `prior_admissions_90d` | `days_since_last_discharge` | -0,8434 |
| `prior_admissions` | `prior_hf_admissions` | 0,8236 |

![Ma trận tương quan Spearman trên tập Train](Spearman_Train.png)

*Hình B2.1. Ma trận tương quan Spearman giữa các đặc trưng dạng số và nhị phân trên tập Train.*

Cặp `prior_admissions_90d` và `days_since_last_discharge` có tương quan âm mạnh, phản ánh xu hướng bệnh nhân có nhiều lần nhập viện trong 90 ngày gần đây thường có khoảng thời gian ngắn hơn kể từ lần xuất viện trước. Trong khi đó, `prior_admissions` và `prior_hf_admissions` có tương quan dương mạnh do số lần nhập viện liên quan đến suy tim là một phần trong tổng số lần nhập viện trước đó.

Sau khi loại hai biến có mức đóng góp SHAP thấp hơn trong từng cặp, số lượng biến đầu vào giảm từ 41 xuống 39. Average Precision (AP) trên Validation tăng nhẹ từ 0,40709 lên 0,40749. Kết quả cho thấy có thể rút gọn một phần bộ đặc trưng mà vẫn duy trì hiệu năng dự báo trong lần thực nghiệm này.

**Minh chứng thực nghiệm:** [correlation.csv](correlation.csv).

##### B2.1.2. Đánh giá mức độ đóng góp của từng đặc trưng

Để đánh giá ảnh hưởng của từng đặc trưng đến hiệu năng dự báo, nhóm lần lượt loại từng biến trong bộ 41 biến đầu vào và huấn luyện lại mô hình XGBoost trên cùng tập Train. Trong mỗi lần thực nghiệm, chỉ một biến được loại bỏ, các biến còn lại và bộ siêu tham số được giữ nguyên.

Mức thay đổi Average Precision trên Validation được xác định theo công thức:

$$
\Delta AP_i = AP_{-i} - AP_{full}
$$

Trong đó:

- $AP_{full}$ là Average Precision của mô hình sử dụng đầy đủ 41 biến.
- $AP_{-i}$ là Average Precision của mô hình sau khi loại đặc trưng thứ $i$.
- $\Delta AP_i < 0$ cho thấy hiệu năng dự báo giảm sau khi loại đặc trưng.
- $\Delta AP_i > 0$ cho thấy hiệu năng dự báo tăng sau khi loại đặc trưng trong lần thực nghiệm tương ứng.

Một số kết quả tiêu biểu được trình bày trong bảng dưới đây.

| Đặc trưng bị loại | Ý nghĩa | ΔAP trên Validation |
|---|---|---:|
| `prior_admissions_1y` | Số lần nhập viện trong một năm trước | -0,006663 |
| `discharge_location` | Nơi tiếp nhận bệnh nhân sau xuất viện | -0,006303 |
| `age` | Tuổi bệnh nhân | -0,001099 |
| `hemoglobin_last` | Nồng độ Hemoglobin lần cuối | -0,000894 |
| `race` | Chủng tộc được ghi nhận | -0,000805 |
| `copd` | Bệnh phổi tắc nghẽn mạn tính | +0,000580 |
| `prior_admissions_90d` | Số lần nhập viện trong 90 ngày trước | +0,001124 |
| `sodium_last` | Nồng độ Natri lần cuối | +0,001725 |

Kết quả cho thấy `prior_admissions_1y` và `discharge_location` là hai đặc trưng có mức suy giảm AP lớn khi bị loại khỏi mô hình. Điều này cho thấy vai trò của tiền sử sử dụng dịch vụ y tế và thông tin xuất viện đối với khả năng dự báo tái nhập viện.

Một số đặc trưng có giá trị SHAP cao nhưng khi bị loại riêng lẻ lại làm AP tăng nhẹ, điển hình là `prior_admissions_90d`. Hiện tượng này có thể liên quan đến sự chồng lấp thông tin giữa các biến tiền sử nhập viện và khả năng thay thế thông tin của các đặc trưng còn lại sau khi mô hình được huấn luyện lại.

Nhóm tiếp tục thử nghiệm phương án chỉ giữ lại 15 đặc trưng mà việc loại riêng từng biến làm AP giảm. Sau khi huấn luyện lại, cấu hình này đạt AP bằng 0,40148 trên Validation, thấp hơn mức 0,40709 của mô hình đầy đủ.

Kết quả cho thấy ảnh hưởng của việc loại đồng thời nhiều đặc trưng không thể được suy ra trực tiếp từ kết quả loại riêng từng biến do sự tương tác và bổ sung thông tin giữa các đặc trưng.

**Minh chứng thực nghiệm:** [feature_checks.csv](feature_checks.csv).

##### B2.1.3. Lựa chọn đặc trưng dựa trên SHAP

Nhóm sử dụng SHAP để định lượng mức độ đóng góp của từng đặc trưng vào dự báo của mô hình XGBoost trên tập Train. Việc xếp hạng được thực hiện trên 41 biến gốc nhằm phục vụ quá trình lựa chọn đặc trưng đầu vào.

Đối với các biến phân loại được mã hóa bằng One-Hot Encoding, nhóm tổng hợp giá trị SHAP của các cột thuộc cùng một biến gốc trên từng lượt nhập viện trước khi tính trung bình giá trị tuyệt đối.

Mức độ quan trọng của đặc trưng thứ $j$ được xác định theo công thức:

$$
I_j = \frac{1}{N}\sum_{i=1}^{N}|\phi_{ij}|
$$

Trong đó, $N$ là số lượt nhập viện được sử dụng để tính SHAP trên tập Train và $\phi_{ij}$ là giá trị SHAP của đặc trưng gốc thứ $j$ tại lượt nhập viện thứ $i$ sau khi tổng hợp các cột mã hóa tương ứng.

Mười đặc trưng có mức đóng góp cao nhất được trình bày trong bảng dưới đây.

| Thứ hạng | Đặc trưng | Ý nghĩa | Mean Absolute SHAP |
|---:|---|---|---:|
| 1 | `prior_admissions_1y` | Số lần nhập viện trong một năm trước | 0,2174 |
| 2 | `prior_admissions_90d` | Số lần nhập viện trong 90 ngày trước | 0,1294 |
| 3 | `hemoglobin_last` | Hemoglobin lần cuối | 0,0875 |
| 4 | `sodium_last` | Natri lần cuối | 0,0565 |
| 5 | `prior_admissions` | Tổng số lần nhập viện trước đó | 0,0556 |
| 6 | `race` | Chủng tộc được ghi nhận | 0,0484 |
| 7 | `bun_last` | Nitơ urê máu lần cuối | 0,0469 |
| 8 | `discharge_location` | Nơi tiếp nhận sau xuất viện | 0,0454 |
| 9 | `wbc_last` | Số lượng bạch cầu lần cuối | 0,0437 |
| 10 | `creatinine_last` | Creatinine lần cuối | 0,0415 |

![Top 20 đặc trưng theo SHAP trên tập Train](SHAP_Top20_Train.png)

*Hình B2.2. Hai mươi đặc trưng có mức độ quan trọng cao nhất theo Mean Absolute SHAP trên tập Train.*

Dựa trên thứ hạng SHAP, nhóm lần lượt xây dựng các bộ đặc trưng gồm Top 10, Top 15, Top 20, Top 25, Top 30 và Top 35. Mỗi bộ đặc trưng được sử dụng để huấn luyện lại mô hình XGBoost với cùng bộ siêu tham số đã lựa chọn.

Ngoài ra, nhóm thực hiện thêm phương án loại năm biến chỉ báo sử dụng thuốc nhằm đánh giá ảnh hưởng của nhóm biến này đến hiệu năng dự báo.

**Minh chứng thực nghiệm:**

- [shap_train.csv](shap_train.csv)
- [selected.csv](selected.csv)

##### B2.1.4. So sánh các phương pháp lựa chọn đặc trưng trên Validation

Các phương pháp lựa chọn đặc trưng được thực hiện độc lập trên bộ 41 biến đầu vào ban đầu. Nhóm giữ nguyên cách chia dữ liệu, bộ siêu tham số XGBoost và random seed 42. Average Precision được sử dụng làm tiêu chí chính để lựa chọn cấu hình rút gọn.

| Phương pháp | Số biến gốc | Sau mã hóa | ROC-AUC | AP | F1-score |
|---|---:|---:|---:|---:|---:|
| XGBoost đầy đủ | 41 | 111 | 0,6580 | 0,40709 | 0,4401 |
| Lọc tương quan Spearman | 39 | 109 | 0,6575 | 0,40749 | 0,4414 |
| Loại 5 biến chỉ báo thuốc | 36 | 106 | 0,6575 | 0,40712 | 0,4412 |
| Lựa chọn theo đóng góp từng biến | 15 | 77 | 0,6515 | 0,40148 | 0,4394 |
| Top 10 SHAP | 10 | 54 | 0,6524 | 0,40034 | 0,4375 |
| Top 15 SHAP | 15 | 67 | 0,6558 | 0,40497 | 0,4396 |
| **Top 20 SHAP** | **20** | **82** | **0,6570** | **0,40752** | **0,4402** |
| Top 25 SHAP | 25 | 91 | 0,6575 | 0,40635 | 0,4437 |
| Top 30 SHAP | 30 | 96 | 0,6579 | 0,40661 | 0,4416 |
| Top 35 SHAP | 35 | 105 | 0,6576 | 0,40646 | 0,4415 |

![Average Precision theo số lượng đặc trưng](AP_Validation.png)

*Hình B2.3. Sự thay đổi Average Precision trên Validation theo số lượng đặc trưng được lựa chọn bằng SHAP.*

Trong chín phương án rút gọn được khảo sát, cấu hình Top 20 SHAP đạt AP cao nhất trên Validation với giá trị 0,40752, cao hơn 0,00043 so với mô hình đầy đủ.

Khi số lượng đặc trưng giảm xuống 10 hoặc 15 biến theo thứ hạng SHAP, hiệu năng dự báo có xu hướng suy giảm. Việc tăng số lượng đặc trưng từ 20 lên 25, 30 hoặc 35 biến cũng chưa làm AP tăng thêm trong lần thực nghiệm này.

Mặc dù cấu hình Top 25 SHAP đạt F1-score cao nhất trong bảng so sánh, nhóm lựa chọn Top 20 SHAP dựa trên tiêu chí AP đã xác định, đồng thời xem xét khả năng giảm số lượng biến đầu vào.

**Minh chứng thực nghiệm:** [comparison.csv](comparison.csv).

##### B2.1.5. Danh sách 20 đặc trưng được lựa chọn

Sau khi đánh giá các cấu hình trên Validation, nhóm lựa chọn bộ 20 đặc trưng có thứ hạng SHAP cao nhất để thực hiện đánh giá bổ sung trên Test.

| STT | Đặc trưng | Ý nghĩa |
|---:|---|---|
| 1 | `prior_admissions_1y` | Số lần nhập viện trong một năm trước |
| 2 | `prior_admissions_90d` | Số lần nhập viện trong 90 ngày trước |
| 3 | `hemoglobin_last` | Hemoglobin lần cuối |
| 4 | `sodium_last` | Natri lần cuối |
| 5 | `prior_admissions` | Tổng số lần nhập viện trước đó |
| 6 | `race` | Chủng tộc được ghi nhận |
| 7 | `bun_last` | Nitơ urê máu lần cuối |
| 8 | `discharge_location` | Nơi tiếp nhận sau xuất viện |
| 9 | `wbc_last` | Số lượng bạch cầu lần cuối |
| 10 | `creatinine_last` | Creatinine lần cuối |
| 11 | `los_days` | Thời gian nằm viện |
| 12 | `n_unique_drugs` | Số loại thuốc khác nhau |
| 13 | `platelet_last` | Số lượng tiểu cầu lần cuối |
| 14 | `admission_type` | Loại hình nhập viện |
| 15 | `n_procedures` | Số thủ thuật |
| 16 | `days_since_last_discharge` | Số ngày kể từ lần xuất viện trước |
| 17 | `prior_admissions_30d` | Số lần nhập viện trong 30 ngày trước |
| 18 | `calcium_last` | Canxi lần cuối |
| 19 | `age` | Tuổi bệnh nhân |
| 20 | `admission_location` | Nguồn tiếp nhận bệnh nhân |

Bộ đặc trưng được lựa chọn bao gồm các thông tin về tiền sử nhập viện, kết quả xét nghiệm, đặc điểm nhân khẩu học, quá trình điều trị và thông tin nhập/xuất viện.

Biến `race` vẫn nằm trong bộ đặc trưng được lựa chọn. Do đó, việc đánh giá sự khác biệt về hiệu năng giữa các nhóm bệnh nhân và xem xét nguy cơ sai lệch liên quan đến biến này vẫn cần được duy trì trong các nghiên cứu tiếp theo.

**Minh chứng thực nghiệm:** [selected.csv](selected.csv).

##### B2.1.6. So sánh mô hình đầy đủ và mô hình rút gọn trên Test

Sau khi lựa chọn cấu hình Top 20 SHAP trên Validation, nhóm thực hiện đánh giá bổ sung trên tập Test gồm 14.011 lượt nhập viện của 5.727 bệnh nhân. Hai cấu hình được huấn luyện lại trong cùng thí nghiệm, sử dụng cùng bộ siêu tham số XGBoost và ngưỡng cảnh báo 0,30.

| Chỉ số | XGBoost đầy đủ | XGBoost Top 20 SHAP |
|---|---:|---:|
| Số biến đầu vào | 41 | 20 |
| Số đặc trưng sau mã hóa | 111 | 82 |
| ROC-AUC | 0,6633 | 0,6645 |
| Average Precision | 0,41428 | 0,41427 |
| Sensitivity | 64,79% | 65,11% |
| Specificity | 57,01% | 57,07% |
| Precision | 33,43% | 33,57% |
| F1-score | 0,4411 | 0,4430 |
| Brier Score | 0,17915 | 0,17907 |
| Net Benefit tại ngưỡng 0,30 | 0,02375 | 0,02475 |
| True Positive (TP) | 2.269 | 2.280 |
| False Positive (FP) | 4.518 | 4.511 |
| False Negative (FN) | 1.233 | 1.222 |
| True Negative (TN) | 5.991 | 5.998 |

**Nhận xét:**

- Số biến đầu vào giảm 51,22%, từ 41 xuống 20 biến.
- Số đặc trưng sau mã hóa giảm 26,13%, từ 111 xuống 82 đặc trưng.
- ROC-AUC tăng nhẹ từ 0,6633 lên 0,6645.
- Average Precision gần như được giữ nguyên, với mức chênh lệch tuyệt đối khoảng 0,00001.
- Sensitivity tăng 0,32 điểm phần trăm.
- Số lượt tái nhập viện được phát hiện đúng tăng thêm 11 lượt, đồng thời số cảnh báo dương tính giả giảm 7 lượt.
- Brier Score giảm nhẹ từ 0,17915 xuống 0,17907.
- Net Benefit tại ngưỡng 0,30 tăng từ 0,02375 lên 0,02475.

Kết quả cho thấy tiềm năng rút gọn bộ đặc trưng đầu vào trong khi duy trì hiệu năng dự báo gần với mô hình đầy đủ. Tuy nhiên, mức chênh lệch giữa hai cấu hình tương đối nhỏ và chưa được kiểm định về ý nghĩa thống kê.

**Minh chứng thực nghiệm:** [comparison.csv](comparison.csv).

##### B2.1.7. Kiểm tra độ ổn định của mô hình rút gọn

Để đánh giá mức độ phụ thuộc của kết quả vào tính ngẫu nhiên trong quá trình huấn luyện, nhóm giữ nguyên danh sách 20 đặc trưng đã lựa chọn và huấn luyện lại hai cấu hình với ba random seed khác nhau. Cách chia Train, Validation và Test được giữ cố định.

| Random seed | AP Validation – 41 biến | AP Validation – 20 biến | Chênh lệch AP |
|---:|---:|---:|---:|
| 42 | 0,40709 | 0,40752 | +0,00043 |
| 123 | 0,40694 | 0,40678 | -0,00016 |
| 2026 | 0,40726 | 0,40668 | -0,00058 |
| **Trung bình** | **0,40710** | **0,40699** | **-0,00011** |

Cấu hình Top 20 SHAP đạt AP cao hơn mô hình đầy đủ tại seed 42 và thấp hơn tại hai seed còn lại. AP trung bình của hai cấu hình có mức chênh lệch nhỏ, khoảng 0,00011.

Kết quả chưa cho thấy sự cải thiện hiệu năng ổn định của mô hình rút gọn qua các random seed. Thực nghiệm này đánh giá độ ổn định của quá trình huấn luyện với bộ đặc trưng đã cố định. Độ ổn định của chính quá trình lựa chọn đặc trưng trên các cách chia dữ liệu khác nhau chưa được khảo sát.

**Minh chứng thực nghiệm:** [stability.csv](stability.csv).

##### B2.1.8. Đối chiếu với kết quả đánh giá chính thức

Trong quá trình thực hiện nghiên cứu, nhóm tiến hành các phiên thực nghiệm độc lập nhằm đánh giá mô hình chính thức, kiểm tra khả năng tái lập và khảo sát khả năng rút gọn bộ đặc trưng. Kết quả của từng phiên được lưu riêng nhằm bảo đảm khả năng truy vết.

| Phiên thực nghiệm | Số biến | F1 trên Test | Tệp kết quả |
|---|---:|---:|---|
| Final Test chính thức | 41 | 0,4435 | [xgboost_final_test_results.csv](xgboost_final_test_results.csv) |
| Ablation ban đầu – Full model | 41 | 0,4404 | [ablation_results_full.csv](ablation_results_full.csv) |
| Ablation chạy lại – Full model | 41 | 0,4419 | [ablation_rerun.csv](ablation_rerun.csv) |
| Script 09 chạy lại | 41 | 0,4419 | [final_test_script09_rerun.csv](final_test_script09_rerun.csv) |
| Feature Selection – Full model | 41 | 0,4411 | [comparison.csv](comparison.csv) |
| Feature Selection – Top 20 SHAP | 20 | 0,4430 | [comparison.csv](comparison.csv) |

Cấu hình đầy đủ trong thí nghiệm Feature Selection được huấn luyện lại để làm mốc so sánh nội bộ với các cấu hình rút gọn. Nhóm sử dụng kết quả của hai mô hình trong cùng phiên thực nghiệm để đánh giá ảnh hưởng của việc lựa chọn đặc trưng.

Kết quả Final Test chính thức tại mục B1 vẫn được giữ nguyên với F1 bằng 0,4435. Nguyên nhân chính xác của sự chênh lệch giữa các phiên thực nghiệm chưa được xác định đầy đủ.

Do tập Test đã được sử dụng trong đánh giá chính thức trước đó, kết quả Feature Selection trên Test được xem là phân tích bổ sung mang tính khám phá. Cấu hình rút gọn cần được xác thực thêm trên dữ liệu độc lập trước khi xem xét thay thế mô hình chính thức.

##### B2.1.9. Kết luận về lựa chọn đặc trưng

Thông qua phân tích tương quan Spearman, đánh giá đóng góp từng biến và xếp hạng đặc trưng bằng SHAP, nhóm xác định được một cấu hình gồm 20 biến đầu vào có hiệu năng dự báo gần với mô hình đầy đủ trên bộ dữ liệu hiện tại.

Việc giảm 51,22% số biến đầu vào cho thấy tiềm năng đơn giản hóa quy trình thu thập dữ liệu và triển khai mô hình. Tuy nhiên, kết quả kiểm tra với ba random seed chưa cung cấp bằng chứng về sự cải thiện hiệu năng ổn định. Nhóm tiếp tục sử dụng mô hình XGBoost đầy đủ làm mô hình chính thức và đề xuất Top 20 SHAP như một cấu hình rút gọn tiềm năng cho các nghiên cứu tiếp theo.

##### B2.1.10. Mã nguồn và minh chứng thực nghiệm

| Tệp | Nội dung |
|---|---|
| [16_feature_selection.py](../src/16_feature_selection.py) | Mã nguồn thực nghiệm lựa chọn đặc trưng |
| [comparison.csv](comparison.csv) | So sánh các cấu hình trên Validation và Test |
| [correlation.csv](correlation.csv) | Hệ số tương quan Spearman của 561 cặp đặc trưng |
| [feature_checks.csv](feature_checks.csv) | Kết quả đánh giá khi lần lượt loại từng đặc trưng |
| [shap_train.csv](shap_train.csv) | Thứ hạng SHAP của 41 biến gốc trên Train |
| [selected.csv](selected.csv) | Danh sách 20 biến được giữ lại và 21 biến bị loại |
| [stability.csv](stability.csv) | Kết quả kiểm tra độ ổn định với ba random seed |
| [Spearman_Train.png](Spearman_Train.png) | Ma trận tương quan Spearman |
| [SHAP_Top20_Train.png](SHAP_Top20_Train.png) | Biểu đồ 20 đặc trưng quan trọng nhất trên Train |
| [AP_Validation.png](AP_Validation.png) | Biểu đồ AP trên Validation theo số lượng đặc trưng |

### B3. Đối chiếu với y văn

Mô hình cuối của nhóm em đạt ROC-AUC=0.6633, PR-AUC=0.4143, Sensitivity=65.19%, Specificity=57.07% và Accuracy=59.10%.

So với bài #5 Zhang et al. 2024, XGBoost của bài báo đạt AUC=0.763, Accuracy=70.9%, Sensitivity=66.0%, Specificity=71.3%. Mô hình của nhóm em có sensitivity gần tương đương nhưng discrimination, specificity và accuracy thấp hơn. Tuy nhiên phép so sánh **không công bằng** vì bài #5 dùng acute HF, prevalence chỉ 6.72%, có nhiều biến siêu âm/EF và cách chọn feature khác.

So với bài #6 Golas et al. 2018, DNN đạt AUC=0.705, Accuracy=65.4%, Sensitivity=63.8%, Specificity=67.1%; Logistic Regression của bài này AUC=0.664. AUC của XGBoost nhóm em (0.6633) gần với Logistic Regression trong bài #6 nhưng thấp hơn DNN. Phép so sánh **không công bằng** vì dataset, feature set, model architecture, threshold và cách chia dữ liệu khác nhau.

So với bài #11 Shakya et al. 2025, cùng sử dụng MIMIC-IV và outcome 30-day HF readmission, code-based embeddings đạt AUROC≈0.65. Mô hình nhóm em đạt AUROC=0.6633, nhỉnh hơn về AUROC. Tuy nhiên nhóm em vẫn **không kết luận mô hình tốt hơn trực tiếp** vì cohort definition, prevalence (≈19% so với 25%), cách biểu diễn feature và protocol đánh giá khác nhau.

Kết luận đối chiếu: mô hình của nhóm em nằm trong vùng hiệu năng thường gặp của các nghiên cứu tái nhập viện suy tim, có kết quả nội bộ ổn định nhưng chưa đạt mức tốt nhất trong y văn. Điểm mạnh của dự án nằm ở patient-level leakage control, calibration, bootstrap CI, SHAP, fairness, error analysis và DCA được thực hiện đồng thời.

### B4. Timeline đến khi hoàn thành

|Việc|Phụ trách (MSSV / vai trò)|Mốc (M3 tuần 10 · M4 tuần 12 · Final tuần 15)|Ngày dự kiến|Trạng thái (Chưa / Đang / Xong + bằng chứng)|
|-|-|-|-|-|
|Hoàn thành model comparison, tuning XGBoost, chọn threshold|20233815 + 20233749 — đồng thực hiện|M3 tuần 10|08/11/2026|Xong — `03` đến `09`, Validation/Test results|
|95% CI + calibration|20233815 + 20233749 — đồng thực hiện|M3 tuần 10|08/11/2026|Xong — `10_evaluate_ci_calibration.py`|
|SHAP global/local|20233815 + 20233749 — đồng thực hiện|M3 tuần 10|08/11/2026|Xong — `11_shap_final_xgboost.py`|
|Fairness + error analysis|20233815 + 20233749 — đồng thực hiện|M3 tuần 10|08/11/2026|Xong — `12_fairness_analysis.py`, `13_error_analysis.py`|
|Decision Curve Analysis|20233815 + 20233749 — đồng thực hiện|M3 tuần 10|08/11/2026|Xong — `14_decision_curve_analysis.py`; Net Benefit tại 0.30 = 0.02496|
|Hoàn thiện FAIR: data dictionary, checksum, datasheet|20233815 + 20233749 — đồng thực hiện|M4 tuần 12|22/11/2026 — dự kiến theo lịch làm việc của nhóm|Xong — `data_dictionary.csv`, `datasheet.md`, SHA-256 của `hf_model_dataset_final.csv.gz` đã được tạo và lưu đầy đủ trong `checksums.txt`.|
|Điền checklist TRIPOD+AI chính thức|20233815 + 20233749 — đồng thực hiện|M4 tuần 12|22/11/2026 — dự kiến theo lịch làm việc của nhóm|Xong — `Phụ lục FAIR, TRIPOD+AI và PROBAST+AI trong thư mục report/`, 52/52 tiểu mục đã được điền trạng thái|
|Audit PROBAST+AI cuối|20233815 + 20233749 — đồng thực hiện|M4 tuần 12|22/11/2026 — dự kiến|Xong — đã hoàn thiện 4 miền PROBAST+AI và dẫn chứng theo file/dòng code|
| Chuẩn bị slide thuyết trình | 20233749 phụ trách trình bày, 20233815 đối chiếu số liệu | Final | 03/12 và 07/12/2026 | Đã commit slide ngày 03/12 và cập nhật ngày 07/12 trên nhánh `gd5-proposed-model`. |
| Hoàn thiện tài liệu final theo góp ý của giảng viên | 20233749 phụ trách tài liệu, 20233815 kiểm tra công thức và số liệu | Final | Trước ngày nộp final | Đang cập nhật bìa ẩn danh, tên file slide, báo cáo Word IEEE, tài liệu tham khảo và checklist. |
| Kiểm tra khả năng tái lập và mở PR final | 20233815 phụ trách kiểm tra mã, hai thành viên rà soát bộ tệp nộp | Final | Trước ngày nộp final | Cập nhật kết quả của `validate_submission.py`, `review_project.py` và đường dẫn PR sau khi hoàn tất. |

### B5. Các hạn chế còn lại

- Mô hình mới được đánh giá nội bộ trên MIMIC-IV. Khả năng áp dụng cho bệnh viện khác hoặc giai đoạn thời gian khác cần được kiểm chứng thêm.
- Ở ngưỡng cảnh báo 0,30, mô hình phát hiện 65,19% lượt thực sự tái nhập viện. Trong số các lượt được cảnh báo, 33,60% thực sự tái nhập viện.
- Độ nhạy ở nhóm từ 85 tuổi trở lên là 55,43%. Trong nhóm có thông tin chủng tộc ghi là `Unknown`, mô hình phát hiện 3 trong 37 lượt tái nhập viện. Số biến cố ít làm ước lượng ở nhóm này kém chính xác.
- Nhóm đã hoàn thành ablation cho 6 nhóm đặc trưng. Trong lần kiểm tra tái lập, cấu hình đầy đủ và script đánh giá cuối cho cùng F1 trên Test. Nguyên nhân chênh lệch ở lần chạy ban đầu vẫn chưa được xác minh. Bảng B2 trình bày số liệu và các tệp minh chứng.

## C. Tự đánh giá dự án theo FAIR, TRIPOD+AI và PROBAST+AI

### C1. FAIR — dữ liệu

Ethics/IRB: MIMIC-IV là cơ sở dữ liệu đã được khử định danh.

Việc thu thập thông tin bệnh nhân và xây dựng nguồn dữ liệu MIMIC-IV đã được Institutional Review Board của Beth Israel Deaconess Medical Center xem xét; yêu cầu informed consent được miễn đối với việc tạo và chia sẻ nguồn dữ liệu nghiên cứu. Nhóm em thực hiện phân tích thứ cấp trên dữ liệu đã khử định danh thông qua credentialed access của PhysioNet.

|Mục|Trả lời|Bằng chứng|
|-|-|-|
|Nguồn, phiên bản, ngày tải; checksum file dùng để huấn luyện|Nhóm em sử dụng MIMIC-IV Clinical Database v3.1, module `hosp`. Dữ liệu nguồn của MIMIC-IV được thu thập tại BIDMC trong giai đoạn 2008–2022. Ngày nhóm em tải dữ liệu chưa được lưu chính xác trong nhật ký dự án nên nhóm em không tự suy đoán. SHA-256 của `hf_model_dataset_final.csv.gz` đã được tạo và lưu đầy đủ trong `checksums.txt`.|`checksums.txt` lưu mã SHA-256 của tệp dữ liệu dẫn xuất. Tệp dữ liệu được lưu cục bộ. Nguồn dữ liệu là MIMIC-IV v3.1 trên PhysioNet.|
|Giấy phép / DUA, căn cứ được phép dùng|Dữ liệu credentialed-access qua PhysioNet; nhóm em có quyền truy cập. Nhóm em không công khai dữ liệu MIMIC-IV row-level.|Quyền truy cập PhysioNet; Data Availability statement trong báo cáo|
|Datasheet: quần thể, tiêu chí chọn/loại, định nghĩa và đơn vị biến, giới hạn|Đạt. Nhóm em đã hoàn thành `datasheet.md`, mô tả nguồn dữ liệu, quần thể, tiêu chí chọn/loại, outcome, predictors, missing data, split, quyền sử dụng, giới hạn và recommended use. `data_dictionary.csv` mô tả 52 cột dataset.|`datasheet.md`; `data_dictionary.csv`|
|Không có định danh bệnh nhân|Không có định danh trực tiếp. `subject_id` và `hadm_id` là mã đã khử định danh của MIMIC-IV và được loại khỏi predictors. Nhóm em không public row-level dataset.|Các script model loại `subject_id`, `hadm_id`; Data Availability statement|

### C2. Hướng dẫn báo cáo

* Câu hỏi nghiên cứu của nhóm em:  
**Làm thế nào để xây dựng mô hình học máy sử dụng dữ liệu bệnh án điện tử nhằm dự báo xác suất bệnh nhân suy tim tái nhập viện do mọi nguyên nhân trong vòng 30 ngày sau xuất viện, đồng thời giải thích các yếu tố đóng góp vào dự đoán và đánh giá tính ổn định, công bằng và lợi ích lâm sàng tiềm năng của mô hình?**
* Hướng dẫn báo cáo phù hợp (TRIPOD+AI / STARD-AI / DECIDE-AI) và lý do (Phụ lục §3.2):  
**TRIPOD+AI**, vì đây là nghiên cứu phát triển và đánh giá một mô hình dự đoán tiên lượng lâm sàng. Nhóm em không chọn STARD-AI vì dự án không đánh giá độ chính xác của một xét nghiệm AI so với chuẩn tham chiếu; không chọn DECIDE-AI vì chưa phải nghiên cứu đánh giá triển khai lâm sàng giai đoạn sớm của hệ hỗ trợ quyết định.
* Số mục checklist đã đáp ứng / tổng số mục; các mục còn thiếu:  
Nhóm đã đối chiếu và điền trạng thái cho toàn bộ **52 tiểu mục TRIPOD+AI**. Theo bản checklist được dùng để đối chiếu, có **23 mục Đạt, 20 mục Đạt một phần, 2 mục Chưa và 7 mục Không áp dụng**. Hai mục chưa có minh chứng trong báo cáo là tuyên bố về nguồn tài trợ và tuyên bố về xung đột lợi ích.
* Kết cục, nhãn, thời điểm dự đoán T0, các biến có sẵn tại T0:  
  - **Kết cục:** tái nhập viện do mọi nguyên nhân trong vòng 30 ngày sau xuất viện.
  - **Nhãn:** `readmit_30d = 1` khi lần nhập viện kế tiếp của cùng bệnh nhân bắt đầu sau thời điểm xuất viện của lượt hiện tại và khoảng cách thỏa mãn `0 < Δt ≤ 30 ngày`. Nhãn bằng `0` khi dữ liệu không ghi nhận lần nhập viện kế tiếp thỏa điều kiện này.
  - **Thời điểm dự báo:** khi bệnh nhân xuất viện. Các đặc trưng đầu vào chỉ sử dụng thông tin đã có đến thời điểm đó.
  - **Đặc trưng có sẵn tại T0:** Thông tin nhân khẩu học, thông tin của lượt nhập viện hiện tại, thời gian nằm viện, tiền sử nhập viện, bệnh đồng mắc, thuốc, thủ thuật, kết quả xét nghiệm gần xuất viện và nơi chuyển đến khi xuất viện.

### C3. PROBAST+AI — tự thẩm định dự án của nhóm

|Miền|Nguy cơ sai lệch (thấp / cao / không rõ)|Căn cứ trong repo (file, dòng)|Việc sẽ làm để giảm nguy cơ|
|-|-|-|-|
|Người tham gia và nguồn dữ liệu|Thấp|`01_build_hf_preprocessing.py`, dòng 11–27: đọc các bảng MIMIC-IV v3.1; dòng 58–65: xác định HF bằng ICD-9 `428*` / ICD-10 `I50*`; dòng 96–103: tạo cohort đủ điều kiện; dòng 209–218: tạo StratifiedGroupKFold theo `subject_id` và kiểm tra mỗi bệnh nhân chỉ thuộc một fold.|Ghi rõ đây là dữ liệu một hệ thống y tế; không tuyên bố khả năng áp dụng ngoài MIMIC-IV; hướng phát triển là temporal/external validation.|
|Biến dự báo|Thấp|`01_build_hf_preprocessing.py`, dòng 163–181: chỉ lấy xét nghiệm trong khoảng admission–discharge; `02_add_clinical_features.py`, dòng 316–328: chỉ giữ OMR trong thời gian nằm viện; `07_tune_xgboost.py`, dòng 110–158: loại `subject_id`, `hadm_id`, target, fold và 5 biến missing cao khỏi predictors; dòng 196–223: median imputation, scaling và one-hot encoding.|Hoàn thiện/duy trì data dictionary; kiểm tra timing của predictor; diễn giải thận trọng `race_UNKNOWN` và missingness.|
|Kết cục (chú ý incorporation bias)|Không rõ|`01_build_hf_preprocessing.py`, dòng 68–76: xác định lần nhập viện tiếp theo theo `subject_id`, tính khoảng cách từ discharge đến next admission và tạo `readmit_30d=1` nếu khoảng cách >0 và ≤30 ngày. Outcome không được tạo từ predictor. Tuy nhiên dữ liệu có thể không ghi nhận readmission ngoài hệ thống.|Diễn giải `Y=0` là “không ghi nhận readmission ≤30 ngày trong dữ liệu”; external validation nếu có nguồn dữ liệu khác.|
|Phân tích (chia theo bệnh nhân, fit chỉ trên train, cỡ mẫu, dữ liệu thiếu)|Thấp|`07_tune_xgboost.py`, dòng 75–98: chia Train/Validation/Test và kiểm tra không có `subject_id` trùng; dòng 162–163: preprocessing nằm trong pipeline để tránh leakage; dòng 242–308: internal CV chỉ trên Train và tuning không dùng Validation/Test; `10_evaluate_ci_calibration.py`, dòng 332–372: preprocessing fit trên Train và chỉ transform Test, sau đó train locked final model; dòng 41 và 420–496: bootstrap 1000 lần theo `subject_id` để tính 95% CI.|Không retune sau khi xem Test; ghi limitation về nhóm chưa tính cỡ mẫu trước nghiên cứu; nếu phát triển model mới cần holdout mới/temporal/external set.|

Tính áp dụng (quần thể, bối cảnh dùng mô hình):  
Mô hình hiện phù hợp để nghiên cứu **phân tầng nguy cơ tái nhập viện 30 ngày ở bệnh nhân suy tim người lớn tại thời điểm xuất viện trong dữ liệu tương tự MIMIC-IV**. Nhóm em chưa có đủ bằng chứng để triển khai ở bệnh viện khác hoặc tại Việt Nam. Mô hình chưa có external validation và chưa được đánh giá tác động lâm sàng thực tế.

### C4. Bảng kiểm nhanh (Phụ lục §7)

|Mục|Đạt / Chưa|Bằng chứng|
|-|-|-|
|Datasheet|Đạt|`datasheet.md` đã hoàn thành; có quần thể, tiêu chí chọn/loại, outcome, predictors, missing data, split, privacy, giới hạn và recommended use|
|Phiên bản + checksum dữ liệu|Đạt|MIMIC-IV v3.1; `checksums.txt` đã lưu SHA-256 đầy đủ của `hf_model_dataset_final.csv.gz`|
|Không định danh; căn cứ được phép dùng dữ liệu|Đạt|MIMIC-IV de-identified; credentialed access qua PhysioNet; ID được loại khỏi predictors; không public row-level data|
| Chọn đúng hướng dẫn báo cáo và thực hiện bảng kiểm | Đạt một phần | Nhóm lựa chọn TRIPOD+AI làm hướng dẫn báo cáo nghiên cứu mô hình dự báo. Nội dung áp dụng được trình bày trong phụ lục FAIR, TRIPOD+AI và PROBAST+AI thuộc thư mục `report/`. Cần đối chiếu lại tính đầy đủ của từng tiểu mục trong bảng kiểm chính thức. |
|Định nghĩa kết cục, nhãn, T0|Đạt|`readmit_30d`, all-cause ≤30 ngày; T0=discharge; predictor timing đã xác định|
|Chia theo bệnh nhân; tiền xử lý fit chỉ trên train|Đạt|Patient-level Train/Validation/Test; zero overlap; Imputer/Scaler/OHE fit Train only|
|Mô hình mốc hồi quy logistic (hoặc mốc phù hợp, nêu lý do)|Đạt|Logistic Regression baseline: ROC-AUC=0.6586 trên Validation|
| AUC, đường hiệu chỉnh, calibration-in-the-large, slope và Brier kèm KTC 95% | Đạt một phần | ROC-AUC 0,6633 [0,6492–0,6772], Brier 0,1791 [0,1755–0,1826]. Đã lưu đường hiệu chỉnh. Intercept −0,3749 và slope 1,0102 được ước lượng đồng thời. Nhóm chưa báo cáo riêng calibration-in-the-large với slope cố định bằng 1. |
| Cỡ mẫu và giới hạn áp dụng | Đạt một phần | Nhóm sử dụng toàn bộ cohort đủ điều kiện và chưa tính cỡ mẫu trước khi phát triển mô hình. Trong đánh giá hồi cứu theo Riley, kịch bản giả định 111 tham số cho mốc tham chiếu 15.312 lượt nhập viện. Tập Train có 42.045 lượt của 16.904 bệnh nhân, trong đó 10.517 lượt có tái nhập viện. Phép tính chưa xét sự phụ thuộc giữa các lượt của cùng bệnh nhân hoặc độ phức tạp riêng của XGBoost. Chi tiết trong `formal_sample_size_summary.csv`. |

## D. Khai báo dùng AI

|Công cụ|Dùng cho phần nào|Nhóm đã kiểm chứng lại bằng cách nào|
|-|-|-|
|ChatGPT (OpenAI)|Nhóm em sử dụng để hỗ trợ xây dựng/kiểm tra cấu trúc code Python, giải thích metric, gợi ý cách trình bày FAIR/TRIPOD+AI/PROBAST+AI, hỗ trợ soạn báo cáo/slide và tổng hợp nội dung từ dữ liệu nhóm cung cấp.|Nhóm em chạy lại toàn bộ script trên môi trường local với dữ liệu MIMIC-IV; các số liệu chỉ lấy từ output thật CSV/terminal/PNG; metric được đối chiếu với confusion matrix và file kết quả; DOI/y văn được kiểm tra lại bằng file review/bài báo; nhóm em chịu trách nhiệm cuối cùng về nội dung|

#### Sử dụng AI trong thực nghiệm lựa chọn đặc trưng bổ sung

| Nội dung | Mô tả |
|---|---|
| Công cụ sử dụng | ChatGPT (OpenAI) |
| Mục đích | Hỗ trợ xây dựng và thực thi mã nguồn lựa chọn đặc trưng, phân tích kết quả và hoàn thiện nội dung báo cáo thực nghiệm |
| Nội dung hỗ trợ | Phân tích tương quan Spearman, đánh giá đóng góp của từng biến, xếp hạng SHAP trên Train, xây dựng các cấu hình rút gọn và kiểm tra độ ổn định với nhiều random seed |
| Sản phẩm | Script `16_feature_selection.py`, sáu bảng kết quả CSV và ba biểu đồ minh họa |
| Nội dung kiểm chứng | Đối chiếu số lượng đặc trưng trước và sau mã hóa, kết quả AP trên Validation, hiệu năng trên Test và sự thay đổi kết quả giữa ba random seed |
| Giới hạn | Kết quả đánh giá bổ sung sử dụng lại tập Test của nghiên cứu và được trình bày dưới dạng phân tích khám phá |

Nhóm giữ nguyên kết quả đánh giá chính thức đã công bố trước khi thực hiện lựa chọn đặc trưng. Các kết quả thực nghiệm bổ sung được lưu riêng nhằm phục vụ việc đối chiếu và đánh giá khả năng rút gọn mô hình.

---

# PHẦN 3: Bài kiểm tra lần 3 (KT3)

# Bài kiểm tra lần 3 — N10 — suy_tim

**Dự báo tái nhập viện trong 30 ngày sau xuất viện ở người trưởng thành mắc suy tim từ bệnh án điện tử**

- [Fork](https://github.com/lthuyhang235-chj/hmyt-project) · [gd6-evaluation-xai](https://github.com/lthuyhang235-chj/hmyt-project/tree/gd6-evaluation-xai/submissions/suy_tim_nhom10) · [HEAD ghi trong sha.txt khi review a09ea7dc54e5374f00aaf3014a25dbd01d7582e5](https://github.com/lthuyhang235-chj/hmyt-project/commit/a09ea7dc54e5374f00aaf3014a25dbd01d7582e5).
- **20233749** (alias Git `ltchj235`, tài khoản GitHub `lthuyhang235-chj`) phụ trách báo cáo, GitHub và hoàn thiện đối chiếu y văn.
- **20233815** (`cuubong163`) là Data Steward, phụ trách huấn luyện, lựa chọn và loại bỏ nhóm đặc trưng, SHAP, Fairness, DCA và slide.
- **N10** chỉ cả hai thành viên. Hai thành viên cùng tìm kiếm y văn, thu thập MIMIC-IV, tiền xử lý và phân tích khám phá dữ liệu (EDA).
- [KT1 ngày 19/10/2026](https://docs.google.com/document/d/13433pUtJS059yOYl-OOZE7meXlYyNv01/edit?usp=sharing) · [Ma trận y văn](https://docs.google.com/document/d/1sUNAm37jQHmff0SZXzKg_29cj2v_YJbD/edit?usp=drive_link).
- [KT2 tại thời điểm bình luận ngày 09/11/2026](https://github.com/fossbk-spec/hmyt-project/blob/d1ef5a2bb173f25c08852b4d135728122e1a898c/submissions/suy_tim-N10/report/kiem_tra_lan_2.md) · Nhánh `gd5-proposed-model` · SHA `d1ef5a2bb173f25c08852b4d135728122e1a898c`.

> **Kết quả chính.** Ở ngưỡng 0,30, XGBoost phát hiện 2.283/3.502 lượt có tái nhập viện trên Test nội bộ. Độ nhạy đạt 65,19% (KTC 95% từ 62,82% đến 67,46%). Trong 6.794 lượt được cảnh báo, 4.511 lượt không ghi nhận tái nhập viện trong 30 ngày. Kết quả cho thấy giới hạn của việc sử dụng mô hình để sàng lọc độc lập.

Đường dẫn tính từ `submissions/suy_tim_nhom10/`. Các tham chiếu dạng 07:93–98 chỉ script 07 ở A1, dòng 93–98 **tại phiên bản thực nghiệm** [8bbec6a](https://github.com/lthuyhang235-chj/hmyt-project/tree/8bbec6a3113ab05ef2a541f00d6eab05ebb544cf/submissions/suy_tim_nhom10/src). Việc đổi đường dẫn ở 6598f9e làm dịch số dòng 01–14. Script 17–18 thuộc hai PR ở B3. Các tệp ZIP ghi trong bài là minh chứng nội bộ.

## 0. Nối Bài kiểm tra 1 và 2

### 0.1. Truy vết cam kết

| Cam kết | Nguồn | Nội dung đã cam kết | Hiện trạng | Bằng chứng |
|---|---|---|---|---|
| Bài toán | KT1 I | Phân loại nhị phân từng lượt xuất viện của người lớn suy tim, dùng thông tin đến lúc xuất viện để dự báo tái nhập trong 30 ngày | Đã xây dựng 41 biến X và nhãn Y mọi nguyên nhân, không giới hạn chẩn đoán lần kế tiếp | 01:58–99, D3–D4 |
| Chỉ số chính | KT1 I | Ưu tiên Recall vì FN làm bỏ sót người có thể cần theo dõi. FP làm tăng số lượt liên hệ không cần thiết | Đã báo cáo cả hai chi phí bằng số lượt, chưa quy đổi tiền | FN 1.219, FP 4.511, E1 |
| G1 – Khái quát hóa | KT2 A3 | Kiểm tra trên bệnh nhân khác và nêu phạm vi áp dụng | Đạt đánh giá nội bộ, chưa có kiểm định ngoài hoặc theo thời gian | 07:75–98, Test 5.727 người |
| G2 – Giải thích | KT1 II.2, KT2 A3 | Giải thích toàn cục và từng ca | Đã có SHAP và phân tích bốn loại dự đoán, chỉ chia sẻ kết quả tổng hợp | 11:492 và 11:660, `xgboost_shap_global_importance.csv` |
| G3 – Mất cân bằng | KT1 II.2, KT2 A3 | Đánh giá phát hiện lớp dương | Đã báo cáo AP, Recall, F1 và chọn ngưỡng trên Validation | 07:460–481, AP Test 0,4143 |
| G4 – Trùng người bệnh | KT1 II.2 và IV, KT2 A3 | Một người chỉ thuộc một tập, học phép biến đổi trên Train | Có kiểm tra cả ba cặp tập. Còn phải kiểm tra nguồn quyết định loại biến thiếu nhiều | A2, 07:93–98 và 07:196–235 |
| G5 – Độ tin cậy và tính hữu ích | KT2 A3 | Bổ sung khoảng tin cậy, hiệu chuẩn, phân nhóm, sai số và lợi ích ròng | Đã phân tích hồi cứu. Chưa đo tác động của can thiệp | 10:420–496, 12–14, E1 |
| Baseline | KT1 II.2 | Logistic Regression và Random Forest | Đã chạy. AUROC/AP trên Validation lần lượt 0,6586/0,4063 và 0,6532/0,4047 | 03–04, KT2 B1 và bảng Validation |
| PROBAST+AI – nguồn | KT2 C3 | Giới hạn kết luận trong một hệ thống | Đã giới hạn kết luận, chưa có nguồn ngoài | `datasheet.md`, E1 |
| PROBAST+AI – biến | KT2 C3 | Hoàn thiện từ điển, rà thời điểm và mã UNKNOWN | Đã mô tả 41 biến. Đã xác nhận một số xét nghiệm lưu muộn ở D5. Cần rà thời điểm hoàn tất mã hóa. UNKNOWN phản ánh ghi nhận thiếu | 01:140–188, D3 |
| PROBAST+AI – kết cục | KT2 C3 | Diễn giải đúng nhãn âm | Đã dùng “không ghi nhận trong hệ thống”. Chưa giải quyết mất theo dõi | 01:69–76, D4 |
| PROBAST+AI – phân tích | KT2 C3 | Giữ cấu hình sau Test, xem xét cỡ mẫu và dùng bộ kiểm định mới khi đổi mô hình | Giữ mô hình chính. Có tính cỡ mẫu hậu kiểm. Top 20 chỉ mang tính thăm dò | A3, E2, `formal_sample_size_summary.csv` |

### 0.2. Sổ thay đổi và đính chính

| # | Thay đổi hoặc đính chính | So với | Lý do | Bằng chứng |
|---|---|---|---|---|
| 1 | Chuyển `suy_tim-N10` sang `suy_tim_nhom10` theo yêu cầu tổ chức lại bài nộp | KT2 | Giữ nguyên liên kết lịch sử để xác định đúng phiên bản được chấm | `d1ef5a2` và [thư mục sau đổi tên](https://github.com/lthuyhang235-chj/hmyt-project/tree/8bbec6a3113ab05ef2a541f00d6eab05ebb544cf/submissions/suy_tim_nhom10) |
| 2 | Phân biệt Recall của câu hỏi lâm sàng, AP để chọn cấu hình và F1 để chọn ngưỡng | KT1 I, KT2 B1 | Tối đa F1 cân bằng Precision và Recall, chưa trực tiếp tối thiểu hóa chi phí FN | 07:256–308 và 07:460–481 |
| 3 | Phân biệt tiêu chí của KT1 với ma trận Excel lập riêng | KT1 II, KT2 A2 | Đối chiếu 11 DOI trong Excel và KT2 A2, không thêm hoặc bỏ bài giữa hai danh sách. Giữ #6 và #7 để nêu bối cảnh | B5, [ma trận](../literature_matrix.md) |
| 4 | Bổ sung tính cỡ mẫu sau phân tích | KT2 C3 | Kịch bản 111 cột, C giả định 0,664 cho mức tham khảo 15.312 lượt so với 42.045 lượt Train. Các lượt cùng bệnh nhân có tương quan | `sample_size_study/formal_sample_size_summary.csv` dòng 2 |
| 5 | Bổ sung ablation và lựa chọn đặc trưng, dùng Spearman trên Train cho phân tích thứ hạng bên cạnh tương quan EDA | KT1 III, KT2 B5 | Kiểm tra đóng góp nhóm biến và khả năng rút gọn | `ablation_rerun.csv`, `correlation.csv`, `comparison.csv` |
| 6 | Tách kết quả chính, ablation lưu trước và lần chạy lại | KT2 B1 | Ba F1 khác nhau. Không dùng số từ các lần fit khác nhau để lập chung một ma trận | A3, `final_test_script09_rerun.csv` |
| 7 | Thu hẹp khẳng định về biến có tại thời điểm dự báo | KT2 C3 | 1.281 bản ghi ứng viên có thời gian lưu sau xuất viện | A2, D3–D4 |
| 8 | Bổ sung kiểm kê độc lập các lượt và nhãn sau lọc | KT1 III và KT2 B1 | Kiểm tra từng cặp khóa và nhãn giúp phát hiện sai lệch ngay cả khi tổng số lượt trùng nhau | D4, `summary.json` trường `checks` |
| 9 | Khôi phục đúng KT2 gốc sau khi chuyển thư mục | KT2 toàn văn | Hai bản từng lưu trong kho là bản bổ sung sau nộp | 69c94dc, Git blob fd8742006b738934c76ab44fa53080840529c9b5 |
| 10 | Phân biệt giờ đo và giờ lưu xét nghiệm | KT1 IV, KT2 C3 | Phát hiện giá trị lưu sau xuất viện, đã phân tích độ nhạy riêng | D4–D5, So_sanh_T0_20261226_231629.zip |
| 11 | Cấu hình thư mục qua MIMIC_ROOT, ghi DMP và maDMP | KT2 C1 | Hỗ trợ đổi máy, truy vết quyền và kế hoạch lưu trữ | 6598f9e, a09ea7d |
| 12 | Đính chính độ đặc hiệu XGBoost của Zhang và cộng sự (2024) | Ma trận Excel, ô H6, so với KT2 A2 bài 5 | Excel ghi 74,2%. Bảng 2 của bài gốc ghi 0,713, tương ứng 71,3%. KT2 và ma trận Markdown đã ghi đúng | [Bảng 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC11261142/#tbl2), B5 |

## A. Pipeline end-to-end và tái lập

### A1. Bản đồ pipeline

```mermaid
flowchart TD
    H["MIMIC-IV v3.1 · hosp"] --> L["01 · Xếp các lượt nhập viện và gán nhãn"]
    L --> C["Lọc suy tim, tạo fold theo người bệnh"]
    C --> X["02 · Bổ sung biến lâm sàng"]
    X --> T["Train · tiền xử lý trong từng fold"]
    T --> B["03–06 · bốn mô hình"]
    T --> U["07–08 · tối ưu bằng CV"]
    B --> V["Validation · so sánh và chọn ngưỡng"]
    U --> V
    V --> F["09 · XGBoost đã chốt, Test ở ngưỡng 0,30"]
    F --> I["10 · KTC và hiệu chuẩn"]
    F --> S["11–14 · SHAP, phân nhóm, lỗi và DCA"]
    I --> R["Bảng kết quả và hình trong báo cáo"]
    S --> R
    X --> E["15–16 · ablation và chọn biến thăm dò"]
    T --> W["17 · Theo dõi Train và Validation"]
    R --> J["18 · Tổng hợp các bảng kết quả"]
    E --> P["Bảng phân tích bổ sung"]
```

Phụ trách ghi theo xác nhận tại C3. Các bước chưa tách người phụ trách được ghi ở cấp nhóm N10. Cột gd mô tả giai đoạn công việc dựa trên nội dung script. C2 phân biệt các nhánh có bằng chứng Git. Đầu ra là tên tệp đối chiếu trong bộ kết quả của nhóm, không bao gồm dữ liệu cá thể trên GitHub.

| Bước | Script trong src/ | Đầu vào | Đầu ra hoặc phiên bản | gd | Phụ trách |
|---|---|---|---|---|---|
| 1 | `src/01_build_hf_preprocessing.py` | hosp v3.1 | `hf_features_v1.csv.gz` | gd2 | N10 |
| 2 | `src/02_add_clinical_features.py` | hf_features_v1.csv.gz | `hf_model_dataset_final.csv.gz` | gd2 | N10 |
| 3 | `src/03_train_baseline.py` | Bảng cuối D4, fold cố định | `logistic_validation_threshold_analysis.csv` | gd4 | 20233815 |
| 4 | `src/04_train_random_forest.py` | Bảng cuối D4, fold cố định | `random_forest_validation_default_threshold.csv` | gd4 | 20233815 |
| 5 | `src/05_train_xgboost.py` | Bảng cuối D4, fold cố định | `xgboost_validation_default_threshold.csv` | gd4 | 20233815 |
| 6 | `src/06_train_lightgbm.py` | Bảng cuối D4, fold cố định | `lightgbm_validation_default_threshold.csv` | gd4 | 20233815 |
| 7 | `src/07_tune_xgboost.py` | Bảng cuối D4, fold cố định | `xgboost_tuning_cv_results.csv` | gd5 | 20233815 |
| 8 | `src/08_tune_logistic_regression.py` | Bảng cuối D4, fold cố định | `logistic_tuning_cv_results.csv` | gd5 | 20233815 |
| 9 | `src/09_final_test_xgboost.py` | Bảng D4, cấu hình 07 | `xgboost_final_test_results.csv` | gd5 | 20233815 |
| 10 | `src/10_evaluate_ci_calibration.py` | Bảng D4, cấu hình 07 | `xgboost_final_test_metrics_95ci.csv` | gd6 | N10 |
| 11 | `src/11_shap_final_xgboost.py` | Bảng D4, cấu hình 07 | `xgboost_shap_global_importance.csv` | gd6 | 20233815 |
| 12 | `src/12_fairness_analysis.py` | Bảng D4, cấu hình 07 | `xgboost_final_test_fairness_by_group.csv` | gd6 | 20233815 |
| 13 | `src/13_error_analysis.py` | Bảng D4, cấu hình 07 | `xgboost_error_analysis_counts.csv` | gd6 | N10 |
| 14 | `src/14_decision_curve_analysis.py` | Bảng D4, cấu hình 07 | `xgboost_final_test_dca_summary.csv` | gd6 | 20233815 |
| 15 | `src/15_run_ablation.py` | Bảng D4, cấu hình 07 | `ablation_rerun.csv` | gd6 | 20233815 |
| 16 | `src/16_feature_selection.py` | Bảng D4, cấu hình 07 | `comparison.csv` | gd6 | 20233815 |
| 17 | `src/17_xgboost_training_tracking.py` | Bảng D4, Train và Validation | `results/tracking/20261226T140343Z/run.json`, lịch sử và hình | gd6 | 20233815 |
| 18 | `src/18_collect_results.py` | 21 CSV tổng hợp | `results/results.json` | gd6 | N10 |

### A2. Điểm kiểm soát

| Bước phụ thuộc dữ liệu | Tập dùng để học hoặc ra quyết định | file:dòng |
|---|---|---|
| Tạo fold | Phân tầng nhãn, nhóm theo `subject_id`, seed 42, lưu fold trước huấn luyện | 01:206–220 |
| Loại cột | Loại ID, giờ, nhãn, fold và 5 biến thiếu nhiều. Danh sách cố định trong mã. Cả 5 biến đều thiếu trên 60% khi kiểm lại trên Train (D4). Chưa xác minh tập dùng khi quyết định loại ban đầu | 07:110–156 |
| Điền thiếu | Trung vị cho biến số, 0 cho khoảng cách khi thiếu, mode cho biến phân loại. Fit trên phần huấn luyện từng fold rồi fit lại trên Train | 07:196–235 và 07:256–308 |
| Chuẩn hóa và mã hóa | StandardScaler và OneHotEncoder cùng pipeline, chỉ biến đổi Validation và Test bằng tham số đã học | 07:196–235, 09:328 và 09:426 và 09:453 |
| SMOTE, lấy mẫu tăng, tăng cường dữ liệu | Không áp dụng trong cấu hình chính. Giữ tỷ lệ dương quan sát được | 07:196–235 và 07:256–308 |
| Siêu tham số | RandomizedSearchCV 24 cấu hình, 3 fold nội bộ theo người trên Train. AP tốt nhất 0,4192 | 07:242–308 |
| Ngưỡng | Validation, chọn F1 cao nhất 0,4430 tại 0,30. Giữ ngưỡng khi đánh giá Test | 07:460–481, 09:65 |
| Chọn biến bổ sung | SHAP gộp theo biến gốc và tương quan trên Train, dùng AP Validation chọn Top 20. Test chỉ để mô tả bổ sung | `16_feature_selection.py`, `shap_train.csv`, `comparison.csv` |
| Ablation | Fit lại từng cấu hình trên Train với cùng siêu tham số. Không tối ưu lại sau khi bỏ biến | 15:12–25 và 15:49–69 |
| Ước lượng sai số | Bootstrap 1.000 lần theo người trên Test, giữ các lượt cùng người đi cùng nhau | 10:420–496 |

**Kiểm tra giao giữa các tập** trong `src/07_tune_xgboost.py` dòng 93–98. Dòng 263 kiểm tra thêm trong CV.

```python
assert train_ids.isdisjoint(val_ids), \
    "DATA LEAKAGE: Train và Validation có bệnh nhân trùng!"
assert train_ids.isdisjoint(test_ids), \
    "DATA LEAKAGE: Train và Test có bệnh nhân trùng!"
assert val_ids.isdisjoint(test_ids), \
    "DATA LEAKAGE: Validation và Test có bệnh nhân trùng!"
```

**T0 là lúc xuất viện** (`dischtime`). D3 liệt kê toàn bộ 41 biến. Mã tính lần nhập tiếp theo trước khi lọc suy tim để không bỏ qua lần tái nhập vì nguyên nhân khác. Lần nhập viện tiếp theo chỉ dùng tạo nhãn. Việc kiểm tra thời điểm ghi nhận của biến đầu vào còn hai điểm cần xác minh ở D4. Với xét nghiệm, mã ICD, thủ thuật và thuốc, cần kiểm tra thời điểm thông tin thực sự xuất hiện trên bệnh án. Nếu có sau T0, phải loại giá trị đó, tạo lại biến và đánh giá lại trên dữ liệu độc lập.

### A3. Tái lập từ clone sạch

**Lần đã chạy.** Từ 00:48:30 đến 01:03:38 ngày 27/12/2026, 20233815 chạy `& $py -X utf8 -u .\chay_A3.py` từ thư mục làm việc ngoài kho. Trình chạy tạo bản clone cục bộ tại `8bbec6a3113ab05ef2a541f00d6eab05ebb544cf`, bỏ qua thay đổi chưa commit của kho nguồn và chỉ thay đường dẫn trên các bản sao riêng. Cả 14 script 01–14 trả mã 0 trong 905,02 giây. Clone sạch sau chạy. Nhóm dùng môi trường ảo đã có. Việc cài từ đầu và chạy lại tại a09ea7d chưa được xác nhận.

**Môi trường ghi trong log.** Windows, Intel64 Family 6 Model 186, 16 bộ xử lý logic. Python 3.11.0, pandas 2.3.3, NumPy 2.4.6, scikit-learn 1.8.0, XGBoost 3.2.0, LightGBM 4.7.0, SHAP 0.51.0, Matplotlib 3.10.7. Seed chính 42. Xem `requirements.txt` và `A3_20261227_004830.zip → summary.json`.

**Cách chạy với mã hiện tại.** Từ gốc bản clone mới, dùng môi trường được phép truy cập dữ liệu và thư mục riêng chứa hosp, tránh ghi đè kết quả cũ. Biến môi trường mới thay cho thao tác chỉnh đường dẫn trong trình chạy A3 cũ. Xem [hướng dẫn cấu hình](../../docs/cau_hinh_du_lieu.md).

```powershell
$env:MIMIC_ROOT = Read-Host "Thư mục riêng chứa hosp"
if (-not (Test-Path "$env:MIMIC_ROOT\hosp")) { throw "Thiếu hosp" }
Set-Location .\submissions\suy_tim_nhom10
python -m pip install -r requirements.txt
if ($LASTEXITCODE -ne 0) { throw "Lỗi cài đặt" }
$steps = Get-ChildItem .\src\*.py | Where-Object { $_.Name -match '^(0[1-9]|1[0-4])_' } | Sort-Object Name
if ($steps.Count -ne 14) { throw "Kiểm tra lại các script 01 đến 14" }
foreach ($step in $steps) {
    python $step.FullName
    if ($LASTEXITCODE -ne 0) { throw $step.Name }
}
```

| Chỉ số Test | KT2 B1 | Báo cáo chính | A3 ngày 27/12 · 8bbec6a | Chênh lệch ở 4 chữ số |
|---|---:|---:|---:|---:|
| sensitivity | 0,6519 | 0,6519 | 0,6519 | 0,0000 |
| specificity | 0,5707 | 0,5707 | 0,5707 | 0,0000 |
| precision | 0,3360 | 0,3360 | 0,3360 | 0,0000 |
| f1 | 0,4435 | 0,4435 | 0,4435 | 0,0000 |
| roc_auc | 0,6633 | 0,6633 | 0,6633 | 0,0000 |
| pr_auc | 0,4143 | 0,4143 | 0,4143 | 0,0000 |

Ma trận TN, FP, FN, TP tái lập là 5.998, 4.511, 1.219, 2.283. Tệp nén mới có SHA-256 khác tệp cũ nhưng CSV sau giải nén trùng nhau. SHA-256 của CSV giải nén là `be56b8e31b17341114708f7b9dffab8eacc6909a30607ed6acdc2d2443332636`. Tệp kết quả `xgboost_final_test_metrics_95ci.csv` có SHA-256 `913a2f64c86b0be459d14e12f61480028044c222195fb7ecf75e7ae67af8aeeb`. Chi tiết các đầu ra ghi ở trường outputs của log A3.

**Phân biệt lần chạy cũ.** `final_test_script09_rerun.csv` có F1 0,441937 và 1.230 FN, nhiều hơn 11 FN so với kết quả chính. Chưa xác định nguyên nhân của lần fit này. Bảng trên dùng lần clone sạch có log và SHA.

**Phân tích bổ sung.** F1 Test của cấu hình đầy đủ trong `ablation_results_full.csv` là 0,4404. Script 15 fit lại và xuất `ablation_rerun.csv` với F1 khoảng 0,4419. Không đủ căn cứ gán script 15 là mã tạo tệp đầu tiên. Khi bỏ tiền sử nhập viện, AP Validation giảm từ 0,40742 xuống 0,34295. Trong thí nghiệm chọn biến riêng, AP Validation tăng từ 0,40709 lên 0,40752 khi còn 20 biến, còn AP Test lần lượt là 0,41428 và 0,41427. Chênh lệch này chưa chứng minh mô hình rút gọn tốt hơn.

#### A3.1. Kiểm tra bổ sung trên Train và Validation

[Minh chứng theo dõi 400 vòng](../../results/tracking/20261226T140343Z/README.md) · [CSV](../../results/tracking/20261226T140343Z/xgboost_training_history.csv) · [Thông tin chạy](../../results/tracking/20261226T140343Z/run.json)

Ngày 26/12/2026 lúc 21 giờ 03 phút 43 giây giờ Việt Nam, script 17 chạy trong 43,86 giây trên Python 3.11.0, XGBoost 3.2.0 và TensorBoard 2.20.0. SHA-256 của dữ liệu khớp D4. SHA-256 của mã đã chạy là `d621692385665ff8766609849a2266cc5ed14ce7359e93d8dca57249ba764e67`. HEAD lúc chạy là `8bbec6a`, chưa phải commit bổ sung script 17. Thời gian trên chỉ áp dụng cho script 17.

| Vòng | Log loss Train ↓ | Log loss Validation ↓ | AP Train ↑ | AP Validation ↑ |
|---:|---:|---:|---:|---:|
| 1 | 0,579412 | 0,579543 | 0,367351 | 0,352842 |
| 100 | 0,540113 | 0,546658 | 0,429988 | 0,401442 |
| 200 | 0,534745 | 0,544087 | 0,440074 | 0,405073 |
| 300 | 0,531595 | 0,543214 | 0,446967 | 0,407021 |
| 361 | 0,530025 | **0,543052** | 0,450351 | 0,407227 |
| 400 | **0,529125** | 0,543126 | **0,452548** | **0,407651** |

Nguồn là các dòng 2, 101, 201, 301, 362, 401 của CSV. Log loss Validation tăng 0,000074 từ vòng 361 đến 400. Từ vòng 300 đến 400, AP Train tăng 0,005580 còn AP Validation tăng 0,000630. Chênh lệch AP hai tập cuối kỳ là 0,044897. Kết quả gợi ý quá khớp nhẹ, chưa thấy hiệu năng Validation suy giảm rõ rệt. AP Validation cao nhất quan sát được ở vòng 400. Nhóm giữ cấu hình đã khóa trước đó và không đánh giá lại Test. AP 0,407651 của lần theo dõi bổ sung được tách khỏi lần tuning ở C4.

## B. Review

### B1. Review tự động

**Lần rà bổ sung ngày 27/12/2026.** Tệp `sha.txt` ghi HEAD `a09ea7dc54e5374f00aaf3014a25dbd01d7582e5` trên nhánh nộp `gd6-evaluation-xai`. Nhóm đối chiếu `m4.md` với `m4.json` và `final.md` với `final.json`. Cả hai báo cáo do `review_project.py` v1.0.0 chạy trực tuyến, quét 125 tệp, gồm 18 script Python, 6 tài liệu báo cáo, 18 mục BibTeX và không có notebook. Không có phát hiện mức critical. Tệp SHA xác định HEAD, chưa xác nhận mọi thay đổi khi quét đã được commit.

**Các lệnh kiểm tra của nhóm**

```powershell
python -X utf8 scripts/validate_submission.py submissions/suy_tim_nhom10
python -X utf8 scripts/review_project.py submissions/suy_tim_nhom10 --milestone m4 --online
python -X utf8 scripts/review_project.py submissions/suy_tim_nhom10 --milestone final --online
```

| Lần quét | Đạt | Cảnh báo | Chưa đạt | GV đánh giá | Không áp dụng |
|---|---:|---:|---:|---:|---:|
| M4 ngày 26/12 · 8bbec6a | 26 | 2 | 2 | 5 | 4 |
| M4 ngày 27/12 · 15:54 | 28 | 0 | 2 | 5 | 4 |
| FINAL ngày 27/12 · 15:47 | 37 | 1 | 3 | 6 | 5 |
| FINAL ngày 27/12 · 15:54 | 38 | 1 | 2 | 6 | 5 |
| **M4 · 27/12 · a09ea7d** | 28 | 1 | 1 | 5 | 4 |
| **FINAL · 27/12 · a09ea7d** | 38 | 2 | 1 | 6 | 5 |

**Phạm vi so sánh.** Lần quét 15:54 trên nhánh cục bộ `gd6-final-check` có HEAD `54b8ece439a17d82bd77411ffcae7595f8bf66ad` và các thay đổi trong `state.txt` của gói `N10_review_20261227_155423.zip`. Lệnh validate khi đó trả `[PASSED]`. Hai hàng in đậm là kết quả bổ sung từ bộ tệp đi cùng `sha.txt`. Các lần quét có phạm vi tài liệu khác nhau.

**Kết quả theo tiêu chí.** Bảng dưới lấy từ `final.md` của lần rà bổ sung. Màu thể hiện dấu hiệu do công cụ phát hiện. Giảng viên quyết định điểm. Các kiểm tra liêm chính được tổng hợp riêng tại B2.

| Mốc | Tiêu chí rubric | Điểm | Dự báo (tự động) | ✅ | ⚠️ | ❌ | 👤 |
|---|---|:---:|---|:---:|:---:|:---:|:---:|
| M0 | Cấu trúc & thông tin bài nộp | — | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 4 | 0 | 0 | 0 |
| M1 | Tính cấp thiết & phát biểu bài toán | 4 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 0 |
| M1 | Khảo sát y văn (Related Works) | 4 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 2 | 0 | 0 | 0 |
| M1 | Thẩm định & khám phá dữ liệu (EDA) | 5 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 0 |
| M1 | Kỷ luật Git & báo cáo tuần | 2 | 👤 GV đánh giá | 0 | 0 | 0 | 1 |
| M2 | Quy tắc thép chống rò rỉ (Zero-Leakage) | 8 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 4 | 0 | 0 | 0 |
| M2 | Kỹ thuật tiền xử lý đặc thù y sinh | 5 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 2 | 0 | 0 | 0 |
| M2 | Mô hình Baseline đối chứng | 5 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 2 | 0 | 0 | 0 |
| M2 | Quy trình Pull Request & Review | 2 | 👤 GV đánh giá | 0 | 0 | 0 | 1 |
| M3 | Tính sáng tạo & hợp lý của mô hình | 10 | 👤 GV đánh giá | 0 | 0 | 0 | 1 |
| M3 | Nghiên cứu loại bỏ (Ablation Study) | 8 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 0 |
| M3 | Kỹ thuật huấn luyện & chống quá khớp | 4 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 0 |
| M3 | Theo dõi huấn luyện (MLOps Tracking) | 3 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 0 |
| M4 | Hệ thống đa độ đo y tế & khoảng tin cậy | 6 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 4 | 0 | 0 | 0 |
| M4 | Khả năng giải thích y khoa (XAI) | 6 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 1 |
| M4 | Phân tích lỗi sai (Error Analysis) | 3 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 0 |
| FINAL | Chất lượng bài báo IEEE | 8 | 🟡 Dấu hiệu mức Đạt (70–89%) | 4 | 1 | 0 | 0 |
| FINAL | Tính tái lập của mã nguồn | 6 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 5 | 0 | 0 | 0 |
| FINAL | Slide & kỹ năng thuyết trình | 5 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 0 |
| FINAL | Vấn đáp phản biện hội đồng | 6 | 👤 GV đánh giá | 0 | 0 | 0 | 1 |

Mã `suy_tim` trong công cụ mô tả đợt cấp. Nhóm giữ kết cục tái nhập viện 30 ngày đã xác định ở KT1–KT2.

### B2. Xử lý phát hiện

**Cách đọc bảng.** Cột cuối ghi trạng thái trong lần rà bổ sung. Mốc 15:54 được giữ ở các hàng có thay đổi để truy vết. Mỗi số liệu cần đối chiếu đúng nguồn, tập dữ liệu và lần chạy.

| Mã | Mức ban đầu | Vị trí | Nhận định | Hành động và bằng chứng | Phụ trách | Kết quả rà bổ sung |
|---|---|---|---|---|---|---|
| M3.REGULARIZATION | ⚠️ | 17:47–78 | Thiếu minh chứng đồ thị | PR #2 bổ sung log loss, AP và diễn giải ở A3.1 | 20233815 và 20233749 | ✅ |
| M3.TRACKING | ❌ | 17:50 và 17:100 | Chưa có log ở lần đầu | e00742f, ef05e3d, lịch sử 400 vòng và ảnh TensorBoard | 20233815 và 20233749 | ✅ |
| I.RESULT_TRACE | ⚠️ | 18:1–54, results/results.json | Thiếu chỉ mục số liệu | cce1acc, chỉ rõ CSV nguồn, dòng và checksum | 20233815 | ⚠️ WARN · 151/226, trước đó PASS 131/186 lúc 15:54 |
| F.ABS_PATH | ❌ | 01:11, 02:21, 03:28 trước sửa | Lỗi thật trên máy khác | Đổi 01–14 sang MIMIC_ROOT, commit sau kiểm tra 6598f9e | 20233815 | ✅ Kiểm tra tĩnh |
| M1.LIT_MATRIX | ❌ | KT2 A2, report/, review_project.py:1257–1285 | Công cụ chưa nhận ra ma trận trong tập báo cáo | Đưa bảng đã đối chiếu vào report/literature_matrix.md, giữ nguyên KT2 | 20233749 | ✅ PASS, trước đó ❌ lúc 15:54 |
| I.CITATION_INTEGRITY | ❌ | `report/references.bib`, B5 | Hai trường hợp cần đối chiếu DOI và tiêu đề, một mục thiếu DOI | PR #3 cập nhật BibTeX. B5 nêu căn cứ xử lý từng mục | 20233749 và 20233815 | ❌ FAIL · major ở M4 và FINAL |
| F.PAPER_STRUCTURE | ⚠️ | Báo cáo Word, mục III | Công cụ chỉ nhận 7/8 mục dù có tiêu đề Dữ liệu và phương pháp | Đối chiếu tiêu đề với quy tắc nhận dạng. Khi biên tập bài báo, đưa từ Phương pháp lên đầu tiêu đề mục III | 20233749 | ⚠️ WARN · major ở FINAL |

**Đối chiếu bổ sung sau 15:54**

- **M1.LIT_MATRIX.** Cả M4 và FINAL đều ghi PASS sau khi bổ sung [ma trận 11 bài](../literature_matrix.md). Bằng chứng trong hai tệp JSON là hàng tiêu đề ở `report/literature_matrix.md:5`.
- **I.RESULT_TRACE.** Lần rà bổ sung ghi WARN (minor), khớp 151/226 lượt số liệu (66,81%), còn 75 lượt chưa khớp tự động. Theo `scripts/review_project.py:2040–2066`, ngưỡng PASS là 70%. Tỷ lệ tại 15:54 là 70,43%. Mẫu số tăng 40, số khớp tăng 20. Tỷ lệ giảm khi tập số được quét thay đổi. Khi đối chiếu độc lập trên bản [bd38bf5](https://github.com/lthuyhang235-chj/hmyt-project/commit/bd38bf5b4ebc589566098843e017fd012477ae2f), nhóm thu được cùng tỷ lệ. Trong 75 lượt chưa khớp, 10 lượt thuộc KT2 và 65 lượt thuộc KT3. Trong số này, 61 lượt khớp với kết quả của nhóm hoặc phép tính từ các bảng nguồn, 1 lượt là cỡ mẫu bài Zhang, 11 lượt là các vị trí mã ngăn bằng dấu phẩy và 2 lượt là tiền tố DOI trong cùng một liên kết. Các lượt lặp được tính riêng. Ví dụ, 6 794 cảnh báo gồm 4 511 FP và 2 283 TP. Hệ số hiệu chuẩn có dấu âm trong CSV và KT2 nhưng bộ đọc chỉ lấy phần trị tuyệt đối. [Bảng đối chiếu 75 lượt](doi_chieu_75_da_ra_soat.csv) ghi số dòng của bản trước chỉnh sửa. Kết quả này chỉ giải thích các lượt chưa khớp, không thay thế lần chạy công cụ trên bản nộp.
- **Kiểm tra riêng trên bản sửa.** Chạy hàm `c_result_trace` trên bản sao thư mục `report/` và `results/` của bd38bf5, thay bản KT3 và thêm bảng đối chiếu. Kết quả thử là PASS với 150/214 lượt (70,09%), còn 64 lượt chưa khớp tự động. Việc viết riêng từng vị trí mã đã loại 12 chuỗi giống số thập phân, trong đó 1 chuỗi từng khớp tình cờ. Các chỉ số mô hình giữ nguyên. Cần xác nhận trên toàn bộ thư mục nộp ở SHA cuối.
- **I.CITATION_INTEGRITY.** Hai log cùng ghi FAIL mức major. B5 giải trình ba phát hiện liên quan đến MIMIC-IV, XGBoost và SHAP. Cần phân biệt kết quả tra cứu tự động với việc xác nhận nguồn xuất bản.
- **F.PAPER_STRUCTURE.** Trong `report/Nhóm 10_ 20233749_20233815.docx`, đoạn XML thứ 143 của `word/document.xml` có tiêu đề “III. DỮ LIỆU VÀ PHƯƠNG PHÁP”. Hàm `find_section` ở `scripts/review_project.py:428–431` tìm từ khóa ở đầu tiêu đề sau số mục. Cụm “Dữ liệu và” đứng trước “Phương pháp” nên tiêu đề bị bỏ sót. Nhóm đề xuất đổi thành “III. Phương pháp và dữ liệu” khi hoàn thiện bản IEEE. Cảnh báo chỉ phản ánh việc nhận dạng tiêu đề.

### B3. Review nội bộ qua PR

| PR | Tác giả | Reviewer | Nội dung | Commit sau review | Bài học |
|---|---|---|---|---|---|
| [#2 · tracking](https://github.com/lthuyhang235-chj/hmyt-project/pull/2) | 20233749 | 20233815 | Đề nghị giải thích HEAD khi chạy khác thời điểm thêm script và chỉ cách kiểm SHA-256 | [ef05e3d](https://github.com/lthuyhang235-chj/hmyt-project/commit/ef05e3d22b0b2e42c4c396ae6f635195e0cc79d5), đã duyệt và merge 0d06eb3 | Lưu hash script cùng HEAD để truy vết chính xác |
| [#3 · tổng hợp kết quả](https://github.com/lthuyhang235-chj/hmyt-project/pull/3) | 20233815 | 20233749 | Kiểm tra đường dẫn CSV, dòng, checksum, DOI và phân biệt lần chạy | [cdebc81](https://github.com/lthuyhang235-chj/hmyt-project/commit/cdebc81522387fe23e081f00f1af63e3bb04e6bc) do tác giả tự bỏ dấu Markdown thừa, được duyệt lại và merge 54b8ece | Kiểm tra cả cú pháp tệp sau khi sửa metadata |

Cả hai PR đã merge ngày 27/12 vào gd6-evaluation-xai. PR #2 có góp ý dẫn trực tiếp đến commit sửa. Vai trò tác giả PR và người thực hiện thí nghiệm được ghi riêng.

### B4. Biomedical Reproducibility Checklist

| Mục | Đạt / Chưa | Bằng chứng | Kế hoạch nếu Chưa |
|---|---|---|---|
| Quyền truy cập, nguồn và an toàn dữ liệu | Chưa khép kín | Cả hai có tài khoản và quyền riêng. I.PHI và I.DATA_LICENSE đạt ở bản quét | Rà lịch sử tệp, xử lý việc chia sẻ trước đây theo D2 |
| Chia theo bệnh nhân và assert | Đạt | 07:93–98 và 07:263 | Duy trì kiểm tra |
| Imputer, scaler, chọn biến, SMOTE chỉ học trên Train | Chưa | 07:196–235 có pipeline. Tỷ lệ thiếu trên Train đã được kiểm lại tại D4, còn thiếu log ở thời điểm quyết định | Lưu bảng thiếu Train theo fold |
| Cố định seed | Đạt | 01:17 và seed 42 của quy trình chính | Lưu kèm cấu hình |
| requirements.txt cố định và README có lệnh | Chưa | `5532852` cập nhật requirements và `38ba474` cập nhật README, chưa kiểm chứng cài sạch | Kiểm tra cài đặt và lưu log môi trường |
| Sens, Spec, F1, ROC-AUC, PR-AUC kèm KTC 95% | Đạt | `xgboost_final_test_metrics_95ci.csv:2–10` | Duy trì cùng lần đánh giá |
| XAI và phân tích lỗi | Đạt | `xgboost_shap_global_importance.csv` và `xgboost_error_analysis_counts.csv` | Chỉ công bố tổng hợp |
| Truy vết số liệu | Chưa đủ | M4 và FINAL · WARN 151/226 theo log kèm SHA a09ea7d. Kiểm tra riêng bản sửa đạt 150/214, chưa xác nhận trên toàn kho | Đã đối chiếu 75 lượt ở B2. Chạy lại công cụ trên bản nộp, lưu SHA và log để xác nhận trạng thái mới |
| Trích dẫn và DOI | Chưa | B5 và I.CITATION_INTEGRITY | Đối chiếu PDF, DOI và BibTeX |
| AI Disclosure | Đạt về hồ sơ | [Nhật ký](../../docs/ai_disclosure_log.md) và F | Cập nhật nếu có thêm lượt hỗ trợ |

### B5. Review lại y văn

KT1 phần II nêu tiêu chí xây dựng ma trận. Nhóm lưu bảng điền số liệu riêng trong Excel. Việc đối chiếu dưới đây so sánh bảng Excel với KT2 A2. Xem đính chính 0.2 và [bảng tổng hợp](../literature_matrix.md).

Đối chiếu cột P của `01_ Review results.xlsx` với KT2 A2 theo DOI cho 11/11 bài trùng, thêm 0, bỏ 0. Tám trường được đối chiếu theo cấu trúc số thứ tự, tác giả và năm, DOI, dữ liệu, phương pháp, kết quả, kiểm định ngoài và hạn chế. Hai bài #6 (2018) và #7 (2019) được giữ để giải thích bối cảnh. Còn 9 bài thuộc giai đoạn 2020–2026.

**Đính chính ngoài mẫu ngẫu nhiên.** Cỡ mẫu 2 232 bệnh nhân suy tim cấp ở ô F6 khớp phần Results của [Zhang và cộng sự](https://pmc.ncbi.nlm.nih.gov/articles/PMC11261142/). Ở ô H6, dùng độ đặc hiệu 71,3% theo Bảng 2, hàng XGBoost. Việc khớp DOI của 11 bài không bảo đảm mọi số liệu trong Excel đều đúng.

Lấy mẫu không hoàn lại bằng `import random` và `random.Random(42).sample(range(1, 12), 3)` cho thứ tự 11, 2, 1. Chọn AUROC đầu tiên ở cột H mỗi dòng.

| Bài | Giá trị trong ma trận | Vị trí đối chiếu | Khớp? |
|---|---|---|---|
| #11 Shakya, 2025 | H12, AUROC ≈ 0,65 | [PDF, trang 1, Results](https://medinform.jmir.org/2025/1/e73020/PDF), biểu diễn mã bằng embedding | Khớp ở mức làm tròn |
| #2 Zhai, 2026 | H3, AUC 0,968 | [PDF gốc, trang 7, Bảng 2, hàng AUC, cột XGBoost](https://pmc-oa-opendata.s3.amazonaws.com/PMC13670780.1/PMC13670780.1.pdf#page=7) | Khớp kết quả nội bộ. Trang 1 ghi AUC ngoại kiểm 0,718. Kết cục là tử vong ICU |
| #1 van Es, 2025 | H2, AUC 0,74 | [Hình 4B](https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/ehf2.15395) | Khớp, khác bối cảnh theo dõi |

**Kiểm DOI trực tuyến ngày 27/12/2026.** M4 và FINAL đều nêu ba vấn đề trong 18 mục BibTeX. DOI MIMIC-IV không tìm thấy trên Crossref, tiêu đề XGBoost khác chuỗi trả về và một mục thiếu DOI. Bảng dưới ghi ba trường hợp đó cùng bài Soliman đã rà ở lần trước. Phạm vi 18 mục BibTeX rộng hơn 11 bài trong ma trận.

| Mục | Kết quả và hướng xử lý |
|---|---|
| 10.13026/kpb9-mt58 | Công cụ không tìm thấy trên Crossref. [PhysioNet, MIMIC-IV v3.1](https://physionet.org/content/mimiciv/3.1/) ghi đúng DOI này. Giữ nguyên và dẫn nguồn trong giải trình. |
| 10.2196/46934 | [JMIR, 2023](https://www.jmir.org/2023/1/e46934/) xác nhận DOI. Bản sửa cập nhật tiêu đề, tác giả và tên tạp chí của bài #10 thành Journal of Medical Internet Research. Nghiên cứu dùng cửa sổ **100 ngày**, không dùng làm đối chứng trực tiếp cho 30 ngày. |
| 10.1145/2939672.2939785 | [Kỷ yếu ACM](https://doi.org/10.1145/2939672.2939785) về XGBoost. Công cụ hiển thị tiêu đề ngắn XGBoost. Bản gốc giữ phụ đề A Scalable Tree Boosting System. Công cụ chỉ lấy title đầu tiên và so độ tương đồng ở `scripts/review_project.py:925–936`. |
| 1/18 mục thiếu DOI | `Lundberg2017SHAP`, trong `report/references.bib`. Giữ [URL kỷ yếu NeurIPS 2017](https://proceedings.neurips.cc/paper_files/paper/2017/hash/8a20a8621978632d76c43dfd28b67767-Abstract.html) vì trang trích dẫn không nêu DOI cho bản kỷ yếu. |

**So sánh với công trình gần nhất.** Shakya cùng nghiên cứu suy tim trên MIMIC-IV, AUROC khoảng 0,65 so với 0,6633 (KTC 95% 0,6492–0,6772) của N10. Tỷ lệ dương khoảng 19% so với 24,99% ở Test của nhóm. Khác biệt về tiêu chuẩn tuyển chọn, biểu diễn bệnh án, chia tập và tỷ lệ dương khiến AP, PPV và AUROC không thể dùng để khẳng định mô hình nào vượt trội. Không so trực tiếp với dự báo tử vong ICU.

Hai log bổ sung không còn liệt kê mã commit `a4494d1`, các chuỗi DOI dính ký tự Markdown hoặc bài Soliman trong cảnh báo trích dẫn. Nhóm chỉ bổ sung DOI nếu xác nhận được đúng ấn bản.

## C. Quản lý dự án

### C1. Kế hoạch so với thực tế

Ngày 09/11 là mốc có bằng chứng trong [KT2 B4](https://github.com/fossbk-spec/hmyt-project/blob/d1ef5a2bb173f25c08852b4d135728122e1a898c/submissions/suy_tim-N10/report/kiem_tra_lan_2.md#L104-L117). Dấu ≤ biểu thị giới hạn trên của ngày hoàn thành hoặc độ lệch, tránh suy diễn ngày làm xong từ ngày nộp.

| Việc | Phụ trách | Mốc | Dự kiến 2026 | Ngày xong 2026 | Bằng chứng | Lệch và lý do |
|---|---|---|---|---|---|---|
| So sánh, tối ưu XGBoost, chốt ngưỡng | 20233815 | M3 | 08/11 | ≤09/11 | d1ef5a2, 03–09 | ≤+1 ngày, thiếu ngày fit |
| KTC và hiệu chuẩn | N10 | M3 | 08/11 | ≤09/11 | d1ef5a2, 10 | ≤+1 ngày, thiếu ngày chạy |
| SHAP toàn cục và cục bộ | 20233815 | M3 | 08/11 | ≤09/11 | d1ef5a2, 11 | ≤+1 ngày, thiếu ngày xuất |
| Fairness và phân tích lỗi | 20233815 (Fairness), N10 (phân tích lỗi) | M3 | 08/11 | ≤09/11 | d1ef5a2, 12–13 | ≤+1 ngày, thiếu ngày xuất |
| DCA | 20233815 | M3 | 08/11 | ≤09/11 | d1ef5a2, 14 | ≤+1 ngày, thiếu ngày chạy |
| FAIR, từ điển, checksum, datasheet | N10 | M4 | 22/11 | KT2 ghi xong ≤09/11 | d1ef5a2, C1 | Sớm ít nhất 13 ngày theo trạng thái KT2 |
| TRIPOD+AI | N10 | M4 | 22/11 | KT2 ghi xong ≤09/11 | KT2 B4, 52/52 mục đã điền trạng thái | Sớm ít nhất 13 ngày, cần xác nhận vị trí sau `256e1b2` |
| PROBAST+AI | N10 | M4 | 22/11 | Có bản ≤09/11 | d1ef5a2, C3 | Sớm ít nhất 13 ngày cho bản đầu, đánh giá lại tại E2 |
| Báo cáo, slide, README, tái lập | 20233749 báo cáo và GitHub, 20233815 slide, N10 tái lập | M4 | 22/11 | Chưa xác nhận toàn bộ | `38ba474` cập nhật README ngày 25/12 | README còn chỉnh sửa sau mốc 33 ngày. A3 có log chạy clone sạch 27/12, sau mốc 35 ngày. Chưa xác nhận ngày chốt báo cáo và slide |
| Nộp và trình bày | N10 | Final | 13/12 | Chưa có xác nhận | KT2 B4 ghi dự kiến | Chưa tính được do thiếu ngày thực tế |
| Đối chiếu ablation và cỡ mẫu | 20233815 ablation, N10 cỡ mẫu | Bổ sung | Không có mốc riêng | Có kết quả khi rà 26/12 | `ablation_rerun.csv`, `formal_sample_size_summary.csv` | Không có hạn gốc |
| Chọn biến và cập nhật minh chứng | 20233815 | Bổ sung | Không có mốc riêng | Cập nhật 25/12 | [a4494d1](https://github.com/lthuyhang235-chj/hmyt-project/commit/a4494d1), `9efcce3`, script 16 | Không có hạn gốc |
| Chuẩn hóa tên thư mục | N10 | Bổ sung | Không có mốc riêng | 25/12 | `2dfd42a`, `8bbec6a` | Theo yêu cầu đổi đường dẫn |
| Kiểm tra tự động | N10 | M4 và FINAL | Bổ sung | 26–27/12 | B1 | Quét lại sau khi thay cấu hình |
| Tracking và tổng hợp | N10 | gd6 | Bổ sung | 27/12 | PR #2 và #3 | Thực nghiệm tracking ngày 26/12 |
| Tái lập 01–14, bổ sung DMP và sửa cấu hình | 20233815 | gd6 | Bổ sung | 27/12 | A3, 6598f9e, a09ea7d | Không có hạn riêng |

Thực nghiệm tracking chạy ngày 26/12. Cả hai PR được hợp nhất ngày 27/12/2026. KT2 B4 ghi 22/11 cho báo cáo, slide, README và tái lập, 13/12 cho nộp Final và trình bày. Đây là mốc dự kiến, không dùng ngày cập nhật Git để thay ngày trình bày.

### C2. Kỷ luật Git

| Nhánh | Trạng thái tại mốc bàn giao | SHA cuối |
|---|---|---|
| gd1 | Không thấy trên fork | Chưa xác định |
| gd2 | Không thấy trên fork | Chưa xác định |
| gd3 | Không thấy trên fork | Chưa xác định |
| gd4 | Không thấy trên fork | Chưa xác định |
| gd5-proposed-model | Có | `51d39dfa7d0ab62af3bb422d04c0847ecf1b5968` |
| gd6-evaluation-xai | Có | `a09ea7dc54e5374f00aaf3014a25dbd01d7582e5` |
| gd6-traceability | Có | `cdebc81522387fe23e081f00f1af63e3bb04e6bc` |
| gd6-tracking | Có | `ef05e3d22b0b2e42c4c396ae6f635195e0cc79d5` |
| gd7-ieee-paper | Không thấy trên fork | Chưa xác định |

Nhóm ghi nhận **0/15 tuần** có Issue báo cáo tuần. Nhánh vắng trên fork có thể đã bị xóa hoặc chưa đẩy. Công cụ chưa kiểm tra Issue trực tuyến qua manifest vì thiếu repo_link_optional.

Tại 54b8ece, công cụ ghi 4/112 commit phù hợp (3,57%). Ở mốc a09ea7d, nhóm ghi nhận 115 commit ngoài merge trong thư mục nộp, gồm 87 của cuubong163 và 28 của ltchj235. Theo M1.GIT trong cả hai log bổ sung, 7/115 (6,09%) phù hợp. Mẫu của lớp cho phép thiếu phần phạm vi trong ngoặc. Trong đó, ef05e3d dùng dạng “docs: …”.

Theo mẫu nghiêm ngặt có phạm vi bắt buộc, cần loại commit thiếu phạm vi khi đếm. Các lệnh dưới đây kiểm tra lại trên đúng mốc thống kê.

```powershell
git ls-remote --heads origin "refs/heads/gd*"
git shortlog -sn --no-merges a09ea7d -- submissions/suy_tim_nhom10
$subjects = @(git log --no-merges --format=%s a09ea7d -- submissions/suy_tim_nhom10)
$valid = @($subjects | Where-Object { $_ -cmatch '^(feat|fix|docs|style|refactor|perf|test|chore|build|ci|data|exp|revert)\([^)]+\): .+' })
$valid.Count
$subjects.Count
[math]::Round(100 * $valid.Count / $subjects.Count, 2)
```

### C3. Vai trò và đóng góp

KT2 B4 ghi đồng thực hiện ở cấp nhóm. Bảng sau cụ thể hóa phân công do 20233815 xác nhận. Cột bằng chứng xác định sản phẩm liên quan. Số commit không đại diện cho tỷ lệ công sức.

| Vai trò CRediT | MSSV/alias | Sản phẩm chính | Bằng chứng | Khác KT1? |
|---|---|---|---|---|
| Investigation – khảo sát và thu thập | 20233749 và 20233815 | Tìm kiếm y văn và thu thập MIMIC-IV | Ma trận KT1, KT2 A2, `data/datasheet.md` | Tiếp tục công việc y văn và dữ liệu |
| Data curation – quản lý dữ liệu | 20233749 và 20233815 cùng tiền xử lý, 20233815 là Data Steward | Cohort, biến dự báo và quản lý phiên bản dữ liệu | 01–02, `data/data_dictionary.csv`, `data/checksums.txt` | Làm rõ đầu mối quản lý dữ liệu |
| Software và Formal analysis – lập trình và phân tích | Cả hai làm EDA. 20233815 phụ trách mô hình | Huấn luyện, Feature Selection, Ablation, SHAP, Fairness và DCA | KT1 III, 03–09, 11–12, 14–17, A3.1 | Mở rộng từ EDA sang thực nghiệm và giải thích mô hình |
| Writing, Visualization và Project administration – báo cáo và quản lý | 20233749 viết báo cáo và quản lý GitHub. 20233815 làm slide | Báo cáo, kho mã và bài trình chiếu | `report/`, `slides/`, C2 | Phân tách trách nhiệm theo sản phẩm |

Hai thành viên cùng thu thập, tiền xử lý và EDA. PR #2 và #3 cho thấy hai chiều review. Chưa đủ bằng chứng về thay đổi phân công khác so với KT1.

### C4. Rủi ro và nhật ký quyết định

| Rủi ro hoặc câu hỏi KT2 B5 | Điều đã xảy ra | Cách xử lý | Bằng chứng |
|---|---|---|---|
| Chỉ kiểm định nội bộ | Chưa có cơ sở thứ hai | Giới hạn kết luận, đề xuất kiểm định ngoài | 07:75–98 |
| PPV thấp | 4.511 FP trong 6.794 cảnh báo | Báo cáo số lượt cần xem xét và lợi ích ròng | E1, `xgboost_final_test_ci_calibration_summary.csv` |
| Độ nhạy thấp ở tuổi ≥85 | Recall 55,43%, thấp hơn toàn tập 9,76 điểm phần trăm | Báo cáo riêng, nhóm ≥85 tuổi có 3 322 lượt của 1 540 người. Cần KTC và đánh giá trên Validation trước khi thay ngưỡng | `xgboost_final_test_fairness_by_group.csv` |
| Chưa rõ yêu cầu ablation | Có 7 cấu hình | So sánh trên Validation và công bố khác biệt giữa các lần fit | 15:12–69, A3 |

Ngày dưới đây là ngày có tài liệu xác nhận quyết định, chưa xác định ngày họp.

| Ngày ghi nhận | Quyết định | Phương án đối chiếu | Lý do | Bằng chứng |
|---|---|---|---|---|
| 19/10/2026 | Ưu tiên độ nhạy | Accuracy | Lớp âm chiếm khoảng 75%, Accuracy có thể che giấu FN | KT1 I |
| 09/11/2026 | Chia theo người | Chia ngẫu nhiên từng lượt | Cùng người có thể nhập nhiều lần | KT2 C3, 07:93–98 |
| 09/11/2026 | Chọn XGBoost qua AP | LR, RF, LightGBM | AP Validation 0,4076 so với LR 0,4063, mức chênh nhỏ | KT2 B1, 03–07 |
| 09/11/2026 | Chốt 0,30 theo F1 | Giữ 0,50 | Cân bằng độ nhạy và độ chính xác dương trên Validation | 07:460–481 |
| 26/12/2026 | Tách thử nghiệm T0 nghiêm ngặt | Thay ngay kết quả chính | Đã xem Test, cần giữ mốc so sánh ban đầu | D4–D5 |
| 27/12/2026 | Đổi đường dẫn sang MIMIC_ROOT | Giữ cấu hình ổ D cố định | Dùng trên máy khác và quản lý dữ liệu ngoài Git | 6598f9e |

Rủi ro còn lại gồm tính sẵn có của biến tại T0, thiếu tập đánh giá mới và rủi ro quản lý dữ liệu nêu tại D2.

## D. Quản lý dữ liệu nghiên cứu

### D1. Vòng đời dữ liệu

| Giai đoạn hoặc lớp ngang | Việc đã làm | Bằng chứng | Khoảng trống |
|---|---|---|---|
| 1. Lập kế hoạch | Xác định một lượt xuất viện là đơn vị dự báo | KT1 I, D2 | DMP được hệ thống hóa sau phân tích |
| 2. Thu thập | Sử dụng hosp v3.1 theo hồ sơ KT2 | 01:11–26 | Thiếu ngày tải và hash từng bảng nguồn |
| 3. Xử lý và làm sạch | Kiểm thời gian, mã suy tim, tuổi, tử vong và LOS | 01:52–99 | Đã đối chiếu từng bước ở D4. Cần kiểm tra các lượt có thời gian chồng nhau |
| 4. Chuẩn hóa | Chuẩn hóa mã ICD và ánh xạ xét nghiệm | 01:60–65 và 01:140–188 | Chưa kiểm tra đầy đủ đơn vị nguồn |
| 5. Phân tích và tái lập | Lưu fold, cấu hình và bảng kết quả | 07:75–98, A3 | Đã chạy 01–14 tại 8bbec6a, cần kiểm tra phiên bản sau đổi đường dẫn |
| 6. FAIR và chia sẻ | Có từ điển, datasheet, checksum và kết quả tổng hợp | KT2 C1, D4 | Rà tệp công khai ở cả lịch sử Git |
| 7. Lưu trữ và hủy | Phân biệt dữ liệu cục bộ và báo cáo công khai | README, D2 | Chưa có biên bản hủy và kiểm tra bản sao |
| Quản trị | Truy vết bằng commit và checksum | `d1ef5a2`, `checksums.txt:4` | Thiếu sổ phiên bản theo từng lần chạy |
| Bảo mật và riêng tư | Tách bảng theo lượt khỏi báo cáo tổng hợp | 01:3, D2 | Kiểm soát cả SHAP cục bộ và log |
| Pháp lý và đạo đức | Ghi nhận nguồn khử định danh và truy cập có điều kiện | KT2 C1, liên kết D2 | Hai thành viên xác nhận có quyền. Cần hoàn tất rà soát sự cố ở D2 |
| Data Steward | 20233815 phụ trách quản lý dữ liệu | C3 và D2 mục 6 | Chưa có nhật ký kiểm tra định kỳ để đối chiếu |

### D2. DMP rút gọn

Bản đầy đủ [DMP 1.2](../../docs/DMP.md) và [maDMP](dmp.json) cùng ngày 27/12/2026.

1. **Loại dữ liệu.** MIMIC-IV v3.1, mô-đun hosp, đã khử định danh, truy cập có điều kiện. 70.066 lượt của 28.376 người. Dữ liệu gốc, bảng dẫn xuất, dự báo cá thể, SHAP từng ca và mô hình huấn luyện thuộc phạm vi hạn chế.
2. **Công cụ.** Python 3.11.0 trên Windows, Git, script 01–18, môi trường và seed ở A3. Ghi phiên bản, ngày, SHA, tập dữ liệu, số mẫu và checksum theo lần chạy.
3. **Chuẩn.** CSV gzip, khóa subject_id và hadm_id, mã ICD-9/10, itemid và đơn vị gốc. Rà trùng, thiếu, thứ tự giờ đo và lưu, giao bệnh nhân và điều kiện huấn luyện theo A2.
4. **Bảo tồn.** Máy của 20233815 có mật khẩu Windows. Ổ D chưa bật BitLocker và chưa có bản sao lưu dự phòng. Hạn chế quyền thư mục, tránh đồng bộ, đánh giá mã hóa. Cuối học phần hoặc khi hết quyền sớm hơn, kiểm kê và xóa an toàn bản tải, bảng dẫn xuất, mô hình, tệp tạm, bản chạy lại và bản sao. Ghi ngày, cách xóa và người xác nhận. Việc hủy chưa diễn ra.
5. **Truy cập và tái sử dụng.** Cả hai có tài khoản và quyền PhysioNet riêng. Người tái lập tự xin quyền. Chỉ chia sẻ mã, tài liệu và thống kê đã rà soát. Nhóm từng tải dữ liệu đã xử lý lên ChatGPT và cho biết đã xóa tệp, chưa có xác nhận xóa cấp hệ thống. Cần ghi nhận phạm vi, báo giảng viên và liên hệ đầu mối quản trị dữ liệu theo DMP. Không đưa dữ liệu hạn chế lên GitHub, Drive hoặc dịch vụ AI.
6. **Giám sát.** 20233815 là Data Steward kiểm tra hằng tuần và trước mỗi lần chạy. 20233749 rà tài liệu và kết quả trước khi hợp nhất. Khi phát hiện chia sẻ nhầm, dừng chia sẻ, giới hạn truy cập và báo đầu mối phụ trách.

### D3. Protocol – DMP – CRF và từ điển dữ liệu

| Vai trò | Tài liệu và chức năng |
|---|---|
| Protocol | [KT1 phần I–IV](https://docs.google.com/document/d/13433pUtJS059yOYl-OOZE7meXlYyNv01/edit?usp=sharing) và `src/01_build_hf_preprocessing.py:52–99` quy định câu hỏi, đối tượng, nhãn và thời điểm |
| DMP | [DMP](../../docs/DMP.md), [maDMP](dmp.json) và mục D2 cùng `datasheet.md` và `checksums.txt` quy định quyền, phiên bản và thời hạn |
| CRF điện tử hồi cứu | `processed/hf_model_dataset_final.csv.gz` lưu nội bộ, một dòng mỗi lượt. `data_dictionary.csv` mô tả cấu trúc. Không phát hành giá trị từng người |

Tỷ lệ thiếu dưới đây đã được đối chiếu giữa `data/data_dictionary.csv` và `variables.csv` đối với cả 41 biến. Các tỷ lệ được tính trước bước điền thiếu của mô hình, sau xử lý dữ liệu nguồn. Các giá trị 0 ở biến đếm và cờ không đảm bảo bệnh án luôn đầy đủ. Miền giá trị nêu quy tắc hoặc ví dụ mã hóa, kèm min và max quan sát đối với biến số có giá trị. “Cần kiểm” nghĩa là có thông tin hồi cứu nhưng chưa xác nhận truy cập được tại T0.

| Tên biến | Định nghĩa | Kiểu | Đơn vị | Miền giá trị / mã hóa | Có tại T0? | Nguồn (cột gốc) | % thiếu |
|---|---|---|---|---|---|---|---|
| `age` | Tuổi bệnh nhân tại lượt nhập viện | Nguyên | Năm | ≥18. Quan sát [18, 103] | Có | patients.anchor_age + năm nhập − anchor_year | 0,00% |
| `gender` | Giới tính hành chính của bệnh nhân | Phân loại | Danh mục | F / M | Có | patients.gender | 0,00% |
| `los_days` | Thời gian nằm viện của lượt nhập viện hiện tại | Số | Ngày | ≥1. Quan sát [1, 295.988] | Có | admissions.dischtime − admittime | 0,00% |
| `admission_type` | Loại nhập viện | Phân loại | Danh mục | Ví dụ: EW EMER., URGENT, ELECTIVE, OBSERVATION ADMIT... | Có | admissions.admission_type | 0,00% |
| `insurance` | Loại bảo hiểm/nguồn thanh toán | Phân loại | Danh mục | Medicare, Medicaid, Private, Other, No charge | Có | admissions.insurance | 0,28% |
| `race` | Nhóm race/ethnicity hành chính ghi nhận trong EHR | Phân loại | Danh mục | Các nhãn race/ethnicity của MIMIC-IV | Có | admissions.race | 0,00% |
| `marital_status` | Tình trạng hôn nhân | Phân loại | Danh mục | MARRIED, SINGLE, DIVORCED, WIDOWED | Có | admissions.marital_status | 2,40% |
| `admission_location` | Nguồn/vị trí bệnh nhân đến trước khi nhập viện | Phân loại | Danh mục | Ví dụ: EMERGENCY ROOM, TRANSFER FROM HOSPITAL... | Có | admissions.admission_location | 0,00% |
| `discharge_location` | Nơi đến sau khi xuất viện | Phân loại | Danh mục | Ví dụ: HOME, HOME HEALTH CARE, REHAB, SNF, HOSPICE... | Khi chốt nơi đến | admissions.discharge_location | 7,61% |
| `prior_admissions` | Tổng số lượt nhập viện trước lượt hiện tại | Nguyên | Số lượt | ≥0. Quan sát [0, 139] | Có | admissions.admittime theo subject_id | 0,00% |
| `prior_hf_admissions` | Số lượt nhập viện do/ liên quan suy tim trước lượt hiện tại | Nguyên | Số lượt | ≥0. Quan sát [0, 77] | Có | admissions.admittime theo subject_id và diagnoses_icd.icd_code | 0,00% |
| `prior_admissions_30d` | Số lượt nhập viện trong 30 ngày trước lượt hiện tại | Nguyên | Số lượt | ≥0. Quan sát [0, 7] | Có | admissions.admittime theo subject_id | 0,00% |
| `prior_admissions_90d` | Số lượt nhập viện trong 90 ngày trước lượt hiện tại | Nguyên | Số lượt | ≥0. Quan sát [0, 13] | Có | admissions.admittime theo subject_id | 0,00% |
| `prior_admissions_1y` | Số lượt nhập viện trong 1 năm trước lượt hiện tại | Nguyên | Số lượt | ≥0. Quan sát [0, 43] | Có | admissions.admittime theo subject_id | 0,00% |
| `days_since_last_discharge` | Số ngày từ lần xuất viện gần nhất đến lần nhập viện hiện tại | Số | Ngày | Số thực hoặc thiếu. Quan sát [−0,98125 đến 5.275,32] | Cần rà các lượt chồng thời gian | admissions.admittime − dischtime trước | 24,61% |
| `n_diagnoses` | Số chẩn đoán ghi nhận trong lượt nhập viện | Nguyên | Số chẩn đoán | ≥0. Quan sát [2, 56] | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `n_procedures` | Số thủ thuật ghi nhận trong lượt nhập viện | Nguyên | Số thủ thuật | ≥0. Quan sát [0, 35] | Cần kiểm | procedures_icd.icd_code | 0,00% |
| `n_unique_drugs` | Số thuốc duy nhất ghi nhận trong lượt nhập viện | Nguyên | Số thuốc | ≥0. Quan sát [0, 195] | Cần kiểm | prescriptions.drug | 0,00% |
| `creatinine_last` | Giá trị creatinine gần thời điểm xuất viện nhất | Số | mg/dL | Giá trị số theo đơn vị gốc. Quan sát [0.1, 20.2] | Cần kiểm giờ trả | XN · labevents.valuenum | 1,97% |
| `bun_last` | Giá trị blood urea nitrogen gần thời điểm xuất viện nhất | Số | mg/dL | Giá trị số theo đơn vị gốc. Quan sát [1, 259] | Cần kiểm giờ trả | XN · labevents.valuenum | 2,02% |
| `sodium_last` | Nồng độ sodium gần thời điểm xuất viện nhất | Số | mEq/L | Giá trị số theo đơn vị gốc. Quan sát [116, 161] | Cần kiểm giờ trả | XN · labevents.valuenum | 2,09% |
| `potassium_last` | Nồng độ potassium gần thời điểm xuất viện nhất | Số | mEq/L | Giá trị số theo đơn vị gốc. Quan sát [2.2, 9.6] | Cần kiểm giờ trả | XN · labevents.valuenum | 1,94% |
| `hemoglobin_last` | Hemoglobin gần thời điểm xuất viện nhất | Số | g/dL | Giá trị số theo đơn vị gốc. Quan sát [3.4, 21.5] | Cần kiểm giờ trả | XN · labevents.valuenum | 2,87% |
| `wbc_last` | Số lượng bạch cầu gần thời điểm xuất viện nhất | Số | K/µL | Giá trị số theo đơn vị gốc. Quan sát [0.1, 199.7] | Cần kiểm giờ trả | XN · labevents.valuenum | 2,93% |
| `platelet_last` | Số lượng tiểu cầu gần thời điểm xuất viện nhất | Nguyên | K/µL | Giá trị số theo đơn vị gốc. Quan sát [6, 1941] | Cần kiểm giờ trả | XN · labevents.valuenum | 2,72% |
| `glucose_last` | Glucose gần thời điểm xuất viện nhất | Nguyên | mg/dL | Giá trị số theo đơn vị gốc. Quan sát [15, 647] | Cần kiểm giờ trả | XN · labevents.valuenum | 2,62% |
| `bicarbonate_last` | Bicarbonate gần thời điểm xuất viện nhất | Nguyên | mEq/L | Giá trị số theo đơn vị gốc. Quan sát [9, 50] | Cần kiểm giờ trả | XN · labevents.valuenum | 2,42% |
| `chloride_last` | Chloride gần thời điểm xuất viện nhất | Nguyên | mEq/L | Giá trị số theo đơn vị gốc. Quan sát [75, 129] | Cần kiểm giờ trả | XN · labevents.valuenum | 2,19% |
| `calcium_last` | Calcium toàn phần gần thời điểm xuất viện nhất | Số | mg/dL | Giá trị số theo đơn vị gốc. Quan sát [5.2, 13] | Cần kiểm giờ trả | XN · labevents.valuenum | 5,70% |
| `has_prior_admission` | Chỉ báo bệnh nhân có ít nhất một lượt nhập viện trước hay không | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Có | admissions.admittime theo subject_id | 0,00% |
| `diabetes` | Chỉ báo có bệnh đái tháo đường | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `ckd` | Chỉ báo có bệnh thận mạn | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `copd` | Chỉ báo có COPD | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `atrial_fibrillation` | Chỉ báo có rung nhĩ | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `cad` | Chỉ báo có bệnh động mạch vành | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `anemia` | Chỉ báo có thiếu máu | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `beta_blocker` | Chỉ báo có sử dụng thuốc chẹn beta trong lượt nhập viện | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | prescriptions.drug | 0,00% |
| `acei_arb_arni` | Chỉ báo có sử dụng ACEI/ARB/ARNI | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | prescriptions.drug | 0,00% |
| `mra` | Chỉ báo có sử dụng mineralocorticoid receptor antagonist | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | prescriptions.drug | 0,00% |
| `loop_diuretic` | Chỉ báo có sử dụng lợi tiểu quai | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | prescriptions.drug | 0,00% |
| `sglt2_inhibitor` | Chỉ báo có sử dụng thuốc ức chế SGLT2 | Nhị phân | Cờ | 0 không, 1 có. Quan sát [0, 1] | Cần kiểm | prescriptions.drug | 0,00% |

Trong bảng, XN được ghép theo `labevents.itemid` với `d_labitems.label`, lấy `valuenum` cuối theo `charttime` trong lượt viện. Cần đối chiếu `valueuom` và `storetime`. Biến chẩn đoán sử dụng thêm `icd_version`. Cờ thuốc phản ánh tên thuốc trong đơn ở lượt đó, không chứng minh bệnh nhân đã dùng thuốc.

**Tiền sử.** `days_since_last_discharge` thiếu 24,61% toàn mẫu và 24,43% trên Train. Có 3 lượt của 3 người có khoảng cách âm, nhỏ nhất −0,98125 ngày. Không có lần xuất trước vượt T0 hiện tại. Có 23 lần nhập kế tiếp không muộn hơn T0. Nếu chỉ chọn lần nhập đầu tiên sau T0, 6 nhãn thay đổi. Nhóm giữ nguyên nhãn gốc và ghi nhận độ nhạy với quy tắc này.

**Cột ngoài mô hình.** `subject_id` chia nhóm, `hadm_id` nối bảng, `admittime` và `dischtime` xác định cửa sổ, `cv_fold` quản lý tập, `readmit_30d` là nhãn sau T0. Năm biến bị loại gồm `bmi_last`, `dbp_last`, `sbp_last`, `weight_kg_last` và `egfr_last`. Không đưa các cột này vào X.

### D4. Truy vết nguồn gốc

**Nguồn kiểm kê ngày 26/12/2026 lúc 21 giờ 53 phút 40 giây (UTC+7).** Gói `D4_20261226_215340.zip` gồm `flow.csv` (dòng 2–9), `variables.csv` (dòng 2–47) và `summary.json` (các trường `checks`, `extra`, `sha256`, `split_people_rows_positive`). Đầu vào là các lượt trong bảng `admissions` của bản dữ liệu nhóm lưu cục bộ.

Đơn vị là số người / số lượt phân biệt. Thứ tự lọc theo `01_build_hf_preprocessing.py:52–99,206`. Lần nhập kế tiếp được xác định trên toàn bộ lượt hợp lệ trước khi lọc suy tim.

```mermaid
flowchart TD
    N0["Admissions gốc · 223.452 / 546.028"]
    N0 --> N1["Đủ khóa và thời gian · 223.452 / 546.028"]
    N1 --> N2["Xuất viện không trước nhập viện · 223.382 / 545.853"]
    N2 --> N3["Có mã suy tim · 31.364 / 80.590"]
    N3 --> N4["Tuổi từ 18 · 31.364 / 80.590"]
    N4 --> N5["Sống khi xuất viện · 29.347 / 76.593"]
    N5 --> N6["Nằm viện ít nhất 24 giờ · 28.376 / 70.066"]
    N6 --> N7["Duy nhất theo người và lượt · 28.376 / 70.066"]
    N7 --> S0["Train · 16.904 / 42.045"]
    N7 --> S1["Validation · 5.745 / 14.010"]
    N7 --> S2["Test · 5.727 / 14.011"]
```

**Đối chiếu số lượt.** Có 546.028 lượt ban đầu. Loại 175 lượt có thời gian xuất trước nhập, 465.263 lượt không thuộc nhóm suy tim, 3.997 lượt tử vong nội viện và 6.527 lượt nằm viện dưới 24 giờ. Ba bước kiểm tra khóa và thời gian thiếu, tuổi dưới 18 và trùng cặp khóa đều loại 0 lượt. Tổng cộng loại 475.962 lượt, còn 70.066 lượt. Số loại tính tuần tự, mỗi lượt chỉ được trừ một lần.

**Đối chiếu nhãn.** Kết quả ghép theo cặp `subject_id` và `hadm_id` cho 0 lượt chỉ có trong mẫu dựng lại, 0 lượt chỉ có trong bảng cuối và 0 nhãn khác nhau. Mỗi người chỉ thuộc một fold. Phép kiểm này không đối chiếu từng giá trị của 41 biến dự báo.

| Tập | Fold | Người | Lượt | Y = 1 | Y = 0 |
|---|---|---:|---:|---:|---:|
| Train | 2, 3, 4 | 16.904 | 42.045 | 10.517 | 31.528 |
| Validation | 1 | 5.745 | 14.010 | 3.503 | 10.507 |
| Test | 0 | 5.727 | 14.011 | 3.502 | 10.509 |
| Tổng | 0–4 | 28.376 | 70.066 | 17.522 | 52.544 |

KT1 ghi 70.066 lượt và 17.522 lượt dương. Validation và Test khớp KT2 B1. Tỷ lệ dương toàn bộ bằng 17.522/70.066 ≈ 25,01%. Số lượt cao hơn số người do có người nhập viện nhiều lần.

**Phiên bản dữ liệu.** `checksums.txt:4` ghi SHA-256 của `processed/hf_model_dataset_final.csv.gz` từ MIMIC-IV v3.1 là `E25F1CA4AB818A97A5B90AFF2182E6C118792F7C94101196EEBCFB707CEB762A`. KT2 C1 ghi cùng tên tệp và phiên bản, dẫn tới tệp checksum. Mã băm ở lần kiểm kê D4 khớp với `run.json` của lần theo dõi XGBoost và bản `checksums.txt` hiện có. Chưa có bản hash tách riêng từ thời điểm nộp KT2 để xác nhận lịch sử tệp. Kiểm tra tại máy được cấp quyền bằng `Get-FileHash 'D:\MIMIC_IV_3_1\processed\hf_model_dataset_final.csv.gz' -Algorithm SHA256`.

| Quyết định làm sạch | Số mẫu ảnh hưởng | file:dòng | Lý do |
|---|---|---|---|
| Loại thiếu khóa, thời gian hoặc xuất trước nhập | 0 dòng thiếu khóa/thời gian, 175 dòng xuất trước nhập | 01:52–56 | Tránh nối sai và LOS âm |
| Chuẩn hóa chữ hoa, bỏ dấu chấm trước so tiền tố ICD | 0 dòng ICD thay đổi cách viết trong toàn bảng | 01:58–65 | Thống nhất biểu diễn suy tim |
| Gán Y = 1 khi lần kế tiếp cách xuất viện trên 0 đến 30 ngày | 17.522 dương trên 70.066 lượt cuối | 01:69–76 | Không giới hạn nguyên nhân, chưa tách nhập có kế hoạch |
| Chỉ giữ lượt có ICD-9 bắt đầu bằng 428 hoặc ICD-10 bắt đầu bằng I50 | Loại 465.263 lượt | 01:58–65 và 01:96 | Xác định lượt suy tim sau khi tạo nhãn |
| Giữ người lớn, không tử vong trong viện và LOS ≥1 ngày | Loại lần lượt 0, 3.997 và 6.527 dòng theo thứ tự | 01:96–99 | Đảm bảo tồn tại điểm dự báo khi ra viện |
| Chọn xét nghiệm cuối trong lượt | 91.826 kết quả ngoài cửa sổ trong nhóm xét nghiệm đã chọn có số đo và giờ hợp lệ | 01:140–188 | Loại phép đo ngoài cửa sổ |
| Điền 0 cho biến đếm trống và bỏ lượt trùng | 0 dòng trùng. 29.008 lượt không có bản ghi thủ thuật, 475 lượt không có tên thuốc để đếm | 01:192–206 | Một dòng mỗi lượt |
| Loại 5 cột thiếu nhiều | 70.066 lượt giữ nguyên, 0 lượt bị loại bởi thao tác bỏ cột | 07:110–156 | Không điền giả giá trị cho cột hoàn toàn thiếu |

**Hậu kiểm năm biến bị loại.** Tỷ lệ thiếu lấy từ `variables.csv`, dòng 43–47.

| Biến | Toàn mẫu | Train |
|---|---:|---:|
| `bmi_last` | 62,74% | 62,80% |
| `weight_kg_last` | 61,60% | 61,57% |
| `dbp_last` | 92,91% | 92,93% |
| `sbp_last` | 92,88% | 92,89% |
| `egfr_last` | 100,00% | 100,00% |

Cả năm biến đều thiếu trên 60% khi chỉ xét 42.045 lượt Train. Trong 41 biến được giữ, tỷ lệ thiếu cao nhất trên Train là 24,43% ở `days_since_last_discharge`. Áp dụng ngưỡng trên 60% vào Train hiện tại cho cùng danh sách loại. Kết quả hậu kiểm không xác nhận quyết định ban đầu được thực hiện trên tập nào.

**Giờ xét nghiệm.** Trong 6.921.121 bản ghi ứng viên, 1.281 có storetime sau xuất viện. Trong bảng cuối, 1.266 ô của 196 lượt và 194 người dùng kết quả lưu muộn. Khi thay các giá trị muộn, 1.105 ô của 191 lượt và 189 người thay đổi. Nguồn kiểm tra là `So_sanh_T0_20261226_231629.zip`, trường audit.totals.

### D5. Lỗi thượng nguồn

- **Phát hiện.** Ngày 26/12, kiểm kê D4 lúc 21:53 phát hiện kết quả lưu sau xuất viện. Kiểm tra lúc 23:02 và so sánh lúc 23:16 xác nhận ảnh hưởng trong bảng mô hình.
- **Gốc lỗi.** Khi tạo biến, 01:166–186 dùng giờ đo charttime mà chưa kiểm tra storetime. Có nguy cơ dùng thông tin chưa sẵn có khi dự báo. Giờ lưu là dấu hiệu thay thế cho thời điểm thông tin thực sự hiển thị.
- **Chi phí.** Mất 353,3 giây máy cho lần so sánh ba cấu hình. Chưa có số giờ công hoặc commit sửa triệt để. Nếu đổi cấu hình chính, phải tạo lại biến, đánh giá lại và đồng bộ KTC, XAI, phân nhóm, DCA và báo cáo trên quy trình đã khóa.
- **Phòng ngừa.** D2 mục 3 và 6 cần kiểm tra cả hai mốc thời gian trước khi chọn kết quả cuối, ghi số ô đổi và kiểm tra các trường hợp trùng giờ.

| Phương án Test ở ngưỡng 0,30 | Sensitivity | F1 | AUROC | AP | Cảnh báo thay đổi so với gốc |
|---|---:|---:|---:|---:|---:|
| Gốc | 0,651913 | 0,443473 | 0,663254 | 0,414253 | 0 |
| Chỉ thay giá trị lưu muộn | 0,651057 | 0,443149 | 0,663349 | 0,414512 | 168 |
| Áp đồng thời hai mốc giờ | 0,649914 | 0,443276 | 0,663004 | 0,414231 | 175 |

Phân tích độ nhạy dùng cùng cách chia tập và không tối ưu lại. Chỉ số tổng thể thay đổi ít, song 175 lượt đổi trạng thái cảnh báo ở phương án nghiêm ngặt. Đây là phân tích thăm dò trên Test đã xem, chưa có kiểm định ngoài.

## E. Tổng hợp và tự thẩm định

### E1. Chuỗi lập luận

| Câu hỏi KT1 | Gap | Phương pháp | Kết quả trên Test nội bộ, KTC 95% | Hạn chế |
|---|---|---|---|---|
| Khi xuất viện, mô hình tìm được bao nhiêu lượt sẽ tái nhập trong 30 ngày? | G3, G4 | XGBoost, chia theo người, chốt 0,30 trên Validation | **Recall 0,6519 [0,6282–0,6746]**, FN 1.219 | Bỏ sót 34,81% lượt dương |
| Bao nhiêu cảnh báo là đúng? | G3, G5 | Đối chiếu từng cảnh báo với nhãn | PPV 0,3360 [0,3190–0,3523], F1 0,4435 [0,4242–0,4623] | Khoảng 3 cảnh báo mới có 1 dương tính đúng |
| Mô hình xếp hạng nguy cơ được đến đâu? | G1, G4 | Đánh giá trên 5.727 người tách khỏi Train | AUROC 0,6633 [0,6492–0,6772], AP 0,4143 [0,3831–0,4459] | Chỉ một hệ thống y tế |
| Có thể giải thích và đánh giá độ tin cậy không? | G2, G5 | SHAP, ablation, calibration và DCA | Brier 0,1791 [0,1755–0,1826], lợi ích ròng tại 0,30 là 0,02496 [0,01283–0,03679] | SHAP mô tả dự đoán. DCA phụ thuộc giả định chi phí |

Nguồn gồm `xgboost_final_test_metrics_95ci.csv`, `xgboost_final_test_dca_summary.csv` và `xgboost_final_test_ci_calibration_summary.csv`. Specificity đạt 0,5707 [0,5569–0,5852]. Intercept hiệu chuẩn −0,3749 và slope 1,0102 cho thấy cần kiểm tra xu hướng ước lượng nguy cơ cao hơn thực tế. Tại ngưỡng 0,30, lợi ích ròng tính theo $(2.283 - 4.511 \times 0,30/0,70)/14.011 \approx 0,02496$. Đây là lợi ích quy đổi theo đánh đổi FP và TP, không phải tỷ lệ tái nhập viện đã phòng tránh được.

**Kết luận.** Nhóm trả lời được một phần câu hỏi KT1. Mô hình phát hiện gần hai phần ba lượt tái nhập viện được ghi nhận và cho thấy tiền sử nhập viện hữu ích cho xếp hạng nguy cơ. Tuy nhiên, cứ 100 lượt được cảnh báo thì khoảng 66 lượt không ghi nhận kết cục. Chưa có bằng chứng việc áp dụng cảnh báo làm giảm tái nhập viện hoặc duy trì hiệu năng tại bệnh viện khác.

### E2. PROBAST+AI lần 2

Đánh giá dưới đây áp dụng cho cấu hình gốc. Phân tích độ nhạy ở D5 giúp lượng hóa nguy cơ do thời điểm xét nghiệm.

| Miền | KT2 C3 | Hiện nay | Lý do đánh giá | Bằng chứng |
|---|---|---|---|---|
| Người tham gia và nguồn dữ liệu | Thấp | Thấp trong quần thể đã định nghĩa | Quy tắc chọn mẫu nhất quán. Khả năng áp dụng cho người nằm viện dưới một ngày và cơ sở khác còn hạn chế | 01:52–65 và 01:96–99 |
| Biến dự báo | Thấp | Cao ở cấu hình gốc | Phân tích bổ sung ở D4 (So_sanh_T0) xác nhận 1.266 ô lưu sau T0, thay đổi 175 cảnh báo khi siết điều kiện. Còn phải kiểm tra giờ mã hóa chẩn đoán và thuốc | 01:108–188, 02:81–215 |
| Kết cục | Không rõ | Không rõ | Nhãn dựa trên thời gian lần nhập kế tiếp, không lấy từ X. Có thể thiếu lượt ngoài hệ thống, tử vong sau xuất viện và theo dõi cuối kỳ | 01:69–76 |
| Phân tích | Thấp | Không rõ | Đã chặn giao ID và có bootstrap theo người. Còn thiếu log về loại biến, khác biệt lần fit và Test đã được dùng lại cho phân tích bổ sung | 07:93–156, 10:420–496, A3 |

Đây là tự thẩm định của nhóm. Cỡ mẫu hậu kiểm dựa trên số cột và C giả định không trực tiếp chứng minh XGBoost tránh được quá khớp.

### E3. Ba điểm yếu lớn nhất

| # | Điểm yếu | Bằng chứng | Ảnh hưởng tới kết luận | Sửa trước Final? |
|---|---|---|---|---|
| 1 | Chưa xác nhận đầy đủ tính sẵn có tại T0 | D3–D4, 01:69–76 và 01:166–186 | Có thể đánh giá quá cao khả năng dự báo thời gian thực | Một phần. Đã kiểm tra xét nghiệm. Còn phải rà các nhóm biến khác |
| 2 | Theo dõi kết cục trong một hệ thống | 01:69–76, D4 | Nhãn âm có thể sai, chưa suy rộng ra cơ sở khác | Một phần. Kiểm tra cửa sổ cuối kỳ, cần nguồn mới cho kiểm định ngoài |
| 3 | Nhiều cảnh báo sai và độ nhạy không đồng đều | 4.511 FP, Recall ≥85 tuổi 55,43% | Tăng tải xử lý và có thể bỏ sót người lớn tuổi | Có thể bổ sung KTC theo nhóm và đánh giá tải trên Validation. Cần kiểm định mới nếu đổi ngưỡng |

## F. Khai báo dùng AI

| Công cụ | Phạm vi hỗ trợ | Cách kiểm chứng và giới hạn |
|---|---|---|
| ChatGPT | Hỗ trợ viết, gỡ lỗi và rà mã Python, PowerShell, tracking, truy vết bảng và kiểm tra dữ liệu | Nhóm chạy mã trên máy được cấp quyền, đối chiếu đầu ra, checksum, log và ma trận nhầm lẫn. Thay đổi đường dẫn đã qua phân tích tĩnh, chưa xác nhận huấn luyện lại trên mã mới |
| ChatGPT | Hỗ trợ ablation, đối chiếu kết quả, rà 75 lượt chưa khớp của I.RESULT_TRACE và đối chiếu các log M4, FINAL, tổng hợp bản nháp KT3, DMP và maDMP | Phân biệt kết quả các lần fit. Chưa truy vết toàn bộ mã tạo tệp ablation lần đầu. maDMP đã qua kiểm tra schema. Hai thành viên chịu trách nhiệm rà lại nội dung, liên kết và y văn trước nộp |

Xem [nhật ký hỗ trợ kỹ thuật](../../docs/ai_disclosure_log.md) và D2 mục 5 về xử lý dữ liệu.

## Điểm thưởng

- **maDMP · 0,5 điểm đề nghị xét.** [dmp.json](dmp.json) theo RDA DMP Common Standard 1.3. Lệnh đã chạy `python -m check_jsonschema --schemafile schema.json dmp.json` trả `ok -- validation done`, mã thoát 0. [Minh chứng và cách chạy lại](kiem_tra_maDMP.md).
- **Review chéo.** Chưa có phân công hoặc minh chứng tại thời điểm tổng hợp. Chưa đề nghị tính điểm. Hai PR ở B3 là review nội bộ.