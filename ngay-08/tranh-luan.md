# Lab 8, Bước 5: hai ca biên

> Mỗi ca: viết lập luận mạnh nhất cho cả hai phía trước khi kết luận. Dẫn điều luật hoặc dòng trong tóm tắt luật.

## U02 · SafeScore: có phải rủi ro cao theo EU AI Act không?

**Lập luận xếp rủi ro cao:**
- Phụ lục III điểm 4(b) gồm hệ thống dùng để ra quyết định ảnh hưởng điều kiện làm việc và để **giám sát, đánh giá hiệu suất, hành vi** của người lao động. SafeScore chấm điểm từ hành vi lái (phanh gấp, tăng tốc, tốc độ), điểm thấp làm giảm thưởng và có thể dẫn tới tạm ngừng tài khoản: đúng hai chức năng đó.
- Điều 6(3) cho ngoại lệ với hệ thống chỉ làm việc thủ tục hẹp hoặc chỉ chuẩn bị cho con người quyết định, nhưng ngoại lệ **không áp dụng khi hệ thống lập hồ sơ (profiling) cá nhân**. SafeScore tạo một điểm riêng cho từng tài xế, nên là profiling.
- Dịch vụ sắp mở ở Ba Lan nên EU AI Act áp dụng theo Điều 2. CaseCo vừa xây vừa dùng (`CA_HAI`), và là nhà cung cấp ngoài EU nên cần đại diện được ủy quyền (Điều 22).

**Lập luận không xếp rủi ro cao:**
- Tóm tắt viết điểm 4(b) cho "người lao động". Nếu tài xế ở Ba Lan là đối tác kinh doanh độc lập, không phải người lao động, có thể lập luận SafeScore nằm ngoài điểm 4(b).
- Danh mục Ngày 7 ghi SafeScore ở mức `HO_TRO`: điểm chỉ là đầu vào, Trưởng nhóm Vận hành tài xế xem xét. Có thể lập luận đó là việc "chuẩn bị" theo Điều 6(3), và mục đích là an toàn đường bộ chứ không phải sa thải.
- Ở Việt Nam, đánh giá và quản lý người lao động không có trong danh mục QĐ 33/2026, nên mức Việt Nam chỉ là `THAP`.

**Kết luận của nhóm:** Xếp `CAO` theo EU AI Act (Phụ lục III điểm 4(b), Điều 6(2)) và `THAP` theo luật Việt Nam. Lập luận phía "không cao" yếu hơn vì ngoại lệ Điều 6(3) bị loại khi có profiling, và điểm thật sự ảnh hưởng thưởng và tài khoản. Kết luận dựa trên ba giả định: (1) tài xế ở Ba Lan bị coi là có quan hệ làm việc theo điểm 4(b); (2) điểm thật sự dùng để quyết định thưởng hoặc tạm ngừng; (3) SafeScore chấm riêng từng cá nhân. Quyết định là `TIEP_TUC_CO_DIEU_KIEN`, vì nghĩa vụ rủi ro cao tính từ 2/12/2027 (Phụ lục III).

**Câu hỏi cần Pháp chế trả lời:**
1. Theo luật Ba Lan và quy chế đang áp dụng, tài xế của CaseCo là người lao động hay đối tác độc lập, và điểm 4(b) có bao trùm quan hệ đó không?
2. Nếu bỏ chức năng giảm thưởng và tạm ngừng tài khoản, chỉ giữ điểm để huấn luyện an toàn, SafeScore có thoát điểm 4(b) không?
3. Hồ sơ đánh giá theo Điều 6(3) cần có gì nếu nhóm vẫn muốn dựa vào ngoại lệ này?

## U06 · Phát hiện gian lận: có phải rủi ro cao theo EU AI Act không?

**Lập luận xếp rủi ro cao:**
- Hệ thống chấm điểm bất thường rồi **tự động khóa tài khoản và giữ tiền cuốc 7 ngày** chờ xem xét. Đây là quyết định ảnh hưởng trực tiếp tới điều kiện làm việc và thu nhập của tài xế, thuộc Phụ lục III điểm 4(b).
- Điểm được tính riêng cho từng tài xế từ GPS, thời gian, thanh toán: là profiling, nên không được hưởng ngoại lệ Điều 6(3).
- Quyết định tác động trước, con người xem xét sau (danh mục ghi xem lại trong 24 giờ), nên sự giám sát của con người không đủ để coi hệ thống chỉ là công cụ hỗ trợ.

**Lập luận không xếp rủi ro cao:**
- Mục đích là phát hiện gian lận thanh toán. Phụ lục III điểm 5(b) loại hệ thống phát hiện gian lận tài chính ra khỏi nhóm chấm điểm tín dụng, cho thấy luật không muốn coi việc chống gian lận tài chính là rủi ro cao.
- Hệ thống không đánh giá năng suất hay thái độ làm việc, nó chỉ bảo vệ tiền của khách và của nền tảng.
- Ở Việt Nam, đây không phải cấp tín dụng hay giao dịch ngân hàng nên không thuộc QĐ 33/2026.

**Kết luận của nhóm:** Xếp `CAO` theo EU AI Act (Phụ lục III điểm 4(b)) và `THAP` theo luật Việt Nam. Ngoại lệ "gian lận tài chính" nằm trong điểm 5(b) về tín dụng, không đương nhiên chuyển sang điểm 4(b). Kết luận dựa trên giả định hệ thống **thật sự tự động khóa tài khoản và giữ tiền** như mô tả của thẻ U06. Nếu thiết kế lại để hệ thống chỉ đưa cuốc nghi ngờ vào danh sách và người rà soát độc lập quyết định trước khi tác động tới tài xế, có thể xét lại xuống thấp hơn, nhưng vẫn cần Pháp chế xác nhận. Bảng xếp loại capstone (A05) đang dùng đúng giả định thiết kế lại này nên ghi `TOI_THIEU`; hai file khác nhau vì giả định khác nhau, không phải vì sai.

**Câu hỏi cần Pháp chế trả lời:**
1. Khóa tài khoản và giữ tiền cuốc 7 ngày có là "quyết định ảnh hưởng điều kiện làm việc" theo điểm 4(b) không, hay chỉ là biện pháp chống gian lận thanh toán?
2. Ngoại lệ gian lận tài chính ở điểm 5(b) có thể dẫn chiếu sang điểm 4(b) không?
3. Nếu người rà soát phải duyệt trước khi khóa hoặc giữ tiền, người đó cần thẩm quyền và thông tin gì để việc giám sát được tính là thực chất?
