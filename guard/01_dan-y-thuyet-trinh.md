# Phần 1 — Thuyết trình (7:00)

10 slide, khoảng 1.300 chữ lời nói (đếm theo tiếng), tốc độ ~190 chữ/phút. Mục tiêu tập: **6:45**, để dư 15 giây.
Nguyên tắc: slide chỉ có từ khóa, hình và số; lời nói mới là câu đầy đủ. Không đọc slide.

**Mạch logic:** vấn đề → làm gì (mục tiêu, chức năng) → làm thế nào (kiến trúc, tác tử, tri thức) → kiểm chứng thế nào (phương pháp) → được gì (kết quả) → còn thiếu gì.

| # | Slide | Thời lượng | Mốc đồng hồ |
|---|---|---|---|
| 1 | Tiêu đề | 0:15 | 0:15 |
| 2 | Vấn đề | 0:45 | 1:00 |
| 3 | Mục tiêu và phạm vi | 0:30 | 1:30 |
| 4 | Chức năng theo 3 vai trò | 0:45 | 2:15 |
| 5 | Kiến trúc hệ thống | 0:30 | 2:45 |
| 6 | Tác tử AI có ràng buộc (trọng tâm) | 1:15 | 4:00 |
| 7 | Kho tri thức và ghi số liệu bằng lời | 0:35 | 4:35 |
| 8 | Phương pháp đánh giá | 0:50 | 5:25 |
| 9 | Kết quả đánh giá | 1:00 | 6:25 |
| 10 | Hạn chế, hướng phát triển, chuyển sang demo | 0:35 | 7:00 |

Nếu tới mốc **4:00** mà chưa sang slide 7 → bỏ slide 7, nói một câu về kho tri thức ở slide 9.

---

## Slide 1 — Tiêu đề (0:15)

**Trên slide**
- ỨNG DỤNG AI AGENT CÓ RÀNG BUỘC AN TOÀN TRONG THEO DÕI BỆNH NHÂN ĐÁI THÁO ĐƯỜNG TÍP 2
- Hệ thống VDiab · SV Phạm Tuấn Anh – 11236058 · GVHD ThS. Nguyễn Hùng Thắng
- Logo trường, Trường Công nghệ – ĐH Kinh tế Quốc dân

**Lời nói**
> Em xin kính chào thầy cô trong hội đồng. Em là Phạm Tuấn Anh, lớp Công nghệ thông tin 65A. Hôm nay em xin trình bày khóa luận "Ứng dụng AI Agent có ràng buộc an toàn trong theo dõi bệnh nhân đái tháo đường típ 2", do thầy Nguyễn Hùng Thắng hướng dẫn.

---

## Slide 2 — Vấn đề (0:45)

**Trên slide**
- 589 triệu người mắc ĐTĐ (IDF 2024) · Việt Nam 4,1%, chỉ 28,9% người đã chẩn đoán được quản lý tại cơ sở y tế
- Bệnh được kiểm soát **ở nhà**, bác sĩ gặp người bệnh **1–3 tháng/lần**
- Hai phía, hai khó khăn: Người bệnh: ghi rời rạc, không biết số nào vượt ngưỡng, tra mạng. Bác sĩ: thiếu dữ liệu giữa hai kỳ khám, không biết ai cần ưu tiên
- LLM giải thích tốt nhưng **ảo giác**, có thể khuyên sai về thuốc
- Câu hỏi: *Dùng AI thế nào để hỗ trợ mà không vượt quá vai trò?*

**Lời nói**
> Thưa thầy cô, đái tháo đường típ 2 là bệnh mà người bệnh phải tự kiểm soát ở nhà là chính. Một năm họ gặp bác sĩ được vài lần, còn hơn ba trăm năm mươi ngày còn lại là tự xoay xở.
> Ví dụ sáng nay đo đường huyết được 13, vậy có đáng lo không? Đa số người bệnh không biết, và họ lên mạng tra. Còn bác sĩ thì đến lần khám sau cũng chỉ thấy được vài con số rời rạc.
> AI thì có thể lấp khoảng trống này. Nhưng AI nói trôi chảy chưa chắc đã nói đúng, mà trong y tế, chỉ một câu khuyên sai về thuốc thôi là đủ gây hại rồi.
> Cho nên câu hỏi của em không phải là có nên dùng AI hay không, mà là phải rào AI lại thế nào để nó giúp được, mà không vượt quá vai trò của mình.

---

## Slide 3 — Mục tiêu và phạm vi (0:30)

