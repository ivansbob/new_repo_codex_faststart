# Funding OS — expansion spec for the future inference platform

**Version:** 0.2  
**Research date:** 9 December 2026  
**Status:** Product architecture proposal; programme rules must be revalidated before every application.

## 1. Product thesis

Add a **Funding OS** to the AI inference, agent orchestration, context collaboration, payments and desktop-automation platform. Its purpose is to help founders and developer teams identify, qualify for, prepare, submit and administer legitimate funding applications, while helping the platform grow through better project outcomes, inference usage and a stronger developer ecosystem.

The platform must not promise awards, disguise financial activity, bypass mandatory KYC, or submit declarations without the applicant's approval. It should reduce search, evidence-collection, application preparation, form-filling, compliance and reporting work.

Core flywheel:

1. A developer connects GitHub and supplies company/project evidence.
2. The system builds a verified, permissioned project profile and finds funding routes.
3. The user receives compute access, cloud credits, grants, R&D support or later-stage finance.
4. The project uses compute, inference, collaboration and automation to ship faster.
5. Public and user-authorised evidence of releases, deployment, users, security and outcomes improves future eligibility matching.
6. More successful projects attract more developers, programme partners, suppliers and institutional funders.
7. Usage revenue and enterprise subscriptions fund platform development; funding awarded to users is not treated as platform revenue unless the platform is itself the lawful beneficiary.

## 2. Funding tiers

### Tier 0 — immediate infrastructure unlocks

Treat eligible compute and cloud credits as a separate pre-funding rail. They are often faster and more useful to an inference company than a small cash grant, but must be reported as **in-kind compute/credits**, never as cash raised.

### Tier 1 — low-friction / no mandatory live interview

Target programmes with an online application and no published mandatory live pitch/interview. They may still conduct eligibility checks, technical review, written clarification or milestone monitoring.

Routes:
- Compute allocations and cloud credits.
- Small, written-review R&D grants and open-source grants.
- Startup support paid against eligible wages or project costs where the programme's rules allow.
- Developer bounties, open-source sponsorship and paid proof-of-work tasks (earned revenue, not grants).

The application engine must inspect each programme's terms. It must not infer "no interview" merely because the public page does not mention one; label that status as **not specified / confirm with funder**.

### Tier 2 — expert, committee or interview route

For larger R&D grants, national innovation programmes, EIC-type programmes, accelerators, venture debt and institutional capital. AI assembles the dossier, budget, work packages, evidence and presentation; the founder attends any required presentation/interview and confirms all statements.

Two separate Tier 2 subroutes must be supported:
- **Online expert review:** written technical and financial application without a mandatory live interview, but with deeper evidence and higher diligence.
- **Interview/committee:** online application followed by presentation, expert interview, investment committee or grant jury.

Tier classification is based on the actual funder's published process, not the perceived size of the award.

## 3. Current candidate programmes to seed the registry

All amounts are programme maxima, not guaranteed awards. Re-check the live call, applicant geography, remaining budget, eligibility, AI-writing policy and dates before showing an application button.

