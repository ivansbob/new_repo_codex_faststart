# Extended Platform Function Catalog

**Purpose:** stable, deduplicated names for capabilities the platform may expose in its app and agent tool registry.  
**Status:** interface inventory / roadmap, not an implementation inventory.

The original core list remains in `new_repo_codex_deep_pr_master_pack/FUNCTION_MASTER_LIST.md`. The current Solana module inventory remains in `new_repo_codex_deep_pr_master_pack/MAIN_REPO_MODULE_INVENTORY.json`. This file broadens the registry to cover inference, agents, desktop automation, voice, BCI research, Web3, EU health-commerce and food products.

## Registry rules

Every capability must have an ID, version, typed input/output schema, source path, owner, permissions, side effects, data classification, budget, idempotency behaviour, error model, audit event and tests.

Risk levels:
- **R0 read-only:** local calculations, documentation and public-data retrieval.
- **R1 reversible:** draft files, sandbox code, simulated workflows.
- **R2 external low impact:** send a non-sensitive notification or update a user-approved task.
- **R3 consequential:** execute shell/GUI actions, change accounts, move money, send external communication, place an order or deploy.
- **R4 regulated / high impact:** live financial trades, wallet signing, medication/prescription operations, clinical decisions, health-data access, destructive operations, or production control.

R3/R4 require explicit capability grants and confirmation. Some R4 functions remain unavailable to autonomous agents even with confirmation unless a licensed person / authority performs the regulated step.

## A. App shell and operator workspace

- `app.home.get_dashboard` — show queue, agent state, alarms, recent runs and pending approvals.
- `app.search.global` — search projects, functions, PRs, runbooks, products and evidence.
- `app.command_palette.resolve` — turn a user-approved phrase into a registered capability.
- `app.workspace.create` — create an isolated workspace for one project/task.
- `app.workspace.switch` — switch active workspaces without crossing permissions.
- `app.workspace.snapshot` — save current app state and task context.
- `app.workspace.restore` — restore a verified checkpoint.
- `app.notifications.route` — route summaries and alerts to approved channels.
- `app.approvals.inbox` — list pending human approvals and their evidence.
- `app.audit.search` — search all user-visible action records.

## B. Model catalog and inference factory

- `model.catalog.discover` — discover local and remote model endpoints.
- `model.catalog.register` — register a model, licence, hardware profile and endpoint.
- `model.catalog.verify` — verify model hash, provider, licence and runtime compatibility.
- `model.profile.describe` — store context size, modalities, tool support and known limitations.
- `model.license.check` — prevent use outside licence/usage terms.
- `inference.route.select` — route a task by quality, latency, context, privacy and cost.
- `inference.route.fallback` — use an approved fallback when a model is unavailable.
- `inference.queue.enqueue` — submit work to a priority-aware queue.
- `inference.queue.cancel` — cancel queued or cancellable inference work.
- `inference.queue.prioritize` — adjust priority under operator policy.
- `inference.batch.pack` — build compatible batches without mixing privacy domains.
- `inference.prefill.measure` — measure prompt/prefill throughput.
- `inference.decode.measure` — measure generated-token throughput.
- `inference.tokens.account` — separate input, cached and generated tokens.
- `inference.latency.measure` — capture TTFT, token latency and end-to-end latency.
- `inference.memory.profile` — measure VRAM, host memory, KV cache and context pressure.
- `inference.energy.measure` — capture watts, thermal state and energy per task.
- `inference.cost.estimate` — estimate cost per run and successful task.
- `inference.cache.lookup` — retrieve an exact, policy-safe cached result.
- `inference.cache.store` — persist deterministic/reusable results with provenance.
- `inference.benchmark.run` — run reproducible load and quality benchmarks.
- `inference.benchmark.compare` — compare models, quantization, batch and scheduler profiles.
- `inference.capacity.forecast` — estimate sustainable throughput under a stated workload.
- `inference.model.warm` — prepare approved model weights and KV capacity.
- `inference.model.unload` — safely unload an idle model.
- `inference.adapter.openai_compat` — expose an OpenAI-compatible local API adapter.
- `inference.runtime.health` — test vLLM/SGLang/llama.cpp/ROCm runtime health where selected.
- `inference.output.validate` — validate JSON/schema/tool-call output before execution.
- `inference.quality.evaluate` — score correctness, tool success and task completion.
- `inference.budget.enforce` — cap tokens, time, spend and retries per task.

