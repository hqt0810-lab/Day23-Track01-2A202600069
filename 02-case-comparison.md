# 02 — Case Comparison

## B. Case Comparison — nhóm

| Trường | Case thành công / tín hiệu tốt | Case cảnh báo / thất bại |
|---|---|---|
| Case | GitHub Copilot cho Developer | Klarna Customer Support AI |
| Workflow có AI | Gợi ý code, viết boilerplate, tạo unit test | Phân loại chat, tự động trả lời khách hàng |
| Metric chính | PR acceptance rate, Thời gian hoàn thành task | Volume chat AI xử lý (2/3), Thời gian giảm (11p -> 2p) |
| Metric đó chứng minh được gì? | AI tạo ra code có thể dùng được (Quality) và lập trình viên code nhanh hơn (Productivity). | AI có thể trả lời cực kỳ nhanh và chịu tải rất tốt (Productivity/Activation). |
| Metric đó chưa chứng minh được gì? | Security/Vulnerability của đoạn code AI sinh ra (có tạo thêm nợ kỹ thuật không). | Mức độ hài lòng của khách hàng và tỉ lệ giải quyết dứt điểm vấn đề (Quality/Trust). |
| Thiếu metric nào? | Security defect rate in AI code | CSAT phân loại theo tier, Repeat inquiry rate |
| Bài học cho dashboard nhóm | Đo hiệu suất phải đi kèm với chất lượng đầu ra (Code acceptance). | Không dùng Tốc độ để đánh giá toàn bộ thành công. Phải có chỉ số đánh giá độ rủi ro/chất lượng. |

## Câu chốt

```markdown
Case thành công dạy nhóm tôi rằng: Tăng tốc độ là tốt, nhưng giá trị cốt lõi nằm ở chất lượng đầu ra (được accept).

Case cảnh báo / thất bại dạy nhóm tôi rằng: Nếu chỉ tối ưu hóa số lượng và thời gian, ta có thể hy sinh trải nghiệm người dùng cuối cùng.

Vì vậy dashboard nhóm tôi phải: Kết hợp song song các chỉ số Productivity với Quality/Trust. Khi Productivity tăng, Quality không được phép giảm dưới baseline.
```
