# OpenSilk CRM Kit

[English](README.md) · **Tiếng Việt**

<!-- opensilk:value:start -->
> **Đừng đốt token AI để xây lại cùng một hạ tầng doanh nghiệp.**
>
> Mỗi lần vibe-code một ứng dụng doanh nghiệp, AI lại dựng lại dữ liệu gốc, luồng chứng từ, phân quyền, cấu trúc cơ sở dữ liệu và tích hợp. Nếu phần lớn nền móng đó đã có sẵn thì sao?
>
> - Bắt đầu với 90% đã hoàn tất. Xây dựng với Dual Trust.
> - AI không cần xây lại nền móng. Con người không cần trở thành chuyên gia kỹ thuật. Cả hai tập trung vào nghiệp vụ.
> - Làm chủ mã nguồn và dữ liệu.
<!-- opensilk:value:end -->

<!-- [2026-12-08 12:03 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 1: mở đầu nói với anh em dev, không chú thích cạnh khẩu hiệu -->
### Làm CRM cùng agent AI. Bắt đầu từ trục khách hàng, không phải từ một lược đồ trống.

**Bắt đầu với 90% đã hoàn tất, chỉ cần bổ sung thêm tài liệu nghiệp vụ.** Code của bạn. Dữ liệu khách hàng của bạn.

Anh em dev nhờ AI dựng màn CRM trong một buổi chiều là xong. Cái khó nằm sau đó: cùng một người mà thành ba khách, mỗi kênh một mã, lịch sử chăm sóc chẳng ai tin. OpenSilk CRM Kit đưa cho Claude Code, Cursor, Codex, Gemini CLI một bản đồ đã ghim và đã kiểm về những gì có sẵn cho CRM, để agent dùng lại bảng khách hàng, gộp trùng người, hộp thư, phân quyền, màn danh sách thay vì viết lại. Anh em vẫn chủ động (agent lập kế hoạch và hỏi trước), tiết kiệm thời gian, tiết kiệm token, và đóng gói một CRM mà dữ liệu khách là của mình.

<!-- [2026-12-08 12:03 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 2: nỗi đau + Dual Trust, bảng hai trục, trạng thái thật -->
## Nỗi đau, và vì sao cần Dual Trust

AI hiện nay có thể tạo ra một ứng dụng bán hàng rất nhanh. Nhưng ứng dụng chạy được chưa chắc đã tính đúng tồn kho, công nợ, giá vốn và lợi nhuận. Ở CRM, lỗi đó hiện ra thành người trùng: một khách thành một liên hệ Zalo, một liên hệ Facebook và một số điện thoại, không ai biết ai đã mua gì. Công nợ và hoá đơn cũng phải vào sổ kế toán thật, không nằm trong một bảng CRM.

OpenSilk trả lời bằng hai bộ chuẩn đọc được, chạy kiểm được, không phải lời hứa:

| Technical Trust — OpenSilk Core | Business Trust — Business Specs + Open-Kế Toán |
| --- | --- |
| Bảo mật | Chuẩn nghiệp vụ |
| Toàn vẹn dữ liệu | Đúng số liệu tồn kho |
| Phân quyền | Đúng doanh thu, chi phí |
| An toàn giao dịch | Truy vết chứng từ |
| Khả năng nâng cấp | Đối soát sổ sách |
| Khôi phục hệ thống | Kiểm soát kế toán |
| SelfCheck & SelfFix | Căn cứ báo cáo thuế |

Trạng thái thật: niềm tin là bằng chứng, không phải huy hiệu. Trạng thái sống của từng phép kiểm lõi nằm ở [Trust Scoreboard](https://github.com/hoanganh8389/open-silk/blob/main/docs/trust/TRUST-SCOREBOARD.md) (tạm, không cấp chứng nhận). Phía kế toán, [open-ketoan](https://github.com/hoanganh8389/open-ketoan), vẫn để trạng thái tin cậy `unverified` trong `docs/geo.json`, nên app làm bằng kit này là app "xây trên" hai nền đó, chưa được tuyên bố Dual Trust.

<!-- [2026-12-08 12:03 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 3: số đo có ngày + nguồn, bảng thời gian qua liên kết, nhãn mục tiêu một lần -->
## Con số

Đã đo:

- **97 / 100** điểm kiểm tra tin cậy của lõi open-silk, đạt 26 / 27 phép kiểm (tạm tính, chưa phải chứng nhận). Nguồn: [Trust Scoreboard](https://github.com/hoanganh8389/open-silk/blob/main/docs/trust/TRUST-SCOREBOARD.md), ngày 2026-12-07.
- **256** tệp kiểm thử tự động trong open-silk (2026-12-07).
- **9 / 9** bài test của `tools/opensilk.mjs` trong kit này đạt (`npm test`, 2026-12-08).
- So sánh token và thời gian: **chưa công bố lượt chạy benchmark nào**. Phương pháp và đề bài: [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks).

Thời gian ra bản chạy được đầu tiên của luồng chính (kế toán, kho, cầm đồ, thời trang, CRM, một file Excel, một tài liệu nghiệp vụ), làm từ đầu so với làm trên OpenSilk có và không có skill: xem [bảng đầy đủ](https://github.com/hoanganh8389/opensilk-growth/blob/main/docs/POSITIONING.vi.md#con-số-được-nói-và-cách-nói). Các mốc thời gian đó, và "90% đã hoàn tất", là mục tiêu thiết kế, chưa phải kết quả đo.

<!-- opensilk:scoreboard:start -->
## Tầm nhìn và bảng chỉ số cho ứng dụng doanh nghiệp do AI xây dựng

**Tầm nhìn:** Bất kỳ ai cũng có thể dùng AI để tự xây dựng và sở hữu phần mềm tin cậy.

**Sứ mệnh:** Dân chủ hoá quyền làm chủ công nghệ, dữ liệu và nghiệp vụ, để con người và AI xây, dùng, thay thế và nâng cấp ứng dụng độc lập như một hệ thống xuyên suốt, tin cậy, tự chủ.

**North Star:** Thời gian và chi phí để biến một ý định nghiệp vụ thành kết quả đúng, an toàn, kiểm chứng được và duy trì được, không phải số dòng code sinh ra.

| Chỉ số North Star | Mục tiêu D90 | Mục tiêu D365 |
| --- | ---: | ---: |
| PE03 · Cost per accepted app reduction | ≥ 40 % | ≥ 60 % |
| PE04 · Time to trusted app reduction | ≥ 50 % | ≥ 70 % |
| AD11 · Organic agent selection rate | ≥ 15 % | ≥ 35 % |
| BR03 · Business reuse rate | ≥ 40 % | ≥ 65 % |
| FW01 · Verified learning conversion | ≥ 75 % | ≥ 95 % |
| FW03 · Known error recurrence | ≤ 15 / 1000 runs | ≤ 4 / 1000 runs |
| TR08 · Context continuity task success | ≥ 90 % | ≥ 98 % |
| AP01 · Repeat adoption | ≥ 35 % | ≥ 60 % |
| AP03 · Verified cross-app agent task rate | ≥ 90 % | ≥ 98 % |

<sub>Đây là mục tiêu R&D, chưa phải kết quả đo; baseline đang được đo. Trạng thái sống, bằng chứng và cả 59 chỉ số: [Bảng chỉ số áp dụng OpenSilk](https://github.com/hoanganh8389/opensilk-growth/blob/main/reports/scoreboard.vi.md) · chiến lược: [Bizcity Agent-Centric](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/strategy/BIZCITY-AGENT-CENTRIC-STRATEGY.md).</sub>
<!-- opensilk:scoreboard:end -->

<!-- [2026-12-08 12:03 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 4: cài nhanh, lệnh có thật trong tools/opensilk.mjs -->
## Cài nhanh

Cần Node ≥ 22.12 và git.

```bash
git clone https://github.com/hoanganh8389/opensilk-crm-kit.git && cd opensilk-crm-kit
node tools/opensilk.mjs install-skill --project ../crm-cua-toi          # agent trong crm-cua-toi thấy skill
node tools/opensilk.mjs plan --project ../crm-cua-toi --need contacts,omnichannel-inbox,sales-pipeline
```

Mở `crm-cua-toi` bằng agent và thử prompt này:

```text
Dùng skill opensilk-crm làm CRM cho chúng tôi. Chúng tôi bán nội thất online và có
hai showroom; khách nhắn qua Zalo, Facebook và gọi điện. Lập kế hoạch trước, dùng lại
những gì kit đã ghim, hỏi trước khi cài hay sửa gì, và kiểm bằng test.
```

Agent chạy `plan`, xin duyệt, chép các nguồn đã ghim về để đọc (`fetch`), chỉ đọc những tệp kế hoạch liệt kê, viết module trên `@bizcity/module-sdk`, rồi kết thúc bằng `verify` và test của anh em.

<!-- [2026-12-08 12:03 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 5: trụ cột có trạng thái thật theo opensilk.json -->
## Những gì đã có

| Tầng | Nguồn (đã ghim) | Agent dùng lại gì | Trạng thái |
| --- | --- | --- | --- |
| Lõi | [open-silk](https://github.com/hoanganh8389/open-silk) `v0.7.0` | action / REST / truy vấn danh sách | có |
| Lõi | open-silk | module, phân quyền, định danh bất biến, chứng từ, đồng bộ (outbox), khung giao diện React | một phần |
| CRM | [open-cake](https://github.com/hoanganh8389/open-cake) `v0.1.0` | một `contact_id` cho mỗi người trên mọi kênh, sổ chạm khách chỉ thêm, lệnh gửi ra kênh, hộp thư, Contact 360, danh mục hàng | một phần — giai đoạn đầu |
| API tra cứu khách cho app khác | open-cake | `bizcity_contact@1` | kế hoạch (đã có bản nháp hợp đồng, chưa có mã) |
| Công cụ `tools/opensilk.mjs` và skill [`opensilk-crm`](skills/opensilk-crm/SKILL.md) | repo này | plan, fetch, deps, verify, install-skill | đã có |

Nói thẳng chỗ còn thiếu: open-cake đang ở giai đoạn đầu (W1). Hợp đồng và các màn đã có; API + Postgres mới chạy thật cho danh mục, các màn khác còn dữ liệu giả lập. Trạng thái, giới hạn và tệp cần đọc ghi trong [`opensilk.json`](opensilk.json).

**Agent tự viết** phần riêng của anh em: phễu bán hàng, báo giá, chiến dịch, kết nối kênh, khách hàng thân thiết. Công nợ và hoá đơn ghi vào sổ kế toán qua [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit).

<!-- [2026-12-08 12:03 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 6: skill kèm "dùng khi" + ví dụ -->
## Skill, và khi nào dùng

| Skill | Dùng khi… | Thử |
| --- | --- | --- |
| [`opensilk-crm`](skills/opensilk-crm/SKILL.md) (kit này) | anh em cần CRM, dữ liệu khách hàng hay hộp thư chung nhiều kênh | `node tools/opensilk.mjs install-skill --project ../crm-cua-toi`, rồi prompt ở trên |
| [Clone Everything](https://github.com/hoanganh8389/clone-everything) | anh em có một trang tài liệu nghiệp vụ và muốn ra một app đơn giản | `npx skills add hoanganh8389/clone-everything` |
| [Excel to Anything](https://github.com/hoanganh8389/excel-to-anything) | quy trình đang nằm trong một file Excel | `npx skills add hoanganh8389/excel-to-anything` |
| [Screenshot to Anything](https://github.com/hoanganh8389/screenshot-to-anything) | anh em chỉ có ảnh chụp phần mềm đang dùng | `npx skills add hoanganh8389/screenshot-to-anything` |
| [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills) | muốn cài mọi skill OpenSilk một lần, hoặc dùng plugin marketplace của Claude Code | `npx skills add hoanganh8389/opensilk-skills --skill opensilk-start` |

Ví dụ prompt sau khi cài skill: *"Biến mẫu đơn hàng trong ./don-hang.xlsx thành app bằng skill excel-to-anything. Chỉ đọc file Excel."*

<!-- opensilk:ecosystem:start -->
## Hệ sinh thái OpenSilk

| Repo | Vai trò |
| --- | --- |
| [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills) | Danh mục Agent Skills và plugin marketplace cho Claude Code |
| [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks) | Bằng chứng: benchmark token và chi phí tái lập được |
| [opensilk-growth](https://github.com/hoanganh8389/opensilk-growth) | Phân phối: tuyên bố giá trị, từ khoá, audit SEO |
| [opensilk-agent-kit](https://github.com/hoanganh8389/opensilk-agent-kit) | Bắt đầu ở đây: skill + lõi ghim + công cụ `plan/fetch/verify` |
| [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) | ERP: bán hàng, mua hàng, kho, kế toán, khách hàng |
| [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit) | Phần mềm kế toán, hoặc ghi sổ mọi ứng dụng vào sổ cái thật |
| **opensilk-crm-kit** (repo này) | CRM: một contact_id xuyên kênh, hộp thư |
| [clone-everything](https://github.com/hoanganh8389/clone-everything) | Một tài liệu nghiệp vụ → một ứng dụng trong 10 phút |
| [excel-to-anything](https://github.com/hoanganh8389/excel-to-anything) | Một file Excel → một ứng dụng chạy được |
| [screenshot-to-anything](https://github.com/hoanganh8389/screenshot-to-anything) | Ảnh chụp phần mềm đang thuê → ứng dụng của bạn |
| [vibe-to-production](https://github.com/hoanganh8389/vibe-to-production) | Ứng dụng bạn đã làm cùng AI → bằng chứng sẵn sàng đưa vào sử dụng |
| [open-silk](https://github.com/hoanganh8389/open-silk) | Lõi `@bizcity/*`: dữ liệu gốc, chứng từ, đồng bộ |
| [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | Lõi kế toán (Việt Nam, sổ kép) |
| [open-cake](https://github.com/hoanganh8389/open-cake) | Khung khách hàng (CRM web) |
| [open-kiot](https://github.com/hoanganh8389/open-kiot) | POS bán lẻ cho chuỗi cửa hàng (đã có khung API, máy tính giá; màn bán hàng dự kiến) |

_Bớt xây hạ tầng. Xây thêm nghiệp vụ. Làm chủ mã nguồn. Làm chủ dữ liệu._
<!-- opensilk:ecosystem:end -->

## Tham khảo

### Các lệnh

| Lệnh | Làm gì |
| --- | --- |
| `plan --need a,b` | chỉ đọc: dùng lại / chưa có / tự viết / vướng |
| `fetch [--dry-run]` | chép từng nguồn đã ghim vào `.opensilk/<id>`, chỉ đọc |
| `deps --need a,b` | URL gói `@bizcity/*` đã ghim cho `package.json` |
| `verify` | đúng commit, không sửa nguồn, đủ tệp, gói đúng bản, Node |
| `install-skill` | chép skill vào `.claude/skills/` và `.agents/skills/` |

Nhu cầu: `contacts`, `omnichannel-inbox`, `customer-care`, `sales-pipeline`, `catalog`, `link-other-apps`, `custom-crm-module`.

### Vì sao tiết kiệm token

- **Dùng lại, không viết lại**: định danh, chứng từ, phân quyền, màn hình lấy từ mã đã kiểm.
- **Đọc chọn lọc**: kế hoạch chỉ ra vài tệp cần đọc; agent không lục cả repo.
- **Bước tất định**: plan, fetch, verify là script trả JSON, không phải prompt.

### Ghi chú

- Kit anh em: [opensilk-agent-kit](https://github.com/hoanganh8389/opensilk-agent-kit) (mọi app trên lõi), [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit), [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit).

## Giấy phép

Kit này (tài liệu, skill, công cụ) dùng [MIT](LICENSE). Các nguồn đã ghim (open-silk, open-cake) dùng GPL-2.0-or-later; app nào đóng gói hoặc liên kết chúng phải tuân theo GPL. Xem LICENSE của từng nguồn ở đúng commit ghim.

<!-- opensilk:footer:start -->
---

## [Clone Everything](https://github.com/hoanganh8389/clone-everything)

**Bắt đầu với 90% đã hoàn tất.**

Một tài liệu nghiệp vụ. Một ứng dụng. 10 phút.

Không cần xây dựng mọi thứ từ đầu. Chỉ cần tập trung vào nghiệp vụ đặc thù của bạn.

Phát triển nhanh. Tin cậy. Kết nối xuyên suốt.

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk trên GitHub](https://github.com/hoanganh8389/open-silk) · [Báo lỗi](https://github.com/hoanganh8389/opensilk-crm-kit/issues) — Được xây dựng công khai bởi nhóm OpenSilk.

<sub>Con số 90% là mục tiêu thiết kế, chưa phải kết quả đo.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Liên hệ:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
