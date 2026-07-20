# Tree English — Grade K Test (Listening)

Trang test tự chấm điểm, tương tự https://treeenglish.github.io/tree-Gr3-test/

## 1. Cấu trúc file

```
index.html          ← trang test chính
audio/recording.mp3  ← file nghe (đã có sẵn)
images/*.png          ← hình ảnh từng phần (đã có sẵn)
README.md
```

Bạn chỉ cần đưa nguyên thư mục này lên GitHub Pages là chạy được — trừ việc gửi email tự động, phần đó cần làm thêm bước 3 bên dưới (~10 phút).

## 2. Đưa lên GitHub Pages

1. Tạo repo mới trên GitHub (ví dụ `tree-GrK-test`), để **Public**.
2. Upload toàn bộ nội dung thư mục này lên repo (giữ nguyên cấu trúc thư mục `audio/` và `images/`).
3. Vào **Settings → Pages** của repo → mục "Build and deployment" → Source chọn **Deploy from a branch** → Branch chọn `main` / `root` → Save.
4. Sau 1–2 phút, trang sẽ chạy tại: `https://<tên-tài-khoản>.github.io/<tên-repo>/`

## 3. Cài đặt gửi email báo cáo tự động (EmailJS — miễn phí)

Đây là phần "khó nhất" bạn cần mình hỗ trợ — làm theo đúng các bước sau là xong, không cần biết code.

### Bước 1 — Tạo tài khoản EmailJS
- Vào https://www.emailjs.com/ → **Sign Up** (có thể đăng ký bằng Gmail).

### Bước 2 — Kết nối email nhận báo cáo
- Trong dashboard EmailJS, vào **Email Services → Add New Service**.
- Chọn **Gmail** (hoặc Outlook...) → đăng nhập/cho phép quyền gửi email bằng chính email của bạn.
- Sau khi tạo xong, bạn sẽ thấy một **Service ID** (dạng `service_xxxxxxx`) — copy lại.

### Bước 3 — Tạo mẫu email (Template)
- Vào **Email Templates → Create New Template**.
- Đặt **To email** = chính email của bạn (email bạn muốn nhận báo cáo).
- Phần **Subject**, gõ ví dụ:
  ```
  [Tree English] Kết quả bài test Grade K - {{student_name}}
  ```
- Phần **Content**, gõ:
  ```
  {{summary}}
  ```
- Bấm **Save**. Bạn sẽ thấy một **Template ID** (dạng `template_xxxxxxx`) — copy lại.

### Bước 4 — Lấy Public Key
- Vào **Account → General**.
- Copy phần **Public Key**.

### Bước 5 — Điền 3 giá trị vào file `index.html`
Mở file `index.html`, tìm đoạn này gần cuối file (trong thẻ `<script>`):

```js
const EMAILJS_PUBLIC_KEY  = "YOUR_PUBLIC_KEY";
const EMAILJS_SERVICE_ID  = "YOUR_SERVICE_ID";
const EMAILJS_TEMPLATE_ID = "YOUR_TEMPLATE_ID";
```

Thay 3 giá trị bằng đúng Public Key / Service ID / Template ID bạn vừa copy ở trên, ví dụ:

```js
const EMAILJS_PUBLIC_KEY  = "AbCdEfGhIjKlMn12";
const EMAILJS_SERVICE_ID  = "service_ab12cd3";
const EMAILJS_TEMPLATE_ID = "template_xy45z6";
```

Lưu file, upload (hoặc commit) lại lên GitHub. Xong! Từ giờ mỗi khi học sinh bấm **Nộp bài**, hệ thống sẽ tự chấm điểm và gửi báo cáo chi tiết về đúng email bạn đã cấu hình.

> Gói miễn phí của EmailJS cho phép gửi 200 email/tháng — đủ dùng cho một lớp học. Nếu cần nhiều hơn, có thể nâng cấp gói trả phí trong dashboard EmailJS.

## 4. Đáp án đang dùng để chấm điểm (đã cấy sẵn trong `index.html`)

**Part 1** (trái → phải trong tranh): 1-Lucy, 2-Ann, 3-Tom, 4-Sam, 5-Kim
**Part 2**: 1-A, 2-C, 3-B, 4-A, 5-C
**Part 3** (màu): 1-blue, 2-orange, 3-magenta, 4-yellow, 5-green

Nếu muốn đổi đáp án, sửa trực tiếp trong `index.html` ở phần:
```js
const KEY_P1 = {...};
const KEY_P2 = {...};
const KEY_P3 = {...};
```

## 5. Test thử trước khi phát cho học sinh

Mở `index.html` bằng trình duyệt (double-click hoặc kéo vào Chrome) để xem giao diện. Tuy nhiên nghe âm thanh & gửi email chỉ hoạt động đầy đủ khi đã upload lên GitHub Pages (chạy qua `https://`, không chạy qua `file://`).
