# Báo cáo thực tập AWS — ProShop v2

Trang báo cáo Hugo song ngữ (English/Tiếng Việt) về kỳ thực tập AWS và dự án ProShop v2.

## Chạy cục bộ

Cài Hugo Extended phiên bản `0.134.3` (phiên bản dùng trong GitHub Actions), sau đó tại thư mục repository chạy:

```powershell
hugo server -D --disableFastRender --renderToMemory --baseURL http://localhost:1313/
```

Mở địa chỉ local được hiển thị trong Terminal. Tạo bản build production bằng:

```powershell
hugo --minify
```

Nếu PowerShell báo `hugo` không được nhận diện sau khi cài bằng WinGet, hãy mở terminal mới. Có thể chạy trực tiếp bằng đường dẫn:

```powershell
$hugo = "$env:LOCALAPPDATA\Microsoft\WinGet\Links\hugo.exe"
& $hugo server -D --disableFastRender --renderToMemory --baseURL http://localhost:1313/
```

## Nội dung

- `content/1-Worklog/`: nhật ký 12 tuần (21/09 – 21/12/2026).
- `content/2-Proposal/`: đề xuất dự án ProShop v2.
- `content/3-BlogsPosted/`: đang chờ nguồn tiêu đề và URL bài viết thực tế.
- `content/4-EventParticipated/`: hai sự kiện được ghi trong báo cáo.
- `content/5-Workshop/`: hướng dẫn triển khai và kiểm thử ProShop.
- `content/6-Self-evaluation/` và `content/7-Feedback/`: tự đánh giá và định hướng.
- `static/images/proshop/`: sơ đồ, ảnh giao diện và minh họa kỹ thuật.
- `TODO.md`: minh chứng AWS và nội dung nguồn còn cần bổ sung.

Tài liệu báo cáo gốc trong `_input/` bị loại khỏi Git bằng `.gitignore`. Không đưa credentials, `.env`, thông tin cá nhân liên hệ hoặc ảnh AWS chưa che dữ liệu nhạy cảm vào repository công khai.

## Deploy

Push lên nhánh `main` sẽ chạy `.github/workflows/hugo.yml` để build và publish thư mục `public/` lên nhánh `gh-pages`. Cấu hình GitHub Pages của repository cần phục vụ từ nhánh `gh-pages`.
