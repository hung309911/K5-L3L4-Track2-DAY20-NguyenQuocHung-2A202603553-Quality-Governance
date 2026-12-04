# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Baseline cho thấy cộng từng lượt nhận khiến O-1042 thành 480.000 VND. Bản làm chuyển sang giữ một lượt nhận đại diện cho mỗi khóa nguồn khi payload trùng và cách ly cả nhóm khi payload xung đột. `test_replay_keeps_one_row` kiểm trường hợp replay, còn `test_hold_keeps_previous_pointer` kiểm rằng ứng viên cộng trùng bị giữ ở `gold-prev`. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector dựa vào định dạng và ranh giới ký tự. Số điện thoại viết bằng chữ trong ghi chú có thể lọt qua bước che dù toàn bộ 78 span trong bộ mẫu công khai được nhận ra. View giảm phạm vi đọc bằng projection và vùng, còn dữ liệu lưu trữ cần được kiểm quyền riêng. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Codex được dùng để đọc đề, soạn mã Python, SQL và cấu hình CP1–CP5, gỡ lỗi môi trường kiểm thử Windows, và soạn báo cáo cùng bản phản tư cho CP6. Codex đã chạy test công khai, pipeline, công cụ chấm và kiểm đóng gói, rồi đối chiếu báo cáo với kết quả sinh trong `results/`. |
