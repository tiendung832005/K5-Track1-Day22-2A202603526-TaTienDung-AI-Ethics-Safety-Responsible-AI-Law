# 4 · Case study 2 — Mobley v. Workday: cáo buộc phân biệt đối xử trong sàng lọc ứng viên AI

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Workday, Inc. · công cụ sàng lọc ứng viên dựa trên thuật toán/AI được Workday cung cấp cho nhà tuyển dụng. Hồ sơ tòa gọi đây là công cụ sàng lọc ứng viên dựa trên thuật toán [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Vụ kiện tại Tòa án Liên bang Khu vực Bắc California, Hoa Kỳ; Derek Mobley khởi kiện năm 2023. Hồ sơ tòa ngày 06/03/2026 ghi các cáo buộc về sàng lọc ứng viên dựa trên thuật toán; SHRM tường thuật vụ kiện ngày 01/07/2026 [1][2]. |
| 3. AI được dùng để làm gì | Sàng lọc, xếp hạng hoặc đề xuất ứng viên trong quy trình tuyển dụng của khách hàng Workday. Vụ kiện cáo buộc công cụ ảnh hưởng đến cơ hội của ứng viên thuộc các nhóm được bảo vệ [1][2]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Mobley cáo buộc công cụ tuyển dụng của Workday phân biệt đối xử theo tuổi, chủng tộc và khuyết tật; Workday phủ nhận cáo buộc. Đây là vụ kiện và các cáo buộc, không phải kết luận rằng hệ thống đã gây ra phân biệt đối xử. |
| 5. Số liệu có nguồn | Mobley cho biết từ năm 2017 ông bị bỏ qua ở hơn 100 việc làm tại các công ty sử dụng Workday; ông cho rằng một số lần từ chối nhanh hoặc giữa đêm là tự động [2]. Đây là lời trình bày của nguyên đơn, không phải số vụ từ chối đã được tòa xác nhận là do AI gây ra. |
| 6. Nguồn | [1] “Order Granting Motion for Leave to File Amicus Brief and Granting in Part and Denying in Part Motion to Dismiss and Strike,” Document 267 · U.S. District Court, Northern District of California · 06/03/2026 · [GovInfo, hồ sơ tòa PDF](https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-00770/pdf/USCOURTS-cand-3_23-cv-00770-13.pdf).<br>[2] Roy Maurer, “The Workday AI Lawsuit Is a Wake-Up Call for HR” · SHRM · 01/07/2026 · [bài viết](https://www.shrm.org/topics-tools/news/technology/workday-ai-lawsuit-wake-up-call-hr). |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** hồ sơ tòa xác nhận vụ kiện và các cáo buộc về công cụ sàng lọc ứng viên dựa trên thuật toán [1]. SHRM ghi nhận Mobley nói ông bị bỏ qua ở hơn 100 việc làm và tin một số lần từ chối là tự động [2]. Các nguồn này không xác nhận AI gây ra từng lần từ chối; Workday phủ nhận cáo buộc [2].<br>**Nhận định của tôi:** nếu hệ thống sàng lọc sai lệch và kết quả không được kiểm tra, ứng viên có thể mất cơ hội trước khi recruiter xem hồ sơ; đây là rủi ro cần kiểm chứng, không phải sự thật đã được nguồn xác nhận.<br>**Chưa có bằng chứng:** số ứng viên thực sự bị ảnh hưởng, số lần Mobley bị một công cụ Workday từ chối, tỷ lệ lỗi theo nhóm, dữ liệu/kiến trúc hệ thống và kết luận có căn cứ trong các nguồn đã dẫn về việc AI gây ra các từ chối. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi công cụ Workday sàng lọc hoặc xếp hạng hồ sơ và nhà tuyển dụng dùng kết quả để quyết định ai được xem xét tiếp [1]. Nếu bộ lọc là cổng loại trước khi recruiter xem hồ sơ thì rủi ro mất cơ hội cao; nguồn không mô tả quy trình cụ thể của từng khách hàng. |
| 2. Stakeholder bị ảnh hưởng | Ứng viên, đặc biệt các nhóm được nêu trong cáo buộc (theo tuổi, chủng tộc và khuyết tật); nhà tuyển dụng sử dụng công cụ; Workday với vai trò nhà cung cấp. |
| 3. Failure mode | Thiên lệch (bias / fairness) — nguyên đơn cáo buộc sàng lọc ảnh hưởng bất lợi theo tuổi, chủng tộc và khuyết tật [1][2]. Chưa có phán quyết cuối cùng xác nhận lỗi. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: model / decision logic, vì vụ kiện nhắm đến công cụ sàng lọc dựa trên thuật toán [1]; hồ sơ công khai được trích dẫn không giải thích cách chấm điểm, dữ liệu huấn luyện hoặc quy trình triển khai. |
| 5. Harm xảy ra là gì? | Ứng viên: mất cơ hội việc làm là tác hại được nguyên đơn cáo buộc; Mobley nói ông bị bỏ qua ở hơn 100 việc làm nhưng các nguồn dẫn không chứng minh từng lần do công cụ gây ra [2]. Nhà tuyển dụng: nguy cơ loại ứng viên phù hợp và đối mặt với trách nhiệm pháp lý nếu cáo buộc được chứng minh. Workday: chịu chi phí và rủi ro pháp lý của vụ kiện; công ty phủ nhận cáo buộc [2]. |
| 6. Harm lens | Opportunity loss (mất cơ hội việc làm); rủi ro pháp lý và uy tín với nhà tuyển dụng / nhà cung cấp. |
| 7. Severity | Cao (đánh giá rủi ro, không phải kết luận của tòa): nếu công cụ gây ra việc bỏ qua ứng viên, lời trình bày về hơn 100 cơ hội việc làm cho thấy tác hại có thể lặp lại và ảnh hưởng trực tiếp cơ hội nghề nghiệp [2]. |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | SHRM ghi hơn 100 việc làm là lời trình bày của một nguyên đơn, không phải số người bị ảnh hưởng hay số lần AI gây từ chối đã được xác nhận [2]. Không có mẫu số, tỷ lệ theo nhóm, xác nhận nguyên nhân cho từng hồ sơ hoặc kết luận cuối cùng; do đó chưa thể đánh giá Scale, Probability hay Frequency. |
