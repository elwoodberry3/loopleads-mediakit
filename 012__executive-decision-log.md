# LoopLeads | 2027 Executive Decision Log

## Strategic authority, decision provenance, execution gates and change governance

| Control | Detail |
|---|---|
| Document ID | LL-COMMS-012 |
| Version | 2.0 — Post-Pivot Executive Decision Log |
| Date | December 12, 2026 |
| Steward | Head of Brand & Communications |
| Final authority | Steve Berry, Founder / Executive Leadership |
| Classification | Internal — executive governance; no restricted customer records |
| Status | Recorded approvals distinguished from proposed governance and pending decisions |

## 01. Executive mandate

This register is the authoritative communications-side record of material decisions affecting LoopLeads. Its purpose is to prevent recommendations from becoming policy without approval, preserve the rationale for strategic changes, reconcile conflicting documents and connect decisions to accountable execution and acceptance evidence.

LoopLeads is exclusively a Local Visibility Reporting Platform. The approved commercial direction is a free baseline report, a $79.99 one-time in-depth report and planned premium done-for-you visibility services.

Approval of strategy does not constitute approval of a production release, campaign, budget, contractual commitment, customer claim or financial disclosure. A merged pull request is not equivalent to production acceptance. This register indexes engineering decisions without replacing their controlling ADRs.

## 02. Authority and source precedence

| Authority | Governs |
|---|---|
| Explicit founder / leadership approval | Corporate strategy, material offer changes, budget and release authorization |
| Approved engineering ADR and change decision | Technical architecture and product behavior within scope |
| Executed agreement and approved terms | Obligations to the affected customer |
| Accepted production evidence | Actual operational status |
| Finance-reconciled records | Actual financial outcomes |
| Authenticated customer evidence and permission | Customer statements and authorized publication |
| Approved media kit narrative | Corporate messaging within verified factual boundaries |
| Drafts, AI analysis, experiments and scenarios | Recommendations only |

Resolve conflicts by scope and authority, not merely by file date. Later approved ADRs supersede conflicting earlier design. Preserve historical records and identify the superseding decision. Do not reinterpret an open item as approved because a related feature was merged.

The original leadership approval of December 12 covers the strategic reconciliation, not blanket ratification of the subsequently drafted operating documents. The current instruction to update this file authorizes documentation, not the pending decisions below.

## 03. Decision types and lifecycle

Types: STRATEGY, BRAND, PRODUCT, ARCHITECTURE, COMMERCIAL, RELEASE, BUDGET, MARKET, RESEARCH, CLAIMS, PRIVACY, RISK and GOVERNANCE.

| Decision status | Meaning |
|---|---|
| PROPOSED | Recommendation awaiting authority |
| PENDING | Specific unresolved decision requiring evidence or approval |
| APPROVED | Explicit authorization within stated scope |
| REJECTED | Authority declined the option |
| DEFERRED | Deliberately postponed; not a commitment |
| SUPERSEDED | Replaced by identified later decision |
| WITHDRAWN | Proposal removed before approval |

Track execution separately: NOT STARTED, IN PROGRESS, MERGED, ACCEPTANCE PENDING, ACCEPTED, RELEASED, BLOCKED or NOT APPLICABLE. Record evidence and environment for each transition. APPROVED does not imply RELEASED. Unknown status remains unknown.

## 04. Approved strategic decision register

The following ten identifiers preserve the December 12 strategic reconciliation. Authority: founder / leadership approval recorded in the conversation and document 001. Dates refer to the recorded approval, not necessarily the original inception of the strategy.

| ID | Approved decision | Rationale / execution boundary |
|---|---|---|
| LL-BRAND-001 | Complete strategic pivot to local AI visibility intelligence | Align company identity with the product being developed |
| LL-BRAND-002 | Table the former missed-call lead recovery proposition | Historical context only; no current offering or future release promise |
| LL-BRAND-003 | Exclusive current focus on Local Visibility Reporting | Avoid competing narratives and misleading capability claims |
| LL-BRAND-004 | Free baseline report as entry offer | Accessible diagnostic; release and eligibility controls apply |
| LL-BRAND-005 | $79.99 one-time in-depth report | Separate paid research; no subscription implication |
| LL-BRAND-006 | Premium done-for-you service direction | Planned only; no approved package or fulfillment commitment |
| LL-BRAND-007 | Travel agent example requires substantiation before external use | Leadership-reported qualitative evidence, not verified software outcome |
| LL-BRAND-008 | Premium pricing and fulfillment remain unresolved | Approval of direction does not approve commercial terms |
| LL-BRAND-009 | Corporate positioning, mission, vision, promise and message architecture | Use canonical wording in documents 001 and 006 |
| LL-BRAND-010 | Reconcile the media kit with the approved strategic direction | Documents 001 and 003–012 updated; external release separately gated |

