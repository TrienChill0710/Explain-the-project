# Bàn giao: dựng theme Grace trên ConvertCore (30/12/2026)

Đọc file này đầu tiên khi mở folder ở máy khác. Sau đó đọc `CLAUDE.md`, `PLAN.md`, `LESSONS.md`.

## 1. Đang ở đâu
- Mục tiêu: dựng 5 theme design (Grace, Velyn, Zest, Concept tech, Hyper Nexvo) thành theme thật trên ConvertCore. Đang làm theme đầu tiên: **Grace** (design tên Impulse).
- **Trang Home đã xong và đang chạy**: https://template-grace.mixc.co
- **Đang dừng để người dùng duyệt Home.** Người dùng đã nói: xem Home xong mới làm các trang khác.
- Người dùng muốn: trả lời tiếng Việt ngắn gọn; giống design 100 %; dùng ảnh của prototype; chấm qua các vòng đến 9-10/10; phần nào Web Builder không hỗ trợ thì làm theo quy tắc trong folder.

## 2. Mở ở máy mới
0. Gói chia làm 2 zip vì GitHub giới hạn 100 MB mỗi file. Giải nén **cả hai vào cùng một chỗ**, ra một folder `theme-from-design/`:
   ```
   unzip theme-from-design-20261230-1-tool.zip
   unzip theme-from-design-20261230-2-anh-design.zip
   ```
1. Cần: Google Chrome, Python 3.9 trở lên, mạng vào được `cc-dev.mixc.co` và `*.mixc.co`.
2. `bash setup.sh`
3. Tạo file `.env` trong folder này (không có trong gói vì chứa mật khẩu), rồi `chmod 600 .env`:
   ```
   CC_EMAIL=...            # tài khoản webbase (dựng theme)
   CC_PW=...
   CC_BASE=https://cc-dev.mixc.co
   CR_OUT=out
   TFD_ROOT=.
   CC_MERCHANT_EMAIL=...   # tài khoản merchant thường, chỉ dùng ở bước thử Apply
   CC_MERCHANT_PW=...
   ```
   Mật khẩu có ký tự đặc biệt thì bọc trong dấu nháy đơn.
4. Tool tự đăng nhập và lưu phiên ở `out/state.json`.
5. Thử: `build/load_home.sh` phải in `live: grace-v... on both devices`; `build/round.sh` phải ra 0 section không đạt.

Nói với Claude Code: "Đọc HANDOFF.md rồi làm tiếp".

## 3. Shop thiết kế
| | |
|---|---|
| Shop | `template-grace` (storefront 10335771), là shop duy nhất được ghi, khai trong `data/target.json` |
| Theme | `shop_theme` 2080325 |
| Sản phẩm | 10 món demo, 2 bộ sưu tập `daily-staples`, `just-in`; id ở `data/grace/shop_products.json` |
| Sao lưu trước khi sửa | `data/grace/backup/` (Home và theme SwiftWatch cũ) |

Đã đổi trên shop: màu, font, thẻ sản phẩm, header, Home, footer; thêm sản phẩm và bộ sưu tập. Không đụng thư viện theme (90), không publish vào thư viện, không sửa code storefront.
Còn 8 sản phẩm tên "(cũ) ..." đang **ẩn**: bản tạo lần đầu bị sai thứ tự. Chưa xoá, chờ người dùng đồng ý.

## 4. Các file dựng
| File | Việc |
|---|---|
| `build/home.py` | sinh header, 10 section Home, footer thành JSON của Web Builder (`build/grace/*.json`) |
| `build/grace.css`, `build/grace.js` | phần hình và hiệu ứng, nằm trong 1 block "HTML code" ở header |
| `build/theme.py` | màu, font, thẻ sản phẩm |
| `build/load_home.sh` | dựng + nạp + chờ cả desktop lẫn mobile nhận bản mới |
| `build/round.sh`, `build/round_int.sh` | chấm giao diện / chấm thao tác, 2 cỡ cùng lúc |
| `build/pair.py` | ghép ảnh design và shop cạnh nhau |
| `build/products.py`, `publish_collections.py`, `stock_order.py`, `reorder_by_age.py` | sản phẩm demo |
| `build/step2/` | các thử nghiệm chứng minh mẹo CSS/JS chạy được |