**Throughput note:** 30 million aggregate tokens/hour equals about 8,333 tokens/second. Benchmark input and output tokens separately; do not report the target as achieved until a sustained, reproducible benchmark passes.

## C. Agent lifecycle and multi-agent orchestration

- `agent.registry.list` — list agents and their allowed domains.
- `agent.registry.register` — register an agent with tools, model, owner and scope.
- `agent.task.create` — create a task with objective, deadline and risk class.
- `agent.task.decompose` — split a task into bounded sub-tasks.
- `agent.plan.propose` — produce an inspectable execution plan.
- `agent.plan.validate` — validate dependencies, capabilities and safety gates.
- `agent.dispatch.assign` — assign a sub-task to the best eligible agent.
- `agent.dispatch.parallelize` — run independent tasks in parallel.
- `agent.dispatch.serialize` — enforce ordering for dependent or conflicting changes.
- `agent.lease.acquire` — acquire exclusive ownership of a resource/task.
- `agent.lease.heartbeat` — renew an active task lease.
- `agent.lease.release` — release a completed/abandoned lease.
- `agent.task.checkpoint` — save progress and artifacts for resume.
- `agent.task.resume` — resume from a verified checkpoint.
- `agent.task.cancel` — stop a task and terminate eligible children.
- `agent.task.retry` — retry only transient, idempotent failures.
- `agent.task.merge_results` — combine outputs while preserving source references.
- `agent.peer.review` — ask an independent agent to critique a result.
- `agent.policy.check` — check a proposed tool call against permissions.
- `agent.budget.enforce` — enforce task-specific token, time and spend budgets.
- `agent.memory.retrieve` — retrieve source-linked project memory.
- `agent.memory.write_candidate` — propose a memory update for review.
- `agent.memory.deduplicate` — merge duplicate facts and resolve versions.
- `agent.artifact.package` — bundle results, notes, diffs and tests.
- `agent.run.report` — emit outcome, failures, cost and evidence.

## D. Repository intelligence and software engineering

- `repo.discover` — discover accessible repositories and workspaces.
- `repo.snapshot` — capture branch, commit and dirty-tree state.
- `repo.tree.index` — index files and directories.
- `repo.symbols.extract` — extract functions, classes and exports from source.
- `repo.ast.parse` — parse source into a language-aware syntax tree.
- `repo.import_graph.build` — map module imports and dependencies.
- `repo.call_graph.build` — map callers/callees and entrypoints where static analysis permits.
- `repo.api_contracts.extract` — extract HTTP, RPC, CLI and schema contracts.
- `repo.tests.map` — map tests to functions, modules and behaviours.
- `repo.config.inventory` — inventory config, environment variables and feature flags without exposing secrets.
- `repo.dependencies.inventory` — inventory packages, versions and licences.
- `repo.secrets.scan` — detect secret material and fail closed.
- `repo.docs.index` — index README, docs, runbooks and PR specs.
- `repo.function.deduplicate` — match duplicate behaviours and aliases.
- `repo.function.registry.update` — update the canonical function catalog.
- `repo.change.impact` — identify affected callers, tests and data contracts.
- `repo.pr.plan` — produce one bounded PR plan.
- `repo.patch.generate` — draft a minimal patch.
- `repo.patch.apply_sandboxed` — apply a patch only inside an isolated workspace.
- `repo.diff.review` — inspect scope, correctness, secrets and unintended changes.
- `repo.test.plan` — select unit, contract, integration and negative tests.
- `repo.test.execute` — run allowlisted tests and collect results.
- `repo.test.triage` — cluster failures and identify likely regressions.
- `repo.pr.create_draft` — open a draft PR with notes and test evidence.
- `repo.pr.status_sync` — sync PR, review and CI state.
- `repo.release.package` — produce a versioned release artifact.
- `repo.graph.query` — query a repo-intelligence graph / MCP index.
- `repo.memory.export` — export portable project memory with source links.

## E. Screen, browser and desktop automation

