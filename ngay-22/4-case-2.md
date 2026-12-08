# 4 · Case study 2 — Hệ thống phỏng vấn video bằng AI của HireVue

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | HireVue · nền tảng phỏng vấn video và xếp hạng ứng viên bằng AI |
| 2. Thời gian, địa điểm / bối cảnh | Công bố 03/2020 (HireVue ứng dụng AI từ năm 2014) · Mỹ · Hơn 800 doanh nghiệp sử dụng nền tảng để sàng lọc sinh viên mới tốt nghiệp và vị trí đầu vào |
| 3. AI được dùng để làm gì | Phân tích video trả lời phỏng vấn qua camera (20–25 phút/video) dựa trên từ ngữ, câu cú, biểu cảm khuôn mặt và sắc điệu giọng nói để chấm điểm và xếp hạng phẩm chất ứng viên gửi nhà tuyển dụng |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra khiếu nại và phản ứng chính sách: sinh viên (như Sarah Ali tại ĐH Duke trượt 7/8 vòng phỏng vấn) không biết AI đánh giá mình hay lý do bị loại; Trung tâm Bảo mật Tin tức Điện tử gửi đơn yêu cầu Ủy ban Thương mại Liên bang (FTC) điều tra HireVue vì dùng "thuật toán bí mật, chưa được kiểm chứng"; bang Illinois ban hành luật buộc thông báo và xin phép ứng viên |
| 5. Số liệu có nguồn | 800 doanh nghiệp sử dụng dịch vụ của HireVue [1] · Khoảng 1 triệu ứng viên được HireVue phỏng vấn cứ mỗi 90 ngày (và khoảng 1 triệu sinh viên trong năm theo CEO Kevin Parker) [1] · 20 đến 25 phút là thời lượng một video phỏng vấn được AI phân tích [1] · 7 lời từ chối trên 8 bài phỏng vấn qua HireVue của sinh viên Sarah Ali (ĐH Duke) [1] |
| 6. Nguồn | [1] Hiểm họa tương lai: AI không chỉ lấy mất việc làm của con người, nó còn trực tiếp ngăn người lao động tìm việc · Báo VietNamNet · 08/03/2020 · https://vietnamnet.vn/hiem-hoa-tuong-lai-ai-khong-chi-lay-mat-viec-lam-cua-con-nguoi-no-con-truc-tiep-ngan-nguoi-lao-dong-tim-viec-i41529.html |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo VietNamNet [1]): HireVue có 800 doanh nghiệp khách hàng và phỏng vấn khoảng 1 triệu ứng viên mỗi 90 ngày; AI phân tích biểu cảm khuôn mặt, giọng nói, từ ngữ trong video 20–25 phút để chấm điểm; Trung tâm Bảo mật Tin tức Điện tử đã đề nghị FTC điều tra và bang Illinois ban hành luật riêng. **Nhận định của tôi:** việc dùng biểu cảm khuôn mặt và sắc điệu giọng nói để đánh giá năng lực làm việc khi ứng viên không được báo trước và không được xem bảng điểm tạo ra rào cản thiếu minh bạch cho người mới ra trường. **Chưa có bằng chứng:** nguồn không nêu rõ bao nhiêu trong 800 doanh nghiệp bật tính năng AI (CEO chỉ nói "một số nhỏ"), không có số liệu tỷ lệ sai sót của thuật toán và chưa có kết luận điều tra của FTC. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Thuật toán AI phân tích biểu cảm khuôn mặt, ngữ điệu và từ ngữ trong video phỏng vấn 20–25 phút để chấm điểm sàn gửi nhà tuyển dụng **trước khi** quyết định loại hay chọn sinh viên mới tốt nghiệp [1] |
| 2. Stakeholder bị ảnh hưởng | Sinh viên mới tốt nghiệp / ứng viên thực tập (không biết tiêu chí đánh giá của AI); cố vấn hướng nghiệp đại học; doanh nghiệp sử dụng dịch vụ và HireVue |
| 3. Failure mode | Thiên lệch (Bias / fairness) và Tin AI quá mức (Over reliance) — có căn cứ: các học giả tại ĐH Princeton và tổ chức Upturn hoài nghi cơ sở khoa học của việc suy đoán năng lực từ biểu cảm khuôn mặt/giọng nói, còn đơn khiếu nại gọi đây là "thuật toán bí mật, chưa được kiểm chứng" [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Model và Giao diện (UX), vì nguồn [1] mô tả mô hình suy đoán phẩm chất từ biểu cảm chưa được kiểm chứng, đồng thời quy trình không thông báo cho ứng viên biết AI đang chấm điểm hay chia sẻ bảng điểm cho họ |
| 5. Harm xảy ra là gì? | Ứng viên / sinh viên: bị đánh giá thiếu minh bạch, mất cơ hội thực tập và việc làm đầu đời mà không rõ nguyên nhân (đã xảy ra với sinh viên như Sarah Ali bị từ chối 7/8 lần; đồng thời phát sinh nguy cơ xâm phạm dữ liệu sinh trắc học khuôn mặt và giọng nói) [1]. Cố vấn đại học: lúng túng khi hỗ trợ sinh viên [1]. HireVue và nhà tuyển dụng: đối mặt rủi ro pháp lý từ đơn yêu cầu FTC điều tra (đã xảy ra) [1] |
| 6. Harm lens | Opportunity loss · Privacy loss · Dignity loss |
| 7. Severity | Cao — nguồn [1] cho thấy hệ thống ảnh hưởng trực tiếp đến cơ hội việc làm đầu đời của sinh viên, dẫn tới đơn yêu cầu FTC điều tra vì cung cấp dịch vụ "bất công và dối trá" và buộc bang Illinois ban hành luật kiểm soát |
| 8. Scale | 800 doanh nghiệp sử dụng nền tảng HireVue và khoảng 1 triệu ứng viên được phỏng vấn mỗi 90 ngày theo CEO Kevin Parker trong nguồn [1] (lưu ý chỉ "một số nhỏ" trong 800 doanh nghiệp dùng tính năng chấm điểm AI) |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Khoảng 1 triệu lượt phỏng vấn mỗi 90 ngày trên toàn nền tảng HireVue [1]; riêng tần suất đánh giá sai thì chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity, Scale (800 doanh nghiệp, 1 triệu ứng viên/90 ngày) và tần suất vận hành chung được dẫn từ nguồn [1]. Probability ghi `Chưa đủ dữ liệu để đánh giá` vì nguồn không công bố tỷ lệ phần trăm ứng viên bị thuật toán đánh giá sai |
