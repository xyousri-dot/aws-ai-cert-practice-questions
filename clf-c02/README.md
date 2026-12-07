# CLF-C02 practice questions: 10 free questions with explanations

10 original practice questions for the **AWS Certified Cloud Practitioner** exam, written from the [official exam outline](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## CLF-C02 facts (checked 5 Dec 2026)

| Item | Value |
| --- | --- |
| Level | Foundational |
| Questions | 65 (50 scored + 15 unscored), multiple choice or multiple response |
| Time | 90 minutes |
| Price | $100 |
| Passing score | 700 (scaled 100–1000) |
| Languages | 12, including English, Arabic, French, Japanese, Korean, Portuguese (Brazil), Spanish and Chinese. Italian and German are retired after 31 December 2026 |

| Domain | Weight |
| --- | --- |
| Cloud Concepts | 24% |
| Security and Compliance | 30% |
| Cloud Technology and Services | 34% |
| Billing, Pricing, and Support | 12% |

## Questions

### Question 1 (Cloud Technology and Services)

Many Linux EC2 instances in several Availability Zones need to share the same file system at the same time. Which service fits?

- **A.** Amazon Elastic File System (Amazon EFS).
- **B.** Instance store.
- **C.** S3 Glacier Deep Archive.
- **D.** Amazon EBS, which can be attached to many instances in all Availability Zones at once.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Amazon EFS provides a serverless, elastic file system that many instances can access across AZs.

- **A:** Correct. EFS is a shared, elastic NFS file system.
- **B:** Incorrect. It is local to one host.
- **C:** Incorrect. This is archive storage.
- **D:** Incorrect. EBS is generally attached to instances in one AZ.

Source: https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html

</details>

### Question 2 (Cloud Technology and Services)

A software company wants to stream a desktop application to users' web browsers without installing it on their computers. Which service fits?

- **A.** Amazon WorkSpaces Secure Browser, which installs the application on each user's laptop.
- **B.** Amazon WorkSpaces Applications (formerly Amazon AppStream 2.0).
- **C.** Amazon SQS.
- **D.** Amazon CloudFront.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Amazon WorkSpaces Applications (formerly AppStream 2.0) is a fully managed application streaming service.

- **A:** Incorrect. It provides secure browser access to web content.
- **B:** Correct. It streams desktop applications to a browser.
- **C:** Incorrect. It is a queue.
- **D:** Incorrect. It is a CDN.

Source: https://docs.aws.amazon.com/appstream2/latest/developerguide/what-is-appstream.html

</details>

### Question 3 (Cloud Technology and Services)

A company wants to coordinate several Lambda functions in a workflow with retries, branches, and error handling. Which service fits?

- **A.** Amazon SQS FIFO queues, which define branches and retries for workflows.
- **B.** Amazon Lightsail.
- **C.** AWS Step Functions.
- **D.** Amazon CloudFront.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

AWS Step Functions is a visual workflow service to orchestrate AWS services and build distributed applications.

- **A:** Incorrect. Queues pass messages.
- **B:** Incorrect. It provides servers.
- **C:** Correct. It orchestrates workflows visually.
- **D:** Incorrect. It is a CDN.

Source: https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html

</details>

### Question 4 (Cloud Technology and Services)

A data science team wants to build, train, and deploy its own machine learning models with a fully managed service. Which service fits?

- **A.** Amazon Polly.
- **B.** Amazon SageMaker AI.
- **C.** AWS Glue.
- **D.** Amazon Rekognition, which trains any custom ML model on tabular data.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Amazon SageMaker AI is a fully managed service to build, train, and deploy machine learning models.

- **A:** Incorrect. Polly converts text to speech.
- **B:** Correct. It covers the full ML workflow.
- **C:** Incorrect. Glue prepares data.
- **D:** Incorrect. Rekognition is for image and video analysis.

Source: https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html

</details>

### Question 5 (Security and Compliance)

A company wants to know how a security group's rules changed over time and be alerted when any security group allows SSH from anywhere. Which service fits BEST?

- **A.** AWS CloudTrail Insights, which evaluates resource configurations against rules.
- **B.** AWS Config.
- **C.** Amazon Macie.
- **D.** AWS Artifact.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

AWS Config records resource configuration changes and evaluates them against rules for compliance.

- **A:** Incorrect. CloudTrail records API activity.
- **B:** Correct. Config records configuration history and evaluates rules.
- **C:** Incorrect. Macie finds sensitive data.
- **D:** Incorrect. Artifact provides reports.

Source: https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html

</details>

### Question 6 (Security and Compliance)

A company must show that its EC2 instances run on hardware dedicated to it for licensing and compliance. Which option fits?

- **A.** Spot Instances in a cluster placement group.
- **B.** Dedicated Hosts.
- **C.** Security groups.
- **D.** AWS WAF.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Amazon EC2 Dedicated Hosts provide physical servers fully dedicated to your use, which helps meet compliance and licensing needs.

- **A:** Incorrect. Spot does not provide dedicated hardware.
- **B:** Correct. A Dedicated Host is a physical server for one customer.
- **C:** Incorrect. These filter traffic.
- **D:** Incorrect. WAF filters web requests.

Source: https://docs.aws.amazon.com/whitepapers/latest/aws-overview/security-services.html

</details>

### Question 7 (Security and Compliance)

A company wants to see the compliance status of Config rules across all of its accounts and Regions in one view. What should it use?

- **A.** A separate Config dashboard opened in each account and Region one after another.
- **B.** An AWS Config aggregator.
- **C.** AWS Budgets.
- **D.** AWS Artifact.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

An aggregator collects AWS Config configuration and compliance data from multiple accounts and Regions.

- **A:** Incorrect. This is not a single view.
- **B:** Correct. It collects Config data from multiple accounts and Regions.
- **C:** Incorrect. Budgets track costs.
- **D:** Incorrect. Artifact provides reports.

Source: https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html

</details>

### Question 8 (Cloud Concepts)

A CTO asks which AWS CAF perspectives focus mainly on technical capabilities rather than business capabilities. Which TWO perspectives should be named? (Select TWO.)

- **A.** People, which focuses on the cloud infrastructure and the network design.
- **B.** Operations.
- **C.** Security.
- **D.** Governance.
- **E.** Business.

<details>
<summary>Show the answer and explanation</summary>

**Correct answers: B, C**

The Business, People, and Governance perspectives focus on business capabilities, while Platform, Security, and Operations focus on technical capabilities.

- **A:** Incorrect. People focuses on culture, skills, and change.
- **B:** Correct. Operations is one of the technical perspectives.
- **C:** Correct. Security is one of the technical perspectives.
- **D:** Incorrect. Governance focuses on program and risk management.
- **E:** Incorrect. Business focuses on business outcomes.

Source: https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/foundational-capabilities.html

</details>

### Question 9 (Cloud Concepts)

A company encrypts its data, uses IAM roles with least privilege, and enables AWS CloudTrail. Which Well-Architected pillar does this support MOST directly?

- **A.** Cost optimization.
- **B.** Sustainability.
- **C.** Operational excellence, because logs are used to automate deployments.
- **D.** Security.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

The security pillar focuses on protecting information and systems through identity, detection, infrastructure protection, and data protection.

- **A:** Incorrect. This is about costs.
- **B:** Incorrect. This is about environmental impact.
- **C:** Incorrect. This is mainly security.
- **D:** Correct. These are security controls.

Source: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html

</details>

### Question 10 (Billing, Pricing, and Support)

A company needs an experienced consulting firm to help migrate its applications to AWS. Where can it find validated partners?

- **A.** The AWS Partner Network (APN), for example through AWS Partner Solutions Finder.
- **B.** AWS Trusted Advisor.
- **C.** AWS Artifact, which lists consulting firms by compliance level.
- **D.** The AWS Health Dashboard.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

The AWS Partner Network is a global community of partners that help customers build, market, and sell solutions on AWS.

- **A:** Correct. APN partners include consulting and services partners.
- **B:** Incorrect. It gives recommendations.
- **C:** Incorrect. Artifact provides reports.
- **D:** Incorrect. It shows service events.

Source: https://docs.aws.amazon.com/partner-central/latest/getting-started/what-is-partner-central.html

</details>

## More practice

Full course with 6 timed practice exams: [AWS Cloud Practitioner CLF-C02: 6 Practice Exams (Udemy)](https://www.udemy.com/course/aws-cloud-practitioner-clf-c02-6-practice-exams/?referralCode=A620B6994455C8806799)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## Related free question sets

- [AWS AI Practitioner AIF-C01: 10 free practice questions](../aif-c01/README.md)
- [AWS Solutions Architect Associate SAA-C03: 10 free practice questions](../saa-c03/README.md)
- [AWS Developer Associate DVA-C03: 10 free practice questions](../dva-c03/README.md)

[← All certifications](../README.md)