Cách viết CSS: `#id-section` và `$id-block` được đổi thành selector; mọi giá trị tự thêm `!important`, trừ khi ghi `!normal` (dùng cho giá trị mà animation cần thay đổi).

## 5. Kết quả Home
- Giao diện: 13 section x 2 cỡ (1440, 390) = 26/26 đạt, thấp nhất 91 (header desktop), đa số 97-100. Số đầy đủ: `report/grace-home/score_*.txt`.
- Thao tác: 19/19 đạt, trong đó 3 ca chấp nhận có lý do. Ca thứ 20 của design không làm gì nên bỏ qua.
- Ảnh cạnh nhau: `report/grace-home/giao-dien/index.html`, `report/grace-home/thao-tac/index.html`.

### Chỗ chưa giống design, và lý do
| Chỗ | Lý do |
|---|---|
| Header ghi "USD", design ghi "Vietnam (USD $)" | khối chọn tiền tệ hiện dữ liệu thật của shop |
| Menu điện thoại mở mục con thành trang riêng có nút quay lại, design xổ tại chỗ | cách chạy của ConvertCore; muốn đổi phải sửa code storefront |
| Dưới footer có thêm khối liên hệ của ConvertCore | nền tảng tự gắn vào mọi shop, chỉ đổi được màu |
| Dấu "\|" ở footer đậm hơn | nằm chung chuỗi chữ của khối ngôn ngữ |

### Giả định đã tự đặt (người dùng có thể đổi)
- Link trong menu và footer trỏ tạm vào `/collections/all`, `/pages/our-story`, `/pages/contact-us`, `/pages/faqs`; chưa kiểm các trang này có đủ trên shop.
- 5 mục cuối của menu (Log in, Sustainability, Garment Care, Find a Store, Customer Care) chỉ hiện trên điện thoại, giống design; trong editor vẫn thấy cả.
- Mô tả sản phẩm demo là chữ tạm.

### Biết là còn nợ
- Tablet 768-991px (design không có cỡ này): dùng được, nhưng hàng icon mạng xã hội trong menu xếp chưa đều.
- Số block: Home 100 (trần 178), header 23 (trần 55, vượt mức khuyên 19), footer 42.
- Chưa mở Home trong editor Web Builder để thử sửa từng khối bằng tay.

## 6. Việc tiếp theo
1. Người dùng duyệt Home; sửa theo góp ý.
2. Collection, Product (gồm The Daya Maxi), Our Story: xem `spec/grace/*.json`, làm theo vòng lặp trong `CLAUDE.md`.
3. Các trang còn lại theo `PLAN.md`.
4. Thử Apply bằng tài khoản merchant thường.
5. Thêm 1 mục mới, **trạng thái tắt**, vào thư viện 90. Chạy `tools/library_guard.py check` trước và sau. Phải hỏi người dùng trước khi publish hoặc bật.
6. Làm tiếp 4 theme còn lại.

## 7. Bẫy đã gặp
Xem `LESSONS.md` (tool cũng tự nhắc khi chấm). Quan trọng nhất:
- Nạp xong đừng mở trang ngay: shop sẽ lưu cache lại bản cũ. `load_home.sh` đã tự chờ.
- Kệ sản phẩm luôn xếp món mới tạo lên trước, bỏ qua thứ tự sắp tay.
- Bộ sưu tập tạo bằng API phải được bật trên kênh bán, không thì trang trả 404.
- Máy chấm vừa sửa 3 lỗi (header/footer nằm trong `display:contents`, khung hình nhấp nháy, nút bấm biến mất sau khi bấm); đã chạy lại `tools/selftest.py`, đạt hết.
