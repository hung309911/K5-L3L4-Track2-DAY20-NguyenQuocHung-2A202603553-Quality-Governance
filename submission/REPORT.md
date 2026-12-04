# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên dữ liệu tích hợp, Q01 sai 32/4.054 khóa nguồn và Q02 sai 8/2.000 đơn tại cutoff, nên cả hai yêu cầu `HOLD`. Q03 thiếu mã khách hàng ở 9/4.252 lượt nhận và Q04 sai kiểu hoặc miền giá trị ở 27/4.252 lượt nhận, nên hai rule yêu cầu `QUARANTINE`. Q05 báo `WARN` cho 162/4.090 khóa nhận lặp, còn Q06 có 60/4.252 lượt nhận lệch thời gian nhưng tỷ lệ đạt 98,59% vượt ngưỡng 95% nên nhận `PASS` và vẫn có thông báo vận hành `WARN`. Nếu nâng action khi thất bại của Q05 hoặc Q06 lên `HOLD`, Q05 sẽ tự chặn lô này dù nhiều replay có thể xử lý ở Silver, còn Q06 hiện vẫn đạt ngưỡng. Gold so số hàng và tiền theo cutoff, ngày UTC, vùng và tiền tệ để phát hiện chênh lệch bù trừ giữa các nhóm. Trong ca hold, O-1042 có 240.000 VND ở Silver và 480.000 VND ở ứng viên, nên `GROUP_MISMATCH` giữ con trỏ tại `gold-prev`.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Trong `quarantine.jsonl`, Q01 ghi `ACCURACY_MISMATCH` cho `orders:0:816` với tham chiếu `order_events.jsonl#L817`. Lượt nhận này là đơn `O-00141` tại `source_seq=2`, có trạng thái `paid` và số tiền nguyên không âm 261.500 VND nên qua Q04. Ledger cho đúng khóa đó ghi 261.000 VND, khiến Q01 bắt được chênh lệch 500 VND. Trong hệ thật, cần đối chiếu với sổ thanh toán do hệ thống thanh toán hoặc kế toán quản lý độc lập, có khóa đơn và phiên bản sự kiện tương ứng.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

JUnit ghi `BREAKING_REQUIRES_MAJOR` cho bản 1.5.0 vì đổi tên đồng thời xóa `status` và thêm cột bắt buộc `order_status`. Bản 2.0.0 thiếu duyệt trả `MISSING_CONSUMER_APPROVAL`, còn bản 2.0.0 đủ duyệt theo đúng phiên bản và SHA-256 của candidate trả `MIGRATION_VERIFIED` sau khi fixture đạt. Đề xuất thêm `order_status` dưới dạng alias tùy chọn trong 1.5.0, giữ song song hai cột ít nhất 14 ngày và giữ lâu hơn nếu còn consumer chưa xác nhận đã chuyển. Khi bỏ `status` ở 2.0.0, cần đủ phê duyệt của `revenue_dashboard`, `cancel_training_set` và `orders_agent`. RACI theo `contracts/ownership.yaml` là `orders_owner` (A), `orders_steward` và `platform_custodian` (R), `privacy_officer` và ba consumer trên (C), trong đó yêu cầu phê duyệt của consumer được kiểm riêng.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong `results/lineage/deck/events.jsonl`, `normalize_orders` có run ID `7924f02e-8cad-5692-bb04-7b3993fccb16` dùng chung cho `START` và `COMPLETE`. Input Bronze mang phiên bản `delta:14`. Đường cấp cột đi từ `source.orders/status` qua `bronze.order_events/after.status` và `silver.orders/status` tới `serving.orders_agent/order_status`. Với 2/3 cạnh quan sát được, deck cho `CONFIRMED_IMPACT` từ Bronze tới view và `POSSIBLE_IMPACT` từ nguồn tới view. Cặp `START` và `COMPLETE` của `ingest_orders`, với facet nối cột nguồn vào Bronze trên output hoàn thành, bổ sung cạnh còn thiếu để full đạt 3/3 và xác nhận tác động từ nguồn.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

Trong `audit.jsonl` và `access.json`, `req-01` được `ALLOW_REGION` với một lượt SQL và một hàng vùng NORTH, còn cùng agent yêu cầu SOUTH trong `req-03` bị `REGION_DENIED` với 0 lượt SQL. `pii.json` ghi 78 span đúng, 0 báo nhầm và 0 bỏ sót trên bộ mẫu công khai. Nhãn `restricted` và danh sách cột được phép vẫn loại họ tên, điện thoại và số định danh gốc khỏi phản hồi khi detector bỏ sót, còn email được che và ghi chú được thay các đoạn nhận diện bằng nhãn. Luật 91/2025/QH15 Điều 2 khoản 1 và 11 cùng Nghị định 356/2025/NĐ-CP Điều 3 khoản 1, 7 và 11 đặt trọng tâm vào khả năng nhận diện, nên cần bảo vệ cả email và `customer_id` liên kết được với hồ sơ, và view che email, lọc vùng vẫn có rủi ro liên kết qua mã đơn. Theo đề xuất trong `LEGAL_NOTES.md`, giới hạn quarantine ở 30 ngày để đối soát và phát lại, xóa sớm khi xong và ghi phê duyệt cho ngoại lệ lưu giữ theo Luật 91 Điều 3 khoản 2–4 và Điều 14 khoản 1, 3. [Hồ sơ Luật](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [Bản ký Nghị định](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf)
