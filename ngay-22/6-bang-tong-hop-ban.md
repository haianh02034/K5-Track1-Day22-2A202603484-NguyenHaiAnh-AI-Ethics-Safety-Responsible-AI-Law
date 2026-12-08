# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Chưa phân số bàn (nhóm thảo luận: Nguyễn Hải Anh, Huy, Cường)
- Thành viên và ngành: Nguyễn Hải Anh — HR / tuyển dụng; Huy — Content creator; Cường — Content creator

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Nguyễn Hải Anh) | Cao (ảnh hưởng trực tiếp cơ hội việc làm, ứng viên thường không biết bị AI loại nên khó phản đối) | Opportunity loss · Dignity loss · Privacy loss | Giao diện (UX) · System message / grounding · Model (giả thuyết từ nguồn báo chí) · Safety system | Cao — HR phải rà soát lại CV bị AI loại **trước** khi gửi thư từ chối, có quyền gạt kết quả AI và ghi lý do |
| Content creator (Huy, Cường) | Trung bình đến Cao (ảnh hưởng danh tiếng, bản quyền tác giả và rủi ro lừa đảo người xem khi bị giả mạo deepfake) | Misinformation · Dignity loss · Privacy loss · Financial loss | Safety system · Giao diện (UX) (giả thuyết: thiếu kiểm duyệt đầu ra và gắn nhãn nội dung AI) | Cần guardrail gắn nhãn nội dung AI bắt buộc, xác minh danh tính creator và cơ chế báo cáo gỡ bỏ nhanh |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | HR / tuyển dụng có mức high stakes trực tiếp hơn về sinh kế và cơ hội nghề nghiệp của ứng viên (người bị loại thường không biết có AI chấm điểm và khó khiếu nại), trong khi Content creator rủi ro cao nhất khi hình ảnh/giọng nói bị giả mạo để lừa đảo người xem. | Hệ thống ATS/AI lọc CV chặn cửa người tìm việc (Nguyễn Hải Anh — HR / tuyển dụng); AI phỏng vấn video HireVue (Nguyễn Hải Anh — HR / tuyển dụng) |
| Harm nào hay lặp lại? | Opportunity loss và Dignity loss lặp lại ở HR / tuyển dụng khi ứng viên bị loại thiếu minh bạch; còn ở Content creator nổi bật là Misinformation, Dignity loss và Privacy loss do giả mạo deepfake và xâm phạm bản quyền. | Hệ thống ATS/AI lọc CV chặn cửa người tìm việc (Nguyễn Hải Anh — HR / tuyển dụng); AI phỏng vấn video HireVue (Nguyễn Hải Anh — HR / tuyển dụng); Thảo luận nhóm về deepfake giả mạo creator (Huy, Cường — Content creator) |
| Layer nào hay bắt đầu lỗi? | Phần lớn là giả thuyết do các hệ thống không công bố kiến trúc: lỗi hay bắt đầu ở Giao diện (UX) (không thông báo cho người bị ảnh hưởng biết có AI tham gia) và Safety system / Grounding (quy tắc lọc cứng nhắc hoặc thiếu rào chắn chặn lạm dụng). | Hệ thống ATS/AI lọc CV chặn cửa người tìm việc (Nguyễn Hải Anh — HR / tuyển dụng); Lạm dụng Interview Coder gian lận phỏng vấn (Nguyễn Hải Anh — HR / tuyển dụng); Thảo luận nhóm về deepfake thiếu gắn nhãn AI (Huy, Cường — Content creator) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | HR / tuyển dụng cần human-in-the-loop chặt hơn ở bước trước khi từ chối ứng viên (vì sai một lần là mất cơ hội việc làm khó sửa lại); Content creator cần guardrail kỹ thuật mạnh hơn ở khâu gắn nhãn AI và chặn giả mạo trước khi phát tán. | Hệ thống ATS/AI lọc CV chặn cửa người tìm việc (Nguyễn Hải Anh — HR / tuyển dụng); AI phỏng vấn video HireVue (Nguyễn Hải Anh — HR / tuyển dụng); Thảo luận nhóm về deepfake giả mạo creator (Huy, Cường — Content creator) |
