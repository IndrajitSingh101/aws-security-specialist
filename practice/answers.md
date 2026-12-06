# Scenario answers

Read [scenarios.md](scenarios.md) first. The value is the constraint you name, not the letter.

## 1

**B.** Unencrypted reads work, so S3 authorization is already in place. SSE-KMS adds a second authorization against the key in account B. An identity allow of `kms:Decrypt` in account A does not convince a key whose policy never trusted account A. An SCP cannot grant the missing key access. Service-linked roles are not a bypass you choose for an application.

## 2

**B.** `AdministratorAccess` is a grant. An SCP is a ceiling. A deny, or a missing allow after `FullAWSAccess` was replaced, produces exactly this symptom. There is no boundary in the stem. SCPs do apply to ordinary roles in member accounts. They do not apply to the management account, which is a distractor here because the role is in a member account.

## 3

**B.** This is the delegation pattern: the developer can create roles only when the permissions boundary is attached, and cannot remove it. The boundary omits IAM administration, so even a role they attach `AdministratorAccess` to cannot grow past the boundary. An SCP does not grant. The management account is the wrong place to put developers. An RCP does not grant `iam:PassRole`.

## 4

**B.** `sts:ExternalId` on the trust policy is the confused-deputy control for a vendor account. You cannot attach an SCP to someone else's organization. A source IP is brittle and is not the control AWS documents for this relationship. A long-lived presigned URL is a broader exposure, not a trust constraint.

## 5

**B.** Workforce scale, an external IdP, and several accounts is IAM Identity Center. Per-account IAM users do not scale and invite access keys. A shared user has no attribution. Cognito is for your application's customers, not for your employees' access to the console.

## 6

**B.** The device must receive temporary AWS credentials, which is an identity pool. The user pool is what proves the player is signed in. A token from a user pool is not an S3 credential. A public bucket with a secret prefix is not a control.

## 7

**A.** Roles Anywhere exists for this sentence: outside AWS, certificate from your CA, temporary role credentials. Keys in the image are the problem. Cognito is the wrong identity. You do not peer a network "to a bucket".

## 8

**A.** ABAC matches tags on read, and a deny on retagging closes the obvious bypass. Groups are not a per-object mechanism. An SCP allow of `s3:*` does not scope teams. Separate accounts can isolate data and are sometimes right, but the stem asked for one permission set and tags, which ABAC answers.

## 9

**B.** Anonymous callers are outside the organization. An RCP is evaluated against the resource and can explicitly deny them even when the bucket policy allows `*`. An SCP does not apply to those callers. Macie and SSE-S3 do not block reads.

## 10

**B.** The session policy intersects the identity policy. Delete is not in the session policy. Nothing else grants it. Session policies are not advisory. Being in the management account would matter for an SCP, and there is no SCP in the stem.

## 11

**B.** The signature does not freeze the signer's authorization. When the role loses `GetObject`, the URL stops working. That is what you want when you are revoking access.

## 12

**B.** A service principal is constrained with `aws:SourceArn` and `aws:SourceAccount`. External id is the vendor-account pattern. MFA is not something CloudTrail can satisfy. Region alone does not pin the trail.

## 13

**B.** If the goal is to block assumption, the condition goes on the trust policy. An identity-policy condition applies to calls made with the resulting credentials, which is too late and is easy to miss when the session was created without MFA. An SCP allow does not grant MFA. Cognito is not how you protect a break-glass IAM role.

## 14

**B.** Default encryption fills in a key when the client is silent. A client who names SSE-S3 is not silent, and the upload is stored that way unless a deny rejects the header. Inspector and Shield do not govern object encryption.

## 15

**C.** "Material stays in our data center and operations happen there" is an external key store. Imported material is uploaded into KMS and used there. A normal customer managed key is generated in KMS. SSE-C plus email is not an operating model.

## 16

**B.** You reimport the same bytes. Automatic rotation does not recreate imported material, and it is not available as the automatic yearly rotation used by generated keys. AWS does not keep a private spare of imported material for you. You cannot flip existing ciphertext to SSE-S3 without the key.

## 17

**C.** Compliance mode is the lock root cannot remove during the retention period. Governance mode can be bypassed by a privileged principal, so it fails the stem. Versioning can be undone by deleting versions. Log-file validation shows tampering. It does not stop deletion. The copy has to live where the application account's credentials cannot delete it.

## 18

**B.** HTTP abuse is WAF, including a rate-based rule and managed rules. Volumetric DDoS with the response team is Shield Advanced. CloudFront is the global place to attach both, and the origin should not be directly reachable. Network Firewall does not see the internet users' HTTP before it hits the edge. GuardDuty and Macie do not block the flood. Shield Standard does not include the response team and cost protection.

## 19

**B.** Session Manager does not need inbound SSH. A private subnet with no NAT and no SSM interface endpoints has no path for the agent to register. Instance Connect is a different feature and still is not the answer when the stem is Session Manager.

## 20

**B.** The security group is stateful, so it is not the missing return rule. The NACL allows the request in and then drops the response because ephemeral ports are not allowed outbound. That matches "works from subnet A, times out from subnet B" when the NACL is the thing that differs.

## 21

**B.** Inspection follows the route. A direct route to a NAT skips the third VPC entirely. Flow logs and NACLs do not become an inspection firewall because you enable them. Security group sharing is not the constraint in the stem.

## 22

**B.** Runtime behavior and a known malicious destination are GuardDuty. A CVE on the software inventory is Inspector. Macie is sensitive data. Config is configuration. Trusted Advisor is not the CVE scanner you operate as a vulnerability program.

## 23

**B.** An organization trail's management events show control-plane calls such as `PutBucketPolicy` or, depending on the call, service API activity that is not object data. Object reads are data events and are off until you add them. Macie finding the data does not identify every reader. There is no NACL on a bucket.

## 24

1. Apply a quarantine security group and remove routes that let the instance initiate connections.
2. Detach the instance from the autoscaling group.
3. Snapshot the EBS volumes.
4. Require IMDSv2 on the launch template and tighten the instance role.
5. Terminate the instance only after the snapshot exists and you no longer need the live box.

Quarantine first so the stolen session and the instance stop being useful. Detach so the group does not replace or terminate the instance under you. Snapshot before any destroy. Fix the template so the replacement is not born with the same flaw. Terminate is last among these steps, and only when you are done with the evidence on disk.

## 25

1. Artifact.
2. Audit Manager.
3. SCP.
4. RCP.
5. IAM Identity Center.
6. AWS Private CA.

If you swapped Artifact and Audit Manager, remember: Artifact is AWS's paperwork, Audit Manager is yours. If you swapped SCP and RCP, remember: SCP follows the principal in your account, RCP follows the resource when the caller may not be in your account at all.

## 26

**A.** Fault Injection Service is how you practice failure and response in a controlled scope. Detective investigates. It does not quarantine. Macie classifies data. Artifact stores compliance reports.

## 27

**B.** A landing zone you already operate is the vending path. A wiki will be skipped, and hand-made SCPs will fight Control Tower. Workloads do not go in the management account. Consolidated billing removes the guardrails instead of fixing the process.

## 28

**B.** `kms:ViaService` binds key use to Secrets Manager. A direct `kms:Decrypt` on the application role is the bypass. Deleting the key is an outage. Block Public Access and presigned URLs are not secret-manager controls.
