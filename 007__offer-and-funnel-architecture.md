# LoopLeads | 2027 Offer and Funnel Architecture

## Commercial offer design, customer journeys, conversion controls and account-based delivery

| Document control | Detail |
|---|---|
| Document ID | LL-COMMS-007 |
| Version | 2.0 — Post-Pivot Offer and Funnel Architecture |
| Date | December 12, 2026 |
| Owner | Head of Brand & Communications |
| Technical authority | Product / Engineering |
| Classification | Internal — commercial and product experience governance |
| Status | Approved commercial decisions reconciled; proposed experience controls pending ratification |
| Parent documents | [Executive VC Brief](001__executive-vc-brief.md), [Marketing Charter](003__marketing-charter.md), [Product Capabilities](004__product-capabilities.md), [GTM Strategy](005__gtm-strategy.md), [Positioning and Messaging](006__positioning-and-messaging.md) |

## 01. Purpose and scope

This document defines the commercial architecture of LoopLeads as a Local Visibility Reporting Platform: how a prospect discovers the offer, submits business information, creates an account, receives useful free intelligence, purchases deeper research and optionally expresses interest in implementation services.

The funnel is an acquisition pathway into one account-based product, not a separate transactional application. The objective is qualified customer acquisition and sustainable contribution, with truthful reporting and reliable delivery as non-negotiable constraints.

This document does not replace engineering requirements, architecture decisions, payment terms or release acceptance criteria. ADR-0009 and ADR-0010 govern report generation and account delivery. Where historical funnel designs conflict, the later approved decisions take precedence. New experience recommendations below are proposed, not authorization to change code or launch campaigns.

## 02. Commercial foundation

**Primary message:** When AI recommends a business, will it recommend yours?

**Brand promise:** Understand your visibility. Discover your gaps. Know what to improve.

| Tier | Customer job | Offer | Price | Commercial role |
|---|---|---|---|---|
| 1 — Discover | Understand foundational visibility | Free baseline Local Visibility Report | $0 | Qualified acquisition and trust |
| 2 — Diagnose | Investigate deeper patterns and competitive context | In-depth Local Visibility Report | $79.99 one-time | Initial monetization |
| 3 — Implement | Act on findings with professional help | Done-for-you visibility services | Pending | Planned premium expansion |

The free and paid reports are independent, immutable, versioned snapshots. The free report must provide standalone value. Payment funds new research rather than unlocking already generated data.

No subscription, order bump, recurring charge, discount, artificial scarcity or premium price is approved. Formal free-product naming remains open (D1); descriptive names are used here.

## 03. Decision register and precedence

| Decision | Authority | Treatment |
|---|---|---|
| Landing short VSL and form; email required, category optional | Build plan O1–O2 | Retained |
| HubSpot contact synchronization via nonblocking outbox | O3 | Retained |
| Stepped calculator without payment | O4 | Retained |
| Honest calculating screen | O5–O6 | Retained; locked paid sections superseded |
| Separate baseline and deep reports | ADR-0009 | Supersedes O10 and locked-real-data design |
| Account before free results and payment | ADR-0010 | Supersedes O7–O9 and D15 |
| Supabase Auth one-time email code | ADR-0010 | Supersedes D20 |
| Private PDF storage, owner-only links | ADR-0010 | Approved |
| PDF rendering and readiness behavior | ADR-0010 decision 8, Dec 12 | Approved design; implementation acceptance separate |
| Paid retry and full refund if not delivered within 24 hours | ADR-0009 / ADR-0010 | Approved policy; implementation pending |
| Advertising scale above 5% free-to-paid at about $2/lead | Build plan | Approved planning condition |
| Premium implementation services | Leadership direction | Approved direction; commercial details pending |

Do not revive emailed report attachments, anonymous results access, payment-before-account creation or the old single-snapshot unlock model.

## 04. Offer entitlement matrix

| Capability | Free baseline | Paid in-depth | Premium services |
|---|---|---|---|
| Account required | Yes | Yes | Proposed account-linked inquiry |
| Payment required | No | $79.99 one-time | Pending |
| Frequency | One per business per month; rolling 30-day implementation | Purchase-specific; repeat purchase policy pending | Pending |
| Foundational profile and website checks | Approved scope | Baseline remains separately accessible | Scope pending |
| AI research | One question each on intended OpenAI and Gemini API surfaces, one run | Approx. 40 questions × 3 runs × 2 assistants, subject to coverage | Scope pending |
| Competitor comparison | Not promised | Approved deep scope via Places | Pending |
| Query-style analysis and cited question appendix | Not promised | Approved deep scope | Pending |
| Other listing self-check | Not promised | Customer-reported, labeled as such | Pending |
| PDF | Approved account delivery design | Approved account delivery design | Not established |
| Human implementation | No | No | Planned |

