# Cửu Âm Chân Kinh 🥋

Bí kíp khởi động cho dự án AI cá nhân của team QA: một **bộ não AI** dựng sẵn để agent đầu tiên của bạn hiểu bạn là ai, bạn muốn làm việc thế nào, và bạn đang build gì.

> Đây là **sân chơi để thực hành**, không phải bài thi. Đề tài, công cụ, tốc độ — tất cả đều tự do.

---

## Cần chuẩn bị

- [ ] Một tài khoản **GitHub** (miễn phí). Chưa có thì đăng ký tại <https://github.com/signup>.
- [ ] Một tài khoản **Claude** dùng được tính năng **Projects** (tài khoản Claude của team đã có sẵn).
- [ ] Khoảng **30 phút** không bị gián đoạn cho lần setup đầu tiên.
- [ ] Một ý tưởng dự án nhỏ — chưa có cũng không sao, Claude sẽ gợi ý trong buổi phỏng vấn.

---

## Trong repo có gì

| File | Dùng để làm gì |
|---|---|
| `AGENTS.md` | Luật chung mà AI phải tuân theo khi làm việc với bạn. **File quan trọng nhất.** |
| `CLAUDE.md` | Trỏ sang `AGENTS.md`, để Claude Code chắc chắn đọc luật. Không cần sửa. |
| `profile.md` | Bạn là ai. |
| `preferences.md` | Bạn muốn AI làm việc và trả lời thế nào. |
| `spec.md` | Spec dự án cá nhân của bạn: vấn đề, người dùng, thế nào là xong. |
| `learnings.md` | Nhật ký những điều AI học được về bạn (có ngày). |
| `ai-log.md` | Nhật ký AI giúp gì, sai gì, bạn sửa thế nào — chất liệu cho buổi demo cuối. |
| `prompts/` | 3 prompt dùng sẵn: phỏng vấn, mở phiên, kết phiên. |
| `examples/` | Bộ não mẫu đã điền sẵn (dự án hư cấu "Sổ tay chi tiêu") — xem để biết điền xong trông thế nào. **Không cần sửa, không cần xóa.** |

---

## Setup (khoảng 30 phút)

### Bước 1 · Tạo repo của riêng bạn
1. Bấm nút xanh **Use this template** → **Create a new repository**.
2. **Owner:** bấm **Choose an owner** → chọn tài khoản GitHub của chính bạn.
3. **Repository name:** đặt tùy ý, ví dụ `my-ai-brain` hoặc tên dự án của bạn.
4. ⚠️ **Visibility: mặc định đang là Public — bắt buộc đổi sang Private.** Repo này sẽ chứa thông tin về bạn.
5. Bấm **Create repository**.

### Bước 1.5 · Cho Claude quyền đọc repo của bạn
Claude chỉ thấy được repo private nếu bạn cài **Claude GitHub App** cho repo đó. Bỏ qua bước này thì lúc nối vào Project sẽ không tìm thấy repo.
1. Mở <https://github.com/apps/claude/installations/select_target>
2. Chọn **tài khoản cá nhân** của bạn.
3. Chọn **Only select repositories** → chọn repo bạn vừa tạo → **Install** (hoặc **Save** nếu đã cài trước đó).
4. Nếu Claude hỏi, vào claude.ai → **Settings → Customize → Connectors**, tìm **GitHub Integration** và bấm **Connect**.

