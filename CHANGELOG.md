## LineCraft v1.2.11

### Cải thiện thanh công cụ đáy
- **Thanh công cụ đáy luôn giữ 1 hàng trên mọi tỉ lệ màn hình:** Tự động co giãn kích thước nút và khoảng cách mượt mà khi chiều ngang cửa sổ thu hẹp (như màn hình vuông / 4:3) cho đến ngưỡng vừa tay (`29px`), sau đó giữ nguyên kích thước nút và gom phần còn lại vào nút **⋯** thay vì xuống hàng hay thu nhỏ quá mức.

## LineCraft v1.2.10

### Sửa lỗi chạy trên máy tính mới
- **Sửa lỗi thiếu `WebView2Loader.dll` khi mở ở máy khác:** Đóng gói sẵn `WebView2Loader.dll` vào cả bộ cài đặt **`LineCraft_v1.2.10_Setup.exe`** lẫn bản chạy độc lập **`LineCraft.exe`**, đồng thời bộ cài tự động kiểm tra và cài đặt **Microsoft Edge WebView2 Runtime** nếu máy đích chưa có sẵn.

## LineCraft v1.2.9

### Sửa lỗi & Tinh gọn giao diện PDF
- **Sửa lỗi bấm Xóa không xóa được trên PDF:** Sửa triệt để thao tác bấm nút **Xóa** (hoặc phím `Delete` / `Backspace`) khi chọn nét vẽ, hình, chữ hoặc băng che trên tài liệu PDF.
- **Thu gọn khoảng cách các trang PDF & bỏ khung/mũi tên thừa:** Các trang PDF xếp khít nhau gọn gàng (14px), loại bỏ khung viền, bóng đổ đậm, dòng nhãn dưới mỗi trang và bỏ hai nút mũi tên thừa trong danh sách trang thu nhỏ PDF.
- **Dễ dàng tắt & xóa công cụ Giảng bài (`Chạm mở`, `① ② ③`, `Cắt đề`):** Bổ sung nút **×** xóa trực tiếp trên từng băng **Chạm mở**, hỗ trợ xóa bằng cục Tẩy hoặc chuột phải, thêm thanh **Tắt (Esc) / Xóa hết** nổi trên màn hình và mục xóa nhanh trong trình đơn Giảng bài.
- **Thanh công cụ PDF đơn sắc, gọn nhẹ:** Chuyển toàn bộ nút trên thanh PDF sang biểu tượng nét mảnh đơn sắc đồng bộ và gom các nút phụ vào nút **⋯** để thanh PDF thoáng, dễ nhìn hơn.

## LineCraft v1.2.8

### Cải thiện giao diện
- **Thanh công cụ luôn gọn 1 hàng trên mọi kích thước màn hình:** Tự động gom nhãn chữ thành biểu tượng gọn và ẩn các nút phụ vào nút **⋯ (Công cụ khác)** trên cả thanh trên cùng, thanh công cụ đáy và thanh PDF thay vì rớt dòng hay che mất trang viết.
- **Biểu tượng rõ nét cho Máy tính, Toán·Lý·Hóa & Giảng bài:** Bổ sung biểu tượng trực quan cho từng nút để vẫn nhận biết dễ dàng khi thu gọn cửa sổ.

## LineCraft v1.2.7

