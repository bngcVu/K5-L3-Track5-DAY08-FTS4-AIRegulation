# Charter quản trị dữ liệu CaseCo · v0 · Nhóm FTS4

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–7 từ fork Ngày 7. Ngày 8 điền mục "Tuân thủ pháp luật về AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- **Danh mục AI** ([danh-muc-ai.csv](../khung-ai/danh-muc-ai.csv)): 10 hệ thống AI (và 4 quy tắc viết tay), trong đó 4 là shadow AI (A11–A14). 2 hệ thống tác động nội bộ cao: A05 phát hiện cuốc gian lận và A10 DriverFast; theo Luật 134 không hệ thống nào ở mức `CAO` (3 `TRUNG_BINH`, 7 `THAP`, mức sơ bộ). Ưu tiên quản trị A10 trước vì ảnh hưởng cơ hội việc làm và nhãn lịch sử đã lệch (tỷ số duyệt theo khu vực 0,66, nhóm tuổi 0,77). Song song, xử lý ngay việc lộ dữ liệu qua A11 và A12 (rủi ro R07, R08 trong `ngay-07/risk-register.csv` (fork Ngày 7)).
- **Kiểm soát dùng lại từ Ngày 3–6** (`ngay-07/vong-doi.csv` (fork Ngày 7)):
  - Định hình bài toán: cơ sở pháp lý và đồng ý theo mục đích (K6), DPIA (K7).
  - Dữ liệu: catalog và lineage (K1), quy tắc chất lượng (K2), phân loại trường (K3), ma trận truy cập (K4), lịch lưu giữ (K5), đồng ý (K6), yêu cầu của chủ thể (K8).
  - Xây dựng: lineage cột đặc trưng (K1), phân loại trường (K3).
  - Triển khai: ma trận truy cập (K4). Thu hồi: lịch lưu giữ và tiêu hủy (K5), yêu cầu của chủ thể (K8).
- **Kiểm soát mới riêng cho AI:** kiểm định công bằng, biến đại diện và độ bền trước phát hành (M1, giai đoạn Kiểm định); giám sát trôi dạt, khiếu nại và dừng khẩn cấp (M2, Giám sát); con người xem lại, đảo quyết định và giải thích lý do (M3, Triển khai).
- **Quy tắc datasheet** (mẫu: `ngay-07/datasheet.md` (fork Ngày 7)): không tập dữ liệu nào được dùng để huấn luyện khi chưa có datasheet đủ 7 mục và có kết luận. Owner tập dữ liệu lập (với DriverFast: Trưởng phòng Tuyển dụng tài xế), Trưởng bộ phận Tuân thủ và Pháp chế duyệt trước mỗi phiên bản; kết luận `CHUA_DUNG_DUOC`, hoặc điều kiện chưa đạt, thì không huấn luyện.
- **Thuộc tính giữ riêng để kiểm định** (`ngay-07/quyet-dinh-thuoc-tinh.csv` (fork Ngày 7)): `gioi_tinh`, `tuoi`, `khu_vuc` không vào mô hình, chỉ dùng để đo tỷ lệ duyệt theo nhóm. `hon_nhan` bỏ hẳn.
- **Bốn yêu cầu kiểm được theo nguyên tắc OECD** (`ngay-07/yeu-cau-kiem-duoc.csv` (fork Ngày 7)):

| Mã (nguyên tắc) | Chỉ số | Ngưỡng | Owner | Nhịp kiểm |
|---|---|---|---|---|
| Y1 (quyền con người) | Tỷ số tỷ lệ duyệt thấp nhất / cao nhất theo giới tính, nhóm tuổi, khu vực | ≥ 0,80 ở mọi nhóm | Trưởng phòng Tuyển dụng tài xế | Mỗi phiên bản |
| Y2 (minh bạch) | Tỷ lệ thông báo từ chối có lý do chính và hướng dẫn khiếu nại | 100%; phản hồi trong 3 ngày làm việc | Trưởng phòng Tuyển dụng tài xế | Hằng tháng |
| Y3 (an toàn) | Độ lệch tỷ lệ duyệt và F1 trên 100 hồ sơ chấm lại | Lệch ≤ 5 điểm phần trăm; F1 ≥ 0,80 | Giám đốc Vận hành | Hằng tháng |
| Y4 (trách nhiệm giải trình) | Tỷ lệ hồ sơ từ chối được người duyệt lại; thời gian phúc khảo | 100%; ≤ 5 ngày làm việc | Trưởng phòng Tuyển dụng tài xế | Mỗi quyết định |

## Tuân thủ pháp luật về AI

