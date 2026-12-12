# Domain 1: Advanced Agent Architecture and Orchestration (17%)

About 10 of the 60 scored items. [Back to overview](../README.md)

## What this domain measures

The exam guide lists four skills. In short:

- **Multi-Agent Orchestration:** supervisor and worker setups, parallel subagents, where to draw context boundaries, how agents talk to each other, and where a human approves.
- **Durable Execution and State Management:** agents that run for hours or days and must survive an interruption, a restart or a model version change.
- **Architecture Selection at Scale:** using production data on cost, reliability and quality to move a running system between fixed workflows and agents, and choosing the harness and shared standards a team adopts.
- **Context and Memory Architecture:** what to do when a long-running agent nears its context limit or cost ceiling: compaction, context editing, persistent memory, cache-safe instruction changes, and keeping large tool catalogs out of the context.

## Decisions that keep coming back

- **Workflow or agent is a decision per task type.** Use the simplest pattern that solves each type. The production data for that type tells you when it should move from an agent to a fixed workflow, or back.
- **A supervisor is only as good as its brief.** Each worker needs a clear task, a limit on how far it fans out, and a result format that says what it could not find.
- **Isolation is a boundary you draw.** A worker gets the context and tools for its task and nothing else. Approval belongs to the action, not to what another agent tells it.
- **State does not live in the process.** Decide where the conversation, the files and the case state are kept, and from which point the agent resumes.
- **Model changes need a plan for work in flight.** Running work either finishes on the version it started with, or hands over through a state that does not depend on any version.
- **Context is a budget.** For each kind of content, decide whether it is summarized, cleared, moved out to memory, or loaded only when needed. Change instructions by appending, not by editing the start of the prompt.
- **Memory is data you operate.** Scope it, date it, check it, let it expire. What a system of record already holds is looked up, not remembered.
- **Pick the harness by who runs the loop and holds the state.** Build what every agent needs once, versioned and visible to the team.

## Official reading

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic engineering)
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) (Managed Agents)
- [How the agent loop works](https://code.claude.com/docs/en/agent-sdk/agent-loop), [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents) and [Work with sessions](https://code.claude.com/docs/en/agent-sdk/sessions) (Agent SDK)
- [Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing)
- [Mid-conversation system messages and tool changes](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages)
- [Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) and [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)

## Check yourself

**1. Your agent handles one ticket type with the same three steps in almost every case. What does that suggest, and what do you check before you change anything?**

<details><summary>Hint</summary>

It is a candidate for a fixed workflow: cheaper, faster and easier to test. Check the data for that type first: success rate, cost per ticket, and how often a case leaves the usual path. The move is a decision for that type, not for the whole system.

</details>

**2. A supervisor sends work to five subagents. The results overlap and some parts are missing. Where do you look first?**

<details><summary>Hint</summary>

At the brief each subagent received: the task, its boundaries, the expected output, and how many subagents the supervisor started. Vague tasks lead to duplicated work and gaps. Results should also say what the subagent could not find.

</details>

**3. Why shouldn't the subagent that reads customer emails also hold the refund tool?**

<details><summary>Hint</summary>

The emails are untrusted input. Isolation limits what an injected instruction can reach. If a refund is needed, the request goes through a tool whose own checks and approval decide, not through a message from another agent.

</details>

**4. An agent that runs for days must survive a deploy that also changes the model version. Name two acceptable strategies and one that fails.**

<details><summary>Hint</summary>

Acceptable: let work in flight finish on the pinned version it started with, or write a checkpoint that does not depend on a version (case state, files, a summary) and resume in a new session from it. Fails: keeping the conversation only in the memory of the running process.

</details>

**5. A long session nears its context limit, and the agent has a catalog of several hundred tools. Name four levers and what each one is for.**

<details><summary>Hint</summary>

Compaction summarizes older turns. Context editing clears old tool results. Memory moves facts out of the context so the agent can look them up later. Tool search loads tool definitions only when they are needed. And when instructions change mid-session, append them instead of editing the system prompt, so the cached prefix stays valid.

</details>
