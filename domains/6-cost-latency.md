# Domain 6: Cost and Latency Optimization at Scale (8%)

About 5 of the 60 scored items. [Back to overview](../README.md)

## What this domain measures

The exam guide lists two skills. In short:

- **Cost Architecture at Scale:** cost models and forecasts from usage data, routing and cascades across the Claude model family, caching strategy and cache diagnostics, batch versus real-time economics, and enforcing budgets per tenant.
- **Latency Engineering:** analyzing a latency profile against a target, telling time to first token apart from total latency, and using streaming, parallel tool execution, cache checkpoints and effort levels.

## Decisions that keep coming back

- **Model cost per task type, from its drivers:** volume, model turns per task, tokens by type, price by type. Calibrate the model against the invoice. A forecast shifts volume and mix, not an average.
- **A cheaper model only saves money under conditions.** Route by task type before the conversation starts, escalate on a checkable signal, and count cost per resolved task, not per call.
- **What can wait goes to batch.** The Message Batches API costs half the standard price; most batches finish within an hour, and results are available after 24 hours at the latest.
- **Tenant budgets are enforced in your application,** before the model call.
- **Caching strategy means ordering the prompt by how often each part changes,** placing a checkpoint at each stable boundary, and choosing the cache duration (5 minutes or 1 hour) from the gaps you measure between requests.
- **Break latency down before you fix it:** time to first token, number of model turns, time spent in tools, output speed. Then use the lever for that part. Fast mode raises output speed only.

## Official reading

- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) and [Choosing the right model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting)
- [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) and [Per-message effort](https://platform.claude.com/docs/en/build-with-claude/effort-per-message)
- [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming) and [Parallel tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use)

## Check yourself

**1. You moved a ticket type to a smaller model. Cost per call fell by 70%, but the total bill for that type went up. How can that be?**

<details><summary>Hint</summary>

More turns per ticket, more retries, more escalations to the larger model, or fewer tickets resolved. That's why you measure cost per resolved task, not per call.

</details>

**2. In your agent loop, only a small share of input tokens are cache reads. Where do you look?**

<details><summary>Hint</summary>

Something early in the prefix changes between requests (a timestamp, a reordered tool list, unsorted JSON), a breakpoint is missing, or the cache duration is shorter than the gaps between requests. The prefix order is tools, then system, then messages. Cache diagnostics can name the reason for a miss.

</details>

**3. Which of these belong in the Message Batches API: live chat replies, a nightly summary of all tickets, an eval run before a release, a backfill of tags for last year's tickets?**

<details><summary>Hint</summary>

Everything nobody waits for in real time: the nightly summary, the eval run (if it can wait for results) and the backfill. Live chat stays on the standard path.

</details>

**4. Users say the assistant "feels slow", although total response time meets the target. Which number do you look at, and which levers help?**

<details><summary>Hint</summary>

Time to first token. Streaming shows text as soon as it arrives; caching a long stable prefix shortens the time before the first token.

</details>

**5. A response takes 12 seconds: 1 second to the first token, three independent tool calls one after another at 2 seconds each, then 5 seconds of output. Which lever fits which part?**

<details><summary>Hint</summary>

Run the independent tools in parallel (about 6 seconds down to about 2). For the output time: a lower effort level, a shorter answer, or fast mode on a supported model. Streaming changes how the wait feels, not its length.

</details>