- `desktop.session.open` — open an explicitly approved desktop session.
- `desktop.session.lock` — pause automation and require user re-entry.
- `desktop.screen.observe` — inspect an approved screen region.
- `desktop.screen.redact` — mask passwords, health records and other protected regions.
- `desktop.accessibility.inspect` — read accessible UI labels and roles where available.
- `desktop.window.list` — list open windows within the allowed session.
- `desktop.window.focus` — focus an approved application/window.
- `desktop.element.locate` — locate a UI control by accessible name/role.
- `desktop.element.click` — click an identified UI control.
- `desktop.keyboard.type` — type approved text into a verified field.
- `desktop.keyboard.hotkey` — execute a registered keyboard shortcut.
- `desktop.pointer.move` — move pointer to a verified target.
- `desktop.pointer.scroll` — scroll an approved region.
- `desktop.clipboard.read` — read clipboard only after explicit permission.
- `desktop.clipboard.write` — write approved text to the clipboard.
- `desktop.terminal.run_allowlisted` — run a pre-approved executable with structured arguments.
- `desktop.browser.open_url` — open a URL under domain allowlist policy.
- `desktop.browser.inspect` — inspect current browser tab metadata and accessible controls.
- `desktop.browser.download` — download an allowed file and record its origin/hash.
- `desktop.action.confirm` — require confirmation for high-impact actions.
- `desktop.action.undo` — undo a supported reversible action.
- `desktop.action.rollback` — return to a known checkpoint where possible.
- `desktop.action.record` — record action, target, time, result and evidence.
- `desktop.session.handover` — give control to the human operator.

Never execute arbitrary shell text scraped from a screen or video. The command broker must map structured intents to a small, versioned allowlist.

## F. Voice and multimodal command interface

- `voice.capture.start` — start an opt-in microphone session.
- `voice.capture.stop` — stop capture and release microphone access.
- `voice.vad.segment` — detect speech activity and segment audio.
- `voice.asr.transcribe` — transcribe audio with timestamped segments.
- `voice.asr.repair` — repair chunk boundaries without inventing unheard words.
- `voice.language.detect` — detect supported language and request correction if uncertain.
- `voice.intent.resolve` — map transcript to a typed command intent.
- `voice.slots.extract` — extract arguments and ask when a critical argument is ambiguous.
- `voice.command.preview` — read back the proposed command and expected effect.
- `voice.command.confirm` — receive explicit approval for the command.
- `voice.command.cancel` — cancel the active command.
- `voice.feedback.speak` — provide spoken status/results.
- `voice.profile.manage` — manage user-approved voice settings without inferring identity from voice alone.
- `voice.offline.mode` — use a local speech pipeline when configured.
- `voice.transcript.export` — export transcript with consent, redaction and provenance.

## G. Non-invasive assistive-input / BCI research

These are research interfaces, not an assumption of general-purpose thought reading.

- `bci.device.discover` — discover a user-selected EEG / EMG / eye-tracking device.
- `bci.session.calibrate` — calibrate a small voluntary control vocabulary.
- `bci.signal.quality_check` — detect noise, poor electrode contact and drift.
- `bci.intent.classify_limited` — classify a pre-trained, low-bandwidth intent such as select/back/yes/no.
- `bci.intent.confidence_gate` — reject low-confidence signals and ask for voice/switch confirmation.
- `bci.session.pause` — stop recording immediately.
- `bci.data.delete` — delete raw signals under the user's retention settings.
- `bci.accessibility.fallback` — provide voice, keyboard, switch and pointer alternatives.

No passive or covert neural monitoring. No medical interpretation. No universal semantic decoding. Raw neural/biometric signals require explicit opt-in, clear retention rules and local processing where feasible.

## H. Workflow automation and scheduling

