# Platform Expansion Roadmap — PR-221 to PR-245

This is a **supplementary backlog** for capabilities that are broader than the existing PR-001…PR-220 Web3/repo-integration programme. It does not replace or reorder the original PR sequence.

The current execution pointer remains `PR-003 — MOUNT-CANONICAL-STRATEGY-KERNEL` until the active workflow advances it. The PR-221+ work should be sequenced after dependency review, not run ahead of foundational safety and integration work.

| PR | Name | Goal | Core files / deliverables | Gate |
|---|---|---|---|---|
| 221 | `UNIFIED-PLATFORM-MEMORY-AND-FUNCTION-REGISTRY` | Establish the portable memory index and broad function catalog | `PLATFORM_MEMORY_INDEX.md`, `docs/PLATFORM_MEMORY_HANDOFF.md`, `docs/PLATFORM_FUNCTION_CATALOG.md`, this roadmap | Documentation only; this supplemental planning PR |
| 222 | `REPO-INTEL-FUNCTION-EXTRACTION-AND-DEDUP` | Build symbol/API/test/dependency extraction across all source repos | repo scanner, AST adapters, function registry schema, duplicate resolver | No import until source provenance and tests are known |
| 223 | `INFERENCE-FACTORY-BENCHMARK-HARNESS` | Benchmark sustained throughput and useful work per cost | load generator, benchmark manifests, GPU metrics, quality checks | 30M tokens/hour is a target, not a pass by assumption |
| 224 | `MODEL-ROUTER-AND-LOCAL-RUNTIME-ADAPTERS` | Route tasks across local and approved remote model endpoints | model registry, OpenAI-compatible adapter, runtime health, fallback rules | Licence, provider and data-residency review |
| 225 | `PERMISSIONED-AGENT-TOOL-RUNTIME` | Run specialist agents through typed tool contracts | agent registry, task DAG, leases, budgets, capability gateway | Least privilege and sandbox first |
| 226 | `POLICY-GATEWAY-AND-HUMAN-APPROVALS` | Gate consequential actions with policy and review | risk classifier, approvals, audit, kill switch, rollback | No high-impact autonomous side effects |
| 227 | `WORKFLOW-ORCHESTRATOR-AND-IDEMPOTENCY` | Build durable event/schedule workflow execution | DAG engine, queue, retries, checkpoints, compensation | Duplicate prevention and replay tests |
| 228 | `VOICE-FIRST-COMMAND-INTERFACE` | Support hands-free task creation and controlled execution | streaming ASR, intent schema, command preview, confirm/cancel, TTS | Push-to-talk / opt-in and explicit confirmation |
| 229 | `SCREEN-OBSERVATION-AND-DESKTOP-AUTOMATION` | Inspect approved UI state and automate bounded GUI tasks | accessibility adapter, screen capture, redaction, UI action broker | Sensitive-region redaction and human takeover |
| 230 | `VIDEO-TO-VERIFIED-COMMAND-PACKS` | Convert user-provided demos into candidate command templates | step extractor, app/control mapping, simulator, signed command packs | No blind coordinate replay or arbitrary shell extraction |
| 231 | `BROWSER-AUTOMATION-AND-RESEARCH-TOOLS` | Provide safe browser navigation and data extraction | domain allowlist, browser sessions, source capture, download scanner | Respect access, terms, privacy and rate limits |
| 232 | `OBSERVABILITY-PRIVACY-AND-RUN-LEDGER` | Track every run, cost, data source, model and side effect | trace IDs, metrics, privacy ledger, incident/retention policies | Redaction and audit completeness |
| 233 | `NONINVASIVE-BCI-FEASIBILITY-STUDY` | Evaluate EEG/EMG/gaze for opt-in low-bandwidth commands | device comparison, calibration demo, accuracy/latency test plan | Research only; no thought-reading claims |
| 234 | `SOLANA-RPC-DATA-PLANE-UNIFICATION` | Standardize RPC/WebSocket ingestion and provider routing | canonical source adapter, freshness, retry/cooldown and coverage | Historical provenance and free-first cost checks |
| 235 | `WEB3-STRATEGY-AND-EVIDENCE-CONTRACT-PARITY` | Map existing Web3 modules to stable function IDs | adapter map, schemas, provenance and parity tests | Preserve current strategy and hard blockers |
| 236 | `WEB3-PAPER-RUNTIME-AND-REPLAY-ACCEPTANCE` | Prove paper-only end-to-end pipeline and reports | e2e fixtures, replay parity, Telegram alert tests | No live signing; historical truth layer must pass |
| 237 | `EU-PHARMACY-COUNTRY-LEGAL-MATRIX` | Build a country-by-country online medicine rules matrix | country registry, OTC/Rx rules, legal sources and last-checked dates | Local counsel / competent-authority verification |
| 238 | `VERIFIED-PHARMACY-PARTNER-ADAPTERS` | Integrate only authorised pharmacies as seller/dispensing partner | partner onboarding, licence checks, EU logo register verification | Pharmacy owns dispensing and prescription review |
| 239 | `NONCLINICAL-HEALTH-COMMERCE-MVP` | Build country-gated product discovery and order handoff | partner catalogue, lawful order request, fulfilment status | No diagnosis, prescription or medicine release by AI |
| 240 | `HEALTH-DATA-GDPR-AND-SECURITY-BOUNDARY` | Implement lawful, minimised processing of health data | data map, DPIA assessment, access controls, retention and audit | GDPR Article 9 / national legal review |
| 241 | `FUNCTIONAL-BEVERAGE-RD-PROTOTYPE` | Test caffeine/hydration and live-culture concepts | formula versions, supplier specs, safety/sensory protocol | Separate beverage from medicinal product line |
| 242 | `BEVERAGE-PACKAGING-AND-MIGRATION-VALIDATION` | Compare final packaging under intended product conditions | package supplier files, migration lab tests, shelf-life | No blanket PET-vs-carton health claim |
| 243 | `EU-FOOD-CLAIMS-AND-LABEL-VALIDATOR` | Check nutrition and health claims before publication | EU claims-register lookup, label copy rules, caffeine warning | Claims legal review and documented substantiation |
| 244 | `FOOD-SUPPLY-CHAIN-TRACEABILITY-AND-RECALL` | Track ingredient, batch and shipment through sale | supplier lots, batch genealogy, withdrawal/recall workflow | General Food Law traceability and safety controls |
| 245 | `PERMISSIONED-COMMERCE-CRM-AND-MARKETING` | Grow the marketplace and beverage line using measured, lawful content | consent-aware CRM, attribution, A/B tests, support | No Rx advertising to general public; no false claims |

