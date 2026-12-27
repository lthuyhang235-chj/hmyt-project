# Cấu hình đường dẫn dữ liệu cho script 01–14

Trong mỗi phiên PowerShell, đặt biến môi trường MIMIC_ROOT trỏ đến thư mục cha của hosp trên máy được cấp quyền. Thay đường dẫn ví dụ bằng vị trí thật ngoài Git.

```powershell
$env:MIMIC_ROOT = "D:\MIMIC_IV_3_1"
Test-Path "$env:MIMIC_ROOT\hosp"
```

Script 01 đọc hosp. Script 01–02 ghi bảng vào processed. Script 03–14 đọc bảng phân tích trong processed và sử dụng results dưới cùng thư mục gốc. Tách nơi chạy thử để tránh ghi đè kết quả. Không đưa dữ liệu hạn chế vào Git.

Lần tái lập A3 dùng phiên bản 8bbec6a. Trình chạy A3 cũ thay chuỗi đường dẫn trong mã nguồn nên chỉ dùng với phiên bản cũ. Script 15–18 giữ cách cấu hình riêng.
