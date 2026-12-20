# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

| Chuyến | groups sau chuyến |
|---|---|
| CX101 | {'Ba Đình': ['CX101'], 'Cầu Giấy': ['CX101'], 'Hai Bà Trưng': ['CX101']} |
| CX102 | {'Ba Đình': ['CX101', 'CX102'], 'Cầu Giấy': ['CX101', 'CX102'], 'Hai Bà Trưng': ['CX101', 'CX102']} |
| CX103 | {'Ba Đình': ['CX101', 'CX102', 'CX103'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103']} |
| CX104 | {'Ba Đình': ['CX101', 'CX102', 'CX103'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103'], 'Khác': ['CX104']} |
| CX105 | {'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105'], 'Khác': ['CX104']} |
| CX106 | {'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Khác': ['CX104']} |
| CX107 | {'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Khác': ['CX107']} |

Sau chuyến cuối có 2 đối tượng list khác nhau, kiểm chứng bằng `len({id(v) for v in groups.values()})` cho kết quả 2

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` gán cùng một list cho mọi khóa

Sửa bằng `groups = {}` rồi duyệt districts và gán `groups[district] = []`


## 3. Lỗi của khóa "Khác"

`groups["Khác"] = [code]` ghi đè list cũ

Sửa bằng `groups.setdefault("Khác", []).append(code)` hoặc kiểm tra khóa trước khi append, cả hai đều O(1) trung bình mỗi chuyến


## 4. max(groups, key=len) so sánh gì

So sánh độ dài tên quận, Hai Bà Trưng có tên dài nhất

Duyệt từng khóa, lưu quận có `len(groups[district])` lớn hơn số chuyến lớn nhất hiện tại, khởi tạo số lớn nhất bằng -1


## 5. Quy tắc khi bằng nhau

Dùng `>=` sẽ chọn quận đứng sau khi bằng nhau, dùng `>` giữ quận đứng trước để kết quả nhất quán


## 6. Độ phức tạp

Gom nhóm O(n + k) trung bình, bộ nhớ O(n + k), busiest O(k) với tối đa k + 1 khóa

`district in groups` trung bình O(1), xấu nhất O(k), còn `district in districts` phải duyệt list O(k)


## 7. Thứ tự khóa

Các quận theo thứ tự districts, Khác được thêm khi gặp chuyến ngoài danh sách đầu tiên nên đứng cuối, dict giữ thứ tự thêm khóa


## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| trips=[], districts=[A,B] | A: [], B: [], đông nhất A | Đúng |
| trips=[(X,C),(Y,D)], districts=[A] | A: [], Khác: [X,Y], đông nhất Khác | Đúng |
| trips=[(X,A)], districts=[] | Khác: [X], đông nhất Khác | Đúng |
| trips=[(X,A),(Y,B)], districts=[A,B] | A: [X], B: [Y], đông nhất A | Đúng |
| trips=[(X,A),(Y,A),(Z,BBBB)], districts=[A,BBBB] | A: [X,Y], BBBB: [Z], đông nhất A | Đúng |
