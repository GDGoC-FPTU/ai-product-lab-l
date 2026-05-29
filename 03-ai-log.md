# AI Log — Lab 02: Nhật ký Chiêm nghiệm

**Thành viên:** Phạm Hoàng Anh Kiệt — MSSV: 2A202600797

---

## AI giúp gì

Khi nhóm bắt đầu chọn bài toán, tôi dùng AI làm người đồng hành tư duy để so sánh 3 thẻ bài: VinFast (dự đoán phụ tùng), Xanh SM (xác thực điểm đón), và Vinhomes (khách đến thăm). AI giúp tôi đặt câu hỏi đúng hơn: *"Bài toán này cần dữ liệu gì để chạy được? Dữ liệu đó đã tồn tại chưa?"* — từ đó nhóm nhanh chóng loại Thẻ #1 vì dữ liệu ERP chưa sạch, loại Thẻ #2 vì phụ thuộc nhiều vào chất lượng Maps API tại Việt Nam, và chọn Thẻ #3 vì dữ liệu cư dân đã có sẵn trên Vinhomes Resident App.

AI cũng hỗ trợ tôi hoàn thiện 6-field Problem Statement, đặc biệt là trường **Bottleneck** — ban đầu tôi chỉ nêu chung chung "chậm ở khâu xác minh", AI hỏi ngược lại *"Chậm vì lý do kỹ thuật hay vì con người?"* và giúp tôi bóc tách thành hai nút thắt riêng biệt: Bước 2 (cư dân không bắt máy khiến hàng chờ đứng lại) và Bước 3 (bảo vệ đối chiếu thủ công từ sổ ghi tay).

---

## AI sai gì

Khi tôi hỏi AI nên phân loại bài toán này là **Rule-based, LLM Feature hay Agentic Loop**, AI đề xuất ngay: *"Rule-based là đủ — chỉ cần kiểm tra QR hợp lệ hay không, không cần LLM."* Câu trả lời này bỏ qua hoàn toàn bước cư dân đăng ký khách bằng ngôn ngữ tự nhiên qua app — cư dân không nhập form có cấu trúc cố định, họ nhắn kiểu *"cho bạn tôi tên Minh vào lúc 3 giờ chiều, đi xe biển 51G."* Hệ thống Rule-based không thể hiểu và trích xuất thông tin từ câu đó một cách linh hoạt; đây chính xác là nơi LLM cần xuất hiện.

---

## Sửa đổi ra sao

Tôi phải bổ sung ngữ cảnh cho AI: đầu vào của hệ thống là văn bản tự do từ cư dân, không phải dữ liệu có cấu trúc sẵn. Sau khi được cung cấp thêm thông tin đó, AI điều chỉnh lại phân loại thành **LLM Feature + Agentic Loop** — LLM phụ trách parse thông tin đăng ký khách, Agent điều phối luồng xác minh thời gian thực khi khách đến. Bài học rút ra: AI có xu hướng đề xuất giải pháp đơn giản hơn mức thực sự cần nếu không được mô tả rõ dạng dữ liệu đầu vào ngay từ đầu.
