### 📝 List bài toán của tôi:
| # | Subsidiary (VinFast/Xanh SM...) | Lens | Mô tả ngắn bài toán |
|---|----------------------------------|------|---------------------|
| 1 | Vinhomes| AI-Upgrade|Đánh giá và quản lý bất động sản/căn hộ chưa đủ cá nhân hóa. Ban quản lý hoặc chủ nhà khó theo dõi tình trạng căn hộ, giá thuê/bán tham chiếu, mức độ xuống cấp, lịch sử phản ánh của cư dân. AI có thể gợi ý định giá, cảnh báo căn hộ có rủi ro xuống cấp, hoặc tổng hợp dữ liệu vận hành theo từng tòa/khu. |
| 2 | Vinmec |Repetitive |Quản lý hồ sơ bệnh án tốn nhiều thao tác nhập liệu và tra cứu. Nhân viên y tế phải nhập, cập nhật, tìm lại thông tin bệnh nhân, lịch sử khám, xét nghiệm, đơn thuốc nhiều lần. AI có thể tóm tắt bệnh án, tự động phân loại tài liệu, gợi ý thông tin cần kiểm tra trước khi bác sĩ khám.|
| 3 | Vinhomes| AI-upgrade|Quản lý an ninh ra vào tòa nhà còn phụ thuộc nhiều vào con người. Dù mô hình smart city đã có AI/IoT, các điểm ra vào vẫn có thể gặp vấn đề như nhận diện cư dân/khách không ổn định, bảo vệ phải xác minh thủ công, khó phát hiện hành vi bất thường theo thời gian thực|
| 4 | Vinhomes| Stakeholder Pain |Khách đến thăm chung cư mất thời gian xác minh với cư dân/bảo vệ. Khách phải gọi cư dân, chờ bảo vệ xác nhận, đăng ký thông tin, sau đó mới được lên tầng. Bottleneck này gây khó chịu cho khách, cư dân và cả bảo vệ vào giờ cao điểm. AI có thể tạo quy trình “pre-approve visitor” qua app, QR động, nhận diện biển số/khuôn mặt có kiểm soát quyền riêng tư. |
| 5 | Vinfast|Stakeholder Pain |Người dùng không bảo dưỡng xe đúng hạn, dẫn đến hao mòn hoặc hỏng linh kiện. VinFast có app và connected services liên quan đến bảo dưỡng/lên lịch dịch vụ, nhưng bottleneck là người dùng có thể bỏ qua cảnh báo hoặc không hiểu mức độ nghiêm trọng. AI có thể dự đoán rủi ro hỏng hóc dựa trên dữ liệu xe, thói quen lái, quãng đường, lịch sử sạc và đưa cảnh báo dễ hiểu hơn.|

Phase 2

┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1 │
│ │
│ Bài toán (1 câu): Khách đến thăm chung cư Vinhomes mất │
│ nhiều thời gian xác minh với cư dân và bảo vệ trước khi │
│ được lên tầng. │
│ │
│ Công ty thành viên: [ ] VinFast [ ] Xanh SM [x] Vinhomes │
│ [ ] Vinmec [ ] Khác (Ghi rõ)________ │
│ │
│ Ai đang đau (Actor)? │
│ Khách đến thăm, cư dân và bảo vệ tòa nhà. │
│ │
│ Workflow thủ công hiện tại (3-5 bước): │
│ 1. Khách đến sảnh/ cổng bảo vệ │
│ ──> 2. Khách gọi cư dân để xác nhận │
│ ──> 3. Bảo vệ kiểm tra thông tin khách và căn hộ │
│ ──> 4. Bảo vệ cho phép khách vào thang máy/lên tầng │
│ │
│ Bước nào tốn thời gian/lỗi nhất? │
│ Bước 2-3: Gọi xác nhận và kiểm tra thủ công │
│ (⏱ 5-10 phút/lượt, lâu hơn vào giờ cao điểm). │
│ │
│ AI có thể nhảy vào hỗ trợ ở bước nào? │
│ AI hỗ trợ từ trước bước 1: cư dân đăng ký khách trên app, │
│ hệ thống tạo QR động/pre-approved visitor pass; khi khách │
│ đến, AI xác minh thông tin, thời gian, biển số/khuôn mặt │
│ nếu được cho phép, sau đó tự động thông báo cho bảo vệ. │
│ │
│ Đo thành công bằng gì (Metric có số)? │
│ Giảm thời gian xác minh khách từ 5-10 phút/lượt xuống │
│ dưới 1 phút/lượt; giảm 50% số cuộc gọi xác minh giữa │
│ bảo vệ và cư dân; tăng điểm hài lòng khách/cư dân sau │
│ quy trình check-in lên trên 4.5/5. │
│ │
│ Quick Architecture: [ ] No AI [ ] Rule [x] LLM [x] Agent │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2 │
│ │
│ Bài toán (1 câu): Người dùng VinFast không bảo dưỡng xe │
│ đúng hạn vì bỏ qua cảnh báo hoặc không hiểu mức độ nghiêm │
│ trọng, dẫn đến hao mòn/hỏng linh kiện. │
│ │
│ Công ty thành viên: [x] VinFast [ ] Xanh SM [ ] Vinhomes │
│ [ ] Vinmec [ ] Khác (Ghi rõ)________ │
│ │
│ Ai đang đau (Actor)? │
│ Chủ xe/người lái VinFast, trung tâm dịch vụ, đội CSKH │
│ và kỹ thuật viên bảo dưỡng. │
│ │
│ Workflow thủ công hiện tại (3-5 bước): │
│ 1. Xe/app hiển thị cảnh báo hoặc mốc bảo dưỡng │
│ ──> 2. Người dùng tự đọc và tự quyết định có đặt lịch │
│ ──> 3. Nếu có vấn đề, người dùng liên hệ CSKH/xưởng │
│ ──> 4. Kỹ thuật viên kiểm tra xe và xử lý hỏng hóc │
│ │
│ Bước nào tốn thời gian/lỗi nhất? │
│ Bước 2: Người dùng bỏ qua cảnh báo hoặc không hiểu mức độ │
│ rủi ro (⏱ có thể gây trễ nhiều ngày/tuần trước khi xử lý). │
│ │
│ AI có thể nhảy vào hỗ trợ ở bước nào? │
│ AI phân tích dữ liệu xe, quãng đường, thói quen lái, lịch │
│ sử sạc và lịch sử bảo dưỡng để dự đoán rủi ro hỏng hóc. │
│ Sau đó AI gửi cảnh báo dễ hiểu, giải thích hậu quả, ước │
│ tính chi phí nếu trì hoãn, và gợi ý đặt lịch tại xưởng │
│ gần nhất. │
│ │
│ Đo thành công bằng gì (Metric có số)? │
│ Tăng tỷ lệ đặt lịch bảo dưỡng đúng hạn từ 60% lên 85%; │
│ giảm 30% số ca sửa chữa phát sinh do bỏ lỡ bảo dưỡng; │
│ giảm thời gian tư vấn CSKH về lỗi phổ biến từ 15 phút │
│ xuống dưới 5 phút/lượt. │
│ │
│ Quick Architecture: [ ] No AI [ ] Rule [x] LLM [x] Agent │
└─────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3 │
│ │
│ Bài toán (1 câu): Nhân viên y tế Vinmec mất nhiều thời gian │
│ nhập liệu, cập nhật và tra cứu hồ sơ bệnh án trước khi │
│ bác sĩ khám hoặc điều trị. │
│ │
│ Công ty thành viên: [ ] VinFast [ ] Xanh SM [ ] Vinhomes │
│ [x] Vinmec [ ] Khác (Ghi rõ)________ │
│ │
│ Ai đang đau (Actor)? │
│ Bác sĩ, điều dưỡng, nhân viên hành chính y tế và bệnh nhân. │
│ │
│ Workflow thủ công hiện tại (3-5 bước): │
│ 1. Nhân viên tiếp nhận thông tin bệnh nhân │
│ ──> 2. Nhập/cập nhật hồ sơ, xét nghiệm, đơn thuốc │
│ ──> 3. Bác sĩ tra cứu lịch sử khám và kết quả cũ │
│ ──> 4. Bác sĩ tổng hợp thông tin trước khi chẩn đoán │
│ │
│ Bước nào tốn thời gian/lỗi nhất? │
│ Bước 2-3: Nhập liệu và tra cứu hồ sơ phân tán │
│ (⏱ 10-20 phút/bệnh nhân, tùy độ phức tạp hồ sơ). │
│ │
│ AI có thể nhảy vào hỗ trợ ở bước nào? │
│ AI hỗ trợ tự động tóm tắt bệnh án, trích xuất thông tin từ │
│ tài liệu y tế, phân loại kết quả xét nghiệm, nhắc bác sĩ │
│ các điểm cần chú ý như dị ứng thuốc, bệnh nền, thuốc đang │
│ dùng hoặc lần khám gần nhất. │
│ │
│ Đo thành công bằng gì (Metric có số)? │
│ Giảm thời gian chuẩn bị hồ sơ trước khám từ 10-20 phút │
│ xuống dưới 5 phút/bệnh nhân; giảm 40% lỗi nhập liệu hành │
│ chính; tăng số bệnh nhân được xử lý mỗi ca khám thêm 15%. │
│ │
│ Quick Architecture: [ ] No AI [ ] Rule [x] LLM [ ] Agent │
└─────────────────────────────────────────────────────────────┘

We proceed with problem card 1

Phase 3:


