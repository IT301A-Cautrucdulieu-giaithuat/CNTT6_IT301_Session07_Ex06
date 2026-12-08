# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Dòng lệnh `playlist.add_first(code)` ở cuối hàm `play_now` tự động thực hiện `self.size += 1`. Khi gỡ node `"ZM003"` ở giữa danh sách bằng `prev.next = prev.next.next`, mã nguồn cũ chỉ cắt liên kết mà **thiếu dòng lệnh `playlist.size -= 1`** để bù lại node vừa gỡ ra, làm tổng số bài tăng thêm 1 (từ 4 thành 5).

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Ở lần gọi thứ hai (`"ZM004"` đang đứng cuối danh sách), sau khi gỡ `"ZM004"` khỏi chuỗi liên kết, thuộc tính `playlist.tail` không được cập nhật nên **vẫn trỏ tới node `"ZM004"`** (node đã bị tách khỏi danh sách chính).

Cần thêm đoạn kiểm tra ngay trước khi gán `prev.next = prev.next.next`:

```python
if prev.next is playlist.tail:
    playlist.tail = prev
```

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Vòng lặp `while prev.next is not None:` gán `prev = playlist.head` và chỉ kiểm tra từ `prev.next` (node thứ hai trở đi), nên **không bao giờ xét tới node `head`**. Khi `"ZM004"` đang ở đầu danh sách, vòng lặp chạy hết danh sách mà không tìm thấy, giữ nguyên node `"ZM004"` ở `head`, sau đó chạy tiếp `playlist.add_first("ZM004")` chèn thêm một node `"ZM004"` mới lên đầu nên danh sách có hai bài `"ZM004"`.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

Với mã `"ZM999"` không có trong danh sách, vòng lặp `while` duyệt đến cuối cho tới khi `prev.next` bằng `None` rồi kết thúc bình thường mà không gặp `break`. Do hàm không phân biệt được việc thoát vòng lặp do tìm thấy hay do duyệt hết danh sách, chương trình chạy tiếp xuống `playlist.add_first("ZM999")` và `return True`.

## 5. Vì sao ZM005 không xuất hiện?

Do ở lần gọi thứ hai (`play_now(playlist, "ZM004")`), `playlist.tail` không lùi về `"ZM002"` mà vẫn trỏ vào node `"ZM004"` cũ đã bị ngắt khỏi chuỗi từ `head`. Khi gọi `playlist.add_last("ZM005")`, node `"ZM005"` được nối vào sau node `"ZM004"` cô lập đó thay vì nối sau `"ZM002"`, nên khi `to_text()` duyệt từ `head` đến `None` thì không đi qua `"ZM005"`.

## 6. Vì sao danh sách rỗng báo AttributeError?

Trên danh sách mới tạo (`empty`), `playlist.head` là `None` nên dòng `prev = playlist.head` gán `prev = None`. Ngay tại điều kiện `while prev.next is not None:`, Python truy cập thuộc tính `.next` trên đối tượng `None` và báo lỗi `AttributeError: 'NoneType' object has no attribute 'next'`.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Không thao tác gì trên danh sách | `False` |
| Bài đã ở đầu | Giữ nguyên danh sách, không gỡ hay thêm lại | `True` |
| Bài ở giữa | Nối `prev.next = prev.next.next`, giảm `size` đi 1, gọi `add_first(code)` | `True` |
| Bài ở cuối | Lùi `tail = prev`, nối `prev.next = None`, giảm `size` đi 1, gọi `add_first(code)` | `True` |
| Không có bài | Duyệt hết danh sách không thấy, giữ nguyên danh sách | `False` |

## 8. Big-O thời gian của play_now và lý do

Độ phức tạp thời gian của `play_now` là **$O(n)$** (với $n$ là số bài trong danh sách).

**Lý do:** Chi phí của hàm bị quyết định bởi vòng lặp `while` duyệt tuần tự từ `head` qua từng liên kết `.next` để tìm node có giá trị bằng `code`. Trong trường hợp xấu nhất (bài nằm ở cuối danh sách hoặc không tồn tại), vòng lặp phải đi qua toàn bộ $n$ node ($O(n)$), trong khi các thao tác đổi liên kết, cập nhật `tail` và `add_first(code)` sau đó chỉ tốn $O(1)$.