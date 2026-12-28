# Tikop — Goal Based Saving: giải thích từng section

Nguồn: https://www.toannguyendesign.cv/work/tikop-goal-based-saving/

| Mục | Nội dung |
|---|---|
| Vai trò | UX Designer, UI Designer |
| Thời gian | 04/2025 – 05/2025 |
| Đơn vị | UX Foundation · khóa Psychology in UX Design |
| Lĩnh vực | Fintech / Tiết kiệm cá nhân, Mobile App |
| Công cụ | Figma, Notion, Maze |
| Tagline | Biến việc tiết kiệm một lần thành thói quen, từ thử thách 50.000đ tới mục tiêu cá nhân |

Cách đọc: mỗi section có 3 phần. **Nói gì** là nội dung trên trang. **Ý nghĩa** là giải thích. **Trang không có thông tin về** là những chỗ trang không ghi, dễ bị hỏi vặn. Phần nào là suy luận riêng thì có ghi rõ.

---

## 1. Overview (Tổng quan)

**Nói gì:** Tikop là app tài chính ra mắt năm 2020, hơn 1,5 triệu người dùng, cho phép bắt đầu tiết kiệm từ 50.000đ, nhắm tới người mới xây thói quen. Có 4 sản phẩm: Tiết kiệm, Đầu tư, Vàng, Bảo hiểm. **Brief là giả định**: Tikop chuyển từ tiết kiệm truyền thống sang tiết kiệm theo mục tiêu (đặt mục tiêu, theo dõi tiến độ, giữ động lực). Dự án nhóm 4 designer tại UX Foundation.

**Ý nghĩa:** Đây là **dự án học tập**, không phải dự án làm cho Tikop. Trang nói rõ điều này, và đó là điểm cần nhớ khi trình bày: tránh để người nghe tưởng đây là sản phẩm thật đã ra mắt.

**Trang không có thông tin về:** Tikop có liên quan hay góp ý gì không (gần như chắc là không, vì brief là giả định).

---

## 2. Who We Designed For (Thiết kế cho ai)

**Nói gì:** Chỉ có 1 ảnh persona, nội dung trong ảnh chia 4 nhóm:

| Nhóm | Đặc điểm |
|---|---|
| Chân dung | Người trẻ, thu nhập ổn định; bắt đầu quan tâm tới tiết kiệm nhưng chưa có thói quen; quan tâm lãi suất |
| Thói quen chi tiêu & hiểu biết tài chính | Chưa có kế hoạch tài chính; hiểu biết tài chính hạn chế; thích đơn giản, ngại phức tạp |
| Hành vi dùng app | Có tài khoản ngân hàng và ví điện tử (Momo, Zalopay); thích giao diện đơn giản, dễ dùng; thích được hướng dẫn |
| Tư duy & động lực | Dễ bỏ cuộc nếu không thấy tiến độ rõ ràng; thích linh hoạt, ngại ràng buộc và hành động lớn; thiếu tự tin, không biết chọn gì |

Tóm lại: người trẻ có tiền, muốn tiết kiệm nhưng chưa biết bắt đầu, sợ phức tạp, dễ bỏ cuộc.

**Ý nghĩa:** Mỗi đặc điểm ứng với một quyết định phía sau (suy luận riêng, trang không ghi):
- "Ngại ràng buộc và hành động lớn", "chưa có thói quen" → **Decision 01** (thử thách nhỏ 50.000đ, 15 ngày)
- "Dễ bỏ cuộc nếu không thấy tiến độ" → **Decision 02** (streak, badge, bình nước đầy dần)
- "Hiểu biết hạn chế", "không biết chọn gì", "thích được hướng dẫn" → **Decision 03** (app tính sẵn kế hoạch)

Lưu ý: Decision 01 mô tả persona là người "hay tiêu hết tiền, khó tích lũy tài sản", nhưng ảnh persona không ghi ý này.

**Trang không có thông tin về:** tuổi, nghề, mức thu nhập cụ thể; persona dựng từ dữ liệu nào (5 người test hay giả định); vì sao persona "quan tâm lãi suất" mà thiết kế lại không nhấn vào lãi suất.

---

## 3. What Was Getting In The Way (Điều gì đang cản trở)

