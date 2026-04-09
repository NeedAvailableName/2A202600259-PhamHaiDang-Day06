# Individual Reflection — Phạm Hải Đăng

## 1. Role (Vai trò trong nhóm)
- **UX/UI Prototype Engineer & AI Risk Analyst**: Chịu trách nhiệm thiết kế, lập trình giao diện bản mẫu (Mock Prototype) ban đầu trên web và định nghĩa các chỉ số đo lường rủi ro hệ thống AI trong bản Đặc tả sản phẩm.

## 2. Phần phụ trách cụ thể (Đóng góp)
- Trực tiếp source code phát triển bản **Mock Prototype v1** (cấu trúc Vanilla HTML/CSS/JS thuần trong thư mục `prototype-draft/vinmec-prototype`) mô phỏng 4 luồng thao tác với AI (gồm luồng sinh báo cáo tự động và tính năng chat điều chỉnh báo cáo).
- Biên soạn **Spec Phần 3** (Evaluation Metrics & Threshold): Tham gia quyết định chọn tối ưu hóa Recall (>95%) cao hơn Precision vì đặc thù Y tế không cho phép bỏ lọt tổn thương nguy hiểm.
- Biên soạn **Spec Phần 4** (Top 3 Failure Modes): Brainstorm và phân tích kỹ các rủi ro hệ thống như Hallucination hay chất lượng ảnh kém mờ, đồng thời thiết lập giải pháp buộc bác sĩ phải check vào ô xác nhận đọc (Guardrail UX).
- Cấu trúc và soạn thảo tài liệu hướng dẫn `prototype-readme.md`.

## 3. SPEC phần nào mạnh nhất, phần nào yếu nhất? Vì sao?
- **Mạnh nhất — Phần 4 (Failure Modes):** Nhóm đã đưa ra được kịch bản rủi ro sát với thực tế bệnh viện là AI "ngộ nhận" (False positive tự tin cao) và đưa ra được biện pháp khắc phục cực kỳ thực tiễn là dùng Human-in-the-loop (buộc bác sĩ tick xác nhận duyệt báo cáo) thay vì cố sửa model.
- **Yếu nhất — Phần 5 (ROI):** Việc định biên chi phí duy trì GPU cho mô hình (~$0.01/ảnh) cũng như các assume về mốc 10 - 20 bác sĩ đang khá thiên về cảm tính, chưa có căn cứ từ dữ liệu tài chính Bệnh viện thực tế để support đủ mạnh cho kịch bản Optimistic.

## 4. Đóng góp cụ thể khác
- Review chéo và sửa lỗi cú pháp mã hóa giao diện (Regex text parser) cho Box Chat AI trong quá trình test hiển thị Markdown.
- Test trực tiếp các hành vi tương tác sai/ngoài lề (VD: user thử nhập câu hỏi không logic hay nhập câu hỏi không liên quan đến y tế) để tinh chỉnh luồng Logic fallback của Chatbot.

## 5. 1 điều học được trong hackathon
Trước Hackathon, mình nghĩ làm sản phẩm AI phần lớn là việc tạo ra Model sao cho tỷ lệ chính xác (Accuracy) phải đạt 99% mới mang đi dùng được. Nhưng thông qua bài toán Y tế MedVision: Mình nhận ra tỷ lệ Recall quan trọng hơn, và thiết kế một luồng **UX/UI đủ an toàn (Augmentation)** để hứng các ca Fail của AI thông qua con người mới là tư duy làm AI Product thực chiến nhất. AI sai không đáng sợ nếu hệ thống có cơ chế kiểm soát lỗi nhanh gọn.

Ngoài ra, để một sản phẩm AI đưa vào thực tế sử dụng không chỉ nằm ở khả năng của mô hình, cần xét thêm các yếu tố về trải nghiệm người dùng, chi phí vận hành,...

## 6. Nếu làm lại, đổi gì?
Nếu làm lại, mình sẽ bàn thảo ngay trực tiếp về **Kiến trúc Prototype chung (Tech Stack)** với bạn Long (phụ trách code bản Final) thay vì để nhóm chia ra code 2 bản độc lập ở sáng D6 (Mình code 1 bản Vanilla mockup, rồi chiều Long phải build lại 1 bản React/Supabase khác nối backend). Thay vì vậy, mình nên dùng ngay Figma hoặc design mock UI nhanh để đưa cho Long từ đầu thì sẽ tiết kiệm được ít nhất 4 tiếng phát triển và dùng số đó để trau chuốt Prompt (hoặc cái khác chứ System Prompt xịn rồi). 

## 7. AI giúp gì? AI sai/mislead ở đâu?
- **AI giúp:** Trợ thủ đắc lực trong việc gen giao diện HTML/CSS theo màu chủ đạo (theme color của Vinmec). AI cũng đóng vai trò phản biện xuất sắc khi Brainstorming Failure Modes ở Spec (gợi ý về trường hợp người dùng nghịch phá hệ thống VQA bằng ảnh chế từ ảnh y khoa).
- **AI sai/mislead:** Khi code luồng tính năng, AI đôi khi "miss" context hoặc quá nhiệt tình nên tự ý thêm code/tính năng ngoài Use Case (viết nhầm logic Regular Expression làm chuỗi in đậm hiển thị bị lộ các thẻ HTML trên màn hình Chatbot). Việc này bắt buộc mình phải debug từng hàm DOM bằng tay và tốn lượng lớn thời gian để điều hướng AI trở lại scope rút gọn.
