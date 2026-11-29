# BÁO CÁO ĐIỀU CHỈNH KẾ HOẠCH TRIỂN KHAI DỰ ÁN (PROPOSAL)

**UniSupport • Tài liệu quản lý dự án** | *Bản cập nhật mô phỏng – 29/11/2026 (khởi tạo 24/08/2026)*

---

## 1. THÔNG TIN CHUNG
- **1. Tên dự án:** Hệ thống quản lý hỗ trợ sinh viên UniSupport.
- **2. Khách hàng:** Ban Giám hiệu – Aurora University.
- **3. Đơn vị triển khai:** Nhóm 4.
- **4. Ngày khởi tạo:** 24/08/2026.

## 2. LÝ DO VÀ MỤC ĐÍCH ĐIỀU CHỈNH
Việc điều chỉnh cấu trúc Timeline và các cột mốc (Milestone) trong Proposal nhằm chuẩn hóa quy trình triển khai, nâng cao tính chủ động trong phối hợp và kiểm soát chặt chẽ chất lượng đầu ra của hệ thống **UniSupport**. Việc gom nhóm các đầu việc rời rạc thành những phân kỳ chức năng liền mạch giúp đội ngũ kỹ thuật kiểm thử xuyên suốt tại từng cột mốc, đồng thời giúp **Ban Giám hiệu** dễ dàng theo dõi tiến độ, trực tiếp dùng thử và đánh giá sản phẩm một cách trực quan nhất.

Đơn vị triển khai cam kết việc cập nhật này chỉ nhằm tối ưu cách thức quản trị lộ trình và phân bổ nguồn lực tính năng trong phạm vi đã chốt, **hoàn toàn không làm thay đổi thời hạn bàn giao tổng thể cũng như ngân sách dự kiến** đã thống nhất.

## 3. CHI TIẾT HẠNG MỤC THAY ĐỔI

> Đây là baseline milestone hiện hành. Proposal gốc lưu tại [docs/08-project/sent/Proposal.docx](sent/Proposal.docx) ([Proposal.pdf](sent/Proposal.pdf)); [docs/08-project/Proposal.md](Proposal.md) là bản nội bộ hiện hành.

### 3.1. Bảng phân bổ lại lộ trình và các cột mốc (Milestones)
Lộ trình triển khai gồm 5 giai đoạn chính bằng cách tích hợp các tính năng có tính liên kết cao, thay cho việc liệt kê theo tuần đơn lẻ, giúp duy trì luồng công việc liên tục và tối ưu nguồn lực:

| Cột mốc | Thời gian | Nội dung hoàn thành & Bàn giao |
| :--- | :---: | :--- |
| **MS-00 – Khởi động** | Tuần 1 – 3<br>*(01/09 – 18/09)* | - Khảo sát quy trình nghiệp vụ & hoàn thiện tài liệu đặc tả yêu cầu.<br>- Thiết kế kiến trúc tổng thể, cơ sở dữ liệu và khởi tạo hạ tầng kỹ thuật (`INF-01`).<br>- Hoàn thiện bản mẫu giao diện tương tác (**Interactive Prototype**) cho cả 4 vai trò để khách hàng duyệt luồng màn hình và khóa phạm vi thiết kế.<br>*(M01 bắt đầu theo kế hoạch MS-01; áp dụng điều kiện chuyển mốc tại Mục 5.1)*. |
| **MS-01 – Nền tảng** | Tuần 4 – 6<br>*(21/09 – 14/10)* | - Phát triển phân hệ nền tảng: Đăng nhập & Xác thực (`M01`), Vai trò & Phân quyền (`M02`), Quản lý tài khoản (`M03`).<br>- **Kiểm thử & Khách hàng test (08/10 – 14/10):** QA/QC thực hiện kiểm thử Đợt 1 và phối hợp khách hàng trực tiếp dùng thử, nghiệm thu sơ bộ giai đoạn nền tảng. |
| **MS-02 – Ticket và Phân hệ sinh viên** | Tuần 7 – 11<br>*(12/10 – 13/11)* | - Khởi động Module [`M04`](../03-modules/M04-quan-ly-danh-muc/prd.md) (Quản lý danh mục) từ **12/10**, gối đầu (overlap) có chủ đích 3 ngày (12/10 – 14/10) với giai đoạn kiểm thử MS-01 để tối ưu thời gian chờ.<br>- Triển khai trọn vẹn quy trình vòng đời Ticket (`M04`–`M11`) và phân hệ sinh viên.<br>- Kiểm thử QA/QC Đợt 2 và Đợt 3; khách hàng trực tiếp dùng thử và xác nhận phản hồi. |
| **MS-03 – Giám sát Dashboard** | Tuần 12 – 14<br>*(16/11 – 04/12)* | - Giám sát tiến độ và cảnh báo chậm hạn SLA thời gian thực (`M12`).<br>- Dashboard thống kê và xuất báo cáo điều hành dành cho cấp quản lý (`M13`).<br>- Quản lý đa ngôn ngữ Việt/Anh ([`M14`](../03-modules/M14-quan-ly-da-ngon-ngu/prd.md)), dự kiến thực hiện song song M13.<br>- Kiểm thử QA/QC Đợt 4; khách hàng trực tiếp dùng thử và xác nhận phản hồi. |
| **MS-04 – Bàn giao dự án** | Tuần 15 – 16<br>*(07/12 – 18/12)* | - Kiểm thử nghiệm thu người dùng toàn diện (UAT toàn trình).<br>- Đóng gói sản phẩm, hoàn thiện bộ tài liệu kỹ thuật & tài liệu hướng dẫn vận hành.<br>- Chuyển giao hệ thống chính thức lên môi trường Production và ký biên bản bàn giao. |

