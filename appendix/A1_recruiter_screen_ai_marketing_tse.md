# A1: Recruiter screen - Technical Solutions Engineer, AI marketing platform

[Back to the appendix](README.md) | [Back to the plan](../README.md)

## The role

| | |
|---|---|
| Recruiter | Ben Mayo, Director at Skript (London) |
| Company | Confidential: high-growth AI marketing platform, Deloitte Fast 50, 1,000+ employees, pre-IPO, top-ranked on G2 |
| Title | Technical Solutions Engineer (outreach said "Technical Support Engineer") |
| Location | Remote, USA or Canada |
| Pay (as stated) | $90,000 to $120,000 base, plus benefits |
| Focus | JavaScript troubleshooting, platform integrations, technical escalations |
| Works with | Clients, Product, Engineering, Technical Leadership |
| Selling points | Complex investigations across frontend integrations, platform behaviour and data. Close to PMs and engineers. Fast growth. |
| Call | 15-30 minute intro chat |

## My angle in one line

**A senior escalation engineer from marketing technology, who owns complex investigations end to end and works side by side with Product and Engineering.**

Frequence and Madhive are ad and marketing platforms for local media and agencies. That is the same world as this company, so I lead with it.

## 30-second pitch

> "I'm a senior production support engineer at Madhive, a local-advertising SaaS platform, and before that at Frequence, which Madhive acquired. So I've spent my support career in marketing technology. I'm the technical point of contact for our two most valuable enterprise customers, and I own over 30 high-priority escalations a month, from root cause to permanent fix, working with Engineering, Product, Data and Customer Success. I also built an AI workflow with Claude Code and MCP that roughly doubled my throughput. That's why this role caught my eye: deep investigations, close to Product and Engineering, at an AI marketing company."

About 85 words: 30 to 35 seconds spoken. Use it when the recruiter says "give me a quick overview" or time is short.

## 60-second pitch

> "I'm a senior software production support engineer at Madhive, a local-advertising SaaS platform. Before that I was at Frequence, which Madhive acquired in 2024. So my whole support career has been in marketing and ad technology: 5-plus years in SaaS production support, and 7 years in software overall.
>
> I'm the person the hardest issues come to. I'm the primary technical contact for our two most valuable enterprise customers, and I own 30-plus high-priority escalations a month within SLA. I reproduce issues with SQL, Python, API calls and logs, find the root cause, and then break the fix into pieces for Engineering, Product, Data and Customer Success, following up until it's fully closed and the customer knows exactly what happened.
>
> Two things I'm proud of: I tune our heaviest Aurora queries, often cutting runtime by 50% or more, and I built Claude Code workflows with MCP connectors to Jira, Slack and our databases. They roughly doubled issue throughput and cut resolution time by 30 to 40%. I also mentor three to five support engineers.
>
> Before support I spent about two years in QA on a handheld ultrasound platform: mobile apps, hardware and cloud APIs. That's where I learned to reproduce and isolate problems precisely.
>
> This role fits that well: deep investigations across integrations and data, close to Product and Engineering, at an AI marketing platform."

## How my background maps to the role

| What the role needs | My evidence |
|---|---|
| Technical escalations | 30+ high-priority escalations a month, end to end, within SLA |
| Strategic clients | Primary technical contact for the two most valuable enterprise customers; weekly technical meetings |
| Platform integrations | API debugging (request/response, logs) at Frequence and Madhive; tested the APIs between mobile apps and the cloud image server at Vave |
| Investigations across frontend, platform and data | Data is my strongest layer: SQL, Aurora, Athena, S3, BigQuery, Airflow. API and log analysis for the platform layer. Web and mobile debugging in QA. |
| JavaScript troubleshooting | Debugged web and mobile apps (HTML, CSS, JavaScript) and wrote Selenium tests at DisplayRide; browser and API debugging since. My weakest area of the three: handle it honestly (below). |
| Close to Product and Engineering | Break issues into parts across Engineering, Product, Data and CS; evidence-backed fix recommendations; trend reports to leadership |
| AI company | Claude Code + MCP (Jira, Slack, databases): ~2x throughput, 30-40% faster resolution |
| Massive scale | Ad platforms are high-volume; Aurora tuning on the heaviest production queries |
| Growth into a bigger role | Promoted to senior after the acquisition; mentor 3-5 engineers; write runbooks and escalation guidelines |

