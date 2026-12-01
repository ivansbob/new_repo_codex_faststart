# Platform Memory and Project Handoff

**Snapshot date:** 2026-12-01  
**Status:** planning / repository inventory; not a production-readiness declaration.

## 1. North-star objective

Build one auditable, permissioned AI control plane that can allocate inference and coordinate specialist agents across:
1. repository intelligence, software engineering, tests, PRs and releases;
2. voice- and screen-driven computer workflows;
3. Solana/Web3 research, signal processing, simulation, paper trading and operator alerts;
4. lawful EU health-service discovery / pharmacy-partner commerce;
5. a separate functional-beverage research and commerce line.

These are separate bounded domains on one shared infrastructure. They must not be collapsed into one all-powerful agent or one database with unrestricted access.

## 2. Source-of-truth repositories

### Master orchestration / handoff repository
`ivansbob/new_repo_codex_faststart`
- Default branch observed: `main`.
- Contains security-first CI gates, the initial handoff process, a 220-PR master roadmap, a 100-PR index in the deep pack, a canonical function list, a main-repo module inventory, strategy contracts, a repository skeleton and ZipWiz control-plane context.
- The deep pack describes the original sequence PR-001 to PR-028, then later work through PR-220.
- The latest `CURRENT_NEXT_STEP.md` inspected for this snapshot names **PR-003 — MOUNT-CANONICAL-STRATEGY-KERNEL** as the next Codex action. Preserve that pointer until the user / repo workflow explicitly advances it.

### Solana/Web3 engine
`ivansbob/2solana-coin-signal-engine`
- Default branch observed: `main`.
- README documents deterministic scoring, regime selection, entry/exit, evidence-weighted sizing, replay, runtime signal consumption, post-run analysis, continuation, linkage and wallet-family intelligence.
- Replay is evidence-first: missing observations stay missing; partial/unresolved rows remain labelled; synthetic fallback is not the truth layer.
- Existing repo functions and schemas must be inspected before importing any similarly named functions into the faststart repo.

### Other discoverable repositories
- `ivansbob/solana_exit`
- `ivansbob/flah001bot`

Their contents were not audited in this pass. Treat their functions as unknown until scanned and mapped.

### Conversation handoff limitation
A ChatGPT share URL was supplied for an earlier conversation, but its content could not be retrieved by the available browser. This snapshot therefore combines the current conversation, available project memory, and inspected GitHub repository content. It is intentionally marked as incomplete and must be extended when the user supplies additional repo exports, functions or conversation transcripts.

## 3. Existing project principles and reported strategy contract

The following are carried forward from project memory and must be validated against current source/config before implementation:

- Free-first data plane. Solana RPC/WebSockets are intended as the primary source of truth; DexScreener is enrichment/fallback, not the earliest-launch truth source.
- Alchemy Free was the latest reported RPC/data-plane choice; validate current limits and endpoint health before deployment.
- Telegram is an alert surface; Phantom is for manual wallet interaction. The initial system is paper/manual, not live autonomous trading.
- Do not silently substitute paid providers where a free path exists. Persist provider, timestamp, coverage and error status.
- Historical evidence must remain honest. Missing prices, rate-limited resolvers, missing candles and partial history are labelled as such; never fabricate successful history or set synthetic fallback to false when it was used.
- Wallet, bundle, cluster and creator/funder evidence must carry provenance and confidence. Heuristic evidence must not be promoted to confirmed identity.
- SCALP and TREND are distinct modes; TREND requires stronger multi-factor confirmation. Hard blockers remain hard blockers.
- Runtime, replay and paper layers should share contracts and deterministic decision logic.
- Offline feature importance and analyzer recommendations are for research / diagnostics, not unreviewed online strategy changes.
- Avoid duplicate work: inspect module inventory, call graph, schemas and tests before creating a new implementation.

Reported SCALP baseline (revalidate):
- token age < 480 seconds;
- score >= 82;
- volume velocity >= 4;
- buy pressure >= 0.75;
- rug risk < 0.30;
- X score >= 50, with degraded X reducing size rather than faking confidence.

