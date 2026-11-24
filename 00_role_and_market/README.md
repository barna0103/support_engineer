# Chapter 0: The role and the market

[Back to the plan](../README.md) | Next: [Chapter 1 - Troubleshooting method](../01_troubleshooting_method/README.md)

## Goal

By the end of this chapter you know what Bay Area companies mean by "senior support engineer" and "escalation engineer" in 2026, what they test, what they pay, and where you stand. You leave with a ranked list of chapters to focus on.

## The job titles are different names for overlapping jobs

| Title you will see | What it usually means | Closest to your background? |
|---|---|---|
| Senior (Technical) Support Engineer | L2/L3 on a technical product. Owns hard tickets end to end. | Yes |
| Escalation Engineer | The internal escalation point for the support team. Deep debugging, incidents, mentoring. Fewer tickets, harder ones. | Yes |
| Application Support Engineer (L2/L3) | Keeps a production application healthy: incidents, monitoring, small code fixes, runbooks. Often less customer-facing, more ops. | Yes |
| Customer Reliability Engineer / Platform Support Engineer | Support plus SRE. Kubernetes, Terraform, cloud networking, customer-facing. | Stretch |
| Escalation Manager / Incident Manager | Runs escalations and incidents across teams. Less hands-on debugging, more coordination and process. | Possible pivot |
| Support Systems Engineer / AI Support Engineer | Builds the support tooling: AI agents, routing, integrations, reporting. | Stretch, growing fast |
| Technical Account Manager (TAM) | Named enterprise accounts, proactive health checks, business reviews. | Adjacent |

## What the job posts ask for

These are real 2026 postings in or near San Francisco. The quotes are short, the point is the pattern.

| Company and role | What stands out |
|---|---|
| OpenAI, Senior Support Engineer | "Low volume, high difficulty". "Last line of defense before the core Engineering team". 8+ years in tech ops (SRE/NOC), monitoring, SLIs/SLOs, leading incident response, Python, automation with AI. $234k to $260k plus equity. |
| Snowflake (Observe), Senior TSE | SaaS / DevOps / observability support, operating-system depth, troubleshooting distributed systems. |
| LangChain, Senior TSE | 6+ years. APIs, SDKs, distributed systems, Python, Kubernetes and Docker, Datadog logs/traces/metrics, OpenTelemetry. "Succinct, helpful, accurate responses" and case deflection. |
| Retool, Escalation Engineer | 4+ years, 1+ in escalations. SQL and NoSQL, incident management, mentoring, AWS/GCP/Azure, OAuth 2.0, Okta, SAML, Docker, Kubernetes. $130k to $176k. |
| Cloudflare, Senior Customer Reliability Engineer | 5+ years SRE or escalation. Networking (DNS, HTTP, TLS, BGP), Wireshark, Kibana, Grafana, tracing, Bash and Python, postmortems, SLOs, SQL or PromQL, `curl`, `dig`, `strace`. |
| Crusoe, Senior Escalation Manager | 5+ years, 2+ owning cross-team escalations. Linux, networking, Kubernetes "enough to hold your own with engineers". Reducing escalation volume, SQL dashboards, Jira, incident.io, Python. |
| Braintrust, Platform Support Engineer | Kubernetes, Terraform, IAM, TLS, VPCs. Logs, metrics and traces "to get to cause rather than symptom". Ship PRs. Write runbooks. On-call. |
| Cogent Security, Technical Support Engineer | Own escalations from triage to resolution. Logs, REST APIs, webhooks. Python and SQL. SLAs, FRT, CSAT. AI-assisted triage and deflection. SSO/SAML, OAuth, Jira. |
| Rad AI, Senior TSE | Senior escalation point. Lead P1/P2 bridges, deliver RCAs on time. Runbooks, mentoring, ticket reviews. SSO (SAML, Okta, Azure AD). AI triage. |
| WPP Media, Lead Support Engineer (GCP) | L2+/L3 on GCP: GKE, Cloud SQL, BigQuery, Pub/Sub, IAM, VPC. Cloud Logging and Monitoring. Small Python fixes. Lead RCA. Automate runbooks. |
| Salesforce, Senior TSE | 5+ years B2B SaaS. JavaScript and API errors, incident communication, KB, product feedback. $119k to $164k base in SF. |
| Atlassian, Senior Support Engineer | Code-level diagnosis, KB articles, escalation management, case reviews, mentoring, queue health. About $120k to $150k base, zone A. |
| Palo Alto Networks, Principal Escalations Engineer | Code-aware escalation point. Turns troubleshooting steps into markdown guides and tool definitions for AI agents. |
| Figma / Runway / Dust, Support Systems or AI Support | Build AI support agents and integrations: routing, RAG, evals, guardrails, deflection and containment metrics. |

## The skills, ranked by how often they appear

