# Mixed scenarios

Answer on paper before you open [answers.md](answers.md). Write the constraint, the option you reject, and the option you keep. For ordering items, write the full sequence. These are original study items in the style of the exam, not a copy of any official form.

Time box: 24 items in about 70 minutes on 20 December and 22 December together. That is slower than the real exam on purpose. You are writing the trace.

## 1

A role in account A can `GetObject` on unencrypted objects in an account B bucket. Objects encrypted with a customer managed key in account B return access denied. The role's identity policy allows `s3:GetObject` and `kms:Decrypt` on `*`. The bucket policy allows the role. What do you change?

- A. Turn on S3 default encryption in account B.
- B. Add the account A role to the key policy in account B, or add a grant, and keep `kms:Decrypt` in account A.
- C. Add `s3:GetObject` to an SCP on account A.
- D. Make the role a service-linked role so the key policy is skipped.

## 2

A member-account role has `AdministratorAccess`. `ec2:RunInstances` fails. A permissions boundary is not attached. CloudTrail shows `AccessDenied`. The organization uses SCPs. Which explanation fits?

- A. `AdministratorAccess` does not include EC2.
- B. An SCP on the account or OU does not allow `ec2:RunInstances`, or it explicitly denies it.
- C. SCPs do not apply to roles, so the managed policy must be corrupt.
- D. The management account must assume the role first.

## 3

Developers must create IAM roles for their apps. They must not be able to create a role that can administer IAM. Which design matches?

- A. Give the developers `AdministratorAccess` and review CloudTrail weekly.
- B. Give the developers `iam:CreateRole` and `iam:AttachRolePolicy`, with a condition that `iam:PermissionsBoundary` equals a boundary that omits IAM administration, and deny deletion of that boundary.
- C. Put the developers in the management account so an SCP can grant them IAM.
- D. Use an RCP to grant `iam:PassRole`.

## 4

A vendor's AWS account assumes a role in yours to read one bucket. You have many customers of that vendor, and you want to prevent the vendor from being tricked into using your role for a different customer. What do you require?

- A. `aws:SourceIp` of the vendor's office on the bucket policy.
- B. `sts:ExternalId` on the role trust, with a value unique to your relationship.
- C. An SCP in the vendor's organization.
- D. A presigned URL that lasts 36 hours.

## 5

Four thousand employees in Microsoft Entra ID need console access to a handful of accounts, with permissions that differ by team. Which design fits?

- A. One IAM user per employee, with access keys, in each account.
- B. IAM Identity Center connected to Entra ID, permission sets assigned by group, and ABAC policies using the team attribute.
- C. A shared IAM user posted in the team channel.
- D. Cognito user pools in each account.

## 6

A mobile game must let a signed-in player upload screenshots to a prefix in S3 from the device. The game backend does not proxy the upload. What do you use?

- A. A user pool only. Put the bucket name in the token.
- B. A user pool for sign-in and an identity pool that assumes a role limited to that player's prefix.
- C. IAM users created by the app on each install.
- D. A bucket policy with principal `*` and a secret prefix.

## 7

A factory has servers that are not in AWS and cannot be given long-term access keys. They must call S3. The company already runs a private CA. What do you deploy?

- A. IAM Roles Anywhere with a trust anchor for that CA, and a role limited to the bucket.
- B. An IAM user whose keys are baked into the image.
- C. Cognito identity pools on each server.
- D. VPC peering from the factory to the bucket.

## 8

The same permission set is assigned to every team. Each team must read only the objects tagged with their team. Team members must not be able to retag an object to steal it. Which pair of statements belongs in the design?

- A. Allow `s3:GetObject` when the principal tag equals the resource tag. Deny `s3:PutObjectTagging` except for a tag administrator.
- B. One IAM group per object.
- C. An SCP that allows `s3:*` on `*`.
- D. Separate AWS accounts are the only AWS feature that can do this, so ABAC is out of scope.

## 9

An account admin attaches a bucket policy allowing `s3:GetObject` to `*`. Block Public Access is off. Anonymous requests still fail. The organization attached a policy that denies S3 actions when the principal's organization id is not the company's, with an exemption for AWS service principals. Why do anonymous reads fail, and which policy is it?

