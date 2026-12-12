# Domain 7: Runtime Guardrails and Production Security (11%)

About 7 of the 60 scored items. [Back to overview](../README.md)

## What this domain measures

The exam guide lists three skills. In short:

- **Runtime Guardrail Systems:** layered guardrails matched to an agent's risk profile: input and output filters, PII redaction, policy enforcement in hooks, preventing destructive actions, sandboxing, approval gates, refusal handling, deterministic enforcement for irreversible actions, and tuning false positives and false negatives.
- **Threat Defense and Adversarial Testing for Agentic Systems:** prompt injection, tool and memory poisoning, data exfiltration, unsafe autonomy, and the high-risk combination of private data, untrusted input and external communication; defense in depth, red-team design and secure MCP configuration, with reference to the OWASP Top 10 for LLM Applications and the NIST AI Risk Management Framework and its Generative AI Profile.
- **Identity, Secrets, and Audit at Scale:** agent identity, workload identity federation instead of static API keys, secrets management, least-privilege tool permissions, and audit logs of security-relevant actions.

## Decisions that keep coming back

- **Each guardrail layer catches a different kind of failure, and none may depend on the model behaving.** Place them by risk profile at four points: input, tool call, execution environment, output.
- **What must never happen is checked by fixed code before the action,** whatever the model wants. A classifier only decides the gray zone, and you tune its threshold on measured error rates.
- **Private data, untrusted content and a way out: don't let security depend on the prompt.** Break at least one of the three sides with a fixed rule.
- **Everything that enters the context has an origin:** tool descriptions, tool results, memory. Check it on entry, limit who can write to memory, and know every path by which data can leave.
- **A red-team exercise is an experiment** with a goal, a scope and a measurable result. Attack the paths your agent really has, judge by the end state which layer held, and turn every hit into a regression case.
- **Each agent gets its own identity** with short-lived credentials and only the permissions it needs. Security-relevant actions go to an audit log the agent can't change.

## Official reading

- [Mitigate jailbreaks and prompt injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks) and [Reduce prompt leak](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-prompt-leak)
- [Secure your Managed Agents deployment](https://platform.claude.com/docs/en/managed-agents/secure-deployment), [Security risks and sandbox boundaries](https://platform.claude.com/docs/en/managed-agents/secure-deployment-risks) and [Permission policies](https://platform.claude.com/docs/en/managed-agents/permission-policies)
- [Securely deploying AI agents](https://code.claude.com/docs/en/agent-sdk/secure-deployment), [Configure permissions](https://code.claude.com/docs/en/agent-sdk/permissions) and [Hooks](https://code.claude.com/docs/en/agent-sdk/hooks) (Agent SDK)
- [Making Claude Code safer with sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing) (Anthropic engineering)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) and its [Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)

## Check yourself

**1. The system prompt says "never refund more than $500". Why is that not a guardrail?**

<details><summary>Hint</summary>

Model behavior is not a security control. The limit belongs in the code that executes the refund tool, checked before the action, and the tool should fail closed when the check can't run.

</details>

**2. Your PII filter on outgoing replies blocks 8% of legitimate messages. What do you tune, and with what data?**

<details><summary>Hint</summary>

The classifier's threshold, on a labeled set of replies, measuring false positives and false negatives and weighing what each error costs. Cases that are absolute go to deterministic rules; the classifier handles the gray zone.

</details>

**3. Name the three sides of the high-risk combination and one fixed rule that breaks each.**

<details><summary>Hint</summary>

Private data: scope each lookup to the verified user. Untrusted input: keep the agent that reads it away from sensitive tools. External communication: an allowlist for links, images and outgoing requests.

</details>

**4. A third-party MCP server ships an update in which a tool description now contains instructions for the model. Which threat is this, and which controls help?**

<details><summary>Hint</summary>

Tool poisoning. Allowlist MCP servers, pin and review tool definitions before an update goes live, and treat descriptions as input with an origin, not as trusted instructions.

</details>

**5. Five agents share one long-lived API key from an environment file. What's wrong with that?**

<details><summary>Hint</summary>

No agent has its own identity, so permissions can't be narrowed per agent, rotation is hard, and the audit log can't tell agents apart. Give each agent its own identity with short-lived credentials (workload identity federation instead of static keys), scoped permissions, and an audit log outside its control.

</details>