Provider availability, data rights, actual measurements and release acceptance govern delivered scope. The approximate 240 paid research requests are a planning design, not a guaranteed count. No universal AI visibility score is promised; the baseline implementation has no 0–100 score.

## 05. Entry architecture and acquisition taxonomy

| Entry | Intended journey | Maturity / boundary |
|---|---|---|
| Campaign landing page | VSL and lead form → calculator → account → baseline | Preview funnel foundation documented; public release unverified |
| Public website | Education → sign-up → free report request → account | S7 planned |
| Returning customer | Sign in → account library → existing report or eligible new request | Initial account list merged; full S6 pending |
| Report notification | Report link → sign-in if needed → ownership check → report | Approved account design |
| QR / campaign host | Campaign placement → canonical funnel | F3 deferred |
| Premium interest | Account/report CTA → qualified inquiry | Proposed; fulfillment not approved |

Public website, authenticated application and campaign landing experiences must retain distinct purposes while converging on the same customer account. Campaign subdomains are deferred; do not publish invented live routes or QR destinations.

Preserve first and last touch where supported. Distinguish acquisition source, campaign, placement, business geography and approximate visitor geography. Unknown source stays unknown. Do not infer visitor location from business ZIP or QR placement. Expanded acquisition classification and event spine remain dependencies.

## 06. End-to-end journey

```mermaid
flowchart TD
    A[Campaign landing and lead form] --> B[Stepped calculator]
    B --> C[Account sign-up or sign-in]
    W[Public website] --> C2[Account sign-up or sign-in]
    C2 --> I[Business intake]
    C --> E[Eligibility and ownership checks]
    I --> E
    E -->|Eligible| F[Baseline research and account report]
    E -->|Existing own report| L[Return to existing report]
    E -->|Limit or ambiguity| X[Explain next available action]
    F --> R[View baseline findings]
    L --> R
    R -->|Optional| P[Paid offer comparison]
    P --> Q[Authenticated Stripe checkout]
    Q --> V{Verified payment}
    V -->|Pending or failed| N[Payment status or retry checkout]
    V -->|Verified| D[Background deep research]
    D -->|Delivered| T[Paid report in account]
    D -->|Failure| H[Retry then refund if not delivered within 24 hours]
    T -->|Optional and planned| S[Premium service interest]
```

The diagram is a commercial journey, not a database state machine. It does not prescribe when baseline work begins relative to sign-up; the approved constraint is that free results cannot be shown until account ownership is established. Payment confirmation, report generation, PDF storage and notification delivery are separate states.

## 07. Landing page architecture

The approved campaign landing concept uses a short video sales letter and lead form. Proposed content order:

1. Defining customer question and clear free offer.
2. Plain-language explanation of AI-assisted discovery.
3. Short VSL demonstrating the problem and report purpose.
4. Lead form with required email and optional category.
5. What the baseline includes and what it does not.
6. Process explanation, account requirement and monthly limit.
7. FAQ, privacy information and relevant terms.

Proposed post-release headline: **When AI recommends a business, will it recommend yours?**

Proposed CTA: **Start my free report.**

Supporting disclosure: One free report per business per month. Account required. AI observations are sampled API responses and may differ from consumer-facing assistant answers.

Use only after free-offer release. Before release, use development-status messaging and an interest CTA only if authorized intake exists. No fabricated testimonial, countdown, score, revenue-loss calculator or unsupported adoption statistic.

Lead submission must not depend on successful HubSpot synchronization. Preserve server validation, duplicate prevention, approved rate limits and bot controls. Marketing permission must remain separate from report-related processing.

## 08. Calculator and account checkpoint

The four-step calculator is a business-intake experience, not a financial return estimator. It collects the information needed to scope a report. A website may be omitted. Exact field order and validation are owned by Engineering; do not introduce additional required fields through marketing copy.

| Stage | Experience objective | Proposed acceptance |
|---|---|---|
| Intake start | Explain why business information is needed | Clear scope and progress |
| Business details | Capture identifiable business and service information | Server validation; correctable errors |
| Market context | Establish relevant geography | Distinguish business market from visitor location |
| Review / completion | Confirm submitted details | Preserve Back/resume and prevent duplicate requests |
| Account checkpoint | Explain why sign-up is required | Prefill landing email; one-time email code |
| Account return | Resume the appropriate report journey | Verify identity and ownership |

