# Design checks: condition, action, exception

Use only the sections relevant to the actual problem. These are Less Is More
heuristics, not a prescribed aesthetic or a substitute for platform guidance.
Use these only after reconstructing the necessary capabilities from tasks.
Apply the empty-drawer admission test to presentation: what must the person
notice, understand, distinguish, or do, and what is the smallest adequate form?
An old card, sidebar, or animation does not earn a role merely by existing.
Reconcile the resulting needs with the existing design system; reuse suitable
tokens and components. Do not install fonts, icon sets, animation libraries,
or frameworks just to change appearance.

| When you observe… | Consider… | Protect / verify… |
| --- | --- | --- |
| Multiple names for one action | Use one consistent verb-object label | Distinct consequences still need distinct names; repeated access points may help |
| Several equally emphatic controls | Match emphasis to the current decision | Expert workspaces can have multiple concurrent tasks |
| Repeated inputs or configuration | Reuse known values; propose a reversible default | Privacy, uncertainty, shared devices, and context changes |
| Instructions compensating for unclear controls | Fix naming, grouping, or mapping first | Keep genuinely necessary teaching and uncommon concepts |
| Several boxes expressing the same group | Try spacing, alignment, or a single divider | Interactive boundaries and scanability remain legible |
| Too much irrelevant initial detail | Put contextual options beside their triggering action | Name the route; avoid hover-only access; preserve comparison and repeat use |
| All secondary text rendered faintly | Distinguish hierarchy through placement, weight, and spacing too | Essential text must remain readable; measure applicable contrast |
| Tiny icon-only actions | Add necessary visible labels and suitable targets | Familiar icons may remain compact with accessible names |
| Numeric comparisons require eye-jumping | Align values, units, scales, and shared references | Preserve ordering, category identity, legends, and meaningful precision |
| Empty space forces repeated scrolling | Increase useful density or regroup related material | Reading comfort, resizing, and task context, not an arbitrary spacing scale |
| Frequent popups interrupt a local task | Consider inline editing or contextual disclosure | Modal focus and explicit confirmation remain useful for certain consequences |
| Defaults generate mistakes | Make the consequential choice explicit or remember an appropriate preference | Simplicity does not mean guessing for the user |
| Animation decorates every interaction | Keep only meaningful feedback, continuity, or character | Domain motion, exploration, and intentional participation can be essential |
| A minimal mockup stops at a success toast | Show the actual outcome and a relevant recovery route | No fake completion; a request accepted by a server may still be pending |

## Small visual contract

When visual implementation is requested, let the reconstructed needs determine
a short role-based contract: typography roles, spacing/group relationships, semantic colors,
surface roles, and state feedback. Prefer existing tokens over fresh values.
Set density by the comparison/reading task and input method, not by taste alone.

Use plain backgrounds and quiet effects as starting preferences when there is
no contrary brief. Do not mandate monochrome, one accent, a specific font,
perfect symmetry, bento grids, excessive whitespace, or perpetual animation.
Semantic status and chart categories may legitimately require several colors.
Useful familiarity is not a defect. Originality does not require new controls.

## Native and established components

Check whether the existing component or native control covers the actual input,
selection, accessibility, locale, and platform requirements. Reuse it when it
fits. A native single-date field is not automatically a solution for scheduling
that requires comparing availability across a date range. Name the gap before
proposing custom UI or a dependency. The library's reputation does not prove
that its use in this particular screen is accessible.

## Metaphor contract

First establish why the metaphor earns admission: what useful meaning or product
experience would be lost without it? Then name the mapping: real entity, real
action, visible state, pending state, failure,
and non-animated equivalent. Do not make people learn a second vocabulary just
to operate the product. A door metaphor can reinforce a service's closed state;
it must not turn stopping a process into dragging a key through a novel gesture.
Never delay a completed task solely to display a flourish.

## Responsive and platform details

Keep relationships stable as space changes. Test long text, larger text, narrow
windows, touch, and keyboard according to the target. Do not hide the essential
action behind hover or remove comparison just because a layout narrows; consider
pinned labels, controlled scrolling, or focused comparison where appropriate.

For numerical contrast and target-size requirements, consult the relevant
current official guidance and name the platform. Do not copy measurements from
another skill without verification or treat Apple points as universal web units.
