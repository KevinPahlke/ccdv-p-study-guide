# Domain 5: Evaluation Engineering and Quality Assurance (12%)

About 7 of the 60 scored items. [Back to overview](../README.md)

## What this domain measures

The exam guide lists three skills. In short:

- **Evaluation System Design:** golden sets, regression suites, behavioral checks, evaluation gates in CI/CD, retrieval precision and groundedness, release criteria for prompt, model and agent changes, and keeping a suite valid against contamination, saturation and coverage gaps.
- **LLM-as-Judge Engineering:** judge quality against human labels, calibration, rubric design, bias and position effects, agreement between raters, and judge drift across model versions.
- **Online Quality Measurement:** sampling live traffic, A/B tests, feedback loops, and choosing a metric that fits the task type (extraction, generation, agentic, retrieval-grounded).

## Decisions that keep coming back

- **A suite only finds what its cases contain and its metric can see.** Use real cases in both directions, things that should happen and things that shouldn't, and grade the outcome in the system rather than the wording of the reply.
- **A gate only decides something if its criterion is fixed before the run,** the noise between runs is known, and the cases that must never break count one by one.
- **A judge is a measuring instrument you build.** Checkable criteria, the evidence it needs in its context, and authority only once it agrees with human labels.
- **Before you blame or trust a judge, check three things:** whether the humans agree with each other, whether the judge reacts to something other than quality (position, length), and whether it is still the same judge you calibrated.
- **Suites age.** Cases the agent has seen, cases it always passes, and new kinds of traffic the suite doesn't cover all weaken it. Maintaining the suite is part of operations.
- **Only a comparison at the same time, with random assignment,** shows whether a change is better on live traffic. Customer feedback shows where to look, not rates.
- **Match the metric to the task:** precision and recall against labels for extraction, a calibrated judge with a rubric for generated text, the end state for agentic tasks, groundedness for retrieval-grounded answers.

## Official reading

- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) (Anthropic engineering)
- [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [Ticket routing](https://platform.claude.com/docs/en/about-claude/use-case-guides/ticket-routing) (use case guide with an evaluation section)
- [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) and [Model IDs and versioning](https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions)

## Check yourself

**1. Your agent eval compares the final message with a reference text. What goes wrong?**

<details><summary>Hint</summary>

A correct action with different wording fails, and a wrong action with a well-worded reply passes. For agents, grade the end state: was the refund created, for the right amount, on the right order?

</details>

**2. Your release gate says "pass if the score is at least last release's score". Identical runs vary by three points. What's the problem, and what do you change?**

<details><summary>Hint</summary>

The gate is deciding on noise. Measure the spread with repeated runs, fix the criterion before the run with that spread in mind, and track the must-never-break cases individually instead of inside an average.

</details>

**3. How do you calibrate an LLM judge before it gates anything?**

<details><summary>Hint</summary>

Have humans label a sample, write a rubric with checkable criteria, give the judge the evidence it needs, and measure agreement with the human labels per criterion. Improve the rubric or the context until agreement is acceptable, and check again when the judge's model changes.

</details>

**4. In pairwise comparisons, your judge prefers whichever answer it sees first. What is this, and how do you handle it?**

<details><summary>Hint</summary>

Position bias. Run each comparison in both orders and only count a preference that holds in both, or average the two.

</details>

**5. Your regression suite has passed at 100% for three months. Good news?**

<details><summary>Hint</summary>

Not necessarily. A saturated suite no longer tells versions apart. Add hard cases from recent traffic, check whether cases have leaked into prompts or examples, and cover new kinds of requests.

</details>
