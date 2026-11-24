# Chapter 9: APIs, web and networking

[Back to the plan](../README.md) | Previous: [Chapter 8](../08_bigquery_and_gcs/README.md) | Next: [Chapter 10 - SaaS subscriptions and billing](../10_saas_subscriptions_and_billing/README.md)

## Goal

By the end of this chapter you can explain what happens when a user opens a URL, debug an API integration with `curl` and status codes, and recognise DNS, TLS, proxy, rate-limit and webhook problems from their symptoms.

## Why it matters

- LangChain: "expert troubleshooting skills across APIs, SDKs, distributed systems".
- Cogent: "reading logs, working with REST APIs and webhooks, and tracing a problem across systems".
- Cloudflare: "DNS, HTTP/S, TLS... `curl`, `dig`, `traceroute`, `mtr`".
- Stripe's loop has an **API debugging** round.
- "What happens when you type a URL in the browser?" is still one of the most common technical questions.

## Time plan (2.5 hours)

| Step | Minutes |
|---|---|
| The request journey | 20 |
| HTTP, status codes, headers | 30 |
| `curl` and other tools | 30 |
| DNS, TLS, proxies, rate limits, webhooks | 40 |
| AI drills and interview questions | 30 |

## The big picture: what happens when a user opens a URL

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as DNS resolver
    participant C as CDN / Load balancer
    participant A as App server
    participant D as Database
    B->>R: app.brightseat.com?
    R-->>B: 34.120.x.x (cached for TTL)
    B->>C: TCP connect (port 443)
    B->>C: TLS handshake (certificate, SNI)
    B->>C: HTTP GET /dashboard + cookies
    C->>A: forward request (+ X-Forwarded-For)
    A->>D: queries
    D-->>A: rows
    A-->>C: 200 OK + HTML/JSON
    C-->>B: response (maybe cached)
    B->>B: render, load JS/CSS, call APIs
```

Each step can fail with its own symptom. Knowing which symptom belongs to which step is the skill.

| Step fails | Symptom |
|---|---|
| DNS | "Server not found", `NXDOMAIN`, works for some users (stale cache) |
| TCP | Connection timed out (firewall drops) or refused (nothing listening) |
| TLS | Certificate error, `SSL handshake failed`, works in browser but not in an old client |
| Load balancer | 502 / 503 / 504 |
| App | 500, or a 4xx from validation or auth |
| Database | Slow responses, 500s, timeouts |
| Browser | Page loads but buttons do nothing: JavaScript error, CORS, blocked by extension |

## HTTP essentials

**Methods**: `GET` read, `POST` create or action, `PUT` replace, `PATCH` partial update, `DELETE` remove. `GET`, `PUT` and `DELETE` should be **idempotent** (repeating them has the same effect). `POST` usually is not, which is why APIs offer **idempotency keys**.

**Status codes that matter in support**

| Code | Means | First thing to check |
|---|---|---|
| 200 / 201 / 204 | OK / created / OK with no body | If the customer says it failed, check the body and what happened next |
| 301 / 302 / 307 / 308 | Redirect | Redirect loops (often SSO or HTTP to HTTPS), a client that doesn't follow redirects |
| 400 | Bad request | Payload: missing field, wrong type, bad JSON |
| 401 | Not authenticated | Missing, expired or wrong token; wrong header format |
| 403 | Authenticated but not allowed | Scopes, role, IP allowlist, plan entitlement |
| 404 | Not found | Wrong ID, wrong tenant, wrong environment URL, or hidden for permission reasons |
| 405 | Method not allowed | `GET` vs `POST` |
| 409 | Conflict | Duplicate, version conflict, concurrent update |
| 413 | Payload too large | Bulk upload size limit |
| 415 | Unsupported media type | Missing `Content-Type: application/json` |
| 422 | Valid JSON, invalid values | Business validation |
| 429 | Rate limited | `Retry-After` header; client must back off |
| 500 | Server error | Our bug: logs and request ID |
| 502 | Bad gateway | Proxy got a bad response or none from upstream: app crashed or restarted |
| 503 | Service unavailable | Overloaded, maintenance, no healthy backends |
| 504 | Gateway timeout | Upstream took too long: slow query, slow dependency |

**Headers worth knowing**

| Header | Why support cares |
|---|---|
| `Authorization: Bearer <token>` | Auth for most APIs |
| `Content-Type` | What the body is |
| `Accept` | What the client wants back |
| `X-Request-Id` / `traceparent` | Correlate with your logs |
| `Retry-After`, `X-RateLimit-Remaining` | Rate limiting |
| `Cache-Control`, `ETag` | Caching: "I changed it but still see the old one" |
| `Set-Cookie` (`SameSite`, `Secure`, `Domain`) | Login loops, cookies not sent from embedded iframes |
| `Access-Control-Allow-Origin` | CORS |
| `X-Forwarded-For` | Real client IP behind proxies |
| `User-Agent` | Which client or SDK version |

## Tools

```bash
# See everything: DNS result, TLS, headers, timing
curl -v https://api.brightseat.com/v2/health

