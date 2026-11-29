# ShopOnline · Runbook kiểm thử KT1–KT3

**Nhóm 04 · Đề tài 19 · Nguyễn Hoài Nam (SV3)**

| Ca | Thao tác | Phụ trách | Hỗ trợ |
|---|---|---|---|
| KT1 | Đặt đơn trên A, kiểm tra MySQL | Toàn | Ly |
| KT2 | Dừng web A, chuyển sang B, đặt đơn trên B | Nam | Toàn |
| KT3 | Phục hồi từ B về A, đối chiếu và đặt đơn mới | Ly | Nam |

**Phạm vi.** A và B nằm trên cùng một Docker host. KT2 chỉ dừng web A, MySQL A vẫn truy cập được. Người vận hành kích hoạt chuyển đổi thủ công. Lịch sao lưu định kỳ chưa cài đặt hoàn chỉnh.

## 1. Chuẩn bị lượt chạy

Dùng PowerShell tại thư mục gốc ShopOnline, nhánh `integration/shoponline-completion`, trên môi trường TEST đã khởi tạo. Giữ cùng cửa sổ để dùng lại biến và hàm. Chạy lần lượt từng khối, dừng khi điều kiện mong đợi chưa đạt.

```powershell
$ErrorActionPreference = 'Stop'
$gw = 'http://127.0.0.1:18080'
$dc = @('--env-file','.runtime/c2a/compose.env','-p','shoponline-c2a-20261118','-f','compose.c2.test.yml')
docker compose @dc ps
function Read-Ready { Invoke-RestMethod "$gw/ready" }
$a = Read-Ready
$a | ConvertTo-Json -Depth 10
```

Trước KT1, sáu dịch vụ web A/B, MySQL A/B, Control DB và Gateway đang chạy. `/ready` trả HTTP 200, `environment=test`, `status=ready`, `nodeId=A`, `state=PRIMARY_ACTIVE`. Xem tên CSDL tại `database.databaseName`, phiên ghi tại `epoch`. Nút đang nhận ghi phải có `database.gate.enabled=true`, `gate.epoch` khớp `epoch`, `database.readOnly=false` và `database.superReadOnly=false`. Sau KT2 mong đợi `B / STANDBY_ACTIVE`, sau KT3 là `A / PRIMARY_ACTIVE`. Đọc epoch của từng lượt.

**Giữ minh chứng cũ.** CLI ghi vào thư mục cố định, trong đó các tệp `latest-*.json` được cập nhật và `acceptance.json` có thể báo `Already PASS`. Chỉ chuẩn bị lượt mới khi lượt trước đã kết thúc, không có lệnh chuyển đang chạy và `transitionId` trống. Khối sau chuyển nguyên thư mục nhật ký cũ vào `previous` trước khi tạo thư mục làm việc mới. ZIP nghiệm thu, các thư mục MC và bản sao MySQL nằm ngoài thao tác này.

```powershell
$state = Invoke-RestMethod 'http://127.0.0.1:18100/cluster/status'
if ($state.transitionId -or $state.activeWriter -ne 'A') { throw 'Kiem tra lai trang thai cum' }
$run = (New-Item -ItemType Directory -Path (Join-Path '.runtime' ("rerun-" + [guid]::NewGuid()))).FullName
$logs = '.runtime/evidence-20261118'
if (Test-Path $logs) { Move-Item -LiteralPath $logs -Destination (Join-Path $run 'previous') }
New-Item -ItemType Directory -Path $logs | Out-Null
$a | ConvertTo-Json -Depth 10 | Set-Content "$run/KT1-ready.json" -Encoding UTF8
```

### Hai lệnh dùng lại

`Read-Db` dùng kết nối MySQL của dự án. `Read-Order` đọc bốn loại bản ghi theo đúng mã đơn. Các cột và điều kiện tìm receipt lấy từ `sqlOrder` trong `scripts/acceptance.cjs`.

```powershell
function Read-Db($svc, $db, $sql) {
    $sql | node -e "const fs=require('fs'),h=require('./scripts/c2a-lib.cjs');process.stdout.write(h.c2Sql(process.argv[1],fs.readFileSync(0,'utf8'),process.argv[2]))" $svc $db
    if ($LASTEXITCODE -ne 0) { throw "MySQL: $svc" }
}
function Read-Order($svc, $db, [guid]$id) {
    Read-Db $svc $db @"
SELECT 'order',id,total_price,status FROM orders WHERE id='$id';
SELECT 'item',product_id,quantity,price FROM order_items WHERE order_id='$id' ORDER BY id;
SELECT 'stock',p.id,p.stock FROM products p JOIN order_items i ON i.product_id=p.id WHERE i.order_id='$id' ORDER BY p.id;
SELECT 'receipt',request_key,node_id,epoch,state,response_status FROM runtime_write_receipts
WHERE JSON_UNQUOTE(JSON_EXTRACT(response_body,'$.order.id'))='$id';
"@
}
```

