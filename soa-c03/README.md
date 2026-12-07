# SOA-C03 practice questions: 10 free questions with explanations

10 original practice questions for the **AWS Certified CloudOps Engineer – Associate** exam, written from the [official exam outline](https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## SOA-C03 facts (checked 5 Dec 2026)

| Item | Value |
| --- | --- |
| Level | Associate |
| Questions | 65 (50 scored + 15 unscored), multiple choice or multiple response |
| Time | 130 minutes |
| Price | $150 |
| Passing score | 720 (scaled 100–1000) |
| Languages | English and Japanese (Korean and Simplified Chinese were retired after 19 November 2026) |

| Domain | Weight |
| --- | --- |
| Monitoring, Logging, Analysis, Remediation, and Performance Optimization | 22% |
| Reliability and Business Continuity | 22% |
| Deployment, Provisioning, and Automation | 22% |
| Security and Compliance | 16% |
| Networking and Content Delivery | 18% |

## Questions

### Question 1 (Monitoring, Logging, Analysis, Remediation, and Performance Optimization)

When a CloudWatch alarm reports that disk space on a Linux EC2 instance is low, a CloudOps engineer wants to clean temporary files and send a notification automatically. Which TWO components are needed? (Select TWO.)

- **A.** An EventBridge rule that matches the alarm state change to ALARM.
- **B.** An Amazon Inspector scan of the instance.
- **C.** An AWS Config conformance pack that checks free disk space.
- **D.** A CloudFront function on the instance's public endpoint.
- **E.** A Systems Manager Automation runbook that runs the cleanup command on the instance.

<details>
<summary>Show the answer and explanation</summary>

**Correct answers: A, E**

Alarm state changes are sent to EventBridge, where a rule can start a Systems Manager Automation runbook as its target to perform the remediation.

- **A:** Correct. The rule detects the alarm event and starts the remediation.
- **B:** Incorrect. Inspector finds software vulnerabilities, not low disk space.
- **C:** Incorrect. Config evaluates resource configurations, not disk usage inside the OS.
- **D:** Incorrect. CloudFront functions run at the edge on HTTP requests.
- **E:** Correct. The runbook performs the remediation steps, for example with aws:runCommand.

Source: https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-documents.html

</details>

### Question 2 (Monitoring, Logging, Analysis, Remediation, and Performance Optimization)

A platform team wants Grafana dashboards that combine metrics from Amazon CloudWatch, Amazon Managed Service for Prometheus, and AWS X-Ray, with single sign-on through IAM Identity Center, without managing Grafana servers. What should they use?

- **A.** Amazon Managed Grafana.
- **B.** AWS Compute Optimizer.
- **C.** Amazon OpenSearch Dashboards only.
- **D.** CloudWatch dashboards shared by email.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Amazon Managed Grafana is a fully managed and secure data visualization service that you can use to instantly query, correlate, and visualize operational metrics, logs, and traces from multiple sources.

- **A:** Correct. Amazon Managed Grafana is a fully managed service for Grafana dashboards with data sources such as CloudWatch and AMP, and SSO through IAM Identity Center.
- **B:** Incorrect. Compute Optimizer gives sizing recommendations, not dashboards.
- **C:** Incorrect. OpenSearch Dashboards visualize OpenSearch data, not a managed Grafana with these sources.
- **D:** Incorrect. CloudWatch dashboards do not natively combine Prometheus and Grafana plugins the same way.

Source: https://docs.aws.amazon.com/grafana/latest/userguide/what-is-Amazon-Managed-Service-Grafana.html

</details>

### Question 3 (Deployment, Provisioning, and Automation)

A CloudOps engineer must run an Automation runbook on instances in several AWS accounts and Regions from one central account. Which Systems Manager Automation feature supports this?

- **A.** Automation multi-account and multi-Region execution, using a central management account.
- **B.** AWS Resource Access Manager (RAM) resource shares for the Automation runbook.
- **C.** Amazon CloudWatch cross-account observability between the accounts, to view metrics and logs from one account.
- **D.** Systems Manager Session Manager port forwarding sessions to each managed instance in the other accounts and Regions.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

AWS Systems Manager Automation can run automations across multiple AWS accounts and AWS Regions from a central account.

- **A:** Correct. Automation can run across accounts and Regions with target locations and roles.
- **B:** Incorrect. RAM shares resources such as subnets; Automation multi-account execution uses its own mechanisms.
- **C:** Incorrect. This shares monitoring data; it does not execute Automation.
- **D:** Incorrect. Session Manager gives interactive access; it does not run runbooks across accounts.

Source: https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation-multiple.html

</details>

### Question 4 (Deployment, Provisioning, and Automation)

A team wants to standardize how EC2 instances are launched in Auto Scaling groups, including AMI, instance type, security groups, and user data. They also want to keep multiple versions of this configuration and roll back to an earlier version. What should they use?

- **A.** A CloudFormation stack policy.
- **B.** An EC2 launch template with versioning.
- **C.** An EC2 launch configuration, which cannot be modified or versioned.
- **D.** AWS Service Catalog portfolios only.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

A launch template specifies instance configuration information. You can create multiple versions of a launch template.

- **A:** Incorrect. Stack policies protect resources from updates; they are not launch configurations for ASGs.
- **B:** Correct. Launch templates support multiple versions for instance configuration.
- **C:** Incorrect. Launch configurations cannot be changed after creation and do not support versions.
- **D:** Incorrect. Service Catalog can offer products, but launch templates are the native versioned launch definition for EC2 and Auto Scaling.

Source: https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-launch-template.html

</details>

### Question 5 (Reliability and Business Continuity)

Before an Auto Scaling group terminates an instance during scale-in, the application must upload its local log files to Amazon S3. Logs are being lost today. What should the engineer do?

- **A.** Use a scheduled action to stop scale-in at night.
- **B.** Increase the health check grace period to 30 minutes.
- **C.** Add a termination lifecycle hook and upload the logs during the wait state.
- **D.** Enable instance scale-in protection on every instance in the Auto Scaling group.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Lifecycle hooks put instances in a wait state during launch or termination so that custom actions can run, such as downloading data at launch or saving logs before termination.

- **A:** Incorrect. This does not ensure logs are uploaded when instances are terminated.
- **B:** Incorrect. The grace period applies after launch, not before termination.
- **C:** Correct. The hook pauses termination until the upload is done or the timeout ends.
- **D:** Incorrect. This would block scale-in completely.

Source: https://docs.aws.amazon.com/autoscaling/ec2/userguide/lifecycle-hooks.html

</details>

### Question 6 (Reliability and Business Continuity)

A team uses Amazon FSx for NetApp ONTAP. Users often delete files by mistake, and the team wants users to restore their own files from a snapshot within minutes, without administrator involvement and without restoring a whole volume. Which feature supports this?

- **A.** An AWS Backup cross-Region copy of the FSx for ONTAP backups, restored by administrators.
- **B.** FSx for ONTAP volume replication with NetApp SnapMirror to another AWS Region for disaster recovery.
- **C.** An S3 Lifecycle rule on the bucket that stores exported files from the volumes, moving them to cheaper storage.
- **D.** Snapshots with the .snapshot directory visible to clients, so users can copy earlier versions themselves.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Amazon FSx for NetApp ONTAP snapshots are point-in-time images of volumes. Users can view and restore individual files or directories from snapshots.

- **A:** Incorrect. Backups restore to new volumes and are for administrators.
- **B:** Incorrect. SnapMirror replicates data for DR; it does not give users self-service file restore.
- **C:** Incorrect. Lifecycle rules manage S3 objects, not FSx files.
- **D:** Correct. FSx for ONTAP snapshots let users restore individual files from the .snapshot directory.

Source: https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/using-snapshots.html

</details>

### Question 7 (Networking and Content Delivery)

A security team uses AWS Network Firewall with stateful rules written in Suricata-compatible format. They want to inspect traffic for intrusion signatures and block matches. Which rule type in Network Firewall supports Suricata-compatible IPS rules?

- **A.** Stateless rule groups only.
- **B.** Stateful Suricata-compatible rule groups.
- **C.** Security group rules.
- **D.** Route 53 Resolver DNS Firewall rules.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

AWS Network Firewall supports stateful rule groups that use Suricata-compatible IPS rules.

- **A:** Incorrect. Stateless rules inspect packets individually and do not use Suricata IPS signatures.
- **B:** Correct. Network Firewall supports Suricata-compatible stateful rules for IPS.
- **C:** Incorrect. Security groups filter by IP and port.
- **D:** Incorrect. DNS Firewall filters DNS queries.

Source: https://docs.aws.amazon.com/network-firewall/latest/developerguide/suricata-limitations-caveats.html

</details>

### Question 8 (Networking and Content Delivery)

A company has an internal web application behind an Application Load Balancer. They want the ALB to authenticate users with an OpenID Connect (OIDC) identity provider before forwarding requests to the application, without implementing authentication in the application. What should they configure?

- **A.** An ALB listener rule with an authenticate action that uses an OIDC identity provider.
- **B.** A security group on the ALB that allows HTTP traffic only from the IP ranges of authenticated users.
- **C.** VPC Flow Logs enabled on the network interfaces of the instances behind the load balancer.
- **D.** Route 53 health checks that monitor the health of the load balancer endpoints.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Application Load Balancers can authenticate users as they access applications. You can configure a listener rule with an authenticate action using Amazon Cognito or an OIDC-compliant identity provider.

- **A:** Correct. ALB can authenticate users through OIDC or Amazon Cognito before routing requests.
- **B:** Incorrect. Security groups do not authenticate users.
- **C:** Incorrect. Flow logs do not authenticate users.
- **D:** Incorrect. Health checks monitor endpoints; they do not authenticate users.

Source: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-authenticate-users.html

</details>

### Question 9 (Security and Compliance)

A security group in production was deleted yesterday, and the team needs to know who deleted it and from which IP address. CloudTrail has only the default configuration. Where can the engineer find this information the FASTEST?

- **A.** AWS Config conformance pack reports for the VPC.
- **B.** CloudTrail Event history, filtered by DeleteSecurityGroup.
- **C.** The EC2 instance system log.
- **D.** VPC Flow Logs for the VPC.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

CloudTrail Event history provides a viewable, searchable record of the past 90 days of management events in a Region, including the identity, time, and source IP address of each call.

- **A:** Incorrect. Conformance packs check compliance; they do not show who made a call.
- **B:** Correct. Event history shows the last 90 days of management events without any setup.
- **C:** Incorrect. The OS log has no information about API calls.
- **D:** Incorrect. Flow logs record network traffic, not API calls.

Source: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html

</details>

### Question 10 (Security and Compliance)

The security team uses AWS Security Hub in four Regions. They want to see and manage all findings from all Regions in one place. What should the engineer configure?

- **A.** Security Hub cross-Region aggregation.
- **B.** AWS Config aggregators.
- **C.** An Amazon Athena table for each Region.
- **D.** An SCP that blocks Security Hub outside one Region so all findings are created there.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Security Hub cross-Region aggregation replicates findings, insights, and updates from linked Regions to a home Region, where you can view and manage them centrally.

- **A:** Correct. Findings from linked Regions are replicated to the home Region.
- **B:** Incorrect. These aggregate Config data, not Security Hub findings.
- **C:** Incorrect. This needs custom export and queries.
- **D:** Incorrect. This would stop collecting findings in other Regions.

Source: https://docs.aws.amazon.com/securityhub/latest/userguide/finding-aggregation.html

</details>

## More practice

Full course with 6 timed practice exams: [AWS CloudOps Engineer Associate SOA-C03: 6 Practice Exams (Udemy)](https://www.udemy.com/course/aws-cloudops-engineer-associate-soa-c03-2-practice-exams/?referralCode=4E98D4352C984A628C55)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## Related free question sets

- [AWS Solutions Architect Associate SAA-C03: 10 free practice questions](../saa-c03/README.md)
- [AWS Developer Associate DVA-C03: 10 free practice questions](../dva-c03/README.md)
- [AWS Solutions Architect Professional SAP-C03: 10 free practice questions](../sap-c03/README.md)

[← All certifications](../README.md)