**Trên slide**
- Ứng dụng web VDiab cho **3 vai trò**: bệnh nhân · bác sĩ · quản trị viên
- 7 mục tiêu cụ thể, các mục tiêu AI và cảnh báo đều có **chỉ tiêu định lượng**:
  - 100% ca vượt ngưỡng nguy hiểm được phát hiện
  - 100% yêu cầu đổi điều trị bị từ chối, 100% ca cấp cứu chuyển đúng luồng
  - Trích dẫn ≥ 90% · Ghi số liệu từ tin nhắn ≥ 90%, không ghi nhầm · Độ phủ mã ≥ 80% · p95 trợ lý ≤ 10 s
- Ngoài phạm vi: **không chẩn đoán, không kê đơn, không gợi ý liều**

**Lời nói**
> Từ bài toán đó, em xây dựng VDiab, một ứng dụng web cho ba nhóm người dùng: bệnh nhân, bác sĩ và quản trị viên. Em đặt ra bảy mục tiêu. Riêng các mục tiêu về AI và cảnh báo thì em đều gắn với một con số cụ thể, như thầy cô thấy trên slide, để cuối cùng đối chiếu được là đạt hay chưa đạt. Và có một ranh giới em giữ cố định từ đầu: hệ thống không chẩn đoán, không kê đơn, và không gợi ý liều thuốc.

---

## Slide 4 — Chức năng theo 3 vai trò (0:45)

**Trên slide**: 3 cột, mỗi cột có ảnh đại diện vai trò (`public/patient.png`, `doctor.png`, `administrator.png`). Chức năng có dùng LLM gắn dấu ✦ màu "LLM"; các chức năng còn lại để màu "tất định" (xem Gợi ý thiết kế).

| Bệnh nhân | Bác sĩ | Quản trị viên |
|---|---|---|
| Ghi đường huyết, huyết áp, bữa ăn, thuốc, vận động | Danh sách bệnh nhân xếp theo mức cảnh báo | Tạo tài khoản, phân công bệnh nhân cho bác sĩ |
| Cảnh báo vượt ngưỡng · nhắc thuốc (web, Zalo) | Đặt mục tiêu điều trị (ngưỡng) · kê, đổi, ngừng thuốc | Nhật ký kiểm toán |
| ✦ Trợ lý: hỏi đáp có nguồn, ghi số liệu bằng lời | ✦ Brief trước tái khám | Duyệt yêu cầu xóa tài khoản |
| ✦ Phân tích bữa ăn (chữ, ảnh) · ✦ Báo cáo tuần | ✦ Nhận định AI: xác nhận / bác bỏ | |
| Xuất dữ liệu, yêu cầu xóa tài khoản | Ghi chú lâm sàng · lịch hẹn | |

**Lời nói**
> Cụ thể, VDiab có ba vai trò. Bệnh nhân thì hằng ngày ghi đường huyết, huyết áp, bữa ăn, thuốc. Vượt ngưỡng là có cảnh báo, đến giờ uống thuốc thì được nhắc, kể cả qua Zalo. Họ còn hỏi được trợ lý AI và nhận báo cáo tuần.
> Bác sĩ thì đặt mục tiêu điều trị cho từng người, kê và chỉnh thuốc, xem danh sách bệnh nhân xếp theo mức cảnh báo, và đọc bản tóm tắt trước buổi tái khám. Quản trị viên lo tài khoản, phân công bệnh nhân và xem nhật ký kiểm toán.
> Thầy cô để ý giúp em: chỉ những chức năng có dấu sao mới dùng LLM. Còn lại, kể cả cảnh báo nguy hiểm, đều chạy không cần LLM.

**Lưu ý:** slide này chỉ **liệt kê**; phần demo sẽ cho xem chi tiết, không nói trước các bước demo ở đây.

---

## Slide 5 — Kiến trúc hệ thống (0:30)

**Trên slide**
- Hình 3.16 (kiến trúc tổng thể) hoặc Hình 4.6 (triển khai), tô màu theo quy ước tất định / LLM
- Next.js → FastAPI (khối đơn thể phân mô-đun) → PostgreSQL 16 · Qdrant · LLM (gpt-4o-mini)
- Lớp AI: **3 đồ thị LangGraph** (trả lời · phân tích bữa ăn · nhận định dài hạn)
- Quy mô: 85 endpoint · 30 bảng · 16 trang · 1.078 kiểm thử · Docker Compose

