# PiperVoice Suite

<p align="center">
  <strong>Trạm đọc giọng Việt Piper ONNX siêu nhẹ trên CPU &amp; Extension thuyết minh YouTube thời gian thực</strong>
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/badge/version-v1.0.1-orange?style=flat-square" />
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20Linux%20x64-lightgrey?style=flat-square" />
  <img alt="Mode" src="https://img.shields.io/badge/privacy-100%25%20Offline%20TTS-22c55e?style=flat-square" />
</p>

**PiperVoice Suite** biến văn bản và phụ đề video nước ngoài thành giọng đọc tiếng Việt tự nhiên ngay trên máy tính của bạn (**100% offline trên CPU**, không gửi dữ liệu văn bản ra máy chủ bên ngoài). Bộ công cụ gồm 2 phần phối hợp trực tiếp qua cổng cục bộ `127.0.0.1:8012`:

1. **PiperVoice Desktop:** Ứng dụng chạy ngầm dưới khay hệ thống (System Tray), tích hợp sẵn giọng nam **Thanh Bình**, bộ chuẩn hóa số/từ điển chuyên ngành và giao diện tinh chỉnh.
2. **PiperVoice Chrome Extension:** Tự động bắt phụ đề YouTube, tách/gộp câu theo ngữ điệu tự nhiên, dịch tiếng Việt, phát thuyết minh đồng bộ với video và đọc đoạn chữ bôi đen trên mọi trang web.

> Repository này dành cho **người dùng cuối** để tải bản cài đặt tại mục **[Releases](../../releases)** và theo dõi cập nhật.

---

## Điểm nổi bật

- **Siêu nhẹ RAM & Tự xả bộ nhớ:**
  - Chế độ **Low-RAM** chỉ dùng khoảng **~48–50 MiB** khi nghỉ, tự động giải phóng model khỏi RAM sau thời gian không sử dụng (mặc định `180` giây).
  - Đóng cửa sổ Desktop bằng dấu **X** sẽ thu gọn xuống khay hệ thống (~15–30 MiB RAM nền) mà Extension vẫn hoạt động bình thường. Có thể chuyển sang **Max-Speed** bất cứ lúc nào.
- **Bộ từ điển 2,953 thuật ngữ Anh → Việt & đọc số thông minh:**
  - Phủ rộng **IT / AI mới nhất**, **Học thuật & Khoa học**, **Kinh tế / Tài chính / Crypto** và **Tiếng Anh giao tiếp công việc**, đồng thời phân biệt hoa/thường chính xác để không làm sai các từ tiếng Việt đồng âm (`ai`, `la`, `do`, `co`...).
  - Đọc số tự nhiên tới **999 tỷ**, xử lý đúng số phân tách hàng nghìn (`10,000`, `1.500.000`), số thập phân (`3.14159`, `12.5%`), và giữ nguyên địa chỉ IP (`192.168.1.1`), số phiên bản (`1.2.3`), số điện thoại (`0987654321`).
- **Thuyết minh YouTube bám sát nhịp video:**
  - Tách câu phụ đề 3 tầng theo ngữ điệu và khoảng lặng, tự động giảm âm nền video gốc khi có người nói, tự dừng/tiếp tục theo thao tác Pause / Seek / Quảng cáo / chuyển video.
  - Lưu cache bền ngay trên trình duyệt để khi **F5 tải lại trang**, bản dịch và audio phát lại ngay lập tức.

---

## Yêu cầu hệ thống

- **Hệ điều hành:** Windows 10 / 11 (64-bit) hoặc Linux (`x86_64`, khuyến nghị Ubuntu 24.04+). *(macOS tạm thời chưa có bản dựng sẵn.)*
- **Trình duyệt:** Google Chrome, Microsoft Edge, Brave hoặc trình duyệt nhân Chromium hỗ trợ Manifest V3.
- **Bộ nhớ trống:** Tối thiểu **~500 MB RAM** trống khi tổng hợp giọng nói (ở chế độ Low-RAM thực tế chỉ chiếm ~50–150 MB lúc hoạt động).

---

## Hướng dẫn cài đặt từng bước

### Phần 1: Cài đặt ứng dụng Desktop

1. Truy cập trang **[Releases](../../releases)** của repository và tải bộ cài phù hợp ở bản phát hành mới nhất:
   - **Windows:** `PiperVoice_x.y.z_x64-setup.exe` (hoặc file `.msi`).
   - **Linux:** file `.AppImage` hoặc `.deb`.
2. **Lưu ý khi cài lần đầu trên Windows (SmartScreen):**
   - Vì phần mềm miễn phí hiện chưa mua chứng chỉ ký số thương mại, Windows Defender SmartScreen có thể hiện bảng xanh *"Windows protected your PC"*.
   - Bấm **More info (Thông tin thêm)** → chọn **Run anyway (Vẫn chạy)** để tiến hành cài đặt.
