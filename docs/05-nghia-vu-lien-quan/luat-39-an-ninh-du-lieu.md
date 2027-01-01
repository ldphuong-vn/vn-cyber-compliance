# Luật An ninh dữ liệu 39/2026/QH16 — tóm lược và việc cần chuẩn bị

> **Căn cứ:** Luật 39/2026/QH16 Đ1–Đ28; Luật 116/2025/QH15 Đ2.3, Đ26, Đ28 (VBHN 201/2026/VBHN-LQ-VPQH); Luật Dữ liệu 60/2024/QH15 (VBHN 205/2026/VBHN-LQ-VPQH); QĐ 2427/QĐ-TTg ngày 11/12/2026 Phụ lục mục 64 · **Đối chiếu văn bản gốc:** 01/01/2027 (PDF ký số bản scan, đọc qua OCR; Đ26–Đ28 đối chiếu thêm với VBHN 201, 205) · **Trạng thái:** Bản khung v0.1 — luật **chưa có hiệu lực**

Quốc hội khóa XVI thông qua ngày 20/11/2026. Hiệu lực **01/7/2027** (Đ27.1). Nghị định chi tiết do Bộ Công an chủ trì soạn thảo, hạn trình **trước 20/4/2027** (QĐ 2427 Phụ lục mục 64). Nhiều con số (tiêu chí cấp độ, chu kỳ kiểm toán, thời hạn báo cáo sự cố) phải chờ nghị định này. Toàn văn: `sources/van-ban-goc/toan-van/luat-39-2026-qh16-an-ninh-du-lieu.txt`.

---

## 1. Ai thuộc diện áp dụng

- Cơ quan, tổ chức, cá nhân Việt Nam; nước ngoài tại Việt Nam; nước ngoài ở ngoài lãnh thổ nếu xử lý dữ liệu thuộc quyền tài phán của Việt Nam (Đ1.2).
- Không áp dụng với việc xử lý DLCN chỉ cho nhu cầu cá nhân, gia đình (Đ1.3).
- Luật áp dụng cho **mọi dữ liệu**, không riêng DLCN. Nghĩa vụ chính thuộc **chủ quản dữ liệu**; bên xử lý chịu trách nhiệm trong phạm vi được giao (Đ18.3.b).

## 2. Cấp độ rủi ro dữ liệu khác cấp độ HTTT

| | Cấp độ HTTT | Cấp độ rủi ro an ninh dữ liệu |
|---|---|---|
| Căn cứ | Luật 116 Đ8; NĐ 331 Đ11–Đ15 | Luật 39 Đ9 |
| Đối tượng | Hệ thống thông tin | Dữ liệu, tập dữ liệu |
| Tiêu chí | Loại hình hệ thống, ngành nghề, số chủ thể, phạm vi phục vụ | Mức độ tổn hại khi dữ liệu bị sự cố hoặc xâm phạm |
| Ai xác định | Theo thẩm quyền NĐ 331 Đ18 | Chủ quản dữ liệu **tự xác định**, chịu trách nhiệm (Đ4.5) |

Hai thang cùng có 5 cấp nhưng **không có quy tắc quy đổi**. HTTT cấp 3 không tự động chứa dữ liệu cấp 3, và ngược lại. Mỗi luật áp dụng cho phần của mình: an ninh mạng của hệ thống theo Luật 116, an ninh dữ liệu theo Luật 39 (Đ3.2.b).

| Cấp dữ liệu | Khi bị sự cố, xâm phạm (Đ9.1) |
|---|---|
| 1 | Không làm tổn hại hoặc tổn hại không đáng kể quyền, lợi ích hợp pháp |
| 2 | Có thể làm gián đoạn hoạt động bình thường hoặc tổn hại quyền, lợi ích hợp pháp |
| 3 | Có thể làm tổn hại **nghiêm trọng, đặc biệt nghiêm trọng** quyền, lợi ích hợp pháp; hoặc tổn hại, tổn hại nghiêm trọng TTATXH, lợi ích công cộng; hoặc tổn hại an ninh quốc gia |
| 4 | Có thể làm tổn hại đặc biệt nghiêm trọng TTATXH, lợi ích công cộng; hoặc tổn hại nghiêm trọng an ninh quốc gia |
| 5 | Có thể làm tổn hại đặc biệt nghiêm trọng an ninh quốc gia |

