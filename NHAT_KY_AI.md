# NHẬT KÝ DÙNG AI – MINI PROJECT VOLTGO STATION

## 1. Các cuộc trò chuyện với AI (Phần 2)

| STT | Công cụ | Link chia sẻ | Dùng cho mục nào |
|---|---|---|---|
| 1 | Gemini | *https://share.gemini.google/yCbEgGvN2P77* | FR-05 đến FR-11 (`tram_sac.py`, `tien_sac.py`, `do_hieu_nang.py`, `main.py`, `ai_thong_ke.py`) |

## 2. Giữ – sửa – loại bỏ (ai_thong_ke.py)

| Hàm | Quyết định (giữ / sửa / loại bỏ) | Dữ liệu thử chứng minh | Lý do |
|---|---|---|---|
| ai_tong_kwh | *(Gửi `ai_thong_ke.py` để điền chính xác)* | | |
| ai_bo_phien_xong | *(Gửi `ai_thong_ke.py` để điền chính xác)* | | |
| ai_dem_luot | *(Gửi `ai_thong_ke.py` để điền chính xác)* | | |

## 3. Mã AI viết cho bạn ở Phần 2: một chỗ AI viết sai hoặc chưa đủ và cách bạn phát hiện

* **Mục áp dụng:** `TramSac.xe_den` (`tram_sac.py` – FR-05) và `main.py` chức năng 9 (`FR-10`).
* **Vấn đề kiểm chứng:** Ở phiên bản gợi ý ban đầu cho hàm kiểm tra số nguyên đầu vào (`pin_text` và `kwh`), nếu chỉ dùng `int(text)` thì Python sẽ chấp nhận cả giá trị boolean (`True` ép kiểu thành `1`, `False` thành `0`) hoặc các chuỗi số có ký tự khoảng trắng/định dạng lạ, đồng thời dễ nhầm lẫn giữa thông báo lỗi biển số và thông báo lỗi phần trăm pin nếu không tách riêng khối `try/except`.
* **Dữ liệu thử kiểm chứng:**
  * `tram.xe_den("51K-123.45", True)` và `tram.xe_den("51K-123.45", "15.5")` $\rightarrow$ kiểm tra bắt buộc ném `ValueError("Pin phải là số nguyên từ 0 đến 100")`.
  * `tram.xe_den("51K-123.45", "10")` sau đó gọi lại `tram.xe_den("51k-123.45", "80")` $\rightarrow$ kiểm tra chuẩn hóa biển số trước khi đối chiếu trùng lặp ở cả hai hàng chờ, đảm bảo ném `ValueError("Xe đã có trong hàng chờ")`.
  * Chạy kịch bản menu chức năng 9 với các giá trị biên `0`, `201`, `-5`, `"abc"` $\rightarrow$ xác nhận chương trình không dừng đột ngột và in đúng thông báo `Lỗi: Số kWh phải là số nguyên từ 1 đến 200`.