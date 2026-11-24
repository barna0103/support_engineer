# Chapter 18: The interview loop and mock interviews

[Back to the plan](../README.md) | Previous: [Chapter 17](../17_behavioral_question_bank/README.md)

## Goal

By the end of this chapter you know what happens in every round of a Bay Area support or escalation loop, you have run at least two full mock loops with your AI assistant, you have sharp questions to ask, and you're ready to negotiate the offer.

## Time plan (3 hours, plus the mocks)

| Step | Minutes |
|---|---|
| Round-by-round guide | 40 |
| Research the company | 40 |
| Mock loop 1 (with AI) | 90 |
| Questions to ask, offer prep | 30 |
| Mock loop 2 (a few days later) | 90 |

## The big picture

```mermaid
flowchart LR
    A["Apply / referral"] --> B["Recruiter screen<br/>30 min"]
    B --> C["Hiring manager<br/>45 min"]
    C --> D["Technical screen<br/>or take-home"]
    D --> E["Onsite loop<br/>4-6 rounds,<br/>often one day"]
    E --> F["Debrief<br/>and references"]
    F --> G["Offer<br/>and negotiation"]
```

Typical timeline: 2 to 5 weeks from first call to offer. Referrals usually move faster.

## Round by round

### 1. Recruiter screen (30 min)