| Route | Current public offer / deadline | Classification | Fit and caveats |
|---|---|---|---|
| EuroHPC AI Factories — Playground | Up to 5,000 GPU-hours; access target within 2 working days; continuously open | Tier 0 / low-friction | Industrial Innovation access is free of charge for eligible AI SMEs/startups for innovation. FIFO/eligibility and technical screening apply; not cash. |
| EuroHPC AI Factories — Fast Lane | 10,000–50,000 GPU-hours; decision target 4 working days | Tier 0 / low-friction | For SMEs/startups with medium-sized AI workloads. Technical/eligibility checks apply; not a cash grant. |
| EuroHPC AI Factories — Large Scale | More than 50,000 GPU-hours; decision target within 10 working days after cut-off | Tier 2 / peer review | Requires high-impact technical justification and peer review; not a cash grant. |
| Google for Startups Cloud | Up to $350,000 cloud credits over 2 years for qualifying pre-seed–Series A startups | Tier 1 | Vendor-restricted credits; criteria include stage, age and new-customer requirements. |
| AWS Activate Founders | Up to $5,000 for self-funded/bootstrapped startups | Tier 1 | Direct application; AWS states a 5–10 business-day response. Higher Portfolio credits up to $200,000 require an Activate Provider ID; additional AI credits may be invitation-only. |
| Microsoft for Startups | Up to $150,000 Azure credits over time; higher partner-backed benefits may apply | Tier 1 | Online application; Microsoft says decisions are typically sent within 3 business days. Credits are subject to product eligibility and verified progress. |
| Latvia LIAA Startup Support | Up to 45% of eligible high-qualified employee costs; programme cap up to €300,000 under de minimis | Tier 1 candidate — confirm route | Latvian-registered high-growth SME/startup; requires qualifying VC investment or an innovative product usable for first-customer testing, plus sector and other eligibility conditions. Online application and published review within one month; public steps do not list a live interview, but confirm with LIAA. It is not unrestricted cash. |
| NLnet Restack / Open Internet Stack | First grants €5,000–€50,000; programme budget €7m to 2030; current call deadline 3 Jan 2027, 12:00 CET | Written-review route; manual application policy | Must deliver fully free/open-source funded software/hardware and open-access research; strong European dimension (normally at least 60% of funding to Horizon Europe-eligible team members). First grant max €50k; follow-ons may scale, lifetime limit €500k. Review takes about 3–5 months from deadline and milestone payments are not paid upfront. **NLnet GenAI Policy v2.0 (20 Oct 2026) prohibits GenAI proposal writing and interactive evaluation answers; LLM/diffusion use in funded development is restricted to read-only usage. Do not use the platform's generative drafting for this programme.** |
| Latvia LIAA Innovation Voucher | Introductory voucher up to €10,000 at 100%; classic up to €25,000 at 85%; design up to €5,000 at 85%; qualified hires up to €25,000 at 45% | Tier 2 / mandatory presentation | Latvia-registered SME, eligible RIS3 activity, de minimis and tax-debt/insolvency checks. Vouchers support eligible R&D/testing/design/IP/certification via eligible service providers; not general-purpose cash. A presentation to the evaluation commission is mandatory; the applicant is invited to present within 3 working days. |
| LIAA science-intensive startup support | Up to €150,000 per application at 50% | Tier 2 / specialist | Only where the company is commercialising a product/technology developed by a registered research institution and meets the programme's age/IP conditions. Requires a genuine research-institution transfer or rights chain. |
| EIC Accelerator | Grant/equity route for high-risk, high-impact deep tech | Tier 2 / interview | Full proposals include technical/business evidence and pitch material; the process includes remote expert and EIC Jury interviews. Not an early no-interview route. |

**Registry rule:** programme values and deadlines above are seed data from the research snapshot, not permanent promises. Each record must have a last-verified timestamp and the official call document. The application UI must suppress expired or unverified awards.

## 4. Funding OS modules

### A. Funding Intelligence Graph

Maintain a live registry of funding programmes, compute schemes, credits, grants, bounties, accelerators, R&D vouchers, venture debt and asset-backed finance.

Required fields:
- Programme and administering body; authoritative URL; source date and last-checked date.
- Country/region, legal form, applicant type, sector, stage, TRL and team requirements.
- Amount range, support intensity, matching/co-financing, eligible cost categories and payment timing.
- Cash vs in-kind compute vs vendor credits vs loan vs equity; currency and valuation basis.
- Deadline/cut-off, rolling/open/closed status, application rounds.
- Interview/presentation requirements: yes / no / not specified.
- Review type: administrative, written technical, peer review, live presentation, investment committee.
- Required documents, signatures, QES, financial statements, ownership chart, de minimis, tax clearance, audit and reporting.
- IP and open-source obligations; AI-writing and AI-development policy.
- Stacking/cumulation rules, state-aid ceiling, double-funding restrictions.
- Reimbursement/pre-financing/milestones, clawback and audit requirements.

