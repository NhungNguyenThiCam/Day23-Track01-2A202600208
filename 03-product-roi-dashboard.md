# Bài 3: Product ROI Dashboard — VinEdu RAG Tutor (V2)

## Phần A — Thách Thức Và Phạm Vi Sản Phẩm
- **Sản phẩm:** VinEdu RAG Tutor (Trợ lý ôn thi đa phương thức dựa trên học liệu chính thống).
- **Thách thức:** Hallucination (AI bịa mốc thời gian/kiến thức) và Video Silos (Dữ liệu video bài giảng khó tìm kiếm nội dung bên trong).
- **Người dùng:** Sinh viên VinUni (Năm 1-4), tần suất sử dụng cao điểm trước kỳ thi (hàng ngày).
- **Workflow chính:**
    1. **Quy trình Truy xuất (Retrieval)**: User hỏi -> AI quét Vector DB (Video/Slide) -> Trả lời kèm Visual Citation (Link timestamp) -> SV click kiểm chứng video.
    2. **Quy trình Tổng hợp**: Upload Video bài giảng -> AI Transcription & Indexing -> AI Summary theo mục lục -> SV lưu Note.
    3. **Quy trình Kiểm chứng (Verification)**: AI gán Confidence Score dựa trên retrieval similarity + groundedness evaluation inspired by RAGAS -> Nếu thấp, hệ thống yêu cầu SV xác nhận thủ công sau khi xem lại đoạn video đó.

## Phần B — Dashboard Đo ROI (Sau Red-team)

| Layer | Metric | Baseline | Target | Data Source | Owner | Red-team Risk (Block 4) | Fix (V2 - Block 5) |
|---|---|---|---|---|---|---|---|
| **Activation** | % SV click xem lại nguồn (Citation Click) | 0% | 80% | App Analytics | Nhung (Dev) | SV chỉ đọc text AI mà không xem lại clip | **Guided verification flow:** Hiện pop-up nguồn cho các câu hỏi quan trọng |
| **Retention** | Exam-period Retention (Tỷ lệ quay lại kỳ thi) | 0% | 60% | App Analytics | PO | SV thấy AI trả lời sai mốc thời gian nên bỏ | Tối ưu Visual RAG để đảm bảo timestamp chuẩn < 2s |
| **Productivity** | Thời gian tìm 1 ý trong video bài giảng | 45p | 2p | User logs | PO | SV tìm nhanh nhưng không hiểu sâu | Thêm tính năng **Context Recap** (Tóm tắt đoạn trước/sau) |
| **Quality** | **Groundedness/Faithfulness Score** (RAG-grounded response consistency) | 0% | 90% | RAGas Tool | Nhung (Dev) | AI trích dẫn sai Slide vào nội dung nói | Cross-check giữa OCR Slide và Transcription |
| **Trust** | Citation Discrepancy (Tỷ lệ báo lỗi nguồn) | 0% | <10% | Bug Report | QA | SV lười báo lỗi, tin AI mù quáng | Thêm nút **"Wrong Source?"** to rõ cạnh timestamp |
| **Value** | Self-reported comprehension improvement + assessment performance correlation | N/A | 75% | Post-exam Survey | Lead TA | **Overreliance / academic integrity risk** | Đối chiếu lịch sử chat với kết quả thi (with student consent and anonymized analytics) |

## Phần C — Dashboard Mock
```text
┌────────────────────────────────────────┐ ┌────────────────────────────────────────┐
│ TILE 1: RELIABILITY (Faithfulness)     │ │ TILE 2: CITATION ENGAGEMENT            │
│ Current: 89% | Status: GREEN (Safe)    │ │ Click Rate: 72% | Error Report: 4%     │
└────────────────────────────────────────┘ └────────────────────────────────────────┘
┌────────────────────────────────────────┐ ┌────────────────────────────────────────┐
│ TILE 3: TIME EFFICIENCY (Video Search) │ │ TILE 4: DECISION                       │
│ Baseline: 45m -> Current: 1.5m         │ │ Recommendation: EXPAND TO ALL COURSES  │
└────────────────────────────────────────┘ └────────────────────────────────────────┘
```

## Phần D — Memo Quyết Định
1. **Khuyến nghị:** **CONTINUE** (Tiếp tục triển khai Pilot cho 30 sinh viên).
2. **Chỉ số mạnh nhất:** **Override Rate**. Đây là thước đo "Niềm tin định lượng" chính xác nhất, phản ánh AI thực sự hỗ trợ workflow thay vì tạo ra rác.
3. **Chỉ số thay thế sau Red-team:** Loại bỏ "Prompt Count" (Vanity Metric) và thay bằng "Learning Outcome" để đảm bảo AI phục vụ mục tiêu giáo dục.
4. **Trước khi scale:** Cần TA xác nhận **Citation accuracy >85% across 100 manually validated samples**.

## Phần E — Nhật Ký Thay Đổi V1 -> V2
- **V1 Issue:** Dashboard chỉ tập trung vào tốc độ (Productivity) mà quên mất rủi ro sinh viên lười tư duy.
- **V2 Fix:** Thêm lớp đo **Value** (Điểm số cải thiện) và cơ chế đối chiếu Oral-test để xác nhận SV thực sự hiểu bài.
- **V1 Issue:** Giả định SV sẽ tự giác kiểm tra nguồn dẫn.
- **V2 Fix:** Sau phản biện của "Risk role", đã thêm cơ chế **Dynamic Verification**: Hệ thống sẽ khóa chức năng "Submit" nếu sinh viên không mở link nguồn đối với các câu trả lời có Confidence Score thấp.

*The dashboard intentionally avoids vanity metrics such as prompt count and instead prioritizes groundedness, verification behavior, trust calibration, and measurable learning outcomes.*