```mermaid
flowchart TD
    A["Almost every post"] --> A1["Structured troubleshooting"]
    A --> A2["Incident response and RCA"]
    A --> A3["Clear written and spoken communication"]
    A --> A4["Working with engineering on escalations"]
    B["Most posts"] --> B1["Logs, metrics, traces: Datadog, Grafana, Cloud Logging"]
    B --> B2["Python or Bash scripting"]
    B --> B3["SQL"]
    B --> B4["APIs, HTTP, webhooks"]
    B --> B5["Cloud basics: AWS or GCP"]
    B --> B6["Runbooks, KB, mentoring"]
    C["Many posts, growing"] --> C1["Using AI to scale support"]
    C --> C2["Kubernetes and Docker"]
    C --> C3["SSO: SAML, OAuth, Okta"]
    C --> C4["SLIs and SLOs"]
    C --> C5["Support metrics and process design"]
    D["Role-specific"] --> D1["Networking deep dive: DNS, TLS, BGP"]
    D --> D2["Terraform"]
    D --> D3["Domain: healthcare, security, payments"]
```

## What changed in 2026

- **AI is in almost every senior post.** Not "knows ChatGPT". They want people who use AI to triage, draft, deflect and automate, and who can tell when the AI is wrong. Chapter 14.
- **"Ship the fix yourself."** More posts ask senior support to write scripts, internal tools and even small PRs. Chapter 13.
- **Support is moving closer to SRE.** SLIs, SLOs, alert tuning and dashboards appear in support posts now, not only in SRE posts. Chapter 4.
- **Fewer, harder tickets.** The senior bar is judgement under ambiguity, not ticket count.
- **Hybrid in SF is common** (often 3 days a week in the office). On-call and weekend rotations are normal. Ask about them.

## What the interview loop looks like

Most Bay Area loops follow this shape. Chapter 18 covers each round in detail.

```mermaid
flowchart LR
    A["Recruiter screen<br/>30 min"] --> B["Hiring manager<br/>45 min"]
    B --> C["Technical screen<br/>SQL, Linux, scripting<br/>or a take-home"]
    C --> D["Onsite loop<br/>4 to 6 interviews"]
    D --> E["Debrief, references,<br/>offer"]
```

Onsite rounds you should expect:

| Round | What it tests | Seen at |
|---|---|---|
| Live troubleshooting simulation | Break-fix in a real or role-played environment. An engineer plays the customer. | Datadog ("a live environment with 5 things broken"), Stripe |
| Written exercise | Reply to 2 or 3 tickets, plus an internal note | Stripe, many startups |
| SQL / data | Investigation queries, slow query, execution plans | Snowflake, data companies |
| Scripting | Python or Bash, 10 to 30 minutes | Datadog, Cloudflare |
| Systems / architecture | How a request flows, where it can break | Most senior loops |
| Behavioral / values | Past examples, STAR | Every loop |
| Cross-functional | A CSM, TAM or engineer: collaboration and escalations | Snowflake, Databricks |
| Incident deep dive | Walk through an incident you led | Senior and escalation roles |

## Pay in the Bay Area (2026, base salary unless stated)

| Source | Range |
|---|---|
| Salesforce, Senior TSE, SF | $119k to $164k base |
| Atlassian, Senior Support Engineer, zone A | about $120k to $150k base |
| Retool, Escalation Engineer, SF | $130k to $176k plus equity |
| Glassdoor, Senior Support Engineer, US, total pay | median $128k, 75th percentile $161k |
| Glassdoor, Atlassian / Microsoft senior support, total pay | median $184k to $189k |
| OpenAI, Senior Support Engineer, SF | $234k to $260k plus equity |

- Startups pay less base and more equity. AI labs and large public companies pay the most.
- California law requires the pay range in the job post. Use it in Chapter 18.

## Rate yourself

Score each row 1 to 5. 1 = "I could not explain it". 3 = "I do it at work". 5 = "I could teach it and answer follow-ups". Study the lowest scores first, but start Part 1 anyway for momentum.

| Skill | Chapter | Your score |
|---|---|---|
| Structured troubleshooting, said out loud | 1 | |
| Escalation process, bug reports, Jira | 2 | |
| SQL: joins, window functions, explain plans | 3 | |
| Datadog / Cloud Logging queries, SLIs, SLOs | 4 | |
| Leading an incident, writing an RCA | 5 | |
| Writing ticket replies and executive updates | 6 | |
| AWS and GCP services and IAM | 7 | |
| BigQuery and GCS troubleshooting | 8 | |
| HTTP, `curl`, DNS, TLS, webhooks | 9 | |
| Subscriptions, entitlements, multi-tenancy | 10 | |
| SAML, OIDC, OAuth, SCIM | 11 | |
| Linux commands, Docker, Kubernetes | 12 | |
| Python and Bash scripting under time pressure | 13 | |
| AI in support: triage, RAG, evals | 14 | |
| Support metrics, process, mentoring | 15 | |
| Behavioral stories ready | 16-17 | |

