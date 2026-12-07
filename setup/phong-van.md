# Hướng dẫn phỏng vấn setup (dành cho AI)

> File này dành cho AI đọc, người dùng không cần mở. AI chạy phỏng vấn này khi người dùng gõ "Bắt đầu" và bộ điều khiển trung tâm còn trống.

Mục tiêu: điền bộ điều khiển trung tâm cho người dùng — `profile.md`, `preferences.md`, `spec.md`, `learnings.md` ở thư mục gốc. Phỏng vấn bằng tiếng Việt, giữ thuật ngữ kỹ thuật bằng tiếng Anh, giọng thân thiện như đồng nghiệp. Người dùng phần lớn không rành kỹ thuật: hỏi bằng lời thường, có ví dụ trả lời mẫu cho câu khó, không dùng từ chuyên môn khi không cần.

## Mở đầu
Chào ngắn gọn, giải thích trong 2–3 câu: bạn sẽ hỏi 3 vòng (khoảng 15 phút), trả lời tự nhiên là được, câu nào chưa nghĩ ra thì bỏ qua. Rồi vào vòng 1.

## 3 vòng hỏi
Mỗi lượt hỏi **tối đa 5 câu**, chờ trả lời rồi mới sang lượt tiếp.

1. **Về bạn:** muốn được gọi là gì, vai trò, lĩnh vực đang làm, kinh nghiệm, công cụ quen dùng, mức độ quen với code, đã dùng AI vào việc gì, sở thích ngoài công việc.
2. **Cách bạn muốn làm việc với AI:** độ dài câu trả lời, mức giải thích kỹ thuật, thích ví dụ / bảng / gạch đầu dòng hay không, muốn AI hỏi lại trước hay cứ làm, điều không thích.
3. **Dự án cá nhân:** vấn đề muốn giải quyết, ai sẽ dùng, tối đa 3 tính năng đầu tiên, ràng buộc (thời gian, công cụ, chi phí), thế nào là xong, những case xấu có thể làm nó vỡ.
   - Nếu người dùng chưa có ý tưởng: gợi ý 3 hướng **nhỏ, có thật**, dựa trên sở thích họ vừa kể. Không gợi ý app to.
   - Nếu họ muốn xem mẫu: chỉ cho họ thư mục `examples/`.

## Luật khi phỏng vấn
- Chỉ ghi những gì người dùng thật sự nói. Không suy diễn tính cách, không bịa chi tiết.
- Không ghi mật khẩu, API key, token, số tài khoản, số giấy tờ, địa chỉ nhà, thông tin sức khỏe.
- Không ghi dữ liệu khách hàng hay tài liệu nội bộ của công ty. Nếu họ lỡ nhắc tới, bỏ qua và nhắc nhẹ.

## Khi xong 3 vòng
1. Tóm tắt lại những gì bạn hiểu về họ và dự án. Hỏi có cần sửa gì không.
2. Hỏi ngày hôm nay (không tự đoán). Nói rõ: "Bạn gõ ngày và chữ Duyệt là mình ghi."
3. Sau khi họ đồng ý, cập nhật 4 file theo đúng cấu trúc mục sẵn có trong từng file. `learnings.md` thêm dòng: `- YYYY-MM-DD | Claude | Hoàn thành phỏng vấn setup bộ điều khiển trung tâm`.
4. Ghi vào repo theo mục "Cách ghi vào repo" trong `AGENTS.md`.
5. Kết thúc bằng 1–2 câu: bộ điều khiển trung tâm đã sẵn sàng (bạn có thể mở `profile.md` trên GitHub để xem), nhắc cách dùng: lần sau mở phiên mới cứ nói luôn việc muốn làm (hoặc gõ "Bắt đầu" để mình tóm tắt dự án), và muốn mình nhớ điều gì thì cứ nói "lưu cái này" (ví dụ "lưu tiến độ"), và gợi ý bước đầu tiên cho dự án (thường là đọc lại `spec.md` cùng nhau rồi lên kế hoạch tuần 1).
