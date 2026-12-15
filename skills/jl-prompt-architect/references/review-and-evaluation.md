# Review and evaluation

Use this reference for a reported failure, a substantive prompt review, or a
comparison of changed behavior. Read the complete applicable sections. Select the
checks that could change the decision; this is not a checklist to run in full.

## Contents

- [Diagnose at the current stage](#diagnose-at-the-current-stage)
- [Turn a concern into a discriminating check](#turn-a-concern-into-a-discriminating-check)
- [Return a useful review](#return-a-useful-review)
- [Compare a baseline and candidate](#compare-a-baseline-and-candidate)
- [Select cases by the change at risk](#select-cases-by-the-change-at-risk)
- [Stop and report evidence honestly](#stop-and-report-evidence-honestly)

## Diagnose at the current stage

Inspect the smallest record that can explain the symptom. Compare the affected
passage to what reached the model and what actually happened. Identify gaps
without demanding a transcript for a task the user has already made clear.

| Stage | Useful intervention | Avoid |
| --- | --- | --- |
| Starting | Identify the outcome, decisive constraints, and source or interface facts that must be established. | A generic architecture inventory for a clear small task. |
| Stuck | Locate the failing transition in actual attempts and results; propose a check that separates the remaining causes. | Repeating exhausted attempts or replacing diagnosis with another broad plan. |
| Reviewing a result | Compare the result with the requested contract and examine what existing checks did not exercise. | Treating an unrelated passing check as resolution of a known mismatch. |
| Choosing candidates | Use a constraint or observation that distinguishes the candidates already under consideration. | Inventing a more elaborate interpretation without evidence or repeating a preference as proof. |

Revisit earlier advice against evidence obtained since it was given. Withdraw a
recommendation when a result defeats its premise. A reviewer statement is advice,
not a source of truth merely because it appears earlier in the transcript.

Trace a failing example to the first point at which the expected result became
impossible. If the instruction never reached the model, inspect assembly. If a
tool returned an error inside a successful response, check the result handler.
When evidence cannot separate two causes, state what observation would do so.

For a tool, memory, source, state, or delivery defect, read the complete applicable
contract in [prompt architecture](prompt-architecture.md) before recommending it.
For disputed wording or exemplar transfer, read the relevant complete section of
[prompt language and examples](prompt-language-and-examples.md).

## Turn a concern into a discriminating check

Ground each material concern in a concrete situation:

1. Identify the relevant input or event and its source.
2. State the expected observable behavior from the user requirement, accepted
   contract, or source-faithful invariant.
3. Record the actual behavior or, for a textual review, the competing readings
   enabled by the instruction.
4. Name the check or minimal change that would separate the causes.

Use these relationships in analysis; do not force a form into the user's answer.

For example: the user asks only for review, the prompt tells the agent to
“inspect and fix,” and the trace shows a file write. Expected behavior is findings
without mutation. The instruction and trace support a scope defect. Narrowing
the review branch is a focused candidate; adding a general “be careful” rule is not.

A different case: the prompt already requires citing the supplied policy, but
the assembled request omitted that policy. Expected behavior depends on receiving
the source. Inspecting the assembly can establish an input defect; rewriting
the citation instruction cannot restore an absent document.

Preserve the distinction between a known defect, a plausible failure path, and
an unsupported preference. A source-based expected result must be independent of
the candidate's wording; do not invent an oracle that repeats its assumptions.
Evaluate visible decisions, calls, effects, outputs, and state transitions rather
than exact phrasing or private chain-of-thought.

## Return a useful review

A review-only request returns findings and recommendations. Do not silently
replace the prompt, write files, or implement runtime changes. A small suggested
phrase can illustrate a recommendation when useful; label it as a suggestion.

Lead with the most consequential supported issue. For each material finding,
give the affected passage or artifact, the input or event that exposes it, the
expected behavior, the consequence, and a focused recommendation. Cite an actual
location or trace when available. Keep severity proportional to the failure and
say whether the issue blocks the requested outcome.

Separate observed failures from risks inferred from the text. State material
evidence gaps without presenting them as defects. If no issue is found, say so
within the inspected scope and name any important untested requirement. Do not
add speculative defensive work merely to populate a review.

For expression-only edits, check actor, trigger, scope, obligation strength,
schema, exception, and observable result. A mandatory consultation changed to
optional self-review is behavioral redesign; a similar sentence count does not
make it a faithful wording edit.

## Compare a baseline and candidate

When an existing prompt and a runnable target are available, retain the baseline.
Use the same relevant input, model/runtime settings, tool schemas, context, and
output criteria for both. Record differences that prevent a controlled comparison.
Do not attribute a runtime fix, newly supplied evidence, or model change to prose.

Pair the affected branch or failing input with a comparable ordinary case
that should stay unchanged. Decide what counts as success before reading the outputs.
For faithful transfers, try omitting an optional action. If the agent now insists
on it, the rule changed even if the rewrite drops the claim of fidelity.

When tuning iteratively, reserve independent examples before adjusting the rule.
Keep them out of feedback and report them separately. A case used to tune a
revision becomes a regression case. Replace it for the next independent check.

Check the evidence available at decision time. Distinguish a genuine miss from
a bad expectation, missing evidence or a grader that missed a valid answer.
Inspect unexpected findings before counting them as noise. Fewer comments can
also hide real omissions. Compare like cases and change one decision at a time
when attribution matters. For noisy outcomes, repeat unchanged conditions to
estimate variation before interpreting a small difference.

- **Keep** a change when the targeted result improves beyond plausible variation
  and ordinary cases and any reserved cases still work.
- **Defer** judgment for thin, mixed, incomplete or confounded comparisons.
  Name the smallest observation that could resolve the uncertainty.
- **Narrow or revert** a rule that causes material regressions. Recheck the
  original failure and the newly affected branch. Never trade away a hard
  requirement for a higher average score.

For a new prompt, evaluate against its contract; do not fabricate a baseline.
When execution is unavailable or outside scope, provide a textual assessment or
proposed cases and label them as unrun. A review can identify an ambiguous branch
without proving how often a model will take it.

No custom evaluator, grader service, telemetry pipeline, or automated harness is
required for ordinary work. Use existing relevant evaluation machinery when the
task calls for it. Avoid regex or snapshot tests of ordinary wording; exact tests
belong to actual machine-readable schemas and protocols.

## Select cases by the change at risk

Use the smallest subset that could reveal a consequential mistake:

| Change or concern | Discriminating cases and observable result |
| --- | --- |
| Narrow wording or format edit | Normal input plus the affected exception; preserve obligation, fields, and output boundary. |
| Clarification default | Complete input, an inferable omission, and a gap that changes correctness; proceed or ask at the intended boundary. |
| Source or context routing | Supplied material versus outside facts, or relevant versus stale context; use the source that owns the claim. |
| Exemplar adaptation | A normal path and an exception from the source; preserve intended mechanisms without importing its environment or incidental examples. |
| Review versus implementation | A review-only request and an authorized change request; report or mutate according to scope. |
| Capability or action contract | Valid call plus the actual missing-schema, permission, or uncertain-effect condition at risk; discover, stop, or retry correctly. |
| State or delivery contract | The relevant correction, status, resume, or remote artifact case; preserve provenance and complete the real handoff. |

A short text prompt does not need authorization or recovery cases. A change to
retry behavior does not need every presentation case. Broaden coverage when the
change affects shared decisions, external effects, or failures that current cases
cannot discriminate.

## Stop and report evidence honestly

Separate inspection, proposed checks and observed runs. Passing YAML or link
checks establishes file integrity. A single successful response is evidence
for that case only. Stop once the requested decision is supported. A longer
checklist alone gives no reason to continue.

If a known defect remains, name it and whether it blocks use. If an unavailable
runtime prevents execution, deliver the useful requested work with that limit
visible; do not claim verified deployment or improved behavior. Respect the user's
requested format, including a request for just the prompt.
