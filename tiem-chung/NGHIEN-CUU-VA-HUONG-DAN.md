# VNX Tiêm Chủng – Nghiên cứu & hướng dẫn sử dụng

Phần mềm quản lý **cơ sở kinh doanh dịch vụ tiêm chủng** (phòng tiêm, trung tâm tiêm chủng tư nhân, phòng khám có tiêm dịch vụ).
File: `VNX_TiemChung.html` – một file duy nhất, mở bằng Chrome/Edge, chạy **không cần mạng**, dữ liệu lưu trên máy.

Tác giả: Võ Ngọc Xa – VNXGroup Software · Zalo 0901 404 453

---

## 1. Tham khảo phần mềm và hệ thống trên thị trường

| Hệ thống | Chức năng nổi bật đã tham khảo |
|---|---|
| **Hệ thống thông tin tiêm chủng quốc gia (NIIS)** – tiemchung.vncdc.gov.vn, do Viettel xây dựng, dùng từ 01/6/2017 | Quản lý đối tượng, lịch tiêm, các bước tiêm chủng, vật tư – vắc xin, thống kê báo cáo. Cơ sở tiêm (kể cả dịch vụ) phải cập nhật đối tượng và mũi tiêm lên đây |
| **VNPT HIS – Quản lý thông tin tiêm chủng** | Nằm trong hệ sinh thái HIS, liên thông với các phân hệ khác của bệnh viện |
| **Chuỗi tiêm dịch vụ (VNVC, Long Châu…)** | Sổ tiêm điện tử cho gia đình, gợi ý vắc xin theo tuổi, gói tiêm, đặt trước vắc xin, nhắc lịch |
| **Ứng dụng nhắc lịch (Tiêm chủng, SMED Express…)** | Nhắc lịch tiêm, sổ tiêm gia đình, đồng bộ hệ thống tiêm chủng quốc gia |

Các chức năng chung đều có: **hồ sơ đối tượng → khám sàng lọc → chỉ định → thu tiền → tiêm (theo lô) → theo dõi sau tiêm → hẹn mũi tiếp → báo cáo, quản lý kho lạnh**. VNX Tiêm Chủng đi theo đúng quy trình này và gói gọn trong một file cho cơ sở nhỏ, vừa.

## 2. Căn cứ pháp lý (đã cập nhật đến 12/2026)

> ⚠️ Từ **01/7/2026** khung pháp lý tiêm chủng đã thay đổi. Các văn bản cũ hay được trích dẫn (NĐ 104/2016, NĐ 13/2024, TT 34/2018) **đã được thay thế**.

| Văn bản | Nội dung liên quan đến phần mềm |
|---|---|
| **Luật Phòng bệnh** và **Nghị định 165/2026/NĐ-CP** (15/5/2026, hiệu lực 01/7/2026) | Thay NĐ 104/2016 và NĐ 13/2024. Cơ sở đã công bố đủ điều kiện tiêm chủng trước đó được tiếp tục hoạt động; một số điều kiện kinh doanh dịch vụ tiêm theo Điều 9, 10 NĐ 104/2016 theo một nguồn còn áp dụng đến 30/6/2027 (cần đối chiếu văn bản gốc) |
| **Thông tư 13/2026/TT-BYT** (hiệu lực 01/7/2026) | Thay TT 34/2018, 24/2018, 05/2020, 52/2025. **Khám sàng lọc trước tiêm**; **theo dõi tại điểm tiêm ít nhất 30 phút**; hướng dẫn cha mẹ/người giám hộ **theo dõi tại nhà ít nhất 24 giờ**; **ghi chép đầy đủ thông tin tiêm chủng**; tai biến nặng → dừng buổi tiêm, cấp cứu, chuyển viện nếu vượt khả năng |
| **Quyết định 95/QĐ-PB năm 2026** (Cục Phòng bệnh) | Thông tin bắt buộc của đối tượng: họ tên khai sinh, ngày sinh, **số định danh cá nhân**, nơi thường trú/tạm trú; với trẻ em: **họ tên, SĐT, số định danh của cha/mẹ/người giám hộ** |
| **Hướng dẫn NIIS** của Cục Phòng bệnh (30/6/2026) | Ngày sinh đối tượng dạng DD/MM/YYYY; năm sinh cha/mẹ/người giám hộ dạng YYYY; số định danh tối đa 15 ký tự |
| **Mẫu sổ TT 23/2025/TT-BYT** (A2.1, A2.2/CSYT) | Cơ sở tiêm chủng (cả dịch vụ) cập nhật đối tượng và mũi tiêm lên NIIS **ngay trong buổi tiêm**; rà soát cập nhật thông tin đối tượng trong 2 ngày làm việc |
| **QĐ 1575/QĐ-BYT (2023)** | Bảng kiểm trước tiêm, theo dõi 30 phút, hướng dẫn theo dõi tại nhà. Bảng kiểm mặc định trong phần mềm dựa theo mẫu này, **sửa được ở Cài đặt** khi Bộ Y tế ban hành mẫu mới |

