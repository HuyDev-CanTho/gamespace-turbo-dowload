<div align="center">

<h1>⚡ GameSpace Turbo</h1>

<h3>Biến điện thoại Android thành cỗ máy chiến game đúng nghĩa.</h3>

<p><em>Quét game tự động · Tối ưu trước giờ vào trận · Thanh nổi Game Turbo cạnh màn hình · Hoạt động độc lập 100% không cần server</em></p>

<p>
  <img src="https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=flat-square&amp;logo=githubactions&amp;logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=flat-square&amp;logo=android&amp;logoColor=white" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Kotlin-1.9.24-7F52FF?style=flat-square&amp;logo=kotlin&amp;logoColor=white" alt="Kotlin 1.9.24" />
  <img src="https://img.shields.io/badge/Mode-Offline--First-06B6D4?style=flat-square" alt="Offline-First" />
  <img src="https://img.shields.io/badge/HUD-Cyber%20Gaming-090D16?style=flat-square" alt="Cyber Gaming HUD" />
</p>

</div>

---

## 🎮 Về GameSpace Turbo

**GameSpace Turbo** được thiết kế cho game thủ di động muốn một không gian quản lý game gọn gàng, đẹp mắt và sẵn sàng tăng tốc bất cứ lúc nào — không quảng cáo rườm rà, không bắt tạo tài khoản đám mây, không phụ thuộc máy chủ trung gian.

Mở app lên, bạn bước ngay vào một **Cyber Gaming HUD** mang hơi hướng máy chơi game chuyên dụng: màn hình khởi động (Boot Splash) đậm chất eSports, danh sách game được quét trực tiếp từ máy, và chỉ một chạm **TĂNG TỐC & CHƠI** để dọn nền, kích hoạt chế độ tập trung và bay thẳng vào trận.

---

## ✨ Trải nghiệm nổi bật

### 1. Thư viện game thông minh
- **Tự nhận diện game thật trên máy:** Không cần thêm thủ công từng trò. App quét trực tiếp các tựa game đã cài qua hệ thống Android (`CATEGORY_GAME` kết hợp bộ lọc nhà phát hành phổ biến như Garena, Tencent, HoYoverse, Riot, VNG, Supercell...).
- **Tự cập nhật khi cài hoặc gỡ game:** Phát hiện thay đổi ứng dụng theo thời gian thực để thư viện luôn gọn gàng.
- **Lọc theo thể loại & ghim yêu thích:** MOBA, FPS, RPG, Casual — game hay chơi luôn nằm ngay tầm tay.

### 2. Thanh nổi Game Turbo ngay trong trận
Chạm mở nhanh từ mép màn hình mà **không cần thoát game**:
- 🧹 **Dọn tiến trình nền:** Giải phóng ứng dụng chạy ngầm trước và trong phiên chơi.
- 🔕 **Không làm phiền (DND):** Bật/tắt chế độ tập trung ngay lập tức để không bị thông báo cắt ngang pha combat.
- 🎯 **Tâm ngắm (Crosshair) nổi:** Hiển thị hồng tâm chính giữa màn hình cho các tựa game bắn súng/FPS.
- 🌡️ **Theo dõi nhiệt độ & pin trực tiếp:** Kiểm soát tình trạng máy theo thời gian thực khi chơi dài.

### 3. Trung tâm kiểm soát đa vai trò (Offline-First)
Toàn bộ giao diện tích hợp sẵn và vận hành ngay trên thiết bị:
- **Game Space:** Thiết lập chế độ hiệu năng, tần số quét mục tiêu, độ nhạy cảm ứng và khởi chạy nhanh.
- **Cloud Save (Local):** Lưu trữ và quản lý bản sao lưu cấu hình/tiến trình ngay trên bộ nhớ máy.
- **Kiểm soát Phụ huynh:** Đặt hạn mức giờ chơi mỗi ngày, khung giờ cấm, khóa tạm từng game hoặc mở khóa bằng mã PIN 6 số.
- **Quản trị (Admin):** Quản lý danh mục game và thông báo nội bộ.

