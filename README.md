# Cửu Âm Chân Kinh 🥋

Bí kíp khởi động cho dự án AI cá nhân của team QA: một **bộ não AI** dựng sẵn, để Claude hiểu bạn là ai, bạn muốn làm việc thế nào và bạn đang build gì — **không phải giới thiệu lại mỗi lần**.

> Đây là **sân chơi để thực hành**, không phải bài thi. Đề tài, công cụ, tốc độ — tất cả đều tự do.

**Cần có:** tài khoản GitHub (miễn phí, [đăng ký ở đây](https://github.com/signup)) · tài khoản Claude của team · khoảng 20 phút.

---

## Setup — 3 bước

### 1. Lấy bộ não về
Bấm nút xanh **Use this template** → **Create a new repository**:
- **Owner:** bấm **Choose an owner** → chọn tài khoản của bạn
- **Repository name:** tùy bạn, ví dụ `my-ai-brain`
- ⚠️ **Visibility: mặc định là Public — đổi sang Private**
- Bấm **Create repository**

### 2. Cho Claude quyền vào repo
Mở <https://github.com/apps/claude/installations/select_target> → chọn tài khoản của bạn → **Only select repositories** → chọn repo vừa tạo → **Install** (hoặc **Save**).

### 3. Bỏ vào Claude và gõ "Bắt đầu"
Trên [claude.ai](https://claude.ai) → **Projects** → **New project** → đặt tên → mục **Context** bấm **+** → **Add repository** → chọn repo của bạn → **Create project**.

Trong Project, gõ: **`Bắt đầu`**

Claude sẽ tự phỏng vấn bạn khoảng 15 phút rồi tự điền bộ não. Xong là dùng được. 🎉

### Tùy chọn · Mời anh Minh vào xem để hỗ trợ
Nếu muốn anh Minh xem bộ não và tiến độ để hỗ trợ bạn: trong repo của bạn → **Settings** → **Collaborators** → **Add people** → gõ `minhcao-clearer` → mời.
Không bắt buộc — bộ não có thông tin cá nhân, bạn tự quyết. Không mời thì vẫn có thể share màn hình trong buổi tư vấn.

---

## Dùng hằng ngày

- Mọi việc của dự án: **mở chat trong Project đó**. Claude đã biết bạn là ai, cứ thế mà nhờ.
- Cuối mỗi buổi làm, gõ: **`kết phiên`** — Claude tóm tắt điều mới học và chuyện AI đã giúp/sai, bạn duyệt, Claude ghi vào bộ não.

---

## Luật an toàn

1. Repo của bạn **luôn để Private**.
2. **Không bao giờ** đưa vào: mật khẩu, API key, token, số tài khoản, số giấy tờ, địa chỉ nhà, thông tin sức khỏe.
3. **Không đưa dữ liệu khách hàng hay tài liệu nội bộ của Clearer** vào repo hay vào chat dự án cá nhân.
4. Lỡ đưa mật khẩu lên? Xóa file là **chưa đủ** vì Git giữ lịch sử — **đổi mật khẩu / thu hồi key ngay**.

---

## Hay gặp

**Bấm Add repository mà không thấy repo của mình?**
Claude chưa có quyền vào repo đó — làm lại **bước 2**, nhớ chọn đúng repo.

**Gõ "Bắt đầu" mà Claude không phỏng vấn?**
Gõ: *"Đọc file AGENTS.md trong repo và làm theo mục 0."*

**Claude bảo không ghi được vào repo?**
Không sao — nó sẽ đưa nội dung từng file. Mở file đó trên GitHub → bấm bút chì ✏️ → dán → **Commit changes**.

**Muốn xem bộ não điền xong trông thế nào?**
Mở thư mục `examples/` — bộ não mẫu của một nhân vật hư cấu. Không cần sửa hay xóa thư mục này.

**Claude nhớ ở đâu?**
Bộ não chính thức là các file trong repo của bạn (nhất là `learnings.md`) — nằm trong tay bạn và dùng được với mọi công cụ AI. Điều gì quan trọng thì luôn chốt bằng `kết phiên`.

**Dự án của mình có "nhỏ quá" không?**
Nhỏ là đúng cỡ. Một app nhỏ chạy đúng, kể được AI đã sai ở đâu, giá trị hơn một app to chỉ đẹp lúc demo.

---

<details>
<summary>Trong repo có gì (cho ai tò mò)</summary>

| File | Dùng để làm gì |
|---|---|
| `AGENTS.md` | Luật làm việc mà Claude tuân theo. File quan trọng nhất. |
| `CLAUDE.md` | Trỏ Claude sang `AGENTS.md`. Không cần sửa. |
| `profile.md` | Bạn là ai. |
| `preferences.md` | Bạn muốn Claude làm việc và trả lời thế nào. |
| `spec.md` | Spec dự án: vấn đề, người dùng, thế nào là xong, case xấu cần thử. |
| `learnings.md` | Nhật ký điều Claude học được về bạn (có ngày). |
| `ai-log.md` | AI giúp gì, sai gì, bạn sửa thế nào — chất liệu cho buổi demo cuối. |
| `setup/` | Kịch bản phỏng vấn cho Claude. Bạn không cần mở. |
| `examples/` | Bộ não mẫu đã điền sẵn. |

</details>

Có vướng ở đâu, mang lên buổi tư vấn hằng tuần. Chúc luyện công vui 🥋
