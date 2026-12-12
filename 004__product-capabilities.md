# LoopLeads | 2027 Product Capabilities

## Product portfolio, capability inventory, evidence standards and release governance

| Document control | Detail |
|---|---|
| Document ID | LL-COMMS-004 |
| Version | 2.0 — Post-Pivot Product Capabilities |
| Evidence cutoff | December 12, 2026 |
| Owner | Head of Brand & Communications |
| Technical authority | Product / Engineering |
| Classification | Internal — product and communications governance |
| Status | Repository-reconciled; technical and publication sign-off pending |
| Parent documents | [Executive VC Brief](001__executive-vc-brief.md), [Marketing Charter](003__marketing-charter.md) |

## 01. Purpose and authority

This document establishes the canonical product capability inventory for LoopLeads' 2027 media kit. It distinguishes customer value, approved product scope, implementation evidence, release maturity and permissible external claims.

LoopLeads is exclusively a Local Visibility Reporting Platform. Its purpose is to help businesses understand how they are discovered, evaluated and recommended by artificial intelligence, identify observable visibility gaps and determine what to improve.

This inventory is not a product requirements document, service-level agreement, production audit or authorization to release a feature. Engineering architecture decisions and accepted implementation evidence govern technical truth; leadership governs commercial scope. Marketing must not convert an approved design or merged pull request into a general-availability claim.

## 02. Product identity

**Primary brand message:** When AI recommends a business, will it recommend yours?

**Defining customer question:** If I ask ChatGPT for a service like yours near me, will your business be part of the recommendation?

**Brand promise:** Understand your visibility. Discover your gaps. Know what to improve.

LoopLeads combines structured AI research, local business information and visibility diagnostics. It complements traditional SEO, local search and reputation management rather than replacing them. It does not control third-party AI recommendations or guarantee commercial outcomes.

## 03. Capability classification

| Status | Definition |
|---|---|
| GA | Production availability and release approval verified |
| Beta | Explicitly authorized limited customer release |
| Pilot | Explicitly authorized evaluation with identified participants |
| Merged | Implementation merged into the development repository; production availability not established |
| Staging | Preview or staging operation documented; not a public release |
| In review | Implementation exists in an open pull request; not merged |
| Research | Technical feasibility investigated; not a released product capability |
| Planned | Approved direction or roadmap work without verified implementation |
| Deferred | Intentionally postponed or gated |
| Unverified | Evidence insufficient to establish implementation or availability |

No capability is classified GA, beta or pilot in this inventory because corresponding release evidence has not been established. Merged and staging labels may coexist. Research results and fixture tests do not establish production reliability.

Evidence is reconciled against the latest available pull request records, build plan, deployment documentation and architecture decisions. Later approved decisions supersede older conflicting designs.

## 04. Commercial product portfolio

| Product | Price | Customer value | Current maturity |
|---|---|---|---|
| Free baseline Local Visibility Report | $0; one per business per month | Understand foundational visibility signals and initial AI observations | Baseline implementation merged; account delivery merged; public release unverified |
| In-depth Local Visibility Report | $79.99 one-time | Deeper category-specific research and competitive diagnostics | Sandbox checkout merged; deep research engine and paid delivery pending |
| Done-for-you visibility services | Premium price TBD | Professional implementation of prioritized improvements | Leadership-directed; service definition and fulfillment pending |

The baseline and deep reports are separate, immutable, versioned snapshots. The deep report is generated after verified payment; it is not an unlock of hidden baseline data.

The formal free-product name remains an open engineering decision (D1); the descriptive names in this inventory follow the approved corporate narrative and do not settle that naming decision.

## 05. Free baseline report

The baseline is intended to deliver genuine standalone value through an initial, dated assessment of a business's local visibility.

