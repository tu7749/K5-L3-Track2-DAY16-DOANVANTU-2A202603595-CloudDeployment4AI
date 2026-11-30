# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | ĐOÀN VĂN TÚ · `2A202603595` |
| Cloud và cách triển khai | AWS · Terraform |
| Tên lab và Region | `day16-2a202603595-tf` · `ap-southeast-2` (Sydney) |
| Release, provider và model | `v1` · `openrouter` · `openai/gpt-4.1-mini` |
| Image digest | `sha256:a9030affb0274b8184b95079f7fcf59028ca70f7ab0d280de53bb4e9723d90ec` |

## Deploy và kiểm chứng API

Chạy `./aws/lab.sh deploy-tf v1` để triển khai chatbot lên ECS Fargate. Image digest được lấy từ task definition trong Terraform state của lượt chạy. Lệnh `./aws/lab.sh verify` xác nhận `/healthz` đạt, `/version` khớp cấu hình và `/chat` trả lời.

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4.1-mini", "provider": "openrouter", "request_id": "3eb7db0c4f5a4017b2b29974d5b54b2f", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính như sau:\n\n- Trên AWS: Đưa ảnh (image) chatbot lên ECR, sử dụng ECS để lập lịch chạy service, Fargate cung cấp máy tính xử lý, và CloudWatch nhận log.\n\n- Trên Google Cloud: Đưa ảnh chatbot lên Artifact Registry, dùng Cloud Run để phục vụ container, và Cloud Logging nhận log.\n\nBạn có muốn tôi giải thích chi tiết từng bước này không?"}
```

## Đối chiếu log

```text
2026-11-30T10:01:56.836000+00:00 ecs/chatbot/6f9d7bd8686a46fbbf536b52968f6ca6 INFO:     chat_ok request_id=3eb7db0c4f5a4017b2b29974d5b54b2f version=v1 latency_ms=5916 tool_calls=2
```

Dòng CloudWatch có cùng `request_id` và release `v1` với `DAY16_SMOKE`. Log ghi `latency_ms=5916` và `tool_calls=2`.

## Danh tính, đường request và secret

- Phiên AWS CLI của người triển khai dùng profile `day16-sandbox` và role `AccountFullAccessRole`. Terraform dùng phiên này để tạo hạ tầng của lab.
- Secret `day16/day16-2a202603595-tf/llm-api-key/openrouter` được tạo bằng `./aws/lab.sh create-secret` trong AWS Secrets Manager trước khi deploy. Task definition trỏ đến secret này qua biến `LLM_API_KEY`.
- ECS dùng task execution role `day16-2a202603595-tf-execution` để kéo image từ ECR, gửi log đến CloudWatch và đọc secret đã chỉ định. ECS đưa key vào biến môi trường `LLM_API_KEY` khi container khởi động.
- Máy học viên gửi HTTP tới IPv4 công cộng của task Fargate trên cổng TCP `8080`. Security group cho phép IPv4 của máy học viên theo CIDR `/32`. Chatbot gọi OpenRouter qua HTTPS và trả kết quả về cho máy học viên.

## Dọn tài nguyên

- Đã chạy `./aws/lab.sh destroy-tf` cho lab `day16-2a202603595-tf` tại `ap-southeast-2`. Terraform state còn 0 tài nguyên được quản lý. Chờ bổ sung dòng `cleanup_ok` từ Terminal.
- Secret OpenRouter do học viên tạo. Chờ kết quả lên lịch xóa có `DeletionDate`.
