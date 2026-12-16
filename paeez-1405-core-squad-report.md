# Core Squad (`اسکواد هسته`) — Paeez 1405 Executive & Technical Report

**Reporting Window:** Paeez (`پاییز ۱۴۰۵` · ۱ مهر – ۲۴ آذر ۱۴۰۵ · `2026-09-23` to `2026-12-15`)  
**Organization & Unit:** تجارت شایان فعال (`سیناپس`) — `اسکواد هسته` (Org Unit Code `5-1`)  
**Technical Lead:** امین علیزاده (`لید فنی اسکواد هسته`)  
**Verified Sources:**  
- **GitLab:** `https://git.tejaratshayan.com/dashboard/projects` (52 accessible repositories scanned; 16 active team repos)  
- **Jira:** `https://icare.tejaratshayan.com/secure/RapidBoard.jspa?rapidView=46&useStoredSettings=true` (Board 46 `Support team`, projects `SD` + `SP`)  
- **Synup OKR:** `https://synup.ir/okr` (Period: `سال ۱۴۰۵`, Visibility: `همه همکاران`)

---

## Executive Summary & Headline KPIs

| Dimension | Headline Metric | Detailed Scope |
| :--- | :--- | :--- |
| **Team Coverage** | **7 / 7 Members** | امین علیزاده، حسین محمدی، کیارش ملاغلام شاهرودی، سجاد ثروت جو، بهزاد شفیعی، امیرمحمود کنگرلو، محمد میرزایی |
| **GitLab Footprint** | **16 / 52 Active Repos** | 6 product tracks (30 repos inactive pre-Sep 23 skipped; 6 active repos with 0 Core Squad commits excluded) |
| **Core Servicing (`scf-all`)** | **1,088 Team Commits** | Contributed across 6 developers (non-squad commits excluded) |
| **Platform & Product Tracks** | **~1,430+ Unique Commits** | SCF Core & eBoE (~800+ deduped across 9 repos), Eco-Trade (474), EcoTrust (82), Orbiter (63), Kudora (11) |
| **Jira Paeez Volume (`SD` + `SP`)** | **1,825 Issues** | 791 on Board 46 (`SD`) + 1,034 in Engineering/Ecotam 3 (`SP`) across بهزاد، محمد، و امیرمحمود |
| **Jira Completion Rate** | **1,615 / 1,825 (88.5%)** | Done/Closed: بهزاد (1,007 · 92.8%), محمد (413 · 85.7%), امیرمحمود (195 · 75.6%) |
| **Synup OKR Alignment** | **17 / 17 Objectives (100%)** | **7 Unit (`واحد`)** + **10 Individual (`فردی`)** — all verified **`۱۰۰٪` (`۱۷ در مسیر`)** |

---

## Visual Analytics (Mermaid Charts)

### 1. GitLab Commits by Core Squad Member

```mermaid
xychart-beta
    title "GitLab Commits by Member (Sep 23 - Dec 15, 2026)"
    x-axis ["Amin (~1000+)", "Hossein", "Kiarash", "Sajjad", "Behzad", "AmirMahmood", "Mohammad"]
    y-axis "Unique Commits" 0 --> 1100
    bar [1000, 713, 376, 264, 82, 59, 0]
```

### 2. GitLab Team Commits by Product Track

```mermaid
xychart-beta
    title "GitLab Commits by Product Track (16 Active Repos)"
    x-axis ["scf-all", "SCF Core / eBoE", "Eco-Trade", "EcoTrust", "Orbiter", "Kudora"]
    y-axis "Team Commits" 0 --> 1200
    bar [1088, 800, 474, 82, 63, 11]
```

### 3. Jira Operations & Support: Total vs. Done/Closed (`SD` + `SP`)

```mermaid
xychart-beta
    title "Jira Paeez Issues: Total vs Done/Closed"
    x-axis ["Behzad Total", "Behzad Done", "Mohammad Total", "Mohammad Done", "AmirMahmood Total", "AmirMahmood Done"]
    y-axis "Issues" 0 --> 1200
    bar [1085, 1007, 482, 413, 258, 195]
```

### 4. Jira Issue Type Mix (1,825 Combined Issues)

```mermaid
xychart-beta
    title "Jira Issue Types Across Behzad, Mohammad & AmirMahmood"
    x-axis ["Task", "Incident", "Bug", "Sub-task", "Story"]
    y-axis "Issues" 0 --> 1100
    bar [1019, 562, 193, 34, 17]
```

### 5. Complete Synup OKR Alignment Map (`7` Unit Trees, `10` Individual Objectives, `100%`)