| ID | Capability | Intended output | Evidence / maturity |
|---|---|---|---|
| BL-01 | Business intake | Business name, category, website and market information | Merged, PR #15 |
| BL-02 | Google Places matching | Relevant business profile match | Provider implementation merged, PR #20; data terms review pending |
| BL-03 | Profile and review signals | Available local profile and review observations | Approved scope; actual coverage requires validation |
| BL-04 | Website assessment | Homepage, robots.txt and sitemap checks | Merged, PR #20 |
| BL-05 | NAP consistency | Compare website and Google name/address/phone information | Approved scope, ADR-0009; individual checks require acceptance evidence |
| BL-06 | Foundational checklist | Eleven-item checklist | Merged, PR #20 |
| BL-07 | OpenAI observation | One question, one run using Responses API with web search | Provider implementation merged; initial research observed |
| BL-08 | Gemini observation | One question, one run using Google Search grounding | Provider implementation merged; successful live research not established |
| BL-09 | Report limitations | Dated question, API wording, unavailable-data explanations | Merged, PR #20 |
| BL-10 | Paid-report introduction | Explain additional paid research without hiding generated data | Merged, PR #20 |
| BL-11 | Account access | Owner-only report viewing | Merged, PR #24 |
| BL-12 | Free-report limit | One per business per month | Merged, PR #24; implemented as rolling 30-day check |
| BL-13 | PDF download | Private, ownership-checked PDF | In review, PR #25 |

The baseline has no 0–100 score, per the owner decision recorded in PR #20. A single AI answer is a snapshot, not a representative measurement of recommendation frequency.

The implemented free-report business key uses normalized business name and five-digit ZIP, according to PR #24. The same organization returns to its existing report; a different organization receives a generic limit message without access to the other organization's information. This implementation must not be marketed as perfect business identity resolution.

Approved scan-cost ceiling: $1 per baseline scan. Approximately $0.20 is an engineering planning estimate, not a verified fully loaded production cost.

## 06. In-depth Local Visibility Report

The paid product is designed to provide a more comprehensive assessment than the baseline through category-specific questions, repeated observations and competitive context.

| ID | Capability | Approved scope / intended output | Maturity |
|---|---|---|---|
| DP-01 | Category-specific research | Questions relevant to the business's services | Planned |
| DP-02 | Repeated AI observations | Approximately 40 questions × 3 runs × 2 assistants | Planned; subject to access and budget |
| DP-03 | Query-style analysis | Compare observations across question styles | Planned |
| DP-04 | Competitor comparison | Relevant businesses identified through Places | Planned; initial Places research successful |
| DP-05 | Evidence appendix | Questions and cited sources | Planned |
| DP-06 | Listing self-check | Bing, Apple, Facebook, BBB and Angi information labeled as customer-reported | Planned |
| DP-07 | Separate evidence snapshot | Immutable, versioned deep report | Approved architecture; engine pending |
| DP-08 | Checkout | $79.99 one-time purchase | Sandbox implementation merged, PR #21 |
| DP-09 | Payment verification | Signed, deduplicated webhook queues deep scan | Merged, PR #21 |
| DP-10 | Account delivery | Background generation and authenticated access | Approved; S5 delivery pending |
| DP-11 | Retry and refund | Automatic retry; full refund if not delivered within 24 hours | Approved policy; end-to-end implementation pending |
| DP-12 | Private PDF | Download from customer account | S3 implementation in review; deep integration pending |

The approximate 240 AI requests implied by the approved research design are a planning scope, not a guaranteed number of completed observations. Provider failures and budget exhaustion must reduce reported coverage transparently.

Approved scan-cost ceiling: $15 per deep scan. Approximately $9.50 is a planning estimate. Actual billed costs, retries and infrastructure overhead require measurement.

The sandbox checkout verifies expected payment amount and currency and processes provider events idempotently. A browser success redirect does not grant access. Live payments require separate authorization.

## 07. Premium done-for-you services

Leadership has approved a premium implementation offering as the third commercial tier. Its purpose is to help customers act on visibility improvement opportunities identified by the reporting platform.

Potential service workstreams include business information consistency, website discoverability, local profile improvements, content recommendations and subsequent assessment. These are proposed service design areas, not approved deliverables or guarantees.

