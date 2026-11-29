# MC09 — Dừng primary-web, chuyển sang B và đo thời gian

Trạng thái checklist: **PASS**.

Đưa KT2-01 (container exited), KT2-02 (maintenance), KT2-07 (B ready) và KT2-03/GATE-01 (timestamp). RTO quan sát 28,005 giây: 11:04:59.016–11:05:27.021 UTC. Chuyển có kiểm soát, có khoảng maintenance; DB A vẫn quản trị/fencing được. Không mô tả tự động failover hoặc phục vụ không gián đoạn. Restart B/gateway và negative-config log là bổ trợ.

File: [KT2-01](KT2-01_KT2-primary-stopped.json), [KT2-02](KT2-02_KT2-maintenance.png), [KT2-03](../MC05/KT2-03_transition-abb764a9-983f-40f5-b55d-0d0948403183.json), [KT2-07](KT2-07_gateway-readiness.png), [KT2-08](KT2-08_KT2-gateway-restart.json), [KT2-09](KT2-09_KT2-gateway-after-restart.png), [OPS-05](OPS-05_gateway-negative-config.json), [GATE-01](../MC12/GATE-01_acceptance.json)

Xem [hướng dẫn đầy đủ](../NOTION_MC01_MC12.md).
