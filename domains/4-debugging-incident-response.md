# Domain 4: Advanced Debugging and Incident Response (10%)

About 6 of the 60 scored items. [Back to overview](../README.md)

## What this domain measures

The exam guide lists two skills. In short:

- **Complex Failure Diagnosis:** multi-turn, multi-agent and non-deterministic failures, finding whether a problem started in the model's output, the agent harness, a tool or the data, with refusals and retrieval failures as failure classes of their own.
- **Incident Response and Learning Loops:** triage, mitigation, rollback and communication during an outage or quality regression, and turning the incident into regression evals, monitoring and postmortem findings.

## Decisions that keep coming back

- **Find the origin first, then change something.** Model output, harness, tool or data: the trace shows it at the handoffs between them, not in the final answer.
- **Look for the first wrong step, not the visible one.** In failures across many turns, agents or runs, check the handoffs and measure a failure rate over many runs.
- **Some failures arrive as successful responses.** Refusals and grounding failures return normally. You only find their cause if you count them as classes of their own and break each one down by its own features.
- **In an incident, limit the damage first.** Go back to the last good state and say what you know. Look for the cause afterwards, from preserved evidence.
- **An incident is closed when it leaves three things behind:** findings with actions, a regression case that fails without the fix, and a signal that shows the problem earlier next time.

## Official reading

- [Claude API errors](https://platform.claude.com/docs/en/api/errors)
- [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
- [Troubleshooting tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use)
- [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- [Inspect sessions and track usage](https://platform.claude.com/docs/en/managed-agents/session-observability) (Managed Agents)
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) and [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (Anthropic engineering)
- [A postmortem of three recent issues](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues)

## Check yourself

**1. A developer reran a failing conversation once, it worked, and they call it fixed. Why is that not evidence?**

<details><summary>Hint</summary>

The system is non-deterministic. One good run says little. Measure the failure rate over many runs of the captured case, before and after the change.

</details>

**2. The agent told a customer the wrong delivery date. How do you tell whether the model or the tool is at fault?**

<details><summary>Hint</summary>

Look at the handoff. If the tool returned the right date and the answer states another, the problem is in the model's output or the prompt. If the tool already returned the wrong date, look at the tool or its data.

</details>

**3. Your error rate is flat, yet complaints are rising. Which two failure classes can hide inside "successful" responses?**

<details><summary>Hint</summary>

Refusals, which come back with their own stop reason (`refusal`) or as a polite decline in the text, and grounding failures: fluent answers that the retrieved sources don't support. Count both separately.

</details>

**4. A prompt change went live an hour ago, and the agent is now approving refunds it shouldn't. Put these in order: root cause, rollback, postmortem, telling stakeholders, saving traces.**

<details><summary>Hint</summary>

Roll back (or pause the refund tool) to stop the damage, tell stakeholders what you know, make sure the traces and versions are preserved, then find the root cause, then write the postmortem.

</details>

**5. What should a finished postmortem leave behind besides the document?**

<details><summary>Hint</summary>

Actions with owners, a regression eval case that fails without the fix, and a monitoring signal that would have caught the problem earlier.

</details>
