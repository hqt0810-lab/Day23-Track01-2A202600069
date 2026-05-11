# 03 — Product ROI Dashboard

## Part A — Adoption Context

### A.1 Thách Thức Nhóm Chọn

| Trường | Trả lời |
|---|---|
| Thách thức áp dụng AI | Team dev không dùng AI coding assistant thường xuyên vì sợ AI sinh code lỗi hoặc tạo security bug. |
| Tình huống xuất phát từ ai / ở đâu? | Team kỹ thuật (Software Engineers) tại công ty. |
| Dấu hiệu bị kẹt | Mua license cho cả team nhưng DAU chỉ đạt 20%, số lượng PR có dùng AI code rất thấp. |
| Vì sao thách thức này đáng giải quyết? | Chi phí license đắt, nếu dùng đúng cách có thể tăng 30% tốc độ ship tính năng, giảm burn rate. |

### A.2 Sản Phẩm / Công Cụ AI

| Trường | Trả lời |
|---|---|
| Tên sản phẩm / công cụ AI | AI Coding Assistant (Tương tự GitHub Copilot / Cursor) |
| Người dùng chính | Software Engineers (Frontend, Backend) |
| Bối cảnh sử dụng | Viết code hàng ngày trên IDE, review code, viết test. |
| Mục tiêu kinh doanh / học tập / vận hành | Tăng tốc độ hoàn thành sprint (Productivity), không làm giảm chất lượng code (Quality). |
| Không nằm trong phạm vi | Tự động deploy code lên production, thay thế hoàn toàn DevOps. |

### A.3 2-4 Quy Trình Chính

| # | Tên quy trình | Vai trò AI | Điểm người kiểm tra | Khi AI sai thì xử lý thế nào? |
|---|---|---|---|---|
| 1 | Viết boilerplate / logic mới | Generate (gợi ý code) | Dev review ngay trên IDE trước khi `Tab` accept. | Dev tự sửa tay hoặc prompt lại cụ thể hơn. |
| 2 | Viết Unit Test | Generate test cases | Dev chạy thử test, kiểm tra coverage. | Bổ sung missing edge cases, sửa logic test sai. |
| 3 | Review PR nội bộ | Summarize & Triage (tìm bug) | Senior Dev / Code Owner đọc review comment của AI. | Bỏ qua comment sai của AI (dismiss). |

### A.4 Chẩn Đoán Nhanh ADKAR

| Stage | Câu hỏi | Nhận định nhóm |
|---|---|---|
| Awareness | Người dùng có biết AI này giúp gì không? | Có, ai cũng biết AI có thể code. |
| Desire | Người dùng có muốn dùng không? | Có, nhưng nhiều người ngại vì code AI dài và khó đọc. |
| Knowledge | Người dùng có biết dùng đúng không? | **Không**, nhiều dev không biết cách viết prompt tốt (context quá ít). |
| Ability | Người dùng có đủ access, kỹ năng không? | Đã cấp license, nhưng kỹ năng prompting còn kém. |
| Reinforcement | Có cơ chế khiến họ quay lại dùng không? | Chưa có. |

**Barrier chính:** 
```markdown
Knowledge (Thiếu kiến thức về cách cung cấp context và prompt kỹ thuật).
```

### A.5 3 Tactic Áp Dụng

| Tactic | Nhắm vào barrier nào? | Áp dụng cho quy trình nào? | Người phụ trách | Khi nào hoàn thành? |
|---|---|---|---|---|
| 1 | Mở Workshop chia sẻ best prompt templates | Knowledge | Quy trình 1 & 2 | Engineering Manager | Cuối Tuần 1 |
| 2 | Cấu hình IDE chung (chia sẻ context file) | Knowledge / Ability | Quy trình 1 | Tech Lead | Cuối Tuần 2 |
| 3 | Leader board "PRs with AI assistance" | Reinforcement | Quy trình 1, 2, 3 | Scrum Master | Cuối tháng 1 |

---

## Part B — ROI Dashboard

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|---|---|---:|---:|---|---|---|---|
| Activation | % Dev dùng AI mỗi ngày (DAU) | 20% | > 70% | IDE Telemetry / License dashboard | Engineering Manager | Ép KPI DAU khiến dev bật tool nhưng không dùng. | Đo thêm số lượng code lines được accept. |
| Productivity | Lead time for changes (Time to merge PR) | 5 ngày | 3.5 ngày | Jira / GitHub CI | Scrum Master | Nhanh hơn nhưng bug sinh ra nhiều hơn. | Ghép với metric Bug Rate in Production. |
| Quality | PR Acceptance Rate (Lần đầu) | 65% | 75% | GitHub Insights | Tech Lead | Dev review hời hợt, accept đại (LGTM). | Yêu cầu QA test kỹ các PR có AI gen nhiều. |
| Trust | % AI suggested code retained after 1 week | ~10% | > 40% | Git blame / Telemetry | Tech Lead | Khó lấy data chính xác 100%. | Đo tương đối qua survey hoặc sample audit. |
| Value | Cost saving in Engineering Hours | $0 | $10k/tháng | Time-tracking tool | CTO | Số liệu thời gian tự báo cáo có thể không chuẩn. | Chéo data với Sprint Velocity. |

---

## Part C — Dashboard Mock

```text
[Activation]                 [Productivity]
DAU of AI Tool               Lead time for changes
Target: >70%                 Target: <3.5 days
(Current: 45% - 🟡)          (Current: 4 days - 🟡)

[Quality]                    [Trust]
PR Acceptance Rate           Code Retained (1 week)
Target: >75%                 Target: >40%
(Current: 80% - 🟢)          (Current: 25% - 🔴)

[Value]                      [Action / Decision]
Estimated Hours Saved        Invest in Context Tuning.
$4k / month                  (Retained code is low -> Context is bad)
```

---

## Part D — Decision Memo

1. **Nhóm đề xuất continue / pivot / kill?**
   **Continue with pivot in training.** Tiếp tục dùng nhưng tập trung mạnh vào việc hướng dẫn dev cách cung cấp context (Knowledge barrier), vì DAU tăng nhưng tỉ lệ code giữ lại (Trust) vẫn đỏ.
2. **Metric mạnh nhất là gì, vì sao?**
   **% AI suggested code retained after 1 week.** Vì nó chứng minh chất lượng thực sự của AI: Nếu code AI sinh ra bị xóa/sửa ngay sau đó, tức là AI tạo ra "ảo giác năng suất" chứ không phải năng suất thật.
3. **Metric nào đã thay sau red-team?**
   Thêm metric **Code Retained** để chống lại rủi ro "DAU cao nhưng toàn accept rồi xóa". Chỉnh sửa Activation metric từ "số lần bật" sang theo dõi thêm mức độ sử dụng sâu (Code acceptance volume).
4. **Trước khi scale, nhóm phải làm gì?**
   Thiết lập chuẩn (Standardized configuration) cho toàn bộ IDE của team để tự động đính kèm context (e.g. workspace rules), giúp AI viết code đúng kiến trúc công ty hơn, từ đó tăng Code Retained rate.