3. Mở **PiperVoice** sau khi cài xong:
   - Biểu tượng ứng dụng sẽ xuất hiện ở **khay hệ thống (System Tray)** góc dưới bên phải màn hình và server cục bộ sẽ chạy tại `http://127.0.0.1:8012`.

### Phần 2: Cài đặt Chrome Extension

1. Tại cùng trang **[Releases](../../releases)**, tải file **`piper-voice-extension.zip`**.
2. Giải nén file `.zip` vào một **thư mục cố định** trên máy (ví dụ `D:\Apps\PiperVoice-Extension`) — **không xóa thư mục này sau khi cài**.
3. Mở Chrome / Edge / Brave và truy cập địa chỉ: `chrome://extensions`
4. Bật công tắc **Developer mode (Chế độ dành cho nhà phát triển)** ở góc trên bên phải.
5. Bấm **Load unpacked (Tải tiện ích đã giải nén)** → chọn thư mục vừa giải nén ở bước 2.
6. Bấm biểu tượng mảnh ghép trên thanh công cụ trình duyệt và **Ghim (Pin)** **PiperVoice TTS** để tiện theo dõi trạng thái kết nối.

---

## Hướng dẫn sử dụng

### 1. Thuyết minh video trên YouTube

1. Đảm bảo ứng dụng **PiperVoice Desktop** đang chạy (thấy biểu tượng ở khay hệ thống).
2. Mở một video YouTube có phụ đề (**CC**).
3. Bấm nút **PiperVoice** trên thanh điều khiển trình phát YouTube (hoặc nhấn phím tắt **`Alt + D`**) để bật thuyết minh.
4. Nhấn **`Alt + P`** (hoặc bấm biểu tượng thanh trượt cạnh nút PiperVoice) để mở bảng cài đặt nhanh gồm 3 tab:

#### Tab Giọng đọc
- **Ngôn ngữ đọc & Model Piper:** Chọn model giọng đọc đang có và bấm biểu tượng loa để nghe thử nhanh.
- **Preset độ sạch giọng:**
  - *Trong & chắc (0.42 / 0.58)* — khuyên dùng cho đa số video.
  - *Rất sạch (0.35 / 0.50)* — giọng gọn, ít tạp âm hơn.
  - *Mặc định Piper (0.667 / 0.80)* — tự nhiên theo tham số gốc.
- **Tốc độ giọng gốc (Piper):** Điều chỉnh tốc độ đọc cơ bản (`0.70x` – `1.30x`, mặc định `0.90x`).
- **Tự tăng tốc câu dài:** Tự đẩy tốc độ lên tối đa (`1.00x` – `1.60x`) khi gặp câu phụ đề dài để không bị trễ nhịp video.
- **Âm lượng thuyết minh / Âm lượng nền video gốc:** Kéo để cân bằng tiếng Việt và tiếng gốc, hoặc bấm **Tắt gốc (0%)** để tắt hẳn giọng nói gốc của video.
- **Nạp trước khi phát / Chạy trước khi đọc:** Điều chỉnh số câu đệm trước (`Prebuffer` mặc định `3 câu`, `Lookahead` mặc định `6 câu`).
- **Tùy chọn thêm:** Bật/tắt **Lọc hậu kỳ DSP (-1 dBFS + giảm xì)** và **Tự tạm dừng video khi chưa nạp kịp câu tiếp**.

#### Tab Phụ đề
- **Bù lệch thời gian:** Kéo trượt (`-2.0s` đến `+2.0s`) hoặc bấm **Về 0** nếu phụ đề đi trước/sau hình ảnh.
- **Giao diện phụ đề:** Chọn cỡ chữ (**Nhỏ / Vừa / Lớn / Rất lớn**), màu chữ (**Trắng / Vàng / Xanh nhạt**), độ đậm nền (`0%` – `100%`), vị trí dọc trên video (hoặc **kéo chuột trực tiếp** vào khung phụ đề trên video để di chuyển lên xuống).
- **Chế độ hiển thị:** Bật/tắt **Hiện phụ đề**, **Song ngữ**, và **Tự ẩn phụ đề gốc YouTube**.
- **Nhập / Xuất phụ đề ngoài:** Hỗ trợ bấm **Nhập .SRT / .VTT** (hoặc dán trực tiếp nội dung `.SRT`), và nút **.SRT** để xuất file phụ đề tiếng Việt đã dịch về máy.