- A. They fail because of an SCP, which always applies to anonymous users.
- B. They fail because of an RCP on the bucket's account. SCPs do not govern anonymous principals outside the organization. The RCP does govern the resource.
- C. They fail because Macie is enabled.
- D. They fail because SSE-S3 is on.

## 10

A pipeline assumes a role and passes a session policy that allows only `s3:PutObject` on one prefix. The role's identity policy allows full S3. The pipeline then tries `s3:DeleteObject` on that prefix. What happens?

- A. Delete succeeds because the role policy is broader.
- B. Delete is denied because the session policy does not allow it, and there is no resource-policy grant making up the difference.
- C. Delete succeeds because session policies are advisory.
- D. Delete succeeds if the caller is in the management account.

## 11

An application signs S3 URLs so customers can download a file for ten minutes. Security removes `s3:GetObject` from the signing role. Old URLs that have not reached their expiry start failing. Is that expected?

- A. No. A presigned URL is an independent credential that survives later policy changes.
- B. Yes. The URL is evaluated with the signer's permissions at request time.
- C. No. Presigned URLs are only invalid after the bucket is deleted.
- D. Yes, but only when the object is unencrypted.

## 12

You are writing a trust policy. The role will be assumed by CloudTrail so the trail can deliver logs. You want to prevent a different trail from using it. Which conditions belong?

- A. `sts:ExternalId`.
- B. `aws:SourceArn` of the trail and `aws:SourceAccount`.
- C. `aws:MultiFactorAuthPresent`.
- D. `aws:RequestedRegion` only.

## 13

Where should `aws:MultiFactorAuthPresent` go if contractors must not be able to assume a break-glass role without MFA?

- A. On the role's identity policy only. Assumption is not the concern.
- B. On the role's trust policy, so assumption itself requires MFA.
- C. On an SCP allow statement. The allow grants MFA.
- D. In a Cognito user pool used for the AWS console of the management account.

## 14

A bucket's default encryption is a customer managed key. A developer uploads with `--server-side-encryption AES256` and the upload succeeds. The security team wants that upload to be rejected. What do you add?

- A. Nothing. Default encryption already rewrites the request to KMS.
- B. A bucket policy that denies `s3:PutObject` unless the encryption header is `aws:kms` and the key id is the required key.
- C. An Inspector rule on the bucket.
- D. Shield Advanced.

## 15

A company must keep key material in a key manager running in its own data center. AWS services must use that material. Operations accept higher latency and the loss of the KMS availability SLA. What do they configure?

- A. A customer managed key with origin `AWS_KMS` and automatic rotation.
- B. Imported key material into a standard KMS key.
- C. An external key store, with the external manager performing the cryptographic operations.
- D. SSE-C with the key emailed to the application team.

## 16

Imported key material was deleted from a customer managed key after an incident. The team still has the original file offline. The objects are SSE-KMS with that key. How do they read the objects again?

- A. Turn on automatic rotation. KMS will recreate the same bytes.
- B. Reimport the same key material into the key.
- C. Open a support case to recover material AWS generates a copy of. AWS retains durability for imported material equal to generated material.
- D. Change the objects to SSE-S3 without the key.

## 17

Security logs must be impossible to delete for one year, including by the root user of the log account. A second copy must survive compromise of the application account. What do you use?

- A. Versioning in the application account.
- B. Object Lock in governance mode in the application account.
- C. Object Lock in compliance mode on the log-account bucket, and a replication or backup copy that the application account cannot administer.
- D. CloudTrail log-file validation only.

## 18

A global HTTPS application is being abused by HTTP floods and is also the target of a large volumetric DDoS. The company wants managed rules, a rate-based rule, and the AWS DDoS response team. What do you attach, and to what?

- A. Network Firewall on the private subnets, and a NACL deny.
- B. WAF and Shield Advanced on a CloudFront distribution in front of the origin, with the origin restricted to CloudFront.
- C. GuardDuty and Macie on the ALB.
- D. Shield Standard only. It includes the response team.

## 19

An instance in a private subnet with no NAT gateway cannot open a Session Manager session. Its security group allows no inbound ports. The instance profile includes the SSM core permissions. What is the most likely missing piece?

- A. An inbound rule for port 22.
- B. Interface VPC endpoints for SSM, or a NAT path, plus security groups that allow the instance to reach them on 443.
- C. A bastion host with a shared SSH key.
- D. EC2 Instance Connect on port 443.