## PR-221 — detailed contract

### Files
- `PLATFORM_MEMORY_INDEX.md`
- `docs/PLATFORM_MEMORY_HANDOFF.md`
- `docs/PLATFORM_FUNCTION_CATALOG.md`
- `docs/PLATFORM_ROADMAP_EXTENSION_221_245.md`
- `docs/HEALTH_COMMERCE_AND_BEVERAGE_CONCEPTS.md`

### Goal
Create a portable, repo-owned record of user goals, repository responsibilities, existing functions, proposed app capabilities, legal/safety gates and future PRs.

### Exact changes
1. Keep the existing 220-PR roadmap intact.
2. Keep the active PR-003 next-step pointer intact.
3. Define status labels so planned capabilities are not mistaken for implemented features.
4. Include source-repo mapping and a deduplication workflow.
5. Split Web3, health commerce and food/beverage into isolated domains.
6. Include official source links and jurisdiction-specific legal gates.

### Definition of done
- [ ] A new account/chat can locate all files from the root memory index.
- [ ] Existing original function inventory and PR plan are referenced, not overwritten.
- [ ] Every new function is clearly labelled as a proposed capability.
- [ ] 30M tokens/hour is identified as a target requiring measured proof.
- [ ] Pharmacy, health-data, food-claims, packaging and BCI safety limits are recorded.
- [ ] The current PR-003 execution pointer has not been changed.

### Tests / checks
- Markdown links and headings review.
- Search for contradictions with `CURRENT_NEXT_STEP.md`, `PR_MASTER_001_220.md` and the existing function list.
- Confirm all external claims link to primary legal/regulatory or technical sources.
- No code or smoke artifacts are introduced by this planning PR.

## Suggested execution rule

Do not attempt PR-222 to PR-245 as one large autonomous coding task. Execute one bounded PR at a time, inspect the output, run tests and update the function registry before continuing.
