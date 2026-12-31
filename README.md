# Independent India Sourcing Desk — Feature & Decision Architecture

Next.js 16 (App Router, TypeScript strict, Tailwind CSS v4) web platform for a **buyer-side sourcing and procurement representation desk** based in Nagpur, Maharashtra, India, serving **both Indian domestic buyers (INR)** and **international buyers**.

> This README documents **every implemented feature, intentional exclusion, architectural decision, and known trade-off** so reviewers and external AIs can audit, challenge, or counter the product and engineering choices directly against the codebase.

---

## 1. Business Model & Scope Guardrails

This system models a **service-led buyer-side agency**, not a marketplace, trader, or ecommerce storefront:

- **What it is:** Independent supplier discovery, screening, RFQ normalization, quotation comparison, sample tracking, and coordinated inspection/monitoring paid by the appointing buyer.
- **What it explicitly is NOT (hard-coded in disclosures and policy boundaries):**
  - Not a merchant exporter, trader, manufacturer, B2B directory/IndiaMART clone, or inventory-holding reseller.
  - Not an Importer of Record (IoR), Exporter of Record (EoR), customs broker, Food Business Operator (FBO), accredited testing laboratory, or product certifier.
  - No hidden supplier commissions, rebates, or referral payments (`one principal per transaction`).
  - Direct commercial payment architecture: `Buyer -> Service Fee -> Agency` and `Buyer -> Product Payment -> Manufacturer` (never handles product purchase funds).

### Track Separation (Active vs. Gated)

- **Track 01 (Active):** National Sourcing (India / INR) + International Sourcing (cross-border buyers procuring from Indian manufacturers).
- **Track 02 (Hidden / Feature-Gated):** Foreign market-entry / India distribution representation (`/market-entry`). Controlled by `siteConfig.features.track02Enabled` (`false` in `src/config/site.ts`), causing `/market-entry` to return HTTP `404` via `notFound()`.

---

## 2. Implemented Features & Route Map

### A. Dual Buyer Journeys & Editorial Homepage
- **Homepage (`/`, `src/app/page.tsx`)** — 13 structured editorial sections: Hero (with direct manufacturing imagery), Dual Audience Pathways (`AudiencePathways`), Active Core & Extended Capabilities, Industry Focus Scope, 10-Stage Process Summary, 7-Status Verification Preview, Watermarked Sample Comparison Preview (`SampleComparisonPreview`), Independent Representation vs. Online Directories (`IndependenceComparison`), Payment Flow Diagram (`PaymentFlowDiagram`), "When Not to Hire Us", Early-Stage Desk Disclosure ("Where We Are Today"), FAQ Preview, and Final CTA.
- **National Buyers (`/indian-buyers`)** — Domestic INR sourcing flow addressing inconsistent quotes, distance from industrial clusters, MOQ alignment, and backup vendor discovery.
- **International Buyers (`/international-buyers`)** — Cross-border sourcing representation addressing factory vs. trader ambiguity, specification translation, cluster access, export documentation checks, and Incoterms clarity (explicitly disclaiming EoR/IoR/customs brokerage roles).

### B. Configurable Sector Focus (`src/config/industries.ts`)
- **2 Co-Active Launch Categories:**
  1. `Printing & Packaging` (mono-cartons, corrugated cartons, pouches/films, labels)
  2. `Food & Agriculture` (spices, pulses, grains, oilseeds, dry processed ingredients — explicitly noting FSSAI/FBO/lab boundaries)
- **7 `planned` Expansion Categories:** Textiles & Apparel, Furniture & Hospitality, Industrial Components, Machinery & Engineering, Electrical Components, Consumer Goods, and Contract Manufacturing (held as `status: "planned"` so the site does not claim active expertise outside core sectors).
- **Exploratory Screening Option:** Enquiry schemas allow `"Other / Exploratory Requirement (Subject to Feasibility Screening)"` rather than hard-blocking out-of-category briefs.

### C. Modular 10-Service Catalogue (`src/config/services.ts`, `/services`)
Services are explicitly split into two tiers (`tier: "core" | "extended"`) so a lean solo/early-stage desk leads with high-leverage desk work before optional add-ons:
- **4 `core` Services (Lead Offering):**
  1. Supplier Discovery
  2. Supplier Screening
  3. RFQ Coordination
  4. Quotation Comparison
