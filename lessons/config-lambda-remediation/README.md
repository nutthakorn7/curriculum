# {{ slot_label }} — AWS Config + Lambda Auto-Remediation (Inverted Allowlist)

**Topic:** The Week 18 AWS Academy Cloud Security Foundations Module 7 lab introduces AWS Config
and Lambda in an incident response workflow. Follow the current AWS Academy instructions for the
real lab; this original local exercise isolates one remediation logic error.
**Kind:** HYBRID (small lab + conceptual material; the AWS Config "resource inventory / compliance
tracking" mechanics are covered as concept only, in the worksheet, not simulated in code).
**Concepts:** compliance auto-remediation, allowlist vs. denylist logic, logic errors in
automation, security-group inbound-rule hygiene · **Analogous CWE:** CWE-697 (Incorrect Comparison),
CWE-284 (Improper Access Control).

## This lesson — what to do
1. **Week 18 class (100 min, Tue 23 Feb 2027)** — open Cloud Security Foundations Module 7 before
   class, then complete Lab 7.1 (*Remediating an Incident by Using AWS Config and Lambda*) in the
   scheduled 75-minute lab block. Lab 7.1 is a guided lab inside the AWS Academy course Cloud
   Security Foundations, in Module 7. Use it to learn the AWS console UI: Config rules, compliance
   timeline, Lambda console, and CloudWatch Logs. Keep before/after security-group observations.
2. **After that class (45–60 min outside class)** — C5R2 answers worksheet Part 1 and does not need
   Docker. C5R1 does worksheet Part 2: run a local, from-scratch simulation of the same
   remediation idea. A tiny Flask API stands in for a security group and a remediation function
   you can inspect without an AWS account. Follow **Step-by-step** below (kickoff:
   `docker compose up -d --build`).
3. **Submit by Mon 8 Mar 2027, 23:59** — fill in your Classroom **Local10 Answer Sheet** copy and
   click Turn in. Submissions close at that time; there is no late work. See
   [SUBMISSION.md](../../SUBMISSION.md).

## Objectives
- Explain, at a high level, how AWS Config flags a resource NON_COMPLIANT and how a Lambda-based
  remediation action is meant to fix it automatically (full treatment in worksheet Part 1 — this
  lab does not simulate Config's resource-inventory/compliance-timeline machinery, only the
  remediation function itself).
- Find the logic error in a remediation function by comparing the security group before and after
  it runs.
- Explain in your own words what that error does, and how to check that a remediation function did
  the right thing.

## Signature exercise — "The Inverted Allowlist"
Two Flask targets with the same endpoints. Both should keep only the rules on the allowed ports
`{80, 443}` and remove every other rule. The vulnerable app has one logic error in the condition
that decides which rules to keep.

| Service | Port | `mode` in `/ping` |
|---|---|---|
| `vulnerable_app.py` | `:8115` | `vulnerable` |
| `fixed_app.py` | `:8116` | `fixed` |

1. **Baseline:** `POST /reset` seeds a security group with three inbound rules: port 80
   (`0.0.0.0/0`), port 443 (`0.0.0.0/0`), and port 22/SSH (`0.0.0.0/0`) — the last one is what a
   real Config rule (e.g. `restricted-ssh`) would flag as NON_COMPLIANT.
2. **Run remediation:** `POST /remediate` on each target.
3. **Check the result:** `GET /security-group`. Do not stop at step 2: read the final rules.
4. **Compare:** for each app, which rules are left and which are gone? What did the vulnerable app
   get wrong?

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
Windows (it comes with Git). Each step says what you should see. Do them in order: the
vulnerable app gives the flag only after its remediation has run.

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
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8115/ping
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8116/ping
   ```
   You should see `{"mode":"vulnerable","status":"ok"}` and then `{"mode":"fixed","status":"ok"}`,
   each followed by `HTTP 200`.
3. **Reset the vulnerable app's security group** to its starting rules.
   ```bash
   curl -s -w 'HTTP %{http_code}\n' -X POST http://localhost:8115/reset
   ```
   You should see `"status":"reset"` and three inbound rules, all from `0.0.0.0/0`: ports 80, 443
   and 22 (SSH). Port 22 open to everyone is the rule a real AWS Config check would flag.
4. **Run the vulnerable app's remediation:**
   ```bash
   curl -s -w 'HTTP %{http_code}\n' -X POST http://localhost:8115/remediate
   ```
   You should see `"status":"remediated"` and `HTTP 200`. Now read `"after"`: which ports are left?
   Compare them with the allowed ports, 80 and 443.
5. **Check the vulnerable app's security group now:**
   ```bash
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8115/security-group
   ```
   You should see `"rules"`, `"dangerous_rules_present"` and `"flag":"FLAG{...}"`. Record the full
   response in the worksheet, together with the three commands from steps 3–5 and which rules
   survived and which were removed. If there is no flag, run steps 3, 4 and 5 again in this order.
6. **The same three steps on the fixed app:**
   ```bash
   curl -s -w 'HTTP %{http_code}\n' -X POST http://localhost:8116/reset
   curl -s -w 'HTTP %{http_code}\n' -X POST http://localhost:8116/remediate
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8116/security-group
   ```
   The last answer has no flag. Compare its `"rules"` and `"dangerous_rules_present"` with step 5,
   and write down which rules are left this time.
7. **Stop the apps when you finish.**
   ```bash
   docker compose down
   ```

You can repeat steps 3–6 at any time: `/reset` puts the starting rules back. If a step doesn't
match, check that Docker Desktop is running and that you are in this lab folder. Still stuck? Ask in
a private comment on Local 10 before Mon 8 Mar 2027, 23:59. Tue 23 Feb 2027 is the last teaching
class. Tue 2 Mar 2027 is a mock exam in the normal class time; details will follow.

## Run it
```bash
cd {{ labpath }}
docker compose up -d --build       # vulnerable_app.py on :8115, fixed_app.py on :8116
python3 -m pip install requests               # once, on the host
python3 exploit.py
```
`exploit.py` runs the main checks in one go (an optional self-check, not a replacement for the
steps above; the Step-by-step needs no Python). It prints the results of the lab, so run it only
after you finish the steps. Expect two `PASS` lines and exit `0`.

**Verified (2026-12-23):** `docker compose up -d --build` and every command in Step-by-step were
run as written on macOS, in bash and in zsh (the macOS default shell). `exploit.py` then ran from
the host against the published ports: two `PASS` lines, exit code `0`. The "get this lab" commands
(A, B and C) were run as written on 2026-11-08, in bash and in zsh, on a fresh clone. Windows Git
Bash was not tested. This page does not show the results of steps 4–6: finding them is your task.

**Shared demonstration marker.** No personal `.env` or individual flag is required. Any
`flag` printed by this simulation is a public example marker; it does not identify the student
and is not graded by itself. Submit the exact request or command, the complete relevant
vulnerable and fixed responses, and your own explanation of the security effect. The instructor
may ask you to reproduce and explain the result live. Do not use real credentials in evidence.

## Deliverable
- **C5R1 (Part 2):** the evidence for 2a (the request sequence `/reset`, `/remediate`,
  `/security-group` and the complete answers from both apps) and your answers to 2b and 2c.
- **C5R2 (Part 1):** your answers to questions 1–5.

Use your own words. You may answer in Thai or English. Write your answers on the **Local10 Answer
Sheet** copy in Classroom and click Turn in (no PDF needed). Full tasks: `worksheet.md`.

## References
- AWS Config documentation — *Evaluating resources with rules*, *Remediating noncompliant
  resources* (publicly available, general concept — no AWS Academy file used or copied).
- AWS Lambda documentation — *Using Lambda with other services* (event-driven remediation
  pattern, general concept only).
- AWS EC2 documentation — *Security group rules*, specifically why an inbound rule open to
  `0.0.0.0/0` on a management port (22/3389) is treated as a high-severity finding by most cloud
  security posture tools.
