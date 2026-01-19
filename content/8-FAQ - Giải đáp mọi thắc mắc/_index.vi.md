---
title: "FAQ - Giải đáp mọi thắc mắc"
date: 2025-10-17T00:00:00Z
weight: 8
chapter: false
pre: " <b> 8. </b> "
---

### AWS Free Tier 2025 Basics

**❓Q1: AWS Free Tier 2025 khác gì so với Free Tier cũ?**
A: Những điểm khác biệt chính:
- **$200 credit** ($100 ban đầu + $100 từ tasks) thay vì $0
- **2 gói lựa chọn** (Free Plan vs Paid Plan) thay vì 1 gói
- **6 tháng bảo vệ** (Free Plan) thay vì 12 tháng
- **Tự động đóng tài khoản** khi hết credit (Free Plan)
- **30+ Always Free services** vẫn giữ nguyên

**❓Q2: Tôi có tài khoản AWS từ 2024, có được hưởng Free Tier 2025 không?**
A: Không. AWS Free Tier 2025 chỉ áp dụng cho tài khoản được tạo **sau ngày 15/7/2025**. Tài khoản cũ vẫn sử dụng Free Tier truyền thống.

**❓Q3: Nên chọn Free Plan hay Paid Plan?**
A: 
- **Free Plan** nếu: Học tập, thử nghiệm, prototype, không cần production services
- **Paid Plan** nếu: Xây dựng production app, cần access đầy đủ services, có kinh nghiệm AWS

### Credit và Billing

**❓Q4: Làm sao để kiểm tra số credit còn lại?**
A: Truy cập [AWS Billing Console](https://console.aws.amazon.com/costmanagement/) → Credits section để xem chi tiết.

**❓Q5: Credit có thể chuyển sang tài khoản khác không?**
A: Không. Credit chỉ áp dụng cho tài khoản được cấp và không thể transfer.

**❓Q6: Services nào KHÔNG được cover bởi credit?**
A: Một số services không áp dụng credit:
- Reserved Instances
- Savings Plans  
- AWS Marketplace (một số products)
- Support Plans
- Domain registration

### 5 Nhiệm vụ kiếm credit

**❓Q7: Tôi có thể làm 5 nhiệm vụ nhiều lần để có thêm credit không?**
A: Không. Mỗi nhiệm vụ chỉ được tính credit 1 lần duy nhất.

**❓Q8: Nếu tôi làm sai 1 nhiệm vụ, có thể làm lại không?**
A: Có. Bạn có thể làm lại nhiệm vụ cho đến khi hoàn thành đúng.

**❓Q9: Nhiệm vụ nào khó nhất và dễ nhất?**
A: 
- **Dễ nhất:** Set up AWS Budgets (10-15 phút)
- **Khó nhất:** Create RDS Database (30-40 phút + waiting time)

### Troubleshooting

**❓Q10: Tại sao tôi bị charge dù còn credit?**
A: Có thể do:
- Sử dụng services không được cover bởi credit
- Vượt quá Free Tier limits
- Sử dụng resources ở region không eligible
- Data transfer charges

**❓Q11: Làm sao để tránh unexpected charges?**
A: 
- Set up billing alerts ở multiple thresholds
- Use AWS Budgets với strict limits
- Enable Cost Anomaly Detection
- Review costs daily trong tuần đầu

**❓Q12: Tài khoản Free Plan tự động đóng khi nào?**
A: Khi:
- Hết 6 tháng từ ngày tạo tài khoản, HOẶC
- Credit balance = $0
- Whichever comes first
---
