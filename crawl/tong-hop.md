# Tổng hợp bản crawl BHXH SOS

Bản crawl hoàn thành lúc **11:45 ngày 23/12/2026, giờ Việt Nam**. Đã lưu **161 mục nội dung**, **149 tab, bước hoặc biến thể hiển thị bổ sung**, **108 tệp nguồn và tài nguyên** và **60 mẫu Word trống**. Trong 108 tệp đã lưu có **46 tài liệu tải trực tiếp**. Nhật ký ghi nhận **1 mục lỗi trên trang nguồn và 9 yêu cầu tải tệp không thành công**.

## Kiểm tra lại lúc 12:29 ngày 23/12/2026

Đã đăng nhập và crawl lại trang nguồn, sau đó đối chiếu với bản đang chạy trên máy. Cả **161 mục**, **149 tab, bước hoặc biến thể** và dữ liệu có cấu trúc trùng với bản đã lưu. Danh mục và các địa chỉ liên kết cũng trùng giữa hai lượt.

| Hạng mục kiểm tra trên bản local | Kết quả |
| --- | --- |
| Nội dung và điều hướng | Mở được 161 mục, 149 tab hoặc biến thể và 14 chuyển hướng nội bộ. Chuyển hướng Zalo dẫn sang dịch vụ ngoài. |
| Tệp và tài nguyên | 108 tệp nguồn và tài nguyên cùng 60 mẫu Word trống đều phản hồi qua máy chủ local. Tệp nguồn có mã SHA-256 khớp với nhật ký. |
| Thao tác trên giao diện gốc | Đã thử tìm kiếm, tải PC04 và mẫu ATVSLĐ, tạo mẫu Word, xuất ZIP hồ sơ, xem trước và tải hợp đồng, chạy công cụ tính ngày nghỉ ốm đau. |

**Kết luận về phần còn thiếu**

- Mục `#nhom` và 9 tệp liệt kê bên dưới vẫn thiếu. Trên chính tên miền nguồn, bốn tài liệu và một tệp JavaScript dự phòng vẫn trả HTTP 404. Bốn tệp còn lại nằm trên các tên miền ngoài.
- Trong lượt kiểm tra lại có thêm một liên kết tải PDF từ Expertis bị hết thời gian chờ. Bản local đã có tệp này từ lượt đầu và vẫn tải được. [Phụ lục Nghị định 374/2025/NĐ-CP đã lưu](tai-nguyen-ngoai/b3f8cca778-PL-374_2025_ND-CP.pdf).

## Nội dung đã thu thập

| Nhóm | Nội dung đã lưu |
| --- | --- |
| Thủ tục và tra cứu | 28 thủ tục trong 5 nhóm, 28 câu hỏi đáp, 8 sơ đồ quy trình và 23 trình soạn hồ sơ theo bước. |
| Báo cáo hành chính – nhân sự | 21 hướng dẫn chi tiết, 29 mục danh mục và 56 mốc trong lịch báo cáo. Các hướng dẫn bao gồm lao động, an toàn vệ sinh lao động, PCCC, quỹ phòng chống thiên tai, BHXH, công đoàn, thuế TNCN, báo cáo nội bộ và báo cáo cuối năm tại TP.HCM. |
| Dữ liệu theo địa phương | Thông tin Sở Nội vụ và dữ liệu báo cáo lương, thưởng Tết cho 34 tỉnh, thành. |
| Hợp đồng và biểu mẫu | 7 mẫu hợp đồng Word gốc, dữ liệu mô tả 71 biểu mẫu trong mã trang và 60 mẫu Word trống xuất từ các mục còn mở trực tiếp. |
| Trang con | Hướng dẫn báo cáo an toàn, vệ sinh lao động, cẩm nang báo cáo tháng 12/2026 và tháng 1/2027, công cụ chọn loại hợp đồng và công cụ tính ngày nghỉ ốm đau. |

Mục được yêu cầu ban đầu là [hướng dẫn báo cáo PC-01](web/index.html#bc-pc-01). Bản lưu có cả [tệp Word Mẫu PC04](web/tai-lieu/mau-so-pc04.docx).

## Nội dung còn thiếu

- Mục `#nhom` gặp lỗi JavaScript trên trang nguồn khi mở.
- Bốn tài liệu trong kho trả HTTP 404. Đó là cẩm nang báo cáo HCNS, bảng theo dõi báo cáo HCNS 2026–2027, sổ quản lý người lao động 2026 và bảng Excel báo cáo tình hình sử dụng lao động 6 tháng cuối năm.
- Tệp JavaScript dự phòng `mau-hd/bin.js` trả HTTP 404. Bảy tệp hợp đồng Word gốc đã được lưu và chức năng xem trước hợp đồng đã được kiểm tra trên bản sao cục bộ.
- Bốn tài liệu trên các tên miền ngoài không tải được. Một yêu cầu trả HTTP 403 và ba yêu cầu không phân giải được tên miền.

Bản crawl cũng ghi 175 liên kết ngoài. Các liên kết dẫn đến những hệ thống riêng như Google Forms và Zalo nằm trong nhật ký.

## Tệp tra cứu

- [Mục lục bản crawl](muc-luc.html)
- [Dữ liệu có cấu trúc](du-lieu-co-cau.json)
- [Nội dung văn bản và HTML theo từng mục](noi-dung.jsonl)
- [Nhật ký URL, lỗi và mã kiểm tra tệp](ket-qua.json)
