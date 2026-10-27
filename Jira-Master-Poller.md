# Jira Master Poller (MCP)

> **Khu vực:** Vận hành · **Nguồn:** [docs/runbooks/jira-master-poller.md](https://github.com/hvantoan/vtx/blob/main/docs/runbooks/jira-master-poller.md)

## Tổng quan

Master poller là cơ chế tiếp nhận tất định cho các ticket ở trạng thái `Ready To
Develope`. Nó thay thế việc polling Jira bằng LLM mỗi nhịp mà automation Orca
(`jira-ready-cook-automation.md`) đang dùng, bằng một vòng lặp cố định, có thể
kiểm tra được.

Mỗi `VTX_JIRA_POLL_INTERVAL_MS` (mặc định **30 phút**), poller:

1. truy vấn Jira qua MCP server `vtx-jira` (`mcp-atlassian`, stdio);
2. so sánh phiên bản của từng issue (`statuscategorychangedate`, nếu không có
   thì `updated`) với cursor trong `var/master/jira-state.json`;
3. ghi thêm các issue mới phát hiện hoặc đã thay đổi vào
   `var/master/jira-queue.jsonl` dưới dạng JSON lines, mỗi mục một
   `{discoveredAt, version, issue}`;
4. tiến cursor.

Không có LLM nào tham gia vào việc polling. Giai đoạn LLM/điều phối sẽ tiêu thụ
hàng đợi về sau (xem `vtx-orchestrator-extension.md` §3).

## Điều kiện tiên quyết / Cấu hình

| Đường dẫn | Mục đích |
|---|---|
| `.pi/mcp.json` | Cấu hình MCP server (`vtx-jira`). Nằm trong gitignore — chứa thông tin xác thực. |
| `var/master/jira-state.json` | Cursor các issue đã thấy: `key -> {version, summary, status, firstSeenAt, lastSeenAt}`. |
| `var/master/jira-queue.jsonl` | Hàng đợi bàn giao chỉ ghi thêm (append-only). `var/` nằm trong gitignore. |

MCP server phải truy cập được và thông tin xác thực Jira trong `.pi/mcp.json`
phải hợp lệ; một lần poll one-shot chính là bước kiểm tra sức khỏe cho cả hai.

| Biến | Mặc định | Ý nghĩa |
|---|---|---|
| `VTX_JIRA_POLL_INTERVAL_MS` | `1800000` (30 phút) | Chu kỳ tick, được kẹp trong `[1000, 24h]` |
| `VTX_JIRA_PAGE_SIZE` | `50` | Kích thước trang, được kẹp trong `[1, 50]` (giới hạn của MCP) |
| `VTX_JIRA_JQL` | `project = VTX AND status = "Ready To Develope" ORDER BY updated ASC` | Truy vấn chọn issue |
| `VTX_MASTER_STATE_DIR` | `<repo>/var/master` | Thư mục chứa cursor + hàng đợi |
| `VTX_JIRA_MCP_CONFIG` | `<repo>/.pi/mcp.json` | Đường dẫn cấu hình MCP |
| `VTX_JIRA_MCP_SERVER` | `vtx-jira` | Khóa server bên trong `mcpServers` |
| `VTX_MASTER_BASELINE` | `1` | `0` để tắt baseline ở lần chạy đầu |

**Hợp đồng bền vững dữ liệu.** Trạng thái được ghi nguyên tử (tệp tạm + rename).
Hàng đợi được ghi thêm **trước khi** cursor được lưu, nên một crash ở giữa sẽ
phát lại các mục thay vì làm mất chúng: phân phối là at-least-once, và việc tiếp
nhận ở hạ nguồn phải idempotent.

## Quy trình

### 1. Kiểm tra sức khỏe bằng một lần poll

```bash
make master-once
```

Lệnh này thực hiện đúng một nhịp và cũng là bước kiểm tra MCP cùng thông tin
xác thực Jira có hoạt động không. Hãy xem dòng `jira_poll` được phát ra trước
khi lập lịch bất cứ điều gì.

### 2. Chạy vòng lặp

```bash
make master
```

Chạy ở foreground (Ctrl-C để dừng). Vòng lặp tick ngay khi khởi động, sau đó
theo từng chu kỳ. Nếu một tick vẫn đang chạy khi tick kế tiếp đến hạn, tick mới
bị bỏ qua và ghi log `jira_poll_overlap`.

### 3. Cài đặt như một service

```bash
sudo bash infra/scripts/install-jira-master.sh
journalctl -u vtx-jira-master.service -f
```

Unit systemd tự khởi động lại và chạy dưới danh nghĩa chủ sở hữu repo với
`NoNewPrivileges=true` và `PrivateTmp=true`.

### 4. Tôn trọng baseline lần chạy đầu

Ở lần tick đầu tiên `baselineDone=false`: mọi issue đang khớp đều được ghi nhận
là đã thấy và **không có gì được đưa vào hàng đợi**. Điều này ngăn các ticket có
sẵn bị tự động điều phối ngay sau khi cài đặt.

| Mục tiêu | Hành động |
|---|---|
| Giữ hành vi baseline | Để `VTX_MASTER_BASELINE=1` (mặc định) |
| Đưa mọi thứ vào hàng đợi ở lần chạy đầu | Đặt `VTX_MASTER_BASELINE=0` trước lần tick đầu tiên |
| Tạo lại baseline về sau | Dừng poller, xóa `var/master/jira-state.json`, khởi động lại |

Chỉ xóa tệp trạng thái sẽ giữ lại các mục hàng đợi cũ; hãy coi chúng là các sự
kiện at-least-once đã được phân phối.

## Kiểm chứng

1. **Lần chạy one-shot thoát sạch** và ghi log `jira_poll` với các trường
   `fetched`, `queued`, `skipped`, và `jql`.
2. **Tệp trạng thái tồn tại** tại `var/master/jira-state.json` và chứa một mục
   cho mỗi issue đã thấy, với `lastSeenAt` tiến lên giữa các nhịp.
3. **Hàng đợi là JSONL chỉ ghi thêm** tại `var/master/jira-queue.jsonl`; mỗi
   dòng phân tích được thành `{discoveredAt, version, issue}`.
4. **Bộ lọc phiên bản hoạt động.** Chạm vào một issue VTX ở `Ready To Develope`;
   sau nhịp kế tiếp phải xuất hiện đúng một dòng hàng đợi mới. Nếu không có thay
   đổi, `queued` bằng không.
5. **Sức khỏe service:**

   ```bash
   systemctl status vtx-jira-master.service
   journalctl -u vtx-jira-master.service -n 50
   ```

   Kỳ vọng `jira_master_start` một lần, sau đó là các dòng `jira_poll` định kỳ.

## Xử lý sự cố / Các kiểu lỗi

Mọi đầu ra là một đối tượng JSON trên mỗi dòng. Dùng các tên sau để lọc:

| Dòng log | Ý nghĩa | Hành động |
|---|---|---|
| `jira_master_start` | Tóm tắt cấu hình (không có bí mật) | Xác nhận interval, JQL, state dir, MCP server |
| `jira_poll_baseline` | Nhịp đầu tiên; `fetched` / `marked` | Kỳ vọng một lần; không có gì được đưa vào hàng đợi |
| `jira_poll` | Nhịp bình thường; `fetched` / `queued` / `skipped` / `jql` | So sánh `fetched` với `queued` khi tiếp nhận có vẻ im lặng |
| `jira_poll_overlap` | Nhịp trước vẫn đang chạy; nhịp này bị bỏ qua | Bình thường khi Jira/MCP chậm; giảm interval hoặc điều tra độ trễ |
| `jira_poll_error` | Nhịp thất bại; vòng lặp vẫn tiếp tục | Xem lỗi, sửa MCP/Jira, chờ nhịp kế tiếp |
| `jira_master_fatal` | Lỗi khởi động (cấu hình sai hoặc không kết nối được MCP) | Tiến trình thoát với mã khác 0; sửa cấu hình trước khi systemd khởi động lại |
| `jira_master_stop` | Dọn dẹp khi SIGINT/SIGTERM | Kỳ vọng khi dừng/khởi động lại |

Các tình huống thường gặp:

- **Không có gì trong hàng đợi sau khi cài** — hành vi baseline; xem bước 4.
- **`jira_poll_error` lặp lại** — kiểm tra đường dẫn cấu hình MCP, khóa
  `vtx-jira`, và tính hợp lệ của token.
- **Các mục hàng đợi bị trùng** — kỳ vọng sau một crash giữa lúc ghi hàng đợi
  và lúc lưu cursor; tiếp nhận hạ nguồn phải idempotent.
- **Bỏ sót ticket** — xác nhận `VTX_JIRA_JQL` vẫn khớp chính xác tên trạng thái
  và kích thước trang không bị giới hạn thấp hơn số kết quả.
- **Service flapping** — `jira_master_fatal` thoát với mã khác 0; systemd khởi
  động lại nó, nên journal cho thấy chu trình start/fatal lặp đi lặp lại.

## Bảo mật

`.pi/mcp.json` chứa Jira API token dạng văn bản thuần và nằm trong gitignore.
Nó được theo dõi như rủi ro `OD-ORCH-05`, chờ chuyển sang một secret store kèm
xoay vòng. Poller không bao giờ ghi log token; unit systemd chạy dưới danh nghĩa
chủ sở hữu repo với `NoNewPrivileges=true` và `PrivateTmp=true`.

## Liên quan

- [Trang chủ](Home)
- [Phần mở rộng Orchestrator](Orchestrator-Extension)
- [Tiếp nhận webhook Jira](Jira-Webhook-Intake)
- [Sổ đăng ký tác vụ](Task-Registry)
- [Bộ lập lịch](Scheduler)
- [Agent Runtime](Agent-Runtime)