`Switch-Test` chạy lệnh chuyển đúng một lần, lưu nhật ký theo ID mà CLI trả về và kiểm tra kết quả ghi trên nút cũ. Hai lệnh `switch B` và `switch A` có cùng trình tự nội bộ:

1. Control DB vào `MAINTENANCE`, bỏ nút đang nhận ghi. Cổng ghi chờ giao dịch đã được tiếp nhận kết thúc (drain).
2. Đóng cổng ghi, khóa tài khoản ghi cũ, kiểm tra session và giao dịch ghi bằng 0. MySQL nguồn chuyển sang chỉ đọc.
3. Tạo **frozen snapshot** trên nguồn, kiểm tra SHA-256 của bản SQL, phục hồi vào CSDL mới trên đích. Đối chiếu lược đồ, dữ liệu nghiệp vụ và receipt.
4. Gateway thử tuyến `candidate`. CLI kiểm tra lại khóa ghi nguồn, mở cổng ghi MySQL đích cho epoch mới, xác nhận tuyến `armed` rồi công bố nút ghi trong Control DB. CLI kiểm tra `/ready` qua Gateway và thử ghi trực tiếp vào nút cũ.

```powershell
function Switch-Test($target, $stage) {
    $out = node scripts/cluster-ops.cjs switch $target
    if ($LASTEXITCODE -ne 0) { throw "Dung tai $stage. Xem muc 6." }
    $ref = ($out | Select-Object -Last 1) | ConvertFrom-Json
    $file = Join-Path $run "$stage-transition.json"
    Copy-Item -LiteralPath $ref.evidence -Destination $file -ErrorAction Stop
    $j = Get-Content -LiteralPath $file -Raw | ConvertFrom-Json
    if ($j.target -ne $target -or $j.result -ne 'PASS' -or $j.comparison.result -ne 'PASS' -or
        $j.staleSourceDenied.status -ne 503 -or $j.staleSourceDenied.data.code -ne 'NODE_INACTIVE') {
        throw "Chua dat: $stage"
    }
    return $j
}
```

## 2. KT1 · Ghi đơn trên A

Qua `http://127.0.0.1:18080`, tạo sản phẩm TEST riêng cho ca này, giá 125.000 đồng, tồn đầu 10. Mua 2 sản phẩm rồi tìm mã đơn trong **Quản trị → Đơn hàng**. Dùng sản phẩm mới cùng thông số cho đơn giao diện của KT2 và KT3.

```powershell
$orderA = Read-Host 'Ma don KT1'
Read-Order primary-db $a.database.databaseName $orderA | Tee-Object "$run/KT1-order.txt"
```

**Đạt** khi mã đơn khớp, tổng tiền 250.000 đồng, số lượng 2, tồn 8 và có một receipt `COMMITTED` trên A với mã HTTP 201.

## 3. KT2 · Dừng web A và chuyển sang B

**Trước sự cố**, lấy online backup khi A còn phục vụ. **Sau sự cố**, `switch B` tự khóa ghi A rồi tạo frozen snapshot mới để phục hồi B. Ghi nhận cả hai bản.

```powershell
$online = node scripts/cluster-ops.cjs backup
if ($LASTEXITCODE -ne 0) { throw 'Online backup loi' }
$m = $online | ConvertFrom-Json
if ($m.result -ne 'PASS' -or $m.node -ne 'A') { throw 'Kiem tra ban sao A' }
Copy-Item ".runtime/c2-backups/$($m.snapshot).json" "$run/KT2-online.json"
docker compose @dc stop -t 5 primary-web
if ($LASTEXITCODE -ne 0) { throw 'Chua dung duoc web A' }
$t0 = [DateTimeOffset]::UtcNow
$t0.ToString('o') | Set-Content "$run/KT2-primaryStoppedAt.txt"
docker compose @dc ps -a primary-web
Read-Db primary-db $a.database.databaseName 'SELECT DATABASE(),1;'
```

Chỉ chuyển khi `primary-web` hiện `Exited` và MySQL A trả đúng tên CSDL cùng giá trị `1`. Có thể xem `/gateway/status` để chẩn đoán. Trường `target` không quyết định việc chuyển.

```powershell
$j2 = Switch-Test B KT2
$b = Read-Ready
$b | ConvertTo-Json -Depth 10 | Tee-Object "$run/KT2-ready.json"
$j2.staleSourceDenied | ConvertTo-Json -Depth 5
[math]::Round((([DateTimeOffset]$j2.serviceRestoredAt) - $t0).TotalSeconds,3) | Tee-Object "$run/KT2-seconds.txt"
```

Khi B báo sẵn sàng và có quyền ghi, đặt đơn KT2 qua cùng địa chỉ web.

