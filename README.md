# OpenSilk CRM Kit

**English** · [Tiếng Việt](README.vi.md)

<!-- opensilk:value:start -->
> **Stop wasting AI tokens rebuilding the same business infrastructure.**
>
> Every time we vibe-code a business application, AI tends to rebuild master data, document workflows, permissions, database structures and integrations. What if most of that foundation was already available?
>
> - Start with 90% done. Build with Dual Trust.
> - AI does not rebuild the foundation. People do not need to become technical experts. Both focus on the business.
> - Own your code and your data.
>
> <sub>The 90% figure is a design target, not a measured result. Actual results depend on scope and implementation. Proof: [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks).</sub>
<!-- opensilk:value:end -->

### Build a CRM with your AI agent. Start from a customer spine, not a blank schema.

**Start with 90% done. Just add your business document.** Own your code. Own your customer data.

OpenSilk CRM Kit gives Claude Code, Cursor, Codex, Gemini CLI and other coding agents a pinned, verified map of what already exists for CRM work, so they reuse it instead of regenerating contacts tables, identity merging, inboxes, permissions and list screens.

> **Design target, not a measured result.** "Start with 90% done" is the goal for comparable workflows where most of the CRM foundation is reused. We will publish reproducible benchmarks; until then, treat it as a target. Results depend on scope and implementation.

## What your agent reuses