### Bước 2 · Để Claude phỏng vấn bạn
1. Mở [claude.ai](https://claude.ai), tạo một chat mới.
2. Mở file `prompts/01-phong-van.md`, copy toàn bộ prompt, dán vào chat.
3. Trả lời 3 vòng câu hỏi (khoảng 15 phút). Cứ trả lời tự nhiên, không cần hay.
4. Cuối buổi, Claude đưa bạn nội dung cho `profile.md`, `preferences.md`, `spec.md` và `learnings.md`.
5. Trên GitHub, mở từng file trong repo của bạn → bấm biểu tượng bút chì ✏️ → dán nội dung mới → **Commit changes**.

### Bước 3 · Tạo Claude Project nối với repo
1. Trên claude.ai, vào **Projects** → **New project**, đặt tên theo dự án của bạn.
2. Ở mục **Context**, bấm dấu **+** → **Add repository** → tìm và chọn repo của bạn. (Không thấy repo? Quay lại Bước 1.5.)
3. Bấm **Create project**.
4. Vào **Project settings** (biểu tượng bánh răng) → **Memory** → ô **Project instructions**: dán phần prompt trong `prompts/02-project-instructions.md` → **Save changes**.
5. Mở một chat trong Project và hỏi thử: *"Bạn có đọc được repo bộ não của tôi không? Bạn biết gì về tôi và dự án của tôi?"*. Nếu Claude liệt kê được các file và trả lời đúng là bộ não đã chạy.

---

## Dùng hằng ngày

- Mọi việc liên quan tới dự án: **mở chat trong Project**. Claude tự đọc bộ não, bạn không phải giới thiệu lại.
- **Cuối mỗi buổi làm:** dán `prompts/03-ket-phien.md` vào chat. Claude tóm tắt điều mới học và chuyện AI đã giúp/sai, bạn duyệt, rồi cập nhật vào `learnings.md` và `ai-log.md` trên GitHub.
- Nếu Claude chưa thấy nội dung mới bạn vừa sửa trên GitHub, cập nhật (sync) lại repo trong phần knowledge của Project.

---

## Luật an toàn (đọc kỹ)

1. Repo của bạn **luôn để Private**.
2. **Không bao giờ** đưa vào repo: mật khẩu, API key, token, số tài khoản, số giấy tờ, địa chỉ nhà, thông tin sức khỏe.
3. **Không đưa dữ liệu khách hàng hay tài liệu nội bộ của Clearer** vào repo hoặc vào chat dự án cá nhân.
4. Git **lưu lại lịch sử**, kể cả nội dung đã xóa. Nếu lỡ đưa mật khẩu lên, xóa file là chưa đủ — **phải đổi mật khẩu ngay**.
5. Đọc lại và dọn bộ não mỗi tháng một lần.

---

## Muốn đi xa hơn: Claude Code

Nếu bạn dùng Claude Code, mở repo này trong Claude Code là nó tự đọc `CLAUDE.md` → `AGENTS.md`. Khi đã quen, bạn có thể cho Claude Code tự cập nhật `learnings.md` và `ai-log.md` — nhưng luôn duyệt trước khi nó ghi.

---

## Hay gặp

**Thêm repo vào Project mà không tìm thấy repo của mình?**
Claude chưa có quyền đọc repo đó. Làm lại **Bước 1.5** và nhớ chọn đúng repo vừa tạo.

**Claude nói không đọc được file trong bộ não?**
Kiểm tra repo đã được thêm vào **Context** của Project chưa, và **Project instructions** đã bấm **Save changes** chưa.

**Không biết điền `spec.md` thế nào?**
Mở `examples/spec.md` xem mẫu. Spec chỉ cần ngắn — một trang là đủ, và có thể sửa dần khi hiểu rõ hơn.

**Lỡ dán mật khẩu hoặc API key vào repo?**
Xóa file là **chưa đủ** — Git vẫn giữ lịch sử. **Đổi mật khẩu / thu hồi key ngay**, rồi báo trong buổi tư vấn.

**Claude tự ghi nhớ mà không hỏi?**
Nhắc nó: *"Đọc lại AGENTS.md mục 4"*. Nếu nó đã sửa file trên GitHub, mở file → **History** để xem và khôi phục bản cũ.

**Claude nhớ ở đâu — `learnings.md` hay memory của Project?**
Project có thể tự ghi một bộ nhớ riêng, nhưng **bộ não chính thức là `learnings.md` trong repo của bạn** — vì nó nằm trong tay bạn và dùng được với mọi công cụ AI. Điều gì quan trọng, luôn đưa vào `learnings.md` qua bước kết phiên.

**Dự án của mình có "nhỏ quá" không?**
Nhỏ là đúng cỡ. Một app nhỏ chạy đúng, kể được AI đã sai ở đâu, giá trị hơn một app to chỉ đẹp lúc demo.

---

Có vướng ở đâu, mang lên buổi tư vấn hằng tuần. Chúc luyện công vui 🥋
