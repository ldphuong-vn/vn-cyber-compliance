# Nhật ký cập nhật định kỳ

> **Căn cứ:** quy trình rà soát hằng tháng của bộ khung · **Trạng thái:** đang áp dụng

Bộ khung được rà soát vào **ngày 01 hằng tháng**. Mỗi kỳ có một báo cáo `YYYY-MM.md` trong thư mục này, gồm: văn bản mới phát hiện (số hiệu, ngày ban hành, hiệu lực, nguồn, đã có toàn văn chưa), tài liệu đã sửa và lý do, điểm cần đối chiếu mới hoặc đã được giải quyết, việc người dùng cần lưu ý, và **ghi nhận người đóng góp** trong kỳ.

Nguyên tắc:

- Chỉ sửa nội dung nghiệp vụ khi đã có **toàn văn** văn bản; văn bản mới chỉ thấy qua tin tức được ghi "đã phát hiện, chưa có toàn văn".
- Mọi thay đổi qua Pull Request, rà soát trước khi hợp nhất; sau khi hợp nhất, sinh lại bộ mẫu trong [`templates/`](../../../templates/README.md).
- Kỳ không có thay đổi vẫn có báo cáo ghi rõ "không phát hiện thay đổi".
- Ngoài tìm kiếm từ khóa, mỗi kỳ quét danh sách văn bản mới trên Cổng TTĐT Chính phủ (`chinhphu.vn/?pageid=27160&docid=<mã>`), vì văn bản sửa đổi thường không nêu lĩnh vực trong tên. Kỳ 01/2027 quét đến docid 221069.

## Lịch sử

| Kỳ | Ngày | Nội dung chính | Báo cáo |
|---|---|---|---|
| Phát hành | 24/09/2026 | Bản khung v0.1: Luật 116/2025/QH15; NĐ 330, 331, 333/2026/NĐ-CP; TCVN 14423:2026; Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP, NQ 22/2026/NQ-CP. Rà soát trích dẫn 3 lượt; bộ mẫu Word/Excel; tài liệu kinh doanh dịch vụ xử lý DLCN | — |
| 10/2026 | 01/10/2026 | Kỳ rà soát đầu tiên: không có Issue; phát hiện NĐ 329, NĐ 332, TT 47/2026/TT-BCA, CV 2656/BCA-A05, QĐ 778/QĐ-BCA-A05 (chưa có toàn văn, chưa sửa nội dung) | [`2026-10.md`](2026-10.md) |
| 11/2026 | 01/11/2026 | Không có Issue; phát hiện thêm TT 152/2026/TT-BTC (phí, lệ phí ANM), TT 117/2026/TT-BCA, QĐ 1308/QĐ-TTg (chưa có toàn văn, chưa sửa nội dung); không thấy thông tư BCA thay các mục chờ ban hành | [`2026-11.md`](2026-11.md) |
| 12/2026 | 01/12/2026 | Không có Issue mới từ người ngoài; phát hiện **Luật An ninh dữ liệu** (thông qua 20/11/2026, hiệu lực 01/7/2027 — chưa có toàn văn), NĐ 341, 343, 327/2026, QĐ 1964/QĐ-TTg; lưu Phụ lục QĐ 778/QĐ-BCA-A05 vào `sources/`; xác định QĐ 1308/QĐ-TTg (Chiến lược dữ liệu quốc gia); thêm điểm C20, bổ sung C9 | [`2026-12.md`](2026-12.md) |
| 01/2027 | 01/01/2027 | **NĐ 392/2026 sửa NĐ 356 từ 15/11/2026** (thủ tục DPIA, chuyển DLCN; đóng C9); **danh mục ngành nghề có điều kiện mới từ 01/3/2027** (Luật 24/2026); Luật An ninh dữ liệu 39/2026 (thêm trang tóm lược); toàn văn NĐ 327, 329, 332, 341, 343 và 6 thông tư; thêm C21, C22; đóng Issue #22 | [`2027-01.md`](2027-01.md) |
| 02/2027 | 01/02/2027 | *(dự kiến)* | `2027-02.md` |
