# Phân tích và thiết kế: lịch sử xem Galaxy Play

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ            | Thông báo trong các bẫy                      |
| --------- | ------------------- | ----------------------------------- | -------------------------------------------- |
| 1         | str                 | 1: xem danh sách từ mới đến cũ      | danh sách rỗng, lựa chọn không hợp lệ        |
|           |                     | 2: hiển thị danh sách từ cũ đến mới |                                              |
| 2         | str                 | đã thêm phim vào lịch sử            | tên trống hơacj dài hơn 40 kí tự             |
| 3         | không               | đã xoá mục vừa xem                  | lịch sử rỗng                                 |
| 4         | str                 | tên phim cũ                         | tên trống hơcj dài hơn 40 kí tự, lịch sử đầy |
| 5         | không               | két thúc chương trình               | lựa chọn không hợp lệ                        |

## 2. Luồng chương trình

Chức năng 1: Hỏi chọn 1 (mới nhất trước -> to_text_backward()) hoặc 2 (cũ nhất trước -> to_text()).
Chức năng 2: Đọc tên phim và gọi watch(history, text) (kiểm tra độ dài 1..40 ký tự sau strip(), nếu đủ 6 mục thì bỏ mục cũ nhất ở đầu rồi thêm phim mới vào cuối)
Chức năng 3 (Xóa mục vừa xem): Gọi undo_last(history) để xóa node cuối (tail)
Chức năng 4: Đọc tên phim cũ và gọi import_old(history, text) (kiểm tra tên trước, nếu size >= 6 báo lỗi, ngược lại chèn vào đầu)
Chức năng 5: Chọn 5 in Tạm biệt! và thoát vòng lặp

## 3. Sơ đồ prev, next

## 4. Danh sách đơn và danh sách đôi

| Thao tác         | Danh sách đơn (Big-O) | Danh sách đôi (Big-O) | Ghi chú                                                           |
| ---------------- | --------------------- | --------------------- | ----------------------------------------------------------------- |
| add_first        | O(1)                  | O(1)                  | Danh sách đôi nối thêm liên kết prev cho node cũ và cập nhật size |
| add_last         | O(1)                  | O(1)                  | Danh sách đôi cập nhật prev/next, tail và size trực tiếp          |
| remove_first     | O(1)                  | O(1)                  | Danh sách đôi đặt new_head.prev = None và cập nhật size           |
| remove_last      | O(n)                  | O(1)                  | Danh sách đôi đi thẳng tới tail.prev không cần duyệt từ đầu       |
| in từ mới đến cũ | O(n)                  | O(n)                  | Danh sách đôi duyệt ngược trực tiếp từ tail qua prev              |

Bộ nhớ thêm mỗi node:
mỗi node lưu thêm 1 con trỏ pre giúp duyệt ngược bằng tail trực tiếp và đồng bộ 2 chiều
