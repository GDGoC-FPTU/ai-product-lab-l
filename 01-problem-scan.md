# Problem Scan — Lab 02
## Phase 1: 5 Problem Opportunities

| # | Subsidiary | Lens | Short description |
|---|-----------|------|-------------------|
| 1 | VinFast | AI-upgrade | Dự đoán nhu cầu phụ tùng sản xuất để giảm thiếu/dư kho trong chuỗi cung ứng nhà máy. |
| 2 | Xanh SM | Time-consuming | Xác thực và cập nhật vị trí thực tế khi khách yêu cầu điểm đón không có trên hệ thông map |
| 3 | Vinhomes | Stakeholder Pain | Kiểm tra lưu lượng nước trong đường ống từng hộ để phát hiện rò rỉ hoặc sự cố sớm. |
| 4 | Vinmec | AI-upgrade | Phát hiện bệnh nhân hô hấp nguy cơ cao từ dữ liệu triệu chứng và hồ sơ y tế ban đầu. |
| 5 | Vinhomes | Repetitive | Gợi ý gói dịch vụ / tiện ích phù hợp cho cư dân dựa trên nhu cầu của họ. |

---

## Phase 2: Top 3 Quick Problem Cards

### Selected: VinFast · Xanh SM · Vinhomes (#3)

---

```
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                                       │
│                                                             │
│ Bài toán: Dự đoán nhu cầu phụ tùng sản xuất VinFast        │
│           để tránh thiếu hụt và dư tồn kho.                │
│ Công ty thành viên: [x] VinFast                             │
│                                                             │
│ Ai đang đau (Actor)?                                        │
│   Nhân viên hoạch định sản xuất và quản lý chuỗi cung ứng.  │
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. Xuất dữ liệu đơn hàng + tồn kho từ ERP                │
│   ──> 2. Phân tích lịch sản xuất và nhu cầu phụ tùng thủ công qua Excel                                     │
│   ──> 3. Tính toán số lượng cần đặt bổ sung                 │
│   ──> 4. Gửi yêu cầu mua hàng và cập nhật kế hoạch         │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất?                            │
│   Bước 2–3 (⏱ 45 phút/lần, 2 lần/tuần)                    │
│       Phân tích đa nguồn dữ liệu thủ công dễ sai lệch        │
│       Sai dự báo 25–35% dẫn đến dừng dây chuyền hoặc        │
│       phụ tùng tồn kho dư ~15% giá trị hàng năm             │
│                                                             │
│ AI có thể nhảy vào ở bước nào?                              │
│   Bước 2–3: Agent tổng hợp ERP + lịch sản xuất, chạy       │
│   model dự báo chuỗi thời gian (Prophet/LSTM), đề xuất     │
│   số lượng đặt hàng kèm mức tin cậy.                       │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│   - Sai lệch dự báo: 30% xuống dưới 10%                     │
│   - Thời gian ra quyết định: 45 phút đến dưới 5 phút       │
│   - Tỉ lệ dừng dây chuyền do thiếu phụ tùng: giảm 50%      │
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [ ] LLM  [x] Agent│
│   (Agent: LLM điều phối + ML model dự báo + ERP connector) │
└─────────────────────────────────────────────────────────────┘
```

---

