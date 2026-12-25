---
marp: true
theme: default
paginate: true
header: "Software Security 2 · KOSEN 02005094 · Week 16"
style: |
  section.pic { padding: 58px 36px 12px; }
  section.pic h2 { font-size: 30px; margin: 0 0 4px; }
  section.pic img { height: 556px; width: auto; }
  section.wide { padding: 58px 36px 12px; }
  section.wide h2 { font-size: 30px; margin: 0 0 14px; }
  section.wide img { width: 1208px; height: auto; }
  section.fit22 { font-size: 22px; }
  section.fit22 td, section.fit22 th { padding: 5px 10px; }
---

# Week 16 · Formative capstone studio
## Tuesday 23 February 2027, 09:05–11:50 · teams 2–3

No separate worksheet marks. This supports the existing 15% project; it is not a thirteenth Lab.

---

## Today: 10 + 100 + 30 + 10 = 150 minutes

- 0–10: brief and select remaining risks
- 10–110: build, test and peer review
- 110–140: instructor project clarification
- 140–150: save evidence and next actions

The pages after "One finding, from start to finish" are help pages. While you build, open the page for the part that you work on.

Optional peer preview of at most 5 minutes inside the 100-minute block; teams do not each need a 15-minute presentation.

<!-- Path for the 10 minutes: Today 1, Your project in plain words 2, One finding from start to finish 3. That is 6 minutes. In the last 4 minutes all teams work at the same time: write what is still missing, pick one thing, and decide who does the first step. No round of reports from every team. Do not teach the help pages one by one: teams open them on learn.zcr.ai while they build, and you use the right page when you stop at a team. The help pages use a small cafe app, not NoteVault, so they do not show project answers. -->

---

<!-- _class: fit22 -->

## Start here: your project in plain words

| Part | In plain words | Points | Report |
|---|---|---|---|
| Threat model | a drawing of where the data goes, and what can go wrong there | 20 | §2, §3 |
| Findings | one card for each problem that you proved | 25 | §4 |
| Fix | the change in the code, and proof that it works | 25 | §5 |
| SBOM and signature | what is inside your release, who signed it, and your SLSA level | 15 | §6 |
| CI | security checks that GitHub runs by itself, one red run and one green run | 10 | §7 |
| Report and video | clear words, and a video of at most 5 minutes | 5 | §1, §8 |

> One report PDF per team: Sunday 28 February 2027, 23:59, on learn.zcr.ai/submit

<!-- FOUNDATION, brief, 2 min. The points are the project rubric, not marks for today. The section numbers are those of project/REPORT-TEMPLATE.md. Ask everybody at once: which row of your project is still empty? That row is today's work. SLSA level: Week 12, slide "Know what's in it, prove how it was built". -->

---

<!-- _class: pic -->

## One finding, from start to finish

![Five steps for one finding, with a cafe order page where a tea costs 40 baht. One, try it: send the order with price 1 and the server says pay 1 baht. Two, find the cause: the server believes the price that the browser sends. Three, fix the cause: the server uses its own price list. Four, test two times: price 1 must pay 40 and a normal order must still pay 40. Five, keep it fixed: put both tests into your automatic checks. Steps 1 and 2 go into report section 4, steps 3 and 4 into section 5, step 5 into section 7. A finding is finished when both tests give the right answer.](img/one-finding-five-steps.svg)

<!-- FOUNDATION, brief, 3 min. Walk the five boxes once with the cafe. Then one question for all: take your best finding, in which box are you? Most teams stop at box 1 or 3. The same order works for the video. -->

---

<!-- _class: pic -->

## Threat model: draw where the data goes

![Data-flow diagram of a cafe order app. The phone of the customer sends item, price and phone number to the order app and gets an order number. The order app sends the amount to a payment company and gets paid or not paid. The order app saves orders in a data store and reads them. A trust boundary, a dashed line, lies between the phone and the app, and another between the app and the payment company. Trust changes at a boundary, so check everything that crosses it.](img/cafe-data-flow.svg)

<!-- FOUNDATION, help page, about 2 min at a team. This is Week 1 again: box, program, stored data, arrow, trust boundary. How to use it: number the arrows, then stop at each arrow that crosses a dashed line and ask the six STRIDE questions. Arrow 1: can somebody change the price? Arrow 4: who says that this answer really comes from the payment company? The team draws its own app; do not draw it for them. -->

---

<!-- _class: fit22 -->

## Threat model: which risk comes first?

Score = likelihood × impact, each from 1 to 3. STRIDE = the six kinds of threat from Week 1.

| Risk | STRIDE | Likelihood | Impact | Score |
|---|---|---|---|---|
| A customer changes the price in the order | Tampering | 3 | 2 | **6** |
| Thousands of false orders stop the kitchen | Denial of service | 2 | 2 | **4** |
| Somebody plays the payment company and says "paid" | Spoofing | 1 | 3 | **3** |
| "I never ordered this", and there is no record | Repudiation | 2 | 1 | **2** |

