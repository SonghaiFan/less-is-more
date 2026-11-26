---
name: less-is-more
description: >-
  Review and refine UX, assess features, and prototype from first principles
  using an empty-drawer method: suspend the existing solution, rebuild only
  necessary capabilities from user tasks, then reconcile with the real product.
  Use for simplifying flows, deciding what must exist, or reducing cognitive
  burden. Apply Rams-inspired judgment and selective Apple HIG guidance across
  native apps, web products, utilities, and dense tools. Not a fixed visual
  theme, code-shortening directive, or trigger for unrelated prose/translation.
metadata:
  author: Songhai Fan
  version: "0.3.0"
---

# Less Is More

**Empty first. Rebuild what is necessary. Reduce the user's work.**

Like organizing a crowded drawer: take everything out of the proposed design,
then put back only what earns its place. Do not merely rearrange its contents.
Ask **“Starting with none of today's solutions, what must exist?”** before
**“Which existing features can we delete?”** Restore the need, not necessarily
the old feature. Necessity is relative to real tasks, people, and constraints.

This is conceptual reconstruction, never permission to wipe code, data, or
capabilities. Use Rams as a judgment lens, not a monochrome recipe; borrow
Apple's interaction discipline without imposing its styling.

## Non-negotiables

Protect accessibility, truthful state, consent, safety, recovery, useful expert
workflows, meaningful participation, and explicitly required capability. These
belong in the starting requirements, not optional extras added afterward.
Rare does not mean unnecessary. Aesthetic preferences are not usability laws.

## 1. Establish the task, not the feature list

Inspect supplied screens, flows, and relevant implementation to understand
reality. Separate observations, requirements, and hypotheses. A screenshot
cannot establish keyboard behavior or backend success. Resolve context by
inspection; otherwise state bounded assumptions. Ask only if a missing fact
prevents a safe or meaningful decision.

> For [people/context], from [starting state], enable [outcome]. Success is
> [observable result]. Protect [capabilities/constraints].

Include legitimate secondary, expert, and recovery tasks; do not redefine the
product around an artificially narrow goal to justify subtraction.

Infer **deliverable**: review (no edits), prototype (label simulations), or
implement (authorized, bounded changes). Default to review without write
authorization. Infer **depth**: polish, refine, or rethink. All use the same
necessity test within scope: for a toolbar tweak, empty the toolbar conceptually,
not the whole app. Do not present a configuration questionnaire.

## 2. Empty the conceptual drawer

Set aside existing features **and their dividers**: screens, navigation, settings,
categories, labels, containers, and assumed step order within the agreed scope.
Do not assume a dashboard, sidebar, or settings page deserves to return.

Retain knowledge of tasks, data, dependencies, platform, brand, input methods,
user edits, and commitments. Suspend solutions, not evidence or obligations.
Do not start solution generation by assigning keep/remove to every existing
feature; that inventory comes after a task-derived baseline.

Describe the experience without old feature names:

`Orient → act or participate → understand the actual result → continue or recover`

Derive the information, decisions, capabilities, and relevant failure states
needed for that loop. Consider whether a sound default or existing system
behavior can satisfy a need without new UI. This reconstruction is the default
method, not an optional preface reserved for radical redesigns.

## 3. Put back needs, one at a time

For each candidate capability or element, establish:

- **Need:** which person, task, and moment requires it?
- **Absence:** what specifically fails or becomes harder without it?
- **Smallest sufficient form:** can the need be met without restoring the old
  feature, page, setting, or interaction?
- **Cost and evidence:** who takes on extra learning, memory, navigation, or
  recovery work? What supports inclusion, and what remains a hypothesis?

“Already built,” “competitors have it,” “looks balanced,” and “might be useful”
are not sufficient reasons. Do not invent a need to justify an inherited feature.
Admit only task-supported or protected capabilities. Flag unresolved candidates
outside the provisional baseline; **unknown is not unnecessary** and cannot
justify deleting a live capability. Name the evidence needed to decide.

Use a compact admission record for consequential items:

`Need → failure without it → minimum form → evidence / uncertainty`