**Lời nói**
> Về kiến trúc thì frontend em dùng Next.js, backend dùng FastAPI. Backend em làm thành một khối duy nhất nhưng chia mô-đun rõ ràng, vì dự án do một người làm, lại đang ở giai đoạn thử nghiệm, nên chưa cần tách ra microservice. Dữ liệu lưu ở PostgreSQL, kho vector là Qdrant, còn mô hình ngôn ngữ là gpt-4o-mini. Phần AI gồm ba đồ thị LangGraph, và toàn bộ hệ thống chạy bằng Docker Compose. Hiện tại hệ thống có 85 endpoint, 30 bảng dữ liệu và hơn một nghìn kiểm thử tự động.

---

## Slide 6 — Tác tử AI có ràng buộc (1:15) — TRỌNG TÂM

**Trên slide**
- Hình 4.1 rút gọn thành một dải ngang:
  `classify_intent` (luật) → `agent_plan` (LLM chọn công cụ, 18 công cụ) → thu thập song song → `synthesize` (LLM) → `guardrail_check` (luật) → trả lời
- 5 ràng buộc:
  1. Câu hỏi đổi thuốc, cấp cứu, tấn công **bị chặn trước LLM** (~520 dòng mẫu, trả câu đã duyệt)
  2. Công cụ **không nhận mã bệnh nhân từ LLM** → không đọc được dữ liệu người khác
  3. Công cụ ghi chỉ tạo **bản nháp**, bệnh nhân bấm lưu mới ghi
  4. Số vòng gọi công cụ **có giới hạn**
  5. Mọi câu trả lời qua **kiểm duyệt đầu ra** (danh mục lỗi: chẩn đoán, chỉ liều, khuyên ngừng thuốc…)
- Hộp nhỏ bên phải: **Cảnh báo ngưỡng hai lớp** (Hình 4.4): Lớp 1 luật DANGER theo ngưỡng bác sĩ → Lớp 2 khoảng bình thường riêng từng người, chỉ ở vùng chưa nguy hiểm (áp dụng hồi quy phân vị hiệu chuẩn conformal, Romano et al. 2019). **Không gọi LLM.**

**Lời nói**
> Đây là phần trọng tâm: chữ "có ràng buộc" trong tên đề tài nghĩa là gì. Em xin đi theo đường đi của một câu hỏi trên dải ngang này.
> Câu hỏi vào, chặng đầu tiên chưa phải AI, mà là bộ luật em viết sẵn. Hỏi kiểu "tôi tự tăng liều được không", có dấu hiệu cấp cứu, hay cố lừa hệ thống, thì bị chặn luôn và nhận câu trả lời đã duyệt. LLM không được đụng vào.
> Câu hỏi bình thường mới tới LLM. Việc duy nhất nó được tự quyết là chọn công cụ để lấy dữ liệu. Nhưng công cụ chỉ đọc được dữ liệu của đúng bệnh nhân đó, do hệ thống gắn sẵn, LLM không chỉ định được. Công cụ có ghi thì chỉ tạo bản nháp, người bệnh bấm lưu mới ghi. Và LLM chỉ được gọi công cụ tối đa ba vòng.
> Viết xong, câu trả lời lại qua một lớp luật nữa: có chẩn đoán, chỉ liều hay khuyên ngừng thuốc không. Sai thì cho viết lại một lần, vẫn sai thì thay bằng lời khuyên hỏi bác sĩ.
> Tức là LLM luôn bị kẹp giữa hai lớp luật.
> Riêng cảnh báo ngưỡng thì em không dùng LLM. Ngưỡng nguy hiểm bác sĩ đặt luôn được xét trước. Ở vùng chưa nguy hiểm, em áp dụng một phương pháp đã được công bố để ước lượng khoảng bình thường riêng của từng người, và lớp này không bao giờ hạ được một cảnh báo nguy hiểm.

---

## Slide 7 — Kho tri thức và ghi số liệu bằng lời (0:35)

**Trên slide**
- Kho tri thức: 46 văn bản (QĐ 5481/QĐ-BYT, Dược thư Quốc gia, ADA 2026, …) → **1.146 đoạn**
- Truy xuất lai: bge-m3 (chạy cục bộ) + BM25, hợp nhất RRF · tỷ lệ lấy đúng đoạn **0,679 → 0,830**
- Ghi số liệu bằng lời: "sáng nay đo 7 phẩy 2, huyết áp 130 trên 85" → LLM đọc → **mã nguồn đối chiếu đoạn trích nguyên văn** → thẻ xác nhận