| Capability | Status |
|---|---|
| Premium service commercial direction | Leadership approved |
| Defined packages and pricing | Pending |
| Scope, exclusions and deliverables | Pending |
| Customer authorization and access procedures | Pending |
| Staffing, capacity and fulfillment workflow | Pending |
| Service agreements and support commitments | Pending |
| Recurring monitoring or managed-service subscription | Future opportunity; not approved as a live product |

No marketing asset may promise implementation timelines, recommendation placement, revenue improvement or subscription terms before the applicable service definition and approval.

## 08. AI research surface inventory

| Surface | Intended role | Evidence status | Claim boundary |
|---|---|---|---|
| OpenAI Responses API with web search | Sample local business recommendations | Initial live research observed; baseline provider merged | Not equivalent to the consumer ChatGPT app |
| Gemini API with Google Search grounding | Second AI research surface | Baseline provider merged; initial research failed due to quota | Successful live coverage unverified |
| Gemini Maps grounding | Candidate local research method | Research attempted; quota failure | Not a verified product surface |
| Google Places API | Business matching and profile/competitor data | Initial text-search research successful; approved source | Subject to provider terms and caching restrictions |
| Business website | Foundational discoverability checks | Baseline implementation merged | Not a comprehensive SEO audit |
| Other listings | Customer-reported self-check in deep report | Planned | Not independently verified directory scans |
| Google AI Overviews / AI Mode | Not measured under current build rules | Excluded | Do not claim coverage or report missing data as zero |
| Perplexity and other assistants | Potential future evaluation | Deferred or unverified | Do not claim current support |

Vendor use does not imply endorsement, certification or formal partnership.

## 09. Research evidence and limitations

The December 10 research spike used five questions across HVAC and plumbing in Frisco, Plano and Coppell. The documented OpenAI results were:

| Research measure | Recorded result |
|---|---|
| Requests | 90 |
| Successful answers | 59 |
| Failed requests | 31; prepaid credit exhausted |
| Successful answers naming at least one local business from Places top 20 | 97% as reported by the research record |
| Average local businesses named per answer | 3.4 |
| Mean run-to-run Jaccard similarity | 0.47 |
| Questions with identical results across runs | 4 of 29, as reported |
| Approximate time per answer | 18 seconds |
| Estimated search fees per answer | $0.036, excluding tokens |

These are internal research observations, not customer outcomes, production benchmarks or proof of recommendation accuracy. The denominator and matching methodology must accompany any approved external use. Gemini returned quota errors; Google Places text search returned 18–20 businesses per market/category in the documented research.

The observed variability reinforces the need to disclose sample size, date, question and research conditions. The final scoring specification and deep-report methodology remain open. No independently validated ranking or benchmark is asserted.

## 10. Evidence and reporting standards

Each report should identify business scope, geographic context, research date, question, provider surface, model where available, methodology version, sample size and coverage limitations.

| Evidence classification | Meaning |
|---|---|
| OBSERVED | Directly recorded under documented research conditions |
| ESTIMATED | Calculated or inferred using disclosed assumptions |
| UNAVAILABLE | Not measured, failed, unsupported or insufficient evidence |
| Customer-reported | Information supplied by the customer; not independently verified |

Customer-reported is a communications distinction, not an assertion that the current schema defines a fourth evidence enum. The original contract defines OBSERVED, ESTIMATED and UNAVAILABLE.

Unknown values must remain null or explicitly unavailable, never zero. A failed API request must not count as a negative recommendation observation. Fixture data must be labeled example data and must not be used as customer evidence.

Competitor comparisons require defensible matching, relevant category and geography, adequate coverage and a disclosed methodology. Historical comparisons must account for changes in model, question library and methodology.

## 11. Customer account and delivery capabilities

