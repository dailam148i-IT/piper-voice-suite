# PiperVoice Suite

**PiperVoice Suite** là bộ công cụ giúp bạn **đọc văn bản tiếng Việt** và **nghe thuyết minh video YouTube bằng tiếng Việt** ngay trên máy tính, hoàn toàn miễn phí và chạy trực tiếp trên máy của bạn.

---

## Cài đặt nhanh trong 2 bước

### Bước 1: Cài ứng dụng trên máy tính

1. Vào trang **[Releases](../../releases)** ở cột bên phải (hoặc bấm trực tiếp vào chữ **Releases**).
2. Chọn bản mới nhất và tải bộ cài phù hợp với máy tính của bạn:
   - **Windows:** tải file có đuôi **`.exe`** (hoặc **`.msi`**) rồi mở lên để cài đặt như bình thường.
   - **Linux:** tải file **`.AppImage`** hoặc **`.deb`**.
3. **Lưu ý nhỏ khi cài lần đầu trên Windows:**
   - Nếu Windows hiện bảng màu xanh *"Windows protected your PC"*, bạn bấm **More info (Thông tin thêm)** → chọn **Run anyway (Vẫn chạy)** để tiếp tục cài đặt.
4. Sau khi cài xong, mở ứng dụng **PiperVoice** lên. Khi thấy biểu tượng màu cam xuất hiện ở góc dưới bên phải màn hình (cạnh đồng hồ) là ứng dụng đã sẵn sàng.

---

### Bước 2: Cài tiện ích cho trình duyệt (Chrome / Edge / Brave)

1. Tại cùng trang **[Releases](../../releases)**, tải thêm file **`piper-voice-extension.zip`**.
2. **Giải nén** file vừa tải ra một thư mục cố định trên máy (ví dụ `D:\PiperVoice-TienIch`) — **giữ nguyên thư mục này, không xóa sau khi cài**.
3. Mở trình duyệt Chrome, Edge hoặc Brave và gõ vào thanh địa chỉ:
   ```text
   chrome://extensions
   ```
4. Bật nút **Developer mode (Chế độ dành cho nhà phát triển)** ở góc trên bên phải màn hình.
5. Bấm **Load unpacked (Tải tiện ích đã giải nén)** → chọn đúng thư mục vừa giải nén ở bước 2.
6. Bấm vào biểu tượng mảnh ghép ở góc trên trình duyệt và **Ghim** **PiperVoice TTS** ra ngoài để tiện bật/tắt khi dùng.

---

## Hướng dẫn sử dụng

### 1. Nghe thuyết minh video YouTube

1. Mở sẵn ứng dụng **PiperVoice** trên máy tính.
2. Vào YouTube và mở một video có phụ đề (**CC**).
3. Bấm nút **PiperVoice** hiện ngay trên thanh điều khiển của video (hoặc bấm phím **`Alt + D`**) để bắt đầu nghe thuyết minh tiếng Việt.
4. Để tùy chỉnh giọng đọc và phụ đề, bấm biểu tượng thanh trượt ngay cạnh nút PiperVoice (hoặc bấm phím **`Alt + P`**):
   - **Tab Giọng đọc:**
     - Chọn giọng đọc và bấm biểu tượng cái loa để nghe thử.
     - Chọn kiểu giọng (*Trong & chắc*, *Rất sạch*, hoặc *Mặc định*).
     - Kéo thanh trượt để chỉnh **tốc độ đọc**, **tự tăng tốc khi gặp câu dài**, **âm lượng giọng đọc** và **âm lượng tiếng gốc của video** (có nút **Tắt gốc (0%)** nếu chỉ muốn nghe tiếng Việt).
     - Bật **Tự tạm dừng video khi chưa nạp kịp câu tiếp** nếu mạng chậm hoặc video quá nhanh.
   - **Tab Phụ đề:**
     - Chỉnh **Bù lệch thời gian** nếu thấy tiếng đọc đi trước hoặc sau hình ảnh.
     - Đổi **cỡ chữ** (Nhỏ / Vừa / Lớn / Rất lớn), **màu chữ**, **độ đậm nền**, hoặc bấm giữ chuột trực tiếp vào dòng phụ đề trên video để **kéo lên xuống** tới vị trí bạn thích.
     - Bật/tắt **Song ngữ** (hiện cả tiếng Việt lẫn tiếng gốc) và **Tự ẩn phụ đề gốc YouTube**.
     - Có thể bấm **Nhập .SRT / .VTT** để dùng file phụ đề có sẵn trên máy, hoặc bấm **.SRT** để lưu bản dịch tiếng Việt về máy.

