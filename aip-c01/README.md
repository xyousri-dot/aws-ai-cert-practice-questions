# AIP-C01 practice questions: 10 free questions with explanations

10 original practice questions for the **AWS Certified Generative AI Developer – Professional** exam, written from the [official exam outline](https://docs.aws.amazon.com/aws-certification/latest/ai-professional-01/ai-professional-01.html). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## AIP-C01 facts (checked 5 Dec 2026)

| Item | Value |
| --- | --- |
| Level | Professional |
| Questions | 75 (65 scored + 10 unscored), multiple choice or multiple response |
| Time | 180 minutes |
| Price | $300 |
| Passing score | 750 (scaled 100–1000) |
| Languages | English, Japanese, Korean, Simplified Chinese |

| Domain | Weight |
| --- | --- |
| Foundation Model Integration, Data Management, and Compliance | 31% |
| Implementation and Integration | 26% |
| AI Safety, Security, and Governance | 20% |
| Operational Efficiency and Optimization for GenAI Applications | 12% |
| Testing, Validation, and Troubleshooting | 11% |

## Questions

### Question 1 (Foundation Model Integration, Data Management, and Compliance)

Product sheets are uploaded to an S3 bucket at random times. Each new or changed sheet should be searchable in the knowledge base within a minute, without polling the bucket. Which TWO components should the developer combine? (Select TWO.)

- **A.** A Lambda function that ingests or deletes the document in the knowledge base.
- **B.** S3 event notifications for object created and removed events.
- **C.** Amazon S3 Inventory reports.
- **D.** An hourly AWS Glue crawler.
- **E.** A CloudWatch dashboard that shows the size of the bucket and the number of objects over time.

<details>
<summary>Show the answer and explanation</summary>

**Correct answers: A, B**

Amazon S3 event notifications can invoke AWS Lambda when objects are created or removed. The function can update the knowledge base, for example with direct ingestion, for real-time change detection.

- **A:** Correct. The function uses direct ingestion or starts a sync for the changed document.
- **B:** Correct. Events signal each change without polling.
- **C:** Incorrect. Inventory reports are daily or weekly.
- **D:** Incorrect. An hourly crawler is not near real time and does not update the knowledge base.
- **E:** Incorrect. A dashboard does not trigger updates.

Source: https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html

</details>

### Question 2 (Foundation Model Integration, Data Management, and Compliance)

A company embeds 40 million product descriptions with Amazon Titan Text Embeddings V2 for semantic search. Vector storage cost is now the largest line item, and tests show that a small loss in retrieval accuracy is acceptable. What should the developer do?

- **A.** Re-embed the catalog with a smaller output dimension, such as 512 or 256.
- **B.** Raise the chunk size so that each description is merged with others into fewer and larger embeddings.
- **C.** Store each vector twice, once normalized and once not normalized, and query only the smaller copy.
- **D.** Switch to a multimodal embedding model so that images and text share one vector per product.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Amazon Titan Text Embeddings V2 lets you choose the output vector size (1,024, 512, or 256). Smaller dimensions reduce storage and improve search speed while keeping most of the retrieval accuracy.

- **A:** Correct. Titan Text Embeddings V2 supports 1,024, 512, and 256 dimensions; smaller vectors cut storage and search cost with a small accuracy trade-off.
- **B:** Incorrect. Merging unrelated products into one vector harms retrieval quality and does not suit product search.
- **C:** Incorrect. Storing two copies increases cost; normalization does not change the vector size.
- **D:** Incorrect. A multimodal model does not reduce the vector size and adds cost for image processing.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-titan-embed-text.html

</details>

### Question 3 (Foundation Model Integration, Data Management, and Compliance)

Scanned engineering reports have two-column layouts, headers, and tables. After plain OCR, the text of both columns is mixed, and chunks make no sense. What should the developer use before chunking?

- **A.** Amazon Polly.
- **B.** Amazon Translate.
- **C.** Amazon Textract layout analysis to keep reading order, headings, and tables.
- **D.** A smaller chunk size, so that each chunk contains less of the mixed-up text from the columns.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Amazon Textract extracts text, forms, tables, and layout elements, such as titles, headers, and reading order, from scanned documents, which helps create meaningful chunks.

- **A:** Incorrect. Polly converts text to speech.
- **B:** Incorrect. Translation does not fix layout.
- **C:** Correct. Layout analysis returns structure that can guide chunking.
- **D:** Incorrect. Smaller chunks still contain mixed text.

Source: https://docs.aws.amazon.com/textract/latest/dg/what-is.html

</details>

### Question 4 (Implementation and Integration)

An Amazon Bedrock agent sometimes calls a refund action with a negative amount or a missing order ID. The refund system then fails with unclear errors. Where should the developer add validation?

- **A.** In the action group's Lambda function, which checks parameters and returns a clear error.
- **B.** In the knowledge base, by adding a document that describes valid refunds.
- **C.** In the guardrail, by blocking every message that contains the word refund.
- **D.** In the agent alias.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

The action group Lambda function receives the parameters from the agent. It should validate them, handle errors, and return a response that the agent can use to ask the user for correct values.

- **A:** Correct. The function can reject invalid input before calling the refund system.
- **B:** Incorrect. Documents guide the model but do not validate parameters.
- **C:** Incorrect. Blocking the topic removes the feature.
- **D:** Incorrect. Aliases point to versions; they do not validate input.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/agents-lambda.html

</details>

### Question 5 (Implementation and Integration)

A team stores a reviewed prompt with variables in Amazon Bedrock Prompt Management. The application must run that exact prompt version with the Converse API and fill in the variables at request time. How should the developer call Converse?

- **A.** Call InvokeAgent with the prompt ID.
- **B.** Copy the prompt text into the code and keep it in sync by hand.
- **C.** Use the prompt version ARN as the modelId and pass promptVariables.
- **D.** Store the prompt in a knowledge base and retrieve it before each call.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

You can run a prompt from Prompt Management with InvokeModel or Converse by setting the prompt (version) ARN as the modelId and supplying promptVariables, so the application uses the exact reviewed version.

- **A:** Incorrect. InvokeAgent invokes agents.
- **B:** Incorrect. This defeats central prompt management.
- **C:** Correct. Converse can run a managed prompt by its ARN with variables.
- **D:** Incorrect. Retrieval is not needed to run a managed prompt.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management-test.html

</details>

### Question 6 (Implementation and Integration)

A Lambda function runs a local tokenizer and a small reranking model with large Python dependencies. The deployment package is 3 GB and exceeds the .zip package limit. What should the developer do?

- **A.** Compress the files twice.
- **B.** Move the dependencies to the system prompt of the reranking model so they are not part of the package.
- **C.** Package the function as a container image.
- **D.** Split the code into ten layers of 300 MB each.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Lambda supports container images up to 10 GB uncompressed, including all layers, which suits functions with large ML dependencies that do not fit in a .zip deployment package.

- **A:** Incorrect. Compression does not change the unzipped limit.
- **B:** Incorrect. Prompts cannot hold code dependencies.
- **C:** Correct. Container images can be up to 10 GB.
- **D:** Incorrect. Layers count toward the same .zip size limit.

Source: https://docs.aws.amazon.com/lambda/latest/dg/images-create.html

</details>

### Question 7 (AI Safety, Security, and Governance)

A vector collection in Amazon OpenSearch Serverless must not be reachable from the public internet. Applications in a VPC must still query it, and Amazon Bedrock Knowledge Bases must be able to access it. What should the developer configure?

- **A.** A network policy with VPC endpoint access and private access for the Amazon Bedrock service.
- **B.** An S3 bucket policy on the data source bucket that denies all requests from outside the VPC.
- **C.** Turn off the collection's dashboards and rely on obscurity of the collection endpoint name.
- **D.** A public network policy and a strong password.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

OpenSearch Serverless network policies define whether a collection is reachable publicly or privately through VPC endpoints, and can allow private access from AWS services such as Amazon Bedrock.

- **A:** Correct. Network policies control public, VPC and AWS service access.
- **B:** Incorrect. Bucket policies do not control collection networking.
- **C:** Incorrect. Hiding endpoints is not access control.
- **D:** Incorrect. Public access is not allowed.

Source: https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html

</details>

### Question 8 (AI Safety, Security, and Governance)

A company stores embeddings of confidential contracts in an Amazon OpenSearch Serverless vector collection. Policy requires encryption with a customer managed AWS KMS key. When must the encryption be set up?

- **A.** In the knowledge base's guardrail, which encrypts every vector that is written to the collection.
- **B.** At any time after creation, with a single update call on the collection.
- **C.** In an encryption policy that matches the collection before the collection is created.
- **D.** In the client application, by encrypting each vector before it is indexed.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

OpenSearch Serverless uses encryption policies, matched by collection name patterns, to assign an AWS owned key or a customer managed KMS key. The policy must exist when the collection is created.

- **A:** Incorrect. Guardrails do not encrypt collections.
- **B:** Incorrect. The key is assigned when the collection is created.
- **C:** Correct. Encryption policies are applied when a collection is created.
- **D:** Incorrect. Encrypted vectors could not be searched.

Source: https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-encryption.html

</details>

### Question 9 (Operational Efficiency and Optimization for GenAI Applications)

A classification service asks a model to return one label followed by the marker "###END". The model often keeps writing extra explanation after the marker, which increases output token costs. What is the MOST direct fix?

- **A.** Switch to a larger model with a bigger context window and a higher output token limit.
- **B.** Remove the system prompt.
- **C.** Add "###END" as a stop sequence in the inference configuration.
- **D.** Increase the temperature to 1.0 to make the output shorter.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

The inference configuration of the Converse API includes maxTokens, temperature, topP and stopSequences. A stop sequence makes the model stop generating as soon as it produces that string, which avoids paying for unneeded output tokens.

- **A:** Incorrect. This raises cost and does not stop extra text.
- **B:** Incorrect. The model would be less guided.
- **C:** Correct. Generation stops when the model produces the stop sequence.
- **D:** Incorrect. Temperature controls randomness, not length.

Source: https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InferenceConfiguration.html

</details>

### Question 10 (Testing, Validation, and Troubleshooting)

In tests, an Amazon Bedrock agent often calls get_invoice when users ask about refunds, and calls get_refund when users ask about invoices. The agent trace shows that the descriptions of both functions are almost identical. What should the developer fix first?

- **A.** Increase the agent's idle session timeout to the maximum value.
- **B.** Remove the knowledge base.
- **C.** Write clear, distinct descriptions for each function and its parameters.
- **D.** Switch to a smaller model.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Agents choose action group functions based on the function and parameter descriptions in the schema. Clear, distinct descriptions improve tool selection accuracy.

- **A:** Incorrect. Session timeouts do not affect tool selection.
- **B:** Incorrect. The knowledge base is not the cause.
- **C:** Correct. The model chooses actions based on these descriptions.
- **D:** Incorrect. A smaller model is unlikely to choose tools better.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-create.html

</details>

## More practice

Full course with 6 timed practice exams: [AWS Generative AI Developer Pro AIP-C01: 6 Practice Exams (Udemy)](https://www.udemy.com/course/aws-generative-ai-developer-pro-aip-c01-6-practice-exams-q/?referralCode=2A40552A3EDB3B34CC42)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## Related free question sets

- [AWS ML Engineer Associate MLA-C02: 10 free practice questions](../mla-c02/README.md)
- [AWS AI Practitioner AIF-C01: 10 free practice questions](../aif-c01/README.md)
- [AWS Developer Associate DVA-C03: 10 free practice questions](../dva-c03/README.md)

[← All certifications](../README.md)
