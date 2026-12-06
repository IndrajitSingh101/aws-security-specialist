# Domain 2 — Incident Response (14%)

This domain starts where detection ends. You already have, or should have, a finding. The questions are about being ready, limiting damage, keeping evidence, and learning what happened. The exam will not ask you to write an exploit. It will ask you which AWS action contains an incident without destroying the record of it.

## Be ready before the page

A response plan names who is paged, which account they assume a role in, and which runbook runs. The AWS pieces the outline calls out:

| Piece | Role in the plan |
| --- | --- |
| A dedicated security account and a break-glass role | Responders are not using the application account's daily admin. The role is MFA-gated, alarmed on assumption, and allowed to isolate and snapshot. |
| Systems Manager OpsCenter | The place a finding becomes an ops item with the runbook next to it. |
| SSM Automation runbooks and Step Functions | Repeatable isolation, snapshot, key disable, and ticket steps. Humans still decide when the stem says the action is destructive. |
| Pre-deployed tools | GuardDuty, the organization trail, flow logs, and a forensic role already exist. Turning them on during the incident is the failure mode. |
| Shield Advanced and a contact list | DDoS response is arranged before the flood. The runbook includes who may engage the response team. |
| AWS Fault Injection Service | You test that a runbook and an alarm work by injecting failure, on a schedule, in a non-production scope you control. |
| Resilience Hub | You check that the recovery objectives you wrote down match the architecture. |
| Application Recovery Controller | Regional failover that you have practiced, when the incident is availability rather than intrusion. |
| Least privilege on the application roles | The blast radius of a stolen instance role is the identity policy you approved last quarter. Preparation is that policy. |

Backups are a response control. A vault in another account, locked in compliance mode, is what you restore from when the production account is the attacker. Practice the restore. An untested backup is a document.

Automated Forensics Orchestrator for Amazon EC2 is the AWS-published automation for capturing evidence from EC2 (isolating and collecting disk and memory artifacts through a runbook). Know it as the "capture evidence from the instance in a repeatable way" option. Know what it is not: it does not decide containment for you, and it does not replace CloudTrail.

## During the event

Order the work. Ordering questions on this exam give no partial credit.

1. **Confirm the finding is real enough to act.** GuardDuty and Security Hub give you a resource and a type. CloudTrail and flow logs tell you whether the activity continued. Do not spend an hour debating a critical finding before you contain it, and do not isolate a fleet because of a sample finding.
2. **Contain.** Stop the bleeding in the way that preserves evidence.
3. **Preserve.** Snapshot, copy logs out, record the time.
4. **Eradicate.** Remove the path the attacker used.
5. **Recover.** Launch from a known image, restore clean data, rotate credentials.
6. **Find the cause** with Detective and the logs, then change the control that would have made the event small.

Containment actions by resource:

| Compromised thing | Do this | Avoid this |
| --- | --- | --- |
| EC2 instance | Change the security group to one with no inbound and no outbound, or apply a NACL that isolates the subnet. Detach the instance from any autoscaling group so it is not replaced and the new one is not healthy-checked into the fleet. Snapshot the volumes. Then stop or hibernate if you must freeze disk state. | Terminate first. You lose the disk. Do not open an internet path "so the analyst can SSH in". Use Session Manager from the security account if you need a shell, after isolation from everything else. |
| Instance role credentials | The credentials are temporary. Remove or replace the instance profile, tighten the role, and require IMDSv2. Look in CloudTrail for what those credentials called. A deny on `aws:TokenIssueTime` before the incident cuts off sessions that were already issued. | Deleting the instance and assuming the calls will stop. Anything already issued can keep working until it expires or you deny it. |
| IAM access key | Deactivate the key. Do not delete it until you have the CloudTrail history you need. Create a new key for the human only if a role is somehow impossible. Attach an explicit deny for sessions issued before the containment time. | Rotating by creating a second active key and leaving both enabled. |
| Federated role session | Put a deny on the role for the incident window, or attach a policy that denies tokens issued before containment. Remove the permission set assignment if the person is the problem. | Deleting the account in the IdP and walking away before the AWS session expires. |
| S3 objects or a trail at risk of deletion | If Object Lock is already on, you are in good shape. If it is not, copy the logs to the security account immediately, then restrict the bucket. You cannot turn back time and apply a lock to a version that was overwritten. | Investigating for a day in the same account the attacker administers. |
| KMS key in use by an attacker | Disable the key if you accept that ciphertext becomes unreadable until you re-enable it. Prefer a key policy that removes the attacker's principal when the data must stay online for everyone else. | Scheduling key deletion as a first step. There is a waiting period, and it is the wrong lever for a live caller. |
| A member account that is fully owned by the attacker | An SCP from the organization, applied to that account, can deny everything except the security team's role. The management account is how you still have power. | Trying to win a race inside the member account using credentials the attacker can also reset. |
| Ransomware on data | Isolate, then restore from the vault in the other account. Do not pay and do not clean the live copy in place and call it recovered. | Restoring a backup that the same principal can encrypt again, into the same account, with the same role. |

