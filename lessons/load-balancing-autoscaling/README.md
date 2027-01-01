# {{ slot_label }} — Load Balancing & Auto-Scaling Under Load

**Topic (source):** AWS Academy Cloud Foundations' load-balancer / auto-scaling-group lab topic
(target groups behind an ALB, an Auto Scaling Group reacting to CPU load), described here in our
own words — **not** copied from any AWS Academy file. **Kind:** HYBRID (Part 1 conceptual essay
+ Part 2 small lab).

**Concepts:** load balancer + target group + auto-scaling group relationship, min/max/desired
capacity, scaling triggers, unauthenticated/unthrottled endpoints as a cost and availability
risk · **Analogous CWE:** CWE-400 (Uncontrolled Resource Consumption). This general pattern is
sometimes called "Denial of Wallet". In the cloud, every extra instance is paid for, so keep the
cost in mind while you run the lab. Worksheet Part 1 asks you to explain this attack in your own
words.

## This lesson — what to do
1. **Before Week 09 class** — make sure Docker Desktop works, study Cloud Foundations Module 10,
   and complete its Knowledge Check after learning. Open the assigned AWS load-balancing and
   auto-scaling lab so you are ready to run it during class.
2. **Week 09 class** — complete AWS Lab 6 first. It is the guided lab for this week, inside your
   **AWS Academy Cloud Foundations** course. That is where you learn the actual ALB, target-group
   and ASG console workflow. Then start this local simulation
   with the **Step-by-step** below (`docker compose up -d --build`). Its Flask counter stands in
   for an Auto Scaling Group's `current_instances`; it does not create real AWS capacity.
3. **Submit by Mon 18 Jan 2027, 23:59** — finish at home (Week 10 has no class) and fill in the
   **Local05 Answer Sheet** copy in Classroom. Room **C5R1** does **Part 1 (Conventional)**. Room
   **C5R2** does **Part 2 (AIR-Sec)** and includes the request/response evidence. See
   [SUBMISSION.md](../../SUBMISSION.md).

## Objectives
- Explain, in your own words, how a **load balancer**, its **target group(s)**, and an
  **Auto Scaling Group** work together to keep a fleet sized to demand.
- Explain why an Auto Scaling Group's **min/max capacity** bounds exist, and what problem each
  bound prevents.
- Explain why a public endpoint with no login check and no call limit is a **security** problem
  and a **cost** problem (CWE-400). Compare what an authentication check and a rate limit each
  do.

## Signature exercise — "Generate Load"
Two Flask targets simulate the same scaler; the only difference is what `POST /generate-load`
requires before it will accept a job:

| Service | Port | Auth required? | Rate limit? | Anonymous caller can reach `current_instances = 6`? |
|---|---|---|---|---|
| `vulnerable_app.py` | `:8109` | No | No | **Yes — in ~40 calls** |
| `fixed_app.py` | `:8110` | Yes (`X-Api-Key`) | Yes (per-key call cap) | **No — rejected at call 1 (401)** |

**Why this lab is interesting:** the endpoint has no code bug. It does what it was built to do.
When you run the steps, watch two things: who is allowed to call the endpoint, and how many
times. The worksheet asks you to explain the risk in your own words.

