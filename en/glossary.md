# Glossary — Vietnamese–English terminology

> **Status:** v1.0 — approved 28/09/2026. Every page under `en/` uses these renderings consistently.
> **Unofficial translation.** Vietnam has not published official English versions of the laws and decrees cited here. The renderings below are this toolkit's working translations; the Vietnamese texts prevail. Vietnamese definitions and sources: [`docs/00-tong-quan/thuat-ngu.md`](../docs/00-tong-quan/thuat-ngu.md).

Legend: **★** = a translation choice decided by the maintainer in v1.0 (alternatives listed for reference). On first use in a page, Vietnamese-specific terms are followed once by the Vietnamese in italics, because readers will meet them in official documents.

## 1. Legal instruments and citation style

| Vietnamese | English (this toolkit) | Notes |
|---|---|---|
| Luật An ninh mạng số 116/2025/QH15 | **Law on Cybersecurity 2025** (Law No. 116/2025/QH15) | Short form: *Cybersecurity Law 2025*, *Law 116* |
| Nghị định số 330/2026/NĐ-CP | **Decree 330/2026** on administrative penalties for cybersecurity and personal data protection violations | Short: *Decree 330 (Penalties Decree)* |
| Nghị định số 331/2026/NĐ-CP | **Decree 331/2026** on cybersecurity protection of information systems | Short: *Decree 331* |
| Nghị định số 333/2026/NĐ-CP | **Decree 333/2026** detailing the Law on Cybersecurity | Short: *Decree 333* |
| Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 | **Law on Personal Data Protection 2025** (Law No. 91/2025/QH15) — *PDPL* | |
| Nghị định số 356/2025/NĐ-CP | **Decree 356/2025** guiding the PDPL | Replaces Decree 13/2023 |
| Nghị quyết số 22/2026/NQ-CP | **Resolution 22/2026** on simplifying administrative procedures of the Ministry of Public Security | |
| TCVN 14423:2026 | **TCVN 14423:2026** Cybersecurity — Information systems — Basic requirements (national standard) | Keep the code; paraphrase only (copyright) |
| NĐ 85/2016, NĐ 53/2022, Luật 86/2015, Luật 24/2018 | Decree 85/2016 (former security-level regime), Decree 53/2022, Law on Network Information Security 2015, Law on Cybersecurity 2018 | Superseded instruments; Decree 85/2016 and Decree 53/2022 have no express repeal clause [TO VERIFY] — see [01-overview.md](01-overview.md) |
| Văn bản quy phạm pháp luật | legal normative document | |
| Điều / khoản / điểm; viết tắt **Đ18.1.a** | Article / clause / point; written **Art. 18.1(a)** | ★ Alternative: "Art. 18(1)(a)". Adopted: `Art. 18.1(a) Decree 331` — short, close to the Vietnamese pages |
| Phụ lục, Mẫu số 01 | Appendix, Form No. 01 | Forms are described, not translated |
| Hiệu lực thi hành | effective date | |

## 2. Authorities

| Vietnamese | English | Notes |
|---|---|---|
| Bộ Công an (BCA) | **Ministry of Public Security (MPS)** | |
| Cục An ninh mạng và phòng, chống tội phạm sử dụng công nghệ cao (A05) | Department of Cybersecurity and High-Tech Crime Prevention (A05) | Keep "A05" — widely used |
| Lực lượng chuyên trách bảo vệ an ninh mạng | **specialized cybersecurity protection force** (of the MPS / Ministry of National Defence) | |
| Bộ Quốc phòng (BQP) | Ministry of National Defence (MND) | |
| Ban Cơ yếu Chính phủ (BCY) | Government Cipher Committee | |
| Bộ Khoa học và Công nghệ | Ministry of Science and Technology (MOST) | Took over the former Ministry of Information and Communications (MIC) |
| Thủ tướng Chính phủ | Prime Minister | |
| Cơ quan chuyên trách bảo vệ dữ liệu cá nhân | specialized personal data protection agency (MPS) | |

## 3. Core cybersecurity concepts