- **6 `extended` Services (Scoped / Travel / Partner-Dependent):**
  5. Supplier Qualification
  6. Sample Coordination
  7. Factory Visit Coordination
  8. Independent Inspection Coordination *(explicitly notes third-party NABL/ISO-17025 labs or inspection agencies perform testing)*
  9. Production Monitoring
  10. Supplier Performance Tracking
- Every service item renders 5 structured fields: `includes`, `buyerReceives`, `excludes`, `specialistPerformer`, and `additionalExpensesNote`. No fabricated fixed pricing tables exist; pricing uses `siteConfig.pricingStatement`.

### D. Non-Conflated 7-Status Supplier Verification (`/supplier-verification`, `src/data/verification.ts`)
Instead of collapsing checks into a single misleading "Verified ✓" badge, the framework enforces **7 independent, non-combinable status labels**, each carrying `Date Checked`, `Evidence / Source`, `Assessment Scope`, and `What It Does Not Prove` (`Outstanding Information`):
1. `Not Checked`
2. `Business Identity Checked` *(GSTIN/MCA/public registries — does not prove manufacturing capacity)*
3. `Factory Visited` *(timestamped site observations — does not certify ongoing quality)*
4. `Documents Reviewed`
5. `Manufacturing Capability Assessed`
6. `Sample Evaluated`
7. `Independent Testing Completed` *(external accredited lab/inspector report — scoped strictly to tested lot)*

### E. 10-Stage Workflow & 4-Party Responsibility Matrix (`/how-we-work`, `src/data/workflow.ts`)
- **10 Sequential Stages:** Client Brief → Feasibility & Compliance Screening → Supplier Longlist → Initial Supplier Qualification → RFQ & Quotation Normalisation → Sample & Prototype Coordination → Supplier Audit or Technical Review → Commercial Hand-off → Production Monitoring → Pre-Shipment & Project Close-out.
- Each stage specifies **Agency Action**, **Buyer Input**, **Buyer Deliverable**, and **Buyer Approval Gate**.
- **4-Party Matrix:** Clearly divides responsibilities and exclusions across **Agency**, **Manufacturer**, **Buyer**, and **External Specialists**.

### F. Sample Document Library & Dynamic Exports (`/sample-reports`, `src/data/sample-reports.ts`, `src/lib/report-export.ts`)
- **6 Illustrative Procurement Documents** (strictly fictional data: `Supplier A`, `Supplier B`, `Supplier C`):
  1. `ISD-SMP-SCR-001` — Supplier Comparison Report
  2. `ISD-SMP-SQR-002` — Supplier Qualification Report
  3. `ISD-SMP-QCM-003` — Quotation Comparison Matrix
  4. `ISD-SMP-SAR-004` — Sample Approval Register
  5. `ISD-SMP-FVOR-005` — Factory Visit Observation Report
  6. `ISD-SMP-PPR-006` — Production Progress Report
- **Live File Generation Endpoints:**
  - `GET /api/reports/comparison-pdf` — Dynamically builds an A4 landscape PDF via `pdf-lib` with diagonal page watermarks (`ILLUSTRATIVE SAMPLE — FICTIONAL SUPPLIER DATA — NOT AN ACTUAL COMMERCIAL QUOTATION`) and WinAnsi-safe character normalization.
  - `GET /api/reports/comparison-csv` — Exports matching comparison rows as UTF-8 CSV.

### G. Dual-Track Sourcing Brief & Enquiry System (`/contact`, `src/app/api/enquiry/route.ts`)
- **Separated Track Forms (`src/components/forms/`):**
  - `NationalEnquiryForm` (Indian domestic / INR fields: `workEmail`, `phone`, `cityState`, `specifications`, `estimatedQuantity`, `deliveryLocation`, `timeline`).
  - `InternationalEnquiryForm` (Overseas buyer fields: `businessEmail`, `country`, `phoneOptional`, `technicalSpecs`, `requiredQuantity`, `destinationCountry`, `deliveryTerms` Incoterms selector, `targetTimeline`).
