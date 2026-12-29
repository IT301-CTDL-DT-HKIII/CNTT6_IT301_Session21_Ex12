# Phân tích và thiết kế: báo cáo doanh thu theo tuần và so với kỳ trước

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| build_prefix | List doanh thu từng ngày | List cộng dồn dài n + 1, bắt đầu bằng 0 | Sổ rỗng trả [0] |
| period_total | Prefix list, hai ngày dạng int | Tổng từ ngày đầu đến hết ngày cuối | Ngày 0, ngày đảo hoặc vượt sổ báo ValueError |
| week_totals | Prefix list | List tổng từng tuần 7 ngày | Tuần cuối lấy số ngày còn lại; sổ rỗng trả [] |
| growth | Prefix list, ngày đầu và cuối | Tổng kỳ này, tổng kỳ trước, chênh lệch | Kỳ trước thiếu ngày trả None cho hai giá trị sau; kỳ hiện tại sai báo ValueError |
| period_line | Prefix list, hai ngày | Dòng báo cáo có chênh lệch hoặc thông báo thiếu kỳ trước | Khoảng sai trả dòng khoảng ngày không hợp lệ |
| report | List doanh thu, list các cặp ngày | List dòng tuần và từng kỳ | Kỳ sai chỉ ảnh hưởng dòng đó; sổ rỗng in Chưa có doanh thu |

## 2. Đổi ngày trên lịch sang phép trừ trên prefix

| Cần tính | Đoạn revenue[lo:hi] | Phép trừ | Điều kiện |
|---|---|---|---|
| Kỳ first_day đến last_day | revenue[first_day - 1:last_day] | prefix[last_day] - prefix[first_day - 1] | 1 <= first_day <= last_day <= n |
| Tuần thứ w | revenue[7 * (w - 1):min(7 * w, n)] | prefix[min(7 * w, n)] - prefix[7 * (w - 1)] | w >= 1 và ngày đầu tuần không vượt n |
| Kỳ liền trước, dài d ngày | revenue[first_day - d - 1:first_day - 1] | prefix[first_day - 1] - prefix[first_day - d - 1] | Kỳ hiện tại hợp lệ và first_day - d >= 1 |

## 3. Mảng cộng dồn của 16 ngày và ba kỳ chạy tay

Doanh thu là [42, 38, 51, 60, 75, 80, 47, 39, 55, 63, 70, 88, 91, 52, 44, 58].

Prefix là [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550, 620, 708, 799, 851, 895, 953].

Ngày 8 đến 14 có tổng 851 - 393 = 458. Kỳ trước ngày 1 đến 7 có tổng 393 - 0 = 393, chênh +65.

Ngày 15 đến 16 có tổng 953 - 851 = 102. Kỳ trước ngày 13 đến 14 có tổng 851 - 708 = 143, chênh -41.

Ngày 3 đến 5 có tổng 266 - 80 = 186. Kỳ trước cần ngày 0 đến 2 nên chưa đủ dữ liệu.

## 4. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Ngày 2 đến 2 | 38 triệu, kỳ trước 42, chênh -4 | 38 triệu, kỳ trước 42, chênh -4 |
| Ngày 3 đến 5 | 186 triệu, chưa đủ dữ liệu kỳ trước | 186 triệu, chưa đủ dữ liệu kỳ trước |
| Ngày 9 đến 16 | 521 triệu, kỳ trước 432, chênh +89 | 521 triệu, kỳ trước 432, chênh +89 |
| Ngày 15 đến 16 | 102 triệu, kỳ trước 143, chênh -41 | 102 triệu, kỳ trước 143, chênh -41 |
| Ngày 5 đến 3 | Khoảng ngày không hợp lệ | Khoảng ngày không hợp lệ |
| Ngày 0 đến 4 | Khoảng ngày không hợp lệ | Khoảng ngày không hợp lệ |
| Ngày 10 đến 17 | Khoảng ngày không hợp lệ | Khoảng ngày không hợp lệ |
| Tổng tuần của 16 ngày | [393, 458, 102] | [393, 458, 102] |
| Báo cáo sổ rỗng, kỳ 1 đến 1 | Chưa có doanh thu và dòng kỳ không hợp lệ | Chưa có doanh thu và dòng kỳ không hợp lệ |

## 5. Độ phức tạp

Với n ngày và q kỳ, dựng prefix mất O(n) thời gian và O(n) bộ nhớ. Tính các tuần mất O(n) theo số tuần và mỗi kỳ chỉ cần O(1) phép tính. Tổng thời gian report là O(n + q), bộ nhớ O(n + q) gồm prefix và các dòng kết quả.

Nếu cộng lại từng kỳ từ đầu, mỗi kỳ có thể dài n ngày. Với q kỳ, thời gian xấu nhất là O(nq).
