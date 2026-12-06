# Domain 4 — Identity and Access Management (20%)

This is the largest scored domain, and pieces of it decide questions filed under data protection and governance. The task list is short on purpose:

- Design authentication for people, applications, and machines.
- Issue temporary credentials.
- Design authorization: policies, ABAC, RBAC, cross-account access.
- Find out why a call was denied, and remove access that was granted by accident.

The skill underneath all of that is policy evaluation. Learn it until you can trace a request on paper.

Primary references while you study:

- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Resource control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)

## 1. Who is calling?

Pick the identity from the requirement, not from habit.

| Caller | Use | Long-term credentials |
| --- | --- | --- |
| Employee who needs AWS accounts or a console | IAM Identity Center permission set | None in the member account. The permission set creates a role. The user authenticates at the identity source. |
| Employee, one account, no organization | IAM user, or a role assumed by an IdP | An IAM user has a password and possibly access keys. Prefer a role. |
| Customer of your application | Cognito user pool | The user has a password or a social login in Cognito, not an IAM user. |
| Application that must call AWS APIs on behalf of that customer | Cognito identity pool in front of the user pool | The identity pool vends temporary role credentials. |
| EC2, ECS task, Lambda, SageMaker, Step Functions | Service role, execution role, or instance profile | Temporary credentials from the instance metadata or the runtime. |
| Server in a data center that must call AWS | IAM Roles Anywhere, with an X.509 certificate | The certificate is the credential. AWS vends a role session. |
| Another AWS account | Cross-account role assumption | The caller uses their own credentials to call `sts:AssumeRole`. |
| AWS service performing a task in your account | Service-linked role | AWS creates it. You cannot attach a boundary to it. SCPs and RCPs do not restrict it. |
| Partner product that assumes a role in your account | Role with `sts:ExternalId` | The partner uses their AWS identity plus the external id you issued. |
| Anonymous internet client reading an object | Resource policy, or a presigned URL created by someone who already has access | A presigned URL is not a new principal. It is a capability for the signer's permissions. |

IAM groups exist to attach policies to users. Groups cannot be principals in a trust policy, and they cannot be nested. When the stem says "scale to thousands of employees", the group of IAM users is the option to drop. Identity Center is the workforce answer.

### Identity Center, in the shape the exam uses

- You connect an identity source: the Identity Center directory, Active Directory, or an external IdP through SAML or OIDC.
- A permission set is a template. Assigning it to a user or group in an account creates an IAM role in that account, named like `AWSReservedSSO_PermissionSetName_...`.
- CloudTrail shows that role session, not "the Okta user" as an IAM user. The username appears in the session name.
- SCPs and RCPs still apply to those sessions.
- ABAC works by passing attributes from the IdP into session tags, then writing policies on `aws:PrincipalTag`.
- Put the Identity Center delegated administrator in a member account. Keep the management account free of daily administration.

Troubleshooting Identity Center is usually one of: the permission set does not include the action, an SCP denies it, the assignment is in the wrong account, or attributes used for ABAC are not being passed through as tags.

### Cognito, user pool versus identity pool

These get swapped in bad practice questions. Keep them apart.

- A **user pool** authenticates people and issues tokens (OIDC). Use it when the app needs accounts, MFA, and an API, and the app itself holds the AWS permissions.
- An **identity pool** exchanges a token, or an anonymous identity, for temporary AWS credentials tied to an IAM role. Use it when the mobile or web client must call AWS APIs directly.
- Social sign-in that must end in an S3 prefix per user is an identity pool, often with a user pool as the authentication provider, plus a role mapping or a policy that uses the identity id in the object key.
- If the stem never says the client calls AWS, do not add an identity pool.

### Directory Service

- AWS Managed Microsoft AD when you need a real AD in AWS, including trusts to on-premises AD.
- AD Connector when AWS should authenticate against existing AD and you do not want directory data copied into AWS.
- Simple AD is the small Samba option. It does not support trusts to on-premises AD. If the stem says "trust", Simple AD is done.

### IAM Roles Anywhere

Workloads outside AWS present a certificate from a trust anchor (AWS Private CA or your own CA). Roles Anywhere returns temporary credentials for an IAM role. The role trust names `rolesanywhere.amazonaws.com` and should constrain the certificate subject and the trust anchor ARN. This is the answer when the stem complains about access keys on servers that cannot run an AWS SDK credential provider against an instance profile.

