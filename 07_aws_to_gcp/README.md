# Chapter 7: AWS to GCP

[Back to the plan](../README.md) | Previous: [Chapter 6](../06_customer_communication/README.md) | Next: [Chapter 8 - BigQuery and Cloud Storage](../08_bigquery_and_gcs/README.md)

## Goal

By the end of this chapter you can map every AWS service you used to its GCP equivalent, explain how IAM and networking differ between the two, and tell your migration story in a way that makes it a selling point.

## Why it matters

- Most posts ask for "working knowledge of a major cloud (AWS, GCP, or Azure)". Retool: "familiarity and certifications with multiple cloud providers".
- WPP Media and Zact are GCP-native: GKE, Cloud SQL, BigQuery, Pub/Sub, IAM, VPC, Cloud Logging.
- Braintrust supports customers who deploy "inside their own AWS, Azure, and GCP accounts".
- **Knowing two clouds is rare in support.** A migration is also a ready-made behavioral story: change, ambiguity, learning fast, cross-team work.

## Time plan (2 hours)

| Step | Minutes |
|---|---|
| Service mapping | 20 |
| IAM and networking differences | 30 |
| Migration problems support sees | 20 |
| Write your migration story | 25 |
| AI drills and interview questions | 25 |

## The big picture

GCP organises everything in a hierarchy. Permissions set higher up flow down.

```mermaid
flowchart TD
    O["Organization<br/>brightseat.com"] --> F1["Folder: Production"]
    O --> F2["Folder: Non-production"]
    F1 --> P1["Project: brightseat-prod-app"]
    F1 --> P2["Project: brightseat-prod-data"]
    F2 --> P3["Project: brightseat-staging"]
    P1 --> R1["GKE cluster, AlloyDB,<br/>Pub/Sub, Cloud Run"]
    P2 --> R2["BigQuery datasets,<br/>GCS buckets"]
```

In AWS the main boundary is the **account** (grouped by AWS Organizations with OUs). In GCP it's the **project**, inside folders, inside an organization.

## Service mapping