Reported TREND baseline (revalidate):
- score >= 86;
- at least 2 smart-wallet hits;
- rug risk < 0.20;
- X score >= 65;
- positive delta;
- creator/cluster/shared-funder/sell/retry/weak-continuation blockers remain active.

Reported exit defaults (revalidate):
- SCALP: stop near -10%; monitor velocity, buy pressure and liquidity deterioration.
- TREND: stop near -18%; staged profit handling; global kill switch can force full exit.
- These are strategy parameters, not investment advice or guaranteed outcomes.

Provider caveats carried forward:
- Birdeye previously returned a compute-unit usage limit error.
- GeckoTerminal history had intermittent resolver 429, OHLCV 404 and 502 errors, with some probes returning zero usable historical rows.
- Dune query access previously returned 402; a user-built seed CSV existed.
Re-test providers before relying on them. Keep `historical_partial`, provider-aware cooldowns and negative-cache behavior explicit.

## 4. Inference-factory target

A target of **30,000,000 tokens/hour** was discussed as an ambitious throughput objective. Arithmetic only:
- 30,000,000 / 3,600 = **8,333.33 aggregate tokens/second**.

This is not a measured result, a hardware guarantee or a promise of useful agent work. The benchmark must separately report:
- input/prefill tokens per second;
- output/decode tokens per second;
- aggregate tokens per second and per hour;
- prompt and output token distributions;
- TTFT, inter-token latency and p50/p95/p99 end-to-end latency;
- model, quantization, context length, batch size, concurrency and scheduler policy;
- GPU utilization, memory, power, thermal throttling and failures;
- useful completed tasks per hour, task success rate, retry rate and cost per successful task.

If the intended "30M" metric is generated output tokens only, define that explicitly. A high token rate without task success, reproducibility and cost accounting is not the goal.

AMD MI300X was discussed as a candidate platform. The exact deployed GPU, available credits, runtime, model licences and actual benchmark results must be re-verified. Prefer openAI-compatible local endpoints and free/low-cost options where practical; do not make the platform dependent on a paid ChatGPT API without a separate cost decision.

## 5. Agent and computer-automation vision

Desired user experience:
- speak a command or use another explicitly enabled input;
- agent sees only the approved application/screen state;
- agent proposes a plan and executes allowlisted actions;
- progress, results, errors and evidence are visible;
- user can pause, cancel, take over or roll back.

Required design:
- local command broker with a typed command schema, capabilities, application scope and permission level;
- isolated execution workspace and per-task budgets;
- screen/accessibility observation with sensitive-region redaction;
- explicit allowlist for shell programs and arguments;
- confirmation for destructive, financial, sensitive-data or externally consequential actions;
- idempotent commands, checkpoints, action logs, retries and rollback;
- human takeover and emergency stop;
- video-to-command workflow: extract candidate steps, map to real UI controls, test in a disposable environment, require user approval, version and sign the command pack. Never blindly replay video coordinates or execute arbitrary shell text extracted from a video.

Voice should be the first practical hands-free input. Non-invasive BCI is a separate research track. Current scalp EEG has low signal-to-noise, artifacts, session/user variability and limited reliable command bandwidth; the realistic initial use is a small opt-in command vocabulary (e.g. select / confirm / cancel), not unrestricted silent thought transcription. See the cited technical reviews in the function catalog and retain voice / switch / keyboard fallback.

## 6. Web3 boundaries

The Web3 service should remain a separate capability domain:
- data ingestion and normalisation;
- Solana RPC/WebSocket events and transaction parsing;
- token / pool discovery and enrichment;
- wallet allowlists, scoring, clustering and linkage;
- rug, authority, liquidity, concentration, bundle and creator/funder risk;
- strategy scoring and entry selection;
- paper execution, fill/friction models, position book, exits and kill switch;
- historical replay, feature matrix, analyzer and acceptance gate;
- Telegram alerts and manual action handoff.

