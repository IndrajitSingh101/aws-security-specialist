# Domain 1 — Detection (16%)

Detection is three jobs: decide what to watch, get the logs there in a form you can query, and fix the pipeline when it silently stops. Incident response is the next domain. A question that ends at "which finding fires" or "why is the log missing" stays here. A question that ends at "what do you do to the instance" belongs to incident response.

## Match the sentence to the service

| The stem says | You reach for |
| --- | --- |
| Unusual API calls, credential use from a new city, communication with a crypto-mining domain, malware on an instance, a Kubernetes audit anomaly | GuardDuty. Turn on the protection plans that match the resources you run: S3, EKS, RDS login, Lambda network, malware, runtime. GuardDuty reads the telemetry it needs. You do not first build a CloudTrail data-event trail "so GuardDuty can see S3". |
| Credit-card numbers, keys, or personal data sitting in S3 | Macie. This is data classification, not a threat detector. |
| A package CVE, an unscanned image, an instance reachable from the internet on a management port | Inspector. |
| A security group was opened to the world, a bucket became public, a trail was stopped, and you want a timeline and an automatic fix | Config rules, plus remediation (SSM Automation). Conformance packs when the same rules must land in every account. |
| One place to see GuardDuty, Macie, Inspector, Config, and partner findings, scored against a standard such as Foundational Security Best Practices | Security Hub. It aggregates and can drive automation. It does not replace the detectors. |
| A SIEM or Athena must query many accounts' logs in one schema | Security Lake, which normalizes to OCSF and stores data in S3. OpenSearch or CloudWatch Logs Insights when an operator must search a smaller stream quickly. |
| "Is this resource still configured the way we required?" | Config. |
| "Did someone call the API?" | CloudTrail. |
| "Is the CPU anomalous?" or "page the on-call if this metric crosses a line" | CloudWatch metrics and alarms. Useful, and not a security finding service. |
| A cheap second opinion on account hygiene | Trusted Advisor. It is not your detective system of record. |

Delegated administrators matter. GuardDuty, Security Hub, Macie, Detective, Config, and CloudTrail can be run from a security account so member accounts are not where the findings live. An organization trail and an organization Security Hub view are the multi-account answers. A trail in each account that nobody aggregates is the design the stem is replacing.

## Logging sources

| Source | Captures | Exam note |
| --- | --- | --- |
| CloudTrail management events | API calls that change or describe configuration. Event history keeps a short window even with no trail. | A trail is what gives you long retention, all Regions, delivery to S3, log-file validation, and a feed for everyone else. |
| CloudTrail data events | Object-level S3, Lambda invokes, and similar high-volume activity. Off by default. | The SIEM "cannot see who read the object" because data events were never enabled, or were enabled on the wrong bucket. |
| CloudTrail Insights | Unusual volumes of management APIs. | A spike detector, not a full UEBA product. |
| CloudTrail Lake | SQL over events in an event data store. | Use it when the stem wants queries without operating an Athena stack on raw logs. It is not a substitute for a retention bucket the legal team already specified, unless Lake retention meets that bar. |
| VPC Flow Logs | Accept and reject metadata for network interfaces, and flow logs for Transit Gateway. | Not packet capture. Enough to see who talked to whom on which port. |
| Route 53 Resolver query logs | DNS names workloads asked for. | GuardDuty already consumes DNS for its own findings. You still want resolver logs when an investigator must search DNS history. |
| ALB, CloudFront, API Gateway, WAF, S3 server access | Application-edge history. | Each one is off until you configure it. "We enabled CloudTrail" does not turn these on. |
| CloudWatch agent | OS logs from instances that the control plane never sees. | A missing agent, a wrong IAM permission for the agent, or no network path to CloudWatch explains an empty log group. |

Organization trail design that the exam rewards:

- A trail that applies to the organization, all Regions, delivered to a bucket in a log-archive account.
- The bucket policy allows the CloudTrail service, constrained with `aws:SourceArn` and `aws:SourceOrgID`, and denies everyone else `s3:DeleteObject`.
- Object Lock compliance mode when the stem says retention must survive an administrator.
- Log-file validation on.
- KMS encryption with a key policy that allows the CloudTrail service and the security account, and does not allow member-account admins to decrypt.
- Data events selected for the buckets and functions that matter, with the cost acknowledged. Do not enable every data event in every account as a reflex in a cost-sensitive stem.

Query tools: CloudWatch Logs Insights for one or a few log groups, Athena for S3 at rest (CloudTrail, VPC flow, Security Lake), OpenSearch when you need a full search cluster, Managed Grafana for dashboards over metrics. Lambda is the transform in the middle when a stem wants enrichment before storage. Security Hub findings are already structured. You do not parse them as raw CloudTrail.