#### Phím tắt nhanh trên YouTube
| Phím tắt | Chức năng |
| :--- | :--- |
| **`Alt + D`** | Bật / tắt thuyết minh trên video |
| **`Alt + S`** | Ẩn / hiện khung phụ đề PiperVoice |
| **`Alt + B`** | Bật / tắt hiển thị phụ đề song ngữ |
| **`Alt + P`** | Đóng / mở bảng cài đặt HUD |

---

### 2. Đọc văn bản bôi đen trên mọi trang web

1. Mở bất kỳ trang web, bài báo hoặc tài liệu nào trên trình duyệt.
2. **Bôi đen** đoạn văn bản muốn nghe.
3. **Chuột phải** → chọn **Đọc bằng PiperVoice**.
4. Một thanh phát nhỏ sẽ xuất hiện ở góc màn hình để nghe và điều khiển phát/dừng.

*(Bạn cũng có thể bấm vào icon **PiperVoice TTS** trên thanh công cụ Chrome để kiểm tra trạng thái kết nối, RAM/RTF hiện tại hoặc đổi địa chỉ cổng nếu không dùng cổng mặc định `8012`.)*

---

### 3. Sử dụng ứng dụng PiperVoice Desktop

Nhấp vào biểu tượng **PiperVoice** ở khay hệ thống để mở cửa sổ quản lý gồm 3 tab:

- **Đọc TTS cơ bản:**
  - Nhập hoặc dán văn bản cần đọc, nhấn **Đọc ngay** (hoặc **`Ctrl + Enter`**).
  - Tinh chỉnh `length_scale`, `noise_scale`, `noise_w`, chọn Preset, xem văn bản sau chuẩn hóa & chuỗi IPA, tải file âm thanh **`.wav`** về máy hoặc nghe lại trong danh sách **Clip nghe so sánh nhanh**.
- **Từ điển Anh → Việt:**
  - Tìm kiếm theo từ hoặc nhóm chuyên ngành, nghe thử cách phát âm, thêm/sửa/xóa cách đọc cho từ riêng của bạn.
  - Hỗ trợ **Xuất JSON** và **Nhập JSON** để sao lưu hoặc chia sẻ bộ từ điển. Mọi thay đổi được áp dụng ngay cho cả Chrome Extension.
- **Hệ thống & Cấu hình:**
  - Bật/tắt **Chế độ Low-RAM**, **Tự khởi động ẩn dưới khay hệ thống khi mở máy**, đặt thời gian **Tự xả RAM sau khi rảnh** (giây, `0` = tắt) và **Cổng HTTP** (khởi động lại app để áp dụng cổng mới).
  - Bấm **Mở thư mục models/** nếu bạn muốn cài thêm model giọng Piper khác (chỉ cần chép cặp file `.onnx` và `.onnx.json` vào thư mục này rồi bấm **Làm mới**).

**Mẹo dùng khay hệ thống:**
- Bấm nút **X** ở góc cửa sổ để ẩn app xuống khay hệ thống (giải phóng giao diện, RAM nền chỉ còn ~15–30 MiB).
- **Chuột phải** vào biểu tượng khay để chọn nhanh: *Mở PiperVoice*, *Xả RAM ngay*, *Chuyển Low-RAM / Max-Speed*, *Mở thư mục models/*, hoặc *Thoát hẳn*.

---

## Xử lý sự cố thường gặp (FAQ)

- **Extension báo *"Chưa kết nối được app Desktop PiperVoice"*:**
  - Kiểm tra biểu tượng **PiperVoice** có đang chạy ở khay hệ thống không.
  - Nếu bạn đã đổi cổng HTTP trong tab *Hệ thống & Cấu hình*, hãy mở popup Extension trên thanh công cụ trình duyệt và cập nhật lại địa chỉ `http://127.0.0.1:<cổng>` rồi bấm **Lưu**.
- **Video YouTube không phát thuyết minh khi bấm PiperVoice:**
  - Kiểm tra video có phụ đề (**CC**) hay không (nếu video hoàn toàn không có phụ đề, bạn có thể nhập file `.SRT` / `.VTT` trong tab *Phụ đề*).
  - Thử tải lại trang (`F5`) sau khi đã bật app Desktop.
- **Windows báo cảnh báo SmartScreen khi mở file cài đặt:**
  - Chọn **More info** → **Run anyway**.
- **Một từ tiếng Anh chuyên ngành đọc chưa đúng ý:**
  - Mở app Desktop → tab **Từ điển Anh → Việt** → nhập từ gốc và cách đọc tiếng Việt theo ngữ âm bạn muốn rồi bấm **Lưu**.

---

## Giấy phép

Phát hành dạng phần mềm miễn phí đóng mã nguồn — xem chi tiết tại [LICENSE](LICENSE).
