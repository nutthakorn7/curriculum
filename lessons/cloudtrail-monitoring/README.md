# {{ slot_label }} — CloudTrail + CloudWatch + EventBridge Monitoring

**Topic (source):** AWS Academy Cloud Security Foundations Module 6 and Lab 6.1,
*Monitoring and Alerting with CloudTrail and CloudWatch*, followed by our own local
failed-login detection case. The AWS lab covers a CloudTrail trail, SNS subscription,
EventBridge rule for security-group changes, CloudWatch metric filter/alarm, and Logs
Insights. The local case below is an original simulation, **not** an AWS service or a copy
of AWS Academy instructions. **Kind:** HYBRID.
**Concepts:** detective controls, log-event aggregation keys, metric filters, alarm
thresholds, password-spray vs. classic brute-force threat patterns · **Analogous bug class:**
CWE-778 (Insufficient Logging) adjacent / detective-control logic error.

## This lesson — what to do
1. **Homework from Tue 16 Feb 2027 (there is no Week 17 class meeting)** — use AWS Academy
   Module 6 slides and complete Lab 6.1 (about 75 minutes). Lab 6.1 is a guided lab inside the
   AWS Academy course Cloud Security Foundations, in Module 6. If you can, finish Module 6 and
   Lab 6.1 before the class on Tue 23 Feb 2027. Finish all AWS Academy Cloud Security
   Foundations modules and labs by Tue 2 Mar 2027.
   Record the event, rule, metric/alarm and notification evidence requested by the LMS. The
   AWS lab is assessed in AWS Academy, not in the Local 09 Answer Sheet.
2. **After the AWS lab (45–60 min for Local 09)** — read the concept bridge below, then
   complete only the worksheet Part for your room. **C5R2 does Part 1** (written analysis,
   no Docker); **C5R1 does Part 2** (local Docker simulation). Students run the local target
   on their own machines; there is no instructor-hosted target or personal `.env`.
3. **Submit by Mon 8 Mar 2027, 23:59** — fill in the **Local09 Answer Sheet** copy in Classroom
   and click Turn in. Submissions close at that time; there is no late window. See
   [SUBMISSION.md](../../SUBMISSION.md).

## Week 17 concept bridge — two detection paths

The AWS lab's security-group change and this local failed-login case are **different events**.
Use the AWS lab to learn the services, then apply the idea to the local case:

| Path | What each service does |
|---|---|
| Log-to-metric alarm | CloudTrail records the supported account event and can deliver it to CloudWatch Logs. A metric filter counts matching **new** log events; a CloudWatch alarm evaluates that metric over its configured periods and can notify SNS. |
| Event routing | An EventBridge rule can match an eligible event and send it to a target such as SNS. |

### Count by what? The aggregation key

A detector does not only count. First it puts the records into groups, then it counts each group.
The field (or fields) that make the groups are called the **aggregation key**.

Here is an example with lunch orders, not logins. The canteen writes one line for each order: the
food and the time. Today there are 12 orders, and an alarm has a limit of 10.

| Aggregation key | Counters | Does one counter reach 10? |
|---|---|---|
| Food | Rice 5 · Noodles 4 · Soup 3 | No |
| Hour | 11:00 = 2 · 12:00 = 10 | Yes, 12:00 |

The 12 records are the same in both rows. Only the key changed. For any detector, ask:

1. Which field or fields make the groups?
2. Which records go into the same counter?
3. Does one counter reach the limit?

In Local 09 you use these three questions on failed logins. The Docker app uses in-memory
counters and a client-supplied IP; real CloudWatch alarms evaluate metrics over time periods and
CloudTrail records the event source. In production, high-cardinality dimensions such as IP
address can create charges and may cause AWS to disable a metric filter. Reason about the threat
model without deploying this toy design to AWS.

## Signature exercise — "The Spray That Never Alerts"

Two Flask targets with the same endpoint. Both count failed logins, and both alert when one
counter reaches **3** failures. The only difference is the aggregation key.

| Service | Port | `mode` in `/ping` |
|---|---|---|
| `vulnerable_app.py` | `:8111` | `vulnerable` |
| `fixed_app.py` | `:8112` | `fixed` |