```mermaid
flowchart TD
    U1["Unit 1: SCF Core & eBoE (Amin - 3 KRs - 100%)"] --> I1["Ind: Amin - SCF Core & eBoE (3 KRs - 100%)"]

    U2["Unit 2: scf-all Core Platform (Amin - 3 KRs - 100%)"] --> I2["Ind: Amin - Release & Security (2 KRs - 100%)"]
    U2 --> I5["Ind: Kiarash - Settlements, BullMQ & OTel (3 KRs - 100%)"]
    U2 --> I7["Ind: AmirMahmood - scf-all Features (2 KRs - 100%)"]

    U3["Unit 3: Eco-Trade Platform (Amin - 2 KRs - 100%)"] --> I4["Ind: Hossein - Eco-Trade & scf-all (3 KRs - 100%)"]

    U4["Unit 4: EcoTrust Evaluation (Sajjad - 1 KR - 100%)"] --> I6["Ind: Sajjad - EcoTrust & scf-all CI (2 KRs - 100%)"]

    U5["Unit 5: Orbiter API Gateway (Amin - 2 KRs - 100%)"] --> I3["Ind: Amin - Orbiter Engine & Web (1 KR - 100%)"]

    U6["Unit 6: Kudora Platform (Amin - 3 KRs - 100%)"]

    U7["Unit 7: Jira Operations & Support (Amin - 2 KRs - 100%)"] --> I8["Ind: Behzad - Jira Ops & Reconciliation (3 KRs - 100%)"]
    U7 --> I9["Ind: Mohammad - Jira Support & Operators (3 KRs - 100%)"]
    U7 --> I10["Ind: AmirMahmood - Jira Operations (2 KRs - 100%)"]
```

---

## 1. Cross-System Per-Member Matrix & Detailed Profiles

| Member | Role | GitLab Active Repos | Git Commits | Jira (`SD` / `SP`) | Jira Done/Closed | Synup OKRs | Status |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **امین علیزاده** | لید فنی اسکواد هسته | 13 repos (9 `core-*`, `scf-all`, `orbiter` x2, `kudora`, `evaluation`) | **~1,000+** | — | — | 3 Ind (+ 6 Unit owned) | `۱۰۰٪` |
| **حسین محمدی** | برنامه نویس بک اند | 3 repos (`ecotrade`, `ecotrade-web`, `scf-all`) | **713** | — | — | 1 Ind (3 KRs) | `۱۰۰٪` |
| **کیارش ملاغلام شاهرودی** | برنامه نویس بک اند | 3 repos (`scf-all`, `ecotrade`, `ecotrade-web`) | **376** | — | — | 1 Ind (3 KRs) | `۱۰۰٪` |
| **سجاد ثروت جو** | برنامه نویس ارشد بک اند | 2 repos (`scf-all`, `ecotrust/evaluation`) | **264** | — | — | 1 Ind (+ 1 Unit owned) | `۱۰۰٪` |
| **بهزاد شفیعی** | برنامه نویس بک اند | 1 repo (`scf-all` + post-Nov 15 MR reviews) | **82** | **1,085** (`375`/`710`) | **1,007 (92.8%)** | 1 Ind (3 KRs, Jira) | `۱۰۰٪` |
| **امیرمحمود کنگرلو** | برنامه نویس بک اند | 1 repo (`scf-all`) | **59** | **258** (`25`/`233`) | **195 (75.6%)** | 2 Ind (4 KRs, Dev+Jira) | `۱۰۰٪` |
| **محمد میرزایی** | کارشناس پشتیبانی فنی | 0 active Paeez repos | **0** | **482** (`391`/`91`) | **413 (85.7%)** | 1 Ind (3 KRs, Jira) | `۱۰۰٪` |

### Detailed Member Deliverables