```
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2                                       │
│                                                             │
│ Bài toán: Tự động xác thực và cập nhật điểm đón/đến mới    │
│           khi khách Xanh SM thay đổi giữa chuyến đi.       │
│ Công ty thành viên: [x] Xanh SM (GSM)                      │
│                                                             │
│ Ai đang đau (Actor)?                                        │
│   Điều phối viên (dispatcher) và tài xế.                    │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Nhận yêu cầu đổi vị trí từ khách qua app/điện thoại  │
│   ──> 2. Dispatcher kiểm tra vị trí mới trên bản đồ        │
│   ──> 3. Xác thực địa chỉ có hợp lệ và tiếp cận được       │
│   ──> 4. Cập nhật chuyến đi trong hệ thống điều vận        │
│   ──> 5. Thông báo lại cho tài xế và khách                  │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất?                            │
│   Bước 2–3 (⏱ 8–12 phút/lượt, 500 lượt/ngày)             │
│   → Dispatcher phải thủ công tra bản đồ + gọi xác nhận     │
│   → Xác thực sai gây tài xế đến nhầm điểm ~8% chuyến      │
│     → mỗi sự cố tốn thêm khoảng 15 phút + refund phí             │
│                                                             │
│ AI có thể nhảy vào ở bước nào?                              │
│   Bước 2–3: Agent gọi Maps API để geocode + validate địa   │
│   chỉ, dùng LLM để parse địa chỉ mơ hồ ("gần chợ Bến      │
│   Thành, cổng B"), tự động cập nhật hệ thống nếu tin cậy   │
│   cao; escalate dispatcher nếu không chắc.                  │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│   - Thời gian xử lý: 10 phút ──> dưới 90 giây              │
│   - Tỉ lệ xác thực vị trí chính xác: 92% ──> 98% +          │
│   - Giảm dispatcher workload: ~4 giờ/ngày (500 lượt × 12s) │
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [ ] LLM  [x] Agent│
│   (Agent: LLM parse địa chỉ + Maps API validate + rule     │
│    confidence threshold → auto-update hoặc HITL)           │
└─────────────────────────────────────────────────────────────┘
```

---

```
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                                       │
│                                                             │
│ Bài toán: Phát hiện sớm rò rỉ / sự cố đường ống nước      │
│           tại khu đô thị Vinhomes dựa trên dữ liệu         │
│           lưu lượng từ smart meter từng hộ/tầng.           │
│ Công ty thành viên: [x] Vinhomes                            │
│                                                             │
│ Ai đang đau (Actor)?                                        │
│   Kỹ thuật vận hành tòa nhà (building engineer) và         │
│   cư dân bị ảnh hưởng khi rò rỉ phát hiện muộn.           │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Cư dân phát hiện nước rò / hóa đơn bất thường        │
│   ──> 2. Gọi hotline báo sự cố                              │
│   ──> 3. Kỹ thuật viên đến kiểm tra trực tiếp từng đoạn   │
│   ──> 4. Xác định vị trí rò và cô lập van                  │
│   ──> 5. Lập phiếu sửa chữa + xử lý                        │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất?                            │
│   Bước 1–3 (⏱ 2–6 giờ từ khi rò đến khi phát hiện)        │
│   ──>  Phát hiện thụ động (chờ cư dân báo) ──>  thất thoát      │
│     nước trung bình 200–500 lít trước khi xử lý            │
│   ──>  ~15% sự cố phát hiện > 24 giờ gây hư hại kết cấu      │
│                                                             │
│ AI có thể nhảy vào ở bước nào?                              │
│   Bước 1 (proactive detection): Rule engine đọc luồng      │
│   dữ liệu smart meter theo thời gian thực, phát hiện       │
│   deviation so với baseline hộ đó; LLM tổng hợp alert     │
│   thành báo cáo ngôn ngữ tự nhiên cho kỹ thuật viên,      │
│   đề xuất vị trí ưu tiên kiểm tra dựa trên topology       │
│   đường ống (graph data).                                   │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│   - Thời gian phát hiện: 2–6 giờ ──> dưới 15 phút          │
│   - Tỉ lệ phát hiện chủ động (không chờ báo): 20% ──> 85% │
│   - Thất thoát nước/sự cố: ~350 lít ──> dưới 50 lít        │
│                                                             │
│ Quick Architecture: [ ] No AI  [x] Rule  [ ] LLM  [ ] Agent│
│   Core: Rule threshold engine (flow deviation ±30%,        │
│   pressure drop >10% trong 15 phút) → alert.              │
│   LLM layer (optional): tổng hợp report + gợi ý            │
│   vị trí kiểm tra từ lịch sử sự cố tương tự.              │
└─────────────────────────────────────────────────────────────┘
```