LL-BRAND-008 records an approved boundary, not an approval of the pending price or service design. LL-BRAND-007 records an evidence requirement, not a verified testimonial.

### Canonical narrative

Positioning: LoopLeads is a Local Visibility Reporting Platform that helps service-based businesses understand and improve how they are discovered, evaluated and recommended by artificial intelligence.

Core question: If I ask ChatGPT for a service like yours near me, will your business be part of the recommendation?

Headline: When AI recommends a business, will it recommend yours?

Mission: To empower businesses with the intelligence they need to become more discoverable in an AI-driven world.

Vision: A future where every business, regardless of size or marketing budget, has the intelligence necessary to compete for visibility in AI-powered discovery.

Brand promise: Understand your visibility. Discover your gaps. Know what to improve.

Use the approved boilerplate in document 001. Accompany pre-release messaging with accurate development status. No guarantee of recommendations, ranking or revenue is authorized.

## 05. Approved engineering and commercial decisions — indexed

The LL-ENG identifiers below are proposed cross-reference identifiers for this register, not new engineering ADRs. Authority is the owner approval documented in the linked source.

| ID | Date | Decision | Controlling source |
|---|---|---|---|
| LL-ENG-001 | Dec 10 | Separate free baseline and paid deep research; two immutable versioned snapshots; no locked real findings | ADR-0009 |
| LL-ENG-002 | Dec 10 | Baseline $0; $1 per-scan ceiling; one question per intended assistant, one run | ADR-0009 |
| LL-ENG-003 | Dec 10 | Deep report $79.99; $15 ceiling; generate only after verified Stripe webhook | ADR-0009 |
| LL-ENG-004 | Dec 10 | Stop at scan ceiling; mark remaining checks not measured | ADR-0009 |
| LL-ENG-005 | Dec 10 | Google Places approved for matching/profile and competitor data subject to terms | ADR-0009 |
| LL-ENG-006 | Dec 10 | Automatic retry; full refund if paid report cannot be delivered within 24 hours | ADR-0009 |
| LL-ENG-007 | Dec 10 | Ads scale only above 5% free-to-paid conversion at about $2 per lead | Build plan |
| LL-ENG-008 | Dec 11 | All reports belong to signed-in owning account; email notifies, does not deliver | ADR-0010 |
| LL-ENG-009 | Dec 11 | Funnel signup after calculator before free results; public site signup before report | ADR-0010 |
| LL-ENG-010 | Dec 11 | Supabase Auth one-time email code; notification links do not authenticate | ADR-0010 |
| LL-ENG-011 | Dec 11 | One free report per business per month; account before checkout | ADR-0010 |
| LL-ENG-012 | Dec 11 | Private Supabase Storage, owner-checked short-lived download; Ready requires stored PDF | ADR-0010 |
| LL-ENG-013 | Dec 11 | S1–S8 account-based MVP sequence and acceptance gates; F3 deferred | Build plan / ADR-0010 |
| LL-ENG-014 | Dec 12 | Headless Chromium prints immutable report page; results visible after scan; Ready/email wait for PDF; 60-second download links | ADR-0010 decision 8 |

The last entry reflects the current ADR text retrieved for this revision. It is a design decision, not evidence that S3 has been accepted. Earlier build-plan sections still list some resolved items as open; the dated approved ADRs and revised plan control those specific conflicts.

Approved deep scope includes category-specific research, Places competitor comparison, approximately 40 questions × 3 runs × 2 assistants, query-style split, cited question appendix and explicitly self-reported listing checks. Actual successful coverage must be disclosed; provider failure cannot be represented as a negative visibility finding.

## 06. Superseded and deferred decision history

