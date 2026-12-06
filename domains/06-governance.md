# Domain 6 — Security Foundations and Governance (14%)

Governance is how the same control exists in the next account someone creates on Friday, and how you prove it to an auditor. The IAM domain taught you what an SCP and an RCP do to a request. This domain is about where you attach them, what else Organizations can enforce, and which service produces evidence.

## Accounts

Use AWS Organizations with all features. Consolidated billing alone does not give you SCPs, RCPs, or declarative policies.

| Account | What belongs there |
| --- | --- |
| Management | Organizations, billing, the top of the guardrail. No workloads, no daily users, MFA on root, no access keys. |
| Security (delegated admin) | GuardDuty, Security Hub, Macie, Detective, Access Analyzer, Firewall Manager, Identity Center administration. |
| Log archive | Organization trail bucket, Security Lake, locked retention. |
| Workloads | Applications, in OUs that receive the right guardrails. |

Delegated administration exists so the security team does not sign into the management account to turn on GuardDuty. The management account remains the only place that can change the organization structure and the guardrails themselves. Protect it accordingly.

Control Tower is the landing zone that builds this shape: an organization, a log archive, an audit account, Account Factory for new accounts, and controls. Preventive controls are implemented with SCPs or similar enforcement. Detective controls are implemented with Config rules. If the stem says "we already run Control Tower", the answer extends it with a custom control or an Account Factory request. The answer does not tell every team to click through account creation and attach their own SCPs by hand.

Centralized root access, once enabled, lets you remove root credentials from member accounts and perform the few remaining root-only tasks as a short `sts:AssumeRoot` session from the management account or a delegated administrator. The session is scoped to the task (for example, delete a bucket policy that locked the account out). SCPs still apply during that session. New member accounts can be created with no root password and no root access key. A shared root password in a vault is the design this feature replaces.

Break-glass for humans is still a role with MFA, not the root user. Alarm on both.

## Which guardrail

| You want | Attach |
| --- | --- |
| Principals in these accounts cannot call these APIs or leave these Regions | SCP. Remember it does not grant, does not bind the management account, and does not bind service-linked roles. |
| These resources cannot be reached by principals outside the organization, even if a member admin writes a public policy | RCP, on a supported service. This is the resource half of a data perimeter. |
| Your principals cannot use resources outside the organization | SCP with `aws:ResourceOrgID`. This is the identity half of a data perimeter. |
| A setting must stay on, such as a VPC public-access block, including for new resources and new APIs | Declarative policy. The service enforces the configuration. This is different from an API deny, and it keeps working when a service adds a new API that an old SCP did not name. |
| One role's identity policies cannot exceed a ceiling, including a role created by a delegated admin | Permissions boundary. This is IAM, not an organization policy. Use it when the scope is a principal, not an OU. |
| AI services must not use customer content for service improvement | Organizations AI services opt-out policy. |
| The same WAF managed rules, DNS Firewall, security group policy, or Network Firewall policy in every account | Firewall Manager in the security account. |
| A portfolio of approved products teams can launch, without giving them the underlying IAM | Service Catalog, with a launch constraint so the product assumes a role. |
| A subnet, a Transit Gateway, or a resolver rule shared to another account | Resource Access Manager. RAM shares the resource. It does not grant API rights to the rest of the account. |
| The same baseline deployed as code | CloudFormation StackSets from the management or delegated admin account. CloudFormation Guard or cfn-lint in the pipeline so a template that opens `0.0.0.0/0` on port 22 fails before it is deployed. A stack policy so a later update cannot replace the log bucket. |

An SCP allow is not a permission. A declarative policy is not an SCP. A Config rule is not preventive. If the stem says "must not be able to", a detective rule that notifies someone is the wrong option unless the stem also says detection is acceptable. If the stem says "detect and remediate", Config with remediation fits. If the stem says "cannot turn the control off", you want SCP, RCP, or declarative enforcement.

Tags are how you aim those tools: cost center, environment, data classification, team. ABAC in the IAM notes depends on the same tagging discipline. A tag policy can require tag keys. A tag policy does not, by itself, grant or deny S3 access.

## Proving compliance

