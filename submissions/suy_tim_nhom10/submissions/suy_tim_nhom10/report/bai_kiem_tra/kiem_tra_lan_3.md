# Bài kiểm tra lần 3 — N10 — suy_tim

**Dự báo tái nhập viện trong 30 ngày sau xuất viện ở người trưởng thành mắc suy tim từ bệnh án điện tử**

- [Fork của nhóm](https://github.com/lthuyhang235-chj/hmyt-project) · [Thư mục hiện tại](https://github.com/lthuyhang235-chj/hmyt-project/tree/submit/suy_tim-nhom10/submissions/suy_tim_nhom10) · Nhánh đang đối chiếu `submit/suy_tim-nhom10`. Nhánh nộp KT3 chưa chốt.
- Thành viên **20233749 và 20233815** cùng thực hiện các công việc trong KT2 B4. Ký hiệu **N10** trong bảng chỉ cả hai thành viên. Phân công cá nhân cần được xác nhận tại C3.
- [KT1 ngày 19/10/2026](https://docs.google.com/document/d/13433pUtJS059yOYl-OOZE7meXlYyNv01/edit?usp=sharing) · [Ma trận y văn](https://docs.google.com/document/d/1sUNAm37jQHmff0SZXzKg_29cj2v_YJbD/edit?usp=drive_link).
- [KT2 tại thời điểm bình luận ngày 09/11/2026](https://github.com/fossbk-spec/hmyt-project/blob/d1ef5a2bb173f25c08852b4d135728122e1a898c/submissions/suy_tim-N10/report/kiem_tra_lan_2.md) · Nhánh `gd5-proposed-model` · SHA `d1ef5a2bb173f25c08852b4d135728122e1a898c`.

> **Kết quả chính.** Ở ngưỡng 0,30, XGBoost phát hiện 2.283/3.502 lượt có tái nhập viện trên Test nội bộ. Độ nhạy đạt 65,19% (KTC 95% từ 62,82% đến 67,46%). Trong 6.794 lượt được cảnh báo, 4.511 lượt không ghi nhận tái nhập viện trong 30 ngày. Kết quả cho thấy giới hạn của việc sử dụng mô hình để sàng lọc độc lập.

Bản đối chiếu ngày 26/12/2026. Đường dẫn tính từ `submissions/suy_tim_nhom10/`. Số trước dấu hai chấm chỉ script ở A1, số sau chỉ dòng mã. Các mục “chưa có minh chứng” chưa được tính là đã hoàn thành.

## 0. Nối Bài kiểm tra 1 và 2

### 0.1. Truy vết cam kết

| Cam kết | Nguồn | Nội dung đã cam kết | Hiện trạng | Bằng chứng |
|---|---|---|---|---|
| Bài toán | KT1 I | Phân loại nhị phân từng lượt xuất viện của người lớn suy tim, dùng thông tin đến lúc xuất viện để dự báo tái nhập trong 30 ngày | Đã xây dựng 41 biến X và nhãn Y mọi nguyên nhân, không giới hạn chẩn đoán lần kế tiếp | 01:63–104, D3–D4 |
| Chỉ số chính | KT1 I | Ưu tiên Recall vì FN làm bỏ sót người có thể cần theo dõi. FP làm tăng số lượt liên hệ không cần thiết | Đã báo cáo cả hai chi phí bằng số lượt, chưa quy đổi tiền | FN 1.219, FP 4.511, E1 |
| G1 – Khái quát hóa | KT2 A3 | Kiểm tra trên bệnh nhân khác và nêu phạm vi áp dụng | Đạt đánh giá nội bộ, chưa có kiểm định ngoài hoặc theo thời gian | 07:75–98, Test 5.727 người |
| G2 – Giải thích | KT1 II.2, KT2 A3 | Giải thích toàn cục và từng ca | Đã có SHAP và phân tích bốn loại dự đoán, chỉ chia sẻ kết quả tổng hợp | 11:492,660, `xgboost_shap_global_importance.csv` |
| G3 – Mất cân bằng | KT1 II.2, KT2 A3 | Đánh giá phát hiện lớp dương | Đã báo cáo AP, Recall, F1 và chọn ngưỡng trên Validation | 07:460–481, AP Test 0,4143 |
| G4 – Trùng người bệnh | KT1 II.2 và IV, KT2 A3 | Một người chỉ thuộc một tập, học phép biến đổi trên Train | Có kiểm tra cả ba cặp tập. Còn phải kiểm tra nguồn quyết định loại biến thiếu nhiều | A2, 07:93–98,196–235 |
| G5 – Độ tin cậy và tính hữu ích | KT2 A3 | Bổ sung khoảng tin cậy, hiệu chuẩn, phân nhóm, sai số và lợi ích ròng | Đã phân tích hồi cứu. Chưa đo tác động của can thiệp | 10:420–496, 12–14, E1 |
| Baseline | KT1 II.2 | Logistic Regression và Random Forest | Đã chạy. AUROC/AP trên Validation lần lượt 0,6586/0,4063 và 0,6532/0,4047 | 03–04, KT2 B1 và bảng Validation |
| PROBAST+AI – nguồn | KT2 C3 | Giới hạn kết luận trong một hệ thống | Đã giới hạn kết luận, chưa có nguồn ngoài | `datasheet.md`, E1 |
| PROBAST+AI – biến | KT2 C3 | Hoàn thiện từ điển, rà thời điểm và mã UNKNOWN | Đã mô tả 41 biến. Cần xác nhận thời điểm trả kết quả và hoàn tất mã hóa. UNKNOWN phản ánh ghi nhận thiếu | 01:145–193, D3 |
| PROBAST+AI – kết cục | KT2 C3 | Diễn giải đúng nhãn âm | Đã dùng “không ghi nhận trong hệ thống”. Chưa giải quyết mất theo dõi | 01:74–81, D4 |
| PROBAST+AI – phân tích | KT2 C3 | Giữ cấu hình sau Test, xem xét cỡ mẫu và dùng bộ kiểm định mới khi đổi mô hình | Giữ mô hình chính. Có tính cỡ mẫu hậu kiểm. Top 20 chỉ mang tính thăm dò | A3, E2, `formal_sample_size_summary.csv` |

### 0.2. Sổ thay đổi và đính chính

| # | Thay đổi hoặc đính chính | So với | Lý do | Bằng chứng |
|---|---|---|---|---|
| 1 | Chuyển `suy_tim-N10` sang `suy_tim_nhom10` theo yêu cầu tổ chức lại bài nộp | KT2 | Giữ nguyên liên kết lịch sử để xác định đúng phiên bản được chấm | `d1ef5a2` và [thư mục sau đổi tên](https://github.com/lthuyhang235-chj/hmyt-project/tree/8bbec6a3113ab05ef2a541f00d6eab05ebb544cf/submissions/suy_tim_nhom10) |
| 2 | Phân biệt Recall của câu hỏi lâm sàng, AP để chọn cấu hình và F1 để chọn ngưỡng | KT1 I, KT2 B1 | Tối đa F1 cân bằng Precision và Recall, chưa trực tiếp tối thiểu hóa chi phí FN | 07:256–308,460–481 |
| 3 | Giữ 11 nghiên cứu, tách hai nghiên cứu cũ làm bối cảnh | KT1 II, KT2 A2 | #6 và #7 nằm ngoài khoảng 2020–2026 | B5 |
| 4 | Bổ sung tính cỡ mẫu sau phân tích | KT2 C3 | Kịch bản 111 cột, C giả định 0,664 cho mức tham khảo 15.312 lượt so với 42.045 lượt Train. Các lượt cùng bệnh nhân có tương quan | `sample_size_study/formal_sample_size_summary.csv` dòng 2 |
| 5 | Bổ sung ablation và lựa chọn đặc trưng, dùng Spearman trên Train cho phân tích thứ hạng bên cạnh tương quan EDA | KT1 III, KT2 B5 | Kiểm tra đóng góp nhóm biến và khả năng rút gọn | `ablation_rerun.csv`, `correlation.csv`, `comparison.csv` |
| 6 | Tách kết quả chính, ablation lưu trước và lần chạy lại | KT2 B1 | Ba F1 khác nhau. Không dùng số từ các lần fit khác nhau để lập chung một ma trận | A3, `final_test_script09_rerun.csv` |
| 7 | Thu hẹp khẳng định về biến có tại thời điểm dự báo | KT2 C3 | Giờ lấy mẫu và giờ có kết quả có thể khác nhau | A2, D3 |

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
    E --> P["Bảng phân tích bổ sung"]
```

Cột gd mô tả giai đoạn công việc dựa trên nội dung script. C2 phân biệt các nhánh có bằng chứng Git. Đầu ra là tên tệp đối chiếu trong bộ kết quả của nhóm, không bao gồm dữ liệu cá thể trên GitHub.

| Bước | Script trong src/ | Đầu vào | Đầu ra hoặc phiên bản | gd | Phụ trách |
|---|---|---|---|---|---|
| 1 | `src/01_build_hf_preprocessing.py` | hosp v3.1 | `hf_features_v1.csv.gz` | gd2 | N10 |
| 2 | `src/02_add_clinical_features.py` | hf_features_v1.csv.gz | `hf_model_dataset_final.csv.gz` | gd2 | N10 |
| 3 | `src/03_train_baseline.py` | Bảng cuối D4, fold cố định | `logistic_validation_threshold_analysis.csv` | gd4 | N10 |
| 4 | `src/04_train_random_forest.py` | Bảng cuối D4, fold cố định | `random_forest_validation_default_threshold.csv` | gd4 | N10 |
| 5 | `src/05_train_xgboost.py` | Bảng cuối D4, fold cố định | `xgboost_validation_default_threshold.csv` | gd4 | N10 |
| 6 | `src/06_train_lightgbm.py` | Bảng cuối D4, fold cố định | `lightgbm_validation_default_threshold.csv` | gd4 | N10 |
| 7 | `src/07_tune_xgboost.py` | Bảng cuối D4, fold cố định | `xgboost_tuning_cv_results.csv` | gd5 | N10 |
| 8 | `src/08_tune_logistic_regression.py` | Bảng cuối D4, fold cố định | `logistic_tuning_cv_results.csv` | gd5 | N10 |
| 9 | `src/09_final_test_xgboost.py` | Bảng D4, cấu hình 07 | `xgboost_final_test_results.csv` | gd5 | N10 |
| 10 | `src/10_evaluate_ci_calibration.py` | Bảng D4, cấu hình 07 | `xgboost_final_test_metrics_95ci.csv` | gd6 | N10 |
| 11 | `src/11_shap_final_xgboost.py` | Bảng D4, cấu hình 07 | `xgboost_shap_global_importance.csv` | gd6 | N10 |
| 12 | `src/12_fairness_analysis.py` | Bảng D4, cấu hình 07 | `xgboost_final_test_fairness_by_group.csv` | gd6 | N10 |
| 13 | `src/13_error_analysis.py` | Bảng D4, cấu hình 07 | `xgboost_error_analysis_counts.csv` | gd6 | N10 |
| 14 | `src/14_decision_curve_analysis.py` | Bảng D4, cấu hình 07 | `xgboost_final_test_dca_summary.csv` | gd6 | N10 |
| 15 | `src/15_run_ablation.py` | Bảng D4, cấu hình 07 | `ablation_rerun.csv` | gd6 | N10 |
| 16 | `src/16_feature_selection.py` | Bảng D4, cấu hình 07 | `comparison.csv` | gd6 | N10 |
| 17 | `src/17_xgboost_training_tracking.py` | Bảng D4, Train và Validation | `results/tracking/20261226T140343Z/run.json`, lịch sử và hình | gd6 dự kiến | N10 |
| 18 | `src/18_collect_results.py` | 21 CSV tổng hợp | `results/results.json` | gd6 dự kiến | N10 |

### A2. Điểm kiểm soát

| Bước phụ thuộc dữ liệu | Tập dùng để học hoặc ra quyết định | file:dòng |
|---|---|---|
| Tạo fold | Phân tầng nhãn, nhóm theo `subject_id`, seed 42, lưu fold trước huấn luyện | 01:211–225 |
| Loại cột | Loại ID, giờ, nhãn, fold và 5 biến thiếu nhiều. Danh sách cố định trong mã. Chưa chứng minh quyết định ban đầu chỉ dựa trên Train | 07:110–156 |
| Điền thiếu | Trung vị cho biến số, 0 cho khoảng cách khi thiếu, mode cho biến phân loại. Fit trên phần huấn luyện từng fold rồi fit lại trên Train | 07:196–235,256–308 |
| Chuẩn hóa và mã hóa | StandardScaler và OneHotEncoder cùng pipeline, chỉ biến đổi Validation và Test bằng tham số đã học | 07:196–235, 09:328,426,453 |
| SMOTE, lấy mẫu tăng, tăng cường dữ liệu | Không áp dụng trong cấu hình chính. Giữ tỷ lệ dương quan sát được | 07:196–235,256–308 |
| Siêu tham số | RandomizedSearchCV 24 cấu hình, 3 fold nội bộ theo người trên Train. AP tốt nhất 0,4192 | 07:242–308 |
| Ngưỡng | Validation, chọn F1 cao nhất 0,4430 tại 0,30. Giữ ngưỡng khi đánh giá Test | 07:460–481, 09:65 |
| Chọn biến bổ sung | SHAP gộp theo biến gốc và tương quan trên Train, dùng AP Validation chọn Top 20. Test chỉ để mô tả bổ sung | `16_feature_selection.py`, `shap_train.csv`, `comparison.csv` |
| Ablation | Fit lại từng cấu hình trên Train với cùng siêu tham số. Không tối ưu lại sau khi bỏ biến | 15:12–25,49–69 |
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

**T0 là lúc xuất viện** (`dischtime`). D3 liệt kê toàn bộ 41 biến. Mã tính lần nhập tiếp theo trước khi lọc suy tim để không bỏ qua lần tái nhập vì nguyên nhân khác. Dữ liệu tương lai chỉ dùng tạo nhãn. Với xét nghiệm, mã ICD, thủ thuật và thuốc, cần kiểm tra thời điểm thông tin thực sự xuất hiện trên bệnh án. Nếu có sau T0, phải loại giá trị đó, tạo lại biến và đánh giá lại trên dữ liệu độc lập.

### A3. Tái lập từ clone sạch

Quy trình dưới đây dành cho máy Windows được cấp quyền, từ thư mục gốc bản clone có đủ mã, nguồn trong `D:\MIMIC_IV_3_1\hosp` và thư mục đầu ra riêng. Đã chạy công cụ review trên bản clone. Chưa có log chạy lại toàn bộ pipeline từ clone sạch. Cần lưu bản kết quả cũ riêng trước khi chạy.

```powershell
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

Môi trường ghi nhận gồm Python 3.11.0, pandas 2.3.3, NumPy 2.4.6, scikit-learn 1.8.0, XGBoost 3.2.0, LightGBM 4.7.0, SHAP 0.51.0 và Matplotlib 3.10.7. Seed chính 42. Phân tích độ ổn định có thêm 123 và 2026. Chưa có log CPU, RAM, GPU và thời gian chạy toàn bộ.

| Chỉ số Test | KT2 B1 | Báo cáo chính | Chạy lại 09 đã lưu, chưa rõ ngày và SHA | Δ chạy lại − chính |
|---|---|---|---|---|
| sensitivity | 0,6519 | 0,6519 | 0,648772 | -0,003141 |
| specificity | 0,5707 | 0,5707 | 0,571034 | +0,000285 |
| precision | 0,3360 | 0,3360 | 0,335103 | -0,000929 |
| f1 | 0,4435 | 0,4435 | 0,441937 | -0,001536 |
| roc_auc | 0,6633 | 0,6633 | 0,663555 | +0,000301 |
| pr_auc | 0,4143 | 0,4143 | 0,414275 | +0,000023 |

Số chính lấy từ `xgboost_final_test_metrics_95ci.csv`. Lần chạy 09 trong `final_test_script09_rerun.csv` có cùng 14.011 lượt, 5.727 người và ngưỡng 0,30. Theo thứ tự TN, FP, FN, TP, ma trận đổi từ (5.998, 4.511, 1.219, 2.283) sang (6.001, 4.508, 1.230, 2.272). Số FN tăng 11 giải thích mức giảm Recall. Chưa xác định nguyên nhân khác biệt giữa hai lần fit. Cần so hash dữ liệu, thứ tự cột sau mã hóa, cấu hình, phiên bản thư viện và dự báo trong môi trường được cấp quyền.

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

**Lần kiểm tra ngày 26/12/2026** trên nhánh `submit/suy_tim-nhom10`, [SHA 8bbec6a3113ab05ef2a541f00d6eab05ebb544cf](https://github.com/lthuyhang235-chj/hmyt-project/commit/8bbec6a3113ab05ef2a541f00d6eab05ebb544cf). Thời điểm thu thập log là 19:45:28. Máy dùng Python 3.11.0, công cụ review v1.0.0. Nhánh cục bộ đồng bộ với origin, `.venv/` chưa được Git theo dõi.

```powershell
python scripts/validate_submission.py submissions/suy_tim_nhom10
python -X utf8 scripts/review_project.py submissions/suy_tim_nhom10 --milestone m4 --online
```

**Validate đạt [PASSED].** Review M4 tích lũy quét 104 tệp, gồm 16 script Python, 2 tài liệu báo cáo và 18 mục BibTeX. Kết quả gồm **26 đạt, 2 cần cải thiện, 2 chưa đạt, 5 chờ giảng viên đánh giá và 4 không áp dụng**. Màu là dự báo tự động theo tiêu chí. Công cụ không phát hiện vấn đề nghiêm trọng trong phạm vi quét.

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
| M3 | Kỹ thuật huấn luyện & chống quá khớp | 4 | 🟡 Dấu hiệu mức Đạt (70–89%) | 0 | 1 | 0 | 0 |
| M3 | Theo dõi huấn luyện (MLOps Tracking) | 3 | 🔴 Nguy cơ < 70% | 0 | 0 | 1 | 0 |
| M4 | Hệ thống đa độ đo y tế & khoảng tin cậy | 6 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 4 | 0 | 0 | 0 |
| M4 | Khả năng giải thích y khoa (XAI) | 6 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 1 |
| M4 | Phân tích lỗi sai (Error Analysis) | 3 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 0 |

**FINAL** chưa được đánh giá vì lần chạy dùng `--milestone m4`. Phần liêm chính và dữ liệu có hai phát hiện bổ sung ở B2. Công cụ ghi nhận 2 tác giả trong 97 commit liên quan. Chưa có `repo_link_optional` để kiểm tra báo cáo tuần. Máy thiếu `pdftotext` nên phụ lục PDF chưa được đọc. Mã `suy_tim` khớp manifest, nhưng mô tả mặc định của đề tài trong công cụ là dự báo đợt cấp. Nhóm dùng kết cục tái nhập viện 30 ngày như KT1 và KT2, cần xác nhận cách ánh xạ với giảng viên.

### B2. Xử lý phát hiện

Bốn dòng dưới đây lấy từ lần review ở B1. Số dòng của `review_result.txt` tham chiếu bản lưu nội bộ. Chưa có SHA sửa hoặc log kiểm tra lại toàn kho. N10 là nhóm phụ trách dự kiến.

| Mã check | Mức | Bằng chứng | Nhận định | Xử lý hoặc giải trình | Phụ trách | Review lại |
|---|---|---|---|---|---|---|
| `M3.REGULARIZATION` | ⚠️ | `review_result.txt:148–151`, 17:47–78 | Thiếu hình ở lần quét đầu | Đã ghi 400 vòng, xuất hai đường cong và phân tích tại A3.1 | N10 | PASS khi kiểm riêng, chờ SHA và review toàn kho |
| `M3.TRACKING` | ❌ | `review_result.txt:156`, 17:50–68 | Thiếu log ở lần quét đầu | Đã ghi TensorBoard cục bộ cho lần fit bổ sung. Bốn ảnh 03–06 cùng bước 400, đối chiếu với CSV dòng 401 và run.json | N10 | PASS khi kiểm riêng, chờ SHA và review toàn kho |
| `I.CITATION_INTEGRITY` | ❌ | `review_result.txt:199`, commit `2bc6beb` | Cảnh báo DOI MIMIC-IV là dương tính giả. Đã xác định 3 mục BibTeX còn lại ở B5 | Giữ DOI do PhysioNet công bố. Đối chiếu tiêu đề, loại tài liệu và DOI theo B5 | N10 | Chưa chạy |
| `I.RESULT_TRACE` | ⚠️ | `review_result.txt:202`, 10:574–577, `xgboost_final_test_metrics_95ci.csv:2–10` | Có CSV tổng hợp trong hồ sơ nhóm. Chưa xác nhận đủ đầu ra ở SHA đã quét cho 145 số liệu | Đối chiếu đường dẫn tại SHA và quy tắc nhận diện của công cụ. Bổ sung bảng ánh xạ từ số liệu sang tệp, dòng và lần fit. Chỉ công bố kết quả tổng hợp | N10 | Chưa chạy |

**Phạm vi kiểm tra sau sửa.** Chạy riêng ba hàm kiểm tra của công cụ lớp với mã đã cập nhật, các đầu ra tổng hợp và bản KT2 Markdown dùng thử. Hai tiêu chí M3 đều PASS. I.RESULT_TRACE khớp 75/87 số trong bản thử. Chưa thể suy ra kết quả đối với 145 số của lần kiểm tra gốc. Tại `scripts/review_project.py:640–644,963–978`, công cụ bỏ qua các CSV trong `report/`. Script 18 tạo `results/results.json` từ các bảng gốc, lưu tên tệp, số dòng và checksum. Cần ghi SHA sau commit và chạy lại trên thư mục nộp đầy đủ.

**Tự rà bổ sung.** TC01–TC04 là nhận xét riêng của nhóm.

| Mã | Mức | Vị trí | Kết luận | Hành động | Phụ trách | Trạng thái |
|---|---|---|---|---|---|---|
| TC01 | ⚠️ | `final_test_script09_rerun.csv:2` và `xgboost_final_test_metrics_95ci.csv:6` | Chênh lệch thật về F1 | Tách hai lần chạy tại A3, lưu cấu hình và hash khi chạy lại | N10 | Chưa có SHA sửa |
| TC02 | ⚠️ | 01:145–193 | Lọc charttime chưa chứng minh kết quả đã được trả trước T0 | So sánh storetime với dischtime, đếm giá trị đến muộn và chạy phân tích độ nhạy | N10 | Chưa chạy |
| TC03 | ⚠️ | 15:12–19 | Hai nhóm cùng chứa n_diagnoses. Nhóm thuốc vẫn giữ n_unique_drugs khi bỏ cờ thuốc | Đổi cách diễn giải thành bỏ năm cờ thuốc, không cộng các mức giảm giữa các nhóm | N10 | Đã rà định nghĩa, chưa có commit |
| TC04 | ⚠️ | 07:110–156 | Thiếu minh chứng chọn ngưỡng thiếu dữ liệu trên Train | Tính tỷ lệ thiếu riêng từng fold và so danh sách loại | N10 | Chưa chạy |

### B3. Review nội bộ qua PR

Chưa có hai PR nội bộ đủ minh chứng. [PR số 1](https://github.com/lthuyhang235-chj/hmyt-project/pull/1) phục vụ nộp bài. Bảng dưới là kế hoạch phân công đề xuất, chưa xác nhận đóng góp.

| PR | Tác giả dự kiến | Reviewer dự kiến | Nội dung cần review | Commit sửa | Bài học cần kiểm tra |
|---|---|---|---|---|---|
| Chưa mở, gd5 → gd6 | 20233749 | 20233815 | Đối chiếu 09, 15 và ma trận nhầm lẫn | Chưa có | Cùng tham số vẫn cần lưu phiên bản lần fit |
| Chưa mở, gd6 → gd7 | 20233815 | 20233749 | Rà T0, DMP và nguồn từng bảng | Chưa có | Phân biệt thời điểm đo với thời điểm sử dụng được |

Điều kiện hoàn tất là có liên kết PR, reviewer khác tác giả và ít nhất một bình luận dẫn đến commit sửa truy vết được.

### B4. Biomedical Reproducibility Checklist

| Mục | Đạt / Chưa | Bằng chứng | Kế hoạch nếu Chưa |
|---|---|---|---|
| Dữ liệu được phép dùng, nguồn, phiên bản, liên kết, không định danh | Chưa | I.PHI và I.DATA_LICENSE đạt tại SHA đã quét. Cần rà lịch sử tệp SHAP trước các commit xóa `0b557fa`, `44d944d` | Xác nhận quyền của người xử lý và kiểm tra lịch sử Git, không công khai giấy tờ cá nhân |
| Chia theo bệnh nhân và assert | Đạt | 07:93–98,263 | Duy trì kiểm tra |
| Imputer, scaler, chọn biến, SMOTE chỉ học trên Train | Chưa | 07:196–235 có pipeline. Quyết định loại 5 biến chưa có log Train | Lưu bảng thiếu Train theo fold |
| Cố định seed | Đạt | 01:22 và seed 42 của quy trình chính | Lưu kèm cấu hình |
| requirements.txt cố định và README có lệnh | Chưa | `5532852` cập nhật requirements và `38ba474` cập nhật README, chưa kiểm chứng cài sạch | Kiểm tra cài đặt và lưu log môi trường |
| Sens, Spec, F1, ROC-AUC, PR-AUC kèm KTC 95% | Đạt | `xgboost_final_test_metrics_95ci.csv:2–10` | Duy trì cùng lần đánh giá |
| XAI và phân tích lỗi | Đạt | `xgboost_shap_global_importance.csv` và `xgboost_error_analysis_counts.csv` | Chỉ công bố tổng hợp |
| Truy vết số liệu về đầu ra | Chưa | Đã truy vết kết quả chính nhưng chưa xác minh toàn bộ số trong bảng | Chạy lại review và rà thủ công số còn thiếu |
| Trích dẫn trong .bib và DOI đã xác minh | Chưa | Kiểm tra online báo 4 mục cần đối chiếu, xem B5 | Đối chiếu từng khóa BibTeX với DOI |
| AI Disclosure và `docs/ai_disclosure_log.md` | Chưa | Có phần F và commit `61758f0` tạo nhật ký, cần kiểm tra nội dung và vị trí hiện tại | Đối chiếu nhật ký với phần F trước nộp |

### B5. Review lại y văn

Đối chiếu cột P của `01_ Review results.xlsx` với KT2 A2 theo DOI cho 11/11 bài trùng, thêm 0, bỏ 0. Tám trường được đối chiếu theo cấu trúc số thứ tự, tác giả và năm, DOI, dữ liệu, phương pháp, kết quả, kiểm định ngoài và hạn chế. Hai bài #6 (2018) và #7 (2019) được giữ để giải thích bối cảnh. Còn 9 bài thuộc giai đoạn 2020–2026.

Lấy mẫu không hoàn lại bằng `import random` và `random.Random(42).sample(range(1, 12), 3)` cho thứ tự 11, 2, 1. Chọn AUROC đầu tiên ở cột H mỗi dòng.

| Bài | Giá trị trong ma trận | Vị trí đối chiếu | Khớp? |
|---|---|---|---|
| #11 Shakya, 2025 | H12, AUROC ≈ 0,65 | [PDF, trang 1, Results](https://medinform.jmir.org/2025/1/e73020/PDF), biểu diễn mã bằng embedding | Khớp ở mức làm tròn |
| #2 Zhai, 2026 | H3, AUROC 0,968 | [Abstract, Results](https://link.springer.com/article/10.1186/s12911-026-03682-z) | Khớp bản HTML, còn thiếu trang PDF. Kết cục là tử vong ICU |
| #1 van Es, 2025 | H2, AUC 0,74 | [Hình 4B](https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/ehf2.15395) | Khớp, khác bối cảnh theo dõi |

**Kiểm DOI trực tuyến.** Phạm vi kiểm tra là 18 mục trong `.bib`. Danh mục này rộng hơn 11 bài trong ma trận KT1. Lần kiểm tra ngày 26/12/2026 ghi nhận bốn trường hợp.

| Mục | Kết quả và hướng xử lý |
|---|---|
| `10.13026/kpb9-mt58` | Công cụ không tìm thấy trên Crossref. [PhysioNet, MIMIC-IV v3.1](https://physionet.org/content/mimiciv/3.1/) ghi đúng DOI này. Giữ nguyên và dẫn nguồn trong giải trình. |
| `10.2196/46934` | [JMIR, 2023](https://www.jmir.org/2023/1/e46934/) xác nhận DOI. Bản sửa cập nhật tiêu đề, tác giả và tên tạp chí của bài #10 thành Journal of Medical Internet Research. Nghiên cứu dùng cửa sổ **100 ngày**, không dùng làm đối chứng trực tiếp cho 30 ngày. |
| `10.1145/2939672.2939785` | [Kỷ yếu ACM](https://doi.org/10.1145/2939672.2939785) về XGBoost. Công cụ hiển thị tiêu đề ngắn XGBoost. Bản gốc giữ phụ đề A Scalable Tree Boosting System. Công cụ chỉ lấy title đầu tiên và so độ tương đồng ở `scripts/review_project.py:925–936`. |
| 1/18 mục thiếu DOI | `Lundberg2017SHAP`, bản gốc `report/references.bib:127–135`. Giữ [URL kỷ yếu NeurIPS 2017](https://proceedings.neurips.cc/paper_files/paper/2017/hash/8a20a8621978632d76c43dfd28b67767-Abstract.html) vì trang trích dẫn không nêu DOI cho bản kỷ yếu. |

**So sánh với công trình gần nhất.** Shakya cùng nghiên cứu suy tim trên MIMIC-IV, AUROC khoảng 0,65 so với 0,6633 (KTC 95% 0,6492–0,6772) của N10. Tỷ lệ dương khoảng 19% so với 24,99% ở Test của nhóm. Khác biệt về tiêu chuẩn tuyển chọn, biểu diễn bệnh án, chia tập và tỷ lệ dương khiến AP, PPV và AUROC không thể dùng để khẳng định mô hình nào vượt trội. Không so trực tiếp với dự báo tử vong ICU.

## C. Quản lý dự án

### C1. Kế hoạch so với thực tế

Ngày 09/11 là mốc có bằng chứng trong [KT2 B4](https://github.com/fossbk-spec/hmyt-project/blob/d1ef5a2bb173f25c08852b4d135728122e1a898c/submissions/suy_tim-N10/report/kiem_tra_lan_2.md#L129-L141). Dấu ≤ biểu thị giới hạn trên của ngày hoàn thành hoặc độ lệch, tránh suy diễn ngày làm xong từ ngày nộp.

| Việc | Phụ trách | Mốc | Dự kiến 2026 | Ngày xong 2026 | Bằng chứng | Lệch và lý do |
|---|---|---|---|---|---|---|
| So sánh, tối ưu XGBoost, chốt ngưỡng | N10 | M3 | 08/11 | ≤09/11 | d1ef5a2, 03–09 | ≤+1 ngày, thiếu ngày fit |
| KTC và hiệu chuẩn | N10 | M3 | 08/11 | ≤09/11 | d1ef5a2, 10 | ≤+1 ngày, thiếu ngày chạy |
| SHAP toàn cục và cục bộ | N10 | M3 | 08/11 | ≤09/11 | d1ef5a2, 11 | ≤+1 ngày, thiếu ngày xuất |
| Fairness và phân tích lỗi | N10 | M3 | 08/11 | ≤09/11 | d1ef5a2, 12–13 | ≤+1 ngày, thiếu ngày xuất |
| DCA | N10 | M3 | 08/11 | ≤09/11 | d1ef5a2, 14 | ≤+1 ngày, thiếu ngày chạy |
| FAIR, từ điển, checksum, datasheet | N10 | M4 | 22/11 | KT2 ghi xong ≤09/11 | d1ef5a2, C1 | Sớm ít nhất 13 ngày theo trạng thái KT2 |
| TRIPOD+AI | N10 | M4 | 22/11 | KT2 ghi xong ≤09/11 | KT2 B4, 52/52 mục đã điền trạng thái | Sớm ít nhất 13 ngày, cần xác nhận vị trí sau `256e1b2` |
| PROBAST+AI | N10 | M4 | 22/11 | Có bản ≤09/11 | d1ef5a2, C3 | Sớm ít nhất 13 ngày cho bản đầu, đánh giá lại tại E2 |
| Báo cáo, slide, README, tái lập | N10 | M4 | 22/11 | Chưa xác nhận toàn bộ | `38ba474` cập nhật README ngày 25/12 | Sau mốc 33 ngày vẫn có chỉnh sửa, thiếu log clone sạch |
| Nộp và trình bày | N10 | Final | 13/12 | Chưa có xác nhận | KT2 B4 ghi dự kiến | Chưa tính được do thiếu ngày thực tế |
| Đối chiếu ablation và cỡ mẫu | N10 | Bổ sung | Không có mốc riêng | Có kết quả khi rà 26/12 | `ablation_rerun.csv`, `formal_sample_size_summary.csv` | Không có hạn gốc |
| Chọn biến và cập nhật minh chứng | N10 | Bổ sung | Không có mốc riêng | Cập nhật 25/12 | `a4494d1`, `9efcce3`, script 16 | Không có hạn gốc |
| Chuẩn hóa tên thư mục | N10 | Bổ sung | Không có mốc riêng | 25/12 | `2dfd42a`, `8bbec6a` | Theo yêu cầu đổi đường dẫn |
| Kiểm tra tự động lần đầu có log đầy đủ | N10 | M4 | Không có hạn riêng | 26/12 | `8bbec6a`, B1 | Chưa có lần kiểm tra toàn kho sau sửa |
| Theo dõi XGBoost, bổ sung learning curve | N10 | Sau M4 | Phát sinh từ B1 | 26/12 | `run.json`, A3.1 và ảnh 01–06 | Không có hạn riêng |

### C2. Kỷ luật Git

| Nhánh | Có? | SHA cuối |
|---|---|---|
| gd1 | Không thấy trong danh sách ref ngày 26/12 | Không có ref để lấy SHA |
| gd2 | Không thấy | Không có ref để lấy SHA |
| gd3 | Không thấy | Không có ref để lấy SHA |
| gd4 | Không thấy | Không có ref để lấy SHA |
| gd5-proposed-model | Có trên origin | `51d39dfa7d0ab62af3bb422d04c0847ecf1b5968` |
| gd6-evaluation-xai | Không thấy | Không có ref để lấy SHA |
| gd7-ieee-paper | Không thấy | Không có ref để lấy SHA |
| submit/suy_tim-nhom10 | Có ở local và origin | `8bbec6a3113ab05ef2a541f00d6eab05ebb544cf` |

**Phạm vi thư mục nộp.** `M1.GIT` tại `review_result.txt:81` ghi 0/97 commit đúng mẫu `<type>(<scope>): <subject>`, tương đương **0%**. `I.CONTRIBUTION` dòng 206 ghi 2 tác giả. Lệnh dùng để tính là `python -X utf8 scripts/review_project.py submissions/suy_tim_nhom10 --milestone m4 --online`. Chưa có dữ liệu Issue để đếm số tuần báo cáo trên 15 tuần. Không suy ra số tuần bằng 0. Nhánh không hiện trong danh sách hiện tại có thể đã bị xóa hoặc chưa được đẩy lên origin.

**Phạm vi toàn kho.** `git shortlog -sn --all` và `git log --all` cho 152 commit. Trong đó alias `cuubong163` có 97, `ltchj235` có 41 và ba tác giả khác có tổng 14. Đây là số liệu toàn bộ các nhánh, bao gồm cả lịch sử kho gốc. Không thể kết luận 97 commit trong thư mục do một người thực hiện. Cần xác nhận ánh xạ alias và đếm riêng theo đường dẫn để báo cáo đóng góp của từng thành viên.

```powershell
git shortlog -sn HEAD -- submissions/suy_tim_nhom10
git shortlog -sn HEAD -- submissions/suy_tim-N10 submissions/suy_tim_nhom10
```

### C3. Vai trò và đóng góp

KT2 B4 ghi đồng thực hiện. Bảng quy chiếu theo sản phẩm, chưa đủ bằng chứng quy số giờ hay tỷ lệ cá nhân.

| Vai trò CRediT | MSSV/alias | Sản phẩm | Bằng chứng | So với KT1 |
|---|---|---|---|---|
| Conceptualization – xây dựng câu hỏi | N10 | Quần thể, T0, nhãn và chi phí FN | KT1 I, 01:74–104 | Giữ câu hỏi ban đầu |
| Data curation – quản lý dữ liệu | N10 | Cohort, biến, từ điển, checksum | 01–02, D3–D4 | Bổ sung quản lý phiên bản |
| Software và Formal analysis – lập trình, phân tích | N10 | Baseline, tối ưu, KTC, SHAP, ablation | 03–16, KT2 B4 | Mở rộng kiểm tra độ ổn định |
| Writing và Visualization – viết và trực quan hóa | N10 | Báo cáo, hình và slide | KT2 B4, `38ba474` | Bổ sung giới hạn và đối chiếu |

Chưa xác minh có đổi người giữa các vai trò trong bảng đóng góp KT1. Phân công tại B3 chỉ áp dụng cho PR dự kiến.

### C4. Rủi ro và nhật ký quyết định

| Rủi ro hoặc câu hỏi KT2 B5 | Điều đã xảy ra | Cách xử lý | Bằng chứng |
|---|---|---|---|
| Chỉ kiểm định nội bộ | Chưa có cơ sở thứ hai | Giới hạn kết luận, đề xuất kiểm định ngoài | 07:75–98 |
| PPV thấp | 4.511 FP trong 6.794 cảnh báo | Báo cáo số lượt cần xem xét và lợi ích ròng | E1, `xgboost_final_test_dca_summary.csv` |
| Độ nhạy thấp ở tuổi ≥85 | Recall 55,43%, thấp hơn toàn tập 9,76 điểm phần trăm | Báo cáo riêng, cần KTC và cỡ nhóm trước khi thay ngưỡng | `xgboost_final_test_fairness_by_group.csv` |
| Chưa rõ yêu cầu ablation | Có 7 cấu hình | So sánh trên Validation và công bố khác biệt giữa các lần fit | 15:12–69, A3 |

Ngày dưới đây là ngày có tài liệu xác nhận quyết định, chưa xác định ngày họp.

| Ngày ghi nhận | Quyết định | Phương án đối chiếu | Lý do | Bằng chứng |
|---|---|---|---|---|
| 19/10/2026 | Ưu tiên độ nhạy | Accuracy | Lớp âm chiếm khoảng 75%, Accuracy có thể che giấu FN | KT1 I |
| 09/11/2026 | Chia theo người | Chia ngẫu nhiên từng lượt | Cùng người có thể nhập nhiều lần | KT2 C3, 07:93–98 |
| 09/11/2026 | Chọn XGBoost qua AP | LR, RF, LightGBM | AP Validation 0,4076 so với LR 0,4063, mức chênh nhỏ | KT2 B1, 03–07 |
| 09/11/2026 | Chốt 0,30 theo F1 | Giữ 0,50 | Cân bằng độ nhạy và độ chính xác dương trên Validation | 07:460–481 |

Rủi ro còn lại gồm chưa tái lập đúng ma trận, chưa xác minh thời điểm có biến, thiếu bằng chứng Git và thiếu bộ kiểm định mới cho các phương án phát triển sau khi đã xem Test.

## D. Quản lý dữ liệu nghiên cứu

### D1. Vòng đời dữ liệu

| Giai đoạn hoặc lớp ngang | Việc đã làm | Bằng chứng | Khoảng trống |
|---|---|---|---|
| 1. Lập kế hoạch | Xác định một lượt xuất viện là đơn vị dự báo | KT1 I, D2 | DMP được hệ thống hóa sau phân tích |
| 2. Thu thập | Sử dụng hosp v3.1 theo hồ sơ KT2 | 01:16–31 | Thiếu ngày tải, dung lượng và hash từng bảng nguồn |
| 3. Xử lý và làm sạch | Kiểm thời gian, mã suy tim, tuổi, tử vong và LOS | 01:57–104 | Thiếu số loại ở mỗi bước |
| 4. Chuẩn hóa | Chuẩn hóa mã ICD và ánh xạ xét nghiệm | 01:65–70,145–193 | Chưa kiểm tra đầy đủ đơn vị nguồn |
| 5. Phân tích và tái lập | Lưu fold, cấu hình và bảng kết quả | 07:75–98, A3 | Cần tái lập từ clone sạch |
| 6. FAIR và chia sẻ | Có từ điển, datasheet, checksum và kết quả tổng hợp | KT2 C1, D4 | Rà tệp công khai ở cả lịch sử Git |
| 7. Lưu trữ và hủy | Phân biệt dữ liệu cục bộ và báo cáo công khai | README, D2 | Chưa có biên bản hủy và kiểm tra bản sao |
| Quản trị | Truy vết bằng commit và checksum | `d1ef5a2`, `checksums.txt:4` | Thiếu sổ phiên bản theo từng lần chạy |
| Bảo mật và riêng tư | Tách bảng theo lượt khỏi báo cáo tổng hợp | 01:3, D2 | Kiểm soát cả SHAP cục bộ và log |
| Pháp lý và đạo đức | Ghi nhận nguồn khử định danh và truy cập có điều kiện | KT2 C1, liên kết D2 | Xác minh quyền từng người khi xử lý |
| Data Steward | Xác định nhiệm vụ tại D2 | D2 mục 6 | Chưa chỉ định cá nhân và chưa có Issue giám sát |

### D2. DMP rút gọn

1. **Loại dữ liệu.** Nguồn [MIMIC-IV Clinical Database v3.1](https://physionet.org/content/mimiciv/3.1/) gồm các bảng CSV nén gzip của module `hosp`, trong đó có bệnh nhân, lượt viện, mã chẩn đoán, thủ thuật, thuốc, xét nghiệm, danh mục xét nghiệm và OMR. Bảng dẫn xuất `hf_model_dataset_final.csv.gz` có 70.066 lượt của 28.376 người, 41 biến dự báo gốc và 111 cột sau biến đổi ở cấu hình đầy đủ. CSV tổng hợp và PNG phục vụ báo cáo. Trọng số nếu lưu, bảng dự báo và SHAP từng ca thuộc phạm vi kiểm soát. Chưa có kiểm kê dung lượng thô, dẫn xuất và trọng số. Đo riêng số byte từng thư mục khi khóa phiên bản.
2. **Công cụ và mã nguồn.** Dùng Python 3.11.0 và các phiên bản tại A3. Script 01–02 tạo dữ liệu, 03–14 phát triển và đánh giá, 15–16 kiểm tra bổ sung. Mỗi lần chạy cần lưu SHA, phiên bản thư viện, seed, dấu thời gian, hash dữ liệu và mã lần chạy trong sổ nội bộ.
3. **Chuẩn dữ liệu.** Khóa người là `subject_id`, khóa lượt là `hadm_id`. Dùng ICD-9 và ICD-10 có trường phiên bản. Giữ mã xét nghiệm `itemid` và đối chiếu nhãn, đơn vị với danh mục gốc. Chưa ánh xạ sang LOINC hay FHIR nên cần kiểm tra lại khi chuyển cơ sở. DICOM không áp dụng vì nguồn là bảng bệnh án.
4. **Bảo tồn và thời hạn.** Tách `hosp`, `processed` và `results` trên máy được phép sử dụng. Quản lý mã và báo cáo tổng hợp bằng Git. Giữ tài liệu công khai theo phiên bản nộp. Đề xuất kiểm kê khi kết thúc học phần, xóa dữ liệu hạn chế và bản sao khi hết mục đích hoặc hết quyền theo DUA, ghi ngày và người xác nhận. Chưa có xác nhận đã hủy.
5. **Truy cập và tái sử dụng.** KT2 C1 ghi nhận truy cập được cấp quyền. Từng người dùng phải đáp ứng điều kiện của nguồn. Dữ liệu đã khử định danh vẫn có nguy cơ liên kết qua chuỗi ngày, bệnh hiếm, tuổi, thuốc và mã ca. Không đưa bản ghi, dự báo từng lượt, tệp SHAP cá thể hay khóa định danh lên Git công khai hoặc dịch vụ AI. Rà soát nhóm quá nhỏ trước khi công bố. Việc chia sẻ mô hình dẫn xuất cần đối chiếu [hướng dẫn PhysioNet](https://physionet.org/news/post/mimic-derived-datasets-models/).
6. **Giám sát.** Chưa chốt Data Steward. Đề xuất nhóm chỉ định một thành viên quản lý danh mục dữ liệu, thành viên còn lại xác nhận độc lập. Hằng tuần và trước mỗi lần công bố, kiểm quyền, hash, số hàng, giao ID, thời điểm biến và tệp sắp đưa lên Git. Ghi Issue bằng MSSV, ngày, SHA, kết quả và hành động khắc phục, không ghi ID bệnh nhân.

### D3. Protocol – DMP – CRF và từ điển dữ liệu

| Vai trò | Tài liệu và chức năng |
|---|---|
| Protocol | [KT1 phần I–IV](https://docs.google.com/document/d/13433pUtJS059yOYl-OOZE7meXlYyNv01/edit?usp=sharing) và `src/01_build_hf_preprocessing.py:57–104` quy định câu hỏi, đối tượng, nhãn và thời điểm |
| DMP | `report/bai_kiem_tra/kiem_tra_lan_3.md` mục D2 cùng `datasheet.md` và `checksums.txt` quy định quyền, phiên bản và thời hạn |
| CRF điện tử hồi cứu | `processed/hf_model_dataset_final.csv.gz` lưu nội bộ, một dòng mỗi lượt. `data_dictionary.csv` mô tả cấu trúc. Không phát hành giá trị từng người |

Tỷ lệ thiếu dưới đây lấy từ `data_dictionary.csv` trước bước điền thiếu của mô hình, sau xử lý dữ liệu nguồn. Các giá trị 0 ở biến đếm và cờ không đảm bảo bệnh án luôn đầy đủ. Miền giá trị nêu quy tắc hoặc ví dụ mã hóa, không phải cực trị quan sát. “Cần kiểm” nghĩa là có thông tin hồi cứu nhưng chưa xác nhận truy cập được tại T0.

| Tên biến | Định nghĩa | Kiểu | Đơn vị | Miền giá trị / mã hóa | Có tại T0? | Nguồn (cột gốc) | % thiếu |
|---|---|---|---|---|---|---|---|
| `age` | Tuổi bệnh nhân tại lượt nhập viện | Nguyên | Năm | ≥18 | Có | patients.anchor_age + năm nhập − anchor_year | 0,00% |
| `gender` | Giới tính hành chính của bệnh nhân | Phân loại | Danh mục | F / M | Có | patients.gender | 0,00% |
| `los_days` | Thời gian nằm viện của lượt nhập viện hiện tại | Số | Ngày | ≥1 | Có | admissions.dischtime − admittime | 0,00% |
| `admission_type` | Loại nhập viện | Phân loại | Danh mục | Ví dụ: EW EMER., URGENT, ELECTIVE, OBSERVATION ADMIT... | Có | admissions.admission_type | 0,00% |
| `insurance` | Loại bảo hiểm/nguồn thanh toán | Phân loại | Danh mục | Medicare, Medicaid, Private, Other, No charge | Có | admissions.insurance | 0,28% |
| `race` | Nhóm race/ethnicity hành chính ghi nhận trong EHR | Phân loại | Danh mục | Các nhãn race/ethnicity của MIMIC-IV | Có | admissions.race | 0,00% |
| `marital_status` | Tình trạng hôn nhân | Phân loại | Danh mục | MARRIED, SINGLE, DIVORCED, WIDOWED | Có | admissions.marital_status | 2,40% |
| `admission_location` | Nguồn/vị trí bệnh nhân đến trước khi nhập viện | Phân loại | Danh mục | Ví dụ: EMERGENCY ROOM, TRANSFER FROM HOSPITAL... | Có | admissions.admission_location | 0,00% |
| `discharge_location` | Nơi đến sau khi xuất viện | Phân loại | Danh mục | Ví dụ: HOME, HOME HEALTH CARE, REHAB, SNF, HOSPICE... | Khi chốt nơi đến | admissions.discharge_location | 7,61% |
| `prior_admissions` | Tổng số lượt nhập viện trước lượt hiện tại | Nguyên | Số lượt | ≥0 | Có | admissions.admittime theo subject_id | 0,00% |
| `prior_hf_admissions` | Số lượt nhập viện do/ liên quan suy tim trước lượt hiện tại | Nguyên | Số lượt | ≥0 | Có | admissions.admittime theo subject_id và diagnoses_icd.icd_code | 0,00% |
| `prior_admissions_30d` | Số lượt nhập viện trong 30 ngày trước lượt hiện tại | Nguyên | Số lượt | ≥0 | Có | admissions.admittime theo subject_id | 0,00% |
| `prior_admissions_90d` | Số lượt nhập viện trong 90 ngày trước lượt hiện tại | Nguyên | Số lượt | ≥0 | Có | admissions.admittime theo subject_id | 0,00% |
| `prior_admissions_1y` | Số lượt nhập viện trong 1 năm trước lượt hiện tại | Nguyên | Số lượt | ≥0 | Có | admissions.admittime theo subject_id | 0,00% |
| `days_since_last_discharge` | Số ngày từ lần xuất viện gần nhất đến lần nhập viện hiện tại | Số | Ngày | Số thực hoặc thiếu | Có | admissions.admittime − dischtime trước | 24,61% |
| `n_diagnoses` | Số chẩn đoán ghi nhận trong lượt nhập viện | Nguyên | Số chẩn đoán | ≥0 | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `n_procedures` | Số thủ thuật ghi nhận trong lượt nhập viện | Nguyên | Số thủ thuật | ≥0 | Cần kiểm | procedures_icd.icd_code | 0,00% |
| `n_unique_drugs` | Số thuốc duy nhất ghi nhận trong lượt nhập viện | Nguyên | Số thuốc | ≥0 | Cần kiểm | prescriptions.drug | 0,00% |
| `creatinine_last` | Giá trị creatinine gần thời điểm xuất viện nhất | Số | mg/dL | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 1,97% |
| `bun_last` | Giá trị blood urea nitrogen gần thời điểm xuất viện nhất | Số | mg/dL | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 2,02% |
| `sodium_last` | Nồng độ sodium gần thời điểm xuất viện nhất | Số | mEq/L | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 2,09% |
| `potassium_last` | Nồng độ potassium gần thời điểm xuất viện nhất | Số | mEq/L | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 1,94% |
| `hemoglobin_last` | Hemoglobin gần thời điểm xuất viện nhất | Số | g/dL | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 2,87% |
| `wbc_last` | Số lượng bạch cầu gần thời điểm xuất viện nhất | Số | K/µL | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 2,93% |
| `platelet_last` | Số lượng tiểu cầu gần thời điểm xuất viện nhất | Nguyên | K/µL | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 2,72% |
| `glucose_last` | Glucose gần thời điểm xuất viện nhất | Nguyên | mg/dL | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 2,62% |
| `bicarbonate_last` | Bicarbonate gần thời điểm xuất viện nhất | Nguyên | mEq/L | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 2,42% |
| `chloride_last` | Chloride gần thời điểm xuất viện nhất | Nguyên | mEq/L | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 2,19% |
| `calcium_last` | Calcium toàn phần gần thời điểm xuất viện nhất | Số | mg/dL | Giá trị số theo đơn vị gốc | Cần kiểm giờ trả | XN · labevents.valuenum | 5,70% |
| `has_prior_admission` | Chỉ báo bệnh nhân có ít nhất một lượt nhập viện trước hay không | Nhị phân | Cờ | 0 không, 1 có | Có | admissions.admittime theo subject_id | 0,00% |
| `diabetes` | Chỉ báo có bệnh đái tháo đường | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `ckd` | Chỉ báo có bệnh thận mạn | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `copd` | Chỉ báo có COPD | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `atrial_fibrillation` | Chỉ báo có rung nhĩ | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `cad` | Chỉ báo có bệnh động mạch vành | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `anemia` | Chỉ báo có thiếu máu | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | diagnoses_icd.icd_code | 0,00% |
| `beta_blocker` | Chỉ báo có sử dụng thuốc chẹn beta trong lượt nhập viện | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | prescriptions.drug | 0,00% |
| `acei_arb_arni` | Chỉ báo có sử dụng ACEI/ARB/ARNI | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | prescriptions.drug | 0,00% |
| `mra` | Chỉ báo có sử dụng mineralocorticoid receptor antagonist | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | prescriptions.drug | 0,00% |
| `loop_diuretic` | Chỉ báo có sử dụng lợi tiểu quai | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | prescriptions.drug | 0,00% |
| `sglt2_inhibitor` | Chỉ báo có sử dụng thuốc ức chế SGLT2 | Nhị phân | Cờ | 0 không, 1 có | Cần kiểm | prescriptions.drug | 0,00% |

Trong bảng, XN được ghép theo `labevents.itemid` với `d_labitems.label`, lấy `valuenum` cuối theo `charttime` trong lượt viện. Cần đối chiếu `valueuom` và `storetime`. Biến chẩn đoán sử dụng thêm `icd_version`. Cờ thuốc phản ánh tên thuốc trong đơn ở lượt đó, không chứng minh bệnh nhân đã dùng thuốc.

**Cột ngoài mô hình.** `subject_id` chia nhóm, `hadm_id` nối bảng, `admittime` và `dischtime` xác định cửa sổ, `cv_fold` quản lý tập, `readmit_30d` là nhãn sau T0. Năm biến bị loại gồm `bmi_last`, `dbp_last`, `sbp_last`, `weight_kg_last` và `egfr_last`. Không đưa các cột này vào X.

### D4. Truy vết nguồn gốc

Đơn vị trong sơ đồ là **người / lượt**. Các bước chưa lưu bộ đếm được ghi rõ để tránh lấy tổng của toàn bộ MIMIC thay cho mẫu sau lọc.

```mermaid
flowchart TD
    A["hosp v3.1 · chưa lưu số người và lượt ban đầu"] --> B["Đủ khóa và thời gian hợp lệ · chưa lưu số còn lại"]
    B --> C["Tìm lần nhập kế tiếp trên toàn bộ lượt hợp lệ"]
    C --> D["ICD-9 428 hoặc ICD-10 I50 theo tiền tố · thiếu số trung gian"]
    D --> E["Tuổi từ 18, sống khi xuất viện, LOS từ 1 ngày"]
    E --> F["Sau xử lý · 28.376 người / 70.066 lượt"]
    F --> T["Train · 16.904 / 42.045"]
    F --> V["Validation · 5.745 / 14.010"]
    F --> S["Test · 5.727 / 14.011"]
```

| Tập | Fold | Người | Lượt | Y = 1 | Y = 0 |
|---|---|---:|---:|---:|---:|
| Train | 2, 3, 4 | 16.904 | 42.045 | 10.517 | 31.528 |
| Validation | 1 | 5.745 | 14.010 | 3.503 | 10.507 |
| Test | 0 | 5.727 | 14.011 | 3.502 | 10.509 |
| Tổng | 0–4 | 28.376 | 70.066 | 17.522 | 52.544 |

KT1 ghi 70.066 lượt và 17.522 lượt dương. Validation và Test khớp KT2 B1. Tỷ lệ dương toàn bộ bằng 17.522/70.066 ≈ 25,01%. Số lượt cao hơn số người do có người nhập viện nhiều lần.

**Phiên bản dữ liệu.** `checksums.txt:4` ghi SHA-256 của `processed/hf_model_dataset_final.csv.gz` từ MIMIC-IV v3.1 là `E25F1CA4AB818A97A5B90AFF2182E6C118792F7C94101196EEBCFB707CEB762A`. KT2 C1 ghi cùng tên tệp và phiên bản, dẫn tới tệp checksum. Chưa có hai bản hash độc lập tại hai thời điểm để kết luận tệp trùng từng byte. Kiểm tra tại máy được cấp quyền bằng `Get-FileHash 'D:\MIMIC_IV_3_1\processed\hf_model_dataset_final.csv.gz' -Algorithm SHA256`.

| Quyết định làm sạch | Số mẫu ảnh hưởng | file:dòng | Lý do |
|---|---|---|---|
| Loại thiếu khóa, thời gian hoặc xuất trước nhập | Chưa lưu số loại | 01:57–61 | Tránh nối sai và LOS âm |
| Chuẩn hóa chữ hoa, bỏ dấu chấm trước so tiền tố ICD | Chưa đếm số mã đổi | 01:63–70 | Thống nhất biểu diễn suy tim |
| Gán Y = 1 khi lần kế tiếp cách xuất viện trên 0 đến 30 ngày | 17.522 dương trên 70.066 lượt cuối | 01:74–81 | Không giới hạn nguyên nhân, chưa tách nhập có kế hoạch |
| Giữ người lớn, không tử vong trong viện và LOS ≥1 ngày | Chưa có số loại riêng từng điều kiện | 01:101–104 | Đảm bảo tồn tại điểm dự báo khi ra viện |
| Chọn xét nghiệm cuối trong lượt | 11 biến xét nghiệm, chưa có số bản ghi bị loại | 01:145–193 | Loại phép đo ngoài cửa sổ |
| Điền 0 cho biến đếm trống và bỏ lượt trùng | Chưa lưu số ô và số lượt trùng | 01:197–211 | Một dòng mỗi lượt |
| Loại 5 cột thiếu nhiều | 70.066 lượt giữ nguyên, 0 lượt bị loại bởi thao tác bỏ cột | 07:110–156 | Không điền giả giá trị cho cột hoàn toàn thiếu |

Khi tái lập cần ghi `nunique(subject_id)` và `nunique(hadm_id)` trước và sau từng mặt nạ lọc theo đúng thứ tự. Không cộng các số loại tính độc lập vì một lượt có thể vi phạm nhiều điều kiện.

### D5. Lỗi thượng nguồn

**Tình huống tiềm ẩn được chặn.** Nếu tách ngẫu nhiên theo lượt, những lần nhập viện của cùng người có thể xuất hiện đồng thời ở Train và Test. Khi đó mô hình có thể nhận ra đặc điểm lặp lại của bệnh nhân, làm sai câu hỏi dự báo cho người chưa gặp.

- **Nguồn gốc và thời điểm phát hiện.** Lỗi phát sinh khi chuẩn hóa đơn vị mẫu ở giai đoạn 4. Script 01:211–225 nhóm theo người. Trước khi fit, 07:93–98 kiểm tra ba cặp tập và 07:263 kiểm tra từng fold nội bộ.
- **Chi phí nếu phát hiện muộn.** Phải tạo lại fold, fit lại 03–09, tính lại KTC, SHAP, phân nhóm, DCA và cả hai phân tích bổ sung. Chưa ghi nhận sự cố thực tế nên không quy giờ công hoặc commit giả định.
- **Biện pháp phòng ngừa.** D2 mục 3 và 6 quy định khóa nhóm, kiểm giao ID và dừng chạy khi bất kỳ giao nào khác rỗng.

## E. Tổng hợp và tự thẩm định

### E1. Chuỗi lập luận

| Câu hỏi KT1 | Gap | Phương pháp | Kết quả trên Test nội bộ, KTC 95% | Hạn chế |
|---|---|---|---|---|
| Khi xuất viện, mô hình tìm được bao nhiêu lượt sẽ tái nhập trong 30 ngày? | G3, G4 | XGBoost, chia theo người, chốt 0,30 trên Validation | **Recall 0,6519 [0,6282–0,6746]**, FN 1.219 | Bỏ sót 34,81% lượt dương |
| Bao nhiêu cảnh báo là đúng? | G3, G5 | Đối chiếu từng cảnh báo với nhãn | PPV 0,3360 [0,3190–0,3523], F1 0,4435 [0,4242–0,4623] | Khoảng 3 cảnh báo mới có 1 dương tính đúng |
| Mô hình xếp hạng nguy cơ được đến đâu? | G1, G4 | Đánh giá trên 5.727 người tách khỏi Train | AUROC 0,6633 [0,6492–0,6772], AP 0,4143 [0,3831–0,4459] | Chỉ một hệ thống y tế |
| Có thể giải thích và đánh giá độ tin cậy không? | G2, G5 | SHAP, ablation, calibration và DCA | Brier 0,1791 [0,1755–0,1826], lợi ích ròng tại 0,30 là 0,02496 [0,01283–0,03679] | SHAP mô tả dự đoán. DCA phụ thuộc giả định chi phí |

Nguồn gồm `xgboost_final_test_metrics_95ci.csv`, `xgboost_final_test_dca_summary.csv` và `xgboost_final_test_ci_calibration_summary.csv`. Specificity đạt 0,5707 [0,5569–0,5852]. Intercept hiệu chuẩn −0,3749 và slope 1,0102 cho thấy cần kiểm tra xu hướng ước lượng nguy cơ cao hơn thực tế. Tại ngưỡng 0,30, lợi ích ròng tính theo (2.283 − 4.511 × 0,30/0,70)/14.011 ≈ 0,02496. Đây là lợi ích quy đổi theo đánh đổi FP và TP, không phải tỷ lệ tái nhập viện đã phòng tránh được.

**Kết luận.** Nhóm trả lời được một phần câu hỏi KT1. Mô hình phát hiện gần hai phần ba lượt tái nhập viện được ghi nhận và cho thấy tiền sử nhập viện hữu ích cho xếp hạng nguy cơ. Tuy nhiên, cứ 100 lượt được cảnh báo thì khoảng 66 lượt không ghi nhận kết cục. Chưa có bằng chứng việc áp dụng cảnh báo làm giảm tái nhập viện hoặc duy trì hiệu năng tại bệnh viện khác.

### E2. PROBAST+AI lần 2

| Miền | KT2 C3 | Hiện nay | Lý do đánh giá | Bằng chứng |
|---|---|---|---|---|
| Người tham gia và nguồn dữ liệu | Thấp | Thấp trong quần thể đã định nghĩa | Quy tắc chọn mẫu nhất quán. Khả năng áp dụng cho người nằm viện dưới một ngày và cơ sở khác còn hạn chế | 01:57–70,101–104 |
| Biến dự báo | Thấp | Không rõ | Chưa xác minh đầy đủ giờ trả kết quả, giờ mã hóa chẩn đoán và thuốc thực sự có sẵn ở T0 | 01:113–193, 02:81–215 |
| Kết cục | Không rõ | Không rõ | Nhãn dựa trên thời gian lần nhập kế tiếp, không lấy từ X. Có thể thiếu lượt ngoài hệ thống, tử vong sau xuất viện và theo dõi cuối kỳ | 01:74–81 |
| Phân tích | Thấp | Không rõ | Đã chặn giao ID và có bootstrap theo người. Còn thiếu log về loại biến, khác biệt lần fit và Test đã được dùng lại cho phân tích bổ sung | 07:93–156, 10:420–496, A3 |

Đây là tự thẩm định của nhóm. Cỡ mẫu hậu kiểm dựa trên số cột và C giả định không trực tiếp chứng minh XGBoost tránh được quá khớp.

### E3. Ba điểm yếu lớn nhất

| # | Điểm yếu | Bằng chứng | Ảnh hưởng tới kết luận | Sửa trước Final? |
|---|---|---|---|---|
| 1 | Chưa xác nhận đầy đủ tính sẵn có tại T0 | D3, 01:145–193 | Có thể đánh giá quá cao khả năng dự báo thời gian thực | Một phần. Kiểm giờ trả kết quả và thử loại nhóm biến chưa chắc chắn |
| 2 | Theo dõi kết cục trong một hệ thống | 01:74–81, D4 | Nhãn âm có thể sai, chưa suy rộng ra cơ sở khác | Một phần. Kiểm tra cửa sổ cuối kỳ, cần nguồn mới cho kiểm định ngoài |
| 3 | Nhiều cảnh báo sai và độ nhạy không đồng đều | 4.511 FP, Recall ≥85 tuổi 55,43% | Tăng tải xử lý và có thể bỏ sót người lớn tuổi | Có thể bổ sung KTC theo nhóm và đánh giá tải trên Validation. Cần kiểm định mới nếu đổi ngưỡng |

## F. Khai báo dùng AI

| Công cụ | Dùng cho phần nào | Cách đối chiếu và phần còn lại |
|---|---|---|
| ChatGPT | Hỗ trợ đọc đề, soạn các phần 0–F, tổng hợp KT1–KT2, kiểm tra bảng kết quả, xây dựng từ điển và đề xuất lệnh tái lập | Trong quá trình soạn đã đối chiếu script, CSV, ma trận y văn và kiểm tra phép tính từ số đếm. Thành viên cần xác nhận độc lập số liệu, vai trò, minh chứng Git và log trước khi nộp |
| ChatGPT | Hỗ trợ đọc lịch sử 400 vòng, soạn script 17–18, rà BibTeX và diễn giải SHAP, ablation, lựa chọn biến và trình bày báo cáo | Dùng CSV kết quả làm căn cứ, tách từng lần fit tại A3. Không dùng bảng trích từ hội thoại để thay kết quả gốc |
| ChatGPT | Phân tích log review ngày 26/12, đối chiếu DOI và phạm vi Git | Dùng kết quả validate, review, danh sách nhánh và shortlog trong gói KT3. Cần xác nhận các thay đổi sau sửa bằng lần chạy mới |

## Điểm thưởng — tối đa 1,0 điểm

| Hạng mục | Nội dung đối chiếu | Trạng thái minh chứng |
|---|---|---|
| maDMP, 0,5 điểm | Chuyển D2 thành `bai_kiem_tra/dmp.json` theo RDA DMP Common Standard. Ánh xạ dữ liệu gốc và dẫn xuất vào dataset, quyền và nơi lưu vào distribution, người phụ trách vào contact/contributor, bảo mật vào security_and_privacy | Chưa có tệp JSON và log kiểm tra schema. Cần xác nhận Data Steward, dung lượng và định danh trước khi chốt |
| Review chéo, 0,5 điểm | Nhóm do giảng viên phân công hoặc nhóm cùng loại dữ liệu đã báo giảng viên. Dùng review_project.py và checklist B4, dẫn file:dòng cho từng nhận xét, lưu `bai_kiem_tra/review_cheo_<ma_nhom_khac>.md` | Chưa có mã nhóm đối chiếu và báo cáo. Không chấm điểm hoặc đăng nhận xét lên PR của nhóm bạn |

Lệnh kiểm tra maDMP dự kiến khi có JSON Schema đúng phiên bản lưu tại `schema.json` và môi trường có `check-jsonschema` là `check-jsonschema --schemafile schema.json dmp.json`. Chưa ghi nhận kết quả chạy. Hai hạng mục thưởng cần sản phẩm độc lập ngoài bản Markdown này.
