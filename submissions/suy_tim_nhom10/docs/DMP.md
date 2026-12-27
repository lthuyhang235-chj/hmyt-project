# Kế hoạch quản lý dữ liệu nghiên cứu

**Nhóm 10 · ET4248 · Phiên bản 1.2 · 27/12/2026**

Dự báo tái nhập viện trong 30 ngày ở người trưởng thành mắc suy tim. Nhóm lập kế hoạch này sau các phân tích ban đầu để quản lý dữ liệu đến khi kết thúc học phần.

## 1. Loại dữ liệu và phạm vi sử dụng

**Nguồn.** Nhóm sử dụng các bảng bệnh nhân, lượt viện, chẩn đoán, thủ thuật, đơn thuốc, xét nghiệm, danh mục xét nghiệm và chỉ số ngoại trú (OMR) thuộc mô-đun hosp của MIMIC-IV v3.1 [1]. Dữ liệu đã khử định danh và thuộc diện truy cập có điều kiện.

**Đơn vị phân tích.** Mỗi mẫu là một lượt xuất viện đủ điều kiện. Từ 546.028 lượt ban đầu, nhóm giữ 70.066 lượt của 28.376 người. Có 17.522 lượt mang nhãn dương. Một người có thể đóng góp nhiều lượt. Cấu hình đầy đủ sử dụng 41 biến dự báo, tạo thành 111 cột sau tiền xử lý.

**Phân loại.** Nhóm kiểm soát quyền truy cập đối với dữ liệu nguồn, bảng theo lượt, khóa liên kết, dự báo cá thể, SHAP từng ca và mô hình đã huấn luyện. Mã nguồn, từ điển biến, bảng và hình tổng hợp chỉ được công bố sau khi rà soát nguy cơ nhận diện.

## 2. Công cụ, phần mềm và mã nguồn

**Quy trình.** Python 3.11.0 trên Windows. Script 01–02 tạo bảng phân tích, 03–14 huấn luyện và đánh giá, 15–16 kiểm tra đóng góp và lựa chọn biến, 17 theo dõi XGBoost, 18 tổng hợp bảng kết quả. Git quản lý mã nguồn và tài liệu. Phiên bản thư viện được ghi trong tệp yêu cầu và nhật ký chạy.

**Tái lập.** Ngày 27/12/2026, nhóm chạy đủ 14 bước đầu từ bản sao sạch tại commit `8bbec6a`, dùng môi trường có sẵn và đổi đường dẫn đầu ra trên bản sao. Nội dung CSV sau giải nén trùng bản cũ. Mỗi lần chạy tiếp theo cần ghi ngày, SHA Git, phiên bản mã, seed, môi trường, số mẫu và SHA-256 của đầu vào, đầu ra. Cần bổ sung ngày tải và mã kiểm tra từng bảng nguồn.

## 3. Chuẩn dữ liệu và kiểm soát chất lượng

**Định dạng.** Bảng nguồn ở dạng CSV nén gzip. Dùng `subject_id` cho người bệnh, `hadm_id` cho lượt viện. Giữ phiên bản ICD-9/10, mã xét nghiệm `itemid` và đơn vị gốc. Từ điển biến ghi định nghĩa, kiểu, đơn vị, mã hóa, nguồn, tỷ lệ thiếu và thời điểm có dữ liệu.

**Kiểm soát.** Kiểm tra khóa trùng, thứ tự thời gian và nhãn. Chia theo bệnh nhân, kiểm tra không giao nhau giữa Train, Validation và Test. Chỉ học phép biến đổi trên tập huấn luyện tương ứng. Lưu riêng kết quả gốc và phân tích độ nhạy.

**Phát hiện tại T0.** T0 là lúc xuất viện. Có 1.266 giá trị xét nghiệm được lưu sau T0 trong bảng cuối. Khi dựng lại biến, kiểm tra cả `charttime` và `storetime` so với T0 trước khi chọn giá trị cuối. Rà thêm 3 khoảng cách âm và 6 nhãn có thể đổi nếu thay quy tắc tìm lần nhập viện tiếp theo. Chưa thay nhãn gốc.

## 4. Bảo tồn, nơi lưu và thời hạn