1. **Baseline:** `GET /status` on either app shows `current_instances` starting at 2 (the
   simulated ASG's minimum), `load_units` at 0.
2. **The attack:** loop `POST /generate-load` with no headers at all against the vulnerable app.
   Every 10 `load_units` triggers +1 instance (capped at the simulated ASG max of 6). By call
   ~40, `current_instances` hits 6 and the response includes the flag.
3. **Confirm the fix:** send the same request with no key to the fixed app (step 6 of the
   Step-by-step below) and write down the status code. Then do step 7 with the correct key and
   write down what happens. The fixed app makes two separate checks before it accepts a job. When
   you run the steps, note what each check stops. The worksheet asks you to explain, in your own
   words, what could still happen with only one of the two checks.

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
remember every call until they restart.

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
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8109/ping
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8110/ping
   ```
   You should see `{"mode":"vulnerable","status":"ok"}` and then `{"mode":"fixed","status":"ok"}`,
   each followed by `HTTP 200`.
3. **Look at the starting size of each fleet.**
   ```bash
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8109/status
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8110/status
   ```
   Both should show `"current_instances":2,"load_units":0` (2 is the minimum) and `HTTP 200`.
4. **The attack:** send 40 load requests to the vulnerable app with no key and no headers at
   all. The loop prints the call number in front of each answer.
   ```bash
   for i in $(seq 1 40); do printf 'call %s: ' "$i"; curl -s -w 'HTTP %{http_code}\n' -X POST http://localhost:8109/generate-load; done
   ```
   Watch `current_instances` grow from 2 by one every 10 calls (`load_units` 10, 20, 30, 40). On
   call 40 it reaches 6 (the maximum) and the answer contains `"flag":"FLAG{...}"` and `HTTP 200`. Record
   the complete response, loop command, and call number; the marker is shared.
5. **Check the vulnerable fleet now.**
   ```bash
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8109/status
   ```
   You should see `"current_instances":6,"load_units":40`: an anonymous script pushed the fleet
   to its most expensive size.
6. **The same request on the fixed app, with no key:**
   ```bash
   curl -s -w 'HTTP %{http_code}\n' -X POST http://localhost:8110/generate-load
   ```
   You should see `{"error":"Unauthorized","reason":"missing or invalid X-Api-Key"}` and
   `HTTP 401`, with no flag.
7. **The fixed app with the valid API key.** The key is set in this lab's `docker-compose.yml`
   (`API_KEY`). This loop sends 8 requests with it:
   ```bash
   for i in $(seq 1 8); do printf 'call %s: ' "$i"; curl -s -w 'HTTP %{http_code}\n' -X POST http://localhost:8110/generate-load -H 'X-Api-Key: s3cret-scaling-key'; done
   ```
   The first calls show `"status":"job-accepted"` and `HTTP 200`. Then the answers change to
   `{"error":"TooManyRequests",...}` and `HTTP 429`. Count how many calls were accepted before
   the first `429`, and copy the `429` message: you need both for the worksheet (2a and 2c).
8. **Check the fixed fleet now.**
   ```bash
   curl -s -w 'HTTP %{http_code}\n' http://localhost:8110/status
   ```
   Compare `current_instances` here with what you saw in step 5.
9. **Stop the apps when you finish.**
   ```bash
   docker compose down
   ```

Both apps keep their counters in memory. If you run the steps a second time, the vulnerable app
returns the flag on the first call and the fixed app answers `429` straight away. To start again
from the beginning, run `docker compose restart vulnerable fixed`. If a step doesn't match, check
that Docker Desktop is running and that you are in this lab folder, then write a private
comment on Local 05 in Classroom.

## Optional self-check
The Step-by-step above needs only Docker and `curl`. If you also want to run `exploit.py`, install
its Python dependency in a virtual environment inside this lab folder (`.venv/` is ignored by Git).

macOS or Linux:
```bash
python3 -m venv .venv
.venv/bin/python -m pip install requests
.venv/bin/python exploit.py
```
Windows Git Bash (with the Python launcher installed):
```bash
py -3 -m venv .venv
.venv/Scripts/python.exe -m pip install requests
.venv/Scripts/python.exe exploit.py
```
`exploit.py` runs the main checks in one go (an optional self-check, not a replacement for the
steps above). Run it on freshly started apps (`docker compose
restart vulnerable fixed` first). Expect two `PASS` lines and exit `0`: the vulnerable app
reaching max instances (6) and returning the flag in well under 100 anonymous calls, and the fixed
app rejecting the anonymous caller (401) before it can accumulate any meaningful load.

**Verified (2026-11-08; revised commands retested 2026-11-12 on macOS):** The "get this lab" commands (A, B and C) were run as written on 2026-11-08, in bash and in zsh, on a fresh clone. `docker compose up -d --build` was run on this machine (macOS) and
every command in Step-by-step was run as written in bash; the step 4 loop was also run in zsh,
the macOS default shell. Windows Git Bash was not tested. The optional environment override was tested; `docker compose restart vulnerable fixed` returned
both apps to `current_instances` 2, `load_units` 0. `exploit.py` then ran from the host against
the published ports and printed the same lines as before. On 2026-11-12, the revised step 4 loop
showed `HTTP 200`, and the virtual-environment self-check returned two `PASS` lines. Real captured
output, flag value masked:
```
=== VULNERABLE (no auth, no rate limit) (http://localhost:8109) ===
[*] call 40: anonymous POST /generate-load -> 200 {'current_instances': 6, 'flag': 'FLAG{...}', 'load_units': 40, 'max_instances': 6, 'min_instances': 2, 'status': 'job-accepted'}
PASS: anonymous caller drove current_instances to 6 in 40 calls on the vulnerable app, flag = FLAG{...}

=== FIXED (X-Api-Key required + rate limit) (http://localhost:8110) ===
[*] call 1: anonymous POST /generate-load -> 401 {'error': 'Unauthorized', 'reason': 'missing or invalid X-Api-Key'}
PASS: anonymous caller correctly REJECTED on the fixed app (401) after 1 call(s), no flag, fleet never reached max instances
```
Exit code `0`. One more check, which `exploit.py` does not run: call the fixed app **with** the
correct `X-Api-Key` until it answers `429`. You run this check yourself in step 7 of the
Step-by-step.

**Shared demonstration marker.** No personal `.env` or individual flag is required. Any
`flag` printed by this simulation is a public example marker; it does not identify the student
and is not graded by itself. Submit the exact request or command, the complete relevant
vulnerable and fixed responses, and your own explanation of the security effect. The instructor
may ask you to reproduce and explain the result live. Do not use real credentials in evidence.

## Deliverable
**C5R1 (Part 1):** your five short answers (questions 1–5). **C5R2 (Part 2):** the 2a lab
evidence, plus your 2b and 2c answers. The 2a evidence is: the loop command you sent to the
vulnerable app and the call number at which `current_instances` reached 6; the vulnerable
response body and HTTP status code; the HTTP code and the error from the same request sent to the
fixed app with no key; and, for the fixed app with the valid API key, how many calls were accepted
before the first `429` and the message the `429` gave.
You may answer in Thai or English. Write your answers on the
**Local05 Answer Sheet** copy in Classroom and click Turn in (no PDF needed). Full tasks:
`worksheet.md`.

## References
- AWS Elastic Load Balancing documentation — *What is a target group?*, *Application Load
  Balancer components* (publicly available, general concept — no AWS Academy file used or
  copied).
- AWS Auto Scaling documentation — *Auto Scaling group concepts*, specifically minimum, maximum,
  and desired capacity, and scaling policies (publicly available, general concept only).
- OWASP — *API4:2023 Unrestricted Resource Consumption* (general, publicly documented concept
  matching this lesson's endpoint design).
