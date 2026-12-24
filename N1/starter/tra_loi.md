# Trả lời bài N1

## 1. Số dòng của danh sách điều hướng và danh sách nhãn (đo bằng tọa độ `y` trong DevTools)

- Ở `390 px`:
  - Danh sách điều hướng (`.site-nav ul`): `2` dòng (3 liên kết ở dòng 1: `y = 62.4 px`, 1 liên kết ở dòng 2: `y = 96 px`).
  - Danh sách nhãn (`.variety-list`): `6` dòng (tọa độ `y` từng dòng: `312.5 px`, `355.7 px`, `398.9 px`, `442.1 px`, `485.3 px`, `528.5 px`).
- Ở `1280 px`:
  - Danh sách điều hướng (`.site-nav ul`): `1` dòng (cả 4 liên kết cùng `y = 62.4 px`).
  - Danh sách nhãn (`.variety-list`): `2` dòng (6 nhãn ở dòng 1: `y = 242.5 px`, 2 nhãn ở dòng 2: `y = 285.7 px`).

## 2. Vì sao danh sách nhãn lúc đầu làm trang cuộn ngang?

Vì `.variety-list` bật `display: flex` nhưng để mặc định `flex-wrap: nowrap`, ép cả tám nhãn nằm trên một hàng duy nhất nên khi thiếu chỗ ở màn hình hẹp chúng bị co nhỏ lại rồi tràn ra ngoài khung chứa, gây cuộn ngang.