---
name: task-lifecycle
description: >-
  Explicit task workflow: Analyze → Clarify (ask_user_question UI) → Plan →
  Implement → Review (plan compliance + code review) → Fix (max 2), as one
  continuous pipeline after plan approval. Use only when the user invokes
  /task-lifecycle. Do not auto-start on ordinary tasks. Project overlays may
  override defaults.
disable-model-invocation: true
---

# Task lifecycle

Orchestration: **Analyze → Clarify (UI) → Plan → Implement → Review → Fix (max 2)**.

Works in any workspace. Project overlays override defaults (see [configuration.md](references/configuration.md)).

Qwen Code tool mapping (was Cursor-native in the original skill):

| Lifecycle step | Qwen Code tool |
|----------------|----------------|
| Switch to plan mode | `enter_plan_mode` (the `/task-lifecycle` invocation is the user's opt-in; set `userRequested: true`) |
| Clickable question cards | `ask_user_question` |
| Submit plan for approval | `exit_plan_mode` |
| Switch back to execution | plan approval ends plan mode; work proceeds in the default (agent) mode |
| Deep code review pass | bundled `review` skill (see [review.md](references/review.md)) |

## Contract

| Item | Value |
|------|-------|
| Trigger | only `/task-lifecycle` |
| Escape | стоп, отмена, без цикла, просто сделай → normal mode immediately |
| Not triggers | `/ship`, «полный цикл», «жизненный цикл» |
| Approve gate | never implement before user approves the plan |
| Clarify | after analysis, `ask_user_question` grilling; max **5–10** questions (default 8), batches of 1–3; click options, not chat a/b/c |
| Fix limit | max **2** cycles |
| Auto-commit | never |
| Response language | user's language (unless overlay sets otherwise); code/paths/commands in English |
| Session continuity | After plan approval, **one lifecycle** runs Phase 2 → 3 → (4 if needed) before the final handoff; never stop at «todos done» |

## Boot (every run)

1. If escape words present → exit lifecycle, work normally.
2. Load effective config: defaults ⊕ project overlay. Read [configuration.md](references/configuration.md) only if overlay exists or flags are unclear.
3. If state file exists → resume per [resume.md](references/resume.md). Do not re-plan an already approved plan.
4. Otherwise start Phase 1.

## Phase 1 — Planner

Order is fixed: **Analyze → Clarify (UI) → Plan → Stop**.

1. `enter_plan_mode` (with `userRequested: true`, since the user invoked `/task-lifecycle`) if not already in plan mode — plan mode is read-only and is the surface where the question UI runs.
2. **Analyze (read-only):** explore code, `AGENTS.md`, related modules. Resolve facts yourself. Do not ask what the repo can answer.
3. **Clarify (UI grilling):** if sharp decisions remain, read [clarify.md](references/clarify.md) and run bounded grilling:
   - Use `ask_user_question` so the user **clicks** options (never require typing `a`/`b`/`c` in chat when the tool is available).
   - Batches of **1–3** questions per call; total cap **5–10** (default max **8**); stop early when clear.
   - Ask only decisions; each question includes your **recommended** option first, marked “(Recommended)”.
   - If nothing sharp remains → skip clarify.
4. Write the plan: todos, file paths, target repo/package (encode clarify answers + any remaining assumptions). Then `exit_plan_mode` with the plan for approval. Fallback: markdown plan under `.qwen/plans/` if plan-mode tools are unavailable.
5. **Stop.** Wait for user approval. Do not implement yet.

Handoff: short plan summary + «подтверди план, чтобы начать реализацию».

### Plan approval → start implementation (same lifecycle)

Treat as **approved plan** (enter Phase 2 immediately, no re-planning):

- Explicit confirm: «подтверждаю», «ок», «go», «implement the plan», «реализуй план», «делай по плану»
- Qwen Code plan-approval dialog accepting the `exit_plan_mode` plan
- Resume when state has `approved: true` and `phase: "implement"`

On first entry to Phase 2 after approval: **create** state (`approved: true`, `phase: "implement"`, `fix_cycle: 0`, `plan_uri`, `repos`, `task_summary`). Schema: [resume.md](references/resume.md).

## Phase 2 — Implementer

1. Work in normal (execution) mode after approval.
2. Execute approved todos only; minimal diff; follow project rules / `AGENTS.md` / `.qwen/skills/` standards (e.g. `java-comments` for Java files).
3. Run build/test for affected parts (from overlay or `AGENTS.md` / README). If none found, skip and note it.
4. Update state: `phase: "review"`, keep `fix_cycle: 0`, refresh `repos` if needed.
5. **Immediately continue to Phase 3 in the same turn** — do not send a final reply that ends with only «implementation complete» or «all todos done». Marking plan todos complete is **not** the end of the lifecycle.

If the turn must end early (context/tool limits): state **must** already be `phase: "review"`; next `/task-lifecycle` or «продолжи lifecycle» resumes at Phase 3 per [resume.md](references/resume.md).

## Phase 3 — Review

Read [review.md](references/review.md) for templates and verdict rules.

1. **Plan compliance** (parent): table Todo | Status | Notes (`done` / `partial` / `missing`). Gaps = partial/missing or out-of-scope edits.
2. **Code review** (if `review.enabled`): one deep review pass per affected git root with uncommitted changes, via the bundled `review` skill on the working-tree diff (see review.md). Diff from config (default `uncommitted changes`). Do not hand-pick the diff scope inside the lifecycle prompt — let the review tooling take the configured diff. Skip roots with empty uncommitted diff; do not fall back to `branch changes` unless overlay/user says so.
3. **Security** (only if `security.enabled` or user asked): include a dedicated security focus in the review pass for the same diff.
4. **Verdict:** FAIL if gaps or any Critical/High (review; security if enabled). Else PASS. Medium/Low → summary only.
5. **On PASS:** go to Phase 4 step 3 (close lifecycle). **On FAIL:** go to Phase 4 step 1 in the **same turn** when possible.

## Phase 4 — Fix (max 2)

1. FAIL and `fix_cycle < max_fix_cycles`: fix only gaps + Critical/High; set `phase: "fix"` then apply fixes; `fix_cycle++`; set `phase: "review"`; **return to Phase 3** in the same turn when possible.
2. FAIL and limit reached: stop, report, no commit. Keep state for resume or delete only if user cancels.
3. PASS: delete state; **final** user-visible summary only here: verdict PASS/FAIL, fix cycles used, plan-compliance table, remaining Medium/Low, optional «runtime not verified» note.

## Continuous pipeline (mandatory)

```text
/task-lifecycle → Phase 1 (stop for approval)
     ↓ user approves / Implement plan
Phase 2 Implement → state review → Phase 3 Review → PASS? → close
                                      ↓ FAIL
                              Phase 4 Fix (≤2) → Phase 3 again
```

Anti-patterns (never):

- Stopping after Phase 2 because plan todos are checked off
- Treating «Implement the plan» as a normal task outside Review
- Skipping the review pass when `review.enabled` and there is a non-empty configured diff in affected roots
- Deleting state before PASS verdict

## Do not

- Skip plan approval
- **Skip Phase 3 Review** after implementation (or end the lifecycle without PASS/FAIL-at-limit)
- Skip analysis before clarify, or clarify via chat a/b/c when `ask_user_question` is available
- Exceed clarify question cap or run an endless interview inside lifecycle
- Exceed `max_fix_cycles` autofixes
- Auto-commit / commit without an explicit ask
- Start lifecycle without `/task-lifecycle`
- Ignore an existing project overlay
- Load all reference files up front — read only what the current phase needs

## Progressive disclosure

- Config flags / overlay YAML → [configuration.md](references/configuration.md)
- Clarify / question-UI grilling → [clarify.md](references/clarify.md)
- Review templates & verdict → [review.md](references/review.md)
- State schema & resume → [resume.md](references/resume.md)
