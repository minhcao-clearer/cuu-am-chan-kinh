# Cửu Âm Chân Kinh 🥋

Bí kíp khởi động cho dự án AI cá nhân của team QA: một **bộ não AI** dựng sẵn, để Claude hiểu bạn là ai, bạn muốn làm việc thế nào và bạn đang build gì — **không phải giới thiệu lại mỗi lần**.

> Đây là **sân chơi để thực hành**, không phải bài thi. Đề tài, công cụ, tốc độ — tất cả đều tự do.

**Cần có:** tài khoản Claude của team · khoảng 30 phút · không cần biết code.

---

## Setup — 5 bước, mỗi bước vài cú bấm

### Bước 1 · Có tài khoản GitHub
GitHub là nơi cất bộ não của bạn (giống Google Drive, nhưng cho file text).
- Đã có tài khoản → sang Bước 2.
- Chưa có → vào <https://github.com/signup>, đăng ký bằng email, miễn phí.

### Bước 2 · Tạo bộ não riêng của bạn
1. Đăng nhập GitHub, quay lại đúng trang này.
2. Bấm nút xanh **Use this template** (góc trên bên phải) → chọn **Create a new repository**.
3. Ô **Owner**: bấm vào, chọn **tên tài khoản của bạn**.
4. Ô **Repository name**: gõ một cái tên, ví dụ `my-ai-brain`.
5. ⚠️ Mục **Visibility** đang để sẵn **Public** → bấm vào, đổi thành **Private** (chỉ mình bạn xem được).
6. Bấm **Create repository**.

✅ Xong khi: bạn thấy một trang mới có tên `my-ai-brain`, cạnh tên có chữ **Private**.

### Bước 3 · Cho Claude quyền mở bộ não
1. Mở link: <https://github.com/apps/claude/installations/select_target>
2. Bấm vào **tên tài khoản của bạn**.
3. Chọn **Only select repositories** → bấm **Select repositories** → chọn `my-ai-brain`.
4. Bấm **Install** (hoặc **Save**).
5. Nếu được chuyển về Claude và thấy nút **Finish connecting GitHub** → bấm vào. Không thấy thì bỏ qua.

✅ Xong khi: không còn báo lỗi gì, trang đóng lại hoặc quay về Claude.

### Bước 4 · Tạo Project trong Claude
1. Vào [claude.ai](https://claude.ai) → menu bên trái bấm **Projects** → **New project**.
2. Đặt tên, ví dụ `Dự án của tôi`.
3. Ở mục **Context**, bấm dấu **+** → **Add repository** → chọn `my-ai-brain` (có dấu ✓ là được). Danh sách vẫn mở thì bấm ra chỗ trống để đóng.
4. Bấm **Create project**.

✅ Xong khi: bạn đang ở trong Project, thấy ô chat để gõ.

### Bước 5 · Để Claude phỏng vấn và tự điền bộ não
1. Copy nguyên câu dưới đây, dán vào ô chat, bấm Enter:
   ```
   Đọc AGENTS.md rồi bắt đầu.
   ```
2. 👉 **Để ý cột bên phải:** Claude có thể mở cuộc phỏng vấn ở khung **Threads** bên phải. Nếu thấy vậy, **trả lời ở ô chat trong khung bên phải** đó, không phải ô chat chính.
3. Claude hỏi 3 vòng, khoảng 15 phút. Trả lời tự nhiên như nói chuyện; câu nào chưa nghĩ ra cứ gõ "bỏ qua". Chưa có ý tưởng dự án cũng không sao — Claude sẽ gợi ý.
4. Cuối buổi, Claude tóm tắt lại và hỏi ngày hôm nay. Đọc kỹ bản tóm tắt: sai chỗ nào thì bảo sửa. Đúng hết thì gõ ngày và chữ **Duyệt**.
5. Chờ Claude báo đã ghi xong.

✅ Xong khi: mở repo `my-ai-brain` trên GitHub → bấm file `profile.md` → thấy thông tin của bạn trong đó. 🎉

### Tùy chọn · Mời anh Minh vào xem để hỗ trợ
Trong repo của bạn → **Settings** → **Collaborators** → **Add people** → gõ `minhcao-clearer` → mời.
Không bắt buộc — bộ não có thông tin cá nhân, bạn tự quyết. Không mời thì vẫn có thể share màn hình trong buổi tư vấn.

---

## Dùng hằng ngày — chỉ cần nhớ 2 câu

| Khi nào | Gõ câu này |
|---|---|
| Mở một chat mới trong Project | `Đọc AGENTS.md rồi bắt đầu.` |
| Xong việc, trước khi đóng | `kết phiên` |

- Câu đầu: Claude chào bạn, tóm tắt dự án đang tới đâu, hỏi hôm nay làm gì.
- `kết phiên`: Claude liệt kê điều mới học được và chuyện AI đã giúp/sai. Bạn đọc, gõ **Duyệt**, Claude ghi vào bộ não.
- Claude **chỉ ghi khi bạn duyệt**. Không duyệt thì không có gì thay đổi.

---

## Luật an toàn

1. Repo của bạn **luôn để Private**.
2. **Không bao giờ** đưa vào: mật khẩu, API key, token, số tài khoản, số giấy tờ, địa chỉ nhà, thông tin sức khỏe.
3. **Không đưa dữ liệu khách hàng hay tài liệu nội bộ của Clearer** vào repo hay vào chat dự án cá nhân.
4. Lỡ đưa mật khẩu lên? Xóa file là **chưa đủ** vì GitHub giữ lịch sử — **đổi mật khẩu / thu hồi key ngay**, rồi báo anh Minh.

---

## Hay gặp

**Bấm Add repository mà không thấy repo của mình?**
Claude chưa có quyền vào repo đó — làm lại **Bước 3**, nhớ chọn đúng repo.

**Gõ câu bắt đầu rồi mà không thấy Claude hỏi gì?**
Nhìn cột bên phải, mở khung **Threads** — cuộc phỏng vấn thường nằm ở đó.

**Claude trả lời chung chung, không phỏng vấn?**
Gõ: `Đọc file AGENTS.md trong repo và làm theo mục 0.`

**Claude bảo không ghi được vào repo?**
Không sao — nó sẽ đưa nội dung từng file. Mở file đó trên GitHub → bấm bút chì ✏️ → xóa nội dung cũ, dán nội dung mới → bấm **Commit changes**.

**Muốn xem bộ não điền xong trông thế nào?**
Mở thư mục `examples/` — bộ não mẫu của một nhân vật hư cấu. Không cần sửa hay xóa thư mục này.

**Muốn tự sửa bộ não?**
Được. Mở file trên GitHub → bút chì ✏️ → sửa → **Commit changes**. Lần sau Claude sẽ đọc bản mới.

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

Có vướng ở đâu, chụp màn hình mang lên buổi tư vấn hằng tuần. Chúc luyện công vui 🥋
