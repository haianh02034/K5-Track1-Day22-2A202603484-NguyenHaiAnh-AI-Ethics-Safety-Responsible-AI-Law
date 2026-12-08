# 3 · Case study 1 — Hệ thống lọc CV tự động (ATS) và AI đánh giá ứng viên "chặn cửa" người tìm việc

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Hệ thống quản lý ứng viên (ATS) và các công cụ AI lọc hồ sơ, chấm điểm phỏng vấn video tại doanh nghiệp |
| 2. Thời gian, địa điểm / bối cảnh | Công bố 06/2025 (cùng các khảo sát năm 2025) · Việt Nam, Mỹ và châu Âu · Doanh nghiệp dùng AI và ATS sàng lọc CV, phỏng vấn tự động |
| 3. AI được dùng để làm gì | Tự động quét CV, trích xuất từ khóa, đối chiếu với mô tả công việc (JD), chấm điểm và loại hồ sơ điểm thấp trước khi nhân sự xem; chấm điểm phỏng vấn video |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra tình trạng ứng viên có kinh nghiệm phù hợp (như kỹ sư Duy Khánh tại TP.HCM, Tùng Dương, Huyền My) bị loại ngay từ vòng hồ sơ do sai định dạng, thiếu từ khóa hoặc có khoảng trống việc làm trên 6 tháng; nhiều doanh nghiệp thừa nhận mất ứng viên phù hợp |
| 5. Số liệu có nguồn | 88% trong hơn 2.200 lãnh đạo doanh nghiệp tại Mỹ và châu Âu thừa nhận từng để mất ứng viên phù hợp vì bị AI đánh rớt (nghiên cứu GS. Joe Fuller, Trường Kinh doanh Harvard) [1] · 70% tổ chức từng gặp tình huống AI đánh giá sai ứng viên (McKinsey) [1] · Hơn 30% ứng viên bỏ dở buổi phỏng vấn vì không thể nói chuyện với robot [1] · 28% doanh nghiệp tại Việt Nam đã dùng AI trong tuyển dụng (Navigos Group) [1] |
| 6. Nguồn | [1] Khó tìm việc vì bị AI 'chặn cửa' · Báo VnExpress · 05/06/2025 · https://vnexpress.net/kho-tim-viec-vi-bi-ai-chan-cua-4891975.html |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo VnExpress [1]): 88% trong hơn 2.200 doanh nghiệp khảo sát từng mất ứng viên phù hợp vì AI đánh rớt; 70% tổ chức từng gặp AI đánh giá sai; hơn 30% ứng viên bỏ dở phỏng vấn robot; thuật toán thường loại CV sai định dạng hoặc có khoảng trống việc làm trên 6 tháng. **Nhận định của tôi:** việc phụ thuộc vào bộ lọc từ khóa và ngưỡng tự động trước khi con người đọc CV khiến ứng viên giỏi nhưng trình bày khác khuôn mẫu bị tước cơ hội mà không biết lý do. **Chưa có bằng chứng:** bài báo không công bố tỷ lệ ứng viên tại Việt Nam bị loại oan bởi ATS hay ngưỡng điểm cụ thể của từng doanh nghiệp. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Hệ thống ATS/AI tự động quét, chấm điểm và loại bỏ CV có định dạng khác chuẩn, thiếu từ khóa hoặc khoảng trống việc làm trên 6 tháng **trước khi** chuyên viên tuyển dụng xem hồ sơ [1] |
| 2. Stakeholder bị ảnh hưởng | Ứng viên tìm việc (người không trực tiếp vận hành ATS); chuyên viên tuyển dụng (HR); doanh nghiệp tuyển dụng |
| 3. Failure mode | Thiên lệch (Bias / fairness) và Tin AI quá mức (Over reliance) — có căn cứ: thuật toán tự động loại hồ sơ có khoảng trống làm việc trên 6 tháng bất kể lý do hoặc do dữ liệu huấn luyện mang thiên kiến [1], còn HR tin vào bộ lọc tự động để loại CV trước khi đọc |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Giao diện (UX) và System message / grounding (quy tắc lọc cứng nhắc theo từ khóa, định dạng và ngưỡng 6 tháng), vì nguồn [1] không công bố kiến trúc hệ thống nhưng mô tả lỗi đến từ việc không đọc được định dạng ảnh/cột và loại theo một tiêu chí đơn lẻ |
| 5. Harm xảy ra là gì? | Ứng viên: bị loại oan từ vòng đầu, mất cơ hội phỏng vấn và việc làm dù đủ năng lực, gây hụt hẫng tâm lý (đã xảy ra với nhân vật trong bài và hơn 30% ứng viên bỏ dở phỏng vấn robot) [1]. Doanh nghiệp và HR: bỏ lỡ nhân sự phù hợp dù đang thiếu người (đã xảy ra với 88% doanh nghiệp khảo sát) [1] |
| 6. Harm lens | Opportunity loss · Dignity loss |
| 7. Severity | Cao — nguồn [1] cho thấy ứng viên đủ năng lực bị từ chối liên tiếp ngay từ vòng hồ sơ, và 88% doanh nghiệp khảo sát từng để mất ứng viên phù hợp, tác động trực tiếp đến sinh kế và cơ hội nghề nghiệp |
| 8. Scale | Hơn 2.200 lãnh đạo doanh nghiệp tại Mỹ và châu Âu tham gia khảo sát (trong đó 88% từng mất ứng viên phù hợp); tại Việt Nam 28% doanh nghiệp đã dùng AI tuyển dụng theo Navigos Group [1] |
| 9. Probability | 70% tổ chức từng gặp tình huống AI đánh giá sai ứng viên theo báo cáo McKinsey dẫn trong nguồn [1]; hơn 30% ứng viên bỏ dở buổi phỏng vấn với robot [1] |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity, Scale và Probability được dẫn trực tiếp từ số liệu khảo sát hơn 2.200 doanh nghiệp (88%), báo cáo McKinsey (70%) và tỷ lệ bỏ dở phỏng vấn (>30%) trong nguồn [1]. Riêng Frequency ghi `Chưa đủ dữ liệu để đánh giá` vì nguồn không thống kê số lần đánh giá sai trên mỗi đơn vị thời gian |