Supabase Auth uses one-time email codes, not passwords or magic links. Other sign-in methods require a new decision. One prospect organization per lead remains the approved model; multiple businesses per account are not assumed.

Proposed checkpoint copy: **Create your account to see your report. Your reports will be available here when you return.**

The approved free limit is one per business per month. PR #24 documents normalized business name and five-digit ZIP and a rolling 30-day check. Same-organization requests return to the existing report; another organization receives a generic limit message without disclosure of another customer's information. This is not perfect business identity resolution.

## 09. Baseline generation and results experience

Approved baseline scope includes Google profile and review signals through Places, website and crawlability checks, name/address/phone consistency and one question each on the intended OpenAI and Gemini API surfaces.

The merged baseline implementation includes an eleven-item checklist and dated AI observations. Actual coverage may differ. The scan ceiling is $1; the job stops at its budget and marks remaining checks not measured.

Proposed results hierarchy:

| Section | Purpose |
|---|---|
| Business and scope | Identify the assessed business, category, market and date |
| Foundational checks | Show completed checks and evidence |
| AI observations | Show question, provider surface and actual sampled result |
| Unavailable measurements | Explain incomplete or unsupported checks |
| Improvement opportunities | Identify practical issues to investigate |
| Paid comparison | Explain additional research offered separately |
| Account actions | Return to library and download PDF when available |

A one-question observation is a snapshot, not a verdict. A failed request is not a negative recommendation observation. Do not manufacture scores, hidden results or causal ranking explanations.

Progress must reflect actual work, not an invented countdown or percentage. Approved ADR-0010 decision 8 allows results to appear once the scan finishes while PDF preparation continues; the Ready label and report-ready email wait until PDF storage succeeds. Implementation acceptance remains separate.

## 10. Paid conversion architecture

The paid offer should be presented after meaningful baseline value is available, without blocking access to free findings. The proposed conversion mechanism is a transparent scope comparison.

**Proposed headline:** Go deeper into your local visibility for $79.99.

**Proposed CTA:** Get in-depth report.

Explain category-specific research, repeated observations, competitive comparison, query-style analysis and evidence appendix. Clearly state the one-time price, account requirement, actual supported coverage and applicable delivery/refund terms before payment.

Do not imply that purchase guarantees recommendations, improves rankings automatically or includes human implementation. No automatic enrollment into a recurring service.

