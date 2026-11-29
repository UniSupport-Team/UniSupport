# Master Schedule & Chi Tiết Tiến Độ - UniSupport

Tài liệu dưới đây tổng hợp chi tiết kế hoạch triển khai tổng thể (Master Schedule) của Dự án UniSupport, bao gồm lộ trình thực hiện theo từng cột mốc, phân bổ nguồn lực, phạm vi nghiệp vụ và lịch sử điều chỉnh kế hoạch đã được chuẩn hóa phục vụ công tác quản lý và nghiệm thu dự án.

## I. TỔNG QUAN DỰ ÁN

* **Tên dự án:** UniSupport – Hệ thống quản lý hỗ trợ sinh viên (`UNISUPPORT | MASTER SCHEDULE`)
* **Khách hàng:** Aurora University
* **Tổng thời gian dự kiến:** Khoảng 16 tuần (từ `01/09/2026` đến `18/12/2026`).
* **Số mốc chính:** 5 cột mốc tích hợp (`MS-00` đến `MS-04`, gồm **23 hạng mục công việc** theo biểu đồ Gantt sheet `Final` và bảng phân rã sheet `WBS`).
* **Nhân sự tham gia (8 vai trò – 886h):** PM (`72h`), BA (`174h` – theo dõi xuyên suốt dự án), Senior (`138h`), Dev 1 (`120h`), Dev 2 (`108h`), Dev 3 (`104h`), QA 1 (`85h`), QA 2 (`85h`).
* **Tổng ngân sách hợp đồng:** `300.000.000 VNĐ` (đã gồm VAT, chia 13 hạng mục báo giá `Q-01`–`Q-13` cho 14 module theo đơn giá bình quân `338.600,4515 VNĐ/h` × `886h`, trong đó `M13` và `M14` dùng chung hạng mục `Q-13` với tổng effort phân bổ `84,94h` = `28.761.538 VNĐ`; thanh toán 70% – 30%).

## II. BẢNG TIẾN ĐỘ CHI TIẾT THEO TỪNG TASK & MỐC (SHEET `WBS` & `FINAL`)

