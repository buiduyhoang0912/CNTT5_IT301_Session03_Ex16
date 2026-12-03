# Phân tích và thiết kế: số cách chọn hộp quà

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| choose_count_v1(n, k) | n (int), k (int) | Số nguyên dương là số cách chọn k ô trong n ô | Bẫy 1 (k = 0 hoặc k = n): 1.<br>Bẫy 2 (k < 0 hoặc k > n): 0.<br>Bẫy 4-5 (lớn): chỉ chạy nhanh với n nhỏ (< 25). |
| choose_count_v2(n, k) | n (int), k (int) | Giống hệt choose_count_v1 | Bẫy 1 (k = 0 hoặc k = n): 1.<br>Bẫy 2 (k < 0 hoặc k > n): 0.<br>Bẫy 4-5 (40 chọn 20, 300 chọn 150): tính đúng số nguyên lớn dưới 2 giây, không RecursionError. |
| prize_message(n, k) | n (int), k (int) | "Có <cách> cách chọn <k> ô trong <n> ô." | Bẫy 2 (k > n): "Không đủ ô: cần chọn <k> ô nhưng chỉ có <n> ô."<br>Bẫy 3 (n <= 0 hoặc k <= 0): "Dữ liệu trò chơi không hợp lệ." |

## 2. Giải pháp 1: Đệ quy thuần Pascal

Ý tưởng: Xét ô cuối cùng trong n ô, ta có 2 trường hợp không giao nhau: chọn ô đó (cần chọn thêm k - 1 ô trong n - 1 ô còn lại) hoặc bỏ qua ô đó (chọn k ô trong n - 1 ô còn lại). Tổng số cách bằng tổng hai nhánh đệ quy cho tới khi gặp điều kiện dừng.

Minh họa trên ví dụ ở mục 1 (n = 5, k = 2):
- C(5, 2) = C(4, 1) + C(4, 2) = 4 + 6 = 10 cách.

Mã giả:
- Nếu k < 0 hoặc k > n: trả về 0.
- Nếu k == 0 hoặc k == n: trả về 1.
- Trả về choose_count_v1(n - 1, k - 1) + choose_count_v1(n - 1, k).

Ba câu hỏi kiểm tra và độ sâu call stack:
- Cơ sở: k < 0 hoặc k > n trả về 0; k == 0 hoặc k == n trả về 1.
- Ghép: cộng kết quả hai bài toán con C(n - 1, k - 1) + C(n - 1, k).
- Tiến về cơ sở: mỗi bước đều giảm n đi 1 (và giảm k đi 1 ở nhánh đầu) nên chắc chắn chạm k == 0 hoặc k == n.
- Độ sâu call stack lớn nhất: n (tối đa n khung xếp chồng theo nhánh giảm dần n).

## 3. Giải pháp 2: Đệ quy có nhớ với lru_cache

Ý tưởng: Giữ nguyên công thức truy hồi Pascal như Giải pháp 1 nhưng gắn thêm bộ nhớ đệm @lru_cache(maxsize=None). Khi một cặp (n, k) đã từng được tính, các lần gọi lại sau sẽ lấy ngay kết quả đã lưu trong O(1) thay vì tính lặp lại toàn bộ cây con.

Minh họa trên ví dụ ở mục 1 (n = 5, k = 2):
- C(4, 1) tính ra 4 (đã tính xong C(3, 1) = 3 và C(2, 1) = 2 lưu vào cache).
- Khi tính C(4, 2) = C(3, 1) + C(3, 2), giá trị C(3, 1) lấy ngay từ cache là 3, trong C(3, 2) thì C(2, 1) cũng lấy từ cache là 2, ra C(4, 2) = 6 và tổng C(5, 2) = 10.

Mã giả:
- Gắn @lru_cache(maxsize=None) lên choose_count_v2(n, k).
- Nếu k < 0 hoặc k > n: trả về 0.
- Nếu k == 0 hoặc k == n: trả về 1.
- Trả về choose_count_v2(n - 1, k - 1) + choose_count_v2(n - 1, k).

