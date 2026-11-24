# Chapter 14: AI in support

[Back to the plan](../README.md) | Previous: [Chapter 13](../13_python_and_automation/README.md) | Next: [Chapter 15 - Support operations and leadership](../15_support_ops_and_leadership/README.md)

## Goal

By the end of this chapter you can talk credibly about how AI is used in support in 2026: triage, response drafting, knowledge retrieval (RAG), AI agents that resolve tickets, and the evals and guardrails that keep them safe. You'll have at least one story of using AI in your own work.

## Why it matters

This is the biggest change in senior support posts since 2024.

- OpenAI: "Proactively identify and implement opportunities to scale support operations by leveraging automation and advancements in AI technologies."
- Cogent: "Hands-on experience applying AI to support work, such as AI-assisted triage, response drafting, or self-serve deflection."
- Rad AI: "Partner with our automation and AI workstream to design, test and roll out triage, classification and self-service tooling."
- Palo Alto Networks: "translate complex troubleshooting steps into structured markdown guides and deterministic tool definitions for AI execution".
- Figma, Runway, Dust: whole roles that build AI support agents with "guardrails, fallback paths", "evals with real test suites and pass/fail rubrics", "containment, deflection, CSAT, routing accuracy".

You don't need to be an ML engineer. You need to **use AI well, measure it, and know where it fails**.

## Time plan (2 hours)

| Step | Minutes |
|---|---|
| Where AI fits in support | 20 |
| Concepts: LLMs, RAG, agents, tools | 25 |
| Evals, metrics, guardrails | 25 |
| Write your AI story | 20 |
| AI drills and interview questions | 30 |

## The big picture: where AI fits

```mermaid
flowchart LR
    C["Customer question"] --> S["Self-service<br/>AI answers from KB,<br/>help centre search"]
    S -- "resolved" --> D["Deflected / contained"]
    S -- "not resolved" --> T["Ticket created"]
    T --> TR["AI triage<br/>category, priority,<br/>language, sentiment, routing"]
    TR --> A["Human agent<br/>with AI copilot:<br/>summary, similar tickets,<br/>draft reply, next steps"]
    A --> E["Escalation<br/>AI-built case summary<br/>and evidence pack"]
    A --> K["Knowledge loop<br/>AI drafts KB article<br/>from resolved ticket"]
    K --> S
    M["Monitoring<br/>AI spots ticket spikes,<br/>clusters new issues"] -.-> T
```

## Key concepts in plain English

| Concept | Plain English |
|---|---|
| LLM | A model that predicts text. Very good at language, summarising and classifying. Can be confidently wrong. |
| Prompt | The instructions and context you give the model. |
| Context window | How much text the model can read at once. |
| Hallucination | A fluent, wrong answer. The main risk in support. |
| RAG (retrieval-augmented generation) | Search your KB and docs first, put the best passages into the prompt, ask the model to answer only from them and cite them. |
| Embeddings / vector search | Turning text into numbers so you can find passages with similar meaning, not just matching words. |
| Tool use / function calling | The model can call defined functions: look up a tenant, check SSO status, query an API. |
| Agent | A model that plans, calls tools in steps, and decides what to do next. |
| MCP (Model Context Protocol) | An open standard for connecting AI assistants to tools and data sources (Jira, Datadog, databases). |
| Guardrails | Rules and checks around the model: what it may do, what it must never say, when to hand off to a human. |
| Evals | Test sets with expected outcomes, used to measure an AI system before and after every change. |
| Human in the loop | A human approves before anything risky happens (refunds, data changes, sending to a customer). |

**How RAG works**

```mermaid
sequenceDiagram
    participant U as Customer
    participant B as Support bot
    participant K as KB search (vector + keyword)
    participant L as LLM
    U->>B: "SSO fails with 'audience restriction'"
    B->>K: search
    K-->>B: 3 best KB passages
    B->>L: instructions + passages + question
    L-->>B: answer citing KB article 1123
    B->>B: guardrail checks: cited? confident? no PII?
    B-->>U: answer + link, or hand off to a human
```

Why support engineers matter here: **RAG is only as good as the knowledge base**. Outdated, duplicated or vague articles produce wrong answers. Senior support owns that content.

**Support metrics for AI**

| Metric | Means | Watch out for |
|---|---|---|
| Deflection rate | Questions answered without a ticket | Users who gave up count as "deflected" |
| Containment / resolution rate | Conversations the AI fully resolved | Confirm with follow-up: did they come back? |
| Escalation accuracy | AI handed off when it should have | Too few handoffs = frustrated customers |
| Routing / triage accuracy | Correct queue, priority, category | Measure against human labels |
| CSAT on AI conversations | Satisfaction | Low response rates |
| Hallucination / wrong-answer rate | From reviews and evals | Needs regular sampling |
| Time saved per agent | Handle time with vs without copilot | Quality must not drop |
| Cost per resolution | Model costs vs human costs | Long agent loops get expensive |

**Guardrails for support AI**

- Answer only from approved sources; say "I don't know" and hand off otherwise.
- **Never** take irreversible or money-related actions without a human or strict rules (refunds, deletions, seat changes).
- Detect and hand off: anger, legal or security topics, outages, VIP accounts, repeated failure.
- Protect data: no PII in prompts beyond what's needed, tenant isolation for retrieval (never retrieve another customer's data), logging and audit.
- Version prompts and knowledge; test changes with evals before release; roll back if metrics drop.

**Evals in plain English**

