# Chapter 12: Linux, containers and Kubernetes

[Back to the plan](../README.md) | Previous: [Chapter 11](../11_identity_sso_and_access/README.md) | Next: [Chapter 13 - Python and Bash automation](../13_python_and_automation/README.md)

## Goal

By the end of this chapter you can survive a Linux deep-dive question, explain containers and Kubernetes in plain English, and read a failing pod's story from `kubectl` output.

## Why it matters

- Crusoe: "Linux, networking, virtualization, and Kubernetes: enough to read logs, follow a technical investigation, and hold your own with engineers." That sentence is the bar for this chapter.
- LangChain, Retool, Braintrust, WPP Media (GKE): Kubernetes and Docker are listed.
- Datadog's loop: "A dive deep into Linux... writing Cron script in Bash", and a live environment with broken things to fix.
- Cloudflare: "Expert-level proficiency with Linux command-line tools: curl, dig, git, traceroute, mtr, strace, ss."

You don't need to be an SRE. You need to be **useful in the room**.

## Time plan (3 hours)

| Step | Minutes |
|---|---|
| Linux commands by task | 45 |
| Containers | 20 |
| Kubernetes concepts | 30 |
| Debugging a pod | 30 |
| Hands-on (optional, free) | 30 |
| AI drills and interview questions | 25 |

## Linux by task

Learn commands by the question they answer.

| Question | Commands |
|---|---|
| Is the machine overloaded? | `uptime` (load average), `top` / `htop`, `free -h`, `vmstat 1` |
| Is the disk full? | `df -h` (space), `df -i` (inodes), `du -sh /var/log/* \| sort -h` |
| What's using a port? | `ss -tlnp`, `lsof -i :8080` |
| Is the service running? | `systemctl status app`, `journalctl -u app --since "10 min ago"` |
| What's in the logs? | `tail -f`, `less +F`, `grep -i error app.log`, `zgrep` for `.gz` |
| Can I reach that host? | `ping`, `nc -vz host 443`, `curl -v`, `dig`, `traceroute` / `mtr` |
| Which process is it? | `ps aux \| grep app`, `pgrep -a app`, `pstree` |
| What is the process doing? | `strace -p PID` (system calls), `lsof -p PID` (open files) |
| Permissions problem? | `ls -l`, `id`, `namei -l /path/to/file`, `chmod`, `chown` |
| What changed? | `ls -lt`, `find /etc -mmin -60`, `git log`, package history |
| Memory killer? | `dmesg -T \| grep -i -E "killed process\|oom"` |

**Log-crunching one-liners** (you will be asked for one of these)

```bash
# Count errors by type
grep ERROR app.log | awk -F'msg=' '{print $2}' | sort | uniq -c | sort -rn | head

# Errors per minute (timestamp first field like 2026-11-19T16:02:11Z)
grep ERROR app.log | cut -c1-16 | uniq -c

# Top 10 client IPs in an nginx access log
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# 5xx responses by path
awk '$9 ~ /^5/ {print $7}' access.log | sort | uniq -c | sort -rn | head

# Follow a log, only lines for one tenant
tail -f app.log | grep --line-buffered 'tenant_id=1042'

# JSON logs with jq: count errors per service
jq -r 'select(.level=="error") | .service' app.json.log | sort | uniq -c | sort -rn
```

**Key concepts to explain in one sentence each**

| Concept | One sentence |
|---|---|
| Load average | Average number of processes running or waiting, over 1, 5 and 15 minutes; compare with CPU count. |
| Inodes | File metadata slots; you can run out with millions of tiny files even if space is free. |
| Signals | `SIGTERM` (15) asks a process to stop cleanly, `SIGKILL` (9) forces it, `SIGHUP` often reloads config. |
| File permissions | `rwx` for owner, group, others; `chmod 640` = owner read-write, group read, others nothing. |
| stdout / stderr | Two output streams; `2>&1` sends errors to the same place as output. |
| Exit code | `0` success, anything else failure; `$?` shows the last one. |
| Cron | Scheduler: `*/15 * * * *` = every 15 minutes. Runs with a minimal environment, a classic source of "works by hand, fails in cron". |
| Deleted file still using disk | A process holds it open; `lsof \| grep deleted`; restart the process to free space. |
| Zombie process | Finished but not reaped by its parent; usually harmless unless many. |

## Containers

