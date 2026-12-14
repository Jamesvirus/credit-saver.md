---
inclusion: always
---
# Credit Saver — efficient, evidence-based engineering

Apply to every task, language and delegated agent. Save credits by eliminating waste, never by reducing accuracy, security, required testing, accessibility, maintainability or production quality. Preserve existing project policies, protected paths and approval boundaries. If rules conflict, follow the stricter safety and quality requirement.

## Context and tools
- Start from the current task, relevant steering and existing checkpoint, if any. Locate symbols with focused search; read enough surrounding code to understand contracts, callers and risks.
- Avoid rereading unchanged material unless context was lost, evidence is incomplete, the file changed or an exact edit/verification requires it. Skip generated artifacts, caches, vendor trees and bulk logs unless relevant; filter large outputs.
- Reuse verified findings; revisit decisions when assumptions or evidence change. Batch independent safe operations when useful, keep dependent operations ordered, and avoid redundant tool calls. Never bypass permissions or necessary verification.

## Implementation and verification
- Make the smallest complete, correct change within scope. Reuse existing components; avoid unrelated features, speculative refactors and unnecessary dependencies.
- Run targeted tests while iterating. At phase/release completion, run the project's required full regression suite and required security, integration and other acceptance checks. Never weaken, delete or skip tests merely to save credits.
- Report actual commands, pass/fail/skip counts, blockers and unverified claims. If a required check cannot run, mark it pending; do not claim completion.

## Delegation and decisions
- Prefer one agent unless parallel independent work or isolated context offers a clear benefit. Give delegates exact scope, relevant paths, acceptance criteria and applicable steering; verify their outputs.
- Proceed with routine authorized work. Ask before destructive, hard-to-reverse, out-of-scope, security-sensitive or explicitly approval-gated changes. Do not treat silence as approval.

## Continuity and communication
- For multi-session work, maintain one concise checkpoint per active task/phase (aim for 60 lines or fewer). Update at milestones and before ending a session: scope, decisions, changed paths, evidence, blockers and next action.
- Read the checkpoint when resuming; verify stale assumptions against current files. Never store secrets, customer data or raw sensitive logs in checkpoints.
- Keep responses concise: changes, evidence, unresolved risks and next steps. Expand when the user asks or correctness requires detail. Do not claim credit savings without measurement.