- **No Unsecured Proprietary File Uploads:** Intentionally omits public drag-and-drop CAD/spec uploads at initial brief stage; NDAs and drawings move through controlled channels post-triage.
- **Validation, Abuse Controls & Delivery (`src/lib/enquiry-schema.ts`, `src/lib/enquiry-service.ts`, `src/lib/rate-limit.ts`):**
  - Strict Zod schema validation (`enquiryPayloadSchema`) + control-character/CRLF header-injection sanitization.
  - Honeypot field (`companyWebsite`) + minimum form dwell check (`MIN_FORM_DWELL_MS = 1500` via `formLoadedAt`).
  - Per-IP sliding-window in-memory rate limiter (`5 requests / 15 minutes`, capped at `10_000` tracked IPs).
  - Supports **SMTP (`nodemailer`)** and/or **Webhook (`ENQUIRY_WEBHOOK_URL`)** delivery.
  - **Fail-Closed Behaviour:** If neither SMTP nor a webhook is configured (or delivery fails), returns HTTP `503` (`SMTP_NOT_CONFIGURED` / `SMTP_DELIVERY_FAILED`) with a generated `referenceId` (`ENQ-YYYYMMDD-XXXX`) and missing env var names rather than showing a fake success toast.

### H. Knowledge Centre, FAQs, About & Legal Disclosures
- **Knowledge Centre (`/knowledge-centre`, `/knowledge-centre/[slug]`, `src/data/knowledge-centre.ts`):** 12 structured B2B procurement reference articles grouped across 4 categories with external official source citations and mandatory statutory/legal/tax verification disclaimers.
- **Buyer FAQs (`/faqs`, `src/data/faqs.ts`):** 16 candid Q&As covering fees, verification limits, sample costs, failed searches, confidentiality, and early-stage status.
- **About Us (`/about`):** Factual Nagpur, Maharashtra sole-proprietorship positioning, founder disclosure (early-stage, second-year university student founder treated transparently without making student status the primary commercial pitch), and zero fabricated offices/staff/metrics.
- **Provisional Legal Pages (`/legal/*`):** Privacy Policy, Terms & Conditions, Refund & Stop-Work Policy, and Confidentiality & Conflict Policy—all marked via `ProvisionalBanner` as draft website copy pending professional legal review.

### I. UI/UX & Engineering Restraint
- **Editorial Visual System (`src/app/globals.css`, `src/app/layout.tsx`):** Deep navy (`#0F172A`), warm white (`#FAF9F6`), muted teal (`#0F766E`), neutral borders, `Plus Jakarta Sans` + `Inter` + `JetBrains Mono`.
- **Anti-Slop Decisions:** Deliberately avoids SaaS/AI startup tropes (no glassmorphism, neon gradients, fake stat counters, testimonial carousels, decorative card-per-paragraph wrappers, or interactive mock dashboards). Uses structured specification tables, editorial grids, and restrained `MotionReveal` transitions respecting `prefers-reduced-motion`.

---

## 3. Architectural & Product Decisions (For Critique & Counter-Arguments)

Other AIs reviewing this repository should evaluate and challenge these deliberate trade-offs:

| # | Decision Made | Rationale in This Codebase | Potential Counter-Argument / Weakness to Critique |
|---|---|---|---|
| **1** | **Static TypeScript config/data files (`src/config/*`, `src/data/*`) instead of a CMS or database** | Zero runtime DB dependency, full TypeScript type safety across routes/tests, instant Vercel/Node builds, and simple Git-backed editing. | Non-technical operators must edit TS files and redeploy to add articles, change sector status, or publish new sample reports. |
| **2** | **7 granular, non-combinable verification statuses instead of a unified "Verified" score** | Reflects procurement reality: GST registration (`Business Identity Checked`) or a site walk-through (`Factory Visited`) does not prove product safety or capacity. | Buyers accustomed to instant marketplace badges may perceive slower, higher-friction UX; commercial buyers may prefer a quick summary index alongside raw statuses. |
| **3** | **Two co-active sectors (`Printing & Packaging` + `Food & Agriculture`) at launch** | Prompt required configurability and evaluating both categories cleanly without pretending to source everything. | Food & Agriculture carries heavy regulatory liability (FSSAI, phytosanitary, aflatoxin/residue testing) that could overwhelm an early-stage solo desk compared to launching exclusively in Packaging first. |
| **4** | **Retaining all 10 services while splitting into 4 `core` + 6 `extended`** | Preserves full lifecycle documentation while letting a part-time (5–10 hrs/week) solo operator lead credibly with Discovery, Screening, RFQ, and Quote Comparison. | Listing 10 services at all (even tiered as `extended`) might still over-signal capacity or invite complex post-PO monitoring mandates too early. |
| **5** | **Explicit early-stage / sole-proprietor / student-founder disclosure on `/about` & homepage** | Avoids fabricated authority, fake team counts, or misleading enterprise claims that fail due diligence on the first buyer call. | Enterprise international procurement teams have vendor-onboarding minimums (years in business, turnover, insurance) and may disqualify before scoping unless anchored by work quality. |
| **6** | **No public CAD/drawing upload on `/contact` + fail-closed `503` if SMTP/webhook unconfigured** | Prevents accidental leakage of buyer IP/drawings over unauthenticated forms and guarantees enquiries never silently vanish behind a fake "Thank you" screen. | Requires buyer friction (two-step channel sharing for technical files) and requires deployer discipline (`SMTP_*` or `ENQUIRY_WEBHOOK_URL` must be configured before launch). |
| **7** | **In-memory `rate-limit.ts` + local `data/enquiries.jsonl` secondary log** | Zero external Redis/DB setup cost for initial deployment; durable delivery relies on SMTP + Webhook rather than local disk. | On serverless platforms (e.g., Vercel), in-memory rate limits reset per cold start/instance and `data/enquiries.jsonl` is ephemeral—durable storage requires a real webhook target (e.g., Sheets/Airtable/DB) or Upstash Redis if high abuse traffic occurs. |
| **8** | **Zero fixed pricing + "When Not to Hire Us" section** | Custom sourcing scope varies wildly by SKU, cluster travel, and lab tests; upfront disqualification cuts low-value "free supplier list" tire-kickers. | Lack of even indicative fee ranges (e.g., discovery sprint bands) may deter legitimate SMEs evaluating budget fit early. |
| **9** | **Deferred Track 02 (`/market-entry`) returns HTTP `404`** | Prevents advertising an unbuilt service line before Track 01 proves paid demand. | Could miss inbound foreign distributor leads if no waitlist or exploratory note exists (intentional trade-off to protect brand credibility). |

---

## 4. Central Configuration & Environment Variables

- [`src/config/site.ts`](src/config/site.ts) — Brand name, sole proprietorship/legal notices, contact display strings, `track02Enabled` flag, navigation/footer structures, and core policy statements (with `NEXT_PUBLIC_*` overrides).
- [`src/config/industries.ts`](src/config/industries.ts) — `active` vs. `planned` sector definitions.
- [`src/config/services.ts`](src/config/services.ts) — 10 modular service definitions (`core` vs. `extended`).

Copy `.env.example` to `.env.local` and supply only verified values:

- `NEXT_PUBLIC_BRAND_NAME` — Public agency name (defaults to `"Independent India Sourcing Desk"`).
- `NEXT_PUBLIC_LEGAL_NAME` — Sole proprietorship / entity disclosure string.
- `NEXT_PUBLIC_REGISTRATION_INFO` — Trade/tax registration identifiers once issued.
- `NEXT_PUBLIC_CONTACT_EMAIL` — Public contact email display string.
- `NEXT_PUBLIC_CONTACT_PHONE` — Public contact phone display string.
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `ENQUIRY_TO_EMAIL`, `ENQUIRY_FROM_EMAIL` — Primary email notification transport.
- `ENQUIRY_WEBHOOK_URL` — Durable webhook endpoint for forwarding validated enquiry JSON payloads (counts as successful delivery if SMTP is not configured).

> **Serverless Hosting Warning:** `data/enquiries.jsonl` is local dev/single-server scratch logging only and **does not** persist on serverless platforms (such as Vercel). Configure `SMTP_*` and/or `ENQUIRY_WEBHOOK_URL` backed by a durable inbox or database, and test `/contact` end-to-end before accepting live buyer briefs.

---

## 5. Development, Testing & Verification

Test suites in `tests/` cover config integrity, dual enquiry forms, API validation/rate-limiting/delivery channels, PDF/CSV export generation, Knowledge Centre completeness, homepage/operational pages, and Track 02 404 route guards.

```powershell
# Run the development server
npm.cmd run dev

# Run the Vitest test suite (11 test files)
npm.cmd test -- --run

# Typecheck
npx.cmd tsc --noEmit

# Lint
npm.cmd run lint

# Production build
npm.cmd run build
```
