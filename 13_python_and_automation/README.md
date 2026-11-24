# Chapter 13: Python and Bash automation

[Back to the plan](../README.md) | Previous: [Chapter 12](../12_linux_containers_kubernetes/README.md) | Next: [Chapter 14 - AI in support](../14_ai_in_support/README.md)

## Goal

By the end of this chapter you can pass a 20 to 30 minute live scripting round in Python (parse a log, call an API with pagination and retries, reconcile two files) and talk about automation you built in a way that shows impact.

## Why it matters

- Nearly every senior post lists Python or Bash. OpenAI: "scripting or software engineering (e.g., Python or similar) to automate repetitive tasks and integrate tools".
- Datadog's screen: "10 minutes on writing functions and dictionary and writing Cron script in Bash".
- Zact: "you have written automation tools that saved real time, not just one-off scripts".
- Braintrust and Cogent: "ship small fixes, scripts, and internal tooling yourself".

Support scripting rounds are **not LeetCode**. They test practical tasks: text, dicts, files, HTTP, errors.

For a full refresher, use the companion course: [Python in 5 days](https://github.com/barna0103/python).

## Time plan (3 hours)

| Step | Minutes |
|---|---|
| The core toolkit | 30 |
| Five practice tasks (timed, 15-20 min each) | 90 |
| Bash tasks | 20 |
| AI mock round and interview questions | 40 |

## The big picture

```mermaid
flowchart LR
    I["Input<br/>log file, CSV,<br/>API, database"] --> P["Parse<br/>split, regex,<br/>json, csv"]
    P --> T["Transform<br/>dicts, Counter,<br/>sort, filter"]
    T --> O["Output<br/>report, CSV,<br/>Slack message, ticket"]
    E["Errors<br/>bad lines, timeouts,<br/>429s, missing keys"] -.-> P
    E -.-> T
```

How to behave in a live round:

1. **Restate the task and ask about the input** ("Is every line in this format? How big is the file?").
2. **Start simple**, working end to end, then improve.
3. **Talk while you type.**
4. **Run it on a small example** and check the output by hand.
5. **Mention edge cases** even if you don't code them all: empty file, bad lines, time zones, huge files.

## The core toolkit

| Need | Python |
|---|---|
| Read a file line by line (works for huge files) | `with open(path) as f: for line in f:` |
| Count things | `from collections import Counter; c = Counter(); c[key] += 1; c.most_common(5)` |
| Group things | `from collections import defaultdict; groups = defaultdict(list)` |
| Pull fields out of text | `re.search(r"tenant_id=(\d+)", line)` |
| JSON | `json.loads(text)`, `json.dumps(obj, indent=2)` |
| CSV | `csv.DictReader(f)`, `csv.DictWriter(f, fieldnames=[...])` |
| Dates | `datetime.fromisoformat("2026-11-19T16:02:11+00:00")`, `timedelta(minutes=5)` |
| HTTP | `requests.get(url, headers=..., params=..., timeout=10)` |
| Command-line arguments | `argparse` |
| Secrets | `os.environ["BS_TOKEN"]`, never hard-coded |
| Sort by a field | `sorted(rows, key=lambda r: r["count"], reverse=True)` |

## Practice tasks

Try each one yourself first, with a timer. Then open the solution.

Sample log line used in tasks 1 and 2:

```text
2026-11-19T16:02:11Z ERROR auth-service tenant_id=1042 request_id=7f3a9c latency_ms=24258 msg="Token validation failed: upstream timeout"
```

<details>
<summary>Task 1 (15 min): count ERROR lines per service and the top 3 error messages.</summary>

```python
import re
from collections import Counter

LINE = re.compile(
    r'^(?P<ts>\S+) (?P<level>\w+) (?P<service>\S+) .*?msg="(?P<msg>[^"]*)"'
)

def summarise_errors(path):
    by_service = Counter()
    by_message = Counter()
    bad_lines = 0
    with open(path, encoding="utf-8") as f:
        for line in f:
            m = LINE.match(line)
            if not m:
                bad_lines += 1
                continue
            if m["level"] != "ERROR":
                continue
            by_service[m["service"]] += 1
            by_message[m["msg"]] += 1
    return by_service, by_message.most_common(3), bad_lines

if __name__ == "__main__":
    services, top_msgs, bad = summarise_errors("app.log")
    for service, n in services.most_common():
        print(f"{service:20} {n}")
    print("Top messages:", top_msgs)
    print("Unparsed lines:", bad)
```

Talking points: streaming line by line handles big files; counting unparsed lines instead of crashing; a named regex makes it readable.
</details>

<details>
<summary>Task 2 (20 min): find the incident window: 1-minute buckets with 10+ errors, and which tenants were affected.</summary>

```python
import re
from collections import Counter, defaultdict
from datetime import datetime

LINE = re.compile(r'^(?P<ts>\S+) (?P<level>\w+) \S+ .*?tenant_id=(?P<tenant>\d+)')

def incident_window(path, threshold=10):
    per_minute = Counter()
    tenants_per_minute = defaultdict(set)
    with open(path, encoding="utf-8") as f:
        for line in f:
            m = LINE.match(line)
            if not m or m["level"] != "ERROR":
                continue
            ts = datetime.fromisoformat(m["ts"].replace("Z", "+00:00"))
            minute = ts.replace(second=0, microsecond=0)
            per_minute[minute] += 1
            tenants_per_minute[minute].add(m["tenant"])

    hot = sorted(minute for minute, n in per_minute.items() if n >= threshold)
    if not hot:
        return None
    tenants = set().union(*(tenants_per_minute[m] for m in hot))
    return {
        "start": hot[0].isoformat(),
        "end": hot[-1].isoformat(),
        "hot_minutes": len(hot),
        "errors": sum(per_minute[m] for m in hot),
        "tenants_affected": len(tenants),
    }

print(incident_window("app.log"))
```

Edge cases to mention: gaps between hot minutes (one window or two?), time zones (log is UTC), the threshold is a choice and should be relative to normal traffic.
</details>

<details>
<summary>Task 3 (20 min): fetch all open P1 tickets from a paginated API, with retries on 429 and 5xx.</summary>

```python
import os
import random
import time
import requests

BASE_URL = "https://helpdesk.example.com/api/v2"
TOKEN = os.environ["HELPDESK_TOKEN"]

session = requests.Session()
session.headers["Authorization"] = f"Bearer {TOKEN}"

def get_with_retry(url, params=None, max_attempts=5):
    for attempt in range(1, max_attempts + 1):
        resp = session.get(url, params=params, timeout=10)
        if resp.status_code == 429 or resp.status_code >= 500:
            wait = float(resp.headers.get("Retry-After", 2 ** attempt))
            time.sleep(wait + random.uniform(0, 0.5))
            continue
        resp.raise_for_status()
        return resp.json()
    raise RuntimeError(f"Gave up after {max_attempts} attempts: {url}")

def open_p1_tickets():
    tickets = []
    url = f"{BASE_URL}/tickets"
    params = {"status": "open", "priority": "P1", "per_page": 100}
    while url:
        data = get_with_retry(url, params)
        tickets.extend(data["tickets"])
        url = data.get("next_page")      # full URL of the next page, or None
        params = None                    # the next_page URL already has the params
    return tickets

if __name__ == "__main__":
    p1 = open_p1_tickets()
    print(f"{len(p1)} open P1 tickets")
```

Talking points: `timeout` so it can't hang; respects `Retry-After`; exponential backoff with jitter; follows pagination until the end (the classic bug is reading only page one); token from the environment.
</details>

<details>
<summary>Task 4 (15 min): reconcile two CSV exports: users in the customer's roster but not in our system, and the reverse.</summary>

```python
import csv

def load_emails(path, column="email"):
    with open(path, newline="", encoding="utf-8-sig") as f:   # utf-8-sig strips Excel's BOM
        return {row[column].strip().lower() for row in csv.DictReader(f) if row.get(column)}

roster = load_emails("customer_roster.csv")
ours = load_emails("brightseat_users.csv")

missing_in_ours = sorted(roster - ours)
extra_in_ours = sorted(ours - roster)

print(f"Roster: {len(roster)}  Ours: {len(ours)}")
print(f"Missing in Brightseat: {len(missing_in_ours)}")
print(f"In Brightseat but not in roster: {len(extra_in_ours)}")

with open("missing_users.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["email"])
    writer.writerows([e] for e in missing_in_ours)
```

Talking points: normalising (strip, lowercase) before comparing; `utf-8-sig` for Excel files; sets make the comparison simple and fast; output a file the customer can act on.
</details>

<details>
<summary>Task 5 (20 min): a small CLI that reports SLA breaches from a ticket CSV, with a --priority option.</summary>

```python
import argparse
import csv
from datetime import datetime

TARGET_MINUTES = {"P1": 30, "P2": 120, "P3": 480, "P4": 1440}

def parse(ts):
    return datetime.fromisoformat(ts) if ts else None

def breaches(path, now, priority=None):
    out = []
    with open(path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            if priority and row["priority"] != priority:
                continue
            created = parse(row["created_at"])
            responded = parse(row["first_response_at"]) or now   # unanswered = still waiting
            waited = (responded - created).total_seconds() / 60
            if waited > TARGET_MINUTES[row["priority"]]:
                out.append((row["ticket_id"], row["priority"], round(waited)))
    return sorted(out, key=lambda t: t[2], reverse=True)

def main():
    ap = argparse.ArgumentParser(description="First-response SLA breaches")
    ap.add_argument("csv_path")
    ap.add_argument("--priority", choices=sorted(TARGET_MINUTES))
    ap.add_argument("--now", help="ISO time to measure open tickets against (default: now)")
    args = ap.parse_args()
    now = datetime.fromisoformat(args.now) if args.now else datetime.now().astimezone()
    rows = breaches(args.csv_path, now, args.priority)
    print(f"{len(rows)} breaches")
    for ticket_id, prio, minutes in rows[:20]:
        print(f"{ticket_id}  {prio}  {minutes} min")

if __name__ == "__main__":
    main()
```

Talking points: unanswered tickets count as still waiting (otherwise they silently disappear); a `--now` option makes results reproducible and testable; timestamps must all be time-zone aware (or all naive), otherwise the subtraction fails.
</details>

## Bash tasks

<details>
<summary>B1: a cron job that checks an endpoint every 5 minutes and logs failures.</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail

URL="https://app.brightseat.com/health"
LOG="/var/log/brightseat_health.log"

code=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "$URL" || echo "000")
if [[ "$code" != "200" ]]; then
  echo "$(date -u +%FT%TZ) health check failed: HTTP $code" >> "$LOG"
