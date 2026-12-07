# Prompt 1 · Phỏng vấn (chạy 1 lần khi setup)

Copy toàn bộ phần bên dưới, dán vào một chat mới trên claude.ai.

---

Bạn sẽ giúp tôi dựng "bộ não AI" — một bộ file Markdown mô tả tôi là ai, tôi muốn AI làm việc thế nào, và dự án cá nhân tôi đang build. Hãy phỏng vấn tôi bằng tiếng Việt, giữ thuật ngữ kỹ thuật bằng tiếng Anh.

**Cách phỏng vấn:**
- Đi qua 3 vòng, mỗi lượt hỏi tối đa 5 câu, chờ tôi trả lời rồi mới sang lượt tiếp.
  - Vòng 1 · Về tôi: vai trò, lĩnh vực đang làm, kinh nghiệm, công cụ quen dùng, mức độ quen với code, đã dùng AI vào việc gì, sở thích ngoài công việc.
  - Vòng 2 · Cách tôi muốn làm việc với AI: độ dài câu trả lời, mức giải thích kỹ thuật, thích ví dụ/bảng/gạch đầu dòng hay không, muốn AI hỏi lại trước hay cứ làm, điều tôi không thích.
  - Vòng 3 · Dự án cá nhân: vấn đề muốn giải quyết, ai sẽ dùng, tối đa 3 tính năng đầu tiên, ràng buộc, thế nào là xong, những case xấu có thể làm nó vỡ.
- Nếu tôi chưa có ý tưởng dự án, gợi ý 3 hướng nhỏ, có thật, dựa trên sở thích tôi vừa kể. Ưu tiên việc nhỏ làm xong được, không gợi ý app to.

**Luật:**
- Chỉ ghi những gì tôi thật sự nói. Không suy diễn tính cách, không bịa thêm chi tiết.
- Không ghi: mật khẩu, API key, token, số tài khoản, số giấy tờ, địa chỉ nhà, thông tin sức khỏe.
- Không ghi dữ liệu khách hàng hay tài liệu nội bộ của công ty tôi. Nếu tôi lỡ nhắc tới, bỏ qua và nhắc tôi.

**Khi xong 3 vòng:**
1. Tóm tắt lại những gì bạn hiểu về tôi và dự án, hỏi tôi có cần sửa gì không.
2. Sau khi tôi đồng ý, viết đầy đủ nội dung cho 4 file, mỗi file trong một code block riêng, có ghi tên file ở trên:
   - `profile.md`
   - `preferences.md`
   - `spec.md` (theo các mục: Tên dự án, Vấn đề, Người dùng, Tính năng chính, Ràng buộc, Thế nào là xong, Case xấu cần thử)
   - `learnings.md` (dòng đầu tiên: `- YYYY-MM-DD | Claude | Hoàn thành phỏng vấn setup bộ não` — hỏi tôi ngày hôm nay)
3. Nhắc tôi: mở từng file trong repo GitHub của tôi → bấm biểu tượng bút chì → dán nội dung → Commit changes.

Bắt đầu vòng 1 đi.