### Verified Permissions

Cedar policies that authorize actions inside your application ("can this user approve this invoice?"). It does not replace IAM for `s3:GetObject` or `ec2:StartInstances`. When both appear, IAM decides whether AWS will perform the API, and Verified Permissions decides whether your app will attempt it.

## 2. Temporary credentials

| API | Who calls it | What you must remember |
| --- | --- | --- |
| `AssumeRole` | An IAM principal that is trusted by the role | Duration is from 15 minutes up to the role's maximum session duration (1–12 hours). Default maximum is 1 hour. |
| `AssumeRoleWithSAML` | A SAML IdP, no AWS keys on the user | Trust policy principal is the SAML provider. MFA and attributes come from the assertion. |
| `AssumeRoleWithWebIdentity` | An OIDC provider, including a mobile app | Same idea with a web identity token. Cognito can hide this call. |
| `GetSessionToken` | An IAM user (or root) who already has keys | Adds MFA to the session when you pass the token. These credentials cannot call IAM API operations. Use this when the identity policy requires `aws:MultiFactorAuthPresent`. |
| `GetFederationToken` | An IAM user minting a restricted session for an app | You can pass a session policy. Duration up to 36 hours. Cannot be used to call IAM APIs. |
| `AssumeRoot` | A principal in the management account or the delegated root administrator | Short task-scoped root session on a member account (minutes, not a working day). Used to delete root credentials or to remove a bucket or queue policy that locked everyone out. The caller needs `sts:AssumeRoot`. You do not sign in as the member root. |

Role chaining means a role session calls `AssumeRole` again. The new session is limited to one hour even if the target role allows twelve. A design that needs a twelve-hour session for a workload should assume the target role directly, not through a hop.

Passing a session policy or a managed session policy on `AssumeRole` intersects with the role's identity policies. It can only reduce what the role can do. It cannot give the session an action the role does not have. See the evaluation section for how that interacts with resource policies.

Presigned URLs are temporary credentials in URL form:

- The signer must be allowed to perform the operation at the time of the request, not only at the time of signing.
- If you remove the signer's permission or the session expires, the URL fails.
- The URL does not bypass a bucket policy, an RCP, Block Public Access, or a `aws:SecureTransport` deny. An HTTP presigned URL fails a TLS requirement.
- Expiry of a SigV4 presigned URL is limited by the session that signed it when the signer is a role.

## 3. The policy types you will see together

| Policy | Attached to | Grants access? | Typical exam job |
| --- | --- | --- | --- |
| Identity-based | User, group, role | Yes | The permission you meant to give. |
| Resource-based | Bucket, key, queue, role trust, and others | Yes | Cross-account access, or a same-account allow with no identity allow. The trust policy is the resource policy of a role. |
| Permissions boundary | User or role | No | Maximum for that principal's identity-based policies. Delegation: a junior admin can create users only inside a boundary. |
| Session policy | One STS session | No | Shrink a role for this one assumption. |
| SCP | OU or account, principal-centric | No | Maximum for principals in member accounts. |
| RCP | OU or account, resource-centric | No | Maximum for resources in member accounts, including callers from outside the organization. |
| VPC endpoint policy | The endpoint | No | Maximum for API calls that travel through that endpoint. |
| Declarative policy | OU or account | No | The service stays in a configuration. This is not an IAM allow/deny. Covered in governance, but it shows up next to SCP answers. |

SCPs and RCPs require all features in the organization, not consolidated billing alone. Both ship with a full-access policy you must leave in place or replace with your own allows. A policy file that contains only `Deny` statements, with the full-access policy detached, produces an implicit deny for everything else. The `Allow` inside an SCP is a ceiling, not a permission.

Neither SCPs nor RCPs apply to service-linked roles. Neither applies to the management account (SCPs skip its principals, RCPs skip its resources). A workload in the management account is outside the guardrail. That is a standing exam reason to keep the management account empty.

RCPs currently cover a subset of services. The ones questions lean on are S3, KMS, STS, Secrets Manager, SQS, and a growing list around them. If a stem says "every AWS service, for principals in our accounts", that is an SCP. If it says "these S3 buckets, including callers who are not in our accounts", that is an RCP.

## 4. Evaluation, the version to memorize

Default is deny.