### 3.2. Cơ chế nghiệm thu, dùng thử và kế hoạch gối đầu (Overlap)

#### 3.2.1. Phạm vi và tiêu chí chốt giai đoạn MS-00
- **Mục tiêu giai đoạn:** Khảo sát quy trình nghiệp vụ, hoàn thiện tài liệu đặc tả yêu cầu, thiết kế kiến trúc/CSDL và bàn giao bản mẫu giao diện tương tác (Interactive Prototype) chạy trực tiếp trên trình duyệt web.
- **Trải nghiệm của khách hàng trên bản mẫu (UI Demo):**
  - Bản mẫu thể hiện trước bố cục giao diện của các màn hình chức năng cho cả 4 vai trò (`Student`, `Staff`, `Manager`, `Admin`), bao gồm cả giao diện minh họa chuyển đổi ngôn ngữ Việt/Anh.
  - Khách hàng có thể tự mở đường dẫn, bấm chuyển qua lại giữa các màn hình, thao tác thử luồng đăng nhập, tạo yêu cầu, xem chi tiết và chuyển đổi giữa các vai trò để hình dung trực quan luồng vận hành.
- **Giới hạn phạm vi (Lưu ý để tránh nhầm lẫn):**
  - **Chỉ mô phỏng bề mặt giao diện (UI):** Toàn bộ nút bấm, luồng chuyển trang hay chuyển đổi Việt/Anh ở bước này chỉ sử dụng dữ liệu tĩnh/dữ liệu mẫu được dựng sẵn để khách hàng duyệt thiết kế, bố cục và câu chữ.
  - **Chưa bao gồm tính năng chạy thật:** Bản mẫu chưa kết nối cơ sở dữ liệu/API, chưa xử lý logic nghiệp vụ và chưa lưu trữ dữ liệu (tải lại trang sẽ trở về trạng thái mặc định). Toàn bộ các chức năng lập trình thật sẽ được triển khai lần lượt ở các cột mốc sau (bắt đầu từ Module `M01` tại `MS-01`, và tính năng Quản lý đa ngôn ngữ [`M14`](../03-modules/M14-quan-ly-da-ngon-ngu/prd.md) sẽ được lập trình hoàn chỉnh tại `MS-03`).
- **Mục đích chốt giai đoạn:** Việc khách hàng xác nhận đạt ở `MS-00` là duyệt luồng màn hình và khóa phạm vi thiết kế giao diện, làm cơ sở triển khai lập trình và không thay thế cho việc nghiệm thu chức năng phần mềm hoàn chỉnh ở các giai đoạn sau.

