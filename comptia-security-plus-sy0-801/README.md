# CompTIA Security+ SY0-801 (V8) practice questions: 10 free questions with explanations

10 original practice questions for the **CompTIA Security+ V8 (SY0-801)** exam, written from the [official V8 objectives](https://www.comptia.org/en-us/certifications/security/v8/). Every question explains every answer option and links to the source (NIST, OWASP, MITRE, IETF, CISA). These are not real exam questions.

**Exam facts (checked 5 Dec 2026):** launched 17 November 2026, maximum 90 questions, 90 minutes, pass at 750 on a 100–900 scale. Domains: General Security Concepts 16%, Threats, Vulnerabilities, and Attacks 24%, Security Architecture 19%, Security Operations 27%, Security Program Management and Oversight 14%.

## Questions

### Question 1 (General Security Concepts)

Two systems that have never communicated must agree on a shared session key over an untrusted network, without sending the key itself. Which technique allows this?

- **A.** A static pre-shared password printed in the manual.
- **B.** A Diffie-Hellman key exchange, such as ECDHE.
- **C.** A certificate revocation list.
- **D.** Sending the key through email encrypted with a hash.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Diffie-Hellman and its elliptic-curve variant let two parties derive a shared secret over an insecure channel. Ephemeral versions provide forward secrecy.

- **A:** Incorrect. A shared static secret is not negotiated and cannot provide forward secrecy.
- **B:** Correct. Both sides derive the same secret from public values, so the key never crosses the network.
- **C:** Incorrect. A CRL lists revoked certificates; it does not establish keys.
- **D:** Incorrect. Hashes cannot be used to encrypt a key for delivery.

Source: https://csrc.nist.gov/glossary/term/diffie_hellman

</details>

### Question 2 (General Security Concepts)

A company must encrypt 2 TB of backup data quickly on its servers. Which type of algorithm is the BEST fit for bulk data encryption?

- **A.** Symmetric encryption such as AES, because it is fast for large amounts of data.
- **B.** Base64 encoding, because it converts data into an unreadable format.
- **C.** Asymmetric encryption such as RSA, because each backup file has its own key pair.
- **D.** Hashing with SHA-256, because it protects confidentiality of the data.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Symmetric ciphers such as AES-256 are used for bulk data. Asymmetric cryptography is mainly used for key exchange and digital signatures.

- **A:** Correct. AES uses one shared key and is efficient for bulk encryption.
- **B:** Incorrect. Encoding is reversible by anyone and is not encryption.
- **C:** Incorrect. Asymmetric algorithms are far too slow for bulk data.
- **D:** Incorrect. A hash is one-way and cannot be decrypted to recover the backup.

Source: https://csrc.nist.gov/glossary/term/advanced_encryption_standard

</details>

### Question 3 (Threats, Vulnerabilities, and Attacks)

An email contains a link on the company's real domain: https://company.example/login?next=https://evil.example. After login, victims land on the attacker's site. Which flaw makes this possible?

- **A.** A missing index on the table of user accounts
- **B.** An open redirect that sends users to an unvalidated URL
- **C.** A weak cipher suite on the login page's TLS connection
- **D.** A buffer overflow in the cookie handling code of the login page itself

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Open redirects make phishing links appear legitimate. Validate redirect targets against an allow list of local paths or domains.

- **A:** Incorrect. This is a performance issue.
- **B:** Correct. The site forwards to any address in the parameter.
- **C:** Incorrect. TLS is not involved in the redirect.
- **D:** Incorrect. There is no memory corruption.

Source: https://cwe.mitre.org/data/definitions/601.html

</details>

### Question 4 (Threats, Vulnerabilities, and Attacks)

A team fine-tunes an internal language model on support tickets collected from a public feedback form. Later, the model recommends a malicious download link whenever users mention one product. Which risk MOST likely caused this?

- **A.** Training data poisoning
- **B.** Prompt injection by the current user
- **C.** Model theft through excessive API queries from a competitor.
- **D.** Insufficient output length limits on the model responses.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Data and model poisoning manipulates training or fine-tuning data to introduce backdoors or biased behavior. Validate data sources, filter training data, and test models for unexpected behaviors.

- **A:** Correct. Attackers submitted crafted tickets that taught the model the malicious behavior.
- **B:** Incorrect. The behavior appears for many users without special prompts, which points to the training data.
- **C:** Incorrect. Model theft copies the model; it does not change its behavior.
- **D:** Incorrect. Length limits do not cause the model to recommend a specific link.

Source: https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/

</details>

### Question 5 (Security Architecture)

A company puts accounting, guest Wi-Fi, and security cameras on one flat network. After a malware infection on a guest laptop, the cameras are also scanned. Which design change BEST limits this?

- **A.** Change the subnet mask of the network to /16 so every device is in one larger subnet.
- **B.** Place each group in its own VLAN with firewall rules between them.
- **C.** Disable the guest Wi-Fi password so visitors can join without help from the staff.
- **D.** Increase the DHCP lease time to 7 days so devices keep stable addresses on the network.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Network segmentation with VLANs and inter-VLAN filtering contains threats and reduces lateral movement. IoT devices and guests should be isolated.

- **A:** Incorrect. A larger subnet makes the network flatter.
- **B:** Correct. Segmentation limits which systems can talk to each other.
- **C:** Incorrect. This would worsen security.
- **D:** Incorrect. Lease length has no effect on lateral movement.

Source: https://csrc.nist.gov/glossary/term/virtual_local_area_network

</details>

### Question 6 (Security Architecture)

An organization exposes dozens of internal APIs to partners. It wants one place to enforce authentication, rate limits, and schema validation. What should it deploy?

- **A.** A tape library in the partner's data center
- **B.** A RADIUS server for each of the services behind it
- **C.** A bastion host for all of the partner staff's logins
- **D.** An API gateway in front of the services

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

API gateways enforce authentication, authorization, quotas, and validation, and provide logging for all APIs.

- **A:** Incorrect. Tape storage does not enforce API policy.
- **B:** Incorrect. RADIUS is for network access authentication.
- **C:** Incorrect. A bastion host serves administrative sessions.
- **D:** Correct. A gateway centralizes API policy enforcement.

Source: https://owasp.org/www-project-api-security/

</details>

### Question 7 (Security Operations)

A company keeps daily backups for a week, weekly backups for a month, and monthly backups for a year, rotating the media in a fixed pattern. What is this scheme called?

- **A.** A differential backup chain with only one full copy
- **B.** A snapshot that is kept on the same storage array
- **C.** Grandfather-father-son rotation
- **D.** A mirror that copies deletions to the second site

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Grandfather-father-son (GFS) rotation keeps multiple generations (daily, weekly, monthly) to balance storage cost and recovery options.

- **A:** Incorrect. This is a backup type and not a rotation scheme.
- **B:** Incorrect. This is a single point-in-time copy.
- **C:** Correct. It uses daily, weekly, and monthly generations.
- **D:** Incorrect. A mirror is a replica and has no generations.

Source: https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final

</details>

### Question 8 (Security Operations)

A security audit finds that nobody knows how many servers the company runs in the cloud, and some unknown servers have not been patched for a year. Which control should be addressed FIRST?

- **A.** A new security awareness program for the cloud team
- **B.** A complete, automatically updated inventory of hardware and software assets
- **C.** Penetration testing of the known servers by an external firm, followed by a remediation plan
- **D.** A longer retention period for cloud audit logs

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Asset inventory is the foundation of security operations (CIS Controls 1 and 2). Automated discovery, ownership, and classification make patching and monitoring possible.

- **A:** Incorrect. Training helps, but it does not reveal unknown servers.
- **B:** Correct. You cannot protect or patch assets you do not know exist.
- **C:** Incorrect. Testing only known servers misses the unknown ones.
- **D:** Incorrect. Logs help investigations but are not an inventory.

Source: https://www.cisecurity.org/controls

</details>

### Question 9 (Security Operations)

Administrators browse the internet and read email on the same computer they use to manage domain controllers. Which TWO changes follow best practice? Select TWO.

- **A.** Let administrators use their daily accounts for all tasks
- **B.** Provide privileged access workstations used only for administration
- **C.** Allow administrators to install any software they like
- **D.** Use separate admin accounts and a tiered administration model
- **E.** Disable logging for administrative sessions

<details>
<summary>Show the answer and explanation</summary>

**Correct answers: B, D**

Privileged access workstations and tiered administration keep high-value credentials away from risky activities.

- **A:** Incorrect. This exposes high privileges to phishing.
- **B:** Correct. Dedicated devices reduce exposure to malware.
- **C:** Incorrect. This increases risk.
- **D:** Correct. Separation limits credential exposure.
- **E:** Incorrect. Logging is needed for accountability.

Source: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final

</details>

### Question 10 (Security Program Management and Oversight)

A BCP team reviews terms. The maximum time a process can be unavailable before the business suffers unacceptable harm is MOST accurately called which term?

- **A.** Mean time to repair (MTTR)
- **B.** Recovery point objective (RPO)
- **C.** Maximum tolerable downtime (MTD)
- **D.** Mean time between failures (MTBF)

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

MTD is the absolute limit. The RTO must be shorter than the MTD. MTBF and MTTR describe reliability and repair.

- **A:** Incorrect. MTTR measures average repair time.
- **B:** Incorrect. RPO measures acceptable data loss.
- **C:** Correct. MTD is the longest outage the business can tolerate.
- **D:** Incorrect. MTBF measures reliability between failures.

Source: https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final

</details>

## More practice

6 full practice exams (540 questions, 90 per exam, weighted like the SY0-801 domains, with explanations and source links): [CompTIA Security+ SY0-801 (V8): 6 Practice Exams 2026](https://www.udemy.com/course/comptia-security-sy0-801-v8-6-practice-exams-2026/?referralCode=65C4BC5D00F7C4479417)

*Not affiliated with or endorsed by CompTIA. CompTIA and Security+ are trademarks of CompTIA, Inc. Questions were written with AI assistance and checked against the sources linked in each answer.*

## Related free question sets

- [Cisco CCNA 200-301 v2.0: 10 free practice questions](../ccna-200-301-v2/README.md)
- [ISACA CCS Cybersecurity Specialist: 10 free practice questions](../isaca-ccs/README.md)
- [ISC2 AI Security Certification (Pilot): 10 free practice questions](../isc2-ai-security/README.md)

[Back to all exams](../README.md)