| ID | Capability | Evidence / maturity |
|---|---|---|
| AC-01 | Passwordless email-code authentication | Merged, PR #23 |
| AC-02 | Sign-in, verification and sign-out | Merged, PR #23 |
| AC-03 | Account creation after landing calculator | Merged, PR #24 |
| AC-04 | Account before paid checkout | Merged, PR #24 |
| AC-05 | Account report list | Initial implementation merged, PR #24 |
| AC-06 | Owner-only report detail | Merged, PR #24 |
| AC-07 | Report-ready notification email | Merged, PR #24; live delivery acceptance unverified |
| AC-08 | Private PDF generation and storage | In review, PR #25 |
| AC-09 | Owner-checked short-lived download links | In review, PR #25 |
| AC-10 | Complete account overview, library and settings | S6 planned; initial report list is not full S6 completion |
| AC-11 | Public website sign-up before report request | S7 planned |

ADR-0010 requires every report to belong to a signed-in customer account. Email notifies; it does not deliver attachments or grant authentication or report access by itself.

PR #25 proposes that report results can be viewed while PDF preparation continues, but the Ready label and report-ready notification wait until storage succeeds. Because the pull request remains open, this behavior is not yet a merged capability.

## 12. Acquisition, localization and operational capabilities

| Capability | Evidence / maturity |
|---|---|
| Landing page and lead capture | Merged; staging QA documented December 5 |
| Four-step business calculator | Merged, PR #15; resume and duplicate prevention documented |
| Separate report and marketing consent | Implemented foundation; lifecycle controls incomplete |
| First/last-touch attribution | Implemented foundation; expanded classification pending |
| HubSpot contact synchronization | Outbox implementation; staging QA recorded a validation failure and diagnostic improvement; successful live sync unverified |
| English and Spanish interface foundation | Merged; Spanish public release review outstanding |
| QR campaigns and campaign subdomains | Deferred, F3 |
| Approximate visitor geography | Deferred, F3; must remain distinct from business and placement geography |
| Server-side event spine | Approved design, F4/S8 pending |
| Lifecycle automation and recurring services | Planned/deferred; separate approval required |

These capabilities support acquisition and delivery rather than constituting standalone customer products. Marketing must not advertise deferred campaign infrastructure as operational.

## 13. Architecture and trust controls

The documented stack includes Next.js, React, TypeScript, Tailwind CSS, Vercel, Supabase Postgres, Drizzle and Zod. Supabase Auth, private Supabase Storage, Resend, HubSpot and Stripe are approved components with differing implementation and verification states.

Documented controls include organization-scoped database access, row-level security, immutable snapshots, separate consent records, server-side validation, idempotent intake and verified payment events. The baseline website reader includes documented safeguards against unsafe network destinations.

Account ownership checks are documented in merged PR #24. PDF storage and download controls remain in review. Production security review, operational monitoring, retention implementation and complete acceptance evidence remain outstanding.

No SOC 2 certification, regulatory compliance, uptime guarantee, enterprise SLA or independently audited security claim is authorized by this inventory.

## 14. Release roadmap and acceptance

| Slice | Scope | Evidence as of cutoff |
|---|---|---|
| E1 | Stripe test checkout and signed webhook | Merged, PR #21 |
| R0 | Account architecture and slice plan | Approved, ADR-0010 |
| S1 | Accounts and email-code sign-in | Merged, PR #23 |
| S2 | Free report in account and monthly limit | Merged, PR #24 |
| S3 | Private report PDFs | Open PR #25 |
| S4 | Deep report specification and engine | Planned; Gemini validation outstanding |
| S5 | Paid report delivery and refund workflow | Planned |
| S6 | Signed-in application and settings | Planned; partial foundation exists |
| S7 | Public website and attribution through sign-up | Planned |
| S8 | Production hardening, security review and release | Planned |

The deployment guide describes a minimal production homepage and a preview-only funnel. No independent production check was performed. A merged slice does not establish that its staging migration, configuration or acceptance gate has passed.

Before release, Product/Engineering must verify end-to-end report generation, provider access, cost controls, account isolation, PDF storage, notification delivery, payment reconciliation, refund behavior and production configuration. Leadership must authorize release.

## 15. External claim matrix

