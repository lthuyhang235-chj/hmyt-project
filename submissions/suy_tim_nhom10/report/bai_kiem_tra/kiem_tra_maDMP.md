# Nhóm 10 · Kiểm tra maDMP

**Đạt kiểm tra cấu trúc** · 2026-12-27T09:56:33+07:00 · RDA DMP Common Standard 1.3 · JSON Schema Draft 2020-12

Nguồn nội dung là DMP 1.2 ngày 27/12/2026. Phiên bản 1.3 chỉ phiên bản chuẩn RDA. Thời điểm tạo và sửa trong JSON là thời điểm xuất bản máy đọc được.

## Lệnh đã chạy và kết quả

Dùng Python và check-jsonschema 0.40.0 trong thư mục chứa hai tệp JSON.

```console
python -m check_jsonschema --schemafile schema.json dmp.json
ok -- validation done
```

Mã thoát 0. Kiểm tra bổ sung bằng Python jsonschema với FormatChecker cũng đạt. Hai bản thử thiếu contact hoặc sai định dạng email đều bị từ chối. Kiểm tra cấu trúc không xác minh quyền truy cập, khả năng nhận thư hoặc việc thực hiện kế hoạch.

## Cách chạy lại trên PowerShell

Mở terminal tại thư mục chứa dmp.json. Tải [schema chính thức](https://raw.githubusercontent.com/RDA-DMP-Common/RDA-DMP-Common-Standard/76452a5442d6205853132addf4767b5355d2fba0/examples/JSON/JSON-schema/1.3/maDMP-schema-1.3.json) vào thư mục tạm để tránh đưa schema vào Git.

```powershell
python -m pip install check-jsonschema==0.40.0
$schema = Join-Path $env:TEMP 'maDMP-schema-1.3.json'
Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/RDA-DMP-Common/RDA-DMP-Common-Standard/76452a5442d6205853132addf4767b5355d2fba0/examples/JSON/JSON-schema/1.3/maDMP-schema-1.3.json' -OutFile $schema
python -m check_jsonschema --schemafile $schema .\dmp.json
```

## Đối chiếu với D2

| Mục | Trường trong dmp | Nội dung |
|---|---|---|
| 1 | project, dataset | Nguồn MIMIC-IV 3.1, bảng dẫn xuất, sản phẩm công khai đã duyệt |
| 2 | description, technical_resource | Python, Git, script 01–18 và thông tin chạy lại |
| 3 | data_quality_assurance, distribution.format | Định dạng, khóa, kiểm tra T0, tách bệnh nhân |
| 4 | distribution.host, preservation_statement | Lưu cục bộ trên máy 20233815, kế hoạch xóa sau môn học |
| 5 | rights, security_and_privacy, ethical_issues_description | Hai tài khoản riêng, truy cập hạn chế, rà soát trước khi công bố |
| 6 | contact, contributor, ethical_issues_description | 20233815 quản lý dữ liệu, 20233749 quản lý GitHub |

## SHA-256 của tệp đã kiểm tra

- dmp.json — `fc2c512e63ef90e072dd83f5dab576a115550e9b98661d384bcb427e052311db`
- schema.json — `254ef2d9e2c6e53998ff081f87dcb4d089734166aac7c2a54daefe67203678a5`

Các mã trên tính theo byte, kể cả ký tự xuống dòng. Nếu sửa JSON, chạy lại lệnh kiểm tra và cập nhật minh chứng.