## Handling the JavaScript question

Likely question: "How strong are you with JavaScript?"

> "I can read and debug JavaScript, and I've done front-end debugging since my QA days: at DisplayRide I debugged web and mobile apps in HTML, CSS and JavaScript and wrote Selenium tests. In support I spend most of my time on the API and data side, using browser tools and API calls to see what the front end is actually sending and where it breaks. I'm not a front-end developer, but I'm quick to pin down whether an issue is in the browser, the integration or the data, and to give engineering a precise reproduction. It's also the area I'm actively sharpening, so I'd ramp up fast on your SDK and tags."

Before any technical round, refresh:

- Browser DevTools: console errors, Network tab (status, payload, timing), Application tab (cookies, local storage).
- How marketing tags and pixels load and fire; Google Tag Manager basics; consent banners blocking tags.
- CORS errors, mixed content, ad blockers, third-party cookie restrictions.
- Reading a JavaScript stack trace and a minified error.
- Chapter 9 of this guide (HTTP, `curl`, webhooks, rate limits).

## Likely questions and my answers

Sources: 2026 recruiter phone-screen guides (InterviewFlow, The Interview Guys, CareerJenga, Interviewer Signal), adapted to my background.

<details>
<summary>1. "Tell me about yourself."</summary>

Use the 60-second pitch, or the 30-second one if the recruiter wants it short.
</details>

<details>
<summary>2. "What interested you in this role?"</summary>

"Three things. It's deep investigation across integrations, platform and data rather than scripted tickets, which is what I do every day. It sits close to Product and Engineering, which is how I work best: driving permanent fixes, not workarounds. And it's an AI marketing platform. My support career has been in marketing technology, and I already use AI to run my investigations, so it's a natural next step."
</details>

<details>
<summary>3. "Why are you looking for a change?"</summary>

Keep it positive and short:

"I've grown a lot at Frequence and Madhive, from support engineer to senior escalation owner after the acquisition. Now I want a fast-growing company where deep technical investigation and AI are central to the job, and this role is exactly that."

(If my situation at Madhive changes, say it plainly and without drama: "My role was affected by changes at Madhive, so I'm looking for my next step, specifically deep escalation work like this.")
</details>

<details>
<summary>4. "Walk me through a complex issue you solved."</summary>

Two minutes, STAR (Chapter 16): the vague symptom, how I scoped it, my first hypothesis and why it was wrong, the clue from SQL / logs / the pipeline, the root cause, the fix split across owners, and the result with a number. Good candidates:

- A slow application traced through RDS Performance Insights to a heavy Aurora query, tuned to run 50%+ faster.
- A data issue traced through an Airflow pipeline on Athena and S3, fixed with a data correction and a code fix.
- An escalation for one of the two key enterprise customers that needed Engineering, Product and Data.

`<Write the chosen story here in bullets before the call.>`
</details>

<details>
<summary>5. "What does your day-to-day look like?"</summary>

"I own high-priority production escalations: about 30 a month. For each one I assess severity and impact, reproduce it with SQL, Python, API calls and logs, find the root cause, and either fix the data or give Engineering an evidence-backed fix recommendation. I lead weekly technical meetings with our two biggest enterprise customers. I monitor Aurora performance and review queries before they reach production. And I mentor three to five support engineers through case reviews and SQL reviews."
</details>

<details>
<summary>6. "How strong are you with JavaScript?"</summary>

