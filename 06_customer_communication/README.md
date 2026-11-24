# Chapter 6: Customer and executive communication

[Back to the plan](../README.md) | Previous: [Chapter 5](../05_incidents_and_rca/README.md) | Next: [Chapter 7 - AWS to GCP](../07_aws_to_gcp/README.md)

## Goal

By the end of this chapter you can pass the written ticket-reply exercise, give an executive a 30-second update, explain a technical issue to a non-technical person, and say "no" without losing the customer.

## Why it matters

- Stripe's support loop includes a **written communication exercise**. Many startups use a 45-minute take-home with 2 or 3 tickets.
- One hiring kit calls the ticket exercise "the heaviest-weighted stage: trust it over interview charm".
- OpenAI: "Polished enterprise communication and are calm with high-stakes customers during live incident calls".
- LangChain: "you write succinct, helpful, and accurate responses".

## Time plan (2 hours)

| Step | Minutes |
|---|---|
| Read the key ideas | 20 |
| Do the three ticket exercises (timed) | 45 |
| Compare with the model answers | 15 |
| AI role-plays | 30 |
| Interview questions | 10 |

## The big picture

```mermaid
flowchart LR
    A["Acknowledge<br/>show you read it,<br/>name the impact"] --> B["Answer or plan<br/>what you know,<br/>what you'll do"]
    B --> C["Ask<br/>only the 1-2 questions<br/>that matter"]
    C --> D["Next step<br/>who does what,<br/>by when"]
```

## Key ideas in plain English

**What graders score**

| Criterion | Looks like |
|---|---|
| Accuracy | Nothing false, no guessing presented as fact |
| Diagnosis | Reads the account and context first, asks the right question |
| Empathy | Names the customer's real problem (the board meeting, the go-live), not "sorry for any inconvenience" |
| Ownership | "I will..." not "You need to..." |
| Clarity | Short paragraphs, steps numbered, no jargon |
| Next step | Exact time of the next update |
| Internal note | Shows what you'd actually do behind the scenes |

**Phrases to drop and to use**

| Drop | Use |
|---|---|
| "Sorry for any inconvenience" | "I know your rostering deadline is Friday, so this is urgent for us too." |
| "Please be patient" | "I'll update you by 3 pm PT today, even if we're still working on it." |
| "That's not possible" | "That isn't supported today. Here's what I can do instead: ..." |
| "As I said before" | (Say it again, more clearly.) |
| "You should have..." | "To prevent this next time, ..." |
| "I've escalated this to engineering." (full stop) | "Our engineering team confirmed the cause. A fix is in testing. I'll update you tomorrow at 10:00 PT." |

**Adapt to the audience**

| Audience | Wants | Format |
|---|---|---|
| End user | Get unblocked | Steps, screenshots, one thing at a time |
| Customer admin / IT | Root cause, scope, what to change | Technical detail, logs, config |
| Customer executive | Impact, risk, when it's over, will it happen again | 3-5 sentences, no jargon |
| Your VP | Customer risk, ARR, what you need | Bottom line first |
| Engineering | Facts, repro, evidence | Bug report (Chapter 2) |

**Bottom line up front (BLUF)**

Start with the conclusion. "The export issue is fixed for all three accounts; one still needs a re-run, which I'll do by 5 pm" is better than three paragraphs of history.

**Explaining technical things simply**

Use an analogy, then the specific fact.
"Your identity provider signs every login with a digital stamp. Yesterday your IT team replaced the stamp, but our system still had the old one on file, so it rejected the logins. Uploading the new certificate fixes it."

## Ticket exercises

Set a timer for 15 minutes per ticket. Write the customer reply **and** a one-line internal note. Then compare.

### Ticket A: the angry billing customer

> Subject: CHARGED AGAIN??
>
> We reduced from 5,000 seats to 3,000 at renewal in September. Your invoice today is for 5,000 seats AGAIN. Third month. Our finance team is furious and I am done chasing this. Fix it and refund us or we cancel.