Ba câu hỏi kiểm tra và độ sâu call stack:
- Cơ sở, phần ghép và cách tiến về cơ sở giống Giải pháp 1.
- Độ sâu call stack lớn nhất: n (với n = 300 thì sâu tối đa 300, nhỏ hơn giới hạn 1000 của Python nên không gặp RecursionError).

## 4. Đo thời gian và số lời gọi

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 |
|---|---|---|---|---|
| n = 16, k = 8 | 0.000981 | 0.000018 | 25739 | 129 (80 tính mới, 49 hit) |
| n = 18, k = 9 | 0.003930 | 0.000025 | 97239 | 163 (99 tính mới, 64 hit) |
| n = 20, k = 10 | 0.014017 | 0.000044 | 369511 | 201 (120 tính mới, 81 hit) |
| n = 22, k = 11 | 0.054818 | 0.000046 | 1410863 | 243 (143 tính mới, 100 hit) |

Phiên bản Python và máy đo: Python 3.15.2, Windows (Intel64). (Đo riêng 300 chọn 150 với Giải pháp 2 chỉ mất 0.006607 giây).

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | O(2^n) | O(n * k) |
| Bộ nhớ phụ, kể cả call stack (Big-O) | O(n) | O(n * k) (cache + call stack tối đa n) |
| Kết quả đo | Tăng ~4 lần mỗi khi n tăng thêm 2; với n = 22 đã mất 54.8 ms (1.41 triệu lời gọi) | Rất nhanh (~0.04 ms ở n = 22; 300 chọn 150 chỉ mất 6.6 ms) |
| Dễ đọc, dễ bảo trì | Ngắn gọn, dễ đọc | Ngắn gọn y hệt Giải pháp 1, chỉ thêm 1 dòng @lru_cache |
| Phù hợp với bối cảnh | Không phù hợp: 40 chọn 20 và 300 chọn 150 bị treo | Rất phù hợp: xử lý 300 chọn 150 trong 6.6 ms (< 2 giây), không dùng số thực hay thư viện math |

Giải pháp được chọn và lý do: Chọn Giải pháp 2 (choose_count_v2) cho prize_message vì đạt tốc độ O(n * k) tính 300 chọn 150 chỉ mất ~6.6 ms (vượt xa yêu cầu dưới 2 giây), dùng hoàn toàn phép cộng số nguyên lớn nên không sai số, mã vẫn ngắn gọn dễ bảo trì và độ sâu call stack 300 nằm an toàn trong ngưỡng đệ quy của Python.

## 6. Chạy tay

Với 5 hộp chọn 2:

| Bước | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| 1 | C(5,2) -> C(4,1) + C(4,2) | C(5,2) -> C(4,1) + C(4,2) |
| 2 | C(4,1) -> C(3,0)[=1] + C(3,1); C(3,1) -> C(2,0)[=1] + C(2,1); C(2,1) -> C(1,0)[=1] + C(1,1)[=1] => 4 | Tính C(4,1) giống GP1 và lưu cache: C(2,1)=2, C(3,1)=3, C(4,1)=4 |
| 3 | C(4,2) -> C(3,1) [tính lại từ đầu ra 3] + C(3,2); C(3,2) -> C(2,1) [tính lại lần 3 ra 2] + C(2,2)[=1] => 6 | C(4,2) -> C(3,1) [lấy cache = 3] + C(3,2); C(3,2) -> C(2,1) [lấy cache = 2] + C(2,2)[=1] => 6 |
| Kết quả | 4 + 6 = 10 | 4 + 6 = 10 |

Bài toán con bị tính lặp lại; tổng số lời gọi:
- Giải pháp 1: bị tính lặp lại các bài toán con C(3,1) (2 lần), C(2,1) (3 lần), C(2,0) (2 lần), C(1,0) (3 lần), C(1,1) (3 lần); tổng cộng 19 lời gọi.
- Giải pháp 2: chỉ tính mới 11 bài toán con (misses = 11), lấy lại từ cache 2 lần ở C(3,1) và C(2,1) (hits = 2); tổng cộng 13 lời gọi.