Network containment is a security group or a NACL or a route change. A WAF rule contains an HTTP abuse pattern. Shield Advanced contains a DDoS at the edge, with the response team. Pick the layer the attack is actually on.

## After containment

Search across accounts with the time window from the finding. Detective builds a graph from CloudTrail, VPC flow logs, and GuardDuty so you can ask which other resources this principal touched. Athena or CloudTrail Lake answers a specific query Detective is not aimed at. Security Hub tells you whether the same finding type exists elsewhere.

Root cause is a control failure, not a hostname. Write it as: the instance role could read every bucket, IMDSv1 was enabled, and the app had an SSRF bug. The follow-up is IMDSv2, a smaller role, and a patch. "We terminated the instance" is containment, not a cause.

Test the plan when nothing is on fire. Fault Injection Service, a game day that assumes a role and runs the isolation runbook in a lab account, and a restore test from the locked vault are all in scope. Resilience Hub is how you argue the recovery design matches the RTO someone wrote in a slide.

## Hands-on

Paper first, then one cheap drill.

1. Write a six-step card for a GuardDuty finding `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`. Include the CloudTrail lookup, the security group change, the instance profile, the snapshot, and the IMDSv2 fix. Time yourself to ten minutes.
2. In the sandbox, create a security group `scs-lab-quarantine` with no rules. Do not attach it to anything you need. Read the API call you would make to replace an instance's groups (`ModifyInstanceAttribute` or the ENI call). You are rehearsing the name of the action so an ordering question feels familiar.
3. On paper, draft the SCP you would attach to a single member account during an account takeover: deny all actions except those by the security response role. Note that this SCP does not constrain service-linked roles, and it does not help if the attacker is in the management account. That second sentence is why the management account has no workloads and no daily users.
4. List the evidence you would copy within the first hour: the relevant CloudTrail slice, flow logs, the EBS snapshot ids, the GuardDuty finding JSON, and a screen of current security group rules. Say where it lands (the security account bucket with Object Lock).

## Traps

- Terminate is not step one.
- Deactivate a key before you delete it. You want the id stable while you search.
- A new access key does not invalidate a role session. Different credential, different control.
- GuardDuty is not the tool you "respond" with. It is the input. Systems Manager, security groups, IAM denies, and Backup are the response.
- Detective does not capture disk. It explains activity AWS already logged.
- Fault Injection Service is for practice. It is not how you stop an attacker.
- Isolating an instance by removing it from DNS and leaving the security group open to the world does not contain it.
- Restoring a backup over the evidence volume before you snapshot it ends the investigation.

## Check yourself

Put these in order for a suspected compromised instance that is still in an autoscaling group: snapshot volumes, terminate, detach from the autoscaling group, apply a quarantine security group, rotate the application secrets the role could read.

Which two of the following preserve evidence of an access-key incident: deactivate the key, delete the IAM user, export the CloudTrail events for that access key id, create a second access key and leave the first active?

<details>
<summary>Answers</summary>

Order: apply the quarantine security group, detach from the autoscaling group, snapshot the volumes, rotate the secrets the role could read, and only then consider terminate. Terminating before the snapshot throws away the disk. Detaching from the group stops the group from launching a replacement that registers as healthy while you are still investigating, and stops a scale-in from killing the instance under you. Secret rotation can start as soon as the role's reach is contained. If you can only pick a sequence the stem allows, containment and snapshot come before terminate.

Evidence: deactivate the key, and export the CloudTrail events for that key id. Deleting the user makes the timeline harder and is not required to stop the key. A second active key continues the exposure.

</details>
