# 04 — Reflection Cá Nhân

Qua lab này, tôi nhận ra sai lầm phổ biến nhất khi triển khai AI là chỉ nhìn vào các chỉ số bề nổi (Activation/Productivity) như "AI đã xử lý bao nhiêu request" hoặc "Tiết kiệm bao nhiêu giờ". 

Nếu áp dụng vào hệ thống AI mà tôi đang phát triển, tôi nhận thấy một giả định tôi cần sửa: "AI sinh ra kết quả nhanh là thành công". Thực tế, nếu không đo lường **% Code/Output retained** (người dùng giữ lại bao nhiêu phần trăm kết quả AI mà không sửa) và **Chất lượng sau khi AI can thiệp** (Quality/Trust layer), thì doanh nghiệp có nguy cơ bị "ảo giác năng suất". Năng suất chỉ là chi phí giả định, còn code hoạt động được mới là giá trị thật.

Vì thế, dashboard của các hệ thống AI không thể thiếu các Guardrail metrics (ví dụ: Repeat inquiry rate hoặc Bug rate) để làm đối trọng với tốc độ. Nếu thời gian xử lý giảm mạnh mà Guardrail metric chuyển sang màu đỏ, dự án cần lập tức "pivot" (chuyển sang human-in-the-loop hoặc retraining) thay vì mù quáng scale.
