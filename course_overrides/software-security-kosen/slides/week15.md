---
marp: true
theme: default
paginate: true
header: "Software Security 2 · 02005094 · Week 15"
style: |
  section.pic { padding: 58px 36px 12px; }
  section.pic h2 { font-size: 30px; margin: 0 0 4px; }
  section.pic img { height: 556px; width: auto; }
  section.fit22 { font-size: 22px; }
  section.fit22 td, section.fit22 th { padding: 5px 10px; }
---

<!-- Current KOSEN class: 150 minutes = quiz/review10 + brief15 + shared practical100 + debrief20 + capture5. Full deck is pre-class/reference; select only the short live explanation. Both versions: common60 plus Conventional40 OR AIR20/10/10. Viva verifies existing work, no extra score or automatic-zero gate. -->


# Week 15
## DevSecOps: Putting It Together
Software Security 2 · Tuesday 16 February 2027, 09:05–11:50

<!-- Final technical teaching week. Hook: configured CI checks can catch selected defects on each run. Today the required core adds a bounded checker and records red-to-green evidence; the full scanner workflow and required merge protection are separate extension/configuration work. ~2 min. -->

---

## Today

- Security checks that run by themselves after every push (**CI**)
- Logging, monitoring & alerting
- Failing safely
- Vulnerability mgmt & disclosure
- 🎮 Optional game: **Break the Build** (Red vs Blue), 0 points

<!-- Roadmap. Path for the 15 minutes: Start here 1, One push 1.5, Red or green 1.5, Two questions 1, Log line 2, Exception 2, When the check breaks 2, Today's lab 2. That is 13 minutes, and 2 for questions and changing slides. The other slides are for reading at home, for the lab and for the debrief. The required local core compares fail-open and fail-closed behavior, implements a student authorization/logging control, and records the same checker red then green. The full Red/Blue scanner game is extension practice. -->

---

<!-- _class: fit22 -->

## Start here: words for a pipeline

| Word | In plain words | Example |
|---|---|---|
| **Commit** | one saved change in git | "tea costs 45 now" |
| **Push** | send your commits to GitHub | `git push` |
| **Pull request (PR)** | "please add my change to the main code" | a page on GitHub |
| **CI** | a computer runs your checks after every push | GitHub Actions |
| **Pipeline** | the list of all checks | `security-ci.yml` |
| **Job**, **step** | a job is a list of steps, done in order | get the code, run the tests |
| **Green**, **red** | every check that ran passed, or one said no | ✓ or ✗ next to your commit |
| **Gate** | a check that can turn the run red | "any test fails: red" |

> **DevSecOps** = put the security checks into the pipeline, next to the normal tests

<!-- FOUNDATION, in-class core, ~1 min. Students have pushed code to their fork every week, so commit and push are known. New today: a computer reacts to the push. CI is short for continuous integration. Ask: who runs your checks now, and what happens on the day you forget? -->

---

<!-- _class: fit22 -->

## The whole course in one pipeline

- SAST (Wk2) · SCA + image scan (Wk12–13) · IaC (infrastructure-as-code) config scan (Wk13) · secret scanning (Wk2)
- Automated gates instead of one-off scans
- **Secure by Design** as the default

![One app, three layers. You are here: W15. W13, where it runs: a secret baked into an image layer and an IAM policy with Action * on Resource *; fix with a hardened image and least privilege. W14, what it says: the app gets a chatbot; typed text overrides its rules (prompt injection) and its reply goes into the page unescaped (XSS); fix with guardrails, secret redaction and output escaping. W15, how it ships: Semgrep, Trivy and Gitleaks check every push, a red gate fails the PR, and the app denies on error.](img/story-spine.svg)

<!-- The story spine one last time: W13's image and IAM mistakes and W14's injection and XSS are exactly what this pipeline is built to catch on every push. The synthesis slide — walk back through the term: every tool we used by hand now runs automatically on every PR. Manual scanning doesn't scale and humans forget; pipelines don't. ~4 min. -->

