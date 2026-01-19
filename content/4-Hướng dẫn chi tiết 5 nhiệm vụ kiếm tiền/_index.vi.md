---
title: "Hướng dẫn chi tiết 5 nhiệm vụ \"kiếm tiền\""
date: 2025-10-17T00:00:00Z
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

### Task 1: Launch EC2 Instance - $20 credit

**Mục tiêu:** Tạo và quản lý máy ảo trên AWS cloud

**Các bước thực hiện:**
1. **Truy cập EC2 Console**
    - Chọn task **Launch an instance using EC2**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/16.png)
    - Nhấn **Start activity**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/17.png)
2. **Tạo Instance**
    - Nhập **Instance name** `Test Instance`
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/18.png)
    - Chọn **AMI**
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/19.png)
    - Chọn **Hardware** (Nhưng trong bài này ta sẽ giữ nguyên Hardware default)
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/20.png)
    - Nhấn **Create new key pair**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/21.png)
    - Nhập **Key pair name** `first-kp`
    - Chọn **RSA**
    - Chọn **.pem**
    - Nhấn **Create key pair**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/22.png)
    - Chọn **Key pair** vừa tạo
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/23.png)
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/24.png)
    - Chọn **Create security group**
    - Giữ nguyên các **Checkbox default**
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/25.png)
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/26.png)
    - Review các **Settings** và chọn **Launch Instance**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/27.png)
3. Tạo **EC2 Instance** thành công
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/28.png)
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/29.png)
    - Nhấn **Instance id** trên thanh thông báo tạo **Instance** thành công
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/30.png)
    - Nhấn **Finish**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/31.png)
4. **Clean Up**
   - Terminate instance sau khi hoàn thành
   - Nhấn **Instance state**
   - Nhấn **Terminate (delete) instance**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/32.png)
    - Nhấn **Terminate (delete)**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/33.png)
    - Xóa **Thành công**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/34.png)
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/35.png)

### Task 2: Amazon Bedrock Playground - $20 credit

**Mục tiêu:** Trải nghiệm AI/ML với foundation models

**Các bước thực hiện:**

1. Tìm widget **"Explore AWS"** trên [AWS Console Home](https://console.aws.amazon.com/)
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/36.png)
2. **Truy cập Bedrock Console**
    - Chọn task **Use a foundation model in the Amazon Bedrock**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/37.png)
    - Nhấn **Start activity**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/38.png)
3. **Chọn Model**
    - Nhấn **Select model**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/39.png)
    - Chọn **Claude 3 Haiku**
    - Nhấp **Apply**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/40.png)
    - Nhập **Các thông tin đầy đủ hợp lệ**
    - Nhập nội dung cho **Describe your use case**
        ```
        Development and Testing Environment: Evaluating various foundation models (Claude, Llama, Titan, etc.) to identify the best-fit solution for our web application requirements. This includes testing model performance, response quality, latency, and cost-effectiveness across different use cases.
        ```
    - Nhấn **Submit use case details**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/41.png)
- Nếu **không có lỗi** thì tiếp tục đến bước [Tạo Prompt](#5-tạo-prompt)
4. Còn nếu gặp lỗi như hình dưới, thì ta tiến hành [Raise support cho AWS](https://console.aws.amazon.com/support/home) theo các bước sau
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/42.png)
    - Nhấn **Create case**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/support-1.png)
    - Chọn **Account and billing**
    - **Service:** Account Activation
    - **Category:** Bedrock Allowlisting
    - **Severity:** General question
    - Nhấn **Next step**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/support-2.png)
    - Nhập **Subject:** `Request approval for Anthropic Claude model access`
    - Nhập **Description** 
        ```
        I submitted my use case details for Anthropic Claude models through the Amazon Bedrock console, but I'm receiving an authorization error when trying to enable model access:

        "Your account is not authorized to perform this action."

        I have completed the use case submission form with details about my development and testing requirements for web application integration.

        Could you please review and approve access to Anthropic Claude models or another models for my account?

        Account ID: [Your AWS Account ID]
        Region: [your preferred region]

        Thank you.
        ```
    - Thay **[Your AWS Account ID]** thành **Account ID** của bạn
    - Thay **[your preferred region]** thành **Region** mà bạn muốn
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/support-3.png)
    - Nhập **Các thông tin đầy đủ hợp lệ**
    - Nhấn **Next Step**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/support-4.png)
    - Chọn **Contact us**
    - Chọn **Web**
    - Nhấn **Submit**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/support-5.png)

