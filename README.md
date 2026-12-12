# CCDV-P study guide

A free, independent study guide for Anthropic's **Claude Certified Developer – Professional** exam (exam code CCDV-P).

It maps each of the eight exam domains to the official Claude documentation, names the decisions each domain keeps asking you to make, and gives you self-check questions so you can find your gaps before the exam does.

> Independent study material. Not affiliated with or endorsed by Anthropic. This repository contains no real exam questions, and please don't add any.

## Who can take the exam

According to Pearson VUE, the Claude certifications are open to organizations in the Claude Partner Network. You register through the Anthropic Partner Academy with your company credentials, and Pearson VUE delivers the exam ([Pearson VUE, page updated 2026-12-10](https://www.pearsonvue.com/us/en/anthropic.html)).

If your company is not a partner, the guide still works as a map of what running Claude in production involves.

## The exam at a glance

Source: the CCDV-P exam guide, version 1.0, effective November 2026. Anthropic can change the guide without notice, so check the current version before you book.

| | |
|---|---|
| Exam code | CCDV-P |
| Items | 70: 60 scored, 10 unscored (you can't tell which) |
| Format | Scenario-based multiple choice and multiple response; each item says how many answers to select |
| Time | 120 minutes, about 100 seconds per item |
| Delivery | Proctored, online and/or at a test center, per program policy |
| Prerequisites | None. The Foundations certification (CCDV-F) is recommended, and its scope is assumed knowledge |
| Passing score | 720 on a scale of 100 to 1,000 |
| Fee | $175 USD |
| Valid for | 12 months from the award date |
| Score report | Pass/fail, scaled score, percent correct by domain |

## The eight domains

The last column is my own arithmetic: weight times 60 scored items, rounded.

| # | Domain | Weight | Scored items (approx.) | Study page |
|---|---|---|---|---|
| 1 | Advanced Agent Architecture and Orchestration | 17% | 10 | [Domain 1](domains/1-agent-architecture.md) |
| 2 | Production Integration, Reliability, and Knowledge Grounding | 20% | 12 | [Domain 2](domains/2-production-integration.md) |
| 3 | Observability and Production Monitoring | 12% | 7 | [Domain 3](domains/3-observability.md) |
| 4 | Advanced Debugging and Incident Response | 10% | 6 | [Domain 4](domains/4-debugging-incident-response.md) |
| 5 | Evaluation Engineering and Quality Assurance | 12% | 7 | [Domain 5](domains/5-evaluation.md) |
| 6 | Cost and Latency Optimization at Scale | 8% | 5 | [Domain 6](domains/6-cost-latency.md) |
| 7 | Runtime Guardrails and Production Security | 11% | 7 | [Domain 7](domains/7-guardrails-security.md) |
| 8 | Agent Fleet Operations for Software Delivery | 10% | 6 | [Domain 8](domains/8-agent-fleet-operations.md) |

## How to use this guide

1. **Read the official exam guide in full.** It lists the skills per domain and has its own sample questions with rationales.
2. **Go domain by domain, heaviest first.** Each page has the same four parts: what the domain measures, the decisions it keeps coming back to, the official reading, and self-check questions.
3. **Answer each self-check question before you open the hint.** Out loud or in writing. If you can't name the reason, read the linked docs again.
4. **Learn how the questions are built.** [How to read scenario questions](how-to-read-scenario-questions.md) explains the three parts of an item and the four kinds of wrong answers.
5. **Try the [sample questions](sample-questions.md)**, then follow the [four-week study plan](study-plan.md) or adapt it.

## What's in this repository

| File | What it is |
|---|---|
| [domains/](domains/) | One page per exam domain |
| [how-to-read-scenario-questions.md](how-to-read-scenario-questions.md) | A method for long scenario items |
| [sample-questions.md](sample-questions.md) | Three practice questions in exam style, every option explained |
| [study-plan.md](study-plan.md) | Four weeks, weighted by domain |

## Want more practice?

I also made two paid, independent prep products on Udemy:

- **[Video course](https://www.udemy.com/course/claude-certified-developer-professional-ccdv-p-exam-prep/?referralCode=5C1F68FDAB0D191AFAEF):** all eight domains in 58 short lessons, a quiz after each domain and two full-length practice exams.
- **[Three practice exams](https://www.udemy.com/course/claude-certified-developer-professional-3-practice-exams/?referralCode=FC4CCB8BE322FDB37FA0):** 210 questions, each answer option explained.

Free articles on my site: [what the exam covers](https://skillsnothype.com/exam-guide/) and [three sample questions](https://skillsnothype.com/sample-questions/).

## Found something outdated?

The Claude docs change often. If a link breaks or a statement no longer matches the docs, please open an issue with the link to the current doc page. Don't post real exam questions or recalled exam content, in issues or anywhere else here.

## About

Maintained by Kevin Pahlke. Written with AI assistance; the facts were checked against the exam guide (version 1.0) and Anthropic's documentation as of December 2026.

Text licensed under [CC BY-NC 4.0](LICENSE).