| Mốc | Giai đoạn | Mã Task | Tên Task / Module | Bắt đầu | Kết thúc | Thời lượng | Phụ trách (Gantt) | Giờ WBS (h) | Giờ BA (h) | Tổng Effort (h) | GitHub Issue |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| **Mốc 0**<br>*(01/09 – 18/09)* | Khởi động | `INIT-01` | Khảo sát & Đặc tả | 01/09/2026 | 02/09/2026 | 2 ngày | PM, BA | 8h | 16h | **24h** | [#156](https://github.com/UniSupport-Team/UniSupport/issues/156) |
| | | `INIT-02` | Thiết kế & Tạm ứng | 03/09/2026 | 10/09/2026 | 6 ngày | PM, BA, Senior | 32h | 8h | **40h** | [#156](https://github.com/UniSupport-Team/UniSupport/issues/156) |
| | | `INF-01` | Database & Nền tảng | 11/09/2026 | 18/09/2026 | 6 ngày | Senior, Dev 1 | 48h | 8h | **56h** | [#156](https://github.com/UniSupport-Team/UniSupport/issues/156) |
| **Mốc 1**<br>*(21/09 – 14/10)* | Nền tảng | `M01` | M01: Đăng nhập & xác thực | 21/09/2026 | 25/09/2026 | 5 ngày | Senior, Dev 1, Dev 2 | 40h | 4h | **44h** | [#150](https://github.com/UniSupport-Team/UniSupport/issues/150) |
| | | `M02` | M02: Vai trò & Phân quyền | 28/09/2026 | 02/10/2026 | 5 ngày | Senior, Dev 1, Dev 3 | 40h | 4h | **44h** | [#157](https://github.com/UniSupport-Team/UniSupport/issues/157) |
| | | `M03` | M03: Quản lý tài khoản | 05/10/2026 | 07/10/2026 | 3 ngày | Senior, Dev 3, Dev 2 | 36h | 4h | **40h** | [#158](https://github.com/UniSupport-Team/UniSupport/issues/158) |
| | | `TEST-01` | Test QA/QC – Đợt 1 *(KH trực tiếp dùng thử và nghiệm thu sơ bộ)* | 08/10/2026 | 14/10/2026 | 5 ngày | PM, QA 1, QA 2 | 44h | 20h | **64h** | [#237](https://github.com/UniSupport-Team/UniSupport/issues/237) |
| **Mốc 2**<br>*(12/10 – 13/11)* | Ticket & Phân hệ sinh viên | `M04` | M04: Quản lý danh mục | 12/10/2026 | 14/10/2026 | 3 ngày | Senior, Dev 1, Dev 3 | 36h | 4h | **40h** | [#159](https://github.com/UniSupport-Team/UniSupport/issues/159) |
| | | `M05` | M05: Khởi tạo Ticket | 15/10/2026 | 19/10/2026 | 3 ngày | Senior, Dev 1, Dev 3 | 36h | 4h | **40h** | [#160](https://github.com/UniSupport-Team/UniSupport/issues/160) |
| | | `M06` | M06: Tiếp nhận Ticket | 20/10/2026 | 22/10/2026 | 3 ngày | Senior, Dev 2, Dev 3 | 36h | 4h | **40h** | [#161](https://github.com/UniSupport-Team/UniSupport/issues/161) |
| | | `M07` | M07: Điều phối Ticket | 23/10/2026 | 26/10/2026 | 2 ngày | Senior, Dev 1, Dev 3 | 18h | 4h | **22h** | [#162](https://github.com/UniSupport-Team/UniSupport/issues/162) |
| | | `M08` | M08: Xử lý & Trao đổi | 27/10/2026 | 28/10/2026 | 2 ngày | Senior, Dev 1, Dev 3 | 16h | 4h | **20h** | [#163](https://github.com/UniSupport-Team/UniSupport/issues/163) |
| | | `M09` | M09: Trả kết quả | 29/10/2026 | 30/10/2026 | 2 ngày | Dev 1, Dev 2, Dev 3 | 24h | 4h | **28h** | [#164](https://github.com/UniSupport-Team/UniSupport/issues/164) |
| | | `TEST-02` | Test QA/QC – Đợt 2 *(KH trực tiếp dùng thử; ghi nhận phản hồi)* | 02/11/2026 | 06/11/2026 | 5 ngày | PM, QA 1, QA 2 | 44h | 12h | **56h** | [#238](https://github.com/UniSupport-Team/UniSupport/issues/238) |
| | | `M10` | M10: Theo dõi & Bổ sung | 02/11/2026 | 03/11/2026 | 2 ngày | Dev 1, Dev 2, Dev 3 | 24h | 4h | **28h** | [#165](https://github.com/UniSupport-Team/UniSupport/issues/165) |
| | | `M11` | M11: Kết quả & Đánh giá | 04/11/2026 | 05/11/2026 | 2 ngày | Dev 1, Dev 2, Dev 3 | 12h | 4h | **16h** | [#166](https://github.com/UniSupport-Team/UniSupport/issues/166) |
| | | `TEST-03` | Test QA/QC – Đợt 3 *(KH trực tiếp dùng thử; ghi nhận phản hồi)* | 09/11/2026 | 13/11/2026 | 5 ngày | PM, QA 1, QA 2 | 44h | 12h | **56h** | [#239](https://github.com/UniSupport-Team/UniSupport/issues/239) |
| **Mốc 3**<br>*(16/11 – 04/12)* | Giám sát Dashboard | `M12` | M12: Giám sát tiến độ | 16/11/2026 | 20/11/2026 | 5 ngày | Dev 1, Dev 2, Dev 3 | 40h | 4h | **44h** | [#167](https://github.com/UniSupport-Team/UniSupport/issues/167) |
| | | `M13` | M13: Dashboard & Báo cáo | 23/11/2026 | 27/11/2026 | 5 ngày | Dev 2, Dev 3 | 32h | 4h | **36h** | [#168](https://github.com/UniSupport-Team/UniSupport/issues/168) |
| | | `M14` | M14: Quản lý đa ngôn ngữ | 26/11/2026 | 27/11/2026 | 2 ngày | Dev 1 | 8h | 0h | **8h** | [#211](https://github.com/UniSupport-Team/UniSupport/issues/211) |
| | | `TEST-04` | Test QA/QC – Đợt 4 *(KH trực tiếp dùng thử; ghi nhận phản hồi)* | 30/11/2026 | 04/12/2026 | 5 ngày | PM, QA 1, QA 2 | 44h | 24h | **68h** | [#240](https://github.com/UniSupport-Team/UniSupport/issues/240) |
| **Mốc 4**<br>*(07/12 – 18/12)* | Bàn giao dự án | `UAT` | Nghiệm thu | 07/12/2026 | 11/12/2026 | 5 ngày | PM, QA 1 | 25h | 12h | **37h** | [#169](https://github.com/UniSupport-Team/UniSupport/issues/169) |
| | | `HANDOVER` | Bàn giao chính thức | 14/12/2026 | 18/12/2026 | 5 ngày | PM, QA 2 | 25h | 10h | **35h** | [#170](https://github.com/UniSupport-Team/UniSupport/issues/170) |
| **TỔNG CỘNG** | **Toàn dự án** | **23 hạng mục** | **Toàn bộ phạm vi UniSupport** | **01/09/2026** | **18/12/2026** | **16 tuần** | **Đủ 8 vai trò** | **712h** | **174h** | **886h** | 21 issue / 23 WBS |

### Bảng tổng hợp phân bổ nhân sự theo từng Milestone (Sheet `Resources`)

| Nhân sự | `MS-00` | `MS-01` | `MS-02` | `MS-03` | `MS-04` | Tổng (h) | Baseline (h) | Chênh lệch |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PM** | 16 | 4 | 8 | 4 | 40 | **72** | 72 | 0 |
| **BA** | 32 | 32 | 56 | 32 | 22 | **174** | 174 | 0 |
| **Senior** | 48 | 48 | 42 | 0 | 0 | **138** | 138 | 0 |
| **Dev 1** | 24 | 22 | 58 | 16 | 0 | **120** | 120 | 0 |
| **Dev 2** | 0 | 30 | 32 | 46 | 0 | **108** | 108 | 0 |
| **Dev 3** | 0 | 16 | 70 | 18 | 0 | **104** | 104 | 0 |
| **QA 1** | 0 | 20 | 40 | 20 | 5 | **85** | 85 | 0 |
| **QA 2** | 0 | 20 | 40 | 20 | 5 | **85** | 85 | 0 |
| **TỔNG** | **120** | **192** | **346** | **156** | **72** | **886** | **886** | **0** |

> **Ghi chú đối chiếu minh bạch với `Master Schedule.xlsx` (9 sheet chính thức: `Final`, `WBS`, `Resources`, `Milestones`, `BÁO GIÁ MODULES`, `Change Log`, `Chi tiết`, `Lịch bug-fix`, `Tải nhân sự theo tuần`):**
> Workbook chính thức: [Master Schedule.xlsx](Master%20Schedule.xlsx).
>
> 1. **Về cột "Phụ trách (Gantt)" vs. "Giờ công thực tế theo vai trò":**
>    * Cột **"Phụ trách (Gantt)"** giữ nguyên danh sách nhân sự hiển thị tại cột `D` của sheet `Final`; tên `M10` thống nhất là `M10: Theo dõi & Bổ sung`.
>    * **Vai trò BA (`174h`):** BA tham gia xuyên suốt dự án nên giờ BA được tách riêng ở cột `Giờ BA (h)` và cộng vào `Tổng Effort (h)`, không lặp lại tên BA tại cột `D` trên các dòng phát triển module/test của sheet `Final`.
>    * **Nhân sự hỗ trợ review/tích hợp chéo:** Giờ review và tích hợp được tính trong giờ công module của Dev 1 (`M01`, `M11`), Dev 3 (`M02`) và Senior (`M08`), mỗi vai trò 4h tại module tương ứng. Giờ công `M12` (`40h` WBS) được phân bổ giữa Dev 1 (`8h`), Dev 2 (`26h`) và Dev 3 (`6h`) theo sheet `WBS`.
> 2. **Về cách quy đổi giữa Bảng tiến độ (`712h` WBS + `174h` BA = `886h`) và Bảng báo giá (`BÁO GIÁ MODULES` – `886h`):**
>    * Trong **Bảng tiến độ (Mục II)**, `712h WBS` gồm `398h` giờ kỹ thuật trực tiếp của 14 module (`M01`–`M14`) và `314h` giờ WBS công việc chung (không gồm BA: khảo sát, thiết kế, hạ tầng, 4 đợt test QA/QC, nghiệm thu, bàn giao); cộng `174h BA` (`52h` BA trực tiếp trong module + `122h` BA công việc chung) = **`886h`**. Như vậy tổng giờ trực tiếp 14 module là `398h + 52h = 450h` và tổng giờ công việc chung là `314h + 122h = 436h` (`450h + 436h = 886h`).
>    * Trong sheet **`BÁO GIÁ MODULES`**, toàn bộ `436h` công việc chung (cả WBS và BA) đã được phân bổ trực tiếp vào từng hạng mục `Q-01` đến `Q-13` theo tỷ trọng WBS/BA trực tiếp (314 × WBS trực tiếp / 398; 122 × BA trực tiếp / 52) tại [Bao-gia-cho-khach.md](Bao-gia-cho-khach.md) nhưng vẫn giữ nguyên 2 cột cộng dồn sao cho tổng cột `Giờ WBS (h)` = **`712h`** (`398h` module + `314h` WBS công việc chung phân bổ) và tổng cột `Giờ BA (h)` = **`174h`** (`52h` BA module + `122h` BA công việc chung phân bổ), tổng cộng = **`886h`**. Riêng Q-13, M13 có 36h trực tiếp và 69,50h thương mại; M14 có 8h trực tiếp và 15,44h thương mại. Phần chênh lệch 40,94h là công việc chung, không phải giờ triển khai bổ sung. Công thức chi tiết tại [Báo giá](Bao-gia-cho-khach.md). Hai cách trình bày đều cho cùng một tổng nguồn lực **`886h`** và tổng giá trị **`300.000.000 VNĐ`** (đơn giá bình quân `338.600,4515 VNĐ/h`, làm tròn hiển thị `338.600đ`, hạng mục `Q-13` hấp thụ sai số làm tròn).
> 3. **Cấu trúc 9 sheet trong Workbook:** `Final` (biểu đồ Gantt 16 tuần theo WBS), `WBS` (bảng phân rã chi tiết giờ công 8 vai trò và ngày thực hiện), `Resources` (tổng hợp giờ công từng nhân sự theo milestone gốc của module từ WBS), `Milestones` (tổng hợp effort từng mốc và điều kiện hoàn thành), `BÁO GIÁ MODULES` (quy đổi chi phí 13 hạng mục `Q-01`–`Q-13`), `Change Log` (lịch sử phiên bản baseline), `Chi tiết` (đối chiếu chức năng `FR-M01`–`FR-M14` với PRD và luồng nghiệp vụ), `Lịch bug-fix` (kế hoạch sửa lỗi) và `Tải nhân sự theo tuần` (kiểm soát tải nguồn lực theo tuần). Bảng tổng hợp chi phí 8 vai trò xem tại [Ngan-sach-nhan-su.md](Ngan-sach-nhan-su.md).

### Phân tích chuỗi quan hệ phụ thuộc kỹ thuật & luồng nghiệp vụ (Work Dependency Matrix)

Để đảm bảo dự án vận hành mượt mà và không bị nghẽn luồng phát triển, kế hoạch triển khai được thiết lập dựa trên các nguyên tắc phụ thuộc chặt chẽ (đối chiếu sheet `Chi tiết`):

1. **Tầng nền tảng xác thực & kiểm soát truy cập (Identity & Access Layer):** `M01` (Đăng nhập & xác thực) và `M02` (Vai trò & phân quyền) đóng vai trò là hạ tầng bảo mật bắt buộc. Toàn bộ các module phía sau đều cần định danh người dùng, chuyển hướng theo vai trò (`FR-M01-04`) và kiểm tra quyền hạn RBAC (`FR-M02-02`) nên `M01` và `M02` phải được hoàn thiện làm tiền đề tiên quyết.
2. **Chuỗi vòng đời xử lý Ticket (Ticket Lifecycle Chain):**
   * `M05` (Khởi tạo Ticket – `SV-01`) là nguồn cung cấp dữ liệu đầu vào. `M06` (Tiếp nhận Ticket – `NV-01`) và `M07` (Điều phối Ticket – `AD-02`, `QL-02`) chỉ có thể thực hiện khi đã có ticket hợp lệ được tạo hoặc phát sinh luồng ngoại lệ (mục "Khác" hoặc sai phòng ban).
   * `M08` (Xử lý & Trao đổi – `NV-02`, `NV-03`, `NV-04`) và `M09` (Trả kết quả – `NV-05`, `SV-04`) là các bước tiếp nối bắt buộc phải diễn ra tuần tự sau khi ticket đã được tiếp nhận và phân công.
   * `M10` (Theo dõi & Bổ sung – `SV-02`, `SV-03`) kết nối xuyên suốt quá trình sinh viên tra cứu trạng thái và nộp bổ sung hồ sơ (đếm ngược 3 ngày làm việc); `M11` (Kết quả & Đánh giá – `SV-05`) chỉ khả dụng sau khi sinh viên đã nhận được kết quả xử lý từ `M09`.
3. **Tầng tổng hợp và giám sát (Analytics Layer):** `M12` (Giám sát tiến độ & kiểm soát SLA – `QL-03`) và `M13` (Dashboard & Báo cáo – `QL-01`, `QL-04`) phụ thuộc vào dữ liệu vận hành từ tất cả các module nghiệp vụ (`M04`–`M11`) để tính toán chỉ số KPI, cảnh báo quá hạn và trực quan hóa báo cáo điều hành.

| Module / Hạng mục công việc | Tiền đề bắt buộc (Predecessors) | Bản chất phụ thuộc & Tác động luồng triển khai |
| :--- | :--- | :--- |
| **M01: Đăng nhập & xác thực** | Hạ tầng Staging & Database (`INF-01`) | Thiết lập môi trường và cấu trúc dữ liệu người dùng để cấp phát phiên làm việc an toàn (`FR-M01-01`), khóa tài khoản 15 phút khi nhập sai mật khẩu 5 lần liên tiếp (`FR-M01-02`), lấy lại mật khẩu qua Email cho Admin (`FR-M01-03`), điều hướng theo quyền (`FR-M01-04`) và chặn truy cập trái phép (`FR-M01-05`). |
| **M02: Vai trò & Phân quyền** | `M01` (Đăng nhập & xác thực) | Người dùng bắt buộc phải được xác thực danh tính trước khi hệ thống áp dụng 4 vai trò (`FR-M02-01`) và ma trận phân quyền chức năng chi tiết (`FR-M02-02`). |
| **M03: Quản lý tài khoản** | `M01`, `M02` | Dựa trên cơ chế phân quyền (`AD-01`) để Admin xem/tìm kiếm/lọc (`FR-M03-01`), tạo mới (`FR-M03-02`), cập nhật/khóa/mở khóa (`FR-M03-03`) và import tài khoản hàng loạt bằng file Excel (`FR-M03-04`). |
| **M04: Quản lý danh mục** | `M02`, `M03` | Cần quyền Quản trị viên (`FR-M04-01`) quản lý danh mục chung toàn trường và Trưởng phòng (`FR-M04-02`) quản lý danh mục riêng phòng ban trước khi tiếp nhận ticket. |
| **M05: Khởi tạo Ticket** | `M01`, `M02`, `M04` | Sinh viên đăng nhập (`SV-01`), chọn phòng ban/danh mục hoặc "Khác" (`FR-M05-01`), nhập thông tin, đính kèm file gửi Ticket (`FR-M05-02`) và chỉnh sửa Tiêu đề, Nội dung, tệp đính kèm khi đơn chưa được tiếp nhận (`FR-M05-03`). |
| **M06: Tiếp nhận Ticket** | `M05` (Khởi tạo Ticket) | Luồng tiếp nhận của nhân viên (`NV-01`) chỉ kích hoạt khi có đơn mới của phòng ban (`FR-M06-01`), kèm cơ chế chặn hai người nhận cùng một đơn (`FR-M06-02`). |
| **M07: Điều phối Ticket** | `M05`, `M06` | Admin (`AD-02`) phân loại đơn mục "Khác" ở trạng thái `New` (`FR-M07-01`, chỉ cần `M05`) hoặc điều chuyển đơn bị báo sai phòng ban (`FR-M07-02`), và Trưởng phòng (`QL-02`) phân công người xử lý nội bộ (`FR-M07-03`, cần `M06`). `M07` được triển khai trước (`23–26/10`) để dựng sẵn khung API/UI điều phối và hàng chờ Admin; khi `M08` hoàn tất chức năng báo sai phòng ban (`FR-M08-04`, `27–28/10`), sự kiện chuyển trả sẽ nối trực tiếp vào hàng chờ `FR-M07-02` và được nghiệm thu tích hợp tại Đợt test 2. |
| **M08: Xử lý & Trao đổi** | `M06`, `M07` | Nhân viên cập nhật tiến độ/ghi chú/lịch sử (`FR-M08-01`), xem lại lịch sử đơn đã xử lý (`FR-M08-02`), yêu cầu sinh viên bổ sung hồ sơ với đếm ngược 3 ngày làm việc (`FR-M08-03`) hoặc báo cáo trả lại đơn do sai phòng ban (`FR-M08-04`, kích hoạt đầu vào cho `FR-M07-02`). Nếu `M08` trễ tiến độ, việc nghiệm thu đầu-cuối luồng báo sai phòng ban (`FR-M08-04` → `FR-M07-02`) tại Đợt test 2 sẽ bị lùi tương ứng trong phạm vi `MS-02`. |
| **M09: Trả kết quả** | `M08` (Xử lý & Trao đổi) | Nhân viên nhập kết quả giải quyết, đính kèm tệp trả lời (`FR-M09-01`), hoàn thành đơn và tự động gửi thông báo kết quả cho sinh viên (`FR-M09-02`). |
| **M10: Theo dõi & Bổ sung** | `M05`, `M06`, `M08`, `M09` | Sinh viên tra cứu trạng thái, tìm kiếm đơn đã gửi (`FR-M10-01`) và tải lên hồ sơ bổ sung theo yêu cầu (`FR-M10-02`). Do `M10` thực hiện ngày `02–03/11` (song song 2 ngày đầu của Đợt test 2), luồng khép kín sinh viên nộp bổ sung hồ sơ (`FR-M08-03` ↔ `FR-M10-02`) sẽ được kiểm thử tích hợp trọn vẹn tại **Test QA/QC – Đợt 3 (`09/11 – 13/11`)**. |
| **M11: Kết quả & Đánh giá** | `M09` (Trả kết quả) | Sinh viên xem kết quả/tải tệp trả lời (`FR-M11-01`), đánh giá độ hài lòng 1–5 sao, nhận xét và đóng đơn (`FR-M11-02`), hoặc hệ thống tự động đóng sau 3 ngày làm việc không đánh giá (`FR-M11-03`). |
| **M12, M13, M14: Giám sát, Dashboard & Đa ngôn ngữ** | Toàn bộ Module nghiệp vụ (`M04`–`M11`) | Theo dõi khối lượng/SLA/cảnh báo đơn quá hạn & tra cứu toàn trường (`M12`: `FR-M12-01` đến `FR-M12-04`), biểu đồ thống kê & xuất báo cáo Excel/PDF (`M13`: `FR-M13-01` đến `FR-M13-04`) và chuyển đổi ngôn ngữ Việt/Anh (`M14`: `FR-M14-01`). |

## III. MÔ TẢ CHI TIẾT NỘI DUNG TỪNG MỐC

### 1. Mốc 0: Khởi động (`01/09/2026` – `18/09/2026`)
* **Mục tiêu:** Hoàn thiện khảo sát đặc tả yêu cầu, thiết kế kiến trúc hệ thống, xây dựng cấu trúc cơ sở dữ liệu nền tảng và bàn giao bản mẫu giao diện tương tác (Interactive Prototype) cho 4 vai trò để khách hàng trực tiếp trải nghiệm, duyệt luồng màn hình và khóa baseline thiết kế *(Module `M01` bắt đầu phát triển thật từ Mốc 1)*.
* **Các công việc chính:**
  * **Khảo sát & Đặc tả (`INIT-01`: `01/09` – `02/09`):** PM và BA thực hiện làm rõ phạm vi, tài liệu hóa luồng nghiệp vụ (`PM 8h, BA 16h = 24h`).
  * **Thiết kế & Tạm ứng (`INIT-02`: `03/09` – `10/09`):** PM, BA và Senior thiết kế giao diện Interactive Prototype, luồng dữ liệu kiến trúc hệ thống và bàn giao bản mẫu UI Demo cho khách hàng trực tiếp trải nghiệm, bấm thử các màn hình chức năng của cả 4 vai trò (`Student`, `Staff`, `Manager`, `Admin`), minh họa chuyển đổi ngôn ngữ Việt/Anh trong bản mẫu (M14 đã được bổ sung theo CR-01 v1.2.0; không phải nghiệm thu chức năng M14), làm cơ sở duyệt luồng màn hình và khóa phạm vi thiết kế *(khách hàng phản hồi tối đa trong **03 ngày làm việc** sau khi chốt cuối `MS-00` ngày `18/09/2026`; nếu chưa có xác nhận bằng văn bản/email, PM báo cáo và chưa khóa phạm vi)* (`PM 8h, Senior 24h, BA 8h = 40h`).
  * **Database & Nền tảng (`INF-01`: `11/09` – `18/09`):** Senior và Dev 1 dựng cấu trúc database, thiết lập môi trường framework hạ tầng Staging (`INF-01`) với sự đồng hành của BA (`Senior 24h, Dev 1 24h, BA 8h = 56h`).

**Quy tắc chuyển MS-00 → MS-01:** Ngày 18/09 là mốc bàn giao demo và hoàn tất công việc nội bộ MS-00; thời hạn phản hồi là 23/09/2026 (03 ngày làm việc, 21–23/09). Nếu chưa có xác nhận bằng văn bản/email, trạng thái MS-00 là chờ xác nhận, chưa khóa phạm vi. Từ 21/09, PM chỉ cho phép chuẩn bị kỹ thuật không phụ thuộc phạm vi đang chờ duyệt (môi trường, khung dự án, kiểm tra hạ tầng); chỉ triển khai chức năng phụ thuộc yêu cầu sau khi xác nhận. Nếu ảnh hưởng kế hoạch M01 hoặc hết hạn phản hồi, PM báo cáo sai lệch và trình phương án xử lý; không tự đổi baseline hoặc coi im lặng là đồng ý.

### 2. Mốc 1: Nền tảng (`21/09/2026` – `14/10/2026`)
* **Mục tiêu:** Xây dựng khung bảo mật, định danh người dùng, cơ chế phân quyền cốt lõi và quản trị tài khoản.
* **Các công việc chính:**
  * **M01: Đăng nhập & xác thực (`21/09` – `25/09`):** Senior, Dev 1 và Dev 2 lập trình cơ chế Auth/Token/Session cùng BA làm rõ nghiệp vụ (`Senior 18h, Dev 1 4h, Dev 2 18h, BA 4h = 44h`).
    - **Nếu khách xác nhận vào 23/09:** Trong thời gian chờ, Senior và Dev chỉ kiểm tra staging, cấu hình khung Auth/Session và chuẩn bị dữ liệu kiểm thử giả lập ở phần độc lập với yêu cầu đang chờ duyệt. BA tổng hợp phản hồi và ghi các điểm cần xác nhận. Sau khi nhận văn bản/email xác nhận, nhóm mới hoàn thiện các chức năng phụ thuộc phạm vi như màn hình đăng nhập theo vai trò, điều hướng và luồng khôi phục mật khẩu.
    - **Kiểm tra khả năng giữ hạn 25/09:** Khi nhận xác nhận, PM cùng Senior đối chiếu phần việc còn lại với số giờ còn khả dụng theo từng người, giữ riêng thời gian tự kiểm thử và theo dõi phụ thuộc tới M02 và TEST-01. Nếu không đủ tải hoặc chưa nhận xác nhận khi hết ngày 23/09, PM ghi sai lệch và trình phương án điều phối hoặc điều chỉnh lịch qua quy trình quản trị thay đổi. Mốc và 44h M01 hiện tại là baseline để đối chiếu.
  * **M02: Vai trò & Phân quyền (`28/09` – `02/10`):** Senior, Dev 1 và Dev 3 cấu hình ma trận quyền theo vai trò cùng BA (`Senior 18h, Dev 1 18h, Dev 3 4h, BA 4h = 44h`).
  * **M03: Quản lý tài khoản (`05/10` – `07/10`):** Senior, Dev 2, Dev 3 tạo các chức năng quản lý người dùng/phân hệ và import Excel cùng BA (`Senior 12h, Dev 2 12h, Dev 3 12h, BA 4h = 40h`).
  * **Test QA/QC – Đợt 1 (`TEST-01`: `08/10` – `14/10`):** PM, QA 1, QA 2 và BA kiểm thử chức năng và tổ chức khách hàng trực tiếp dùng thử, ghi nhận nghiệm thu sơ bộ giai đoạn nền tảng (`PM 4h, QA 1 20h, QA 2 20h, BA 20h = 64h`).

### 3. Mốc 2: Ticket & Phân hệ sinh viên (`12/10/2026` – `13/11/2026`)
* **Mục tiêu:** Đây là giai đoạn trọng tâm của hệ thống, triển khai toàn bộ quy trình vòng đời của Ticket hỗ trợ *(Bắt đầu từ `12/10` với `M04`, overlap có chủ đích 3 ngày từ `12/10 – 14/10` với đợt test của Mốc 1 để tối ưu thời gian chờ)*.
* **Các công việc chính:**
  * **M04: Quản lý danh mục (`12/10` – `14/10`):** Senior, Dev 1, Dev 3 cùng BA khởi tạo danh mục phòng ban, loại yêu cầu hỗ trợ (`Senior 12h, Dev 1 12h, Dev 3 12h, BA 4h = 40h`).
  * **M05: Khởi tạo Ticket (`15/10` – `19/10`):** Senior, Dev 1, Dev 3 cùng BA xây dựng giao diện và API gửi yêu cầu hỗ trợ (`Senior 12h, Dev 1 12h, Dev 3 12h, BA 4h = 40h`).
  * **M06: Tiếp nhận Ticket (`20/10` – `22/10`):** Senior, Dev 2, Dev 3 cùng BA xây dựng cơ chế ghi nhận và phân loại ticket đến bộ phận chuyên môn (`Senior 12h, Dev 2 12h, Dev 3 12h, BA 4h = 40h`).
  * **M07: Điều phối Ticket (`23/10` – `26/10`):** Senior, Dev 1, Dev 3 cùng BA phát triển chức năng phân loại đơn mục "Khác", chuyển đơn sai phòng ban và gán việc (`Senior 2h, Dev 1 8h, Dev 3 8h, BA 4h = 22h`).
  * **M08: Xử lý & Trao đổi (`27/10` – `28/10`):** Senior, Dev 1, Dev 3 cùng BA thực hiện cập nhật tiến độ, yêu cầu bổ sung thông tin (đếm ngược 3 ngày làm việc) và chuyển lại đơn sai phòng ban (`Senior 4h, Dev 1 6h, Dev 3 6h, BA 4h = 20h`).
  * **M09: Trả kết quả (`29/10` – `30/10`):** Dev 1, Dev 2, Dev 3 cùng BA xây dựng luồng phản hồi giải pháp/kết quả xử lý đến sinh viên (`Dev 1 8h, Dev 2 8h, Dev 3 8h, BA 4h = 28h`).
  * **Test QA/QC – Đợt 2 (`TEST-02`: `02/11` – `06/11`):** PM, QA 1, QA 2 và BA kiểm thử toàn bộ luồng tạo, tiếp nhận, điều phối (`M04`–`M07`), xử lý và trả kết quả (`M08`–`M09`), bao gồm kiểm thử trọn vẹn luồng nhân viên báo sai phòng ban và Admin điều chuyển lại (`FR-M08-04` → `FR-M07-02`), đồng thời tổ chức khách hàng trực tiếp dùng thử và ghi nhận phản hồi (`PM 4h, QA 1 20h, QA 2 20h, BA 12h = 56h`).
  * **M10: Theo dõi & Bổ sung (`02/11` – `03/11`):** Dev 1, Dev 2, Dev 3 cùng BA xây dựng màn hình tra cứu trạng thái, tiến độ và nộp bổ sung hồ sơ (`Dev 1 8h, Dev 2 8h, Dev 3 8h, BA 4h = 28h`).
  * **M11: Kết quả & Đánh giá (`04/11` – `05/11`):** Dev 1, Dev 2, Dev 3 cùng BA xây dựng chức năng xem kết quả, đánh giá chất lượng phục vụ và đóng ticket (`Dev 1 4h, Dev 2 4h, Dev 3 4h, BA 4h = 16h`).
  * **Test QA/QC – Đợt 3 (`TEST-03`: `09/11` – `13/11`):** PM, QA 1, QA 2 và BA kiểm thử tích hợp trọn vẹn luồng yêu cầu & sinh viên nộp bổ sung hồ sơ (`FR-M08-03` ↔ `FR-M10-02`), luồng xem kết quả, đánh giá CSAT/tự động đóng đơn (`M11`), hồi quy toàn bộ phân hệ `MS-02` và tổ chức khách hàng trực tiếp dùng thử, ghi nhận phản hồi (`PM 4h, QA 1 20h, QA 2 20h, BA 12h = 56h`).

### 4. Mốc 3: Giám sát Dashboard (`16/11/2026` – `04/12/2026`)
* **Mục tiêu:** Xây dựng hệ thống đo lường, phân tích hiệu suất, báo cáo dữ liệu quản trị và hỗ trợ đa ngôn ngữ.
* **Các công việc chính:**
  * **M12: Giám sát tiến độ (`16/11` – `20/11`):** Dev 1, Dev 2, Dev 3 cùng BA xây dựng màn hình tracking SLA, cảnh báo ticket quá hạn và tra cứu (`Dev 1 8h, Dev 2 26h, Dev 3 6h, BA 4h = 44h`).
  * **M13: Dashboard & Báo cáo (`23/11` – `27/11`):** Dev 2 và Dev 3 cùng BA xây dựng dashboard thống kê và xuất báo cáo (`Dev 2 20h, Dev 3 12h, BA 4h = 36h`).
  * **M14: Quản lý đa ngôn ngữ (`26/11` – `27/11`):** Dev 1 thực hiện chuyển đổi ngôn ngữ (`Dev 1 8h` gồm 6h phát triển (3h/ngày 26–27/11), 1h dự phòng TEST-04 tuần 30/11 và 1h dự phòng bàn giao tuần 14/12, 1 FR / 2 AC, triển khai song song `M13` và kết thúc cùng ngày `27/11` để chừa trọn 5 ngày của tuần kế tiếp cho `TEST-04` QA/QC, khách hàng dùng thử và dev sửa lỗi). Xem [PRD M14](../03-modules/M14-quan-ly-da-ngon-ngu/prd.md). `M13` (`36h` trực tiếp) và `M14` (`8h` trực tiếp) dùng chung hạng mục báo giá `Q-13` (`84,94h` sau khi cộng `40,94h` công việc chung phân bổ, tương đương `28.761.538 VNĐ`).
  * **Cơ sở ước lượng M14 (8h trực tiếp, giả định kế hoạch):** 6h phát triển gồm 2h cấu hình cơ chế i18n và bộ chọn VI/EN, 3h tích hợp tài nguyên bản dịch dùng chung vào giao diện, biểu mẫu và thông báo, 1h kiểm tra chuyển ngôn ngữ, bảo toàn phiên và dữ liệu người dùng. 1h hỗ trợ sửa lỗi TEST-04 và 1h hỗ trợ bàn giao. Ước lượng chỉ khả thi nếu nền tảng đã chuẩn hóa chuỗi hiển thị thành tài nguyên tập trung, có sẵn bản dịch được BA rà soát và các module tái sử dụng thành phần giao diện; không giả định dịch thủ công toàn bộ màn hình trong 8h. QA/BA kiểm chứng trong effort TEST-04 hiện có, không cộng trùng. Nếu giả định không đạt, PM đánh giá lại effort và trình CR trước khi thay đổi baseline. Đây là cơ sở ước lượng mô phỏng, không phải kết quả triển khai.
  * **Test QA/QC – Đợt 4 (`TEST-04`: `30/11` – `04/12`):** PM, QA 1, QA 2 và BA kiểm thử tính chính xác của số liệu, báo cáo, chuyển đổi đa ngôn ngữ Việt/Anh, độ ổn định hệ thống và tổ chức khách hàng trực tiếp dùng thử, ghi nhận phản hồi (`PM 4h, QA 1 20h, QA 2 20h, BA 24h = 68h`).

### 5. Mốc 4: Bàn giao dự án (`07/12/2026` – `18/12/2026`)
* **Mục tiêu:** Nghiệm thu toàn diện và chuyển giao chính thức hệ thống vào vận hành.
* **Các công việc chính:**
  * **Nghiệm thu (`UAT`: `07/12` – `11/12`):** PM phối hợp cùng QA 1, BA và khách hàng rà soát tài liệu, thực hiện kiểm thử nghiệm thu toàn trình (UAT) (`PM 20h, QA 1 5h, BA 12h = 37h`).
  * **Bàn giao chính thức (`HANDOVER`: `14/12` – `18/12`):** PM, QA 2 và BA thực hiện bàn giao môi trường Production, bàn giao mã nguồn, tài liệu hướng dẫn và ký biên bản đóng dự án (`PM 20h, QA 2 5h, BA 10h = 35h`).

## IV. LÝ DO CHIA MILESTONE, PHỤ THUỘC, NỖ LỰC KIỂM THỬ & DỰ PHÒNG

### Quy tắc kiểm thử và đóng mốc

* **`MS-01` – `MS-03`:** QA/QC kiểm thử bắt buộc theo kế hoạch; PM tổ chức khách hàng trực tiếp dùng thử theo kế hoạch, gửi lịch và kịch bản cho khách hàng, BA ghi nhận phản hồi, kết quả và xác nhận sơ bộ (`MS-01`) hoặc xác nhận phản hồi từng giai đoạn (`MS-02`–`MS-03`). Nếu khách hàng vắng mặt, PM lập biên bản, ghi trạng thái chờ xác nhận và thống nhất lịch hẹn lại; chỉ xác nhận hoàn thành nội bộ dựa trên báo cáo QA/QC, AC, DoD và không còn `P0`/`P1` mở. Không coi kết quả nội bộ là nghiệm thu khách hàng; buổi dùng thử chưa thực hiện phải được hẹn lại. Phản hồi ngoài phạm vi đã khóa được xử lý theo CR; PM báo cáo nếu lịch hẹn lại ảnh hưởng milestone.
* **Khách hàng vắng mặt tại MS-02:** PM phối hợp BA gửi bộ dùng thử từ xa theo [Điều chỉnh Proposal – mục 3.2.3](Dieu-chinh-proposal.md), ưu tiên nhận phản hồi trước 16/11/2026. Nếu chưa nhận được, PM tiếp tục theo dõi và hẹn lại theo quy định hiện hành.
* **`MS-04`:** UAT và quyết định nghiệm thu chính thức của khách hàng theo [Proposal.md — Mục 8.2](Proposal.md#82-nghiệm-thu) là bắt buộc (không nghiệm thu nếu còn bất kỳ lỗi `P0`/`P1` đang mở, kể cả khi đã có workaround); nếu chưa có xác nhận thì chưa đóng nghiệm thu chính thức và PM báo cáo theo quy trình quản trị.
* Theo dõi hai trạng thái độc lập cho mỗi mốc: **hoàn thành nội bộ** (theo DoD và bằng chứng QA/QC) và **xác nhận khách hàng** (Chờ xác nhận / Đã xác nhận, theo biên bản hoặc email). MS-01–MS-03 không tự coi xác nhận nội bộ là nghiệm thu; PM theo dõi phản hồi và xử lý ảnh hưởng tiến độ, không thêm cổng chuyển mốc ngoài baseline. MS-00 giữ cổng khóa phạm vi; MS-04 giữ cổng nghiệm thu chính thức.
* Đây là quy tắc kế hoạch, không xác nhận kết quả thực tế. Không thay đổi lịch, effort hoặc chi phí.

### 1. Nguyên tắc chia Milestone, Sản phẩm khách hàng dùng thử và Phụ thuộc giữa các mốc (Sheet `Milestones`)

Dự án được tổ chức theo 5 cột mốc tuần tự (`MS-00` → `MS-04`, căn cứ theo baseline tại [Dieu-chinh-proposal.md](Dieu-chinh-proposal.md)):

| Mã Mốc | Giai đoạn | Thời gian | Giờ WBS | Giờ BA | Tổng Effort | Phụ thuộc | Điều kiện hoàn thành & Cách khách hàng tự kiểm tra (Nghiệm thu) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`MS-00`** | Khởi động | Tuần 1–3<br>*(01/09 – 18/09)* | 88h | 32h | **120h** | — | **Hoàn thành nội bộ:** Demo UI tương tác 4 vai trò và hồ sơ khởi động; không xử lý nghiệp vụ thật. **Xác nhận khách hàng:** Duyệt demo và khóa phạm vi bằng văn bản/email (phản hồi tối đa **03 ngày làm việc** sau `18/09/2026`); chưa xác nhận thì chưa khóa phạm vi, áp dụng quy tắc chuyển MS-00 → MS-01.<br>**Đầu ra & Nghiệm thu:** Bàn giao hồ sơ khảo sát & đặc tả yêu cầu, thiết kế kiến trúc/CSDL, hạ tầng Staging (`INF-01`) và **bản demo UI tương tác chạy được trên trình duyệt**. Khách hàng tự mở demo, chọn một trong 4 vai trò (`Student`, `Staff`, `Manager`, `Admin`), bấm các nút điều hướng/đăng nhập mô phỏng/tạo Ticket mô phỏng/xem chi tiết/quay lại và minh họa chuyển ngôn ngữ Việt–Anh (không phải nghiệm thu M14); màn hình hiển thị phản hồi bằng **dữ liệu giả lập**. **Không kết nối API/CSDL, không xác thực hay xử lý Ticket thật, không lưu dữ liệu sau khi tải lại trang**. Nghiệm thu `MS-00` bằng checklist thao tác và biên bản phản hồi, **không coi đây là nghiệm thu chức năng `M01`–`M14`**. *(M01 bắt đầu theo kế hoạch MS-01, tuân thủ quy tắc chuyển mốc tại Mục III, Mốc 0.)* |
| **`MS-01`** | Nền tảng | Tuần 4–6<br>*(21/09 – 14/10)* | 160h | 32h | **192h** | `MS-00` | **Hoàn thành nội bộ:** `M01`–`M03`; `TEST-01`; đạt AC, DoD, báo cáo QA/QC và không còn P0/P1 mở. **Xác nhận khách hàng:** Dùng thử, nghiệm thu sơ bộ; nếu vắng mặt thì ghi Chờ xác nhận, hẹn lại theo quy tắc đóng mốc. Áp dụng quy tắc chuyển MS-00 → MS-01 tại Mục III, Mốc 0.<br>**Kịch bản khách hàng dùng thử (`08/10 – 14/10`):** Khách hàng dùng thử giai đoạn nền tảng: đăng nhập 4 tài khoản vai trò (`Student`, `Staff`, `Manager`, `Admin`), thử nghiệm bắt buộc đổi mật khẩu sau khi Admin đặt lại mật khẩu, khóa tài khoản khi nhập sai 5 lần, bật/tắt quyền động và import danh sách tài khoản bằng file Excel. |
| **`MS-02`** | Ticket và phân hệ sinh viên | Tuần 7–11<br>*(12/10 – 13/11)* | 290h | 56h | **346h** | `MS-01` | **Hoàn thành nội bộ:** `M04`–`M11`; `TEST-02`/`TEST-03`; đạt AC, DoD, báo cáo QA/QC và không còn P0/P1 mở. **Xác nhận khách hàng:** Dùng thử, xác nhận phản hồi; nếu vắng mặt thì ghi Chờ xác nhận, hẹn lại theo quy tắc đóng mốc. Khởi động từ `12/10` với `M04`, gối đầu (overlap) có chủ đích 3 ngày (`12/10 – 14/10`) với giai đoạn test `MS-01` để tối ưu thời gian chờ.<br>**Kịch bản khách hàng dùng thử:** Khách hàng thực hiện luồng khép kín: Cấu hình danh mục (`M04`) → Sinh viên tạo đơn, sửa đơn trước khi tiếp nhận & đính kèm file (`M05`) → Nhân viên tiếp nhận chống trùng lặp (`M06`) / Admin & Trưởng phòng điều phối đơn mục "Khác" hoặc sai phòng ban (`M07`) → Nhân viên xử lý, yêu cầu bổ sung (đếm ngược 3 ngày làm việc) (`M08`) và trả kết quả (`M09`) → Sinh viên theo dõi, nộp bổ sung (`M10`) và đánh giá CSAT 1–5 sao hoặc tự động đóng sau 3 ngày làm việc (`M11`). |
| **`MS-03`** | Giám sát Dashboard | Tuần 12–14<br>*(16/11 – 04/12)* | 124h | 32h | **156h** | `MS-02` | **Hoàn thành nội bộ:** `M12`–`M14`; `TEST-04`; đạt AC, DoD, báo cáo QA/QC và không còn P0/P1 mở. **Xác nhận khách hàng:** Dùng thử, xác nhận phản hồi; nếu vắng mặt thì ghi Chờ xác nhận, hẹn lại theo quy tắc đóng mốc.<br>**Kịch bản khách hàng dùng thử:** Khách hàng dùng tài khoản Admin và Trưởng phòng để xem Dashboard (tự làm mới mỗi 60 giây hoặc khi tải lại trang), kiểm tra cảnh báo SLA, chuyển đổi ngôn ngữ Việt/Anh (`M14`) và xuất báo cáo Excel/PDF theo phạm vi phân quyền. Admin tra cứu Ticket toàn trường; Trưởng phòng chỉ xem dữ liệu phòng ban mình. |
| **`MS-04`** | Bàn giao | Tuần 15–16<br>*(07/12 – 18/12)* | 50h | 22h | **72h** | `MS-03` | **Hoàn thành nội bộ:** Chuẩn bị hồ sơ bàn giao, kiểm thử và không còn `P0`/`P1` mở. **Xác nhận khách hàng:** UAT và nghiệm thu chính thức bắt buộc; chưa xác nhận thì chưa đóng nghiệm thu.<br>**Cách khách hàng tự dùng thử:** Khách hàng thực hiện kiểm thử nghiệm thu người dùng (UAT) toàn trình trên bản phát hành hoàn chỉnh (Release Candidate / Production) tích hợp toàn bộ 14 phân hệ (`M01`–`M14`) kèm dữ liệu mẫu nghiệm thu và bộ tài liệu hướng dẫn theo tiêu chuẩn tại [Proposal.md — Mục 8.2](Proposal.md#82-nghiệm-thu), sau đó ký biên bản bàn giao chính thức. |

### 2. Phân bổ giờ công Kiểm thử (Test / Regression), Tích hợp và Sửa lỗi

* **Kiểm thử theo từng mốc:** Thay vì dồn toàn bộ kiểm thử về cuối dự án, kế hoạch bố trí **04 đợt Test QA/QC độc lập** ngay trong từng mốc phát triển: Đợt 1 tại `MS-01` (`44h WBS + 20h BA = 64h`), Đợt 2 và Đợt 3 tại `MS-02` (`56h + 56h = 112h`), Đợt 4 tại `MS-03` (`44h WBS + 24h BA = 68h`), cùng giai đoạn Nghiệm thu & Bàn giao tại `MS-04` (`50h WBS + 22h BA = 72h`). Việc kiểm thử hồi quy (Regression Test) và sửa lỗi được thực hiện cuốn chiếu trước khi đóng từng mốc theo quy định tại [QL-chat-luong.md](QL-chat-luong.md).
* **Cơ chế giờ Dev tích hợp, sửa lỗi (Bug-fix) và triển khai:** Định mức giờ WBS của Senior và các Junior Dev tại từng module (`398h WBS`) đã bao gồm **~80% thời lượng lập trình & tích hợp API/UI (`318h`) và ~20% thời lượng tự kiểm thử (Unit Test) & khắc phục lỗi (bug-fix) (`80h`)**, được phân bổ xuyên suốt các đợt QA/QC, UAT và bàn giao. Khi một đợt Test QA/QC phát hiện lỗi nghiêm trọng (`P0`/`P1`, ví dụ lỗi ở `M06` trong Đợt test 2), lập trình viên phụ trách module đó (Senior, Dev 2, Dev 3) chịu trách nhiệm khắc phục ngay trong khung thời gian SLA lỗi (`P0`: phản hồi 15 phút, khắc phục 2–4h; `P1`: phản hồi 1h, khắc phục 8–12h); nếu khối lượng sửa lỗi vượt effort còn lại của module, PM kiểm tra tải nhân sự và trình duyệt sử dụng quỹ dự phòng rủi ro kỹ thuật (`15.368.535 VNĐ`). Mọi lỗi mức `P0` và `P1` bắt buộc phải được đóng (`Closed`) trước khi bàn giao Milestone đó.
* **Phân bổ 80h tự kiểm thử & sửa lỗi (nằm trong 398h kỹ thuật module, không cộng trùng WBS):**

| Đợt | Giờ dự kiến | Nguồn effort | Nhân sự kỹ thuật |
| :--- | :---: | :--- | :--- |
| `TEST-01` | 20h | `M01`–`M03` | Senior, Dev 1, Dev 2, Dev 3 |
| `TEST-02` | 27h | `M04`–`M09` | Senior, Dev 1, Dev 2, Dev 3 |
| `TEST-03` | 9h | `M10`–`M11` | Dev 1, Dev 2, Dev 3; Senior nếu lỗi thuộc `M04`–`M08` |
| `TEST-04` | 12h | `M12`–`M14` | Dev 1, Dev 2, Dev 3; Senior nếu lỗi thuộc module phụ trách |
| `UAT` | 8h | `M01`, `M02`, `M04`, `M05`, `M12` | Theo module lỗi |
| `HANDOVER` | 4h | `M03`, `M06`, `M13`, `M14` | Theo module lỗi |
| **Tổng** | **80h** | **Trong `398h` module** | **Không cộng thêm WBS** |

* **Kiểm soát tải tuần & quy tắc điều phối:** PM theo dõi effort thực tế theo module, không tính trùng; lỗi hồi quy dùng effort module phát sinh. Kiểm tra tải tối đa `24h/tuần/người kỹ thuật`; giờ công `M12` của Dev 2 (`26h WBS`) được phân bổ hợp lý qua các tuần (`21h` phát triển tuần `16–20/11` + `3h` tự kiểm thử/sửa lỗi tuần `30/11–04/12` + `2h` hỗ trợ UAT tuần `07–11/12`) theo kế hoạch kiểm thử và ghi chú WBS để không vượt ngưỡng `24h/tuần`. Nếu thiếu effort hoặc tải, PM trình duyệt quỹ dự phòng `15.368.535 VNĐ` hoặc điều chỉnh kế hoạch. Chi phí giả định gồm BH DN: Senior `291.600đ/h`, Junior `109.350đ/h`.
* **Kịch bản năng lực CR sau `MS-02` (`16h` kỹ thuật, có điều kiện):** Tuần `16–20/11`, giữ khả năng điều phối Senior `8h` (tải `0 → 8h`) và Dev 1 `8h` (`6 → 14h`), mỗi người dưới `24h/tuần`; chi phí giả định `3.207.600 VNĐ` gồm BH DN. Đây là năng lực chưa cam kết, không cộng vào baseline `886h` hay lấy từ `80h` bug-fix. PM xác nhận kỹ năng, lịch ngày, effort BA/QA bổ sung và ngân sách còn lại trước khi trình CR; chỉ triển khai sau phê duyệt, ưu tiên `P0`/`P1`.
* **Tổng đối chiếu giờ công (`886 giờ`):** Tổng giờ WBS không gồm BA (bao gồm PM, Senior, Dev và QA) là `88h + 160h + 290h + 124h + 50h = 712h WBS`, cộng với `32h + 32h + 56h + 32h + 22h = 174h BA` = **`886 giờ công Effort`**, khớp baseline **886h** (`450h` module + `436h` công việc chung) đã cập nhật tại [Ngan-sach-nhan-su.md](Ngan-sach-nhan-su.md) và [Bao-gia-cho-khach.md](Bao-gia-cho-khach.md).

### 3. Quỹ dự phòng cho Rủi ro & Yêu cầu thay đổi (CR), và tiếp nhận phản hồi

* **Dự phòng ngân sách & rủi ro:** Dự án trích lập khoản **Chi phí dự phòng rủi ro & bảo hành là `22.138.272 VNĐ`** (chi phí Gross nhân sự hiện hành `126.490.000 VNĐ`, chưa gồm BH DN, tại [Ngan-sach-nhan-su.md — Mục 3](Ngan-sach-nhan-su.md#3-bảng-tổng-hợp-ngân-sách-dự-án--tính-toán-sau-thuế)) gồm quỹ dự phòng rủi ro kỹ thuật `15.368.535 VNĐ` để ứng phó với các rủi ro trong [risk-register.md](risk-register.md) và quỹ bảo hành `6.769.737 VNĐ` dành cho 6 tháng sau bàn giao.
* **Tiếp nhận phản hồi và xử lý Change Request sau mỗi Milestone:** Kết thúc mỗi mốc, PM tổ chức báo cáo và demo sản phẩm ([Dieuphoi-Giamsat.md — Mục 2.3](Dieuphoi-Giamsat.md#23-báo-cáo-cột-mốc-milestone-report)). Phản hồi của khách hàng được tiếp nhận, phân loại theo [QL-san-pham.md — Mục 4.2](QL-san-pham.md#42-quản-lý-phân-loại-và-luồng-xử-lý-tiếp-theo); nếu phát sinh thay đổi phạm vi/tiến độ/chi phí sau khi đã chốt baseline thì thực hiện qua quy trình phê duyệt **Change Request (`CR-xx`)** tại [Dieuphoi-Giamsat.md — Mục 3.4](Dieuphoi-Giamsat.md#34-quy-trình-yêu-cầu-thay-đổi-change-request---cr-và-phân-cấp-phê-duyệt).

### 4. Lịch sử thay đổi kế hoạch tiến độ (Sheet `Change Log`)

Các ngày trong bảng là mốc quản lý mô phỏng, không phải ngày commit hoặc bằng chứng phê duyệt thực tế. Ngày 29/11/2026 là ngày rà soát tài liệu. v1.1.0 và v1.2.0 cùng ngày 24/08, theo thứ tự điều chỉnh kế hoạch rồi bổ sung M14; giữ mã v2.3.0/v2.4.0 đã tham chiếu, không sử dụng v2.2.0 trong lịch sử chuẩn hóa.

| Phiên bản | Ngày cập nhật | Nội dung chính | Phụ trách / trạng thái |
| :--- | :--- | :--- | :--- |
| v2.4.0 | 13/11/2026 | Hoàn thiện cơ chế dùng thử, phản hồi và quản lý CR. | PM / mô phỏng |
| v2.3.0 | 14/10/2026 | Chuẩn hóa kiểm thử, SLA P0–P3 và xử lý lỗi ([`CR-02`](https://github.com/UniSupport-Team/UniSupport/issues/242)). | PM, khách hàng / mô phỏng |
| v2.1.0 | 18/09/2026 | Hoàn thiện phạm vi, prototype và điều kiện nghiệm thu. | PM, khách hàng / mô phỏng |
| v2.0.0 | 01/09/2026 | Thiết lập Master Schedule 16 tuần, MS-00–MS-04. | PM / baseline mô phỏng |
| v1.2.0 | 24/08/2026 | Bổ sung M14 qua [`CR-01`](https://github.com/UniSupport-Team/UniSupport/issues/241); điều chuyển 8h từ M13, cập nhật Q-13. Giữ nguyên 886h, 300 triệu đồng và hạn bàn giao. | PM, khách hàng / phê duyệt giả định |
| v1.1.0 | 24/08/2026 | Tái cấu trúc 5 milestone, kiểm thử theo mốc và gối đầu M04. | PM, khách hàng / mô phỏng |
| v1.0.0 | 17/08/2026 | Khởi tạo Proposal, phạm vi và ngân sách 300 triệu đồng. | Khách hàng / baseline mô phỏng |

Nguồn đối chiếu: [Điều chỉnh Proposal](Dieu-chinh-proposal.md), [hồ sơ phát hành](sent/README.md) và [bản cập nhật 29/11](sent/B%C3%A1o%20c%C3%A1o%20%C4%91i%E1%BB%81u%20ch%E1%BB%89nh%20Proposal.pdf).