- **امین علیزاده (`A.Alizadeh`, GitLab ID `74`)**
  - *SCF Core & eBoE (`tejaratshayan/core/*`, 9 repos):* `core-engine` (`761` commits, `v0.1.0`–`v0.11.0`, orchestration `run.spawn`/`wait.signal`/`goto`/CEL/dual-author `pdf.sign`, ADR-011 generic providers, Ceph RGW S3, `sentinel` security alerts, ADR-012/013/014 service splits & SCF Core rename), `core-eboe` (>100 commits, E0–E7, pure Go Rial/Jalali domain, sqlc + outbox, 7 workflows, HMAC webhooks, TATA/SAMAT, 20:00 tax-gate alerts), 4 split services (`core-api`, `core-reconciler`, `core-scheduler`, `core-web`), `core-eboe-mock` (14 commits), `core-eboe-client-api` (Go BFF, 8 E2E scenarios), and `core-eboe-client-web` (25 commits, Vue 3 EN/FA RTL).
  - *`scf-all` (143 commits):* Release promotions (`feat/core/beta` → `develop` → `staging` → `production`), audit domain migration collision fixes (`!8705`, `!8706`, `!8748`), GraphQL error disclosure & request logger hardening (`!8780`, `!8804`, `!8812`), SAMAT/durable-work `REVIEW_REQUIRED` cherry-pick (`!8866`/`!8884`), `can use enactment` pipe fix (`!9031`), hotfix merges (`!9185`, `!9188`).
  - *Orbiter (63 commits), Kudora (11 commits), EcoTrust (7 commits):* `oauth2_form`, Vault layout, `orbadmin` Keycloak client rotation, TSO Console design system in `orbital-web`; Kudora Jalali rollover & anti-collusion/survey updates; EcoTrust PgBouncer tx-mode compatibility (`!31`–`!34`, later removed from Amin's OKRs per team boundary).

- **حسین محمدی (`h.mohammadi` / `arasan`, GitLab ID `28`)**
  - *`ecotrade` (292 commits):* Monorepo bootstrap, TATA identity/SMS/OAuth2 adapters, pure-SQL `@eco-trade/db` + audit hash chain + outbox, Keycloak `eco-login-idp` & SCF SSO, multi-org RLS & `eco_app`, KYB decision/reclaim, PAdES/Dastine deferred signing & VA revocation check, MinIO S3, Persian FTS+trigram, full B2B marketplace (migrations `024`–`099`), Ecotam credit/hold/bill/barat integration, Sandogh wallet ledger payment adapter (`!19`), invitations/ownership transfer, 2-person operator console, Jalali billing, reputation, webhooks, dispute mediation, `.xlsx` exports, OTel & CI.
  - *`ecotrade-web` (168 commits):* Next.js 15 / React 19 / Tailwind PWA, BFF OIDC/PKCE + same-origin `/idp` proxy + nonce CSP, `/signup` & multi-business switcher, `Rial` BigInt math & anti-fabrication CI guards, full marketplace/quote/proforma/order/negotiation UIs, operator console/billing/reports/exports, Dastine hardware signing, browser-to-API OTel tracing, Sandogh payments (`!3`), eBoE stage & fee notice (`!4`, `!5`), mobile/Tehran date QA fixes (`!6`).
  - *`scf-all` (253 commits):* Heavy core backend/platform development and merges across Paeez (`arasan.code@` + `h.mohammadi@`).

- **کیارش ملاغلام شاهرودی (`K.Mollagholam`, GitLab ID `72`)**
  - *`scf-all` (362 commits):* `multiAccountPayDebt`, bulk bill commission, wallet tx retry, `adminBillOfPaymentList` IDOR & CEO identity checks, Redis Lua lock & scaling jobs/queues/cron, BullMQ upgrade & queue-management GraphQL, governmental payment IDs, OpenTelemetry + Fluent + SigNoz inbound/outbound logging, Bestankaran removal & reimplementation, enactment applications/line limits/expiry/collateral, standalone migrators, SAMAT retry, debtor penalty rate config, Kasbe-No fixes, DLQ consumers, partial settlement & `payFromDebtor` dual balance, Eco-Trade lookup & credit module, Bale/Synup OTP proxy toggles, `reductionPayProfit` & Negarestan `getTrade` 5x retry.
  - *`ecotrade` (13) & `ecotrade-web` (1):* SSO login enhancement (`!2`), mock OTP dev, PG `statement_timeout` removal, wallet ledger/signature flow fixes, OTel collector & OTLP logging, `organizationId` controller fix.

- **سجاد ثروت جو (`s.servatjoo`, GitLab ID `6`)**
  - *`ecotrust/evaluation` (75 commits):* `ASSESS_ALL` population job w/ daily cursor & mirror-only bureau mode, TATA V2 API & HTTP-406 polling, CBI bounced-cheque registry, parallel assessment steps + PG-locked gateway tokens, worker registry & `/bff/workers`, PG `gate_lease` & complete Oracle mart removal, WAF GET/POST compatibility, `BASE_PATH`, score archiving & PDF print, admin `/api_call` inspector & mobile UI, RBAC/XSS/lockout/SSRF/inquiry-guard hardening, Go 1.27 / Node 26 / Vite 8 / Vitest 5 / Vue Router 5 toolchain upgrade.
  - *`scf-all` (189 commits):* Moadian policy barat rule (`!8266`), Prettier 3.9 & Rspack/MikroORM fixes (`!8240`, `!8295`–`!8324`), BullMQ hung-job & Bull Board (`!8328`, `!8361`), Keycloak timeout/supergraph fixes (`!8338`–`!8371`), CI Node 24 LTS & staged builds (`!8342`–`!8354`), `senfe-no-enactment` hotfix (`!8475`), BOP seller-sign exemption (`!9066`, `!9071`), multi-account `payDebt` job (`!9078`).

- **بهزاد شفیعی (`B.Shafiei`, GitLab ID `56` / Jira `B.Shafiei`)**
  - *Jira Operations & Support (1,085 Paeez issues; 1,007 Done/Closed — 92.8%):* 355 settlements/debtors/discounting/reconciliation (`SD-20648`, `SD-20777`, `SD-20722`, `SD-20942`), 180 registration/enactments/credit (`SP-16094`/`SD-20946`, `SP-16095`), 149 other tasks (`SP-16671`), 148 amount/due-date/admin letters (`SD-19962`, `SD-20885`/`SP-15936`), 102 operational errors (`SP-16004`, `SD-20625`, `SP-16005`), 63 cancellations (`SD-20895`, `SD-20433`, `SD-19618`), 37 eBoE (`SP-16129`, `SP-16003`), 32 invoices/Moadian (`SP-16673`, `SD-20896`), 19 signing/auth (`SP-15714`, `SP-13349`).
  - *12 Engineering & Automation Stories in `SP`:* Nightly 3 AM debtor repayment job (`SP-7072`), invoice release on branch cancellation (`SP-9842`), Shayan/TATA & Shayan/Barook discrepancy reports (`SP-6394`, `SP-6042`), enactment report services (`SP-8664`), enactment cancellation service (`SP-14735`), branch SMS notification (`SP-5885`).
  - *GitLab `scf-all` (82 commits + MR reviews):* `getRemovePaymentList` (`!8386`–`!8456`), `cancelElectronicBaratDraft`, `revert_commission`→`cancel_payment`, `removePayment` (`SP-14607`), BOP cron memory optimization (`!8803`–`!8852`), TATA `APPLIED` (`!8838`).

- **امیرمحمود کنگرلو (`AM.Kangarloo`, GitLab ID `92` / Jira `AM.Kangarloo`)**
  - *GitLab `scf-all` (59 commits):* Remove draft BOP from get API, online check before digital signature (`SP-15574`), configurable gateway API flow (`SP-15672`), super-admin enactment activation (`SP-15680`), Kasbe-No seller plans (`SP-15715`), admin username mutation (`SP-15808`), BOP amount validation (`SP-15810`), enactment end-date extension (`SD-20857`), business national ID in reports (`SP-15926`).
  - *Jira Operations & Engineering (258 Paeez issues; 195 Done/Closed — 75.6%):* 59 `SP` backend sub-tasks (`SP-16093`, `SP-16080`, `SP-16012`), 52 settlements/debtors (`SP-15210`, `SP-16065`, `SP-16066`), 48 enactments/credit (`SP-15464`, `SP-12945`), 38 amount/due-date/letters (`SP-15901`, `SP-15946`, `SD-20875`), 24 operational/backend bugs (`SD-18203`, `SP-13088`), 15 cancellations including LOS/collateral super-admin management (`SP-16045`), 9 Moadian/logs (`SD-20868`), 7 signing (`SP-12989`, `SP-12717`), 6 eBoE (`SD-18718`, `SD-18620`).

- **محمد میرزایی (`M.Mirzaei`, GitLab ID `55` / Jira `M.Mirzaei`)**
  - *Jira Support Team (482 Paeez issues: 391 `SD` + 91 `SP`; 413 Done/Closed — 85.7%, 63 `QC Resolved`, 5 `Pending`):* 101 registration/enactments/credit (`SD-20770`, `SD-20817`, `SD-20888`, `SD-20536`), 86 operational requests (`SD-20798` Kasbe-No expiry extension, `SD-20935`, `SD-20351`), 82 operational errors / SEPAM / BRT (`SD-20815`, `SD-20902`, `SD-20918`), 74 settlements/debtors/discounting (`SD-20926`, `SD-20940`, `SD-20944`, `SD-20840`), 64 eBoE (`SD-20964`, `SD-20931`, `SD-20943`), 25 amount/due-date/letters (`SD-20838`, `SD-20860`, `SD-20862`), 21 invoices/Moadian/logs (`SD-20954`, `SD-20773`), 21 signing/auth (`SD-20937`, `SP-13532`), 8 cancellations (`SD-20952`, `SD-20908`). *(0 GitLab commits in Paeez, aligned with `کارشناس پشتیبانی فنی` role.)*

---

## 2. Complete 16-Repository GitLab Inventory

| Repo ID | GitLab Path | Track | Branch | Last Activity | Team Commits | Contributors |
| :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| `486` | `tejaratshayan/scf-servicing-platform/super-nova/scf-all` | `scf-all` | `develop` | 2026-12-15 | **1,088** | کیارش (362), حسین (253), سجاد (189), امین (143), بهزاد (82), امیرمحمود (59) |
| `619` | `tejaratshayan/core/core-engine` | SCF Core | `main` | 2026-12-10 | **761** | امین علیزاده (100% — 353 squashed on `main`) |
| `631` | `tejaratshayan/core/core-eboe` | SCF Core | `main` | 2026-12-10 | **>100** | امین علیزاده (100% — E0–E7 eBoE service) |
| `657` | `tejaratshayan/core/core-api` | SCF Core | `main` | 2026-12-10 | *Split* | امین علیزاده (100% — ADR-012 split, `v0.1.0`–`v0.6.0`) |
| `658` | `tejaratshayan/core/core-reconciler` | SCF Core | `main` | 2026-12-10 | *Split* | امین علیزاده (100% — ADR-012 split, `v0.1.0`–`v0.6.0`) |
| `660` | `tejaratshayan/core/core-scheduler` | SCF Core | `main` | 2026-12-10 | *Split* | امین علیزاده (100% — ADR-013 split, `v0.1.0`–`v0.5.0`) |
| `656` | `tejaratshayan/core/core-web` | SCF Core | `main` | 2026-12-10 | *Split* | امین علیزاده (100% — operator console, `v0.1.0`–`v0.2.0+`) |
| `645` | `tejaratshayan/core/core-eboe-mock` | SCF Core | `main` | 2026-12-10 | **14** | امین علیزاده (100% after setup) |
| `665` | `tejaratshayan/core/core-eboe-client-api` | SCF Core | `main` | 2026-12-10 | *Active* | امین علیزاده (100% — Go BFF & 8 E2E scenarios) |
| `672` | `tejaratshayan/core/core-eboe-client-web` | SCF Core | `main` | 2026-12-10 | **25*** | امین علیزاده (100% — Vue 3 EN/FA RTL UI) |
| `653` | `tejaratshayan/ecotrade/backend/ecotrade` | Eco-Trade | `main` | 2026-12-15 | **305** | حسین محمدی (292), کیارش ملاغلام شاهرودی (13) |
| `654` | `tejaratshayan/ecotrade/frontend/ecotrade-web` | Eco-Trade | `main` | 2026-12-15 | **169** | حسین محمدی (168), کیارش ملاغلام شاهرودی (1) |
| `606` | `tejaratshayan/ecotrust/services/evaluation` | EcoTrust | `main` | 2026-12-03 | **82** | سجاد ثروت جو (75), امین علیزاده (7) |
| `587` | `tejaratshayan/orbiter/services/engine` | Orbiter | `main` | 2026-12-15 | **33** | امین علیزاده (100%) |
| `590` | `tejaratshayan/orbiter/clients/orbital-web` | Orbiter | `develop` | 2026-12-08 | **30** | امین علیزاده (100%) |
| `610` | `tejaratshayan/kudora/platform` | Kudora | `master` | 2026-09-23 | **11** | امین علیزاده (100%) |

*Excluded from 52 accessible projects: 30 repos inactive since before `2026-09-23` + 6 active repos with 0 Core Squad commits (`556` `pipelines`, `546` `scf-apimng`, `484` `apisix-admin`, `487` `apisix-admin-dashboard`, `502` `apisix-api`, `501` `apisix-oauth`).*

---

## 3. Complete Synup OKR Registry (All 17 Objectives & Exact Key Results)

### A. Unit Objectives (`سطح: واحد` — 7 Objectives, Visibility: `همه همکاران`, Period: `سال ۱۴۰۵`)

1. **طراحی و پیاده‌سازی پلتفرم نسل جدید هسته و برات الکترونیک (SCF Core & eBoE) — پاییز ۱۴۰۵** — Owner: امین علیزاده · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27abd-1b18-78ee-871c-a9c50704984b))
   - KR 1: استقرار موتور ارکستریشن core-engine و جداسازی سرویس‌های core-api، core-reconciler، core-scheduler و کنسول core-web با معماری چندنسخه‌ای و امنیت sentinel (`۱۰۰٪`)
   - KR 2: پیاده‌سازی سرویس مستقل برات الکترونیک (core-eboe) شامل دامنه مالی، ۷ ورک‌فلو، وب‌هوک امضاشده و یکپارچه‌سازی TATA/SAMAT (`۱۰۰٪`)
   - KR 3: تحویل محیط ماک قراردادی (core-eboe-mock) و کلاینت تست/QA برات الکترونیک (core-eboe-client) با ۸ سناریوی E2E (`۱۰۰٪`)

