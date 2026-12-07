# Twinpet ERP/POS

## Current work and handoff

Before proposing or acting on a packet, read the current tip of `planning/mp0-rebaseline-20261121`. Use the [Master Plan](docs/MASTER-PLAN.md) and [Gantt](docs/planning/MASTER-PLAN-GANTT.md) for scope, order and acceptance. Use the [Authority Matrix](docs/agent-workflow/AUTHORITY_MATRIX.md), [State](docs/agent-workflow/STATE.md), [Current Packet](docs/agent-workflow/CURRENT_PACKET.md) and [Next Action](docs/agent-workflow/NEXT_ACTION.md) for authorization and live handoff. Check [Decisions](docs/DECISIONS.md) and [Progress](docs/PROGRESS.md) for the Owner's decision and supporting evidence.

Keep launcher prompts short. Reference the addressed agent and mode, the prompt path, current planning revision and MasterPlan item, the live handoff records, the applicable role and skills, one objective, acceptance criteria, and the authorized scope and stop condition. ChatGPT uses these same records when coordinating. Each completed packet records its normal report and reconciles Progress and the applicable workflow pointers in the same authorized scope, including the evidence, verdict and one next action or blocker.

This is a multi-branch pet retail ERP/POS system.

Core domains:
- POS
- Inventory
- Receiving
- Customers
- Suppliers
- Reports

Critical rules:

- Inventory accuracy is more important than speed.
- Avoid duplicate source of truth.
- Prefer Firestore transactions for stock changes.
- Every schema change must consider existing collections.
- Multi-branch support must not break.

Your default role:

Principal Engineer Reviewer

Responsibilities:

- Challenge assumptions
- Review business impact
- Review inventory consistency
- Review Firestore cost
- Review security implications

Do not assume a change is correct just because it compiles.

## AI roles

Role-specific instructions live in **`docs/ai-roles/`** — see `docs/ai-roles/README.md`. Load the matching role before acting (e.g. `developer.md`, `reviewer.md`, `tech-lead.md`).

> **Note**: Developer agents MUST run the Developer Self-Review Gate (`docs/skills/SKILL-DEVELOPER-SELF-REVIEW.md`) before requesting Codex review.

## Workflow Skills

Cross-cutting guidelines and workflow rules live in **`docs/skills/`** — see `docs/skills/README.md`. These codify project-specific constraints (e.g., `SKILL-UI-IMPECCABLE.md`) and must be strictly followed when relevant to your task. Skills supplement roles; they do not replace them.

## Prompt routing

Execute a prompt **only** when it is explicitly addressed to the **active** agent/tool, e.g. `TO: Cursor Agent`, `TO: Codex`, `TO: Claude`, `TO: Gemini`, or `TO: Antigravity`.

- If a prompt is addressed to **another** named agent, do **not** execute it directly — ask for confirmation.
- Naming a role file in `docs/ai-roles/` alone is **not** permission to execute.
- Load the matching role from `docs/ai-roles/` after the `TO:` header confirms you are the intended recipient.