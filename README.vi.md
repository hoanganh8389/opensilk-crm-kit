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
>
> <sub>Con số 90% là mục tiêu thiết kế, chưa phải kết quả đo. Bằng chứng: [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks).</sub>
<!-- opensilk:value:end -->

### Làm CRM cùng agent AI. Bắt đầu từ trục khách hàng, không phải từ một lược đồ trống.

**Bắt đầu với 90% đã hoàn tất, chỉ cần bổ sung thêm tài liệu nghiệp vụ.** Code của bạn. Dữ liệu khách hàng của bạn.

OpenSilk CRM Kit đưa cho Claude Code, Cursor, Codex, Gemini CLI và các agent lập trình khác một bản đồ đã ghim và đã kiểm về những gì có sẵn cho CRM, để agent dùng lại thay vì viết lại bảng khách hàng, gộp trùng người, hộp thư, phân quyền và màn danh sách.

> **Mục tiêu thiết kế, chưa phải số đo.** "Bắt đầu với 90% đã hoàn tất" là mục tiêu cho quy trình tương đương khi phần lớn nền CRM được dùng lại. Chúng tôi sẽ công bố benchmark có thể chạy lại.

## Agent dùng lại những gì

| Tầng | Nguồn (đã ghim) | Có gì | Trạng thái |
| --- | --- | --- | --- |
| Lõi | [open-silk](https://github.com/hoanganh8389/open-silk) `v0.7.0` | module, action / REST / truy vấn danh sách, phân quyền, định danh bất biến, chứng từ, khung giao diện React | có / một phần |
| CRM | [open-cake](https://github.com/hoanganh8389/open-cake) | một `contact_id` cho mỗi người trên mọi kênh, sổ chạm khách chỉ thêm, hộp thư, Contact 360, danh mục hàng | một phần — giai đoạn đầu |
| API tra cứu khách cho app khác | open-cake | `bizcity_contact@1` | kế hoạch (đã có bản nháp hợp đồng, chưa có mã) |

Nói thẳng chỗ còn thiếu: open-cake đang ở giai đoạn đầu (W1). Hợp đồng và các màn đã có; API + Postgres mới chạy thật cho danh mục, các màn khác còn dữ liệu giả lập. Trạng thái, giới hạn và tệp cần đọc ghi trong [`opensilk.json`](opensilk.json).

**Agent tự viết** phần riêng của bạn: phễu bán hàng, báo giá, chiến dịch, kết nối kênh, khách hàng thân thiết. Công nợ và hoá đơn ghi vào sổ kế toán qua [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit).

## Bắt đầu nhanh

Cần Node ≥ 22.12 và git.

```bash
git clone https://github.com/hoanganh8389/opensilk-crm-kit.git
cd opensilk-crm-kit
node tools/opensilk.mjs install-skill --project ../crm-cua-toi          # agent trong crm-cua-toi thấy skill
node tools/opensilk.mjs plan --project ../crm-cua-toi --need contacts,omnichannel-inbox,sales-pipeline
```

Mở `crm-cua-toi` bằng agent và nói:

```text
Dùng skill opensilk-crm làm CRM cho chúng tôi. Chúng tôi bán nội thất online và có
hai showroom; khách nhắn qua Zalo, Facebook và gọi điện. Lập kế hoạch trước, dùng lại
những gì kit đã ghim, hỏi trước khi cài hay sửa gì, và kiểm bằng test.
```

Agent chạy `plan`, xin duyệt, chép các nguồn đã ghim về để đọc (`fetch`), chỉ đọc những tệp kế hoạch liệt kê, viết module trên `@bizcity/module-sdk`, rồi kết thúc bằng `verify` và test của bạn.

| Lệnh | Làm gì |
| --- | --- |
| `plan --need a,b` | chỉ đọc: dùng lại / chưa có / tự viết / vướng |
| `fetch [--dry-run]` | chép từng nguồn đã ghim vào `.opensilk/<id>`, chỉ đọc |
| `deps --need a,b` | URL gói `@bizcity/*` đã ghim cho `package.json` |
| `verify` | đúng commit, không sửa nguồn, đủ tệp, gói đúng bản, Node |
| `install-skill` | chép skill vào `.claude/skills/` và `.agents/skills/` |

Nhu cầu: `contacts`, `omnichannel-inbox`, `customer-care`, `sales-pipeline`, `catalog`, `link-other-apps`, `custom-crm-module`.

## Vì sao tiết kiệm token

- **Dùng lại, không viết lại**: định danh, chứng từ, phân quyền, màn hình lấy từ mã đã kiểm.
- **Đọc chọn lọc**: kế hoạch chỉ ra vài tệp cần đọc; agent không lục cả repo.
- **Bước tất định**: plan, fetch, verify là script trả JSON, không phải prompt.

## Ghi chú

- Kit anh em: [opensilk-agent-kit](https://github.com/hoanganh8389/opensilk-agent-kit) (mọi app trên lõi), [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit), [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit).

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
| [vibe-to-production](https://github.com/hoanganh8389/vibe-to-production) | Ứng dụng bạn đã làm cùng AI → bằng chứng sẵn sàng đưa vào sử dụng |
| [open-silk](https://github.com/hoanganh8389/open-silk) | Lõi `@bizcity/*`: dữ liệu gốc, chứng từ, đồng bộ |
| [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | Lõi kế toán (Việt Nam, sổ kép) |
| [open-cake](https://github.com/hoanganh8389/open-cake) | Khung khách hàng (CRM web) |
| [open-kiot](https://github.com/hoanganh8389/open-kiot) | POS bán lẻ cho chuỗi cửa hàng (P0: thiết kế, chưa có mã) |

_Bớt xây hạ tầng. Xây thêm nghiệp vụ. Làm chủ mã nguồn. Làm chủ dữ liệu._
<!-- opensilk:ecosystem:end -->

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