| Reference | Former direction | Current disposition |
|---|---|---|
| LL-BRAND-002 | Missed-call lead recovery as primary proposition | Deferred; not current commercial scope |
| O10 / earlier O5–O6 locked sections | Generate full report before payment and unlock same snapshot | Superseded by ADR-0009; honest progress remains |
| O7 | Free report emailed as 24-hour download link | Superseded by ADR-0010 |
| O8–O9 | Payment before account; premium report emailed | Superseded by ADR-0010 |
| D15 / D20 | Open account timing and authentication choice | Resolved by ADR-0010 |
| F3 | QR placement, campaign subdomains and approximate visitor geography | Deferred in revised plan |
| Historical commercial assumptions | Earlier setup fees, subscriptions and scale scenarios | Not current offer or verified financial evidence |

Preserve original agreements and historical evidence separately. Strategic supersession does not cancel executed contractual obligations. Authorized review must determine any affected customer obligations.

## 07. Pending executive decision backlog

Priority P0 means prerequisite to the relevant release, spend or disclosure; P1 means important to controlled validation; P2 means future opportunity. Priorities, proposed owners and IDs below are recommendations, not approved assignments. All entries are PENDING unless explicitly noted.

| ID | Priority | Decision required | Proposed accountable function | Gate / acceptance evidence |
|---|---|---|---|---|
| LL-DEC-001 | P0 | Ratify marketing charter and delegated authority | Leadership | G0; signed authority matrix |
| LL-DEC-002 | P0 | Assign named functional owners and escalation delegates | Leadership | G0; accepted responsibilities |
| LL-DEC-003 | P0 | Confirm formal free-product name (D1) | Leadership / Brand | G0; consistent product and copy |
| LL-DEC-004 | P0 | Approve research protocol, consent and recruitment | Leadership / Research | G0; authorized protocol |
| LL-DEC-005 | P0 | Approve legal identity, corporate disclosures and external contacts | Leadership / Legal | External publication; verified records |
| LL-DEC-006 | P0 | Approve privacy, retention, provider terms and data handling | Legal / Engineering | G1/G2/S8; accepted controls |
| LL-DEC-007 | P0 | Confirm baseline coverage and production acceptance | Engineering / Leadership | G1; accepted tests and limitations |
| LL-DEC-008 | P0 | Accept PDF readiness, account ownership and delivery controls | Engineering | S3; access and failure tests |
| LL-DEC-009 | P0 | Resolve deep methodology, Gemini coverage and cost evidence | Engineering / Research | S4; staging acceptance under ceiling |
| LL-DEC-010 | P0 | Authorize live Stripe and paid delivery/refund terms | Leadership / Finance / Engineering | G2/S5; reconciliation and accepted terms |
| LL-DEC-011 | P0 | Approve production release | Leadership | S8; security, NFR and release evidence |
| LL-DEC-012 | P0 | Approve validation budget, caps and spend delegates | Leadership / Finance | G3; approved budget |
| LL-DEC-013 | P0 | Ratify measurement definitions, cohort clock and event mapping | Product / Analytics / Finance | G3; accepted instrumentation |
| LL-DEC-014 | P0 | Set contribution, coverage, refund and support guardrails | Leadership / Finance / Product | G3/G4; numeric criteria |
| LL-DEC-015 | P1 | Ratify HVAC/plumbing and Frisco/Plano/Coppell beachhead | Leadership / Marketing | Before recruitment or targeted campaign |
| LL-DEC-016 | P1 | Ratify pilot samples, weights, targets and decision bands | Leadership / Research | Before pilot enrollment |
| LL-DEC-017 | P1 | Ratify experiment priorities and authorize individual protocols | Leadership / Marketing | Before each execution |
| LL-DEC-018 | P1 | Ratify messaging, objection library and support process | Brand / Product / Operations | Before external activation |
| LL-DEC-019 | P1 | Revalidate historical pilot agreements and participant scope | Operations / Legal | Before current enrollment or traction claim |
| LL-DEC-020 | P1 | Authenticate travel agent case and obtain publication permission | Research / Legal / Finance | Before case-study release |
| LL-DEC-021 | P1 | Approve Spanish review and localized release | Brand / Product | Before Spanish public activation |
| LL-DEC-022 | P1 | Ratify competitive watchlist and benchmark protocol | Marketing / Research | Before benchmark execution or comparison claims |
| LL-DEC-023 | P1 | Approve external media kit edition and newsroom readiness | Leadership / Brand | Verified claims, contacts and access |
| LL-DEC-024 | P0 | Authorize acquisition scale after mature cohort evidence | Leadership / Finance | G4; above-5% condition and acceptable contribution |
| LL-DEC-025 | P2 | Approve premium scope, price, staffing, contracts and fulfillment | Leadership / Finance / Operations | G5; service readiness |
| LL-DEC-026 | P2 | Decide recurring assessment or managed service model | Leadership | Evidence of demand and viable economics |
| LL-DEC-027 | P1 | Resolve remaining engineering choices (D4 n8n, D5 durable jobs, final category source) | Engineering / Owner | Relevant engineering acceptance; confirm latest status |
| LL-DEC-028 | P1 | Approve fundraising posture and verified financial disclosures if needed | Leadership / Finance | Before investor circulation |