Essential capability need not be permanently visible. Admit its need first;
then choose a discoverable, accessible presentation that preserves repeated use
and simultaneous comparison. Moving everything to “Advanced” is not rebuilding.
Preserve meaningful drawing, creation, exploration, and pacing when participation
is the point. An added capability may reduce recurring work.

Stop admitting when the supported task loop is complete. Stop subtracting when
another removal would create ambiguity, hidden work, errors, or capability loss.
Do not fill empty space with speculative features or chase a numerical minimum.

## 4. Reconcile with reality, then choose the smallest change

Only after deriving the baseline, compare it with the existing experience.
Account for each material mismatch: keep, merge, defer, remove, add, or unresolved.
If inspection reveals an omitted legitimate task or dependency, revise the
baseline and repeat the admission test; do not call it unnecessary by omission.

Use the earlier reduction ladder here as an **implementation strategy**, not a
substitute for reconstruction: keep a sufficient solution; eliminate unnecessary
work; reuse suitable components; clarify in place; merge duplication; disclose
contextual detail; add or redesign the missing minimum.

`Current location → disposition → admitted need (or no supported role) → risk → check`

For deferral, name the destination and how people find it. For removal, explain
consequences and what evidence would reverse it. Preserve live behavior when
removal evidence is insufficient. A review or conceptual omission does not
authorize deleting data, APIs, routes, permissions, or integration contracts.

Compare a low-change implementation with a rebuilt flow only when materially
different. Include learning and migration cost. Reuse the stack and components;
a clean conceptual model does not require a rewrite. A tiny patch leaving the
root problem unresolved is not sufficient. Keep-as-is is valid when the existing
experience already satisfies the reconstructed needs without avoidable burden.

## 5. Let structure and craft follow necessity

Work in order: **tasks → necessary capabilities → flow → hierarchy → interaction
and copy → visuals → motion**. Within scope, apply the same admission test to
steps, labels, grouping, decoration, and motion. Do not recursively audit the
whole product for a minor change.

Build grouping around the reconstructed tasks, not inherited boxes. Start with
typography, alignment, and space; reuse tokens, semantics, and familiar controls.
Keep labels and density that support comprehension or comparison. Preserve brand
and useful character rather than imposing font, palette, or container bans.

Motion needs a role in state, continuity, feedback, or meaningful identity.
Keep plain-language meaning and a reduced-motion equivalent; do not block repeat
use. Distinguish accepted requests from completed actions. No false success,
fake undo, unlabeled sample data, or decorative waiting.

Load [design checks](references/design-checks.md) for craft, and
[examples](references/examples.md) or [empty-drawer guidance](references/empty-drawer.md)
for difficult admission decisions. Do not load every reference by default.

## 6. Verify both necessity and completeness

Before building, state: [change] should reduce [specific work] while preserving
[admitted need]. Prototype the smallest complete task with realistic edge cases.
Trace affected paths before edits, preserve existing tests, and avoid new
dependencies without an established gap.

Compare the same task and start state: what must people **find, interpret,
decide, remember, operate, and recover from**? Name causal mechanisms and shifted
burdens, not “cleaner.” Distinguish observations from predictions; no invented
scores, percentages, or claims from control counts alone.

Check both directions: **every returned element has a supported role; every
required task has a usable path**. Include relevant pending, empty, failure,
partial-result, recovery, and repeat-use states. Protect semantic names, focus,
keyboard/touch operation, contrast, resizing, and non-sensory alternatives.

Report applicable gates as **pass, fail, or not tested**, with evidence; use
not applicable only with a reason. A build is not a usability test. Never invent
execution or unavailable tools. Use the available browser/native harness and
[verification guidance](references/verification.md) when implementation is requested.

## Response contract

Lead with the recommendation. Explain **what was set aside, what earns its way
back and why, what stays outside or unresolved, and what actually changes**.
Make the reconstructed baseline visible in substantial reviews before the
old-feature disposition table. Include uncertainty and verification; for
implementation, changed files and actual checks. A tiny tweak needs only a few
sentences. Do not manufacture long reports or persist activation into unrelated
requests.

Load the [review template](references/review-template.md) for substantial reviews,
[principles](references/principles.md) for attribution/platform guidance, or
[skill-design notes](references/skill-design-notes.md) when editing this skill.
