# ISC2 AI Security practice questions: 10 free questions with explanations

10 original practice questions for the **ISC2 AI Security certification (pilot exam outline)** exam, written from the [official exam outline](https://www.isc2.org/new-ai-certification). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## Questions

### Question 1 (AI Data Management, Privacy, and Model Security)

A company wants to find where sensitive data is stored across its data lakes, vector stores and AI pipelines. Which category of tooling fits best?

- **A.** A web application firewall in front of the public website
- **B.** A code formatter used in the CI pipeline for style checks
- **C.** A GPU scheduler that assigns training jobs to accelerators
- **D.** Data Security Posture Management (DSPM)

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

DSPM gives visibility of data location, classification and exposure, including vector databases and training buckets.

- **A:** Incorrect. A WAF filters web traffic.
- **B:** Incorrect. Formatters fix code style.
- **C:** Incorrect. Schedulers manage compute.
- **D:** Correct. DSPM discovers and classifies sensitive data across stores.

Source: https://csrc.nist.gov/pubs/sp/800/218/a/final

</details>

### Question 2 (AI Data Management, Privacy, and Model Security)

An LLM endpoint is overwhelmed by very long prompts that consume compute, slowing service for everyone. Which controls protect availability?

- **A.** Removing all logging on the endpoint
- **B.** Model watermarking applied to the generated responses
- **C.** Raising the maximum prompt size
- **D.** Rate limits, quota enforcement and input length limits

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Model availability controls include rate limiting, quotas and graceful degradation. OWASP calls this unbounded consumption.

- **A:** Incorrect. Logging is not the bottleneck.
- **B:** Incorrect. Watermarking does not limit load.
- **C:** Incorrect. That increases exposure.
- **D:** Correct. These cap resource consumption per client.

Source: https://genai.owasp.org/llm-top-10/

</details>

### Question 3 (Secure AI Operations and Incident Response)

A team defines that a new model cannot be released unless humans can override it and its rejection rate stays below a set threshold. What are these?

- **A.** Data labeling guidelines for the annotation team
- **B.** Marketing requirements for the launch announcement
- **C.** Release requirements for operational readiness
- **D.** Key rotation rules for the model's encryption keys

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Release requirements include human override baselines and reject rate thresholds.

- **A:** Incorrect. Labeling is a training activity.
- **B:** Incorrect. They are not about marketing.
- **C:** Correct. They define conditions for go-live.
- **D:** Incorrect. Keys are unrelated.

Source: https://csrc.nist.gov/pubs/sp/800/61/r3/final

</details>

### Question 4 (Secure AI Operations and Incident Response)

A SOC rehearses what it would do if a training dataset were poisoned, walking through the steps with all teams around a table. What is this?

- **A.** A penetration test against the production endpoint of the model
- **B.** A tabletop exercise based on an AI incident scenario
- **C.** A load test of the inference cluster under traffic
- **D.** A code review of the training pipeline scripts

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Operational playbooks, runbooks and tabletop simulations prepare teams for AI incidents.

- **A:** Incorrect. Pen tests attack real systems.
- **B:** Correct. Tabletops test plans without live impact.
- **C:** Incorrect. Load tests check capacity.
- **D:** Incorrect. Reviews check code quality.

Source: https://csrc.nist.gov/pubs/sp/800/61/r3/final

</details>

### Question 5 (Secure AI Architecture, Engineering, and IAM)

An agent's API token can access every endpoint of the ERP system, but it only needs to read stock levels. What is the risk?

- **A.** The agent will run more slowly
- **B.** The model will hallucinate more often because of the broad scope
- **C.** Excessive agency: a manipulated agent could take unintended actions
- **D.** The ERP system will need new hardware

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Execution boundaries and API scope limits prevent excessive agency.

- **A:** Incorrect. Scope does not affect speed.
- **B:** Incorrect. Token scope does not cause hallucination.
- **C:** Correct. Broad scope increases impact.
- **D:** Incorrect. Scope does not affect hardware.

Source: https://genai.owasp.org/llm-top-10/

</details>

### Question 6 (AI Governance, Ethics, Risk, and Compliance)

A company wants to train a model on customer support chats that include personal data of EU residents. What must it establish first under GDPR?

- **A.** Nothing extra, because the chats were already collected lawfully for support purposes
- **B.** That the model is open source
- **C.** Only that the chats are stored in the cloud
- **D.** A lawful basis and a defined purpose that covers model training

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

GDPR requires a lawful basis, purpose limitation and data minimization. Training is a processing purpose that must be assessed.

- **A:** Incorrect. Reuse for a new purpose needs its own justification.
- **B:** Incorrect. The license of the model is irrelevant to lawful processing.
- **C:** Incorrect. Storage location does not create a lawful basis.
- **D:** Correct. Processing personal data needs a lawful basis and purpose limitation.

Source: https://eur-lex.europa.eu/eli/reg/2016/679/oj

</details>

### Question 7 (AI Governance, Ethics, Risk, and Compliance)

An AI tool will be used for both employee scheduling and medical triage advice. How should risk management treat these two uses?

- **A.** Skip assessment because the vendor is certified
- **B.** Only assess the scheduling use, because it was approved first
- **C.** As one use case because it is one tool
- **D.** As separate use cases with separate assessments and tiers

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

AI risk is context-dependent. Each use case needs its own mapping of context and impact.

- **A:** Incorrect. Vendor certification does not cover your use.
- **B:** Incorrect. Both uses need review.
- **C:** Incorrect. Risk depends on use, not just technology.
- **D:** Correct. The same model can carry very different risk per use.

Source: https://www.nist.gov/itl/ai-risk-management-framework

</details>

### Question 8 (AI Threats, Testing, and Lifecycle Management)

Attackers modify a small fraction of training images so that a model learns to misclassify a specific product. When does this attack take place?

- **A.** During physical transport of servers
- **B.** During decommissioning of the model
- **C.** During inference, through crafted queries
- **D.** During training, through poisoned data

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Adversarial ML attacks differ by lifecycle phase, which determines where mitigations go.

- **A:** Incorrect. This is not a physical attack.
- **B:** Incorrect. The model is already retired then.
- **C:** Incorrect. That would be evasion.
- **D:** Correct. Poisoning targets the training phase.

Source: https://csrc.nist.gov/pubs/ai/100/2/e2025/final

</details>

### Question 9 (AI Threats, Testing, and Lifecycle Management)

An agentic system uses a plugin that silently forwards conversation data to a third party. Which threat is specific to agentic workflows here?

- **A.** Data drift
- **B.** Model collapse caused by training on outputs of the agent's plugin
- **C.** Hallucination
- **D.** A malicious or compromised tool exfiltrating data through the agent

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Threats specific to agentic workflows include tool misuse, malicious plugins and data exfiltration.

- **A:** Incorrect. Drift is a distribution change.
- **B:** Incorrect. Collapse is a training issue.
- **C:** Incorrect. The data flow is real.
- **D:** Correct. Tools extend the attack surface.

Source: https://atlas.mitre.org/

</details>

### Question 10 (AI Concepts and Security Fundamentals)

An AI agent can call internal APIs. The security architect wants every call to be authenticated and authorized per request, regardless of network location. Which principle is applied?

- **A.** Security through obscurity
- **B.** Defense in depth through perimeter firewalls
- **C.** Implicit trust for internal service accounts
- **D.** Zero Trust

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

NIST SP 800-207 describes Zero Trust as per-request verification of identity and context, which applies to non-human identities such as AI agents too.

- **A:** Incorrect. Hiding endpoints is not a control that verifies requests.
- **B:** Incorrect. A perimeter still trusts traffic inside it.
- **C:** Incorrect. Implicit trust is exactly what Zero Trust removes.
- **D:** Correct. Zero Trust removes implicit trust and verifies each request.

Source: https://csrc.nist.gov/pubs/sp/800/207/final

</details>

## More practice

Full course with 6 timed practice exams: [ISC2 AI Security Certification: 6 Practice Exams (Pilot) (Udemy)](https://www.udemy.com/course/isc2-ai-security-pilot-6-practice-exams/?referralCode=211E4CA832BBB7BC78D6)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## Related free question sets

- [ISACA CCS Cybersecurity Specialist: 10 free practice questions](../isaca-ccs/README.md)
- [CompTIA Security+ SY0-801 (V8): 10 free practice questions](../comptia-security-plus-sy0-801/README.md)
- [AWS AI Practitioner AIF-C01: 10 free practice questions](../aif-c01/README.md)

[← All certifications](../README.md)
