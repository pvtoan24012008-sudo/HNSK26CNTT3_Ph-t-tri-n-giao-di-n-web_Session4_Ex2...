Bài P3 – Tuần phim hoạt hình



1\. Bảng so sánh

|Bản|Dự đoán số vùng|Vùng đo được|Trình kiểm W3C: lỗi, cảnh báo|Hình ở 390 px so với bản B|
|-|-|-|-|-|
|A|0, vì toàn div|Không có landmark; div.site-header không có Role|0 lỗi, 0 cảnh báo|Giao diện gần như giống bản B, nội dung hiển thị vừa màn hình|
|B|5||0 lỗi, 0 cảnh báo|Bản gốc để so sánh|
|C|3|header -> banner<br />nav -> navigation<br />main -> main|0 lỗi, 0 cảnh báo|Giao diện gần như giống bản B, nội dung hiển thị vừa màn hình|





2\. Giải thích



Ý 3. Vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ?



Vì vị trí lồng các thẻ HTML làm ảnh hưởng đến cây trợ năng. Ở bản B thẻ aside và footer nằm ngoài article main, nên có thể tạo landmark complementary. Còn bản C, aside nằm trong article còn footer nằm bên trong main, nên không tạo landmark contentinfo được. Vì vậy, bản C mất hai vùng complementary và contentinfo so với bản B



Vì W3C chủ yếu kiểm tra tính hợp lệ của mã HTML. Công cụ này không đánh giá đầy đủ. Vì vậy, cần kiểm tra thêm cây trợ năng trên Chrome và giao diện ở chiều rộng 390 px.

Ý 4. Chọn bản giữ lại và sửa bản C

Bản chọn giữ lại: B

Vì B có cấu trúc vùng rõ ràng hơn và cho trình đọc màn hình đủ 5 vùng để nhảy nhanh, giúp người dùng trình đọc màn hình nhận biết các khu vực như điều hướng, nội dung chính, nội dung bổ sung và chân trang.



Hướng sửa bản C:

Di chuyển thẻ aside ra ngoài thẻ article và đặt cùng cấp với main

Di chuyển thẻ footer ra ngoài thẻ main

Giữ nguyên nội dung

Kiểm tra lại bằng Chrome Accessibility, W3C Validator và chế độ màn hình 390 px

