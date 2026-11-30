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

Chạy `./aws/lab.sh deploy-tf v1` để triển khai chatbot lên ECS Fargate, sau đó chạy `./aws/lab.sh verify`. Health check `/healthz` đạt, `/version` khớp cấu hình, và `/chat` trả lời.

```text
Deployed v1 (sha256:a9030affb0274b8184b95079f7fcf59028ca70f7ab0d280de53bb4e9723d90ec). Run aws/lab.sh endpoint to get the task URL.
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4.1-mini", "provider": "openrouter", "request_id": "57ebfe5ceab5416ba728e049c5266d6c", "reply": "Theo ghi chú Day 16 về triển khai chatbot trên cloud:\n\n- Trên AWS: \n  1. Đưa image chatbot lên ECR (Elastic Container Registry).\n  2. ECS (Elastic Container Service) lập lịch chạy dịch vụ.\n  3. Fargate cung cấp tài nguyên tính toán.\n  4. CloudWatch nhận và quản lý logs.\n\n- Trên Google Cloud:\n  1. Lưu image chatbot vào Artifact Registry.\n  2. Cloud Run vận hành container.\n  3. Cloud Logging nhận logs.\n\n- Về xử lý secret:\n  Khi khởi động container, cung cấp credentials (bí mật) một cách an toàn, không lưu trực tiếp trong image hay trong logs ứng dụng."}
```

## Đối chiếu log

```text
2026-11-30T10:25:13.962000+00:00 ecs/chatbot/8463e69d3aad4ac29c27f607bda64742 INFO:     chat_ok request_id=57ebfe5ceab5416ba728e049c5266d6c version=v1 latency_ms=6248 tool_calls=3
```

Log CloudWatch có cùng `request_id` và release `v1` với `DAY16_SMOKE`. Log ghi `latency_ms=6248` và `tool_calls=3`.

## Danh tính, đường request và secret

- Phiên AWS CLI của người triển khai dùng profile `day16-sandbox` và role `AccountFullAccessRole`. Terraform dùng phiên này để tạo hạ tầng của lab.
- Secret `day16/day16-2a202603595-tf/llm-api-key/openrouter` được tạo bằng `./aws/lab.sh create-secret` trong AWS Secrets Manager trước khi deploy. Task definition trỏ đến secret này qua biến `LLM_API_KEY`.
- ECS dùng task execution role `day16-2a202603595-tf-execution` để kéo image từ ECR, gửi log đến CloudWatch và đọc secret đã chỉ định. ECS đưa key vào biến môi trường `LLM_API_KEY` khi container khởi động.
- Máy học viên gửi HTTP tới IPv4 công cộng của task Fargate trên cổng TCP `8080`. Security group cho phép IPv4 của máy học viên theo CIDR `/32`. Chatbot gọi OpenRouter qua HTTPS và trả kết quả về cho máy học viên.

## Dọn tài nguyên

Chạy `./aws/lab.sh destroy-tf` cho lab `day16-2a202603595-tf` tại `ap-southeast-2`.

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202603595-tf
```

Sau đó chạy `aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"`. AWS trả về tên secret và thời điểm dự kiến xóa.

```json
{
  "Name": "day16/day16-2a202603595-tf/llm-api-key/openrouter",
  "DeletionDate": "2026-12-30T17:27:08.842000+07:00"
}
```