### 4. Thiết kế sinh ra cho màn hình tối
- Tông **Obsidian Dark (`#090D16`)** kết hợp điểm nhấn **Electric Cyan (`#22D3EE`)** giúp dịu mắt khi chơi ban đêm và nổi bật trên màn hình AMOLED.
- Hiệu ứng chuyển cảnh mượt mà cùng bộ **icon ứng dụng độ phân giải cao** (`mdpi` → `xxxhdpi`, hỗ trợ cả biểu tượng vuông lẫn bo tròn).

---

## 📥 Tải và cài đặt

1. Vào mục **[Actions](../../actions)** trên repo này.
2. Mở lần chạy **Build Android APK** mới nhất có dấu tích xanh ✅.
3. Cuộn xuống phần **Artifacts**, bấm tải **`GameSpaceTurbo-Android-APK`**.
4. Giải nén lấy file **`app-debug.apk`**, mở trên điện thoại Android (7.0 trở lên) và cài đặt.

### Cấp quyền lần đầu để dùng đủ tính năng
Sau khi cài đặt, hãy cấp 2 quyền hệ thống khi ứng dụng yêu cầu:
- **Hiển thị trên ứng dụng khác (Overlay):** để bật thanh nổi Game Turbo & tâm ngắm khi đang chơi game.
- **Quyền Không làm phiền (DND):** để công tắc chặn thông báo hoạt động trực tiếp trên máy.

---

## ⚙️ Kiến trúc & Công nghệ

GameSpace Turbo kết hợp sức mạnh của **Android Native (Kotlin)** với sự linh hoạt của **Embedded WebView HUD**:

- **Tầng Native (`android-native/app/src/main/java/vn/gamespace/turbo/`):**
  - `MainActivity.kt` — Quản lý WebView toàn màn hình, cầu nối `AndroidBridge`, kiểm soát phím Back và giao diện tối đồng bộ thanh trạng thái.
  - `GameScanner.kt` — Quét và phân loại game thật qua `PackageManager`.
  - `TurboOverlayService.kt` — Foreground Service điều khiển thanh nổi, dọn RAM, DND và tâm ngắm.
  - `UsageTracker.kt` — Thu thập nhiệt độ pin, dung lượng pin và thời gian chơi thực.
  - `PackageInstallReceiver.kt` — Lắng nghe sự kiện cài/gỡ game mới.
- **Tầng Giao diện (`android-native/app/src/main/assets/web/`):**
  - Cyber Gaming HUD hoàn chỉnh (HTML5 / CSS3 / Vanilla JS) kèm `offline-api.js` xử lý dữ liệu hoàn toàn trên thiết bị.
- **CI/CD (`.github/workflows/build-android.yml`):**
  - Tự động biên dịch file APK qua **GitHub Actions** với **JDK 17**, **Gradle 8.7**, **Android SDK 34**.

---

## 🔒 Quyền riêng tư & Giới hạn hệ điều hành

- **Không thu thập dữ liệu:** Toàn bộ thông tin thiết bị, danh sách game và thiết lập đều nằm gọn trên điện thoại của bạn.
- **Minh bạch kỹ thuật:** Từ **Android 11+**, hệ điều hành hạn chế ứng dụng bên thứ ba can thiệp vào tiến trình lõi hệ thống hoặc bộ nhớ chống gian lận (Anti-Cheat) của game. GameSpace Turbo tuân thủ đầy đủ các giới hạn an toàn này.

---

<div align="center">

<p>Được phát triển &amp; đóng gói tự động bởi <a href="https://github.com/HuyDev-CanTho"><strong>HuyDev-CanTho</strong></a></p>

<p><em>Mở game mượt hơn · Tập trung hơn · Làm chủ mọi trận đấu</em></p>

</div>