- Likelihood: who can reach it, and how easy is it? 3 = anybody with a browser
- Impact: what is lost? 3 = the money or the data of many people
- Write one sentence for each number. The reader must see **why**

<!-- FOUNDATION, help page, about 2 min at a team. The report asks for the top 5 risks in section 3. Two people can give different numbers; that is normal. The reason counts more than the number. If a team has ten risks with score 9, ask: which one would you fix tonight if you had only one hour? -->

---

<!-- _class: fit22 -->

## Findings: one problem, one card

The same fields as in the report template, filled in for the cafe:

| Field | Value |
|---|---|
| CWE | CWE-472: the server trusts a web value and expects that nobody changes it |
| OWASP 2025 | A06 Insecure Design |
| Severity | Medium: the cafe loses money, one order at a time |
| Location | `shop.py`, line 10, `POST /order` |
| Reproduction | `curl localhost:8070/order -d item=tea -d price=1` |
| Impact | the server asks 1 baht for a tea that costs 40; anybody can do it |
| Evidence | the answer of the server: `{"item":"tea","pay":1}` |

> Test your card: give it to a teammate. Can they repeat it without asking you?

<!-- FOUNDATION, help page, about 2 min at a team. Real run of a small Flask page on 24 December 2026. The official name of CWE-472 is External Control of Assumed-Immutable Web Parameter, and OWASP lists it under A06:2025. Common gaps: severity without a reason, "see screenshot" in place of the steps, and a CWE that names the attack and not the cause. -->

---

<!-- _class: fit22 -->

## Fix: hide the problem or close the cause?

The cause: the server uses the price that the browser sent. Three ideas for a fix:

| Fix | The change |
|---|---|
| A | refuse the order when the price is `1` |
| B | refuse every order |
| C | ignore the price from the browser, use the price list on the server |

- The **symptom** is what you see: a tea for 1 baht
- The **root cause** is the line or the rule in your code that makes it possible
- Ask "why is this possible?" until the answer is something that you can change

> Which fix do you accept? Decide first, then open the next page.

<!-- FOUNDATION, help page, about 2 min at a team. Let the team choose A, B or C and say why before you show the result. Then ask the same question about their own fix: does it stop this one attack, or does it stop the cause? -->

---

<!-- _class: fit22 -->

## Fix: two tests for each idea

We sent three orders to each of four versions. A tea costs 40 baht.

| Version | Normal order, price 40 | Attack, price 1 | Attack, price 2 |
|---|---|---|---|
| Before the fix | pay 40 | **pay 1** | **pay 2** |
| Fix A | pay 40 | refused | **pay 2** |
| Fix B | **refused** | refused | refused |
| Fix C | pay 40 | pay 40 | pay 40 |

- Fix A passes the first attack test. A second attack shows the problem again
- Fix B refuses the normal order too: the cafe cannot sell anything
- Every fix needs an **attack test** and a **normal test**, before and after the change

> Put the four results in the report: attack and normal, before and after.

<!-- EVIDENCE, help page, about 2 min at a team. Real run on 24 December 2026, Flask 3.1.2; "refused" is status 400. Attack test = negative control, normal test = legitimate positive control in the checklist. Ask the team: what is the normal test for your own fix? -->

---

<!-- _class: fit22 -->

## SBOM: what do you scan?

An SBOM is a list of ingredients. The list depends on what you scan:

| You scan | The list has | The list does not have |
|---|---|---|
| your source folder | the packages in `requirements.txt` | packages that come with them |
| the finished image | the installed Python and Linux packages | your own code, files copied by hand |

Save the image as one file, then make the list from that file:

```bash
docker save cafe:lab -o cafe.tar
docker run --rm -v "$PWD:/src" aquasec/trivy:latest image \
  --input /src/cafe.tar --format cyclonedx --output /src/sbom.json
```

- Scan the same file that you sign: then the list and the signature belong together
- In the report: what you scanned, how many components, what is missing

<!-- FOUNDATION, help page, about 2 min at a team. Both commands ran on 24 December 2026 with Trivy 0.77.0. cafe:lab is an example; the team uses the name of its own image. The report asks for sbom.json and the number of components. -->

---

<!-- _class: fit22 -->

## SBOM: one small app, two lists

`requirements.txt` of the cafe page has one line: `Flask==3.1.2`

| We scanned | Libraries in the list | What they are |
|---|---|---|
| the source folder | 1 | Flask, from `requirements.txt` |
| the image, `cafe.tar` | 95 | 8 Python packages and 87 Linux packages |

- We wrote one line. Flask brought six more: Werkzeug, Jinja2, MarkupSafe, click, blinker, itsdangerous
- `shop.py`, our own code, is in neither list
- Trivy made a list here. It did not look for known bugs; that is another scan

> Tomorrow there is a bug in Jinja2. Which of the two lists helps you?

<!-- EVIDENCE, help page, about 2 min at a team. Real run on 24 December 2026, python:3.12-slim. 8 Python packages = Flask, the six others and pip, which was in the base image. Your team will get other numbers. The number is not a grade: 95 is not worse than 1, it only says that this list looked deeper. -->

