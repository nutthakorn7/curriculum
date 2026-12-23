---
marp: true
theme: default
paginate: true
header: "Software Security 2 · 02005094 · Week 10"
style: |
  section.pic { padding: 58px 36px 12px; }
  section.pic h2 { font-size: 30px; margin: 0 0 4px; }
  section.pic img { height: 565px; width: auto; }
  section.fit22 { font-size: 22px; }
  section.fit22 td, section.fit22 th { padding: 5px 10px; }
  section.fit20 { font-size: 20px; }
  section.fit20 td, section.fit20 th { padding: 2px 10px; }
  section.fit20 code { font-size: 0.85em; }
---

<!-- Current KOSEN class: 150 minutes = quiz/review10 + brief15 + shared practical100 + debrief20 + capture5. Full deck is pre-class/reference; select only the short live explanation. Both versions: common60 plus Conventional40 OR AIR20/10/10. Viva verifies existing work, no extra score or automatic-zero gate. -->


# Week 10
## API Security
Software Security 2 · Tuesday 12 January 2027, 09:05–11:50

<!-- Welcome back after midterm. Hook: change one number in an API URL and read a stranger's car location — that's the #1 API bug, and it's everywhere. Today: the OWASP API Top 10, hands-on. ~2 min. -->

---

## Today

- How an API differs from a web page
- OWASP **API Security Top 10**
- BOLA & mass assignment
- Rate limiting & resource consumption
- 🥷 Local API raid: BOLA, mass assignment, throttling and a student-authored fix

<!-- Roadmap, 1 min. The required lab uses the supplied local vulnerable and fixed APIs plus a student-authored control. crAPI is optional extension practice. -->

---

## Recap — Web half

- Injection, XSS, auth/IDOR
- APIs concentrate all of these — and add their own