**Hiện trạng.** Dữ liệu nằm trên máy của 20233815 trong `D:\MIMIC_IV_3_1`. Các thư mục `hosp`, `processed` và `results` lần lượt chứa nguồn, bảng dẫn xuất và kết quả. Các lần chạy A3 có thư mục riêng. Máy có mật khẩu Windows. Ngày 27/12/2026, ổ D chưa bật BitLocker. Nhóm chưa có bản sao lưu dự phòng.

**Kế hoạch bảo vệ.** Hạn chế quyền đọc thư mục, khóa máy khi rời chỗ và tránh đồng bộ đám mây. Đánh giá mã hóa ổ đĩa và phương án giữ khóa khôi phục riêng. Nếu cần sao lưu, chỉ dùng nơi lưu được phép, có mã hóa, kiểm soát truy cập và thử khôi phục. Nếu mất dữ liệu, chỉ tải lại từ PhysioNet khi còn quyền.

**Khi kết thúc học phần.** 20233815 kiểm kê và xóa an toàn dữ liệu hạn chế khi kết thúc môn học hoặc sớm hơn nếu hết quyền. Phạm vi gồm bản tải, bảng dẫn xuất, thư mục A3, dự báo, mô hình, tệp tạm, thùng rác và bản sao nếu có. Dùng quy trình xóa phù hợp với thiết bị và hướng dẫn của đơn vị. Ghi ngày, phạm vi, phương pháp, kết quả kiểm tra và người xác nhận. Chỉ giữ mã, tài liệu và thống kê đã duyệt. Việc hủy dữ liệu chưa diễn ra.

## 5. Truy cập, tái sử dụng và quyền riêng tư

**Quyền truy cập.** 20233749 và 20233815 đều có tài khoản PhysioNet riêng và được cấp quyền truy cập MIMIC-IV v3.1. Cả hai cùng thu thập, tiền xử lý và phân tích khám phá dữ liệu (EDA). Mỗi người sử dụng tài khoản của mình, không chia sẻ thông tin đăng nhập hoặc tìm cách tái định danh [2].

**Chia sẻ.** Người tái lập tự xin quyền với PhysioNet. Không đưa dữ liệu hạn chế lên GitHub, Drive hoặc dịch vụ AI. Nếu cần chia sẻ dữ liệu dẫn xuất hoặc mô hình, thực hiện qua PhysioNet theo điều kiện của nguồn [1]. Trước khi công bố, rà cả lịch sử Git, tệp nén, log, ảnh chụp và nhóm quá nhỏ. Gộp hoặc ẩn thông tin có nguy cơ nhận diện.

**Rà soát việc tải tệp trước đây.** Nhóm từng tải dữ liệu đã xử lý lên ChatGPT và cho biết đã xóa. Tìm theo tên không còn thấy hai tệp đã biết trong thư viện. Chưa xác nhận việc xóa ở cấp hệ thống. Data Steward cần ghi nhận phạm vi, báo giảng viên và liên hệ đầu mối quản trị dữ liệu để xác định bước xử lý theo thỏa thuận [2, 3].

## 6. Giám sát thực hiện

**20233815 · Data Steward.** Kiểm tra quyền, nơi lưu, phiên bản và chất lượng hằng tuần và trước mỗi lần chạy. Khi phát hiện chia sẻ nhầm, dừng chia sẻ, hạn chế truy cập, lưu bằng chứng tối thiểu và thông báo đầu mối phụ trách. Nếu phát hiện thông tin có thể nhận diện người hoặc cơ sở, báo ngay vị trí thông tin cho PHI-report@physionet.org theo DUA [2].

**20233749 · Quản lý GitHub.** Rà soát mã, tài liệu và kết quả tổng hợp trước khi hợp nhất. Cùng 20233815 đối chiếu số mẫu và tỷ lệ thiếu sau tiền xử lý với kết quả EDA. Từ ngày lập kế hoạch, nhóm ghi ngày, người kiểm tra, SHA, phát hiện, hành động và trạng thái trong sổ theo dõi.

### Tài liệu đối chiếu

[1] [MIMIC-IV v3.1 · PhysioNet · DOI 10.13026/kpb9-mt58](https://physionet.org/content/mimiciv/3.1/)

[2] [Thỏa thuận sử dụng dữ liệu có điều kiện (DUA)](https://physionet.org/content/mimiciv/view-dua/3.1/)

[3] [Hướng dẫn của PhysioNet về MIMIC, mô hình ngôn ngữ và dịch vụ trực tuyến](https://www.physionet.org/news/post/llm-responsible-use/)