---

<!-- _class: pic -->

## Signature: who has which key?

![Signing a release file. Your team has a private key and the file cafe.tar, and makes a small signature file, cafe.tar.sig. You give away the file, the signature and the public key. Somebody checks the three together with one command. Yes: the file and the signature belong to this public key. No: the file or the signature changed, or another key signed it. The private key never goes into git, the report or the video, because everybody who can open the repository can read it.](img/who-has-which-key.svg)

<!-- FOUNDATION, help page, about 2 min at a team. This is Week 12 again, now from the side of the team that signs. How a signature works inside belongs to the cryptography course. Three questions for a team: where is your private key right now, is it in .gitignore, and how does the reader know that this public key is yours? If a private key was already pushed, deleting the file is not enough, because it stays in the git history: make a new key and sign again. -->

---

<!-- _class: fit22 -->

## Signature: the check says yes or no

We signed `cafe.tar` with a test key and checked it three times:

| File | Public key | Answer | Exit code |
|---|---|---|---|
| `cafe.tar` | ours | `Verified OK` | 0 |
| `cafe.tar` with one more byte | ours | `Verification failure` | 1 |
| `cafe.tar` | from somebody else | `Verification failure` | 1 |

- One "OK" is not enough. Show also that the check can say **no**
- We used `openssl` here. Your project needs **Cosign**: the same idea, other commands (Week 12, `sign.sh`)
- In the report: the exact Cosign check command and its answer

<!-- EVIDENCE, help page, about 2 min at a team. Real run on 24 December 2026 with a throwaway key; the same three answers came from OpenSSL 4.1.0 on a Mac and 3.5.10 in the python:3.12-slim image. Cosign was not run for this slide. sign.sh signs with a browser login (keyless). A team that cannot use the login may sign with a Cosign key pair of its own and show the exact check command. -->

---

<!-- _class: fit22 -->

## CI: keep one red run and one green run

Your pipeline is a list of checks. For the report, collect the links and lines below:

| What | Where you find it |
|---|---|
| the red run | your repository, tab **Actions** |
| the finding that made it red, HIGH or CRITICAL | open the red job, read the log of the red step |
| the commit that fixed the problem | the page of that commit |
| the green run after the fix | tab **Actions** again |
| the gate setting | your YAML file: the `severity` and `exit-code` lines |

- Red must come from a finding. A step that crashed is not a finding
- Change the code to get green. Do not remove the check or make it weaker
- No pipeline yet? Start from `security-ci.yml` in the Week 15 lab folder

<!-- FOUNDATION, help page, about 2 min at a team. Copy security-ci.yml to .github/workflows/ in the team's own repository; README-pipeline.md in the same folder explains it. Run links in a private repository open only for members, so add a screenshot of both runs to the report. -->

---

## A convincing project chain

Threat model → authorized finding → root cause → student fix → attack test (negative control) and normal test (legitimate positive control).

SBOM scope; trusted signing identity and cryptographic verification; CI red/green evidence. A signature plus SBOM does not automatically establish a SLSA level.

<!-- Summary of the help pages, use it in the clarification block (110-140). For the SLSA paragraph in report section 6, send the team to the Week 12 slide "Know what's in it, prove how it was built". -->

---

<!-- _class: wide -->

## Map the whole course

![Course map. Each OWASP Top 10 2025 category with the week that taught it and an example CWE; API security, memory safety and prompt injection are below it. Orange marks A01, A03 and A05, the categories with the most lab hours.](img/owasp-map-slide.svg)

<!-- Reference. A team that has a problem but no CWE yet can look here first, then read the CWE page to check that it fits. -->

---

## Peer feedback

- Does the model cover actual boundaries and risks?
- Are findings precise, ethical and reproducible?
- Does the patch close the cause while preserving intended behavior?
- Does the CI gate fail safely, with useful secret-free logs?

> Useful: "I followed your steps for F-02. Step 3 gave me 404. Which user did you log in as?"
> Not useful: "Good job!"

Feedback stays formative. Optional scrimmage work uses remaining time only.

---

<!-- _class: fit22 -->

## Project deadline: Sunday 28 February 2027

Submit the project report + code + a recorded video of **at most 5 minutes** by 23:59 on learn.zcr.ai/submit (one report PDF per team, with the link to your final commit and the video link inside).

Each member also fills in the private teammate form by 23:59 on the same day. The form link is in the Classroom Project post.

For the video you can use the five parts of the peer preview: context · finding · fix and two tests · delivery · limits (Part 3 B of the checklist has times). Anyone with the link must be able to open it: test it in a private browser window.

Project questions: Weeks 16 and 20. Week 19 is the separate 150-minute team practical (four stations, 100 points); no project questions take exam time.

The project mark (after peer adjustment) is out of 100 and counts 15% of the course.

[Current checklist](../labs/week16-capstone/worksheet.md)
