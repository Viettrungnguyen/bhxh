# Cẩm nang hành chính – nhân sự

Website tĩnh để tra cứu báo cáo, thủ tục, biểu mẫu và công cụ hành chính – nhân sự.

| Thư mục | Nội dung |
| --- | --- |
| [`web/`](web/) | Web nền dùng để triển khai, gồm HTML, tài nguyên và các tệp tải xuống. |
| [`crawl/`](crawl/) | Bản crawl gốc dùng để đối chiếu, gồm HTML, dữ liệu, tài liệu và nhật ký. [Mục lục](crawl/muc-luc.html) · [Tổng hợp kết quả](crawl/tong-hop.md) |

## Triển khai trên Vercel

Import repository vào Vercel với **Root Directory** là `.`. `vercel.json` chọn framework **Other**, để trống lệnh cài đặt và build, đồng thời đặt **Output Directory** là `web`. Cũng có thể chạy từ thư mục gốc bằng CLI. [Cấu hình build trên Vercel](https://vercel.com/docs/builds/configure-a-build)

```powershell
npx vercel@latest login
npx vercel@latest deploy --prod
```

Sau khi deploy, mở `/#bc-pc-01` để xem hướng dẫn báo cáo PCCC, `/tai-lieu/mau-so-pc04.docx` để tải mẫu Word và `/#hd-02` để thử xem trước hợp đồng.
