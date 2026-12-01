# Unified Platform Memory Index

**Version:** 1.0  
**Created:** 2026-12-01  
**Purpose:** portable, repository-owned memory and capability registry for cross-chat / cross-account handoff.

## Start here

1. [Platform memory and current project state](docs/PLATFORM_MEMORY_HANDOFF.md)
2. [Extended function catalog](docs/PLATFORM_FUNCTION_CATALOG.md)
3. [New workstream roadmap (PR-221–PR-245)](docs/PLATFORM_ROADMAP_EXTENSION_221_245.md)
4. [EU health-commerce and functional-beverage concept](docs/HEALTH_COMMERCE_AND_BEVERAGE_CONCEPTS.md)

This index supplements, and does not replace:
- `PR_MASTER_001_220.md` — existing 220-PR program;
- `new_repo_codex_deep_pr_master_pack/FUNCTION_MASTER_LIST.md` — original core function inventory;
- `new_repo_codex_deep_pr_master_pack/MAIN_REPO_MODULE_INVENTORY.json` — imported Solana-engine module inventory;
- `new_repo_codex_deep_pr_master_pack/control_plane/zipwiz/ZIPWIZ_CONTEXT.md` — existing ZipWiz sidecar context;
- `CURRENT_NEXT_STEP.md` — the active execution pointer.

## Repo ownership and division

| Repository | Responsibility |
|---|---|
| `ivansbob/new_repo_codex_faststart` | Master handoff, function registry, agent/inference platform plan, PR orchestration |
| `ivansbob/2solana-coin-signal-engine` | Solana/Web3 signal, evidence, replay, risk, paper/runtime and analysis engine |
| `ivansbob/solana_exit` | Separate exit-related repository; inspect and map before importing |
| `ivansbob/flah001bot` | Separate bot repository; inspect and map before importing |

Do not merge repositories blindly. Inventory first, deduplicate by function contract, then create adapters or import a module with tests.

## State labels (mandatory)

Every function / adapter / product idea must carry one status:
- `EXISTS_VERIFIED` — found in a repository and its path / implementation was inspected.
- `EXISTS_REPORTED` — reported in project memory but not verified in the current checkout.
- `REUSE_CANDIDATE` — likely reusable after contract and license review.
- `ADAPT` — existing code needs a compatibility adapter.
- `BUILD` — no existing implementation identified.
- `RESEARCH` — feasibility, scientific evidence, or requirements still open.
- `LEGAL_REVIEW` — not buildable for production before jurisdictional legal review.
- `BLOCKED` — an explicit safety, licensing, data, or legal gate is unmet.
- `DEPRECATED` — keep for provenance, do not call from new code.

The catalog is a **capability map**, not a claim that every listed function already exists or is implemented. Existing behavior must be verified by source inspection and tests before its status can be upgraded.

## Function registry record

Use a stable dotted identifier and record:
`id`, `purpose`, `input_schema`, `output_schema`, `owner_module`, `source_repo/path`, `status`, `side_effects`, `permission_level`, `data_classification`, `latency/cost_budget`, `failure_mode`, `idempotency_key`, `audit_event`, `tests`, `dependencies`, `version`.

Do not create a second implementation merely because a function has a different name. Resolve aliases to one canonical ID and document adapters.

## Safety and execution boundary

- Agents can research, draft, code in a sandbox, run allowlisted tests, and prepare PRs under a task budget.
- Shell, browser, desktop, wallet, health-data, medication, payment, and deployment actions require scoped capabilities and audit logs.
- The system must stop on uncertain state, privilege escalation, missing provenance, or safety-policy violations.
- External financial transactions, live trading, medication dispensing, prescriptions, clinical decisions, purchases, destructive shell commands, and production deployments require explicit human approval and the relevant licensed authority.
- No unrestricted shell, no silent access to protected data, no hidden surveillance, and no fabricated evidence.
- A video demonstration can suggest a command workflow; it cannot itself authorize a command or prove that a command is safe.

## Current execution order

The existing repository records **PR-003 — MOUNT-CANONICAL-STRATEGY-KERNEL** as the next execution task after PR-001 security gates and PR-002 docs/contracts. This extension must not silently change that pointer or reorder PR-003…PR-220.

The new PR-221+ list is a separate capability-expansion backlog. Execute it only after checking dependencies and reconciling it with the original 220-PR plan.

## Reusable context command for a new ChatGPT/Codex session

> Read `PLATFORM_MEMORY_INDEX.md`, `docs/PLATFORM_MEMORY_HANDOFF.md`, `docs/PLATFORM_FUNCTION_CATALOG.md`, `docs/PLATFORM_ROADMAP_EXTENSION_221_245.md`, the existing `PR_MASTER_001_220.md`, `new_repo_codex_deep_pr_master_pack/FUNCTION_MASTER_LIST.md`, `MAIN_REPO_MODULE_INVENTORY.json`, and `CURRENT_NEXT_STEP.md`. Then inspect the current Git tree and the canonical Web3 repo before proposing code. Reuse verified functions, do not duplicate them, preserve the current PR-003 execution pointer, and update the status of every function you touch.
