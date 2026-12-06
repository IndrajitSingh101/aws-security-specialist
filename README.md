# AWS Certified Security - Specialty (SCS-C03)

Study pack for the exam on **24 December 2026**. Aligned to the official exam guide, version 1.0 (26 March 2026). The current exam code is **SCS-C03**, in market since 2 December 2025. Courses and question banks labeled SCS-C02 are the previous exam.

Official outline: [SCS-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/security-specialty-03.html)

This pack assumes you already know core AWS at an associate level (VPC, EC2, S3, a basic IAM user and role). It teaches the specialty skill: choose a control, trace why access worked or failed, and spot the constraint the question hid in the paragraph.

## How the exam is built

| Fact | Value |
| --- | --- |
| Questions | 65 in the sitting. 50 are scored. 15 are unscored and unmarked. Treat every item as scored. |
| Time | 170 minutes. About 2.5 minutes each if you use the clock evenly. |
| Pass mark | 750 scaled, out of 100–1000. You do not need to pass each domain. |
| Question types | One correct answer of four. Two or more correct of five or more. Ordering of 3–5 steps, all-or-nothing. Matching 3–7 pairs, all-or-nothing. |
| Guessing | Blank counts as wrong. There is no penalty for a filled-in answer. |

Scored weight:

| Domain | Weight | Where to study |
| --- | ---: | --- |
| 4. Identity and Access Management | 20% | [domains/04-iam.md](domains/04-iam.md), [labs/iam-labs.md](labs/iam-labs.md) |
| 3. Infrastructure Security | 18% | [domains/03-infrastructure.md](domains/03-infrastructure.md) |
| 5. Data Protection | 18% | [domains/05-data-protection.md](domains/05-data-protection.md) |
| 1. Detection | 16% | [domains/01-detection.md](domains/01-detection.md) |
| 2. Incident Response | 14% | [domains/02-incident-response.md](domains/02-incident-response.md) |
| 6. Security Foundations and Governance | 14% | [domains/06-governance.md](domains/06-governance.md) |

IAM, infrastructure, and data protection are 56% of the score. Governance shows up inside IAM questions too, because SCPs, RCPs, and permission boundaries are part of the same allow/deny trace.

## How to use the pack

Each study day has the same shape:

1. Read the domain section once, slowly, with the decision tables.
2. Trace every worked example on paper before you look at the result. The template is in [00-exam-strategy.md](00-exam-strategy.md).
3. Do the hands-on block in a sandbox account, or the paper version if you cannot open an account that day.
4. Answer the check-yourself questions with the file closed, then open the answers.
5. Log one sentence in [progress.md](progress.md): what you would still get wrong under time pressure.

On practice days, do [practice/scenarios.md](practice/scenarios.md) before you open [practice/answers.md](practice/answers.md). The day before the exam, use only [practice/decision-sheet.md](practice/decision-sheet.md).

Hands-on work is not optional for IAM. The exam asks you to predict the result of several policies acting together. People who have only read definitions miss those items. People who have broken and fixed a bucket, a role, and a KMS key usually do not.

## 18-day plan

Tonight (5 December) is a 60–90 minute start, not a full domain. From 6 December, plan about 2.5 hours on weekdays and 4 hours on weekends. Protect 23 December as review only.