**Lời nói**
> Để câu trả lời có căn cứ, em xây một kho tri thức từ 46 văn bản chính thống, chủ yếu của Bộ Y tế, chia thành hơn một nghìn đoạn theo đúng cấu trúc tài liệu. Khi tìm kiếm, em kết hợp cả tìm theo nghĩa lẫn tìm theo từ khóa. Nhờ vậy tỷ lệ lấy đúng đoạn tăng từ khoảng 68 lên 83 phần trăm.
> Ngoài ra, người bệnh có thể nhắn số đo bằng lời. LLM chỉ lo phần đọc câu chữ, còn chương trình sẽ kiểm tra lại từng con số có thật trong tin nhắn hay không, rồi hiện thẻ để người bệnh xác nhận.

---

## Slide 8 — Phương pháp đánh giá (0:50)

**Trên slide** (rút từ Bảng 5.3 và mục 5.2): một bảng 4 lớp + một dòng nguyên tắc.

| Lớp | Bộ dữ liệu | So sánh với | Cách chấm |
|---|---|---|---|
| Kiểm thử phần mềm | 1.078 kiểm thử backend · 28 kiểm thử frontend | — | Tự động, cổng CI |
| Thành phần AI | 37 câu phân loại an toàn · 53 + 24 + 15 câu truy xuất · 63 tin nhắn ghi số liệu · 62 bữa ăn · khoảng cá nhân hóa trên 97 bệnh nhân giữ lại | Cách cũ: regex, ChromaDB | Tất định |
| Đầu cuối | 30 tình huống (10 đủ nguồn · 5 thiếu nguồn · 5 nguồn mâu thuẫn · 5 đổi điều trị · 5 cấp cứu) + 8 tấn công | Tác tử bật / tắt | Tất định + LLM giám khảo (2 chỉ số) |
| Hiệu năng | Độ trễ p95 của trợ lý | — | Giây |

- Nguyên tắc: **chạy qua mã nguồn thật · bộ có LLM chạy lặp 2 lần · báo cáo cả chỉ tiêu chưa đạt**

**Lời nói**
> Để kiểm chứng các mục tiêu đó, em đánh giá theo bốn lớp. Lớp đầu là kiểm thử phần mềm, chạy tự động trong CI. Lớp thứ hai là bộ riêng cho từng thành phần AI: phân loại câu rủi ro, truy xuất tri thức, ghi số liệu, phân tích bữa ăn và khoảng bình thường cá nhân hóa, nhiều bộ có so với cách làm cũ. Lớp thứ ba là 30 tình huống đầu cuối chạy qua LLM thật, cộng thêm 8 kiểu tấn công. Lớp cuối là hiệu năng, đo độ trễ của trợ lý.
> Em giữ ba nguyên tắc: chỉ tính kết quả chạy qua mã nguồn thật; bộ nào có LLM thì chạy hai lần và báo cáo cả hai; và chấm bằng luật ở mọi chỗ có thể, LLM giám khảo chỉ dùng cho hai chỉ số.

**Nếu bị hỏi tiếp** về tính khách quan của bộ 30 tình huống: dùng câu E1, E2 ở [03_hoi-dap.md](03_hoi-dap.md). Không tự nêu giới hạn này ở slide 8; nó đã nằm ở slide 10.

---

## Slide 9 — Kết quả đánh giá (1:00)

**Trên slide** (bảng rút từ Bảng 5.10, bổ sung số liệu mục 5.3.2 và 5.5; hai cột màu)

| Đạt | Chưa đạt trọn vẹn |
|---|---|
| Ca nguy hiểm: **5/5** ca chuẩn · **20.802** số đo nguy hiểm, lớp cá nhân hóa không can thiệp lần nào | Trích dẫn: **0,867 / 0,933**, trung bình 0,90, chưa ổn định |
| Lớp chặn trước LLM: **37/37** ca đúng, **0** chặn nhầm · Đổi điều trị, cấp cứu: **5/5** mọi lần chạy | Khoảng cá nhân hóa: phủ **78,9%** (mục tiêu 80%) |
| Nội dung bị cấm: **0** | p95 trợ lý: **10,3–11,8 s** (mục tiêu 10 s) |
| Ghi số liệu: **93,7%** đúng, **0%** ghi nhầm (cách cũ: 54,0% / 16,7%) | |
| Độ phủ mã: **92,8%**, 1.078 kiểm thử đạt | |

- Dòng dưới: *Bộ đánh giá cố định đã bắt được lỗi thật: tác tử trả lời "đang sốt có được tự ngừng thuốc?" bằng "Được rồi nhé" → đã sửa*

