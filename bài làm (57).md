
# Bước 1: 4 lỗi bản wireframe cũ

1.  Thanh tiêu đề Order Tracking, thiếu Quay lại: Vi phạm Heuristic #3 (thiếu lối thoát quay về) và không dùng tiếng Việt thực tế.
    
2.  Tiến trình hiện chữ tĩnh Processing...: Vi phạm Heuristic #1 (không rõ 4 chặng, bước hiện tại và thời gian dự kiến giao).
    
3.  Nút Hủy đơnluôn bật và đặt sát `Liên hệ hỗ trợ khi quán đang nấu:Vi phạm Heuristic #5 và quy tắc hủy đơn (từ chặng 2 không tự hủy được, dễ bấm nhầm).
    
4.  Màu cam đậm/đỏ lòe loẹt, tên giả Lorem Ipsum, nút gọi/nhắn32 x 32dp: Vi phạm quy chuẩn Low-fi (đen - trắng - xám, tiếng Việt thực tế) và vùng chạm tối thiểu 48×4848 \times 4848×48 dp (Android) / 44×4444 \times 4444×44 pt (iOS).
    

# Bước 2: Dựng Wireframe Low-Fi chuẩn trên FigJam

-   Chỉ dùng đen - trắng - xám, khung ảnh [IMG], tiếng Việt thực tế, bố cục lưới/khoảng cách bội số của 8 (theo [Hệ thống Lưới (Grid System) & Phân cấp thị giác https://lms-student.rikkei.edu.vn/api/reading-html?src=https%3A%2F%2Frikkeiedu-storage.s3.ap-southeast-2.amazonaws.com%2Freading-html%2F1795061022864_4d825f63-568c-4c19-bf0d-5f1d75c94b8b%2Freading.html.
    
-   Thanh trên: Nút ← Quay lại (≥48×48 dp\ge 48 \times 48\text{ dp}≥48×48 dp) + tiêu đề Theo dõi đơn hàng.
    
-   Tiến trình: 4 chặng (Chờ quán xác nhận → Quán đang chuẩn bị món → Tài xế đang đến quán → Đang giao hàng) và nhãn Quán đang chuẩn bị món (Còn 18 phút).
    
-   Tài xế: Tên tiếng Việt thực tế + nút Gọi điện,  Nhắn tin kích thước ≥48×48 dpge 48 times 48\text{ dp}≥48×48 dp.
    
-   Đáy màn hình: Nút Hủy đơn bị khóa/làm mờ kèm nhãn Quán đang nấu, không thể tự hủy, đặt tách biệt hoàn toàn với nút Liên hệ hỗ trợ.
    

# Bước 3: Phân biệt UI và UX

-   Thuộc phạm vi UX — vì khóa nút hủy khi quán đã nấu và tách xa nút hỗ trợ nhằm ngăn thao tác nhầm lẫn, tôn trọng quy tắc nghiệp vụ và dẫn người dùng tới đúng kênh xử lý.