**Step A. Explicit deny.** If any applicable policy has an explicit `Deny` for the action, the request is denied. That includes identity policies, resource policies, boundaries, session policies, SCPs, RCPs, and endpoint policies.

**Step B. Guardrails must allow.** An SCP that applies to the caller must allow the action. An RCP that applies to the resource must allow the action. An endpoint policy must allow the action when the call uses the endpoint. A missing allow here is a deny. These policies still do not grant the action to the principal.

**Step C. Someone must grant it.**

Same account, after A and B, for an IAM user, or when the resource policy names that caller's role-session ARN:

- the identity path allows it (identity policy, and the boundary if one is attached, and the session policy if one was passed), **or**
- the resource-based policy allows that user or that session ARN.

A missing allow in the boundary or the session policy does not cancel that kind of resource grant. An explicit deny still fails step A.

Same account, when the resource policy names the **role ARN** (this is the usual bucket policy: `arn:aws:iam::account:role/App`):

- the identity path must allow it, **or** the resource policy allows the role and there is no boundary and no session policy in the way.
- A permissions boundary or a session policy that does not include the action **filters this grant**. Naming the role in the bucket policy does not punch through the boundary. Naming the role-session ARN (`arn:aws:sts::account:assumed-role/App/session`) does, because that grant is to the session, not to the role.

Cross-account, after A and B:

- the caller's identity-based policy must allow it, the caller's boundary must allow it, and any session policy must allow it, **and**
- the resource policy in the other account must allow the caller.

The resource account's SCP does not evaluate the foreign principal. The caller's SCP does not evaluate the foreign resource. The resource account's RCP does evaluate the foreign principal, because RCPs are about the resource.

```mermaid
flowchart TD
  start[Authenticated request] --> deny{Explicit deny anywhere that applies?}
  deny -->|yes| no[Deny]
  deny -->|no| guard{SCP, RCP, and endpoint policy allow?}
  guard -->|no| no
  guard -->|yes| acct{Same account?}
  acct -->|yes| orbox[Identity path allows OR resource policy allows the user or the session]
  acct -->|no| andbox[Identity path allows AND resource policy allows]
  orbox --> yes[Allow]
  andbox --> yes
```

The "identity path" means identity policy allow, plus boundary allow when a boundary is attached, plus session-policy allow when a session policy was passed. The diagram's same-account branch is the user and role-session case. When the resource policy names the role ARN and a boundary or session policy is present, use trace 4 instead of the diagram.

### Six traces

Work each one before you read the result.

**Trace 1. Same-account bucket policy only.** Role `App` has no S3 permissions. The bucket policy allows `App` to `s3:GetObject`. No boundary, no SCP, no RCP. Result: allow. The resource policy is a grant.

**Trace 2. Explicit deny wins.** Same as trace 1, and the role also has an identity policy that denies `s3:GetObject`. Result: deny.

**Trace 3. Boundary.** Role `App` has `AdministratorAccess` and a boundary that allows only `s3:GetObject` and `s3:ListBucket`. No resource policy. Result: `GetObject` is allowed, `s3:DeleteBucket` is denied. The managed admin policy never gets to exceed the boundary.

**Trace 4. A boundary filters a grant to the role ARN.** Role `App` has a boundary of `ec2:Describe*` only, and no S3 identity allow. The bucket policy allows the role ARN `arn:aws:iam::111122223333:role/App` to `s3:GetObject`. Same account. Result: deny. The resource policy names the role, so the boundary's missing allow still applies. Change the bucket policy principal to the role-session ARN and the same call is allowed, because a grant to the session is not filtered by the boundary. An explicit deny of `s3:GetObject` in the boundary denies both versions.

**Trace 5. Cross-account.** Account B's bucket policy allows account A's role. Account A's role has no `s3:GetObject` allow. Result: deny. Add the identity allow and it succeeds, unless the object is SSE-KMS, in which case the key policy and `kms:Decrypt` are still missing. That is trace 6.

**Trace 6. KMS.** The object is SSE-KMS. The S3 identity policy and bucket policy both allow `s3:GetObject`. The key policy does not grant the caller, and it does not grant the account root. An IAM policy in the key's account that allows `kms:Decrypt` does nothing, because the key policy never delegated to IAM. Result: S3 returns an access denied that looks like an object problem and is a key problem. Fix the key policy. If the caller is in another account, the key policy must name that external principal or account, and the caller still needs `kms:Decrypt` in their identity policy. KMS grants are the other way to delegate decrypt without widening the key policy to a whole account.

