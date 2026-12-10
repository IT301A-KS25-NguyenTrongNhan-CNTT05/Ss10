# Phân tích lỗi chồng phiếu xuất kho Tiki (`SlipStack`)

## 1. Trạng thái chuỗi nút và nguyên nhân lỗi của `pop()`
* **Chuỗi nút sau ba lần `push("PX01")`, `push("PX02")`, `push("PX03")`:**
  ```text
  head ──▶ [ "PX03" | next ] ──▶ [ "PX02" | next ] ──▶ [ "PX01" | None ]
  ```
* **Sau lần `pop()` đầu tiên của mã hiện tại:** `head` vẫn trỏ tới nút `"PX03"` (và `_size` vẫn bằng `3`) do hàm `pop()` chỉ đọc giá trị `self.head.value` mà quên cập nhật con trỏ `self.head` sang nút kế tiếp.
* **Vì sao lần `pop()` tiếp theo vẫn ra `"PX03"`:** Vì đỉnh ngăn xếp (`self.head`) không thay đổi, mọi lần gọi `pop()` hay `peek()` sau đó đều truy cập lại đúng nút `"PX03"` ban đầu.

## 2. Cách sửa `pop()` và tầm quan trọng của thứ tự lệnh
* **Các dòng cần thêm (theo đúng thứ tự) sau dòng `value = self.head.value`:**
  ```python
  self.head = self.head.next
  self._size -= 1
  ```
* **Nếu đổi thứ tự "đọc giá trị" và "chuyển `head`":**
  * Nếu chuyển `self.head = self.head.next` trước rồi mới đọc `self.head.value`, hàm sẽ trả về giá trị của nút thứ hai (hoặc văng lỗi `AttributeError: 'NoneType' object has no attribute 'value'` nếu ngăn xếp chỉ có 1 phần tử).
  * Hai dòng `self.head = self.head.next` và `self._size -= 1` có thể đổi chỗ cho nhau sau khi đã lưu `value`, nhưng bắt buộc phải nằm sau bước đọc `value = self.head.value`.

## 3. Số phận của nút `"PX03"` sau khi sửa `pop()`
* Sau khi `self.head` chuyển sang trỏ tới nút `"PX02"`, nút `"PX03"` cũ không còn biến hay thuộc tính `next` nào tham chiếu tới nữa (reference count = 0).
* Bộ thu gom rác của Python (Garbage Collector / Reference Counting) sẽ tự động giải phóng vùng nhớ của nút này.

## 4. Lỗi của `peek()` khi trả về `None`
* **Sai đặc tả:** Theo yêu cầu, `peek()` trên ngăn xếp rỗng phải ném ngoại lệ `IndexError("ngăn xếp rỗng")` giống `pop()`. Trả về `None` làm mất tính nhất quán và không phân biệt được giữa "ngăn xếp rỗng" với "phiếu có giá trị `None`".
* **Tình huống gây lỗi ở màn hình quầy:** Giao diện quầy hiển thị chuỗi ghép nối mã phiếu trên cùng, ví dụ: `"Đang xử lý phiếu: " + slips.peek()` sẽ làm sập chương trình với lỗi `TypeError: can only concatenate str (not "NoneType") to str` (hoặc in ra màn hình `"Phiếu trên cùng: None"` khiến nhân viên tưởng có phiếu tên là `None`).

## 5. Độ phức tạp thuật toán (Big-O) và vai trò của `_size`
* **Big-O của các thao tác:**
  * `push(slip)`: $O(1)$ — Chỉ tạo nút mới và gán lại con trỏ `head`.
  * `pop()`: $O(1)$ — Chỉ đọc giá trị ở `head` và dời `head` sang `head.next`.
  * `peek()`: $O(1)$ — Truy cập trực tiếp `head.value`.
  * `size()`: $O(1)$ — Trả về trực tiếp biến đếm `self._size`.
* **Vì sao cần `_size`:** Nếu không duy trì thuộc tính `_size`, mỗi lần màn hình quầy cập nhật số phiếu còn lại sẽ phải duyệt qua toàn bộ danh sách liên kết từ `head` đến `None`, làm độ phức tạp tăng lên $O(n)$.

## 6. Bốn bộ dữ liệu kiểm thử (Test Cases)

| STT | Kịch bản kiểm thử | Thao tác thực hiện | Kết quả mong đợi |
| :--- | :--- | :--- | :--- |
| 1 | Chồng 1 phiếu | `push("PX01")` -> `peek()` -> `pop()` -> `is_empty()` | `peek()` trả `"PX01"`, `pop()` trả `"PX01"`, `is_empty()` là `True`, `size()` là `0`. |
| 2 | `pop()` trên chồng rỗng | Khởi tạo `SlipStack()` rỗng -> gọi `pop()` | Ném ngoại lệ `IndexError` với thông báo `"ngăn xếp rỗng"`. |
| 3 | `push()` sau khi `pop()` hết | `push("A")` -> `pop()` -> `push("B")` -> `peek()` -> `size()` | `peek()` trả `"B"`, `size()` là `1`, `is_empty()` là `False`. |
| 4 | `peek()` hai lần liên tiếp | `push("A")`, `push("B")` -> `peek()` -> `peek()` -> `size()` | Cả hai lần `peek()` đều trả `"B"`, `size()` vẫn giữ nguyên là `2`. |

## 7. So sánh `SlipStack` (Danh sách liên kết) và `ArrayStack` (`list` Python, đỉnh ở cuối)

| Tiêu chí | `SlipStack` (Danh sách liên kết đơn) | `ArrayStack` (Mảng động / `list` Python) |
| :--- | :--- | :--- |
| **`push` / `pop`** | $O(1)$ worst-case (luôn ổn định, không bao giờ phải cấp phát lại toàn bộ mảng). | $O(1)$ amortized (trung bình), nhưng thỉnh thoảng tốn $O(n)$ khi mảng đầy và phải resize/copy sang vùng nhớ mới. |
| **`peek` / `size`** | $O(1)$ | $O(1)$ |
| **Bộ nhớ thêm (Overhead)** | Tốn thêm bộ nhớ cho từng đối tượng `Node` và con trỏ `next` trên mỗi phần tử ($O(n)$ con trỏ phụ). | Không tốn con trỏ `next` cho từng phần tử, nhưng có thể dư thừa ô nhớ trống đã cấp phát trước (over-allocation) ở cuối mảng. |