See [Handling the JavaScript question](#handling-the-javascript-question).
</details>

<details>
<summary>7. "What tools do you use?"</summary>

"Advanced SQL on Aurora MySQL, Athena and BigQuery; AWS RDS Performance Insights, S3; Apache Airflow; Python and the Linux command line for log analysis; Jira, Zendesk and Slack customer channels; Jenkins and Git for releases; and Claude Code with MCP connectors to Jira, Slack and our databases."
</details>

<details>
<summary>8. "How do you work with Product and Engineering?"</summary>

"I'm the bridge. Before I escalate, I narrow it down and attach the evidence: the query, the logs, the API calls, the steps to reproduce. Engineering can act right away. When an issue spans teams, I break it into pieces with a clear owner each, track every piece and follow up until it's done. I also report recurring issue trends to leadership and turn them into prioritised feedback for Product."
</details>

<details>
<summary>9. "Tell me about your experience with AI."</summary>

"I built Claude Code workflows with MCP connectors to Jira, Slack and our databases. When an escalation comes in, I can pull the ticket history, related Slack threads and run the investigation queries in parallel instead of one after another. It roughly doubled my issue throughput and cut resolution time by about 30 to 40%. I still verify every finding myself before anything goes to a customer or to Engineering. I'm excited about an AI company because I've seen first-hand how much it changes support work."
</details>

<details>
<summary>10. "Are you comfortable being client-facing?"</summary>

"Very. I'm the primary technical contact for our two most valuable enterprise customers. I lead weekly and ad-hoc technical meetings, turn their requirements into clear technical plans, and explain root cause and status to both engineers and business stakeholders, including during high-pressure production issues."
</details>

<details>
<summary>11. "What are your salary expectations?"</summary>

The stated $90k-$120k is a mid-level band. Senior support in the Bay Area is around $120k-$165k base (Chapter 0). Don't anchor inside it before knowing the level.

"I'd like to understand the level and scope first. Is this role scoped at senior level? With my senior escalation experience I want to make sure the level and total compensation match. What's the full range, including bonus and equity, since the company is pre-IPO?"

If pushed: "I'm targeting `<my number>` base." Decide the number before the call.
</details>

<details>
<summary>12. "Are you authorised to work in the US?"</summary>

"Yes, I'm a US citizen. No sponsorship needed."
</details>

<details>
<summary>13. "Remote work, time zones, on-call?"</summary>

"I'm in the San Francisco Bay Area and comfortable working remotely. I've handled production escalations against SLAs, so I'm used to urgent issues. What does the coverage or on-call model look like for this team?"
</details>

<details>
<summary>14. "When could you start? Are you interviewing elsewhere?"</summary>

"I could start `<notice period>`." Only if true: "I'm in conversations with a few other companies, so it would help to know your timeline."
</details>

<details>
<summary>15. "Anything else you'd like me to know?"</summary>

"Two things. First, my background is in marketing technology, so I'd ramp up on your customers' problems quickly. Second, I'm not just a ticket resolver: I build things that make the team faster, like the AI investigation workflow, runbooks and escalation guidelines."
</details>

## Questions to ask Ben

- "Can you share the company name now?"
- "Is the role scoped at senior level, and is there a senior Technical Solutions Engineer band?"
- "What's the full compensation: base range, bonus, equity?"
- "How is the work split between JavaScript and frontend issues, integrations, and data investigations?"
- "Who does the role report to, and how big is the team?"
- "What does the interview process look like? Is there a technical or JavaScript assessment?"
- "Is this a new role from growth, or a backfill?"
- "What's the coverage or on-call expectation for a USA and Canada remote team?"

## Before the call (checklist)

- [ ] Say the 30-second and 60-second pitches out loud twice each
- [ ] Write the complex-issue story in bullets (question 4)
- [ ] Decide my salary target number
- [ ] Notice period / start date ready
- [ ] Resume and this page open, phone charged, quiet room
- [ ] Have a pen for the company name, process and next steps

## After the call

Fill this in right after the call.

| | Notes |
|---|---|
| Company name | |
| Level and pay range | |
| Interview process and timeline | |
| What they asked | |
| What went well | |
| What to improve | |
| Next step and date | |
| Thank-you note sent | |
