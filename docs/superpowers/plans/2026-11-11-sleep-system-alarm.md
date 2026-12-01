# Sleep System Alarm Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Khi người dùng chọn một giờ thức dậy từ `/sleep`, chuyển đúng thời điểm đã chọn sang luồng đặt báo thức của điện thoại.

**Architecture:** Cloudflare Worker gửi năm nút HTTPS vào một trang chuyển tiếp cùng origin. Trang hiển thị giờ theo múi giờ thiết bị và cho người dùng chủ động mở ứng dụng hỗ trợ trên Android hoặc Phím tắt trên iPhone. Trang luôn có hướng dẫn đặt thủ công.

**Tech Stack:** Telegram Bot API, Cloudflare Workers, TypeScript, Node ≥24, Android Kotlin, Apple Shortcuts.

**Spec:** [Thiết kế đề xuất](../specs/2026-11-11-sleep-system-alarm-design.md).

## Global Constraints

- Giữ 15 phút vào giấc, năm lựa chọn cách nhau 90 phút, giờ hiển thị trong Telegram theo `Asia/Ho_Chi_Minh`.
- Chỉ trả lời chat riêng. Giữ xác thực webhook, quy tắc retry và hành vi đăng ký hiện có. Luồng báo thức không dùng D1.
- Link chỉ chứa thời điểm thức dậy ở UTC, đã làm tròn xuống phút. Chặn thời điểm đã qua hoặc xa hơn 465 phút.
- Lần đầu mở trang chỉ hiển thị giờ và hướng dẫn. Chỉ chuyển ứng dụng khi người dùng bấm nút. Không báo thành công thay cho ứng dụng Đồng hồ.
- Android dùng ứng dụng hỗ trợ cài trước. iPhone dùng Phím tắt cài trước. Trang hiển thị cách đặt thủ công trên thiết bị thiếu tích hợp.

## Review Focus

- Ngày đổi qua giao thừa và thời điểm đúng 00:00 vẫn khớp giữa Telegram và link → Tác vụ 2.
- Tin nhắn cũ hoặc tab mở lâu không được tạo báo thức cho ngày hôm sau → Tác vụ 1, 3 và 4.
- Người dùng ở múi giờ khác thấy đúng giờ địa phương trước khi đặt → Tác vụ 1, 3 và 4.
- Query giả mạo, giá trị trùng hoặc HTML chèn vào không được chuyển sang ứng dụng → Tác vụ 1 và 3.
- Telegram chặn mở ứng dụng, người dùng chưa cài hoặc máy thiếu trình xử lý báo thức vẫn có giờ để đặt tay → Tác vụ 1, 3 và 4.

---

## Bản đồ tệp

| Tệp | Trách nhiệm |
| --- | --- |
| `worker/src/sleep.ts`, `worker/test/sleep.test.ts` | Tạo danh sách thời điểm chung cho nội dung và nút Telegram |
| `worker/src/index.ts`, `worker/test/webhook.test.ts` | Route báo thức và gửi bàn phím Telegram |
| `worker/src/alarm.ts`, `worker/test/alarm.test.ts` | Kiểm tra link và phục vụ trang chuyển tiếp |
| `android-alarm/app/src/main/AndroidManifest.xml`, `android-alarm/app/src/main/java/com/hackernewsdaily/alarm/MainActivity.kt` | Nhận link ứng dụng, xác nhận giờ và gọi Clock |
| `android-alarm/app/src/main/java/com/hackernewsdaily/alarm/AlarmHandoff.kt`, `android-alarm/app/src/test/java/com/hackernewsdaily/alarm/AlarmHandoffTest.kt` | Kiểm tra dữ liệu đầu vào và tạo yêu cầu báo thức |
| `worker/README.md` | Hướng dẫn cài ứng dụng Android, tạo Phím tắt và nghiệm thu trên máy thật |

### Tác vụ 1 — Trang nhận thời điểm và hiển thị giờ địa phương

