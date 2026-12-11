# Senior Support and Escalation Engineer: interview prep

A study guide for **senior support, application support and escalation engineer** interviews at SaaS companies in the **San Francisco Bay Area**.

- Written for someone who already does the job: 5+ years in L2 and L3 support, a testing background, Jira, Datadog-style tools, SQL, and a cloud stack that moved from AWS to GCP.
- You do **not** relearn support here. You learn to **say** what you already do in the words interviewers listen for, and you fill the gaps the 2026 job posts keep asking about.
- Plain English. Short sections. Every chapter ends with interview questions and model answers.
- It is **interactive**: every chapter has ready-made prompts that turn your AI assistant into a customer, an engineer, a hiring manager or a strict grader.

## What the Bay Area is hiring for

Summary of the research in [Chapter 0](00_role_and_market/README.md), based on current postings from OpenAI, Snowflake, LangChain, Cloudflare, Retool, Crusoe, Braintrust, Salesforce, Atlassian, Palo Alto Networks, Rad AI, WPP Media and others.

```mermaid
flowchart LR
    A["Senior Support /<br/>Escalation Engineer"] --> B["Deep troubleshooting<br/>APIs, distributed systems,<br/>cloud, databases"]
    A --> C["Incident leadership<br/>bridges, RCA,<br/>postmortems"]
    A --> D["Data skills<br/>SQL, logs, metrics,<br/>traces"]
    A --> E["Automation<br/>Python, Bash,<br/>AI-assisted support"]
    A --> F["Communication<br/>customers, executives,<br/>engineering"]
    A --> G["Leverage<br/>runbooks, KB, mentoring,<br/>product feedback"]
```

The one sentence that sums up the senior bar: **"Low volume, high difficulty. You are the last line of defence before core engineering."** (OpenAI, Senior Support Engineer posting.)

## The plan

Start with Part 1. It is your home ground, so you will move fast and build confidence. Then go to the parts you feel weakest in. Do Part 4 (behavioral) in parallel from week 1: stories take time to mature.

### Part 1: Home ground (sharpen what you already do)

| # | Chapter | After it you can ... | Familiar? | Time |
|---|---|---|---|---|
| 0 | [The role and the market](00_role_and_market/README.md) | explain what the job posts ask for and rate yourself against it | - | 45 min |
| 1 | [Troubleshooting method](01_troubleshooting_method/README.md) | walk through any vague problem out loud, in a structure interviewers score | high | 2 h |
| 2 | [Escalations and Jira](02_escalations_and_jira/README.md) | write a bug report engineering acts on and explain your L2/L3 boundaries | high | 1.5 h |
| 3 | [SQL for support investigations](03_sql_for_support/README.md) | solve live SQL questions in Postgres, Athena and BigQuery dialects | high | 3 h |
| 4 | [Observability: logs, metrics, traces](04_observability_and_logs/README.md) | find a problem in Datadog or Cloud Logging and explain SLIs and SLOs | high | 2 h |
| 5 | [Incidents and RCA](05_incidents_and_rca/README.md) | run a SEV1 bridge and write a blameless postmortem | high | 2 h |
| 6 | [Customer and executive communication](06_customer_communication/README.md) | pass the written ticket-reply exercise | high | 2 h |

### Part 2: Your stack, levelled up

| # | Chapter | After it you can ... | Familiar? | Time |
|---|---|---|---|---|
| 7 | [AWS to GCP](07_aws_to_gcp/README.md) | map every AWS service you used to its GCP twin and talk about the migration | medium | 2 h |
| 8 | [BigQuery and Cloud Storage](08_bigquery_and_gcs/README.md) | troubleshoot slow, failing and expensive BigQuery jobs and GCS access errors | medium | 3 h |
| 9 | [APIs, web and networking](09_apis_web_and_networking/README.md) | debug an integration with `curl`, status codes, DNS, TLS and rate limits | medium | 2.5 h |
| 10 | [SaaS subscriptions, billing and multi-tenancy](10_saas_subscriptions_and_billing/README.md) | debug seat, licence, entitlement and bulk-provisioning problems | medium | 2 h |

### Part 3: New ground (the gaps job posts keep asking about)