- `workflow.define` — define a typed workflow.
- `workflow.validate_dag` — validate graph dependencies and cycles.
- `workflow.trigger.event` — trigger a workflow from an approved event.
- `workflow.trigger.schedule` — trigger a workflow on a schedule.
- `workflow.run.start` — start an approved workflow run.
- `workflow.run.pause` — pause at a safe checkpoint.
- `workflow.run.resume` — resume a validated workflow.
- `workflow.run.cancel` — cancel and clean up eligible child tasks.
- `workflow.retry.policy` — configure bounded retries and backoff.
- `workflow.idempotency.check` — prevent duplicate external side effects.
- `workflow.approval.wait` — pause until a human approval arrives.
- `workflow.compensate` — run a declared compensating action after failure.
- `workflow.secret.inject_scoped` — inject short-lived scoped credentials without logging them.
- `workflow.run.replay` — replay deterministic steps in a test environment.
- `workflow.run.report` — publish a run summary and evidence bundle.
- `workflow.cost.cap` — stop the workflow when budget is exhausted.

## I. Data plane, event and knowledge systems

- `data.source.register` — register a source with licence, limits and owner.
- `data.source.health_check` — probe availability and rate-limit state.
- `data.ingest.schedule` — schedule ingestion under provider quotas.
- `data.ingest.fetch` — fetch a permitted data window.
- `data.normalize` — convert data to canonical typed records.
- `data.validate.schema` — validate schema and required fields.
- `data.provenance.attach` — attach source, timestamp, method and confidence.
- `data.dedupe` — deduplicate records using stable keys.
- `data.version.snapshot` — version datasets and contracts.
- `data.quality.profile` — measure missingness, freshness and anomalies.
- `data.lineage.trace` — trace an output to source rows and transformations.
- `data.event.publish` — publish a typed event to the bus.
- `data.event.consume` — consume events with checkpointing.
- `data.retention.enforce` — expire data according to policy.
- `data.export.redacted` — export a minimised, access-controlled dataset.

## J. Solana / Web3 research and paper-trading functions

Existing module names and contracts must be reconciled with `ivansbob/2solana-coin-signal-engine` before implementation. This section does not enable live trading.

### Data and discovery
- `web3.rpc.connect` — connect to an approved Solana RPC endpoint.
- `web3.ws.subscribe` — subscribe to approved account/log/signature streams.
- `web3.slot.track` — track slot and block freshness.
- `web3.signature.fetch` — fetch signatures for an account.
- `web3.transaction.decode` — decode transaction and instruction data.
- `web3.token.discover` — discover token/mint/pool candidates.
- `web3.pool.resolve` — resolve a token to pool/venue candidates.
- `web3.market.snapshot` — capture price, liquidity, volume and trade metrics.
- `web3.price.history.fetch` — fetch historical OHLCV through a provider router.
- `web3.provider.cooldown` — apply route/provider-aware cooldowns.
- `web3.provider.fallback` — switch to an approved fallback and preserve provider provenance.

### Wallet, token and rug intelligence
- `web3.wallet.seed_import` — import a user-approved wallet seed list.
- `web3.wallet.profile.resolve` — resolve wallet profile and historical behaviour.
- `web3.wallet.score` — calculate evidence-backed wallet quality.
- `web3.wallet.graph.build` — build transaction/funding relation graph.
- `web3.wallet.cluster` — cluster wallet behaviour with confidence.
- `web3.wallet.family.resolve` — infer wallet-family groupings without claiming real-world identity.
- `web3.creator.linkage.score` — estimate creator/dev/funder linkage.
- `web3.bundle.detect` — detect candidate launch bundles.
- `web3.bundle.evidence.collect` — attach real transaction evidence.
- `web3.rug.assess` — score rug / sellability / authority risk.
- `web3.authority.check` — inspect mint, freeze and transfer authorities.
- `web3.lp.check` — inspect liquidity-pool locks/ownership evidence.
- `web3.holder.concentration` — measure holder concentration and distribution.
- `web3.evidence.quality_score` — evaluate missing, partial and conflicting evidence.