| Layer | Source (pinned) | What it gives you | Status |
| --- | --- | --- | --- |
| Core | [open-silk](https://github.com/hoanganh8389/open-silk) `v0.7.0` | modules, actions / REST / list queries, permissions, immutable identities, business documents, React shell | available / partial |
| CRM | [open-cake](https://github.com/hoanganh8389/open-cake) | one `contact_id` per person across every channel, append-only touch log, inbox, Contact 360, catalog | partial — early stage |
| Contact lookup API for other apps | open-cake | `bizcity_contact@1` | planned (contract drafted, no code yet) |

The kit is honest about gaps: open-cake is early stage (contracts and screens exist; the API + Postgres runs for the catalog, other screens still use mock data). Exact status, limits and the files to read are in [`opensilk.json`](opensilk.json).

**Your agent builds** what is specific to you: sales pipeline, quotes, campaigns, channel connectors, loyalty. Receivables and invoices go to a ledger via [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit).

## Quick start

Requires Node ≥ 22.12 and git.

```bash
git clone https://github.com/hoanganh8389/opensilk-crm-kit.git
cd opensilk-crm-kit
node tools/opensilk.mjs install-skill --project ../my-crm          # your agent in my-crm now finds the skill
node tools/opensilk.mjs plan --project ../my-crm --need contacts,omnichannel-inbox,sales-pipeline
```

Then open `my-crm` in your coding agent and ask:

```text
Build our CRM with the opensilk-crm skill. We sell furniture online and in two
showrooms; customers reach us by chat and phone. Plan first, reuse what the kit
pins, ask before installing or changing anything, and verify with tests.
```

The agent runs `plan`, asks for approval, vendors the pinned sources read-only (`fetch`), reads only the files the plan lists, builds your modules on `@bizcity/module-sdk`, and finishes with `verify` plus your tests.

| Command | Does |
| --- | --- |
| `plan --need a,b` | read-only: reuse vs not-yet-available vs custom work vs blockers |
| `fetch [--dry-run]` | vendor each pinned source read-only into `.opensilk/<id>` |
| `deps --need a,b` | pinned `@bizcity/*` release URLs for `package.json` |
| `verify` | pinned commits, no local edits, registry paths, pinned deps, Node version |
| `install-skill` | copy the skill into `.claude/skills/` and `.agents/skills/` |

Needs: `contacts`, `omnichannel-inbox`, `customer-care`, `sales-pipeline`, `catalog`, `link-other-apps`, `custom-crm-module`.

## Why it saves tokens

- **Reuse, not regeneration**: identity, documents, permissions and screens come from tested code.
- **Selective context**: the plan lists the few files to read; the agent does not crawl repositories.
- **Deterministic steps**: plan, fetch and verify are scripts with JSON output, not prompts.

## Notes

- Source documentation is partly in Vietnamese; agents read it fine and answer in your language. English docs for the sources are on the roadmap.
- Sibling kits: [opensilk-agent-kit](https://github.com/hoanganh8389/opensilk-agent-kit) (any business app on the core), [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit), [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit).

<!-- opensilk:scoreboard:start -->
## Vision and scoreboard for AI-built business applications

**Vision:** Anyone can build and own trustworthy software with AI.

**Mission:** Democratize ownership of technology, data and business operations, so people and AI can build, use, replace and upgrade applications independently as one continuous, trusted, self-owned system.

**North Star:** Time and cost to turn a business intent into a correct, safe, verifiable and maintainable result, not lines of code generated.

| North Star metric | D90 target | D365 target |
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

<sub>These are R&D targets, not measured results; baselines are being measured. Live status, evidence and all 59 metrics: [OpenSilk Agent Adoption Scoreboard](https://github.com/hoanganh8389/opensilk-growth/blob/main/reports/scoreboard.md) · strategy: [Bizcity Agent-Centric](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/strategy/BIZCITY-AGENT-CENTRIC-STRATEGY.md).</sub>
<!-- opensilk:scoreboard:end -->

<!-- opensilk:ecosystem:start -->
## OpenSilk ecosystem

| Repo | Role |
| --- | --- |
| [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills) | Agent Skills catalog and Claude Code plugin marketplace |
| [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks) | Proof: reproducible token and cost benchmarks |
| [opensilk-growth](https://github.com/hoanganh8389/opensilk-growth) | Distribution: value statement, keywords, SEO audit |
| [opensilk-agent-kit](https://github.com/hoanganh8389/opensilk-agent-kit) | Start here: skills + pinned core + `plan/fetch/verify` tool |
| [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) | ERP: sales, purchasing, inventory, accounting, customers |
| [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit) | Accounting software, or post any app to a real ledger |
| **opensilk-crm-kit** (this repo) | CRM: one contact_id across channels, inbox |
| [clone-everything](https://github.com/hoanganh8389/clone-everything) | One business document → one app in 10 minutes |
| [excel-to-anything](https://github.com/hoanganh8389/excel-to-anything) | One Excel → one working app |
| [vibe-to-production](https://github.com/hoanganh8389/vibe-to-production) | The app you built with AI → evidence it is ready for production |
| [open-silk](https://github.com/hoanganh8389/open-silk) | Core runtime `@bizcity/*`: master data, documents, sync |
| [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | Accounting engine (Vietnam, double-entry ledger) |
| [open-cake](https://github.com/hoanganh8389/open-cake) | Customer framework (web CRM) |
| [open-kiot](https://github.com/hoanganh8389/open-kiot) | Retail POS for store chains (P0: design, no code yet) |

_Build less infrastructure. Build more business. Own your code. Own your data._
<!-- opensilk:ecosystem:end -->

## License

This kit (docs, skills, tools) is [MIT](LICENSE). The pinned sources (open-silk, open-cake) are GPL-2.0-or-later; an application that bundles or links them must comply with the GPL. Check each source's LICENSE at the pinned commit.

<!-- opensilk:footer:start -->
---

## [Clone Everything](https://github.com/hoanganh8389/clone-everything)

**Start with 90% done.**

One Business Document. One App. 10 Minutes.

- 90% of the foundation is ready.
- Focus on your unique business logic.
- Build with trust.
- Connect applications by design.
- Own your code. Own your data.

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk on GitHub](https://github.com/hoanganh8389/open-silk) · [Report an issue](https://github.com/hoanganh8389/opensilk-crm-kit/issues) — Built in the open by the OpenSilk maintainers.

<sub>The 90% figure is a design target, not a measured result.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Contact:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
