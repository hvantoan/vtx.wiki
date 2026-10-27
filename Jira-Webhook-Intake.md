# Tiếp nhận webhook Jira (Jira Webhook Intake)

> **Khu vực:** Vận hành · **Nguồn:** [docs/runbooks/jira-webhook-intake.md](https://github.com/hvantoan/vtx/blob/main/docs/runbooks/jira-webhook-intake.md)

## Tổng quan

Webhook của Jira Cloud là điểm vào cho công việc tự động (VTX-2 / SPEC-AUTO-01):

```
Jira Cloud ──HTTPS──▶ gateway (nginx :49443) ──▶ backend (:49080)
  Issue updated      layer 1: path secret          layer 2: internal bearer
  + changelog        map PRIMARY/SECONDARY          GatewayAuthMiddleware
                     rewrite → /api/v1/…            tx: inbox+intent+outbox
```

Ba bảo đảm định hình mọi quyết định vận hành:

- **Khóa dedup:** `(jira_site_id, issue_id, changelog_id, target_status_id)` — một intent cho mỗi lần chuyển trạng thái, bất kể Jira gửi lại bao nhiêu lần.
- **Một transaction duy nhất:** một sự kiện được chấp nhận commit `jira_webhook_inbox` + `execution_intents` + `outbox_events` một cách nguyên tử (`pgx.Tx` qua `WithTx`).
- **Lỗi có thể thử lại thì không ghi dòng inbox nào.** Một phản hồi 503 để khóa dedup chưa được chiếm, nên lần gửi lại sẽ xử lý sạch sẽ. Lưu lượng có thể bỏ qua trả về 202, vì 4xx kéo dài khiến Jira tự động vô hiệu hóa webhook.

## Điều kiện tiên quyết / Cấu hình

### Cấu hình tenant đã xác minh

| Thiết lập | Giá trị | Đã xác minh |
|---|---|---|
| `JIRA_BASE_URL` | `https://vtxsolution.atlassian.net` | 2026-10-15 |
| `JIRA_SITE_ID` | `vtxsolution.atlassian.net` | 2026-10-15 |
| `start_status_ids` (dự án VTX) | **`10007`** ("Ready To Develope", mọi issue type) | `GET /rest/api/3/project/VTX/statuses` |

Transition `id=2` của "Ready To Develope" trong UI Jira là ID của **transition**,
không phải ID trạng thái; các status ID ở đây nằm trong dải `10000+`. Hãy xác
minh lại trước bất kỳ thay đổi trạng thái nào:

```bash
curl -u "$JIRA_API_EMAIL:$JIRA_API_TOKEN" "$JIRA_BASE_URL/rest/api/3/status"
```

### Chính sách tiếp nhận: đúng một nguồn chân lý

1. **YAML (đường chạy production):** `infra/compose/config/jira.yaml`, được mount
   thành `JIRA_CONFIG_PATH=/etc/vtx/jira.yaml`. Việc kiểm tra lúc khởi động là
   nghiêm ngặt và fail-closed: tệp không phân tích được, khóa lạ, danh sách dự
   án rỗng, hoặc `start_status_ids` rỗng/trùng/không phải số đều là lỗi fatal.
2. **Env kế thừa (chỉ trong cửa sổ migration):** `JIRA_PROJECT_ALLOWLIST` x
   `JIRA_READY_TO_DEV_STATUS_ID`, chỉ có hiệu lực khi `JIRA_CONFIG_PATH` chưa
   được đặt; đặt cả hai là lỗi lúc khởi động.

Stack cục bộ: `cp .env.example .env`, `infra/compose/nginx/gen_certs.sh`,
`make compose-up`; ma trận E2E: `./infra/scripts/test-jira-webhook.sh`.

## Quy trình

### 1. Cấu hình webhook Jira

1. Mở **System → Webhooks** trong Jira Administration (khả năng có mục này trên
   gói Free tùy tenant — hãy xác nhận trước).
2. Tạo webhook: **URL**
   `https://<public-host>/webhooks/<WEBHOOK_PATH_SECRET_PRIMARY>/jira`, sự kiện
   `Issue updated` (kèm changelog), JQL `project = VTX`.
3. Không thêm header tùy chỉnh nào — xác thực là path secret trong URL (lớp 1)
   cộng với token nội bộ do gateway chèn vào (lớp 2).

### 2. Chuyển env → YAML (thứ tự triển khai production)

1. Viết `jira.yaml` với `start_status_ids` đã được xác định, đã xác minh với
   tenant như mô tả ở trên.
2. Triển khai với `JIRA_CONFIG_PATH` được đặt **và** các khóa kế thừa bị gỡ
   trong cùng một bản phát hành; cơ chế kiểm soát kép sẽ hủy khởi động nếu cả
   hai cùng tồn tại.
3. Lần khởi động lành mạnh đầu tiên ghi log
   `jira intake config source=yaml projects=[...] status_ids=[...]`.
4. Rollback = quay lại bản phát hành trước (khôi phục các khóa env).

### 3. Xoay vòng bí mật (chồng lấn, không bao giờ đảo thứ tự)

1. Đặt `WEBHOOK_PATH_SECRET_SECONDARY=<new-secret>` trong `.env`.
2. `make compose-up` — gateway chấp nhận **cả hai** bí mật.
3. Cập nhật URL webhook trong Jira Admin sang đường dẫn bí mật mới.
4. Xác nhận các lần gửi trên đường dẫn mới (`outcome='accepted'`, access log đã
   được che).
5. Xóa `SECONDARY`, nâng `PRIMARY` lên giá trị mới, `make compose-up`. Chỉ đến
   lúc này bí mật cũ mới được loại bỏ — không mất mát lần gửi nào.

Áp dụng cách chồng lấn tương tự cho `GATEWAY_INTERNAL_AUTH_TOKEN`: backend chấp
nhận token mới trước, sau đó cập nhật env của gateway, rồi khởi động lại
gateway.

### 4. Triển khai lên production

```bash
docker compose --env-file .env \
  -f infra/compose/docker-compose.yml \
  -f infra/compose/docker-compose.prod.yml up -d
```

Overlay gỡ bỏ mọi cổng host trừ 49443 của gateway; bearer token của backend là
một thông tin xác thực, không phải một ranh giới, nên việc publish 49080 sẽ vô
hiệu hóa việc kiểm tra lớp 1.

## Kiểm chứng

1. **Chỉ gateway được publish.**

   ```bash
   docker compose --env-file .env -f infra/compose/docker-compose.yml \
     -f infra/compose/docker-compose.prod.yml config | grep -A2 'ports:'
   # expected: only gateway publishes 49443 -> 443

   curl -s http://localhost:49080/api/v1/integrations/jira/webhooks
   # expected: connection refused
   ```

2. **Gửi thành công.** Chuyển một issue VTX sang "Ready To Develope"; Jira ghi
   nhận một lần gửi thành công và backend trả về 202 `accepted`.
3. **Dedup và các dòng dữ liệu.** Phát lại lần gửi (kỳ vọng 200 `duplicate` kèm
   `intent_id` đã có), rồi xác nhận có một dòng `jira_webhook_inbox`, một dòng
   `webhook_receipts` cho mỗi request, và đúng một dòng outbox
   `execution_intent.created.v1` chưa publish.

### Bảng ánh xạ phản hồi / disposition

| HTTP | disposition | ý nghĩa |
|---|---|---|
| 202 | `accepted` | intent + outbox đã commit |
| 200 | `duplicate` | cùng một lần chuyển trạng thái được gửi lại; trả về `intent_id` đã có |
| 202 | `ignored_stale` | Jira đọc lại: issue không còn ở trạng thái bắt đầu |
| 202 | `ignored_scope` | sự kiện không phải thay đổi trạng thái, dự án chưa cấu hình, thiếu changelog, hoặc danh tính có thẩm quyền không khớp (payload giả mạo) |
| 422 | `invalid_transition` | đích không phải `start_status_id` đã cấu hình; chỉ ghi receipt, không có dòng inbox hay intent |
| 400 | — | sai Content-Type hoặc JSON sai định dạng |
| 401 | — | thiếu/không hợp lệ internal token |
| 413 | — | payload > 256 KiB |
| 503 | — | lỗi tạm thời của Jira API hoặc DB; Jira sẽ gửi lại |

## Xử lý sự cố / Các kiểu lỗi

| Triệu chứng | Nguyên nhân | Khắc phục |
|---|---|---|
| 403 tại gateway | path secret sai/cũ | so sánh URL webhook Jira với `WEBHOOK_PATH_SECRET_PRIMARY` |
| 401 từ backend | env gateway/backend không khớp | `GATEWAY_INTERNAL_AUTH_TOKEN` phải khớp ở cả hai |
| 503 kéo dài | Jira API hoặc cơ sở dữ liệu đang sập | Jira tự gửi lại; khắc phục phía upstream; không phát lại thủ công |
| `startup fail: GATEWAY_INTERNAL_AUTH_TOKEN …` | token chưa đặt hoặc bằng `API_AUTH_TOKEN` | đặt một token riêng biệt có độ ngẫu nhiên cao |
| Trùng intent cho một lần chuyển trạng thái | không thể xảy ra nhờ unique index — nghi ngờ việc dùng lại `changelog_id` | kiểm tra các dòng `jira_webhook_inbox` |

### Hợp đồng outbox (cho các consumer VTX-3)

Mỗi lần chuyển trạng thái được chấp nhận publish đúng một dòng:

- `event_type` = `execution_intent.created.v1`; `intent_id` → `execution_intents.intent_id` với `status='pending'`.
- `payload` JSONB: `event_id`, `intent_id`, `issue_id`, `issue_key`, `jira_site_id`, `changelog_id`, `target_status_id`, `occurred_at`, `occurred_at_source`, `correlation_id`. `occurred_at` là RFC3339 UTC (timestamp của envelope, nếu không có thì dùng `received_at`; nguồn được ghi lại). `changelog_id` là `changelog.id` của Jira, không phải ID transition của workflow. Không lưu thông tin xác thực hay body thô.

`published_at IS NULL` đánh dấu các sự kiện chưa được phân phối
(`idx_outbox_events_unpublished`); consumer sẽ poll, publish, rồi đóng dấu.

### Biên nhận kiểm toán và thời hạn lưu

Mọi request đã xác thực đều thêm một dòng `webhook_receipts` (outcome,
`reason_code`, `request_id`, `payload_hash`, kèm `issue_key` khi envelope phân
tích được), bao gồm cả body sai định dạng và các lần chuyển trạng thái sai đích.
Việc ghi là best-effort: nếu thất bại chỉ ghi log lỗi nhưng không bao giờ thay
đổi phản hồi. Các request 401/403 bị `GatewayAuthMiddleware` từ chối trước khi
tới handler và không ghi gì.

Các dòng `ignored_scope`, `invalid_transition`, và `rejected` cũ hơn 7 ngày bị
xóa bởi một ticker 6 giờ trong `cmd/api`; các dòng `accepted`, `duplicate`,
`ignored_stale`, `failed_retryable`, và toàn bộ dòng `jira_webhook_inbox` được
giữ lại làm hồ sơ kiểm toán.

### Vệ sinh bí mật

- Path secret chỉ tồn tại trong `map` của nginx; `rewrite … break` loại bỏ nó
  trước khi proxy, và access log phát ra `$masked_uri` (`/webhooks/***/jira`).
- `GATEWAY_INTERNAL_AUTH_TOKEN` do gateway chèn vào, không bao giờ do client
  cung cấp, và được khẳng định là khác `API_AUTH_TOKEN` lúc khởi động.
- `infra/compose/nginx/certs/` nằm trong gitignore; `check-boundaries.sh` grep
  mọi dạng PEM chứa `PRIVATE KEY`.

## Liên quan

- [Trang chủ](Home)
- [Kiến trúc](Architecture)
- [Sổ đăng ký tác vụ](Task-Registry)
- [Jira Master Poller](Jira-Master-Poller)
- [Bộ lập lịch](Scheduler)
- [Các quyết định](Decisions)