Due dates are TBD until owners accept assignments. A priority does not authorize expenditure or establish a calendar commitment. G0–G5 are proposed charter gates; S1–S8 are approved engineering slices. Verify current engineering decisions before treating inherited open items as unresolved.

## 08. Release and commercial gate governance

| Gate | Decision evidence | Authority |
|---|---|---|
| G0 Foundation | Narrative, protocol, consent and claim controls | Leadership |
| G1 Baseline readiness | Accepted baseline and account delivery; accurate limitations | Product/Engineering and leadership as applicable |
| G2 Paid readiness | Accepted deep engine, live payment authorization, delivery and refund process | Leadership / Finance / Engineering |
| G3 Controlled acquisition | Approved spend, instrumentation, support and compliant copy | Leadership / Finance |
| G4 Scale | Mature repeatable cohorts above 5% conversion at about $2 CPL; acceptable contribution and capacity | Leadership / Finance |
| G5 Premium readiness | Approved service terms, pricing, capacity and fulfillment | Leadership |

Marketing gates are proposed operating controls and cannot override engineering release authority. No gate is certified passed by this register. Engineering S8 requires accepted security, event spine, nonfunctional checks and leadership release. A limited preview or sandbox transaction is not production launch.

At the document 004 evidence cutoff, S1/S2 were merged and S3 was in review. This revision refreshes ADR decisions, not pull-request or production status. Obtain current acceptance evidence before execution.

## 09. Financial decision controls

Approved planning inputs: $79.99 one-time price, $1 baseline scan ceiling, $15 deep scan ceiling, approximately $2 CPL and conversion above 5% before ad scale. Expected scan costs are estimates, not actual margins.

Illustration only: 100 eligible leads, 100 completed baselines, five paid orders, $2 CPL and maximum scan costs yield $399.95 gross sales minus $375 acquisition and scan costs = $24.95 residual before other expenses. Exactly 5% fails the approved above-5% scale condition. Refunds, fees, retries, labor, infrastructure and taxes must be accounted for before a contribution decision.

No budget, revenue forecast, funding round, valuation, actual ARR, premium revenue or financial target is authorized here. Finance must reconcile actual receipts, refunds and costs. Do not use hypothetical historical financial scale as a present company fact.

## 10. Evidence and claims governance

Every material external claim needs exact wording, source, evidence class, reporting period, denominator where applicable, owner, approval and review date. Distinguish approved positioning from verified capability and customer outcome.

The five historically signed agreements are not verified current enrollment. The travel agent example is leadership-reported qualitative evidence concerning visibility services, not proven software performance. Obtain appropriate consent, intervention records, dates, referral evidence and financial corroboration before external use.

Do not claim guaranteed AI recommendations, universal provider coverage, exact replication of consumer AI results, causal revenue impact, formal vendor partnerships or security certifications without supporting authority. Missing data is unknown, not zero. Keep raw customer and financial records outside the media kit; verify actual repository access controls.

## 11. Decision request and approval procedure

1. Register the issue and identify the governing source.
2. Describe the decision needed, alternatives (including no change), recommendation and rationale.
3. Assess customer, financial, engineering, legal, privacy, brand and operational impacts.
4. Identify dependencies, risks, evidence gaps, reversibility and acceptance criteria.
5. Obtain explicit approval from the appropriate authority with scope, conditions and date.
6. Assign an accountable owner, due date and execution evidence.
7. Reconcile affected documents, assets, ADRs and experiments.
8. Review actual results; close execution only when acceptance is evidenced.

Silence, draft circulation, AI-generated recommendations and repository commits are not approvals. Emergency containment within delegated authority may precede review; record the incident and subsequent authorization. Do not use emergency handling to bypass release or spend controls.