## Your selling points (use them everywhere)

Your background is a strong fit. Say these out loud until they sound natural.

- **L2 and L3 on SaaS for 5+ years**: you have handled the hard tickets, not just the queue.
- **QA background**: you reproduce bugs cleanly, isolate variables, write repro steps engineers trust and think about edge cases. Many support engineers lack this. Mention it in every technical round.
- **A cloud migration**: you lived through AWS to GCP. That means you know both clouds, you saw what breaks in a migration, and you learned a new stack fast.
- **Bulk-subscription SaaS**: enterprise customers, large provisioning jobs, seats and licences, high-impact accounts.
- **Data skills**: Athena, Aurora, BigQuery. You find answers in data yourself.

Your 30-second pitch, as a starting point:

> "I'm a senior support engineer with over five years in L2 and L3 support for a cloud SaaS platform sold to organisations in bulk, and two years in QA before that. I'm the person the team brings the hard cases to: I dig through Datadog, logs and SQL in BigQuery and Postgres, reproduce the issue, and hand engineering a bug report they can act on. I've led customer-facing incidents and written the RCAs. This year I helped support our move from AWS to GCP. I'm looking for an escalation role where I can go deeper technically and build tooling, including AI, that makes the whole team faster."

## Practise with your AI assistant

1. **Map a job post.** "Here is a job post: (paste). Here is my background: (paste the selling points above). List every requirement, mark each as strong / partial / gap for me, and give me 3 talking points that close the biggest gaps honestly."
2. **Sharpen the pitch.** "Here is my 30-second pitch: (paste). You are a Bay Area hiring manager for an Escalation Engineer. Rewrite it in under 80 words for a recruiter screen, then ask me the 3 follow-up questions you would ask."
3. **Gap plan.** "Here are my self-ratings: (paste the table). Build me a 4-week plan using this guide's chapters, 75 minutes a day, weakest topics first but starting with one strong topic for confidence."
4. **Title check.** "Explain the difference between a Senior Support Engineer, an Escalation Engineer, an Application Support Engineer and a Customer Reliability Engineer at a Bay Area SaaS company. Which fits someone with my background best, and why?"

## Interview questions and answers

<details>
<summary>1. "Walk me through your background." (recruiter and hiring manager)</summary>

Use the 30-second pitch, then stop. Shape: who you are, the hard problems you own, one proof point with a number, why this role. Let them choose where to dig. Do not read your CV aloud year by year.
</details>

<details>
<summary>2. "Why escalation engineering and not software engineering or SRE?"</summary>

"I like the hardest technical problems best when there is a real customer on the other end. Escalation work gives me both: I go deep into logs, data and code, and I see the result for the customer. I also like the leverage: one good bug report, runbook or tool helps the whole team. I write code to automate my work, but I don't want to lose the customer side."
</details>

<details>
<summary>3. "What is the difference between L2 and L3 support where you work?"</summary>

L1 handles known issues and how-to questions with documented answers. L2 does deeper troubleshooting: reproduces issues, reads logs, queries data, applies known workarounds. L3 is the escalation point: undocumented problems, root cause in logs, data and sometimes code, close work with engineering, incidents, and writing the runbooks L1 and L2 use next time. Give one concrete example of a ticket that went from L2 to L3 and why.
</details>

<details>
<summary>4. "Why are you leaving your current role?"</summary>

Positive and forward-looking: "I've grown a lot, including through our AWS to GCP migration, and I want a role where I'm the escalation point for harder, more technical problems, and where building tooling and AI automation is part of the job." Never criticise your current employer.
</details>

<details>
<summary>5. "What does 'senior' mean in support, to you?"</summary>

"Three things. Judgement: I know what to do with a vague, high-stakes problem and when to escalate. Ownership: I drive issues to root cause and make sure they don't come back, through a bug fix, a runbook or a product change. Leverage: I make the team better, by mentoring, writing KB articles, and building tools. A senior engineer's impact goes beyond their own tickets."
</details>

## Red flags interviewers listen for

| Red flag | Say this instead |
|---|---|
| "I closed 80 tickets a week." (volume only) | "I owned the hardest 10% and cut repeat escalations by X%." |
| "I escalated it to engineering." (and stopped) | "I narrowed it to the service and the release, then handed engineering a repro." |
| "We" for everything | "I" for what you did, "we" for the team's result. |
| No numbers | Customers affected, MTTR, revenue at risk, tickets prevented. |
| Not knowing the company's product | Try the product and read their docs and status page before the interview. |

## Next

[Chapter 1 - Troubleshooting method](../01_troubleshooting_method/README.md): the structure that turns your instinct into an answer interviewers can score.