You send the same 20 failed logins to both apps and compare the answers. An answer without an
alert has a `note` field: it tells you what the app counts by.

### Endpoint

`POST /login-attempt` — simulates CloudTrail recording a console login event.

Request body:
```json
{"username": "admin7", "success": false, "source_ip": "203.0.113.20"}
```

Response (no alert yet):
```json
{"status": "recorded", "alert": false, "count_for_key": 2, "note": "..."}
```

Response (alert; only the fixed app adds the `flag` field):
```json
{"status": "recorded", "alert": true, "reason": "...", "flag": "FLAG{...}"}
```

A successful login (`"success": true`) resets that key's failure streak — **a lab
simplification**. (Real CloudWatch is different: a metric filter is a *stateless* counter of
matching failure events, and its alarm sums those over a fixed evaluation window. A success just
produces no datapoint; it does **not** zero or pause the count, so failures on either side of an
intervening success within the same window still add up. Real reset-on-success would need custom
logic, e.g. an EventBridge → Lambda rule.)

## Step-by-step (copy these commands)
**First, get this lab onto your computer.** You need your own copy of the course files. You download them once, then update them each
time. Open a terminal (Terminal on macOS or Linux, **Git Bash** on Windows) and do
A, B and C in order. You installed Git in the Week 01 setup; if `git` is "not found", do that
setup first.

A. **Download the course files (first time only).** Skip this if you already did it in Week 01.
   ```bash
   cd ~
   git clone https://github.com/nutthakorn7/cloud-infrastructure-security.git
   ```
   You should see `Cloning into 'cloud-infrastructure-security'...` and no error. If it says
   `already exists`, you have the files already: go on to B.

B. **Get the newest version (every time).** The course files change during the term, so do this
   even if you downloaded them last week. Your answers stay in Classroom; update the repo before each lab.
   ```bash
   cd ~/cloud-infrastructure-security
   git pull
   ```
   You should see `Already up to date.` or a list of changed files. If you see
   `No such file or directory`, your copy is in another folder: do A to make a new one here. If you
   see `Your local changes to the following files would be overwritten`, stop and ask the
   instructor for help syncing your copy. Do not discard your local changes blindly.

C. **Go into this lab's folder and check it.**
   ```bash
   cd {{ labpath }}
   ls
   ```
   You should see `README.md`, `worksheet.md` and `docker-compose.yml` among the files. Every
   command below runs from this folder. If you open a new terminal later, do B and C again first.

Run these in a terminal inside this lab folder: Terminal on macOS or Linux, or **Git Bash** on
Windows (it comes with Git). Each step says what you should see. Do them in order: both apps
remember every attempt until they restart. In this lab the flag comes from the **fixed** app,
when its alert fires; the vulnerable app never gives one.

0. **No private setup:** this public lab runs without a personal `.env` or an instructor message.
   The `flag` field is a shared demonstration marker, not proof of identity. Submit the complete
   request and vulnerable/fixed responses plus your explanation.

1. **Start both apps.** The first run downloads and builds the image, so it can take a few
   minutes.
   ```bash
   docker compose up -d --build
   ```
   When it finishes, wait about 10 seconds for the apps to start.
2. **Check that both apps are running.** If you see only `HTTP 000`, the apps are still starting:
   wait a few seconds and run the command again.
   ```bash
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8111/ping
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8112/ping
   ```
   You should see `{"mode":"vulnerable","status":"ok"}` and then `{"mode":"fixed","status":"ok"}`,
   each followed by `HTTP 200`.
3. **The attack on the vulnerable app:** a password spray. One IP, `203.0.113.20`, tries 20
   different usernames (`admin1` to `admin20`), each once, and every attempt fails. The loop
   prints the attempt number in front of each answer.
   ```bash
   for i in $(seq 1 20); do printf 'attempt %s: ' "$i"; curl -s -X POST http://localhost:8111/login-attempt -H 'Content-Type: application/json' -d '{"username": "admin'"$i"'", "success": false, "source_ip": "203.0.113.20"}'; done
   ```
   You should see 20 lines, `attempt 1:` to `attempt 20:`, and `"status":"recorded"` in every
   answer. On a fresh start, attempt 1 says `"count_for_key":1`. Now read `alert`,
   `count_for_key` and `note` in all the answers. Does the count go up? Is there an alert? Write
   down what you see, and copy the loop command and the last answer into the worksheet.