No private keys in the agent memory, repo, logs, prompts or CI. No default live execution. A future transaction signer must be a separate service with a separate security review, spending limits, allowlisted contracts, simulation, replay protection, approvals and kill switch.

Potential later integrations mentioned in project discussions include Helius, Jupiter, Pyth, Drift and Jito. Treat each as an adapter requiring live API/SDK verification, plan/fee review, and simulation. Do not imply those are all currently enabled.

## 7. EU health commerce boundaries

The requested concept is a lawful online service for finding and ordering medicines through authorised partners. Do not implement informal medicine dropshipping or use AI to diagnose, prescribe, dispense or bypass pharmacy checks.

Minimum architecture assumption:
- the licensed pharmacy is the seller/dispensing party and remains responsible for product release, prescription verification, pharmacist counselling and lawful fulfilment;
- the platform verifies the pharmacy against the relevant national register and the real clickable EU common logo;
- country-specific catalogues distinguish OTC and Rx rules, shipment destination, prescription acceptance and permitted online sale;
- no Rx listing, checkout or public advertising is enabled in a country until local legal/pharmacy review clears it;
- platform role and liability are mapped for each country before launch;
- health data are segregated, minimised, access-controlled and processed under an appropriate GDPR Article 9 condition and other legal requirements;
- medication/order events are auditable; recalls and counterfeit alerts can stop fulfilment and notify affected users.

EU-level public guidance states that national rules differ and that there is no single EU-wide rule permitting online purchase of prescription medicines everywhere. A registered online seller should display the national-version common logo, which must link to the national authority's register. Prescription-medicine advertising to the general public is prohibited under Article 88 of Directive 2001/83/EC; national law may add restrictions. See official sources in `HEALTH_COMMERCE_AND_BEVERAGE_CONCEPTS.md`.

## 8. Functional beverage boundaries

The drink is a separate food product, not a medicine:
- test a zero/low-calorie caffeine/hydration concept and a live-culture/prebiotic concept as potentially separate SKUs;
- "fasting-friendly", "gut healthy", "probiotic", "detox", "metabolism boosting" and disease claims must not be used without exact legal and scientific review;
- live cultures require strain identification, safety assessment, dose/viability targets, shelf-life testing and stability through the actual acidity, carbonation, oxygen, preservatives, storage and distribution;
- health claims on EU food labels and marketing must be authorised and used under their conditions;
- food businesses need safety controls, batch traceability and recall capability;
- package choice must be validated on the finished beverage. Do not claim carton is categorically safer than PET or use fear-based packaging claims. Request supplier declarations and independent migration tests for the intended pH, temperature and shelf-life.

## 9. Public-person / credential rule

Do not fabricate, imply or market a person's professional or academic credentials, endorsement or participation. Elizabeth Holmes must not be presented as a doctor, medical student, clinician, pharmacy partner or spokesperson. If a product ever uses a public figure's name, photo or biography, require a lawful basis, rights/consent review and accurately sourced factual wording. Build a verified-credentials feature for actual licensed professionals instead.

## 10. Operating workflow for new repository functions

When more functions arrive from the two source repositories:
1. read their repository path, branch and commit;
2. extract symbols, modules, dependencies, API signatures and tests;
3. generate a normalized function record;
4. deduplicate by behavior and data contract, not just function name;
5. mark status and source provenance;
6. identify shared libraries versus domain adapters;
7. create a small PR with one bounded capability;
8. run unit, contract, integration, negative, smoke and security tests;
9. update the function graph, PR index, memory index and next-step file;
10. preserve old artifacts and evidence; never overwrite provenance.

## 11. What is not yet proven

- 30M tokens/hour throughput on any specific GPU;
- that every listed function can be implemented with available hardware or APIs;
- universal end-to-end unattended automation;
- reliable unrestricted thought decoding from non-invasive sensors;
- an EU-wide permission for medicine dropshipping / online Rx sales;
- efficacy, safety, shelf stability or marketing claims for the beverage concept;
- a blanket health superiority of carton over PET;
- production readiness of either repository or of every integration listed in memory.
