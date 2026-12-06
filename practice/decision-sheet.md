# Decision sheet

Use this on 23 December and, if you want, for twenty minutes on the morning of the exam. If a line is unfamiliar, that gap is the only thing worth rereading. Do not open a new topic.

## Access trace

```text
Explicit deny anywhere? -> deny
SCP (caller) / RCP (resource) / endpoint policy missing an allow? -> deny
Same account: identity path OR a resource policy that names the user or the role-session ARN
A resource policy that names the role ARN is still filtered by the boundary and the session policy
Cross-account: identity path AND resource policy
Identity path = identity allow, AND boundary if attached, AND session policy if passed
KMS: key policy must allow the account or the principal before IAM can grant use
SCP/RCP allow does not grant. They do not bind the management account or service-linked roles.
```

## Which identity

| Stem | Choice |
| --- | --- |
| Employees, many accounts, Entra/Okta | Identity Center permission sets |
| App customers, tokens | Cognito user pool |
| Those customers must call AWS from the device | Add an identity pool |
| EC2 / Lambda / ECS | Instance profile or execution role |
| On-prem servers, no access keys, you have a CA | Roles Anywhere |
| Authorization inside the app, not the AWS API | Verified Permissions |
| Vendor account assumes a role | Trust plus `sts:ExternalId` |
| AWS service assumes a role | Trust plus `aws:SourceArn` and `aws:SourceAccount` |
| Member root task, no member root password | `sts:AssumeRoot` from the central root admin |

## Which ceiling

| Stem | Choice |
| --- | --- |
| Principals in an OU must not call an API | SCP |
| A resource must reject outsiders even if the account admin opens it | RCP |
| One role must not outgrow a list, whoever attaches policies | Permissions boundary |
| One assumption must be narrower than the role | Session policy |
| A configuration must stay on, even for new APIs | Declarative policy |
| The setting may be wrong, and you need a ticket and a fix | Config rule, optional remediation |

## Encryption and keys

| Stem | Choice |
| --- | --- |
| Reject the wrong S3 algorithm or the wrong key | Bucket policy deny, or an RCP. Default encryption is not that deny |
| Audit who decrypted, and control the key | SSE-KMS, customer managed key |
| No key administration, encryption is enough | AWS-managed or SSE-S3 |
| Material must stay in the company's own manager | External key store |
| Dedicated HSM you operate in AWS | CloudHSM |
| Disable material immediately, you keep a copy | Imported key material. Reimport the same bytes to restore |
| Nobody, including root, can delete the object this year | Object Lock compliance |
| Ransomware | Backup vault in another account, compliance vault lock |
| Passwords visible in logs | Log or SNS data protection policy. Encryption does not redact |

## Network and edge

| Stem | Choice |
| --- | --- |
| HTTP attacks, rate, geo, managed web rules | WAF on CloudFront or ALB |
| Volumetric DDoS, response team, cost protection | Shield Advanced. Standard is already on and is not that program |
| East-west or egress inspection | Network Firewall, and the route must pass through it |
| Deny one CIDR | NACL or Network Firewall. A security group has no deny |
| Timeout, security group looks open | Stateless NACL return ports, or a blackhole route |
| Private admin shell, no inbound port | Session Manager, plus SSM endpoints or NAT |
| SSH, no public IP | Instance Connect Endpoint. This still uses SSH |
| One service, overlapping CIDRs | PrivateLink. Not peering |
| Metadata credential theft | IMDSv2 required, hop limit 1 |

## See and respond

| Stem | Choice |
| --- | --- |
| Threat behavior | GuardDuty |
| Sensitive data in S3 | Macie |
| CVEs, reachability | Inspector |
| Who called an API | CloudTrail. Object reads need data events |
| Event history has it, the SIEM does not | No trail, trail stopped, wrong Region, or destination policy |
| Configuration over time | Config |
| One findings queue and a standard | Security Hub |
| What else did this principal touch | Detective |
| OCSF lake for a SIEM | Security Lake |
| Compromised instance | Quarantine, detach from autoscaling, snapshot, then decide on terminate |
| Compromised access key | Deactivate, keep the id, search CloudTrail, deny old tokens |
| Practice the runbook | Fault Injection Service in a lab |

## Evidence and landing zone

| Stem | Choice |
| --- | --- |
| AWS SOC/ISO report | Artifact |
| Proof of your own controls | Audit Manager |
| New accounts already compliant, Control Tower exists | Account Factory and controls, not a wiki |
| Same WAF or security group everywhere | Firewall Manager |
| Template must fail closed before deploy | CloudFormation Guard in the pipeline |
| Share a subnet or a transit gateway | RAM |

## The morning of the exam

- Eat, arrive early, and run one trace from memory: cross-account SSE-KMS.
- Flag ordering and matching items if any pair is uncertain, then return. They are all-or-nothing.
- Do not leave an item blank.
- When two answers both "work", pick the one that matches the constraint that is easy to skip: least privilege, already-deployed landing zone, no long-term keys, immutable, private subnet, or "the admin of the account must not be able to undo this".
