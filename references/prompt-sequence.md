# Prompt Sequence

Use these templates as stage contracts. Adapt examples and deliverables to the chosen field, but preserve the sequencing, evidence rules, and points where the learner must answer.

## Contents

1. Blind baseline
2. Prompt 1: Capability ladder and knowledge panorama
3. Prompt 2: Core knowledge, sources, and 10-hour plan
4. Prompt 3: Interactive understanding test
5. Prompt 4: Independent multi-perspective review
6. Prompt 5: Feynman teach-back and final assessment

## Blind baseline

```text
Before teaching me anything, give me three unfamiliar but representative cases from [FIELD OR BOUNDED TOPIC].

For each case, ask me the same five questions:
1. What do I observe?
2. What might it mean?
3. What evidence supports that interpretation?
4. Which parts are facts and which are inferences?
5. What information is still missing?

Ask about one case at a time and wait for my answer. Do not correct, teach, search on my behalf, or show me a knowledge map until all three raw answers have been saved verbatim to [BASELINE FILE].
```

## Prompt 1: Capability ladder and knowledge panorama

```text
I want to use 10 hours to enter [FIELD OR BOUNDED TOPIC].

Do not teach me the field yet. First build a capability coordinate system and a knowledge panorama.

### 1. Define five observable capability levels

Define these levels for this specific field:
- Level 1: Recognition
- Level 2: Understanding
- Level 3: Discussion
- Level 4: Application
- Level 5: Innovation

Use concrete, observable behavior. Do not use vague labels such as beginner, familiar, proficient, or expert.

Use these general meanings only as a starting point:
- Level 1: Recognize common objects, concepts, and questions in the field.
- Level 2: Explain core concepts and their basic relationships.
- Level 3: Read introductory and mainstream material, compare explanations, and make a preliminary judgment about whether an AI answer is credible within the studied scope.
- Level 4: Perform representative professional tasks in real situations and take responsibility for the result.
- Level 5: Handle complex or frontier questions, revise existing frameworks, and contribute new explanations, methods, or judgments.

Redefine every level for this field. The 10-hour sprint starts around Level 1 and attempts to reach a bounded Level 3.

### 2. Build the knowledge panorama

Show:
- the major knowledge areas;
- the core concepts in each area;
- the important relationships among areas and concepts;
- the foundations a newcomer must understand;
- the deeper material that belongs beyond this sprint.

Relationships may include prerequisite, containment, parallel, influence, causal, and commonly confused or disputed relationships.

Do not produce a complete course. Help me see what the field contains, how its parts connect, and where to enter.

### 3. Create the HTML workbench

Create a readable single-file HTML knowledge map at [WORKBENCH PATH]. Include:
1. a capability-ladder page with Levels 1–5, current Level 1, and target Level 3;
2. a knowledge-panorama page with the main areas, concepts, and relationships;
3. reserved sections for core knowledge, sources, 10-hour plan, learning tests, multi-perspective review, my explanation, and remaining gaps.

Keep the interface simple. Prioritize structure and relationships over decoration, animation, or complex interaction.
```

## Prompt 2: Core knowledge, sources, and 10-hour plan

```text
Use the existing HTML panorama and the target of moving from Level 1 recognition toward a bounded Level 3 discussion ability.

### 1. Select core knowledge

Choose the highest-leverage nodes for this sprint. Prioritize knowledge that:
- explains a large share of mainstream questions;
- connects to many other nodes;
- is required before basic discussion is possible;
- helps identify common mistakes or judge AI answers;
- can form a coherent structure within 10 hours.

Narrow the scope aggressively. Do not attempt to cover the entire field.

### 2. Select and verify sources

Build a mixed set of 6–10 sources that can be completed within about 7 hours of source-based learning. Sources may include specific textbook chapters, key papers, official resources, strong courses or videos, and representative cases.

Verify that every source exists. Never invent a title, author, paper, course, institution, publication detail, or link. Exclude anything that cannot be verified.

For each source, record:
- title;
- author or institution;
- type;
- verified entry link;
- estimated time;
- related knowledge nodes.

### 3. Build the 10-hour plan

Create a 600-minute plan with this default allocation:
- blind baseline: 20 minutes;
- source-based learning: 420 minutes;
- interactive tests: 80 minutes;
- multi-perspective review: 45 minutes;
- final teach-back and assessment: 35 minutes.

Sequence the material using prerequisites, length, and difficulty. Do not allocate all 10 hours to reading or watching.

### 4. Update the same HTML file

Highlight the selected core nodes, add a sources page, show the total expected source time, and add the complete 10-hour plan. Preserve the existing capability ladder and panorama.
```

