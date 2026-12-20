# Lưới ô vuông bằng JavaScript

Mở [index.html](index.html) bằng trình duyệt. Kết quả gồm 6 hàng, mỗi hàng 11 ô. Hàng đầu màu xám, hàng tiếp theo màu đỏ, rồi lặp lại.

## Cách giải thích

1. Vòng ngoài đếm hàng. `i` chạy từ `0` đến `5`, nên có 6 hàng.
2. Vòng trong đếm ô. Với mỗi hàng, `j` bắt đầu lại từ `0` và chạy đến `10`, nên có 11 ô. Mỗi lượt gọi `document.write()` để thêm một thẻ `div` vào trang.
3. `i % 2` lấy phần dư khi chia `i` cho 2. Các hàng có chỉ số `0, 2, 4` có phần dư `0` nên dùng màu xám của lớp `square`. Các hàng `1, 3, 5` có thêm lớp `do` để đổi nền sang đỏ.
4. CSS đặt chiều rộng và chiều cao cùng bằng `20px` để tạo ô vuông. `float: left` xếp các ô sát về bên trái. Sau 11 ô, `clear: both` đưa hàng tiếp theo xuống dưới.

**Ghi nhớ** — Dùng `i % 2` để đổi màu theo hàng. Dùng `j % 2` thì màu đổi theo cột.
