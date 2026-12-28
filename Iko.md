# Redesign IKO Technical Service Website: giải thích từng section

Nguồn: https://www.toannguyendesign.cv/work/iko-technical-service-website/

| Mục | Nội dung |
|---|---|
| Vai trò | UI Designer, UX Designer |
| Thời gian | 06/2025 – 08/2025 |
| Công ty | Vnext Software |
| Lĩnh vực | Website, SaaS, UI/UX |
| Công cụ | Figma, Notion |
| Tagline | Giúp công cụ tính toán kỹ thuật và dữ liệu sản phẩm dễ tìm, dễ đọc lướt, dễ hoàn thành hơn |

Cách đọc: mỗi section có 3 phần. **Nói gì** là nội dung trên trang. **Ý nghĩa** là giải thích. **Trang không có thông tin về** là những chỗ trang không ghi, dễ bị hỏi vặn. Phần nào là suy luận riêng thì có ghi rõ.

---

## 1. Overview (Tổng quan)

**Nói gì:** Website dịch vụ kỹ thuật của IKO giúp kỹ sư và kỹ thuật viên **tính tải trọng và tuổi thọ**, **tải dữ liệu CAD và catalog sản phẩm**. Chạy 4 ngôn ngữ: Anh, Nhật, Trung, Hàn. Designer là **UI/UX designer duy nhất** trong team gồm 1 PM, 1 Bridge Software Engineer (BrSE), 6 developer, 2 tester. Mục tiêu: redesign cho trực quan và dễ đọc lướt hơn.

**Ý nghĩa:** Đây là **dự án thật cho khách hàng** (làm qua công ty outsource Vnext). Người dùng là dân kỹ thuật, nhiều người lớn tuổi, làm việc với số liệu. Có BrSE trong team cho thấy khách hàng là công ty Nhật (suy luận riêng: BrSE là vai trò đặc trưng của dự án outsource Nhật; IKO là thương hiệu vòng bi, linh kiện của Nhật).

**Trang không có thông tin về:** IKO làm gì (trang không giới thiệu); designer có tiếp xúc trực tiếp với người dùng cuối không.

---

## 2. What Was Getting In The Way (Điều gì đang cản trở)

**Nói gì:** 3 vấn đề lặp lại trên mọi màn chính của site cũ:

| # | Vấn đề | Hiểu đơn giản |
|---|---|---|
| 01 | Too much text, too little guidance | UI cũ, chữ dày, font nhỏ, khoảng cách chật, khó đọc lướt, nhất là với người lớn tuổi; nút nặng nề, thông tin lặp |
| 02 | Too many steps to get anywhere | Kiến trúc thông tin chưa tối ưu: menu dài toàn link chữ, cấu trúc phẳng không phân nhóm, mọi lựa chọn dồn 1 màn không ưu tiên |
| 03 | No help at the moment of decision | Không tooltip, không ví dụ, không progress bar, không kiểm tra lỗi tức thì; user không biết phép tính có mấy bước, mỗi lựa chọn nghĩa là gì, nên chọn sản phẩm nào |

**Ý nghĩa:** 3 lỗi ở 3 tầng: **thị giác** (01), **kiến trúc thông tin** (02), **tương tác** (03). Mỗi lỗi ứng với một thay đổi ở section "What Changed" (xem bảng ở đó).

**Trang không có thông tin về:** 3 vấn đề này tìm ra bằng cách nào (audit, phỏng vấn, dữ liệu, khách hàng báo). Trang không có phần research.

---

## 3. Design challenges (Câu hỏi thiết kế)

**Nói gì:** 2 câu HMW:
- "How might we enhance the overall user experience when interacting with the website?"
- "How might we redesign the UI to make it more intuitive and scannable, reducing text overload for faster understanding?"

**Ý nghĩa:** Chốt bài toán trước khi vào giải pháp. Câu thứ hai cụ thể hơn: trọng tâm là **giảm chữ, tăng khả năng đọc lướt**.

**Trang không có thông tin về:** tiêu chí nào để biết đã giải xong bài toán. Câu HMW thứ nhất khá chung chung.

---

## 4. Design System (Hệ thống thiết kế)

**Nói gì:** Toàn ảnh, không có chữ: Typography, Color, Grid, Icons, Components.