#### 3.2.2. Lịch trình kiểm thử MS-01 và Kế hoạch gối đầu (Overlap) sang MS-02
- **Kiểm thử cột mốc MS-01:** Cột mốc `MS-01` diễn ra từ **21/09 đến 14/10/2026**, trong đó giai đoạn **08/10 – 14/10/2026** được bố trí riêng cho đội ngũ QA/QC kiểm thử Đợt 1 và khách hàng trực tiếp dùng thử, nghiệm thu sơ bộ phân hệ nền tảng.
- **Triển khai gối đầu sang MS-02:** Cột mốc `MS-02` sẽ khởi động sớm từ **12/10/2026** với module Quản lý danh mục ([`M04`](../03-modules/M04-quan-ly-danh-muc/prd.md)), tạo nên khoảng gối đầu (overlap) có chủ đích trong 3 ngày (**12/10 – 14/10/2026**). Việc triển khai song song này giúp đội ngũ phát triển chủ động tận dụng thời gian chờ khách hàng dùng thử `MS-01` để xây dựng trước cấu trúc cây danh mục tĩnh, đảm bảo tối ưu tiến độ dự án mà không gây ảnh hưởng đến môi trường kiểm thử hiện tại.

#### 3.2.3. Quy trình phối hợp dùng thử và xác nhận (Áp dụng cho MS-01 – MS-03)
- **Tổ chức dùng thử và ghi nhận kết quả:** Quản lý dự án (PM) tổ chức cho khách hàng trực tiếp dùng thử theo đúng lịch và kịch bản đã thống nhất; Chuyên viên phân tích nghiệp vụ (BA) ghi nhận kết quả, tổng hợp phản hồi để hai bên thực hiện xác nhận nghiệm thu sơ bộ (tại `MS-01`) hoặc xác nhận phản hồi (tại `MS-02` – `MS-03`).
- **Xử lý trường hợp khách hàng vắng mặt:** Nếu khách hàng vắng mặt hoặc không tham gia đúng lịch hẹn, PM sẽ lập biên bản ghi nhận trạng thái “Chờ xác nhận” và phối hợp thống nhất lịch hẹn lại.
- **Lấy phản hồi từ xa:** Khi khách hàng vắng mặt, PM phối hợp BA gửi bản demo, hướng dẫn dùng thử và biểu mẫu phản hồi. Với MS-02, ưu tiên nhận phản hồi trước 16/11/2026; nếu chưa nhận được, PM tiếp tục theo dõi và hẹn lại. Áp dụng quy trình xác nhận hiện hành.
- **Nguyên tắc xác nhận độc lập:** Với MS-01–MS-03, PM chỉ ghi hoàn thành nội bộ khi đạt AC, DoD, có báo cáo QA/QC và không còn lỗi P0/P1 mở. Xác nhận khách hàng là trạng thái riêng: Chờ xác nhận hoặc Đã xác nhận (nghiệm thu sơ bộ MS-01; xác nhận phản hồi MS-02/03). Khách hàng vắng mặt không ngăn ghi nhận hoàn thành nội bộ; PM hẹn lại, gửi demo từ xa và báo cáo ảnh hưởng tiến độ. Không coi im lặng là đồng ý hoặc thêm cổng chuyển mốc ngoài baseline. MS-00 vẫn bắt buộc khóa phạm vi theo mục 5.1; MS-04 bắt buộc UAT và nghiệm thu chính thức.
- **Kiểm soát tiến độ và phạm vi phát sinh:**
  - PM có trách nhiệm báo cáo chính thức nếu việc dời lịch hẹn lại làm ảnh hưởng đến các cột mốc tiến độ chung của dự án.
  - Mọi phản hồi hoặc yêu cầu phát sinh nằm ngoài phạm vi đã khóa ban đầu sẽ được tách riêng và xử lý theo quy trình Yêu cầu thay đổi (CR – Change Request).

## 4. CAM KẾT VỀ MỨC ĐỘ ẢNH HƯỞNG ĐẾN DỰ ÁN
Đội ngũ dự án đánh giá và cam kết việc cập nhật kế hoạch trên sẽ giữ nguyên các tiêu chuẩn cốt lõi của dự án:
- **4.1. Tiến độ và thời hạn bàn giao: Không thay đổi** so với hạn chót (Deadline) đã thống nhất, với điều kiện các bên tuân thủ đúng lịch trình kiểm thử, phản hồi và nghiệm thu từng giai đoạn (trường hợp khách hàng dời lịch kiểm thử làm ảnh hưởng tiến độ chung sẽ được xử lý theo quy định tại Mục 3).
- **4.2. Ngân sách:** Không thay đổi. Giữ nguyên mức chi phí dự kiến là **300.000.000 VNĐ** cho toàn bộ phạm vi công việc đã thống nhất theo [Báo giá cho khách hàng](Bao-gia-cho-khach.md) và [Ngân sách nhân sự](Ngan-sach-nhan-su.md) (không bao gồm các Yêu cầu thay đổi – Change Request phát sinh ngoài phạm vi sau khi đã chốt).
- **4.3. Phạm vi công việc (Scope of Work):** Bổ sung Module Quản lý đa ngôn ngữ `M14` (1 FR, 2 AC) bằng cách điều chuyển 8h từ `M13`, giữ nguyên tổng số giờ dự án (886h) và không tăng giá trị hợp đồng; 2 module `M13` và `M14` được gộp chung trong hạng mục báo giá [`Q-13`](Bao-gia-cho-khach.md) (28.761.538đ). Hai module có giá trị phân bổ riêng: M13 23.532.168 VNĐ, M14 5.229.370 VNĐ, theo công thức tại [Báo giá](Bao-gia-cho-khach.md); không tách thêm hạng mục hợp đồng. Phạm vi kỹ thuật chi tiết tại [*PRD M14*](../03-modules/M14-quan-ly-da-ngon-ngu/prd.md).

