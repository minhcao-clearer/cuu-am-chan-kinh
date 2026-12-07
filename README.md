# Cửu Âm Chân Kinh 🥋

Bí kíp khởi động cho dự án AI cá nhân của team QA: một **bộ não AI** dựng sẵn, để Claude hiểu bạn là ai, bạn muốn làm việc thế nào và bạn đang build gì — **không phải giới thiệu lại mỗi lần**.

> Đây là **sân chơi để thực hành**, không phải bài thi. Đề tài, công cụ, tốc độ — tất cả đều tự do.

**Cần có:** tài khoản Claude của team · khoảng 30 phút · không cần biết code, không cần cài gì.

**Vướng ở đâu?** Cứ tự đọc, tự thử trước — mở [claude.ai](https://claude.ai), chụp màn hình và hỏi: *"mình đang ở bước này, giải thích giúp mình"*. Vẫn chưa được thì nhắn anh Minh, anh hỗ trợ.

---

## Setup — 5 bước, mỗi bước vài cú bấm

### Bước 1 · Có tài khoản GitHub
GitHub là nơi cất bộ não của bạn (giống Google Drive, nhưng cho file chữ).
- Đã có tài khoản → sang Bước 2.
- Chưa có → vào <https://github.com/signup>, đăng ký bằng email, miễn phí.

### Bước 2 · Tạo bộ não riêng của bạn
1. Đăng nhập GitHub, quay lại đúng trang này.
2. Bấm nút xanh **Use this template** (góc trên bên phải) → chọn **Create a new repository**.
3. Ô **Owner**: bấm vào, chọn **tên tài khoản của bạn**.
4. Ô **Repository name**: gõ một cái tên, ví dụ `my-ai-brain`.
5. ⚠️ Mục **Visibility** đang để sẵn **Public** → bấm vào, đổi thành **Private** (chỉ mình bạn xem được).
6. Bấm **Create repository**.

✅ Xong khi: bạn thấy trang `my-ai-brain`, cạnh tên có chữ **Private**.

### Bước 3 · Cho Claude quyền mở bộ não
1. Mở link: <https://github.com/apps/claude/installations/select_target>
2. Bấm vào **tên tài khoản của bạn**.
3. Chọn **Only select repositories** → bấm **Select repositories** → chọn `my-ai-brain`.
4. Bấm **Install** (hoặc **Save**).
5. Nếu được chuyển về Claude và thấy nút **Finish connecting GitHub** → bấm vào. Không thấy thì bỏ qua.

✅ Xong khi: không còn báo lỗi gì, trang đóng lại hoặc quay về Claude.

### Bước 4 · Mở Claude Code và chọn bộ não
1. Mở <https://claude.ai/code>
   (hoặc trên claude.ai, bấm biểu tượng **`</>`** ở góc trên bên trái).
2. Dưới ô chat có nút **Repo** → bấm vào → gõ `my-ai-brain` → chọn nó.
3. Kiểm tra: dưới ô chat giờ hiện **`my-ai-brain`** và **`main`**. Đúng vậy là được.

✅ Xong khi: ô chat sẵn sàng, bên dưới có tên repo của bạn. Lần sau Claude Code tự nhớ repo này, không cần chọn lại.

> Dùng app Claude trên máy tính cũng được: vào phần **Code**, chọn chạy trên **cloud**, không chọn thư mục trên máy (chọn thư mục trên máy sẽ phải cài thêm phần mềm).

### Bước 5 · Gõ "Bắt đầu" để Claude phỏng vấn và tự điền bộ não
1. Gõ **`Bắt đầu`** → Enter.
2. Claude hỏi 3 vòng, khoảng 15 phút. Trả lời tự nhiên như nói chuyện; câu nào chưa nghĩ ra cứ gõ "bỏ qua". Chưa có ý tưởng dự án cũng không sao — Claude sẽ gợi ý.
3. Cuối buổi, Claude tóm tắt lại và hỏi ngày hôm nay. **Đọc kỹ từng dòng**: sai chỗ nào thì bảo sửa. Đúng hết thì gõ ngày và chữ **Duyệt**.
4. Chờ Claude báo đã ghi xong.

✅ Xong khi: mở repo `my-ai-brain` trên GitHub → bấm file `profile.md` → thấy thông tin của bạn trong đó. 🎉

### Tùy chọn · Mời anh Minh vào xem để hỗ trợ
Trong repo của bạn → **Settings** → **Collaborators** → **Add people** → gõ `minhcao-clearer` → mời.
Không bắt buộc — bộ não có thông tin cá nhân, bạn tự quyết. Không mời thì vẫn có thể share màn hình trong buổi tư vấn.

---

## Dùng hằng ngày — chỉ cần nhớ 2 câu

**Mở đầu:** vào <https://claude.ai/code> → bấm **New** → chọn repo `my-ai-brain` → gõ **`Bắt đầu`**.
Claude chào bạn, nói dự án đang tới đâu, hỏi hôm nay làm gì.

**Kết thúc:** trước khi đóng, gõ **`kết phiên`**.
Claude liệt kê điều mới học được, dự án đang tới đâu, chuyện AI đã giúp/sai. Bạn đọc, gõ **Duyệt**, Claude ghi vào bộ não.

> ⚠️ **Quên `kết phiên` = Claude quên buổi hôm đó.** Mỗi lần mở mới, Claude chỉ biết những gì đã ghi vào bộ não.
> Claude **chỉ ghi khi bạn duyệt**. Không duyệt thì không có gì thay đổi.
> **Đọc trước khi gõ Duyệt.** Claude đôi khi ghi sai ý bạn (ví dụ ghi "bạn đã chọn X" trong khi bạn chưa chọn). Thấy sai thì bảo: "dòng này sai, sửa thành…". Đây cũng là luyện mắt QA với AI 😉

---

## Đừng hoảng khi thấy…

Claude Code là công cụ dân lập trình hay dùng, nên màn hình có vài thứ trông "kỹ thuật". Bạn không cần hiểu chúng:

| Bạn thấy | Nghĩa là | Cần làm gì |
|---|---|---|
| Tên lạ kiểu `claude/quirky-pasteur-k5yl0s` | Nháp tạm của phiên này | Không cần làm gì. Claude sẽ tự đưa kết quả về `main` |
| "Ran a command", "1 failed" | Claude thử một lệnh, có lệnh không chạy | Không sao, Claude tự xử lý. Lo thì hỏi: "lỗi đó có sao không?" |
| Khung chữ xanh/đỏ có dấu `+` `-` | Dòng được thêm (xanh) / bớt (đỏ) trong file | Đọc cho biết, không cần làm gì |
| Hộp hỏi **Enable notifications** | Báo khi Claude làm xong | Bấm gì cũng được |
| Hộp nói về **Autocompact** | Thông báo kỹ thuật | Bấm dấu **×** để đóng |
| Menu nhỏ **Auto / Choose environment** giữa màn hình | Chọn nơi chạy, mặc định đã đúng | Kệ nó, cứ gõ vào ô chat |
| Nút **Create PR** ở cột bên phải | Tính năng cho dân lập trình | **Đừng bấm.** Claude tự lưu lên `main` khi bạn duyệt |
| Dòng "Hook re-prompted Claude" | Claude tự lưu nháp để không mất việc | Không cần làm gì |
| Danh sách bên trái toàn tên "Bắt đầu" | Mỗi phiên lấy câu đầu tiên làm tên | Không sao. Phiên nào cũng đọc cùng một bộ não |

Thấy gì lạ khác: chụp màn hình, hỏi thẳng Claude "cái này là gì, có sao không?".

---

## Luật an toàn

1. Repo của bạn **luôn để Private**.
2. **Không bao giờ** đưa vào: mật khẩu, API key, token, số tài khoản, số giấy tờ, địa chỉ nhà, thông tin sức khỏe.
3. **Không đưa dữ liệu khách hàng hay tài liệu nội bộ của Clearer** vào repo hay vào chat dự án cá nhân.
4. Lỡ đưa mật khẩu lên? Xóa file là **chưa đủ** vì GitHub giữ lịch sử — **đổi mật khẩu / thu hồi key ngay**, rồi báo anh Minh.

---

## Hay gặp

**Bấm Repo mà không thấy repo của mình?**
Claude chưa có quyền vào repo đó — làm lại **Bước 3**, nhớ chọn đúng repo.

**Gõ "Bắt đầu" mà Claude không phỏng vấn, chỉ trả lời chung chung?**
Kiểm tra dưới ô chat đã chọn đúng repo chưa. Nếu đúng rồi, gõ: `Đọc file AGENTS.md trong repo và làm theo mục 0.`

**Claude bảo không ghi được vào repo?**
Không sao — nó sẽ đưa nội dung từng file. Mở file đó trên GitHub → bấm bút chì ✏️ → xóa nội dung cũ, dán nội dung mới → bấm **Commit changes**.

**Muốn làm tiếp buổi hôm qua?**
Mở phiên mới và gõ `Bắt đầu` là được — Claude đọc bộ não và biết đang tới đâu. Phiên cũ vẫn nằm ở danh sách bên trái nếu muốn xem lại.

**Muốn tự sửa bộ não?**
Được. Mở file trên GitHub → bút chì ✏️ → sửa → **Commit changes**. Lần sau Claude sẽ đọc bản mới.

**Muốn xem bộ não điền xong trông thế nào?**
Mở thư mục `examples/` — bộ não mẫu của một nhân vật hư cấu. Không cần sửa hay xóa thư mục này.

**Làm app bằng gì, chạy ở đâu?**
Tùy bạn. Chạy ngay trên máy mình hay đưa lên mạng, dùng công cụ nào — bạn tự chọn, Claude sẽ giúp. Chưa biết chọn gì thì hỏi Claude: "cách nào đơn giản nhất cho mình?". Chỉ cần nhớ: đưa lên mạng thì kiểm tra xem dữ liệu có bị công khai không.

**Dự án của mình có "nhỏ quá" không?**
Nhỏ là đúng cỡ. Một app nhỏ chạy đúng, kể được AI đã sai ở đâu, giá trị hơn một app to chỉ đẹp lúc demo.

---

<details>
<summary>Trong repo có gì (cho ai tò mò)</summary>

| File | Dùng để làm gì |
|---|---|
| `AGENTS.md` | Luật làm việc mà Claude tuân theo. File quan trọng nhất. |
| `CLAUDE.md` | Claude Code tự đọc file này mỗi lần mở, rồi được trỏ sang `AGENTS.md`. Không cần sửa. |
| `profile.md` | Bạn là ai. |
| `preferences.md` | Bạn muốn Claude làm việc và trả lời thế nào. |
| `spec.md` | Spec dự án: vấn đề, người dùng, thế nào là xong, case xấu cần thử, đang làm tới đâu. |
| `learnings.md` | Nhật ký điều Claude học được về bạn (có ngày). |
| `ai-log.md` | AI giúp gì, sai gì, bạn sửa thế nào — chất liệu cho buổi demo cuối. |
| `setup/` | Kịch bản phỏng vấn cho Claude. Bạn không cần mở. |
| `examples/` | Bộ não mẫu đã điền sẵn. |

</details>

Có vướng ở đâu: tự hỏi Claude trước, chưa được thì nhắn anh Minh hoặc mang lên buổi tư vấn hằng tuần. Chúc luyện công vui 🥋
