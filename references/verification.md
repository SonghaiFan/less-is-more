# Verify the experience, not only the artifact

Choose the smallest check that could expose the claimed improvement or a
regression. Preserve the project's existing test strategy. This skill adds no
browser, simulator, screen reader, or code-execution capability to its host.

## Check the reconstruction in both directions

Before judging the final layout, inspect its task-derived baseline. Did the
review suspend inherited feature names and page boundaries before deciding
what returns? Is each admitted element connected to a specific need, absence
consequence, and sufficient form? Is each required task covered, including
protected constraints and legitimate secondary or expert work?

Test omission in a draft, safe fixture, or reversible prototype, not by deleting
live functionality to see what breaks. Inspect dependency paths for proposed
removals. If an unadmitted legacy feature serves a missed task, revise the task
contract and admission record. Uncertain roles require evidence, not automatic
restoration or deletion. A keep-as-is result can pass both checks.

These questions are review gates. Documentation containing the right vocabulary
is not proof that an agent used the method or that people find the result easier.

## Evidence boundaries

- **User-stated requirement:** authoritative about requested intent, not proof
  of all users' behavior.
- **Screenshot inspection:** supports visible layout and content observations;
  not keyboard navigation, live state, error handling, or research findings.
- **Code inspection:** supports implementation claims where the paths are traced;
  not automatically proof of runtime behavior or real-world comprehension.
- **Executed checks:** report the environment, relevant command or interaction,
  and actual result. Build, unit, integration, and UI checks answer different questions.
- **User observation:** report who, which task, what happened, and limitations.
  Simulated walkthroughs and the author's judgment are not user studies.

## Comparable task check

Fix a start and finish. Use the same content, target device, input method,
permissions, and initial state before and after. Record only what can actually
be observed: completion, wrong actions, requests for help, backtracking, lost
state, recovery, and any task-relevant waiting. Note learning effects rather
than automatically crediting the second attempt's speed to the design.

For a short utility action, 1–3 intentional actions from a clearly defined start
can be a useful **soft design target**, not a universal success rule. Count
setup, navigation, and corrections when they are part of the real task. Do not
remove consent, comprehension, meaningful activity, or recovery to hit a count.

Record predicted effects as predictions. Do not calculate a cognitive-load score
from control counts. Do not claim a percentage improvement from a mockup or from
a benchmark measuring a different product, agent, or task.

## Browser or native task check

When implementation and tools are available:

1. Inspect and use the existing run/test setup. Do not assume a framework,
   endpoint, port, installed Playwright, or simulator. Do not create unrelated
   scaffolding when a smaller existing check works.
2. Run the relevant checks and capture the target state. For a web UI, use
   Playwright or the available browser harness to operate actual controls; for
   native UI, use the supported native harness or manual procedure.
3. Exercise the central task through the actual result, not only button clicks.
   Check pending and one relevant failure/recovery route. Mocked responses are
   useful but must be labeled; they do not verify a live backend.
4. Check keyboard focus/order, accessible names, labels, text resizing, and the
   relevant pointer/touch path. Include reduced motion when motion changed.
   Automated accessibility checks are partial, not a compliance certificate.
5. Inspect narrow and wide target layouts and realistic long/empty content.
   For charts, check common scales, category identity, and comparison alignment.
6. Compare the reconstructed task/admission record against implemented paths:
   every included element needs a supported role, every required task a usable
   path. Check the protected capability list and relevant routes,
   identifiers, persistence, and integration behavior. Preserve test coverage.

Keep evidence proportional: a relevant command result, an interaction trace or
assertion, and screenshots of meaningful states when visual claims are made.
Only give file links for artifacts that actually exist. Do not take screenshots
of secrets or real personal data when safe fixtures are sufficient.

## Acceptance reporting

Use pass / fail / not tested for applicable gates. Use not applicable with a
reason. State exactly what remains unverified. A missing tool permits an honest
untested handoff, not a fabricated pass or a claim that a design hypothesis is
established. Fix actual failures within scope before declaring completion.