Use a confidence label and never use a secondary directory as the sole authority where official call documents are available.

### B. GitHub Evidence Passport

A user-authorised GitHub App with least-privilege read-only access by default. Pull from repositories the user selects:
- README, docs, issue/PR history, releases, tags and changelogs.
- CI status, test coverage, security findings, SBOM/dependency data, license and contribution files.
- Commit cadence, deployment artefacts, package releases, demo links and user/community signals.
- Repo fork graph and publicly observable activity.

Convert evidence into a standard project passport:
- Problem, solution, novelty, technical architecture and defensibility.
- Product maturity, TRL/MVP, test/deployment status and roadmap.
- Team roles and verified qualifications (user-supplied documents, not guessed from GitHub).
- Customers/users, usage, pilots, contracts and revenue (only from evidence the user authorises).
- Security/privacy posture, open-source policy, IP ownership and third-party dependencies.
- Budget, work packages, milestones, KPIs, risks and market/export case.

Never infer founder identity, legal ownership, employment or financial performance from public code alone. Treat all AI-derived assessments as suggestions requiring human verification.

### C. Eligibility and route engine

For each candidate, compute:
1. Hard eligibility: legal entity, location, company size, sector, stage, ownership, dates, state-aid position, tax/insolvency/sanctions declarations.
2. Technical fit: domain, TRL, novelty, research component, open-source/IP conditions.
3. Financial fit: matching funds, eligible costs, cash runway, pre-financing, payment timing.
4. Process fit: no interview, written clarifications, presentation, or interview.
5. Application effort and likely time to usable value.

Return **eligible / potentially eligible / ineligible / missing evidence**, with reasons. Do not invent a probability of success. Once enough outcome data exists, calibrate award likelihood by programme and cohort and show uncertainty intervals.

Prioritise routes by **expected usable value**, not headline award:
- Expected cash actually disbursed.
- Expected in-kind compute actually consumed.
- Time to decision and time to usable resources.
- Applicant effort and match-funding requirement.
- Reimbursement delay and working-capital burden.
- Compliance, audit and clawback risk.
- Restrictions on vendor, geography, IP, open source and procurement.

### D. Application Workbench

- Generate programme-specific checklists and evidence maps.
- Reuse verified company/project facts rather than retyping them.
- Fill forms and prepare budgets/work plans only where the funder's AI policy permits.
- Generate draft attachments, slide decks and interview practice for programmes that allow AI assistance.
- Block or switch to a non-generative/manual mode where AI writing is prohibited (e.g. NLnet Restack as of policy v2.0).
- Require founder approval for every material claim, budget, declaration, representation, e-signature and final submission.
- Never fabricate milestones, customers, collaborators, ownership, matching funds or impact.

### E. Award Execution and Fund Compliance

After award:
- Convert award conditions into project tasks and calendar milestones.
- Track actual eligible expenditure, payroll hours, invoices, procurement, deliverables and evidence.
- Track pre-financing, reimbursement timing, retention and cash-flow gaps.
- Check that the same cost is not claimed twice across programmes.
- Generate technical/progress/final reports from real project evidence.
- Keep separate ledgers for cash grants, vendor credits, compute allocations, loans, equity and platform revenue.
- Provide exportable audit packs for funders and accountants.

### F. Fork Radar and Competitive Learning Loop

Monitor only public repository metadata or repositories explicitly authorised by the owner. GitHub's REST API provides a List forks endpoint; public resources can be read without authentication, while private access requires the relevant permission.

Track:
- Fork creation and changes in forks/stars/watchers.
- Ahead/behind commit counts where available, new releases, active branches and PRs.
- Feature divergence, integrations, documentation, package downloads and issue themes.
- Public grant awards, public accelerator announcements, public compute awards and public customer evidence.

Classify each fork as: community adoption, experiment, upstream contributor, downstream integration, competing product, abandoned fork or unknown. Do not assume a fork is a competitor or infer that funding caused its success.

