# ShopOnline — Bộ minh chứng nộp Notion MC01–MC12

Giải nén rồi mở [hướng dẫn MC01–MC12](NOTION_MC01_MC12.md) và [chỉ mục 35 mục](EVIDENCE_INDEX.md). 35 artifact gốc được xếp theo MC; mỗi file có tiền tố mã KT/OPS để truy lại kịch bản. Thư mục MC07 chỉ có README TODO.

Tổng hợp checklist: 9 PASS, MC02/MC08 PARTIAL, MC07 TODO (hai chu kỳ NOT RUN). Những giới hạn và phương pháp khác checklist cũ được ghi trong hướng dẫn; kết quả KT1–KT3 giữ nguyên.

Ảnh/log là kết quả đã lưu ngày 18/11/2026, không phải một lượt test mới. PNG gốc không chỉnh sửa; SVG/Mermaid là sơ đồ tài liệu. MC01 được bổ sung ERD PNG/nguồn đã có và kiểm tra offline với metadata schema thực đã lưu. Có hồ sơ bootstrap C2a bổ sung cho MC03.

MANIFEST.json liệt kê 35 file gốc, bản bổ sung, mã MC và SHA-256. SHA256SUMS.txt kiểm tra byte toàn bộ file đóng gói (trừ chính file checksum và PACKAGE_CHECK.json); PACKAGE_CHECK.json ghi kết quả kiểm tra ZIP. Dump SQL, secret/env và ảnh debug không được đưa vào ZIP. Các đường dẫn SQL trong JSON chỉ là thông tin file backup, không có nội dung dump.

Mô hình snapshot cùng Docker host, chuyển có kiểm soát và có maintenance; không khẳng định HA đa máy hay RPO=0 cho mọi sự cố. Chưa có scheduler. Không có thao tác đăng Notion tự động.