Context (in your tools): the renewal order did reduce the subscription to 3,000 seats. But a second subscription, an "Analytics add-on" sized at 5,000 seats, was never reduced. That is what is billing. You may approve credits up to 3 months.

<details>
<summary>Model answer</summary>

```text
Hi Dana,

You're right, and I'm sorry you've had to chase this three times.

I've looked at your account. Your main subscription was correctly reduced to
3,000 seats in September. The charge you're seeing comes from a separate
Analytics add-on that is also sized by seats, and it was not reduced at
renewal. That's on us: it should have been part of the same change.

What I've done today:
1. Reduced the Analytics add-on to 3,000 seats, effective from 1 September.
2. Issued a credit for the difference for September, October and November
   ($X total). You'll see it on the account within 2 business days.
3. Asked our billing team to send a corrected invoice to your finance team.

You mentioned cancelling. If you still want to, I'll help with that, but I'd
like to confirm the account is billing correctly first so your finance team
has a clean record either way.

I'll check the corrected invoice myself on Thursday and send you a copy.

Best,
<name>
```

Internal note: "Add-on subscription not reduced at renewal; reduced and credited 3 months. Raised Jira BILL-221: renewal flow does not resize seat-based add-ons. Checked: 14 other tenants have the same mismatch. Flagged to billing ops."

Why it scores well: owns the mistake, explains the cause in one sentence, fixes everything without being asked twice, handles "cancel" with respect, gives a dated next step, and the internal note finds the **systemic issue** (the senior move).
</details>

### Ticket B: the vague, urgent one

> Subject: Sync broken
>
> Roster sync is not working. Our semester starts Monday. HELP.

Context: no details. The tenant uses nightly SCIM sync from their identity provider. Your logs show last night's sync completed with 1,240 errors: "attribute 'department' exceeds 64 characters".

<details>
<summary>Model answer</summary>

```text
Hi Marco,

I understand: with the semester starting Monday, students need accounts
in place this week. I'm on it.

I checked your account. Last night's sync ran, but 1,240 users were skipped
because their "department" value is longer than our 64-character limit (for
example "School of Engineering and Applied Sciences - Undergraduate
Programs"). All other users synced normally.

Two ways to fix it, whichever is faster for you:
1. Shorten the department names in your identity provider, or
2. Stop sending the department attribute in the sync. I can walk your admin
   through it in 5 minutes.

Once either is done, I'll trigger a manual sync and confirm the count with
you. If you can't change it before Friday, tell me and I'll find a way to
get those users in before Monday.

I've attached the list of affected users.

I'll check in tomorrow at 10:00 your time.

Best,
<name>
```

Internal note: "1,240 SCIM errors, department > 64 chars. Offered two fixes and a manual sync. Asked product (PROD-88) whether the 64-character limit can be raised or values truncated with a warning. Third tenant this month with the same error. Drafting a KB article."

Why it scores well: does the investigation first instead of asking "what's broken?", names the deadline, gives options, offers a fallback, and turns a repeat issue into a KB article and product feedback.
</details>

### Ticket C: the executive update

Your VP of Customer Success asks in Slack: "Where are we with the Lakeside District escalation? Their CIO is calling our CEO tomorrow."

Facts: 9-day-old issue, grade-book exports missing data for 4% of students. Cause found yesterday: a timezone bug for records created between midnight and 1 am. Fix is in QA, release planned Thursday. Workaround: export by individual class works. Lakeside's renewal ($380k) is in January.

<details>
<summary>Model answer</summary>

```text
Bottom line: cause found, fix ships Thursday, workaround in place today.

- Issue: grade-book exports miss data for ~4% of students (records created 00:00-01:00 local time).
- Cause: timezone bug in the export query. Confirmed yesterday.
- Fix: in QA now, release planned Thursday. I'll confirm with their admin Thursday afternoon.
- Today: per-class export works and their admin is using it. No data is lost, only missing from the export.
- Risk: renewal ($380k, January). The CIO's frustration is mostly about the 9 days it took to find the cause.
- For the CEO call: acknowledge the delay, give the Thursday date, offer a short RCA by Monday.
```

