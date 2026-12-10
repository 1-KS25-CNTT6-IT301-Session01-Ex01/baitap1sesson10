# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

Mã cũ dùng `append()` để thêm vào cuối list nhưng lại dùng `pop(0)` để lấy ở đầu list. Vì vậy, sau khi xếp đủ ba thùng, phần tử đầu tiên (TH01) bị xem nhầm là thùng trên cùng.

| Thao tác | `_items` sau thao tác | Trả về |
|---|---|---|
| Khởi tạo | `[]` | — |
| `push("TH01")` | `["TH01"]` | Không có |
| `push("TH02")` | `["TH01", "TH02"]` | Không có |
| `push("TH03")` | `["TH01", "TH02", "TH03"]` | Không có |
| `peek()` | `["TH01", "TH02", "TH03"]` | `"TH01"` |
| `pop()` | `["TH02", "TH03"]` | `"TH01"` |
| `size()` | `["TH02", "TH03"]` | `2` |
| `peek()` | `["TH02", "TH03"]` | `"TH02"` |
| `pop()` | `["TH03"]` | `"TH02"` |
| `pop()` | `[]` | `"TH03"` |
| `is_empty()` | `[]` | `True` |
| `peek()` | `[]` | `IndexError: list index out of range` |

Trong mã cũ, thùng được coi là “trên cùng” là TH01, tức thùng ở đầu list/được đặt đầu tiên. Theo nghiệp vụ, TH03 mới phải là thùng trên cùng.

## 2. Đỉnh ở đầu hay cuối list; push và pop

Mã cũ đặt đỉnh ở **đầu list** khi lấy phần tử bằng `pop(0)`, nhưng `push()` lại thêm phần tử ở **cuối list** bằng `append()`. Hai thao tác không làm việc ở cùng một đầu nên thứ tự lấy ra không đúng LIFO.

Sau khi sửa, đỉnh được đặt ở **cuối list**:
- `push(box)` dùng `append(box)` để thêm vào cuối.
- `pop()` dùng `pop()` không có chỉ số để lấy ở cuối.
- `peek()` đọc `_items[-1]` để xem phần tử cuối mà không xóa.

Khi cả push và pop cùng thao tác ở một đầu, phần tử được thêm sau cùng sẽ được lấy ra trước, đúng nguyên tắc vào sau, ra trước (LIFO).

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

Với `n` thùng, `pop(0)` phải dịch `n - 1` tham chiếu còn lại sang trái sau mỗi lần lấy (ở lần lấy đầu tiên). Khi lấy hết chồng, tổng số tham chiếu phải dịch là:

`(n - 1) + (n - 2) + ... + 1 = n(n - 1)/2`

Do đó, lấy hết chồng bằng cách `pop(0)` tốn **O(n²)**. Sau khi sửa, `pop()` ở cuối list không cần dồn các phần tử còn lại, nên mỗi lần lấy là **O(1)** và lấy hết `n` thùng là **O(n)**.

| Thao tác | Trước khi sửa | Sau khi sửa |
|---|---:|---:|
| `push()` | O(1) trung bình (amortized) | O(1) trung bình (amortized) |
| `pop()` | O(n) | O(1) |
| Lấy hết `n` thùng | O(n²) | O(n) |
| `peek()` | O(1) | O(1) |

## 4. `peek()` trên chồng rỗng

Mã cũ truy cập trực tiếp `_items[0]`. Khi list rỗng, không có phần tử ở chỉ số `0`, nên Python tự phát sinh `IndexError("list index out of range")`. Thông báo này không đúng đặc tả của lớp.

Cách sửa là kiểm tra `is_empty()` trước khi đọc đỉnh. Nếu rỗng, `peek()` chủ động phát sinh `IndexError("ngăn xếp rỗng")`; nếu không rỗng, trả về `_items[-1]`. Phương thức `pop()` cũng kiểm tra rỗng và dùng cùng thông báo lỗi theo đặc tả.

## 5. Các thứ tự lấy ra có thể với 3 thùng

Nếu được phép xen kẽ thao tác `push` và `pop`, đồng thời chỉ push theo thứ tự TH01, TH02, TH03, có 5 thứ tự lấy hết hợp lệ:

1. TH01, TH02, TH03 — push/pop từng thùng ngay sau khi push.
2. TH01, TH03, TH02 — push TH01 rồi pop; push TH02 và TH03, sau đó pop hai thùng.
3. TH02, TH01, TH03 — push TH01 và TH02 rồi pop hai thùng; sau đó push/pop TH03.
4. TH02, TH03, TH01 — push TH01 và TH02, pop TH02; push TH03, rồi pop TH03 và TH01.
5. TH03, TH02, TH01 — push cả ba thùng rồi pop lần lượt.

Vì vậy, thứ tự **TH01, TH02, TH03 có xảy ra được**, nếu nhân viên lấy TH01 ra trước khi xếp TH02 và TH03. Nếu cả ba thùng đã được xếp xong rồi mới bắt đầu lấy, thứ tự bắt buộc là TH03, TH02, TH01.

## 6. Bộ dữ liệu thử

| Dữ liệu / thao tác | Kết quả mong đợi |
|---|---|
| Chồng rỗng: gọi `peek()` và `pop()` | Cả hai đều phát sinh `IndexError("ngăn xếp rỗng")`; `is_empty()` là `True`, `size()` là `0`. |
| Chồng 1 thùng: `push("TH01")`, `peek()`, `pop()` | `peek()` trả `"TH01"` và không làm đổi size; `pop()` trả `"TH01"`; chồng trở thành rỗng. |
| Push sau khi đã pop: `push("TH01")`, `pop()`, `push("TH02")` | `pop()` đầu trả `"TH01"`; sau push mới, `peek()` trả `"TH02"`; `pop()` trả `"TH02"`. |
| Peek liên tiếp hai lần sau `push("TH01")`, `push("TH02")` | Cả hai lần `peek()` đều trả `"TH02"`; size vẫn là `2`; lần `pop()` kế tiếp mới lấy `"TH02"`. |

## 7. Nếu đổi sang cài đặt bằng chuỗi nút

Nếu cài ngăn xếp bằng linked list đơn, nên đặt đỉnh ở **head**. Thêm nút vào head và xóa nút ở head đều là O(1); nếu đặt đỉnh ở tail của danh sách liên kết đơn, thao tác xóa tail thường phải duyệt tìm nút đứng trước nên tốn O(n).

Máy quét không cần sửa nếu lớp mới vẫn giữ nguyên giao diện và hành vi của `BoxStack` (`push`, `pop`, `peek`, `is_empty`, `size`) cùng thông báo lỗi. Đây là ưu điểm của việc sử dụng ADT: có thể thay đổi cách cài đặt bên trong mà không làm thay đổi mã sử dụng.