| # | Chapter | After it you can ... | Familiar? | Time |
|---|---|---|---|---|
| 11 | [Identity: SSO, SAML, OAuth, SCIM](11_identity_sso_and_access/README.md) | debug a failed SSO login and a broken SCIM sync | low to medium | 2.5 h |
| 12 | [Linux, containers and Kubernetes](12_linux_containers_kubernetes/README.md) | read a failing pod's story and survive the Linux deep dive | low to medium | 3 h |
| 13 | [Python and Bash automation](13_python_and_automation/README.md) | pass a 30-minute live scripting round | medium | 3 h |
| 14 | [AI in support](14_ai_in_support/README.md) | talk credibly about AI triage, RAG, evals and guardrails | low | 2 h |
| 15 | [Support operations and senior leadership](15_support_ops_and_leadership/README.md) | talk metrics, deflection, KB, mentoring and influence like a senior | medium | 2 h |

### Part 4: Behavioral (as important as the technical rounds)

| # | Chapter | After it you can ... | Time |
|---|---|---|---|
| 16 | [Behavioral foundations and your story bank](16_behavioral_foundations/README.md) | tell any story in 2 minutes with STAR, and own a bank of 12 stories | 3 h |
| 17 | [Behavioral question bank with model answers](17_behavioral_question_bank/README.md) | answer the 40 questions support loops really ask | 4 h |
| 18 | [The interview loop and mock interviews](18_interview_loop_and_mocks/README.md) | know every round, run full mocks with your AI assistant, ask sharp questions, negotiate | 3 h |

### Appendix: real interview prep

Prep pages for specific roles and conversations, built on my own resume. See the [appendix index](appendix/README.md).

| # | Page | Stage |
|---|---|---|
| A1 | [Technical Solutions Engineer, AI marketing platform](appendix/A1_recruiter_screen_ai_marketing_tse.md) | Recruiter screen |

## Roadmap

```mermaid
flowchart TD
    Z["Ch 0<br/>Role and market<br/>self-rating"] --> P1
    subgraph P1["Part 1: Home ground"]
        C1["1 Troubleshooting"] --> C2["2 Escalations, Jira"] --> C3["3 SQL"]
        C3 --> C4["4 Observability"] --> C5["5 Incidents, RCA"] --> C6["6 Communication"]
    end
    P1 --> P2
    subgraph P2["Part 2: Your stack"]
        C7["7 AWS to GCP"] --> C8["8 BigQuery, GCS"] --> C9["9 APIs, networking"] --> C10["10 SaaS billing"]
    end
    P2 --> P3
    subgraph P3["Part 3: New ground"]
        C11["11 Identity"] --> C12["12 Linux, K8s"] --> C13["13 Python"] --> C14["14 AI in support"] --> C15["15 Ops, leadership"]
    end
    B["Part 4: Behavioral<br/>16 stories, 17 questions, 18 mocks<br/>run in parallel from week 1"]
    Z -.-> B
    P3 --> F["Ready for the loop"]
    B --> F
```

## The company in every example

All scenarios use one fictional company so each chapter adds a new angle to a story you already know.

```mermaid
flowchart TD
    A["Brightseat: B2B cloud SaaS<br/>sold as bulk seat subscriptions<br/>to organisations of 50 to 50,000 users"]
    A --> B["Stack: Python services on GKE,<br/>AlloyDB Postgres, BigQuery,<br/>Cloud Storage, Pub/Sub"]
    A --> C["Moved from AWS in 2026:<br/>Aurora, Athena, S3, EKS"]
    A --> D["Tools: Jira, Datadog,<br/>Cloud Logging, Zendesk,<br/>status page, Slack"]
    A --> E["Customers: districts, universities,<br/>enterprises, resellers"]
```

Swap Brightseat for your own company when you practise. Your real stories always beat the made-up ones.

## How each chapter works

```mermaid
flowchart LR
    R["Read the key ideas<br/>20-30 min"] --> S["Work the scenarios<br/>out loud<br/>30-45 min"]
    S --> P["Practise with your<br/>AI assistant<br/>30-60 min"]
    P --> Q["Answer the interview<br/>questions, then open<br/>the model answers"]
```

Every chapter has the same sections: goal, what job posts ask, time plan, a diagram, key ideas in plain English, worked scenarios, prompts for your AI assistant, interview questions with model answers, and red flags interviewers listen for.

- **Answer first, then open the answer.** The model answers sit inside collapsible blocks for a reason.
- **Say it out loud.** Interviews are spoken. Reading an answer is not the same as saying it in 90 seconds.
- **Make it yours.** Replace every example with one from your own work.

## Practising with an AI assistant

This is the interactive part. Any chat assistant works (Cursor, ChatGPT, Claude, Gemini).