**Nói gì:** Phương pháp: **Heuristic Evaluation**, rồi **usability test với 5 người dùng thật** qua Google Meet. Mỗi buổi có 3 kịch bản, 1 người phỏng vấn, 1 người hỗ trợ. Phát hiện chia thành 4 nhóm:

| # | Nhóm | Vấn đề |
|---|---|---|
| 01 | Discoverability (dễ tìm) | Tính năng tiết kiệm chính bị chìm giữa nội dung Home; không tìm thấy chi tiết gói, lịch sử chuyển tiền, tổng tiền tiết kiệm |
| 02 | Comprehension (dễ hiểu) | Phải tự tính lãi và phí để so sánh gói; từ "tái tục", "tích lũy" quá chuyên môn hoặc dễ hiểu sai |
| 03 | Orientation (định hướng) | Không rõ bước ký hợp đồng nằm ở đâu trong flow; không biết thoát màn nạp tiền thế nào |
| 04 | Learnability (dễ học) | Lần sau user có tự tạo khoản tiết kiệm mới, tự tính lãi được không? (trang đặt thành câu hỏi) |

**Ý nghĩa:** Phần "chẩn đoán" trên app Tikop hiện tại. Mỗi nhóm lỗi dẫn tới một hướng giải sau đó (suy luận riêng, trang không ghi):
- Comprehension (phải tự tính) → **Decision 03** (app tính giùm)
- Rào cản bắt đầu, sợ cam kết → **Decision 01** (thử thách nhỏ)
- Learnability, duy trì → **Decision 02** (gamification)

**Trang không có thông tin về:** 5 người test được chọn thế nào; 3 kịch bản cụ thể là gì; mỗi lỗi gặp ở bao nhiêu người. Nhóm 04 chỉ là câu hỏi, không phải phát hiện có bằng chứng.

---

## 4. My Role (Vai trò)

**Nói gì:** UX & UI Designer trong nhóm 4 người, từ research tới prototype đã test.
- **Research:** làm Heuristic Evaluation và vòng usability test đầu, nhóm insight (làm cùng nhóm)
- **Define:** chuyển insight thành câu hỏi HMW và hướng giải (làm cùng nhóm)
- **Design:** **tự dẫn dắt** thiết kế **thử thách tiết kiệm 15 ngày**, cửa vào giúp người mới có khoản tiết kiệm đầu tiên
- **Test:** chạy unmoderated usability test trên Maze (làm cùng nhóm)

**Ý nghĩa:** Phần riêng của designer là **thử thách 15 ngày** (Decision 01). Decision 02, 03 có thể do người khác trong nhóm phụ trách chính. Khi trình bày nên nói rõ ranh giới này.

**Trang không có thông tin về:** ai làm chính Decision 02 (gamification) và Decision 03 (goal-based saving).

---

## 5. Decision 01: Make the first saving almost effortless

**Nói gì:**
- **Vấn đề:** persona hay tiêu hết tiền; sản phẩm tiết kiệm có từ ngữ lạ, có hợp đồng, đòi cam kết trước khi user có lý do để tin
- **Giải pháp:** bắt đầu nhỏ và ngắn: **thử thách 15 ngày từ 50.000đ, 2 ngày nạp 1 lần**. Giai đoạn 1–3 dạy user cách Tikop và việc tiết kiệm hoạt động, rồi tăng dần thời gian và số tiền.
- **HMW:** "How might we lower early barriers for users to begin saving easily?"
- **Nguyên tắc:** "Lower the cost of the first step, then raise the bar gradually."
- **Trade-off:** số tiền ban đầu thấp, giá trị kinh doanh ngắn hạn ít, thêm một lớp (thử thách) trước sản phẩm chính. Chấp nhận vì với persona này, rào cản lớn nhất là **bắt đầu**, không phải số tiền.
- **Bằng chứng:** 2 câu của người test: chi phí bắt đầu thấp, dễ tham gia; thích vì rút tiền linh hoạt.

**Ý nghĩa:** Chuyển một quyết định tài chính đáng sợ thành một việc "thử chơi". Đây là phần designer làm chính, nên là phần nên kể sâu nhất.