Why it works: conclusion first, every line a fact, the business risk named, and the CEO is given talking points.
</details>

## Saying no without losing the customer

```mermaid
flowchart LR
    A["Understand<br/>the goal behind<br/>the request"] --> B["Be clear<br/>'that isn't supported'"]
    B --> C["Offer what you can<br/>workaround, alternative,<br/>feature request"]
    C --> D["Make the request count<br/>log it with their<br/>use case and impact"]
```

Example: "We can't export raw database backups for a single tenant. If what you need is an archive of your users and activity for compliance, I can schedule the full audit export to your Cloud Storage bucket every week. I've also logged your request with our product team, with your use case."

## Practise with your AI assistant

1. **Timed written exercise.**

   ```text
   You are running the written exercise for a Senior Support Engineer interview
   at a B2B SaaS company. Give me 3 tickets: one angry billing customer, one vague
   urgent technical issue, one where the answer is "no". For each, give me hidden
   context only if I ask a question in my internal note. I write a reply (max 200
   words) and a one-line internal note. Score each 1-5 on accuracy, diagnosis,
   empathy, ownership, clarity, next step. Show a 5/5 version after my attempt.
   ```

2. **Angry customer call.** "Role-play a furious enterprise IT director on a call. Their 20,000 users couldn't log in for 2 hours this morning and this is the second outage this quarter. They threaten to escalate to our CEO and cancel. Interrupt me. React realistically to what I say. Afterwards, tell me which sentence calmed you down and which made it worse."
3. **Translate for an executive.** "Give me a technical paragraph about an incident (Kubernetes, database connection pool, retries). I'll rewrite it for a non-technical CIO in 4 sentences. Grade me on clarity, accuracy and whether I answered 'will it happen again?'"
4. **No-without-losing.** "Give me 5 customer requests I must refuse (custom feature, data we can't share, a refund outside policy, an SLA we don't offer, root access). I'll reply. Rate whether I kept the relationship."

## Interview questions and answers

<details>
<summary>1. "How do you handle an angry customer?"</summary>

"I let them finish and acknowledge the specific impact, not with a generic apology. I separate the emotion from the problem: find out what they need to happen and by when. I'm honest about what we know, take ownership of next steps, and give a time for the next update I know I can meet. If we got something wrong, I say so plainly. Usually the anger is about uncertainty, so a clear plan calms things down more than apologies do."
</details>

<details>
<summary>2. "How do you explain a technical issue to a non-technical stakeholder?"</summary>

"Lead with impact and what happens next, then the cause in one sentence with an analogy if it helps. Skip jargon unless they ask. I check understanding by asking what they need to tell their own leadership, and I give them a short written version they can forward."
</details>

<details>
<summary>3. "Tell me about a time you had to tell a customer something they didn't want to hear."</summary>

Behavioral story (Chapter 17). Show: you were direct early, explained why, offered an alternative, and the relationship survived or improved.
</details>

<details>
<summary>4. "How do you write a good KB article?"</summary>

"Title in the customer's words, matching the error message they'd search for. Who it applies to. Symptoms, cause in one line, numbered steps, how to confirm it worked, and when to contact support. Screenshots where they help. Test it on someone who hasn't seen the issue. Review it when the product changes, and check search data and ticket deflection to see if it works."
</details>

<details>
<summary>5. "A customer asks for an ETA on a fix and engineering won't commit. What do you tell the customer?"</summary>

"The truth: the cause is identified (or not), engineering is working on it, and I'll update them at a set time with more detail. I explain what the fix depends on if that helps. I offer a workaround. I never invent a date. Meanwhile I push internally for at least a target date, with the customer's impact data."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| Long replies with history before the answer | Bottom line first. |
| Generic empathy | Name their real deadline or impact. |
| "Please be patient" | A specific next update time. |
| Asking 8 questions at once | Investigate first, then ask the 1-2 that matter. |
| Promising dates you don't control | Commit to updates, not to engineering's dates. |

## Next

[Chapter 7 - AWS to GCP](../07_aws_to_gcp/README.md): turn your migration into an interview strength.