2. **توسعه، مقیاس‌پذیری و پایداری سامانه هسته تامین مالی زنجیره‌ای (scf-all) — پاییز ۱۴۰۵** — Owner: امین علیزاده · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27ac0-8a02-7bbb-a0b0-9d72a769fc91))
   - KR 1: پیاده‌سازی تسویه چندحسابی، ارتقای BullMQ/صف‌ها/DLQ و مشاهده‌پذیری OpenTelemetry و SigNoz (`۱۰۰٪`)
   - KR 2: توسعه و تکمیل جریان‌های مصوبات، برات الکترونیک، کسب‌نو و حذف/لغو پرداخت و رفع باگ‌های بحرانی تولید (`۱۰۰٪`)
   - KR 3: ارتقای پایداری زیرساخت (Node 24 CI، Keycloak/Bull Board، بهینه‌سازی کران‌جاب‌ها، سخت‌سازی امنیتی) و مدیریت انتشار منظم (`۱۰۰٪`)

3. **طراحی و پیاده‌سازی پلتفرم Eco-Trade (بک‌اند و فرانت‌اند) — پاییز ۱۴۰۵** — Owner: امین علیزاده · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27ac4-4f24-7502-8cb4-6cf1b9f078cf))
   - KR 1: پیاده‌سازی سرویس بک‌اند ecotrade شامل بازارچه B2B، احراز هویت/SSO، امضای دیجیتال Dastine، اعتبار اکوتام و پرداخت صندوق (`۱۰۰٪`)
   - KR 2: پیاده‌سازی رابط کاربری PWA ecotrade-web شامل پنل مشتریان، کنسول اپراتور، امضای توکن، پرداخت و برات الکترونیک (`۱۰۰٪`)