## 5. ĐIỀU CHỈNH VÀ LÀM RÕ CÁC ĐIỀU KHOẢN PROPOSAL
- **5.1. Khóa phạm vi:** Cuối `MS-00` (18/09/2026), hai bên chốt phạm vi thiết kế và yêu cầu bằng văn bản/email; Khách hàng phản hồi tối đa trong **03 ngày làm việc**; nếu chưa có xác nhận bằng văn bản/email, PM báo cáo và chưa khóa phạm vi. Mọi thay đổi sau khi khóa phạm vi xử lý theo quy trình **CR**.
  - **Quy tắc chuyển MS-00 → MS-01:** Ngày 18/09 là mốc bàn giao demo và hoàn tất công việc nội bộ MS-00; thời hạn phản hồi là 23/09/2026 (03 ngày làm việc, 21–23/09). Nếu chưa có xác nhận bằng văn bản/email, trạng thái MS-00 là chờ xác nhận, chưa khóa phạm vi. Từ 21/09, PM chỉ cho phép chuẩn bị kỹ thuật không phụ thuộc phạm vi đang chờ duyệt (môi trường, khung dự án, kiểm tra hạ tầng); chỉ triển khai chức năng phụ thuộc yêu cầu sau khi xác nhận. Nếu ảnh hưởng kế hoạch M01 hoặc hết hạn phản hồi, PM báo cáo sai lệch và trình phương án xử lý; không tự đổi baseline hoặc coi im lặng là đồng ý.
- **5.2. Bảo mật:** Cam kết bảo vệ tài khoản, dữ liệu và thông tin nội bộ **trong giới hạn kỹ thuật của các module M01–M03 và tài liệu [NFR](../05-non-functional-requirements/) hiện hành** (không bao gồm các hạng mục bảo mật nâng cao ngoài NFR).
- **5.3. Bảo hành:** Giữ thời hạn bảo hành **06 tháng** và **khung giờ hỗ trợ hành chính** theo Proposal ban đầu. Thay quy định phản hồi 24h bằng bảng SLA (áp dụng trong giờ làm việc cho lỗi phát sinh từ mã nguồn phần mềm của đội ngũ phát triển) theo [*Tài liệu Điều phối và Giám sát dự án (Dieuphoi-Giamsat.md)*](Dieuphoi-Giamsat.md):
  - **P0:** Phản hồi trong 15 phút / Khắc phục trong 2–4 giờ.
  - **P1:** Phản hồi trong 1 giờ / Khắc phục trong 8–12 giờ.
  - **P2:** Phản hồi trong 4 giờ / Khắc phục trong 24–48 giờ.
  - **P3:** Phản hồi trong 1 ngày làm việc / Khắc phục ở phiên bản tiếp theo.
- **5.4. Nghiệm thu:** Dự án không nghiệm thu nếu còn lỗi **P0/P1** mở (kể cả khi đã có workaround). Các lỗi mức độ **P2/P3** (nếu còn) sẽ được chuyển sang xử lý trong giai đoạn bảo hành, không làm cản trở việc ký nghiệm thu bàn giao (tham chiếu [QL-chat-luong.md](QL-chat-luong.md)).
- **5.5. Hiệu lực:** Các điều khoản trên thay thế nội dung tương ứng trong [Proposal](Proposal.md) ban đầu ngay khi được phê duyệt; các điều khoản khác giữ nguyên. Không làm thay đổi tổng **886 giờ công**, giá trị **300.000.000 VNĐ** hoặc tiến độ **MS-00 – MS-04**.

