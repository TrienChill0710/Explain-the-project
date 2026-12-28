# PrintBase — POD AI: giải thích từng section

Nguồn: https://www.toannguyendesign.cv/work/printbase-pod-ai/

| Mục | Nội dung |
|---|---|
| Vai trò | Product Designer |
| Thời gian | 02/2026 – 04/2026 |
| Công ty | OpenCommerce Group |
| Lĩnh vực | E-commerce / Print-on-demand, AI Product, SaaS |
| Công cụ | Figma, Notion |
| Tagline | Giúp seller POD launch và test một ý tưởng trong dưới 1 giờ |

Cách đọc: mỗi section có 3 phần. **Nói gì** là nội dung trên trang. **Ý nghĩa** là giải thích. **Trang không có thông tin về** là những chỗ trang không ghi, dễ bị hỏi vặn. Phần nào là suy luận riêng thì có ghi rõ.

---

## 1. Overview (Tổng quan)

**Nói gì:** Cách làm POD truyền thống mất 5–7 ngày từ ý tưởng tới asset, nên việc kiểm chứng ý tưởng vừa rủi ro vừa tốn nguồn lực. POD AI giúp seller tự tạo asset và launch campaign trong dưới 1 giờ. Designer làm trải nghiệm end-to-end.

**Ý nghĩa:** Phần tóm tắt trong 10 giây: vấn đề gì, sản phẩm gì, vai trò mình là gì. Người đọc nào chỉ đọc phần này cũng phải hiểu dự án.

**Trang không có thông tin về:** "dưới 1 giờ" là mục tiêu hay kết quả đo thật. Câu chữ ("lets sellers launch…") khiến người đọc dễ hiểu là đã đạt được.

---

## 2. Why It Needed A Rethink (Vì sao phải làm lại)

**Nói gì:** 2 lý do:
- **01. Validating an idea was slow and risky:** mỗi ý tưởng mất 5–7 ngày, nên seller tốn thời gian và tiền trước khi biết nó có bán được không.
- **02. The first AI flow wasn't landing:** usability test với 3 người cho thấy họ không hiểu flow AI để làm gì, không hiểu các bước, không biết thao tác với giao diện.

**Ý nghĩa:** 2 lý do nằm ở 2 tầng khác nhau.
- Lý do 01 (tầng kinh doanh) trả lời câu **vì sao cần sản phẩm này**.
- Lý do 02 (tầng UX) trả lời câu **vì sao phải redesign nó**. Cụm "the first AI flow" cho thấy đã có một bản AI flow đầu tiên, test thì thấy hỏng. Designer không vẽ từ đầu mà làm lại bản đó.

Ba lỗi ở lý do 02 chính là thứ 3 quyết định phía sau giải quyết: live preview giúp hiểu mục đích, inline edit giúp biết thao tác ở đâu, prompt chat đáp ứng kỳ vọng về công cụ AI. Cách nối này là suy luận riêng.

**Trang không có thông tin về:** bản AI flow đầu tiên do ai làm và trông thế nào; 3 người test là ai (seller thật hay nội bộ), test theo kịch bản gì; con số 5–7 ngày lấy từ đâu.

---

## 3. The goal (Mục tiêu)

**Nói gì:** Biến POD AI thành **công cụ đầu tiên trên thị trường** dùng AI giải vấn đề cốt lõi của seller, đồng thời **giáo dục thị trường** POD về một cách làm campaign mới thay cho design cycle cũ.

**Ý nghĩa:** Đây là mục tiêu kinh doanh và chiến lược, không phải mục tiêu UX. Chữ "giáo dục thị trường" giải thích vì sao UX phải dễ hiểu tới mức đó: seller chưa từng dùng loại công cụ này, nên sản phẩm phải tự dạy họ cách dùng.

**Trang không có thông tin về:** chỉ số nào dùng để đo mục tiêu này; căn cứ cho chữ "đầu tiên trên thị trường".

---

## 4. What Was Getting In The Way (Điều gì đang cản trở)

**Nói gì:** 5 vấn đề cụ thể tìm ra từ bản AI flow đầu tiên:

| # | Vấn đề | Hiểu đơn giản |
|---|---|---|
| 1 | Steps without a visible purpose | Không hiểu sao phải upload artwork ở bước đó |
| 2 | Rules that didn't map to the storefront | Cài đặt character, pet rất trừu tượng vì không thấy người mua sẽ thấy gì |
| 3 | Too many options, most irrelevant | AI nhận diện quá nhiều thuộc tính, các card trông giống nhau |
| 4 | Editing in the wrong place | Muốn bấm vào card để sửa nhưng phải sửa ở sidebar, còn AI chat thì không ai thấy |
| 5 | A review step without a clear job | Ở bước Review layout, không biết phải làm gì |

