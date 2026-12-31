# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:**Trần Thị Diễm Trâm
- **Lớp:**HCM-KS26-CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/08ydn3WwPVKq

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 18 (`@media (min-width: 768)`) | Toàn bộ khối `@media` bị bỏ qua ở mọi bề rộng (do thiếu đơn vị): `.header-inner` giữ `column`/`stretch`, `.card` không áp dụng `48%` ở `>= 768px`. | Đổi thành `@media (min-width: 768px)` |
| 2 | Dòng 12–16 (`@media (min-width: 1024px)`) | Ở màn hình `>= 1024px`, rule `768px` đứng sau ghi đè `.card` từ `31%` thành `48%` (sau khi sửa lỗi 1). | Đưa khối `768px` lên trước khối `1024px` |
| 3 | Dòng 1–4 (`img`) | Mọi bề rộng: ảnh dễ bị bóp méo/kéo giãn do cố định cả `width: 100%` và `height: 300px`. | Thêm `object-fit: cover;` (và cân nhắc `display: block;`) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | Không thấy trong ảnh | Không thấy trong ảnh | Không (không thấy thanh cuộn ngang) |
| 768px | Không thấy trong ảnh | Không thấy trong ảnh | Có (thấy thanh cuộn ngang ở khung trang) |
| 1280px | Không thấy trong ảnh | Không thấy trong ảnh | Có (thấy thanh cuộn ngang ở khung trang) |
```[cite: 1, 2, 3]

*Ghi chú:* Cả 3 ảnh đều đang dừng ở phần header/hero nên không hiển thị hàng thẻ (`.card`). Trong box model của `main.container` chỉ đọc được kích thước vùng nội dung: `336.95` (390px), `676.8` (768px), và `1137.6` (1280px)[cite: 1, 2, 3]. Muốn lấy đúng số thẻ và chiều rộng thẻ đầu tiên, bạn mở mũi tên `main.container` trong Elements rồi chọn `.card` đầu tiên ở từng mốc.
Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:


