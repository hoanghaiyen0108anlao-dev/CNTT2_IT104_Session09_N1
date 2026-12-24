# Trả lời bài N1

## 1. Số dòng của danh sách điều hướng và danh sách nhãn (đo bằng tọa độ `y` trong DevTools)

- Ở `390 px`:
 - Danh sách điều hướng (`.site-nav ul`): `2` dòng (3 liên kết rồi 1 liên kết; ghi các giá trị `y` đo được: ...).
  - Danh sách nhãn (`.variety-list`): `...` dòng (ghi các giá trị `y` đo được của từng nhãn để đối chiếu).
- Ở `1280 px`:
  - Danh sách điều hướng (`.site-nav ul`): `1` dòng (tất cả `li` cùng `y = ...`).
  - Danh sách nhãn (`.variety-list`): `...` dòng (ghi các giá trị `y` đo được).

## 2. Vì sao danh sách nhãn lúc đầu làm trang cuộn ngang?
Vì `.variety-list` bật `display: flex` nhưng để mặc định `flex-wrap: nowrap`, ép cả tám nhãn nằm trên một hàng duy nhất nên khi thiếu chỗ ở màn hình hẹp chúng bị co nhỏ lại rồi tràn ra ngoài khung chứa, gây cuộn ngang.