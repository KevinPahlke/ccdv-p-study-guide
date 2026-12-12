# Domain 3: Observability and Production Monitoring (12%)

About 7 of the 60 scored items. [Back to overview](../README.md)

## What this domain measures

The exam guide lists three skills. In short:

- **Telemetry and Instrumentation:** distributed traces for agent loops and tool calls, token and cost metrics, cache diagnostics, structured log events, and what content you capture under privacy rules such as zero data retention.
- **Production Monitoring and Alerting:** SLIs and SLOs for LLM-backed services, alerts and dashboards (including token and cost data), and detecting quality drift, regressions and unusual usage, also after model updates.
- **Trace Analysis at Scale:** sampling, aggregation and failure cohorts to find problems that no single trace shows.

## Decisions that keep coming back

- **One task is one trace.** Only when model requests and tool calls hang under a shared parent span can you see which step caused the delay or the error.
- **Cost depends on the type of token, not just the count.** Measure uncached input, cache writes, cache reads and output per request. Write one structured event per request that ties it to a prompt version, a tenant and a trace.
- **Zero data retention covers what Anthropic keeps.** It applies after the response, and only to eligible features. What your own telemetry stores is your decision and your responsibility.
- **Measure what the customer experiences, against a target.** Page someone only when that target is at risk. Error codes are causes for a dashboard, not alerts.
- **Quality rarely breaks; it drifts.** You only see it if behavior is tracked as a metric and compared with a baseline, per model version and per segment.
- **One trace explains one case.** Whether it's a pattern, how big it is and what the cases share only shows across many traces, and only if your sampling kept the right ones.

## Official reading

- [OpenTelemetry tracing for the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry) and the [span reference](https://platform.claude.com/docs/en/api/opentelemetry/spans)
- [Cache diagnostics](https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics)
- [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api)
- [Observability with OpenTelemetry](https://code.claude.com/docs/en/agent-sdk/observability) (Agent SDK) and [Monitoring](https://code.claude.com/docs/en/monitoring-usage) (Claude Code)
- [Inspect sessions and track usage](https://platform.claude.com/docs/en/managed-agents/session-observability) (Managed Agents)
- [A postmortem of three recent issues](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues) (Anthropic engineering)

## Check yourself

**1. The 95th percentile latency doubled last week, but every trace you open looks normal. What do you do?**

<details><summary>Hint</summary>

Stop reading single traces and aggregate. Group slow requests by attributes such as model, tool, tenant, prompt version and cache hit, and compare that cohort with fast requests. First make sure your sampling kept the slow traces at all.

</details>

**2. Which token counts do you need per request to explain the monthly bill?**

<details><summary>Hint</summary>

Uncached input, cache writes, cache reads and output. The `usage` object of each response reports them separately, and each type has its own price. Tie every event to the model, the prompt version, the tenant and the trace.

</details>

**3. Your team wants a page for every overloaded (529) error. What would you set up instead?**

<details><summary>Hint</summary>

An SLI tied to what customers experience, for example the share of requests answered successfully within a time limit, with an SLO and alerts on how fast the error budget burns. Error codes go on a dashboard to help diagnose.

</details>

**4. After a model update nothing errors, but answers got shorter and escalations rose. How could you have caught it earlier?**

<details><summary>Hint</summary>

Track behavior as metrics, such as answer length, escalation rate, refusal rate and citation rate, per model version and segment, and compare against the baseline from before the update.

</details>

**5. Your organization uses zero data retention. Does that decide whether prompts may appear in your own tracing backend?**

<details><summary>Hint</summary>

No. Zero data retention is about what Anthropic keeps after the response. What your telemetry captures is a separate decision under your own privacy obligations, so configure content capture on purpose, for example off by default or with redaction.

</details>