1. Collect 100-300 real tickets with the correct outcome (category, the right answer, should it escalate?).
2. Run the AI system on them. Score automatically where possible, with a rubric and human review where not.
3. Change one thing (prompt, model, KB article). Run again. Compare.
4. Add every real failure to the test set so it never comes back. (Your QA background is directly relevant: evals are regression tests for AI.)

## Using AI in your own work (and saying so)

| Task | How you use AI | What you still check |
|---|---|---|
| Understanding a long ticket thread | Summarise, list open questions | Facts against the source |
| Writing SQL or log queries | Draft, then explain each part | Run on a small range, sanity-check counts |
| Reading unfamiliar code | Explain a function or stack trace | Confirm with the engineer |
| Customer replies | Draft in the right tone | Accuracy, promises, PII |
| Postmortems and KB articles | First draft from the timeline | Blameless language, correctness |
| Scripts and automation | Generate, review, test | Security, edge cases, dry-run |
| Trend analysis | Cluster ticket subjects, find new issues | Sample real tickets behind each cluster |

## Your AI story (write it now)

Pick one real example. If you don't have one, build one this week: it's worth it.

> "Our L2 team spent a lot of time categorising and routing about 300 tickets a day, and about 15% went to the wrong queue. I built a prototype that sends each new ticket's subject and first message to an LLM with our category list and examples, and returns category, priority and a one-line summary into a Zendesk field. I tested it on 500 historic tickets labelled by the team: 91% matched the human label, against 85% for manual routing. We ran it in suggestion mode for two weeks, so agents could accept or correct it, then made it automatic for the 6 highest-accuracy categories. Misroutes dropped to about 6%. Every correction goes into the test set."

The details that make it senior: a baseline, an eval set, a careful rollout (suggestion mode first), a metric, and a feedback loop.

## Practise with your AI assistant

1. **AI strategy interview.**

   ```text
   You are a Director of Support at a Bay Area SaaS company planning AI in
   support. Interview me as a candidate for Senior Escalation Engineer. Ask how I
   would introduce AI triage and an AI support agent: where to start, how to
   measure it, which guardrails, how to handle wrong answers, what happens to the
   knowledge base, how to bring the team along. Push back on hype. Score me on
   practicality and measurement.
   ```

2. **Build a mini eval.** "Here are 20 of our ticket subjects with the correct category (paste or invent). Classify them with a prompt I write. Then show me accuracy, the confusion between categories, and suggest one prompt change. Run it again and compare."
3. **Bad answer post-mortem.** "Our support bot told a customer that SSO certificates rotate automatically, which is false, and they got locked out. Help me run a blameless review: what failed (retrieval, KB content, prompt, guardrail, handoff) and what fixes and evals we'd add."
4. **Runbook for an AI agent.** "Turn this troubleshooting runbook into structured steps and tool definitions an AI agent could follow safely: (paste a runbook). Mark the steps that need human approval."

## Interview questions and answers

<details>
<summary>1. "How have you used AI in your support work?"</summary>

Tell your AI story with a baseline, a measurement and a result. Add day-to-day uses: summarising long threads, drafting SQL and log queries that you then verify, explaining unfamiliar code, drafting customer replies and KB articles. Always say what you check by hand.
</details>

<details>
<summary>2. "How would you introduce an AI support agent safely?"</summary>

"Start with the knowledge base: clean, current, structured articles, because the agent will only be as good as its sources. Pick a narrow, high-volume, low-risk set of questions. Build an eval set from real tickets with known right answers and escalation decisions. Launch in shadow or suggestion mode, then for a slice of traffic, with clear handoff rules: low confidence, anger, security, billing actions, VIP accounts. Measure resolution confirmed by no repeat contact, CSAT, escalation accuracy and wrong-answer rate from weekly reviews. Expand only when the numbers hold. Every failure becomes a new eval case."
</details>

<details>
<summary>3. "What is RAG and why does it matter for support?"</summary>

"Retrieval-augmented generation: search the knowledge base for relevant passages, give them to the model, and have it answer only from them, with citations. It reduces hallucinations and keeps answers current without retraining. It also means the quality of the KB decides the quality of the AI, which makes knowledge management a core support job."
</details>

<details>
<summary>4. "What are the risks of AI in support?"</summary>

"Confident wrong answers; actions taken without the right checks, like refunds or data changes; leaking data between customers or exposing PII; customers trapped in a bot loop with no way to a human; metrics that look good but hide frustration, such as deflection that's really people giving up; and team skills fading if nobody understands the underlying issues. Each one needs a guardrail, a metric and a human escalation path."
</details>

<details>
<summary>5. "Will AI replace support engineers?"</summary>

"It will replace a lot of repetitive L1 work, and it already does. That shifts support engineers towards the hard, ambiguous cases, towards owning the knowledge and the AI systems, and towards preventing issues. That's the direction I want to go: I'd rather build and tune the agent than compete with it."
</details>

<details>
<summary>6. "How would you measure whether an AI triage system is working?"</summary>

"Against a baseline. Triage accuracy against human labels on a held-out set, misroute rate before and after, time to first correct assignment, SLA attainment, and agent override rate in production. I'd review a sample of overrides every week, because they show where the model is wrong and become new test cases."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| "I use ChatGPT sometimes" | A specific use, a measurement, a result. |
| Hype without guardrails | Talk about evals, handoffs and limits. |
| Deflection as the only metric | Confirmed resolution, CSAT, wrong-answer rate. |
| No mention of the knowledge base | The KB is the foundation of support AI. |

## Next

[Chapter 15 - Support operations and senior leadership](../15_support_ops_and_leadership/README.md): how seniors make the whole team better.
