# Cẩm nang hành chính – nhân sự

Website tĩnh để tra cứu báo cáo, thủ tục, biểu mẫu và công cụ hành chính – nhân sự. Mã nguồn phục vụ trực tiếp từ thư mục gốc của repository.

## Triển khai trên Vercel

Import repository vào Vercel. `vercel.json` chọn framework **Other**, để trống lệnh cài đặt và build, đồng thời phục vụ đầu ra từ thư mục `.`. Cũng có thể chạy từ thư mục gốc bằng CLI. [Tài liệu triển khai của Vercel](https://vercel.com/docs/cli/deploy)

```powershell
npx vercel@latest login
npx vercel@latest deploy --prod
```

Sau khi deploy, mở `/#bc-pc-01` để xem hướng dẫn báo cáo PCCC, `/tai-lieu/mau-so-pc04.docx` để tải mẫu Word và `/#hd-02` để thử xem trước hợp đồng.