4. **The same spray on the fixed app:**
   ```bash
   for i in $(seq 1 20); do printf 'attempt %s: ' "$i"; curl -s -X POST http://localhost:8112/login-attempt -H 'Content-Type: application/json' -d '{"username": "admin'"$i"'", "success": false, "source_ip": "203.0.113.20"}'; done
   ```
   You should see 20 lines again. Find the **first** answer with `"alert":true`; it also has
   `"flag":"FLAG{...}"`. That response is the evidence: record it with the loop command and the
   attempt number where the first alert appeared. The number is right only on a fresh start. If
   attempt 1 does not say `"count_for_key":1`, the app still remembers old attempts: run
   `docker compose restart vulnerable fixed`, wait about 10 seconds, and send the loop again.
5. **Check that the vulnerable app's counter itself works:** the same username fails 3 times from
   one IP.
   ```bash
   for i in 1 2 3; do printf 'attempt %s: ' "$i"; curl -s -X POST http://localhost:8111/login-attempt -H 'Content-Type: application/json' -d '{"username": "alice", "success": false, "source_ip": "198.51.100.7"}'; done
   ```
   On attempt 3 you should see `"alert":true`, with no flag. So the vulnerable app *can* alert.
   Compare these three requests with the requests in step 3. What is different? Use your answer
   when you write 2b.
6. **Stop the apps when you finish.**
   ```bash
   docker compose down
   ```

To start again from zero, run `docker compose restart vulnerable fixed` (the counters live in each
app's memory, so a restart resets them). If a step doesn't match, check that Docker Desktop is
running and that you are in this lab folder. Still stuck? Ask in a private comment on Local 09, or
in the last teaching class on Tue 23 Feb 2027.

## Run it
```bash
cd {{ labpath }}
docker compose up -d --build     # vulnerable_app.py on :8111, fixed_app.py on :8112
python3 -m pip install requests             # once, on the host
python3 exploit.py
```
`exploit.py` runs the main checks in one go (an optional self-check, not a replacement for the
steps above; the Step-by-step needs no Python). It prints the results of the lab, so run it only
after you finish the steps. Run it on freshly started apps (`docker compose restart vulnerable
fixed` first): it picks a random `203.0.113.x` address on each run, and an address the apps have
already seen would make its checks fail. Expect two `PASS` lines and exit `0`.

**Verified (2026-12-23):** `docker compose up -d --build` and every command in Step-by-step were
run as written on macOS, in bash and in zsh (the macOS default shell). `docker compose restart
vulnerable fixed` reset both counters. `exploit.py` then ran from the host against the published
ports: two `PASS` lines, exit code `0`. The "get this lab" commands (A, B and C) were run as
written on 2026-11-08, in bash and in zsh, on a fresh clone. Windows Git Bash was not tested. This
page does not show the results of steps 3 and 4: finding them is your task.

**Shared demonstration marker.** No personal `.env` or individual flag is required. Any
`flag` printed by this simulation is a public example marker; it does not identify the student
and is not graded by itself. Submit the exact request or command, the complete relevant
vulnerable and fixed responses, and your own explanation of the security effect. The instructor
may ask you to reproduce and explain the result live. Do not use real credentials in evidence.

## Deliverable
- **C5R1 (Part 2):** the evidence for 2a (your loop commands, the answers from both apps, and the
  attempt number of the first alert) and your answer to 2b.
- **C5R2 (Part 1):** your answers to questions 1–5.

Use your own words. You may answer in Thai or English. Write your answers on the **Local09 Answer
Sheet** copy in Classroom and click Turn in (no PDF needed). Full tasks: `worksheet.md`.

## References
- [CloudTrail event history and console sign-in events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-aws-console-sign-in-events.html).
- [CloudTrail delivery to CloudWatch Logs, metric filters and alarms](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/monitor-cloudtrail-log-files-with-cloudwatch-logs.html).
- [Metric filters and high-cardinality dimension guidance](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntaxForMetricFilters.html).
- [EventBridge AWS Sign-In events](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-signin.html).