### Strategy, paper and research
- `web3.features.build` — compute entry-time-safe features.
- `web3.score.unified` — calculate a unified score with explainable penalties.
- `web3.mode.resolve` — select SCALP / TREND / IGNORE under hard gates.
- `web3.entry.select` — emit a machine-readable entry decision.
- `web3.position.size` — size conservatively under evidence and risk caps.
- `web3.execution.preflight` — check route, depth, slippage and latency.
- `web3.paper.fill_simulate` — simulate fills and market impact.
- `web3.position.open_paper` — open a paper position only.
- `web3.position.monitor` — update paper position state.
- `web3.exit.evaluate` — evaluate deterministic exit rules.
- `web3.kill_switch.trip` — block entries / force configured safe state.
- `web3.replay.run_historical` — replay persisted historical artifacts.
- `web3.replay.compare_modes` — compare strategy and wallet-weighting modes.
- `web3.analyzer.run` — produce post-run diagnostics.
- `web3.feature_importance.run_offline` — compute offline-only feature importance.
- `web3.alert.telegram_send` — send an approved alert, never a transaction.
- `web3.manual_handoff.create` — provide an operator a signed, reviewable manual action packet.

## K. EU health-service and pharmacy-partner functions

Production use is gated by country, licence and legal review. These are service-platform functions, not clinical or dispensing functions.

- `health.country_rules.lookup` — retrieve verified country-specific online medicine rules.
- `health.pharmacy.register_partner` — onboard a pharmacy subject to licence verification.
- `health.pharmacy.verify_register` — verify pharmacy against the national authority register.
- `health.pharmacy.eu_logo_verify` — verify the clickable national EU common logo and redirect target.
- `health.partner.licence_expiry_check` — monitor partner licence and registrations.
- `health.catalog.ingest_otc` — ingest an allowed non-prescription catalogue.
- `health.catalog.ingest_rx_restricted` — ingest prescription products only behind country/legal gates.
- `health.catalog.country_filter` — filter by ship-to country and lawful availability.
- `health.prescription.upload_securely` — accept a prescription file only if the workflow is lawful and necessary.
- `health.prescription.verify_partner` — pass a prescription to the authorised pharmacy for its professional validation.
- `health.pharmacist.review_request` — route a question to a licensed pharmacist.
- `health.order.create_request` — create an order request, not a medicine dispense event.
- `health.order.partner_handoff` — transfer the order to the pharmacy's system.
- `health.fulfilment.track` — show partner-provided shipping / fulfilment status.
- `health.product.batch_trace` — map product batch, supplier and customer order.
- `health.recall.alert` — stop affected orders and notify affected users.
- `health.adverse_event.route` — route an adverse-event report to the responsible partner / authority process.
- `health.data.consent.manage` — record specific lawful consent where consent is the valid basis.
- `health.data.access_audit` — record who accessed protected health data.
- `health.compliance.country_gate` — disable a country/product workflow until legal gates pass.
- `health.professional.credential_verify` — verify a real professional against a competent authority register.
- `health.professional.profile_publish` — publish only credentials verified and approved by the professional.
- `health.clinical.decision_block` — block autonomous diagnosis, prescription and treatment decisions.
- `health.rx.advertising_block` — prevent public advertising of prescription-only medicinal products.

## L. Functional beverage / food product functions

Keep the beverage product operationally and legally separate from the medicines marketplace.

- `food.concept.create` — create a product hypothesis and target customer.
- `food.formula.version` — version ingredients, amounts and suppliers.
- `food.ingredient.safety_check` — screen ingredients for food-law and safety status.
- `food.novel_food.check` — trigger novel-food review where relevant.
- `food.caffeine.calculate` — calculate caffeine per litre and serving.
- `food.nutrition.calculate` — calculate nutrition and claim eligibility.
- `food.culture.strain_register` — register exact microbial strain and evidence.
- `food.culture.viability_test` — quantify live count at production and end of shelf life.
- `food.stability.design_test` — plan pH, carbonation, oxygen, heat and storage stability testing.
- `food.sensory.test_record` — record blinded taste, texture and aroma results.
- `food.packaging.compare` — compare glass, can, PET and barrier carton against product needs.
- `food.packaging.migration_test` — store independent migration test results for final package/use conditions.
- `food.batch.trace` — trace ingredients, package and production batches.
- `food.quality.release_gate` — block release when lab and safety results are incomplete.
- `food.recall.execute_plan` — maintain a tested withdrawal / recall procedure.
- `food.claims.lookup_eu_register` — check the EU authorised health-claims register.
- `food.claims.validate_copy` — reject unsupported health / fasting / probiotic claims.
- `food.label.generate_draft` — draft label content for expert review.
- `food.caffeine.warning_check` — check mandatory high-caffeine warning thresholds.
- `food.complaint.route` — route consumer quality/safety complaints.

