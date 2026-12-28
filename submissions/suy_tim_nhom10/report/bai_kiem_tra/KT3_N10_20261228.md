# Bài kiểm tra lần 3 — N10 — suy_tim

**Dự báo tái nhập viện trong 30 ngày sau xuất viện ở người trưởng thành mắc suy tim từ bệnh án điện tử**

- [Fork](https://github.com/lthuyhang235-chj/hmyt-project) · [gd6-evaluation-xai](https://github.com/lthuyhang235-chj/hmyt-project/tree/gd6-evaluation-xai/submissions/suy_tim_nhom10) · [Commit nền khi kiểm tra ngày 28/12/2026](https://github.com/lthuyhang235-chj/hmyt-project/commit/14e430e4ead0950a3ad190fa25f127dc0fb05c96) · Có 6 tệp thay đổi chưa commit (B1).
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
| Chỉ số chính | KT1 I | Ưu tiên Recall vì FN làm bỏ sót người có thể cần theo dõi. FP làm tăng số lượt liên hệ không cần thiết | Đã báo cáo cả hai chi phí bằng số lượt, chưa quy đổi tiền | FN 1 219, FP 4 511, E1 |
| G1 – Khái quát hóa | KT2 A3 | Kiểm tra trên bệnh nhân khác và nêu phạm vi áp dụng | Đạt đánh giá nội bộ, chưa có kiểm định ngoài hoặc theo thời gian | 07:75–98, Test 5 727 người |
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
| 4 | Bổ sung tính cỡ mẫu sau phân tích | KT2 C3 | Kịch bản 111 cột, C giả định 0,664 cho mức tham khảo 15 312 lượt so với 42 045 lượt Train. Các lượt cùng bệnh nhân có tương quan | `sample_size_study/formal_sample_size_summary.csv` dòng 2 |
| 5 | Bổ sung ablation và lựa chọn đặc trưng, dùng Spearman trên Train cho phân tích thứ hạng bên cạnh tương quan EDA | KT1 III, KT2 B5 | Kiểm tra đóng góp nhóm biến và khả năng rút gọn | `ablation_rerun.csv`, `correlation.csv`, `comparison.csv` |
| 6 | Tách kết quả chính, ablation lưu trước và lần chạy lại | KT2 B1 | Ba F1 khác nhau. Không dùng số từ các lần fit khác nhau để lập chung một ma trận | A3, `final_test_script09_rerun.csv` |
| 7 | Thu hẹp khẳng định về biến có tại thời điểm dự báo | KT2 C3 | 1 281 bản ghi ứng viên có thời gian lưu sau xuất viện | A2, D3–D4 |
| 8 | Bổ sung kiểm kê độc lập các lượt và nhãn sau lọc | KT1 III và KT2 B1 | Kiểm tra từng cặp khóa và nhãn giúp phát hiện sai lệch ngay cả khi tổng số lượt trùng nhau | D4, `summary.json` trường `checks` |
| 9 | Khôi phục đúng KT2 gốc sau khi chuyển thư mục | KT2 toàn văn | Hai bản từng lưu trong kho là bản bổ sung sau nộp | 69c94dc, Git blob fd8742006b738934c76ab44fa53080840529c9b5 |
| 10 | Phân biệt giờ đo và giờ lưu xét nghiệm | KT1 IV, KT2 C3 | Phát hiện giá trị lưu sau xuất viện, đã phân tích độ nhạy riêng | D4–D5, So_sanh_T0_20261226_231629.zip |
| 11 | Cấu hình thư mục qua MIMIC_ROOT, ghi DMP và maDMP | KT2 C1 | Hỗ trợ đổi máy, truy vết quyền và kế hoạch lưu trữ | 6598f9e, a09ea7d |
| 12 | Đính chính độ đặc hiệu XGBoost của Zhang và cộng sự (2024) | Ma trận Excel, ô H6, so với KT2 A2 bài 5 | Excel ghi 74,2%. Bảng 2 của bài gốc ghi 0,713, tương ứng 71,3%. KT2 và ma trận Markdown đã ghi đúng | [Bảng 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC11261142/#tbl2), B5 |
| 13 | Mở rộng chỉ mục kết quả và đối chiếu trích dẫn | KT2 B1, KT3 B1–B5 | Bổ sung hai bảng kiểm tra chéo, chuẩn hóa cách ghi số đếm và bổ sung bài Riley vào BibTeX | N10_log_review.zip, collect.txt, state.txt, final.json |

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
| 18 | `src/18_collect_results.py` | 23 CSV tổng hợp, gồm 2 bảng kiểm tra chéo XGBoost và hồi quy logistic | `results/results.json`, SHA-256 ở B1 | gd6, bản làm việc 28/12 | N10 |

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
| Ước lượng sai số | Bootstrap 1 000 lần theo người trên Test, giữ các lượt cùng người đi cùng nhau | 10:420–496 |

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

**Lần đã chạy.** Từ 00:48:30 đến 01:03:38 ngày 27/12/2026, 20233815 chạy `& $py -X utf8 -u .\chay_A3.py` từ thư mục làm việc ngoài kho. Trình chạy tạo bản clone cục bộ tại `8bbec6a3113ab05ef2a541f00d6eab05ebb544cf`, bỏ qua thay đổi chưa commit của kho nguồn và chỉ thay đường dẫn trên các bản sao riêng. Cả 14 script 01–14 trả mã 0 trong 905,02 giây. Clone sạch sau chạy. Nhóm dùng môi trường ảo đã có. Việc cài từ đầu và chạy lại tại a09ea7d chưa được xác nhận. Lần kiểm tra ngày 28/12 chỉ chạy lại bước tổng hợp 18 và các công cụ kiểm tra, chưa tái lập 01–14 từ môi trường mới.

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

**Lần kiểm tra ngày 28/12/2026.** Theo `N10_log_review.zip/state.txt`, lúc 09:28:20 (UTC+7), thư mục làm việc dùng Python 3.11.0 trên Windows và được tạo từ [GD6 14e430e](https://github.com/lthuyhang235-chj/hmyt-project/commit/14e430e4ead0950a3ad190fa25f127dc0fb05c96), SHA nền `14e430e4ead0950a3ad190fa25f127dc0fb05c96`. Sáu tệp đã thay đổi nhưng chưa commit gồm README của nhóm, báo cáo Word, KT3, BibTeX, script 18 và `results/results.json`. SHA nền không định danh riêng sáu thay đổi này.

**Phạm vi và minh chứng.** `validate.txt` ghi [PASSED]. Theo `collect.txt`, script 18 tổng hợp 23 bảng. Cả M4 và FINAL chạy trực tuyến bằng `review_project.py` v1.0.0 trên 126 tệp, trong đó có 18 script Python, 6 tài liệu báo cáo, 19 mục BibTeX và 0 notebook. Cả hai tệp JSON đều có danh sách phát hiện nghiêm trọng (`critical`) rỗng. Kết quả phản ánh kiểm tra tĩnh và tra cứu trực tuyến, không chứng minh khả năng tái lập toàn bộ mô hình.

**Nhận diện phiên bản.** Mã SHA-256 trong `state.txt` của KT3 tại thời điểm quét là `416c6b5844a8b63a01a6073c115dcb2bbea9abce0e3c02315724ec9df25c93e5`, của `results/results.json` là `cbc981fbffbe00b8c97f26c32cb9a67ce2703f2006290ff99574a72d0668427d`. Bản KT3 đang đọc đã bổ sung nội dung sau lần quét. Khi nộp, cần kiểm tra lại trên đúng phiên bản đã commit, nhất là nếu thay báo cáo Word.

**Các lệnh kiểm tra của nhóm**

```powershell
python -X utf8 submissions/suy_tim_nhom10/src/18_collect_results.py
python -X utf8 scripts/validate_submission.py submissions/suy_tim_nhom10
python -X utf8 scripts/review_project.py submissions/suy_tim_nhom10 --milestone m4 --online --output ../m4.md --json ../m4.json
python -X utf8 scripts/review_project.py submissions/suy_tim_nhom10 --milestone final --online --output ../final.md --json ../final.json
```

| Lần quét | Đạt | Cảnh báo | Chưa đạt | GV đánh giá | Không áp dụng |
|---|---:|---:|---:|---:|---:|
| M4 ngày 26/12 · 8bbec6a | 26 | 2 | 2 | 5 | 4 |
| M4 ngày 27/12 · 15:54 | 28 | 0 | 2 | 5 | 4 |
| FINAL ngày 27/12 · 15:47 | 37 | 1 | 3 | 6 | 5 |
| FINAL ngày 27/12 · 15:54 | 38 | 1 | 2 | 6 | 5 |
| M4 · 27/12 · a09ea7d | 28 | 1 | 1 | 5 | 4 |
| FINAL · 27/12 · a09ea7d | 38 | 2 | 1 | 6 | 5 |
| **M4 · 28/12 · base 14e430e + sửa cục bộ** | 29 | 0 | 1 | 5 | 4 |
| **FINAL · 28/12 · base 14e430e + sửa cục bộ** | 40 | 0 | 1 | 6 | 5 |

**Các lần kiểm tra trước.** Ngày 27/12, lần 15:54 dùng nhánh cục bộ `gd6-final-check` ở `54b8ece` kèm thay đổi trong `N10_review_20261227_155423.zip`. Lần bổ sung cùng ngày có `sha.txt` ghi `a09ea7d`, quét 125 tệp và 18 mục BibTeX. Phạm vi của các lần kiểm tra khác nhau.

**Kết quả theo tiêu chí.** Bảng trích từ `final.md` ngày 28/12. Cột điểm là trọng số trong rubric. Giảng viên quyết định điểm thực tế. Các kiểm tra liêm chính được trình bày riêng tại B2.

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
| FINAL | Chất lượng bài báo IEEE | 8 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 5 | 0 | 0 | 0 |
| FINAL | Tính tái lập của mã nguồn | 6 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 5 | 0 | 0 | 0 |
| FINAL | Slide & kỹ năng thuyết trình | 5 | 🟢 Dấu hiệu mức Xuất sắc (≥ 90%) | 1 | 0 | 0 | 0 |
| FINAL | Vấn đáp phản biện hội đồng | 6 | 👤 GV đánh giá | 0 | 0 | 0 | 1 |

Mã `suy_tim` trong công cụ mô tả đợt cấp. Nhóm giữ kết cục tái nhập viện 30 ngày đã xác định ở KT1–KT2.

### B2. Xử lý phát hiện

Cột cuối ghi kết quả trong `m4.json` và `final.json` ngày 28/12 với các mục tương ứng. Các lỗi cũ được giữ để truy vết cách xử lý.

| Mã | Mức ban đầu | Vị trí | Nhận định | Hành động và bằng chứng | Phụ trách | Kết quả 28/12 |
|---|---|---|---|---|---|---|
| M3.REGULARIZATION | ⚠️ | 17:47–78 | Thiếu minh chứng đồ thị | PR #2 bổ sung log loss, AP và diễn giải ở A3.1 | 20233815 và 20233749 | ✅ |
| M3.TRACKING | ❌ | 17:50 và 17:100 | Chưa có log ở lần đầu | e00742f, ef05e3d, lịch sử 400 vòng và ảnh TensorBoard | 20233815 và 20233749 | ✅ |
| I.RESULT_TRACE | ⚠️ | `src/18_collect_results.py:1–55`, `results/results.json` | Chỉ mục cũ chưa bao gồm bảng kiểm tra chéo. Một số số đếm bị đọc thành số thập phân | Bổ sung hai CSV, phân tách hàng nghìn bằng khoảng cách và chạy lại script 18 | 20233815 | ✅ PASS · 152/178 ở M4 và FINAL |
| F.ABS_PATH | ❌ | 01:11, 02:21, 03:28 trước sửa | Lỗi thật trên máy khác | Đổi 01–14 sang MIMIC_ROOT, commit sau kiểm tra 6598f9e | 20233815 | ✅ Kiểm tra tĩnh |
| M1.LIT_MATRIX | ❌ | KT2 A2, report/, review_project.py:1257–1285 | Công cụ chưa nhận ra ma trận trong tập báo cáo | Đưa bảng đã đối chiếu vào report/literature_matrix.md, giữ nguyên KT2 | 20233749 | ✅ PASS, trước đó ❌ ngày 27/12 lúc 15:54 |
| I.CITATION_INTEGRITY | ❌ | `report/references.bib`, B5 | Crossref không tìm thấy DOI MIMIC-IV. Một mục kỷ yếu chưa có DOI | Đối chiếu PhysioNet và NeurIPS. Bổ sung Riley, tách phụ đề XGBoost và ghi mã commit bằng liên kết | 20233749 và 20233815 | ❌ FAIL · major ở M4 và FINAL |
| F.PAPER_STRUCTURE | ⚠️ | Báo cáo Word trong `report/` | Bản trước chỉ nhận 7/8 mục | Bản Word được quét ngày 28/12 dùng tiêu đề đánh số và đưa từ khóa Phương pháp lên đầu mục III | 20233749 | ✅ PASS · 8/8 ở FINAL, cần kiểm lại nếu thay bản Word |

**Diễn biến truy vết số liệu**

| Thời điểm và phạm vi | Số lượt khớp | Tỷ lệ | Kết quả |
|---|---:|---:|---|
| 27/12 lúc 15:54, nền 54b8ece | 131/186 | 70,43% | PASS |
| 27/12, lần bổ sung kèm SHA a09ea7d | 151/226 | 66,81% | WARN |
| Thử riêng hàm `c_result_trace` trên bản sao từ bd38bf5 | 150/214 | 70,09% | PASS cục bộ |
| 28/12, quét M4 và FINAL trên thư mục làm việc | 152/178 | 85,39% | PASS |

Công cụ dùng ngưỡng 70% (`scripts/review_project.py:2040–2066`). Ngày 28/12, hai log chỉ ra ba nguồn đối chiếu gồm `results/results.json`, `results/tracking/20261226T140343Z/run.json` và `xgboost_training_history.csv` trong cùng thư mục tracking. Có 26 lượt chưa khớp tự động. Log PASS không liệt kê riêng 26 lượt này. Công cụ chỉ xét các số nhận diện được trong dòng dạng bảng và so theo sai số làm tròn. Việc đổi định dạng số đếm và thay tài liệu làm thay đổi mẫu số. Không thể kết luận rằng mọi số liệu đã được xác minh hoặc chỉ số mô hình đã tăng.

[Bảng đối chiếu 75 lượt](doi_chieu_75_da_ra_soat.csv) áp dụng cho lần 151/226. Trong 75 lượt, 61 lượt có nguồn hoặc phép tính đối chiếu, 1 lượt là cỡ mẫu của Zhang, 11 lượt là vị trí mã và 2 lượt là tiền tố DOI. Bảng này không đại diện cho 26 lượt của lần quét mới.

**Trích dẫn.** Cả hai lần kiểm tra ngày 28/12 chỉ còn một mã FAIL. B5 nêu nguồn đối chiếu và lý do giữ thông tin thư mục. Cảnh báo lệch tiêu đề XGBoost đã hết.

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
| requirements.txt cố định và README có lệnh | Đạt về hồ sơ | FINAL ghi F.REQUIREMENTS đạt 13/13 khai báo phiên bản trên hai tệp và F.README_RUN đạt | Chưa kiểm chứng cài sạch. Lưu log cài mới và chạy lại 01–14 theo A3 |
| Sens, Spec, F1, ROC-AUC, PR-AUC kèm KTC 95% | Đạt | `xgboost_final_test_metrics_95ci.csv:2–10` | Duy trì cùng lần đánh giá |
| XAI và phân tích lỗi | Đạt | `xgboost_shap_global_importance.csv` và `xgboost_error_analysis_counts.csv` | Chỉ công bố tổng hợp |
| Truy vết số liệu | Đạt ngưỡng tự động, còn đối chiếu thủ công | M4 và FINAL ngày 28/12 đạt 152/178 (85,39%) | Rà 26 lượt chưa khớp theo nguồn, tập và lần chạy. Kiểm tra lại khi chốt báo cáo |
| Trích dẫn và DOI | Chưa | I.CITATION_INTEGRITY vẫn FAIL, xem B5 | Giữ nguồn chính thức, trình bày giải trình khi nộp và chạy lại kiểm tra trực tuyến |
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

**Kiểm DOI trực tuyến.** Ngày 27/12, công cụ nêu ba vấn đề trong 18 mục. Ngày 28/12, cả M4 và FINAL kiểm tra 19 mục và còn hai phát hiện thuộc cùng mã I.CITATION_INTEGRITY. Danh mục này bao gồm tài liệu phương pháp và dữ liệu ngoài 11 nghiên cứu trong ma trận.

| Mục | Kết quả và hướng xử lý |
|---|---|
| 10.13026/kpb9-mt58 | Công cụ không tìm thấy trên Crossref. [PhysioNet, MIMIC-IV v3.1](https://physionet.org/content/mimiciv/3.1/) ghi đúng DOI này. Giữ nguyên và dẫn nguồn trong giải trình. |
| 10.2196/46934 | [JMIR, 2023](https://www.jmir.org/2023/1/e46934/) xác nhận DOI. Bản sửa cập nhật tiêu đề, tác giả và tên tạp chí của bài #10 thành Journal of Medical Internet Research. Nghiên cứu dùng cửa sổ **100 ngày**, không dùng làm đối chứng trực tiếp cho 30 ngày. |
| 10.1145/2939672.2939785 | [Kỷ yếu ACM](https://doi.org/10.1145/2939672.2939785). Tách `title` (XGBoost) và `subtitle` (A Scalable Tree Boosting System). Hai log 28/12 không còn báo lệch tiêu đề. |
| 1/19 mục thiếu DOI | `Lundberg2017SHAP`, trong `report/references.bib`. Giữ [URL kỷ yếu NeurIPS 2017](https://proceedings.neurips.cc/paper_files/paper/2017/hash/8a20a8621978632d76c43dfd28b67767-Abstract.html) vì trang trích dẫn không nêu DOI cho bản kỷ yếu. |
| 10.1002/sim.7992 | Bổ sung [Riley và cộng sự, 2019](https://pubmed.ncbi.nlm.nih.gov/30357870/) về cỡ mẫu, tương ứng tài liệu [19] trong bản Word đã quét. |

**So sánh với công trình gần nhất.** Shakya cùng nghiên cứu suy tim trên MIMIC-IV, AUROC khoảng 0,65 so với 0,6633 (KTC 95% 0,6492–0,6772) của N10. Tỷ lệ dương khoảng 19% so với 24,99% ở Test của nhóm. Khác biệt về tiêu chuẩn tuyển chọn, biểu diễn bệnh án, chia tập và tỷ lệ dương khiến AP, PPV và AUROC không thể dùng để khẳng định mô hình nào vượt trội. Không so trực tiếp với dự báo tử vong ICU.

**Giải trình I.CITATION_INTEGRITY.** Nhóm giữ DOI MIMIC-IV v3.1 do PhysioNet công bố. Kết quả không tìm thấy trong Crossref chỉ phản ánh phạm vi tra cứu của công cụ. Với SHAP, nhóm trích dẫn đúng bản kỷ yếu NeurIPS 2017 theo URL, chưa xác nhận DOI cho ấn bản này. Nhóm đề nghị giảng viên xem xét hai nguồn gốc tại bảng trên và giữ nguyên trạng thái FAIL theo log. Mã [a4494d1](https://github.com/lthuyhang235-chj/hmyt-project/commit/a4494d1) là commit Git, đã được trình bày dưới dạng liên kết để tránh nhận nhầm là khóa BibTeX.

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
| Tổng hợp 23 bảng, validate và rà M4, FINAL | 20233815 | gd6 | Bổ sung | 28/12 | N10_log_review.zip | Chạy trên bản làm việc, chưa chốt SHA nộp |

Thực nghiệm tracking chạy ngày 26/12. Cả hai PR được hợp nhất ngày 27/12/2026. KT2 B4 ghi 22/11 cho báo cáo, slide, README và tái lập, 13/12 cho nộp Final và trình bày. Đây là mốc dự kiến, không dùng ngày cập nhật Git để thay ngày trình bày.

### C2. Kỷ luật Git

| Nhánh | Trạng thái tại lần đối chiếu | SHA ghi nhận |
|---|---|---|
| gd1 | Không thấy trên fork | Chưa xác định |
| gd2 | Không thấy trên fork | Chưa xác định |
| gd3 | Không thấy trên fork | Chưa xác định |
| gd4 | Không thấy trên fork | Chưa xác định |
| gd5-proposed-model | Có | `51d39dfa7d0ab62af3bb422d04c0847ecf1b5968` |
| gd6-evaluation-xai | Có, nền ngày 28/12 | `14e430e4ead0950a3ad190fa25f127dc0fb05c96` |
| gd6-traceability | Có | `cdebc81522387fe23e081f00f1af63e3bb04e6bc` |
| gd6-tracking | Có | `ef05e3d22b0b2e42c4c396ae6f635195e0cc79d5` |
| gd7-ieee-paper | Không thấy trên fork | Chưa xác định |

Nhóm ghi nhận **0/15 tuần** có Issue báo cáo tuần. Nhánh vắng trên fork có thể đã bị xóa hoặc chưa đẩy. Công cụ chưa kiểm tra Issue trực tuyến qua manifest vì thiếu repo_link_optional.

**Thống kê Git.** Công cụ ghi 4/112 ở 54b8ece, 7/115 ở a09ea7d và **9/119 (7,56%)** ở 14e430e. Chỉ tính commit ngoài merge có thay đổi trong thư mục nhóm. Tại a09ea7d, cuubong163 có 87 và ltchj235 có 28 commit. Hai log ngày 28/12 không tách 119 commit theo tác giả nên không suy diễn phân bổ bốn commit mới.

Chạy từ gốc kho để kiểm tra theo đúng biểu thức của M1.GIT. Phần phạm vi trong ngoặc là tùy chọn.

```powershell
git ls-remote --heads origin "refs/heads/gd*"
git shortlog -sn --no-merges 14e430e4ead0950a3ad190fa25f127dc0fb05c96 -- submissions/suy_tim_nhom10
$subjects = @(git log --no-merges --format=%s 14e430e4ead0950a3ad190fa25f127dc0fb05c96 -- submissions/suy_tim_nhom10)
$valid = @($subjects | Where-Object { $_ -cmatch '^(feat|fix|docs|style|refactor|perf|test|chore|build|ci|data|exp|revert)(\([^)]+\))?!?: .+' })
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
| PPV thấp | 4 511 FP trong 6 794 cảnh báo | Báo cáo số lượt cần xem xét và lợi ích ròng | E1, `xgboost_final_test_ci_calibration_summary.csv` |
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
| 28/12/2026 | Giữ nguyên DOI dữ liệu và URL kỷ yếu SHAP | Đổi nguồn trích dẫn | Ưu tiên đúng phiên bản đã sử dụng và giải trình sai khác với công cụ | B5, final.json |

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

**Tiền sử.** days_since_last_discharge thiếu 24,61% toàn mẫu và 24,43% trên Train. Có 3 lượt của 3 người có khoảng cách âm, nhỏ nhất −0,98125 ngày. Không có lần xuất trước vượt T0 hiện tại. Có 23 lần nhập kế tiếp không muộn hơn T0. Nếu chỉ chọn lần nhập đầu tiên sau T0, 6 nhãn thay đổi. Nhóm giữ nguyên nhãn gốc và ghi nhận độ nhạy với quy tắc này.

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
| Train | 2, 3, 4 | 16 904 | 42 045 | 10 517 | 31 528 |
| Validation | 1 | 5 745 | 14 010 | 3 503 | 10 507 |
| Test | 0 | 5 727 | 14 011 | 3 502 | 10 509 |
| Tổng | 0–4 | 28 376 | 70 066 | 17 522 | 52 544 |

KT1 ghi 70.066 lượt và 17.522 lượt dương. Validation và Test khớp KT2 B1. Tỷ lệ dương toàn bộ bằng 17.522/70.066 ≈ 25,01%. Số lượt cao hơn số người do có người nhập viện nhiều lần.

**Phiên bản dữ liệu.** `checksums.txt:4` ghi SHA-256 của `processed/hf_model_dataset_final.csv.gz` từ MIMIC-IV v3.1 là `E25F1CA4AB818A97A5B90AFF2182E6C118792F7C94101196EEBCFB707CEB762A`. KT2 C1 ghi cùng tên tệp và phiên bản, dẫn tới tệp checksum. Mã băm ở lần kiểm kê D4 khớp với `run.json` của lần theo dõi XGBoost và bản `checksums.txt` hiện có. Chưa có bản hash tách riêng từ thời điểm nộp KT2 để xác nhận lịch sử tệp. Kiểm tra tại máy được cấp quyền bằng `Get-FileHash 'D:\MIMIC_IV_3_1\processed\hf_model_dataset_final.csv.gz' -Algorithm SHA256`.

| Quyết định làm sạch | Số mẫu ảnh hưởng | file:dòng | Lý do |
|---|---|---|---|
| Loại thiếu khóa, thời gian hoặc xuất trước nhập | 0 dòng thiếu khóa/thời gian, 175 dòng xuất trước nhập | 01:52–56 | Tránh nối sai và LOS âm |
| Chuẩn hóa chữ hoa, bỏ dấu chấm trước so tiền tố ICD | 0 dòng ICD thay đổi cách viết trong toàn bảng | 01:58–65 | Thống nhất biểu diễn suy tim |
| Gán Y = 1 khi lần kế tiếp cách xuất viện trên 0 đến 30 ngày | 17 522 dương trên 70 066 lượt cuối | 01:69–76 | Không giới hạn nguyên nhân, chưa tách nhập có kế hoạch |
| Chỉ giữ lượt có ICD-9 bắt đầu bằng 428 hoặc ICD-10 bắt đầu bằng I50 | Loại 465 263 lượt | 01:58–65 và 01:96 | Xác định lượt suy tim sau khi tạo nhãn |
| Giữ người lớn, không tử vong trong viện và LOS ≥1 ngày | Loại lần lượt 0, 3 997 và 6 527 dòng theo thứ tự | 01:96–99 | Đảm bảo tồn tại điểm dự báo khi ra viện |
| Chọn xét nghiệm cuối trong lượt | 91 826 kết quả ngoài cửa sổ trong nhóm xét nghiệm đã chọn có số đo và giờ hợp lệ | 01:140–188 | Loại phép đo ngoài cửa sổ |
| Điền 0 cho biến đếm trống và bỏ lượt trùng | 0 dòng trùng. 29 008 lượt không có bản ghi thủ thuật, 475 lượt không có tên thuốc để đếm | 01:192–206 | Một dòng mỗi lượt |
| Loại 5 cột thiếu nhiều | 70 066 lượt giữ nguyên, 0 lượt bị loại bởi thao tác bỏ cột | 07:110–156 | Không điền giả giá trị cho cột hoàn toàn thiếu |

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
| Khi xuất viện, mô hình tìm được bao nhiêu lượt sẽ tái nhập trong 30 ngày? | G3, G4 | XGBoost, chia theo người, chốt 0,30 trên Validation | **Recall 0,6519 [0,6282–0,6746]**, FN 1 219 | Bỏ sót 34,81% lượt dương |
| Bao nhiêu cảnh báo là đúng? | G3, G5 | Đối chiếu từng cảnh báo với nhãn | PPV 0,3360 [0,3190–0,3523], F1 0,4435 [0,4242–0,4623] | Khoảng 3 cảnh báo mới có 1 dương tính đúng |
| Mô hình xếp hạng nguy cơ được đến đâu? | G1, G4 | Đánh giá trên 5 727 người tách khỏi Train | AUROC 0,6633 [0,6492–0,6772], AP 0,4143 [0,3831–0,4459] | Chỉ một hệ thống y tế |
| Có thể giải thích và đánh giá độ tin cậy không? | G2, G5 | SHAP, ablation, calibration và DCA | Brier 0,1791 [0,1755–0,1826], lợi ích ròng tại 0,30 là 0,02496 [0,01283–0,03679] | SHAP mô tả dự đoán. DCA phụ thuộc giả định chi phí |

Nguồn gồm `xgboost_final_test_metrics_95ci.csv`, `xgboost_final_test_dca_summary.csv` và `xgboost_final_test_ci_calibration_summary.csv`. Specificity đạt 0,5707 [0,5569–0,5852]. Intercept hiệu chuẩn −0,3749 và slope 1,0102 cho thấy cần kiểm tra xu hướng ước lượng nguy cơ cao hơn thực tế. Tại ngưỡng 0,30, lợi ích ròng tính theo (2.283 − 4.511 × 0,30/0,70)/14.011 ≈ 0,02496. Đây là lợi ích quy đổi theo đánh đổi FP và TP, không phải tỷ lệ tái nhập viện đã phòng tránh được.

**Kết luận.** Nhóm trả lời được một phần câu hỏi KT1. Mô hình phát hiện gần hai phần ba lượt tái nhập viện được ghi nhận và cho thấy tiền sử nhập viện hữu ích cho xếp hạng nguy cơ. Tuy nhiên, cứ 100 lượt được cảnh báo thì khoảng 66 lượt không ghi nhận kết cục. Chưa có bằng chứng việc áp dụng cảnh báo làm giảm tái nhập viện hoặc duy trì hiệu năng tại bệnh viện khác.

### E2. PROBAST+AI lần 2

Đánh giá dưới đây áp dụng cho cấu hình gốc. Phân tích độ nhạy ở D5 giúp lượng hóa nguy cơ do thời điểm xét nghiệm.

| Miền | KT2 C3 | Hiện nay | Lý do đánh giá | Bằng chứng |
|---|---|---|---|---|
| Người tham gia và nguồn dữ liệu | Thấp | Thấp trong quần thể đã định nghĩa | Quy tắc chọn mẫu nhất quán. Khả năng áp dụng cho người nằm viện dưới một ngày và cơ sở khác còn hạn chế | 01:52–65 và 01:96–99 |
| Biến dự báo | Thấp | Cao ở cấu hình gốc | Phân tích bổ sung ở D4 (So_sanh_T0) xác nhận 1 266 ô lưu sau T0, thay đổi 175 cảnh báo khi siết điều kiện. Còn phải kiểm tra giờ mã hóa chẩn đoán và thuốc | 01:108–188, 02:81–215 |
| Kết cục | Không rõ | Không rõ | Nhãn dựa trên thời gian lần nhập kế tiếp, không lấy từ X. Có thể thiếu lượt ngoài hệ thống, tử vong sau xuất viện và theo dõi cuối kỳ | 01:69–76 |
| Phân tích | Thấp | Không rõ | Đã chặn giao ID và có bootstrap theo người. Còn thiếu log về loại biến, khác biệt lần fit và Test đã được dùng lại cho phân tích bổ sung | 07:93–156, 10:420–496, A3 |

Đây là tự thẩm định của nhóm. Cỡ mẫu hậu kiểm dựa trên số cột và C giả định không trực tiếp chứng minh XGBoost tránh được quá khớp.

### E3. Ba điểm yếu lớn nhất

| # | Điểm yếu | Bằng chứng | Ảnh hưởng tới kết luận | Sửa trước Final? |
|---|---|---|---|---|
| 1 | Chưa xác nhận đầy đủ tính sẵn có tại T0 | D3–D4, 01:69–76 và 01:166–186 | Có thể đánh giá quá cao khả năng dự báo thời gian thực | Một phần. Đã kiểm tra xét nghiệm. Còn phải rà các nhóm biến khác |
| 2 | Theo dõi kết cục trong một hệ thống | 01:69–76, D4 | Nhãn âm có thể sai, chưa suy rộng ra cơ sở khác | Một phần. Kiểm tra cửa sổ cuối kỳ, cần nguồn mới cho kiểm định ngoài |
| 3 | Nhiều cảnh báo sai và độ nhạy không đồng đều | 4 511 FP, Recall ≥85 tuổi 55,43% | Tăng tải xử lý và có thể bỏ sót người lớn tuổi | Có thể bổ sung KTC theo nhóm và đánh giá tải trên Validation. Cần kiểm định mới nếu đổi ngưỡng |

## F. Khai báo dùng AI

| Công cụ | Phạm vi hỗ trợ | Cách kiểm chứng và giới hạn |
|---|---|---|
| ChatGPT | Hỗ trợ viết, gỡ lỗi và rà mã Python, PowerShell, tracking, truy vết bảng và kiểm tra dữ liệu | Nhóm chạy mã trên máy được cấp quyền, đối chiếu đầu ra, checksum, log và ma trận nhầm lẫn. Thay đổi đường dẫn đã qua phân tích tĩnh, chưa xác nhận huấn luyện lại trên mã mới |
| ChatGPT | Hỗ trợ ablation, đối chiếu kết quả, rà 75 lượt chưa khớp của I.RESULT_TRACE và đối chiếu log M4 và FINAL ngày 27–28/12, tổng hợp bản nháp KT3, DMP và maDMP, hỗ trợ biên tập báo cáo, poster, README, BibTeX và script 18 | Phân biệt kết quả các lần fit. Chưa truy vết toàn bộ mã tạo tệp ablation lần đầu. maDMP đã qua kiểm tra schema. Hai thành viên chịu trách nhiệm rà lại nội dung, liên kết và y văn trước nộp |

Xem [nhật ký hỗ trợ kỹ thuật](../../docs/ai_disclosure_log.md) và D2 mục 5 về xử lý dữ liệu.

## Điểm thưởng

- **maDMP · 0,5 điểm đề nghị xét.** [dmp.json](dmp.json) theo RDA DMP Common Standard 1.3. Lệnh đã chạy `python -m check_jsonschema --schemafile schema.json dmp.json` trả `ok -- validation done`, mã thoát 0. [Minh chứng và cách chạy lại](kiem_tra_maDMP.md).
- **Review chéo.** Chưa có phân công hoặc minh chứng tại thời điểm tổng hợp. Chưa đề nghị tính điểm. Hai PR ở B3 là review nội bộ.