4. **توسعه و بازآرایی سرویس ارزیابی اعتباری (EcoTrust) — پاییز ۱۴۰۵** — Owner: سجاد ثروت جو · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27ac7-a565-7583-b264-0d8362213775))
   - KR 1: حذف کامل Oracle و ارتقای سرویس ارزیابی ecotrust/evaluation (TATA V2، چک برگشتی بانک مرکزی، جاب ارزیابی جمعی، امنیت و ارتقای زنجیره ابزار) (`۱۰۰٪`)

5. **توسعه پلتفرم درگاه API (Orbiter) — پاییز ۱۴۰۵** — Owner: امین علیزاده · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27af7-eb15-73ef-aead-36d097c8a2ce))
   - KR 1: توسعه موتور درگاه Orbiter (engine) شامل احراز هویت oauth2_form، ساختار Vault، مسیریابی و مدیریت حساب‌های سرویس Keycloak (`۱۰۰٪`)
   - KR 2: توسعه و بازطراحی پنل مدیریتی orbital-web با سیستم طراحی جدید، پشتیبانی احراز هویت oauth2_form و مدیریت حساب‌های سرویس (`۱۰۰٪`)

6. **توسعه و تکمیل پلتفرم Kudora — پاییز ۱۴۰۵** — Owner: امین علیزاده · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27af9-ac4b-71f8-8155-bddc99c4825a))
   - KR 1: پیاده‌سازی کران‌جاب رول‌اور ماهانه شمسی، کنترل‌های ضدتبانی دوره‌ای و کلید بازنشانی محدودیت ارسال در پلتفرم Kudora (`۱۰۰٪`)
   - KR 2: تکمیل سیستم نظرسنجی‌های قابل ویرایش و لیدربورد دفتری با تب‌های ماهانه، فصلی و سالانه شمسی در Kudora (`۱۰۰٪`)
   - KR 3: تکمیل یکپارچه‌سازی و نگهداری قابلیت‌های سطح واحد Kudora (`۱۰۰٪`, ادغام‌شده در سطح واحد)

