---
title: "DVA-C03 Practice Exam: Free Questions 2026 with Answers"
description: "Free DVA-C03 practice exam questions for 2026 with answers and explanations. 10 original AWS Developer Associate questions, plus exam facts and domain weights."
last_modified_at: 2026-12-13
---

# DVA-C03 practice questions: 10 free questions with explanations

10 original practice questions for the **AWS Certified Developer – Associate** exam, written from the [official exam outline](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## DVA-C03 facts (checked 5 Dec 2026)

| Item | Value |
| --- | --- |
| Level | Associate |
| Questions | 65 (50 scored + 15 unscored), multiple choice or multiple response |
| Time | 130 minutes |
| Price | $150 |
| Passing score | 720 (scaled 100–1000) |
| Languages | English, Japanese, Korean, Portuguese (Brazil), Simplified Chinese, Spanish (Latin America) |

| Domain | Weight |
| --- | --- |
| Development with AWS Services | 30% |
| Security | 26% |
| Testing and Deployment | 22% |
| Troubleshooting and Optimization | 22% |

## Questions

### Question 1 (Development with AWS Services)

A Lambda function must generate a sales report every weekday at 07:00 Europe/Brussels time, including correct handling of daylight saving time changes. Which solution is the simplest?

- **A.** Configure an SQS delay queue with a 24-hour delay.
- **B.** Run a cron job on a dedicated Amazon EC2 instance that invokes the function through the AWS CLI at 07:00 local time every weekday.
- **C.** Put a loop with sleep() inside the Lambda function that waits until 07:00.
- **D.** Create an EventBridge Scheduler cron schedule in the Europe/Brussels time zone that targets the function.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

EventBridge Scheduler is the serverless scheduler for one-time and recurring invocations, with time zone support.

- **A:** Incorrect. The SQS maximum delay is 15 minutes.
- **B:** Incorrect. This adds a server to manage and a single point of failure.
- **C:** Incorrect. Lambda has a 15-minute maximum timeout, and idle waiting is wasteful.
- **D:** Correct. EventBridge Scheduler supports cron and rate expressions with a time zone, and it handles daylight saving time.

Source: https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html

</details>

### Question 2 (Development with AWS Services)

An application produces JSON clickstream records that must be converted to a cleaned format and delivered in batches to Amazon S3 for analytics, with no servers or consumer code to manage. Which solution meets this requirement?

- **A.** Amazon SNS with an S3 bucket subscribed directly to the topic.
- **B.** Amazon SQS with a Lambda function that writes every message as a separate S3 object.
- **C.** Amazon Data Firehose with a Lambda transformation function and S3 as the destination.
- **D.** Amazon Kinesis Data Streams with a self-managed KCL consumer application on Amazon EC2 instances.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Use Data Firehose for managed delivery of streaming data to S3 and other destinations, with optional Lambda-based transformation.

- **A:** Incorrect. S3 buckets cannot subscribe to SNS topics.
- **B:** Incorrect. One object per record produces many small files and requires custom code.
- **C:** Correct. Firehose buffers, optionally transforms with Lambda, and delivers to S3 as a fully managed service.
- **D:** Incorrect. This requires managing consumer code and servers.

Source: https://docs.aws.amazon.com/firehose/latest/dev/data-transformation.html

</details>

### Question 3 (Development with AWS Services)

A team builds a GraphQL API with AWS AppSync. A field must read an item from DynamoDB with simple request mapping logic, and the team prefers not to manage Lambda functions or VTL templates. What should the developer use?

- **A.** A Lambda resolver for each field, written in Python.
- **B.** An AppSync JavaScript resolver with a DynamoDB data source.
- **C.** An AppSync HTTP data source that calls the public DynamoDB endpoint without signing.
- **D.** An API Gateway REST API in front of AppSync that converts GraphQL queries to DynamoDB calls.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

AppSync supports JavaScript resolvers and pipeline resolvers that work directly with data sources such as DynamoDB.

- **A:** Incorrect. This requires the Lambda functions that the team wants to avoid.
- **B:** Correct. AppSync JavaScript resolvers run on the APPSYNC_JS runtime and call data sources directly.
- **C:** Incorrect. DynamoDB requests must be signed; the DynamoDB data source handles this.
- **D:** Incorrect. This adds a layer that AppSync does not need.

Source: https://docs.aws.amazon.com/appsync/latest/devguide/resolver-reference-overview-js.html

</details>

### Question 4 (Security)

Mobile users get credentials from a Cognito identity pool. Each user must only read and write objects under their own prefix in a shared S3 bucket. How can one policy do this for all users?

- **A.** Create one IAM role per user with a policy that lists that user's prefix.
- **B.** Use a bucket policy that allows all authenticated users to access all prefixes.
- **C.** Check the prefix in the mobile app before each upload.
- **D.** Use the policy variable ${cognito-identity.amazonaws.com:sub} in the resource ARN.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

IAM policy variables create per-user permissions in a single policy.

- **A:** Incorrect. This does not scale.
- **B:** Incorrect. Users could read each other's data.
- **C:** Incorrect. Client-side checks can be bypassed.
- **D:** Correct. The variable is replaced with each user's identity ID when the policy is evaluated.

Source: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_variables.html

</details>

### Question 5 (Security)

Applications in a VPC reach S3 through a gateway endpoint. Security wants to stop data from being copied to buckets outside the company through this endpoint. What should the developer add?

- **A.** A NACL rule that blocks the IP ranges of other buckets.
- **B.** A security group on the gateway endpoint that blocks all outbound traffic to other buckets.
- **C.** S3 Transfer Acceleration on the company's buckets.
- **D.** An endpoint policy that only allows the company's buckets.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

VPC endpoint policies help prevent data exfiltration through endpoints.

- **A:** Incorrect. All buckets share the same S3 IP ranges.
- **B:** Incorrect. Gateway endpoints do not use security groups.
- **C:** Incorrect. Acceleration does not restrict access.
- **D:** Correct. Endpoint policies limit which resources can be accessed through the endpoint.

Source: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html

</details>

### Question 6 (Security)

A Lambda function is invoked by S3 event notifications. Its resource-based policy allows s3.amazonaws.com without conditions. Security wants to make sure that only the company's bucket in its own account can invoke the function. What should be added?

- **A.** aws:SourceArn and aws:SourceAccount conditions in the function's resource policy.
- **B.** A longer function timeout.
- **C.** An IAM user for S3 with access keys.
- **D.** A VPC configuration on the function so that S3 calls it privately.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Use aws:SourceArn and aws:SourceAccount when granting service principals access to resources.

- **A:** Correct. These conditions prevent the confused deputy problem by limiting the source bucket and account.
- **B:** Incorrect. Timeouts are not access controls.
- **C:** Incorrect. Services do not use IAM users.
- **D:** Incorrect. VPC settings do not control who invokes the function.

Source: https://docs.aws.amazon.com/lambda/latest/dg/access-control-resource-based.html

</details>

### Question 7 (Testing and Deployment)

A team deploys to an EC2 Auto Scaling group with CodeDeploy. They need zero downtime and the ability to keep the old instances running until the new ones are healthy and receive traffic. Which deployment type should they choose?

- **A.** In-place deployment with the AllAtOnce configuration.
- **B.** In-place deployment with the OneAtATime configuration.
- **C.** Blue/green deployment.
- **D.** A manual deployment with scp to each instance.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Blue/green deployments with CodeDeploy provide new instances and quick rollback for EC2.

- **A:** Incorrect. All instances are updated at once, which can cause downtime.
- **B:** Incorrect. Old instances are updated in place, so they are not kept as a fallback.
- **C:** Correct. CodeDeploy creates replacement instances and moves load balancer traffic before terminating the old ones.
- **D:** Incorrect. This is error-prone and offers no traffic control.

Source: https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html

</details>

### Question 8 (Testing and Deployment)

A team wants to deploy a Lambda function as a container image from its CI pipeline. Which TWO steps are required? (Select TWO.)

- **A.** Create an ECS cluster to run the image.
- **B.** Push the image to a public Docker Hub repository.
- **C.** Open port 22 in the image for Lambda.
- **D.** Update the function with the new image URI (for example aws lambda update-function-code --image-uri).
- **E.** Push the image to an Amazon ECR repository.

<details>
<summary>Show the answer and explanation</summary>

**Correct answers: D, E**

Lambda container images up to 10 GB are stored in ECR and deployed by updating the image URI.

- **A:** Incorrect. Lambda runs the image itself; no ECS cluster is needed.
- **B:** Incorrect. Lambda requires images in Amazon ECR.
- **C:** Incorrect. Lambda does not use SSH.
- **D:** Correct. The function must point to the new image to use it.
- **E:** Correct. Lambda pulls container images from ECR.

Source: https://docs.aws.amazon.com/lambda/latest/dg/images-create.html

</details>

### Question 9 (Troubleshooting and Optimization)

A DynamoDB table occasionally throttles requests, and the team suspects that a few partition keys receive most of the traffic. How can the developer identify the most accessed and most throttled keys?

- **A.** Run a full table Scan and count the items for each partition key value.
- **B.** Enable CloudWatch Contributor Insights for DynamoDB on the table.
- **C.** Enable DynamoDB Streams and count the keys in a Lambda function.
- **D.** Enable point-in-time recovery and compare the backups taken at different times.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

CloudWatch Contributor Insights for DynamoDB identifies hot keys and traffic patterns.

- **A:** Incorrect. Item counts do not show request traffic.
- **B:** Correct. Contributor Insights shows the most accessed and most throttled keys in the table and its indexes.
- **C:** Incorrect. Streams only contain writes, not reads or throttled requests.
- **D:** Incorrect. Backups show data, not access patterns.

Source: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/contributorinsights_HowItWorks.html

</details>

### Question 10 (Troubleshooting and Optimization)

A Lambda function returns 'Rate exceeded' (TooManyRequestsException) errors during moderate traffic, while other functions in the account scale normally. The account's concurrency quota is far from reached. What should the developer check FIRST?

- **A.** Whether X-Ray tracing is enabled.
- **B.** Whether the function's memory is too high.
- **C.** Whether the deployment package is a .zip file.
- **D.** Whether the function has a low reserved concurrency setting that caps its maximum concurrent executions.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Check the Throttles and ConcurrentExecutions metrics and the function's reserved concurrency when only one function is throttled.

- **A:** Incorrect. Tracing does not throttle invocations.
- **B:** Incorrect. Memory affects CPU and cost, not throttling.
- **C:** Incorrect. The package type does not cause throttling.
- **D:** Correct. Reserved concurrency both guarantees and limits a function's concurrency; invocations beyond it are throttled.

Source: https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html

</details>

## More practice

Full course with 6 timed practice exams: [AWS Developer Associate DVA-C03: 6 Practice Exams (Udemy)](https://www.udemy.com/course/aws-developer-associate-dva-c03-6-practice-exams-2026/?referralCode=78D5DF1CE391019E7D8D)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## More DVA-C03 and SAP-C03 practice

- [DVA-C03 study guide: what changed, what to practise, and 3 practice questions (dev.to)](https://dev.to/getnivaro/dva-c03-study-guide-what-changed-what-to-practise-and-3-practice-questions-with-explanations-1bgi)
- [DVA-C03 preguntas en español: 10 preguntas gratis](../dva-c03-es/)
- [SAP-C03 practice questions](../sap-c03/)
- [DVA-C03 practice exams: 6 full timed exams (Udemy)](https://www.udemy.com/course/aws-developer-associate-dva-c03-6-practice-exams-2026/?referralCode=78D5DF1CE391019E7D8D)

## DVA-C03 FAQ

**How many questions are on the DVA-C03 exam?**
65 questions in 130 minutes. 50 are scored and 15 are unscored, and the passing score is 720 out of 1000.

**What changed in DVA-C03 compared with DVA-C02?**
DVA-C03 replaced DVA-C02 on 1 December 2026. Most of the exam is still Lambda, API Gateway, DynamoDB, messaging and CI/CD, with new security topics around AI services.

**Are these DVA-C03 practice questions free?**
Yes. The 10 questions on this page are free, and every one shows the correct answer and why each other option is wrong.

**Where can I take full DVA-C03 practice exams?**
The 6 timed DVA-C03 practice exams by Rayan Alami on Udemy each explain every answer option.

<script type="application/ld+json">
{"@context": "https://schema.org", "@type": "FAQPage", "mainEntity": [{"@type": "Question", "name": "How many questions are on the DVA-C03 exam?", "acceptedAnswer": {"@type": "Answer", "text": "65 questions in 130 minutes. 50 are scored and 15 are unscored, and the passing score is 720 out of 1000."}}, {"@type": "Question", "name": "What changed in DVA-C03 compared with DVA-C02?", "acceptedAnswer": {"@type": "Answer", "text": "DVA-C03 replaced DVA-C02 on 1 December 2026. Most of the exam is still Lambda, API Gateway, DynamoDB, messaging and CI/CD, with new security topics around AI services."}}, {"@type": "Question", "name": "Are these DVA-C03 practice questions free?", "acceptedAnswer": {"@type": "Answer", "text": "Yes. The 10 questions on this page are free, and every one shows the correct answer and why each other option is wrong."}}, {"@type": "Question", "name": "Where can I take full DVA-C03 practice exams?", "acceptedAnswer": {"@type": "Answer", "text": "The 6 timed DVA-C03 practice exams by Rayan Alami on Udemy each explain every answer option."}}]}
<\/script>

## Related free question sets

- [AWS Solutions Architect Associate SAA-C03: 10 free practice questions](../saa-c03/README.md)
- [AWS CloudOps Engineer Associate SOA-C03: 10 free practice questions](../soa-c03/README.md)
- [AWS Generative AI Developer Pro AIP-C01: 10 free practice questions](../aip-c01/README.md)

[← All certifications](../README.md)