### Nâng cấp lớn cho Toán · Lý · Hóa, Giảng bài & Học tập
- **Máy tính khoa học 12 chế độ (`Ctrl+M`)**: Mô phỏng đầy đủ Tính toán phân số/căn thức chính xác (`S⇔D`), Tích phân/Đạo hàm/Tổng, Giải nghiệm `CALC` / `SOLVE` / `FACT`, Số phức, Hệ cơ số (`DEC/HEX/BIN/OCT`), Ma trận, Vectơ, Thống kê & Hồi quy, Bảng giá trị, Phương trình & Hệ phương trình (tới 4 ẩn / bậc 4), Bất phương trình, Tỉ lệ thức, Phân phối xác suất, Hình học tọa độ `Oxyz`, hằng số vật lý–hóa học và đổi đơn vị, hỗ trợ phóng to chiếu TV và chèn thẳng kết quả lên trang.
- **Xưởng Toán · Lý · Hóa**: Dựng tự động **Bảng biến thiên**, **Cân bằng phương trình Hóa học & Khối lượng mol**, **Chèn Bảng & Danh sách tích chọn**, cùng **Mô phỏng chuyển động trọng lực & va chạm** ngay trên hình vẽ trang nháp.
- **Compa & Thước Eke ảo + 54 hình mẫu chuyên ngành**: Kéo Compa quay vẽ cung tròn chuẩn theo bán kính `cm`; Thước Eke `45° / 30°-60°` bám mép khi kẻ; bổ sung 18 mẫu mạch điện Vật lý, dụng cụ Hóa học và đồ thị Giải tích.
- **Công cụ Giảng bài trên TV & Ôn tập**: Cắt vùng đề từ PDF thả sang Note (bấm để nhảy về đúng trang PDF gốc), Ghim đề bài cố định khi cuộn trang, Đánh số bước `① ② ③…`, Băng che đáp án ôn bài, Tua lại nét vẽ từng bước, Thẻ lật ôn tập tự động, Bảng nháp nổi, Mở 2 trang ghi chú song song, Bộ 4 bút lưu nhanh & Làm mượt nét tay, PDF nền dịu mắt, Đổi thứ tự trang PDF, Gắn nhãn môn học, Ghim ghi chú, Lịch sử phiên bản & Thùng rác khôi phục.

## LineCraft v1.2.6

### Sửa lỗi & Cải thiện
- **Chỉnh cỡ chữ trực tiếp trên thanh chọn (`#selection-bar`) & thanh gõ chữ**: Bổ sung nút **A− / nhập số / A+** để tăng giảm cỡ chữ ngay cả khi đang chọn khung chữ hoặc đang gõ văn bản.
- **Sửa lỗi thanh công cụ chọn bị khuất mép phải**: Tự động đo kích thước thực tế và căn gọn thanh `#selection-bar` / `#text-format-bar` trong khung hình, hiển thị đầy đủ nút **Nhân bản** và **Xóa** ở mọi kích thước cửa sổ.

## LineCraft v1.2.5

### Tính năng mới
- **Chế độ Chỉ xem PDF (100%) / Chia đôi PDF + Note**: Nút chuyển nhanh ngay trên thanh công cụ PDF giúp phóng toàn bộ khung đọc & chú thích PDF khi không cần khung giấy bên cạnh.
- **Vẽ đồ thị hàm số `y = f(x)`**: Nhập biểu thức toán học (`sin(x)`, `x^2 - 2`, `sqrt(x)`, ...) để vẽ hệ trục và đường cong lên trang ghi chú.
- **Ghi âm đồng bộ nét viết (Audio Notes)**: Ghi âm bài giảng song song lúc viết tay và tua phát lại làm nổi bật đúng nét chữ được viết tại thời điểm đó.
- **Chế độ Trình chiếu (`F11`)**: Ẩn toàn bộ thanh công cụ, giữ lại điều khiển gọn với bút Laser, bút vẽ và chuyển trang.
- **Bút cảm ứng thông minh & Chống tì tay (Palm Rejection)**: Tự động tẩy khi dùng đầu tẩy/nút hông bút Stylus và lọc chạm nhầm lòng bàn tay khi viết.
- **Tìm kiếm PDF (`Ctrl+F`), Đánh dấu trang (`★`), Chèn trang trắng / Xóa trang PDF**.
- **Sơ đồ tư duy (Mindmap)** với nhánh nối cong tự động đi theo khi kéo thả nút.
- **Công thức Toán & Máy tính nhanh**, **Khóa mật khẩu ghi chú**, **Nhãn dán STEM** & **3 mẫu giấy mới** (Thời khóa biểu, Từ vựng 2 cột, Giấy kỹ thuật 5x5).

## LineCraft v1.2.4

### Nâng cấp mới
- **Thông báo cập nhật thông minh**: Chỉ tự động hiện hộp thoại cập nhật **1 lần** cho mỗi phiên bản mới; khi người dùng đóng hộp thoại, nút giọt nước giữ lại **chấm xanh thông báo** để nhắc nhẹ và tự động ẩn khi đã nâng cấp lên bản mới nhất.
- **Trình cài đặt Wizard `LineCraft_v1.2.4_Setup.exe`**: Giao diện cài đặt chuyên nghiệp, sắc nét theo DPI Windows, thanh tiến trình mượt và tự khởi chạy sau nâng cấp.

## LineCraft v1.2.2
- Thiết kế lại trình cài đặt Wizard chuyên nghiệp hỗ trợ nâng cấp im lặng tại chỗ.