fi
```

Crontab entry (`crontab -e`):

```text
*/5 * * * * /usr/local/bin/health_check.sh >> /var/log/health_check_cron.log 2>&1
```

Talking points: `set -euo pipefail` (stop on errors, unset variables, failed pipes); `--max-time`; absolute paths; logging stderr from cron.
</details>

<details>
<summary>B2: top 5 tenants by number of 5xx errors in today's logs.</summary>

```bash
grep -E ' (5[0-9]{2}) ' access-$(date -u +%F).log \
  | grep -oE 'tenant_id=[0-9]+' \
  | sort | uniq -c | sort -rn | head -5
```
</details>

<details>
<summary>B3: loop over a list of tenant IDs and call an API for each.</summary>

```bash
while read -r tenant; do
  status=$(curl -s -H "Authorization: Bearer $BS_TOKEN" \
    "https://api.brightseat.com/v2/tenants/$tenant/sso" | jq -r '.status')
  echo "$tenant,$status"
done < tenants.txt > sso_status.csv
```
</details>

## Talking about automation you built

Interviewers want **impact**, not code. Use this shape:

> "Every Monday, two of us spent about 3 hours pulling SLA numbers from Jira and BigQuery by hand. I wrote a Python script that runs the queries, builds the report and posts it to Slack. It runs on a schedule now. That saved about 150 hours a year, and the numbers are consistent because the definition lives in one place."

Ideas if you need more automation stories: bulk seat reclaim script with dry-run mode; a log-search helper that takes a request ID and returns the trace link; a script that validates CSV rosters before upload; a Jira-to-BigQuery export for escalation trends; a health-check of SSO configuration across top tenants.

## Practise with your AI assistant

1. **Live coding round.**

   ```text
   You are interviewing me for a Senior Support Engineer. Give me a practical
   Python task (log parsing, API pagination, CSV reconciliation or JSON
   transformation) with a small sample input. 20 minutes. I'll paste my code
   step by step. Behave like a real interviewer: answer clarifying questions,
   ask "what if the file is 10 GB?" or "what if the API returns 429?", and at
   the end score me on correctness, readability, edge cases and communication.
   ```

2. **Code review.** "Here's a script I wrote at work: (paste, with secrets removed). Review it like a senior engineer: bugs, edge cases, readability, security. Then help me describe its impact in two sentences."
3. **Bash drill.** "Give me 8 log-analysis tasks to solve with grep, awk, sort, uniq, cut and jq. Provide a 15-line sample log. Check my one-liners."
4. **Automation idea generator.** "Here are the repetitive tasks in my week: (list). Rank them by time saved vs effort to automate, and sketch the first version of the top one."

## Interview questions and answers

<details>
<summary>1. "Tell me about something you automated."</summary>

Problem (time wasted, errors) → what you built (keep tech to one sentence) → how it runs (scheduled, safe dry-run) → impact in hours or errors saved → what you'd improve. See the example above.
</details>

<details>
<summary>2. "How would you process a 10 GB log file in Python?"</summary>

"Stream it line by line with a `for` loop over the file object, so memory stays flat; never `read()` the whole thing. Use counters and aggregates instead of storing lines. Precompile regexes. If it's gzipped, use `gzip.open`. If it's still too slow, filter first with `grep`, split the file and process in parallel, or load it into BigQuery and use SQL."
</details>

<details>
<summary>3. "How do you make a script safe to run against production?"</summary>

"Dry-run by default with an explicit flag to make changes; read-only credentials unless writing is necessary; limit the scope with explicit tenant IDs; log every action; handle errors and partial failures so it can be re-run safely (idempotent); have it reviewed; test in staging first. For data changes, back up what you touch."
</details>

<details>
<summary>4. "What's the difference between a list, a dict and a set, and when do you use each?"</summary>

"A list is ordered and allows duplicates: rows in order. A dict maps keys to values: look up a tenant by ID, count by key. A set holds unique items with fast membership tests: comparing two user lists. Picking the right one often makes the code shorter and much faster."
</details>

<details>
<summary>5. "How do you handle errors when calling an external API?"</summary>

"Set a timeout. Check status codes. Retry only what's retryable (429, 5xx, timeouts) with exponential backoff and jitter, respecting `Retry-After`. Don't retry 4xx errors like 400 or 401: they need fixing, not retrying. Use idempotency keys for writes. Log failures with enough context to investigate, and make the script able to resume."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| Coding in silence | Narrate. |
| Hard-coding tokens | Environment variables. |
| Reading the whole file into memory | Stream it. |
| No timeout on HTTP calls | Always `timeout=`. |
| Never running the code | Test with a tiny sample and check by hand. |

## Next

[Chapter 14 - AI in support](../14_ai_in_support/README.md): the fastest-growing requirement in 2026 job posts.