| Ask | Service |
| --- | --- |
| Download AWS's SOC or ISO report, or review the agreement AWS signed | Artifact. This is evidence about AWS, not about your buckets. |
| Map your controls to a framework and collect screenshots and Config data on a schedule | Audit Manager. This is evidence about you. |
| A rule evaluates your resources continuously | Config, often viewed through Security Hub's standards. |
| A human review of the architecture against the security pillar | Well-Architected Tool. It does not change your accounts. It structures the review. |
| Someone opened a security group | CloudTrail, and a Config rule if you want it as a compliance item rather than a one-time search. |

The exam uses the phrase "prepare for an audit". Artifact plus Audit Manager is the pairing. Artifact alone does not show that your accounts encrypt EBS. Audit Manager alone does not give you AWS's own SOC report.

## Hands-on

Most of this domain is dangerous to practice in a real organization. Do the paper version unless the organization is a sandbox with no production OU.

1. Draw your account layout: management, security, log archive, one workload OU. Mark which guardrail is an SCP, which is an RCP, and which is a Config rule. If you cannot place centralized root and the break-glass role on the drawing, do that before you read on.
2. Write a three-statement design for "S3 in workload accounts stays inside the company". Statement one is an RCP idea (deny non-org principals, exempt services). Statement two is an SCP idea (deny principals that target a resource outside the org). Statement three is the identity policy a normal app still needs. Label which statement grants access.
3. Read one CloudFormation Guard rule or write the idea of one: deny a security group resource whose ingress CIDR is `0.0.0.0/0` and whose port is 22. You should be able to say this belongs in the pipeline, and a Config rule belongs on the running account, and both can exist.
4. In a personal sandbox organization only: open Organizations and confirm which policy types are enabled. Do not detach `FullAWSAccess`. If you are not sure you are in a sandbox, skip the console and keep the paper.

## Traps

- Enabling an SCP type and then removing the default full-access policy without a replacement allow denies the member accounts.
- Guardrails do not protect workloads that run in the management account.
- Control Tower drift is a real operational problem. The exam answer is to manage accounts through the landing zone, not to fight its SCPs with local changes and then wonder why they reverted.
- Firewall Manager is not a WAF. It distributes WAF, Shield Advanced, security group, DNS Firewall, and Network Firewall policies. Someone still writes the rule group.
- RAM does not replace a cross-account role. Sharing a subnet lets you launch into it. It does not let the other account administer your IAM.
- Service Catalog launch constraints are how you keep the user from needing `ec2:*` just to start an approved instance.
- A Well-Architected review is not a control. A high-risk finding with no Config rule behind it will still be there next quarter.
- AI opt-out policies are organization policies. An IAM deny of `bedrock:*` is a different requirement and a blunt one.

## Check yourself

1. Member account admins must be unable to disable CloudTrail or leave `eu-west-1` and `us-east-1`. Which policy type?
2. A public bucket policy must fail even when the account admin is the one who writes it, and the caller is an internet user. Which policy type?
3. Every new VPC must keep a public-access block in force, including when the service adds new settings. The stem warns that API-name denies go stale. Which policy type?
4. An auditor wants AWS's SOC report and, separately, proof that your EBS volumes are encrypted. Which two services?
5. New accounts should arrive with a trail, GuardDuty, and a baseline VPC, without a person clicking through the console. You already run Control Tower. What do you extend?

<details>
<summary>Answers</summary>

1. An SCP on the workload OU. CloudTrail's own delivery continues because service-linked roles are outside SCPs. Your deny should name the actions administrators use to stop or delete a trail, and you still want the trail bucket locked in the log account so a local admin cannot delete the copies.
2. An RCP on S3 that denies principals outside the organization. A bucket policy cannot outrank that deny. Block Public Access is a strong companion and is account-level. The stem's "even the account admin" points at the organization guardrail, because that admin can also turn Block Public Access off unless something above the account forbids the result.
3. A declarative policy. An SCP that lists today's API actions is the design the stem just said will go stale.
4. Artifact for the SOC report. Audit Manager, fed by Config rules, for evidence that your volumes are encrypted.
5. Account Factory and Control Tower controls, plus a StackSet or a custom baseline for anything Control Tower does not already land. You do not invent a parallel account-vending tool beside the landing zone you already have.

</details>
