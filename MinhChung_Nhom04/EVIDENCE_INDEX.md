# ShopOnline — Chỉ mục minh chứng KT1–KT3

Ngày 18/11/2026, Asia/Saigon (+07). Worktree `D:\BTL_platform\shoponline-integration`, branch `integration/shoponline-completion`, HEAD `17c4655`. Project TEST `shoponline-c2a-20261118`. Run ID `7996e0b7-33e9-4d34-8910-d185909317e7`.

KT1, KT2, KT3 và vận hành tối thiểu đã PASS bằng giao dịch thật, Chrome thật và đối chiếu MySQL. Hiện Gateway `http://127.0.0.1:18080` phục vụ A, epoch/generation 5. Chi tiết triển khai và giới hạn tại mục 20 của [IMPLEMENTATION_STATUS.md](REPORTS/IMPLEMENTATION_STATUS.md), mục 9 của [PHASE_C_TEST_PLAN.md](REPORTS/PHASE_C_TEST_PLAN.md) và [runbook](REPORTS/RUNBOOK_KT1_KT3.md).

| Kịch bản | Kết quả | Order ID thật | DB phục vụ lúc kiểm thử |
| --- | --- | --- | --- |
| KT1 | PASS | `59a46870-971a-405c-933f-d95b66dcbee5` | `shoponline_check_c2a_a_r_1794998788002_8f4457` |
| KT2 | PASS | `acaf0cff-01cb-4894-b7ac-cc4f16a34129` | `shoponline_check_c2a_b_r_1794999909587_9e1bb6` |
| KT3 | PASS | `567799c9-dc0a-4fb4-b821-90f737fa458f` | `shoponline_check_c2a_a_r_1795000150418_7652da` |

KT3 bảo toàn đơn B `acaf0cff-01cb-4894-b7ac-cc4f16a34129` và đơn drain `a569f29e-7aac-43a5-91d3-1c346e83a3b1` trên A mới. Đã so đầy đủ ID, items, quantity, giá mua, total, receipt và stock. Đơn mới A dùng sản phẩm TEST riêng. Replay key/body cũ trên A giữ nguyên hash toàn bộ dữ liệu.

KT2 RTO quan sát **28,005 giây**, từ primary-web đã dừng lúc 18:04:59.016 đến Gateway B active-ready lúc 18:05:27.021 +07. KT3 maintenance **29,306 giây**, từ freeze 18:08:59.090 đến Gateway A ready 18:09:28.396. Nguồn DB vẫn quản trị và fencing được trước frozen snapshot. Không có đơn đã ACK bị mất trong kịch bản đã chạy; chưa có kết luận RPO=0 cho tình huống mất DB hoặc host.

Bảng dưới ghi thời điểm sự kiện từ JSON nếu có, hoặc thời điểm lưu ảnh/log. JSON gốc dùng UTC; bảng chuyển sang +07. Ảnh đơn chỉ chụp dòng customer TEST của lượt này. Các JSON tóm tắt là kết quả đối chiếu artifact thật, được ghi rõ nguồn.