The key-policy statement that makes IAM policies in the same account start working is the one that allows `arn:aws:iam::111122223333:root` to call `kms:*` on the key. That statement does not mean the root user is the only caller. It enables IAM authorization for the account.

### Trust policies

A role has two doors. The trust policy decides who may call `AssumeRole`. The identity policies on the role decide what the session can do after assumption. Both must allow, for different actions.

- Missing `sts:AssumeRole` on the caller, or a trust policy that omits the caller: the assumption fails.
- Trust allows the caller, identity policy on the role is empty: assumption succeeds, every later API fails.
- For SAML and OIDC, the principal in the trust is the provider, and conditions pin the audience and the subject.

MFA belongs on the trust policy when the goal is "this role cannot be assumed without MFA". `aws:MultiFactorAuthPresent` on the role's identity policy is true only if the credentials used for the call were minted with MFA. A console user who assumed the role without MFA, or a pipeline using the role, will not satisfy that condition later. `GetSessionToken` with an MFA code is how an IAM user produces credentials for which the condition is true.

### Confused deputy

Any role that a service or a vendor assumes on your behalf can be aimed at the wrong account if the trust is only "this AWS service" or "this vendor account". Constrain it.

- Vendor account assumes your role: require `sts:ExternalId` equal to a value you generated per customer. The vendor passes it. An attacker who convinces the vendor to point at your role without that id fails the trust.
- AWS service assumes a role to touch your bucket (replication, CloudTrail, logging): require `aws:SourceArn` and `aws:SourceAccount`.
- KMS keys used only by S3: `kms:ViaService` set to the S3 regional endpoint, so a principal cannot call `kms:Decrypt` on stolen ciphertext from somewhere else and still succeed with that key.

## 5. Conditions that decide items

You do not need every condition key. You need the ones that implement a stated requirement.

| Requirement in the stem | Condition |
| --- | --- |
| Only over TLS | `aws:SecureTransport` = `true`, usually as a deny when it is false |
| Only from this VPC endpoint | `aws:SourceVpce` |
| Only from these corporate IPs | `aws:SourceIp`, and remember that requests through a VPC endpoint do not present the instance's private IP as `aws:SourceIp` |
| Only principals in my organization | `aws:PrincipalOrgID` |
| Only resources in my organization | `aws:ResourceOrgID` |
| Only if the caller used MFA | `aws:MultiFactorAuthPresent` |
| ABAC team match | `aws:PrincipalTag/team` equals `aws:ResourceTag/team` |
| Force the creator to tag | `aws:RequestTag/team` and `aws:TagKeys` on the creating action |
| Force a KMS key on upload | `s3:x-amz-server-side-encryption` and the key id header |
| Region fence | `aws:RequestedRegion` |
| Service acting through S3 | `kms:ViaService` |
| Stop a stolen session after a time | `aws:TokenIssueTime` older than the incident time, as a deny |

`StringNotEqualsIfExists` and `Null` show up in real guardrails because some calls omit the key. Read "IfExists" as "enforce this when the key is present". A deny that forgets service principals (`aws:PrincipalIsAWSService`) will break CloudTrail and other services that write to your buckets. The exam may show you that broken RCP and ask why logging stopped.

## 6. ABAC and RBAC

RBAC means named roles per job: `BillingRead`, `AppDeploy`, `IncidentBreakGlass`. It is the right model when jobs are stable and few.

ABAC means the same policy serves many teams, and tags decide the scope. A single role can read objects where the object's `team` tag equals the principal's `team` tag. This is the right model when the stem says hundreds of teams, permission sets are exploding, or Identity Center attributes already carry the team.

ABAC fails in production, and in exam scenarios, when:

- resources are not tagged at creation, because the policy required a match and there is nothing to match,
- principals can retag resources to move them into their own team, because `s3:PutObjectTagging` or the resource's tag APIs were left open,
- the IdP is not configured to pass the attribute into a session tag.

A solid ABAC design tags on create with `aws:RequestTag`, denies tag changes except by a small owner role, and matches `aws:PrincipalTag` to `aws:ResourceTag` on data actions.

IAM paths (`/workload/payments/`) are a different scoping tool. They let you write an admin policy that can manage only roles under a path. Paths are for who can administer which roles. Tags are for which data a role can touch. Do not mix those stories.