**Ý nghĩa:** Đây là phần "chẩn đoán": chi tiết hóa 3 lỗi chung thành 5 lỗi theo từng bước. Đối chiếu với các decision (suy luận riêng, trang không ghi):
- Lỗi 1, 2, 5 → **Decision 01** (Live preview)
- Lỗi 3, 4 (phần sidebar) → **Decision 02** (Inline edit)
- Lỗi 4 (phần AI chat không ai thấy) → **Decision 03** (Prompt chat)

**Trang không có thông tin về:** lỗi 3 (AI sinh quá nhiều thuộc tính) cuối cùng được xử lý thế nào. Các decision nói về cách sửa option, không nói có giảm số option AI sinh ra hay không.

---

## 5. My Role (Vai trò)

**Nói gì:** 4 việc chia theo 3 giai đoạn:
- **Define:** cùng PM và CEO xác định giải pháp; cùng CSM và Data Analyst thu insight, làm research
- **Design:** biến insight thành flow 5 bước, live preview, inline edit, prompt edit
- **Deliver:** làm sát với engineer để build sản phẩm end-to-end

**Ý nghĩa:** Designer không chỉ vẽ UI mà tham gia từ lúc định nghĩa vấn đề tới lúc bàn giao. Việc làm trực tiếp với CEO cho thấy đây là dự án chiến lược.

**Trang không có thông tin về:** team có bao nhiêu designer; quyết định nào do designer đề xuất, quyết định nào do PM hay CEO chốt.

---

## 6. Main Flow (Flow chính)

**Nói gì:** 5 bước đi từ 1 artwork tới một campaign đã live và người mua cá nhân hóa được:
1. **Upload artwork:** AI quét để tìm phần người mua có thể tùy chỉnh
2. **Describe idea:** seller chọn người mua được đổi gì (ai xuất hiện, bao nhiêu người)
3. **Create options:** AI tạo bộ option, seller sửa trong giao diện giống storefront
4. **Review layout:** kiểm tra layout AI sinh ra cho từng lựa chọn của người mua
5. **Select product:** chọn sản phẩm, variant, mockup rồi launch

**Ý nghĩa:** "Bản đồ" của sản phẩm sau redesign. Ví dụ dễ hình dung (tự đặt ra, trang không có): artwork là 1 gia đình vẽ hoạt hình, người mua chọn số người, kiểu tóc, thú cưng… rồi in lên áo.

**Trang không có thông tin về:** flow này khác bản đầu tiên ở đâu (bản cũ có mấy bước, thứ tự thế nào).

---

## 7. Decision 01: Show the outcome of every step

**Nói gì:**
- **Vấn đề:** seller phải upload, cài rule, review layout mà không thấy người mua sẽ thấy gì
- **Giải pháp:** **Live preview** giống storefront thật, bật được ở mọi bước. Ở bước 2, mỗi lựa chọn ("Details only" hoặc "Count and details") hiện ngay option tương ứng trên preview. Ở bước 4, preview mô phỏng storefront tương tác được để thấy rule liên quan thế nào tới từng layout.
- **HMW:** "How might we help users comprehend the meaning of each step?"
- **Nguyên tắc:** "Let sellers see what their buyers will see."
- **Trade-off:** đổi concept flow gốc, tăng scope, trễ timeline; preview phải chính xác, nếu lệch so với storefront thật thì seller mất niềm tin
- **Vì sao vẫn làm:** helper text (chữ giải thích) đã thử và không giải quyết được khi test

**Ý nghĩa:** Quyết định quan trọng nhất của dự án: **cho xem thay vì giải thích**. Phần trade-off cho thấy designer hiểu cái giá phải trả, chứ không chỉ kể cái hay.

**Trang không có thông tin về:** timeline trễ bao lâu; helper text đã thử thế nào; sau khi có preview có test lại không.

---

## 8. Decision 02: Edit where sellers are already looking

**Nói gì:**
- **Vấn đề:** user muốn bấm vào card để sửa nhưng chỉ sửa được ở sidebar, nên thấy ngợp và bất ngờ
- **Giải pháp:** danh sách option hiển thị theo dạng storefront; tiêu đề, danh sách giá trị, từng giá trị, loại option đều **sửa ngay tại chỗ**
- **HMW:** "How might we simplify configuration and align it with sellers' natural behavior?"
- **Nguyên tắc:** "Keep the edit next to the thing being edited."
- **Trade-off:** nhiều trạng thái hơn (hover, focus, validation, empty, error); khó giữ card gọn mà vẫn giống storefront; option phức tạp hoặc có điều kiện không nhét vừa card, nên đưa vào advanced settings, nằm ngoài đường chính

**Ý nghĩa:** Thiết kế theo **mental model** của user (họ nghĩ bấm vào đâu thì sửa ở đó), thay vì theo cấu trúc dữ liệu của hệ thống.

