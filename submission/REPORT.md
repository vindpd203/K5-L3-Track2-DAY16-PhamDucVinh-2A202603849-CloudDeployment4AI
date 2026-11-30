# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Phạm Đức Vinh · 2A202603849 |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1`), ECS Fargate |
| Tên lab và Region | `day16-2a202603849` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openrouter` · `baidu/ernie-5.5-flash-preview:free` |
| Image digest | `sha256:c5e8ffac1900203871662275de699cae28ad6d6a587572bc9df5cfeae6e76203` |

## Deploy và kiểm chứng API

Dán dòng xác nhận deploy và kết quả `DAY16_SMOKE` từ lượt chạy cloud.

```text
Apply complete! Resources: 15 added, 0 changed, 0 destroyed.
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
Deployed v1 (sha256:c5e8ffac1900203871662275de699cae28ad6d6a587572bc9df5cfeae6e76203). Run aws/lab.sh endpoint to get the task URL.
```

ECS service `chatbot` trên cluster `day16-2a202603849`: `status=ACTIVE`, `launchType=FARGATE`, `running=1/1`, `rolloutState=COMPLETED`.

Kết quả `./aws/lab.sh verify` (health `/healthz`, `/version`, `/chat`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "baidu/ernie-5.5-flash-preview:free", "provider": "openrouter", "request_id": "6839919eb84343189e317d456af612a3", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính:\n\n1. Đóng gói chatbot thành container image.\n2. Đẩy image lên **ECR** (AWS) hoặc **Artifact Registry** (GCP).\n3. Triển khai container:\n   - AWS: **ECS** điều phối service, **Fargate** cung cấp compute.\n   - GCP: **Cloud Run** phục vụ container.\n4. Gửi log về **CloudWatch** (AWS) hoặc **Cloud Logging** (GCP)."}
```

## Đối chiếu log

Dán dòng `chat_ok` khớp `request_id`. Ghi lại release và `tool_calls`.

Từ `./aws/lab.sh logs` (CloudWatch Logs, log group `/ecs/day16-2a202603849`, Region `ap-southeast-2`):

```text
2026-11-30T17:07:04.418000+00:00 ecs/chatbot/7e350007c95e43c28f46c883f5386520 INFO:     chat_ok request_id=6839919eb84343189e317d456af612a3 version=v1 latency_ms=3694 tool_calls=3
```

| Trường | Response `verify` | Log `chat_ok` |
| --- | --- | --- |
| `request_id` | `6839919eb84343189e317d456af612a3` | `6839919eb84343189e317d456af612a3` |
| Release | `v1` | `version=v1` |
| Tool calls | — | `tool_calls=3` |

## Danh tính, đường request và secret

Ghi ngắn gọn ai deploy, runtime dùng danh tính nào, request tới container bằng đường nào và runtime nhận key từ đâu.

- **Danh tính deploy:** IAM user của tôi trong account AWS cá nhân (profile AWS CLI `day16-sandbox`). Danh tính này tạo secret, build và push image lên ECR, chạy `terraform apply` để tạo VPC, security group, ECR, log group, IAM role, ECS cluster và service. Nó chỉ dùng trên máy của tôi, không đi vào container.
- **Danh tính runtime:** IAM role `day16-2a202603849-execution`, chỉ service `ecs-tasks.amazonaws.com` trong cùng account được assume. Role này có quyền tối thiểu: pull image từ đúng repo ECR, ghi log vào log group `/ecs/day16-2a202603849`, và `secretsmanager:GetSecretValue` trên đúng ARN secret của lab. Task không có task role, nên code chatbot không có credential AWS nào.
- **Đường request:** máy tôi → Internet → IP công cộng của task Fargate cổng `8080` (security group chỉ mở `8080/tcp` cho IP `/32` của tôi) → container `chatbot` (FastAPI) → gọi OpenRouter qua HTTPS `443` (egress chỉ mở 443) → trả response kèm `request_id` → container ghi `chat_ok` ra stdout → driver `awslogs` đẩy vào CloudWatch.
- **Secret và key:** tôi tự tạo secret `day16/day16-2a202603849/llm-api-key/openrouter` trong Secrets Manager (`ap-southeast-2`) bằng `./aws/lab.sh create-secret`, giá trị đọc từ `.env` trên máy tôi. Task definition chỉ chứa ARN của secret (`secrets.valueFrom`), không chứa key. Khi task khởi động, ECS agent dùng execution role để đọc secret và nạp vào container dưới biến môi trường `LLM_API_KEY`. Key không nằm trong image, Terraform variables hay log.

## Dọn tài nguyên

Ghi lệnh, tên lab và bằng chứng hoàn tất. Với AWS, thêm kết quả xóa secret bạn đã tạo.

Lệnh dọn (AWS Terraform), chạy từ gốc repo với `AWS_REGION=ap-southeast-2` và `LAB_NAME=day16-2a202603849`, sau khi xong L4:

