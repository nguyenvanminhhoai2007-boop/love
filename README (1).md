# 🎂 Chúc mừng sinh nhật Minh Anh

Một trang web nhỏ để chúc mừng sinh nhật, kèm nhạc nền và vài hiệu ứng (sao lấp lánh, đom đóm, cánh hoa rơi, nến thổi mở thiệp, confetti).

## Cấu trúc thư mục

```
├── index.html         # trang web chính
├── assets/
│   └── bgm.mp3         # nhạc nền
└── README.md
```

## Cách xem trực tiếp trên máy

Chỉ cần mở file `index.html` bằng trình duyệt (Chrome, Safari, Edge, Firefox...).

## Đưa lên GitHub Pages (để có link chia sẻ online)

1. Tạo repository mới trên GitHub, đặt tên tuỳ ý (ví dụ `happy-birthday-minhanh`).
2. Upload cả 2 mục: file `index.html` và thư mục `assets/` (giữ nguyên tên và vị trí, không đổi đường dẫn).
3. Vào **Settings → Pages** của repo.
4. Ở mục **Branch**, chọn nhánh `main` (hoặc `master`), thư mục `/ (root)`, rồi bấm **Save**.
5. Đợi khoảng 1–2 phút, GitHub sẽ cấp cho bạn một link dạng:
   `https://<tên-github-của-bạn>.github.io/<tên-repo>/`
6. Gửi link đó cho Minh Anh là xong 🎉

## Lưu ý

- Trang có nút **"Chạm để mở"** ở màn hình đầu — đây là yêu cầu bắt buộc của trình duyệt (cả Safari và Chrome) để cho phép phát nhạc, không thể tự động phát nhạc khi vừa vào trang.
- Muốn đổi lời chúc, ngày sinh nhật, hoặc màu sắc, chỉ cần mở `index.html` bằng trình soạn thảo text (VS Code, Notepad++...) và chỉnh trực tiếp trong phần `<main>`.
