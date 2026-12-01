# Chuyển giờ thức dậy từ Telegram sang báo thức điện thoại

Thiết kế đề xuất ngày 11/11/2026, dựa trên [luồng `/sleep` hiện có](2026-11-01-sleep-command-design.md).

## Hành vi

Người dùng bấm một trong năm giờ thức dậy trong Telegram. Trang chuyển tiếp hiển thị ngày và giờ trên thiết bị để người dùng kiểm tra rồi chủ động mở luồng báo thức. Điện thoại chịu trách nhiệm tạo báo thức. Khi trình duyệt chặn mở ứng dụng hoặc thiết bị thiếu tích hợp, trang vẫn cung cấp giờ để người dùng tự đặt trong Đồng hồ.

- Giữ 15 phút vào giấc, năm lựa chọn cách nhau 90 phút, giờ hiển thị trong Telegram theo `Asia/Ho_Chi_Minh`.
- Chỉ trả lời chat riêng. Giữ xác thực webhook, quy tắc retry và hành vi đăng ký hiện có. Luồng báo thức không dùng D1.
- Link chỉ chứa thời điểm thức dậy ở UTC, đã làm tròn xuống phút. Chặn thời điểm đã qua hoặc xa hơn 465 phút.
- Lần đầu mở trang chỉ hiển thị giờ và hướng dẫn. Chỉ chuyển ứng dụng khi người dùng bấm nút. Không báo thành công thay cho ứng dụng Đồng hồ.
- Android dùng ứng dụng hỗ trợ cài trước. iPhone dùng Phím tắt cài trước. Trang hiển thị cách đặt thủ công trên thiết bị thiếu tích hợp.

Android và tác vụ tạo báo thức Clock trên iPhone nhận giờ/phút địa phương. Cần thử ngày qua nửa đêm trên thiết bị thật. Khi thời điểm nằm trong giờ bị lặp do đổi giờ mùa hè, dùng hướng dẫn thủ công và ghi rõ ngày, giờ, độ lệch UTC của mốc đã chọn. Trang phải chặn nút tích hợp cho mốc mơ hồ. Ứng dụng hỗ trợ cũng phải kiểm tra lại sau khi mở vì múi giờ thiết bị có thể đã đổi.

## Phương án

- Nút Telegram dẫn tới trang HTTPS với hướng dẫn thủ công. Ít công cài đặt và vẫn truyền được chính xác giờ đã chọn, nhưng người dùng tự thao tác trong Đồng hồ.
- Trang HTTPS chuyển tiếp đến tích hợp cài một lần trên từng nền tảng. Đây là phương án đề xuất vì có thể truyền giờ đến luồng báo thức và giữ hướng dẫn thủ công. Android dùng ứng dụng hỗ trợ gọi intent hệ thống. iPhone dùng Phím tắt nhận UTC và xác nhận giờ địa phương.

Telegram hỗ trợ URL HTTP và `tg://` trên nút. Chrome chỉ mở Android Activity có `BROWSABLE` qua Intent URI, còn điểm nhận `SET_ALARM` của AOSP DeskClock yêu cầu quyền và thiếu category đó. Apple có URL để chạy một Phím tắt đã lưu. Các tài liệu này xác định cơ chế tích hợp. Khả năng mở ứng dụng từ Telegram và hành vi tạo báo thức cần được xác nhận bằng ma trận máy thật trong kế hoạch. [Telegram Bot API](https://core.telegram.org/bots/api#inlinekeyboardbutton), [Chrome Android Intents](https://developer.chrome.com/docs/android/intents), [AOSP DeskClock manifest](https://android.googlesource.com/platform/packages/apps/DeskClock/+/refs/heads/main/AndroidManifest.xml), [Android AlarmClock](https://developer.android.com/reference/android/provider/AlarmClock#ACTION_SET_ALARM), [Apple Shortcuts](https://support.apple.com/guide/shortcuts/apd624386f42/ios).