- **Thị trường và luật áp dụng:** CaseCo hoạt động ở Việt Nam và chuẩn bị mở dịch vụ ở Ba Lan (chưa có ngày mở; các hạn bên dưới là mục tiêu nội bộ). Ở Việt Nam áp dụng Luật Trí tuệ nhân tạo 134/2025/QH15 (hiệu lực 1/3/2026), Nghị định 142/2026/NĐ-CP và danh mục rủi ro cao theo QĐ 33/2026/QĐ-TTg (hiệu lực 15/8/2026), cùng Luật 91/2025/QH15 Điều 30 và Bộ luật Lao động 2019 ở mọi mức. Ở Ba Lan, EU AI Act áp dụng cho hệ thống đưa ra thị trường EU hoặc có đầu ra được dùng ở EU (Điều 2); CaseCo là nhà cung cấp ngoài EU nên hệ thống rủi ro cao cần đại diện được ủy quyền (Điều 22). A14 chỉ dùng ở Việt Nam nên xếp `NGOAI_PHAM_VI`.
- **Số hệ thống rủi ro cao theo từng luật** ([xep-loai-rui-ro.csv](../khung-ai/xep-loai-rui-ro.csv)): trong 10 hệ thống AI, EU AI Act có 2 hệ thống `CAO` (A08 SafeScore, A10 DriverFast, cùng Phụ lục III điểm 4), 1 `MINH_BACH` (A06 chatbot) và 6 `TOI_THIEU`; luật Việt Nam có 0 hệ thống `CAO`, 3 `TRUNG_BINH` (A03, A06, A12) và 7 `THAP`. **Hai luật xếp khác nhau ở A08 và A10** (EU `CAO`, Việt Nam `THAP`) vì EU xếp theo mục đích sử dụng, còn Việt Nam xếp theo danh mục lĩnh vực và tuyển dụng, quản lý lao động chưa có trong danh mục. A05 đang xếp `TOI_THIEU` với giả định chỉ đưa cuốc nghi ngờ vào danh sách để người rà soát quyết định; nếu hệ thống tự khóa tài khoản và giữ tiền thì là `CAO` theo EU (Phụ lục III điểm 4(b), xem `ngay-08/tranh-luan.md`). Trong ma trận Lab 8 cho mười thẻ tình huống, MoodCam bị cấm ở EU (Điều 5) và `THAP` ở Việt Nam, còn PayLater và Robotaxi `CAO` ở Việt Nam nhưng ngoài phạm vi EU.
- **Ai phân loại và ai ký:** nhà cung cấp tự phân loại trước khi đưa vào sử dụng (Điều 10 Luật 134/2025). Tại CaseCo, owner nghiệp vụ của từng hệ thống lập hồ sơ phân loại (ví dụ Trưởng phòng Tuyển dụng tài xế với A10, Trưởng phòng Vận hành tài xế với A08), Pháp chế thẩm định bậc, mức và căn cứ, Trưởng bộ phận Tuân thủ ký hồ sơ. Bộ phận IT và Data Engineering là custodian, không phân loại và không ký. Ai có quyền phê duyệt đưa hệ thống rủi ro cao vào sử dụng là câu hỏi nhóm mang sang Ngày 9.
- **Ba nghĩa vụ ưu tiên và hạn:**
  1. Minh bạch và hồ sơ phân loại cho A03, A06, A12: thông báo người dùng đang tương tác với AI, gắn nhãn nội dung do AI tạo (`VN-MB`, `EU-T50-1`), lập hồ sơ phân loại và thông báo qua Cổng một cửa (`VN-PL`). Hạn 2026-12; nghĩa vụ minh bạch Điều 50 của EU đã áp dụng từ 2/8/2026 nên làm trước.
  2. Hệ thống quản lý rủi ro và quản trị dữ liệu cho A10 rồi A08 (`EU-RM` Điều 9, `EU-DG` Điều 10), mở đầu bằng kiểm định thiên lệch tuyển dụng. Hạn 2027-11, trước 2/12/2027 là ngày nghĩa vụ Phụ lục III bắt đầu áp dụng.
  3. Chỉ định đại diện được ủy quyền tại EU và đánh giá sự phù hợp cho A08, A10 (`EU-AR` Điều 22, `EU-CA` Điều 43). Hạn 2027-11, phải xong trước khi hai hệ thống chạy thật ở Ba Lan.
- **Khung quản lý dùng để tổ chức việc tuân thủ:** dùng **NIST AI RMF** (Govern, Map, Measure, Manage) làm khung công việc hằng ngày vì nó không gắn với luật nào, nên cùng một danh sách việc phục vụ được cả EU AI Act lẫn luật Việt Nam; `ngay-08/nist.csv` đã xếp tám hoạt động vào bốn chức năng. Dùng **ISO/IEC 42001** làm hệ thống quản lý AI chính thức (chính sách, vai trò, đánh giá nội bộ, cải tiến liên tục), có thể được chứng nhận, để bằng chứng tuân thủ được lưu có hệ thống thay vì rời rạc theo từng hệ thống. NIST cho biết làm gì, ISO 42001 cho biết tổ chức vận hành việc đó thế nào.
