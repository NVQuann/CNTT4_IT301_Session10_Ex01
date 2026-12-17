# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | _items sau thao tác | Trả về |
|---|---|---|
| push TH01 | [TH01] | None |
| push TH02 | [TH01, TH02] | None |
| push TH03 | [TH01, TH02, TH03] | None |
| peek | [TH01, TH02, TH03] | TH01 |
| pop | [TH02, TH03] | TH01 |
| peek | [TH02, TH03] | TH02 |
| pop | [TH03] | TH02 |
| pop | [] | TH03 |
| peek | [] | IndexError: list index out of range |

Thùng "trên cùng" theo mã hiện tại là TH01 (đầu list), trong khi đúng phải là TH03

## 2. Đỉnh ở đầu hay cuối list; push và pop

Mã hiện tại: push thêm vào cuối, còn pop và peek lấy ở đầu list, tức hai thao tác làm việc ở hai đầu khác nhau nên chạy theo kiểu vào trước ra trước
Muốn vào sau ra trước thì push, pop, peek phải cùng một đầu, ta chọn đỉnh ở cuối list

## 3. Số tham chiếu dịch; Big-O

- `pop(0)` với n thùng dịch n - 1 tham chiếu
- Lấy hết chồng dịch (n-1) + (n-2) + ... + 0 = n(n-1)/2 tham chiếu, tức O(n²)
- Sau khi sửa dùng `pop()` ở cuối: mỗi lần O(1), lấy hết chồng O(n)

## 4. peek trên chồng rỗng

`peek()` truy cập `_items[0]` mà không kiểm tra, list rỗng nên Python báo `list index out of range`
Sửa: nếu `is_empty()` thì báo `IndexError("ngăn xếp rỗng")`, ngược lại trả về `_items[-1]`

## 5. Các thứ tự lấy ra với 3 thùng

Với thứ tự xếp TH01, TH02, TH03 và lấy xen kẽ, có 5 thứ tự:

- TH03 TH02 TH01
- TH02 TH03 TH01
- TH02 TH01 TH03
- TH01 TH03 TH02
- TH01 TH02 TH03

Thứ tự TH01, TH02, TH03 xảy ra được khi lấy ngay sau mỗi lần xếp
Thứ tự TH03, TH01, TH02 không thể xảy ra

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng rỗng: pop(), peek() | IndexError("ngăn xếp rỗng") | Đạt |
| Chồng 1 thùng: push TH01, peek, pop | TH01, TH01, rồi rỗng: True | Đạt |
| push TH01, TH02, pop, push TH03, peek | pop ra TH02, peek ra TH03 | Đạt |
| Chồng TH01, TH02, peek hai lần | TH02, TH02, size vẫn là 2 | Đạt |

## 7. Cài bằng chuỗi nút

Đặt đỉnh ở head vì thêm và xóa ở head đều O(1)
Đặt ở tail thì xóa phải duyệt tới nút kề cuối, tốn O(n) với danh sách liên kết đơn
Máy quét không phải sửa vì chỉ gọi push, pop, peek, is_empty, size
