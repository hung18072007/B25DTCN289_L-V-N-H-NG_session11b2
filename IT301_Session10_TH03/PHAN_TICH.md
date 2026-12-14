# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mẫu in | Không có (chọn 1, chuỗi) | Danh sách mẫu đánh số từ 1 | Không có |
| 2. Thêm mẫu in | Mẫu in (chuỗi, 1 đến 200 ký tự) | Đã thêm mẫu N. | Rỗng hoặc quá 200 ký tự: Lỗi: Mẫu in phải có từ 1 đến 200 ký tự. Mẫu sai ngoặc hoặc nháy kép: Lỗi: kèm thông báo của check_template |
| 3. Kiểm tra một mẫu | Cách kiểm tra (1 hoặc 2, chuỗi) và mẫu in (chuỗi, 1 đến 200 ký tự) | Cách 1: Hợp lệ hoặc Không hợp lệ. Cách 2: Hợp lệ hoặc chi tiết lỗi đầu tiên | Cách kiểm tra ngoài 1-2: Lựa chọn không hợp lệ. Mẫu sai ngoặc, sai thứ tự ([)]), nháy kép chưa đóng, a)( hay {[(: in lỗi đầu tiên kèm vị trí |
| 4. Thoát | Không có (chọn 4, chuỗi) | Đã lưu các mẫu in. Tạm biệt! | Nhập ngoài 1-4 ở menu chính: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4. |

Chi tiết các bẫy trong check_template:
- Bẫy 1: ([)] báo Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2.
- Bẫy 2: "{" "}" hợp lệ; nháy kép chưa đóng báo Vị trí q: dấu nháy kép chưa được đóng.
- Bẫy 3: a)( báo Vị trí 2: dấu ')' không có dấu mở, dừng ngay không báo ngoặc sau.
- Bẫy 4: {[( báo Vị trí 3: dấu '(' chưa được đóng (ngoặc mở gần cuối nhất).

## 2. Luồng chương trình
1. Khởi tạo danh sách templates từ make_templates().
2. Lặp vô hạn:
   - In menu chính gồm 4 chức năng và đọc lựa chọn.
   - Chọn 1: duyệt và in từng mẫu kèm số thứ tự từ 1.
   - Chọn 2: đọc mẫu, gọi add_template (gồm clean và check_template); hợp lệ thì in Đã thêm mẫu, lỗi ValueError thì in Lỗi: kèm thông báo.
   - Chọn 3: in menu phụ (1 hoặc 2); sai lựa chọn thì báo Lựa chọn không hợp lệ. Nếu đúng 1 hoặc 2 thì đọc mẫu, gọi clean rồi in Hợp lệ / Không hợp lệ (cách 1) hoặc chi tiết lỗi (cách 2).
   - Chọn 4: in lời tạm biệt và thoát vòng lặp.
   - Lựa chọn khác: báo không hợp lệ và quay lại menu chính.

## 3. Chạy tay check_template

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| Giảm (10%] | ( tại vị trí 6 | ('(', 6) | |
| Giảm (10%] | ] tại vị trí 10 | rỗng (pop '(' tại vị trí 6) | Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6 |
| ([)] | ( tại vị trí 1 | ('(', 1) | |
| ([)] | [ tại vị trí 2 | ('(', 1), ('[', 2) | |
| ([)] | ) tại vị trí 3 | ('(', 1) (pop '[' tại vị trí 2) | Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2 |

## 4. Big-O, bộ nhớ
- Chỉ đếm số lượng ngoặc là không đủ vì ([)] hay )( có số ngoặc mở bằng ngoặc đóng nhưng vẫn sai thứ tự hoặc lệch cặp, và cũng không biết vị trí lỗi đầu tiên để báo.
- Độ phức tạp thời gian: O(n) với n là độ dài mẫu, vì duyệt mỗi ký tự đúng 1 lần và các thao tác push, pop, peek, is_empty của LinkedStack đều mất O(1).
- Bộ nhớ ngăn xếp: O(n), tốn nhiều nhất khi toàn bộ n ký tự trong mẫu đều là dấu ngoặc mở (ví dụ (((...).