| Vietnamese | English | Notes |
|---|---|---|
| An ninh mạng (ANM) | **cybersecurity** | |
| An ninh thông tin mạng | network information security | |
| An ninh dữ liệu | data security | |
| Cấp độ rủi ro an ninh dữ liệu | data security risk level | Law 39/2026; separate from "security level" of an information system |
| Chủ quản dữ liệu | data owner | Law 39/2026, Law on Data |
| Mật mã an ninh | security cryptography | New in Law 39/2026; different from civil cryptography |
| An toàn thông tin (mạng) | (network) information security | Term of the former Law 86/2015 regime |
| Không gian mạng | cyberspace | |
| Hệ thống thông tin (HTTT) | **information system (IS)** | Plural "information systems"; avoid "IT system" |
| HTTT quan trọng về an ninh quốc gia | **information system critical to national security** | ★ Alternative: "national-security-critical information system". Keep "Danh mục HTTT quan trọng về ANQG" = *List of information systems critical to national security* |
| An ninh quốc gia (ANQG); trật tự, an toàn xã hội (TTATXH) | national security; social order and safety | |
| Sự cố an ninh mạng | **cybersecurity incident** | |
| Sự cố nghiêm trọng | serious incident | Not defined in the texts |
| Tấn công mạng | cyberattack | |
| Nhật ký hệ thống | **system logs** | |
| Tài khoản số | digital account | |
| Phần mềm độc hại / mã độc | malware | |
| Điểm yếu, lỗ hổng bảo mật | weaknesses, security vulnerabilities | |

## 4. Roles

| Vietnamese | English | Notes |
|---|---|---|
| **Chủ quản hệ thống thông tin** | **★ system owner** | Alternatives: "information system governing body", "managing authority". "System owner" is familiar to ISO/NIST readers; the Vietnamese meaning is the body with direct management authority — for enterprises, the management level that decides the investment (Decree 331 Art. 4.2). First use: "system owner (*chủ quản hệ thống thông tin*)" |
| Người đứng đầu | head of the organization | For companies: typically the General Director / CEO |
| **Đơn vị chuyên trách về an ninh mạng** | **★ designated cybersecurity unit** | Alternatives: "dedicated cybersecurity unit", "cybersecurity function". Internal unit of the system owner; appraises (and for Levels 1–2 approves) dossiers |
| Bộ phận chuyên trách về an ninh mạng | designated cybersecurity team | Team inside the IT / digital transformation unit (Art. 3.3) |
| **Đơn vị vận hành hệ thống thông tin** | **operating unit** (of the information system) | |
| Đơn vị chuyên trách về CNTT / chuyển đổi số | IT / digital transformation unit | |
| Hội đồng thẩm định (độc lập) | (independent) appraisal council | |
| Nhân sự / bộ phận bảo vệ dữ liệu cá nhân | personal data protection staff / function | ≈ DPO, but not identical — note on first use |

## 5. Security levels and classification (Decree 331)

| Vietnamese | English | Notes |
|---|---|---|
| **Cấp độ** (cấp độ an ninh mạng HTTT) | **★ security level** — "Level 1 … Level 5" | Alternatives: "protection level", "classification level". "Security level" matches common usage for the former Decree 85 regime |
| Xác định cấp độ | security level determination | ★ Alternative: "classification" |
| Xác định lại cấp độ | re-determination of the security level | |
| Tiêu chí xác định cấp độ | level criteria | |
| Loại hình HTTT | information system type | (a) internal operations; (b) serving citizens and businesses; (c) information infrastructure; (d) industrial control; (đ) other |
| Dịch vụ trực tuyến | online service | |
| Thông tin công cộng / thông tin riêng / thông tin cá nhân / bí mật nhà nước | public information / private information / personal information / state secrets | "Personal information" (Decree 331) ≠ "personal data" (PDPL) |
| Ngành, nghề đầu tư kinh doanh có điều kiện | conditional business lines (under the Law on Investment) | |
| Mức độ tổn hại | level of harm | |
| Hệ thống điều khiển công nghiệp | industrial control system (ICS) | |
| Khung quản lý rủi ro an ninh mạng | cybersecurity risk management framework | |

## 6. Dossier, procedure and plans

| Vietnamese | English | Notes |
|---|---|---|
| **Hồ sơ đề xuất cấp độ** | **security level proposal dossier** | Short: "level dossier" |
| Thuyết minh tổng quan / đề xuất cấp độ / phương án | general description / level proposal statement / security plan statement | |
| **Phương án bảo đảm an ninh mạng** | **cybersecurity assurance plan** | ★ Alternative: "security plan". Full term on first use, "security plan" afterwards |
| **Thẩm định** | **appraisal** | ★ Alternative: "review", "assessment". "Appraisal" keeps it distinct from *đánh giá* (assessment) and *kiểm tra* (inspection) |
| **Phê duyệt** | **approval** | |
| Ý kiến thẩm định / ý kiến chuyên môn | appraisal opinion / professional opinion | |
| Tờ trình | internal submission (memo seeking approval) | |
| Quyết định | decision | |
| Quy chế bảo đảm an ninh mạng | **cybersecurity regulation** (internal) | ★ Alternative: "cybersecurity policy". "Internal regulation" is closer to the legal nature; mention "≈ information security policy" on first use |
| Quy trình | procedure | |
| Đánh giá rủi ro / quản lý rủi ro | risk assessment / risk management | |
| Đánh giá điều kiện an ninh mạng | cybersecurity readiness assessment (before operation) | |
| Kiểm tra, đánh giá an ninh mạng | cybersecurity inspection and assessment | |
| Tự đánh giá | self-assessment | |
| Kiểm thử xâm nhập | penetration testing | |
| Giám sát an ninh mạng | cybersecurity monitoring | |
| Ứng phó, khắc phục sự cố | incident response and recovery | |
| Diễn tập | (cybersecurity) exercise / drill | |
| Báo cáo định kỳ hằng năm (Mẫu 08) | annual report (Form 08) | |
| Ngày làm việc | working day | |

