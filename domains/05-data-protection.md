# Domain 5 — Data Protection (18%)

Three tasks: protect data in transit, protect data at rest, and protect the secrets and key material themselves. IAM decides who may use a key. This domain decides which key exists, where the plaintext is, and how long the data and the key must survive.

## In transit

Require encryption, then decide whether the public internet is allowed to carry the connection at all.

| Requirement | Design |
| --- | --- |
| Clients on the internet must use TLS to your app | ACM certificate on CloudFront or on an ALB. Pick an ELB security policy that matches the minimum TLS version. CloudFront certificates for the global distribution are requested in `us-east-1`. ALB certificates are in the same Region as the load balancer. |
| The connection must not traverse the internet | VPC endpoint or PrivateLink for AWS APIs and for your own services. Client VPN or Verified Access for humans. Site-to-Site VPN or Direct Connect for a data center. |
| Service-to-service traffic inside AWS should be encrypted without you running a TLS mesh | Inter-node encryption where the service offers it (EMR, EKS, SageMaker AI). Nitro-based encryption for supported instance-to-instance traffic. VPC encryption controls, including a declarative policy, when the organization wants that posture enforced rather than hoped for. |
| A bucket or endpoint must reject plaintext | Deny the action when `aws:SecureTransport` is false. Do this on the resource and, at organization scale, on an RCP so a member account cannot remove it. |

PrivateLink is the sharing pattern when you want to expose one service, not the whole VPC. Peering and Transit Gateway connect networks and bring CIDR and routing problems with them. Verified Access is the zero-trust front door for private applications: identity-aware access without a full-tunnel VPN.

TLS at the load balancer does not encrypt the hop from the load balancer to the instance unless you configure TLS there too or the underlying network encryption covers that path. If the stem says "encryption end to end" and the listener terminates TLS, ask what happens behind the listener.

## At rest: which encryption

S3 buckets are encrypted by default. A client can still send a different algorithm unless a policy denies it. "Turn on default encryption" is not the control the current exam is looking for when the requirement is "reject anything that is not SSE-KMS with this key".

| Choice | Plaintext and key live | You pick it when |
| --- | --- | --- |
| SSE-S3 | AWS encrypts with keys S3 manages. No CloudTrail data event for a KMS decrypt. No key policy. | Low-sensitivity data, no requirement to control or audit the key. |
| SSE-KMS, customer managed key | S3 calls KMS. The key policy and IAM decide who can decrypt. CloudTrail can record the KMS use. Bucket Keys cut the request volume. | You need a key policy, a grant, cross-account control, or an audit of decrypt. |
| DSSE-KMS | Two layers of KMS encryption. | A compliance requirement names dual-layer encryption. |
| SSE-C | The client sends the key on each request. AWS does not store it. | The client must hold the key and you accept the operational cost. Rare as a recommended answer. |
| Client-side encryption | The application encrypts before the SDK upload. AWS stores ciphertext. | AWS must not see plaintext, or you already encrypt in the client for a multi-cloud store. |
| EBS encryption with a customer managed key | Snapshots and volumes of that account use the key. | Default account encryption is on, and you need to share or control the key. |
| Default AWS-managed key (`aws/ebs`, `aws/s3`, `aws/rds`) | The service uses a key AWS manages in KMS. You cannot share that key policy the way you share a customer managed key. | The stem wants encryption without a key-administration program. |

Force SSE-KMS with a specific key using a bucket policy that denies `s3:PutObject` when the encryption header is not `aws:kms`, and denies it when the key id header is not your key ARN. Know the side effect: a deny on a missing header also rejects clients that relied on bucket default encryption and sent no header. That is acceptable when the requirement is "the client must ask for this key". It is a bug when the requirement is only "objects must end up encrypted", because default encryption already did that.

Cross-account copy of an encrypted EBS snapshot or an SSE-KMS object needs the key shared with the destination account, not just the snapshot or the object. You cannot copy an encrypted EBS snapshot into an unencrypted snapshot. You can copy an unencrypted snapshot into an encrypted one.

Object integrity and retention are part of this domain:

| Need | Control |
| --- | --- |
| No one, including root, can delete or overwrite an object until a date | S3 Object Lock, compliance mode. Governance mode can be overridden by a principal with the bypass permission. |
| Same idea for a Glacier vault | Vault Lock |
| Keep old versions so a delete is not the only copy | Versioning. Versioning alone is not immutability. A principal with delete-marker and version-delete permissions can still remove data. |
| Move data to cheaper storage, then expire it | S3 Lifecycle, EFS lifecycle. Lifecycle is not a legal hold. |
| Backups that survive the account that was ransomwared | AWS Backup copy into a vault in another account, vault lock in compliance mode. Data Lifecycle Manager for EBS snapshot policy. A backup in the same account, with the same admin, is not a ransomware control. |
| A signed artifact | Code signing, and file validation on deploy. |

## Key material

Three origins, constantly confused.

| Origin | Where the bytes live | Rotation | You can destroy the material without deleting the key record |
| --- | --- | --- | --- |
| `AWS_KMS` | Generated in AWS KMS HSMs. AWS holds durability. | Automatic rotation is available for symmetric customer managed keys. AWS keeps old material so decrypt still works. AWS managed keys rotate on AWS's schedule. | No. Disabling or scheduling deletion of the key is the control. |
| Imported (`EXTERNAL`) | You generated it and uploaded it. AWS stores it for use. You must keep your own copy. Durability of that copy is yours. | No automatic rotation. Symmetric encryption keys support on-demand rotation by importing new material and choosing the current material. Asymmetric and HMAC imported keys stay on the material you first imported. You can set an expiry or call `DeleteImportedKeyMaterial`. When the material is gone, encrypt and decrypt fail until you import the same material again. | Yes. That immediate disable is why people import material. |
| External key store | The material stays in your key manager outside AWS. KMS calls your XKS proxy. Crypto operations happen outside AWS. | Rotation is performed by the external manager. KMS does not rotate that material for you. | You control the external key. If the proxy or the manager is down, KMS operations for those keys fail. Latency and throughput are the worst of the KMS options. |