## 3. Các phân hệ của phần mềm

| Phân hệ | Chức năng |
|---|---|
| 📊 **Tổng quan** | Lượt khách, số mũi, doanh thu hôm nay; cảnh báo: hẹn quá hạn, **lô hết hạn hoặc sắp hết hạn**, tồn dưới mức tối thiểu, **chưa ghi nhiệt độ tủ**, nhiệt độ lệch ngưỡng, **mũi tiêm chưa cập nhật lên cổng NIIS** |
| 🩺 **Tiếp đón & quy trình** | Bảng 5 cột: Chờ khám → Chờ thu ngân → Chờ tiêm → Theo dõi 30 phút (có đồng hồ đếm) → Hoàn tất |
| — Khám sàng lọc | Sinh hiệu, bảng kiểm 12 mục (⛔ = chống chỉ định), **gợi ý kết luận**; chỉ định vắc xin, tự tính **mũi thứ mấy**, cảnh báo **chưa đủ tuổi, chưa đủ khoảng cách giữa hai mũi, hết tồn kho**; in phiếu khám |
| — Thu ngân | Giảm giá, nhiều hình thức thanh toán, in phiếu thu có **số tiền bằng chữ** |
| — Tiêm | Chọn lô **hết hạn trước dùng trước** (FEFO), đường dùng, vị trí; bắt buộc tích xác nhận đã đối chiếu “5 đúng”; **tự trừ kho, tự lập lịch hẹn mũi sau** theo phác đồ |
| — Theo dõi sau tiêm | Cảnh báo khi chưa đủ 30 phút; ghi phản ứng thông thường hoặc tai biến nặng; in **Giấy xác nhận tiêm chủng** kèm lịch hẹn và hướng dẫn theo dõi tại nhà 24 giờ |
| 👨‍👩‍👧 **Khách hàng & sổ tiêm** | Hồ sơ đủ trường theo NIIS; sổ tiêm điện tử (gồm cả **mũi tiêm nơi khác**); lịch sử khám; gói đã mua; in sổ tiêm |
| 📅 **Lịch hẹn & nhắc tiêm** | Lọc quá hạn, hôm nay, 7 ngày, 30 ngày; **sao chép tin nhắn mẫu**, mở Zalo theo số điện thoại; đếm số lần đã nhắc; xuất Excel danh sách nhắc |
| 🧊 **Kho vắc xin** | Danh mục (phác đồ, khoảng cách mũi, tuổi tối thiểu, giá); nhập lô (số lô, HSD, NCC, chứng từ, **nhiệt độ khi nhận**); xuất hủy, điều chỉnh kiểm kê; thẻ kho |
| 🌡️ **Nhiệt độ bảo quản** | Ghi 2 lần/ngày theo tủ, ngưỡng 2–8°C, **bắt buộc ghi cách xử lý khi lệch ngưỡng** |
| 🎁 **Gói tiêm** | Tạo gói, bán gói (thu một lần hoặc nhiều lần), mũi trong gói tự trừ khi tiêm |
| ⚠️ **Phản ứng sau tiêm** | Ghi tại điểm tiêm hoặc khi gia đình báo lại; đánh dấu đã báo cáo tai biến nặng |
| 🏛️ **Cổng tiêm chủng QG (NIIS)** | Xem mục 4 |
| 📑 **Báo cáo** | Sổ theo dõi tiêm chủng, doanh thu, thống kê theo vắc xin, **nhập – xuất – tồn theo lô**, phản ứng sau tiêm, nhiệt độ, kết quả khám sàng lọc, năng suất nhân viên; **In** và xuất **Excel (.xlsx)** |
| ⚙️ **Cài đặt & sao lưu** | Thông tin cơ sở, mã cơ sở NIIS, nhân viên (kèm chứng chỉ/tập huấn), thời gian theo dõi, ngưỡng nhiệt, mẫu tin nhắn, bảng kiểm; sao lưu/khôi phục `.json` |

