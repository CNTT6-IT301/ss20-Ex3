# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | Tiêu chí (chuỗi "1", "2", "3") | In các suất đã xếp, lịch gốc không đổi | Tiêu chí sai: Lỗi: Tiêu chí phải là 1, 2 hoặc 3. Cùng ghế hoặc cùng giờ: xếp theo giờ rồi phòng (bẫy 1, 2) |
| 2. Đặt vé | Mã suất (không phân biệt hoa thường), số vé | Đã đặt vé suất S05, còn 0 ghế | Mã sai: Không có suất S10. Suất 0 ghế: Suất S04 đã hết vé. Số vé ngoài 1..ghế trống hoặc không phải số: Số vé phải từ 1 đến 42 |
| 3. Xem suất còn vé | Không | In các suất còn ghế, xếp theo tiêu chí 1 | Suất về 0 ghế không còn trong danh sách (bẫy 4) |
| 4. Thoát | Không | In Tạm biệt! | Nhập ngoài 1-4: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4. |

## 2. Luồng chương trình

1. Tạo lịch bằng make_shows().
2. Lặp: in menu, đọc lựa chọn.
3. Lựa chọn 1: đọc tiêu chí, gọi sort_shows (sorted một lần, trả list mới), in bằng show_rows. ValueError thì in "Lỗi: ...".
4. Lựa chọn 2: đọc mã, đọc số vé, gọi book. Thành công thì in "Đã đặt vé suất <mã>, còn <n> ghế". ValueError thì in "Lỗi: ...".
5. Lựa chọn 3: in still_open(shows).
6. Lựa chọn 4: in "Tạm biệt!" rồi thoát vòng lặp. Lựa chọn khác: in thông báo không hợp lệ rồi lặp lại.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

- Tiêu chí 1: (giờ, phòng)
- Tiêu chí 2: (-ghế trống, giờ, phòng)
- Tiêu chí 3: (tên phim, giờ)

Python so sánh hai tuple từng phần tử từ trái sang phải: phần tử đầu khác nhau thì kết quả quyết định ngay, bằng nhau thì so phần tử tiếp theo. Phần cần giảm dần chỉ đổi dấu (-ghế trống), nên không cần reverse.

Chạy tay tiêu chí 2:

| Suất | Khóa |
|---|---|
| S01 | (-42, "19:30", 3) |
| S02 | (-120, "09:15", 1) |
| S03 | (-42, "09:15", 2) |
| S04 | (0, "21:50", 1) |
| S05 | (-80, "14:00", 2) |
| S06 | (-42, "19:30", 1) |

Xếp khóa tăng dần: -120 (S02), -80 (S05), nhóm -42: "09:15" (S03), "19:30" phòng 1 (S06), "19:30" phòng 3 (S01), cuối cùng 0 (S04).

Kết quả: S02, S05, S03, S06, S01, S04.

## 4. Vì sao reverse=True sai

Khóa (ghế trống, giờ, phòng) với reverse=True đảo cả ba phần tử, không chỉ ghế trống. Nhóm cùng 42 ghế bị xếp giờ muộn trước, giờ sớm sau.

Kết quả sai: S02, S05, S01, S06, S03, S04. Nhóm 42 ghế hiện S01 (19:30, phòng 3), S06 (19:30, phòng 1), S03 (09:15), trong khi đúng phải là S03, S06, S01.

## 5. Big-O, sorted và list.sort()

- sort_shows: thời gian O(n log n) vì một lần sorted (Timsort), tính khóa mỗi suất O(1). Bộ nhớ thêm O(n) cho list mới.
- sorted(shows) tạo và trả list mới, lịch gốc giữ nguyên thứ tự lên lịch.
- shows.sort() sắp xếp ngay trên list gốc và trả None, nên lịch gốc mất thứ tự lên lịch, và gán kết quả của nó vào biến sẽ được None.
