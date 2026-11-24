# Chapter 15: Support operations and senior leadership

[Back to the plan](../README.md) | Previous: [Chapter 14](../14_ai_in_support/README.md) | Next: [Chapter 16 - Behavioral foundations](../16_behavioral_foundations/README.md)

## Goal

By the end of this chapter you can talk about support metrics, knowledge management, process improvement, mentoring and influencing product, the parts of a senior role that go beyond your own tickets.

## Why it matters

- Atlassian: "Perform case reviews to identify trends and improvement areas... Evaluate active tickets, manage workloads, projects, and monitoring queue health."
- Rad AI: "Drive ticket quality and SLA attainment across the team through triage standards, escalation criteria... identify volume drivers... raise the technical floor of the team through mentoring, shadowing and ticket reviews."
- Cogent: "Experience rolling out and scaling support processes, including SLAs, escalation paths, tooling, and metrics."
- Braintrust: "Feed patterns back to Engineering and Product, so the recurring failure modes stop recurring."

A senior support engineer is judged on **what the team can do because they're there**.

## Time plan (2 hours)

| Step | Minutes |
|---|---|
| Metrics | 25 |
| Knowledge management | 20 |
| Voice of the customer and product feedback | 20 |
| Mentoring and influence | 20 |
| AI drills and interview questions | 35 |

## The big picture

```mermaid
flowchart TD
    T["Tickets and incidents"] --> D["Data<br/>tags, categories,<br/>linked bugs"]
    D --> I["Insight<br/>top drivers, trends,<br/>cost per issue"]
    I --> A1["Product fix<br/>bug, UX, feature"]
    I --> A2["Knowledge<br/>KB, runbook, macro"]
    I --> A3["Tooling<br/>script, AI, alert"]
    I --> A4["People<br/>training, mentoring"]
    A1 --> R["Fewer tickets,<br/>faster resolution,<br/>happier customers"]
    A2 --> R
    A3 --> R
    A4 --> R
    R -.-> T
```

## Support metrics

| Metric | What it tells you | How it can mislead |
|---|---|---|
| FRT (first response time) | How fast we acknowledge | Auto-replies game it |
| TTR (time to resolution) | How long customers wait for a fix | Reopened tickets, tickets left "pending customer" |
| SLA attainment | % of tickets within contract targets | Hides how badly the misses missed |
| Backlog and age | Queue health | Old tickets hidden by status tricks |
| CSAT | Satisfaction after a ticket | Low response rate, biased towards extremes |
| NPS | Loyalty, account level | Driven by many things beyond support |
| CES (customer effort score) | How hard it was to get help | - |
| FCR (first contact resolution) | Solved without back-and-forth | Encourages closing too early |
| Reopen rate | Quality of resolutions | - |
| Escalation rate | % of tickets going to L3 or engineering | Low isn't always good: under-escalation hurts customers |
| Tickets per 1,000 users (contact rate) | Product quality and self-service | Grows with new features |
| Deflection, containment | Self-service and AI effectiveness | Users giving up looks like success |
| Backlog of engineering bugs with customer links | Product debt felt by customers | - |

Senior-level points to make:

- **Pair a speed metric with a quality metric** (TTR with reopen rate, FRT with CSAT).
- Use **percentiles** for times, not averages.
- **Tickets per customer or per 1,000 users** is better than raw volume as the business grows.
- A metric is only useful if someone acts on it.

## Knowledge management

- **KCS (Knowledge-Centered Service)**: capture knowledge while solving tickets, reuse it, improve it every time it's used. Articles are written in the customer's words.
- Article lifecycle: draft → reviewed → published → reviewed when the product changes or when it's flagged → retired.
- Measure: article views, ticket links, deflection, "was this helpful", searches that found nothing (content gaps).
- Internal runbooks for L2 and L3: symptoms, checks, commands and queries, fixes, when to escalate.
- 2026 angle: the KB also feeds AI agents (Chapter 14), so structure and accuracy matter more than ever.

## Voice of the customer and product feedback

How to get product teams to act:

1. **Tag consistently** so you can count (category, feature, root cause).
2. **Quantify**: tickets per month, seats, ARR, handling time, churn risk, workarounds' cost.
3. **Tell one story with the number**: a real customer quote next to "84 tickets, 23 enterprise accounts, about 70 support hours per month".
4. **Propose, don't just complain**: what fix would remove the tickets?
5. **Close the loop**: tell customers and the support team when it ships, and measure the drop.

Example: "SSO certificate expiry caused 31 P2 tickets and two lockouts of enterprise tenants last quarter. A 30-day expiry warning email to tenant admins would prevent most of them. Estimated effort from engineering: 3 days."

## Mentoring and raising the team

