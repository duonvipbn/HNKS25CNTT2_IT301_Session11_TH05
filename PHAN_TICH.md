# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Input | Trường hợp thường | Dữ liệu sai / bẫy |
|---|---|---|---|
| Xem hàng đợi | Không | In từng mã, số điện thoại, tiền theo thứ tự FIFO và số yêu cầu đang chờ | Hàng rỗng: in `Đang chờ: 0 yêu cầu` |
| Gửi yêu cầu | Số điện thoại, số tiền | Thêm cuối deque, cấp mã tăng dần `YCxxxxx`, in mã và số tiền định dạng dấu chấm | Điện thoại sai: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`. Tiền không phải số nguyên hoặc ngoài 1.000–50.000.000: `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 50.000.000` |
| Xử lý yêu cầu | Số lượng `k` | Lấy tối đa `k` yêu cầu từ đầu bằng `popleft`, in theo thứ tự gửi | `k` không phải số nguyên dương: `Lỗi: Số yêu cầu phải là số nguyên dương`. Hàng trống: `Lỗi: Không có yêu cầu đang chờ`. Nếu `k` lớn hơn hàng đợi, xử lý hết |
| Đo ba cách | Các cỡ 20.000, 40.000, 80.000 | Tạo sẵn list, `LinkedQueue`, deque; đo riêng thời gian lấy hết; in số byte của list/deque 80.000 phần tử | Kết quả thời gian/bộ nhớ phụ thuộc Python và máy; bộ nhớ được đo tại máy chạy bằng `sys.getsizeof` |
| Thoát | Lựa chọn 5 | In `MoMo cảm ơn bạn!` rồi dừng | Lựa chọn menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `PaymentQueue` với `deque` và thêm bốn yêu cầu mẫu bằng `submit`.
2. `submit` kiểm tra số điện thoại và tiền trước khi tăng số mã đã cấp; sau đó thêm tuple `(mã, điện thoại, tiền)` vào cuối deque.
3. `process` kiểm tra `k`, xác nhận hàng chưa rỗng, rồi gọi `popleft` tối đa `min(k, số yêu cầu đang chờ)` lần. Trả danh sách đã xử lý theo đúng thứ tự FIFO.
4. Chức năng đo dựng cả ba cấu trúc trước khi bấm giờ. Mỗi phép đo chỉ lặp thao tác lấy phần tử đầu cho đến khi cấu trúc rỗng.
5. Menu bắt lỗi nhập liệu nghiệp vụ, in `Lỗi: ...` và tiếp tục nhận lựa chọn.

## 3. Độ phức tạp

| Cách | Lấy một phần tử đầu | Lấy hết n phần tử |
|---|---:|---:|
| `list.pop(0)` | `O(n)` do phải dời các phần tử còn lại | `O(n²)` |
| `LinkedQueue.dequeue` | `O(1)` với head/tail | `O(n)` |
| `deque.popleft` | `O(1)` | `O(n)` |

## 4. Số đo trên máy chạy bài

Đo bằng đúng `bench_drain`, tạo hàng đợi ngoài phần tính giờ. Môi trường: Python 3.14.5, Windows 11. Thời gian hiển thị làm tròn đến 0,1 ms; số đo thay đổi theo tải máy.

| n | `list.pop(0)` (ms) | `LinkedQueue` (ms) | `deque` (ms) |
|---:|---:|---:|---:|
| 20.000 | 351,7 | 1,7 | 0,5 |
| 40.000 | 1.092,3 | 3,7 | 1,2 |
| 80.000 | 3.508,6 | 8,2 | 2,2 |

Khi `n` tăng gấp đôi, theo số đo này:

- `list.pop(0)` tăng khoảng `3,1x` rồi `3,2x`, gần xu hướng bậc hai (giá trị thực tế có nhiễu).
- `LinkedQueue` tăng khoảng `2,2x` rồi `2,2x`, gần tuyến tính.
- `deque` tăng khoảng `2,4x` rồi `1,8x`, xấp xỉ tuyến tính; chênh lệch lớn hơn ở cỡ nhỏ do thời gian rất ngắn và nhiễu đo.

## 5. Bộ nhớ và kết luận

Với 80.000 số nguyên, `sys.getsizeof` trên máy đo trả về:

| Cấu trúc | Kích thước |
|---|---:|
| list | 640.056 byte |
| deque | 660.760 byte |

Đây là kích thước của cấu trúc chứa tham chiếu, không cộng kích thước các đối tượng số nguyên. Trong lần đo này deque lớn hơn list khoảng 20.704 byte; kết quả có thể khác theo phiên bản Python và kích thước hàng đợi.

`LinkedQueue` tự cài dễ quan sát cơ chế head/tail và có thao tác lấy đầu `O(1)`, nhưng mỗi phần tử cần một nút cùng tham chiếu liên kết; việc quản lý rỗng, tail và kích thước cũng tăng công sức bảo trì. `deque` có API chuẩn, tối ưu cho thêm cuối/lấy đầu `O(1)`, thường nhanh hơn đáng kể so với bản tự cài và ít mã cần duy trì. Dù list có thể dùng ít byte cấu trúc hơn trong phép đo này, `pop(0)` chậm tăng mạnh khi hàng dài. Với hàng chục nghìn yêu cầu và FIFO, chọn `collections.deque` làm hàng đợi vận hành của MoMo.