Tập dữ liệu hỗn hợp lấy **cấp cao nhất**, trừ khi phân vùng kỹ thuật và quản trị truy cập độc lập (Đ9.2). Cố ý xác định cấp thấp hơn quy định là hành vi bị cấm (Đ6.6).

## 3. Nghĩa vụ theo cấp độ dữ liệu

| Nghĩa vụ | Cấp 1 | Cấp 2 | Cấp 3 | Cấp 4–5 | Căn cứ |
|---|---|---|---|---|---|
| Phương án bảo vệ an ninh dữ liệu | Không phải lập | Tự xây dựng, tự lưu. Hộ kinh doanh, DN siêu nhỏ, nhỏ, khởi nghiệp sáng tạo **không phải lập**, chỉ áp dụng biện pháp cơ bản theo hướng dẫn | Có | Có | Đ11.1–11.3, Đ21.1.b |
| Bảo vệ theo vòng đời dữ liệu | Tự bảo vệ | Tự bảo vệ | Đủ yêu cầu từng giai đoạn: mã hóa, phân vùng, kiểm soát truy cập, giám sát liên tục, tiêu hủy vĩnh viễn | Như cấp 3 | Đ10.2–10.3 |
| Danh mục dữ liệu, đánh giá tác động rủi ro, kiểm toán định kỳ | — | — | **Có**, lưu kết quả | **Có**; kiểm toán phải **gửi báo cáo** cơ quan chuyên trách | Đ11.4–11.5 |
| Thẩm định hồ sơ thiết kế HTTT | Chủ quản HTTT tự thẩm định, tự lưu | Như cấp 1 | Như cấp 1 | **Cơ quan có thẩm quyền thẩm định**; đạt mới được vận hành | Đ12.2–12.4 |
| Giám sát | Tự giám sát | Tự giám sát | Tự tổ chức theo phương án | Thường xuyên hoặc thuê dịch vụ; chia sẻ chỉ báo tấn công | Đ21.1 |
| Báo cáo sự cố | Tự xử lý, lưu hồ sơ | Như cấp 1 | Báo cáo cơ quan chuyên trách (thời hạn chờ nghị định) | Như cấp 3 | Đ21.6 |
| Chuyển, xử lý dữ liệu xuyên biên giới | Theo luật chuyên ngành | Như cấp 1 | Tự đánh giá trước khi chuyển, lưu hồ sơ | Phải có **văn bản chấp thuận**; loại đặc biệt quan trọng của cấp 5 không được chuyển, trừ khi Thủ tướng cho phép | Đ19.4 |
| Lực lượng, nhân sự bảo vệ an ninh dữ liệu | Khuyến khích | Khuyến khích | Bố trí kiêm nhiệm, chuyên trách hoặc thuê dịch vụ | Như cấp 3 | Đ23.1.b, Đ23.2–23.3 |
| Phương án thực hiện biện pháp kỹ thuật khẩn cấp | — | — | — | Có | Đ22.8 |

Mọi cấp: sự cố có khả năng ảnh hưởng trực tiếp đến tổ chức, cá nhân thì phải **kịp thời thông báo** cho họ (Đ21.7). Nghĩa vụ báo cáo theo luật ANM, BVDLCN vẫn giữ thời hạn riêng (Đ21.6.c).

**Dùng cloud ở nước ngoài:** dùng nền tảng ngoài lãnh thổ để xử lý dữ liệu là xử lý dữ liệu xuyên biên giới (Đ19.2.c). Ngoại lệ hẹp: lưu dữ liệu **cấp 3** ở nước ngoài nhưng đã mã hóa theo quy chuẩn kỹ thuật, khóa giải mã do chủ quản quản lý tại Việt Nam và bên nước ngoài không nắm giữ, không kiểm soát (Đ19.3.b).

**Nhà cung cấp cloud, trung tâm dữ liệu, viễn thông, Internet:** chịu trách nhiệm trong phạm vi kiểm soát kỹ thuật và theo hợp đồng (Đ14.1.a). Khách hàng (chủ quản dữ liệu) vẫn phải tự xác định cấp độ (Đ14.1.b).

**Nội dung hợp đồng với nhà cung cấp dịch vụ dữ liệu** (Đ18.4): chỉ xử lý đúng mục đích; bàn giao hoặc tiêu hủy toàn bộ dữ liệu khi kết thúc; báo ngay khi có truy cập trái phép; với dữ liệu từ cấp 3, chỉ ủy quyền lại khi chủ quản đồng ý bằng văn bản.