| Concept | Plain English |
|---|---|
| Image | A packaged app with its dependencies, built from a `Dockerfile`, versioned by tag or digest |
| Container | A running instance of an image, isolated from others |
| Registry | Where images are stored: Artifact Registry (GCP), ECR (AWS), Docker Hub |
| Environment variables | Config passed in at runtime (and a common source of bugs) |
| Volume | Storage that survives the container |
| Stateless | Containers can be replaced any time; state lives in databases and buckets |

```bash
docker ps                       # running containers
docker logs -f <container>      # logs
docker exec -it <container> sh  # shell inside
docker inspect <container>      # config, env, mounts
docker run --rm -it python:3.12 bash
```

## Kubernetes in plain English

```mermaid
flowchart TD
    C["Cluster (GKE)"] --> N1["Node (VM)"]
    C --> N2["Node (VM)"]
    D["Deployment: report-worker<br/>wants 3 replicas of image v26.11.4"] --> RS["ReplicaSet"]
    RS --> P1["Pod"]
    RS --> P2["Pod"]
    RS --> P3["Pod"]
    P1 -.-> N1
    P2 -.-> N1
    P3 -.-> N2
    S["Service: stable name and IP,<br/>load-balances to healthy pods"] --> P1
    S --> P2
    S --> P3
    I["Ingress / Gateway:<br/>HTTP from the internet"] --> S
```

| Object | Plain English |
|---|---|
| Pod | One or more containers that run together. The smallest unit. Disposable. |
| Deployment | "Keep N copies of this pod running with this image." Handles rolling updates and rollbacks. |
| Service | A stable name that routes traffic to the right pods. |
| Ingress / Gateway | Routes outside HTTP traffic to services. |
| ConfigMap / Secret | Configuration and secrets given to pods. |
| Namespace | A folder for objects: `prod`, `staging`, a team. |
| Node | A VM that runs pods. |
| Liveness probe | "Is it alive?" Fails → container restarted. |
| Readiness probe | "Can it take traffic?" Fails → removed from the Service, not restarted. |
| Requests / limits | Reserved and maximum CPU and memory. Exceed memory limit → OOMKilled. |
| HPA | Horizontal Pod Autoscaler: adds pods when load rises. |
| Job / CronJob | Run-to-completion tasks, e.g. nightly exports. |

## Debugging a pod

```bash
kubectl get pods -n prod                         # status at a glance
kubectl describe pod report-worker-7d9f -n prod  # events: scheduling, pulls, probes, kills
kubectl logs report-worker-7d9f -n prod          # current logs
kubectl logs report-worker-7d9f -n prod --previous   # logs of the crashed container
kubectl get events -n prod --sort-by=.lastTimestamp
kubectl top pods -n prod                         # CPU and memory use
kubectl rollout history deployment/report-worker -n prod
kubectl rollout undo deployment/report-worker -n prod   # rollback (only if you're allowed!)
```

| Status | Means | Look at |
|---|---|---|
| `Pending` | Not scheduled: no node has enough CPU or memory, or a volume can't attach | `describe` events: "Insufficient memory" |
| `ImagePullBackOff` / `ErrImagePull` | Can't get the image: wrong tag, registry permission | Image name, tag, service account access to the registry |
| `CrashLoopBackOff` | Starts, crashes, restarts, again | `logs --previous`: missing env var, bad config, can't reach DB |
| `OOMKilled` (in last state) | Used more memory than its limit | Memory limit vs actual use; a memory leak or big job |
| `Running` but 0/1 `READY` | Readiness probe failing | Probe path, dependency down, slow startup |
| `Terminating` for ages | Stuck finalizer or not handling SIGTERM | Events, graceful shutdown |
| `Evicted` | Node ran out of disk or memory | Node pressure |

**Scenario**: after the 26.11.4 release, exports fail. `kubectl get pods` shows `report-worker` pods in `CrashLoopBackOff`. `logs --previous`: `KeyError: 'EXPORT_BUCKET'`. The new version expects an environment variable the deployment config doesn't set. Fix: rollback now, add the variable, and add a startup check that fails loudly in staging. As support, you bring the timeline and customer impact; you might not run `kubectl` in production yourself, but you can read it.

## Hands-on (optional, free)

- Install Docker Desktop or Rancher Desktop, then `kind` or `minikube` for a local Kubernetes cluster.
- Ask your AI assistant: "Give me a broken Kubernetes manifest for a small web app with 3 bugs (wrong image tag, missing env var, bad readiness probe path). I'll apply it to kind and fix it."
- Google Cloud Skills Boost has free GKE labs.
- Terraform basics if a post mentions it: `init`, `plan`, `apply`, state, modules. Read one real module.

