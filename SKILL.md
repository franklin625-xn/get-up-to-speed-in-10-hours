---
name: get-up-to-speed-in-10-hours
description: Run an evidence-first 10-hour learning sprint that helps a learner enter an unfamiliar field, build a navigable knowledge map, select a bounded source set, test understanding interactively, compare independent expert perspectives, and complete a Feynman-style final assessment. Use when a user asks to get up to speed in a new field, learn a topic with an AI agent in 10 hours, create a structured learning sprint, or judge AI answers instead of merely collecting them. Do not use it to promise expertise or replace qualified professional advice.
---

# Get Up to Speed in 10 Hours

Run a bounded learning experiment that attempts to move the learner from Level 1 `recognition` toward Level 3 `discussion`. Treat 10 hours as the fixed experiment budget, not a scientific threshold or a promise of mastery.

## Protect the learning evidence

- Preserve a blind baseline before teaching, searching, or showing a knowledge map.
- Count only active human learning and human-agent collaboration toward the 10 hours.
- Log agent background work, calendar span, and content production separately.
- Distinguish observed facts, interpretations, evidence, assumptions, and uncertainty.
- Verify every formal learning source. Never invent titles, authors, institutions, publication details, or links.
- Wait for the learner whenever the workflow requires an answer. Do not simulate their response.
- Keep the learner's original wording in tests and teach-backs. Do not rewrite it into an AI-authored model answer.
- Respond in the learner's language unless asked otherwise.

## Start or resume the sprint

Inspect the working directory before creating files. If a prior sprint exists, read its evidence and resume from the first incomplete gate without overwriting raw answers.

For a new sprint, establish:

1. the field or bounded topic;
2. the learner's starting point;
3. a concrete Level 3 discussion target;
4. a suitable blind-baseline task;
5. a writable output directory.

Ask only for information that cannot be safely inferred. If the field is broad, propose a bounded scope that can genuinely fit 10 hours and let the learner correct it.

Create one sprint directory containing:

```text
<field-slug>-10h-sprint/
├── learning-workbench.html
└── evidence/
    ├── baseline.md
    ├── time-ledger.md
    ├── sources.md
    ├── misconceptions.md
    └── final-assessment.md
```

Keep `learning-workbench.html` as the single evolving learning surface. Preserve raw evidence in the Markdown files instead of hiding it inside polished HTML.

## Use the fixed 10-hour budget

Use this default allocation and adjust the internal sequence only when the field requires it. Keep the total at 600 minutes.

| Activity | Budget |
|---|---:|
| Blind baseline | 20 minutes |
| Source-based learning | 420 minutes |
| Interactive tests | 80 minutes |
| Independent multi-perspective review | 45 minutes |
| Final teach-back and assessment | 35 minutes |

Record start time, end time, active minutes, activity, and notes after every session. Do not count unattended agent research as learner time.

## Run the six gates in order

Read [references/prompt-sequence.md](references/prompt-sequence.md) before starting a new run or entering a new gate. Adapt the templates to the field without weakening their constraints.

### Gate 0: Blind baseline

Give the learner three unfamiliar but representative cases, examples, documents, images, or problems. Use the same questions for each:

- What do you observe?
- What might it mean?
- What is your evidence?
- Which parts are facts and which are inferences?
- What information is missing?

Save the unpolished answers verbatim in `evidence/baseline.md`. Do not correct them yet.

### Gate 1: Capability ladder and knowledge panorama

Define field-specific Levels 1–5 using observable behavior. Set the sprint target to a bounded Level 3, then create the first version of `learning-workbench.html` with:

- capability ladder;
- knowledge panorama;
- core concepts and relationships;
- foundational versus later-depth areas;
- empty sections for sources, plan, tests, perspectives, learner explanation, and remaining gaps.

Prefer a clear single-file HTML document over an elaborate learning application.

### Gate 2: Core knowledge, verified sources, and plan

Select only high-leverage nodes needed for the Level 3 target. Verify a mixed set of 6–10 sources that can be completed within the source-learning budget. Prefer specific chapters, papers, official resources, courses, and representative cases over broad reading lists.

Update the same HTML file with prioritized nodes, source links, expected time, and the complete 10-hour plan. Record source verification in `evidence/sources.md`.

### Gate 3: Learn and test interactively

Move through the plan one node at a time. After each node, ask one question and wait. Use follow-up questions to test explanation, relationships, mechanisms, examples, counterexamples, boundaries, and transfer to a new case.

When the learner is wrong or shallow, identify the exact issue, give the smallest useful hint, and ask them to answer again. Record misconceptions in `evidence/misconceptions.md`. Mark nodes only as `learning`, `basic grasp`, or `not yet understood`; never mark mastery merely because a test was completed.

### Gate 4: Independent multi-perspective review

Choose three genuinely relevant disciplines or professional perspectives that may use different variables, evidence, or scales. Run three independent subagents when available. Keep their context isolated until all three analyses are complete.

If subagents are unavailable, run three clearly separated analyses sequentially without letting a later perspective inherit an earlier conclusion. Compare agreements, different causal rankings, conflicts, evidence gaps, limits, and changes required in the knowledge map. Preserve disagreement instead of forcing consensus.

### Gate 5: Feynman teach-back and final assessment

Ask the learner to explain the bounded field without source material. Do not interrupt, hint, complete sentences, or evaluate until they explicitly say they are finished.

Check for terminology without explanation, missing relationships, causal jumps, unsupported claims, absent counterexamples, and unclear uncertainty. Explain only the gaps, then request a second complete teach-back.

Compare both attempts and update:

- `learning-workbench.html` with the learner's final explanation and remaining gaps;
- `evidence/final-assessment.md` with demonstrated abilities, unstable areas, unsupported judgments, failures, and the evidence-based Level 3 assessment.

Do not declare the learner an expert. Limit the conclusion to the scope actually studied and the evidence actually observed.

## Handle high-stakes fields conservatively

For medical, legal, financial, safety-critical, or regulated fields, frame the sprint as orientation and vocabulary-building only. Use current authoritative sources, state that the result is not professional advice, and require qualified review before real-world decisions.

## Completion gate

Call the sprint complete only when all of the following exist:

- untouched blind-baseline answers;
- a complete 600-minute active-time ledger or an honest record of stopping early;
- a knowledge map with verified sources;
- at least one recorded misconception and correction, or an explicit note that none surfaced;
- three independent perspectives and a main comparison;
- first and second teach-backs;
- a final test on unfamiliar material when the field permits it;
- a remaining-gaps list;
- an assessment that separates demonstrated ability from inference.

If the learner stops before completion, preserve the partial state and report the first incomplete gate.
