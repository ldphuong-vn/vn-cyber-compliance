# Bộ khung tuân thủ An ninh mạng Việt Nam

**Tiếng Việt** · [English](en/README.md)

Bộ tài liệu dùng chung để **xác định cấp độ hệ thống thông tin (HTTT)**, **lập hồ sơ đề xuất cấp độ** và **tuân thủ** các văn bản sau:

- **Luật An ninh mạng số 116/2025/QH15** (hiệu lực 01/7/2026);
- **NĐ 331/2026/NĐ-CP** về bảo vệ an ninh mạng đối với HTTT theo cấp độ; **NĐ 333/2026/NĐ-CP** quy định chi tiết Luật An ninh mạng; **NĐ 330/2026/NĐ-CP** về xử phạt. Cả ba có hiệu lực từ 19/8/2026;
- **TCVN 14423:2026** *An ninh mạng – Hệ thống thông tin – Yêu cầu cơ bản* (QĐ 3243/QĐ-BKHCN ngày 24/7/2026). Tiêu chuẩn này thay thế **TCVN 14423:2025** và TCVN 11930:2017;
- các văn bản về dữ liệu cá nhân có liên quan: Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP (sửa đổi bởi NĐ 392/2026/NĐ-CP từ 15/11/2026), NQ 22/2026/NQ-CP.

> **Trạng thái: bản khung v0.1.** Đã đối chiếu với văn bản gốc ngày 24/09/2026. Đây là tài liệu tham khảo, **không phải ý kiến pháp lý**. Trước khi ký ban hành, phải đối chiếu lại văn bản gốc và bản chính thức TCVN 14423:2026 (mua tại VSQI), đồng thời xem các điểm còn mở trong [`docs/00-tong-quan/diem-can-doi-chieu.md`](docs/00-tong-quan/diem-can-doi-chieu.md).

## Giới hạn của bộ khung — đọc trước khi dùng

Bộ khung giúp tổ chức **hiểu nghĩa vụ, tự rà soát và soạn nhanh hồ sơ**. Bộ khung **không thay thế** luật sư, tư vấn tuân thủ hay ý kiến của cơ quan có thẩm quyền.

| Bộ khung làm được | Bộ khung không làm được |
|---|---|
| Tổng hợp, trích dẫn điều khoản từ toàn văn văn bản; chỉ ra chỗ các văn bản chưa thống nhất | Đưa ra **ý kiến pháp lý** cho trường hợp cụ thể của tổ chức anh chị |
| Đề xuất **cách hiểu thận trọng** cho các vùng xám ([C1–C18](docs/00-tong-quan/diem-can-doi-chieu.md)) | Bảo đảm cơ quan thẩm định, thanh tra, kiểm tra **hiểu giống vậy** |
| Cung cấp mẫu văn bản, checklist, dữ liệu mẫu minh họa | Bảo đảm hồ sơ được **phê duyệt**, hệ thống **đạt** khi kiểm tra, hay tổ chức **không bị xử phạt** |
| Tóm lược yêu cầu TCVN 14423:2026 kèm số mục | Thay cho **bản chính thức** của tiêu chuẩn (có bản quyền, mua tại VSQI) |
| Cập nhật hằng tháng khi có văn bản mới | Phản ánh **ngay** văn bản, hướng dẫn vừa ban hành; luôn có độ trễ |

Cần lưu ý thêm:

- **Văn bản còn mới, chưa đủ hướng dẫn.** Luật 116/2025 và các NĐ 330, 331, 333/2026 mới có hiệu lực; nhiều thông tư, biểu mẫu của Bộ Công an chưa ban hành. Hướng dẫn chính thức có thể khác cách hiểu của bộ khung.
- **Phạm vi có giới hạn.** Bộ khung không bao quát quy định chuyên ngành (ngân hàng, viễn thông, y tế, chứng khoán…), bảo vệ bí mật nhà nước, hay thủ tục riêng của HTTT quan trọng về an ninh quốc gia — **trừ những ngành đã có thư mục riêng** (hiện là `docs/09-ai-vision/`). HTTT cấp 4–5 cần làm việc trực tiếp với Bộ Công an.
- **Nguồn văn bản.** Một số toàn văn trong `sources/` lấy từ trang pháp luật công khai. Trước khi trích dẫn chính thức, đối chiếu Công báo hoặc bản do cơ quan ban hành công bố.
- **Mẫu là khung tham khảo.** Phải điều chỉnh theo cơ cấu, Điều lệ, quy chế nội bộ và hệ thống thực tế của tổ chức. Dữ liệu mẫu là **mô phỏng**, chỉ tên công ty TURBO là thật.
- **Có thể còn sai sót.** Nội dung được soạn với sự hỗ trợ của AI (Claude Code) và đã rà soát chéo với văn bản gốc, nhưng vẫn có thể sai. Mỗi trang ghi ngày "Đối chiếu văn bản gốc"; gặp lỗi xin báo qua [Issue](https://github.com/ldphuong-vn/vn-cyber-compliance/issues/new/choose).
- **Bản tiếng Anh** trong [`en/`](en/README.md) là bản hướng dẫn không chính thức; bản tiếng Việt và văn bản gốc có giá trị.
- **Không bảo đảm, không chịu trách nhiệm.** Bộ khung phát hành "nguyên trạng" theo Apache License 2.0. Người dùng tự chịu trách nhiệm về quyết định và hồ sơ của mình.

**Nên hỏi luật sư hoặc cơ quan có thẩm quyền khi:** hệ thống nằm sát ranh giới cấp 2/cấp 3 hoặc thuộc ngành nghề kinh doanh có điều kiện; phải quyết định về lưu trữ dữ liệu tại Việt Nam, chuyển dữ liệu cá nhân ra nước ngoài hay kinh doanh dịch vụ xử lý dữ liệu cá nhân; xảy ra sự cố nghiêm trọng hoặc lộ lọt dữ liệu; bị thanh tra, kiểm tra, xử phạt; hoặc ký hợp đồng có điều khoản an ninh mạng, dữ liệu với nhà cung cấp, khách hàng.

## Cấu trúc

| Thư mục | Nội dung | Dùng khi |
|---|---|---|
| [`docs/00-tong-quan/`](docs/00-tong-quan/README.md) | Danh mục văn bản và hiệu lực, lộ trình và các mốc thời hạn, thuật ngữ, tóm tắt Luật 116, **điểm cần đối chiếu** | Bắt đầu, lập kế hoạch |
| [`docs/01-xac-dinh-cap-do/`](docs/01-xac-dinh-cap-do/README.md) | Tiêu chí cấp 1–5 (NĐ 331 Đ11–16), cây quyết định, phiếu xác định cấp độ, thẩm quyền–trình tự–thời hạn | Kiểm kê HTTT và đề xuất cấp độ |
| [`docs/02-ho-so-cap-do/`](docs/02-ho-so-cap-do/README.md) | Mẫu 01–08 NĐ 331; khung thuyết minh tổng quan, đề xuất cấp độ, phương án bảo đảm ANM; báo cáo đánh giá rủi ro | Lập hồ sơ đề xuất cấp độ |
| [`docs/03-yeu-cau-theo-cap-do/`](docs/03-yeu-cau-theo-cap-do/README.md) | Ma trận yêu cầu TCVN 14423:2026 theo 5 cấp, bảng ngưỡng định lượng, ánh xạ NĐ 331 Đ29–30, checklist tự đánh giá cấp 1–5 | Xây dựng phương án ANM, đánh giá khoảng trống |
| [`docs/04-chinh-sach-quy-trinh/`](docs/04-chinh-sach-quy-trinh/README.md) | Quyết định (chủ quản, bộ phận chuyên trách, hội đồng thẩm định, đơn vị vận hành), **Quy chế bảo đảm ANM**, các quy trình (sự cố, rủi ro, đánh giá trước vận hành, yêu cầu của cơ quan chức năng, nhà cung cấp), đào tạo–diễn tập, RACI | Ban hành văn bản nội bộ |
| [`docs/05-nghia-vu-lien-quan/`](docs/05-nghia-vu-lien-quan/README.md) | Nghĩa vụ doanh nghiệp theo NĐ 333 (lưu trữ dữ liệu tại VN, nhật ký, xác thực tài khoản, gỡ nội dung…), bảng mức phạt NĐ 330, giao thoa với bảo vệ DLCN, điều kiện kinh doanh dịch vụ xử lý DLCN | Rà soát nghĩa vụ ngoài phạm vi cấp độ |
| [`docs/06-kiem-tra-bao-cao/`](docs/06-kiem-tra-bao-cao/README.md) | Kiểm tra, đánh giá định kỳ; báo cáo năm (Mẫu 08, hạn 25/12); danh mục hồ sơ, bằng chứng cần lưu | Vận hành thường xuyên, chuẩn bị thanh tra |
| [`docs/07-to-trinh-lanh-dao/`](docs/07-to-trinh-lanh-dao/README.md) | **9 mẫu tờ trình nội bộ** để bộ phận IT/an ninh mạng, pháp chế… trình ban lãnh đạo phê duyệt: chương trình tuân thủ, bộ phận chuyên trách, Quy chế, kinh phí giải pháp kỹ thuật, thuê đánh giá/kiểm thử, Hội đồng thẩm định, đào tạo–diễn tập, bảo vệ DLCN, lưu trữ dữ liệu và nhật ký tại VN; bảng luận cứ (nghĩa vụ – căn cứ – mức phạt – mốc) | Xin chủ trương, nhân lực, ngân sách |
| [`docs/08-bo-mau-cap-1-2/`](docs/08-bo-mau-cap-1-2/README.md) | **Bộ mẫu rút gọn cho HTTT cấp độ 1–2** (doanh nghiệp vừa và nhỏ: email, văn phòng điện tử, kế toán, nhân sự, mạng nội bộ): phiếu sàng lọc, QĐ phân công, Quy chế rút gọn, hồ sơ đề xuất cấp độ gộp một file, Mẫu 01, biên bản thẩm định, QĐ phê duyệt do đơn vị chuyên trách ban hành, quy trình sự cố, kế hoạch năm, bảng tính Excel |
| [`docs/09-ai-vision/`](docs/09-ai-vision/README.md) | **Ngành AI vision** — camera giám sát, nhận diện khuôn mặt, nhận diện biển số cho kiểm soát ra vào, chấm công, điểm danh, bãi xe: bản thảo luận (dữ liệu sinh trắc học, vai trò nhà cung cấp theo mô hình triển khai, nghĩa vụ khách hàng theo tình huống) và **30 mẫu**: tổ chức của nhà cung cấp (QĐ chỉ định nhân sự BVDLCN, chính sách, đề án Giấy chứng nhận, quy trình sự cố, đánh giá tuân thủ AI), hồ sơ sản phẩm, phụ lục xử lý dữ liệu (DPA), bộ công cụ cho khách hàng (biển báo, đồng ý sinh trắc học, DPIA Mẫu 10 điền sẵn, nội quy lao động, lưu trữ–xóa, yêu cầu chủ thể, thông báo sự cố) | Nhà cung cấp giải pháp AI vision và khách hàng triển khai |
| [`en/`](en/README.md) | **Bản hướng dẫn tiếng Anh** (không chính thức, cô đọng) cho doanh nghiệp FDI, tập đoàn mẹ, kiểm toán, tư vấn nước ngoài: tổng quan luật, cấp độ, yêu cầu theo cấp, nghĩa vụ doanh nghiệp, mức phạt, dữ liệu cá nhân, vùng xám, bảng thuật ngữ Việt–Anh. Biểu mẫu nộp cơ quan quản lý giữ tiếng Việt | Người đọc tiếng Anh |
| [`templates/`](templates/README.md) | **Bộ mẫu tải về dùng ngay:** 86 văn bản Word (thể thức NĐ 30/2020, có dữ liệu mẫu tô vàng) và 5 bảng tính Excel (checklist tự đánh giá cấp 1–5, ma trận yêu cầu, sổ đăng ký rủi ro, RACI, bảng tính quản lý ANM cấp 1–2) — sinh tự động từ `docs/` bằng [`tools/`](tools/md2docx/README.md) | Soạn văn bản thực tế, tự đánh giá |
| [`sources/van-ban-goc/`](sources/van-ban-goc/README.md) | Toàn văn các văn bản quy phạm pháp luật để tra cứu | Kiểm tra trích dẫn |

> **Hai trục tổ chức:** `docs/00`–`08` xếp theo **chức năng** (xác định cấp độ, hồ sơ, yêu cầu, chính sách, kiểm tra…). `docs/09` trở đi xếp theo **ngành**. Khi thêm ngành mới, đánh số tiếp (`10`, `11`…) và không trộn vào `00`–`08`.

## Quy trình sử dụng

```mermaid
flowchart LR
    A[Kiểm kê HTTT<br/>01 · phiếu xác định] --> B[Xác định cấp độ<br/>01 · tiêu chí, cây QĐ]
    B --> C[Ban hành QĐ tổ chức<br/>+ Quy chế ANM<br/>04]
    C --> D[Lập hồ sơ đề xuất cấp độ<br/>02 + 03]
    D --> E[Thẩm định → phê duyệt<br/>Mẫu 04–07]
    E --> F[Triển khai phương án<br/>03 · checklist]
    F --> G[Kiểm tra, đánh giá<br/>06]
    G --> H[Báo cáo năm Mẫu 08<br/>trước 25/12]
    H -. rà soát, thay đổi .-> B
```

> **HTTT chỉ ở cấp độ 1–2?** Dùng bộ rút gọn [`docs/08-bo-mau-cap-1-2/`](docs/08-bo-mau-cap-1-2/README.md): đơn vị chuyên trách ANM của tổ chức tự thẩm định và phê duyệt, không cần Mẫu 02–05, 07; một hồ sơ gộp cho nhiều hệ thống.

Quy chế bảo đảm ANM phải được ban hành **trước** khi phê duyệt hồ sơ đề xuất cấp độ (NĐ 331 Đ30.7).

> **Mốc thời gian quan trọng:** hai mốc đã qua: báo cáo năm đầu tiên (**25/12/2026**), phê duyệt cấp độ HTTT đang đầu tư (**31/12/2026**); danh mục ngành nghề có điều kiện mới, dùng để phân cấp 2/3, từ **01/3/2027**; đáp ứng biện pháp theo cấp độ và làm lại thủ tục TMĐT trước **30/6/2027**; Luật An ninh dữ liệu 39/2026 có hiệu lực **01/7/2027**; DN nhỏ hết quyền chọn miễn DPIA sau **31/12/2030**. Đầy đủ (mốc một lần, định kỳ, theo sự kiện): [lộ trình tuân thủ](docs/00-tong-quan/lo-trinh-tuan-thu.md).

Để bắt đầu trong doanh nghiệp, bộ phận IT/an ninh mạng có thể dùng các **mẫu tờ trình** trong [`docs/07-to-trinh-lanh-dao/`](docs/07-to-trinh-lanh-dao/README.md) để xin ban lãnh đạo phê duyệt chủ trương, nhân lực và ngân sách — mỗi tờ trình nêu căn cứ pháp lý, rủi ro và mức phạt nếu không thực hiện.

## Mốc cần nhớ

| Mốc | Nội dung | Căn cứ |
|---|---|---|
| 01/7/2026 | Luật An ninh mạng 116/2025 có hiệu lực | Luật 116 Đ44 |
| 19/8/2026 | NĐ 330, 331, 333 có hiệu lực. Nghĩa vụ theo cấp độ áp dụng từ ngày này, trừ các trường hợp chuyển tiếp | NĐ 331 Đ38; NĐ 330 Đ80; NĐ 333 Đ30 |
| 20/12 hằng năm | Đơn vị chuyên trách ANM và đơn vị vận hành gửi báo cáo cho chủ quản | NĐ 331 Đ35.4.a |
| 25/12 hằng năm | Chủ quản gửi báo cáo năm cho Bộ Công an (kỳ số liệu 15/12 năm trước đến 14/12) | NĐ 331 Đ35.3, 35.4.b |
| ~30/6/2027 **[CẦN ĐỐI CHIẾU cách tính thời hạn]** | Hết thời hạn 12 tháng để bảo đảm điều kiện, biện pháp theo cấp độ (với HTTT đã có cấp độ hoặc đang đầu tư trước 01/7/2026) | Luật 116 Đ45.1; NĐ 331 Đ39.1 |
| ≤ 24h / ≤ 72h | Thông báo ban đầu sự cố nghiêm trọng / báo cáo sự cố cho BCA | NĐ 331 Đ31.2.d |

## Quy ước

- Mọi nghĩa vụ đều kèm trích dẫn điều khoản, dạng `NĐ 331 Đ13.2.a` hoặc `TCVN 14423:2026 mục 5.8`. Chỗ nào chưa chắc chắn được ghi **[CẦN ĐỐI CHIẾU]**.
- Các mẫu dùng placeholder `{{TEN_TO_CHUC}}`, `{{TEN_HE_THONG}}`… Bộ khung không chứa dữ liệu riêng của tổ chức nào.
- **Bản quyền TCVN:** repo này công khai, nên TCVN 14423:2026 chỉ được tóm lược bằng lời riêng, kèm số mục, không chép nguyên văn. Toàn văn tiêu chuẩn không được lưu trong repo (xem `.gitignore`).
- Hồ sơ riêng của từng tổ chức (tên, IP, sơ đồ mạng, nhân sự) nên lưu trong **repo riêng tư**, dựng từ các mẫu trong bộ khung này.

## Cập nhật định kỳ

Văn bản hướng dẫn Luật An ninh mạng và Luật Bảo vệ dữ liệu cá nhân còn đang được ban hành tiếp (thông tư của Bộ Công an về đánh giá rủi ro, giám sát, ứng cứu sự cố…). Vì vậy bộ khung được **rà soát hằng tháng**:

- **Ngày 01 hằng tháng:** rà soát văn bản mới ban hành, sửa đổi, hết hiệu lực và các hướng dẫn chính thức liên quan.
- Kết quả mỗi kỳ được ghi thành báo cáo trong [`docs/00-tong-quan/cap-nhat-dinh-ky/`](docs/00-tong-quan/cap-nhat-dinh-ky/README.md) — kể cả khi không có thay đổi.
- Thay đổi nội dung chỉ được đưa vào khi đã đối chiếu **toàn văn** văn bản; mỗi thay đổi đi qua Pull Request được rà soát trước khi hợp nhất, bộ mẫu Word/Excel được sinh lại theo.
- Muốn nhận thông báo khi có cập nhật: bấm **Watch → Custom → Releases / Pull requests** trên trang repo.

Mỗi tài liệu ghi ngày **đối chiếu văn bản gốc** ở đầu file; nếu ngày đó đã cũ so với văn bản bạn đang áp dụng, hãy kiểm tra [nhật ký cập nhật](docs/00-tong-quan/cap-nhat-dinh-ky/README.md) hoặc báo cho nhóm duy trì.

## Đóng góp ý kiến

Mọi góp ý đều được ghi nhận — đặc biệt từ người đang trực tiếp làm hồ sơ cấp độ, thẩm định hoặc tư vấn pháp lý:

- **Phát hiện văn bản mới, sửa đổi hoặc trích dẫn sai:** mở [Issue "Văn bản mới / trích dẫn"](https://github.com/ldphuong-vn/vn-cyber-compliance/issues/new?template=van-ban-moi-hoac-trich-dan.yml).
- **Góp ý nội dung, mẫu biểu, kinh nghiệm thực tế** (ví dụ cách cơ quan thẩm định đang hiểu một vùng xám): mở [Issue "Góp ý nội dung"](https://github.com/ldphuong-vn/vn-cyber-compliance/issues/new?template=gop-y-noi-dung.yml).
- **Tự sửa trực tiếp:** gửi Pull Request theo hướng dẫn trong [CONTRIBUTING.md](CONTRIBUTING.md).

Người đóng góp được ghi nhận trong mô tả Pull Request, báo cáo cập nhật tháng tương ứng và danh sách [Contributors](https://github.com/ldphuong-vn/vn-cyber-compliance/graphs/contributors) của repo. Vui lòng **không** gửi thông tin nội bộ, dữ liệu cá nhân hay hồ sơ thật của tổ chức vào Issue — repo này công khai.

## Ghi nhận

- Tài trợ và duy trì: **Công ty cổ phần Giải pháp Công nghệ TURBO**.
- Cảm ơn những người đã góp ý, phát hiện lỗi và chia sẻ kinh nghiệm thực tế — xem [Contributors](https://github.com/ldphuong-vn/vn-cyber-compliance/graphs/contributors) và phần ghi nhận trong từng [báo cáo cập nhật tháng](docs/00-tong-quan/cap-nhat-dinh-ky/README.md).
- Bộ khung được xây dựng với sự hỗ trợ của [Claude Code](https://claude.com/claude-code) (Anthropic): nghiên cứu, đối chiếu văn bản, soạn tài liệu và sinh bản Word/Excel. Nội dung đã được rà soát đối chiếu văn bản gốc nhưng không phải ý kiến pháp lý; Anthropic không bảo trợ nội dung này.

## Giấy phép

Apache License 2.0. Xem [LICENSE](LICENSE). Văn bản quy phạm pháp luật trong `sources/` không thuộc đối tượng bảo hộ quyền tác giả.

## Từ khóa tìm kiếm

Bộ khung này dành cho ai đang tìm: **Luật An ninh mạng 2025** (Luật số 116/2025/QH15) · **Nghị định 331/2026/NĐ-CP** bảo vệ an ninh mạng hệ thống thông tin theo cấp độ (thay Nghị định 85/2016) · **Nghị định 333/2026/NĐ-CP** hướng dẫn Luật An ninh mạng · **Nghị định 330/2026/NĐ-CP** xử phạt vi phạm hành chính an ninh mạng và dữ liệu cá nhân · **TCVN 14423:2026** An ninh mạng – Hệ thống thông tin – Yêu cầu cơ bản (thay TCVN 11930:2017) · xác định cấp độ hệ thống thông tin, **hồ sơ đề xuất cấp độ**, thuyết minh phương án bảo đảm an ninh mạng, **quy chế bảo đảm an ninh mạng**, quy trình ứng phó sự cố, báo cáo năm gửi Bộ Công an · **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15**, **Nghị định 356/2025/NĐ-CP**, đánh giá tác động xử lý dữ liệu cá nhân (DPIA), kinh doanh dịch vụ xử lý dữ liệu cá nhân.

*English:* Vietnam cybersecurity law compliance toolkit — information system security levels (Decree 331/2026), cybersecurity requirements by level (TCVN 14423:2026), Word/Excel templates, self-assessment checklists, Vietnam personal data protection law (PDPL, Law 91/2025). **English guide:** [en/README.md](en/README.md) — condensed, unofficial; forms filed with Vietnamese authorities stay in Vietnamese.
