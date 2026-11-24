# Chapter 16: Behavioral foundations and your story bank

[Back to the plan](../README.md) | Previous: [Chapter 15](../15_support_ops_and_leadership/README.md) | Next: [Chapter 17 - Behavioral question bank](../17_behavioral_question_bank/README.md)

## Goal

By the end of this chapter you can tell any work story in about 2 minutes using STAR, you know which qualities support and escalation loops score, and you own a **story bank of 12 stories** that covers almost every behavioral question.

## Why it matters

- Every loop has at least one behavioral round. In support loops, behavioral signals also come from the technical rounds ("how did you talk to the customer?").
- Databricks: "every candidate is evaluated against the same core competencies". Interviewers fill in a scorecard, and **vague answers can't be scored**.
- Support is a people job under pressure. Hiring managers often say they hire on judgement and communication, then train the product.
- Senior candidates usually fail behavioral rounds for two reasons: **no specifics**, and **"we" instead of "I"**.

## Time plan (3 hours, spread over a week)

| Step | Minutes |
|---|---|
| Read the key ideas | 25 |
| Brainstorm 20 story candidates | 30 |
| Write 12 stories with the template | 90 |
| Practise 4 out loud with the AI grader | 35 |

## The big picture

```mermaid
flowchart LR
    S["Situation<br/>15%<br/>context, stakes"] --> T["Task<br/>10%<br/>your responsibility"]
    T --> A["Action<br/>50-60%<br/>what YOU did, why,<br/>in what order"]
    A --> R["Result<br/>15-20%<br/>numbers, outcome,<br/>what you learned"]
```

The Action is the score. Most people spend too long on the Situation.

## Key ideas in plain English

**What support and escalation interviewers score**

| Competency | What they want to hear |
|---|---|
| Customer focus | You understood the customer's real problem and went beyond the ticket |
| Ownership | You drove it to the end, even across teams and outside your job description |
| Problem solving | A clear method under ambiguity, data before opinion |
| Composure under pressure | Calm, structured, honest during incidents and with angry people |
| Communication | Right message for the audience, written and spoken |
| Collaboration and conflict | You disagreed well and kept relationships |
| Influence without authority | You changed something you didn't control, with data |
| Learning and adaptability | You learned something new fast (your GCP migration!) |
| Judgement and prioritisation | You made trade-offs and explained them |
| Leadership and mentoring | You made others better |
| Failure and self-awareness | You own mistakes and changed something because of them |
| Bias for improvement | You fixed the system, not just the instance |

**STAR, with rules**

- **Situation**: 2-3 sentences. When, where, what's at stake. Use a number: "a 30,000-seat university, two weeks before semester start".
- **Task**: 1 sentence. What was **your** job here?
- **Action**: 3-5 concrete steps, in order, with the reasoning. "I" not "we". Include one moment of judgement ("I decided to... because...").
- **Result**: numbers (time, customers, tickets, money, CSAT), what happened next, and a short lesson.
- **Length**: about 2 minutes. Stop. Let them ask follow-ups. A 6-minute answer loses the interviewer.

**Variants** you may hear about: STAR-L (adds Learning), CAR (Challenge, Action, Result), SOAR. They're all the same idea. Always end with what you learned or would do differently.

**"I" vs "we"**

- "We fixed it" tells the interviewer nothing about you.
- Say "I" for your actions and decisions, "we" or "the team" for shared results.
- Being generous to others is good: "The engineer found the line of code; I'd narrowed it to that service and release."

**Numbers make stories credible**

Use exact numbers if you know them, honest estimates if you don't ("roughly 40 tickets a week"). Good units: users and seats, tenants, ARR, hours saved, tickets prevented, MTTR, CSAT, SLA percentage.

**Failure questions**

- Pick a **real** failure with real consequences, not a disguised strength ("I work too hard").
- Own it in one sentence, without blaming anyone.
- Spend most of the answer on what you did to fix it and what you changed so it doesn't happen again.
- Show the change stuck: "Since then, I always..."

