# SAA-C03 practice questions: 10 free questions with explanations

10 original practice questions for the **AWS Certified Solutions Architect – Associate** exam, written from the [official exam outline](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## SAA-C03 facts (checked 5 Dec 2026)

| Item | Value |
| --- | --- |
| Level | Associate |
| Questions | 65 (50 scored + 15 unscored), multiple choice or multiple response |
| Time | 130 minutes |
| Price | $150 |
| Passing score | 720 (scaled 100–1000) |
| Languages | English, French, Italian, Japanese, Korean, Portuguese (Brazil), Spanish (Latin America), Spanish (Spain), Simplified and Traditional Chinese. Italian is retired after 31 December 2026 |

| Domain | Weight |
| --- | --- |
| Design Secure Architectures | 30% |
| Design Resilient Architectures | 26% |
| Design High-Performing Architectures | 24% |
| Design Cost-Optimized Architectures | 20% |

## Questions

### Question 1 (Design Secure Architectures)

An application needs dozens of configuration values, a few of which are API keys that must be encrypted. The values change rarely, and automatic rotation is not required. The company wants the LOWEST cost option. What should the architect choose?

- **A.** DynamoDB with client-side encryption.
- **B.** An encrypted file in an S3 bucket that every instance downloads.
- **C.** AWS Secrets Manager for all values.
- **D.** Systems Manager Parameter Store standard parameters with SecureString for the API keys.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Parameter Store offers hierarchical configuration storage, with SecureString parameters encrypted by KMS and no charge for standard parameters.

- **A:** Incorrect. This requires custom code for a common need.
- **B:** Incorrect. This needs custom access and versioning logic.
- **C:** Incorrect. Secrets Manager charges per secret and is meant for rotation use cases.
- **D:** Correct. Standard parameters have no extra charge, and SecureString encrypts values with KMS.

Source: https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html

</details>

### Question 2 (Design Secure Architectures)

Customers upload files to an S3 bucket that are later processed by internal systems. Security wants every new object scanned for malware automatically, without managing scanning servers. What should the architect use?

- **A.** An EC2 fleet with open-source antivirus that polls the bucket every hour.
- **B.** Amazon Macie automated sensitive data discovery.
- **C.** Amazon Inspector Lambda code scanning.
- **D.** Amazon GuardDuty Malware Protection for S3 on the bucket.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

GuardDuty Malware Protection for S3 scans newly uploaded objects for malware and reports results, with no infrastructure to manage.

- **A:** Incorrect. This works but requires managing servers and custom code.
- **B:** Incorrect. Macie finds sensitive data, not malware.
- **C:** Incorrect. This scans Lambda code for vulnerabilities, not uploaded files.
- **D:** Correct. GuardDuty scans new objects and can tag the scan result.

Source: https://docs.aws.amazon.com/guardduty/latest/ug/gdu-malware-protection-s3.html

</details>

### Question 3 (Design Secure Architectures)

A company prepares for a PCI DSS audit every year. Collecting evidence from AWS resources takes weeks of manual screenshots. Which service can continuously collect evidence mapped to a framework?

- **A.** AWS Artifact.
- **B.** AWS Audit Manager.
- **C.** Amazon Inspector.
- **D.** AWS CloudFormation.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

AWS Audit Manager continuously collects evidence from your AWS usage and maps it to frameworks such as PCI DSS and HIPAA.

- **A:** Incorrect. Artifact provides AWS's own compliance reports.
- **B:** Correct. Audit Manager collects evidence automatically using prebuilt frameworks.
- **C:** Incorrect. Inspector reports vulnerabilities.
- **D:** Incorrect. CloudFormation deploys resources.

Source: https://docs.aws.amazon.com/audit-manager/latest/userguide/what-is.html

</details>

### Question 4 (Design Resilient Architectures)

Before an instance in an Auto Scaling group is terminated, the application must upload its local log files to Amazon S3. Scale-in events currently lose these logs. What should the architect use?

- **A.** A longer health check grace period on the Auto Scaling group.
- **B.** A step scaling policy with a cooldown period of 10 minutes after every scale-in activity.
- **C.** A termination lifecycle hook that pauses termination until the upload finishes.
- **D.** Termination protection on all instances of the group.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Lifecycle hooks let you run custom actions when instances launch or terminate, such as saving logs before termination.

- **A:** Incorrect. This affects new instances, not terminating ones.
- **B:** Incorrect. Cooldowns delay scaling decisions, not termination tasks.
- **C:** Correct. The instance waits in Terminating:Wait while the logs are copied.
- **D:** Incorrect. Auto Scaling scale-in would then be blocked entirely.

Source: https://docs.aws.amazon.com/autoscaling/ec2/userguide/lifecycle-hooks.html

</details>

### Question 5 (Design Resilient Architectures)

A company wants changes in a production bucket to be copied to a log analysis bucket in the same Region but owned by another account. Which TWO requirements must be met? (Select TWO.)

- **A.** S3 Versioning enabled on both the source and destination buckets.
- **B.** Both buckets in different Regions.
- **C.** S3 Transfer Acceleration on the destination bucket.
- **D.** An IAM role that S3 can assume to replicate objects, and a destination bucket policy that allows it.
- **E.** Object Lock on the source bucket.

<details>
<summary>Show the answer and explanation</summary>

**Correct answers: A, D**

S3 replication requires versioning, an IAM role for S3, and permissions on the destination; SRR copies within a Region and CRR across Regions.

- **A:** Correct. Replication requires versioning on both buckets.
- **B:** Incorrect. Same-Region Replication supports buckets in the same Region.
- **C:** Incorrect. Acceleration is not related to replication.
- **D:** Correct. The role writes into the other account's bucket.
- **E:** Incorrect. Object Lock is optional.

Source: https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html

</details>

### Question 6 (Design Resilient Architectures)

A database team must test a recovery of an RDS for PostgreSQL database to its state from 3 hours ago, without affecting production. What happens when they perform a point-in-time restore?

- **A.** A read replica is promoted automatically.
- **B.** A new DB instance is created with the data as of the selected time.
- **C.** The newest automated snapshot is overwritten with the restored state.
- **D.** The production DB instance is rolled back in place to the selected time.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Point-in-time recovery always creates a new DB instance from automated backups and transaction logs.

- **A:** Incorrect. PITR does not use replicas.
- **B:** Correct. Production keeps running unchanged.
- **C:** Incorrect. Snapshots are not modified.
- **D:** Incorrect. PITR does not change the source instance.

Source: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html

</details>

### Question 7 (Design High-Performing Architectures)

A company deploys the same API in four Regions. Users should be routed to the Region that gives them the lowest network latency. Which Route 53 routing policy should be used?

- **A.** Latency-based routing.
- **B.** Weighted routing with equal weights.
- **C.** Failover routing.
- **D.** Geolocation routing based on the user's country.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Latency-based routing directs users to the Region with the lowest latency, based on AWS latency measurements.

- **A:** Correct. Route 53 routes to the Region with the lowest measured latency.
- **B:** Incorrect. Users would be distributed randomly.
- **C:** Incorrect. Failover is active-passive.
- **D:** Incorrect. The nearest country is not always the lowest-latency Region.

Source: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-latency.html

</details>

### Question 8 (Design High-Performing Architectures)

A DynamoDB table uses the order date as its partition key. Every write today goes to the same partition key value, and writes are throttled although the table has enough total capacity. What should the architect do?

- **A.** Use a high-cardinality partition key, such as order ID, or add a random suffix.
- **B.** Increase the read capacity units of the table.
- **C.** Enable DynamoDB Streams on the table to capture every write.
- **D.** Create a global secondary index on the order date.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Uniform distribution across partition key values avoids hot partitions; write sharding with suffixes helps for low-cardinality keys.

- **A:** Correct. Writes spread across many partitions.
- **B:** Incorrect. The problem is hot write partitions, not reads.
- **C:** Incorrect. Streams do not change write distribution.
- **D:** Incorrect. The base table still has the hot key.

Source: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html

</details>

### Question 9 (Design Cost-Optimized Architectures)

A website serves 200 TB per month directly from EC2 to the internet. Most content is static. How can the architect reduce data transfer costs?

- **A.** Add a NAT gateway.
- **B.** Move the instances to a larger instance type with more network bandwidth.
- **C.** Serve the content through CloudFront with S3 or EC2 as origin.
- **D.** Use Elastic IP addresses.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

CloudFront often has lower internet data transfer prices, and transfer from AWS origins to CloudFront is not charged.

- **A:** Incorrect. This adds costs.
- **B:** Incorrect. Bandwidth does not reduce transfer charges.
- **C:** Correct. Data transfer from AWS origins to CloudFront is free, and caching lowers origin load.
- **D:** Incorrect. IPs do not reduce transfer charges.

Source: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html

</details>

### Question 10 (Design Cost-Optimized Architectures)

A company stores tape backups on premises in an expensive tape library and offsite vault. It wants to keep using its backup software but reduce costs. What should the architect recommend?

- **A.** AWS Storage Gateway Tape Gateway with archiving to S3 Glacier storage classes.
- **B.** Use Amazon EFS for tape images.
- **C.** Buy a larger on-premises tape library and keep the offsite vault contract for the old tapes.
- **D.** Use AWS Snowball Edge every week.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Tape Gateway presents a virtual tape library to backup software and archives tapes to low-cost S3 Glacier classes.

- **A:** Correct. Virtual tapes replace physical media.
- **B:** Incorrect. EFS costs more for archives.
- **C:** Incorrect. This keeps the costs.
- **D:** Incorrect. This is manual and costly.

Source: https://docs.aws.amazon.com/storagegateway/latest/vgw/WhatIsStorageGateway.html

</details>

## More practice

Full course with 6 timed practice exams: [AWS Solutions Architect Associate SAA-C03: 6 Practice Exams (Udemy)](https://www.udemy.com/course/aws-solutions-architect-associate-saa-c03-6-practice-exams-q/?referralCode=0CA3540A13F1C388F157)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## Related free question sets

- [AWS Cloud Practitioner CLF-C02: 10 free practice questions](../clf-c02/README.md)
- [AWS Developer Associate DVA-C03: 10 free practice questions](../dva-c03/README.md)
- [AWS Solutions Architect Professional SAP-C03: 10 free practice questions](../sap-c03/README.md)

[← All certifications](../README.md)