---

<!-- _class: pic -->

## One push, step by step

![You change the code, commit and push. A clean computer starts and runs one job, step by step: get your code, install what the code needs, run the check. If every check that ran passed, you see green. If a check said no, you see red and the log shows which one. You fix it and push again. A pipeline can have many jobs, and they run side by side.](img/ci-one-push.svg)

<!-- FOUNDATION, in-class core, ~1.5 min. Follow one small change from left to right. The clean computer matters: "it works on my laptop" is not enough, because nothing from your laptop is there except the code you pushed. Step 3 is an ordinary command that students can type themselves; that is exactly what they do today. Red is not a punishment: it is the pipeline working. Steps inside one job run in order, and jobs normally run side by side; a later picture shows three jobs. -->

---

<!-- _class: fit22 -->

## Result: how CI knows red or green

Every program gives a number when it ends: the **exit code**. Type `echo $?` right after the command to see it.

| We ran | Exit code | As a step in CI |
|---|---|---|
| `python3 -c 'print("tea")'` | 0 | green |
| `python3 -c 'print(1/0)'` | 1 | red |
| `python3 check_student.py`, nothing written yet | 1 | red |
| `python3 check_student.py`, finished code | 0 | green |

- **0** = success. Any other number = failure
- CI does not read the text on the screen. It looks at this number
- Today you run the check yourself. In CI, the same command is one step

<!-- EVIDENCE, in-class core, ~1.5 min. Exit codes from a real run on 2026-12-24; the last column is the GitHub Actions rule (zero = success, any other number = failure, see "Setting exit codes for actions" in the GitHub docs), not a run on GitHub. Say it with the hands: the program ends, the number goes to CI, the light changes. The file student-check-ci.yml in the lab folder has exactly this step, and it is optional. -->

---

<!-- _class: pic -->

## One push, three jobs

![The security-ci.yml pipeline at a glance. A push or PR to main starts three jobs in parallel: Semgrep (SAST), Trivy (SCA plus IaC) and Gitleaks (secrets, whole git history). Each job runs the same three phases. The report step never fails (|| true or exit-code "0"). The upload step (if: always()) sends the SARIF to the GitHub Security tab, where every finding of every severity shows. The gate step re-scans and can fail the build. Semgrep's --error and Gitleaks' --exit-code 1 fail on any finding. Trivy's two gates fail only on HIGH or CRITICAL, and the IaC gate is skipped if the SCA gate already failed. The report shows everything; the gate decides.](img/pipeline-at-a-glance.svg)

<!-- Walk it left to right before the YAML: ① report never fails, ② upload always runs, ③ the gate is the step meant to turn the build red — that's Part 2 Q1 in one picture. (An upload can still fail on its own, e.g. a private repo without code scanning — that's why the lab uses a public throwaway repo.) Point at the footnote: the Security tab shows MEDIUM findings like DS-0001 that the gate lets through. ~2 min. -->

---

## A security gate

```yaml
# .github/workflows/security-ci.yml
- semgrep   # SAST
- trivy     # SCA (fs) + IaC (config) — image scan is optional, off by default
- gitleaks  # secrets + git history
# each tool runs TWICE: once to report (SARIF, always), once to gate (fails the build)
```

- The token gets only what it needs: `contents: read`, `security-events: write`
- Results (SARIF) go to the GitHub **Security** tab
- A red run **blocks** a merge only if the jobs are **required checks** (branch protection)

```sim
gate-check
```

