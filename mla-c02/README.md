# MLA-C02 practice questions: 10 free questions with explanations

10 original practice questions for the **AWS Certified Machine Learning Engineer – Associate** exam, written from the [official exam outline](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## MLA-C02 facts (checked 5 Dec 2026)

| Item | Value |
| --- | --- |
| Questions (beta) | 85 |
| Time (beta) | 170 minutes |
| Passing score | 720 (scaled 100–1000) |

| Domain | Weight |
| --- | --- |
| Data Preparation for ML and AI | 28% |
| ML Model and Foundation Model (FM) Development | 24% |
| Deployment and Orchestration of ML and AI Workflows | 24% |
| Operating, Monitoring, and Securing ML and AI Solutions | 24% |

## Questions

### Question 1 (Data Preparation for ML and AI)

A team runs repeated distributed training jobs on a 30 TB image dataset in S3. Each job reads the data many times and needs very high throughput to many GPU instances at once. Which storage option is MOST appropriate?

- **A.** Amazon S3 Glacier Instant Retrieval for the dataset.
- **B.** One large gp3 EBS volume per instance with data copied before each job.
- **C.** Amazon EFS One Zone with bursting throughput.
- **D.** Amazon FSx for Lustre linked to the S3 bucket.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

FSx for Lustre with an S3 data repository association provides high, parallel throughput for repeated training reads.

- **A:** Incorrect. This class is for rarely accessed data and costs more per request.
- **B:** Incorrect. Copying 30 TB to each instance is slow and expensive.
- **C:** Incorrect. EFS works, but bursting throughput is not suited for sustained high-throughput training reads.
- **D:** Correct. FSx for Lustre gives a high-throughput parallel file system that lazy-loads from S3 and is shared by all instances.

Source: https://docs.aws.amazon.com/fsx/latest/LustreGuide/create-dra-linked-data-repo.html

</details>

### Question 2 (Data Preparation for ML and AI)

A company streams order events into topics on an Amazon MSK cluster. The ML team needs the events delivered continuously to Amazon S3 for model training, without writing or running a custom consumer application. What should the team use?

- **A.** An AWS Glue crawler that points at the MSK cluster.
- **B.** MSK Connect with an Amazon S3 sink connector.
- **C.** A Lambda function that polls each partition every minute.
- **D.** AWS DataSync with the MSK cluster as the source location.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

MSK Connect is a feature of Amazon MSK that runs fully managed Kafka Connect workers. Sink connectors, such as an S3 sink connector, deliver topic data to S3 continuously without a self-managed consumer application.

- **A:** Incorrect. A crawler infers schemas for the Data Catalog. It does not move streaming records into S3.
- **B:** Correct. MSK Connect runs Kafka Connect connectors as a managed service, and an S3 sink connector writes topic data to S3 without custom consumer code.
- **C:** Incorrect. Lambda can consume from MSK, but the batching and S3 writing logic would still be custom code that the team must maintain.
- **D:** Incorrect. DataSync copies files between storage systems. It cannot read records from Kafka topics.

Source: https://docs.aws.amazon.com/msk/latest/developerguide/msk-connect.html

</details>

### Question 3 (Data Preparation for ML and AI)

User profile data for a recommendation model is in a 500 GB Amazon DynamoDB table that serves production traffic. The team needs a daily copy in S3 for training without consuming read capacity from the table. What should they use?

- **A.** Amazon DynamoDB Accelerator in front of the table during the copy.
- **B.** DynamoDB Streams with a Lambda function that writes every item to S3 in real time.
- **C.** A Scan operation from an AWS Glue job that uses a high read percentage.
- **D.** DynamoDB export to S3 with point-in-time recovery enabled.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

The DynamoDB export to S3 feature creates exports from continuous backups without affecting table performance.

- **A:** Incorrect. DAX caches reads for applications; it does not export data.
- **B:** Incorrect. This captures changes, not a full consistent snapshot, and needs code.
- **C:** Incorrect. Scans consume read capacity and can affect production.
- **D:** Correct. Exports use PITR backups and do not consume table read capacity.

Source: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html

</details>

### Question 4 (Data Preparation for ML and AI)

A data science team stores 4 TB of clickstream data as CSV files in Amazon S3. Training jobs and Amazon Athena queries usually read only 6 of the 120 columns. Query costs are high and data preparation is slow. Which change will MOST improve performance and reduce cost?

- **A.** Compress the CSV files with gzip and keep the same layout.
- **B.** Convert the data to Apache Parquet, partitioned by date.
- **C.** Convert the data to JSON Lines so that each record is self-describing.
- **D.** Move the files to S3 Standard-Infrequent Access and keep the CSV format.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Columnar formats such as Parquet and ORC let Athena and Spark read only the referenced columns, and partitioning limits the files scanned.

- **A:** Incorrect. Compression reduces the bytes stored, but row-based CSV still forces every column to be read.
- **B:** Correct. Parquet is columnar, so queries read only the needed columns, and date partitions prune data further.
- **C:** Incorrect. JSON is row-based and larger than CSV, so scans would become more expensive.
- **D:** Incorrect. A storage class change affects storage price, not the amount of data that each query scans.

Source: https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html

</details>

### Question 5 (ML Model and Foundation Model (FM) Development)

A customer-facing assistant uses a supported Bedrock model. It meets quality goals, but the team needs lower latency without changing the model or its prompts. What can the engineer configure?

- **A.** A larger maximum token value for responses.
- **B.** A batch inference job for the requests.
- **C.** Latency-optimized inference in the performance settings.
- **D.** A higher temperature in the inference parameters of each request.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Amazon Bedrock offers latency-optimized inference for selected models. Setting the latency option in the performance configuration of the request reduces response time without changing the model.

- **A:** Incorrect. More output tokens make responses slower.
- **B:** Incorrect. Batch inference is asynchronous and adds latency.
- **C:** Correct. For supported models, this option serves requests with lower latency.
- **D:** Incorrect. Temperature changes randomness, not speed.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/latency-optimized-inference.html

</details>

### Question 6 (ML Model and Foundation Model (FM) Development)

Two engineers train the same model with the same code and get different validation scores, and nobody can say which data or settings produced the deployed model. Which TWO practices make the experiments reproducible? (Select TWO.)

- **A.** Run all experiments on the largest instance type.
- **B.** Log the parameters, code version, and dataset version of each run in MLflow on SageMaker AI.
- **C.** Increase the number of training epochs.
- **D.** Save only the final model artifact for each run.
- **E.** Set fixed random seeds in the training code.

<details>
<summary>Show the answer and explanation</summary>

**Correct answers: B, E**

Reproducible experiments need controlled randomness and complete run tracking. MLflow on SageMaker AI records parameters, metrics, artifacts, and versions for each run.

- **A:** Incorrect. Instance size changes speed, not reproducibility.
- **B:** Correct. Tracked runs show exactly which inputs produced each model.
- **C:** Incorrect. More epochs do not make results repeatable.
- **D:** Incorrect. Without parameters and data versions, the result cannot be recreated.
- **E:** Correct. Fixed seeds make data shuffling and weight initialization repeatable.

Source: https://docs.aws.amazon.com/sagemaker/latest/dg/mlflow.html

</details>

### Question 7 (Deployment and Orchestration of ML and AI Workflows)

A team wants an ML workflow that preprocesses data, trains, evaluates, and registers a model only if accuracy exceeds 0.9, with lineage tracking and a visual DAG. Which service fits BEST?

- **A.** Amazon SQS.
- **B.** AWS CodeDeploy.
- **C.** Amazon SageMaker Pipelines with a condition step.
- **D.** AWS Batch job queues with a dependency on each job and a shell script for the condition.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

SageMaker Pipelines orchestrates ML steps with conditions and integrates with Model Registry.

- **A:** Incorrect. Queues do not orchestrate ML steps.
- **B:** Incorrect. CodeDeploy deploys applications.
- **C:** Correct. Pipelines provide ML steps, conditions, and lineage.
- **D:** Incorrect. This requires custom glue code.

Source: https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines.html

</details>

### Question 8 (Deployment and Orchestration of ML and AI Workflows)

A deployment pipeline must deploy a model automatically as soon as a reviewer sets its status to Approved in the Model Registry. How can this be triggered?

- **A.** An S3 event on the model artifact.
- **B.** AWS Config remediation.
- **C.** An EventBridge rule on the model package state change event.
- **D.** A cron job that checks the registry every week.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Model package status changes generate EventBridge events that can trigger CI/CD.

- **A:** Incorrect. The artifact does not change when status changes.
- **B:** Incorrect. Config does not watch model approvals.
- **C:** Correct. Status changes emit events that can start the deployment pipeline.
- **D:** Incorrect. This is slow and wasteful.

Source: https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry-approve.html

</details>

### Question 9 (Operating, Monitoring, and Securing ML and AI Solutions)

A SageMaker AI endpoint returns HTTP 500 errors for some requests. The engineer needs the stack traces that the inference code writes to stdout and stderr. Where should the engineer look?

- **A.** In the AWS Config resource timeline for the endpoint.
- **B.** In the S3 data capture location configured for the endpoint.
- **C.** In AWS CloudTrail event history.
- **D.** In the /aws/sagemaker/Endpoints log group in CloudWatch Logs.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

SageMaker AI sends container logs for endpoints to CloudWatch Logs in the /aws/sagemaker/Endpoints/[EndpointName] log group, which is the first place to look for inference errors.

- **A:** Incorrect. Config tracks configuration changes, not runtime logs.
- **B:** Incorrect. Data capture stores requests and responses, not error logs.
- **C:** Incorrect. CloudTrail records API calls, not container output.
- **D:** Correct. Container output for endpoints goes to this log group.

Source: https://docs.aws.amazon.com/sagemaker/latest/dg/logging-cloudwatch.html

</details>

### Question 10 (Operating, Monitoring, and Securing ML and AI Solutions)

An agent on AgentCore Runtime sometimes takes 40 seconds to respond. The team must find which tool call or model step causes the delay. What should it use?

- **A.** AgentCore Observability traces.
- **B.** AWS Config timeline.
- **C.** The model's temperature setting, lowered to reduce the time spent on generation.
- **D.** AWS Cost Explorer.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

AgentCore Observability provides OpenTelemetry-based traces and metrics for agent sessions.

- **A:** Correct. Traces show the duration of each step and tool call.
- **B:** Incorrect. Config tracks configuration changes.
- **C:** Incorrect. Temperature does not identify the slow step.
- **D:** Incorrect. Cost data does not show latency.

Source: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html

</details>

## More practice

Full course with 6 timed practice exams: [AWS ML Engineer Associate MLA-C02: 6 Practice Exams (Udemy)](https://www.udemy.com/course/aws-ml-engineer-associate-mla-c02-6-practice-exams/?referralCode=923CE60F040A21A5B036)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## Related free question sets

- [AWS AI Practitioner AIF-C01: 10 free practice questions](../aif-c01/README.md)
- [AWS Generative AI Developer Pro AIP-C01: 10 free practice questions](../aip-c01/README.md)
- [AWS Solutions Architect Associate SAA-C03: 10 free practice questions](../saa-c03/README.md)

[← All certifications](../README.md)