```bash
./aws/lab.sh destroy-tf
```

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202603849
```

Xóa secret đã tự tạo:

```bash
aws secretsmanager delete-secret --region ap-southeast-2 --secret-id "$AWS_LLM_SECRET_ARN"
```

```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:<ACCOUNT>:secret:day16/day16-2a202603849/llm-api-key/openrouter-aQBuzx",
    "Name": "day16/day16-2a202603849/llm-api-key/openrouter",
    "DeletionDate": "2026-12-31T00:16:54.623000+07:00"
}
```

Kiểm tra lại sau khi dọn: ECS cluster `INACTIVE`, ECR repo `RepositoryNotFound`, log group không còn, IAM role `NoSuchEntity`, security group không còn, SSM parameter của lab không còn, secret đã có `DeletedDate` (chờ xóa hẳn sau 30 ngày), không còn VPC `day16-*` hay ECS cluster nào trong Region.

## Phần tự chọn hoặc lỗi còn gặp

Nếu có, ghi kết quả `v1 → v2 → v1` hoặc bước bị chặn cùng thông báo lỗi và phần đã xác minh.

### L4 · Phát hành và quay lui `v1 → v2 → v1`

| Bước | Lệnh | Task definition | `APP_VERSION` | Image digest | `verify` | `chat_ok` |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `deploy-tf v1` | `day16-2a202603849:1` | `v1` | `sha256:c5e8ffac1900…` | `version: v1` · `6839919e…` | `version=v1` |
| 2 | `deploy-tf v2` | `day16-2a202603849:2` | `v2` | `sha256:c5e8ffac1900…` | `version: v2` · `6d4dfa51…` | `version=v2` |
| 3 | `deploy-tf v1` | `day16-2a202603849:3` | `v1` | `sha256:c5e8ffac1900…` | `version: v1` · `824e1b6c…` | `version=v1` |

```text
DAY16_SMOKE {"status": "ok", "version": "v2", "model": "baidu/ernie-5.5-flash-preview:free", "provider": "openrouter", "request_id": "6d4dfa5189824afb8a5428c62d8a6c49", "reply": "…"}
2026-11-30T17:10:06.596000+00:00 ecs/chatbot/e4f4f8e5abfb4b6f9485811aa8504f98 INFO:     chat_ok request_id=6d4dfa5189824afb8a5428c62d8a6c49 version=v2 latency_ms=4050 tool_calls=2
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "baidu/ernie-5.5-flash-preview:free", "provider": "openrouter", "request_id": "824e1b6cb0d24d1aa4768710c2dcf9ea", "reply": "…"}
2026-11-30T17:14:24.915000+00:00 ecs/chatbot/9cd2edd492554962b515a83aa8c28229 INFO:     chat_ok request_id=824e1b6cb0d24d1aa4768710c2dcf9ea version=v1 latency_ms=5076 tool_calls=2
```

ECR (tag bất biến) giữ cả hai tag `v1` và `v2`. Code không đổi giữa hai bản nên build ra cùng digest; mỗi release là một task definition mới với `APP_VERSION` khác nhau. Lệnh `deploy-tf v1` lần hai tìm thấy tag `v1` sẵn có, không build lại, chỉ tạo task definition mới trỏ về digest đó và ECS thay task cũ.

### Lỗi đã gặp và cách xử lý

1. **Region bị khóa:** account AWS đăng ký theo cách mới (project có giới hạn chi tiêu) bị SCP của Organization chặn mọi Region ngoài `ap-southeast-2`. `create-secret` ở `us-east-1` báo `AccessDeniedException ... explicit deny in a service control policy`. Đã chuyển toàn bộ lab sang `ap-southeast-2`.
2. **Git Bash trên Windows:** `aws.exe` không đọc được đường dẫn `/tmp/...` của `create-secret` (đổi bằng `cygpath -m`); `logs` bị đổi `/ecs/...` thành đường dẫn Windows (thêm `MSYS_NO_PATHCONV=1`); `smoke.py` lỗi `UnicodeEncodeError` khi in tiếng Việt (thêm `PYTHONIOENCODING=utf-8`). Script shell cũng bị checkout với CRLF, đã chuyển về LF.
3. **IP công cộng thay đổi:** nhà mạng luân phiên 2 IP công cộng nên `verify` bị `URLError` (timeout). Đã thêm IP thứ hai vào security group (`8080/tcp`, `/32`). Khi quay lui, `deploy-tf v1` lấy phải IP thứ hai và Terraform báo `InvalidPermission.Duplicate`; chạy lại với `STUDENT_CIDR` cố định bằng IP ban đầu thì thành công.
4. **Model free bị giới hạn tốc độ:** `/chat` đôi khi trả `502` vì OpenRouter trả `TooManyRequestsResponseError` (log `chat_failed`). Thử lại sau 60 giây thì thành công.
5. **Đổi tên lab:** lượt chạy thử đầu tiên dùng tên `day16-nhomf88-tf`, đã dọn (`cleanup_ok lab=day16-nhomf88-tf`) và xóa secret. Toàn bộ bằng chứng trên lấy từ lượt chạy lại với tên `day16-2a202603849` theo MSSV.
