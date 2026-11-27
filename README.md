# PiperVoice Suite

<p align="center">
  <strong>Trạm đọc Piper ONNX tiếng Việt siêu nhẹ &amp; Extension thuyết minh YouTube thời gian thực</strong>
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/badge/version-v1.0.0-orange?style=flat-square" />
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey?style=flat-square" />
</p>

**PiperVoice Suite** là bộ công cụ Text-to-Speech (TTS) tiếng Việt chạy **100% offline trên CPU**, gồm hai phần phối hợp chặt chẽ:
1. **Desktop Tray Server:** Ứng dụng Desktop chạy ngầm ở System Tray, tích hợp giọng đọc **Thanh Bình**, từ điển kỹ thuật Anh → Việt và server cục bộ tại `127.0.0.1:8012`.
2. **Chrome Extension (MV3):** Tự động bắt phụ đề YouTube, gộp/tách câu theo ngữ điệu tự nhiên, dịch tiếng Việt, đồng bộ phát song song với video và đọc đoạn chữ bôi đen trên mọi trang web.

> Lưu ý: Repository này chỉ lưu trữ bản phát hành (Releases) và ghi chú thay đổi cho người dùng cuối.

---

## Điểm nổi bật

- **Siêu nhẹ RAM & Auto-Unload:** Chế độ **Low-RAM** chỉ tiêu tốn ~48–50 MiB Working Set khi nghỉ và tự động giải phóng model khỏi RAM sau thời gian không sử dụng (mặc định `180s`). Chuyển nhanh sang **Max-Speed** ngay từ khay hệ thống.
- **Chuẩn hóa văn bản thông minh 1 pass:**
  - Bộ từ điển hơn **1,118 thuật ngữ công nghệ Anh → Việt** (`ChatGPT` → `chát, gi pi ti`, `API`, `MCP`, `GPU`, `SDK`...), phân biệt hoa/thường chính xác để bảo vệ từ đồng âm tiếng Việt (`ai`, `la`, `do`, `co`...).
  - Đọc số tới **999 tỷ**, hỗ trợ số phân tách hàng nghìn (`10,000`, `1.500.000`), số thập phân dài (`3.14159`, `1.2345%`), đồng thời **giữ nguyên** địa chỉ IP (`192.168.1.1`), phiên bản phần mềm (`1.2.3`) và số điện thoại (`0987654321`).
- **Tách câu phụ đề 3 tầng chuẩn ngữ điệu:**
  - Bỏ ranh giới dòng ngắt quãng của YouTube, bám sát mốc thời gian từng từ.
  - Cắt theo dấu kết câu (`. ? ! …`, loại trừ viết tắt `Mr.`, `v.v.`, `3.14`, `1.2.3`) và khoảng lặng âm thanh (`>= 700ms`); tách câu dài ưu tiên dấu `, ; —` và liên từ tiếng Việt (`nhưng`, `bởi vì`, `tuy nhiên`, `cho nên`...).
- **Đồng bộ chặt với YouTube & Cache bền cục bộ:**
  - Tự động nạp đệm, giảm âm nền video mượt mà, dừng/tiếp tục tức thì theo thao tác Pause / Seek / Quảng cáo / Fullscreen / chuyển video.
  - Lưu bền cả audio (LRU 150 MB) lẫn phụ đề đã dịch (80 video / 14 ngày) để tải lại trang giữ nguyên bản dịch ngay lập tức.

---

## Cài đặt nhanh

### Bước 1: Cài ứng dụng Desktop
1. Truy cập trang **[Releases](../../releases)** của repository.
2. Tải bản cài đặt phù hợp hệ điều hành:
   - **Windows:** `PiperVoice_x.y.z_x64-setup.exe` (hoặc `.msi`)
   - **Linux:** `.AppImage` hoặc `.deb`
   - **macOS:** tạm thời chưa có bản dựng sẵn
3. Mở **PiperVoice** — biểu tượng sẽ xuất hiện ở System Tray và lắng nghe tại `http://127.0.0.1:8012`.

### Bước 2: Cài Chrome Extension
1. Tải `piper-voice-extension.zip` từ **[Releases](../../releases)** và giải nén vào một thư mục cố định.
2. Mở Chrome/Edge/Brave → truy cập `chrome://extensions`.
3. Bật **Developer mode (Chế độ dành cho nhà phát triển)** ở góc trên bên phải.
4. Bấm **Load unpacked (Tải tiện ích đã giải nén)** và trỏ tới thư mục vừa giải nén.
5. Mở một video YouTube có phụ đề (CC) hoặc bôi đen bất kỳ đoạn chữ nào trên web → chuột phải → **Đọc bằng PiperVoice**.

---

## Giấy phép

Phát hành dạng phần mềm miễn phí đóng mã nguồn — xem chi tiết tại [LICENSE](LICENSE).
