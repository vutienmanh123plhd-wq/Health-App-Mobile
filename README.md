# AI Health & Habit Tracker

[![CI](https://github.com/Izim-24/Health-App-Mobile/actions/workflows/ci.yml/badge.svg)](https://github.com/Izim-24/Health-App-Mobile/actions/workflows/ci.yml)

Ứng dụng Android theo dõi sức khỏe và thói quen, có **tự động nhập dữ liệu từ đồng hồ qua Health Connect**, **cảnh báo sức khỏe
phân biệt đang vận động hay đang nghỉ** và **ước tính dinh dưỡng từ ảnh món ăn bằng AI**. Giao diện tiếng Việt và tiếng Anh,
dữ liệu lưu trên điện thoại. Bài tập nhóm môn Phát triển ứng dụng cho các thiết bị di động.

> Ứng dụng chỉ mang tính tham khảo, **không phải thiết bị y tế** và không chẩn đoán bệnh.

## Chạy nhanh

**Yêu cầu:** Android Studio, JDK 17, Android SDK 35. Ứng dụng chạy từ Android 8.0; muốn dùng Health Connect nên dùng
trình giả lập hoặc điện thoại **Android 14+**.

1. Mở thư mục dự án bằng Android Studio, đợi Gradle đồng bộ xong, chọn cấu hình `app` rồi bấm **Run**.
2. Nạp dữ liệu mẫu để xem đủ tính năng: **Hồ sơ → Cài đặt & dữ liệu → Nạp dữ liệu mẫu (demo)** (14 ngày, gắn nhãn
   “Dữ liệu mẫu”, xóa riêng được).
3. *(Tùy chọn)* Bật backend cho các tính năng AI (quét món ăn, trợ lý) – xem mục [Backend AI](#backend-ai).
   Mọi tính năng khác chạy được khi không có backend.

Muốn trình diễn mượt hơn: `.\gradlew.bat :app:installDemo` cài bản demo đã tối ưu R8 (khởi động nhanh hơn bản debug khoảng 4 lần).

## Tính năng chính

| Nhóm | Tính năng |
|---|---|
| Trang chủ | Điểm sức khỏe 0–100 có giải thích từng phần, liều thuốc tiếp theo, lối tắt, nhận xét so với tuần trước |
| Theo dõi chỉ số | Nhịp tim, huyết áp, đường huyết (theo thời điểm đo: lúc đói / sau ăn…), cân nặng, giấc ngủ, bước chân; biểu đồ, lịch sử |
| Health Connect | Tự nhập 13 loại dữ liệu từ đồng hồ và ứng dụng khác; chỉ đọc phần thay đổi; đồng bộ nền khoảng 15 phút/lần |
| Cảnh báo sức khỏe | Tim nhanh/chậm khi nghỉ, tập quá sức, huyết áp cao; không báo khi đang vận động; nút **Gọi 115 / Gọi người thân**; thẻ y tế khẩn cấp |
| Báo cáo | Ngày / tuần / tháng: huyết áp, nhịp tim, đường huyết, cân nặng, giấc ngủ, tâm trạng, thuốc, dinh dưỡng; **xuất PDF** |
| Ăn uống | Nhật ký bữa ăn, tìm món **không dấu** (`pho bo` → “Phở bò”), 42 món Việt, món gần đây, chép bữa hôm qua |
| Quét món ăn bằng AI | Chụp ảnh → AI nhận diện món và ước tính gram → calo tính theo bảng dinh dưỡng; người dùng duyệt trước khi lưu |
| Thuốc và nhắc nhở | Báo thức chính xác kể cả khi tiết kiệm pin, nút “Đã uống” trên thông báo, tỷ lệ tuân thủ, báo sắp hết thuốc |
| Thói quen, nước, tinh thần | Lịch tháng của thói quen, nhắc uống nước theo nhịp, check-in tâm trạng, bài thở, nhận xét theo giấc ngủ/vận động |
| Trợ lý AI | Hỏi đáp sức khỏe; tùy chọn gửi kèm tóm tắt số liệu 7 ngày (mặc định tắt) |
| Khác | Tiếng Việt / English, giao diện sáng/tối, xuất và khôi phục dữ liệu JSON, hỗ trợ TalkBack |

Công thức và quy tắc của từng tính năng (điểm sức khỏe, ngưỡng cảnh báo, đường huyết, tìm món…) nằm ở
`app/src/main/java/com/healthapp/domain/usecase/` dưới dạng hàm Kotlin thuần, có unit test.

## Kiến trúc và cấu trúc thư mục

Clean Architecture + MVVM: giao diện chỉ phụ thuộc tầng nghiệp vụ; tầng nghiệp vụ không phụ thuộc Android; tầng dữ liệu cài đặt
các interface của tầng nghiệp vụ, Hilt gắn hai phía với nhau.

```
app/src/main/java/com/healthapp/
├── domain/        mô hình, interface repository, quy tắc nghiệp vụ (Kotlin thuần, không có lớp Android)
├── data/          Room (CSDL v7, 16 bảng), Health Connect, Retrofit, WorkManager, AlarmManager, thông báo, PDF
├── presentation/  18 màn hình Jetpack Compose + ViewModel
└── di/            module Hilt
app/schemas/       lược đồ CSDL từng phiên bản (dùng cho test migration)
server/            backend Node.js giữ khóa AI: /api/chat, /api/food-image, bảng dinh dưỡng, công cụ đánh giá
```

**Công nghệ:** Kotlin 2.0, Jetpack Compose + Material 3, Hilt, Room, DataStore, WorkManager, AlarmManager, Health Connect,
Retrofit/OkHttp, Coil; backend Node.js ≥ 20 gọi Google Gemini (hoặc OpenAI).

## Backend AI

Khóa API không bao giờ nằm trong ứng dụng (mọi thứ trong APK đều có thể bị trích xuất), nên ứng dụng gọi một backend nhỏ trong
`server/`. Backend chỉ lắng nghe `127.0.0.1:8787`; trình giả lập truy cập qua `10.0.2.2:8787`. Không cần `npm install`.

1. Trong thư mục `server`, sao chép `.env.example` thành `.env` và điền **một** khóa:
   - `GEMINI_API_KEY` (miễn phí từ Google AI Studio; gói miễn phí giới hạn vài yêu cầu/phút và Google có thể dùng dữ liệu để cải
     thiện dịch vụ – không gửi ảnh nhạy cảm), hoặc
   - `OPENAI_API_KEY` (trả phí). Có cả hai thì dùng Gemini.
2. Chạy `npm start`, kiểm tra `http://127.0.0.1:8787/health`, rồi mở ứng dụng trên trình giả lập.
3. **Không có khóa:** chạy `node mock.mjs` – backend trả dữ liệu mẫu, ứng dụng ghi rõ “DỮ LIỆU GIẢ LẬP”.
   (Lưu ý: `npm run mock` vẫn dùng AI thật nếu `server/.env` đã có khóa.)

`server/.env` được git bỏ qua. Để dùng trên điện thoại thật cần triển khai backend lên máy chủ HTTPS có xác thực và giới hạn truy cập.

## Kiểm thử

241 test tự động, chạy trên GitHub Actions mỗi lần đẩy mã:

```powershell
.\gradlew.bat :app:testDebugUnitTest          # 205 test JVM: quy tắc nghiệp vụ, Health Connect, ViewModel, chuỗi vi/en khớp nhau
.\gradlew.bat :app:lintDebug                  # Android Lint: 0 lỗi
.\gradlew.bat :app:connectedDebugAndroidTest  # 16 test trên trình giả lập: migration CSDL (đến v7), DAO, tìm món, giao diện Compose
cd server; npm test                          # 20 test backend (dịch vụ AI giả lập, không cần khóa)
```

Độ chính xác quét món được đo bằng `node --env-file=.env eval-food.mjs` trên ảnh Nutrition5k có khối lượng cân thật:
sai số calo trung vị 16,5% (15 ảnh món Âu/Mỹ).

## Bảo mật và quyền riêng tư

- Dữ liệu sức khỏe chỉ lưu trên điện thoại; sao lưu tự động bị tắt; xuất dữ liệu có cảnh báo; không có analytics.
- Ảnh gửi AI được thu nhỏ và xóa EXIF/GPS; tóm tắt số liệu chỉ gửi cho trợ lý khi người dùng bật, không có tên hay ghi chú.
- Thông báo cảnh báo không hiện số đo trên màn hình khóa.

## Hạn chế

- Tính năng AI cần backend; hiện backend chỉ chạy cục bộ cho trình giả lập.
- Đánh giá AI mới trên 15 ảnh món Âu/Mỹ, chưa có món Việt; giá trị 42 món Việt là xấp xỉ.
- Cảnh báo phụ thuộc chu kỳ đồng bộ Health Connect (không tức thời) và chưa được kiểm chứng trên đồng hồ thật.
- Không có đăng nhập, không đồng bộ nhiều máy (có chủ đích: một người dùng, ngoại tuyến); cơ sở dữ liệu chưa mã hóa.
- Chưa thử nghiệm với người dùng thật.

## Phụ lục: dữ liệu mẫu Health Connect (bản debug)

Bản debug có `HcSampleDataReceiver` (chỉ trong `app/src/debug`) để ghi 14 ngày dữ liệu mẫu vào Health Connect trên trình giả lập
Android 14+:

```powershell
adb shell pm grant com.healthapp android.permission.health.WRITE_STEPS   # tương tự WRITE_ACTIVE_CALORIES_BURNED, WRITE_SLEEP, WRITE_HEART_RATE, WRITE_WEIGHT, WRITE_BLOOD_PRESSURE, WRITE_BLOOD_GLUCOSE, WRITE_EXERCISE, WRITE_OXYGEN_SATURATION, WRITE_RESTING_HEART_RATE, WRITE_BODY_TEMPERATURE, WRITE_RESPIRATORY_RATE, WRITE_HYDRATION
adb shell am broadcast -n com.healthapp/.debug.HcSampleDataReceiver                 # ghi dữ liệu mẫu (thay bản cũ, không nhân đôi)
adb shell am broadcast -n com.healthapp/.debug.HcSampleDataReceiver --es mode clear # xóa dữ liệu mẫu
```

Bản demo/debug còn có **Đồng hồ mô phỏng** (tab Sức khỏe): phát nhịp tim và bước chân theo thời gian thực (1 giây = 1 phút) với
5 tình huống để xem cảnh báo hoạt động mà không cần đồng hồ thật.