## When the pipeline is quiet

Work down the list. The exam describes one broken hop.

1. Was the source ever configured? Data events, flow logs, ALB access logs, the CloudWatch agent, Macie discovery jobs, and Inspector EC2 scanning (SSM agent) are the usual "we thought it was on".
2. Is the trail logging, or is it stopped? `IsLogging` false is a complete outage of delivery. Event history can still show management calls, which is how the stem tricks you.
3. Does the destination bucket policy allow the service, and does the KMS key policy allow the service to `GenerateDataKey` and the readers to `Decrypt`?
4. Is there an SCP or RCP denying the delivery? Remember service-linked roles are exempt from SCPs, but a bucket RCP that forgets the service principal will refuse the log write.
5. Is the resource multi-region while the trail or the log group is in one Region?
6. For GuardDuty or Security Hub in an organization: is the member invited or auto-enabled, and is the detector on in that Region? These services are regional. A detector in `us-east-1` does not cover `eu-west-1`.
7. For Inspector on EC2: is the instance managed by Systems Manager? Unmanaged instances are not scanned the way you expect.
8. For a Lambda or API Gateway "there are no logs": the execution role needs permission to create log streams, and the stage or the function logging configuration has to be on. A resource policy is not the usual gap. The logging configuration is.

Automation of checks belongs here too: Config conformance packs, Security Hub standards, and Systems Manager State Manager to keep the agent and the baseline present. Those are continuous detection. They are not the incident bridge call.

## Hands-on

One Region, one day, then turn the paid pieces off.

1. Open CloudTrail Event history and find `CreateRole` from the IAM labs. Then open the S3 bucket of your trail, if you have one, and see the same event as a file. If you have no trail, say out loud what Event history will not do for you in 120 days.
2. Enable VPC flow logs on one lab subnet to a log group. Generate a rejected connection (a security group that does not allow the port). Find the `REJECT` record. Delete the flow log at the end.
3. On paper, list the bucket policy conditions for an organization trail and the key policy principals. Compare with the confused-deputy section in the IAM notes. It is the same pattern.
4. Optional and not free: enable GuardDuty in one Region for an hour, look at the sample findings, disable it. Read one sample finding end to end so you know where the resource id and the principal sit. Do not leave it enabled in every Region overnight unless you mean to pay for it.

## Traps

- GuardDuty S3 protection does not depend on you creating a CloudTrail data-event selector. Your own investigation of object reads does.
- Macie does not tell you an instance is mining. GuardDuty does not tell you a spreadsheet of card numbers landed in a bucket, unless some other behavior fires.
- Security Hub with no member detectors enabled is an empty dashboard. It is an aggregator.
- Config records configuration. It does not record the body of an S3 object and it does not replace CloudTrail for "who called the API".
- Multi-region resources and single-region trails produce gaps that look like "the attacker did nothing".
- A bucket access log and a CloudTrail data event are different artifacts. The stem's consumer (Athena query shape, a specific field) tells you which one they already have.
- Log file validation detects tampering after delivery. Object Lock resists deletion. You want both when the stem wants integrity and retention. Validation alone does not stop a delete.

## Check yourself

1. The security account can see management APIs for every member account, and cannot see who called `GetObject` on one sensitive bucket. The organization trail is healthy. What is off?
2. GuardDuty in the security account shows no findings for a member account that was added yesterday in a second Region. The first Region looks fine. What do you check?
3. An SCP denies `s3:DeleteObject` to all principals in the log account. CloudTrail delivery stops the same afternoon. Why might the SCP not be the cause, and what is a better suspect?
4. The company wants one OCSF store for several detectors and a third-party SIEM. Which service is the lake?
5. A conformance requirement says "public buckets must be remediated within minutes", across new accounts. Which pairing fits?

<details>
<summary>Answers</summary>

1. S3 data events for that bucket are not included in the trail. Management events do not record object reads.
2. GuardDuty is regional. The delegated administrator needs a detector and member auto-enable in the second Region, not only in the home Region.
3. CloudTrail's delivery uses a service principal, and SCPs do not govern service-linked roles. A more likely break is the bucket policy or the KMS key policy denying the trail, or an RCP on the log bucket that does not exempt the service. Also check that the trail was not simply stopped.
4. Amazon Security Lake.
5. AWS Config organization rules or a conformance pack, with automatic remediation, deployed to every account. Security Hub is a reasonable place to view the result. The remediation action itself is Config plus SSM Automation, or a response plan you can actually point at.

</details>
