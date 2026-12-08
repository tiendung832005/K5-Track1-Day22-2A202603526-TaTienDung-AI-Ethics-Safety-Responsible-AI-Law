# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

> Bài tập 2 làm một mình; phần B chỉ rút kết luận từ hai case HR, không đại diện cho thảo luận liên ngành của một bàn.

- Bàn số: Không áp dụng — làm một mình theo hướng dẫn bài lab
- Thành viên và ngành: Tạ Tiến Dũng — HR / tuyển dụng (tự làm; không có thành viên khác)

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Tạ Tiến Dũng) | Cao — quyết định sàng lọc có thể ảnh hưởng trực tiếp cơ hội việc làm; iTutorGroup và Mobley v. Workday cho thấy rủi ro loại hồ sơ tự động / theo thuật toán [1][2]. | Mất cơ hội việc làm; EEOC nêu hơn 200 ứng viên đủ điều kiện bị iTutorGroup loại vì tuổi, còn Workday là cáo buộc chưa được xác nhận [1][2]. | Chưa công bố; giả thuyết decision logic/model. iTutorGroup có ngưỡng tuổi được lập trình; hồ sơ Workday nêu công cụ sàng lọc thuật toán [1][2]. | Đề xuất: recruiter kiểm tra hồ sơ bị loại trước khi từ chối, có quyền ghi đè; kiểm toán tỷ lệ theo nhóm và cho ứng viên yêu cầu xem xét. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Chưa thể so sánh ngành vì bài làm một mình chỉ có HR. HR có high stakes cao vì sàng lọc ảnh hưởng trực tiếp cơ hội việc làm. | iTutorGroup — EEOC nêu hơn 200 ứng viên đủ điều kiện bị loại vì tuổi trong vụ kiện được dàn xếp; Mobley v. Workday — nguyên đơn cáo buộc sàng lọc bất lợi [1][2]. |
| Harm nào hay lặp lại? | Mất cơ hội việc làm xuất hiện trong cả hai case; độ chắc chắn khác nhau: EEOC nêu hơn 200 ứng viên iTutorGroup bị loại vì tuổi, còn con số Workday là lời trình bày của nguyên đơn. | iTutorGroup (EEOC, 2023); Mobley v. Workday (SHRM, 2026) [1][2]. |
| Layer nào hay bắt đầu lỗi? | Chưa thể kết luận chung vì cả hai nguồn không công bố kiến trúc. Chỉ có thể nói decision logic/model là giả thuyết; không khẳng định lỗi machine learning. | iTutorGroup — phần mềm được lập trình tự loại theo tuổi; Mobley v. Workday — cáo buộc về công cụ sàng lọc thuật toán [1][2]. |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | HR cần kiểm tra và quyền ghi đè trước khi tự động từ chối; nên có kiểm toán chênh lệch theo nhóm và kênh phản hồi ứng viên. Đây là khuyến nghị dựa trên rủi ro, không phải mô tả quy trình hiện tại của hai công ty. | iTutorGroup — phần mềm tự động loại hơn 200 ứng viên; Mobley v. Workday — cáo buộc về sàng lọc ứng viên [1][2]. |
