# How this exam asks questions

The exam rarely asks "what is GuardDuty?" It describes a constraint and four designs that all sound plausible. The right design is the one that satisfies the constraint with the least extra machinery. Cost and operational load are part of the question when the stem mentions them. When the stem says "must" or "already has", that phrase is the constraint. Read it twice.

## A method that fits 170 minutes

1. Read the last sentence first. That is the actual ask.
2. Underline the constraint: multi-account, private subnet, no long-term keys, encryption required, external partner, 15-minute session, immutable, least privilege, existing product already deployed.
3. Throw out any option that violates the constraint, even if the service is famous.
4. Among the survivors, prefer the service whose job is that outcome. Detection is not prevention. A guardrail is not a grant. A default is not a deny.
5. On multi-response items, select only options you can defend. Extra selections make the item wrong.
6. On ordering and matching items, the whole item is right or wrong. If you are unsure of one step, flag it and return. Do not leave it blank at the end.
7. First pass target: 90 minutes. Second pass: the flags. Last 15 minutes: blanks only.

You will not know which 15 items are unscored. A strange service name is not a signal that the item is unscored. SCS-C03 really does include Roles Anywhere, Verified Permissions, Security Lake, RCPs, and generative AI guardrails.

## The trace you should run on every access question

Write this on the scratch pad they give you, or on paper at home, until it is automatic.

```text
1. Principal: user, role, role session, federated user, service, anonymous?
2. Caller account and resource account. Same account or cross-account?
3. Action and resource ARN.
4. Identity-based policy: allow present? explicit deny?
5. Permissions boundary present? Session policy present?
6. Resource-based policy, including a KMS key policy.
7. SCP on the caller. RCP on the resource. Do they even apply here?
8. VPC endpoint policy, if the path is an endpoint.
9. Service gate after IAM: S3 Block Public Access, Object Ownership, key grant.
10. Result: explicit deny, implicit deny, or allow.
```

Rules that survive contact with almost every item:

- No matching allow is an implicit deny.
- One explicit deny in any policy that applies beats every allow.
- An allow in an SCP, RCP, or permissions boundary does not grant anything. It only keeps the action inside the maximum.
- In the same account, an identity allow or a resource allow can be enough, after the guardrails. A resource allow that names a **role ARN** is still filtered by that role's permissions boundary and by any session policy. A resource allow that names an **IAM user**, or the **role session ARN**, is not filtered by a missing allow in the boundary or the session policy.
- Cross-account, the caller needs an identity allow and the resource needs a resource allow. Guardrails on both sides still apply.
- KMS is stricter. The key policy has to permit the account or the principal before an IAM policy in that account can grant use of the key. A key policy is not the loose same-account "either policy is enough" case.
- SCPs do not affect the management account, and they do not affect service-linked roles.
- RCPs do not affect resources in the management account, and they do not affect service-linked roles.
- An explicit deny in a boundary or a session policy denies the request. A missing allow in a boundary or a session policy denies the identity path, and it also denies a resource-policy grant that names the role ARN.

If you want the primary source open while you study, use the IAM evaluation page: [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html).

## How to read a hands-on stem

Most long stems are an architecture you could build. Translate them into the trace.

| Wording in the stem | What to check |
| --- | --- |
| "Administrators attached `AdministratorAccess` and the call still fails" | SCP, RCP, boundary, session policy, endpoint policy, or an explicit deny. Also KMS key policy. |
| "Works in the console, fails from the VPC" | VPC endpoint policy, missing endpoint, or a condition on `aws:SourceVpce` / `aws:SourceIp`. |
| "Works for SSE-S3 objects, fails for SSE-KMS" | Key policy, `kms:Decrypt`, grant, or `kms:ViaService`. |
| "A new public bucket policy had no effect" | Block Public Access, or an RCP denying principals outside the organization. |
| "The role is assumed, then a second assume lasts only an hour" | Role chaining. The chained session is capped at one hour. |
| "Partner can assume the role as any customer" | Confused deputy. The trust needs `sts:ExternalId` or `aws:SourceArn`. |
| "On-premises servers use access keys" | IAM Roles Anywhere with X.509, or a private connection plus a short-lived design. The answer they want is the one that removes long-term keys. |
| "Only this team's objects" | ABAC: `aws:PrincipalTag` matched to `aws:ResourceTag`, plus a requirement that creators tag on put. |
| "Users are in Entra ID / Okta" | IAM Identity Center for workforce access to accounts. Cognito when the users are customers of your app. |
| "Must not be changeable by the account admin" | Organization guardrail (SCP, RCP, or declarative policy), or Object Lock compliance, or Backup Vault Lock compliance. An account-level IAM policy is changeable by that admin. |

## Service jobs, in one line

Use these when the stem is "which service", not "why did IAM deny".

| Job | Service |
| --- | --- |
| Threat finding from logs and runtime | GuardDuty |
| Sensitive data in S3 | Macie |
| Software vulnerabilities and network reachability | Inspector |
| Configuration drift and compliance rules | Config |
| Aggregate findings and standards | Security Hub |
| Graph of "who did what across accounts" during an investigation | Detective |
| Normalized security data lake for a SIEM | Security Lake |
| API audit, organization-wide | CloudTrail organization trail, plus data events when object or function activity matters |
| Edge HTTP filtering | WAF on CloudFront, ALB, API Gateway |
| Volumetric DDoS response with the AWS DDoS team and cost protection | Shield Advanced |
| VPC east-west or egress inspection | Network Firewall, with routing that actually sends the packets through it |
| Shell on a private instance with no inbound port | Systems Manager Session Manager |
| Org-wide WAF, Shield, security group, DNS Firewall, or Network Firewall policy | Firewall Manager |
| Evidence you collect against a framework | Audit Manager |
| AWS's own compliance reports | Artifact |
| Workforce SSO into accounts | IAM Identity Center |
| App users, JWT, then optional AWS credentials | Cognito user pool, then an identity pool only if AWS credentials are required |
| Authorization inside your own application | Verified Permissions |
| Machines outside AWS assuming roles with certificates | IAM Roles Anywhere |

## What "hands-on" means for this exam

You are not graded on console speed. You are graded on whether you have seen the failure mode.

For each domain, be able to do three things out loud:

1. Name the control you would deploy and the two controls you would refuse, with the requirement that makes them wrong.
2. Walk the request or the packet from the principal to the resource, including the hop people forget (KMS, return traffic, VPC endpoint, organization trail bucket policy).
3. Say what you would open first when it breaks (CloudTrail `errorCode`, the key policy, the endpoint policy, GuardDuty finding detail, Config timeline).

The labs in [labs/iam-labs.md](labs/iam-labs.md) are designed around that. If a lab result surprises you, that surprise is the study session. Write the trace that explains it before you move on.

## A note on older material

If a practice question's answer depends on ASFF field names, OSI layers, or "turn on S3 default encryption or objects can be stored unencrypted", treat it as stale. S3 buckets have default encryption. The live exam is interested in whether a client can still choose the wrong algorithm, and in how you deny that. RCP and centralized root access are in the live outline. A practice set that never mentions them is not covering the current IAM and governance weight.
