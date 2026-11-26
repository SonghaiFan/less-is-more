# Review template: reconstruct before reconciling

Use only for a decision that benefits from a durable review. Do not create an
artifact unless requested. Omit irrelevant fields and compress small tweaks.
The sequence is important; a keep/remove table alone is not a reconstruction.

## Recommendation and task

[One concrete decision, including keep-as-is when justified.]

**Task contract:** For [people/context], from [starting state], achieve [outcome].
Success means [observable result]. Also preserve [secondary/expert/recovery tasks].
**Protected requirements:** [access, safety, consent, user control, commitments].
**Scope:** [review / prototype / implement] · [polish / refine / rethink].
**Evidence and uncertainty:** [observations, stated needs, material assumptions].

## Empty the drawer

[Which inherited features, page boundaries, categories, or step order are being
set aside as assumptions? Which constraints remain? Do not claim actual deletion.]

**Task without the old UI:** [Orient → act/participate → result → continue/recover].

## Put back the necessary experience

Derive these rows from tasks, not by finding a defense for every old feature.

| Need and moment | What fails without it | Smallest sufficient form | Evidence / uncertainty |
| --- | --- | --- | --- |
| [person, outcome] | [specific failure or displaced work] | [capability and presentation, possibly no new UI] | [observation / requirement / hypothesis / unknown] |

**Outside the baseline:** [unsupported candidates and why].
**Unresolved:** [unknown role, evidence needed, live behavior preserved meanwhile].
**Reconstructed experience:** [content, actions, real results, relevant recovery].

## Reconcile with the existing design

Now map material differences. Revisit the baseline if a legitimate task was
missed; do not equate “not yet admitted” with “safe to delete.”

| Current location | Disposition | Admitted need or absence of supported role | Consequence / verification |
| --- | --- | --- | --- |
| [element or file] | [keep / merge / defer / remove / add / unresolved] | [task reason, not sunk cost] | [risk, authorization boundary, check] |

For deferral, name an accessible, discoverable destination and repeat-use cost.
For removal, state what evidence would reverse it. No automatic code or data
deletion. For a major redesign only, compare a low-change implementation with
an alternative and explain learning/migration cost. Recommend one.

## Effort and acceptance

Explain the biggest change in finding, interpreting, deciding, remembering,
operating, and recovering. Name any displaced work. Match start state, task,
content, and input method before comparing. Mark predictions as predictions.

| Gate | Pass / fail / not tested / not applicable | Evidence or reason |
| --- | --- | --- |
| Every returned element has a task-supported or protected role | | |
| Every required task has a usable path, including relevant failure/recovery | | |
| Accessibility, control, truthful state, and target layouts survive | | |
| Scope, dependencies, saved work, and live capability are preserved | | |

[Implementation: changed files, actual checks, meaningful artifact paths.]
[Most important unresolved question and the smallest test to resolve it.]

## Example finding

**Need:** distinguish two services before stopping one. **Absence:** process
names alone are identical. **Minimum form:** enough visible project identity
or command detail to disambiguate; optional diagnostics can live in “Details.”
**Reconciliation:** keep the necessary identifying label, not every old column.
This is a design hypothesis until checked on representative entries.