## 4. Đưa dữ liệu lên Hệ thống thông tin tiêm chủng quốc gia (NIIS)

**Bối cảnh:** cơ sở tiêm dịch vụ phải cập nhật **thông tin đối tượng** và **từng mũi tiêm** lên NIIS. Phần mềm không tự kết nối cổng: cổng không công bố giao diện kết nối (API) công khai cho cơ sở nhỏ, và việc đăng nhập cổng phải do cán bộ có tài khoản thực hiện. Phân hệ này giúp **chuẩn bị đủ dữ liệu, xuất file Excel đúng mẫu và theo dõi việc cập nhật**.

### Quy trình

1. **Tab Đối tượng**: xem khách đã tiêm trong kỳ, kiểm tra thiếu dữ liệu (số định danh 12 số, xã/phường, tỉnh, SĐT; trẻ dưới 16 tuổi cần thêm họ tên, năm sinh, số định danh người giám hộ). Bấm **Bổ sung** để sửa ngay.
2. **Xuất Excel** → nhập lên cổng (bằng chức năng nhập file nếu cổng mở cho tài khoản của cơ sở, hoặc tìm/thêm từng đối tượng) → gõ **Mã đối tượng NIIS** vào cột tương ứng trong phần mềm.
3. **Tab Mũi tiêm**: chọn các mũi chưa cập nhật → **Xuất Excel** (tên vắc xin, mũi thứ, số lô, hạn dùng, ngày tiêm, đường/vị trí, cơ sở, người tiêm, phản ứng…) → cập nhật lên cổng → bấm **Đánh dấu đã cập nhật**.
4. **In bảng theo dõi** cập nhật NIIS theo kỳ để lưu hồ sơ, ký xác nhận.
5. Trang Tổng quan và menu luôn báo số mũi **chưa cập nhật / quá hạn** (mặc định: phải cập nhật trong ngày tiêm; chỉnh ở Cài đặt).

### Khớp đúng file mẫu của cổng

Mẫu file nhập trên cổng có thể khác nhau theo phiên bản. Vào **Cấu hình cột**, sửa mỗi dòng theo dạng `Tiêu đề cột = mã trường`, sắp đúng **thứ tự cột** của file mẫu tải về từ cổng. Có hơn 40 mã trường (họ tên, ngày sinh, số định danh, người giám hộ, vắc xin, số lô, hạn dùng, mũi thứ, ngày hẹn mũi tiếp…); cột cổng có mà phần mềm không có thì dùng `= rong`.

File xuất là **.xlsx thật**, mọi ô dạng văn bản, nên **giữ nguyên số 0 đầu** của CCCD, số điện thoại; ngày dạng **DD/MM/YYYY**.

## 5. Hướng dẫn nhanh

1. Mở `VNX_TiemChung.html` bằng Chrome/Edge → chọn **Dùng thử với dữ liệu mẫu** để xem, hoặc **Bắt đầu với dữ liệu trống**.
2. **Cài đặt**: nhập tên cơ sở, văn bản công bố đủ điều kiện, mã cơ sở NIIS, nhân viên.
3. **Kho vắc xin**: sửa danh mục (giá, phác đồ theo tờ hướng dẫn sử dụng), nhập lô.
4. Hằng ngày: ghi nhiệt độ tủ → tiếp đón → khám → thu → tiêm → theo dõi → cập nhật NIIS → **sao lưu .json** cuối ngày.

## 6. Lưu ý

