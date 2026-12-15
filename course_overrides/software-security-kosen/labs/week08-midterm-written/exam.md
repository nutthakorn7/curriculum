# Midterm written — format guide and sample item

**Software Security 2 (02005094) · Midterm Exam · Tuesday 5 January 2027, 14:00–15:30 (90 minutes) · closed book · 20% of the course.** This page shows the **format** of the real paper and one **sample item** to practise on. The real paper is handed out at the exam. Its items are different from the sample below.

## What the paper looks like

- **Cover page** (the KOSEN-KMITL midterm cover): write your name, surname and student ID in the boxes and read the instructions.
- **5 items × 20 points = 100 points.** Each item gives you a short piece of Python/Flask code or a short scenario, a **Facts you may use** box, and four parts. Two parts are **Basic (B)** and two are **Technical (T)**: Basic 50 + Technical 50 overall.
- **Write on the paper.** Every part has a ruled answer box under it. Write your name, surname and student ID at the top of **every** page. If you need more space, use the back of the page and label the part (for example **3c**).
- **All written.** No multiple choice and no fill-in. Answer in **English or Thai** (you may mix them; keep code and technical names as they are).
- **Time:** 90 minutes. Plan about **15 minutes per item**, then check your answers.
- **Allowed:** student ID card and a blue or black pen. No notes, phone, calculator, computer or AI.

| Item | Topic | Weeks |
|---|---|---|
| 1 | Threat model (DFD, trust boundaries, STRIDE) and scanner triage (SAST, secret scanning, SCA) | 1–2 |
| 2 | Cryptography used in code (Week 3 topics) | 3 |
| 3 | Injection: SQL and OS command | 4 |
| 4 | XSS and CSRF | 5 |
| 5 | Authentication and access control: JWT verification and object ownership | 6 |

## How answers are marked

- A short answer that names the **mechanism** scores higher than a long general one: what the attacker controls, where it becomes code or identity, and why the check fails.
- When you write code, clear Python or pseudocode is fine. Small syntax slips are not penalised; the security idea is.
- Tests must be concrete: the request or input **and** the expected result.
- You do not need to remember CWE numbers.

---

## Sample item — Login query (20 points · about 15 minutes)

*Practice only. This item is not on the real paper.*

`login.py`:

```python
 1  @app.post("/login")
 2  def login():
 3      name = request.form.get("name", "")
 4      pw = request.form.get("password", "")
 5      sql = "SELECT id FROM users WHERE name = '" + name + "' AND pwhash = '" + sha256(pw) + "'"
 6      row = db.execute(sql).fetchone()
 7      if row:
 8          session["uid"] = row[0]
 9          return "welcome"
10      return "wrong name or password", 401
```

> **Facts you may use.** The database is SQLite through Python's `sqlite3`. `sha256(pw)` returns 64 hex characters. In SQL, `--` starts a comment that runs to the end of the line. The `users` table has a row for `admin`.

**Sa. (B, 5 points)** Explain, using the idea of **data versus code**, why line 5 is unsafe. Which value can the attacker use, and which one is much harder to use? Why?

**Sb. (B, 5 points)** Name the weakness, the boundary where attacker data becomes code, and the worst realistic impact. Give the STRIDE class of logging in as `admin` without the password.

**Sc. (T, 5 points)** Give one `name` input that logs in as `admin` without the password, and write the SQL text that the database runs. Explain why the password check no longer matters.

**Sd. (T, 5 points)** Rewrite lines 5–6 safely. Then give one legitimate test and one attack test (inputs and the expected response) that your version must pass. Name one further weakness in this login that your rewrite does **not** fix.

---

Earlier specimens (the ten-question format) are archived in the course history for optional practice on scope only. Their timings and point split do not apply.
