# AIF-C01 practice questions: 10 free questions with explanations

10 original practice questions for the **AWS Certified AI Practitioner** exam, written from the [official exam outline](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## AIF-C01 facts (checked 5 Dec 2026)

| Item | Value |
| --- | --- |
| Level | Foundational |
| Questions | 65 (50 scored + 15 unscored) |
| Time | 90 minutes |
| Price | $100 |
| Passing score | 700 (scaled 100–1000) |
| Languages | English, Arabic, French, Japanese, Korean, Portuguese (Brazil), Spanish (Latin America and Spain), Simplified and Traditional Chinese (Italian and German were retired after 15 October 2026) |

| Domain | Weight |
| --- | --- |
| Fundamentals of AI and ML | 20% |
| Fundamentals of Generative AI | 24% |
| Applications of Foundation Models | 28% |
| Guidelines for Responsible AI | 14% |
| Security, Compliance, and Governance for AI Solutions | 14% |

## Questions

### Question 1 (Applications of Foundation Models)

A prompt includes several example questions with their correct answers before the real question. Which technique is this?

- **A.** Few-shot prompting.
- **B.** Negative prompting.
- **C.** Prompt injection.
- **D.** Zero-shot prompting, because the examples are not counted as part of the prompt.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Few-shot prompting provides examples in the prompt to show the expected format and behavior.

- **A:** Correct. Examples guide the model.
- **B:** Incorrect. This says what to avoid.
- **C:** Incorrect. This is an attack.
- **D:** Incorrect. Examples make it few-shot.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html

</details>

### Question 2 (Applications of Foundation Models)

An attacker adds malicious documents to the data used to train or ground a model so that it gives harmful answers. What is this risk called?

- **A.** Few-shot prompting.
- **B.** Poisoning.
- **C.** Prompt caching, because the malicious documents are cached for every user of the model.
- **D.** Underfitting.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Data poisoning inserts malicious or biased data into training or retrieval sources.

- **A:** Incorrect. That uses examples.
- **B:** Correct. Malicious data corrupts the model or its sources.
- **C:** Incorrect. That saves cost.
- **D:** Incorrect. This is a training issue.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html

</details>

### Question 3 (Applications of Foundation Models)

A company wants to combine graph relationships with vector search to improve RAG answers about connected entities. Which service fits?

- **A.** Amazon ElastiCache for Memcached, which stores knowledge graphs for retrieval.
- **B.** Amazon Polly.
- **C.** Amazon Neptune Analytics.
- **D.** AWS Batch.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Neptune Analytics supports graph analytics and vector search and can be used with Bedrock Knowledge Bases for GraphRAG.

- **A:** Incorrect. It is a simple cache.
- **B:** Incorrect. It produces speech.
- **C:** Correct. It supports graphs and vector search for GraphRAG.
- **D:** Incorrect. It runs batch jobs.

Source: https://docs.aws.amazon.com/neptune-analytics/latest/userguide/what-is-neptune-analytics.html

</details>

### Question 4 (Applications of Foundation Models)

A user prompt asks a model to summarize a contract, but the answer includes invented clauses. Which change is MOST effective?

- **A.** Increase Top P so the model considers more possible clauses that might be in the contract.
- **B.** Use a higher temperature.
- **C.** Remove the contract from the prompt to save tokens.
- **D.** Instruct the model to use only the contract text and quote the relevant sections.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Grounding instructions and quotes from the source reduce hallucinations in summaries.

- **A:** Incorrect. This adds variety.
- **B:** Incorrect. This adds randomness.
- **C:** Incorrect. The model would guess.
- **D:** Correct. Grounding reduces invention.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html

</details>

### Question 5 (Fundamentals of Generative AI)

A company wants to use a specialized foundation model that is not among the serverless Bedrock models, but still use Bedrock APIs. Which option fits?

- **A.** Amazon Bedrock Provisioned Throughput, which adds any model from the internet to Bedrock.
- **B.** Amazon Bedrock Marketplace.
- **C.** AWS Artifact.
- **D.** Amazon Lex.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Bedrock Marketplace lets you discover and deploy specialized models to endpoints and use them with Bedrock APIs.

- **A:** Incorrect. It reserves capacity.
- **B:** Correct. It offers many specialized models deployed to managed endpoints.
- **C:** Incorrect. It provides reports.
- **D:** Incorrect. It builds chatbots.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/amazon-bedrock-marketplace.html

</details>

### Question 6 (Fundamentals of Generative AI)

A data science team wants to deploy an open-source foundation model on instances it controls inside its own AWS account and fine-tune it with full control. Which option fits BEST?

- **A.** Amazon SageMaker JumpStart.
- **B.** Amazon Bedrock only, because it gives full control over the instances that host each model.
- **C.** Amazon Textract.
- **D.** Amazon Polly.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

SageMaker JumpStart lets you deploy and fine-tune foundation models on SageMaker AI infrastructure with more control.

- **A:** Correct. It deploys models to SageMaker AI endpoints you control.
- **B:** Incorrect. Bedrock is serverless.
- **C:** Incorrect. It extracts text.
- **D:** Incorrect. It produces speech.

Source: https://docs.aws.amazon.com/sagemaker/latest/dg/studio-jumpstart.html

</details>

### Question 7 (Fundamentals of AI and ML)

A company wants to reuse a model pre-trained on millions of general images and adapt it to classify its own product photos with a small dataset. What is this technique called?

- **A.** Transfer learning.
- **B.** Reinforcement learning from human feedback for each new photo.
- **C.** Clustering.
- **D.** Data drift.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Transfer learning reuses a pre-trained model as a starting point for a related task, reducing data and training needs.

- **A:** Correct. Knowledge from one task is reused for another.
- **B:** Incorrect. RLHF is for aligning models.
- **C:** Incorrect. This groups unlabeled data.
- **D:** Incorrect. This is a production issue.

Source: https://docs.aws.amazon.com/whitepapers/latest/aws-overview/machine-learning.html

</details>

### Question 8 (Fundamentals of AI and ML)

A company wants to identify which of two machine parts in a photo is defective and draw a box around it. Which computer vision task is this?

- **A.** Image classification only, which returns one label for the whole image without location.
- **B.** Machine translation.
- **C.** Speech recognition.
- **D.** Object detection.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Object detection identifies objects in an image and their locations, typically with bounding boxes.

- **A:** Incorrect. Classification has no location.
- **B:** Incorrect. This is NLP.
- **C:** Incorrect. This is audio.
- **D:** Correct. It finds and locates objects with bounding boxes.

Source: https://docs.aws.amazon.com/whitepapers/latest/aws-overview/machine-learning.html

</details>

### Question 9 (Security, Compliance, and Governance for AI Solutions)

A security team wants a framework that classifies generative AI use cases by how much ownership the company has, from using a consumer app to training its own model. Which resource fits?

- **A.** AWS Trusted Advisor.
- **B.** Amazon Inspector.
- **C.** The Generative AI Security Scoping Matrix.
- **D.** The AWS Pricing Calculator, which classifies AI use cases by ownership level.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

The Generative AI Security Scoping Matrix groups use cases into five scopes, from consumer apps to self-trained models.

- **A:** Incorrect. It gives account checks.
- **B:** Incorrect. It scans vulnerabilities.
- **C:** Correct. It defines scopes 1 to 5.
- **D:** Incorrect. It estimates costs.

Source: https://docs.aws.amazon.com/whitepapers/latest/navigating-security-landscape-genai/navigating-security-landscape-genai.html

</details>

### Question 10 (Guidelines for Responsible AI)

A company wants to filter hate speech, insults, and violence from both user prompts and model responses in Bedrock. Which feature fits?

- **A.** AWS Cost Explorer.
- **B.** Provisioned Throughput.
- **C.** Amazon Bedrock Knowledge Bases, which remove hate speech from the documents.
- **D.** Amazon Bedrock Guardrails content filters.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Guardrails content filters detect and block harmful content such as hate, insults, sexual content, and violence.

- **A:** Incorrect. It analyzes cost.
- **B:** Incorrect. It adds capacity.
- **C:** Incorrect. They provide retrieval.
- **D:** Correct. They filter harmful categories.

Source: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html

</details>

## More practice

Full course with 6 timed practice exams: [AWS AI Practitioner AIF-C01: 6 Practice Exams (Udemy)](https://www.udemy.com/course/aws-ai-practitioner-aif-c01-6-practice-exams/?referralCode=696E243DCAADFAE2DCA7)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## Related free question sets

- [AWS Cloud Practitioner CLF-C02: 10 free practice questions](../clf-c02/README.md)
- [AWS ML Engineer Associate MLA-C02: 10 free practice questions](../mla-c02/README.md)
- [AWS Generative AI Developer Pro AIP-C01: 10 free practice questions](../aip-c01/README.md)

[← All certifications](../README.md)