**Trang không có thông tin về:** vì sao chọn 15 ngày và 2 ngày/lần; giai đoạn 1–3 cụ thể là gì. Lưu ý: một câu trích dẫn ghi "14 day" trong khi thiết kế là 15 ngày, dễ bị bắt lỗi.

---

## 6. Decision 02: Keep users coming back after day one

**Nói gì:**
- **Vấn đề:** user thiếu động lực để tiếp tục, không có cách dễ để ghi nhận kết quả
- **Giải pháp:** dựa trên **Hook Model**:
  - Phần thưởng sau mỗi lần nạp
  - **Streak**: 1 streak = làm đủ việc của 1 ngày. Lỡ lần đầu khôi phục miễn phí, sau đó tốn 20 coin, nhờ vậy coin có công dụng rõ ràng
  - **Badge** theo mốc: hoàn thành thử thách cho người mới, nạp liên tục, thành viên lâu năm
  - **Bình nước đầy dần** để thấy tiến độ
  - Mini game: puzzle kiểu 2048 trong lúc chờ giao dịch, "Pig Gift Box" sau mỗi lần nạp, "Vòng quay may mắn" mỗi ngày
- **HMW:** "How might we strengthen motivation to keep consistent saving habits?"
- **Nguyên tắc:** "Reward the habit, not just the balance."
- **Trade-off:** gamification trong app tài chính dễ thấy thiếu nghiêm túc; user có thể nạp vì streak chứ không vì mục tiêu. Giải bằng cách giữ phần thưởng nhỏ, gắn với hành động tiết kiệm thật, và tiến độ tiết kiệm vẫn là thông tin chính.
- **Bằng chứng:** thích badge, giống Duolingo; game 2048 thú vị nhưng muốn vuốt và chơi được như game thật.

**Ý nghĩa:** Áp **tâm lý học hành vi** (đúng tên khóa học Psychology in UX). Phần trade-off cho thấy designer biết giới hạn đạo đức của gamification.

**Trang không có thông tin về:** coin kiếm bằng cách nào; có đo được user quay lại nhiều hơn không.

---

## 7. Decision 03: Do the maths for the user

**Nói gì:**
- **Vấn đề:** thao tác phức tạp và từ ngữ tài chính làm user quá tải lúc ra quyết định, vì phải tự tính lãi và phí để so sánh
- **Giải pháp:** **tiết kiệm theo mục tiêu mở khóa sau thử thách 15 ngày**. Có sẵn các hành trình tiết kiệm và **kế hoạch gợi ý được tính theo mục tiêu** của user, hiển thị thành một hành trình tích lũy rõ ràng.
- **HMW:** "How might we reduce cognitive overload during decision-making?"
- **Nguyên tắc:** "Users choose the goal; the product handles the calculation."
- **Trade-off:** kế hoạch tính sẵn lấy bớt quyền kiểm soát của người muốn tự đặt số. Vẫn để gợi ý làm mặc định, ưu tiên số đông đang bị quá tải.
- **Bằng chứng:** "hũ tiền" trực quan, thấy được tiền nạp và lãi; **4/5 người test** đánh giá công cụ tính là tốt, cần thiết, hữu ích, dễ hiểu.

**Ý nghĩa:** User chỉ cần trả lời "muốn để dành cho việc gì", phần công thức để app lo. Đây là decision duy nhất có số liệu (4/5).

**Trang không có thông tin về:** công thức tính cụ thể (chỉ có ảnh); user muốn tự chỉnh số thì làm ở đâu.

---

## 8. Across The Product (Toàn bộ sản phẩm)

**Nói gì:** 2 flow chính cùng các hoạt động thưởng: **thử thách cho người mới**, rồi **tiết kiệm theo mục tiêu ngắn hạn** khi user đã tự tiết kiệm được. Các phần con đều chỉ có ảnh: Saving challenges, Short-term goal-based saving, Wrap-up by period (tổng kết theo kỳ), Feed & home widget.

**Ý nghĩa:** Cho thấy hành trình đầy đủ: người mới vào bằng thử thách → quen rồi chuyển sang mục tiêu → có tổng kết và widget để quay lại.

**Trang không có thông tin về:** Wrap-up và Feed & home widget làm gì (không có chữ giải thích).

---

## 9. Testing The Prototype (Test prototype)

