# Chapter 11: Identity - SSO, SAML, OAuth, SCIM

[Back to the plan](../README.md) | Previous: [Chapter 10](../10_saas_subscriptions_and_billing/README.md) | Next: [Chapter 12 - Linux, containers and Kubernetes](../12_linux_containers_kubernetes/README.md)

## Goal

By the end of this chapter you can explain SAML, OIDC, OAuth 2.0 and SCIM in plain English, read a SAML assertion and a JWT, and troubleshoot the SSO and provisioning failures enterprise customers raise most.

## Why it matters

- Retool: "Advanced knowledge of API and identity authentication methods (OAuth 2.0, Okta, SAML)".
- Rad AI: "SSO/identity issues (SAML, Azure AD, Okta, ADFS)".
- Cogent: "identity concepts like SSO/SAML and OAuth".
- For bulk-subscription SaaS, SSO and SCIM are **how thousands of users get in**. When they break, a whole organisation is locked out.

## Time plan (2.5 hours)

| Step | Minutes |
|---|---|
| Concepts | 30 |
| SAML flow and failures | 35 |
| OIDC, OAuth, JWT | 30 |
| SCIM | 20 |
| AI drills and interview questions | 35 |

## The big picture

```mermaid
flowchart TD
    A["Identity"] --> B["Authentication<br/>who are you?"]
    A --> C["Authorization<br/>what can you do?"]
    A --> D["Provisioning<br/>does your account exist,<br/>with the right groups?"]
    B --> B1["SAML 2.0<br/>enterprise web SSO"]
    B --> B2["OIDC<br/>modern SSO on top of OAuth"]
    B --> B3["MFA"]
    C --> C1["OAuth 2.0<br/>delegated access for apps and APIs"]
    C --> C2["Roles, groups, scopes"]
    D --> D1["SCIM 2.0<br/>automatic create, update,<br/>deactivate"]
    D --> D2["JIT provisioning<br/>create on first login"]
```

## Key terms

| Term | Plain English |
|---|---|
| IdP (identity provider) | The customer's login system: Okta, Microsoft Entra ID (Azure AD), Google Workspace, ADFS, Ping, OneLogin |
| SP (service provider) | The app the user wants to use: Brightseat |
| SSO | Log in once at the IdP, get into many apps |
| Assertion | The signed statement from the IdP: "this is jane@district.org, she's in these groups" |
| Metadata | XML with entity IDs, URLs and the signing certificate, exchanged to set up SAML |
| Entity ID / Issuer | Unique name of the IdP or SP |
| ACS URL | Assertion Consumer Service: where the IdP posts the SAML response on the SP |
| NameID | The user identifier in SAML, often the email |
| Claims / attributes | Extra user data: name, groups, department |
| SP-initiated / IdP-initiated | Login starts at the app, or from the IdP's dashboard tile |
| JWT | A signed, base64url-encoded token with header, payload (claims) and signature. Used by OIDC and many APIs. |

## SAML: flow and failures

```mermaid
sequenceDiagram
    participant U as User browser
    participant SP as Brightseat (SP)
    participant IdP as Customer IdP (Okta)
    U->>SP: open app.brightseat.com/district
    SP-->>U: redirect with SAMLRequest
    U->>IdP: SAMLRequest
    IdP->>U: login page + MFA (if no session)
    U->>IdP: credentials
    IdP-->>U: auto-submit form with signed SAMLResponse
    U->>SP: POST SAMLResponse to ACS URL
    SP->>SP: verify signature, audience, time, map user
    SP-->>U: session cookie, logged in
```

**What the SP checks, and the error you see when it fails**

| Check | Failure | Usual cause |
|---|---|---|
| Signature valid with stored certificate | "Invalid signature" | IdP rotated its signing certificate; wrong cert uploaded |
| Issuer matches configured IdP entity ID | "Unknown issuer" | Typo, or the customer has two IdP apps |
| Audience matches our SP entity ID | "Audience restriction failed" | Wrong SP entity ID in the IdP app |
| Destination / ACS URL | "Invalid destination" | Wrong ACS URL, e.g. tenant subdomain changed or old region URL |
| `NotBefore` / `NotOnOrAfter` | "Assertion expired" / "not yet valid" | Clock skew between servers, or user replayed an old response (back button) |
| NameID / email maps to a user | "User not found" | Email changed in IdP, NameID format differs (email vs persistent ID), user not provisioned |
| Required attributes present | "Missing attribute" | Attribute mapping in IdP incomplete |
| User is assigned to the app (at the IdP) | IdP error page, never reaches us | User or group not assigned to the app in Okta / Entra |

**How to troubleshoot SAML**

