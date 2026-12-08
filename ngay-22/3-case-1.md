# 3 · Case study 1 — iTutorGroup: phần mềm tuyển gia sư tự động loại hồ sơ theo tuổi

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup, Inc. và các công ty liên kết · phần mềm nhận đơn ứng tuyển gia sư trực tuyến. Nguồn mô tả phần mềm tự động áp dụng quy tắc tuổi; không xác nhận có mô hình machine learning. |
| 2. Thời gian, địa điểm / bối cảnh | Hồ sơ tuyển gia sư làm việc từ xa tại Hoa Kỳ; phần mềm được lập trình vào năm 2020 theo vụ kiện EEOC. EEOC khởi kiện năm 2022; vụ kiện được dàn xếp năm 2023. |
| 3. AI được dùng để làm gì | Phần mềm xử lý đơn ứng tuyển và tự động loại một số ứng viên dựa trên tuổi. Đây là quyết định thuật toán tham gia tuyển dụng; nguồn không nói hệ thống dùng machine learning. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | EEOC cáo buộc phần mềm được lập trình để tự loại ứng viên nữ từ 55 tuổi và nam từ 60 tuổi. Công ty dàn xếp vụ kiện; các cáo buộc được giải quyết bằng dàn xếp, không phải kết luận sau phiên xử về nội dung. |
| 5. Số liệu có nguồn | Hơn 200 ứng viên đủ điều kiện tại Hoa Kỳ bị tự động loại vì tuổi, theo EEOC [1].<br>$365.000 là khoản dàn xếp dành cho các ứng viên bị tự động loại, không phải số tiền bồi thường cho mỗi người [1].<br>Ngưỡng được EEOC nêu: nữ từ 55 tuổi, nam từ 60 tuổi [1]. |
| 6. Nguồn | [1] “iTutorGroup to Pay $365,000 to Settle EEOC Discriminatory Hiring Suit” · U.S. Equal Employment Opportunity Commission (EEOC) · 11/09/2023 · [trang EEOC](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit) · [bản lưu Internet Archive](https://web.archive.org/web/20230922025159id_/https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit). |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** EEOC thông báo vụ kiện đã được dàn xếp; thông cáo nêu phần mềm tự loại hơn 200 ứng viên đủ điều kiện và khoản dàn xếp $365.000 [1]. Thông cáo quy kết việc lập trình và phân biệt tuổi cho cáo buộc trong vụ kiện, không phải phán quyết sau xét xử.<br>**Nhận định của tôi:** một bộ lọc dùng tuổi trực tiếp có thể tước cơ hội việc làm trước khi recruiter xem hồ sơ; đây là đánh giá rủi ro dựa trên cách bộ lọc được mô tả.<br>**Chưa có bằng chứng:** tổng số hồ sơ đã xử lý, tỷ lệ loại theo từng nhóm, thời gian mỗi lần loại, cách triển khai kỹ thuật và hệ thống có học máy hay không. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Ngay khi ứng viên nộp đơn gia sư và phần mềm tự áp dụng ngưỡng tuổi trước khi recruiter xem hồ sơ. |
| 2. Stakeholder bị ảnh hưởng | Ứng viên nữ từ 55 tuổi và nam từ 60 tuổi; recruiter tuyển gia sư; iTutorGroup; học viên có thể mất cơ hội học với gia sư đủ năng lực. |
| 3. Failure mode | Thiên lệch (bias / fairness): theo cáo buộc được mô tả trong thông cáo EEOC, phần mềm loại ứng viên theo ngưỡng tuổi khác nhau theo giới [1]. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: model / decision logic, vì EEOC nói phần mềm được lập trình để tự loại theo tuổi [1]. Nguồn không công bố kiến trúc, nên chưa thể khẳng định lỗi ở mô hình machine learning. |
| 5. Harm xảy ra là gì? | Ứng viên: hơn 200 người đủ điều kiện bị loại khỏi cơ hội tuyển dụng vì tuổi theo EEOC [1] (được nêu trong vụ kiện và dàn xếp). Recruiter: nguy cơ không được xem hồ sơ phù hợp do bộ lọc tự động. Học viên: EEOC nêu họ mất cơ hội học với gia sư giàu kinh nghiệm [1]. Công ty: đã phải dàn xếp với khoản $365.000 và chịu các biện pháp khắc phục được nêu trong thông cáo [1]. |
| 6. Harm lens | Opportunity loss (mất cơ hội việc làm); giảm khả năng tiếp cận dịch vụ học tập; financial / legal harm với tổ chức. |
| 7. Severity | Cao: hơn 200 ứng viên đủ điều kiện bị loại khỏi cơ hội việc làm vì tuổi theo thông cáo EEOC [1]. Đây là đánh giá mức độ tác hại được mô tả, không phải xác định trách nhiệm sau phiên xử. |
| 8. Scale | Hơn 200 ứng viên đủ điều kiện tại Hoa Kỳ [1]. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | EEOC nêu số ứng viên bị loại và khoản dàn xếp [1], nhưng không nêu tổng hồ sơ làm mẫu số để tính xác suất, cũng không cho biết số lần / khoảng thời gian mỗi đợt loại để tính tần suất. |