**Giao diện.** `alarmPage(url: URL, now: Date = new Date()): Response` trong `worker/src/alarm.ts`. Route `GET /sleep/alarm?at=<epoch-ms>` trong `worker/src/index.ts` xử lý trước nhánh subscriber. Phương thức khác tại đường dẫn này trả `405` và `Allow: GET`.

- [ ] Viết test trong `worker/test/alarm.test.ts`. Mốc hiện tại `2026-11-01T16:00:00Z` và `at = Date.parse('2026-11-01T17:45:00Z')`.

  | Test | Assertion |
  | --- | --- |
  | `valid alarm page needs no authentication or DB` | Gọi `worker.fetch` với env không có binding, trả `200`, `Content-Type` là HTML, `Cache-Control: no-store`, body chứa đúng epoch và hướng dẫn `Mở Đồng hồ → Báo thức → Thêm báo thức` |
  | `rejects malformed alarm links` | Thiếu `at`, lặp `at`, thêm `redirect`, ký tự HTML, số dạng mũ hoặc timestamp lệch 1 ms đều trả `400` và không phản chiếu dữ liệu nhập |
  | `expires stale alarms` | `at === now` và `at < now` trả `410`, body chứa `Hãy chạy lại /sleep.` |
  | `bounds future alarms and only accepts GET` | `now + 465 phút` trả `200`, `now + 466 phút` trả `400`, POST trả `405` |

- [ ] Chạy `node --test test/alarm.test.ts` từ `worker`. Xác nhận fail vì route trả `404`.
- [ ] Thêm route và `alarmPage`. Chỉ chấp nhận một query `at` là chuỗi chữ số thập phân chuẩn biểu diễn safe integer chia hết cho 60.000. Dùng `Intl.DateTimeFormat` ở trình duyệt để hiển thị ngày và giờ thiết bị, mặc định 24 giờ. HTML có sẵn ngày giờ Việt Nam kèm nhãn để vẫn đọc được khi JS bị tắt. Chỉ đưa số đã kiểm tra vào HTML. Thêm `Referrer-Policy: no-referrer`. Không tự động điều hướng. Dùng `Date.now()` ở mỗi thao tác mở ứng dụng trong các tác vụ sau để chặn tab hết hạn.
- [ ] Thêm kiểm tra giờ lặp ở trang trước khi mở ứng dụng. Với `new Date(at)`, dựng lại thời điểm bằng constructor Date theo năm/tháng/ngày/giờ/phút địa phương. Nếu hai epoch khác nhau, hoặc offset tại `at + 24 giờ` lớn hơn offset tại `at` và cộng chênh lệch offset vào `at` cho cùng ngày giờ địa phương, ẩn nút mở ứng dụng và hiện giờ kèm độ lệch UTC. Kiểm tra trên trình duyệt đặt `America/New_York` với cả `2026-11-01T05:30:00Z` và `2026-11-01T06:30:00Z`, dùng đồng hồ giả lập trước cả hai mốc. Cả hai hiển thị `01:30`, với offset khác nhau và chỉ có hướng dẫn thủ công.
- [ ] Chạy lại `node --test test/alarm.test.ts`. Xác nhận tất cả test pass. Trên trình duyệt đặt múi giờ Tokyo, xác nhận mốc mẫu hiển thị `02:45` ngày 02/11 thay vì `00:45` giờ Việt Nam.
- [ ] Commit `feat: serve sleep alarm landing page`.

### Tác vụ 2 — Năm giờ có thể chọn trong Telegram

**Giao diện.** Trong `worker/src/sleep.ts`, thêm `buildSleepReply(origin: string, now: Date = new Date()): { text: string; reply_markup: { inline_keyboard: { text: string; url: string }[][] } }`. Giữ `formatSleepMessage(now?: Date): string`. Cả hai dùng chung phép tính và formatter.

