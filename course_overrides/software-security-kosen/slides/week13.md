---
marp: true
theme: default
paginate: true
header: "Software Security 2 · 02005094 · Week 13"
style: |
  section.pic { padding: 58px 36px 12px; }
  section.pic h2 { font-size: 30px; margin: 0 0 4px; }
  section.pic img { height: 565px; width: auto; }
  section.fit22 { font-size: 22px; }
  section.fit22 td, section.fit22 th { padding: 5px 10px; }
---

<!-- Current KOSEN class: 150 minutes = quiz/review10 + brief15 + shared practical100 + debrief20 + capture5. Full deck is pre-class/reference; select only the short live explanation. Both versions: common60 plus Conventional40 OR AIR20/10/10. Viva verifies existing work, no extra score or automatic-zero gate. -->


# Week 13
## Cloud & Container Security
Software Security 2 · Tuesday 2 February 2027, 09:05–11:50

<!-- Hook: most cloud breaches aren't clever zero-days — they're a public S3 bucket or a `*:*` IAM policy. Today we hunt and fix those misconfigs. ~2 min. -->

---

## Today

- Shared-responsibility model
- IAM (who can do what) & least privilege
- Secrets management
- Container/image hardening
- 🎮 Game: **Misconfig Hunt**

<!-- Roadmap, 1 min. Theme: the cloud is secure; your CONFIGURATION usually isn't. Lab = find + fix misconfigurations, each one a flag. -->

---

## Recap & framing