## Practise with your AI assistant

1. **Linux deep dive.**

   ```text
   You are a Datadog-style interviewer doing a Linux deep dive for a support
   engineer. Ask me 10 questions that get deeper each time (start: "a server is
   slow, what do you run?"; go towards load average vs CPU count, inodes, deleted
   open files, OOM killer, strace). When I name a command, show me realistic
   output and ask what I conclude.
   ```

2. **Broken box.** "Simulate a Linux VM with 5 problems (disk full from logs, service stopped, wrong file permission on config, port already in use, cron job failing because of PATH). You are the terminal. I type commands, you return realistic output. Track which problems I found."
3. **Pod story.** "Show me `kubectl get pods`, `describe` and `logs` output for a failing pod. Make it one of: CrashLoopBackOff from config, OOMKilled, ImagePullBackOff, readiness failing, Pending. I diagnose. Do 5 rounds, getting harder."
4. **Explain to a customer.** "I support customers who self-host our app on their own Kubernetes. Role-play a customer whose deployment is stuck. I'll ask them for the right kubectl output and guide them."

## Interview questions and answers

<details>
<summary>1. "A Linux server is slow. What do you check?"</summary>

"`uptime` for load average compared with the number of CPUs; `top` to see whether CPU, memory or I/O wait is the problem and which process; `free -h` and `dmesg` for memory pressure or the OOM killer; `df -h` and `df -i` for full disk or inodes; `iostat` or `vmstat` for disk I/O. Then the app logs and recent changes. I'd say what each number tells me before jumping to the next."
</details>

<details>
<summary>2. "The disk is full but `du` doesn't show large files. Why?"</summary>

"A process still has a deleted file open, often a log that was rotated or deleted while the app was writing to it. `lsof | grep deleted` shows it. Restarting or signalling the process to reopen its logs frees the space. Another cause: inodes exhausted by millions of small files, checked with `df -i`."
</details>

<details>
<summary>3. "A script works when you run it but fails in cron. Why?"</summary>

"Cron runs with a minimal environment: different `PATH`, no shell profile, different working directory and maybe a different user. Use absolute paths, set the variables in the script or crontab, `cd` to the right directory, and redirect output to a log (`>> /var/log/job.log 2>&1`) so you can see the error."
</details>

<details>
<summary>4. "What's the difference between a liveness and a readiness probe?"</summary>

"A liveness probe checks whether the container is alive; if it fails, Kubernetes restarts it. A readiness probe checks whether it can serve traffic; if it fails, the pod is taken out of the Service but not restarted. A common mistake is pointing liveness at a check that depends on the database: when the database is slow, every pod restarts and makes things worse."
</details>

<details>
<summary>5. "A pod is in CrashLoopBackOff. What do you do?"</summary>

"`kubectl describe pod` for events and the last exit reason, then `kubectl logs --previous` to see why the last container died. Usually a missing environment variable or secret, a bad config, a dependency it can't reach at startup, or OOMKilled. Then check what changed: a new image, a config change. Rolling back the deployment is the fastest mitigation if it started with a release."
</details>

<details>
<summary>6. "Explain containers vs virtual machines."</summary>

"A VM virtualises hardware and runs a full operating system. A container shares the host's kernel and packages only the app and its dependencies, so it starts in seconds and is lighter. Kubernetes runs many containers across VMs (nodes) and keeps the desired number running."
</details>

<details>
<summary>7. "How comfortable are you with Kubernetes?"</summary>

Be honest and specific: "I'm comfortable reading pod status, events and logs, understanding deployments, services, probes and resource limits, and following an investigation with engineers. I haven't administered clusters. I've practised with kind locally, and I learn fast, as I did with GCP during our migration."
</details>

## Red flags interviewers listen for

| Red flag | Do this instead |
|---|---|
| Overclaiming Kubernetes experience | Honest level + what you've practised. |
| `kill -9` as the first move | `SIGTERM` first, understand why. |
| `chmod 777` to fix permissions | Least privilege: fix owner or group. |
| Restarting without collecting evidence | Logs and state first, then restart. |

## Next

[Chapter 13 - Python and Bash automation](../13_python_and_automation/README.md): the live scripting round.
