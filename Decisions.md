# Quyết định (Decisions) — nhật ký ADR

> **Nguồn:** [docs/tech-stack.md](https://github.com/hvantoan/vtx/blob/main/docs/tech-stack.md) · [docs/decisions/](https://github.com/hvantoan/vtx/tree/main/docs/decisions)

Các ADR kỹ thuật 0001–0005 được tóm tắt bên dưới; quyết định cấp sản phẩm về cấu hình ưu tiên UI được ghi lại đầy đủ.

---

## Danh mục ADR

| ADR | Quyết định | Trạng thái |
|---|---|---|
| ADR-0001 | Goose cho migration cơ sở dữ liệu | Accepted |
| ADR-0002 | `log/slog` của thư viện chuẩn Go | Accepted |
| ADR-0003 | Router Chi cho tầng truyền tải HTTP | Accepted |
| ADR-0004 | Đóng khung NDJSON cho IPC của agent | Accepted |
| ADR-0005 | Cách ly module Go không dùng `go.work` | Accepted |
| DEC-2026-10-15 | Cấu hình ưu tiên UI cho nhân sự Dev/BA | Accepted |

Chi tiết ADR-0001…0005 nằm trong [Công nghệ sử dụng](Tech-Stack#architecture-decision-records-summary).

---

## Cấu hình ưu tiên UI — đối tượng mục tiêu Dev & BA

**Ngày:** 2026-10-15 · **Trạng thái:** Accepted · **Epic:** VTX-1
**Nguồn:** [docs/decisions/2026-10-15-ui-first-configuration.md](https://github.com/hvantoan/vtx/blob/main/docs/decisions/2026-10-15-ui-first-configuration.md)

### Bối cảnh

VTX-2 (tiếp nhận webhook Jira) được phát hành với cấu hình bằng biến môi trường. Người dùng mục tiêu của nền tảng là **nhân sự Dev và BA** — những nhà phân tích giỏi, không phải kỹ sư hạ tầng.

### Quyết định

Mọi **cấu hình hướng nghiệp vụ** phải có thể quản lý qua UI, không thông qua biến môi trường, tệp `.env` hay truy cập shell.

### Lý do

Người dùng làm việc ở cấp yêu cầu/đường ống: danh sách project được phép, ánh xạ trạng thái (“trạng thái Jira nào kích hoạt tiếp nhận”), đăng ký webhook, chính sách thử lại/lịch chạy, cài đặt preview/QA. Việc buộc họ phải sửa `.env`, khởi động lại container hay luân chuyển secret qua `docker compose` cản trở việc áp dụng và dễ dẫn tới cấu hình sai trên một đường ống nhạy cảm về bảo mật.

Biến môi trường vẫn là lựa chọn đúng cho **secret hạ tầng ở thời điểm triển khai** (thông tin đăng nhập DB, `GATEWAY_INTERNAL_AUTH_TOKEN`, token API) — do người triển khai đặt một lần, người vận hành Dev/BA không bao giờ đụng tới.

### Phân tách phạm vi

| Lớp | Cơ chế | Chủ sở hữu |
|---|---|---|
| Cấu hình nghiệp vụ (danh sách project được phép, ánh xạ status ID, chính sách đường ống, bộ lọc JQL, ngưỡng) | UI Admin/Settings dựa trên bảng `platform_config` + REST API | Người vận hành Dev/BA |
| Secret hạ tầng thời điểm triển khai (DB URL, token nội bộ, token Jira API) | Biến môi trường / kho secret | Người triển khai (một lần) |

### Hệ quả

1. VTX-13 (Operations Dashboard) tiếp nhận thêm bề mặt Settings/Configuration: CRUD cấu hình, kiểm tra hợp lệ, hiển thị secret đã che, nhật ký audit.
2. `platform_config` (key-value, có phiên bản) và `GET/PUT /api/v1/config/*` trở thành phạm vi bắt buộc. Giá trị từ môi trường đóng vai trò mặc định bootstrap; các bản ghi do UI quản lý sẽ ghi đè khi chạy.
3. Việc nối biến môi trường của VTX-2 (`JIRA_PROJECT_ALLOWLIST`, `JIRA_READY_TO_DEV_STATUS_ID`, secret webhook) vẫn hợp lệ cho MVP nhưng nên chuyển về sau UI quản lý; kiểm chứng status ID và luân chuyển secret trở thành các luồng UI có hướng dẫn.
4. Thay đổi cấu hình có thể audit (ai/khi nào/cái gì) và không nên yêu cầu khởi động lại container khi có thể tránh được.

---

## Liên quan

- [Trang chủ](Home)
- [Công nghệ sử dụng](Tech-Stack)
- [Bảng điều khiển](Dashboard)
- [Tiếp nhận webhook Jira](Jira-Webhook-Intake)