| What it does | AWS (what you used) | GCP (what you use now) |
|---|---|---|
| Object storage | S3 | Cloud Storage (GCS) |
| Serverless SQL on files / warehouse | Athena, Redshift | BigQuery (native tables, or external / BigLake tables on GCS) |
| Managed Postgres / MySQL | Aurora, RDS | AlloyDB for PostgreSQL, Cloud SQL |
| Global relational DB | Aurora Global Database | Spanner (different model), AlloyDB cross-region replicas |
| NoSQL key-value / document | DynamoDB | Firestore, Bigtable |
| Cache | ElastiCache | Memorystore |
| Kubernetes | EKS | GKE |
| Containers without managing servers | Fargate, App Runner | Cloud Run |
| Functions | Lambda | Cloud Run functions (formerly Cloud Functions) |
| VMs | EC2 | Compute Engine |
| Queues and pub/sub | SQS, SNS, Kinesis | Pub/Sub |
| Workflows / scheduling | Step Functions, EventBridge | Workflows, Cloud Scheduler, Eventarc |
| ETL / data processing | Glue, EMR | Dataflow, Dataproc |
| Data catalog | Glue Data Catalog, Lake Formation | Dataplex (and BigQuery's own catalog) |
| Logs and metrics | CloudWatch | Cloud Logging, Cloud Monitoring |
| Audit trail | CloudTrail | Cloud Audit Logs |
| Identity and access | IAM (users, roles, policies) | IAM (principals, roles, bindings), service accounts |
| Secrets | Secrets Manager | Secret Manager |
| Encryption keys | KMS | Cloud KMS |
| DNS | Route 53 | Cloud DNS |
| Load balancing | ALB, NLB | Cloud Load Balancing |
| CDN | CloudFront | Cloud CDN |
| Private network | VPC | VPC (global, with regional subnets) |
| Private access to services | PrivateLink | Private Service Connect |
| Infrastructure as code | CloudFormation (and Terraform) | Terraform (and Infrastructure Manager) |
| Cost | Cost Explorer | Cloud Billing reports, billing export to BigQuery |

## IAM: the biggest mental shift

| | AWS | GCP |
|---|---|---|
| Who | IAM users, roles, groups | Principals: Google accounts, groups, service accounts, workload identities |
| What | JSON policies with Allow/Deny statements on actions and resources | Roles (bundles of permissions) granted to principals |
| Where | Attached to identities or resources | A **binding** on a resource (org, folder, project, bucket, dataset), inherited downwards |
| Machines | Instance profiles, IAM roles for service accounts (EKS) | Service accounts, Workload Identity Federation for GKE |
| Deny | Explicit Deny statements | IAM deny policies exist but are used less; organization policies restrict what can be configured |

GCP role types:

- **Basic roles**: Owner, Editor, Viewer. Too broad. Avoid in production.
- **Predefined roles**: e.g. `roles/bigquery.dataViewer`, `roles/storage.objectViewer`. Use these.
- **Custom roles**: your own bundle of permissions.

The support pattern you will see constantly: **"Permission denied" in GCP means a missing binding at the right level.** Check: which principal (often a service account, not the human), which permission is named in the error, and at which level it's granted.

```bash
gcloud projects get-iam-policy brightseat-prod-data \
  --flatten="bindings[].members" \
  --filter="bindings.members:report-worker@brightseat-prod-app.iam.gserviceaccount.com" \
  --format="table(bindings.role)"
```

Also useful: **Policy Troubleshooter** (explains why access is granted or denied) and **Cloud Audit Logs** (who changed the policy).

## Networking differences

| | AWS | GCP |
|---|---|---|
| VPC scope | Regional | **Global**. Subnets are regional. |
| Firewall | Security groups (per instance), NACLs (per subnet) | VPC firewall rules and policies, targeted by network tags or service accounts |
| Private access to managed services | VPC endpoints, PrivateLink | Private Google Access, Private Service Connect, private services access |
| Outbound internet from private VMs | NAT Gateway | Cloud NAT |
| Shared networking across accounts | Transit Gateway, RAM sharing | Shared VPC, VPC peering, Network Connectivity Center |

Support impact: **customer allowlists**. If customers allowlist your egress IPs (for webhooks, SFTP, integrations), the move to GCP changed them. That is one of the most common migration tickets.

## Migration problems support sees

```mermaid
flowchart TD
    M["AWS to GCP migration"] --> A["Egress IPs changed<br/>customer firewalls block<br/>webhooks, SFTP, SSO callbacks"]
    M --> B["DNS cutover<br/>TTL and caching,<br/>old records still resolve"]
    M --> C["Query differences<br/>Athena to BigQuery dialect,<br/>timestamps, partitions"]
    M --> D["Data mismatch<br/>row counts, time zones,<br/>NULL vs empty string"]
    M --> E["Permissions<br/>service accounts missing<br/>roles in the new projects"]
    M --> F["Integrations<br/>customer S3 exports<br/>now need GCS or cross-cloud"]
    M --> G["Monitoring gaps<br/>old CloudWatch alarms<br/>not rebuilt"]
    M --> H["Performance changes<br/>different instance sizes,<br/>cold caches, new regions"]
```

## Your migration story (write it now)

Fill this in with your real details. It answers "tell me about a time you dealt with major change", "how do you learn new technology fast" and "tell me about a cross-functional project".

| Part | Your notes |
|---|---|
| Situation | What moved (Athena, Aurora, S3 to BigQuery, AlloyDB or Cloud SQL, GCS), when, why the company moved |
| Your role | Support readiness? Validation testing (your QA side)? Customer comms? Runbook rewrites? |
| What you did | e.g. built a list of customer-facing changes (IPs, endpoints), rewrote saved queries, tested data parity, trained the team |
| Problems you caught | e.g. timestamp shift, missing permissions, broken allowlists |
| Result | Tickets during cutover, issues caught before customers saw them, time to proficiency |
| What you learned | e.g. "I'd involve support in the migration plan from day one" |

Example (adapt it):

> "When we migrated from AWS to GCP, I owned support readiness. I mapped every customer-facing change, the biggest being new egress IPs for webhooks and SFTP, and we emailed the 140 customers who had allowlisted us, three weeks before cutover. I used my QA background to run parity checks between Athena and BigQuery for our top support queries, and caught a timestamp issue where events were shifted by the UTC offset. I rewrote 35 runbooks and saved queries for BigQuery and Cloud Logging and ran two training sessions. Cutover week had 60% fewer migration tickets than our earlier data-centre move, and the only P1 was one customer we couldn't reach about the IP change. Next time I'd add a direct check of who actually calls us from fixed IPs, rather than relying on our customer list."

## Practise with your AI assistant

1. **Service mapping quiz.** "Quiz me on AWS to GCP equivalents, 15 questions, mixed directions. Include tricky ones (Aurora vs AlloyDB vs Cloud SQL vs Spanner, Lambda vs Cloud Run functions, SQS vs Pub/Sub semantics). For each, ask one follow-up about a difference that matters to support."
2. **IAM puzzle.**

   ```text
   Give me a GCP permission-denied scenario with a realistic error message (e.g. a
   service account that can read a BigQuery table but can't run a query, a GKE
   pod that can't read a GCS bucket, a user who has a role at the wrong level).
   I'll ask questions and propose the fix with exact role names. Grade me.
   ```

3. **Migration story coach.** "Here are my migration notes: (paste the table). Turn them into a 2-minute STAR answer. Then ask me 4 follow-up questions a hiring manager would ask, one at a time."
4. **Cross-cloud customer.** "I support a customer who wants our daily data export delivered to their S3 bucket, but we now run on GCP. Interview me on the options (Storage Transfer Service, signed URLs, cross-cloud credentials, workload identity federation) and the security trade-offs."

## Interview questions and answers

<details>
<summary>1. "What are the main differences between AWS and GCP from a support point of view?"</summary>

"The resource model: GCP uses an org, folder, project hierarchy where IAM bindings inherit downwards, while AWS uses accounts with policies attached to identities and resources. GCP VPCs are global with regional subnets. The data stack differs: BigQuery is a managed warehouse with slots and partitioning, while Athena queries files in S3. Day to day, the biggest change was permissions: in GCP, most 'access denied' issues are a service account missing a predefined role at the right level."
</details>

<details>
<summary>2. "What problems did you see during the migration, and how did you handle them?"</summary>

Use your story. Strong answers include: something you predicted and prevented (IP allowlists), something you caught by testing (data parity), something that slipped through and how you handled it, and what you'd change.
</details>

<details>
<summary>3. "A service on GKE gets 403 when reading a GCS bucket. How do you troubleshoot?"</summary>

"Find out which identity the pod really uses: with Workload Identity it's the Google service account bound to the Kubernetes service account. Read the exact permission in the error, e.g. `storage.objects.get`. Check the bucket's IAM and the project's IAM for that service account; it needs something like `roles/storage.objectViewer`. Check whether the bucket uses uniform bucket-level access, and whether an organization policy or VPC Service Controls perimeter blocks it. Policy Troubleshooter can confirm. Audit logs tell me if a binding was recently removed."
</details>

<details>
<summary>4. "What's a service account and why does it matter for support?"</summary>

"An identity for a workload rather than a person. Services, jobs and integrations run as service accounts, so when a job fails with a permission error, the question is what the service account can do, not what the engineer can do. Common issues: missing role, wrong project, key rotated or disabled, or a customer integration using an old key."
</details>

<details>
<summary>5. "Why might a customer suddenly fail to receive our webhooks after a cloud migration?"</summary>

"Our egress IPs changed and their firewall allows only the old ones. Other causes: a TLS difference (new certificate chain, older TLS versions dropped), a changed user agent, or DNS caching of an old endpoint. I'd check delivery logs for the error type (timeout vs connection refused vs TLS) and send them the published IP ranges."
</details>

<details>
<summary>6. "Have you used Terraform or infrastructure as code?"</summary>

Be honest. If not hands-on: "I read Terraform to understand how our environments are configured, for example to check which IAM roles a service account gets, and I've reviewed changes. I'm comfortable with the concepts: state, plan, apply, modules." Then learn the basics (Chapter 12 has pointers).
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| "We migrated" with no personal role | Say exactly what you owned. |
| Using "Editor" or "Owner" as the fix for permissions | Least privilege: a predefined role at the narrowest level. |
| Confusing Cloud SQL, AlloyDB and Spanner | Know the one-line difference. |
| Only knowing the console | Show one or two `gcloud` / `bq` commands. |

## Next

[Chapter 8 - BigQuery and Cloud Storage](../08_bigquery_and_gcs/README.md): the GCP data services you use every day, at interview depth.
