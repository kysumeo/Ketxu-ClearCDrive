# Ketxu's Tools - Dọn dẹp ổ C (v2.2.4)

Công cụ dọn dẹp và phân tích ổ C dành cho Windows, viết bằng **Go** và đóng gói thành **1 tệp `.exe` độc lập**.  
Phát triển dựa trên ý tưởng từ [vxnqr-smart-cleaner-pro](https://github.com/0xdatprofile/vxnqr-smart-cleaner-pro) của **Nguyen Ngoc Dat (0xDat)**, được thiết kế lại toàn diện theo triết lý: **Minh bạch trước khi chạy — Cách ly trước khi xóa — Hoàn tác được**.

<p align="center">
  <a href="https://github.com/kysumeo/Ketxu-ClearCDrive/releases/latest/download/KetxuTools-DonDepOC.zip">
    <img src="https://img.shields.io/badge/Tải_bản_mới_nhất_(.zip)-0f6cbd?style=for-the-badge&logo=windows&logoColor=white" alt="Tải bản mới nhất">
  </a>
  <a href="https://github.com/kysumeo/Ketxu-ClearCDrive/releases/latest">
    <img src="https://img.shields.io/github/v/release/kysumeo/Ketxu-ClearCDrive?style=for-the-badge&label=Version&color=107c10" alt="Latest Release">
  </a>
  <a href="https://github.com/kysumeo/Ketxu-ClearCDrive/releases">
    <img src="https://img.shields.io/github/downloads/kysumeo/Ketxu-ClearCDrive/total?style=for-the-badge&label=Lượt_tải&color=5e5e5e" alt="Downloads">
  </a>
</p>

<img width="1920" height="1040" alt="image" src="https://github.com/user-attachments/assets/1d17db48-959b-475c-940c-ce052f8f87be" />



## 1. Các rủi ro từ bản `.bat` gốc đã được khắc phục

| Mức độ | Vấn đề ở bản `.bat` gốc | Giải pháp trên Ketxu's Tools (Go) |
| :--- | :--- | :--- |
| **Cao** | Tự động gỡ `Microsoft.WindowsAppRuntime` bằng `Remove-AppxPackage -AllUsers`, có nguy cơ làm lỗi giao diện Windows 11 hoặc ứng dụng nạp động runtime. | **Loại bỏ hoàn toàn** mục gỡ Windows App Runtime. |
| **Cao** | Nén LZX cả `Program Files\Microsoft SQL Server` (chứa `.mdf`/`.ldf`, dễ gây lỗi không mở được DB) cùng các đường dẫn cá nhân (`C:\setup`, `C:\dotnet-sdk`). | **Bỏ SQL Server và đường dẫn cá nhân** khỏi danh sách nén; tự động khóa nén LZX nếu ổ C còn trống dưới 5 GB. |
| **Trung bình** | Xóa sạch toàn bộ crash dump (`MEMORY.DMP`, `Minidump`, `LiveKernelReports`) không lọc tuổi; xóa Temp mới 6 giờ; xóa cache Windows Update không kiểm tra chờ khởi động lại. | Chỉ thu gom dump/WER **cũ hơn 72 giờ** và Temp **cũ hơn 24 giờ**. Tự động khóa mục Windows Update nếu phát hiện máy đang chờ reboot (`RebootRequired` / `RebootPending`). |
| **Trung bình** | Tự trích PowerShell ra `%TEMP%` rồi chạy quyền Admin (nguy cơ TOCTOU và dễ bị Antivirus báo nhầm do `ExecutionPolicy Bypass`). | Biên dịch thành **1 tệp `.exe` native (Go)**, không trích xuất script tạm ra `%TEMP%`. |
| **Trung bình** | Kiểm tra quyền Admin bằng `net session` (dễ lặp UAC nếu dịch vụ `LanmanServer` bị tắt). | Kiểm tra quyền Admin bằng `fltmc`, không phụ thuộc dịch vụ Server. |
| **Trung bình** | Chế độ Dry-run không xem trước được các bước Pro. | **Quét chỉ đọc 100% trước khi làm**: hiển thị đủ dung lượng, số tệp, danh sách tệp nặng nhất và toàn bộ bước hệ thống (đánh dấu đỏ mục không hoàn tác được) trước khi bấm Áp dụng. |
| **Thấp / Logic** | Xóa vĩnh viễn không hoàn tác, không lưu danh sách từng tệp đã xóa; phụ thuộc ngôn ngữ output của `dism` (dễ lỗi trên Windows tiếng Việt). | **Không xóa ngay**: chuyển vào khu cách ly `.Ketxu-Quarantine` kèm `manifest.jsonl` để khôi phục chính xác về chỗ cũ. Đọc trạng thái hệ thống trực tiếp từ Registry (không phụ thuộc ngôn ngữ Windows). |

---

## 2. Tính năng nổi bật (v2.2.4)

### Cơ chế an toàn & Kiểm soát tiến trình
* **Cách ly có hoàn tác (Quarantine):** Khi bấm **Áp dụng**, ứng dụng chỉ di chuyển (`os.Rename`) tệp vào `<ổ>:\.Ketxu-Quarantine\<mã phiên>\` kèm nhật ký ghi trước (`manifest.jsonl`). Dung lượng chỉ bị xóa thật khi bạn chủ động bấm **Dọn vĩnh viễn**.
* **Khiên bảo vệ (Shield):** Kiểm duyệt mọi đường dẫn trước khi quét và trước khi di chuyển. Chặn tuyệt đối các thư mục cá nhân (`Desktop`, `Documents`, `Downloads`, `Pictures`, `Videos`, `Music`, `OneDrive`), dữ liệu cốt lõi trình duyệt (`Cookies`, `Login Data`, `Bookmarks`, `Extensions`, `IndexedDB`...), khóa bảo mật (`.ssh`, `.gnupg`, `.aws`), cơ sở dữ liệu (`.sqlite`, `.db`), tệp tài liệu `.md`, thư mục dự án và công cụ AI/IDE (`.vscode`, `.cursor`, `.claude`, `.gemini`, `JetBrains`...). Có sẵn lệnh `--selftest` để kiểm thử bộ lọc.
* **Nút Hủy có kiểm soát (Cooperative Cancel):**
  * *Di chuyển tệp:* Dừng sạch ở ranh giới giữa hai tệp, không cắt ngang tệp đang chuyển; luôn tự bật lại dịch vụ đã tạm dừng (như `wuauserv`).
  * *Nén LZX:* Dừng ngay tiến trình `compact.exe` và vẫn lưu lại danh sách thư mục đã chạy qua để hoàn tác được.
  * *DISM / Hệ thống:* Không ngắt cưỡng bức để tránh kẹt khóa hệ thống, chỉ chờ xong bước hiện tại rồi dừng.
* **Xử lý tệp bị khóa khi Dọn vĩnh viễn:** Tự động thử gỡ thuộc tính chỉ đọc; nếu tệp vẫn bị tiến trình nền khóa, ứng dụng gọi API Windows `MoveFileExW` (`MOVEFILE_DELAY_UNTIL_REBOOT`) để hẹn Windows xóa sạch ở lần khởi động lại kế tiếp và chuyển phiên sang trạng thái `Chờ xóa khi khởi động lại` (ẩn nút Khôi phục, tránh lệch trạng thái).

### Giao diện & Tiện ích mở rộng
* **Giao diện Fluent sáng/tối:** Panel trái dạng cây **TreeSize** (thụt lề, đường kẻ nhánh, thu gọn nhóm, hiện tổng dung lượng nhóm, checkbox bán chọn, chọn nhanh đa chế độ `An toàn` / `Cần cân nhắc` / `Hệ thống`). Panel phải cố định thanh tổng quan ổ đĩa và các nút thao tác, đồng bộ 2 chiều với panel trái.
* **Tab Phân tích ổ C (Chỉ đọc):** Quét nhanh Top thư mục và Top tệp lớn nhất (≥ 100 MB), hiển thị **biểu đồ thanh màu** (Xanh lá / Xanh dương / Cam / Đỏ theo mức chiếm dụng) kèm nút **Mở** trực tiếp trong Windows Explorer.
* **Tab Phiên đã dọn:**
  * Xem **Log chi tiết từng phiên** (bảng tổng hợp từng khối, thay đổi hệ thống, nhật ký hoạt động và danh sách tệp trong `manifest.jsonl` có ô tìm kiếm).
  * Thanh tiến trình trực tiếp khi **Dọn vĩnh viễn** (đếm tệp, phần trăm, dung lượng đã thu hồi).
  * Nhắc dọn tự động đối với các phiên cách ly cũ hơn 14 ngày.

---

## 3. Danh mục dọn dẹp & tối ưu

* **Hệ thống Windows:** Dump lỗi & báo cáo WER (> 72 giờ), Tệp tạm Temp (> 24 giờ), Temp tài khoản khác (mặc định tắt), Nhật ký CBS nén (> 48 giờ), Cache Windows Update, Cache Delivery Optimization (P2P Update), Cache ảnh thu nhỏ/biểu tượng Explorer.
* **Driver & Lập trình:** Bộ cài driver giải nén (NVIDIA/AMD), Cache công cụ lập trình (`go-build`, `pip`, `npm`, `uv`, `Yarn`, `Composer`, `Electron`, `node-gyp`, `NuGet`), Cache VS Code, Cache Gradle/Cargo (mặc định tắt), Cache RDP/INetCache, InstallerCache VMware mồ côi.
* **Game, Đồ họa & CAD:** Cache shader GPU (DirectX/NVIDIA/AMD/Intel), Cache Steam/Epic, **Cache AutoCAD** (`GraphicsCache`, `WebServicesCache`, `BrowserCache`) & **Adobe** (`Media Cache`, `Peak Files`).
* **Trình duyệt & Ứng dụng:** Cache thuần của Chrome, Edge, Brave, Cốc Cốc, Vivaldi, Chromium, Opera, Firefox; Cache ứng dụng chat (**Teams, Zalo, Telegram** — không đụng dữ liệu tin nhắn); Discord, Spotify (có cảnh báo nhạc offline), TikTok LIVE Studio, log WPS Office; Quét chữ ký cache Chromium/Electron và log lớn ngoài danh sách.
* **Tối ưu hệ thống (không chuyển tệp):** Chặn sinh dump GPU lớn (15–20 GB), Thu gọn `hiberfil.sys` (`reduced`, giữ Fast Startup, hoàn tác được), Tắt NTFS Reserved Storage (khóa nếu ổ trống < 80 GB), Nén LZX kho SDK (khóa nếu ổ trống < 5 GB), Dọn WinSxS bằng DISM (có cảnh báo đỏ), Phát hiện `Windows.old` và mở trình Disk Cleanup chuẩn của Windows.

---

## 4. Sử dụng
### Trực tiếp 
Giải nén ra và chạy thôi

### Dòng lệnh (CLI)
| Lệnh | Chức năng |
| :--- | :--- |
| `KetxuTools-DonDepOC.exe --scan` | Quét và in kế hoạch ra màn hình |
| `KetxuTools-DonDepOC.exe --auto` | Tự quét và áp dụng các khối mặc định (không giao diện) |
| `KetxuTools-DonDepOC.exe --auto --include-system` | Chạy `--auto` kèm các bước tối ưu hệ thống |
| `KetxuTools-DonDepOC.exe --list` | Liệt kê các phiên đã dọn |
| `KetxuTools-DonDepOC.exe --restore latest` | Khôi phục phiên gần nhất (hoặc truyền mã phiên cụ thể) |
| `KetxuTools-DonDepOC.exe --purge --days 14` | Dọn vĩnh viễn các phiên cũ hơn 14 ngày |
| `KetxuTools-DonDepOC.exe --selftest` | Kiểm thử bộ lọc Khiên bảo vệ |

*Dữ liệu nhật ký và cấu hình lưu tại `C:\ProgramData\Ketxu-DonDepOC\` (chỉ phân quyền cho Administrators/SYSTEM).*