**Follow-up questions are the real test**

Interviewers dig to see if the story is real and how deep your role went:

- "What exactly did you say to the customer?"
- "Why did you choose that over the alternative?"
- "What would you do differently?"
- "What did your manager think?"
- "How did you measure that?"

Know each story well enough to go three levels deep.

## Build your story bank

**Step 1: brainstorm** 20 candidates in 30 minutes. Prompts to jog your memory:

- The hardest technical problem you solved.
- An incident you led or played a key role in.
- The angriest customer you turned around.
- A time you said no to a customer or to your manager.
- A disagreement with an engineer or PM.
- A mistake you made that affected a customer.
- Something you automated or a tool you built.
- A process you changed.
- Someone you mentored.
- Something new you learned fast (AWS to GCP).
- A time you had too many urgent things at once.
- A bug you found that others missed (your QA background).
- A time you went far beyond your role.
- A time you used data to change a decision.
- A time you didn't know the answer.
- A big enterprise escalation with executive attention.
- A time you received hard feedback.
- A time you improved documentation or the KB.
- A time you worked across time zones or teams.
- A time you used AI in your work.

**Step 2: pick 12** that together cover all the competencies. Each story usually covers 2-4 competencies.

**Step 3: write them** with the [story template](story_bank_template.md). Bullet points, not scripts. You want to sound natural, not recited.

**Step 4: map them**

| # | Story (short name) | Customer | Ownership | Problem solving | Pressure | Conflict | Influence | Learning | Failure | Mentoring | Improvement |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | SSO outage at 30k-seat university | x | x | x | x | | | | | | x |
| 2 | Bulk-provisioning incident, detected from tickets | | x | x | x | | x | | | | x |
| 3 | AWS to GCP support readiness | | x | | | | x | x | | x | x |
| 4 | Pushed back on "works as designed" | x | | | | x | x | | | | |
| 5 | My wrong workaround that caused data issues | x | x | | | | | | x | | x |
| 6 | Weekly SLA report automation | | x | | | | | x | | | x |
| 7 | Mentoring the new L2 who escalated everything | | | | | x | | | | x | x |
| 8 | Furious CIO at renewal time | x | | | x | | x | | | | |
| 9 | Bug others missed (QA instinct) | x | x | x | | | | | | | |
| 10 | Too many P1s at once | x | | | x | | | | | | |
| 11 | AI triage prototype | | x | x | | | x | x | | | x |
| 12 | Hard feedback from my manager | | | | | | | x | x | | |

(These are examples. Replace every row with your own real stories.)

## A complete example

**Question**: "Tell me about a time you handled a high-pressure customer situation."

> **Situation.** Two weeks before semester start, a university with 30,000 seats lost SSO login for all students one morning. Their CIO emailed our CEO directly. Renewal was due in three months.
>
> **Task.** I was the senior escalation engineer on shift, so I owned the technical investigation and the customer communication.
>
> **Action.** First, I checked whether it was only them: our SSO error rates were normal for other tenants, so this was specific to their setup. I confirmed admins could still log in with break-glass passwords, so they weren't completely locked out, and told the customer within 15 minutes what we knew and that I'd update every 30 minutes. In our auth logs I saw signature validation failures starting at 07:58. I compared the certificate fingerprint in their IdP metadata with ours and they didn't match: their IT team had rotated the signing certificate that morning as part of a planned change, without updating us. Rather than just telling them "it's your side", I set up a call with their identity admin and walked them through uploading the new certificate. I tested with one user, then asked them to confirm with a group of students.
>
> **Result.** Login was restored 52 minutes after the first report. I sent the CIO a short summary with the cause and a prevention plan the same day. Then I wrote a KB article on certificate rotation and pushed product for a 30-day expiry warning email to admins, which shipped the next quarter. SSO certificate tickets dropped by about 70%. The customer renewed. What I learned: in an outage, the first 15 minutes of communication set the tone for everything after.