```powershell
$orderB = Read-Host 'Ma don KT2'
Read-Order standby-db $b.database.databaseName $orderB | Tee-Object "$run/KT2-order.txt"
```

**Đạt** khi B ghi đúng đơn 250.000 đồng, tồn 8, receipt `COMMITTED` trên B. Nhật ký cho thấy A bị từ chối ghi với `503 NODE_INACTIVE`. Thời gian KT2 tính từ khi lệnh dừng web A hoàn tất đến khi Gateway xác nhận B sẵn sàng.

## 4. KT3 · Phục hồi về A

**Ca cơ bản.** Dùng bản sao mới từ B để mang cả đơn KT2 về A. Trong lúc đối chiếu, chỉ phát sinh các đơn TEST theo kịch bản.

```powershell
$j3 = Switch-Test A KT3
$a3 = Read-Ready
$a3 | ConvertTo-Json -Depth 10 | Tee-Object "$run/KT3-ready.json"
$j3.staleSourceDenied | ConvertTo-Json -Depth 5
[math]::Round((([DateTimeOffset]$j3.serviceRestoredAt) - ([DateTimeOffset]$j3.frozenAt)).TotalSeconds,3) | Tee-Object "$run/KT3-seconds.txt"
$src = @(Read-Order standby-db $j3.sourceBinding.database $orderB)
$dst = @(Read-Order primary-db $j3.targetBinding.database $orderB)
$src | Set-Content "$run/KT3-source.txt"
$dst | Set-Content "$run/KT3-restored.txt"
if ($src.Count -lt 4 -or @(Compare-Object $src $dst -SyncWindow 0).Count) { throw 'Du lieu don KT2 khong khop' }
$api = Invoke-RestMethod "$gw/api/orders/$orderB"
if ($api.data.id -ne $orderB) { throw 'Sai ma don' }
$api.data | Select-Object id,total
```

**API đã xác minh.** `backend/server.js` gắn `/api/orders` với `orderRoutes.js`, nơi khai báo `GET /:id`. Đơn tồn tại trả HTTP 200 và mã ở `data.id`. Mã chưa có trả 404.

Đặt thêm **đơn mới trên A** rồi kiểm tra:

```powershell
$orderNew = Read-Host 'Ma don moi tren A'
Read-Order primary-db $a3.database.databaseName $orderNew | Tee-Object "$run/KT3-new-order.txt"
```

**Đạt** khi bốn nhóm bản ghi của đơn KT2 khớp giữa B và A, API đọc lại đúng đơn, đơn mới có receipt trên A và yêu cầu ghi vào B cũ bị từ chối. Thời gian KT3 tính từ `frozenAt` đến `serviceRestoredAt`.

### Lượt nâng cao · Drain và chống trùng đơn

Chọn **một lượt TEST riêng** từ A, thực hiện lại mục 1 để giữ nhật ký trước. Thay các thao tác thủ công ở mục 2–4 bằng chuỗi dưới đây. Cần Chrome và Playwright như môi trường nghiệm thu. `stage1` có phép thử dừng rồi khởi động lại Control DB, còn `kt3` kiểm tra khởi động lại Gateway. Nếu hiện `Already PASS`, đó là checkpoint cũ.

```powershell
$env:NODE_PATH = (Resolve-Path '../shoponline-browser-deps-20261117/node_modules').Path
foreach ($step in 'stage1','kt1','kt2','kt3') {
    node scripts/acceptance.cjs $step
    if ($LASTEXITCODE -ne 0) { throw "Dung tai $step" }
}
```

- **Drain.** Kịch bản KT3 giữ một giao dịch mua trên B trong lúc bắt đầu chuyển. Yêu cầu mới bị từ chối 503, giao dịch đã nhận hoàn tất với 201. Kiểm tra `progress.kt3.drainOrderId` và `KT3-B-orders-preserved-on-A.json` trong thư mục nhật ký. Cả đơn KT2 và đơn đang xử lý phải khớp giữa B và A.
- **Chống trùng.** Sau khi về A, gửi lại đúng nội dung và `Idempotency-Key` của đơn KT2 trên B. Khối dưới kiểm tra mã đơn cũ, cờ phát lại và dữ liệu MySQL trước/sau. Chỉ dùng dữ liệu TEST.