- [ ] Mở rộng test `/sleep replies to the requesting chat without a database` trong `worker/test/webhook.test.ts`, cố định `Date` ở `2026-11-01T16:00:29Z`. Assert đúng một lần `sendMessage`, năm nút theo thứ tự `00:45`, `02:15`, `03:45`, `05:15`, `06:45`, mỗi nút một hàng. Assert URL đầu tiên bằng `https://worker.example/sleep/alarm?at=${Date.parse('2026-11-01T17:45:00Z')}` và mọi nút trỏ đúng epoch tương ứng. Giữ assertion chat ID, HTML và nội dung cũ.
- [ ] Thêm test `midnight at new year matches the button and timestamp` trong `worker/test/sleep.test.ts`. Với `2026-12-31T15:15:59Z`, assert dòng đầu chứa `<code>00:00</code>`, nhãn nút đầu bằng `00:00` và epoch nút đầu bằng `Date.parse('2026-12-31T17:00:00Z')`.
- [ ] Chạy `npm test` từ `worker`. Xác nhận lỗi do thiếu bàn phím và hàm mới.
- [ ] Tính thời điểm thức dậy một lần cho mỗi chu kỳ, làm tròn xuống phút và dùng chung cho text, nhãn nút và URL. Lấy origin từ `new URL(request.url).origin` của webhook HTTPS. Thêm `reply_markup` vào payload `sendMessage` hiện tại. Thêm dòng `Chọn giờ bên dưới để mở tùy chọn báo thức.`
- [ ] Chạy `npm test`, `npm run typecheck` và `npm run build` từ `worker`. Xác nhận exit 0 cho cả ba.
- [ ] Commit `feat: add selectable sleep wake times`.

### Tác vụ 3 — Chuyển sang Đồng hồ Android

**Giao diện.** Trang chỉ đưa link này khi nhận diện Android, sau thao tác bấm nút `Mở báo thức trên Android`. URI dùng host và path cố định `hndaily-alarm://wake/set?at=<epoch-ms>`, mở qua Chrome Intent với package `com.hackernewsdaily.alarm` và fallback HTTPS về chính trang báo thức. Activity dùng filter `VIEW`, `DEFAULT`, `BROWSABLE`, scheme `hndaily-alarm`, host `wake`, path `/set`.

**Giao diện Kotlin.** `parseWakeAt(uri: String, nowMs: Long): Long?` và `localAlarmTime(wakeAtMs: Long, zone: ZoneId): LocalTime` trong `AlarmHandoff.kt`. Dùng Java Time với minSdk 26. App hiển thị ngày giờ địa phương và nút `Chuyển sang Đồng hồ` trước khi gửi intent. Kiểm tra lại thời điểm khi xác nhận.

- [ ] Tạo module Android bằng Android Studio và thêm test JVM. `parseWakeAt` nhận đúng mốc mẫu của tác vụ 1, trả null cho URI sai scheme/host/path, fragment, query lặp, phút lẻ, mốc cũ và mốc vượt 465 phút. `localAlarmTime` trả `00:45` ở `Asia/Ho_Chi_Minh` và `02:45` ở `Asia/Tokyo`. Thêm test Worker kiểm tra trang chứa đúng mẫu Intent, package và fallback; chỉ có thao tác do người dùng kích hoạt mới đi qua nhánh mở app.
- [ ] Chạy `./gradlew.bat testDebugUnitTest` từ `android-alarm` và `node --test test/alarm.test.ts` từ `worker`. Xác nhận fail do chưa có triển khai.
- [ ] Khai báo quyền `com.android.alarm.permission.SET_ALARM`. Sau khi xác nhận, gọi `startActivity(Intent(AlarmClock.ACTION_SET_ALARM))` với `EXTRA_HOUR`, `EXTRA_MINUTES` và `EXTRA_SKIP_UI=false`, không truyền ngày lặp. `SET_ALARM` có thể bật ngay báo thức hoặc dùng lại báo thức trùng theo ứng dụng Đồng hồ. Bắt `ActivityNotFoundException` và `SecurityException`, giữ màn hình với giờ địa phương và hướng dẫn đặt tay.
- [ ] Trước khi xác nhận trên Android, kiểm tra `zone.rules.getValidOffsets(localDateTime).size == 1` với thời điểm đã chọn và múi giờ hiện tại. Thêm test hai mốc New York của tác vụ 1 đều chỉ hiện hướng dẫn thủ công.
- [ ] Từ Telegram trên Android, thử trình duyệt trong app và Chrome ngoài trên máy thật. Khi trình duyệt trong app chặn mở, hướng dẫn người dùng chọn mở trong Chrome rồi bấm lại. Xác nhận báo thức xuất hiện đúng giờ/ngày trên Google Clock và một ứng dụng Đồng hồ OEM trước khi ghi nhận hỗ trợ cho từng thiết bị. Thử khi chưa cài app hỗ trợ, từ chối chuyển ứng dụng và khi bấm link cũ. Xác nhận người dùng vẫn đọc được giờ để đặt tay.
- [ ] Chạy lại test JVM và `npm test`. Xác nhận exit 0. Ghi hướng dẫn build/cài và kết quả ma trận thiết bị vào `worker/README.md`.
- [ ] Commit `feat: hand off sleep alarms to Android Clock`.