## 20

Clients can connect to an instance on port 443 from subnet A and time out from subnet B. Both subnets share the instance's security group, which allows 443 from the VPC CIDR. Subnet B's NACL allows inbound 443 from the VPC and has a default deny. Outbound on that NACL allows only port 443. What is wrong?

- A. The security group needs an egress rule for ephemeral ports. Security groups are stateless.
- B. The NACL is stateless and the return traffic to the client uses ephemeral ports, which the outbound rules do not allow.
- C. Port 443 must be allowed in Shield.
- D. The instance role is missing `ec2:AuthorizeSecurityGroupIngress`.

## 21

Two application VPCs must talk to each other and to the internet, and security wants to inspect east-west and egress traffic. A firewall appliance is deployed in a third VPC, but spoke route tables send traffic directly to a NAT gateway. What is the defect?

- A. Security groups cannot be shared, so inspection is impossible.
- B. The packets never traverse the firewall. Routes, typically through a Transit Gateway into the inspection VPC, have to put the firewall on the path.
- C. Enable VPC flow logs. Flow logs block bad domains.
- D. Turn on NACLs. They are stateful inspection.

## 22

A finding says an EC2 instance is making DNS queries associated with cryptocurrency mining. A different console page lists a critical CVE on the same instance. Which services fit those two sentences?

- A. Both are Macie.
- B. The mining behavior is GuardDuty. The CVE is Inspector.
- C. Both are Config.
- D. The CVE is GuardDuty. The mining is Trusted Advisor.

## 23

The organization trail shows `PutObject` calls and does not show `GetObject` calls on a bucket that stores personal data. Macie has reported sensitive data in the bucket. Investigators need the identity of every reader. What do you add?

- A. Nothing. Management events include object reads.
- B. CloudTrail data events for that bucket's object-level reads.
- C. A NACL on the bucket.
- D. Shield Advanced logging.

## 24 — ordering

A GuardDuty finding reports credentials from an EC2 instance role being used outside AWS. The instance is in an autoscaling group. Put the first actions in order. Use only these steps:

- Snapshot the EBS volumes.
- Terminate the instance.
- Apply a quarantine security group and remove routes that allow the instance to initiate connections.
- Detach the instance from the autoscaling group.
- Require IMDSv2 on the replacement launch template and tighten the instance role.

## 25 — matching

Match each need to one service. Use each service once.

Needs:

1. AWS's own SOC 2 report for the auditor.
2. Ongoing evidence that your accounts encrypt volumes and that trails are on.
3. Block `iam:CreateUser` in every workload account.
4. Keep a member-account bucket from being read by a principal outside the organization, even if the bucket policy allows it.
5. Employees in Okta receive a role session in three accounts.
6. Private certificates for internal service TLS.

Services: Artifact, Audit Manager, SCP, RCP, IAM Identity Center, AWS Private CA.

## 26

A responder has a critical finding and wants to practice the isolation runbook every month in a lab account. Which service fits the practice, as opposed to the live containment?

- A. AWS Fault Injection Service, aimed at the lab.
- B. Amazon Detective, which quarantines instances.
- C. Amazon Macie, which rotates keys.
- D. AWS Artifact.

## 27

The company runs Control Tower. A team proposes a wiki page that tells every new account owner to create a trail, enable GuardDuty, and attach a local SCP by hand. What do you tell them?

- A. Accept the wiki. Control Tower cannot vend accounts.
- B. Put the baseline in Account Factory and Control Tower controls, and deploy anything extra with StackSets. Local click-paths will drift, and local SCPs are not how this landing zone is operated.
- C. Move the workloads into the management account so one SCP is enough.
- D. Replace Control Tower with consolidated billing.

## 28

An application role can read a secret through Secrets Manager. The same role can also call `kms:Decrypt` on the key directly. Security wants decrypt to succeed only when Secrets Manager is the caller on the application's behalf. What do you change?

- A. Delete the key.
- B. Add a key policy condition so decrypt is allowed only with `kms:ViaService` set to Secrets Manager in that Region, and stop granting the application role a direct decrypt that bypasses that path.
- C. Turn on S3 Block Public Access.
- D. Use a presigned URL for the secret.
