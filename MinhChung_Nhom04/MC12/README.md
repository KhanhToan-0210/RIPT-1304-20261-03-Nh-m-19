# MC12 — A phục vụ dữ liệu chuyển về, giữ đơn B

Trạng thái checklist: **PASS**.

Đưa KT3-06 (đơn B đọc trên A), KT3-05 (SQL đối chiếu), KT3-07/08 (đơn mới A) và OPS-07 (A ready, epoch 5). Đơn mới A 567799c9-dc0a-4fb4-b821-90f737fa458f; receipt replay không tạo trùng, B inactive bị 503. Persisted read-only là cấu hình đã đọc, không chứng minh active DB restart/rearm đã PASS.

File: [KT3-04](../MC11/KT3-04_transition-2c9263ec-605b-47c9-90bc-4a6d6ef0d622.json), [KT3-05](../MC11/KT3-05_KT3-B-orders-preserved-on-A.json), [KT3-06](KT3-06_KT3-preserved-B-order-on-A.png), [KT3-07](KT3-07_KT3-new-A-order-verified.png), [KT3-08](KT3-08_mysql-order.json), [KT3-09](KT3-09_KT3-cross-node-idempotency.json), [OPS-04](OPS-04_persisted-readonly-policy.json), [OPS-06](OPS-06_final-inactive-and-generation.json), [OPS-07](../MC02/OPS-07_final-A-readiness.png), [OPS-08](../MC02/OPS-08_review-runtime-check.json), [GATE-01](GATE-01_acceptance.json)

Xem [hướng dẫn đầy đủ](../NOTION_MC01_MC12.md).