| Mã minh chứng | Kịch bản | File ảnh/log | Thời điểm | Kết quả thực tế | Trạng thái | Ghi chú đưa Notion  Mục Notion |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BASE-01 | Baseline trước thao tác | [baseline.json](MC03/BASE-01_baseline.json) | 2026-11-18 17:18:52 +07 | Tài nguyên, quyền và full-row fingerprint của demo/PHA B; C2 còn MAINTENANCE. | PASS | Giữ làm mốc đối chiếu. | MC03, MC08 |
| GATE-01 | Năm cổng nghiệm thu | [acceptance.json](MC12/GATE-01_acceptance.json) | 2026-11-18 18:12:09 +07 | Chặng 1, KT1, KT2, KT3, vận hành tối thiểu đều PASS trong cùng run ID. | PASS | JSON tổng hợp có Order ID và timestamp UTC. | MC02, MC09, MC10, MC11, MC12 |
| UNIT-01 | Unit Windows | [unit-final-windows.log](MC02/UNIT-01_unit-final-windows.log) | 2026-11-18 18:26:15 +07 | 103 tests, 103 pass, 0 fail; gồm regression PHA B. | PASS | Log TAP thật trên Node.js 22.13.0. | MC02 |
| UNIT-02 | Unit container | [unit-final-container.log](MC02/UNIT-02_unit-final-container.log) | 2026-11-18 18:28:50 +07 | 103 tests, 103 pass, 0 fail. | PASS | Log TAP thật trên Node.js 20.20.2. | MC02 |
| KT1-01 | Catalog qua Gateway A | [catalog.png](MC03/KT1-01_catalog.png) | 2026-11-18 18:02:51 +07 | Chrome mở website qua 127.0.0.1:18080. | PASS | Ảnh catalog của lượt KT1. | MC03 |
| KT1-02 | Giỏ hàng trước checkout | [checkout.png](MC03/KT1-02_checkout.png) | 2026-11-18 17:57:07 +07 | Sản phẩm TEST quantity 2, total 250.000 đồng. | PASS | Ảnh trước khi đặt đơn, thuộc lần giao dịch thật. | MC03 |
| KT1-03 | Đơn thành công trên A | [order-row.png](MC03/KT1-03_order-row.png) | 2026-11-18 18:02:52 +07 | Order 59a46870-971a-405c-933f-d95b66dcbee5 xuất hiện trong giao diện. | PASS | Ảnh dòng đơn TEST được truy xuất lại bằng ID sau checkout. | MC03 |
| KT1-04 | MySQL A: đơn/chi tiết/tồn kho | [mysql-order.json](MC03/KT1-04_mysql-order.json) | 2026-11-18 18:02:54 +07 | Quantity 2 × 125.000; total 250.000; stock 10 → 8; receipt COMMITTED. | PASS | Dùng cùng ảnh KT1-03; đây là đối chiếu SQL. | MC03 |
| KT1-05 | Readiness A | [gateway-readiness.png](MC03/KT1-05_gateway-readiness.png) | 2026-11-18 18:02:52 +07 | Gateway A ready, epoch/generation 3 và DB thực đúng binding. | PASS | Ảnh trạng thái lúc KT1. | MC03 |
| KT2-01 | Sự cố primary-web | [KT2-primary-stopped.json](MC09/KT2-01_KT2-primary-stopped.json) | 2026-11-18 18:04:59 +07 | Primary-web C2 đã dừng; DB nguồn còn quản trị được. | PASS | Sự cố được mô phỏng riêng trong TEST. | MC09 |
| KT2-02 | Gateway khi primary-web dừng | [KT2-maintenance.png](MC09/KT2-02_KT2-maintenance.png) | 2026-11-18 18:05:02 +07 | Gateway chuyển phản hồi maintenance. | PASS | Không dùng HTTP lỗi để thay thế bằng chứng SQL fence. | MC09 |
| KT2-03 | Fence A và chuyển dịch vụ B | [transition-abb764a9-983f-40f5-b55d-0d0948403183.json](MC05/KT2-03_transition-abb764a9-983f-40f5-b55d-0d0948403183.json) | 2026-11-18 18:05:27 +07 | A gate 0, read-only ON, zero writer transaction/session; B restore/verify/publish epoch 4. | PASS | Log transition thật có từng mốc thời gian. | MC05, MC06, MC09 |
| KT2-04 | Snapshot A sau fence | [KT2-frozen-manifest.json](MC04/KT2-04_KT2-frozen-manifest.json) | 2026-11-18 18:05:09 +07 | UTF-8/checksum hợp lệ, schema và mọi row/receipt khớp B mới. | PASS | Manifest công khai chỉ có metadata/digest. | MC01, MC04, MC05, MC06 |
| KT2-05 | Đơn mới qua Gateway B | [order-row.png](MC10/KT2-05_order-row.png) | 2026-11-18 18:05:41 +07 | Order acaf0cff-01cb-4894-b7ac-cc4f16a34129 được tạo trên B. | PASS | Ảnh chỉ dòng đơn TEST. | MC10 |
| KT2-06 | MySQL B: đơn mới | [mysql-order.json](MC10/KT2-06_mysql-order.json) | 2026-11-18 18:05:43 +07 | Quantity 2 × 125.000; total 250.000; stock 8; receipt node B epoch 4. | PASS | SQL xác nhận đơn vừa tạo trên B. | MC10 |
| KT2-07 | Readiness B | [gateway-readiness.png](MC09/KT2-07_gateway-readiness.png) | 2026-11-18 18:05:41 +07 | Gateway B ready, epoch/generation 4, DB B mới đúng binding. | PASS | Dùng cùng KT2-03 để chứng minh chuyển upstream. | MC09 |
| KT2-08 | Gateway restart giữ B | [KT2-gateway-restart.json](MC09/KT2-08_KT2-gateway-restart.json) | 2026-11-18 18:08:55 +07 | Sau restart gateway vẫn chọn B4 từ Control DB. | PASS | Không tự quay lại A. | MC09 |
| KT2-09 | Ảnh sau restart gateway | [KT2-gateway-after-restart.png](MC09/KT2-09_KT2-gateway-after-restart.png) | 2026-11-18 18:08:56 +07 | Readiness qua gateway vẫn là B active. | PASS | Ảnh trạng thái thực sau restart. | MC09 |
| KT3-01 | Drain SQL trên B | [KT3-drain-locks.json](MC11/KT3-01_KT3-drain-locks.json) | 2026-11-18 18:09:01 +07 | Shared gate và product wait cùng transaction 2420; exclusive gate phải đợi; request mới 503. | PASS | Raw performance_schema.data_locks, không phải log mô phỏng. | MC11 |
| KT3-02 | Xác nhận drain | [KT3-drain-confirmation.json](MC11/KT3-02_KT3-drain-confirmation.json) | 2026-11-18 18:09:01 +07 | Order drain a569f29e-7aac-43a5-91d3-1c346e83a3b1 hoàn tất trước fence. | PASS | Tóm tắt đối chiếu từ raw locks và acceptance. | MC11 |
| KT3-03 | Backup B sau drain/fence | [KT3-frozen-manifest.json](MC11/KT3-03_KT3-frozen-manifest.json) | 2026-11-18 18:09:10 +07 | 29 products / 16 orders / 17 items / 12 receipts; schema và full-row digest khớp A mới. | PASS | Manifest B authoritative; raw SQL giữ riêng. | MC11, MC04 |
| KT3-04 | Restore A mới và publish | [transition-2c9263ec-605b-47c9-90bc-4a6d6ef0d622.json](MC11/KT3-04_transition-2c9263ec-605b-47c9-90bc-4a6d6ef0d622.json) | 2026-11-18 18:09:39 +07 | Restore vào shoponline_check_c2a_a_r_1795000150418_7652da; A epoch/generation 5 được publish sau verify. | PASS | Có fence/restore/readiness/gateway/publish timestamp. | MC11, MC12 |
| KT3-05 | So sánh hai đơn B với A mới | [KT3-B-orders-preserved-on-A.json](MC11/KT3-05_KT3-B-orders-preserved-on-A.json) | 2026-11-18 18:09:45 +07 | Order ID, items, quantity, giá, total, receipt và stock 7 khớp chính xác. | PASS | Minh chứng SQL quan trọng nhất cho KT3. | MC11, MC12 |
| KT3-06 | Đơn B được đọc lại trên A | [KT3-preserved-B-order-on-A.png](MC12/KT3-06_KT3-preserved-B-order-on-A.png) | 2026-11-18 18:28:00 +07 | acaf0cff-01cb-4894-b7ac-cc4f16a34129 vẫn hiện đúng total 250.000 sau failback. | PASS | Ảnh dòng TEST qua gateway A, thời gian hiển thị +07. | MC12 |
| KT3-07 | Đơn mới sau failback | [KT3-new-A-order-verified.png](MC12/KT3-07_KT3-new-A-order-verified.png) | 2026-11-18 18:28:00 +07 | Order 567799c9-dc0a-4fb4-b821-90f737fa458f tạo thành công trên A mới. | PASS | Ảnh dòng TEST đã đối chiếu API/SQL. | MC12 |
| KT3-08 | MySQL A: đơn sau failback | [mysql-order.json](MC12/KT3-08_mysql-order.json) | 2026-11-18 18:09:50 +07 | Quantity 2 × 125.000; total 250.000; stock sản phẩm riêng 10 → 8. | PASS | SQL của đơn mới trên A. | MC12 |
| KT3-09 | Retry key B trên A | [KT3-cross-node-idempotency.json](MC12/KT3-09_KT3-cross-node-idempotency.json) | 2026-11-18 18:27:57 +07 | Cùng Order ID B, replay true; hash toàn bộ dữ liệu/schema trước sau không đổi. | PASS | Không phát sinh đơn trùng hoặc trừ kho lần hai. | MC12 |
| OPS-01 | Backup canonical writer chạy lại | [latest-online-backup.json](MC04/OPS-01_latest-online-backup.json) | 2026-11-18 18:11:57 +07 | Native exit 0; 24.555 byte UTF-8, SHA-256 hợp lệ, nguồn A active. | PASS | Manifest/digest; không tải raw SQL lên Notion. | MC04 |
| OPS-02 | Restore-check chạy lại | [restore-check-57bd6b91-e5c3-40cc-a843-1e2ad0a86848.json](MC06/OPS-02_restore-check-57bd6b91-e5c3-40cc-a843-1e2ad0a86848.json) | 2026-11-18 18:12:04 +07 | DB B mới shoponline_check_c2a_b_r_1795000320699_e495df khớp A: 30/17/18 row nghiệp vụ, 14 receipt. | PASS | servingDatabaseChanged=false; giữ nguyên DB đang phục vụ. | MC06 |
| OPS-03 | Bảo toàn demo/PHA B | [protected-review.json](MC08/OPS-03_protected-review.json) | 2026-11-18 18:52:40 +07 | 8 container và 4 DB khớp baseline về metadata/grants/flags/full-row fingerprints. | PASS | Đối chiếu cuối, chỉ truy vấn đọc. | MC08 |
| OPS-04 | Read-only sau restart | [persisted-readonly-policy.json](MC12/OPS-04_persisted-readonly-policy.json) | 2026-11-18 18:32:02 +07 | Persisted read_only và super_read_only ON trên cả A/B. | PASS | Runtime A chỉ mở sau activation hợp lệ; rearm sau restart chưa thử. | MC12 |
| OPS-05 | Cấu hình gateway lỗi | [gateway-negative-config.json](MC09/OPS-05_gateway-negative-config.json) | 2026-11-18 18:27:58 +07 | Native nginx -t từ chối cấu hình lỗi; current symlink/route A5 giữ nguyên. | PASS | Ép OS reload thất bại còn NOT RUN. | MC09 |
| OPS-06 | Inactive và generation | [final-inactive-and-generation.json](MC12/OPS-06_final-inactive-and-generation.json) | 2026-11-18 18:38:15 +07 | B POST/PUT/PATCH/DELETE/future route/header giả đều 503; digest B không đổi; A generation cũ 503. | PASS | Log negative probes thật, giới hạn các API hiện có. | MC12 |
| OPS-07 | Readiness bàn giao | [final-A-readiness.png](MC02/OPS-07_final-A-readiness.png) | 2026-11-18 18:28:00 +07 | Gateway A, epoch/generation 5, đúng DB mới. | PASS | Ảnh trạng thái cuối. | MC02, MC12 |
| OPS-08 | Kiểm tra bàn giao lần cuối | [review-runtime-check.json](MC02/OPS-08_review-runtime-check.json) | 2026-11-18 18:52:41 +07 | 6 service healthy, Gateway A5, cả 4 Order ID đọc được; named lock tự do; protected fingerprint khớp. | PASS | Thời điểm kiểm tra cuối, không phát sinh mutation. | MC02, MC12 |

