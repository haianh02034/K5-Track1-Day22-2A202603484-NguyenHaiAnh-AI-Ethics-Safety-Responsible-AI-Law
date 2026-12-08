# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Bàn 2
- Thành viên và ngành: Nguyễn Hải Anh — HR / tuyển dụng; Huy — Content creator; Cường — Content creator; Bùi Văn Lâm — Content creator

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Nguyễn Hải Anh) | Cao (ảnh hưởng trực tiếp cơ hội việc làm, ứng viên thường không biết bị AI loại nên khó phản đối) | Opportunity loss · Dignity loss · Privacy loss | Giao diện (UX) · System message / grounding · Model (giả thuyết từ nguồn báo chí) · Safety system | Cao — HR phải rà soát lại CV bị AI loại **trước** khi gửi thư từ chối, có quyền gạt kết quả AI và ghi lý do |
| Content creator (Huy, Cường, Bùi Văn Lâm) | Trung bình đến Cao (giải trí thuần túy ở mức Trung bình; nhưng ở mức Cao khi nội dung mang tính tuyên truyền, sức khỏe/tài chính YMYL hoặc giả mạo danh tính, lan truyền nhanh không phanh tới cộng đồng) | Misinformation · Dignity loss · Privacy loss · Financial / Economic loss · IP/Copyright infringement | Safety system · Giao diện (UX) · Policy/Governance · Data (thu thập dữ liệu huấn luyện không phép) | Cần guardrail kiểm soát chặt từ đầu vào (dữ liệu, prompt), gắn nhãn nội dung AI bắt buộc, human review trước xuất bản với nội dung YMYL và cơ chế gỡ bỏ nhanh |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | **HR / tuyển dụng** high stakes trực tiếp vào sinh kế và cơ hội nghề nghiệp của **từng cá nhân** (ứng viên bị loại khó khiếu nại). Tuy nhiên, **Content creator** có tác động **diện rộng hơn tới cả cộng đồng** (bao gồm người già, trẻ nhỏ) vì nội dung mang tính tuyên truyền và khi đã phát tán ra không gian số thì rất khó kiểm soát, đòi hỏi phải chặn và sửa ngay từ đầu vào. | Hệ thống ATS/AI lọc CV chặn cửa người tìm việc (Nguyễn Hải Anh — HR / tuyển dụng); AI phỏng vấn video HireVue (Nguyễn Hải Anh — HR / tuyển dụng); CNET xuất bản 41/77 bài tư vấn tài chính AI bị lỗi (Bùi Văn Lâm — Content creator) |
| Harm nào hay lặp lại? | Opportunity loss và Dignity loss lặp lại ở HR / tuyển dụng khi ứng viên bị loại thiếu minh bạch; còn ở Content creator nổi bật là Misinformation, Dignity/Trust loss, Privacy loss và xâm phạm bản quyền (IP/Economic harm). | Hệ thống ATS/AI lọc CV chặn cửa người tìm việc (Nguyễn Hải Anh — HR / tuyển dụng); AI phỏng vấn video HireVue (Nguyễn Hải Anh — HR / tuyển dụng); CNET & Sports Illustrated tác giả giả mạo AI (Bùi Văn Lâm — Content creator); Andersen v. Stability AI kiện bản quyền (Bùi Văn Lâm — Content creator) |
| Layer nào hay bắt đầu lỗi? | Phần lớn là giả thuyết do các hệ thống không công bố kiến trúc: lỗi hay bắt đầu ở Giao diện (UX) (không thông báo cho người bị ảnh hưởng biết có AI tham gia), Safety system / Policy (thiếu kiểm duyệt đầu ra) và Data (thu thập dữ liệu huấn luyện không xin phép). | Hệ thống ATS/AI lọc CV (Nguyễn Hải Anh — HR / tuyển dụng); Lạm dụng Interview Coder gian lận phỏng vấn (Nguyễn Hải Anh — HR / tuyển dụng); Sports Illustrated thiếu kiểm soát đối tác & gắn nhãn UX (Bùi Văn Lâm — Content creator); Andersen v. Stability AI dùng LAION-5B 5,85 tỷ ảnh (Bùi Văn Lâm — Content creator) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | HR / tuyển dụng cần human-in-the-loop chặt hơn ở bước trước khi từ chối ứng viên (vì sai một lần là mất cơ hội việc làm khó sửa lại); Content creator cần guardrail kỹ thuật mạnh hơn ngay từ đầu vào (lọc dữ liệu/prompt), human review trước xuất bản với nội dung nhạy cảm/YMYL và gắn nhãn AI bắt buộc trước khi phát tán. | Hệ thống ATS/AI lọc CV (Nguyễn Hải Anh — HR / tuyển dụng); AI phỏng vấn video HireVue (Nguyễn Hải Anh — HR / tuyển dụng); CNET thiếu biên tập viên kiểm chứng trước xuất bản & thảo luận nhóm về deepfake thiếu gắn nhãn AI (Bùi Văn Lâm, Huy, Cường — Content creator) |
