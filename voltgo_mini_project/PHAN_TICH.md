# PHÂN TÍCH VÀ THIẾT KẾ – MINI PROJECT VOLTGO STATION

- **Họ tên:** Nguyễn Đức Phong
- **Lớp:** CNTT04
- **Link repository:**
- **Máy đo (CPU, hệ điều hành) và phiên bản Python:** MacBook Pro M2, macOS, Python 3.14.5

## 1. Lựa chọn cấu trúc dữ liệu

| Chức năng | Cấu trúc đã chọn | Thao tác chính và Big-O | Lý do chọn | Phương án đã loại và vì sao |
|---|---|---|---|---|
| Hàng xe chờ (FR-01, FR-05) |LinkedQueue |Thêm, lấy xe O(1) |Giữ đúng thứ tự xe đến trước được gọi trước |List vì xóa đầu danh sách O(n) |
| Gọi xe luân phiên ưu tiên/thường (FR-06) |Hai LinkedQueue và biến đếm |Gọi xe O(1) |Dễ quản lý hai hàng và số xe ưu tiên liên tiếp |Một hàng chung vì khó phân biệt mức ưu tiên |
| Xe rời hàng chờ (FR-07) |LinkedQueue |Tìm và xóa O(n) |Có thể xóa xe ở bất kỳ vị trí nào |List vì không tận dụng được cấu trúc hàng đợi |
| Lịch sạc có Hoàn tác, Làm lại (FR-03) |List và hai LinkedStack |Thêm/xóa lịch O(n), push/pop O(1) |Lưu lịch và lịch sử thao tác riêng |Một stack vì không quản lý được cả hoàn tác và làm lại |
| Danh sách 5 xe vừa gọi (FR-06) |deque |Thêm xe O(1) |Giới hạn tối đa 5 xe gần nhất |List vì phải tự xóa phần tử cũ |
| Tính tiền theo bậc (FR-08) |Đệ quy |O(n) theo số bậc giá |Tính lần lượt từng bậc, đúng yêu cầu bài |Vòng lặp vì đề yêu cầu đệ quy |

## 2. Độ phức tạp các phương thức

| Phương thức | Big-O (xấu nhất) | Lý do (một câu) |
|---|---|---|
| LinkedQueue.enqueue |O(1) |Thêm node vào cuối hàng đợi |
| LinkedQueue.dequeue |O(1) |Lấy node đầu hàng đợi |
| LinkedQueue.roi_hang |O(n) |Có thể phải duyệt toàn bộ hàng để tìm xe |
| LichSac.huy_lich |O(n) |Phải tìm xe trong danh sách lịch trước khi xóa |
| LichSac.hoan_tac (thao tác huỷ) |O(n) |Phải chèn lại lịch vào đúng vị trí trong list |
| TramSac.xe_den |O(n) |Phải kiểm tra xe đã tồn tại trong hai hàng chưa |
| TramSac.goi_xe |O(1) |Chỉ lấy xe ở đầu một trong hai hàng |

## 3. Số đo hiệu năng (chức năng 10 trên máy của bạn)

```text
n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms)
20000 | 35.9 | 3.0 | 0.8
40000 | 116.8 | 4.6 | 1.2
80000 | 463.2 | 9.4 | 2.5

```

Nhận xét: khi n gấp đôi, thời gian mỗi cột tăng khoảng mấy lần? Vì sao? Kết luận nên dùng cách nào cho VoltGo.

Khi n tăng gấp đôi, thời gian của list tăng nhanh đặc biệt từ 40.000 lên 80.000 phần tử tăng gần 4 lần, LinkedQueue và deque chỉ tăng khoảng 2 lần, vì list phải dịch chuyển các phần tử sau mỗi lần xóa đầu, còn LinkedQueue và deque chỉ cần lấy phần tử đầu, nên dùng LinkedQueue cho hàng chờ của VoltGo thay vì list

## 4. Phân tích mã do AI sinh (ai_thong_ke.py)

| Hàm | Đúng/Sai với yêu cầu | Big-O | Giải thích |
|---|---|---|---|
| ai_tong_kwh |Đúng |O(n) |Duyệt danh sách một lần để tính tổng kWh |
| ai_bo_phien_xong |Sai |O(n^2) |Xóa phần tử khi đang duyệt nên có thể bỏ sót phiên sạc |
| ai_dem_luot |Đúng |O(n^2) |Đếm đúng và giữ thứ tự nhưng phải duyệt, đếm lại nhiều lần |
