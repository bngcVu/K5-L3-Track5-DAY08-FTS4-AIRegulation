# Lab 8: ghi chép của nhóm

**Nhóm:** FTS4   **Thành viên có mặt:** `kienHD03`, `emvuthosan`, `LETHESHIYING`, `bngcVu`

## Ba câu hỏi
1. Hệ thống nào hai luật xếp khác nhau nhiều nhất? Vì sao hai luật khác nhau ở chỗ đó?

   **MoodCam (U05):** EU xếp `CAM`, Việt Nam xếp `THAP`. Đây là khoảng cách xa nhất trong ma trận (bậc cao nhất so với bậc thấp nhất). Lý do: EU cấm theo **mục đích sử dụng** (Điều 5: suy luận cảm xúc ở nơi làm việc, trừ lý do y tế hoặc an toàn) nên việc chấm điểm thái độ tài xế bị cấm bất kể công nghệ. Luật Việt Nam xếp mức theo **danh mục lĩnh vực** (QĐ 33/2026, sáu lĩnh vực, không có tuyển dụng hay quản lý lao động), còn danh sách cấm ở Điều 7 chủ yếu nhắm vào lừa dối, thao túng và lợi dụng người yếu thế. MoodCam không khớp mục nào nên rơi xuống mức thấp. Cùng lý do đó, DriverFast, SafeScore và Phát hiện gian lận đều là `CAO` ở EU (Phụ lục III điểm 4) nhưng `THAP` ở Việt Nam. Mức thấp không có nghĩa là hết nghĩa vụ: Luật 91/2025 Điều 30 và Bộ luật Lao động vẫn áp dụng.

2. CaseCo đóng vai gì với FaceCheck và Robotaxi, và điều đó đổi nghĩa vụ của CaseCo thế nào?

   CaseCo là **bên triển khai** của cả hai: FaceCheck do FaceCheck Pte. Ltd. xây, Robotaxi dùng phần mềm lái của hãng nước ngoài, CaseCo chỉ dùng trong hoạt động của mình.
   - **FaceCheck:** đối chiếu khuôn mặt 1:1 chỉ để xác nhận đúng người lái nên nằm ngoài Phụ lục III điểm 1(a), xếp `TOI_THIEU` ở EU và `THAP` ở Việt Nam. CaseCo không có nghĩa vụ riêng theo EU AI Act, chỉ còn `VN-TC` (khuyến khích). Việc nặng nhất chuyển sang dữ liệu sinh trắc: Luật 91/2025 Điều 30 và GDPR.
   - **Robotaxi:** lái tự động mức cao thuộc QĐ 33/2026 (Giao thông vận tải) nên `CAO` ở Việt Nam, `NGOAI_PHAM_VI` ở EU vì chỉ chạy tại Hà Nội. Vì là bên triển khai, CaseCo **không** phải làm đánh giá sự phù hợp hay hồ sơ kỹ thuật (`VN-CA`, `VN-HS`, việc của nhà cung cấp), nhưng vẫn phải đảm bảo giám sát của con người (`VN-HO`), giải trình (`VN-GT`) và xử lý sự cố (`VN-SC`). Điểm đáng lưu ý: nếu xảy ra thiệt hại, **bên triển khai bồi thường trước** rồi mới đòi lại nhà cung cấp, nên hợp đồng phải ghi rõ nghĩa vụ hoàn trả và đầu mối của hãng nước ngoài tại Việt Nam.
   - Nếu CaseCo sửa đổi, tích hợp hoặc đổi mục đích sử dụng, vai có thể chuyển thành nhà cung cấp và phải phân loại lại.

3. Nếu chỉ được làm một nghĩa vụ trước 2/12/2027 cho DriverFast, nhóm chọn nghĩa vụ nào, vì sao?

   Nhóm chọn **hệ thống quản lý rủi ro suốt vòng đời (`EU-RM`, Điều 9)**. DriverFast là rủi ro cao theo Phụ lục III điểm 4(a), nghĩa vụ áp dụng từ 2/12/2027. Rủi ro lớn nhất là thiên lệch khi loại ứng viên, và mô hình chỉ học từ 977 hồ sơ 2025–2026. Quy trình quản lý rủi ro buộc nhóm nhận diện rủi ro đó trước, từ đó mới ra việc kiểm định dữ liệu (`EU-DG`), thiết kế giám sát của con người (`EU-HO`), hồ sơ kỹ thuật (`EU-TD`) và đánh giá sự phù hợp (`EU-CA`). Chọn trước đại diện ủy quyền (`EU-AR`) thì dễ làm nhưng không giảm tác hại nào cho ứng viên; làm đánh giá sự phù hợp trước thì không có đầu vào để đánh giá. Đây là phán đoán của nhóm, cần Pháp chế xác nhận.

## Câu hỏi nhóm mang sang Ngày 9
- Ai trong CaseCo nên được quyền phê duyệt đưa một hệ thống rủi ro cao vào sử dụng?

  Đề xuất của nhóm: owner nghiệp vụ (ví dụ Trưởng phòng Tuyển dụng tài xế với DriverFast) đề xuất và chịu trách nhiệm kết quả; Pháp chế thẩm định bậc, mức và hồ sơ phân loại; một lãnh đạo cấp cao không phải owner của hệ thống đó ký phê duyệt cuối. Bộ phận IT và Data Engineering chỉ là custodian, không có quyền phê duyệt. Câu hỏi còn mở: nên dùng một hội đồng chung hay phê duyệt riêng theo từng lĩnh vực, và hồ sơ bằng chứng tối thiểu để ký là gì?

## Nguồn điều luật
Bản nháp được soạn với sự hỗ trợ của trợ lý AI. Mọi điều luật đã được đối chiếu với `du-lieu/eu-ai-act-tom-tat.md`, `du-lieu/luat-ai-vn-tom-tat.md` và `du-lieu/nghia-vu.csv`:
- EU AI Act: Điều 2, 5, 6(2), 6(3), 22, Phụ lục III điểm 1(a), 4(a), 4(b), 5(b); mốc 2/12/2027 (Phụ lục III).
- Luật Việt Nam: Điều 7, Điều 9, QĐ 33/2026 (sáu lĩnh vực), Luật 91/2025 Điều 30, Bộ luật Lao động 2019 khoản 8 Điều 3; mã nghĩa vụ `VN-CA`, `VN-HS`, `VN-HO`, `VN-GT`, `VN-SC`, `VN-TC` trong `nghia-vu.csv`.
- Chưa kiểm được với văn bản gốc: chữ cái "(f)" của Điều 5(1)(f) (tóm tắt chỉ ghi Điều 5, chữ cái dẫn từ `ma-tran.csv`), và phạm vi "người lao động" của điểm 4(b) với tài xế là đối tác độc lập. Cả hai đã đưa vào câu hỏi cho Pháp chế.
