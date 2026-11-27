# Changelog

Mọi thay đổi đáng chú ý của **PiperVoice Suite** đều được ghi nhận tại đây theo chuẩn [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/) và tuân thủ [Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-11-27

### Added
- Mở rộng từ điển Anh→Việt lên **2,953 thuật ngữ** (bổ sung mạnh các thuật ngữ IT/AI mới nhất, Học thuật & Khoa học chuyên ngành, Kinh tế/Tài chính và Tiếng Anh thông dụng).
- Tăng tốc bộ chuẩn hóa văn bản và bổ sung bảo vệ từ đồng âm tiếng Việt cho các từ ngắn dễ trùng âm tiết.
- Tăng cường bảo vệ tài nguyên đóng gói và tối ưu bản dựng phát hành cho Desktop & Extension.

## [1.0.0] - 2026-11-27

Bản phát hành đầu tiên trọn bộ **PiperVoice Desktop Tray Server** và **Chrome Extension MV3** thuyết minh YouTube & đọc văn bản chọn lọc.

### Added
- **Desktop Server:**
  - Pipeline TTS chạy nội bộ trên CPU (`Low-RAM` ~48–50 MiB khi nghỉ, tự giải phóng model theo thời gian chờ, hoặc chế độ `Max-Speed`).
  - Tích hợp sẵn giọng nam **Thanh Bình** và bộ từ điển Anh→Việt `1,118` thuật ngữ công nghệ.
  - Chuẩn hóa văn bản 1 pass: hỗ trợ số tới `999 tỷ`, số phân tách hàng nghìn (`10,000`, `1.500.000`), thập phân dài (`3.14159`, `1.2345%`), viết tắt công nghệ phân biệt hoa/thường (`AI`, `ChatGPT`, `API`, `MCP`, …), bảo vệ từ đồng âm tiếng Việt (`ai`, `la`, `do`, `co`), IP/semver/số điện thoại (`192.168.1.1`, `1.2.3`, `0987654321`).
  - Giao diện quản lý Desktop + System Tray, hỗ trợ khởi động cùng Windows và chỉnh sửa/xuất-nhập từ điển trực tiếp.
- **Chrome Extension MV3:**
  - Đồng bộ phát thuyết minh thời gian thực với YouTube — bám sát Pause/Play/Seek/Waiting/Quảng cáo/Fullscreen/chuyển video.
  - Bộ tách câu phân cấp 3 tầng theo mốc thời gian từ, cắt câu theo dấu `. ? ! …` + khoảng lặng `>= 700ms`, tách mệnh đề theo dấu `, ; —` và liên từ tiếng Việt, gộp trọn câu trước khi dịch.
  - Cache bền 2 tầng trong trình duyệt (audio LRU tối đa 150 MB và phụ đề tối đa 80 video / 14 ngày) giúp tải lại trang giữ nguyên bản dịch ngay lập tức.
  - Đọc đoạn chữ bôi đen trên mọi trang web qua menu chuột phải (**Đọc bằng PiperVoice**) và HUD điều chỉnh tốc độ, âm lượng, prebuffer, lookahead, phụ đề song ngữ.
- **Đóng gói & Phát hành:**
  - Phát hành tự động `piper-voice-extension.zip` và bộ cài đặt Desktop cho Windows (`NSIS`/`MSI`) và Linux (`x86_64`).
