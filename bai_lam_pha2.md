Mã đề: Đề thi 03 – Mèo Mập Pet Spa
Họ tên: Nguyễn Đình Nguyên
Lớp: CNTT1-K26
Link repository: https://github.com/Cukecgaming/CNTT1-K26_GDWeb_H01
Công cụ AI đã dùng (ChatGPT/Claude/Gemini): Gemini
Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:
[Dán link Share cuộc trò chuyện này vào đây]

4.7. Responsive mobile-first
- [x] Ảnh co giãn (max-width: 100%; height: auto;)
- [x] Khối thẻ: 1 thẻ/hàng dưới 1024px, 2 thẻ/hàng từ 1024px (flex-basis: 48%)
- [x] Dưới 768px thẻ xếp dọc (ảnh trên, rộng hết thẻ); từ 768px nằm ngang
- [x] Khối .hero: dưới 768px xếp dọc, ảnh rộng 100%; từ 768px cùng hàng, ảnh rộng 45%
- [x] Mobile-first với @media (min-width: 768px) và @media (min-width: 1024px), không cuộn ngang từ 320px đến 1400px

4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
| :--- | :--- | :--- | :--- |
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng (từ 320px đến 1400px), ảnh bị kéo giãn theo khung và ép cứng chiều cao `300px`, làm ảnh méo/biến dạng tỷ lệ gốc, không đáp ứng yêu cầu ảnh co giãn tự nhiên. | Đổi thành `max-width: 100%; height: auto;` để ảnh tự co giãn mà vẫn giữ đúng tỷ lệ. |
| 2 | `@media (min-width: 768) {` | Từ bề rộng `768px` trở lên (cả `768px` và `1280px`), trình duyệt bỏ qua toàn bộ media query do thiếu đơn vị `px`; `.hero` và `.card` vẫn xếp dọc (`column`), `.hero-img` vẫn rộng `100%` thay vì chuyển sang nằm ngang và rộng `45%`. | Thêm đơn vị `px`: sửa thành `@media (min-width: 768px) {`. |
| 3 | `@media (min-width: 1024px) { .card { flex-basis: 50%; } }` | Từ bề rộng `1024px` trở lên (ví dụ `1280px`), khi danh sách thẻ có `gap`, tổng 2 thẻ (`50% + 50% + gap > 100%`) bị vượt quá chiều rộng hàng khiến thẻ thứ 2 bị rớt xuống dòng (chỉ hiển thị 1 thẻ/hàng) hoặc tràn khung gây cuộn ngang. | Sửa `flex-basis: 50%;` thành `flex-basis: 48%;` để chừa khoảng trống cho `gap` và hiển thị đủ 2 thẻ/hàng. |

4.9. Kiểm chứng bằng DevTools

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
| :--- | :---: | :---: | :---: |
| 390px | 1 | [351.35] | Không |
| 768px | 1 | [691.2] | Không |
| 1280px | 2 | [547.2] | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo thực tế khớp hoàn toàn với yêu cầu ở Mục 4.7 ở cả 3 bề rộng (390px, 768px, 1280px), không có hiện tượng cuộn ngang.
