# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

Một phòng là bộ `(mã phòng: str, giá: int)`, giá tính bằng nghìn đồng mỗi đêm.

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `sort_rooms` | `rooms: list[tuple[str, int]]` | List **mới**, tăng theo giá, cùng giá theo mã | Rỗng: `[]`. Chưa xếp: trả bản đã xếp. List gốc giữ nguyên. Cùng giá: mã nhỏ trước |
| `find_pair` | `sorted_rooms: list` đã xếp, `budget: int` | `((lo, hi), số bước)`, `lo < hi` | Không có cặp: `(None, số bước)`, tối đa n - 1. Rỗng hoặc một phòng: `(None, 0)`. List chưa xếp là sai điều kiện đầu vào, có thể bỏ sót cặp |
| `pair_rooms` | `rooms: list`, `budget: int` | `"Ngân sách B: rẻ (giá) + đắt (giá), k bước"` | Không có cặp: `"Ngân sách B: không ghép được, k bước"`. Rỗng hoặc một phòng: k = 0. Hai phòng cùng giá: ghép được, mã nhỏ trước |
| `pair_many` | `rooms: list`, `budgets: list[int]` | `list[str]` theo đúng thứ tự ngân sách | Mỗi ngân sách xử lý như `pair_rooms`. `budgets` rỗng: `[]`. Dữ liệu lớn: chỉ xếp một lần |

## 2. Giải thuật find_pair và lưu đồ

- **B1.** Đặt `lo = 0`, `hi = n - 1`, `steps = 0`.
- **B2.** Nếu `lo >= hi` thì trả `(None, steps)`.
- **B3.** Tăng `steps`, tính `total` = giá tại `lo` + giá tại `hi`.
- **B4.** Nếu `total == budget` thì trả `((lo, hi), steps)`.
- **B5.** Nếu `total > budget` thì giảm `hi` (bỏ phòng đắt nhất còn lại). Ngược lại tăng `lo` (bỏ phòng rẻ nhất còn lại).
- **B6.** Quay lại B2.

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["lo = 0, hi = n - 1, steps = 0"]
    B --> C{"lo < hi ?"}
    C -- Không --> D(["Trả (None, steps)"])
    C -- Có --> E["steps += 1<br/>total = giá[lo] + giá[hi]"]
    E --> F{"total == budget ?"}
    F -- Có --> G(["Trả ((lo, hi), steps)"])
    F -- Không --> H{"total > budget ?"}
    H -- Có --> I["hi -= 1"]
    H -- Không --> J["lo += 1"]
    I --> C
    J --> C
```

## 3. Chạy tay ngân sách 1310

List sau khi xếp:

| Vị trí | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Phòng | P102 | P305 | P204 | P101 | P407 | P306 | P203 |
| Giá | 450 | 520 | 610 | 700 | 780 | 890 | 950 |

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 | 6 | 450 + 950 = 1400 | Lớn hơn | hi = 5 |
| 2 | 0 | 5 | 450 + 890 = 1340 | Lớn hơn | hi = 4 |
| 3 | 0 | 4 | 450 + 780 = 1230 | Nhỏ hơn | lo = 1 |
| 4 | 1 | 4 | 520 + 780 = 1300 | Nhỏ hơn | lo = 2 |
| 5 | 2 | 4 | 610 + 780 = 1390 | Lớn hơn | hi = 3 |
| 6 | 2 | 3 | 610 + 700 = 1310 | Bằng | Dừng, trả `((2, 3), 6)` |

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

Giả sử `giá[lo] + giá[hi] > budget`.

1. **`giá[lo]` là giá rẻ nhất trong các phòng còn lại.** (Câu này cần dữ liệu đã xếp.)
2. Vậy mọi phòng `k` còn lại có `giá[k] >= giá[lo]`, suy ra `giá[k] + giá[hi] >= giá[lo] + giá[hi] > budget`.
3. Phòng `hi` ghép với bất kỳ phòng nào cũng vượt ngân sách, nên bỏ được mà không mất cặp nào.

Vì đã xếp tăng dần, phòng `hi` chính là phòng đắt nhất còn lại. Trường hợp tổng nhỏ hơn thì ngược lại: cần `giá[hi]` là giá **đắt nhất** còn lại (cũng nhờ đã xếp), nên bỏ được phòng `lo`.

**Ví dụ chưa xếp:** `[("A", 900), ("B", 500), ("C", 700)]`, ngân sách 1200. Đáp án đúng là B + C.

| Bước | lo | hi | Tổng | Dịch |
|---|---|---|---|---|
| 1 | 0 (A) | 2 (C) | 900 + 700 = 1600 | Bỏ C |
| 2 | 0 (A) | 1 (B) | 900 + 500 = 1400 | Bỏ B |

`lo == hi` nên trả `(None, 2)`: **sai**. Lỗi vì `lo` đang trỏ vào phòng đắt nhất chứ không phải rẻ nhất, nên C bị loại oan. `pair_rooms` xếp trước nên trả đúng `B (500) + C (700)`.

## 5. Bộ dữ liệu thử

`R` là list 7 phòng trong đoạn chạy thử.

| Đầu vào | Bẫy | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|---|
| `find_pair([("A",900),("B",500),("C",700)], 1200)` (cố ý chưa xếp) | 1 | `(None, 2)`, bỏ sót cặp | `(None, 2)` |
| `pair_rooms` trên cùng list đó, 1200 | 1 | B (500) + C (700), 2 bước (xếp: B, C, A; 500 + 900 lớn hơn, rồi 500 + 700) | B (500) + C (700), 2 bước |
| Bản sao của `R`, `pair_rooms(..., 1310)`, so lại với `R` | 2 | P204 + P101, 6 bước; list không đổi | P204 + P101, 6 bước; không đổi |
| `[("P501",700)]`, 1400 | 3 | không ghép được, 0 bước | không ghép được, 0 bước |
| `[("P502",700),("P501",700)]`, 1400 | 3 | P501 (700) + P502 (700), 1 bước | P501 (700) + P502 (700), 1 bước |
| `R`, 1040 | 4 | không ghép được, 6 bước | không ghép được, 6 bước |
| `[]`, 1400 | 4 | không ghép được, 0 bước | không ghép được, 0 bước |
| 20.000 phòng giá khác nhau (seed 21), 99 ngân sách 10⁹ và 1 ngân sách `p[0] + p[1]` | 5 | 100 dòng; dòng đầu 19999 bước; dòng cuối ghép được; dưới 2 giây | 100 dòng; 19999 bước; P09444 (3654) + P16004 (608206), 6605 bước; khoảng 0,26 giây |

Ở dòng cuối, cặp tìm được không nhất thiết là hai phòng đầu danh sách: chỉ cần tổng đúng bằng ngân sách.

## 6. Độ phức tạp

Với n phòng và q ngân sách:

| Cách làm | Thời gian | Bộ nhớ phụ (không kể kết quả) | Với n = 20.000, q = 100 |
|---|---|---|---|
| **Xếp một lần + hai con trỏ** | O(n log n + q·n) | O(n) | khoảng 0,3 triệu (xếp) + 2 triệu bước |
| Xếp lại trong từng yêu cầu | O(q·n log n) | O(n) | khoảng 29 triệu (xếp) + 2 triệu bước |
| Vét cạn mọi cặp | O(q·n²) | O(1) | khoảng 20 tỷ phép tính tổng |

Các con số ở cột cuối là ước lượng cho trường hợp xấu nhất. `find_pair` chỉ dùng O(1) bộ nhớ thêm; O(n) là của bản sao đã xếp, tạo một lần và dùng chung.