**Trang không có thông tin về:** advanced settings nằm ở đâu, mở bằng cách nào; sidebar cũ có bị bỏ hẳn không.

---

## 9. Decision 03: Let sellers say what they want

**Nói gì:**
- **Vấn đề:** user kỳ vọng công cụ AI thì phải gõ prompt được, nhưng không nhận ra AI chat trong flow cũ
- **Giải pháp:** **AI chat bằng ngôn ngữ tự nhiên** để đổi loại option, sửa layout…
- **HMW:** "How might we leverage natural language to match users' expectations of an AI tool?"
- **Nguyên tắc:** "Match the interaction to what users expect from AI."
- **Trade-off:** prompt khó đoán hơn nút bấm; AI có thể hiểu sai; khó lần lại AI đã đổi gì; seller đứng trước ô trống không biết hỏi gì; có 2 cách làm cùng một việc nên hệ thống phải đồng bộ
- **Cách giảm rủi ro:** prompt chỉ là **đường tắt**, inline edit vẫn là cách sửa chính xác; mọi thay đổi do AI làm phải **thấy được trên preview và undo được**

**Ý nghĩa:** Phần **AI UX** rõ nhất: không để AI thay hết, con người vẫn kiểm soát được. Ba decision gắn với nhau: preview (01) là nơi kiểm tra kết quả của prompt (03).

**Trang không có thông tin về:** cách giải bài toán "ô trống" (có prompt gợi ý không); undo hoạt động cụ thể thế nào; làm sao để chat dễ thấy hơn bản cũ.

---

## 10. Across The Flow: Step 5, Select product

**Nói gì:** Seller chọn variant (màu, size), mặt in, sắp xếp mockup bằng kéo thả, rồi launch.

**Ý nghĩa:** Bước cuối, ít liên quan tới AI. Đưa vào để case study trọn flow, nhưng không coi là một "quyết định chính".

**Trang không có thông tin về:** bước này có redesign không hay giữ nguyên từ bản cũ.

---

## 11. Current Status (Hiện trạng)

**Nói gì:** Đã ra mắt seller ở dạng **trial**. Seller phản hồi tốt: thấy giải đúng pain point, flow dễ hiểu, dễ dùng. **Nhưng** chất lượng ảnh AI sinh ra chưa đủ tốt, chưa đạt kỳ vọng.

**Ý nghĩa:** Trung thực: **UX đã ổn, nhưng lõi AI còn yếu**. Nói rõ design giải được gì và không giải được gì.

**Trang không có thông tin về:** số seller tham gia trial; phản hồi thu bằng cách nào; số liệu nào (tỉ lệ hoàn thành flow, số campaign launch…).

---

## 12. What PrintBase Taught Me (Bài học)

**Nói gì:**
1. **Solve the right pain point, not just the screen:** UI đẹp trên một flow sai cũng không sửa được điều test đã chỉ ra
2. **In AI products, the core sets the ceiling:** design làm flow rõ ràng được, nhưng output AI kém thì vẫn không đạt kỳ vọng

**Ý nghĩa:** Bài học 1 nói về **phương pháp** (sửa tận gốc ở flow). Bài học 2 nối thẳng với Current Status: sản phẩm chưa thành công trọn vẹn vì chất lượng AI, không vì UX.

---

## Bức tranh tổng

Mạch của trang: **Vấn đề kinh doanh → Bản AI đầu tiên hỏng → 5 lỗi cụ thể → Vai trò → Flow mới → 3 quyết định (có trade-off) → Kết quả → Bài học.**

**Điểm mạnh:** mỗi decision đủ cấu trúc (vấn đề, HMW, nguyên tắc, trade-off); có tư duy AI UX (human-in-the-loop, undo, preview); trung thực về giới hạn.

**Chỗ yếu chung nhất:** không có số liệu định lượng. Chỉ có 5–7 ngày, dưới 1 giờ, 3 người test. Không có con số nào đo kết quả sau redesign.

## Câu dễ bị hỏi vặn

1. "Dưới 1 giờ" là mục tiêu hay đã đo được? Đo thế nào?
2. Bản AI flow đầu tiên do ai thiết kế? Bạn nhận lại nó hay tự làm?
3. 3 người test là ai? Vì sao chỉ 3 người?
4. Sau redesign có test lại không? Kết quả thế nào?
5. Vấn đề AI sinh quá nhiều option được xử lý ra sao?
6. Seller đứng trước ô chat trống thì sản phẩm giúp họ thế nào?
7. Undo hoạt động cụ thể ra sao?
8. Trial có bao nhiêu seller? Có chỉ số nào không?
9. Quyết định live preview làm trễ timeline bao lâu, ai đồng ý đánh đổi?
