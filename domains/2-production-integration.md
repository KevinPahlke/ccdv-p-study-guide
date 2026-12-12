# Domain 2: Production Integration, Reliability, and Knowledge Grounding (20%)

About 12 of the 60 scored items, the heaviest domain. [Back to overview](../README.md)

## What this domain measures

The exam guide lists four skills. In short:

- **Reliability Engineering for Claude Services:** retries and backoff, circuit breakers, graceful degradation, and fallbacks across models, regions and platforms that tell a rate limit apart from a refusal and from a context-window stop, while respecting which features each platform supports.
- **Scale and Throughput Management:** rate-limit strategy, queues and backpressure, batch pipelines, quotas and isolation between tenants, capacity planning, and finding which limit actually binds.
- **Production MCP and Change Management:** running remote MCP servers with authentication, versioning tools and schemas, testing model migrations, keeping configuration consistent across platforms, versioning prompts, and rolling out changes with a way back.
- **Retrieval and Knowledge Grounding at Scale:** agentic search versus RAG, chunking and embeddings, hybrid search and reranking, citations, saying "I don't know", and diagnosing retrieval failures stage by stage.

## Decisions that keep coming back

- **Retry in one place only.** With backoff, jitter and a cap, honoring `retry-after`, and only for what is safe to repeat. If the SDK, your code and your queue all retry, one error becomes many attempts.
- **A timeout does not mean nothing happened.** A tool call that timed out may already have run. Actions with side effects need an idempotency key at the tool boundary.
- **Each kind of failure needs its own path.** An outage, a rate limit, a refusal and a length stop are different problems. A fallback target must also support every feature the request uses.
- **Find the binding limit before you act.** Requests, input tokens and output tokens are limited separately, and each limit has a different fix.
- **What nobody waits for doesn't share a path with what a person waits for.** Queue it, apply backpressure, or send it to the Message Batches API.
- **Tenant fairness is your job.** The provider's limits apply to your organization as a whole. Quotas per tenant are something you build, before the model call.
- **An MCP server is a dependency with a contract.** Tool definitions are part of the prompt, so changing a tool description changes your agent.
- **One change at a time, small slice first.** With abort criteria decided in advance and a switch back.
- **The answer can only be as good as what was retrieved.** Corpus size, freshness, question type and latency budget decide between agentic search and RAG.
- **Diagnose retrieval by stage.** The first question is always: was the right passage in the context at all?

## Official reading

- [Claude API errors](https://platform.claude.com/docs/en/api/errors) and [Rate limits](https://platform.claude.com/docs/en/api/rate-limits)
- [Stop reasons and fallback](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons) and [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Model IDs and versioning](https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions)
- [Remote MCP servers](https://platform.claude.com/docs/en/agents-and-tools/remote-mcp-servers)
- [Citations](https://platform.claude.com/docs/en/build-with-claude/citations) and [Search results](https://platform.claude.com/docs/en/build-with-claude/search-results)
- [Contextual retrieval](https://www.anthropic.com/engineering/contextual-retrieval) (Anthropic engineering)

## Check yourself

**1. During a short overload, your logs show each failed request attempted around twenty times. The SDK, your service code and your job queue each have their own retry logic. What's going on, and what do you change?**

<details><summary>Hint</summary>

Retries multiply across layers. Keep retries in one layer, with exponential backoff, jitter, a cap and a retry budget, and honor `retry-after`. Turn the others off.

</details>

**2. You fail over to a second platform during an outage. Some requests now fail there with a 400 error. What might explain it, and what should you have checked?**

<details><summary>Hint</summary>

The fallback target doesn't support a feature those requests use. Feature availability differs between the first-party API and the cloud platforms. Check parity per feature before you route traffic there, and keep refusals out of the outage path: a refusal is not an outage.

</details>

**3. You get 429 errors. How do you tell which limit is binding?**

<details><summary>Hint</summary>

The response headers report requests, input tokens and output tokens separately (`anthropic-ratelimit-requests-remaining`, `anthropic-ratelimit-input-tokens-remaining`, `anthropic-ratelimit-output-tokens-remaining` and their limits and reset times), and a 429 carries `retry-after`. The fix differs: smoothing requests, caching input, or shortening output.

</details>

**4. One large tenant's nightly import slows down live chat for every other tenant. Name two changes.**

<details><summary>Hint</summary>

Move work nobody waits for off the live path (a queue with backpressure, or the Message Batches API at half the price). And enforce per-tenant quotas in your own application before the model call, because the provider's limits apply to your organization, not to each tenant.

</details>

**5. A RAG answer is wrong. What do you ask first, and what are the stages you check?**

<details><summary>Hint</summary>

First: was the right passage in the context? If not, the problem is retrieval: the query, chunking, embeddings, hybrid search, reranking or the number of results. If it was there, the problem is generation: instructions, grounding, citations. You can only tell if each stage is logged.

</details>