Feed the signal into:
1. Feature gap analysis.
2. Product roadmap ranking by user value, adoption, security and cost.
3. Benchmark/evaluation suite creation.
4. Agent-generated issue/PR proposals.
5. Human review, tests, security checks and staged release.

Observe public activity only. Respect repository licences, GitHub terms/rate limits, private repository permissions and user consent.

### G. Inference and Automation Marketplace

- Route workloads across local models, user-owned API keys, cloud credits, EuroHPC allocations and paid inference providers.
- Record each workload's actual cost, latency, context size, data sensitivity, grant eligibility and provider restrictions.
- Allow local/private inference for sensitive grant/company evidence where feasible.
- Use PC automation only after explicit user approval for account logins, forms, uploads and submissions. Keep a human confirmation step before legally binding actions.
- Let users buy platform inference/context collaboration/desktop automation normally. Include these expenses in a grant budget only when that programme explicitly allows the category and vendor procurement/related-party rules permit it.

## 5. Commercial model and user flywheel

Free entry tier: public funding search, basic project passport, limited eligibility checks, open-source tools and user-run applications.

Paid tiers:
- Funding Copilot: deeper evidence analysis, application workbench, programme monitoring and reporting.
- Inference/Agent Workspace: context collaboration, model routing, coding agents and approved desktop automation.
- Team/Enterprise: private repositories, multi-project portfolio, governance, reporting, compliance exports and funder/accelerator dashboards.
- API/white-label: incubators, universities, agencies, venture studios, accelerators, foundations and public innovation programmes.

Prefer subscriptions, inference consumption, seat licences, enterprise integrations and transparent fixed-fee implementation. Avoid success fees or securities placement commissions until specialist counsel confirms licensing and programme eligibility. Do not require a user to purchase platform services to receive a funding match or application recommendation.

If a grant can lawfully pay for cloud/software/AI services, provide an itemised quote and invoice. Never route grant proceeds through a circular transaction or imply that a grant is guaranteed because the applicant uses the platform.

## 6. Open-core strategy

Separate the stack into:

**Open commons (potential grant-funded work):** portable project-evidence schemas; provider-neutral inference routing interfaces; local-first context export/import; secure agent permission and audit formats; interoperability standards; reproducible evaluation harnesses; security/permissioned desktop automation primitives.

**Commercial hosted layer:** managed inference, enterprise context collaboration, private connectors, fleet automation, hosted funding registry, application operations and portfolio dashboards.

For an NLnet/Restack application, only propose a work package whose funded deliverables are genuinely free/open source, useful beyond one proprietary product, and not dependent on closed components. NLnet's v2.0 GenAI policy prohibits GenAI proposal writing and limits GenAI use in funded development to read-only use; the platform must enforce that programme-specific rule rather than bypass it.

## 7. Capital stack evolution

Do not begin with a multi-jurisdiction fund, tokenized security or lending pool.

1. **Pre-fund:** free compute allocations, vendor credits, public grants, paid bounties, innovation vouchers and startup payroll support.
2. **Revenue proof:** recurring SaaS/inference revenue, signed contracts, usage history and customer concentration limits.
3. **Non-dilutive finance:** receivables finance, revenue-based financing, venture debt or equipment leases only where cash flow and repayment capacity exist.
4. **Infrastructure SPVs:** only when there are owned/leased GPUs, enforceable offtake contracts, insurance/maintenance, independent valuation and a credible residual-value market.
5. **Institutional funds/notes:** only after audited track record, independent administration, legal opinions, custody, governance and a qualified manager/partner.

Flash loans are atomic execution primitives, not long-term project funding. Tokenization does not remove securities, fund, AML/KYC or investor-eligibility obligations.

## 8. Growth targets and measurement

Do not set 30,000% annual funding growth as a forecast. A 30,000% increase means approximately 301 times the starting value; this can happen only from a tiny denominator and is not a credible steady-state target without extraordinary capital supply and award conversion.

