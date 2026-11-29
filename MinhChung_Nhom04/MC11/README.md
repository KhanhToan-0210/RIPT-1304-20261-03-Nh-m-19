# MC11 — Ngừng ghi B, backup, restore A mới và đối chiếu

Trạng thái checklist: **PASS**.

Đưa raw locks KT3-01, manifest B KT3-03, transition KT3-04 và SQL compare KT3-05. MAINTENANCE/drain/fence B → frozen snapshot → DB A mới shoponline_check_c2a_a_r_1795000150418_7652da. Full-row/schema/receipt khớp; giữ cả đơn B và đơn drain a569f29e-7aac-43a5-91d3-1c346e83a3b1. Dùng cluster-ops.cjs switch A, không dùng failback legacy.

File: [KT3-01](KT3-01_KT3-drain-locks.json), [KT3-02](KT3-02_KT3-drain-confirmation.json), [KT3-03](KT3-03_KT3-frozen-manifest.json), [KT3-04](KT3-04_transition-2c9263ec-605b-47c9-90bc-4a6d6ef0d622.json), [KT3-05](KT3-05_KT3-B-orders-preserved-on-A.json)

Xem [hướng dẫn đầy đủ](../NOTION_MC01_MC12.md).