| Practice | What it looks like |
|---|---|
| Ticket reviews | Weekly review of 2-3 hard tickets as a team: what went well, what we'd do differently |
| Shadowing / pairing | New L2 joins your escalations; you narrate your method |
| Office hours | A slot where anyone can bring a stuck ticket |
| Runbooks and training | Turn every new problem type into a runbook and a 15-minute session |
| Feedback | Specific, timely, private: "In that reply, leading with the workaround would have helped the customer sooner." |
| Growing others | Let juniors lead an incident comms update with you as backup |

## Influence without authority

Seniors usually don't manage the engineers, PMs or account managers they need. Influence comes from:

- **Credibility**: accurate escalations, good data, doing what you said.
- **Understanding their goals**: engineering wants fewer interruptions; product wants adoption; sales wants renewals. Frame your ask in their terms.
- **Making it easy**: bring the analysis, the repro, the draft.
- **Relationships before you need them**: attend sprint demos, ask engineers to explain their systems, share wins.
- **Escalating respectfully** when needed, with data, and keeping the relationship.

## Scenario: "Escalations are up 40% this quarter"

Your manager asks you to figure out why and fix it.

1. **Data**: export escalations from Jira for two quarters with category, component, root cause, customer tier, L2 engineer.
2. **Findings**: half the increase is from SCIM provisioning after a new IdP integration launched; a quarter is from two new L2 hires escalating issues that have runbooks.
3. **Actions**: a product bug and KB articles for the SCIM issues; a pairing plan and a runbook walkthrough for the new hires; an "escalation checklist" in Jira that requires evidence fields.
4. **Measure**: weekly escalation count by category, quality score of escalations, time to resolution.
5. **Result** (the story you'd tell): escalations back to baseline in 8 weeks; SCIM tickets down 70% after the fix.

## Practise with your AI assistant

1. **Metrics case.**

   ```text
   You are a VP of Support. Show me a support dashboard for the last two quarters
   (volume, FRT p50/p90, TTR p50/p90, CSAT, reopen rate, escalation rate, backlog
   age, tickets per 1,000 users) with something going wrong in it. Ask me what I
   see, what I'd dig into, and what I'd do. Push back on shallow answers.
   ```

2. **Product pitch.** "Play a busy product manager. I have 5 minutes to convince you to fix a support-heavy issue. Give me realistic objections (roadmap is full, it's an edge case, the customer is on an old plan). Score my use of data and framing."
3. **Mentoring scenario.** "Play a new L2 engineer who escalates everything without investigating. I'll have a coaching conversation with you. Afterwards, tell me how it felt from your side and what would have helped more."
4. **Process design.** "Help me design an escalation process for a 20-person support team that's growing to 40: severity matrix, entry criteria for L3, required fields, SLAs, review cadence. Ask me questions first."

## Interview questions and answers

<details>
<summary>1. "Which support metrics matter most and why?"</summary>

"It depends on the goal, but I always pair speed with quality. For customers: time to resolution at p50 and p90, SLA attainment, and CSAT or customer effort. For quality: reopen rate and escalation quality. For the business: tickets per 1,000 users or per account, because it shows whether the product and self-service are improving as we grow. I avoid metrics that can be gamed in isolation, like first response time on its own."
</details>

<details>
<summary>2. "How do you turn support data into product improvements?"</summary>

"Consistent tagging so we can count, then the top drivers by volume and by cost: hours, seats, ARR at risk. I present a specific problem with numbers, a customer quote and a proposed fix, framed around the PM's goals. When it ships, I measure the drop and share it with support and product, which builds credibility for the next request."
</details>

<details>
<summary>3. "How do you mentor less experienced engineers?"</summary>

"Mostly by doing the work together: pairing on escalations while I narrate my reasoning, weekly ticket reviews, and turning hard problems into runbooks and short training sessions. I give specific, timely feedback, and I let people take on stretch work, like leading incident comms, with me as backup. I measure it by whether their escalations become more complete and less frequent."
</details>

<details>
<summary>4. "How would you improve our knowledge base?"</summary>

"Start with data: top search terms with no good result, articles linked to the most tickets, articles with low 'helpful' votes, and stale ones. Fix the top gaps first, written in customers' words with the exact error messages. Build KB updates into ticket closure so knowledge grows with every solved case. Assign owners and review dates. Measure deflection and ticket links. And since AI agents now read the KB, keep articles structured and unambiguous."
</details>

<details>
<summary>5. "Tell me about a process you improved."</summary>

Behavioral story: the problem with data, what you proposed, how you got buy-in, rollout, result with numbers, what you'd do differently. The escalation scenario above is a template.
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| Only talking about your own tickets | Show team-level and product-level impact. |
| "Product never listens" | Show how you made the case with data. |
| Metrics without action | Metric → insight → action → result. |
| Mentoring as "I answer questions" | Structured practices and measurable growth. |

## Next

[Chapter 16 - Behavioral foundations and your story bank](../16_behavioral_foundations/README.md): the half of the interview that decides most offers.
