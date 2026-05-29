# 🔍 Phase 1 — SCAN
### 📝 List bài toán của tôi:
| # | Subsidiary (VinFast/Xanh SM...) | Lens | Mô tả ngắn bài toán |
|---|----------------------------------|------|---------------------|
| 1 |Vinbus                            | AI-upgrade| Không có hệ thống đếm số người hiện tại trên xe để báo về các trạm để khách lưu ý có nên đón xe hoặc đợi|
| 2 |Vinhome                           | Repetitive, Time-consuming| Ticket cư dân khi gặp sự cố bị overload, có nhiều ticket bị trùng lặp|
| 3 |Vinfast                           | Repetitive, Time-consuming| Quy trình bảo dưỡng lặp lại thường xuyên và nhiều bước |
| 4 |GreenSM                           | Time-consuming| Xử lý đánh giá thấp của khách hàng bằng thủ công |
| 5 |Vincon                            | Time-consuming| Số lượng công nhân quá đông vào một ca làm việc nên việc check in bị delay hoặc thiếu sót|
# 🃏 Phase 2 — QUICK-ASSESS
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1___                                     │
│                                                             │
│ Bài toán (1 câu):Ticket cư dân tại Vinhomes bị trùng lặp và overload khiến ban quản lý phản hồi chậm.   │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [x] Vinhomes  │
│                     [ ] Vinmec   [ ] Khác (Ghi rõ)________  │
│                                                             │
│ Ai đang đau (Actor)? __Ban quản lý tòa nhà, Nhân viên CSKH, Cư dân
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│ 1. Cư dân tạo ticket trên app/gọi hotline
──> 2. Nhân viên đọc nội dung ticket
──> 3. Phân loại thủ công theo nhóm sự cố
──> 4.Chuyển ticket cho bộ phận xử lý
──> 5.Soạn phản hồi cho cư dân               │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? 3 ( 5-7 phút/lượt)      │
│ AI có thể nhảy vào hỗ trợ ở bước nào?
    Auto classify ticket
    Detect duplicate incident
    Priority scoring
    AI suggest response draft│
│                                                             │
│ Đo thành công bằng gì (Metric có số)? ______________________ │
│   Giảm thời gian xử lý ticket:
        5 phút ──> dưới 1 phút
    Giảm ticket trùng:
        20% ──> dưới 5%
    Tăng SLA đúng hạn:
        75% ──> 95%                                           │
│                                                             │
│ Quick Architecture: [ ] No AI  [x] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
```

┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2___                                     │
│                                                             │
│ Bài toán (1 câu):Đội CSKH GreenSM đang xử lý đánh giá thấp của khách hàng bằng thủ công gây chậm phản hồi và thiếu nhất quán. │
│ Công ty thành viên: [ ] VinFast  [x] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [ ] Khác (Ghi rõ)________  │
│                                                             │
│ Ai đang đau (Actor)? __CSKH
                        Supervisor vận hành
                        Khách hàng
                        Tài xế
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│ 1.Khách hàng để lại đánh giá 1–2 sao
──> 2.CSKH đọc review
──> 3.Kiểm tra lịch sử chuyến đi
──> 4.Soạn phản hồi thủ công
──> 5.Escalate nếu nghiêm trọng         │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Đọc context và viết phản hồi phù hợp
                                        5–10 phút/review     │
│ AI có thể nhảy vào hỗ trợ ở bước nào?
    Sentiment analysis
    Auto summarize issue
    AI generate response draft
    Auto severity scoring
│                                                             │
│ Đo thành công bằng gì (Metric có số)? ______________________ │
│   Giảm thời gian phản hồi: 10 phút ──> dưới 2 phút
    Tăng tỷ lệ phản hồi trong 5 phút đầu: 40% ──> 90%
    Giảm workload CSKH: 30–50%                                        │
│                                                             │
│ Quick Architecture: [ ] No AI  [x] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
```


┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3___                                     │
│                                                             │
│ Bài toán (1 câu):VinBus chưa có hệ thống realtime hiển thị mật độ 
hành khách trên xe để hỗ trợ khách quyết định nên lên xe hay đợi chuyến sau.
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [x] Khác (Ghi rõ)_Vinbus_______  │
│                                                             │
│ Ai đang đau (Actor)? Hành khách
                        Điều phối vận hành
                        Tài xế
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
    1. Xe bus đến trạm
──> 2. Khách quan sát bằng mắt thường
──> 3.Quyết định lên xe hoặc chờ
──> 4.Điều phối không có occupancy realtime chính xác
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Không có dữ liệu realtime về số người trên xe
                                    Sai lệch liên tục trong giờ cao điểm    │
│ AI có thể nhảy vào hỗ trợ ở bước nào?
    Computer Vision counting
    Occupancy prediction
    Crowd density estimation
    ETA + seat availability prediction
│                                                             │
│ Đo thành công bằng gì (Metric có số)? ______________________ │
│   Độ chính xác đếm người: 95%
    Giảm complaint overcrowding: 30–40%
    Tăng tỷ lệ khách hài lòng giờ cao điểm: +20%                                     │
│                                                             │
│ Quick Architecture: [x] AI vision  [x] Rule  [ ] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
```