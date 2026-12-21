# NHẬT KÝ DÙNG AI – MINI PROJECT VOLTGO STATION

## 1. Các cuộc trò chuyện với AI (Phần 2)

| STT | Công cụ | Link chia sẻ | Dùng cho mục nào |
|---|---|---|---|
| 1 |ChatGPT | |Những mục được phép sử dụng AI |

## 2. Giữ – sửa – loại bỏ (ai_thong_ke.py)

| Hàm | Quyết định (giữ / sửa / loại bỏ) | Dữ liệu thử chứng minh | Lý do |
|---|---|---|---|
| ai_tong_kwh |Giữ |[10, 20, 30] -> 60 |Tính tổng đúng, duyệt danh sách một lần |
| ai_bo_phien_xong |Sửa |2 phiên xong liên tiếp -> hàm có thể bỏ sót một phiên |Xóa phần tử khi đang duyệt và làm thay đổi danh sách gốc |
| ai_dem_luot |Giữ |["A", "B", "A"] -> [("A", 2), ("B", 1)] |Đếm đúng và giữ thứ tự xuất hiện nhưng chạy O(n²) |

## 3. Mã AI viết cho bạn ở Phần 2: một chỗ AI viết sai hoặc chưa đủ và cách bạn phát hiện

- AI gợi ý dùng tram.uu_tien và tram.thuong trong main.py nhưng tên thuộc tính trong tram_sac.py thực tế là hang_uu_tien và hang_thuong, khi kiểm tra chức năng xem hàng chờ em phát hiện hai tên không khớp và sửa lại cho đúng