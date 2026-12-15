---
name: jl-prompt-architect
description: Use when the user is explicitly designing, writing, revising, debugging, or reviewing prompts intended for an AI model, agent, runtime, tool, skill, or AI-powered product. Also use when an agent project explicitly involves prompt hierarchy, assembly, context injection, tool contracts, instruction priority, state recovery, or prompt evaluation. A short instruction intended for reuse in another AI system counts. Do not trigger for ordinary prose, documentation, UI copy, general coding, casual requests addressed to Codex, or brainstorming unless the deliverable is itself a prompt.
---

# JL Prompt Architect

## Establish the task and locate the problem

Start with the desired result or reported failure. Identify the reader, required
inputs, constraints, and output. Draft a clear new task directly. For an existing
prompt, inspect the affected passage, assembled input and observed result when
available. Use the smallest check that distinguishes the likely causes:

- Prompt — a missing, ambiguous, conflicting or misplaced instruction.
- Input — missing, stale, irrelevant or truncated material.
- Tool — wrong schema, source, effect or interpretation of the result.
- Runtime — priority, injection, state, rendering or delivery.

A diagnosis can leave the prompt unchanged. A stronger instruction cannot restore
a missing document. Infer routine defaults and ask only about consequential gaps.
Reserve slots for genuinely variable inputs.

If asked why a choice was made, explain its basis. When challenged, check the
disputed premise against the same criteria. Keep a supported choice, correct a
mistake, or honor a new preference within scope. A question alone requests no
rewrite. Remove unsupported constraints you introduced yourself.

Distinguish the target runtime from this authoring session. Design future tools
as proposals with explicit prerequisites. Require a call only when the task,
a real dependency or the governing rules demand it. Registration alone does
not make a call mandatory.

## Choose the operation

- **Review:** compare the prompt and available evidence with the intended behavior.
  Return supported findings, their consequences, and focused recommendations. Keep
  suggested edits separate; do not supply a replacement unless requested.
- **Draft:** write the smallest complete instruction for the stated task, reader,
  and surface. Add agent or runtime structure only where it changes behavior.
- **Adapt:** study a relevant source module in its original order. Choose faithful
  adaptation, behavioral redesign, or an independent source-inspired draft, and
  identify the mode accurately. In faithful transfers keep optional steps
  optional. In redesigns name the changed requirement and its purpose.
- **Revise:** separate an expression-only edit from an intended behavior change.
  For expression-only work, preserve actor, trigger, scope, obligation strength,
  schema, exceptions, and observable result. Keep the deployment language and
  voice unless the user or target contract calls for a change. For behavioral
  work, name the decision or effect being changed.

For mixed requests, identify which changes the user actually asked for.

## Do the minimum necessary work

For a one-shot prompt, express the outcome, needed context, material constraints,
and output. For a reusable task, add only the decision branches and input slots it
will actually use. For an agent, establish its relationship, evidence order,
authority, completion, and any continuity it needs.

Keep these distinctions even when they share one prompt file:

- **Product surface:** interaction, rendering, and delivery.
- **Stable model behavior:** decisions, stance, and expression.
- **Runtime:** injected environment, context, tools, permissions, and state.

Instruction priority determines what to obey; source authority determines what
establishes a fact; action authority determines which effects are permitted.
Evidence and tool availability do not create permission.

Write instructions in decision order. Put prerequisites before actions and
exceptions beside their rule. Use concrete nouns and active verbs; replace empty
qualities with observable criteria. Retain useful cadence, imagery, and role
framing when they steer attention. Establish the audience before tone: English and
a colleague voice are not universal defaults.

Use a positive normal path and reserve hard wording for hard boundaries. Compress
repeated meaning, not distinct decisions. Keep few, purposeful examples; their
incidental facts or style must not override explicit requirements. Specify
observable checks, not disclosure of private chain-of-thought. Give freedom to
harmless creative choices and precision to schemas, effects, and costly failures.

Read additional material only when it changes a decision.

- For source-template learning or adaptation, read the complete applicable
  sections on [source reading and adaptation modes](references/prompt-language-and-examples.md#read-the-original-as-an-executable-composition).
  For voice, density, or a worked short/agent/local edit, read the relevant
  complete example and its explanation in that reference.
- For tool, source, context, memory, state, or delivery contracts, read the
  complete applicable sections of [prompt architecture](references/prompt-architecture.md).
  A simple wording edit does not need this reference.
- For a failure investigation, substantive review, or behavioral comparison, read
  the complete applicable sections of [review and evaluation](references/review-and-evaluation.md).
  A clear short draft can be checked with the next section alone.

## Verify proportionately

Check the prompt against the user's goal and output contract. Look for a
contradictory rule, unsupported capability, missing decisive branch, or an example
that changes the meaning. For an expression-only revision, compare the invariants
above, including exceptions and schema.

For a short task, check the normal path and any relevant exception. For material
changes, compare observable decisions on matched inputs where execution is in
scope. A proposed test or textual inspection cannot establish model improvement.
Stop when the requested contract is met and material concerns are resolved.

## Deliver what was requested

For drafting or revision, lead with the copyable prompt or requested file. Include
only deployment prerequisites, remaining dependencies, material behavioral changes,
or validation limits the user needs. Do not force architecture fields into the
answer. If the user asks for just the prompt, provide just that prompt; a design
with unmet deployment prerequisites must remain visibly labeled as such.

For review, lead with findings and evidence, or say that no issue was found within
the inspected scope. Separate an observed defect from a plausible risk. Name any
material unverified requirement. A diagnosis can recommend an input, tool, or
runtime fix while leaving the prompt intact.
