# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 1 | 75, 99 | 75 < 99 - không tăng count |
| 2 | 99, 99 | 99 = 99 - không tăng count |
| 3 | 99, 129 | 99 < 129 - không tăng count |
| 4 | 129, 149 | 129 < 149 - không tăng count |
| 5 | 149, None | không so sánh được - báo lỗi |

## 2. Lỗi với giá bằng nhau
    - Đếm được 4 cặp lệch, nhận gợi ý là
            IndexError: list index out of range
    - Dòng `for k in range(len(prices))`

## 3. Lỗi với list một phần tử
    - Với list [120] bad bằng 0, len(prices) - 1 bằng 0
    - Vì điều kiện if bad == len(prices) - 1:
        return "Xếp ngược: đảo list" được kiểm tra đầu tiên nên bad đi vào nhanh if này
    - Đưa if bad == 0 lên đầu, kiểm tra đầu tiên

## 4. Danh sách lỗi và dữ liệu làm lộ

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| 1 | 4 | price[k + 1] |
| 2 | 15 | báo  Xếp ngược: đảo list |


## 5. List xếp ngược

    - List xếp ngược có 4 cặp lệch
    - Vì đảo list có độ phức tạp là O(n) còn dùng bubble sort có độ phức tạp là O(²)

## 6. Chi phí đo trước
    - Chi phí là 5 phép so sánh
    - Việc đo trước trong trường hợp này là không đáng vì số phần từ trong list ít

## 7. Một cặp lệch mà vẫn tốn nhiều

`[2, 3, 4, 5, 6, 1]` (n = 6): chỉ có **1 cặp lệch** (`6 > 1`) nhưng phần tử `1` phải dịch qua cả 5 phần tử đứng trước. Số nghịch thế (số cặp `(i, j)` với `i < j` mà phần tử `i` lớn hơn phần tử `j`) là 5, và Insertion sort tốn **9 phép so sánh**, so với 5 phép khi list đã xếp (đã đo). Lý do: đếm cặp lệch **kề nhau** chỉ cho biết số "chỗ gãy", không đo khoảng cách mà mỗi phần tử phải dịch.
 
Một ví dụ mạnh hơn: `[4, 5, 6, 1, 2, 3]` cũng chỉ có 1 cặp lệch nhưng Insertion sort tốn 13 phép so sánh. Với n = 1.000, list gồm nửa `501..1000` rồi nửa `1..500` có **1 cặp lệch** nhưng Insertion sort tốn **250.998** phép so sánh (đã đo), tức bậc n². Tiêu chí "1 hoặc 2 cặp lệch" là một ước lượng thô của đề, không đảm bảo Insertion sort luôn nhanh.
 
## 8. Sáu bộ dữ liệu thử
 
| # | Loại | Đầu vào | Mong đợi (tính tay) | Chạy thật |
|---|---|---|---|---|
| 1 | rỗng | `[]` | `0`, `Đã xếp: không cần xếp` | `0`, `Đã xếp: không cần xếp` |
| 2 | một phần tử | `[120]` | `0`, `Đã xếp: không cần xếp` | `0`, `Đã xếp: không cần xếp` |
| 3 | hai phần tử bằng nhau | `[20, 20]` | `0`, `Đã xếp: không cần xếp` | `0`, `Đã xếp: không cần xếp` |
| 4 | hai phần tử giảm dần | `[20, 10]` | `1` (bằng n − 1), `Xếp ngược: đảo list` | `1`, `Xếp ngược: đảo list` |
| 5 | đã xếp có giá trùng | `[75, 99, 99, 129, 149]` | `0`, `Đã xếp: không cần xếp` | `0`, `Đã xếp: không cần xếp` |
| 6 | xáo trộn | `[259, 99, 389, 149, 459, 129]` | `3` (259>99, 389>149, 459>129), `Xáo trộn: sorted()` | `3`, `Xáo trộn: sorted()` |
