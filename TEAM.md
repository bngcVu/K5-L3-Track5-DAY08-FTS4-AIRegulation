# TEAM · Track 5 · Day 08

- **Tên nhóm:** FTS4
- **Lớp:** K5 · L3 · Track 5
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @kienHD03 | | | EU AI Act (`bac-eu.csv`; cột EU trong `ma-tran.csv`) |
| 2 | @emvuthosan | | | Luật AI Việt Nam (`so-sanh.csv`; cột VN trong `ma-tran.csv`) |
| 3 | @LETHESHIYING | | | NIST AI RMF, quyết định và capstone xếp loại rủi ro (`nist.csv`, `ma-tran.csv`, `danh-muc-ai.csv`, `xep-loai-rui-ro.csv`) |
| 4 | @bngcVu | | | Ca biên, ghi chép, Charter và chốt nộp (`tranh-luan.md`, `lab-8.md`, `charter-v0.md`) |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | @kienHD03 | @emvuthosan | @LETHESHIYING |
| Chu trình 2 · Luật AI Việt Nam | @emvuthosan | @LETHESHIYING | @bngcVu |
| Chu trình 3 · NIST AI RMF | @LETHESHIYING | @bngcVu | @kienHD03 |
| Lab 8 | @bngcVu | @kienHD03 | @emvuthosan |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @kienHD03

- Việc đã làm: Hoàn thành phân loại 6 tình huống Chu trình 1 (`E1`–`E6`) theo EU AI Act trong `ngay-08/bac-eu.csv`; điền các cột EU AI Act (`vai_caseco`, `bac_eu`, `can_cu_eu`, `nghia_vu_eu`) cho 10 hệ thống (`U01`–`U10`) trong `ngay-08/ma-tran.csv` và kiểm tra bằng `scripts/kiem_bac_eu.py`.
- Điều học được: EU AI Act áp dụng theo nơi hệ thống hoặc đầu ra được dùng (Điều 2), nên các hệ thống chỉ dùng tại Việt Nam (`U07`–`U09`) thuộc `NGOAI_PHAM_VI`, còn hệ thống rủi ro cao CaseCo đưa vào EU phải chỉ định đại diện được ủy quyền (`EU-AR`, Điều 22); phân loại cần soi kỹ mục đích và ngoại lệ như xác minh sinh trắc 1:1 (`U04`) được loại trừ khỏi Phụ lục III điểm 1(a) hay các ca biên gắn với Điều 6(3) và Phụ lục III điểm 4(b) (`U02`, `U06`).

### @emvuthosan

- Việc đã làm: Hoàn thành `ngay-08/so-sanh.csv` (S1–S3): chấm điểm tín dụng xếp CAO ở cả EU (Phụ lục III điểm 5(b)) và Việt Nam (QĐ 33/2026, lĩnh vực Ngân hàng); trợ lý ảo cho tài xế xếp MINH_BACH ở EU và TRUNG_BINH ở Việt Nam; dự báo nhu cầu xếp TOI_THIEU và THAP. Điền `muc_vn`, `can_cu_vn`, `nghia_vu_vn` cho U01–U10 trong `ngay-08/ma-tran.csv`, chạy `python scripts/kiem_so_sanh.py` không còn `✗` và không còn `!`.
- Điều học được: Luật AI Việt Nam xếp mức cao theo danh mục lĩnh vực (QĐ 33/2026), còn EU xếp theo mục đích sử dụng. Vì vậy tuyển dụng và chấm điểm tài xế (DriverFast, SafeScore) là rủi ro cao ở EU nhưng chỉ là mức thấp ở Việt Nam; nhưng Luật 91/2025 về dữ liệu cá nhân và Bộ luật Lao động vẫn áp dụng ở mọi mức.

### @LETHESHIYING

- Việc đã làm: Cùng trợ lý AI hoàn thành ánh xạ N1–N8 vào bốn chức năng NIST; điền quyết định và điều kiện U01–U10; thay danh mục FTS4 Ngày 7 và lập phân loại cho 10 hệ thống AI trong capstone/khung-ai/xep-loai-rui-ro.csv; chạy ba script Role 3. Các tháng hạn là mục tiêu nội bộ đề xuất vì dữ liệu chưa nêu ngày mở Ba Lan.
- Điều học được: NIST AI RMF dùng GOVERN để đặt chính sách và trách nhiệm, MAP để hiểu bối cảnh, MEASURE để kiểm tra rủi ro và MANAGE để xử lý; cùng một hệ thống có thể khác mức theo từng luật vì EU phân loại theo mục đích sử dụng còn Việt Nam dựa nhiều vào danh mục lĩnh vực và mức độ người dùng nhận biết AI.

### @bngcVu

- Việc đã làm: Cùng trợ lý AI soạn hai ca biên `U02` SafeScore và `U06` Phát hiện gian lận trong `ngay-08/tranh-luan.md` (lập luận hai phía, giả định, câu hỏi cho Pháp chế) và `ngay-08/lab-8.md` (ba câu hỏi, nguồn điều luật); điền mục "Tuân thủ pháp luật về AI" và chép mục "Quản trị AI" từ fork Ngày 7 vào `capstone/van-hanh/charter-v0.md`; hoàn thiện `TEAM.md`; chạy `python -m labkit --capstone` để kiểm tra hình thức toàn bài.
- Điều học được: Cùng một hệ thống có thể xếp rất khác nhau tùy giả định thiết kế: Phát hiện gian lận là `CAO` theo EU khi tự khóa tài khoản và giữ tiền, nhưng chỉ là `TOI_THIEU` nếu có người rà soát độc lập trước khi tác động tới tài xế. Vì vậy hồ sơ phân loại phải ghi rõ giả định, và mức `THAP` theo luật Việt Nam không có nghĩa là hết nghĩa vụ, vì Luật 91/2025 và Bộ luật Lao động vẫn áp dụng.
