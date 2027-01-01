# Worksheet — {{ slot_label }}: IAM Policy Evaluation

**Your part:** room **C5R1** does **Part 2 (AIR-Sec)**. Room **C5R2** does **Part 1
(Conventional)**. Do only the part for your room. (This is Block 2, so the parts are swapped from
Local 01–05.)

**Language:** you may answer in Thai or English. Keep AWS names (IAM, S3, `BucketsAccessRole`,
`Principal`) and actions such as `s3:GetObject` / `s3:PutObject` in English. Short, clear answers
are enough: 2–4 sentences per question.

**When:** in the Week 11 class you practise reading policies and roles. Read this page, but do not
answer yet. In the Week 12 class you do AWS Academy Lab 3.1 first, then start Local 06 and finish it
at home. Room C5R1 runs the Docker lab on your own computer. Submit in the Week 12 Classroom
assignment.

## Part 1 — Conventional arm (short answers)

Answer in your own words (no AI-resilience layer, no flag — graded on the writing itself):

1. **Two kinds of policy.** What is the difference between an **identity-based** policy and a
   **resource-based** policy in AWS IAM? Give one example of each.
2. **Access without an identity grant.** In the AWS Academy lab (Lab 3.1, *Using Resource-Based
   Policies to Secure an S3 Bucket*), `devuser`'s identity policy has no `s3:GetObject` and no
   `s3:PutObject`. After `devuser` assumes `BucketsAccessRole`, which principal makes the S3
   requests? Explain how that principal and the bucket resource policies allow reading from
   bucket1 and writing to bucket2. Do not attribute the role's requests to `devuser`'s identity
   policy.
3. **`"Principal": "*"`.** An Allow resource policy has `"Principal": "*"` with no Condition.
   Who can match its Principal, assuming no other control blocks the request? Is it the same as
   "any AWS user in our account"? Explain why a Condition or S3 Block Public Access could
   change the actual result.
4. **What could go wrong?** Give one real result of a public cloud storage bucket whose resource
   policy is too broad. You may name a real incident you know of, or explain what could happen.
5. **Least privilege for a bucket.** What does "least privilege" mean for a resource-based policy,
   compared with an identity-based policy?

## Part 2 — AIR-Sec arm

The Docker lab needs no personal `.env`. Any `FLAG{…}` shown is a shared demo marker. Grading
uses your complete commands, before/after responses, explanation, and a live spot-check.

### 2a. The lab

```sim
iam-evaluation
```

Do the lab with the **Step-by-step** section of `README.md` ("Assume the Wrong Role"). Write down:
- The whole `curl` command that demonstrated the vulnerable result from the vulnerable app (`:8107`). Note which
  headers it sent, and which it did not.
- The vulnerable response body and HTTP status code; the shared demo marker is not identity evidence.
- The same request sent to the fixed app (`:8108`), and the response you got instead (the HTTP
  code and the error).

### 2b. Audit-the-AI
Below is an AI-generated S3 bucket policy the AI claims is "secure and scoped to only our
internal application role." Find the planted flaw and explain, in plain English, what it
actually grants.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AppReadWrite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::internal-app-bucket/*",
      "Condition": {
        "StringEquals": { "aws:PrincipalTag/team": "backend" }
      }
    }
  ]
}
```

Hint: check whether `Principal: "*"` combined with a `Condition` on a *tag* actually restricts
who can match — does an anonymous, unauthenticated caller have any `PrincipalTag` at all?

### 2c. EiPE (Explain-in-Plain-English)
In 3–4 short sentences that someone without IT knowledge (a parent, say) could follow: how do
the two fixed-policy changes (naming `BucketsAccessRole` instead of `"*"`, and allowing `get`
but not `put` on bucket3) stop unwanted writes? What intended access still works? Do not claim
the before/after `PUT` alone proves which one of those changes caused the denial.

## Submit
Write your answers on the **Local06 Answer Sheet** that Classroom copies for you, then click
**Turn in** on Local 06 (no PDF needed). Room C5R1 fills in Part 2: the 2a lab evidence plus the 2b
and 2c answers. Room C5R2 fills in Part 1 only.

- **Due:** Monday 1 February 2027, 23:59 (the due date on the Classroom assignment).
- **Late:** −10% of the score you earned for every 24 hours, or part of 24 hours, after the due time, down to 0 after
  10 days. Late work is marked only after a short viva. Full rules in SUBMISSION.md.