Track separately:
- Programmes discovered (not money raised).
- Eligible applications prepared and submitted.
- Awards approved.
- Cash grants contracted and actually disbursed.
- Compute hours awarded and actually consumed.
- Vendor credits granted and actually consumed.
- Debt committed and drawn; repayments and defaults.
- Equity committed and received.
- Platform inference revenue and gross margin.
- User retention, successful releases, time-to-apply and application success by programme.

Never add programme AUM, cloud-credit face value, grants, debt facilities and projected investment needs into a single "capital raised" number. Report both gross commitments and cash actually deployed to technology.

A sensible first objective is to prove repeatable access to compute and small grants for a cohort of users; then improve award conversion and build a network of funding partners. Large-scale finance should follow demonstrated demand and repayment economics.

## 9. Initial build sequence

**MVP 0 — funding discovery (first):** searchable registry, geography/sector filters, source/date validation, deadline alerts and manual eligibility checklists.

**MVP 1 — evidence passport:** read-only GitHub connector, project profile, evidence exports, company facts and secure document vault.

**MVP 2 — Tier 1 routes:** EuroHPC/AI Factory application pack, cloud-credit applications, written-review/no-live-interview programme matcher and human-approved form filling.

**MVP 3 — Tier 2 workbench:** LIAA/EIC/accelerator dossier builder, interview prep, budget and milestone planner.

**MVP 4 — post-award operations:** expense ledger, deliverable evidence, reporting and fund-compliance assistant.

**MVP 5 — Fork Radar:** public fork/feature signals, competitor evolution graph and roadmap suggestions.

**MVP 6 — capital markets layer:** revenue financing and asset-backed compute facilities only after audited platform and customer cash flows exist.

## 10. Key safeguards

- Explicit consent, least-privilege OAuth/GitHub permissions and easy revocation.
- Encrypt stored documents; segregate customer workspaces; configurable data retention.
- Do not train shared models on private user repositories or grant documents without separate opt-in.
- Keep evidence provenance: source URL/file, timestamp, repository commit or user attestation.
- Detect stale calls, closed deadlines and conflicting programme terms.
- Double-funding, related-party and state-aid checks before submission.
- Human approval for factual assertions, legal declarations, e-signatures and any transfer of funds.
- No hidden beneficial owners, sham entities, fabricated impact, fake invoices, circular funding or KYC evasion.

## 11. Primary source register

- EuroHPC AI Factories access: https://www.eurohpc-ju.europa.eu/ai-factories/ai-factories-access-modes_en
- EuroHPC Playground: https://www.eurohpc-ju.europa.eu/playground-access-ai-factories_en
- EuroHPC Large Scale: https://www.eurohpc-ju.europa.eu/ai-factories/ai-factories-access-modes/large-scale-access-ai-factories_en
- Google for Startups Cloud: https://cloud.google.com/startup
- AWS Activate: https://aws.amazon.com/startups/credits/
- Microsoft for Startups: https://learn.microsoft.com/en-us/startups/benefits
- LIAA Startup Support: https://liaa.business.gov.lv/atbalsta-iespejas/jaunuznemumu-atbalsts
- LIAA Innovation Vouchers: https://liaa.business.gov.lv/en/support-opportunities/aid-innovation-vouchers
- NLnet Restack: https://nlnet.nl/restack/
- NLnet Restack Guide: https://nlnet.nl/restack/guideforapplicants/
- NLnet Restack Eligibility: https://nlnet.nl/restack/eligibility/
- NLnet GenAI policy v2.0: https://nlnet.nl/foundation/policies/generativeAI/2.0/
- EIC Accelerator: https://eic.ec.europa.eu/eic-funding-opportunities/eic-accelerator_en
- GitHub REST API — list forks: https://docs.github.com/en/rest/repos/forks

---

**Implementation decision:** make Funding OS a first-class product pillar of the inference platform. Prioritise free compute access, verified cloud credits and small written-review funding first; only then add interview-based grants and institutional capital. Keep the platform itself as the software/inference provider, not an unlicensed fund manager or unregulated lender.