<!-- The worked example — this is the lab's actual pipeline. Be precise: Trivy's active jobs are fs (SCA) and config (IaC) — the image-scan step exists in the YAML but is commented out/optional, don't claim it's active. The "runs twice" pattern (report step + separate gate step) is what Part 2 Q1 is built around — say it explicitly. The sim's 2 decoys are the actual worksheet nuance: chmod 777 has no Trivy rule at any severity, while FROM:latest IS detected (DS-0001) but rated MEDIUM and filtered by severity:HIGH,CRITICAL — same green build, different reason. The gate conditions differ by tool: Semgrep selected-rule findings, Trivy HIGH/CRITICAL, Gitleaks detections. A gate that only warns gets ignored. ~6 min. -->

---

## Platform option — GitHub Advanced Security

- **CodeQL** code scanning (SAST) on every PR
- **Secret scanning** + push protection
- **Dependabot** for vulnerable deps
- **SonarQube** as a quality/SAST gate alongside

> Same idea as the YAML gate — managed, in the repo.

<!-- The managed equivalent they'll meet in industry. Same concept, less YAML to maintain. Mention SonarQube as the common quality-gate they'll see in internships. ~3 min. -->

---

## Two questions at the door

You know this from Week 6. A cafe has a room for managers.

| | Who are you? | May you go in? | Door |
|---|---|---|---|
| **No card** | we do not know | not asked | closed |
| **bob**, works here | bob | no, not a manager | closed |
| **alice**, manager | alice | yes | open |

- Question 1 = **authentication** (authn) · question 2 = **authorization** (authz)
- In the lab log, `event=authz_failure` means "the door said no", and `reason=` says why

<!-- FOUNDATION, in-class core, ~1 min. Recap of Week 6. A token is like a card: first see who holds it, then check what this person may do. The same two names come back in the lab as alice-token and bob-token, and "manager" is "admin" there. The last bullet prevents a common question about the word authz in the lab log: the event is the decision at the door; the reason says which question had no good answer. -->

---

<!-- _class: pic -->

## How to read a log line

![One log line from the door of a cafe, split into six parts. When: 2027-02-16 02:20:11, in UTC. How important: level=WARNING. What happened: event=entry. What was the answer: outcome=deny. Who: subject=bob. Why: reason=not_a_manager. The same names come back in many lines, so a program can search the log, count the lines and send an alert.](img/log-line.svg)

<!-- FOUNDATION, in-class core, ~2 min. Read the grey line once as a whole, then box by box. Ask: which box would you count to find somebody who tries the door 200 times in one night? A log is a record of what happened, monitoring means that somebody or something reads it, and an alert says "look at this now". A line has only the fields that fit: not every line has a subject or a reason. The lab containers write the time in UTC, so a line from 09:20 Thai time says 02:20; the students' own stamp says +07. In the lab there is one more field, src_ip, the address that the service saw. -->

---

## Logging, monitoring, alerting

- **A09:2025** — without logs you can't detect or respond
- Log security events (authn, authz failures, anomalies)
- **Never log the secret/token value itself** (CWE-532) — log `reason=bad_token`, not the token
- Alert on suspicious patterns

<!-- Shift from prevention to detection. A09 (logging/monitoring failures) is a Top 10 risk because you can't respond to what you can't see. The CWE-532 point is graded (Part 2 Q4) and easy to skip if you only say "log security events" — a log line that captures the bad token has just created a new secrets-in-logs problem. Recall W6: we read attacker actions FROM logs — but only if they were logged. ~4 min. -->

---

<!-- _class: fit22 -->

## What stays out of the log

Many people and programs read a log, and it is kept for a long time.

| Write this | Leave this out |
|---|---|
| when it happened | the password or the token |
| who: a user name | the whole request |
| the answer: allow or deny | the text of an error message |
| why: one short, fixed word | personal data that nobody needs |
| the type of an error | |

- Test for every field: "Can I still use this line if a stranger reads it?"
- An error message can repeat what the user typed. The exception page shows an example

<!-- FOUNDATION, reference, ~1.5 min. A log helps only if it has enough to act on and nothing worth stealing. Ask: who can open the log of your own project? Many teams log too much on the first day, because they copy the whole request. -->

---

## Detection tooling