7. **پشتیبانی فنی و اجرای درخواست‌های عملیاتی سامانه (Jira Service Desk) — پاییز ۱۴۰۵** — Owner: امین علیزاده · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27b1d-dcae-7c34-bfed-45e03421e90a))
   - KR 1: رسیدگی و بستن بیش از ۱۴۰۰ تیکت عملیاتی و پشتیبانی (SD/SP) توسط تیم عملیات در حوزه‌های تسویه، مصوبات، برات الکترونیک و نامه‌های اداری (`۱۰۰٪`)
   - KR 2: پیاده‌سازی ابزارها، گزارش‌های مغایرت و جاب‌های خودکارسازی پشتیبانی برای کاهش خطاهای تکرارشونده عملیاتی (`۱۰۰٪`)

### B. Individual Objectives (`سطح: فردی` — 10 Objectives, Visibility: `همه همکاران`, Period: `سال ۱۴۰۵`)

1. **امین علیزاده — پیاده‌سازی معماری ماژولار SCF Core، سرویس core-eboe و مجموعه ماک/کلاینت تست — پاییز ۱۴۰۵** *(Aligned: Unit 1)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27ace-86d3-7371-a267-72dd83367381))
   - KR 1: توسعه موتور core-engine (نسخه‌های v0.1.0 تا v0.11.0)، معماری پرووایدر جنریک (ADR-011) و تفکیک سرویس‌های core-api، core-reconciler، core-scheduler و core-web (`۱۰۰٪`)
   - KR 2: پیاده‌سازی سرویس مستقل core-eboe شامل دامنه برات الکترونیک، ۷ ورک‌فلو، وب‌هوک HMAC، کارمزد/استرداد و هم‌راستایی TATA/SAMAT (`۱۰۰٪`)
   - KR 3: ساخت مجموعه تست و ماک قراردادی (core-eboe-mock، core-eboe-client-api و core-eboe-client-web) با ۸ سناریوی E2E و تزریق خطا (`۱۰۰٪`)