Các liên kết `.runtime` dùng để xem trên máy hiện tại, đã được Git ignore. Khi đưa lên Notion, chọn ảnh/JSON trong bảng và tải thủ công; không có thao tác đăng Notion trong lượt này. Raw SQL và full backup manifest được lưu riêng ở `.runtime/c2-backups/`; secret/env ở `.runtime/c2a/`; ảnh debug toàn trang ở `.runtime/private-evidence-debug/`. Các file riêng đó không thuộc bộ ảnh chọn để đăng.

Mô hình hiện tại dùng snapshot, các service ở cùng một Docker host. Backup scheduler chưa cài, có hướng dẫn Task Scheduler 15 phút trong runbook. Những failure window nâng cao có trạng thái PARTIAL/NOT RUN trong test plan; kết quả KT1–KT3 không thay thế nghiệm thu HA đa máy vật lý.

HEAD và branch giữ nguyên; thay đổi đang ở working tree để review. Không commit, push hoặc merge. Không xóa DB/volume, không import đè DB đang phục vụ, không dùng sync/failback legacy. Đã dừng sau các kịch bản được yêu cầu.

Ánh xạ theo checklist cố định tại [NOTION_MC01_MC12.md](NOTION_MC01_MC12.md). MC02 và MC08 PARTIAL; MC07 TODO, chưa nghiệm thu hai chu kỳ định kỳ. Trạng thái MC được phân biệt với kết quả kiểm thử PASS của từng artifact ở bảng trên.
