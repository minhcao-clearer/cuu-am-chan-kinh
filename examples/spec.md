# Spec — Dự án của tôi

## Tên dự án
Sổ tay chi tiêu cá nhân

## Vấn đề
Cuối tháng tôi không biết tiền đã đi đâu. Ghi chi tiêu trong ghi chú điện thoại thì lộn xộn, không cộng được theo nhóm.

## Người dùng
Chỉ mình tôi, dùng trên điện thoại (trình duyệt).

## Tính năng chính
1. Thêm một khoản chi: số tiền, nhóm (ăn uống / đi lại / mua sắm / khác), ghi chú ngắn, ngày.
2. Xem danh sách khoản chi trong tháng hiện tại, mới nhất ở trên.
3. Xem tổng chi theo từng nhóm trong tháng.

## Ràng buộc
- Làm trong 4 tuần, mỗi tuần khoảng 2–3 giờ.
- Không cần đăng nhập, dữ liệu lưu ngay trên điện thoại là đủ.
- Không dùng dịch vụ trả phí.

## Thế nào là xong (acceptance criteria)
- [ ] Thêm được một khoản chi và thấy nó xuất hiện ngay trong danh sách.
- [ ] Tải lại trang, dữ liệu vẫn còn.
- [ ] Tổng theo nhóm khớp với tổng tôi tự cộng tay từ danh sách.
- [ ] Dùng được trên màn hình điện thoại mà không phải zoom.

## Case xấu cần thử
- Nhập số tiền âm, bằng 0, hoặc có chữ ("50k").
- Bỏ trống số tiền hoặc nhóm rồi bấm lưu.
- Nhập ghi chú rất dài (500 ký tự).
- Bấm nút lưu 2 lần liên tiếp thật nhanh — có bị tạo 2 khoản trùng không?
- Khoản chi ngày cuối tháng trước có bị tính nhầm sang tháng này không?

## Đang làm tới đâu
> Claude cập nhật mục này khi bạn nói "lưu tiến độ".

Kế hoạch hiện tại (tuần 2):
- [x] Form thêm khoản chi: số tiền, nhóm, ghi chú, ngày
- [x] Danh sách khoản chi trong tháng, mới nhất ở trên
- [ ] Chặn số tiền âm, bằng 0 hoặc có chữ
- [ ] Thử lại 4 case xấu ở trên, ghi kết quả vào ai-log.md

Bước tiếp theo: chặn số tiền không hợp lệ ở form thêm khoản chi.