| Date | Focus | Done when |
| --- | --- | --- |
| Sun 6 Dec | [00-exam-strategy.md](00-exam-strategy.md) and IAM parts 1–4 (identities, authentication, policy types, evaluation) | You can say, without notes, what an explicit deny does and what an SCP allow does not do. |
| Mon 7 Dec | IAM parts 5–7 (cross-account, KMS key policy, condition keys) plus Labs 1–2 | You can trace a same-account S3 request that has a bucket policy and no identity allow. |
| Tue 8 Dec | IAM parts 8–10 (federation, ABAC, boundaries, session policies, Roles Anywhere) plus Labs 3–4 | You can place MFA on the trust policy and explain why the identity policy was the wrong place. |
| Wed 9 Dec | IAM parts 11–12 (troubleshooting, Access Analyzer) plus Labs 5–6 | You can list the places an `AccessDenied` on an encrypted object can come from. |
| Thu 10 Dec | IAM check-yourself, then redo any lab that surprised you | You score at least 8/10 on the IAM checks from a cold start. |
| Fri 11 Dec | [Data protection](domains/05-data-protection.md) through encryption at rest, plus the KMS lab if you skipped it | You can pick SSE-KMS, SSE-S3, client-side, CloudHSM, or an external key store from a one-sentence requirement. |
| Sat 12 Dec | Data protection remainder: secrets, key material, integrity, backups | You can explain imported key material versus an external key store, including rotation and who can delete the material. |
| Sun 13 Dec | [Infrastructure](domains/03-infrastructure.md): edge (WAF, Shield, CloudFront) | You can separate layer 7 abuse, volumetric DDoS, and network intrusion. |
| Mon 14 Dec | Infrastructure: security groups, NACLs, Network Firewall, segmentation, PrivateLink | You can explain a timeout that is actually a stateless NACL missing the return ports. |
| Tue 15 Dec | Infrastructure: compute, Session Manager, Inspector, IMDSv2, pipeline and GenAI guardrails | You can say what must exist before Session Manager works in a private subnet. |
| Wed 16 Dec | [Detection](domains/01-detection.md): GuardDuty, Security Hub, Macie, Config, Security Lake | You can match a symptom to the service that is built for it. |
| Thu 17 Dec | Detection: CloudTrail, VPC Flow Logs, Athena, missing-log troubleshooting | You can say why Event history can show a call the SIEM never received. |
| Fri 18 Dec | [Incident response](domains/02-incident-response.md) | You can order contain, preserve, eradicate, recover without deleting evidence first. |
| Sat 19 Dec | [Governance](domains/06-governance.md): Organizations, SCP, RCP, Control Tower, root, delegated admin | You can choose SCP, RCP, boundary, or declarative policy for a guardrail story. |
| Sun 20 Dec | Governance remainder plus [scenarios 1–12](practice/scenarios.md) | You wrote an answer for each before opening the key. |
| Mon 21 Dec | Official SCS-C03 practice exam on AWS Skill Builder, timed | You recorded every miss by domain in the progress log. |
| Tue 22 Dec | Scenarios 13–24, then only the domains you missed | You can explain each miss in one sentence starting with "The constraint I skipped was..." |
| Wed 23 Dec | [Decision sheet](practice/decision-sheet.md) only. No new topics. | You can walk the IAM trace template from memory. |
| Thu 24 Dec | Exam. Optional 20-minute skim of the decision sheet in the morning. | Arrive early. Flag long items and return. Leave nothing blank. |

If you already operate IAM daily, do the IAM labs on 6–7 December and pull infrastructure forward. Do not skip the evaluation section. Specialty items are about combinations, not about the console layout.

## What changed from older courses

SCS-C03 splits detection from incident response and raises IAM from 16% to 20%. Spend extra time on these, which older decks treat lightly or miss:

- Resource control policies (RCPs) and the data perimeter, next to SCPs
- Declarative policies, which enforce configuration rather than API allow/deny
- Centralized root access and `sts:AssumeRoot`
- IAM Roles Anywhere, Amazon Verified Permissions, permission sets in IAM Identity Center
- Amazon Security Lake and OCSF
- Nitro and inter-resource encryption in transit
- Generative AI guardrails on the compute task
- Imported key material versus external key stores, including what rotation actually does

Spend less time on packet captures, the OSI model, host firewalls, TLS handshake math, and S3 static website hosting. Those were removed or pushed out of scope. You still need to know TLS as a control (where to terminate it, how to require it). You do not need to explain cipher suites.

## Files

| Path | Purpose |
| --- | --- |
| [00-exam-strategy.md](00-exam-strategy.md) | How questions are written, the trace template, time plan |
| [domains/04-iam.md](domains/04-iam.md) | Main IAM notes |
| [labs/iam-labs.md](labs/iam-labs.md) | CLI labs that make the evaluation rules visible |
| [domains/05-data-protection.md](domains/05-data-protection.md) | Encryption, keys, secrets, integrity, backup |
| [domains/03-infrastructure.md](domains/03-infrastructure.md) | Edge, network, compute |
| [domains/01-detection.md](domains/01-detection.md) | Findings, logging, broken pipelines |
| [domains/02-incident-response.md](domains/02-incident-response.md) | Prepare, contain, recover |
| [domains/06-governance.md](domains/06-governance.md) | Multi-account guardrails and evidence |
| [practice/scenarios.md](practice/scenarios.md) | Mixed questions, including ordering and matching |
| [practice/answers.md](practice/answers.md) | Reasoning for those questions |
| [practice/decision-sheet.md](practice/decision-sheet.md) | Last-day sheet |
| [progress.md](progress.md) | Daily log |

## Sandbox rules

Use a non-production account. Set a budget alarm before the first lab. Prefix every resource with `scs-lab-`. KMS keys and GuardDuty are the labs that cost money if you leave them on. The lab file tells you what to turn off the same day.

Policy examples are study material. An SCP or RCP copied onto a live organization can lock out logging and break AWS service principals. The notes flag those patterns. Test on one sandbox account, never on the management account's only access path.