**Nói gì:** 5 buổi unmoderated usability test trên Maze, theo cùng quy trình với vòng đầu. Chỉ có ảnh.

**Ý nghĩa:** Đóng vòng: research → design → test lại. Kết quả test nằm ở section tiếp theo.

**Trang không có thông tin về:** chỉ số của Maze (tỉ lệ hoàn thành, thời gian, misclick…).

---

## 10. What I'd Do Differently (Nếu làm lại)

**Nói gì:** Lỗi tìm ra khi test:
- **Lỗi 1:** user bỏ qua **tần suất nạp**. Một người nghĩ nạp 50K mỗi ngày thì tổng là 700K.
- **Lỗi 2:** user tưởng **chỉnh được độ dài thử thách** ("Có làm thử thách dài hơn được không?").
- Thêm: gói tích lũy không được nhắc tới trước đó; user không mong thấy badge ở chỗ đó; chọn nhiều ngày nạp gây rối.

Cách sửa nếu làm lại:
1. Hiện **tổng tiền**, không chỉ số tiền mỗi lần: "50.000đ × 8 lần nạp = 400.000đ"
2. Độ dài cố định thì trình bày như **thông tin**, không như ô chỉnh được, kèm 1 dòng giải thích vì sao là 15 ngày
3. Giới thiệu **gói tích lũy** ngay đầu flow
4. Đưa **badge** về màn kết quả sau khi nạp, nơi user thực sự đạt được
5. Thay chọn ngày bằng **preset** như "2 ngày một lần"

**Ý nghĩa:** Phần này cho thấy designer biết tự phản biện: chỉ ra lỗi trong chính thiết kế của mình và đưa cách sửa cụ thể. Lỗi 1, 2 rơi đúng vào **thử thách 15 ngày**, phần designer phụ trách.

**Trang không có thông tin về:** có kịp sửa và test lại không (tiêu đề "would do" cho thấy là chưa).

---

## 11. What Tikop Taught Me (Bài học)

**Nói gì:**
1. **Trong tài chính, rõ ràng đi trước thú vị:** gamification kéo user quay lại, nhưng lỗi trên Maze lại đến từ việc tính sai tổng và hiểu sai độ dài thử thách
2. **Tâm lý học là công cụ, dùng có trách nhiệm:** Hook Model xây thói quen, nhưng mục tiêu là giúp user tiết kiệm nhiều hơn, không phải giữ họ trong app lâu hơn
3. **Chia việc, chung câu chuyện:** 4 designer mỗi người một flow; flow thử thách phải chuyển mượt sang goal-based saving, nên thống nhất insight, thuật ngữ, pattern từ sớm quan trọng không kém màn của riêng mình

**Ý nghĩa:** Bài học 1 nối với section 10. Bài học 2 nối với trade-off của Decision 02. Bài học 3 nói về làm việc nhóm.

---

## Bức tranh tổng

Mạch của trang: **Bối cảnh (brief giả định) → Persona → Research (heuristic + 5 người test) → 4 nhóm lỗi → Vai trò → 3 quyết định → Toàn bộ sản phẩm → Test lại trên Maze → Tự phản biện → Bài học.**

**Điểm mạnh:** quy trình UX đầy đủ nhất trong 4 dự án (research → design → test → sửa); dùng tâm lý học có lý do; có phần tự phản biện.

**Chỗ yếu:** dự án học tập, brief giả định; persona chỉ là ảnh; số liệu chỉ có 4/5; ranh giới phần việc cá nhân trong nhóm 4 người chưa thật rõ ở Decision 02, 03.

## Câu dễ bị hỏi vặn

1. Đây là dự án thật hay bài tập? Tikop có tham gia không?
2. Trong nhóm 4 người, phần nào là của riêng bạn?
3. Vì sao 15 ngày, 2 ngày nạp một lần, 50.000đ?
4. Câu trích dẫn ghi 14 ngày, thiết kế là 15 ngày, cái nào đúng?
5. Gamification có làm app tài chính kém tin cậy không? Bạn kiểm chứng thế nào?
6. Kết quả Maze cụ thể ra sao (tỉ lệ hoàn thành, thời gian)?
7. Persona dựng từ dữ liệu gì?
8. Lỗi tần suất nạp nằm trong flow của bạn, sao lúc thiết kế không thấy?