<!-- 1-min bridge from the web unit. The midterm tested W1-6; APIs reuse all of it. Ask: "what was IDOR?" — because BOLA (the #1 API risk) is literally IDOR at API scale. -->

---

## The web half, at API scale

![The web-half bugs reappearing at API scale: Injection/SQLi (W4), XSS (W5) and Auth/IDOR (W6) all return; IDOR becomes BOLA (API1); and APIs add their own — mass assignment (API3) and no rate limit (API4). The point: there is no browser to hide behind, so the API endpoint is the whole attack surface, every field attacker-chosen.](img/web-to-api-bridge.svg)

<!-- The visual bridge for the recap — walk left (the bugs they already know) to right (the same bugs at the endpoint + the three API-native ones). Browser controls do not authorize API object access; the server must check it on every request. ~1 min. -->

---

## Why APIs are different

- Machine-to-machine clients can call the endpoint without browser controls
- Object IDs everywhere → ripe for IDOR/BOLA
- Clients can send any field → mass assignment
- Maps to the **OWASP API Security Top 10:2023** edition used in this course

![A browser may enforce same-origin, SameSite cookies and CSP for browser interactions, while curl, scripts and modified apps can send requests directly to the API. Neither path establishes object authorization. An API must validate identity and authorize each requested object and bindable field on the server; object IDs need not be sequential for BOLA to occur.](img/browser-vs-api.svg)

<!-- Key framing. Browser protections address browser threats; they are not API authorization. Assume clients can choose request paths, IDs and fields. ~5 min. -->

---

<!-- _class: pic -->

## One API request has four parts

![An API request has four parts. Method: GET reads and POST creates; sent too many times with no limit is API4. Path: /api/users/2/orders names the object; changing the id is API1 BOLA. Header: X-User-Id 1 is a lab stand-in that anyone can type, not a login. Body: JSON data, where an extra is_admin field is API3 mass assignment. The client writes all four parts, so the server must check every request.](img/api-request-parts.svg)

<!-- FOUNDATION, in-class core, ~3 min. New for the KOSEN class: students have clicked web pages for six weeks, but have not looked at a raw API request. Read left to right, one row at a time. The right column is the whole week in one picture: path -> BOLA, body -> mass assignment, repeated method -> no rate limit. The header row is the honest warning: X-User-Id is only a lab stand-in for a login. -->

---

<!-- _class: fit22 -->

## Read a `curl` command

```bash
curl -i -H "X-User-Id: 1" http://localhost:8081/api/users/3/orders
```

| Piece | Means | Part of the request |
|---|---|---|
| `-i` | show the status line and headers too | (only changes what you see) |
| `-H "X-User-Id: 1"` | add this header: "I am user 1, alice" | header |
| `:8080` or `:8081` | 8080 = vulnerable API, 8081 = fixed API | which server |
| `/api/users/3/orders` | the orders of user **3**, carol | path |
| `-X POST` | use POST instead of GET | method |
| `-d '{"username":"x"}'` | send this JSON | body |

> Read it aloud: "I am **alice**, and I ask for **carol's** orders." Should the server say yes?

<!-- FOUNDATION, reference, ~2 min if used in class. Every curl command in worksheet Tasks 0-3 uses only these pieces. Ask students to read one command aloud before they run it. No -X and no -d means GET. The answer to the last question is no: 403 on port 8081. Port 8080 returns the orders, because it never checks. -->

---

<!-- _class: fit22 -->

## Read the status code

| Code | The server says | Where you see it today |
|---|---|---|
| `200` | here is the data | your own orders · **also the leak on 8080** |
| `201` | created | a new user |
| `401` | I do not know who you are | no `X-User-Id` on 8081 · a wrong password |
| `403` | I know you, but this is not yours | alice asks for carol's orders on 8081 |
| `429` | too many requests, wait | the 6th login attempt on 8081 |

- **401 or 403?** 401 = *who are you?* · 403 = *not allowed*
- `200` is **not** proof that everything is fine: a successful attack also returns `200`

<!-- FOUNDATION, reference, ~2 min. Builds on W6 authn vs authz: 401 is the authn failure, 403 the authz failure. The last bullet is the one to say aloud: the BOLA leak on port 8080 is a clean 200, so nothing looks wrong in a log that only counts errors. -->

---

## BOLA (API1) — the #1 API risk

```text
GET /api/users/2/orders   → bob's orders — while authenticated as alice
```

- Broken Object Level Authorization = IDOR, at API scale
- The vulnerable endpoint does not check ownership **at all**: it returns the orders for whatever `<id>` you ask for
- The `X-User-Id` header is this lab's stand-in for "who is calling", but this route never even reads it

![BOLA shown as insecure versus secure. On the insecure API (:8080), alice (authenticated) sends GET /api/users/2/orders — asking for id 2, not hers — and because the code never reads who is calling, there is no check to spoof and none runs, so the server returns bob's orders with 200 OK. On the secure API (:8081) one ownership check produces a three-rung ladder: no identity header → 401 Unauthorized; alice (X-User-Id 1) requesting carol's id 3 → 403 Forbidden (she's known, but the object isn't hers); alice requesting her own id 1 → 200 OK. The whole fix is one question asked every request — does the caller own this object? — not escaping or a WAF rule, since the JSON was always well formed.](img/bola-ladder.svg)

<!-- The worked example — this is today's local target (vulnerable_api.py), not crAPI's vehicle-location challenge (which uses GUID ids you can't just increment — don't reuse that worked example against this lab or the ids won't line up). Same root cause as W6 IDOR. Verify before teaching: `get_orders()` in vulnerable_api.py never calls current_user() — grep it live if you doubt this. Toggling X-User-Id (garbage value, wrong id, omitted) makes zero difference; only the URL's own id matters. Don't say "server trusts a client-set header" — that implies a check exists and is merely spoofable. It's simpler and worse than that: no check runs. The fix (solution_api.py) is what actually introduces the X-User-Id comparison — that's where "auth" first exists in this exercise, fake as it is. ~6 min. -->

---

## BOLA — change the id, watch it leak

Pick a login, request another user's `id`, flip the server. The ladder is live.

```sim
bola-view
```

<!-- The interactive companion to the BOLA ladder diagram. Re-implements both get_orders() paths from this week's real code — nothing is sent anywhere. Let them drive it: on :8080 any id returns, even with no login; switch to :8081 and the same request becomes 401 (no identity) / 403 (not owner) / 200 (own). The one move that matters: on the vulnerable server, changing only the URL id changes the data, which is the whole bug. Ties to Task 1 (the 401→403→200 ladder they'll reproduce against the container). ~3 min. -->

---

<!-- _class: fit22 -->

## Result — change one id (8080)

**Vulnerable API.** No login, no header. Only the id is different:

```text
$ curl http://localhost:8080/api/users/1/orders
[{"item":"Keyboard","order_id":"A-1","total":30}]        <- alice's orders
$ curl http://localhost:8080/api/users/2/orders
[{"item":"Mouse","order_id":"B-1","total":15}]           <- bob's orders
```

- The path is the only difference between the two requests
- Both answers are `200`, so nothing looks wrong in the log

<!-- EVIDENCE, in-class core, ~1.5 min. Replaces a live demo: real responses from this week's vulnerable_api.py, run locally on 2026-12-23 (Flask 3.1.3). The arrows on the right are annotations, not output. Ask: what did the attacker need to know? Only that ids are numbers. Students do this in Task 1 with carol's orders. -->

---

<!-- _class: fit22 -->

## Result — the fixed server asks (8081)

The server now asks two questions: **who are you?** and **is this yours?**

| Request on 8081 | Status | Body |
|---|---|---|
| no header, user 3's orders | `401` | `{"error":"authentication required"}` |
| `X-User-Id: 1`, user 3's orders | `403` | `{"error":"forbidden"}` |
| `X-User-Id: 1`, user 1's orders | `200` | alice's own orders |

- The good request still works. A fix that blocks everyone is not a fix

<!-- EVIDENCE, in-class core, ~1.5 min. Real responses from solution_api.py, run locally on 2026-12-23; other response headers are left out. "Who are you?" fails with 401, "is this yours?" fails with 403, and the owner still gets 200. Students reproduce this ladder in Task 1. -->

---

## Mass assignment (API3)

```json
POST /api/users  { "username":"x", "password":"y", "is_admin":true, "balance":9999 }
```

- Client sets fields the server blindly binds (`user.update(body)` — no allow-list)
- Privilege/balance escalation, right at account creation

```sim
mass-assign
```

<!-- Walk it: the server takes the whole JSON body and binds it to the model, including fields the UI never exposes (is_admin, balance). The sim runs both create_user() implementations for real — edit the body, flip the toggle, watch which fields survive. This is today's local target's mass-assignment bug. Fix = allow-list the bindable fields (ALLOWED_CREATE_FIELDS in solution_api.py). ~5 min. -->

---

<!-- _class: fit20 -->

## Result — two extra fields (8080)

**1. A normal sign-up on 8080.** The client sends two fields:

```text
{"id":4,"password":"x","username":"mallory"}
```

**2. The same sign-up with two extra fields.** The client adds `"is_admin":true, "balance":1000000`:

```text
{"balance":1000000,"flag":"FLAG{...}","id":5,"is_admin":true,"password":"x","username":"mallory"}
```

- Mallory is now an admin with a balance of 1,000,000, from the sign-up request alone

<!-- EVIDENCE, in-class core, ~1.5 min. Replaces a live demo: real responses from POST /api/users, run locally on 2026-12-23; the flag value is hidden here on purpose, because students collect it in Task 2. Before the next slide ask: "what should the fixed server do with is_admin?" -->

---

<!-- _class: fit22 -->

## Result — the same request, fixed (8081)

The client sends the same two extra fields. The server ignores them and sets its own values:

```text
{"balance":0,"id":4,"is_admin":false,"password":"x","username":"mallory"}
```

- The answer is still `201 Created`: the fixed server does not refuse, it **ignores**
- The fix is an allow-list: copy only `username` and `password`, and let the server set the rest
- Look again: both servers send the password back. That is a **different** problem (return only needed fields), and this fix does not solve it

<!-- EVIDENCE, in-class core, ~1.5 min. Real response from solution_api.py, run locally on 2026-12-23. Many students expect an error here. Refusing and ignoring are both valid designs; this server silently ignores. The password echo is real behaviour of both lab apps and a good spot-the-bug question. -->

---

## More of the Top 10

- API2 — broken authentication *(this week's `X-User-Id` header trick is a live example)*
- **API4 — unrestricted resource consumption:** no rate limit on `/api/login` → today's third graded bug (5 failed attempts, then 429)
- API6 — unrestricted access to sensitive business flows
- Under **2023's** taxonomy, "excessive data exposure" isn't its own number — it's folded into **API3 BOPLA** alongside mass assignment (you may see it listed separately elsewhere, incl. crAPI's own docs — that's the older 2019 split)

<!-- Round out the list. API4 = no rate limit → today's lab actually grades this one (Task 3, 401×5 then 429×2). Flag the API3/"excessive data exposure" taxonomy note pre-emptively — a student cross-checking crAPI's challenge list will see it as separate and think the slide is wrong; it's OWASP's own edition difference. ~4 min. -->

---

## The whole map — API Top 10:2023

![The ten OWASP API Security Top 10:2023 categories as a single map, with API1 (BOLA), API3 (BOPLA / mass assignment) and API4 (unrestricted resource consumption) highlighted as this week's three graded bugs and the other seven shown as the rest of the map. Footnote: API3:2023 BOPLA folds in the old 2019 "excessive data exposure". The three we drill are authorization and design bugs, not input-validation bugs.](img/api-top10-map.svg)

<!-- The overview that frames the three graded bugs against the full ten. Don't read all ten aloud — point at the three orange ones and say "these are today; the other seven exist and you'll meet them in the CTF weeks." Reinforces the taxonomy note (API3 absorbs excessive data exposure). ~2 min. -->

---

## API4 — watch the lockout window

The fixed server allows **5 attempts per 60s per IP**, checked *before* the password. Hammer it; advance the clock; find the lockout.

```sim
rate-limit
```

<!-- The interactive companion to API4. Re-implements solution_api.py's rate_limited() exactly: it prunes to a 60s window, then the 6th attempt is 429 — and because the >= check returns BEFORE appending, a rejected 429 is NOT counted, so holding the button down never extends the lockout (students always assume it does). Two beats to land: (1) the limiter runs before the credential check, so a legit user with the RIGHT password is locked out too — that's the availability/DoS face, and the reason per-IP limits behind shared NAT are a real-world headache; (2) the vulnerable server has no limiter, so it's 401 forever — unlimited brute force. This is Task 3 (401×5 then 429×2). The clock control makes the sliding window visible: advance past a timestamp and a slot frees. ~4 min. -->

---

<!-- _class: fit22 -->

## Result — guess until it opens

**Vulnerable API (8080).** Four guesses for alice, no limit:

```text
wrong1    401  {"ok":false}
wrong2    401  {"ok":false}
wrong3    401  {"ok":false}
alice123  200  {"is_admin":false,"ok":true,"user_id":1}
```

**Fixed API (8081).** Seven wrong guesses in a row:

```text
401  401  401  401  401  429  429
```

- After five attempts the server stops checking passwords for 60 seconds
- Even the **right** password now gets `429 {"error":"too many requests"}`
- So a limit protects the account, but it can also lock out the real user

<!-- EVIDENCE, in-class core, ~2 min. Replaces a live demo: real results, run locally on 2026-12-23, laid out in columns (the lab command prints the body or the code, not both). The right-password case was tested straight after the seven guesses. The limit is per IP address and in memory, so it is a teaching control, not a complete one. Students reproduce this in Task 3. -->

---

## Defenses

- **Object-level authorization** on every request (check ownership)
- **Allow-list** request schemas — bind only intended fields
- Rate limiting / quotas
- Return only needed fields (DTOs)
- Schema validation (OpenAPI / GraphQL types)

<!-- The payoff. #1: ownership check on every object access (kills BOLA). DTO/allow-list binding kills mass assignment AND excessive exposure in one move. Schema validation at the edge rejects junk early. ~5 min. -->

---

## Each defense, and the attack it kills

![Each Week 10 API defense mapped to the attack it stops: object-level authorization (an ownership check) kills BOLA (API1), allow-listing the request schema kills mass assignment (API3), rate limiting kills unrestricted resource consumption (API4), plus schema validation and response DTOs as defense-in-depth. These are authorization and design controls, not escaping or a WAF, because the JSON was always well formed — the bug was in what the server allowed, not how it was encoded.](img/api-defenses-map.svg)

<!-- The checklist as a map: each control points at the exact bug it closes. Land the closing line — none of today's bugs are input-validation problems, so "sanitize your inputs" doesn't apply; the fix is a missing check, not bad parsing. ~2 min. -->

---

## Complementary: black-box recon cheat-sheet

When you only have an IP/URL (Kali):

| Tool | What it finds |
| --- | --- |
| `netdiscover` | hosts on the network |
| `nmap -sV target` | open ports and services (80/443?) |
| `nikto -h http://target` | web server issues |
| `dirb http://target` | hidden paths |
| `wpscan --url http://target` | WordPress problems |
| `hydra` | password guessing (only on authorized targets) |

*General awareness — no worksheet task uses these against today's target; useful for the CTF weeks later in the term.*

<!-- Practical recon, but be upfront it's not homework this week. Emphasize ethics + scope: only against provided sandbox targets. This is the "map the attack surface" muscle from W1, applied live. ~4 min. -->

---

## Real-world: feature abused as backdoor

WordPress 404-template RCE → bind shell:

```text
Appearance → Theme Editor → 404 Template → insert exec(...)
# trigger by visiting any non-existent page
nc -lvp 34567 -e /bin/bash   # attacker gets a shell
```

> Legitimate admin features become RCE without strict authz + integrity checks.

<!-- Shows that "a feature" + missing authz = RCE. A legit admin editor, abused once an attacker has access. Ties to least-privilege: even admins shouldn't be able to inject executable code. ~3 min. -->

---

## That backdoor, step by step

![A five-step attack chain turning a legitimate WordPress admin feature into RCE: (1) the attacker already has wp-admin access, (2) opens Appearance → Theme Editor → 404.php, (3) pastes a PHP exec() payload saved straight to disk as part of the active theme, (4) visits any non-existent page so the 404 runs 404.php and the payload executes, (5) gets an nc bind shell as the web-server user. A legitimate admin feature becomes RCE without authorization and integrity checks — separate content editing from code editing, and version, sign and verify theme files.](img/wp-backdoor-flow.svg)

<!-- The chain the bash on the previous slide describes — walk it top to bottom once. The point is not WordPress specifics; it's that a legitimate, authenticated feature became RCE because nothing separated "edit content" from "edit code" and nothing verified integrity. ~2 min. -->

---

## One API, three flaws

![One REST API with three separate flaws, each in a different handler. GET /api/users/{id}/orders never compares owner to caller — API1 BOLA. POST /api/users splats the whole JSON body into the model — API3 mass assignment. POST /api/login has no counter or lockout — API4 unrestricted resource consumption. All three are authorization and design flaws, not input-validation flaws — the JSON is well formed, so no amount of escaping, encoding, or a WAF rule blocks any of them.](img/api-flaws.svg)

<!-- Synthesis slide — today's three graded bugs, each traced to its exact line and exact fix. Land on the closing line: nothing here is a malformed-input problem, which is why "sanitize your inputs" doesn't apply this week — these are missing checks, not bad parsing. ~4 min. -->

---

## 🥷 Today's raid — the graded target

Prebuild the image before class with `docker compose build`; run `docker compose up --no-build --pull never` → :8080 (vulnerable) / :8081 (fixed):

1. **BOLA:** `401 → 403 → 200` — probe with no token, get denied reading *another* user's orders, then read *your own* orders successfully
2. **Mass assignment:** smuggle `is_admin`/`balance` into account creation
3. **Resource consumption:** `401×5 → 429×2` on `/api/login`
4. **Defend:** author the two bounded policy functions in `student_task.py`, verify positive/negative controls; use `solution_api.py` only as comparison reference

> **Bonus (optional, ~20 min): crAPI** — OWASP's own intentionally-vulnerable API, real GUID-based BOLA, capture-only, no fix step, no separate grade

<!-- The shared practical is 60 points. All students author the bounded authorization/binding change and explain controls. crAPI remains optional with zero required grading weight. -->

---

<!-- _class: fit22 -->

## What "done" looks like — Task 5

You write **two** functions in `student_task.py`. The checker runs five tests.

| Test | Before | After |
|---|---|---|
| no identity gets 401 | ok | ok |
| own orders 200, other user's orders 403 | fails | ok |
| an admin may read any orders | fails | ok |
| `is_admin`, `balance` and `id` cannot be set | error | ok |
| a missing password gets 400 | fails | ok |

```text
Before:  Ran 5 tests   FAILED (failures=3, errors=1)
After:   Ran 5 tests   OK
```

- The checker also sends **allowed** requests (own orders, admin): a fix that blocks everybody fails too
- `FAILED` before you start is correct. Keep that screenshot as evidence

<!-- EVIDENCE, in-class core, ~1 min, just before students start Task 5. Real results of check_student.py, run locally on 2026-12-23: the unedited file, then a private solved copy. The two answer lines are deliberately not shown, because writing them is the graded work. The allowed requests are own orders (200) and the admin read (200). -->

---

## Deliverable

> 📋 **Worksheet 10** — `labs/week10-api-security/worksheet.md` · follow the 100-minute core run sheet.

- Local BOLA/mass-assignment/throttling observations, mapped to the API taxonomy
- Your `student_task.py` authorization/binding diff and `python3 check_student.py` results
- Legitimate requests still succeed; cross-user requests and sensitive binding fail
- **Assigned written version only:** Conventional Part 2/4 (20/20) or AIR Audit/EiPE/Prompt (20/10/10), after the shared practical 60.

<!-- The prebuilt solution is a comparison reference. Students author the bounded policy functions and retain red/green evidence. Public demo flags alone do not identify a student's work. -->

---

## Key takeaways

- BOLA/IDOR is the dominant API bug — check ownership
- Bind only fields you intend
- Validate and throttle everything

<!-- Recap. Cold-call: "what one check stops BOLA?" (per-object ownership authorization). ~2 min. -->

---

# Questions?
Next week: Memory-safety & exploitation

<!-- Cliffhanger: "Next week we leave the web — crash a C binary with a fuzzer and hijack its execution, then rewrite it in Rust." Remind crAPI pulled before next session. -->


---

## This week's hand-in

- **Class:** Tuesday 12 January 2027, 09:05–11:50 (150 minutes): quiz 10 + explanation/demo 15 + practical 100 + debrief 20 + evidence 5
- **Everyone (60 points):** Tasks 0–3 on ports 8080/8081, your two controls in `student_task.py`, the checker before (`FAILED`) and after (`OK`), and your explanation
- **This week odd ID = Conventional** (Part 2 + Part 4, 40) · **even ID = AIR-Sec** (Audit-the-AI 20 + EiPE 10 + Prompt 10)
- **Code link:** commit `student_task.py` to branch `wk10` in your fork
- **Due:** Monday 18 January 2027, 23:59 · worksheet PDF to learn.zcr.ai/submit
- The demo `FLAG{...}` values are the same for everyone: paste them as evidence; nothing goes to ctf.zcr.ai
- `X-User-Id` is a teaching stand-in for identity, not real authentication