- **NIDS** (network intrusion detection) — Snort / Suricata watch network traffic
- **HIDS** (host intrusion detection) — OSSEC watches one machine
- **SIEM** (collects and connects alerts) — Security Onion bundles these tools
- Network visibility: **TAP** (lossless) vs **SPAN** (cheap, can drop)

<!-- Awareness of the defender's toolkit. NIDS watches the wire, HIDS watches the host, SIEM correlates everything. TAP vs SPAN is a practical gotcha: SPAN ports drop packets under load — you miss attacks. Keep brisk. ~3 min. -->

---

## Alerts — the confusion matrix

| | Incident real | No incident |
|---|---|---|
| **Alert fired** | True positive ✅ | False positive |
| **No alert** | **False negative** 💀 | True negative |

- False negative = worst case (missed attack)
- Some false positives are inevitable — tune, don't silence

<!-- Ties back to W2 triage. The danger asymmetry: a false negative = an attack you never saw. But too many false positives → alert fatigue → analysts mute everything → effective false negatives. The skill is TUNING. ~4 min. -->

---

## When something happens (NIST SP 800-86)

**Collection → Examination → Analysis → Reporting**

- Collect what disappears first (**order of volatility**): memory → temp files → disk → logs
- Failed/success logins: Windows Event **4625 / 4624**

<!-- A taste of incident response / forensics. Order of volatility: capture RAM before you pull the plug — it's gone on shutdown. 4625 (failed) / 4624 (success) are the login events they'd grep in a real investigation. ~4 min. -->

---

<!-- _class: fit22 -->

## What is an exception?

An **exception** is an error while the program runs. If your code does not catch it, the script stops.

```python
prices = {"tea": 40, "cake": 65}
print(prices["tea"])           # 40
print(prices.get("juice"))     # None
try:
    print(prices["juice"])
except Exception as e:
    print(type(e).__name__)    # KeyError
    print(e)                   # 'juice'
print("still running")         # still running
```

- `prices["juice"]`: there is no juice, so Python raises an exception
- `prices.get("juice")`: there is no juice, so you get `None`. No exception
- `except` says what happens next. **You** write that decision

<!-- FOUNDATION, in-class core, ~2 min. The comments are the real output, run on 2026-12-24. Go line by line and let students say the output first. Two small points for later: the same missing item gives None in one style and an exception in the other, and the message is the word that was typed, so a log should keep the type and not the message. Ask: what should a cafe do when the price is missing, sell it for free or not sell it? -->

---

<!-- _class: pic -->

## When the check itself breaks