### Tác vụ 4 — Chuyển sang Đồng hồ iPhone qua Phím tắt

**Giao diện.** Với iPhone, nút `Mở Phím tắt báo thức` dùng `shortcuts://run-shortcut?name=HN%20Sleep%20Alarm&input=text&text=<ISO UTC đã URL-encode>`. Trang có hướng dẫn mở bằng Safari nếu Telegram chặn và đặt tay nếu chưa cài phím tắt.

- [ ] Thêm test Worker `iPhone handoff preserves the selected UTC instant`. Assert tham số giải mã là `name=HN Sleep Alarm`, `input=text`, `text=2026-11-01T17:45:00.000Z` cho mốc mẫu, trang vẫn có hướng dẫn thủ công.
- [ ] Chạy `node --test test/alarm.test.ts`. Xác nhận fail vì thiếu link Phím tắt.
- [ ] Thêm link đã encode và kiểm tra lại hạn khi bấm. Viết công thức cài Phím tắt trong `worker/README.md`: nhận text, chuyển ISO UTC thành Date, dừng nếu đã qua hoặc xa hơn 465 phút, hiển thị ngày giờ địa phương để xác nhận, tạo báo thức một lần bằng tác vụ Clock và mở Clock để kiểm tra. Khi xác nhận hoặc hủy, giờ vẫn đọc được trên trang. Ghi các tên tác vụ đúng như trên bản iOS đã thử.
- [ ] Chạy `npm test`, `npm run typecheck` và `npm run build` từ `worker`. Xác nhận exit 0 cho cả ba.
- [ ] Thử trên iPhone thật với Safari và Telegram, đã cài/chưa cài Phím tắt, giờ qua nửa đêm, múi giờ khác và link hết hạn. Bấm hủy tại bước xác nhận rồi kiểm tra Clock không có báo thức mới. Chạy lại và xác nhận Clock có báo thức một lần vào lần xuất hiện kế tiếp của giờ địa phương đã chọn. Với ca đổi giờ mùa hè, xác nhận lần báo thực tế hoặc ghi rõ tổ hợp chưa hỗ trợ và dùng hướng dẫn thủ công.
- [ ] Commit `feat: support iPhone sleep alarms with Shortcuts`.

## Nghiệm thu

- [ ] Dùng bot thử nghiệm gửi `/sleep` trong chat riêng. Chọn từng nút và so sánh giờ trên Telegram, trang chuyển tiếp và Clock theo đúng múi giờ. Dùng ít nhất một ca qua ngày và một báo thức gần để xác nhận chuông thực sự reo.
- [ ] Mở link trên Telegram Desktop. Trang vẫn hiển thị thời điểm và hướng dẫn đặt trên điện thoại. Xác nhận luồng `/start`, `/stop` và webhook retry vẫn qua bộ test hiện có.
- [ ] Ghi kết quả theo thiết bị, hệ điều hành, ứng dụng Đồng hồ và trình duyệt. Chỉ công bố những tổ hợp đã qua kiểm thử và hướng dẫn đặt tay cho các tổ hợp còn lại.
