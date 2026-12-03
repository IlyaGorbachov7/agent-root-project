# Review phase — templates and verdict

Read this file at the start of Phase 3 (and again after each Fix before re-review).

## 3a. Plan compliance (parent agent)

Compare the approved plan todos to the actual changes.

| Todo | Status | Notes |
|------|--------|-------|
| … | done / partial / missing | … |

Rules:

- `done` — intent fully implemented within scope
- `partial` — started but incomplete or incorrect
- `missing` — not done
- Out-of-scope file/behavior changes count as **Gaps** even if todos look done

**Gaps** = any `partial` / `missing` **or** out-of-scope edits.

## 3b. Code review pass

Use the bundled **`review`** skill (invoke via the Skill tool, `skill: "review"`) — it is Qwen Code's equivalent of the Cursor `bugbot` pass: it reviews changed code for correctness, security, quality, and performance, and launches its own review subagents. Do not duplicate its searches in the parent context.

Defaults for lifecycle:

- Review target: the **configured diff** of each affected git root (`review.diff`, default: the working tree's uncommitted changes — plain `/review` with no PR number reviews the local diff)
- One pass per affected git root (multi-root workspaces like this one: `projects/<name>/` are separate git repositories — review each root that has changes, from that root's directory)
- Do **not** compute or narrow the diff yourself before launch
- Effort: default for the changes' size; raise with `--effort high` only for large or risky diffs

If the overlay sets `branch changes`, review the branch diff instead.

Empty uncommitted diff on a root → skip that root; say so once. Do not silently switch to `branch changes`.

After the review finishes, collect its findings into:

| Severity | Location (file:line) | Finding |
|----------|----------------------|---------|
| Critical / High / Medium / Low | path:line | short text |

Sort by severity (highest first).

## 3c. Security (optional)

Only if `security.enabled: true` or the user explicitly asked in this run.

- Add a dedicated security focus to the review pass (the bundled `review` skill covers security among its checks; for an explicit extra pass, pass a focus instruction, e.g. `/review` with security as the stated focus)
- Same diff policy as 3b
- Findings go to the same severity table, marked `Security`

## 3d. Verdict

| Result | Condition |
|--------|-----------|
| **FAIL** | Gaps **or** any review Critical/High **or** (if Security on) any Security Critical/High |
| **PASS** | No gaps and no Critical/High. Medium/Low listed in summary only |

Do not treat Medium/Low as FAIL.

## Output templates

### Review block

```markdown
## Plan compliance
| Todo | Status | Notes |
|------|--------|-------|
| … | … | … |

Gaps: none | <list>

## Code review
| Severity | Location (file:line) | Finding |
|----------|----------------------|---------|
| … | … | … |

(or: skipped — no uncommitted changes / disabled)

## Security
skipped | table same as Code review

## Verdict
PASS | FAIL — <one-line reason>
```

### Final summary (end of lifecycle)

```markdown
## Lifecycle result
- Verdict: PASS | FAIL
- Fix cycles used: N / max
- Remaining issues: none | Medium/Low list | unresolved Critical/High if FAIL at limit
```

## Fix scope reminder

On FAIL with cycles left, fix **only**:

- plan Gaps (`partial` / `missing` / out-of-scope rollback or completion)
- Critical/High findings

Then re-run the full Review (3a → 3d). Do not expand into unrelated refactors.