# Call an API with a token and JSON body
curl -sS -X POST https://api.brightseat.com/v2/users \
  -H "Authorization: Bearer $BS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email":"a@school.edu","role":"student"}'

# Only print status code and timing breakdown
curl -o /dev/null -sS -w "code=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n" https://app.brightseat.com/

# Test against a specific IP (bypass DNS), useful during cutovers
curl -v --resolve app.brightseat.com:443:34.120.10.20 https://app.brightseat.com/

# Pretty-print JSON
curl -sS https://api.brightseat.com/v2/tenants/1042 -H "Authorization: Bearer $BS_TOKEN" | jq '.subscription'
```

| Tool | Use |
|---|---|
| `dig app.brightseat.com +short`, `dig @8.8.8.8 ...`, `dig TXT`, `dig CNAME` | DNS answers, compare resolvers, check records |
| `nslookup` | Same, on Windows |
| `openssl s_client -connect host:443 -servername host` | Certificate chain, expiry, TLS version |
| `traceroute` / `mtr` | Where packets get lost or slow |
| `nc -vz host 443` | Is the port reachable at all? |
| Browser DevTools, Network tab | Status, timing, headers, CORS errors, failed JS. **HAR file** export to share with engineering (warn: contains cookies and tokens; sanitise). |
| Postman / Insomnia | Build and share API calls |
| Wireshark / `tcpdump` | Packet level. Mostly for networking-heavy roles. |

## DNS, TLS, proxies, rate limits and webhooks

**DNS**

- Records: `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (mail), `TXT` (verification, SPF, DKIM), `NS`.
- **TTL** = how long resolvers cache the answer. After a change, some users see the old IP until their cache expires. Lower the TTL days before a planned cutover.
- Custom domains in SaaS (e.g. `learn.district.org` → CNAME to Brightseat): the customer must create the record; verification often uses a TXT record.

**TLS**

- The server presents a certificate for its hostname, signed by a CA, valid for a period.
- Problems: expired certificate, hostname mismatch, missing intermediate certificate (works in browsers, fails in `curl`/Java), old clients that don't support TLS 1.2+, corporate proxies that intercept TLS with their own CA.
- **mTLS**: the client also presents a certificate. Common in enterprise integrations.

**Proxies, firewalls and allowlists**

- Corporate proxies can block domains, strip headers, intercept TLS or time out long requests and WebSockets.
- **IP allowlists** in both directions: the customer allows our egress IPs (webhooks), or we allow their IPs (API access restricted by IP).
- "Works at home, fails in the office" = network, proxy or DNS on their side.

**Rate limits and retries**

- 429 with `Retry-After`. Clients should use **exponential backoff with jitter** and respect the header.
- Bulk customers hit limits during big imports. Recommend batch endpoints, pagination, async jobs, or a temporary limit raise.
- Retries without idempotency keys can create duplicates.

**Webhooks**

```mermaid
sequenceDiagram
    participant B as Brightseat
    participant C as Customer endpoint
    B->>C: POST /hooks/brightseat {event} + signature header
    alt 2xx within timeout
        C-->>B: 200 OK
    else error or timeout
        C-->>B: 500 / timeout
        B->>B: retry with backoff, then disable after N failures
    end
```

| Symptom | Cause |
|---|---|
| "We never got the webhook" | Endpoint returned errors or timed out (check our delivery log), firewall blocks our IPs, endpoint disabled after repeated failures |
| "Signature verification fails" | Wrong secret, secret rotated, body modified (e.g. re-serialised JSON) before verifying, clock skew on timestamp checks |
| "We got it twice" | At-least-once delivery: retries after a slow 200. Receivers must deduplicate by event ID. |
| "Events arrive out of order" | Normal for distributed systems. Use timestamps or versions, not arrival order. |

**CORS** (browser only): a page on `app.district.org` calling `api.brightseat.com` needs the API to return `Access-Control-Allow-Origin` for that origin. The same call from `curl` works because CORS is enforced by browsers, not servers.

## Scenario: "Your API is down" (it isn't)

A customer's integration engineer says every call returns errors since this morning.

1. **Ask for one failing request**: endpoint, time, status code, response body. They say: `401 {"error":"invalid_token"}`.
2. **Check our side**: API error rates are normal; other customers fine. Our logs for their client ID show 401s starting at 09:00 UTC.
3. **Hypothesis**: their token expired or was rotated. Audit log: an admin at the customer rotated the API key at 08:58.
4. **Reply**: explain kindly, with the audit timestamp; steps to update the key in their integration; recommend a secret manager and a test call after rotation.
5. **Prevent**: suggest a product feature: overlapping validity for old and new keys during rotation. KB article: "401 invalid_token after key rotation".

