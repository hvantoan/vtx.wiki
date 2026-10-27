# Sổ đăng ký tác vụ (Task Registry)

> **Khu vực:** Vận hành · **Nguồn:** [docs/runbooks/task-registry.md](https://github.com/hvantoan/vtx/blob/main/docs/runbooks/task-registry.md)

## Tổng quan

Registry (VTX-3) là hệ thống ghi nhận chuẩn (system of record) cho tác vụ, các
lượt chạy và dấu vết kiểm toán của chúng. Nó gồm hai nửa:

- **Bộ điều phối tiếp nhận (intake dispatcher)** — `registry-worker` chạy
  `worker registry`. Nó nhận các sự kiện `execution_intent.created.v1` từ
  transactional outbox và, trong một transaction cơ sở dữ liệu duy nhất, tạo
  tác vụ, lượt chạy, sự kiện kiểm toán và mọi dòng outbox cần gửi đi. Nó chỉ mở
  kết nối PostgreSQL và **không bao giờ gọi tới Temporal**, nên sự cố Temporal
  không thể chặn tiếp nhận của registry (D8 / TR-08).
- **API HTTP đọc/chuyển trạng thái** — các bên gọi nội bộ đọc trạng thái và
  thực hiện đường biến đổi duy nhất, một bước chuyển trạng thái có kiểm soát.

Việc phân phối dựa trên outbox: VTX-2 commit một intent cùng một dòng outbox
một cách nguyên tử, bộ điều phối nhận nó, và các sự kiện `task_run.*` chờ VTX-5.

## Điều kiện tiên quyết / Cấu hình

| Mục | Yêu cầu |
|---|---|
| PostgreSQL | Schema registry đã được áp dụng (tasks, runs, events, inbox, outbox, deferred intents) |
| `DATABASE_URL` | DSN truy cập được; worker thoát nếu `Ping` thất bại lúc khởi động |
| `REGISTRY_CONSUMER_NAME` | Danh tính consumer outbox; mặc định `registry-intake`, dùng chung cho mọi replica |
| Actor tokens | `REGISTRY_ACTOR_SCHEDULER_TOKEN`, `REGISTRY_ACTOR_ORCHESTRATOR_TOKEN`, `REGISTRY_ACTOR_OPERATOR_TOKEN`, `REGISTRY_ACTOR_POLICY_TOKEN`; `cmd/api` yêu cầu đủ cả bốn (`ValidateRegistry` fail closed) |

Các actor token phải khác nhau và khác với `API_AUTH_TOKEN` cùng
`GATEWAY_INTERNAL_AUTH_TOKEN`. Token operator là principal con người (`human`);
các token còn lại là `system`, và chính token — không bao giờ là phần body —
quyết định điều này. Không có công tắc backfill hay tệp checkpoint.

## Quy trình

### 1. Khởi động bộ điều phối

```bash
docker compose up -d registry-worker
```

Bật worker *chính là* backfill: mọi intent được commit trong lúc nó tắt đều
được nhận khi khởi động. Chạy N replica là an toàn — việc nhận dùng
`FOR UPDATE SKIP LOCKED` và lease `claimed_until` hết hạn sau 30s, nên các sự
kiện đang xử lý dở của một replica bị `SIGKILL` sẽ được replica anh em thu hồi.

### 2. Hiểu máy trạng thái

Đường đi của lượt chạy là `queued → preparing → coding → verifying → qa →
quality_gate → pr_draft → completed`. Các nhánh phụ: `blocked`, `retry_wait`,
`failed`, `cancelled`. Trạng thái terminal là `completed`, `failed`,
`cancelled`; `blocked` và `retry_wait` là phi terminal theo hợp đồng.

**Tập con vận hành của Giai đoạn 1.** Chỉ `block`, `resume`, `schedule_retry`,
`retry_due`, `cancel`, `fail`, và `begin` từ `queued` có đường chạy thực tế.
Các bước nhảy trong pipeline (`advance`, và `complete` từ
`quality_gate`/`pr_draft`) tồn tại trong hợp đồng nhưng trả về **409
`stage_not_operational`** vì các hệ thống hạ nguồn của chúng (VTX-4 coding,
VTX-5 orchestration, VTX-7 gates, VTX-13 PR) chưa tồn tại. Registry từ chối thay
vì tạo bằng chứng giả, nên `commit_sha` vẫn là NULL trong Giai đoạn 1 theo
thiết kế.

### 3. Vận hành outbox

- Một danh tính consumer, `registry-intake`, được dùng chung cho mọi replica.
- Phân phối là at-least-once với *hiệu ứng được lưu* đúng một lần: hiệu ứng
  (`ConsumeIntent`) commit trong transaction riêng của nó, sau đó `published_at`
  được đóng dấu. Một crash giữa hai bước sẽ phát lại sự kiện, và biên nhận
  `inbox_consumptions` khiến lần phát lại trở thành no-op.
- Một routing guard đảm bảo chỉ `execution_intent.created.v1` được nhận, nên
  các sự kiện `task_run.*` do registry phát ra không bao giờ quay lại đầu vào
  tiếp nhận. Những dòng đó giữ `published_at IS NULL` cho tới khi VTX-5 tồn tại
  — đó là tín hiệu đúng như mong đợi, **không phải** hàng đợi bị kẹt.

### 4. Kiểm tra bằng các truy vấn vận hành

Các lượt chạy đang hoạt động theo trạng thái (cũng là chỉ số "runs in flight"
của Giai đoạn 1):

```sql
SELECT state, count(*) AS run_count FROM task_runs
WHERE state NOT IN ('completed', 'failed', 'cancelled')
GROUP BY state ORDER BY state;
```

Độ trễ outbox của consumer registry (số lượng đang chờ + tuổi của bản cũ nhất):

```sql
SELECT count(*), min(created_at) FROM outbox_events
WHERE published_at IS NULL AND dead_lettered_at IS NULL
  AND event_type = 'execution_intent.created.v1';
```

> Mọi truy vấn "còn việc gì không?" **bắt buộc** phải bao gồm
> `AND dead_lettered_at IS NULL`, nếu không các dòng đã vào dead-letter sẽ
> trông như tồn đọng vĩnh viễn.

Kiểm tra dead-letter queue:

```sql
SELECT outbox_id, event_type, attempt, dead_letter_reason, created_at
FROM outbox_events WHERE dead_lettered_at IS NOT NULL
ORDER BY dead_lettered_at DESC;
```

Các intent bị hoãn (hàng đợi FIFO chờ tác vụ trống; VTX-5 sẽ rút cạn) nằm trong
`deferred_intents` với `disposition = 'pending_deferred'`, sắp theo
`received_at, intent_id`.

### 5. Đưa một sự kiện trong dead-letter quay lại xử lý (redrive)

Các sự kiện độc hại (payload sai định dạng, thiếu trường bắt buộc, thiếu dòng
`execution_intents`) được đưa vào dead-letter kèm lý do thay vì thử lại mãi mãi.
Các lỗi tạm thời được thử lại với backoff lũy thừa có giới hạn kèm jitter cho
tới `MaxAttempts`, rồi mới vào dead-letter.

1. Đọc `dead_letter_reason` và sửa nguyên nhân (sửa payload, chèn intent còn
   thiếu).
2. Đặt lại dòng:

   ```sql
   UPDATE outbox_events
   SET dead_lettered_at = NULL, dead_letter_reason = NULL,
       attempt = 0, next_attempt_at = NULL
   WHERE outbox_id = '<outbox_id>';
   ```

3. Theo dõi truy vấn độ trễ. Nếu sự kiện vẫn độc hại, nó lại vào dead-letter —
   đó là lớp bảo vệ chống lặp, không phải thất bại.

### 6. Dùng API HTTP

Đường dẫn gốc `/api/v1/registry`:

| Phương thức | Đường dẫn | Mục đích |
|---|---|---|
| GET | `/api/v1/registry/tasks/{site_id}/{issue_id}` | Tác vụ theo danh tính Jira |
| GET | `/api/v1/registry/runs/{run_id}` | Một lượt chạy |
| GET | `/api/v1/registry/runs/{run_id}/events` | Dấu vết kiểm toán (cursor `after_version`) |
| POST | `/api/v1/registry/runs/{run_id}/transitions` | Đường biến đổi duy nhất |

Lỗi: `404 not_found`; `409 stale_version | stale_lease | already_terminal | invalid_transition | conflict_active_run | stage_not_operational`;
`403 forbidden` khi actor của token không được phép thực hiện hành động hoặc khi
body khai báo một actor khác. Không có gì được ghi khi trả về xung đột.

**Không có ingress công khai.** Gateway production chỉ proxy đường dẫn webhook
Jira và overlay prod không publish cổng backend nào; các bên gọi ở Giai đoạn 1
là các tiến trình nội bộ trên mạng compose/k8s (về sau là scheduler VTX-5).

## Kiểm chứng

```bash
# Unit + integration (needs a throwaway database)
TEST_DATABASE_URL=... make test-integration

# E2E: 2 replicas, SIGKILL replay, DLQ + redrive, routing guard, backfill, metric queries
./infra/scripts/test-registry-outbox.sh | tee registry-evidence.log
```

## Xử lý sự cố / Các kiểu lỗi

| Triệu chứng | Ý nghĩa | Hành động |
|---|---|---|
| Bộ điều phối khởi động lại liên tục | Không kết nối được DB hoặc DSN sai | Kiểm tra `DATABASE_URL`; tiến trình thoát khi `Ping` thất bại |
| Sự kiện đang chờ, không có gì được publish | Tất cả replica đều tắt | `docker compose up -d registry-worker` |
| Một sự kiện kẹt ở `attempt` cao | Lỗi tạm thời lặp lại | Kiểm tra `dead_letter_reason`, rồi redrive theo bước 5 |
| `task_run.*` chờ mãi mãi | Đúng như dự kiến ở Giai đoạn 1 | Không làm gì cho tới khi VTX-5 tồn tại |
| Temporal sập, registry vẫn tiếp nhận | Đúng như dự kiến (D8) | Không làm gì |
| Transition trả về `409 stale_lease` | Không có `lease_epoch`/`lease_owner` còn sống | Giới hạn Giai đoạn 1: chưa có API cấp lease cho tới VTX-5 |

Các giới hạn đã biết của Giai đoạn 1: chưa có API cấp lease (được chứng minh
bằng các integration test ở mức SQL), chưa có consumer hạ nguồn cho
`task_run.*`, chưa có Prometheus exporter (chỉ số chính là hai truy vấn SQL ở
trên), và các giai đoạn sau `queued` chỉ tồn tại trong hợp đồng.

## Liên quan

- [Trang chủ](Home)
- [Kiến trúc](Architecture)
- [Tiếp nhận webhook Jira](Jira-Webhook-Intake)
- [Bộ lập lịch](Scheduler)
- [Vòng đời worktree](Worktree-Lifecycle)
- [Điều phối thử lại](Retry-Orchestration)