Why this scores well: clear stakes, a clear personal role, decisions with reasons, customer communication, a fix, a systemic prevention, numbers, and a lesson. About 2 minutes spoken.

## Practise with your AI assistant

1. **Story miner.**

   ```text
   Interview me to find behavioral stories. I'm a senior support engineer (5+
   years L2/L3 SaaS, 2 years QA, AWS to GCP migration, bulk-subscription
   customers). Ask me one question at a time about my experience (hardest
   problem, conflicts, failures, incidents, mentoring, automation). Dig for
   details and numbers. After 15 questions, list the 12 best stories you heard
   and which competencies each covers. Point out gaps.
   ```

2. **STAR grader.** "Here's my story for 'tell me about a time you failed': (paste or type). Score it 1-5 for: structure, specific actions, 'I' vs 'we', numbers, lesson, length. Then rewrite it to 5/5 using only facts I gave you, and list the questions I should answer to make it stronger."
3. **Follow-up drill.** "I'll tell you a story. Ask me 5 follow-up questions, each deeper than the last, like a skeptical senior interviewer checking whether the story is real and how much I did myself."
4. **Timer coach.** "I'll type my answer as I'd speak it. Estimate how long it would take to say (150 words is about 1 minute). Tell me what to cut to get it under 2 minutes without losing the action."

## Interview questions and answers

<details>
<summary>1. "Tell me about yourself." (opens most behavioral rounds)</summary>

Present, past, future, in about 60-90 seconds. "I'm a senior support engineer at (company), where I handle L2 and L3 escalations for a cloud SaaS platform sold to organisations in bulk. (Present: one proof point.) Before that, two years in QA, which is why I'm strong at reproducing and isolating issues. (Past.) I'm looking for an escalation engineering role where I go deeper technically and build tooling and AI automation that scales the team. (Future, tied to this job.)"
</details>

<details>
<summary>2. "What's your greatest strength?"</summary>

Pick one that matters for the role and prove it with a story in 30 seconds. "Getting to root cause in ambiguous problems. For example... (one sentence story with a number)." Avoid a list of adjectives.
</details>

<details>
<summary>3. "What's your biggest weakness?"</summary>

A real, non-fatal weakness, what you're doing about it, and evidence of progress. Example: "I used to hold on to hard escalations too long because I wanted to solve them myself. Now I time-box: if I haven't made progress in 2 hours on a P1, I bring in the owning engineer with what I've ruled out. It's cut our time to resolution on the hard cases." Avoid fake weaknesses ("perfectionism").
</details>

<details>
<summary>4. "Tell me about a time you failed."</summary>

Use your failure story. Own it in one sentence, spend most of the time on the fix and the change, and finish with "since then I always...". Example themes: a workaround you gave that caused a data issue; a severity you under-called; an update you promised and missed.
</details>

<details>
<summary>5. "Why should we hire you?"</summary>

Three points tied to their job post, each with proof: "First, I've owned L3 escalations on enterprise SaaS for five years (proof). Second, my QA background makes me unusually good at reproduction and clear bug reports (proof). Third, I've worked across AWS and GCP and I automate my work in Python and SQL, which matches what you're looking for in (specific line from their post)."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| Hypothetical answers ("I would...") to "tell me about a time" | A real, specific past example. |
| 5-minute stories | 2 minutes, then let them ask. |
| "We" all the way through | "I" for your actions. |
| No result, or no numbers | Outcome + metric + lesson. |
| Blaming customers, colleagues or managers | Neutral facts, focus on what you did. |
| The same story for every question | 12 stories, mapped to competencies. |

## Next

[Chapter 17 - Behavioral question bank with model answers](../17_behavioral_question_bank/README.md): 40 questions to practise with your stories.
