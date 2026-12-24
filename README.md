# Quà Giáng Sinh cho mẹ Dung, Nem và Bắp 🎄

Trang quà Giáng Sinh một file `index.html`:

1. **Thiệp Giáng Sinh** hiện trước — chạm để lật thiệp đọc lời chúc gửi mẹ Dung, Đình Phong (Nem) và Ngọc Dương (Bắp), rồi bấm "Mở quà xem chương trình".
2. **Đường hầm chữ đổi màu**: người xem bay xuyên đường hầm chữ phát sáng — chữ ở xa gần điểm tụ, lớn dần, vụt qua các mép màn hình — liên tục chuyển sắc cầu vồng, kèm tim, tuyết, sao, mặt trăng và nhạc Jingle Bells tự phát (WebAudio, không cần file nhạc). Không chạm gì thì đường hầm lắc qua lại chậm.
3. **Xoay/lật kiểu trang gốc**: di chuột (không cần nhấn) cũng lái góc nhìn; kéo ngang/dọc xoay-lật cả đường hầm tự do 360° không khóa góc, chữ mỏng dần thành cạnh khi xoay ngang nhưng không bao giờ ngược gương, luôn đọc đúng; thả ra thì dừng tại hướng đã kéo, không quán tính quay.
4. **Tùy chỉnh nhạc + màu**: bấm nút 🎨 hoặc ♪ góc trên phải để chọn 1 trong 4 bài Noel (Jingle Bells, We Wish You a Merry Christmas, Silent Night, Deck the Halls) hoặc tắt nhạc, và 1 trong 6 tông màu (Cầu vồng đổi màu, Hồng lãng mạn, Vàng Noel, Xanh ngọc, Tím mộng mơ, Đỏ xanh Giáng Sinh). Chọn nhạc là nghe thử ngay; bấm "Sao chép link đã tùy chỉnh" để gửi link đúng nhạc/màu đã chọn.

Làm theo cảm hứng từ trang "chữ rơi" của Harumi Gifts Box, nội dung lời chúc tự viết riêng cho gia đình.

## Mã QR gửi tặng

![Mã QR quà Giáng Sinh](qr-giang-sinh.png)

Quét mã là mở thẳng trang quà online.

## Chạy thử

Mở thẳng `index.html` bằng trình duyệt, hoặc xem bản online trên GitHub Pages:
https://mrtxda.github.io/qua-giang-sinh-gia-dinh/

## Đổi lời chúc nhanh qua link

Không cần sửa code, gắn thêm tham số vào cuối link:

```
?to=mẹ Dung, Nem và Bắp&from=Bố Trung&m1=Câu chúc 1&m2=Câu chúc 2&m3=Câu chúc 3&m4=Câu chúc 4&m5=Câu chúc 5&m6=Câu chúc 6
```

- `to`: người nhận (hiện trên thiệp và chữ ký)
- `from`: người gửi (chữ ký cuối trang)
- `m1` … `m6`: 6 câu chúc trong đường hầm chữ
- `music`: `jingle` | `wish` | `silent` | `deck` | `off`
- `theme`: `rainbow` | `pink` | `gold` | `mint` | `purple` | `noel`
