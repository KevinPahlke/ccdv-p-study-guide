# Three sample questions

Independent practice questions in the style of the exam, taken from my practice exams. Not real exam questions. Not affiliated with or endorsed by Anthropic.

Each item names its domain. Read the scenario, pick your answer, then open the explanation: it says why the correct option fits and when each wrong option would have been right. For a method, see [How to read scenario questions](how-to-read-scenario-questions.md).

[Back to overview](README.md)

## Question 1 · Domain 7: Runtime Guardrails and Production Security

A car dealer group's sales chat puts its dealer margins and floor prices in the system prompt as background. Every price the assistant quotes comes from a pricing tool that already applies those floors, so no task needs the figures in the prompt. An output screen already holds replies that repeat passages of the system prompt word for word, and an input filter catches known extraction phrasings. Still, in one month, 12 replies told customers a model's floor price in other words. The 12 came from 12 different accounts, each with one new phrasing. Which change best addresses the cause?

- **A.** Take the confidential figures out of the system prompt, and keep them only where they are used
- **B.** Screen each reply for passages of the system prompt, and hold the replies that match
- **C.** Filter incoming messages for known extraction phrasings before they reach the model
- **D.** Throttle or block accounts that repeatedly try to draw out the hidden instructions

<details><summary>Answer and explanation</summary>

**Answer: A**

- **A** (correct): The pricing tool already applies the floors, so the figures in the prompt serve no task. What Claude never sees, it cannot repeat in any wording.
- **B** (not here): Fits when nothing checks replies for leaked prompt text. An output screen already does, and it misses a floor price told in other words.
- **C** (not here): Fits when attempts reuse known phrasings that nothing filters. A filter already runs, and each of the 12 used a new phrasing.
- **D** (not here): Fits when a few accounts keep trying. The 12 leaks came from 12 different accounts, one attempt each.

**Explanation.** The leaks are paraphrases, so a screen for word-for-word passages misses them, and each request used a new phrasing from a new account. The cause is simpler: the prompt holds figures no task needs, because the pricing tool already applies them. The docs say that if Claude doesn't need information to perform the task, don't include it. Monitoring comes first when the content has to stay; here it doesn't.

</details>

## Question 2 · Domain 4: Advanced Debugging and Incident Response

A city permit office's assistant guides applicants through building-permit forms over many turns, and one agent handles each conversation, without subagents. In some conversations, around turn 25, it tells applicants that a fee waiver they qualify for does not apply. The team replayed 50 captured conversations 20 times each and measured a failure rate of 3.1 percent; no fix exists yet. Every failing conversation holds an income statement that a read_document tool parsed around turn 4, and conversations without an upload never fail. The answer at turn 25 is a free-text explanation of the waiver rules, not a choice from fixed values. So far, the team has looked only at turn 25. What should the team do first?

- **A.** Replay the conversation from earlier steps, halving the range to the first wrong step
- **B.** Return the decision as structured output, with a schema that allows only fixed values
- **C.** Run the captured case many times, comparing the failure rate before the fix with after
- **D.** Write each subagent's task with a goal, an output format and clear limits

<details><summary>Answer and explanation</summary>

**Answer: A**

- **A** (correct): The error shows at turn 25, but every failure shares a document parsed around turn 4, so it may start much earlier. Halving the range finds the first wrong step.
- **B** (not here): Fits when the form of an answer varies between a fixed set of values. Here the answer is a free-text explanation, not a choice from fixed values.
- **C** (not here): Fits when there is only a single run, or a fix to compare against. Here the failure rate is already measured over 1,000 runs, and no fix exists yet.
- **D** (not here): Fits when a lead agent hands vague tasks to subagents. Here one agent handles each conversation.

**Explanation.** A multi-turn failure often starts before the turn where it shows. Every failure here shares an early event, the parsed income statement, yet the team has only looked at turn 25, so the first wrong step is still unknown. Replaying the conversation from different steps and halving the range finds it, for example an early tool result that later turns build on. There are no subagents, the answer is free text, and there is no fix yet whose effect could be compared.

</details>

## Question 3 · Domain 5: Evaluation Engineering and Quality Assurance

A university's student-services assistant writes summaries of advising sessions for staff, files course-change requests through a tool, and answers policy questions from retrieved handbook passages. The team scores the summaries with ROUGE, but only 6 percent of sessions have an adviser's note to compare with. Policy answers are checked for groundedness, and a nightly tagging job is scored with precision and recall against staff labels. A new prompt, which ran in shadow on a traffic slice the week before, went live for all traffic on Monday, the week registration opened, and the team compares this week's rates with last week's. Which two changes should the team make? (Select two.)

- **A.** Grade the session summaries with a calibrated judge on a rubric, on a random sample
- **B.** Run old and new at the same time, with random assignment and rules fixed first
- **C.** Compare extracted fields with human labels on a sample, using precision and recall
- **D.** Run the new prompt in shadow on a traffic slice before it serves all users
- **E.** Check policy answers for groundedness against the passages found for each one

<details><summary>Answer and explanation</summary>

**Answer: A and B**

- **A** (correct): Summaries are generated text, and ROUGE needs a reference that 94 percent of sessions lack. A calibrated judge with a rubric needs none.
- **B** (correct): This week against last week is a before and after comparison, and registration changed the mix. Only a test at the same time separates the prompt from the week.
- **C** (not here): Fits when extraction is scored by feel or by format. The tagging job is already scored with precision and recall.
- **D** (not here): Fits when a candidate has not met real traffic yet. This prompt already ran in shadow and now serves all traffic; shadow shows behavior, not which version serves students better.
- **E** (not here): Fits when policy answers have no check on their sources. These are already checked for groundedness.

**Explanation.** Two findings need two changes. The summaries are generation, and ROUGE needs a reference text that live traffic rarely has, so a calibrated judge with a rubric grades a random sample. And the prompt change is judged by this week against last week, while registration shifted the traffic; only old and new at the same time, split at random with rules fixed first, can tell them apart. Policy answers and the tagging job already have fitting metrics, and the prompt already had its shadow run before it went live.

</details>