## 6. KẾT LUẬN VÀ ĐỀ XUẤT PHÊ DUYỆT

**Ghi nhận kịch bản mô phỏng (rà soát 29/11/2026):** Giả định khách hàng đồng ý bổ sung M14 qua [`CR-01`](https://github.com/UniSupport-Team/UniSupport/issues/241) ngày 24/08/2026 và điều chỉnh SLA bảo hành P0–P3 qua [`CR-02`](https://github.com/UniSupport-Team/UniSupport/issues/242) ngày 14/10/2026. Ngày CR-01 đã được chuẩn hóa trong kịch bản quản lý tại Change Log v1.2.0; [PDF điều chỉnh Proposal ngày 29/11/2026](sent/B%C3%A1o%20c%C3%A1o%20%C4%91i%E1%BB%81u%20ch%E1%BB%89nh%20Proposal.pdf) đã được đối chiếu cùng workbook bản chốt 24/08 (file gốc trùng SHA Git blob với repository): lịch sử v1.2.0 ngày 24/08 và baseline M14 khớp. Bản sửa RV-02 tách điều kiện hoàn thành nội bộ/xác nhận khách hàng đã được chuẩn bị riêng, chưa thay hai file trong repository theo phạm vi rà soát hiện tại. Đây không phải biên bản hoặc bằng chứng phê duyệt thực tế; hồ sơ gốc đã phát hành giữ nguyên.

Bản cập nhật Proposal này được xây dựng nhằm tối ưu hóa chất lượng hệ thống **UniSupport** khi đưa vào vận hành thực tế, đồng thời minh bạch hóa quy trình phối hợp để giảm thiểu rủi ro cho cả hai bên. Việc cấu trúc lại lộ trình theo các cột mốc trọng tâm không chỉ giúp kiểm soát chất lượng chặt chẽ từng phân hệ mà còn đảm bảo dự án về đích đúng tiến độ cam kết.

Kính mong **Ban Giám hiệu** xem xét và phê duyệt các nội dung điều chỉnh trên theo quy trình phê duyệt thay đổi hiện hành để đội ngũ dự án có cơ sở triển khai các bước tiếp theo một cách đồng bộ, an toàn và hiệu quả nhất.

Trân trọng cảm ơn!

## 7. LỊCH SỬ THAY ĐỔI

Đồng bộ với [Master Schedule – Change Log](Master-schedule.md). Các ngày trong bảng là mốc quản lý mô phỏng, không phải ngày commit hoặc bằng chứng phê duyệt thực tế. Ngày 29/11/2026 là ngày rà soát tài liệu. v1.1.0 và v1.2.0 cùng ngày 24/08, theo thứ tự điều chỉnh kế hoạch rồi bổ sung M14; giữ mã v2.3.0/v2.4.0 đã tham chiếu, không sử dụng v2.2.0 trong lịch sử chuẩn hóa.

| Phiên bản | Ngày cập nhật | Nội dung chính | Phụ trách / trạng thái |
| :--- | :--- | :--- | :--- |
| v2.4.0 | 13/11/2026 | Hoàn thiện cơ chế dùng thử, phản hồi và quản lý CR. | PM / mô phỏng |
| v2.3.0 | 14/10/2026 | Chuẩn hóa kiểm thử, SLA P0–P3 và xử lý lỗi ([`CR-02`](https://github.com/UniSupport-Team/UniSupport/issues/242)). | PM, khách hàng / mô phỏng |
| v2.1.0 | 18/09/2026 | Hoàn thiện phạm vi, prototype và điều kiện nghiệm thu. | PM, khách hàng / mô phỏng |
| v2.0.0 | 01/09/2026 | Thiết lập Master Schedule 16 tuần, MS-00–MS-04. | PM / baseline mô phỏng |
| v1.2.0 | 24/08/2026 | Bổ sung M14 qua [`CR-01`](https://github.com/UniSupport-Team/UniSupport/issues/241); điều chuyển 8h từ M13, cập nhật Q-13. Giữ nguyên 886h, 300 triệu đồng và hạn bàn giao. | PM, khách hàng / phê duyệt giả định |
| v1.1.0 | 24/08/2026 | Tái cấu trúc 5 milestone, kiểm thử theo mốc và gối đầu M04. | PM, khách hàng / mô phỏng |
| v1.0.0 | 17/08/2026 | Khởi tạo Proposal, phạm vi và ngân sách 300 triệu đồng. | Khách hàng / baseline mô phỏng |