![A door with a card reader and three cases. A manager's card: the door opens. A card we do not know: the door stays closed. The reader is broken: there is no answer at all, and the door can fail open, so it opens, or fail closed, so it stays closed. Somebody must choose case 3 before it happens. Question: what if the code treats an unknown card as an error?](img/check-breaks-door.svg)

<!-- FOUNDATION, in-class core, ~2 min. Cases 1 and 2 are the check doing its job. Case 3 is different: there is no answer. Both choices can be right: a fire exit fails open, because people must get out; a room with money fails closed; a login or an admin page fails closed. The danger is when nobody chose. End with the question in the grey bar and do not answer it. Students find the answer in Core task 1, and they explain it in their own words. -->

---

## Fail safely

- **A10:2025** — mishandled errors leak info / fail open
- **Fail closed:** deny on error, don't bypass checks
- Don't expose stack traces / secrets in errors

<!-- A design principle that recurs: when something breaks, DENY (fail closed), don't accidentally grant access (fail open). Verbose errors leak schema/secrets (recall W4 error-based enumeration). ~3 min. -->

---

<!-- _class: fit22 -->

## Result: bob is not an admin

We sent bob's token to both lab services.

```bash
curl -s localhost:8090/admin -H 'Authorization: bob-token'
curl -s localhost:8091/admin -H 'Authorization: bob-token'
```

| | :8090 insecure | :8091 secure |
|---|---|---|
| **Answer** | `{"error":"forbidden"}` (403) | `{"error":"forbidden"}` (403) |
| **Web server log** | `"GET /admin HTTP/1.1" 403 -` | `"GET /admin HTTP/1.1" 403 -` |
| **Security log** | nothing | `event=authz_failure outcome=deny subject=bob src_ip=… reason=not_admin` |

- The check worked and said no, on both
- Only one service wrote down **who** and **why**

> In Core task 1 you send other requests. Do both services still agree?

<!-- EVIDENCE, reference for the start of Core task 1, ~1.5 min. Show it for about 1 minute once most students have both services running, then go back to the task list. Real run on 2026-12-24, containers from this week's lab image. The two answers are the same, so a test with bob alone would say that both services are fine. That is the point of the question at the end. Do not answer it. -->

---

## Vulnerability management & disclosure

- Triage by severity; track to remediation (SLAs)
- **Coordinated disclosure** & bug bounties
- security.txt; a path for researchers to report

<!-- The professional/ethical close: finding a bug is step one; managing it to a fix (with SLAs) is the job. Coordinated disclosure + security.txt = how to receive reports responsibly. Connects to the course ethics theme. ~3 min. -->

---

## Today's lab: four core tasks

> 📋 **Worksheet 15** — `labs/week15-devsecops-pipeline/worksheet.md` · 100 minutes, on your own machine

- **Core task 1 (20 min):** ask both services for `/admin` and compare the answers
- **Core task 2 (30 min):** run `python3 check_student.py` before you edit: **red**. Write one line about each of its four tests
- **Core task 3 (40 min):** write `authorize()` and `event_fields()` in `student_task.py`, then run the same check: **green**
- **Core task 4 (10 min):** explain what green proves and does not prove, here and in CI
- After that: your written section (40 points). The scanner pipeline is extra practice, 0 points

<!-- In-class core, ~2 min: leave it up when the lab starts. Images were built before class: docker compose up --no-build --pull never. Window A keeps running and shows the logs; type the curl commands in a second window. Students keep the red result before they edit, because they need red and green in the evidence. Public demo flags are observations, not personal proof. -->

---

<!-- _class: fit22 -->

## How to read a test

```python
def test_known_item(self):
    self.assertEqual(price("tea"), 40)
```

| Check | It passes when |
|---|---|
| `assertEqual(a, b)` | `a` and `b` are the same |
| `assertTrue(x)` | `x` is true |
| `assertFalse(x)` | `x` is false |
| `assertNotIn(a, b)` | `a` is not inside `b` |

- Read three parts: the **name** (`test_known_item`), the **call** (`price("tea")`), the **expected answer** (`40`)
- **FAIL** = the check said no. **ERROR** = the code stopped with an exception

> Which questions about `price()` does this test not ask?

<!-- FOUNDATION, reference for Core task 2, ~2 min. Students write one line per test, so they need a way to read one: name, call, expected answer. The four checks in the table are the ones in check_student.py. FAIL and ERROR are known from Week 14. The question at the end prepares Core task 4: juice, an empty name, a broken price list. -->

---

<!-- _class: fit22 -->

## Python you need for Core task 3

```python
def ask(lookup, item):             # lookup is a function: you can call it
    return lookup(item)
print(ask(prices.get, "tea"))      # 40

def greet(name=None):              # no name given: name is None
    print(name)
greet()                            # None

bill = {"item": "tea"}
bill["note"] = "no sugar"          # add one key
print(bill)                        # {'item': 'tea', 'note': 'no sugar'}

print("tea" in {"tea", "cake"})    # True
```

- `try`, `except` and `type(e).__name__`: see "What is an exception?"
- Use `return`, not `print`: the checker needs the value
- Replace the line `raise NotImplementedError(...)` with your code

<!-- FOUNDATION, reference for Core task 3, ~2 min. Four separate pieces, run on 2026-12-24, with prices from the exception page. They are not the solution: students decide how to put them together. The piece most students miss is the first one, a function that arrives as an argument. -->

---

<!-- _class: fit22 -->

## Result: what the checker says

We ran `python3 check_student.py` on seven versions of `student_task.py`:

| Version | Tests passed | Last line |
|---|---|---|
| 1 · nothing written yet | 0 of 4 | `FAILED (errors=4)` |
| 2 · only `authorize()` finished | 3 of 4 | `FAILED (errors=1)` |
| 3 · no `try` in `authorize()` | 3 of 4 | `FAILED (errors=1)` |
| 4 · `authorize()` says yes to everyone | 2 of 4 | `FAILED (failures=2)` |
| 5 · `authorize()` says no to everyone | 3 of 4 | `FAILED (failures=1)` |
| 6 · the log record has the error message in it | 3 of 4 | `FAILED (failures=1)` |
| 7 · both functions finished | 4 of 4 | `OK` |

- In versions 3, 4 and 5, `event_fields()` was finished
- The same last line can mean a different problem. Read the **test name** above it
- "No to everyone" also locks out the people who must get in

<!-- EVIDENCE, reference for Core task 3, ~2 min. Real runs on private copies, 2026-12-24. Use it when a student says "I have one error left": versions 2 and 3 end with the same line, but the work that is left is different. -->

---

<!-- _class: pic -->

## One decision, made twice

![Two panels. Build time, the CI gate: a Dockerfile with USER root (DS-0002, HIGH) fails the build, while a base image tagged latest (DS-0001, MEDIUM) passes, because the Trivy gate only fails on HIGH and CRITICAL. Run time, GET /admin with no token: insecure_service.py raises KeyError and its except branch returns 200 with the flag; secure_service.py gets None, denies with 403 and logs event=authz_failure without the token. If something else breaks, its except branch also denies and logs only the error type.](img/fail-closed-slide.svg)

<!-- Debrief slide: it shows the line that Core task 1 asks for, so show it after students have their own. Somebody has to decide the default, twice here: once in the severity filter of the gate, once in an except block. Keep the two apart. A threshold is a policy that somebody can defend, or not; an except branch that gives access is a bug (A10, CWE-636). In the secure service a missing token is not an error: .get() gives None and the code denies. Its except branch is for everything else, and it denies too. ~3 min. -->

---

## Try it — same request, two services

Pick a token. Both real services answer, and you see what each one logs.

```sim
fail-open
```

<!-- Debrief, after Core task 1. Interactive companion to the diagram above; every response and log line was captured from the real :8090/:8091 containers. Click "no token" (8090 leaks, 8091 logs a WARNING), then "user, not admin" (both deny: the bug lives only on the error path), then "real admin" (both unlock). ~3 min. -->

---

<!-- _class: pic -->

## Core task 1 at a glance

![Core task 1 at a glance. Build the lab image before class; Flask is already inside it. From the lab folder, docker compose up --no-build --pull never starts two containers from that image, both mounting the lab folder: insecure_service.py on localhost:8090 and secure_service.py on localhost:8091. Send both the same GET /admin with no token. :8090 answers 200 with the panel and the FLAG, because the USERS dictionary lookup raises KeyError and the except branch grants access; its log shows only a 200 access line. :8091 answers 403 forbidden and logs a WARNING on the security logger (event=authz_failure outcome=deny reason=unauthenticated). Then prove the fix keeps admins in: alice-token still unlocks :8091, and the local positive/negative controls check both. Submit the three responses, the log line and the line that fails open; a local run returns the public demo flag.](img/lab-at-a-glance-kosen.svg)

<!-- Debrief slide: it shows the answers of Core task 1, so show it after students have their own. For the start of the lab use the task list. ~2 min. -->

---

## 🔴🔵 Extension game — Break the Build

- **Blue:** set up the gate (Semgrep selected-rule findings, Trivy HIGH/CRITICAL, Gitleaks detected secrets), log security events and deny on lookup error
- **Red:** one planted defect per PR — an old dependency (Trivy SCA), a Dockerfile running as root (Trivy config), or a hard-coded token (Gitleaks)
- **Score:** Blue +1 per catch · Red +1 per defect that slips through (e.g. `chmod 777`, `FROM :latest` stay green) — then propose a rule that would catch it
- **Flag:** leak it from the fail-open `/admin` in `insecure_service.py` (local run = public demo flag; personal flag only if an instance is actually issued)

<!-- Optional, 0 points. The full scanner game remains extended project practice. In class, capture one local bounded checker red result and a corrected green result; keep the legitimate-admin positive control and safe-log evidence. Game points do not add to the worksheet rubric. -->

---

<!-- _class: pic -->

## Break the Build — what each change turns red

![The Break the Build game board, measured by running security-ci.yml's own gate commands on the real lab files. Columns: Semgrep gate, Trivy SCA gate, Trivy IaC gate, Gitleaks gate. Blue's baseline is red before Red does anything: unpinned @v4/@v3 action tags and host="0.0.0.0" trip Semgrep, and the docs' own curl examples with the toy alice-token header trip Gitleaks' curl-auth-header (a false positive). Red's attacks, one per PR on Blue's green baseline: urllib3==1.24.1 trips only Trivy SCA (7 HIGH, e.g. CVE-2019-11324). A Dockerfile running as root trips Trivy IaC (DS-0002 HIGH) and also Semgrep (missing-user or last-user-is-root). A ghp_ GitHub token trips Gitleaks (github-pat) and also Trivy SCA, whose secret scanner rates it CRITICAL. Decoys stay green: chmod 777 has no rule, and FROM python:latest is DS-0001 MEDIUM, which the gate filters out.](img/break-the-build-board.svg)

<!-- The rules of the game on one board. Top rows = Task 3 (Blue must clear these first or every Red PR is already red); dashed cells = cross-hits, one defect turning two jobs red. ~2 min. -->

---

## Try it — which job goes red?

Click **Blue's clean baseline**, then **Red: old urllib3**, and find the gate that fails.

```sim
red-team-pr
```

<!-- Click "untouched lab" first: Semgrep + Gitleaks are red before Red does anything. Then "Blue's clean baseline", then each Red preset. End on "two defects in one PR": the IaC gate shows skipped, which is why the worksheet says one defect per PR. ~3 min. -->

---

## Key takeaways

- Automate security gates — humans forget, pipelines don't
- You can't defend what you don't log
- Fail closed; disclose responsibly

<!-- Recap + course wrap of the technical units. Cold-call: "why must the gate FAIL the build, not just warn?" (warnings get ignored). ~2 min. -->

---

# Questions?
Next week: Capstone studio & CTF warm-up

<!-- Wrap: "Teaching is done — next is your capstone: ship something secure, then defend it in the final CTF. Bring your project to the studio." -->

---

## This week's hand-in

- **Class:** Tuesday 16 February 2027, 09:05–11:50 (150 minutes): quiz 10 + explanation/demo 15 + practical 100 + debrief 20 + evidence 5
- **Everyone (60 points):** the four core tasks on your own machine: fail-open vs fail-closed, the red checker run, your `authorize()` and `event_fields()` with a green run, and the limits
- **This week odd ID = AIR-Sec** (Audit-the-AI 20 + EiPE 10 + Prompt 10) · **even ID = Conventional** (Part 2 + Part 4, 40)
- **Code link:** commit `student_task.py` to branch `wk15` in your fork and push
- **Due:** Monday 22 February 2027, 23:59 · worksheet PDF to learn.zcr.ai/submit
- The demo `FLAG{...}` is the same for everyone; nothing goes to ctf.zcr.ai. The GitHub pipeline and Break the Build are optional