2. **امین علیزاده — مدیریت انتشار، سخت‌سازی امنیتی و پایداری سامانه scf-all — پاییز ۱۴۰۵** *(Aligned: Unit 2)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27ad0-116c-77d1-bf76-913465cb6d1e))
   - KR 1: مدیریت منظم انتشار نسخه‌ها در شاخه‌های develop، staging و production و اعمال هات‌فیکس‌های بحرانی (`۱۰۰٪`)
   - KR 2: سخت‌سازی لاگر درخواست‌ها و خطاهای GraphQL و رفع تداخل مایگریشن‌های دامنه ممیزی (Audit) (`۱۰۰٪`)

3. **امین علیزاده — توسعه موتور و پنل پلتفرم درگاه Orbiter — پاییز ۱۴۰۵** *(Aligned: Unit 5)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27ad1-4828-7360-8205-787b69851098))
   - KR 1: توسعه موتور Orbiter و پنل orbital-web شامل احراز هویت oauth2_form، ساختار Vault، مدیریت حساب‌های سرویس Keycloak و سیستم طراحی جدید (`۱۰۰٪`)

4. **حسین محمدی — طراحی و پیاده‌سازی کامل بک‌اند و فرانت‌اند پلتفرم Eco-Trade و مشارکت در توسعه هسته scf-all — پاییز ۱۴۰۵** *(Aligned: Unit 3)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27ad8-76cf-7ebc-a55d-e7e085812ac4))
   - KR 1: پیاده‌سازی کامل بک‌اند ecotrade شامل بازارچه B2B، چندسازمانی RLS، SSO/Keycloak، امضای Dastine، اعتبار اکوتام، پرداخت صندوق و گزارش‌گیری (`۱۰۰٪`)
   - KR 2: پیاده‌سازی کامل فرانت‌اند PWA ecotrade-web با Next.js 15، BFF OIDC/PKCE، کنسول اپراتور، امضای توکن، پرداخت و برات الکترونیک (`۱۰۰٪`)
   - KR 3: مشارکت مستمر در توسعه و ادغام تغییرات هسته سامانه scf-all (`۱۰۰٪`)

5. **کیارش ملاغلام شاهرودی — پیاده‌سازی تسویه چندحسابی، مقیاس‌پذیری صف‌ها/DLQ، مشاهده‌پذیری OTel و ماژول اعتبار Eco-Trade — پاییز ۱۴۰۵** *(Aligned: Unit 2)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27ae5-e504-71b7-bb49-81c5bdcbf6d1))
   - KR 1: پیاده‌سازی تسویه چندحسابی، پرداخت دوگانه بدهکار، کارمزد گروهی و بازپیاده‌سازی بستانکاران و جریان‌های مصوبات در scf-all (`۱۰۰٪`)
   - KR 2: ارتقای BullMQ، قفل Redis Lua، مصرف‌کنندگان DLQ، سخت‌سازی IDOR/احراز هویت و پیاده‌سازی لاگینگ OTel/SigNoz (`۱۰۰٪`)
   - KR 3: پیاده‌سازی ماژول اعتبار و استعلام Eco-Trade در scf-all و بهبود SSO و مشاهده‌پذیری در ecotrade (`۱۰۰٪`)

