# Domain 3 — Infrastructure Security (18%)

Three layers: the edge, the compute that runs the code, and the network between them. The questions are design and troubleshooting. A control that exists but is not on the path does not count. Network Firewall that the route table does not target is a diagram, not a control.

## Edge

| Threat in the stem | Control |
| --- | --- |
| SQL injection, XSS, bad bots, request-rate abuse, geo rules, header filtering on HTTP | AWS WAF on CloudFront, an ALB, API Gateway, AppSync, or Cognito. Managed rule groups for the OWASP-style web threats. A rate-based rule for credential stuffing and HTTP floods. |
| Large volumetric or state-exhaustion DDoS, help from the AWS DDoS response team, credits for scaling charges during an attack | Shield Advanced on the resource that is actually attacked (CloudFront, ALB, NLB, Elastic IP, Route 53, Global Accelerator). Shield Standard is already there for CloudFront and Route 53 and is not something you "buy" in the answer. |
| A UDP reflection attack on a non-HTTP service | Shield Advanced on the Elastic IP or NLB. WAF does not see that traffic. |
| Domain-name exfiltration or blocking DNS queries to known bad names | Route 53 Resolver DNS Firewall. |
| A device or a non-HTTP protocol inside the VPC | Network Firewall, or security groups if the rule is a simple port allow. |
| S3 data exposed to a browser on another origin | S3 Block Public Access, plus a CORS configuration that allows only the origins you intend. CORS is not an access-control mechanism. A browser enforces it. The bucket policy is what stops a direct GET. |
| Organization-wide WAF or security group rules that accounts must not drift away from | Firewall Manager, which needs Organizations and is used with Config. |

CloudFront in front of an ALB is the usual shield-and-WAF placement when users are global: you attach WAF and Shield Advanced to the distribution, cache, and restrict the ALB so it accepts traffic from CloudFront only (a custom header or an origin-facing prefix list). Geo and rate limits belong in WAF, not in a security group.

Third-party WAF rules are managed rule groups you subscribe to. OCSF shows up when those edge findings, or any security findings, must land in a data lake in a common schema. That storage path is Security Lake, covered in detection.

## Network controls

Security groups and NACLs are the daily troubleshooting items.

| | Security group | Network ACL |
| --- | --- | --- |
| Attached to | Network interface | Subnet |
| State | Stateful. Return traffic is allowed. | Stateless. You must allow the return ephemeral ports. |
| Deny rules | No. The absence of an allow is the deny. | Allow and deny, evaluated in rule order. |
| Typical use | Least privilege between tiers. | A coarse deny of a source range, or a subnet you can isolate. |

A timeout, as opposed to an ICMP unreachable or an immediate reset, is often a NACL or a route that blackholes the return path. If the stem says the security group allows port 443 inbound and the client still times out, look at the NACL outbound ephemeral range, the route to the internet gateway or NAT, and whether the instance is in a private subnet with no way back.

Network Firewall is a managed inspection point with stateful rules, domain lists, and Suricata-compatible signatures. It only sees traffic you route to its endpoint. Patterns the exam accepts:

- An inspection VPC, with a Transit Gateway route that sends spoke-to-spoke and spoke-to-internet traffic into the firewall, then back. Appliance mode on the TGW attachment matters when the flow must stay on one appliance.
- A centralized egress VPC so private subnets do not get their own NAT plus an unfiltered path.

North-south means in and out of the VPC. East-west means between subnets, accounts, or VPCs. A firewall only on the internet gateway does not see east-west traffic.

Segmentation answers are subnets and accounts, not a larger security group. Isolated subnets have no route to an internet gateway, a NAT, or other application subnets except through the inspection path. Public subnets hold load balancers and NAT gateways, not the database.

Finding access that should not exist:

- Network Access Analyzer for unintended paths in the network configuration.
- Inspector network reachability findings for instances that are reachable on unexpected ports.
- Verified Access and VPC endpoint policies when the question is "who can open this private app" or "which APIs can this subnet call", rather than "which packet is routed".

Hybrid:

| Path | Use |
| --- | --- |
| Direct Connect | Dedicated connectivity. It is not encrypted by itself. MACsec when the stem requires encryption on that dedicated link. |
| Site-to-Site VPN | Encrypted over the internet, or as a backup, including over Direct Connect when you need IPsec and do not have MACsec. |
| Client VPN | Full network access for a person. Heavier than the next row. |
| Verified Access | Per-application access based on identity, without making the user a member of the whole network. |
| PrivateLink across accounts | One service, no shared routing domain, overlapping CIDRs are fine. |

Overlapping CIDRs kill peering and make Transit Gateway painful. PrivateLink avoids that problem because there is no routed network between the consumer and the provider, only an interface endpoint.

VPC endpoints have policies. A flow log that shows traffic to S3 and an `AccessDenied` from the application usually means the gateway endpoint policy, or an identity condition on `aws:SourceVpce`, not a security group. Gateway endpoints exist for S3 and DynamoDB. Interface endpoints (PrivateLink) cover most other APIs and are what private subnets need for Session Manager, CloudWatch, KMS, and STS when you refuse a NAT gateway.

## Compute

