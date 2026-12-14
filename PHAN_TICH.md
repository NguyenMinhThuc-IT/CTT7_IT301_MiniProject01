# PHÂN TÍCH VÀ THIẾT KẾ – MINI PROJECT VOLTGO STATION

- **Họ tên:** Nguyễn Minh Thức
- **Lớp:** CTT7
- **Link repository:** https://github.com/NguyenMinhThuc-IT/CTT7_IT301_MiniProject01
- **Máy đo (CPU, hệ điều hành) và phiên bản Python:** *(Điền cấu hình máy thực tế của bạn, ví dụ: Intel Core i5-1240P, Ubuntu 24.04 / Windows 11, Python 3.12.x)*

## 1. Lựa chọn cấu trúc dữ liệu

| Chức năng | Cấu trúc đã chọn | Thao tác chính và Big-O | Lý do chọn | Phương án đã loại và vì sao |
|---|---|---|---|---|
| Hàng xe chờ (FR-01, FR-05) | `LinkedQueue` (Danh sách liên kết đơn có `head` và `tail`) | `enqueue`: $O(1)$<br>`dequeue`: $O(1)$<br>Kiểm tra trùng: $O(n)$ | Đảm bảo nguyên tắc vào trước ra trước (FIFO) và thêm/xóa hai đầu trong $O(1)$ đúng ràng buộc tự cài đặt bằng Node. | `list` của Python vì thao tác lấy đầu `pop(0)` tốn $O(n)$ do phải dịch chuyển toàn bộ phần tử phía sau. |
| Gọi xe luân phiên ưu tiên/thường (FR-06) | Hai `LinkedQueue` (`hang_uu_tien`, `hang_thuong`) kết hợp biến đếm `_lien_tiep` | `goi_xe`: $O(1)$<br>`so_xe_cho`: $O(1)$ | Tách riêng hai luồng ưu tiên giúp lấy xe từng nhóm trong $O(1)$ và tránh tình trạng xe thường bị bỏ đói vô hạn. | Một hàng đợi chung rồi duyệt tìm xe ưu tiên mỗi lần gọi vì tốn $O(n)$ cho mỗi thao tác gọi xe; cũng loại `heapq` vì đề yêu cầu tự cài Node và xử lý luân phiên 3:1. |
| Xe rời hàng chờ (FR-07) | `LinkedQueue` (hỗ trợ `roi_hang` bằng hai con trỏ `prev`, `current`) | `roi_hang`: $O(n)$ | Cho phép xóa trực tiếp node ở đầu, giữa hoặc cuối hàng và cập nhật lại `head`/`tail` mà không cần tạo lại cả hàng đợi. | `LinkedStack` hoặc hàng đợi chỉ có `dequeue` vì xe rời hàng có thể đứng ở bất kỳ vị trí nào chứ không chỉ ở đầu hàng. |
| Lịch sạc có Hoàn tác, Làm lại (FR-03) | `list` (`ds_lich`) kết hợp hai `LinkedStack` (`_lich_su`, `_lam_lai`) | `dat_lich`: $O(n)$<br>`huy_lich`: $O(n)$<br>`hoan_tac`: $O(1)$ (đặt) / $O(n)$ (hủy)<br>`lam_lai`: $O(1)$ (đặt) / $O(n)$ (hủy) | Ngăn xếp (LIFO) phản ánh đúng thứ tự thao tác gần nhất; lưu kèm `vi_tri` khi hủy giúp khôi phục chính xác thứ tự lượt sạc. | Lưu bản sao (snapshot) toàn bộ `ds_lich` sau mỗi thao tác vì tốn bộ nhớ $O(k \cdot n)$ và thời gian sao chép $O(n)$ mỗi lần thao tác. |
| Danh sách 5 xe vừa gọi (FR-06) | `collections.deque(maxlen=5)` | `append`: $O(1)$<br>Duyệt hiển thị: $O(1)$ (tối đa 5 phần tử) | Tự động đẩy phần tử cũ nhất ra ngoài khi vượt quá 5 xe trong $O(1)$ mà không cần kiểm tra độ dài thủ công. | `list` thông thường vì khi quá 5 phần tử phải gọi `pop(0)` tốn $O(n)$ và phải tự viết logic cắt giới hạn. |
| Tính tiền theo bậc (FR-08) | Danh sách tuple `BANG_GIA` kết hợp đệ quy tuyến tính | `tien_sac`: $O(k)$ với $k$ là số bậc giá ($k = 3 \Rightarrow O(1)$) | Chia nhỏ bài toán theo từng bậc giá từ trên xuống dưới, xử lý tự nhiên mọi bảng giá có số bậc bất kỳ theo đúng ràng buộc đệ quy. | Vòng lặp `for`/`while` và các hàm `sum`, `map`, `reduce` vì bị cấm trực tiếp bởi yêu cầu kỹ thuật của FR-08. |

## 2. Độ phức tạp các phương thức

| Phương thức | Big-O (xấu nhất) | Lý do (một câu) |
|---|---|---|
| LinkedQueue.enqueue | $O(1)$ | Chỉ tạo một `Node` mới và gắn trực tiếp vào con trỏ `tail` hiện tại mà không cần duyệt danh sách. |
| LinkedQueue.dequeue | $O(1)$ | Chỉ lấy giá trị tại `head` và dời con trỏ `head` sang `head.next` với số phép gán hằng số. |
| LinkedQueue.roi_hang | $O(n)$ | Trong trường hợp xấu nhất (xe nằm cuối hàng hoặc không tồn tại), con trỏ phải duyệt qua toàn bộ $n$ node. |
| LichSac.huy_lich | $O(n)$ | Cần duyệt danh sách `ds_lich` để tìm vị trí (`index`) và dồn các phần tử phía sau khi gọi `pop(vi_tri)`. |
| LichSac.hoan_tac (thao tác huỷ) | $O(n)$ | Phải gọi `ds_lich.insert(vi_tri, bien_so)` để chèn lại biển số vào đúng vị trí cũ, làm dịch chuyển tối đa $n$ phần tử phía sau. |
| TramSac.xe_den | $O(n)$ | Phải duyệt qua toàn bộ phần tử trong cả hai hàng đợi (`to_list()`) để kiểm tra biển số xe đã tồn tại trong hàng chờ hay chưa. |
| TramSac.goi_xe | $O(1)$ | Chỉ kiểm tra điều kiện rỗng/biến đếm, gọi một lần `dequeue()` trên `LinkedQueue` và `append()` vào `deque` đều mất thời gian hằng số. |

## 3. Số đo hiệu năng (chức năng 10 trên máy của bạn)

```text
(Chạy main.py -> chọn chức năng 10, sau đó copy nguyên bảng kết quả từ Terminal dán đè vào đây)