- **Giá, phác đồ, khoảng cách mũi trong dữ liệu mẫu chỉ để dùng thử.** Cơ sở phải cập nhật theo tờ hướng dẫn sử dụng vắc xin được cấp phép và bảng giá niêm yết của mình.
- Gợi ý kết luận khám sàng lọc chỉ để **hỗ trợ**; **bác sĩ quyết định**.
- Phiếu thu là chứng từ nội bộ; hóa đơn điện tử xuất theo quy định về hóa đơn.
- Dữ liệu chỉ nằm trên trình duyệt của máy đang dùng: **sao lưu hằng ngày**. Nhiều máy dùng chung thì cần bản có máy chủ (phát triển ở giai đoạn sau).
- Văn bản pháp lý ở mục 2 tổng hợp từ báo chí và cơ sở dữ liệu pháp luật; **đối chiếu văn bản gốc** trước khi dùng làm căn cứ chính thức.

## Nguồn tham khảo

- [Thông tư 13/2026/TT-BYT – LuatVietnam](https://luatvietnam.vn/y-te/thong-tu-13-2026-tt-byt-quy-dinh-chi-tiet-ve-hoat-dong-tiem-chung-tu-bo-y-te-434914-d1.html) · [Long Châu: quy định tiêm chủng mới sau 1/7/2026](https://tiemchunglongchau.com.vn/kien-thuc-tiem-chung/sau-1-7-2026-quy-dinh-tiem-chung-moi-co-gi-thay-doi) · [VietnamPlus](https://www.vietnamplus.vn/bo-y-te-dua-hpv-vao-danh-muc-tiem-chung-bat-buoc-tu-172026-post1111445.vnp)
- [Nghị định 165/2026/NĐ-CP – toàn văn](https://lawplayer.com/vn/act/vn-congbao-469583) · [LuatVietnam: bồi thường tai biến từ 01/7/2026](https://luatvietnam.vn/tin-van-ban-moi/nguoi-bi-tai-bien-nang-sau-tiem-chung-duoc-boi-thuong-den-100-trieu-dong-tu-01-7-2026-186-109088-article.html)
- [Quyết định 95/QĐ-PB 2026 – hướng dẫn tổ chức tiêm chủng](https://luatvietnam.vn/y-te/quyet-dinh-95-qd-pb-2026-huong-dan-to-chuc-thuc-hien-tiem-chung-va-giam-sat-an-toan-444325-d1.html)
- [Hướng dẫn NIIS – Cục Phòng bệnh (bản đăng trên Sở Y tế Đồng Nai)](https://syt.dongnai.gov.vn/uploads/syt/news/2026_07/03-qd-pb-ban-hanh-huong-dan-niis-30.6.26.signed.pdf)
- [Mẫu sổ A2.1/CSYT – TT 23/2025/TT-BYT](https://files.thuvienphapluat.vn/uploads/hopdong/MAU%20A2.1-CSYT-PHU%20LUC%20III-23-2025-TT-BYT.doc)
- [Quy trình tiêm vắc xin, bảng kiểm theo QĐ 1575/QĐ-BYT (Khánh Hòa)](https://ttcsskss.khanhhoa.gov.vn/Portals/0/143_ss_Ph%20lc%20Quy%20trinh%20tiem%20vc%20xin%20ti%20TTCSSKSS%20%281%29_signed.pdf)
- [VOV: Hệ thống quản lý thông tin tiêm chủng quốc gia](https://vov.vn/suc-khoe/he-thong-quan-ly-thong-tin-tiem-chung-la-dot-pha-cua-nganh-y-te-607530.vov) · [VietnamNet: phần mềm tiêm chủng VNPT](https://vietnamnet.vn/tien-ich-khi-quan-ly-thong-tin-tiem-chung-tren-de-i308494.html) · [VOH: làm sạch dữ liệu tiêm chủng TP.HCM](https://voh.com.vn/suc-khoe/tphcm-moi-lam-sach-18-du-lieu-tiem-chung-con-hon-62-trieu-du-lieu-675377.html)
- [Long Châu: sổ tiêm chủng điện tử](https://nhathuoclongchau.com.vn/bai-viet/long-chau-tien-phong-ra-mat-so-tiem-chung-dien-tu-dau-tien-tai-viet-nam.html) · [Ứng dụng VNVC](https://apps.apple.com/app/id1563851266) · [SMED Express](https://apps.apple.com/hr/app/smed-express/id1551897890)