## 7. Delegating administration without giving it away

The classic pattern: a dev-admin role may create roles and attach policies, but every role it creates must carry a permissions boundary, and it may not detach that boundary.

The policy that implements this requires, on `iam:CreateUser` and `iam:CreateRole`, a condition that `iam:PermissionsBoundary` equals the boundary ARN, and it denies `iam:DeleteUserPermissionsBoundary` and `iam:DeleteRolePermissionsBoundary`. It also stops the admin from attaching a policy to themselves. The exam shows a version with one of those statements missing and asks how the admin escaped.

The boundary is the ceiling for the new principal. The identity policy is what they actually get. Both attach. Neither replaces the other.

## 8. Finding and fixing access

| Tool | What it is for | What it will not tell you |
| --- | --- | --- |
| CloudTrail event with `errorCode` of `AccessDenied` or `Client.UnauthorizedOperation` | The API, the principal ARN, the resource, the time | The policy statement, until you decode the authorization message |
| `sts decode-authorization-message` | The policies that participated in a denial, when the error included an encoded message | Allows that succeeded. Denials that did not return an encoded message. |
| IAM Policy Simulator | "Would this identity policy allow this action?" during design | A reliable simulation of every SCP, RCP, and resource policy. A simulator allow plus a production deny means a guardrail or a resource policy the simulator did not apply. |
| Access Analyzer external access | Resource policies that grant a principal outside the zone of trust (account or organization) | Unused permissions inside the account. That is the unused-access analyzer, a separate type. |
| Access Analyzer unused access | Roles, users, and permissions that CloudTrail shows as unused | External exposure. |
| Access Analyzer policy generation | A draft identity policy from CloudTrail activity | A judgement that the draft is least privilege. You still review it. |
| Access Analyzer policy validation | Errors, security warnings, and suggestions on a policy document | Whether the organization SCP will allow it. |
| IAM Access Advisor on a role | Last-used data for services | A full statement-level least-privilege design. |

When access is broader than you intended, the usual causes are:

- a resource policy with `"Principal": "*"` and a missing condition,
- an identity policy with `*` on `Resource`,
- a permission set copied from an admin set,
- an SCP that was supposed to be a ceiling but still contains `FullAWSAccess` alongside a deny that does not match the action,
- a KMS key policy that grants `kms:*` to account root and an IAM admin policy that everyone has,
- a role trust with no external id.

Access Analyzer external findings are how you see the first and the last at organization scale. Archive a finding only when the external access is intentional. Archiving is not a control.

## 9. Worked authorization patterns

**Data perimeter.** SCP denies member principals when `aws:ResourceOrgID` is not yours, so your identities cannot reach outside. RCP denies access to your S3 and KMS resources when `aws:PrincipalOrgID` is not yours, so outsiders cannot reach in even if an account admin attaches a public bucket policy. Identity policies still grant the actual work. Exempt AWS service principals or your own logging stops.

**Break-glass.** A role with a narrow trust, MFA, no standing permission set assignment for daily users, alarms on `AssumeRole` for that role, and a session of one hour. In an organization, centralized root access plus `sts:AssumeRoot` replaces shared root passwords for the few tasks that truly need root. Do not leave member-account root passwords and access keys in a vault "just in case" once centralized root is on. New member accounts created under that feature have no root credentials.

**Human versus automation.** Humans enter through Identity Center. Pipelines assume a role via OIDC from the CI system, scoped with a subject condition so only one repository can assume it. EC2 uses an instance profile. Lambdas use an execution role. Nobody in this list needs an access key. If the stem's current state is "IAM user access keys on a laptop", the fix is a role, not a rotation reminder.

**Cross-account read of encrypted objects.** Four documents, all required: identity policy in the caller account (`s3:GetObject`, `kms:Decrypt`), bucket policy, key policy (or a grant), and no SCP or RCP deny. People stop at the bucket policy. The question then says "unencrypted objects work".

## 10. Hands-on block

Do [labs/iam-labs.md](labs/iam-labs.md). The minimum set is Lab 1 (resource policy versus identity policy), Lab 2 (boundary), Lab 3 (session policy), and Lab 5 (KMS key policy). Lab 4 and Lab 6 can be paper traces if you only have one evening, then run them on 9 December.