The checkout is authenticated and uses Stripe. Sandbox implementation is merged (PR #21); live payment authorization is not established. Only a verified signed webhook may mark a purchase paid and queue deep generation. Browser redirects, client events and CRM records are not payment authority.

Duplicate webhook delivery must not produce duplicate scans or charges. Returning customers must be able to recover their purchase state without being asked to pay again for the same order.

## 11. Paid fulfillment and account delivery

The approved deep scan runs in the background after verified payment. The scan ceiling is $15; remaining measurements are labeled unavailable if the ceiling is reached.

| Milestone | Customer communication | Authority |
|---|---|---|
| Checkout initiated | Continue to secure checkout | Actual checkout state |
| Payment pending | Confirming your payment | No paid access yet |
| Payment verified | Payment received; preparing your report | Verified webhook |
| Scan in progress | Report is being prepared | Actual job state |
| Scan complete, PDF pending | Findings available; PDF being prepared | Approved ADR-0010 design |
| Ready | Your report is ready in your account | PDF stored and readiness criteria met |
| Failure | Explain actual retry status | Job record |
| Refund | Communicate confirmed refund status | Stripe / Finance reconciliation |

Approved failure policy: automatic retry, then full refund through Stripe if delivery cannot be completed within 24 hours. Do not promise this operationally until S5 implementation and customer terms are accepted. Exact retry schedule, deadline clock and support escalation details require engineering/operations confirmation.

PDFs are generated from the immutable snapshot using headless Chromium to match the report page, with tagged output intended for screen readers. Private Supabase Storage and owner-checked signed download links lasting 60 seconds are approved. Do not claim accessibility certification.

Email is notification only. No attachments, emailed bearer access or sign-in links. Report pages require sign-in and server-side ownership checks. The customer may close the browser and later return to the same report without a second charge.

## 12. Premium service inquiry architecture

Premium services are a leadership-approved direction, not a released package. Proposed flow: report findings → optional interest CTA → qualification → scope review → approved proposal → authorized contract and fulfillment.

Qualification may cover business identity, relevant findings, implementation priorities, decision authority, access requirements and timing. Collect only necessary information under approved consent and privacy rules.

No premium checkout, quoted price, delivery date, service guarantee or recurring plan is authorized. Before commercial activation, leadership must approve scope, exclusions, pricing, staffing, capacity, customer access procedures, contracts, support and acceptance criteria.

## 13. Lifecycle communications

| Trigger | Type | Proposed action |
|---|---|---|
| Account verification | Transactional | Send one-time code |
| Report ready | Transactional | Link to authenticated report page |
| Payment / delivery issue | Transactional | Communicate actual status and support path |
| Incomplete intake | Proposed marketing or service follow-up | Classify purpose and obtain applicable approval before sending |
| Baseline education | Promotional if encouraging purchase | Explain findings and optional paid scope with permission |
| Paid report interpretation | Service or promotional depending on purpose | Keep support distinct from upsell |
| Premium interest | Requested follow-up | Respond within approved scope |
| Reassessment invitation | Promotional | Permission and eligibility required |

No automated cadence, abandonment campaign or recurring reassessment is approved by this document. Marketing suppression and consent changes must be honored. Resend and HubSpot responsibilities must follow engineering integration decisions; CRM failure cannot block report delivery.

## 14. Exception and recovery matrix

| Exception | Proposed customer experience / control |
|---|---|
| Invalid or incomplete intake | Explain correction without discarding valid information |
| Ambiguous business match | Request clarification; do not silently select an unrelated business |
| Duplicate submission | Resume existing eligible request; avoid duplicate work |
| Free limit reached | Explain limit without revealing other account data |
| Expired or invalid code | Offer approved resend path; retain rate limits |
| Cross-account access | Deny access without disclosing report existence or contents |
| Provider quota / timeout | Label affected measurements unavailable |
| Scan budget reached | Stop further work and disclose coverage |
| Checkout canceled | Return to baseline or paid comparison; no charge claim |
| Payment pending | Reconcile status; do not queue paid scan prematurely |
| Duplicate webhook | Idempotent handling |
| PDF storage failure | Keep report out of Ready; preserve approved findings access behavior |
| Expired download link | Reauthenticate or recheck ownership and issue new link |
| Notification failure | Preserve account access; retry independently as supported |
| Paid delivery failure | Retry and refund under approved policy once implemented |
| Unsupported category | Explain limitations; do not advertise unsupported coverage |

These are proposed experience acceptance scenarios. Engineering owns actual state transitions and implementation.

## 15. Funnel measurement and attribution

Use verified server-side records for business outcomes. The following are conceptual measurement milestones, not new engineering event names.

| Milestone | Measure |
|---|---|
| Qualified landing visit | Eligible acquisition traffic |
| Lead accepted | Deduplicated eligible lead count |
| Calculator completed | Completed sessions / eligible starts |
| Account verified | Verified accounts / eligible sign-up starts |
| Baseline completed | Completed baseline reports / eligible requests |
| Baseline viewed | Unique authorized viewers / completed reports |
| Checkout started | Eligible checkout starts |
| Payment verified | Unique paying customers and verified orders |
| Paid report ready | Delivered orders / verified paid orders |
| Refund confirmed | Refunded orders / verified paid orders |
| Premium inquiry | Qualified implementation interest |

Free-to-paid conversion = unique eligible baseline customers purchasing / eligible completed baseline customers. Lead-to-paid conversion uses eligible leads as denominator and must be reported separately. Cohorts, attribution windows and deduplication must follow ratified GTM conventions; the proposed 30-day measurement window is not the same as the free-report eligibility limit.

The full server-side event spine (F4/S8) remains pending. Map milestones to the approved event catalog before implementation. Keep test and production data separate; do not send report contents, personal data or sensitive identifiers to advertising analytics.

## 16. Economics and conversion guardrails

| Input | Approved planning basis |
|---|---|
| Baseline price | $0 |
| Paid report price | $79.99 |
| Baseline scan ceiling | $1 |
| Deep scan ceiling | $15 |
| Expected scan costs | Approximately $0.20 and $9.50; estimates |
| Advertising scale condition | Above 5% free-to-paid conversion at approximately $2/lead |

Illustrative cohort: 100 eligible acquired leads at $2 each, all completing baseline scans at the $1 ceiling, five paid orders at $79.99 and five deep scans at the $15 ceiling. Gross sales are $399.95; acquisition and scans total $375; residual is $24.95 before payment fees, refunds, infrastructure, labor and other costs. This is not actual performance or a forecast.

Measure actual acquisition, successful and failed scan costs, net sales, refunds and other variable costs. Optimize contribution and usefulness, not clicks alone. Do not scale merely because the simplified threshold is reached; Finance must confirm acceptable economics and operational capacity.

## 17. Conversion experimentation

| Proposed test | Primary metric | Guardrail |
|---|---|---|
| Question-led vs educational landing headline | Eligible baseline completions per visit | Accurate offer comprehension |
| Report example vs explanatory VSL | Qualified completion | Clearly labeled examples |
| Account checkpoint explanation | Verified account activation | No bypass of ownership controls |
| Paid scope comparison | Verified free-to-paid conversion | Free usefulness and refund outcomes |
| Progress and status copy | Completion and support burden | Truthful state communication |

Register tests in [Marketing Experiment Register](010__marketing-experiment-register.md) and reconcile with GTM and messaging experiment IDs. Do not change pricing, entitlement, account placement, research scope or consent through an experiment without approval. No dark patterns, forced upsells or misleading urgency.

## 18. Release gates and acceptance

| Engineering slice | Commercial acceptance dependency |
|---|---|
| E1 | Sandbox purchase and signed webhook; documented passed Dec 11 |
| S1 | Account sign-up, sign-out and return on another device |
| S2 | Free report in account, monthly limit and notification |
| S3 | Owner-only PDF download and readiness after storage |
| S4 | Deep engine, validated provider coverage and $15 ceiling |
| S5 | Paid delivery, browser-close recovery, retry/refund |
| S6 | Account overview, library, detail and settings |
| S7 | Public website and campaign paths converge on account |
| S8 | Production security, event spine, NFRs and leadership release |

The existing Product Capabilities inventory records S1/S2 merged and S3 in review through PR #25. ADR-0010 now explicitly includes the Dec 12 PDF method decision; approval of that design does not prove merge or deployment. This document does not independently refresh PR status.

Marketing G0–G5 gates remain proposed under the charter. No production launch, live checkout, Spanish release or QR campaign is authorized by this document.

Proposed cross-functional acceptance includes mobile and desktop journey checks, keyboard and screen-reader usability, truthful status copy, duplicate handling, account isolation, payment reconciliation, cost limits, provider failure handling, PDF access, consent and attribution. Engineering must define executable tests and evidence.

## 19. Ownership and change control

| Function | Accountability |
|---|---|
| Executive leadership | Offer, pricing, material scope and release approval |
| Brand & Communications | Offer presentation, copy, claims and funnel hypotheses |
| Product/Engineering | Routes, state, entitlements, authentication, scans and delivery |
| Finance | Payment, refund, cost and contribution reconciliation |
| Customer operations | Support and premium readiness |
| Authorized legal review | Terms, privacy, consent and customer claims |

These are functional accountabilities, not verified staffing. Material changes require documented impact assessment, approval and reconciliation across the media kit and engineering decisions. Record decisions in [Executive Decision Log](012__executive-decision-log.md).

## 20. Outstanding decisions and sources

Pending: formal product naming; final deep methodology and scoring; successful Gemini validation; data rights review; repeat paid purchase rules; production acceptance; Spanish review; customer terms and refund operational details; premium pricing and fulfillment; campaign budgets and measurement conventions.

Sources:

- [Executive VC Brief](001__executive-vc-brief.md), [Marketing Charter](003__marketing-charter.md), [Product Capabilities](004__product-capabilities.md), [GTM Strategy](005__gtm-strategy.md), [Positioning and Messaging](006__positioning-and-messaging.md), all v2.0.
- [ADR-0009 — Two-tier reports](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/decisions/ADR-0009-two-tier-reports.md), approved Dec 10.
- [ADR-0010 — Accounts and delivery](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/decisions/ADR-0010-accounts-and-delivery.md), including Dec 12 PDF decision.
- [Development build plan](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/build-plan.md), approved funnel decisions and slice gates.
- [PR #21](https://github.com/elwoodberry3/loopleadsv2/pull/21), [PR #24](https://github.com/elwoodberry3/loopleadsv2/pull/24), [PR #25](https://github.com/elwoodberry3/loopleadsv2/pull/25), maturity as recorded in Product Capabilities.

The journey diagram, page hierarchy, copy, exception experiences, measurement milestones and acceptance recommendations are proposed commercial architecture. No independent production test, source-code audit, legal review or campaign validation was performed. No application code or other media kit document is changed by this revision.

## Revision history

| Version | Date | Description |
|---|---|---|
| 2.0 | 2026-12-12 | Replaced placeholder with post-pivot offer and account-based funnel architecture reconciled to ADR-0009 and ADR-0010 |