**Ý nghĩa:** Designer dựng **design system riêng** cho site, giúp 6 developer build đồng nhất trên 4 ngôn ngữ. Đây là việc lớn nhưng trang không kể.

**Trang không có thông tin về:** vì sao chọn font, màu, grid đó; cách xử lý 4 ngôn ngữ (chữ Nhật, Trung, Hàn dài ngắn khác tiếng Anh); có bám brand IKO không; bàn giao cho dev thế nào.

---

## 5. What Changed (Điều đã thay đổi)

**Nói gì:** 5 thay đổi:
1. **Card và menu theo nhóm:** thay danh sách link chữ dài bằng card nhóm theo tác vụ, thêm tab menu, mỗi mục có ảnh minh họa, nên đến đúng công cụ với ít bước hơn
2. **Lộ trình rõ cho mỗi phép tính:** progress bar cho thấy các bước phía trước; chọn sản phẩm bằng hình ảnh theo đặc điểm riêng của từng loại, nên chọn chính xác hơn
3. **Form dẫn dắt thay vì làm ngợp:** chia 3 vùng (gợi ý nhập, nhập liệu, điều hướng), kiểm tra lỗi tức thì, checkbox để chỉ hiện ô nhập liên quan. Nút "IKO Mechatronics Product Line Specs" được làm lại và đưa ra chỗ dễ thấy.
4. **Sẵn sàng cho mobile:** catalog dạng card co giãn trên màn nhỏ, thay cho bảng cũ
5. **Gương mặt cho thương hiệu:** thêm mascot để tăng nhận diện và cho user thêm lý do đăng ký

**Ý nghĩa:** Đối chiếu với 3 vấn đề (suy luận riêng, trang không ghi):

| Vấn đề | Thay đổi giải nó |
|---|---|
| 01 Quá nhiều chữ | 1 (card có ảnh), 3 (form chia vùng), 4 (catalog dạng card) |
| 02 Quá nhiều bước | 1 (menu theo nhóm, tab) |
| 03 Không có trợ giúp | 2 (progress bar, chọn bằng hình), 3 (kiểm tra lỗi tức thì, chỉ hiện ô liên quan) |

Thay đổi 5 (mascot) không giải vấn đề nào ở trên. Nó phục vụ mục tiêu thương hiệu và đăng ký.

**Trang không có thông tin về:** trade-off của từng thay đổi; mascot có phù hợp với một thương hiệu kỹ thuật Nhật không, khách hàng có đồng ý ngay không; mobile có được dùng nhiều không (kỹ sư thường dùng desktop).

---

## 6. Final design of the main screens (Thiết kế cuối)

**Nói gì:** Chỉ có ảnh các màn chính.

**Ý nghĩa:** Phần trình diễn kết quả hình ảnh.

**Trang không có thông tin về:** đây là màn nào; ảnh trước và sau có đặt cạnh nhau không.

---

## Bức tranh tổng

Mạch của trang: **Bối cảnh → 3 vấn đề → Câu hỏi thiết kế → Design system → 5 thay đổi → Màn cuối.**

**Điểm mạnh:** dự án thật cho khách hàng; designer duy nhất trong team 10 người; có design system; vấn đề và giải pháp nối khớp với nhau.

**Chỗ yếu:** **thiếu nhiều phần so với POD và Tikop**: không có research, không có vai trò chi tiết, không có lý do quyết định, không có trade-off, không có kết quả, không có bài học. Site đã launch chưa cũng không nói.

## Câu dễ bị hỏi vặn

1. 3 vấn đề tìm ra bằng cách nào? Có nói chuyện với kỹ sư dùng site không?
2. Site mới đã launch chưa? Có số liệu trước và sau không?
3. Làm việc với khách hàng Nhật qua BrSE thế nào? Có bị bác ý tưởng nào không?
4. Xử lý 4 ngôn ngữ trong design system ra sao?
5. Vì sao thêm mascot cho site kỹ thuật? Khách hàng phản ứng thế nào?
6. Đã đánh đổi gì? Có ý tưởng nào phải bỏ vì giới hạn kỹ thuật không?
7. Bàn giao cho 6 developer thế nào, có kiểm tra lại bản build không?
8. Nếu làm lại bạn sẽ làm khác điều gì?