6. **سجاد ثروت جو — توسعه و بازآرایی سرویس ارزیابی EcoTrust و ارتقای زیرساخت/CI در scf-all — پاییز ۱۴۰۵** *(Aligned: Unit 4)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27aec-4051-74e4-a2bd-00699c77aba2))
   - KR 1: حذف کامل Oracle، یکپارچه‌سازی TATA V2 و چک برگشتی بانک مرکزی، جاب ASSESS_ALL و ارتقای امنیت و زنجیره ابزار (Go 1.27/Node 26/Vite 8) در ecotrust/evaluation (`۱۰۰٪`)
   - KR 2: ارتقای CI به Node 24 LTS، رفع مشکلات BullMQ/Keycloak/Rspack و توسعه قواعد مودیان، معافیت امضای BOP و تسویه چندحسابی در scf-all (`۱۰۰٪`)

7. **امیرمحمود کنگرلو — توسعه قابلیت‌های مصوبات، طرح‌های کسب‌نو، اعتبارسنجی BOP و جریان امضای دیجیتال در scf-all — پاییز ۱۴۰۵** *(Aligned: Unit 2)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27af3-ec94-7eaf-939b-c2857fba9265))
   - KR 1: توسعه و اصلاح جریان‌های مصوبات (فعال‌سازی سوپرادمین، تمدید تاریخ پایان)، طرح‌های فروشنده کسب‌نو و افزودن شناسه ملی در گزارش‌ها (`۱۰۰٪`)
   - KR 2: پیاده‌سازی بررسی آنلاین پیش از امضای دیجیتال، جریان قابل تنظیم درگاه، اعتبارسنجی مبلغ BOP و حذف پیش‌نویس از API (`۱۰۰٪`)

8. **بهزاد شفیعی — پاسخگویی به تیکت‌های عملیاتی، رفع مغایرت‌های مالی و پشتیبانی فنی (Jira) — پاییز ۱۴۰۵** *(Aligned: Unit 7)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27b2b-df54-7c6a-9bc1-24ee5df7ec6b))
   - KR 1: رسیدگی و رفع بیش از ۳۵۰ تیکت تسویه، بدهکاران، تنزیل و مغایرت‌های مالی و ۱۸۰ تیکت ثبت‌نام، مصوبه و تخصیص اعتبار در جیرا (SD/SP) (`۱۰۰٪`)
   - KR 2: انجام بیش از ۲۱۰ درخواست اصلاح مبلغ، سررسید، نامه‌های اداری و ابطال مصوبه/برات و رفع خطاهای عملیاتی برات و مودیان (`۱۰۰٪`)
   - KR 3: پیاده‌سازی و تکمیل تسک‌های خودکارسازی و گزارش‌های مغایرت پشتیبانی (جاب بازپرداخت بدهکاران، آزادسازی فاکتور و گزارش‌های تاتا/باروک) (`۱۰۰٪`)

9. **محمد میرزایی — پشتیبانی فنی و رسیدگی به تیکت‌های عملیاتی و اپراتورها (Jira Service Desk) — پاییز ۱۴۰۵** *(Aligned: Unit 7)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27b2f-e37a-7b8c-a68e-d109c6b9586c))
   - KR 1: رسیدگی و رفع بیش از ۱۷۵ تیکت در حوزه‌های ثبت‌نام، مصوبه، تخصیص اعتبار، تسویه، بدهکاران و تنزیل در جیرا (SD/SP) (`۱۰۰٪`)
   - KR 2: پیگیری و رفع بیش از ۱۴۵ تیکت خطاهای برات الکترونیک، صدور کد سپام، خطاهای BRT و اختلالات امضا/احراز هویت (`۱۰۰٪`)
   - KR 3: انجام درخواست‌های عملیاتی اپراتورها شامل اصلاح سررسید/مبلغ، نامه‌های اداری، فاکتور مودیان و ابطال مصوبات (`۱۰۰٪`)

10. **امیرمحمود کنگرلو — پشتیبانی فنی و رسیدگی به تیکت‌های عملیاتی و اپراتورها (Jira) — پاییز ۱۴۰۵** *(Aligned: Unit 7)* · `۱۰۰٪` ([View](https://synup.ir/okr/objectives/01a27b3d-5f8d-71cd-8803-14c41b5176a8))
    - KR 1: رسیدگی و رفع بیش از ۱۰۰ تیکت پشتیبانی و عملیاتی در حوزه‌های تسویه بدهکاران، تنزیل، مغایرت‌های مالی، ثبت‌نام و مصوبات در جیرا (SD/SP) (`۱۰۰٪`)
    - KR 2: انجام درخواست‌های اصلاح مبلغ، سررسید، نامه‌های اداری، ابطال مصوبات و رفع خطاهای عملیاتی برات، فاکتور و امضا در جیرا (SD/SP) (`۱۰۰٪`)
