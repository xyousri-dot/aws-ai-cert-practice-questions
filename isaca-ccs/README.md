# ISACA CCS practice questions: 10 free questions with explanations

10 original practice questions for the **ISACA Certified Cybersecurity Specialist (CCS)** exam, written from the [official exam outline](https://www.isaca.org/credentialing/ccs). Every question explains every answer option and links to the official documentation. These are not real exam questions.

## Questions

### Question 1 (Secure by Design)

A retailer's card payment servers sit on the same flat network as office PCs and printers. An auditor recommends a change to limit how far an attacker could move after compromising an office PC. What is the best recommendation?

- **A.** Move the payment servers to their own segment behind tightly filtered firewall rules.
- **B.** Rename the payment servers so they are harder to find.
- **C.** Upgrade every office PC to the newest operating system version and enable automatic updates.
- **D.** Give all servers static IP addresses.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Network segmentation divides a network into zones with controlled traffic between them. It reduces lateral movement and limits the impact of a compromise.

- **A:** Correct. Segmentation with strict rules limits lateral movement and reduces the systems in scope for card data rules.
- **B:** Incorrect. Obscure names offer no real protection; attackers scan by IP address.
- **C:** Incorrect. Updates help, but a compromised PC could still reach the payment servers freely over the flat network.
- **D:** Incorrect. Static addressing does not restrict traffic between systems.

Source: https://csrc.nist.gov/pubs/sp/800/41/r1/final

</details>

### Question 2 (Secure by Design)

In a data center, all servers can talk to each other freely. The security team wants to limit east-west traffic so that a compromised web server cannot reach the HR database. Which approach fits best?

- **A.** A new VLAN for all servers together
- **B.** Microsegmentation with workload-level policies
- **C.** A bigger perimeter firewall at the internet edge
- **D.** Disabling logging on internal switches

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Microsegmentation applies access policies close to workloads. It reduces lateral movement in data centers and cloud environments and supports zero trust.

- **A:** Incorrect. Putting all servers in one VLAN keeps the same flat access.
- **B:** Correct. Fine-grained policies allow only required flows between workloads.
- **C:** Incorrect. The perimeter firewall does not control traffic between internal servers.
- **D:** Incorrect. Removing logs reduces visibility without limiting traffic.

Source: https://csrc.nist.gov/pubs/sp/800/215/final

</details>

### Question 3 (Secure by Design)

In a billing API, a logged-in customer changes the URL from /api/invoices/1001 to /api/invoices/1002 and receives another customer's invoice. Which weakness does this show?

- **A.** Unrestricted resource consumption
- **B.** Broken object level authorization
- **C.** Server-side request forgery (SSRF) in the invoice service
- **D.** Missing TLS encryption

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

BOLA is the top risk in the OWASP API Security Top 10 (2023). Every request that uses an object ID must be checked against the caller's permissions on that object.

- **A:** Incorrect. That risk is about missing rate limits and resource exhaustion.
- **B:** Correct. The API does not check that the requested object belongs to the authenticated user.
- **C:** Incorrect. SSRF makes the server fetch a URL chosen by the attacker. That is not what happens here.
- **D:** Incorrect. TLS protects data in transit; the problem is the server returning data to the wrong user.

Source: https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/

</details>

### Question 4 (Secure by Design)

A company still keeps CVs of job applicants from ten years ago in a shared folder, even though the hiring processes ended long ago and there is no legal reason to keep them. Which principle is being broken?

- **A.** Purpose limitation
- **B.** Lawfulness of international transfers
- **C.** Storage limitation
- **D.** Data portability

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Storage limitation requires defined retention periods and secure disposal. Old personal data adds breach impact without business value.

- **A:** Incorrect. Purpose limitation is about using data only for compatible purposes; the issue here is keeping it too long.
- **B:** Incorrect. No transfer is described.
- **C:** Correct. Personal data should be kept no longer than necessary for the purpose for which it was collected.
- **D:** Incorrect. Portability is a right to obtain and transfer data.

Source: https://eur-lex.europa.eu/eli/reg/2016/679/oj

</details>

### Question 5 (Security Operations)

In the ERP system, one role combines "create purchase order" and "approve purchase order." Users in this role could buy and approve their own orders. How should this be fixed?

- **A.** Give the role to more users so the work gets done faster
- **B.** Remove all approvals from the purchase process
- **C.** Split them into separate, conflicting roles
- **D.** Allow the conflict, but ask users to promise not to misuse it

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Role design must enforce separation of duties. Identity governance tools can detect and block toxic combinations of permissions.

- **A:** Incorrect. More users with the same conflict increases risk.
- **B:** Incorrect. This removes a key control.
- **C:** Correct. Separating conflicting duties prevents one person from completing the whole process alone.
- **D:** Incorrect. A promise is not a control.

Source: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final

</details>

### Question 6 (Security Operations)

Several users report that the six-digit codes from their authenticator app are always rejected. Their phones' clocks are set manually and are several minutes off. Why does this cause failures?

- **A.** The codes are based on the phone's battery level
- **B.** Authenticator apps work only on Wi-Fi
- **C.** The codes depend on the phone's GPS location
- **D.** TOTP codes depend on synchronized clocks

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Time-based one-time passwords (TOTP, RFC 6238) combine a shared secret with the current time step, usually 30 seconds. Large clock differences cause valid codes to fail.

- **A:** Incorrect. Battery level does not affect TOTP codes.
- **B:** Incorrect. TOTP apps work offline.
- **C:** Incorrect. Location is not part of TOTP.
- **D:** Correct. The server and the app compute codes for the same short time step.

Source: https://www.rfc-editor.org/rfc/rfc6238

</details>

### Question 7 (Security Operations)

Accounts are created and removed by hand when HR sends emails to IT. Several leavers kept access for weeks. Which improvement addresses the root cause?

- **A.** Review all accounts once every five years
- **B.** Automate account changes from HR events
- **C.** Ask HR to send emails in capital letters
- **D.** Let employees delete their own accounts when they leave

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Identity lifecycle management links HR events to account changes. Automation reduces errors and delays, especially for leavers.

- **A:** Incorrect. This is far too slow.
- **B:** Correct. Automated provisioning ties access to employment status in a timely way.
- **C:** Incorrect. Formatting does not fix the process.
- **D:** Incorrect. Leavers cannot be relied on to remove their access.

Source: https://www.ncsc.gov.uk/collection/10-steps/identity-and-access-management

</details>

### Question 8 (Security Operations)

A review of core network switches shows that they are managed over Telnet and HTTP, use a shared local admin password, and have unused services enabled. Which set of changes best hardens them?

- **A.** Rename the switches and keep the rest
- **B.** Enable remote management from the internet to allow faster support
- **C.** Keep the settings but put the switches in a locked room
- **D.** SSH/HTTPS only, central AAA, unused services off

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Network devices need hardening like servers: secure management protocols, individual authenticated access, logging, current firmware, and disabled unneeded services.

- **A:** Incorrect. Names do not affect security.
- **B:** Incorrect. This increases exposure.
- **C:** Incorrect. Physical security does not fix insecure remote management.
- **D:** Correct. Secure management protocols, individual accounts, and fewer services reduce attack paths.

Source: https://www.cisecurity.org/controls/network-infrastructure-management

</details>

### Question 9 (Cybersecurity Principles and Techniques)

A security architect explains the zero trust idea of "assume breach" to the IT team. Which design choice follows this idea most closely?

- **A.** Trusting all traffic once it passes the perimeter firewall
- **B.** Segment systems and monitor continuously
- **C.** Relying on yearly penetration tests to find attackers
- **D.** Disabling logging on internal systems to improve performance

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Assume breach means designing as if an attacker is already present. It leads to least privilege, segmentation, encryption, and continuous monitoring to reduce the blast radius.

- **A:** Incorrect. This relies on the perimeter, which assume breach rejects.
- **B:** Correct. If an attacker is already inside, segmentation and monitoring limit the damage.
- **C:** Incorrect. Yearly tests cannot detect an attacker who is already active.
- **D:** Incorrect. Less logging reduces the ability to detect a breach.

Source: https://www.cisa.gov/zero-trust-maturity-model

</details>

### Question 10 (Cybersecurity Principles and Techniques)

A sign-up page for a newsletter has a pre-ticked box that says "I agree to share my data with marketing partners." Why is this a problem under EU privacy law?

- **A.** The box must also be ticked by the user's employer.
- **B.** Pre-ticked boxes are not valid consent.
- **C.** Consent is never needed for marketing.
- **D.** The box must be placed at the bottom of the page, below the privacy notice.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Under GDPR, consent must be freely given, specific, informed, and unambiguous. Pre-ticked boxes do not meet this standard.

- **A:** Incorrect. Employer approval is unrelated.
- **B:** Correct. Silence, pre-ticked boxes, or inactivity do not constitute consent.
- **C:** Incorrect. Consent is often the basis for marketing and data sharing.
- **D:** Incorrect. Placement is not the legal problem; the box being pre-ticked is.

Source: https://eur-lex.europa.eu/eli/reg/2016/679/oj

</details>

## More practice

Full course with 6 timed practice exams: [ISACA CCS Cybersecurity Specialist: 6 Practice Exams (Udemy)](https://www.udemy.com/course/isaca-ccs-cybersecurity-specialist-6-practice-exams/?referralCode=3BE50D1032475A305DE7)

*Disclosure: the course is ours. Not affiliated with or endorsed by AWS, ISACA or ISC2. Questions written with AI assistance and checked against the official documentation.*

## Related free question sets

- [CompTIA Security+ SY0-801 (V8): 10 free practice questions](../comptia-security-plus-sy0-801/README.md)
- [ISC2 AI Security Certification (Pilot): 10 free practice questions](../isc2-ai-security/README.md)
- [Cisco CCNA 200-301 v2.0: 10 free practice questions](../ccna-200-301-v2/README.md)

[← All certifications](../README.md)
