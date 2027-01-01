# Worksheet — {{ slot_label }}: AWS Config + Lambda Auto-Remediation

This lesson is **Block 2** per `course-plan.md`'s block table. **C5R2 does Part 1** (Conventional)
and **C5R1 does Part 2** (AIR-Sec). Complete only the Part for your room.

**When:** AWS Lab 7.1 is in the last teaching class, Tue 23 Feb 2027. This worksheet is homework
after it.

**Language:** you may answer in Thai or English. Keep AWS names (AWS Config, Lambda, security
group, COMPLIANT / NON_COMPLIANT) in English. Short, clear answers are enough: 2–4 sentences per
question.

## Part 1 — Conventional arm (short answers)

Answer in your own words (no AI-resilience layer, no flag — graded on the writing itself):

1. **What a Config rule does.** In your own words, what does an **AWS Config rule** do? What is the
   difference between a resource being **COMPLIANT** and **NON_COMPLIANT**?
2. **Where Lambda fits.** Explain a configured remediation workflow that uses Lambda to change a
   noncompliant resource: detect → decide → act → verify. What explicitly configured event route
   or automation invokes the action? Distinguish the Config rule's compliance evaluation from the
   remediation action; a NON_COMPLIANT result alone does not mean a resource has been fixed.
3. **Allowlist or denylist?** This lab's remediation function should use an **allowlist**: keep
   only inbound rules on approved ports (80, 443) and remove everything else. What is the
   difference between **allowlist** thinking ("deny by default, allow specific things") and
   **denylist** thinking ("allow by default, deny specific things") for security group rules?
   Which is usually safer, and why?
4. **Worse than crashing.** The vulnerable version of this function has a logic error. It runs
   with no error and reports success, but the security group is still not safe afterwards. Why is
   this kind of bug more dangerous than a remediation function that crashes or does nothing? Think
   about what a monitoring dashboard shows in each case, and what the on-call engineer (the
   engineer who gets the alerts) sees.
5. **What could go wrong?** Give one real result of an inbound rule for SSH (port 22) or RDP (port
   3389) open to `0.0.0.0/0` on a production security group. You may name a real incident you know
   of, or explain what an attacker would do next.

## Part 2 — AIR-Sec arm

The Docker lab needs no personal `.env`. Any `FLAG{…}` shown is a shared demo marker. Grading
uses your complete commands, before/after responses and explanation. Your teacher may ask you to
explain your work.

### 2a. The lab
Do the lab with the **Step-by-step** section of `README.md` ("The Inverted Allowlist"). Write down:
- The request sequence you ran against the vulnerable app (`:8115`, steps 3–5: `/reset`,
  `/remediate`, `/security-group`).
- The complete response and resulting security-group state: which rules survived and which were
  removed.
- The same sequence on the fixed app (`:8116`, step 6), and the security-group state you got
  instead.

### 2b. Audit-the-AI
Below is an AI-generated description of a Lambda auto-remediation function that the AI claims is
"a correct implementation of allowlist-based security group remediation." Find the planted flaw
and explain, in plain English, what the function actually does when it runs.

```python
def remediate(security_group_rules, allowed_ports):
    """Enforce the allowlist: only ports in `allowed_ports` should remain
    open after this function runs."""
    remaining_rules = []
    for rule in security_group_rules:
        if rule["port"] in allowed_ports:
            # keep this rule off the security group — it's on the allowlist
            # so we don't need to worry about it
            continue
        remaining_rules.append(rule)
    return remaining_rules
```

Hint: trace through the function by hand with `allowed_ports = {80, 443}` and a rule set
containing ports 80, 443, and 22. Which ports end up in `remaining_rules`? Is that the allowlist
being *enforced*, or something else?

### 2c. EiPE (Explain-in-Plain-English)
In 3–4 short sentences that someone without IT knowledge (a parent, say) could follow: why did a
remediation function that runs without any errors, and reports "success", still leave the
network exposed? And why is that more dangerous than automation that stops with a clear error?

## Submit
Write your answers on the **Local10 Answer Sheet** that Classroom copies for you, then click
**Turn in** on Local 10 (no PDF needed). C5R1 fills in Part 2: the 2a lab evidence plus the 2b and
2c answers. C5R2 fills in Part 1 only.

- **Due and close:** Mon 8 Mar 2027, 23:59 (Asia/Bangkok), as on the Classroom assignment.
- **Late:** none. Submissions close at the due time, so hand in what you have before then. If you
  are ill or have a technical problem you can show, tell your teacher before the due time if you
  can. Full rules in SUBMISSION.md.
