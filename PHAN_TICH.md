
# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Khi gỡ bài ZM003 ra khỏi danh sách, hàm mới chỉ nối lại liên kết (`prev.next = target.next`) mà **quên giảm `size`**. Ngay sau đó `add_first` lại tăng `size` thêm 1, nên `size` chạy từ 4 thành 5 dù danh sách vẫn chỉ có 4 node. Thiếu dòng:

```python
playlist.size -= 1
```

(đặt ngay sau khi gỡ node, trước khi gọi `add_first`).

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Lần gọi thứ hai là ZM004 — lúc này ZM004 đang là **node cuối** (`tail`). Khi gỡ nó, `tail` vẫn trỏ tới node ZM004 vừa bị tách ra (node không còn nằm trong danh sách), vì code không cập nhật `tail`. Cần thêm trước khi gỡ:

```python
if playlist.tail is target:
    playlist.tail = prev
```

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Sau lần gọi thứ hai, ZM004 đã được đưa lên **đầu** danh sách. Lần gọi thứ ba với ZM004: hàm không kiểm tra trường hợp "bài đã ở đầu", vòng lặp chỉ tìm `prev.next` nên không thấy (vì ZM004 nằm ở `head`), rồi code vẫn chạy xuống `add_first(code)` và chèn thêm một ZM004 nữa → danh sách có hai bài ZM004. Cần kiểm tra ngay đầu hàm:

```python
if playlist.head.value == code:
    return True
```

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

Với ZM999, vòng lặp duyệt hết danh sách mà không tìm thấy, nhưng sau vòng lặp code vẫn vô điều kiện gọi `add_first(code)` và `return True`. Vì vậy ZM999 bị thêm vào đầu dù không có trong danh sách, và hàm báo thành công sai. Sau vòng lặp phải `return False` (không thêm gì).

## 5. Vì sao ZM005 không xuất hiện?

Do lỗi ở mục 2, `tail` vẫn trỏ tới node ZM004 cũ đã bị gỡ khỏi danh sách. Khi gọi `add_last("ZM005")`, code làm `self.tail.next = node`, tức nối ZM005 vào **sau node rời rạc** đó — node này không còn đi tới được từ `head`. Vì thế ZM005 tuy được tạo và `tail` trỏ tới nó, nhưng `to_text()` duyệt từ `head` nên không bao giờ thấy ZM005.

## 6. Vì sao danh sách rỗng báo AttributeError?

Với danh sách rỗng, `playlist.head` là `None`, nên `prev = playlist.head` cũng là `None`. Vòng lặp kiểm tra `prev.next` lập tức truy cập `.next` trên `None` → `AttributeError: 'NoneType' object has no attribute 'next'`. Cần kiểm tra rỗng ngay đầu hàm và trả `False`:

```python
if playlist.head is None:
    return False
```

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp      | Việc cần làm | Trả về |
| ------------------ | --------------- | -------- |
| Danh sách rỗng   | Kiểm tra `head is None`, không làm gì | `False` |
| Bài đã ở đầu | Kiểm tra `head.value == code`, giữ nguyên danh sách | `True` |
| Bài ở giữa      | Gỡ node (`prev.next = target.next`), `size -= 1`, rồi `add_first` | `True` |
| Bài ở cuối      | Cập nhật `tail = prev`, gỡ node, `size -= 1`, rồi `add_first` | `True` |
| Không có bài    | Duyệt hết mà không thấy thì dừng, không thêm gì | `False` |

## 8. Big-O thời gian của play_now và lý do

**O(n)** với `n` là số bài trong danh sách: trong trường hợp xấu nhất (bài ở cuối hoặc không có) phải duyệt qua từng node một lần để tìm vị trí cần gỡ. Riêng thao tác gỡ node và chèn lên đầu chỉ là **O(1)** nhờ có sẵn `prev`, `head`, `tail`; bộ nhớ phụ là **O(1)**.