If you have no sandbox that day, trace section 4's six cases in writing, then write the bucket policy and identity policy for trace 5 from memory and check them against the lab file.

## 11. Traps that show up in stale and in live questions

- `AdministratorAccess` on a member-account role is not a promise. SCPs, RCPs, boundaries, and session policies still apply.
- Detaching `FullAWSAccess` without a replacement allow is an outage, not a least-privilege improvement.
- Service-linked roles keep working when an SCP denies the service to every IAM user. If the stem says "the service can still write logs", that exemption is why.
- A presigned URL signed by a powerful role is as powerful as that role, until the session ends or the permission is removed.
- Identity pools do not authenticate. User pools do not vend AWS credentials by themselves.
- Policy Simulator success does not overrule a production SCP.
- Putting the MFA condition only on the role identity policy does not stop assumption of the role.
- `aws:SourceIp` conditions break AWS service calls and VPC-originated calls that you forgot to exempt.
- An IAM allow of `kms:Decrypt` cannot widen a key policy that never delegated to the account.
- Groups are not principals. You cannot put a group ARN in a trust policy or a bucket policy principal and expect it to expand.

## 12. Check yourself

Answer, then open the fold.

1. A role in account A has `s3:GetObject` allowed on a bucket in account B. The bucket policy does not mention account A. There is no SCP. What is the result, and which document do you change?
2. The same setup, and the objects are SSE-KMS with a customer managed key in account B. S3 policies are fixed and the call still fails. Where do you look?
3. An SCP on the workload OU allows only `ec2:*` and `s3:*`. A role in that OU has `AdministratorAccess`. Can the role call `iam:CreateUser`? Can a service-linked role in that account continue to call other services?
4. You want a vendor account to assume a role, and you want a second customer of that vendor to be unable to reuse the trust. What condition do you add, and on which policy?
5. Employees are in Okta. They need different accounts per project, with attributes for team. Which product issues the AWS session, and how do you keep one permission set from seeing another team's buckets?
6. A mobile app must let a signed-in user upload to their own S3 prefix, using credentials on the device. Which Cognito pieces do you use?
7. A permissions boundary on a role omits `sqs:SendMessage`. The queue policy allows the role ARN. Same account, no explicit deny. Does `SendMessage` succeed? What changes if the queue policy allows the role-session ARN instead?
8. A session policy on `AssumeRole` omits `sqs:SendMessage`, and the role's identity policy allows it. No queue policy. Does `SendMessage` succeed?
9. GuardDuty's service-linked role is in an account whose SCP denies `guardduty:*` and `s3:*` to everyone. Does the SCP stop the service-linked role?
10. An account admin attaches a bucket policy with principal `*` and `s3:GetObject`. Block Public Access is off. An RCP on the OU denies S3 access when `aws:PrincipalOrgID` is not the organization, with a service-principal exemption. Can an anonymous internet user read the object?

<details>
<summary>Answers</summary>

1. Deny. Cross-account needs the resource policy as well as the identity policy. Change the bucket policy in account B to allow the role, still least-privilege on action and prefix.
2. The KMS key policy in account B, and `kms:Decrypt` on the caller. The key policy must trust the external account or role. The caller's identity policy must allow decrypt on that key ARN.
3. `iam:CreateUser` is denied because the SCP does not allow `iam:*`. A service-linked role is not limited by the SCP and can keep calling the services it exists for.
4. `sts:ExternalId` on the role trust policy. Issue a unique value per customer relationship. The vendor sends it as a parameter to `AssumeRole`.
5. IAM Identity Center issues the permission-set role session. Pass team as a session tag and write the S3 policy so `aws:PrincipalTag/team` must equal `aws:ResourceTag/team`. Deny tag mutation except for a tag-admin role.
6. A user pool to authenticate, and an identity pool to exchange the token for a role session whose policy limits the prefix. A user pool alone does not give the device AWS credentials.
7. No, not when the queue policy names the role ARN. A missing allow in the boundary filters that grant. If the queue policy names the role-session ARN, the call is allowed. The boundary does not filter a grant made directly to the session. An explicit deny in the boundary would block both.
8. No. The session policy is part of the identity path, and the identity path is the only grant. The intersection does not include `SendMessage`.
9. No. SCPs do not apply to service-linked roles.
10. No. The RCP explicit deny applies to principals outside the organization, including anonymous callers, and it beats the bucket policy allow.

</details>