## M. Commerce, marketing and customer operations

- `commerce.product.catalog_sync` — sync approved products and availability.
- `commerce.price.calculate` — calculate transparent price, tax and delivery.
- `commerce.checkout.validate` — validate address, age / product and country restrictions.
- `commerce.payment.create_intent` — create a payment intent through an approved provider.
- `commerce.refund.request` — create a refund request under policy.
- `commerce.order.status` — report order status from the seller of record.
- `marketing.claims.approve` — require evidence/legal approval for claims.
- `marketing.content.draft` — draft content for review.
- `marketing.segment.permissioned` — segment only using lawful, consented signals.
- `marketing.campaign.schedule` — schedule approved communication.
- `marketing.experiment.create` — create an A/B test with defined success metric.
- `marketing.attribution.measure` — measure click and conversion attribution.
- `marketing.review.moderate` — moderate content without fabricating testimonials.
- `customer.support.triage` — route service issues to the right team.
- `customer.feedback.summarize` — summarize feedback with traceable source samples.
- `customer.preference.manage` — manage opt-in and communication preferences.

## N. Security, privacy, policy and observability

- `security.identity.authenticate` — authenticate an operator or service.
- `security.rbac.authorize` — authorize a role-scoped action.
- `security.capability.issue` — issue short-lived least-privilege capabilities.
- `security.capability.revoke` — revoke a capability immediately.
- `security.secret.fetch_scoped` — fetch a secret only at point of use.
- `security.secret.rotate` — rotate a credential and invalidate old copies.
- `security.policy.evaluate` — evaluate action risk and policy constraints.
- `security.approval.request` — request approval with a human-readable diff.
- `security.approval.verify` — verify approver identity and scope.
- `security.audit.append` — append tamper-evident audit events.
- `security.privacy.redact` — redact personal and sensitive data.
- `security.data.classify` — classify public, internal, confidential, health and financial data.
- `security.retention.enforce` — enforce retention/deletion policy.
- `security.vendor.assess` — assess third-party API, data use and contractual terms.
- `security.supply_chain.verify` — verify artifact hashes, provenance and dependency alerts.
- `security.kill_switch.activate` — stop agents, workflows or integrations within scope.
- `observability.metrics.emit` — emit structured metrics.
- `observability.logs.redact` — redact secrets and sensitive payloads.
- `observability.trace.create` — create an end-to-end trace for task/tool/data lineage.
- `observability.alert.route` — route incidents to the operator.
- `observability.slo.evaluate` — evaluate latency, availability and error budgets.
- `observability.incident.create` — create incident record and timeline.
- `observability.replay.capture` — capture deterministic inputs and outputs for debugging.

## Suggested app navigation

1. **Command Center** — chat/voice entry, task queue, approval inbox and emergency stop.
2. **Agents** — agent registry, plans, parallel runs, costs and results.
3. **Inference Lab** — model endpoints, benchmarks, throughput and resource controls.
4. **Repo Intelligence** — repository graph, functions, dependencies, tests, PRs and handoffs.
5. **Desktop Automation** — approved screen sessions, command registry and playback.
6. **Workflows** — triggers, DAG editor, run history and approvals.
7. **Web3 Lab** — Solana ingestion, evidence, strategies, paper trading, replay and reports.
8. **Health Services** — country availability, verified pharmacies, non-clinical order status and consent.
9. **Food Lab** — formula, strains, stability, packaging, claims, quality and traceability.
10. **Commerce & Growth** — approved catalogue, campaigns, support and analytics.
11. **Security & Audit** — roles, capabilities, privacy, logs, policies and incidents.
12. **Research** — BCI feasibility, new tools, experiments and evidence.

## Explicit non-goals

- no unrestricted autonomous shell;
- no hidden screen/microphone/brain-signal surveillance;
- no universal silent thought reading;
- no autonomous diagnosis, prescribing or medicine dispensing;
- no fake credentials, fake endorsements, fake product reviews or unsubstantiated medical/food claims;
- no default unattended live crypto trading;
- no fabricated historical data or performance claims.