```mermaid
flowchart TD
    A["1. Paste a prompt from the chapter"] --> B["2. The assistant plays a role:<br/>customer, interviewer, engineer"]
    B --> C["3. You answer as you would<br/>in the real interview"]
    C --> D["4. Ask for a score and<br/>specific feedback"]
    D --> E{"Score 4 of 5 or better?"}
    E -- "no" --> F["Rewrite, answer again"]
    F --> C
    E -- "yes" --> G["Save the final answer<br/>in your notes"]
```

A good practice prompt has four parts:

| Part | Example |
|---|---|
| Role | "You are a hiring manager for a Senior Escalation Engineer at a Bay Area SaaS company." |
| Task | "Ask me one troubleshooting question about a slow API. Wait for my answer." |
| Rules | "Only reveal facts when I ask for them. Do not help me." |
| Feedback | "After I finish, score me 1 to 5 on structure, technical depth and communication, and tell me what a 5 would have said." |

The master prompt, which you can reuse for any chapter:

```text
You are a strict interviewer for a Senior Support / Escalation Engineer role at a
San Francisco SaaS company. My background: 5+ years L2/L3 SaaS support, 2 years QA,
AWS (Athena, Aurora, S3) migrated to GCP (BigQuery, GCS), Jira, Datadog.

Topic: <paste the chapter name>.
Ask me one question at a time. Mix concept questions, scenarios and one behavioral
question. Wait for my answer. After each answer:
1. Score it 1-5 for accuracy, structure and senior-level depth.
2. Say what was missing in one or two sentences.
3. Show a 5/5 answer in under 150 words.
Then ask the next question. After 6 questions, give me my two weakest areas.
```

## Study plans

**4 weeks, about 1 to 1.5 hours a day (recommended)**

| Week | Technical | Behavioral (in parallel) |
|---|---|---|
| 1 | Chapters 0 to 3 | Ch 16: write your first 6 stories |
| 2 | Chapters 4 to 8 | Ch 16: finish 12 stories, practise out loud |
| 3 | Chapters 9 to 13 | Ch 17: 5 questions a day with the AI grader |
| 4 | Chapters 14 and 15, revise weak spots | Ch 18: two full mock loops, questions to ask, salary prep |

**2 weeks (interview already booked)**

| Days | Do |
|---|---|
| 1-2 | Ch 0, 1, 16 (story bank first: it pays off in every round) |
| 3-5 | Ch 3, 4, 5, 6 |
| 6-8 | Ch 8, 9, 13, plus whichever of 10, 11, 12 the job post mentions |
| 9-11 | Ch 17, 14, 15 |
| 12-14 | Ch 18: mock loops, research the company, rest the day before |

## How to read a job post with this guide

1. Paste the job post into your AI assistant with this prompt: "List every skill and responsibility in this post. Map each to these chapters: (paste the plan table). Tell me which 5 chapters to prioritise and which 3 stories from my bank fit best."
2. Find the company's product, its status page and its public incident history. You will use them in Chapter 18.
3. Re-read the "red flags" sections of the chapters that match.

## What is in this repository

```text
README.md                              this page
00_role_and_market/                    research summary, skills matrix, self-rating
01_troubleshooting_method/             the structured way to debug out loud
02_escalations_and_jira/               L2/L3 boundaries, bug reports, Jira, working with engineering
03_sql_for_support/                    investigation SQL, Postgres / Athena / BigQuery dialects
04_observability_and_logs/             Datadog, Cloud Logging, SLIs, SLOs, alerts
05_incidents_and_rca/                  severity, incident roles, postmortems
06_customer_communication/             ticket replies, executive updates, saying no
07_aws_to_gcp/                         service mapping, IAM, migration stories
08_bigquery_and_gcs/                   slots, partitions, cost, permissions, storage
09_apis_web_and_networking/            HTTP, curl, DNS, TLS, webhooks, rate limits
10_saas_subscriptions_and_billing/     seats, entitlements, bulk provisioning, multi-tenancy
11_identity_sso_and_access/            SAML, OIDC, OAuth, SCIM, MFA
12_linux_containers_kubernetes/        Linux commands, Docker, Kubernetes debugging
13_python_and_automation/              live scripting patterns, Bash one-liners
14_ai_in_support/                      LLM triage, RAG, evals, guardrails
15_support_ops_and_leadership/         metrics, KB, deflection, mentoring, influence
16_behavioral_foundations/             STAR, story bank, story template
17_behavioral_question_bank/           40 questions with model answers
18_interview_loop_and_mocks/           rounds, mock scripts, questions to ask, offers
appendix/                              prep pages for real roles (recruiter screens, loops)
```