- Supply chain → what you build with
- Today → where you run it
- **OWASP A02:2025 Security Misconfiguration** (now #2)

![One app, three layers. You are here: W13. W13, where it runs: a secret baked into an image layer and an IAM policy with Action * on Resource *; fix with a hardened image and least privilege. W14, what it says: the app gets a chatbot; typed text overrides its rules (prompt injection) and its reply goes into the page unescaped (XSS); fix with guardrails, secret redaction and output escaping. W15, how it ships: Semgrep, Trivy and Gitleaks check every push, a red gate fails the PR, and the app denies on error.](img/story-spine.svg)

<!-- 1-min bridge. Misconfiguration jumped to A02 in 2025 — it's not a footnote, it's the second most critical web risk. Then the story spine: one app, three layers — today we package it and give it cloud permissions (W13), next we add an AI chatbot to it (W14), last we put a pipeline in front of all of it (W15). Same root mistake all day: trusting input and defaults nobody checked. ~2 min. -->

---

<!-- _class: fit22 -->

## Start here: how does an app run in the cloud?

You already used `docker run` in earlier labs. This week you look inside what it runs.

| Word | In plain words | Example |
|---|---|---|
| **Cloud** | computers you rent from a provider and use over the network | AWS |
| **Dockerfile** | a recipe: the steps that prepare your app | `Dockerfile.insecure` |
| **Image** | the packed result: your app, Python and the libraries | `week13-insecure:lab` |
| **Tag** | a name for a version of an image; it can move to another image later | `:lab`, `:latest` |
| **Digest** | the fingerprint of one exact image, like the hash in Week 12 | `@sha256:…` |
| **Container** | one running copy of an image | `docker run` starts one |
| **Registry** | the shop where images are shared | Docker Hub |

> A recipe is not a meal. Dockerfile → **build** → image → **run** → container.

<!-- FOUNDATION, in-class core, ~1 min. Ask: what is the difference between an image and a container? One image can start many containers; stopping a container does not change the image. -->

---

<!-- _class: pic -->

## From a Dockerfile to a running container

![A Dockerfile with four lines, FROM, WORKDIR, COPY and CMD, is built into an image. Each line is saved in the image as files or as a setting. The image is run twice and gives two containers. docker push sends the image to a registry, and docker pull brings the whole image to another computer. What you put in the image travels with it: everybody who has the image has its files and its settings.](img/dockerfile-to-container.svg)

<!-- FOUNDATION, in-class core, ~2 min. No attacker here. Real build of a four-line hello app, run on 2026-12-23; the two names are the container IDs, so students see two separate copies. The picture keeps the order of the file; docker history prints the newest line first. A setting is 0B in docker history (WORKDIR also makes the folder, so it is not 0B). -->

---

<!-- _class: fit22 -->

## How to read a Dockerfile

| Line | What it does |
|---|---|
| `FROM image` | start from an image that somebody else made |
| `WORKDIR /app` | work in this folder from now on |
| `COPY a b` | copy files from your computer into the image; `.` means "this folder" |
| `RUN command` | run a command **once, during the build**, and keep the result |
| `ENV NAME=value` | save a setting that every program in the container can read |
| `EXPOSE 5000` | a note: the app listens on this port |
| `USER name` | choose the user for the next steps and for the app |
| `CMD [...]` | the command that starts the app when the container starts |

> Ask on every line: what comes **in**? Who can **read** it later? Who **runs** it?

<!-- FOUNDATION, in-class core, ~1.5 min. Do not mark the defects of Dockerfile.insecure here: students find them in Core task 1. RUN happens at build time, CMD at start time; many students mix them up. -->

---

<!-- _class: fit22 -->

## Users and permissions inside a container

A container has Linux users. Linux knows them by number (**uid**):

- `uid 0` = **root**: can change almost every file in the container
- another number = a normal user: only what the file permissions allow
- If the image does not choose a user, the app runs as root

Permissions are three numbers: owner, group, everybody else. Add **4** = read, **2** = write, **1** = run.

| Mode | Owner | Group | Everybody else |
|---|---|---|---|
| `644` | read, write | read | read |
| `755` | read, write, run | read, run | read, run |
| `777` | read, write, run | read, write, run | read, write, run |

<!-- FOUNDATION, in-class core, ~1.5 min. Ask: who can change a file with mode 755? For a folder, "run" means "enter". Root in the container is not the same as full control of the computer outside, because the container is isolated; but if that isolation fails, the damage is larger. -->

---

## Shared responsibility

- The provider secures the cloud itself; you secure what you put in it
- Misconfig — not provider bugs — causes most breaches
- Defaults are rarely safe

<!-- The mental model students most misunderstand: AWS secures the hardware/hypervisor; YOU secure your buckets, IAM, security groups. Almost every headline cloud breach is the customer's config, not the provider. ~4 min. -->

---

## Whose job is it?

![Shared responsibility for this lab's S3-backed app as two panels split by a line. AWS secures OF the cloud: data centres and hardware, the hypervisor and host OS, the S3 and IAM services themselves, the global network. You secure what you put IN it: the IAM policy (iam-policy-insecure.json, 3 flags), the container image (Dockerfile.insecure, 6 flags including the ENV secret), bucket access and encryption, and network rules such as 0.0.0.0/0 on a database port. Conclusion: all 9 Misconfig Hunt flags sit in your half; none is a provider bug.](img/shared-responsibility.svg)

<!-- Point at the line, then at the two pills: every file the students touch today is on the right. Ask "which of the 9 flags could AWS have fixed for you?" — none. ~2 min. -->

---

<!-- _class: fit22 -->

## Words you need for cloud storage

| Word | In plain words | Example |
|---|---|---|
| **S3 bucket** | a big box for files, with its own name | `photo-bucket` |
| **Object** | one file in the box | `public/cat.jpg` |
| **Prefix** | the start of the object's name; it looks like a folder | `public/` |
| **ARN** | the full address of one thing in AWS | `arn:aws:s3:::photo-bucket` |
| **IAM policy** | a JSON file with rules: who may do what | `iam-policy-insecure.json` |
| **Access key** | the username and password of a program | kept secret |

- The box: `arn:aws:s3:::photo-bucket`
- One file: `arn:aws:s3:::photo-bucket/public/cat.jpg`
- `*` means "anything": `arn:aws:s3:::photo-bucket/public/*` = every file whose name starts with `public/`

<!-- FOUNDATION, in-class core, ~1.5 min. photo-bucket is a made-up name; the lab uses another one. S3 has no real folders: "public/" is only the first part of the name. The three colons are there because an S3 address leaves the region and the account number empty. -->

---

<!-- _class: pic -->

## How AWS answers one request

![One request has a who, an action and a resource: the photo app asks for s3:GetObject on photo-bucket/public/cat.jpg. AWS reads each Allow statement and checks three things: is this action in the statement, is this address in the statement, and is the condition true or is there none. Three times yes means allowed. One no means try the next statement; if none is left, the request is denied. Another request, sqs:SendMessage, matches no statement, so it is denied by default.](img/iam-one-request.svg)

<!-- FOUNDATION, in-class core, ~2 min. Land on the grey bar: all three in the SAME statement, and no match means no. The policy is attached to the app, so "who" is already answered before the three checks. Simplified on purpose: real AWS also has explicit Deny, which always wins, and other policy types (permissions boundaries, organization policies). The order of statements does not matter for the result. The lab checker knows only this simple version. -->

---

<!-- _class: fit22 -->

## Which address goes with which action?

```json
{ "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::photo-bucket/public/*" }
```

Read it aloud: "Allow reading every file whose name starts with `public/` in `photo-bucket`."

| Action | It asks about | So the address is |
|---|---|---|
| `s3:GetObject` = open one file | one **file** | the bucket, then `/` and the file name |
| `s3:ListBucket` = see the file names | the **box** | only the bucket |

- The address for `ListBucket` has no file name in it, so it cannot say "only `public/`"
- That is the job of the **Condition**: "only when the requested `s3:prefix` starts with …"

<!-- FOUNDATION, reference, ~1.5 min: show it when Core task 3 starts. The most common mistake is one statement for both actions: with the file address, ListBucket never matches. Students compare the shape with iam-policy-leastpriv.json themselves. -->

---

## IAM & least privilege

```json
{ "Effect":"Allow", "Action":"*", "Resource":"*" }   // 🚩
```

- Read a statement as: **Effect** (allow or deny) · **Action** (what) · **Resource** (on which thing) · **Condition** (only when …)
- `Resource:"*"` → **CWE-732**, `Action:"*"` → **CWE-269**: graded as **two** findings on the same policy
- Fix: use two statements for one bucket. Allow `s3:GetObject` on `app/*`. Allow `s3:ListBucket` only when the `s3:prefix` `Condition` matches `app/*`

```sim
iam-scope
```

<!-- The worked example — this `*:*` policy is the Misconfig Hunt round 1 and the quiz. If a credential with this leaks, the attacker owns everything. This is 100% manual review — Trivy's config scanner does not parse standalone IAM JSON at all, say so explicitly so students don't wait for a scanner to flag it. The sim scores Action and Resource independently, live, so "two findings, not one" is something they watch instead of a claim on a slide. Least privilege = smallest possible blast radius. ~6 min. -->

---

## If the key leaks — blast radius

![The same AWS account drawn twice at the same scale. Left, iam-policy-insecure.json (Action star, Resource star, no Condition): the whole account is allowed, with example actions a leaked key can now run — s3 star on any bucket, iam:CreateAccessKey to mint new keys that survive rotation, ec2:RunInstances on your bill, kms:Decrypt, cloudtrail:StopLogging to turn off the audit trail — equals full admin; Action star is CWE-269, Resource star is CWE-732. Right, iam-policy-leastpriv.json: everything is implicitly denied except a small app/* square inside lab-app-bucket, readable via s3:GetObject on app/* objects, plus s3:ListBucket only under the Condition s3:prefix = app/*. Trivy parses neither file; Task 2 is manual review.](img/iam-blast-radius.svg)

<!-- The answer to the cold-call "what does *:* cost you if the key leaks?", drawn. Land on iam:CreateAccessKey: rotating the leaked key doesn't evict an attacker who already minted their own. Right side = iam-policy-leastpriv.json, line for line. ~2 min. -->

---

## Secrets management

- Secrets in env vars / Dockerfile / git = leaked
- The lab's `ENV API_TOKEN` maps to **CWE-526** (environment exposure), **CWE-798** (hard-coded credential) and possible **CWE-200** disclosure.
- Use a secrets manager / vault; rotate
- Scan history (Gitleaks) — recall Week 2

<!-- Connect to W2 (Gitleaks) and W12. A secret baked into an image layer is in every copy of that image forever — `docker history` reveals it. Fix = inject at runtime from a vault + rotate. ~4 min. -->

---

## Where the ENV secret ends up

![From a real build of week13-insecure:lab, the image history as a stack with the newest layer on top: CMD, EXPOSE, RUN chmod -R 777, RUN pip install, COPY dot dot, WORKDIR, then ENV AWS_SECRET_ACCESS_KEY and ENV API_TOKEN, both 0 bytes because the value lives in the image config, then the python:latest base layers. Arrows to three readouts: plain docker history still prints sk_live_supersecret_DO_NOT_DO_ (30 of 34 characters); docker history --no-trunc prints the whole token (the Core task 2 command); docker inspect .Config.Env prints both keys in full. A fourth arrow: COPY dot dot copied Dockerfile.insecure itself into /app, so the secret is in a file too. Fix: never put the secret in the Dockerfile, inject it at run time, and rotate the key because every pushed image keeps the old value.](img/image-layer-leak.svg)

<!-- Two misconceptions to kill: "truncated history hides it" (it prints 30 of 34 characters) and "delete it in a later layer" (0B — it's config, not a file). Then the bonus leak: COPY . . shipped the Dockerfile itself. ~3 min. -->

---

## Try it — which layer gives it away?

Real `docker history` / `docker inspect` output from both lab images. Start with `docker history --no-trunc` and compare the ENV rows.

```sim
image-layers
```

<!-- Drive it: insecure + "docker history" (still leaks) → "--no-trunc" (Core task 2) → "ls -la /app" (Dockerfile.insecure is in the image). Then flip to hardened: no secret row, no build stage, and no ls at all — distroless. Output was captured from real builds, nothing runs live. ~3 min. -->

---

## Storage & network exposure

- Public buckets, open ports, default creds
- `0.0.0.0/0` in a network rule = **any** IPv4 address
- Encrypt at rest + in transit
- Private by default; explicit allow

<!-- `0.0.0.0/0` permits any IPv4 source in that security-group rule; routing, other firewalls and service binding still affect actual reachability. Default creds add another risk. Principle: deny by default, open deliberately (echoes W6 access control). ~4 min. -->

---

<!-- _class: fit22 -->

## How a configuration scanner works

**Trivy** can read a Dockerfile as text and compare it with a list of rules. It does not start your app.

| Part of a finding | In plain words | Example |
|---|---|---|
| **Rule number** | which rule failed | `DS-0002` |
| **Severity** | how serious it can be | `HIGH` |
| **Message** | what the rule wants | "at least 1 USER command" |
| **Place** | the file, and often the line | `Dockerfile.insecure` |

- A scanner is like a smoke alarm: useful, but it only knows smoke
- First check that the report lists **your file**. Then read the number of findings

<!-- FOUNDATION, reference, ~1 min: show it when Core task 1 starts. The Week 12 scan looked for known bugs in packages; this one checks settings. -->

---

<!-- _class: fit22 -->

## Result: the offline scan

Real output from the Core task 1 command (shortened, Trivy 0.77.0):

```text
ERROR [misconfig] Falling back to embedded checks
Report Summary
  Dockerfile.hardened   dockerfile   0
  Dockerfile.insecure   dockerfile   4

Dockerfile.insecure (dockerfile)
Tests: 25 (SUCCESSES: 21, FAILURES: 4)
Failures: 4 (MEDIUM: 1, HIGH: 1, CRITICAL: 2)

DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile
                with non-root user as argument
```

- The `ERROR` line is **normal** here: our command says `--skip-check-update` (do not download new rules), so Trivy uses the rules inside its image
- The scan worked if you see both files in the summary

<!-- EVIDENCE, ~1 min, no live demo. Run on 2026-12-23 with --network none. The worksheet calls the first line a warning; Trivy prints it as ERROR and then continues. Your line order can differ. Students find the other three findings in their own output. -->

---

## Container image hardening

```bash
# Required offline core: pre-pull aquasec/trivy:latest before class
docker run --rm --network none --pull never -v "$PWD:/src:ro" aquasec/trivy:latest \
  config --skip-check-update --severity MEDIUM,HIGH,CRITICAL /src
# Image CVE scanning is an online/database-prepared extension
```

- **Two stages:** build in `python:3.11-slim`, run in **distroless** (no shell, no package manager) as user `65532`, not root
- **Pin by digest** (`@sha256:...`): a tag can be moved later, a digest cannot
- A digest pins bytes, **not** safety or provenance. `:latest` is mutable; it is **not automatically CWE-1104** unless the selected component is unmaintained.
- **Trivy finds only 3 of the 6 defects.** `COPY . .`, `chmod -R 777` and unpinned `pip install`: **read the file**

<!-- Hands-on — run the offline config scan against the lab folder after the image was pulled before class. Check that the report actually lists the Dockerfiles and findings; a missing report is not zero findings. Image CVE scanning needs a prepared database and is extension work. IAM JSON remains manual review. ~5 min. -->

---

## Does Trivy see it?

Start with **fix only what Trivy flags**: Trivy says 0, but 3 defects are still in the file. Then fix the rest one at a time.

```sim
trivy-blindspot
```

<!-- Press "fix only what Trivy flags": Failures 0, three defects still in the file — a clean scan is not a clean image. Then "a tag, not a digest": DS-0001 passes python:3.11-slim, but harden.md row 1 wants @sha256. Rules checked against real Trivy 0.76.1 on all 96 combinations: 4 → 0 matches scan.sh. ~4 min. -->

---

## Kubernetes basics (awareness)

- Pod security (a pod = one or more containers run together), network policies, RBAC (role-based access control)
- Don't run privileged; limit service-account tokens

<!-- Awareness only (K8s is its own course). Key takeaways: a privileged pod ≈ host root; mounted service-account tokens are a lateral-movement prize. Keep it brief. ~3 min. -->

---

<!-- _class: pic -->

## Same app, shipped twice (1)

![Insecure and hardened image side by side, three rows that Trivy flags. Base image tag: python:latest, a tag that can move, against a pinned digest. Baked-in secret: an ENV secret that docker history prints, against no secret in any layer. Runtime user: no USER line, so it runs as root, against user 65532.](img/container-hardening-1.svg)

<!-- These three rows have a Trivy rule. Cite the actual scanner output for the rule numbers. ~2 min. -->

---

<!-- _class: pic -->

## Same app, shipped twice (2)

![Insecure and hardened image side by side, the rows without a Trivy rule. Build context: COPY dot dot against copying only app.py. Folder permissions: chmod 777 against default permissions. Dependency install: unpinned pip install against a separate build stage. Trivy flags three rows; the other four, these three and the IAM policy, you find by reading.](img/container-hardening-2.svg)

<!-- No Trivy rule for any of these: COPY, chmod, unpinned install and the IAM JSON need a person who reads the file. Scanner coverage is an observation for this prepared lab image and checks, not a universal rule count. ~3 min. -->

---

<!-- _class: fit22 -->

## Result: the same action in two containers

| We tried this | `week13-insecure:lab` | `week13-hardened:lab` |
|---|---|---|
| Does the app answer? | `{"status":"healthy"}` | `{"status":"healthy"}` |
| Which user is it? | `uid 0` (root) | `uid 65532` |
| Write to `/app/app.py` | `app.py changed` | `Permission denied` |
| Start a shell (`sh`) | the shell starts | `"sh": executable file not found` |
| Size of the image | 1.66 GB | 137 MB |

- The app does the **same job** in both
- In the hardened one, an attacker who gets in can do much less

<!-- EVIDENCE, ~1.5 min, no live demo. Both images built and tested on 2026-12-23 (Docker 29.9.3, arm64 Mac; the size on another computer can differ). The hardened image still has Python, so "less" is not "nothing". -->

---

<!-- _class: fit22 -->

## Python you need for the policy

A policy is JSON. In Python you build it with a **dict** and a **list**. Example with a menu, not a policy:

```python
def build_menu(shop, drink):
    return {
        "Shop": shop,
        "Items": [
            {"Name": f"{shop}-{drink}", "Sizes": ["S", "L"]},
        ],
    }
```

`build_menu("cafe", "tea")` gives:

```text
{'Shop': 'cafe', 'Items': [{'Name': 'cafe-tea', 'Sizes': ['S', 'L']}]}
```

- `{ }` = names with values · `[ ]` = a list · `f"{shop}-{drink}"` puts variables into text
- Use `return`, not `print`: the checker needs the value
- Delete the line `raise NotImplementedError(...)`. It means "not written yet"

<!-- FOUNDATION, reference, ~1 min: show it when Core task 3 starts. Real output, Python 3. Common mistakes: a missing f before the quotes, a missing comma between two statements, and writing the bucket name by hand instead of using the argument. -->

---

<!-- _class: fit22 -->

## Result: what the checker says

| Policy that `build_policy()` returns | Last line of the checker |
|---|---|
| nothing written yet | `FAILED (errors=3)` |
| `"Action": "*"` on `"Resource": "*"` | `FAILED (failures=2)` |
| a finished least-privilege policy | `OK` |

- **error** = the code stopped before it gave an answer
- **failure** = the code ran, but the answer is wrong
- The `*` policy does let the app read its files. The two failures are for what it **also** allows

> Test what must work **and** what must be refused.

<!-- EVIDENCE, ~1 min, no live demo. Three real runs of check_student.py on 2026-12-23. Do not show the finished policy. Students name and explain the allow and deny results themselves in Core task 4. -->

---

## 🔍 Game — Misconfig Hunt

**9 flags** — each misconfiguration **found + explained** = a flag:

1. **Container (6):** `:latest` tag, root user, secret-in-ENV, `COPY . .`, `chmod -R 777`, unpinned `pip install`
2. **IAM (3):** `Resource:"*"` (CWE-732), `Action:"*"` (CWE-269), missing `Condition` scoping

<!-- Explain before lab: 9 flags total, two categories only — no separate bucket/storage flag, no IaC/localstack target exists in this lab. Find AND explain (why it's a finding, which fix applies) = the flag. Q6 of the quiz asks for one misconfig they explained + the principle it violated. ~3 min. -->

---

## Deliverable

> 📋 **Worksheet 13** — `labs/week13-cloud-container/worksheet.md` · follow the 100-minute core run sheet.

- Selected Dockerfile scanner findings plus manual configuration/IAM review
- Your `student_task.py` least-privilege policy diff and `python3 check_student.py` allow/deny controls
- Explain the bounded local evaluator's limits; do not claim deployed AWS permissions were tested
- **Assigned written version only:** Conventional Part 2/4 (20/20) or AIR Audit/EiPE/Prompt (20/10/10), after the shared practical 60.

---

## Key takeaways

- Misconfiguration > zero-days as a breach cause
- Least privilege, private-by-default, no secrets in code
- Scan infrastructure-as-code (IaC) files and images in CI

<!-- Recap. Cold-call: "what does a `*:*` IAM policy cost you if the key leaks?" (everything — full blast radius). "Scan in CI" sets up W15. ~2 min. -->

---

# Questions?
Next week: AI / LLM application security

<!-- Cliffhanger: "Next week — the newest attack surface: make an AI assistant ignore its rules and leak secrets, with nothing but text." -->


---

## This week's hand-in

- **Class:** Tuesday 2 February 2027, 09:05–11:50 (150 minutes): quiz 10 + explanation/demo 15 + practical 100 + debrief 20 + evidence 5
- **Everyone (60 points):** the four core tasks: offline Trivy scan, manual container/IAM review, your `build_policy()` with the checker before (`FAILED`) and after (`OK`), and the allow/deny explanation
- **This week odd ID = AIR-Sec** (Audit-the-AI 20 + EiPE 10 + Prompt 10) · **even ID = Conventional** (Part 2 + Part 4, 40)
- **Code link:** commit `student_task.py` to branch `wk13` in your fork
- **Due:** Monday 8 February 2027, 23:59 · worksheet PDF to learn.zcr.ai/submit
- No CTF flag this week; image CVE scans and the full hardened rebuild are optional