1. Ask: everyone or some users? SP- or IdP-initiated? Since when? Any IdP change (cert rotation, new app, domain change)?
2. Get the **SAML response**: our auth logs, or the customer captures it with a browser extension (SAML-tracer) or the HAR file. It's base64; decode it and read the XML.
3. Compare issuer, audience, ACS, NameID, attributes and timestamps with our configuration.
4. If the request never reaches us, the problem is at the IdP (assignment, MFA policy, conditional access).

**A trimmed SAML assertion** (what to look at):

```xml
<saml:Issuer>http://www.okta.com/exk1abcd</saml:Issuer>
<saml:Subject>
  <saml:NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">jane@district.org</saml:NameID>
</saml:Subject>
<saml:Conditions NotBefore="2026-11-19T16:01:00Z" NotOnOrAfter="2026-11-19T16:06:00Z">
  <saml:AudienceRestriction><saml:Audience>https://app.brightseat.com/saml/district</saml:Audience></saml:AudienceRestriction>
</saml:Conditions>
<saml:AttributeStatement>
  <saml:Attribute Name="groups"><saml:AttributeValue>teachers</saml:AttributeValue></saml:Attribute>
</saml:AttributeStatement>
```

## OIDC, OAuth 2.0 and JWT

| | OAuth 2.0 | OIDC (OpenID Connect) |
|---|---|---|
| Purpose | **Authorization**: let an app access an API on a user's behalf | **Authentication**: log the user in, on top of OAuth |
| Gives you | Access token (and refresh token) | Also an **ID token** (a JWT about the user) |
| Example | "Allow Brightseat to read your Google Calendar" | "Sign in with Google / Microsoft" |

**Main OAuth flows**

| Flow | Used for |
|---|---|
| Authorization code + PKCE | Web and mobile apps with a user |
| Client credentials | Server-to-server, no user (API integrations) |
| Refresh token | Get a new access token without logging in again |
| Device code | TVs, CLIs |

**A JWT** has three parts separated by dots: `header.payload.signature`. Decode the payload (jwt.io or `base64 -d`, never paste production tokens into public websites) and check:

```json
{
  "iss": "https://login.microsoftonline.com/<tenant>/v2.0",
  "aud": "brightseat-api",
  "sub": "8c1f...",
  "email": "jane@district.org",
  "scp": "users.read users.write",
  "iat": 1795000000,
  "exp": 1795003600
}
```

| Claim | Check |
|---|---|
| `exp` | Expired? (Unix time; compare in UTC) |
| `aud` | Issued for our API? |
| `iss` | From the expected issuer? |
| `scp` / `scope` / `roles` | Has the needed permission? (Missing scope gives 403, not 401) |

**Common OAuth / OIDC errors**

| Error | Cause |
|---|---|
| `redirect_uri_mismatch` | Redirect URL not registered exactly (http vs https, trailing slash, port) |
| `invalid_client` | Wrong client ID or secret, secret expired (Entra app secrets expire!) |
| `invalid_grant` | Code reused or expired, refresh token revoked, user password changed |
| `consent_required` / `AADSTS65001` | Admin consent needed in Entra ID |
| `insufficient_scope` / 403 | Token lacks the scope |
| Login loop | Cookie not set or not sent (`SameSite`, third-party cookies blocked in iframes), clock skew, session domain mismatch |

## SCIM: automatic provisioning

```mermaid
sequenceDiagram
    participant IdP as Customer IdP
    participant SCIM as Brightseat SCIM API
    IdP->>SCIM: POST /scim/v2/Users (new hire)
    SCIM-->>IdP: 201 Created
    IdP->>SCIM: PATCH /scim/v2/Users/{id} (department changed)
    SCIM-->>IdP: 200 OK
    IdP->>SCIM: PATCH active=false (leaver)
    SCIM-->>IdP: 200 OK, seat released
    IdP->>SCIM: PATCH /scim/v2/Groups/{id} (add members)
    SCIM-->>IdP: 200 or 204
```

| Symptom | Likely cause |
|---|---|
| New users don't appear | User not assigned to the app in IdP; SCIM token expired; provisioning paused after errors |
| `409 Conflict` | User already exists (created earlier by CSV or JIT) with the same email or userName |
| Leavers keep access and seats | IdP sends `active=false` but our side doesn't release the seat; or IdP was set to "do nothing" on unassign |
| Attribute errors | Mapping sends a field we reject (length, format) |
| Group sync slow or partial | Large groups, rate limits, IdP batching |
| Duplicates | Email changed in IdP, matched on email instead of `externalId` |

Tip: SSO and SCIM are separate. SSO can work while SCIM is broken, and the reverse. Ask about both.

## MFA and security points