## 7. Enterprise obligations (Decree 333)

| Vietnamese | English | Notes |
|---|---|---|
| Doanh nghiệp trong nước / nước ngoài | domestic / foreign enterprise | Toolkit reading (inference, no statutory definition): domestic = established under Vietnamese law, incl. FDI companies — see [04-enterprise-obligations.md](04-enterprise-obligations.md) |
| Dịch vụ trên mạng viễn thông, mạng Internet, dịch vụ gia tăng trên không gian mạng | services on telecommunications networks, the Internet and value-added services in cyberspace | |
| Dịch vụ ứng dụng viễn thông | telecommunications application service | |
| Lưu trữ dữ liệu tại Việt Nam | **data localization** (storage of data in Vietnam) | |
| Chi nhánh / văn phòng đại diện | branch / representative office | |
| Người sử dụng dịch vụ | service user | |
| Xác thực tài khoản | account verification | |
| Gỡ bỏ, ngăn chặn thông tin | takedown / blocking of content | |

## 8. Personal data (PDPL, Decree 356)

| Vietnamese | English | Notes |
|---|---|---|
| Dữ liệu cá nhân (DLCN) | personal data | |
| DLCN cơ bản / nhạy cảm | basic / sensitive personal data | |
| Chủ thể DLCN | data subject | |
| Bên kiểm soát / bên xử lý / bên kiểm soát và xử lý / bên thứ ba | controller / processor / controller-processor / third party | |
| Xử lý DLCN | processing of personal data | |
| Hồ sơ đánh giá tác động xử lý DLCN | personal data processing impact assessment dossier (≈ DPIA) | |
| Hồ sơ đánh giá tác động chuyển DLCN xuyên biên giới | cross-border transfer impact assessment dossier (≈ TIA) | |
| Chuyển DLCN xuyên biên giới | cross-border transfer of personal data | |
| Dịch vụ xử lý DLCN | personal data processing service (licensed business) | |
| Khử nhận dạng | de-identification | |
| Vi phạm quy định về bảo vệ DLCN (thông báo 72 giờ) | personal data breach (72-hour notification) | |

## 9. Sanctions

| Vietnamese | English | Notes |
|---|---|---|
| Xử phạt vi phạm hành chính | administrative penalties | |
| Phạt tiền | fine | Amounts in VND; "VND 40–60 million" |
| Hình thức xử phạt bổ sung | additional penalty | |
| Biện pháp khắc phục hậu quả | remedial measure | |
| Mức phạt đối với tổ chức (gấp 2 lần cá nhân) | fine for organizations (twice the individual amount) | Decree 330 Art. 7.1 |
| Doanh thu | revenue (turnover) | "1–5% of revenue in Vietnam" |

## 10. Toolkit conventions

| Vietnamese | English | Notes |
|---|---|---|
| [CẦN ĐỐI CHIẾU] | **[TO VERIFY]** | Marks readings not yet confirmed by official guidance |
| Vùng xám / điểm cần đối chiếu | gray areas / points to verify | |
| Dữ liệu mẫu (mô phỏng) | sample data (simulated) | |
| Bộ khung | toolkit | |
| Bộ mẫu cấp 1–2 | Level 1–2 toolkit | |

## Decisions (★) — adopted in v1.0

| # | Term | Adopted | Alternatives considered |
|---|---|---|---|
| 1 | Cấp độ | security level (Level 1–5) | protection level; classification level |
| 2 | Chủ quản HTTT | system owner | information system governing body; managing authority |
| 3 | Đơn vị chuyên trách về ANM | designated cybersecurity unit | dedicated cybersecurity unit; cybersecurity function |
| 4 | Thẩm định | appraisal | review; assessment |
| 5 | Phương án bảo đảm ANM | cybersecurity assurance plan (short: security plan) | security plan; protection plan |
| 6 | Quy chế bảo đảm ANM | cybersecurity regulation (internal) | cybersecurity policy |
| 7 | HTTT quan trọng về ANQG | information system critical to national security | national-security-critical information system |
| 8 | Xác định cấp độ | security level determination | classification |
| 9 | Citation style Đ18.1.a | Art. 18.1(a) Decree 331 | Art. 18(1)(a) of Decree 331 |