| They check | Prepare |
|---|---|
| Background fits the level | Your 30-second pitch (Chapter 0) |
| Why this company, why now | One specific reason about their product |
| Logistics | Location, hybrid days, start date, work authorisation |
| On-call, shifts, weekends | Ask what the rotation looks like |
| Salary expectations | See [Offer and negotiation](#offer-and-negotiation) |

Ask: "What does the rest of the process look like, and what does each round focus on?" Then prepare for exactly those rounds.

### 2. Hiring manager (45 min)

Mix of background, a behavioral question or two, and a technical conversation about your hardest problems. They're asking themselves: **"Would I trust this person with my biggest customer on their worst day?"**

Prepare: 2-3 deep technical stories, your incident story, why escalations (not SWE or SRE), and good questions about the team.

### 3. Technical screen or take-home

| Format | Prepare with |
|---|---|
| SQL questions | Chapter 3 problems, Chapter 8 BigQuery |
| Linux and scripting (often on HackerRank or CoderPad) | Chapters 12 and 13 |
| Take-home troubleshooting case or written exercise | Chapters 1 and 6 |
| Technical Q&A (HTTP, DNS, APIs, SSO, cloud) | Chapters 7, 9, 11 |

Tip from 2026 reports: online assessment tools can be glitchy. Use a good connection and browser, and if it breaks, email the recruiter immediately with screenshots.

### 4. Onsite loop rounds

| Round | What it looks like | What scores well | Chapter |
|---|---|---|---|
| Live troubleshooting | A broken environment or role-play. An engineer plays the customer: "I want to do X but it's not working." | Clarify, scope, hypotheses, narrate, verify, communicate | 1, 9, 12 |
| Written exercise | Reply to 2-3 tickets plus internal notes, 30-60 min | Diagnosis first, ownership, clarity, next step, spotting the systemic issue | 6 |
| SQL / data | Live queries, slow-query diagnosis | Correctness, NULLs, fan-out, explaining the plan | 3, 8 |
| Systems / architecture | "Draw how a request flows through our product. Where can it break?" | Clear layers, failure modes, observability | 4, 9, 12 |
| Scripting | Parse logs, call an API, 20-30 min | Working code, edge cases, narration | 13 |
| Incident deep dive | "Walk me through an incident you led." | Role, decisions, comms, follow-through | 5 |
| Behavioral / values | 4-6 "tell me about a time" questions | STAR, specifics, "I", numbers | 16, 17 |
| Cross-functional | A CSM, TAM, PM or engineer | Collaboration, escalations, influence | 2, 15 |
| Presentation (some senior roles) | 15-20 min on a past project or a case | Clear story, impact, handling questions | 15 |

**For the live troubleshooting round, a script to follow**

1. "Before I touch anything, can I ask a few questions?" Clarify the goal and the symptom.
2. Restate the problem in one sentence.
3. Say your plan: "I'll start by checking X, because Y."
4. Narrate every command or check and what the result means.
5. When stuck: "My hypothesis was X, this rules it out. Next most likely is Y."
6. When fixed: verify like the customer would, then summarise cause, fix and prevention.
7. Tell the "customer" what happened in plain English.

## Research the company (40 minutes, before every loop)

| Look at | Why |
|---|---|
| The product: sign up, try it, read the docs | You'll understand their tickets and impress every interviewer |
| Their status page and incident history | Real failure modes; great material for questions |
| Their public API docs and error codes | Likely troubleshooting scenarios |
| Their support site and community forum | What customers struggle with |
| Job post, line by line (Chapter 0 prompt) | Which chapters and stories to prioritise |
| Engineering blog, recent news, funding, AI announcements | Questions and "why us" |
| Glassdoor or Blind interview reports | Round formats; treat with caution |
| Interviewers on LinkedIn | Their background shapes their questions |

Prompt: "Here's the company's product page, docs and status page history: (paste). Predict the 10 most likely support tickets and 5 likely troubleshooting scenarios for their interview. Then quiz me on them."

## Mock interviews with your AI assistant

### Mock loop (90 minutes, do it twice)

Run these as separate chats, one round each, with a timer. Answer out loud first, then type.

**Round 1: Hiring manager (20 min)**

```text
You are the hiring manager for a Senior Escalation Engineer at <company>,
a Bay Area SaaS company that <one-line description>. My background: 5+ years
L2/L3 support for a bulk-subscription cloud SaaS, 2 years QA, AWS (Athena,
Aurora, S3) to GCP (BigQuery, GCS), Jira, Datadog. Run a 20-minute hiring
manager interview: background, motivation, one deep technical story, one
behavioral question, and leave time for my questions. Ask one question at a
time. At the end, give me hire / lean hire / lean no / no with reasons.
```

**Round 2: Live troubleshooting (25 min)**

```text
Run a live troubleshooting interview. You play the customer and the
environment for <company>'s product. One hidden root cause plus one red
herring. Reveal facts only when I ask or name a specific check. Show realistic
log lines, curl output, dashboard numbers or kubectl output when I ask. After I
explain the cause and fix and give the customer a summary, score me 1-5 on
clarifying, scoping, hypotheses, narration, verification, communication.
```

**Round 3: Written exercise (20 min)**

```text
Give me 2 customer tickets for <company>'s product: one angry, one vague and
urgent. Include hidden account context I can only see if I mention checking it
in my internal note. I write the replies (max 200 words) and internal notes.
Grade like a support hiring panel and show a 5/5 version.
```

**Round 4: Behavioral (25 min)**

```text
Run a 25-minute behavioral interview for a senior support role. 5 questions
covering: customer conflict, ownership, failure, influence without authority,
working under pressure. Ask two follow-ups per answer, at least one probing
whether I personally did the work. Score each answer and give an overall
hire decision with the competencies I showed and missed.
```

**After each mock loop**, ask: "Summarise my three biggest weaknesses across all rounds and give me a 3-day plan to fix them, using these chapters: (paste plan table)."

### Practise with a human too

- Ask a friend or colleague to play the customer in the troubleshooting round. Humans interrupt and react in ways AI doesn't.
- Record yourself answering three behavioral questions. Watch it once. You'll notice filler words and long setups immediately.

## Questions to ask them

Pick 2-3 per interviewer, matched to their role. Never say "no questions".

**About the role and team**

- "What does a great first 90 days look like for this role?"
- "What's the split between ticket work, incidents, and project work like tooling or KB?"
- "What are the hardest kinds of escalations the team handles today?"
- "How is the on-call rotation set up, and how often do pages happen?"

**About engineering and escalations**

- "How do escalations from support to engineering work? What makes engineering trust a support escalation here?"
- "Can support engineers read code, open PRs or access production read replicas?"
- "Who runs customer communication during incidents?"

**About AI and tooling**

- "How is the team using AI in support today, and what's next?"
- "Who owns the knowledge base and the support tooling?"

**About success and growth**

- "How do you measure success for this role?"
- "Is there a senior or staff individual contributor path for escalation engineers?"
- "What did the last person in this role go on to do?"

**About challenges**

- "What's the biggest challenge the support team faces this year?"
- "Looking at your recent status page incidents, how did support take part in those?" (shows you did research)

**To close**

- "Is there anything about my background that makes you hesitate? I'd like the chance to address it."

## The day before and the day of

| When | Do |
|---|---|
| Day before | Re-read your 12 stories (bullets only), the job post, and your company research. Light review only. Sleep. |
| 1 hour before | Test camera, mic, screen share, internet. Close notifications. Water nearby. |
| Start of each round | Ask the interviewer's name and role if not known. Smile. |
| During | Think out loud. Ask clarifying questions. It's fine to say "Let me think for a moment." |
| If you don't know | "I haven't worked with that directly. Here's how I'd figure it out..." Never bluff. |
| End of each round | Your prepared questions. Thank them. |
| Same day | Short thank-you note to the recruiter (and interviewers if you have their emails), mentioning one specific thing from the conversation. |

## Offer and negotiation

**Know the numbers first** (Chapter 0):

| Reference | Range |
|---|---|
| Large SaaS, senior support, SF base | about $120k to $165k |
| Escalation engineer, well-funded startup, SF | about $130k to $180k plus equity |
| Top-paying companies and AI labs | $180k to $260k base plus equity |
| Total pay at large public companies | often $160k to $230k including stock and bonus |

California job posts must include the pay range. Use the posted range as your anchor.

**Rules**

- **Delay giving a number** in the recruiter screen if you can: "I'd like to learn more about the role first. What's the range for this position?" If pushed, give a range near the top of the posted range, based on research.
- **Get the offer in writing**: base, bonus, equity (amount, vesting schedule, cliff, the current share value), sign-on, level/title, start date, on-call pay, remote or hybrid terms.
- **Negotiate with enthusiasm**: "I'm excited about this role. Based on my experience with L3 escalations, two clouds and automation, and the market for this level, I was hoping for a base closer to $X. Is there flexibility?"
- **Negotiate the whole package**: base, equity, sign-on bonus, level (often the biggest lever), start date, learning budget.
- **Competing offers** are the strongest lever. Be honest about them.
- **Level matters**: being hired as "Senior" vs "Staff" or "II" vs "III" changes pay and growth for years. Ask how levels are defined.
- **Don't accept on the call.** "Thank you, I'd like a day or two to review it in full."

Prompt: "Role-play a recruiter making me an offer of (numbers) for a Senior Escalation Engineer in San Francisco. Push back realistically when I negotiate. Afterwards, tell me what I left on the table."

## Your first 90 days (for "what would you do first?")

| Phase | Focus |
|---|---|
| Days 1-30: learn | Product deep dive, architecture walkthroughs with engineers, shadow escalations and on-call, read the last 6 months of postmortems, meet engineering, product and CS counterparts |
| Days 31-60: contribute | Own escalations end to end, join on-call, fix the first runbook or KB gaps you hit, find one recurring issue and quantify it |
| Days 61-90: improve | Deliver one improvement (a tool, an alert, a KB set, an AI triage experiment), start mentoring, share a data-backed proposal for product or process |

## Final checklist

- [ ] 30-second pitch and "tell me about yourself" ready (Ch 0, 16)
- [ ] 12 stories written and practised out loud (Ch 16)
- [ ] 40 behavioral questions practised at least once (Ch 17)
- [ ] Troubleshooting method automatic, including narration (Ch 1)
- [ ] 12 SQL problems solved without peeking (Ch 3)
- [ ] Incident story ready for a deep dive (Ch 5)
- [ ] Written exercise practised twice (Ch 6)
- [ ] AWS to GCP story and BigQuery depth (Ch 7, 8)
- [ ] HTTP, DNS, TLS, SSO answers fluent (Ch 9, 11)
- [ ] One live Python round passed with the AI interviewer (Ch 13)
- [ ] AI-in-support story with a metric (Ch 14)
- [ ] Two full mock loops done
- [ ] Company research done, 3 questions per interviewer
- [ ] Salary range researched and target number decided

Good luck. You've done this job for years. The interview is just the place where you show it clearly.

[Back to the plan](../README.md)