| Requirement | Design |
| --- | --- |
| Hardened image, rebuilt rather than patched by hand | EC2 Image Builder, with a pipeline that bakes updates and signs off a new AMI. Containers: build, scan, and store in ECR. |
| The instance may call AWS | Instance profile. One role, least privilege. People do not put keys on the box. |
| Lambda or ECS may call AWS | Execution role. A Lambda function's execution role is not the same thing as a role the function passes to another service. |
| Known CVEs on EC2, ECR, Lambda | Inspector. EC2 scanning uses the SSM agent. ECR scanning covers images. Lambda scanning covers functions and their code. |
| A suspicious binary or a crypto-mining domain from a running instance | GuardDuty, including malware protection and runtime monitoring. Inspector is the vulnerability list. GuardDuty is the threat detector. Both can be true in one environment. They answer different sentences. |
| Patch the fleet on a schedule and report who missed it | Systems Manager Patch Manager. Inspector tells you the CVE remains. Patch Manager is how the package gets applied. |
| Admin shell, no inbound port, no bastion, session logged | Session Manager. The instance needs the SSM agent, an instance profile that allows SSM, and a network path to SSM (NAT or interface endpoints for `ssm`, `ssmmessages`, and `ec2messages`). Logs go to CloudWatch or S3. |
| SSH specifically, private instance, short-lived key | EC2 Instance Connect Endpoint. Port 22 is still open to that endpoint. If the stem forbids inbound SSH entirely, this is the wrong option. |
| Stop metadata credential theft through SSRF | Require IMDSv2 and set the hop limit to 1. Disable IMDSv1. |
| A pipeline must fail on a vulnerable image or a bad pattern | Inspector in the pipeline, plus the code scanner the stem already standardized on. Amazon Q Developer and CodeGuru Security appear as pipeline security tools in this exam. |
| A generative AI application can call tools and see documents | Limit the tool role to the minimum APIs. Put Bedrock Guardrails in front of the model for denied topics, sensitive filters, and prompt-attack filters. Treat model output as untrusted input to any downstream tool. Do not give the model role a broad data-access permission set because "the agent might need it". |

OWASP-style items at the edge are WAF. The generative-AI version of that list (prompt injection, sensitive data in the prompt or the completion, excessive agency) is a guardrail plus a tight tool role, not a WAF rule that inspects TLS to the model.

Session Manager troubleshooting order, when "it works in the public subnet and not in the private one":

1. Instance profile attached and not replaced by an empty role.
2. Agent running, which on a private instance means the AMI actually contains it.
3. Interface endpoints or NAT. Security groups on those endpoints must allow 443 from the instance security group.
4. VPC endpoint policy and any SCP that denies `ssm:*`.
5. KMS, if session encryption is configured and the instance role cannot use the key.

## Hands-on

About two hours across this domain. Spread them over the three infrastructure days.

1. Two instances, one security group that allows SSH only from your IP. Confirm you can connect. Add a NACL inbound allow on 22 and do not add the ephemeral outbound range. Watch the connection time out. Add the ephemeral outbound allow. This single lab is worth more than rereading the statefulness table.
2. Put an instance in a private subnet with no NAT. Attach an instance profile for SSM. Create the three interface endpoints. Open Session Manager. Then delete one endpoint and record the failure. That is the private-subnet question.
3. Launch an instance with IMDSv1 left on, then modify the metadata options to require tokens. Know the API shape: `HttpTokens` set to `required`, `HttpPutResponseHopLimit` set to `1`.
4. On paper, draw east-west inspection: two spoke VPCs, a TGW, an inspection VPC, and the route that would accidentally skip the firewall (a spoke route straight to a NAT). Be able to point at the bypass.
5. On paper, place WAF and Shield Advanced for a global HTTPS app, and say why an EIP security group does not stop an HTTP flood.

## Traps

- Security groups cannot express "deny this one IP". A NACL can, at subnet scope. Network Firewall can, with more precision. Moving one instance into its own subnet is sometimes the NACL answer.
- Stateful means you do not write the return rule on a security group. Stateless means you do, on a NACL and often in a firewall rule that is not stateful.
- Shield Standard is not the answer to "we need the DDoS response team and cost protection".
- WAF does not inspect SSH, RDP, or raw UDP.
- A NAT gateway is an egress path. It is not an inspection control.
- Inspector findings are not automatically GuardDuty findings. A missing patch is Inspector and Patch Manager. A live exploitation is GuardDuty.
- Instance Connect Endpoint still uses SSH. Session Manager does not.
- A VPC endpoint policy of `"Action": "*"` on `"Principal": "*"` is the default shape. A locked-down endpoint policy is a common cause of "it broke when we made the subnet private and added endpoints".
- Image Builder hardens the image you launch next. It does not patch the instance that is already running. Patch Manager or a replacement rollout does.

## Check yourself

1. Users worldwide hit an HTTPS site. You must rate-limit abusive clients and absorb a multi-gigabit flood, with AWS's DDoS team on call. Where do WAF and Shield Advanced attach?
2. A private instance's Session Manager session fails. The security group allows no inbound. Is that the defect?
3. Port 443 to an instance works from one subnet and times out from another. Security groups are identical. What differs?
4. Two VPCs have overlapping CIDRs. You need only the billing API, which you own, to be callable by the other VPC. Peering was proposed. What do you propose?
5. A container on an EC2 instance was able to read instance-role credentials through the metadata service after an SSRF bug. What metadata setting do you change?

<details>
<summary>Answers</summary>

1. Put CloudFront in front. Attach both WAF and Shield Advanced to the distribution. Restrict the origin so it only accepts CloudFront. WAF supplies the rate-based rule. Shield Advanced supplies the DDoS program and cost protection. Shield Standard is already on CloudFront and does not include that program.
2. No. Session Manager does not need an inbound port. Check the instance profile, the agent, and the path to the SSM endpoints.
3. The NACL, the route table, or a firewall not in the path. Start with the stateless return rules and the default route.
4. PrivateLink. Publish the billing API as an endpoint service. The consumer creates an interface endpoint. Overlapping CIDRs do not matter because you are not routing the two VPCs together.
5. Require IMDSv2 and set the response hop limit to 1, so a workload that is one hop away cannot retrieve the credentials. Then scope the instance role so a stolen credential is less useful, and rotate by replacing the role credentials (they are already temporary) and investigating with CloudTrail.

</details>