- Vậy là bạn đã **Raise support cho AWS** thành công, đội ngũ hỗ trợ sẽ liên hệ với bạn trong vòng 24h tới, trong lúc đó, chúng ta sẽ tiếp tục với các task còn lại
    - [Set up a cost budget using AWS Budgets](#task-3-set-up-aws-budgets---20-credit)
    - [Create a web app using AWS Lambda](#task-4-create-lambda-web-app---20-credit)
    - [Create an Amazon RDS Database](#task-5-create-rds-database---20-credit)

##### 5. Tạo Prompt
- Nếu bạn đã **Apply** hoặc **Được hỗ trợ** thành công, vậy thì chúng ta sẽ tiếp tục các bước sau
    - Viết 1 **prompt bất kỳ** để test
    - Nhấn **Run**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/78.png)
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/79.png)
    - Review **Câu trả lời** và nhấn **Finish**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/80.png)

### Task 3: Set up AWS Budgets - $20 credit
**Mục tiêu:** Thiết lập monitoring và alerts cho chi phí

**Các bước thực hiện:**
1. Tìm widget **"Explore AWS"** trên [AWS Console Home](https://console.aws.amazon.com/)
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/36.png)
2. **Truy cập Budgets Console**
    - Chọn task **Set up a cost budget using AWS Budgets**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/44.png)
    - Nhấn **Start activity**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/45.png)
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/46.png)
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/47.png)
    - Nhập **Email để nhận thông báo**
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/48.png)
    - Nhấn **Create budget**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/49.png)
3. **Budget** được tạo thành công
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/50.png)

### Task 4: Create Lambda Web App - $20 credit

**Mục tiêu:** Xây dựng serverless web application

**Các bước thực hiện:**
1. Tìm widget **"Explore AWS"** trên [AWS Console Home](https://console.aws.amazon.com/)
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/51.png)
2. **Truy cập Lambda Console**
    - Chọn task **Create a web app using AWS Lambda**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/52.png)
    - Nhấn **Start activity**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/53.png)
    - Chọn **Use a blueprint**
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/54.png)
    - Chọn **Getting started with Lambda HTTP**
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/55.png)
    - Nhập `http-function-url-tutorial`
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/56.png)
    - Chọn **Checkbox Acknowledgment**
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/57.png)
    - Nhấn **Create function**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/58.png)
3. **Create function** thành công
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/59.png)
    - Nhấn **Finish**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/60.png)
    - Nhấn **Actions**
    - Nhấn **Delete function**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/61.png)
    - Nhấn **Delete**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/62.png)
4. Delete **Thành công**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/63.png)

### Task 5: Create RDS Database - $20 credit

**Mục tiêu:** Thiết lập managed relational database

**Các bước thực hiện:**
1. Tìm widget **"Explore AWS"** trên [AWS Console Home](https://console.aws.amazon.com/)
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/64.png)
2. **Truy cập RDS Console**
    - Chọn task **Create an Amazon RDS Database**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/65.png)
    - Nhấn **Start activity**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/66.png)
3. **Create database**
    - Chọn **Easy create**
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/67.png)
    - Chọn **Aurora (PostgreSQL Compatible)**
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/68.png)
    - Nhấn **Next**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/69.png)
    - Nhấn **Create database**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/70.png)
    - Nhấn **Finish**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/71.png)
    - Đợi toàn bộ **Database** đổi sang trạng thái **Available**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/72.png)
4. **Clean up**
    - Chọn **database-1-instance-1**
    - Nhấn **Actions**
    - Nhấn **Delete**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/73.png)
    - Nhập `delete me`
    - Nhấn **Delete**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/74.png)
    - Chọn **database-1**
    - Nhấn **Actions**
    - Nhấn **Delete**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/75.png)
    - Bỏ chọn **Create final snapshot**
    - Chọn **Checkbox Acknowledgment**
    - Nhập `delete me`
    - Nhấn **Delete DB cluster**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/76.png)
    - Delete **Thành công**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/77.png)
- Xin chúc mừng! Vậy là bạn đã hoàn thành xong **Tất cả các task** và nhận được **200$ credit**
![Task-1](/images/4-H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/81.png)
- Hoặc kiểm tra đã nhận đủ 200$ credit [tại đây!](https://us-east-1.console.aws.amazon.com/billing/home?region=ap-southeast-2#/credits)
- Nếu bạn **Gặp lỗi** ở task **Bedrock** và đã được **Support** thành công, vui lòng quay trở lại task [Use a foundation model in the Amazon Bedrock](#task-2-amazon-bedrock-playground---20-credit) để hoàn thành nó, hoặc nếu chưa được xử lý thì có thể tiếp tục với các phần tiếp theo