## 4. Quan hệ với hồ sơ DLCN và hồ sơ ANM

| Câu hỏi | Trả lời theo luật |
|---|---|
| Luật 39 có sửa Luật BVDLCN 91/2025 không? | **Không.** Luật 39 Đ26 chỉ sửa Luật 116, Luật Dữ liệu và Luật Cơ yếu |
| DLCN áp dụng luật nào? | Bảo vệ DLCN và đánh giá tác động chuyển DLCN xuyên biên giới theo Luật 91; bảo vệ **theo cấp độ rủi ro và vòng đời** theo Luật 39 (Đ3.2.a) |
| Có phải làm hai bộ hồ sơ đánh giá tác động? | Không. Đánh giá tác động an ninh dữ liệu được **tích hợp** vào hồ sơ DLCN, hồ sơ ANM hoặc hồ sơ rủi ro AI (Đ11.7.a); với chuyển DLCN xuyên biên giới, tích hợp vào hồ sơ theo Luật 91 (Đ19.7) |
| Chứng nhận quốc tế có dùng được? | Được thay phần tương ứng của đánh giá, kiểm toán nếu tiêu chuẩn thuộc danh mục được công bố (Đ11.7.b) — danh mục chưa có |
| DLCN nhạy cảm có phải là dữ liệu cấp 3? | Luật không nói. Chờ nghị định (Đ9.3) **[CẦN ĐỐI CHIẾU]** |

Sửa đổi Luật 116 từ 01/7/2027 (Luật 39 Đ26.1): bãi bỏ Đ2.3; thay toàn bộ Đ26; thêm sản phẩm, dịch vụ **mật mã an ninh** vào Đ28.

## 5. Chuyển tiếp và mốc thời gian

Áp dụng cho HTTT lưu trữ, xử lý dữ liệu **đã vận hành trước 01/7/2027** (Đ27.2):

| Việc | Dữ liệu | Thời hạn | Mốc an toàn |
|---|---|---|---|
| Xác định cấp độ rủi ro, đánh giá tác động, tự khắc phục | Từ cấp 3 | 24 tháng kể từ 01/7/2027 | 30/6/2029 |
| Như trên, với **doanh nghiệp nhỏ và vừa** | Từ cấp 3 | 36 tháng kể từ 01/7/2027 | 30/6/2030 |
| Kiểm toán lần đầu, tổ chức giám sát, lập phương án khẩn cấp | Cấp 4–5 | 24 tháng kể từ 01/7/2027 | 30/6/2029 |

HTTT đưa vào vận hành **từ 01/7/2027** không có thời gian chuyển tiếp. Văn bản chấp thuận chuyển dữ liệu xuyên biên giới đã cấp vẫn có hiệu lực, nhưng hết hiệu lực khi đổi mục đích, loại dữ liệu, bên nhận, nước tiếp nhận hoặc biện pháp bảo vệ (Đ28.1). Hồ sơ đã tiếp nhận nhưng chưa có kết quả được giải quyết theo luật cũ, trừ khi đề nghị áp dụng Luật 39 (Đ28.2).

## 6. Việc nên làm trong nửa đầu 2027 (khuyến nghị của bộ khung, không phải quy định)

- [ ] Thêm cột "cấp độ rủi ro dữ liệu (dự kiến)" vào bảng kiểm kê dữ liệu đang dùng cho phiếu xác định cấp độ và DPIA.
- [ ] Liệt kê tập dữ liệu có khả năng từ cấp 3; ghi lý do theo mức độ tổn hại tại Đ9.1.
- [ ] Liệt kê dịch vụ nước ngoài đang xử lý các tập dữ liệu đó; ghi ai giữ khóa giải mã (Đ19.3.b).
- [ ] Khi ký mới hoặc gia hạn hợp đồng cloud, SaaS: đưa các điểm của Đ18.4 vào phụ lục.
- [ ] Dự án HTTT sẽ vận hành sau 01/7/2027: dự trù bước tự thẩm định an ninh dữ liệu trong hồ sơ thiết kế (Đ12.2).
- [ ] Theo dõi nghị định chi tiết (hạn trình trước 20/4/2027), rồi mới chốt cấp độ và ngân sách kiểm toán.

Điểm chưa rõ: [C20](../00-tong-quan/diem-can-doi-chieu.md).
