---
name: fix-ui-inconsistencies
description: Audit the UI for inconsistencies and duplicated components, then fix them against the project's own conventions.
disable-model-invocation: true
---

# Fix UI Inconsistencies

Find where the UI disagrees with itself, work out what the project's convention actually is, and bring the outliers in line. Along the way, spot markup that repeats often enough to deserve a shared component, and extract it only when it earns it.

The standard is the project's own design system, not general taste. Every fix must trace back to a convention the codebase already has, or to a choice the user makes. A finding you can only justify with "this would look better" is a design suggestion: report it, do not act on it.

## Set the Scope

Use the scope the user names: a screen, feature, directory, branch, or diff. With no scope, audit the whole UI layer. State the scope in one line before starting.

If the user asks for an audit or report only, stop after the plan and edit nothing.

## Learn the Conventions First

An inconsistency only exists relative to a convention, so find the sources of truth before looking for problems. In order of authority:

1. **Written rules** — design tokens, theme files, CSS variables, Tailwind or styling config, design-system docs, Storybook, lint rules, agent instruction files.
2. **Shared components** — the project's component directory and the UI library it depends on.
3. **Majority usage** — what most of the UI does, counted, not estimated.

A lower source never overrides a higher one: forty hard-coded colors do not outvote a token file. Where an area has no convention at all, that is itself a finding.

## Audit

Check each area against the conventions you found:

| Area | Look for |
| --- | --- |
| Design values | Colors, spacing, font sizes and weights, radii, shadows, z-index, breakpoints, and durations hard-coded where a token exists; off-scale values; near-duplicate values such as `#333` and `#343434`. |
| Component use | Raw elements or one-off markup where a shared component exists; near-duplicate components (`Button`, `PrimaryButton`, `Btn`); two libraries doing one job (icon sets, modals, date pickers). |
| States | Hover, focus, disabled, loading, empty, and error states present on some components and missing or different on their siblings. |
| Patterns | Form layout, label and validation placement, button order and primary-action position, destructive-action confirmation, feedback style (toast vs inline), tables and pagination, page headers and page padding. |
| Content | Casing of buttons and headings, different words for the same action (`Delete` / `Remove`), date, number, and currency formatting, different icons for the same meaning. |
| Accessibility parity | Focus styles and accessible names that siblings have and outliers lack. |

Search, do not sample. For every suspected inconsistency, search the scope and count how many places follow each variant. Counts turn an impression into evidence, pick the winner when no written rule exists, and give you a number to re-check after fixing.

When a running app, Storybook, or screenshot tool is available, look at the rendered result as well; some inconsistencies only show up once styles compose.

## Classify Each Finding

- **Drift** — a clear convention exists and a minority deviates. Fix it.
- **Split** — two or more variants compete and no higher source picks a winner. Ask the user, recommending one with the counts.
- **Intentional** — the deviation is explained by a comment, docs, a named variant, or a genuinely different context such as a marketing page, an email template, a dense data table, or third-party embedded UI. Leave it and mention it.
- **Missing convention** — no token or component exists, yet the same values or markup keep repeating. Candidate for a new token or shared component.

When you cannot tell drift from intentional, check the file history or ask. Flattening a deliberate exception is worse than leaving a real inconsistency.

## Decide What Should Be Reusable

Pick the smallest shared thing that removes the duplication: an existing component used as-is, then a token, then a new variant on an existing component, then a new component, then a layout or pattern. Most "missing component" findings turn out to be an existing component nobody used.

Extract a new shared component only when all of these hold:

- **It repeats.** Three or more occurrences, or two that have already drifted apart.
- **It means the same thing.** The copies would change together for the same reason. Two cards that look alike today but belong to unrelated features are coincidental duplication; merging them couples things that should move independently.
- **The differences fit a small API.** A few props or slots cover every real call site. If covering them takes a pile of boolean and mode flags, the callers are not the same thing: extract the common core and compose around it, or leave them alone.
- **Nothing existing already does it.** Search by behavior and markup, not only by name.

Do not extract for a single use, for speculative future reuse, or to wrap a library component without adding anything.

When you do extract:

- Put it where shared components already live and follow the project's naming, file layout, styling approach, and test or story conventions.
- Design the API from the real call sites, not from imagined ones.
- Migrate every call site in scope and delete the duplicates it replaces. A new component plus the old copies is a third variant, not a fix.
- When merging near-duplicate components, keep the most used or best maintained one and migrate the rest to it.

## Plan, Then Fix

Present the plan before editing:

```markdown
## UI Consistency Plan — [scope]

Conventions found: [tokens, shared components, and rules used as the standard]

### Fix now
- [convention] — [N outliers of M uses] — [what changes]

### Extract or merge
- [component] — [occurrences] — [proposed API] — [why it qualifies]

### Needs your decision
- [split] — [variant A: count] vs [variant B: count] — Recommend: [choice and reason]

### Left as intentional
- [deviation] — [why]
```

Then continue with `Fix now` and qualifying extractions without waiting. Ask first, once and batched, for anything that is a judgment call: splits, changes to a shared component's public API, removing a library, and changes that visibly alter many screens.

While fixing:

- **One convention at a time.** Each group of edits should be reviewable and revertible on its own.
- **Preserve behavior.** A consistency fix changes how outliers look, never what they do. Keep handlers, forwarded props, refs, accessible names, and test ids intact.
- **Fix at the source.** If a token or shared component is wrong, correct it there instead of overriding it at each call site.
- **Introduce nothing new.** No new visual style, library, or pattern unless the user chose it in a decision above.
- **Stay in scope.** List out-of-scope occurrences of the same issue as follow-up instead of editing them.
- **Keep the diff reviewable.** When there is more to fix than fits one reviewable change, fix the highest-impact groups first, stop at a clean boundary, and list the rest.

Do not commit unless the user asks.

## Verify

1. Re-run the audit searches. Each fixed convention should show zero outliers, or the leftovers should be listed with a reason.
2. Run the project's type check, lint, tests, and build. Update snapshots only where the diff is the intended change.
3. If you can render the UI, compare affected screens before and after. If you cannot, say so and list the screens the user should look at. Never report a visual result you did not see.

## Report

Summarize:

- Conventions enforced, with outliers fixed and files touched for each.
- Components extracted or merged: the final API, call sites migrated, duplicates removed.
- Decisions still waiting on the user.
- Deviations left as intentional.
- Follow-up: out-of-scope occurrences, deferred groups, and guardrails that would stop the drift returning, such as a lint rule against raw color values. Suggest guardrails; do not add them unasked.

Do not call the UI consistent when only part of it was audited or any verification step was skipped.
