
# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | limit: số nguyên | Tạo danh sách deque có giới hạn limit | Nếu limit <= 0, số thực hoặc chuỗi thì báo ValueError |
| `view(product)` | product: chuỗi mã sản phẩm | Không trả về giá trị, cập nhật danh sách xem | Chuẩn hóa bằng strip() và upper(); mã rỗng thì bỏ qua; sản phẩm đã có thì đưa lên đầu; giới hạn 1 chỉ giữ sản phẩm vừa xem |
| `items()` | Không có | Trả về list các mã sản phẩm, mới nhất trước | Danh sách không vượt quá limit và không có mã trùng |
| `set_limit(limit)` | limit: số nguyên | Không trả về giá trị, thay đổi giới hạn | Giảm giới hạn thì giữ các sản phẩm mới nhất; tăng giới hạn thì giữ nguyên danh sách; giới hạn sai báo ValueError và không thay đổi danh sách |
| `clear()` | Không có | Xóa toàn bộ lịch sử xem | Sau khi xóa, có thể xem sản phẩm mới với giới hạn hiện tại |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

Sử dụng collections.deque với:

- Bên trái là sản phẩm mới nhất.
- Bên phải là sản phẩm cũ nhất.

Khi thêm sản phẩm mới, sử dụng appendleft() để đưa sản phẩm vào đầu deque.

Khi deque đầy, appendleft() sẽ tự động bỏ phần tử ở bên phải vì deque có maxlen.

Điều này đúng với yêu cầu nghiệp vụ vì phần tử bên phải chính là sản phẩm cũ nhất.

Ví dụ:

Deque trước khi thêm:
SP03 -> SP02 -> SP01

Thêm SP04:
SP04 -> SP03 -> SP02

SP01 bị loại vì là sản phẩm cũ nhất.

## 3. Các bước của view; chạy tay

Khi khách xem một sản phẩm:

Bước 1: Dùng strip() để bỏ khoảng trắng hai đầu.

Bước 2: Dùng upper() để chuyển mã thành chữ in hoa.

Bước 3: Nếu mã rỗng thì bỏ qua.

Bước 4: Kiểm tra sản phẩm đã có trong deque chưa.

Bước 5: Nếu đã có thì dùng remove() để xóa vị trí cũ.

Bước 6: Dùng appendleft() đưa sản phẩm lên đầu.

Nếu deque đầy, maxlen tự động bỏ sản phẩm cũ nhất ở cuối.

Chạy tay ví dụ giới hạn 3:

| Lượt xem | Danh sách sau lượt |
|---|---|
| SP01 | ['SP01'] |
| sp02 | ['SP02', 'SP01'] |
| SP03 | ['SP03', 'SP02', 'SP01'] |
| SP04 | ['SP04', 'SP03', 'SP02'] |
| SP02 | ['SP02', 'SP04', 'SP03'] |
| Khoảng trắng | ['SP02', 'SP04', 'SP03'] |

Giải thích khi xem lại SP02:

- Danh sách ban đầu: SP04, SP03, SP02.
- Xóa SP02 ở vị trí cũ.
- Đưa SP02 lên đầu.
- Kết quả: SP02, SP04, SP03.
- Không có sản phẩm trùng và số lượng phần tử không đổi.

## 4. set_limit

Thuộc tính maxlen của deque không thể thay đổi sau khi tạo.

Vì vậy, khi khách đổi giới hạn, cần tạo một deque mới với maxlen mới.

Các bước:

1. Kiểm tra limit có phải số nguyên dương không.
2. Chuyển deque cũ thành list để lấy các sản phẩm hiện có.
3. Lấy các sản phẩm mới nhất bằng old_items[:limit].
4. Tạo deque mới với maxlen bằng giới hạn mới.

Nếu giảm từ 4 xuống 2:

Danh sách cũ:
D, C, B, A

Danh sách mới:
D, C

Nếu tăng từ 2 lên 3:

Danh sách cũ:
D, C

Danh sách mới vẫn là:
D, C

Khi xem thêm E:
E, D, C

Nếu giới hạn không hợp lệ, báo ValueError trước khi thay đổi deque nên danh sách cũ vẫn được giữ nguyên.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Giới hạn 3, xem A, B, C, D | ['D', 'C', 'B'] | Đạt khi test_moi_nhat_truoc_va_gioi_han xanh |
| Giới hạn 3, xem A, B, C, A | ['A', 'C', 'B'] | Đạt khi test_xem_lai_dua_len_dau_khong_trung xanh |
| Xem sp01, SP01, khoảng trắng, chuỗi rỗng | ['SP01'] | Đạt khi test_chuan_hoa_ma xanh |
| Giới hạn 1, xem A rồi B | ['B'] | Đạt khi test_gioi_han_1 xanh |
| Giới hạn 4, xem A, B, C, D; giảm xuống 2 | ['D', 'C'] | Đạt khi test_doi_gioi_han xanh |
| Tạo hoặc đổi giới hạn bằng 0, -1, 2.5, '3' | Báo ValueError; dữ liệu cũ không đổi | Đạt khi test_gioi_han_sai xanh |
| Xem A, xóa lịch sử, xem B | ['B'] | Đạt khi test_clear xanh |
| 200.000 lượt xem, giới hạn 20 | ['SP49', 'SP48'] ở hai vị trí đầu | Đạt khi test_nhieu_luot_xem xanh |

## 6. Độ phức tạp

Gọi N là giới hạn tối đa của deque.

| Phương thức | Big-O | Giải thích |
|---|---|---|
| view() | O(N) | Kiểm tra sản phẩm và remove() có thể phải duyệt deque |
| items() | O(N) | Chuyển deque thành list |
| set_limit() | O(N) | Sao chép danh sách cũ và tạo deque mới |
| clear() | O(N) | Xóa các phần tử đang có trong deque |

Kiểm tra sản phẩm đã có bằng toán tử in trên deque có độ phức tạp O(N) trong trường hợp xấu nhất.

Nếu sản phẩm đã có, remove() cũng phải tìm vị trí của sản phẩm nên tốn thêm O(N).

Test sử dụng giới hạn 20 cho 200.000 lượt xem vì N rất nhỏ và cố định.

Mỗi lượt xem chỉ cần kiểm tra tối đa 20 sản phẩm. Do đó, tổng số phép kiểm tra vẫn ở mức nhỏ và có thể đáp ứng yêu cầu thời gian 2 giây.

So sánh với list:

Nếu dùng list và insert(0, product), mỗi lần thêm ở đầu phải dịch chuyển các phần tử còn lại, có độ phức tạp O(N).

Deque dùng appendleft() để thêm vào đầu với độ phức tạp O(1).

Vì vậy, deque phù hợp hơn list khi cần thường xuyên thêm và xóa ở hai đầu.