## 12. Reusable decision record

| Field | Entry |
|---|---|
| Decision ID / title / type | TBD |
| Requester / date / source | TBD |
| Problem and scope | TBD |
| Alternatives and tradeoffs | TBD |
| Recommendation and rationale | TBD |
| Evidence / assumptions / unknowns | TBD |
| Risk and impact assessment | TBD |
| Dependencies and affected documents | TBD |
| Decision authority / exact approval / date | TBD |
| Decision status / conditions | TBD |
| Execution owner / due date | TBD |
| Acceptance criteria / evidence / environment | TBD |
| Execution status / review date | TBD |
| Supersedes / superseded by | TBD |

Retain rejected alternatives and material amendments. Use stable IDs and append dated changes rather than silently rewriting approvals. Do not fabricate signatures or backdate approval.

## 13. Document reconciliation and ownership

| Document | Governing responsibility |
|---|---|
| 001 Executive VC Brief | Corporate narrative, investor evidence boundaries |
| 003 Marketing Charter | Proposed authority and operating controls |
| 004 Product Capabilities | Technical claims and maturity |
| 005 GTM Strategy | Proposed market and commercial execution |
| 006 Positioning and Messaging | Approved narrative and proposed copy |
| 007 Offer and Funnel Architecture | Entitlements, journey and release dependencies |
| 008 Competitive Intelligence | Competitor evidence and comparison hypotheses |
| 009 Pilot Validation Scorecard | Proposed cohort evidence and acceptance measures |
| 010 Marketing Experiment Register | Twelve proposed canonical experiments |
| 011 Customer Voice and Objections | Eighteen anticipated objections and evidence stewardship |
| 012 Executive Decision Log | Material approvals, pending decisions and change traceability |

The ten downstream and top-level documents preceding this register (001, 003–011) have post-pivot revisions. Document 002 is not established as a current media-kit authority in this review. Do not infer its status. Historical library copies remain historical; this update does not alter them.

## 14. Executive review and escalation

Proposed cadence: weekly dependency and execution review; monthly commercial evidence and decision review; quarterly strategy and governance review. Leadership must ratify cadence and delegates.

Escalate material privacy/security incidents, payment integrity failures, misleading claims, unauthorized spend, broken delivery or breached scan ceilings immediately through authorized channels. Pause affected activity within delegated authority. Preserve evidence and customer obligations. No numerical incident SLA is established here.

## 15. Executive decision dashboard

| Register category | Recorded count / status |
|---|---|
| Strategic approval/boundary entries | 10 |
| Indexed approved engineering/commercial entries | 14 |
| Proposed pending decision entries | 28 |
| Newly authorized budgets or launches | None |
| Production release certified by this revision | No |
| Current verified pilot outcomes | Not established |
| Named owners and due dates for pending items | TBD |

Counts describe register entries, not unique approval events or completed execution. Related strategic and engineering entries may describe the same commercial policy.

## 16. Sources, limitations and ratification

- [Executive VC Brief](001__executive-vc-brief.md): December 12 leadership-approved strategic narrative and evidence boundaries.
- [Marketing Charter](003__marketing-charter.md) through [Customer Voice and Objections](011__customer-voice-and-objections.md): current media kit operating proposals and dependencies.
- [ADR-0009](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/decisions/ADR-0009-two-tier-reports.md), retrieved blob fe6d6983e3f85c5a03cc9c74d1e5ca6276bc3b03.
- [ADR-0010](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/decisions/ADR-0010-accounts-and-delivery.md), retrieved blob e4de999204ada1134f3c10cdefe4c124a5ad7c98.
- [Build plan](https://github.com/elwoodberry3/loopleadsv2/blob/main/docs/build-plan.md), retrieved blob d9091b55fbe7151b6e728823fea2d490c6ec1614.

This revision records previously approved strategic and engineering decisions, not new approvals. The pending backlog, cross-reference IDs, priorities, functional ownership, lifecycle and cadence are proposed governance design. No independent production audit, contract review, financial diligence or customer verification was performed. Ratify the governance standard and assign owners before operational adoption.

## Revision history

| Version | Date | Change |
|---|---|---|
| 2.0 | 2026-12-12 | Replaced repository placeholder with post-pivot executive decision register, engineering decision index, supersession history and pending approval backlog |