#### Phím tắt nhanh khi xem YouTube
| Phím tắt | Tác dụng |
| :--- | :--- |
| **`Alt + D`** | Bật hoặc tắt thuyết minh |
| **`Alt + S`** | Ẩn hoặc hiện khung phụ đề |
| **`Alt + B`** | Bật hoặc tắt phụ đề song ngữ |
| **`Alt + P`** | Mở hoặc đóng bảng cài đặt |

---

### 2. Đọc đoạn chữ bất kỳ trên trang web

1. Trên bất kỳ trang web hoặc bài báo nào, dùng chuột **bôi đen** đoạn chữ bạn muốn nghe.
2. Bấm **chuột phải** vào đoạn vừa chọn → bấm **Đọc bằng PiperVoice**.
3. Thanh phát nhỏ sẽ tự hiện lên để bạn nghe và tạm dừng bất cứ lúc nào.

---

### 3. Dùng trực tiếp trên ứng dụng máy tính

Nhấp vào biểu tượng **PiperVoice** ở góc dưới bên phải màn hình để mở cửa sổ chính gồm 3 mục:

- **Đọc TTS cơ bản:**
  - Dán hoặc gõ văn bản tiếng Việt rồi bấm **Đọc ngay** (hoặc nhấn **`Ctrl + Enter`**).
  - Chỉnh tốc độ, độ trong của giọng đọc và bấm **Tải WAV** nếu muốn lưu file âm thanh về máy.
- **Từ điển Anh → Việt:**
  - Ứng dụng đã có sẵn hơn 2.900 từ tiếng Anh thông dụng và chuyên ngành để đọc tự nhiên theo tiếng Việt.
  - Nếu gặp từ nào đọc chưa vừa ý, bạn có thể nhập **Từ gốc**, **Cách đọc tiếng Việt** theo ý mình rồi bấm **Lưu** — thay đổi sẽ có tác dụng ngay cho cả lúc xem YouTube.
- **Hệ thống & Cấu hình:**
  - Bật **Tự khởi động ẩn dưới khay hệ thống khi mở máy** nếu muốn dùng hằng ngày mà không cần mở lại thủ công.
  - Có nút **Mở thư mục models/** để bạn chép thêm giọng đọc mới nếu có.

**Mẹo nhỏ:** Khi bấm nút **X** để đóng cửa sổ ứng dụng, PiperVoice không tắt hẳn mà chỉ thu gọn xuống góc dưới bên phải màn hình để tiện ích trên trình duyệt vẫn đọc được bình thường. Muốn mở lại hoặc thoát hẳn, bạn chỉ cần **chuột phải** vào biểu tượng ở góc màn hình.

---

## Xử lý nhanh các tình huống thường gặp

- **Tiện ích báo *"Chưa kết nối được app Desktop PiperVoice"*:** Hãy kiểm tra xem ứng dụng **PiperVoice** trên máy tính đã được mở lên chưa, sau đó bấm **Thử kết nối lại**.
- **Video YouTube bấm PiperVoice nhưng không thấy đọc:** Kiểm tra video đó có nút phụ đề (**CC**) hay không. Nếu video không có sẵn phụ đề, bạn có thể tải file phụ đề từ bên ngoài vào qua nút **Nhập .SRT / .VTT** ở tab **Phụ đề**.
- **Windows hiện cảnh báo khi mở file cài đặt lần đầu:** Bấm **More info** → **Run anyway**.
- **Một từ tiếng Anh đọc bị lệch hoặc chưa đúng ý:** Vào mục **Từ điển Anh → Việt** trên ứng dụng máy tính, thêm từ đó kèm cách đọc tiếng Việt bạn muốn rồi bấm **Lưu**.
