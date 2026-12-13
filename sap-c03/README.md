---
title: "SAP-C03 Practice Questions 2026: 10 Free Questions with Answers"
description: "Free SAP-C03 practice questions for 2026 with answers and explanations. 10 original AWS Solutions Architect Professional questions, plus exam facts and domains."
last_modified_at: 2026-12-13
---

# SAP-C03 practice questions: 10 free questions with explanations

10 original practice questions for the **AWS Certified Solutions Architect – Professional** exam, written from the [official exam outline](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## SAP-C03 facts (checked 5 Dec 2026)

| Item | Value |
| --- | --- |
| Level | Professional |
| Questions | 75 (65 scored + 10 unscored), multiple choice or multiple response |
| Time | 180 minutes |
| Price | $300 |
| Passing score | 750 (scaled 100–1000) |
| Languages | English, Japanese, Korean, Portuguese (Brazil), Simplified Chinese, Spanish (Latin America) |

| Domain | Weight |
| --- | --- |
| Architecture Design and Implementation Built for the Cloud | 25% |
| Security, Compliance, and Governance | 25% |
| Cost-Optimized Architecture Design | 15% |
| Resilience, Migration, and Business Continuity | 15% |
| Operational Excellence and Automation | 20% |

## Questions

### Question 1 (Architecture Design and Implementation Built for the Cloud)

A startup runs its product on Amazon EKS. The two-person platform team spends most of its time choosing instance types, patching AMIs, upgrading core add-ons, and tuning node scaling. They want to keep using the Kubernetes API but have AWS manage compute provisioning, node lifecycle, and core networking and storage components. Which option fits best?

- **A.** Self-managed node groups with a custom AMI pipeline.
- **B.** Migrate the workloads to Amazon ECS on Amazon EC2 with capacity providers.
- **C.** Install Karpenter on managed node groups and continue to manage the add-ons and AMI updates manually.
- **D.** Enable EKS Auto Mode for the cluster.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

EKS Auto Mode extends AWS management beyond the control plane to nodes and essential cluster capabilities.

- **A:** Incorrect. Self-managed nodes increase the team's operational work instead of reducing it.
- **B:** Incorrect. This changes the orchestrator and still leaves instance management to the team.
- **C:** Incorrect. Karpenter helps with scaling, but the team would still manage add-ons and node patching.
- **D:** Correct. EKS Auto Mode manages compute provisioning, scaling, node patching, and core add-ons such as networking, load balancing, and storage.

Source: https://docs.aws.amazon.com/eks/latest/userguide/automode.html

</details>

### Question 2 (Architecture Design and Implementation Built for the Cloud)

A SaaS analytics vendor trains one small forecasting model per customer and has 5,000 such models with the same framework. Most models are invoked a few times per day, and hosting one endpoint per model would be too expensive. Low latency is still needed for frequently used models. What should the architect recommend?

- **A.** Deploy 5,000 serverless endpoints, one per model.
- **B.** Merge all models into one large model that takes the customer ID as a feature.
- **C.** A SageMaker AI multi-model endpoint that loads models from S3 on demand.
- **D.** Use batch transform for every prediction and store the results in Amazon DynamoDB for lookups by customer ID and date.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Multi-model endpoints host large numbers of models on shared infrastructure, which reduces cost for many infrequently used models.

- **A:** Incorrect. Managing thousands of endpoints adds operations and quota issues.
- **B:** Incorrect. Retraining a combined model changes the data science approach, which is out of scope.
- **C:** Correct. Multi-model endpoints share instances across many models and cache popular models in memory.
- **D:** Incorrect. Precomputing predictions does not support on-demand requests with new inputs.

Source: https://docs.aws.amazon.com/sagemaker/latest/dg/multi-model-endpoints.html

</details>

### Question 3 (Architecture Design and Implementation Built for the Cloud)

An internal HR API must be reachable only from applications in 30 VPCs across several accounts, never from the internet. The applications already reach shared services through a transit gateway. Which solution meets the requirement?

- **A.** A Regional REST API behind an internal ALB that has security groups for the VPC CIDRs.
- **B.** A private REST API with an execute-api interface VPC endpoint in a shared services VPC, and a resource policy that allows that endpoint.
- **C.** A Regional HTTP API with a Lambda authorizer that checks the caller's source IP address.
- **D.** An edge-optimized REST API with a resource policy that allows requests only from corporate IP ranges.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Private REST APIs are accessible only from VPCs through interface endpoints, controlled with resource policies such as aws:SourceVpce.

- **A:** Incorrect. An ALB cannot front API Gateway as a target in this way, and the API itself would still be public.
- **B:** Correct. Private APIs are reachable only through interface VPC endpoints, which the other VPCs can reach through the transit gateway.
- **C:** Incorrect. HTTP APIs do not support private endpoints, so the API remains reachable from the internet.
- **D:** Incorrect. Edge-optimized APIs are public endpoints, and VPC traffic would not originate from corporate IPs.

Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html

</details>

### Question 4 (Security, Compliance, and Governance)

A security team must collect API activity from all current and future accounts in its organization into an S3 bucket in a dedicated log archive account. Account administrators must not be able to stop or delete the logging. What should the architect implement?

- **A.** An organization trail created from the management account or a delegated administrator, delivering to the log archive bucket.
- **B.** VPC Flow Logs in every VPC.
- **C.** A trail in each account created by the account administrators.
- **D.** Amazon GuardDuty with S3 protection.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

An organization trail captures events for all accounts in the organization, and member accounts can see but not modify it.

- **A:** Correct. An organization trail logs all member accounts, and members cannot modify or delete it.
- **B:** Incorrect. Flow logs capture network traffic, not API activity.
- **C:** Incorrect. Account admins could change or delete their trails, and new accounts might be missed.
- **D:** Incorrect. GuardDuty analyzes events for threats but is not a log archive.

Source: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html

</details>

### Question 5 (Security, Compliance, and Governance)

A company's SOC uses a third-party SIEM and wants all security logs from 400 accounts (CloudTrail, VPC Flow Logs, Route 53 resolver logs, Security Hub findings) normalized into a single open schema in its own S3 storage, with subscriber access for the SIEM. What should the architect recommend?

- **A.** Firehose streams in each account that deliver raw logs to the SIEM.
- **B.** Amazon Detective.
- **C.** CloudWatch Logs Insights queries across all accounts.
- **D.** Amazon Security Lake with sources enabled across the organization and the SIEM as a subscriber.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Amazon Security Lake centralizes security data in OCSF format in a customer-owned data lake across accounts and Regions.

- **A:** Incorrect. Raw logs per account are not normalized and require many pipelines.
- **B:** Incorrect. Detective helps investigations but is not a normalized log lake for third-party tools.
- **C:** Incorrect. Insights queries do not create a normalized data lake for a SIEM.
- **D:** Correct. Security Lake normalizes logs into OCSF in a customer-owned S3 data lake and provides subscriber access.

Source: https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html

</details>

### Question 6 (Security, Compliance, and Governance)

A field service app authenticates technicians and supervisors with a Cognito user pool. Both groups get temporary AWS credentials through an identity pool, but supervisors also need write access to a DynamoDB table that technicians can only read. What should the architect configure?

- **A.** IAM users for supervisors only.
- **B.** One role with write access for everyone, with the app hiding buttons for technicians.
- **C.** Cognito user pool groups with an IAM role per group, and role-based access control in the identity pool that chooses the role from the token.
- **D.** Two identity pools, one per group, with separate app builds.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Identity pools support role-based access control that maps user pool groups or claims to different IAM roles.

- **A:** Incorrect. Long-lived IAM users for app users are not recommended.
- **B:** Incorrect. Client-side hiding is not security.
- **C:** Correct. The identity pool assigns a role based on the group claim in the token.
- **D:** Incorrect. Separate builds and pools add maintenance work.

Source: https://docs.aws.amazon.com/cognito/latest/developerguide/role-based-access-control.html

</details>

### Question 7 (Operational Excellence and Automation)

X-Ray costs are high because 100% of requests are traced for a high-volume API. The team still needs traces of errors and representative samples. What should the architect configure?

- **A.** Trace 100% and increase the budget.
- **B.** X-Ray sampling rules with a reservoir and a low fixed rate.
- **C.** Use CloudTrail for tracing.
- **D.** Disable tracing in production and enable it only after customers report incidents.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

X-Ray sampling rules control the volume of traced requests.

- **A:** Incorrect. This does not reduce cost.
- **B:** Correct. Sampling reduces volume while capturing representative traces.
- **C:** Incorrect. CloudTrail does not trace requests.
- **D:** Incorrect. Traces would be missing during incidents.

Source: https://docs.aws.amazon.com/xray/latest/devguide/xray-console-sampling.html

</details>

### Question 8 (Operational Excellence and Automation)

Compliance requires that a change manager approves every production deployment and that the approval is recorded. What should the architect add to the CodePipeline pipeline?

- **A.** A manual approval action before the production stage.
- **B.** Remove the production stage.
- **C.** A longer build timeout.
- **D.** An email to the change manager after deployment, asking them to confirm that they agree with the change.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

CodePipeline manual approval actions gate stages and record approvals.

- **A:** Correct. Manual approvals record who approved and when.
- **B:** Incorrect. This prevents deployments altogether.
- **C:** Incorrect. This does not gate deployment.
- **D:** Incorrect. Approval after deployment is not a gate.

Source: https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals.html

</details>

### Question 9 (Cost-Optimized Architecture Design)

A company runs a steady fleet of Aurora, RDS, and DynamoDB workloads. It plans to migrate several RDS databases to Aurora and change instance families over the next year. It wants a database discount that remains flexible across these changes. What should the architect recommend?

- **A.** Standard RDS Reserved Instances for each current instance type, exchanged whenever an instance family changes.
- **B.** Pay On-Demand.
- **C.** Spot Instances for the databases.
- **D.** Database Savings Plans.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Database Savings Plans offer discounts for an hourly usage commitment across services such as Aurora, RDS, and DynamoDB, and stay applicable when the engine, instance family, size, or Region changes.

- **A:** Incorrect. RDS RIs are tied to engine and instance attributes and are not exchangeable in this way.
- **B:** Incorrect. On-Demand misses discounts for steady usage.
- **C:** Incorrect. Managed databases do not run on Spot.
- **D:** Correct. Database Savings Plans apply a usage commitment across supported database services and instance types.

Source: https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html

</details>

### Question 10 (Resilience, Migration, and Business Continuity)

A company is migrating Windows file servers with SMB shares, NTFS ACLs, and Active Directory integration to AWS. Users must keep the same permissions. What should the architect recommend?

- **A.** Instance store on Windows EC2.
- **B.** Amazon S3 with a bucket per share.
- **C.** FSx for Windows File Server joined to AD, with data copied by DataSync.
- **D.** Amazon EFS mounted on Windows with NFS, which supports NTFS ACLs natively for all Windows clients.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

FSx for Windows File Server provides fully managed SMB file shares with AD and NTFS ACL support.

- **A:** Incorrect. Instance store is ephemeral.
- **B:** Incorrect. S3 does not provide SMB or NTFS ACLs.
- **C:** Correct. FSx for Windows supports SMB, NTFS ACLs, and AD.
- **D:** Incorrect. EFS does not support SMB or NTFS ACLs.

Source: https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html

</details>

## More practice

Full course with 6 timed practice exams: [AWS Solutions Architect Pro SAP-C03: 6 Practice Exams (Udemy)](https://www.udemy.com/course/aws-solutions-architect-pro-sap-c03-6-practice-exams/?referralCode=B06237D7B7ECC9F5DF31)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## More SAP-C03 and DVA-C03 practice

- [SAP-C03 study guide in Spanish: how to read long scenarios, with 3 practice questions (dev.to)](https://dev.to/getnivaro/sap-c03-en-espanol-como-leer-los-escenarios-largos-y-3-preguntas-de-practica-explicadas-5afm)
- [SAP-C03 preguntas en español: 10 preguntas gratis](../sap-c03-es/)
- [DVA-C03 practice exam: free questions](../dva-c03/)
- [DVA-C03 study guide: what changed and 3 practice questions (dev.to)](https://dev.to/getnivaro/dva-c03-study-guide-what-changed-what-to-practise-and-3-practice-questions-with-explanations-1bgi)
- [SAP-C03 practice exams: 6 full timed exams (Udemy)](https://www.udemy.com/course/aws-solutions-architect-pro-sap-c03-6-practice-exams/?referralCode=B06237D7B7ECC9F5DF31)

## SAP-C03 FAQ

**How many questions are on the SAP-C03 exam?**
75 questions in 180 minutes. 65 are scored and 10 are unscored, and the passing score is 750 out of 1000.

**Are these SAP-C03 practice questions free?**
Yes. The 10 questions on this page are free, and every one shows the correct answer and why each other option is wrong.

**Are these real SAP-C03 exam questions?**
No. They are original questions written from the public exam guide and checked against the AWS documentation. Real exam dumps break the AWS certification agreement.

**Where can I take full SAP-C03 practice exams?**
The 6 timed SAP-C03 practice exams by Rayan Alami on Udemy each have 75 questions with an explanation for every option.

<script type="application/ld+json">
{"@context": "https://schema.org", "@type": "FAQPage", "mainEntity": [{"@type": "Question", "name": "How many questions are on the SAP-C03 exam?", "acceptedAnswer": {"@type": "Answer", "text": "75 questions in 180 minutes. 65 are scored and 10 are unscored, and the passing score is 750 out of 1000."}}, {"@type": "Question", "name": "Are these SAP-C03 practice questions free?", "acceptedAnswer": {"@type": "Answer", "text": "Yes. The 10 questions on this page are free, and every one shows the correct answer and why each other option is wrong."}}, {"@type": "Question", "name": "Are these real SAP-C03 exam questions?", "acceptedAnswer": {"@type": "Answer", "text": "No. They are original questions written from the public exam guide and checked against the AWS documentation. Real exam dumps break the AWS certification agreement."}}, {"@type": "Question", "name": "Where can I take full SAP-C03 practice exams?", "acceptedAnswer": {"@type": "Answer", "text": "The 6 timed SAP-C03 practice exams by Rayan Alami on Udemy each have 75 questions with an explanation for every option."}}]}
<\/script>

## Related free question sets

- [AWS Solutions Architect Associate SAA-C03: 10 free practice questions](../saa-c03/README.md)
- [AWS CloudOps Engineer Associate SOA-C03: 10 free practice questions](../soa-c03/README.md)
- [AWS Developer Associate DVA-C03: 10 free practice questions](../dva-c03/README.md)

[← All certifications](../README.md)