| Proposed public wording | Required qualification / gate |
|---|---|
| LoopLeads is developing a Local Visibility Reporting Platform | Consistent with approved corporate identity |
| Understand how supported AI systems discover businesses | Explain sampled research and limitations |
| Free baseline report | Advertise as available only after release; disclose monthly limit |
| In-depth report for $79.99 | Approved price; live purchase availability requires release |
| Competitive visibility analysis | Planned deep-report scope until verified |
| Secure account-based report access | Describe documented controls without broad security guarantees; release verification required |
| Download your report as a PDF | Wait for S3 merge, acceptance and release |
| Done-for-you visibility services | Describe as planned until scope and capacity approved |

Prohibited claims include universal LLM coverage, exact reproduction of consumer AI answers, guaranteed recommendations or revenue, unsupported rankings, fabricated customer outcomes and unverified partner endorsements.

The leadership-reported travel agent outcome is not a verified result of the new software platform. Historical pilot agreements require post-pivot revalidation before being used as product traction.

## 16. Outstanding decisions and dependencies

| Item | Required resolution |
|---|---|
| Formal product naming | Resolve D1 |
| Gemini access and research coverage | Successful measured validation |
| Deep report scoring and methodology | Approved specification and acceptance |
| Google Places data rights | Terms and caching review |
| Background job architecture | Confirm approved implementation choices |
| PDF implementation | Merge and accept S3 |
| Paid report delivery and refunds | Complete S4/S5 and verify end-to-end |
| Spanish release | Qualified review and approval |
| Retention and deletion | Approve policy and verify implementation |
| Premium service definition | Scope, price, capacity and contracts |
| Production availability | S8 acceptance and leadership release approval |

## 17. Governance and maintenance

Product/Engineering should own technical evidence and capability status. Brand & Communications should maintain customer-facing terminology and approved claims. Finance should verify price, cost and payment disclosures. Legal review should address data rights, privacy, consent and service commitments.

Every material capability change should record its ID, description, evidence link, implementation status, release environment, owner, approval date and external claim boundary. Review at each release and before material public communications.

This inventory proposes capability identifiers and communications classifications for governance; it does not replace engineering requirement IDs or authorize new product scope.

## Appendix A. Source register

- [Executive VC Brief v2.0](001__executive-vc-brief.md) and [Marketing Charter v2.0](003__marketing-charter.md).
- Leadership audio transcript response-001.txt and December 12 strategic approval.
- [Build plan](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/build-plan.md).
- [ADR-0009 — Two-tier reports](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/decisions/ADR-0009-two-tier-reports.md).
- [ADR-0010 — Accounts and delivery](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/decisions/ADR-0010-accounts-and-delivery.md).
- [Scan research](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/research/scan-spike-desk-findings.md).
- [Deployment guide](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/deploy.md).
- [Capability matrix](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/cr/capability-matrix.md), historical reconciliation; later decisions take precedence.
- [PR #15 — Calculator](https://github.com/elwoodberry3/loopleadsv2/pull/15).
- [PR #20 — Baseline report](https://github.com/elwoodberry3/loopleadsv2/pull/20).
- [PR #21 — Stripe sandbox](https://github.com/elwoodberry3/loopleadsv2/pull/21).
- [PR #23 — Accounts](https://github.com/elwoodberry3/loopleadsv2/pull/23).
- [PR #24 — Free report in account](https://github.com/elwoodberry3/loopleadsv2/pull/24).
- [PR #25 — Report PDFs](https://github.com/elwoodberry3/loopleadsv2/pull/25), open at evidence cutoff.

PR #23 and #24 merged December 12; PR #25 remains open. These newer records supersede the earlier maturity descriptions in the Executive VC Brief where applicable. The brief itself has not been changed by this update.

No independent source-code audit, test execution, production verification, financial diligence or legal review was conducted.

## Revision history

| Version | Date | Description |
|---|---|---|
| 2.0 | 2026-12-12 | Replaced placeholder with post-pivot product capability inventory, reconciled through PR #25 |