- MFA is enforced at the IdP for SSO users. "MFA prompt loop" tickets are usually IdP policy or device issues.
- Conditional access (Entra) can block by location, device or risk. The user sees an IdP error, not ours.
- Never ask a user for their password or MFA code.
- Break-glass: keep at least one admin with non-SSO login, so a broken SSO config doesn't lock out the whole tenant.

## Practise with your AI assistant

1. **SSO break-fix.**

   ```text
   You are an IT admin at a 25,000-user university. SSO to our SaaS stopped
   working. Hidden cause (pick one): rotated IdP signing certificate, wrong ACS URL
   after we moved regions, clock skew, NameID format changed from email to
   persistent ID, users not assigned to the app, Entra app secret expired for
   OIDC. Give me log entries or a decoded SAML response or JWT when I ask. Score my
   diagnosis and whether my instructions to you were clear enough for an admin.
   ```

2. **Read the token.** "Generate 5 decoded SAML assertions or JWT payloads, each with one problem (expired, wrong audience, missing group, wrong issuer, missing scope). I'll find the problem in each."
3. **Explain it simply.** "Ask me to explain SAML, OAuth, OIDC and SCIM to (a) a new L1 support hire and (b) a customer's non-technical school principal. Grade clarity and accuracy."
4. **SCIM mess.** "A customer moved from CSV uploads to SCIM and now has 3,000 duplicate users and seat overruns. Walk me through it like a case interview, revealing facts as I ask."

## Interview questions and answers

<details>
<summary>1. "Explain SAML vs OAuth vs OIDC."</summary>

"SAML is an older XML standard for enterprise web SSO: the IdP sends a signed assertion saying who the user is. OAuth 2.0 is for authorization: it lets an app get an access token to call an API on a user's or its own behalf. It doesn't on its own say who the user is. OIDC adds authentication on top of OAuth with an ID token, a JWT about the user, and it's what 'Sign in with Google or Microsoft' uses. In enterprise SaaS you often see SAML or OIDC for login, OAuth for API integrations, and SCIM for provisioning."
</details>

<details>
<summary>2. "All users of one customer suddenly can't log in with SSO. What do you check?"</summary>

"First, whether it's only them: other SSO tenants and our auth error rates. If only them, something changed at the boundary. The most common cause is a rotated IdP signing certificate, so I check our auth logs for signature errors and compare the certificate fingerprint. Next: changed entity ID or ACS URL, a new IdP app, clock skew, or an IdP-side policy. I'd make sure admins can use break-glass login, and walk their IdP admin through the fix on a call if it's urgent."
</details>

<details>
<summary>3. "Only some users fail SSO. Others in the same company are fine."</summary>

"Compare a failing user with a working one. Usually: not assigned to the app or to the right group in the IdP; their email or NameID differs from what we have (name change, alias, uppercase); a missing attribute; a conditional access policy for their location or device; or no account or seat on our side. The SAML response for a failing user usually shows it."
</details>

<details>
<summary>4. "What's SCIM and what can go wrong?"</summary>

"A standard REST API the customer's IdP uses to create, update and deactivate users and groups in our app automatically. Things that go wrong: expired SCIM token, users not assigned in the IdP, conflicts with users created earlier by CSV or JIT, attribute mapping errors, deactivations that don't release seats, and large group syncs hitting rate limits. SSO and SCIM are separate, so I always check both."
</details>

<details>
<summary>5. "A user is stuck in a login redirect loop. Possible causes?"</summary>

"The session cookie isn't being set or sent: `SameSite` or `Secure` settings, third-party cookies blocked when we're embedded in an iframe (for example inside an LMS), a domain mismatch between where the cookie is set and where the app runs. Also clock skew making assertions or tokens look expired, or a misconfigured redirect between HTTP and HTTPS. I'd capture a HAR file and follow the redirects and `Set-Cookie` headers."
</details>

<details>
<summary>6. "What's in a JWT and how do you debug a 401 with one?"</summary>

"A header, a payload of claims and a signature, base64url encoded. For a 401 I decode the payload locally and check `exp` against the current UTC time, `aud` for our API, `iss` for the expected issuer, and the scopes. If the claims look right, the signature or the signing key is the next suspect, for example a key rotation on the issuer's side."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| "OAuth is for login" | OAuth is authorization; OIDC adds authentication. |
| Pasting customer tokens into public websites | Decode locally; tokens are secrets. |
| Asking users for passwords or MFA codes | Never. |
| Forgetting break-glass admin access | Mention it in every SSO outage answer. |

## Next

[Chapter 12 - Linux, containers and Kubernetes](../12_linux_containers_kubernetes/README.md): enough to hold your own with engineers.