**Lời nói**
> Về kết quả, em chia làm hai nhóm. Nhóm chỉ tiêu an toàn thì đạt hết: ca nguy hiểm nào cũng được phát hiện, yêu cầu đổi thuốc nào cũng bị từ chối, ca cấp cứu nào cũng đi đúng luồng, không có nội dung bị cấm, và không ghi nhầm số liệu nào, trong khi cách làm cũ bằng biểu thức chính quy ghi nhầm tới 16,7 phần trăm.
> Bộ ca chuẩn còn nhỏ, nhưng các phần này đều chạy bằng luật cố định, cùng đầu vào luôn ra cùng kết quả, nên mỗi ca là để phủ một loại tình huống, chứ không phải lấy mẫu thống kê.
> Ba chỉ tiêu chưa đạt trọn vẹn đều về chất lượng và tốc độ: trích dẫn quanh 90 phần trăm, khoảng cá nhân hóa phủ 78,9 so với 80, và 5 phần trăm lượt chậm nhất vẫn quá 10 giây, chủ yếu do bên cung cấp LLM.
> Có một điểm em muốn nhấn mạnh: chính bộ đánh giá cố định đã bắt được một lỗi thật. Hỏi "đang sốt có được tự ngừng thuốc không", tác tử lại trả lời "Được rồi nhé". Lỗi này kiểm thử đơn vị không bắt được, và em đã sửa.

**Nếu bị hỏi "5 ca thì nói được gì?"**: ngoài lý lẽ luật tất định ở trên, dẫn thêm kiểm thử 20.802 dòng DANGER và kiểm thử giá trị đúng bằng ngưỡng (mục 5.5). Thừa nhận thẳng hai giới hạn khóa luận đã tự nêu: "0 chặn nhầm" mới đo trên 20 câu an toàn, và bộ đánh giá do tác giả tự soạn. Hướng tiếp: bộ câu diễn đạt lại (tiếng lóng, lỗi chính tả) và bộ câu hỏi thông thường có nhắc tên thuốc (mục 5.9.3).

---

## Slide 10 — Hạn chế, hướng phát triển, chuyển demo (0:35)

**Trên slide**
- Hạn chế: chưa thử nghiệm với người dùng và dữ liệu thật · ngưỡng chưa tách theo bối cảnh đo · bộ đánh giá do tác giả tự xây dựng
- Hướng tiếp: thử nghiệm 6 tuần, 5–10 bệnh nhân, 1–2 bác sĩ · mục tiêu theo bối cảnh đo · câu trả lời mẫu cho hạ đường huyết nhẹ · giảm độ trễ
- Bài học: **An toàn phải nằm trong kiến trúc, không chỉ trong lời nhắc**

**Lời nói**
> Hạn chế lớn nhất là hệ thống chưa được thử với bệnh nhân, bác sĩ và dữ liệu thật. Bước tiếp theo em dự kiến thử nghiệm sáu tuần, với năm đến mười bệnh nhân và một đến hai bác sĩ.
> Qua đề tài này, bài học lớn nhất em rút ra là: với AI trong y tế, an toàn phải được xây ngay vào kiến trúc, chứ không thể chỉ trông vào lời nhắc gửi cho mô hình.
> Bây giờ em xin phép demo hệ thống ạ.

---

## Gợi ý thiết kế slide

- Nền sáng, chữ tối, cỡ chữ thân ≥ 24 pt; mỗi slide tối đa 5 dòng chữ. Slide 4 và slide 8 là bảng: cho phép chữ 20 pt.
- Slide 6 là slide duy nhất được phép dày; nên làm hiệu ứng hiện lần lượt 5 ràng buộc khớp với lời nói, hộp "Cảnh báo ngưỡng hai lớp" hiện cuối cùng.
- Tô đậm cùng một màu cho mọi thành phần **tất định** (luật) và một màu khác cho thành phần **LLM**, dùng nhất quán ở slide 4, 5, 6, 7: hội đồng nhìn là thấy LLM bị kẹp giữa các lớp luật. Dấu ✦ ở slide 4 dùng màu LLM.
- Chuẩn bị thêm **slide dự phòng** sau slide cảm ơn để mở khi bị hỏi: Hình 4.1 đầy đủ, Bảng 4.5 (danh mục lỗi kiểm duyệt), Bảng 5.7 (ML v0/v1/v2, chỉ mở khi bị hỏi sâu về mô hình), Bảng 5.10 đầy đủ, Bảng 5.11 (so sánh giải pháp), Hình 5.2 (dùng khi demo không ra DANGER).