```powershell
$p = node -e "const r=require('./.runtime/evidence-20261118/acceptance.json');console.log(JSON.stringify(r.progress.KT2))" | ConvertFrom-Json
if (-not $p.pendingKey -or -not $p.pendingBody -or -not $p.orderId) { throw 'Thieu du lieu goc cua don KT2' }
$db = (Read-Ready).database.databaseName
$counts = 'SELECT (SELECT COUNT(*) FROM orders),(SELECT COUNT(*) FROM order_items),(SELECT COUNT(*) FROM runtime_write_receipts);'
$countBefore = Read-Db primary-db $db $counts
$before = @(Read-Order primary-db $db $p.orderId)
$reply = Invoke-WebRequest -UseBasicParsing -Method Post -Uri "$gw/api/orders" -ContentType 'application/json' -Headers @{'Idempotency-Key'=$p.pendingKey} -Body ([Text.Encoding]::UTF8.GetBytes($p.pendingBody))
$after = @(Read-Order primary-db $db $p.orderId)
if ($reply.StatusCode -ne 201 -or $reply.Headers['Idempotency-Replayed'] -ne 'true' -or
    ($reply.Content | ConvertFrom-Json).order.id -ne $p.orderId -or
    $countBefore -ne (Read-Db primary-db $db $counts) -or
    @(Compare-Object $before $after -SyncWindow 0).Count) { throw 'Replay khong dat' }
[pscustomobject]@{result='PASS'; orderId=$p.orderId; http=$reply.StatusCode; replayed=$reply.Headers['Idempotency-Replayed']; counts=$countBefore} |
    ConvertTo-Json | Tee-Object "$run/KT3-replay.json"
```

## 5. Đối chiếu nghiệm thu ngày 18/11/2026

Các liên kết dùng từ `REPORTS/` hoặc một thư mục ngang cấp với các thư mục MC trong gói đã giải nén. Giờ dưới đây là giờ Việt Nam. Cả ba ca đều đạt.

| Hạng mục | Mốc và minh chứng gốc |
|---|---|
| KT1 | 18:02:54 · [Đơn trên giao diện](../MC03/KT1-03_order-row.png) và [bản ghi MySQL A](../MC03/KT1-04_mysql-order.json). |
| KT2 · Sao lưu | Online trước sự cố được ghi tại `progress.kt2.preparedSnapshot` của [GATE-01](../MC12/GATE-01_acceptance.json). [Bản frozen từ A](../MC04/KT2-04_KT2-frozen-manifest.json) bắt đầu 18:05:08. [OPS-01](../MC04/OPS-01_latest-online-backup.json) là lần sao lưu online sau KT3 lúc 18:11:55. |
| KT2 · Chuyển sang B | **28,005 giây** · 18:04:59,016 → 18:05:27,021. Mốc đầu lấy từ `primaryStoppedAt` trong GATE-01. [Web A đã dừng](../MC09/KT2-01_KT2-primary-stopped.json) · [Nhật ký A → B](../MC05/KT2-03_transition-abb764a9-983f-40f5-b55d-0d0948403183.json) · [Đơn trên B](../MC10/KT2-06_mysql-order.json). |
| KT3 · Về A | **29,306 giây** · 18:08:59,090 → 18:09:28,396. [Bản frozen từ B](../MC11/KT3-03_KT3-frozen-manifest.json) · [Nhật ký B → A](../MC11/KT3-04_transition-2c9263ec-605b-47c9-90bc-4a6d6ef0d622.json) · [Hai đơn được giữ nguyên](../MC11/KT3-05_KT3-B-orders-preserved-on-A.json) · [Đơn mới trên A](../MC12/KT3-08_mysql-order.json). |
| KT3 · Nâng cao | [Khóa giao dịch lúc 18:09:01](../MC11/KT3-01_KT3-drain-locks.json) · [Xác nhận drain](../MC11/KT3-02_KT3-drain-confirmation.json) · [Phát lại đơn B trên A lúc 18:27:57](../MC12/KT3-09_KT3-cross-node-idempotency.json). |

## 6. Khi cần dừng

- **Trước khi chuyển**, dừng nếu sai môi trường, sai nút ghi, thiếu bản sao online ở KT2, MySQL nguồn mất kết nối hoặc đang có lần chuyển khác.
- **Trong khi chuyển**, nếu không khóa được nguồn, checksum sai hoặc đối chiếu lệch, giữ trạng thái bảo trì khi chưa công bố nút đích. Bảo toàn CSDL nguồn, bản SQL, manifest và nhật ký theo ID.
- **Nếu lệnh mất phản hồi**, đọc trạng thái qua web còn chạy (A ở cổng 18100, B ở 18101), tuyến Gateway và nhật ký của chính lần chuyển. Kiểm tra `activeWriter`, `transitionId`, `epoch` và `/ready` trước khi thao tác tiếp. Nếu đích đã nhận ghi, mọi lần chuyển tiếp theo phải lấy dữ liệu từ nút đó.

```powershell
Invoke-RestMethod 'http://127.0.0.1:18101/cluster/status' | ConvertTo-Json -Depth 8
Invoke-RestMethod "$gw/gateway/status"
Get-ChildItem $logs -Filter 'transition-*.json' | Sort-Object LastWriteTime -Descending | Select-Object Name,LastWriteTime
```
