# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push

Sau khi push PX01, PX02, PX03:

```text
head -> [PX03] -> [PX02] -> [PX01] -> None
```

Mã `pop()` cũ chỉ đọc và trả `head.value`, không đổi `head`, nên sau lần pop đầu `head` vẫn trỏ tới nút PX03. Vì vậy lần pop tiếp theo cũng trả PX03; `_size` cũng không được giảm.

## 2. Sửa pop; thứ tự các dòng

Sau khi kiểm tra chồng không rỗng:

1. Đọc `value = self.head.value`.
2. Chuyển đỉnh `self.head = self.head.next`.
3. Giảm `self._size -= 1`.
4. Trả `value`.

Phải đọc giá trị trước khi chuyển `head`: nếu chuyển trước, ta sẽ đọc nút kế tiếp và trả sai phiếu; nếu chồng chỉ có một phiếu thì `head` thành `None` và không thể đọc `value`.

## 3. Nút PX03 cũ sau khi sửa

Sau lần pop, `head` trỏ tới PX02. Nút PX03 không còn được tham chiếu từ chồng; khi không còn tham chiếu nào khác, Python sẽ thu hồi nút đó.

## 4. peek trả None

Đặc tả yêu cầu `peek()` trên chồng rỗng báo `IndexError("ngăn xếp rỗng")`. Nếu trả `None`, màn hình có thể hiện `Phiếu tiếp theo: None`; nhân viên thấy mã phiếu không hợp lệ thay vì nhận thông báo chồng đã rỗng.

## 5. Big-O; vì sao cần _size

| Thao tác | Big-O |
|---|---|
| push | O(1) |
| pop | O(1) |
| peek | O(1) |
| size | O(1) |

Không có `_size`, muốn đếm số nút phải duyệt cả chuỗi, mất O(n). `_size` được cập nhật mỗi lần push/pop nên `size()` trả kết quả trong O(1).

`ArrayStack` dùng list và đặt đỉnh ở cuối: push O(1) trung bình, pop O(1), peek O(1), size O(1). Cả hai cách dùng O(n) bộ nhớ cho n phiếu; chuỗi nút cần thêm một nút và liên kết `next` cho mỗi phiếu, còn list cần vùng chứa tham chiếu và có thể còn dung lượng dự phòng.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng có PX01; gọi pop() | Trả PX01, chồng rỗng, size() bằng 0 | Đúng |
| Chồng rỗng; gọi pop() | IndexError: ngăn xếp rỗng | Đúng |
| Push PX01, pop() hết, rồi push PX02 và pop() | Pop lần lượt trả PX01, PX02; chồng cuối rỗng | Đúng |
| Chồng có PX01, PX02; gọi peek() hai lần | Cả hai lần trả PX02; size() vẫn bằng 2 | Đúng |