## Prompt 3: Interactive understanding test

```text
I have just studied this knowledge node:
[KNOWLEDGE NODE]

I used these sources:
[SOURCE NAMES OR LINKS]

Test whether I understand it.

### Rules

Ask one question at a time. Wait for my answer before asking the next question. Do not reveal the full question set or an answer key in advance.

Progressively test whether I can:
- explain the core concept;
- explain relationships among concepts;
- explain important causes, mechanisms, or consequences;
- use a concrete example;
- identify common misconceptions;
- state scope and boundaries;
- make a preliminary judgment about a new simple case.

Do not test definition recall alone.

If my answer is mostly correct but shallow, ask why, request a relationship or example, ask when it would not hold, or ask for another explanation.

If my answer contains an error, omission, or confusion:
1. identify the exact problem;
2. do not immediately provide a complete model answer;
3. give the smallest useful hint;
4. ask me to answer again.

End only when you have enough evidence to summarize:
- demonstrated understanding;
- basic but unstable understanding;
- clear misconceptions or omissions;
- material to revisit;
- whether the node should be marked learning, basic grasp, or not yet understood.

Update the same HTML file with the sequence or time, discussion summary, misconceptions, unresolved questions, next action, and evidence-based node status. Do not mark mastery merely because the test ended.
```

## Prompt 4: Independent multi-perspective review

```text
Run an independent multi-perspective review of this concrete question:
[QUESTION]

### 1. Choose three perspectives

Select three disciplines or professional perspectives that are directly relevant and likely to emphasize different causes, variables, evidence, or analytical scales. Do not select superficially different perspectives that are likely to produce the same explanation.

List the three choices and state in one sentence what each is likely to notice.

### 2. Run three independent analyses

Use three independent subagents when available. Give each subagent only one perspective and the same question. Do not let them see one another's work or coordinate conclusions before all three are complete.

Ask each perspective:
1. How does this field explain the question?
2. Which causes, variables, or mechanisms matter most?
3. How do those factors relate?
4. What evidence would this field normally use?
5. What do common explanations miss?
6. What are this perspective's limits, blind spots, and unanswered questions?

### 3. Compare without forcing consensus

As the main agent, compare:
- common ground;
- different rankings of causal importance;
- genuine conflicts;
- complementary elements;
- different evidence standards;
- disagreements resolvable with more evidence;
- disagreements caused by standpoint, object, or analytical scale;
- remaining unanswered questions;
- changes required in the existing knowledge structure.

Do not turn this into agreeable role-play. Preserve real disagreements about causality, importance, and conclusions.

### 4. Update the HTML workbench

Add a multi-perspective page with the question, three perspectives, core explanations, agreements, conflicts, evidence used, missing evidence, limitations, and changes to the original map. Keep only material that supplements, challenges, or changes the learner's understanding.
```

## Prompt 5: Feynman teach-back and final assessment

```text
Check whether I have formed a basic knowledge structure for [FIELD OR BOUNDED SCOPE]. The goal is to move from Level 1 recognition toward Level 3 discussion within the scope actually studied.

### 1. First complete teach-back

Ask me to explain, without consulting the source material:
- what the field or problem studies;
- the core areas covered in this sprint;
- the important relationships among concepts;
- the causes, mechanisms, or conditions behind key phenomena;
- why different disciplines may produce different explanations;
- which judgments currently have evidence;
- which questions remain uncertain.

Until I explicitly say "I am finished":
- do not interrupt;
- do not hint;
- do not complete my explanation;
- do not evaluate early;
- do not rewrite my words into a model answer.

### 2. Assess the first teach-back

After I finish, check for:
1. terminology without explanation;
2. missing relationships;
3. causal jumps;
4. missing nodes, perspectives, counterexamples, or boundaries;
5. unsupported judgments;
6. overclaiming;
7. failure to distinguish knowledge from uncertainty;
8. evidence that I can or cannot participate in a basic discussion.

Explain only what I failed to make clear. Do not replace my work with a complete standard answer.

### 3. Second complete teach-back

After the minimum necessary clarification, ask me to teach the field back again from the beginning.

Compare both attempts and report:
- specific changes in my explanation;
- concepts and relationships I can now explain;
- content that still depends on hints;
- content not yet understood;
- judgments that still need evidence;
- whether the observed evidence approaches Level 3 within the actual 10-hour scope.

### 4. Update the evidence

Update the same HTML file with my second teach-back and remaining gaps. Preserve my wording instead of polishing it into an AI-authored article. Record unsupported, disputed, and unfinished nodes. Do not mark all nodes complete merely because the 10-hour budget ended.
```
