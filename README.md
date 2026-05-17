# Newsletter Studio

> Trình soạn thảo email newsletter kéo & thả, chạy hoàn toàn trên trình duyệt — không cần backend, không cần cài đặt.

![Newsletter Studio](https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=800&q=80)

---

## Giới thiệu

**Newsletter Studio** là một công cụ thiết kế email newsletter trực quan theo phong cách drag & drop. Bạn có thể kéo các block nội dung vào canvas, chỉnh sửa inline, xem trước trên desktop và mobile, rồi xuất ra HTML chuẩn để gửi qua bất kỳ nền tảng email nào (Mailchimp, SendGrid, Brevo...).

Toàn bộ ứng dụng nằm trong **một file HTML duy nhất** (`webstudio.html`) — mở bằng trình duyệt là dùng được ngay.

---

## Demo

Mở trực tiếp file [`webstudio.html`](./webstudio.html) trong trình duyệt, hoặc truy cập trang được public tại:

> **[Newsletter Studio — Live Demo](#)** _(thay thế bằng URL deploy của bạn)_

---

## Tính năng

### Blocks nội dung
| Block | Mô tả |
|---|---|
| **Văn bản** | Rich text editor inline (TinyMCE) — bold, italic, link, list, canh lề, cỡ chữ |
| **Hình ảnh** | Upload từ máy tính hoặc dán URL, tuỳ chỉnh kích thước & căn lề |
| **Nút bấm** | CTA button với tuỳ chỉnh màu nền, padding, border-radius, link |
| **Đường kẻ** | Divider với tuỳ chỉnh kiểu (solid/dashed/dotted), độ dày, màu sắc |
| **Khoảng cách** | Spacer có thể kéo thay đổi chiều cao trực tiếp |

### Layouts nhiều cột
| Layout | Tỉ lệ |
|---|---|
| 1 cột | 100% |
| 2 cột đều | 50 / 50 |
| 2 cột lệch trái | 30 / 70 |
| 2 cột lệch phải | 70 / 30 |

> Layout block hỗ trợ lồng tất cả block nội dung bên trong từng cột, và có thể đặt màu nền riêng cho từng section.

### Các tính năng khác
- **Kéo & thả** — Sắp xếp lại block tự do, chuyển block giữa các cột
- **Chỉnh sửa inline** — Click vào block để chỉnh trực tiếp, không cần mở popup
- **Nhân bản block** — Sao chép nhanh bất kỳ block nào
- **Undo / Redo** — Hoàn tác và làm lại thao tác
- **Xem trước** — Preview email theo chuẩn desktop (600px) và mobile (375px)
- **Xuất HTML** — Sinh HTML email tương thích cao, sẵn sàng gửi
- **Lưu / Tải JSON** — Lưu trạng thái thiết kế ra file JSON, tải lại để tiếp tục
- **Hỗ trợ tiếng Việt** đầy đủ

---

## Công nghệ sử dụng

| Thư viện | Vai trò |
|---|---|
| [Alpine.js v3](https://alpinejs.dev/) | Reactive state management |
| [SortableJS v1.15](https://sortablejs.github.io/Sortable/) | Drag & drop |
| [TinyMCE 7 (self-hosted)](https://www.tiny.cloud/) | Rich text editor inline |
| [Tailwind CSS (CDN)](https://tailwindcss.com/) | Styling |
| [Font Awesome 6](https://fontawesome.com/) | Icons |

Không có build step, không có framework nặng — chỉ HTML + JS thuần.

---

## Cài đặt & Chạy

```bash
# Clone repo
git clone https://github.com/<your-username>/newsletter-studio.git
cd newsletter-studio
```

Mở file `webstudio.html` bằng trình duyệt là dùng được ngay — không cần cài đặt thêm bất cứ thứ gì.

---

## Cấu trúc dự án

```
newsletter-studio/
├── webstudio.html        # Ứng dụng chính (all-in-one)
├── static/
│   └── tinymce/          # TinyMCE self-hosted (không phụ thuộc CDN)
└── README.md
```

---

## Deploy / Public

### GitHub Pages

1. Push code lên GitHub
2. Vào **Settings → Pages → Source**: chọn branch `main`, thư mục `/ (root)`
3. Truy cập: `https://<username>.github.io/newsletter-studio/webstudio.html`

### Netlify / Vercel

Kéo thả thư mục dự án vào [netlify.com/drop](https://app.netlify.com/drop) hoặc chạy:

```bash
npx netlify-cli deploy --dir . --prod
```

### Cloudflare Pages

```bash
npx wrangler pages deploy . --project-name newsletter-studio
```

---

## Sử dụng

1. **Kéo block** từ panel bên trái vào vùng canvas giữa màn hình
2. **Click vào block** để chỉnh sửa nội dung inline
3. **Hover vào block** để hiện thanh công cụ: kéo (↕), nhân bản, xoá
4. **Click icon màu** ở góc section để đặt màu nền
5. **Nút "Xem trước"** để preview email theo desktop / mobile
6. **Nút "Xuất HTML"** để tải file HTML email về máy
7. **Nút "Lưu"** để lưu trạng thái thiết kế ra JSON
8. **Nút "Tải"** để nạp lại file JSON đã lưu trước đó

---

## Đóng góp

Pull request luôn được chào đón! Vui lòng:

1. Fork repo
2. Tạo branch mới: `git checkout -b feature/ten-tinh-nang`
3. Commit thay đổi: `git commit -m "feat: mô tả ngắn"`
4. Push và tạo Pull Request

---

## Giấy phép

Dự án này được phát hành dưới giấy phép **MIT** — tự do sử dụng, chỉnh sửa và phân phối.

---

<p align="center">Made with ❤️ — Newsletter Studio</p>
