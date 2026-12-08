# 5 · Case study 3 (nếu có) — Lạm dụng công cụ AI Interview Coder để gian lận phỏng vấn kỹ thuật

> Không làm case 3: xóa toàn bộ nội dung file này và chỉ để lại dòng `Không làm case 3.`

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Công cụ Interview Coder (của Chungin Roy Lee) và các hệ thống AI hỗ trợ giải bài phỏng vấn tại Studio Init, Amazon, Fonzi, Karat |
| 2. Thời gian, địa điểm / bối cảnh | Công bố 04/2025 (số liệu quý I/2025) · Mỹ · Các buổi phỏng vấn và kiểm tra lập trình trực tuyến cho vị trí kỹ sư phần mềm |
| 3. AI được dùng để làm gì | Ứng viên dùng AI (như Interview Coder) để giải bài kiểm tra kỹ thuật theo thời gian thực nhằm vượt qua vòng tuyển dụng; một số đơn vị như Fonzi dùng AI phân tích ngữ điệu và ngôn ngữ để phát hiện gian lận |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra làn sóng gian lận bằng AI: Interview Coder được rao bán để vượt qua bài kiểm tra của Amazon; Studio Init lập danh sách đen hàng chục ứng viên gian lận; Amazon cấm dùng AI khi chưa được phép, Google cân nhắc quay lại phỏng vấn trực tiếp |
| 5. Số liệu có nguồn | 600 USD mỗi tháng là giá rao bán công cụ Interview Coder vượt qua bài kiểm tra đầu vào của Amazon [1] · 23% ứng viên tại Fonzi bị nghi dùng dịch vụ gian lận bên ngoài trong quý I/2025 [1] · Tỷ lệ gian lận tại công ty phỏng vấn kỹ thuật Karat tăng từ 2% lên 10% [1] · Studio Init từng lọc 400 hồ sơ và lập danh sách đen hàng chục người gian lận cùng hàng trăm trường hợp nghi ngờ [1] |
| 6. Nguồn | [1] Nỗi lo AI tiếp tay cho gian lận phỏng vấn · Báo VnExpress · 06/04/2025 · https://vnexpress.net/noi-lo-ai-tiep-tay-cho-gian-lan-phong-van-4870666.html |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo VnExpress [1]): công cụ Interview Coder rao bán 600 USD/tháng để vượt qua bài kiểm tra của Amazon; tỷ lệ nghi gian lận tại Fonzi là 23% trong quý I/2025; tỷ lệ gian lận tại Karat tăng từ 2% lên 10%; Studio Init lập danh sách đen hàng chục trường hợp xác định gian lận. **Nhận định của tôi:** khi bài kiểm tra trực tuyến không theo kịp công cụ AI thời gian thực, cả doanh nghiệp và ứng viên đều rơi vào vòng xoáy mất niềm tin, làm tăng nguy cơ đánh giá sai hoặc nghi ngờ oan ứng viên trung thực. **Chưa có bằng chứng:** bài báo không công bố số người mua thực tế Interview Coder, số ứng viên trúng tuyển nhờ gian lận tại Amazon, hay tỷ lệ báo động giả của AI phát hiện gian lận tại Fonzi. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc ứng viên làm bài kiểm tra lập trình trực tuyến theo thời gian thực và dùng công cụ AI bên ngoài (như Interview Coder) để tạo lời giải thay cho năng lực tự thân [1] |
| 2. Stakeholder bị ảnh hưởng | Ứng viên trung thực (bị cạnh tranh bất công hoặc bị nghi ngờ oan); doanh nghiệp tuyển dụng như Studio Init, Amazon (tốn chi phí, nguy cơ tuyển nhầm); ứng viên bị đưa vào danh sách đen |
| 3. Failure mode | Bị vượt rào (Misuse / jailbreak) — có căn cứ: ứng viên lạm dụng công cụ AI bên ngoài để qua mặt quy định cấm AI trong bài kiểm tra kỹ thuật đầu vào [1] |
| 4. Layer bắt đầu lỗi | Safety system và quy trình kiểm soát bài thi trực tuyến (có căn cứ từ nguồn [1]: hình thức kiểm tra trực tuyến cũ không phát hiện hoặc ngăn chặn kịp thời việc ứng viên nhìn lệch màn hình và dán mã do AI tạo ra) |
| 5. Harm xảy ra là gì? | Doanh nghiệp: tốn nguồn lực lọc hồ sơ, phải đổi sang kiểm tra trực tiếp và đối mặt nguy cơ tuyển nhầm kỹ sư không làm được việc thực tế (đã xảy ra tại Studio Init, Amazon, Google) [1]. Ứng viên trung thực: mất công bằng trong cạnh tranh cơ hội việc làm (nguy cơ) [1]. Ứng viên vi phạm hoặc bị nghi ngờ: bị đưa vào danh sách đen mất cơ hội ứng tuyển (đã xảy ra với hàng chục trường hợp xác định và hàng trăm trường hợp nghi ngờ tại Studio Init) [1] |
| 6. Harm lens | Opportunity loss · Financial loss |
| 7. Severity | Trung bình — nguồn [1] ghi nhận doanh nghiệp phải lập danh sách đen hàng chục người và thay đổi quy trình sang phỏng vấn trực tiếp để bảo vệ công bằng và chất lượng tuyển dụng |
| 8. Scale | Studio Init từng phải lọc 400 hồ sơ và lập danh sách đen hàng chục người gian lận cùng hàng trăm trường hợp nghi ngờ; tình trạng này cũng được ghi nhận tại Amazon, Google, Fonzi và Karat trong nguồn [1] |
| 9. Probability | 23% ứng viên bị nghi dùng dịch vụ gian lận bên ngoài tại Fonzi trong quý I/2025; tỷ lệ gian lận tại Karat tăng từ 2% lên 10% [1] |
| 10. Frequency | Tỷ lệ nghi gian lận đạt 23% trong quý I/2025 tại Fonzi và tăng từ 2% lên 10% tại Karat theo nguồn [1] |
| 11. Vì sao? | Severity, Scale, Probability và Frequency đều được dẫn trực tiếp từ số liệu của Studio Init (hàng chục người bị danh sách đen, hàng trăm nghi ngờ), Fonzi (23% trong quý I/2025) và Karat (2% lên 10%) trong nguồn [1] |