## Practise with your AI assistant

1. **API debugging round.**

   ```text
   You are a developer at a customer company integrating with our REST API. You
   are frustrated and say "your API is broken". The real cause is hidden (choose
   one: expired token, missing Content-Type, wrong base URL for the EU region,
   rate limit during a bulk import, pagination stopping early, webhook signature
   verified on re-serialised JSON, TLS failure from an old Java client). Answer my
   questions realistically, show me curl output when I ask for it. Score my
   diagnosis speed and how I explained it.
   ```

2. **Status code flashcards.** "Give me 20 realistic HTTP responses (status, a header or two, a body snippet). For each I'll say what's wrong and the first thing I'd check."
3. **URL journey interview.** "Ask me 'what happens when you type a URL in the browser'. Let me answer, then dig into one layer at a time (DNS caching, TLS handshake, load balancer health checks, cookies) until I can't go deeper. Tell me where my knowledge stopped."
4. **curl lab.** "Give me 6 tasks I can do with curl and dig on public sites (e.g. time the TLS handshake for a site, find its CNAME chain, see redirects, check certificate expiry). Then explain what the output tells me."

## Interview questions and answers

<details>
<summary>1. "What happens when you type a URL into a browser and press Enter?"</summary>

"The browser checks its cache, then resolves the hostname through DNS, which may be cached at several levels according to the TTL. It opens a TCP connection to the IP on port 443 and does a TLS handshake, where the server proves its identity with a certificate for that hostname. Then it sends the HTTP request with headers and cookies. It usually reaches a CDN or load balancer first, which forwards it to a healthy app server. The app may call databases, caches and other services, then returns a response with a status code. The browser renders the HTML and fetches JavaScript, CSS and API calls, each of which goes through the same steps. In support, I use this path to locate where a failure happens."
</details>

<details>
<summary>2. "401 vs 403?"</summary>

"401 means we don't know who you are: the token is missing, invalid or expired. 403 means we know who you are but you're not allowed: wrong scope, role, IP restriction or plan. For a 401 I check the token and header. For a 403 I check permissions and entitlements."
</details>

<details>
<summary>3. "502, 503 and 504: what's the difference?"</summary>

"All three come from a proxy or load balancer. 502: the upstream returned an invalid response or closed the connection, often a crash or restart. 503: no healthy upstream or the service is overloaded or in maintenance. 504: the upstream didn't answer in time, often a slow query or dependency. They tell me to look behind the load balancer, at app health, deploys and latency."
</details>

<details>
<summary>4. "A customer says our webhooks stopped arriving. How do you troubleshoot?"</summary>

"Check our delivery logs for their endpoint: are we sending, and what response do we get? If timeouts or connection errors, it's likely their endpoint or firewall, especially if our IPs changed. If 4xx, their endpoint is rejecting us: auth or signature. If 5xx, their app is failing. If we stopped sending, check if the endpoint was auto-disabled after repeated failures, or if the subscription to that event changed. Then I share the specific evidence and, once fixed, replay the missed events."
</details>

<details>
<summary>5. "How should clients handle rate limits?"</summary>

"Respect `Retry-After`, back off exponentially with jitter, use bulk or batch endpoints and pagination, cache what doesn't change, and use idempotency keys so retries don't duplicate. For a big one-off import, talk to us about a temporary limit increase or an async bulk job."
</details>

<details>
<summary>6. "It works in Postman but not in the customer's app. Why?"</summary>

"Something differs between the two requests. Compare them exactly: URL and environment, headers (Content-Type, Authorization format), body encoding, TLS and proxy settings, the IP it comes from (allowlists), and, if it's in a browser, CORS and cookies. A HAR file or the app's debug log of the raw request usually shows the difference quickly."
</details>

<details>
<summary>7. "A site works for most users but some see an old version or can't reach it after a DNS change. Why?"</summary>

"DNS caching. Resolvers keep the old record until the TTL expires, and some corporate resolvers or devices keep it longer. I'd check what different resolvers return with `dig @resolver`, confirm the TTL, and ask affected users to flush DNS or wait. For planned changes, we lower the TTL days ahead."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| "The API is fine" without checking that customer's requests | Look at their client ID's requests in logs. |
| Mixing up 401 and 403 | Learn the table. |
| Asking for HAR files without warning about secrets | Mention sanitising. |
| Not knowing `curl -v` | Practise until it's automatic. |

## Next

[Chapter 10 - SaaS subscriptions, billing and multi-tenancy](../10_saas_subscriptions_and_billing/README.md): the business logic behind half your tickets.
