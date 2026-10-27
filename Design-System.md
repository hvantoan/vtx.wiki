# Hệ thống thiết kế (Design System)

> **Nguồn:** [DESIGN.md](https://github.com/hvantoan/vtx/blob/main/DESIGN.md) · [docs/design/design-guidelines.md](https://github.com/hvantoan/vtx/blob/main/docs/design/design-guidelines.md) · **Trạng thái:** Approved

Cockpit hướng tới công việc vận hành và telemetry điều phối: mật độ thông tin cao, thẩm mỹ terminal tối, và dữ liệu trực tiếp không được làm xê dịch bố cục.

---

## Token thương hiệu

| Token | Mã hex | Mục đích | Độ tương phản so với nền |
|---|---|---|---|
| `--background` | `#0B0F19` | Nền trang (xanh đen sâu) | nền |
| `--surface` | `#111827` | Nền thẻ chính | nâng cao |
| `--surface-elevated` | `#1E293B` | Phần tử tương tác, viền, pill | 4.8:1 |
| `--accent` | `#3B82F6` | Hành động chính và điểm nhấn | 6.2:1 |
| `--success` | `#10B981` | Khoẻ mạnh: 200 OK, ready, succeeded | 7.4:1 |
| `--warning` | `#F59E0B` | Suy giảm, đang kết nối lại, đang thử lại | 8.1:1 |
| `--destructive` | `#EF4444` | Ngừng hoạt động, mất kết nối, thất bại | 5.5:1 |
| `--text-primary` | `#F8FAFC` | Tiêu đề và giá trị | 14.2:1 |
| `--text-secondary` | `#94A3B8` | Nhãn, dấu thời gian, phụ đề | 7.1:1 |

Màu ngữ nghĩa được dành riêng cho trạng thái. Không bao giờ dùng `--success` hay `--destructive` để trang trí.

---

## Kiểu chữ

- **Giao diện và văn bản:** `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", sans-serif`
- **Telemetry và mã:** `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`
- **Chữ số dạng bảng:** mọi chỉ số dạng số (độ trễ, số đếm, uptime) dùng `tabular-nums` để việc polling trực tiếp không gây xê dịch bố cục.

---

## Phân cấp thành phần

1. **Thanh cockpit trên cùng** — header dính với trạng thái nền tảng, pill môi trường, nhịp poll trực tiếp, làm mới thủ công.
2. **Ma trận sức khoẻ** — bốn thẻ đáp ứng: liveness API, mức sẵn sàng điều phối, nhóm worker, chỉ số runtime.
3. **Probe hệ thống con** — thẻ chuyên sâu cho PostgreSQL 17 và Temporal Server với đồng hồ độ trễ và phần hiển thị lỗi chi tiết.
4. **Luồng sự kiện telemetry** — hộp log kiểu terminal với điều khiển tạm dừng/xoá và các mục tự động cuộn.
5. **Cài đặt / cấu hình** (VTX-13) — cấu hình nghiệp vụ quản lý qua UI, theo [Quyết định](Decisions).

---

## Quy tắc tương tác

- Giá trị trực tiếp phải thể hiện trạng thái *đo được*, không bao giờ là placeholder gán cứng (FR-UI-001).
- Mất kết nối phải hiển thị rõ: kết nối lại SSE hiện `--warning`, mất kết nối hiện `--destructive`.
- Hành động thay đổi trạng thái của người vận hành cần một principal đã xác thực, có uỷ quyền và một bản ghi audit (actor, lý do, correlation).
- Xác thực SSE dùng header hoặc phiên, không bao giờ dùng token trên query-string ở các bề mặt production.

---

## Bề mặt trải nghiệm AI (AX)

| Bề mặt | Vị trí |
|---|---|
| `robots.txt` | `/robots.txt` |
| `sitemap.xml` | `/sitemap.xml` |
| `llms.txt` | `/llms.txt` — chỉ mục nền tảng và API dạng máy đọc được |
| OpenAPI 3.1 | [`contracts/openapi/v1/openapi.yaml`](https://github.com/hvantoan/vtx/blob/main/contracts/openapi/v1/openapi.yaml) |

Những bề mặt này giới thiệu nền tảng cho agent và crawler mà không rò rỉ dữ liệu đã được xác thực.

---

## Liên quan

- [Trang chủ](Home)
- [Bảng điều khiển](Dashboard) — bề mặt vận hành VTX-13
- [Kiến trúc](Architecture)
