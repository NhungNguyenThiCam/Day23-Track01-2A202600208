# Cá nhân - Day 23: Change Management & AI Adoption

## 1. Ghi chú thách thức áp dụng AI (Personal Fail Scan)

| Trường | Tình huống 1 | Tình huống 2 |
|---|---|---|
| **Tình huống** | **Rào cản ngôn ngữ**: AI soạn thảo nội dung tiếng Việt. | **Giới hạn dữ liệu nội bộ (Data Silos)**: AI hỗ trợ quy trình riêng. |
| **Dấu hiệu bị kẹt** | Model chỉ giỏi tiếng Anh, tiếng Việt bị sai ngữ pháp và sắc thái. | AI giỏi kiến thức chung nhưng không biết về quy trình/dữ liệu nội bộ. |
| **Hệ quả** | Phải dịch trung gian hoặc sửa thủ công, làm giảm độ chính xác và tính tiện lợi. | Phải mồi context liên tục khiến quy trình cồng kềnh, không nhanh như kỳ vọng. |
| **Giả thuyết nguyên nhân** | Model training data bias (ưu tiên tiếng Anh), thiếu workflow kiểm soát chất lượng ngôn ngữ. | Thiếu hệ thống RAG hoặc Knowledge Base tích hợp sẵn cho AI. |

---

## 2. Bảng Điền Case Evidence Matrix (IBM Watson)

| Trường | Nội dung |
|---|---|
| **Case** | IBM Watson for Oncology tại MD Anderson Cancer Center |
| **AI được dùng trong quy trình nào?** | Hỗ trợ bác sĩ đưa ra khuyến nghị phác đồ điều trị ung thư dựa trên dữ liệu bệnh nhân. |
| **Người dùng chính là ai?** | Các bác sĩ chuyên khoa ung thư (Oncologists). |
| **Họ đo chỉ số gì?** | Khả năng tạo khuyến nghị, số lượng khuyến nghị được tạo, các chỉ số sử dụng trong giai đoạn pilot. |
| **Chỉ số đó thuộc lớp nào?** | Activation / Engagement |
| **Chỉ số đó chứng minh được gì?** | Hệ thống có thể vận hành về mặt kỹ thuật ở mức pilot/operational prototype. |
| **Chỉ số đó chưa chứng minh được gì?** | Giá trị lâm sàng (clinical validity), sự tin tưởng của bác sĩ, cải thiện kết quả điều trị bệnh nhân. |
| **Thiếu chỉ số nào?** | Physician acceptance/override rate, expert concordance, safety metrics, clinical outcomes. |
| **Rủi ro lớn nhất** | Trust gap: Bác sĩ không tin khuyến nghị hoặc hệ thống không tích hợp tốt với quy trình lâm sàng thực tế. |
| **Bài học cho dashboard nhóm** | Phải đo Quality + Trust + Human Acceptance thay vì chỉ đo các chỉ số Usage đơn thuần. |

## 3. Câu Chốt Của Nhóm

Case thất bại (IBM Watson) dạy nhóm tôi rằng: Một hệ thống AI dù mạnh mẽ về mặt kỹ thuật nhưng nếu không thiết kế các chỉ số đo lường sự tin tưởng (Trust) và không khớp với quy trình làm việc thực tế (Workflow fit) thì sẽ bị người dùng đào thải.

Vì vậy dashboard nhóm tôi phải tránh: Việc chỉ tập trung vào các "Vanity Metrics" như số lượng prompt hay lượt đăng nhập mà thiếu đi các chỉ số về chất lượng đầu ra (Quality) và sự chấp nhận của con người (Acceptance Rate).