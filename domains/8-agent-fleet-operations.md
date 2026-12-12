# Domain 8: Agent Fleet Operations for Software Delivery (10%)

About 6 of the 60 scored items. [Back to overview](../README.md)

## What this domain measures

The exam guide lists four skills. In short:

- **Parallel Agent Orchestration for Engineering Work:** fanning out large engineering tasks to parallel agents on isolated worktrees, splitting the work, merge and conflict strategy, and diagnosing failures across the fleet from telemetry.
- **Verification and AI Code Review Operations:** review in pipelines where generation outpaces review, introducing AI code review in shadow mode, calibrating it against human review before it gates merges, and designing human oversight.
- **Unattended and Event-Driven Agent Operations:** agents that run toward goals, on schedules or in response to events such as CI incidents, with checkpoints, notifications and escalation.
- **Organization-Wide Coding Agent Configuration:** managed settings and policies, MCP allowlists, telemetry, gateway routing, and a quality and safety bar for prompts, Skills and MCP servers shared across teams.

## Decisions that keep coming back

- **Worktrees stop parallel agents from overwriting each other's files, not their results from colliding at merge.** How you split the task and in which order you merge decide that.
- **A new AI reviewer runs in shadow first,** without deciding anything. Only once you've measured how often it agrees with human reviews, per area of the code, may it block a merge. Approving risky changes stays with a person.
- **Unattended doesn't mean uncontrolled.** A run needs a checkable goal it can't move, narrow permissions, a cap and checkpoints, and it ends with a person (for example a pull request), not in the main branch.
- **A policy only works on the sessions it reaches.** Choose how it's delivered to fit sign-in, gateway and device, check on every machine and in CI that it arrived, and enforce allowlists where users can't extend them. Managed settings take precedence over user and project settings.
- **A bug in a shared asset hits the whole fleet at once** and is invisible in any single session. Find it in telemetry across all sessions, broken down by plugin, Skill and version; prevent it with a bar before sharing and a staged rollout.

## Official reading

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees), [Create custom subagents](https://code.claude.com/docs/en/sub-agents) and [Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams)
- [Code Review](https://code.claude.com/docs/en/code-review)
- [Run Claude Code programmatically](https://code.claude.com/docs/en/headless), [Run prompts on a schedule](https://code.claude.com/docs/en/scheduled-tasks) and [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions)
- [Settings files and precedence](https://code.claude.com/docs/en/settings) and [Control MCP server access for your organization](https://code.claude.com/docs/en/managed-mcp)
- [Roll out an LLM gateway for your organization](https://code.claude.com/docs/en/llm-gateway-rollout)
- [Monitoring](https://code.claude.com/docs/en/monitoring-usage) and [Manage costs effectively](https://code.claude.com/docs/en/costs)

## Check yourself

**1. Five agents worked in separate worktrees, and each branch passed its tests. After merging all five, main fails. Why, and what prevents it next time?**

<details><summary>Hint</summary>

Worktrees isolate files, not meaning: two changes can each be correct and still conflict together. Split tasks along module boundaries, merge in a planned order, and run the tests again after each merge.

</details>

**2. When should an AI reviewer be allowed to block merges?**

<details><summary>Hint</summary>

After a shadow period in which its findings were compared with human reviews, per area of the code, and agreement was measured and acceptable. Risky changes still need a human approval.

</details>

**3. A nightly agent gets the instruction "fix the flaky tests until CI is green". What's missing?**

<details><summary>Hint</summary>

A goal the agent can't move: it could skip or delete tests to turn CI green. Define a checkable goal, narrow its permissions, cap time and cost, keep checkpoints, and end with a pull request for a person.

</details>

**4. Your MCP allowlist lives in the project settings, and a developer adds another server in their user settings. Where should the allowlist live instead?**

<details><summary>Hint</summary>

In managed settings, which apply above user and project settings, so users can't extend the list. Then verify that the managed configuration actually reached every machine and the CI runners.

</details>

**5. After a shared Skill was updated, token use across the company rose by 30%, but no developer noticed anything in their own sessions. How do you find this kind of problem, and how do you prevent it?**

<details><summary>Hint</summary>

Fleet telemetry from all sessions (Claude Code can export OpenTelemetry metrics), broken down by Skill, plugin and version. Prevent it with a review bar before an asset is shared and a staged rollout of new versions.

</details>