CloudHSM is a dedicated HSM cluster you run inside AWS. You handle availability, backups of the cluster, and users of the HSM. Use it when the requirement is PKCS#11, a specific HSM feature, or keys generated in a customer-controlled HSM. A CloudHSM custom key store lets KMS use keys in that cluster. An external key store is the option when the requirement says the key material must never be inside AWS. Plain KMS is the option when none of those constraints are present. The exam's preferred answer follows the constraint, not the most elaborate HSM.

Multi-Region keys replicate key material to another Region so you can decrypt there without a re-encrypt of the data. They are still KMS keys, with a primary and replicas. AWS Private CA issues private certificates across the organization. ACM public certificates are for TLS endpoints, renew automatically when you used DNS validation, and are not exportable as private keys except for the specific exportable cases AWS has added for particular services. Do not pick ACM when the stem needs a private CA hierarchy or a certificate installed on a server you fully control outside an integrated service. Do not pick Private CA when a public ACM certificate on CloudFront would do.

Masking is separate from encryption. CloudWatch Logs data protection policies and SNS message data protection detect and mask sensitive strings in logs and notifications. Use them when the stem says credentials are showing up in logs. Encryption of the log group does not redact the contents from a principal who can read the log.

## Secrets

| Store | Use |
| --- | --- |
| Secrets Manager | Database passwords and API keys that need rotation, a resource policy for cross-account, and fine-grained IAM. Rotation uses a Lambda or a managed rotation. The application calls `GetSecretValue` at runtime. It does not bake the secret into the image. |
| SSM Parameter Store `SecureString` | Simpler parameters encrypted with KMS, without the rotation workflow. |
| Environment variables in plaintext, or a secret in the task definition in the clear | The option the stem is describing as the problem. |
| Hard-coded access keys | Replace with a role. Roles Anywhere if the process is outside AWS. |

A KMS key policy that denies decrypt except via `secretsmanager.amazonaws.com` in that Region keeps a principal from reading the secret's ciphertext directly.

## Hands-on

About 90 minutes in the sandbox, after the IAM KMS lab.

1. Create a bucket with default encryption set to a customer managed key. Upload one object with the CLI and no encryption flags. Upload a second object requesting `--server-side-encryption AES256`. Confirm both uploads succeed. Then attach a bucket policy that denies `PutObject` unless the header is `aws:kms` and the key id is your key. Repeat both uploads. Write down which one fails and why the first attempt's success mattered.
2. Disable the key, retry the download, enable the key, retry. You should see the object become unreadable and then readable without a re-upload.
3. Create a Secrets Manager secret, attach a resource policy that allows another role `GetSecretValue`, and confirm the role's identity policy also needs that action. Delete the secret with the recovery window, do not leave it for the month.
4. On paper: an auditor requires that security-log objects cannot be deleted for 365 days by anyone in the account, and that a second copy exists in another account. Name Object Lock compliance mode and a replication or Backup copy. Say why governance mode fails the word "anyone".

## Traps

- Default encryption and a deny policy solve different problems. The stem's verb tells you which.
- SSE-KMS cross-account always has a key half and an S3 half.
- Deleting imported key material is immediate and reversible only if you still have the bytes. Scheduling KMS key deletion has a waiting period and is for the whole key.
- AWS-managed keys (`aws/s3`) cannot be shared with another account through a key policy you edit. Cross-account decrypt of customer data means a customer managed key.
- Object Lock compliance cannot be shortened by root. If the stem says an admin must be able to delete during a drill, that is governance mode, and it is a weaker control.
- Vault Lock and Object Lock in the same account as the attacker are weaker than a copy in an account the attacker cannot administer.
- Client-side encryption is the answer when AWS must not see plaintext. It is a poor answer when the only requirement is "encrypt the bucket", because you just took on key distribution.
- CloudHSM and an external key store are availability responsibilities. If the stem emphasizes a managed SLA and normal throughput, stay on standard KMS.

## Check yourself

1. Objects must be encrypted with one customer managed key, and a client who asks for SSE-S3 must be rejected. Is default bucket encryption enough?
2. A team wants to delete imported key material tonight and be able to read the old objects next week. What do they have to have kept?
3. The regulator says key material and cryptographic operations must stay in a key manager the company already runs in its data center. Which KMS option is that?
4. A snapshot encrypted with a customer managed key must be restored in another account. What do you share besides the snapshot?
5. CloudWatch logs contain database passwords. The log group is already encrypted with KMS. What control addresses the exposure to people who can read logs?

<details>
<summary>Answers</summary>

1. No. Default encryption applies when the client does not choose an algorithm. A deny on `s3:PutObject` for the wrong algorithm or the wrong key id is the enforcement.
2. A copy of the same key material, outside KMS. Reimporting different bytes will not decrypt the existing ciphertext. On-demand rotation keeps prior imported materials for decrypt only when those materials were imported as part of that rotation story and were not deleted.
3. An external key store. CloudHSM is inside AWS. Imported material is stored by KMS after upload.
4. The customer managed key, through the key policy or a grant that allows the destination account to use it. An AWS-managed EBS key cannot be shared that way.
5. A CloudWatch Logs data protection policy to mask the secrets. Encryption at rest does not hide the lines from an authorized reader.

</details>
