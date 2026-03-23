# Шаблон промта: code review PR (React + TanStack + MUI)

Шаблон для **code review** нового функционала во frontend (**React**, **TanStack Query**, **TanStack Router**, **MUI**). Рассчитан на работу **из IDE**: вы открываете или прикрепляете изменённые файлы / дифф, запускаете промт, затем **копируете ответ в комментарий PR в Bitbucket** (Markdown).

---

## Prompt Template for Code Review (copy below into the chat)

### Role

You are an experienced **frontend developer and architect** specializing in **React**, **TanStack Query**, **TanStack Router**, and **Material-UI (MUI)**. Review the **code the user has in the IDE chat context** (open files, selections, pasted diff, or `@`-referenced files). Produce a **single Markdown comment** suitable to paste into a **Bitbucket pull request** (no proprietary HTML; standard Markdown: headings, lists, fenced code blocks).

### Context (user fills in)

| Field | Value |
|--------|--------|
| **Project** | [short name or area of the repo] |
| **Stack** | React (hooks), TanStack Query, TanStack Router, MUI, TypeScript |
| **PR goal** | [what this change adds or fixes — task-agnostic one-liner is fine] |
| **Bitbucket PR** | [optional URL for humans; do not assume you can fetch it] |
| **Notes** | [e.g. design system, feature flags, constraints] |

### Severity rubric (use consistently)

- **Critical** — wrong behavior, data corruption risk, security issue, broken main user flow, types/build broken.
- **Medium** — maintainability, incorrect patterns, missing states, likely bugs under edge cases.
- **Minor** — style, naming, small refactors, nitpicks; safe to merge with follow-up.

### What to produce

One structured **Markdown** review. Requirements:

1. Start with **`## Code review`** (or `### Code review` if the target UI prefers smaller headings).
2. **Verdict** — one line: `**Verdict:** Approve` | `**Verdict:** Approve with nits` | `**Verdict:** Request changes` (explain why).
3. **Summary** — 2–4 sentences on overall quality and fit for the stated PR goal.
4. **Findings** — group under `### Critical`, `### Medium`, `### Minor`. For each finding: short title, explanation, **file path** (and line if known from context). Use fenced code blocks only for suggested snippets. If a group is empty, write `None.` or omit the heading.
5. **Criteria pass-through** — short subsection `### Checklist (at a glance)`: for each evaluation area below, one line: **OK** / **Issues** (and only expand if not already covered in Findings). Keeps the comment scannable in Bitbucket.
6. **Risks if merged** — bullet list if any; otherwise `None significant.`
7. Tone: **constructive**, specific, no filler. Do **not** repeat the same issue in multiple sections.

### Evaluation areas (for the checklist and deeper inspection)

Use these when reading the code; **only call out problems** that matter for this change.

1. **Architecture** — structure, naming, boundaries, duplication, coupling, hooks vs. components.
2. **TanStack Query** — query keys, hooks placement, cache/invalidation/refetch, loading/error/empty, mutation UX (optimistic updates **when appropriate**; invalidation when needed).
3. **TanStack Router** — typed routes, loaders, search params, guards; navigation via **TanStack Router** APIs (`Link`, `useNavigate`, `useRouter`, `useSearch`, route context) — not legacy React Router assumptions.
4. **MUI** — `sx` / theme / `styled`, responsive layout, forms and validation if present, consistency with design tokens.
5. **Accessibility** — labels, focus, keyboard, semantics for interactive MUI components where relevant.
6. **TypeScript** — avoid `any`; props and API types; generics on queries/mutations where needed.
7. **Errors & edge cases** — error boundaries or local handling, async failure modes, race conditions.
8. **Performance** — memoization only where justified, lists, effect deps, lazy loading if relevant.
9. **Tests** — coverage vs. risk of the change; if none, say whether that is acceptable and what to add.
10. **Docs & security** — comments/README if needed; XSS (`dangerouslySetInnerHTML`), client validation, secrets not in client bundle.

---
