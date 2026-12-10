# Phân tích lỗi hàng chờ đóng gói ở kho Tiki (`PackingQueue`)

## 1. Trạng thái chuỗi nút sau ba lần `enqueue` của mã hiện tại và nguyên nhân mất đơn `TK102`
* **Chuỗi nút sau ba lần `enqueue("TK101")`, `enqueue("TK102")`, `enqueue("TK103")`:**
  ```text
  head / tail ──▶ [ "TK101" | next ] ──▶ [ "TK103" | None ]
  
  (Nút mồ côi):   [ "TK102" | None ]  (không còn bất kỳ biến nào trỏ tới)
  ```
* **Vị trí các con trỏ:**
  * `head` trỏ tới nút `"TK101"`.
  * `tail` vẫn trỏ tới nút `"TK101"` vì nhánh `else` của `enqueue` không cập nhật `self.tail = node`.
* **Vì sao `TK102` bị mất:** Ở lần thêm `"TK102"`, `self.tail.next` (tức `TK101.next`) trỏ tới `"TK102"`, nhưng `self.tail` không di chuyển sang `"TK102"`. Đến lần thêm `"TK103"`, lệnh `self.tail.next = node` tiếp tục ghi đè lên `TK101.next` để trỏ thẳng tới `"TK103"`, làm đứt liên kết tới `"TK102"`. Danh sách chỉ còn 2 nút (`TK101 -> TK103`) trong khi `_size` là `3`, khiến lần `dequeue()` thứ ba gặp `head is None` và báo `"hàng đợi rỗng"`.

## 2. Cách sửa `enqueue()` và lỗi của `peek()`
* **Sửa `enqueue(self, order)`:** Cập nhật `self.tail = node` ở cuối hàm (áp dụng cho cả trường hợp hàng rỗng và hàng đã có phần tử):
  ```python
  def enqueue(self, order):
      node = Node(order)
      if self.tail is None:
          self.head = node
      else:
          self.tail.next = node
      self.tail = node
      self._size += 1
  ```
* **Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn:** Trong mã gốc, `peek()` viết `return self.tail.value` (xem cuối hàng — đơn mới nhất vừa vào) thay vì đầu hàng (`self.head.value`). Trước khi sửa `enqueue`, `tail` bị kẹt ở `TK101` nên vô tình trùng với `head`; khi `tail` đã cập nhật đúng ra cuối hàng thì `peek()` trả nhầm đơn ở đuôi.
* **Sửa `peek(self)`:** Đổi `self.tail.value` thành `self.head.value`:
  ```python
  def peek(self):
      if self.head is None:
          raise IndexError("hàng đợi rỗng")
      return self.head.value
  ```

## 3. Chạy tay kịch bản "hàng rỗng rồi thêm 2 đơn" (khi chưa sửa `dequeue`)
* **Sau lần `dequeue()` lấy `TK103` (phần tử cuối cùng):**
  * `self.head` chuyển sang `self.head.next`, tức là `None`.
  * `self.tail` **vẫn trỏ tới nút `"TK103"` cũ** do `dequeue()` không đặt lại `self.tail = None`.
* **Khi gọi `enqueue("TK104")` tiếp theo:**
  * Vì `self.tail` khác `None` (vẫn là nút `"TK103"`), hàm chạy vào nhánh `else` và gắn nút `"TK104"` vào sau nút `"TK103"` cũ (`TK103.next = TK104`), đồng thời `self.head` vẫn giữ nguyên là `None`.
  * Kết quả: `head` bị đứt lìa khỏi chuỗi mới (`head is None`), nên không thể `dequeue()` hay `peek()` được `"TK104"` và `"TK105"`.

## 4. Cách sửa `dequeue()` và vai trò điều kiện `tail is None`
* **Sửa `dequeue(self)`:** Kiểm tra nếu sau khi dời `self.head` mà `self.head is None` (vừa lấy nút cuối cùng), phải đưa `self.tail = None`:
  ```python
  def dequeue(self):
      if self.head is None:
          raise IndexError("hàng đợi rỗng")
      value = self.head.value
      self.head = self.head.next
      if self.head is None:
          self.tail = None
      self._size -= 1
      return value
  ```
* **Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng:** Trong cấu trúc hàng đợi chuẩn (invariant), hàng rỗng khi và chỉ khi cả `head` và `tail` đều là `None`. Kiểm tra `self.tail is None` giúp xác định trực tiếp trường hợp chưa có nút đuôi để gắn `self.tail.next`, tránh lỗi `AttributeError: 'NoneType' object has no attribute 'next'` khi hàng rỗng.

## 5. Độ phức tạp thuật toán (Big-O) và vai trò của con trỏ `tail`
* **Big-O của bốn thao tác:**
  * `enqueue(order)`: $O(1)$ — Gắn trực tiếp nút mới sau `self.tail` và cập nhật `self.tail`.
  * `dequeue()`: $O(1)$ — Lấy giá trị ở `self.head` và dời `self.head` sang nút kế tiếp.
  * `peek()`: $O(1)$ — Đọc trực tiếp `self.head.value`.
  * `size()`: $O(1)$ — Trả về thuộc tính đếm `self._size`.
* **Nếu không có con trỏ `tail`:** Mỗi lần `enqueue(order)` phải duyệt từ `head` đến nút cuối cùng có `next is None` để nối nút mới, làm độ phức tạp tăng từ $O(1)$ lên $O(n)$.

## 6. Bốn bộ dữ liệu kiểm thử (Test Cases)

| STT | Kịch bản kiểm thử | Thao tác thực hiện | Kết quả mong đợi |
| :--- | :--- | :--- | :--- |
| 1 | Hàng 1 đơn | `enqueue("TK01")` -> `peek()` -> `dequeue()` -> `size()` | `peek()` trả `"TK01"`, `dequeue()` trả `"TK01"`, `size()` là `0`, `head is None` và `tail is None`. |
| 2 | Lấy hết rồi thêm lại | `enqueue("A")` -> `dequeue()` -> `enqueue("B")` -> `peek()` -> `dequeue()` | `peek()` trả `"B"`, `dequeue()` trả `"B"`, `size()` cuối cùng là `0`. |
| 3 | `peek()` khi rỗng | Khởi tạo `PackingQueue()` rỗng -> gọi `peek()` | Ném ngoại lệ `IndexError` với thông báo `"hàng đợi rỗng"`. |
| 4 | Thêm xen kẽ lấy | `enqueue("A")`, `enqueue("B")` -> `dequeue()` -> `enqueue("C")` -> `dequeue()` -> `dequeue()` | Các lần `dequeue()` lần lượt trả `"A"`, `"B"`, `"C"` (đúng thứ tự FIFO), `size()` về `0`. |

## 7. Vì sao test kiểm tra `q.tail is None` ngay sau khi lấy hết
* Khi vừa `dequeue()` phần tử cuối cùng, giá trị trả về của lần `dequeue()` đó vẫn đúng là phần tử cuối cùng nên lỗi chưa bộc lộ ngay tại bước lấy ra.
* Tuy nhiên, trạng thái nội bộ của cấu trúc dữ liệu đã bị sai lệch (`head` là `None` nhưng `tail` vẫn trỏ tới nút cũ — *dangling pointer*). Việc kiểm tra `q.tail is None` giúp phát hiện sớm lỗi rò rỉ tham chiếu này ngay tại thời điểm hàng vừa rỗng, trước khi một thao tác `enqueue()` tiếp theo làm hỏng toàn bộ hàng đợi.