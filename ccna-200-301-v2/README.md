# CCNA 200-301 v2.0 practice questions: 10 free questions with explanations

10 original practice questions for the **Cisco CCNA v2.0 (200-301)** exam, written from the [official v2.0 exam topics](https://learningnetwork.cisco.com/s/ccna-v2-exam-topics). Every question explains every answer option and links to a public source (IETF RFCs, IEEE, Wikipedia technical pages). These are not real exam questions.

**Exam facts (checked 5 Dec 2026):** first test date 3 February 2027, 120 minutes, US$300, English and Japanese, reported as pass/fail. Cisco does not publish the number of questions or a numeric passing score. Domains: Network Infrastructure and Connectivity 25%, Switching and Network Access 25%, IP Routing 20%, Network Services and Security 20%, AI, and Network Operations and Management 10%.

## Questions

### Question 1 (Network Infrastructure and Connectivity)

An office plans to use the 6 GHz band with Wi-Fi 6E. Which security requirement applies?

- **A.** Open networks without encryption are preferred for speed
- **B.** WPA2-Personal with TKIP is required
- **C.** WPA3 (or Enhanced Open/OWE) is required
- **D.** WEP must be enabled for backward compatibility

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Wi-Fi 6E in 6 GHz requires WPA3-Personal (SAE), WPA3-Enterprise, or Enhanced Open (OWE). Older security modes are not allowed.

- **A:** Incorrect. 6 GHz requires protected connections; OWE replaces open networks.
- **B:** Incorrect. TKIP is not allowed on 6 GHz.
- **C:** Correct. The 6 GHz band requires WPA3 or OWE.
- **D:** Incorrect. WEP is not supported on 6 GHz.

Source: https://en.wikipedia.org/wiki/IEEE_802.11ax

</details>

### Question 2 (Network Infrastructure and Connectivity)

Live migration of a VM from host A to host B fails network checks. Host B's trunk does not allow the VM's VLAN. What must be done?

- **A.** Allow the VM's VLAN on host B's trunk
- **B.** Use a type 2 hypervisor on host B
- **C.** Change the VM to use a container instead
- **D.** Give the VM a new IP address after it moves to host B

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

For live migration, the destination host needs the same VLANs and port groups on its virtual switch and physical trunk. Otherwise the VM loses connectivity after moving.

- **A:** Correct. The destination host must reach the same VLAN.
- **B:** Incorrect. The hypervisor type is not the problem.
- **C:** Incorrect. Containers are not the fix.
- **D:** Incorrect. Live migration keeps the same IP.

Source: https://en.wikipedia.org/wiki/Hypervisor

</details>

### Question 3 (Switching and Network Access)

A security audit finds that an internet-facing router interface sends CDP messages to the ISP. What should be done?

- **A.** Enable PortFast on the interface
- **B.** Change the CDP timer to 5 seconds
- **C.** Disable CDP on that interface
- **D.** Enable LLDP instead of CDP on that interface toward the ISP

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

CDP and LLDP reveal platform, software version, and addresses. Disable them on interfaces toward untrusted networks (no cdp enable, no lldp transmit).

- **A:** Incorrect. PortFast is a switch feature for edge ports.
- **B:** Incorrect. A shorter timer sends information more often.
- **C:** Correct. This stops sharing device information with an untrusted network.
- **D:** Incorrect. LLDP would also share device details.

Source: https://en.wikipedia.org/wiki/Cisco_Discovery_Protocol

</details>

### Question 4 (Switching and Network Access)

Two connected switch ports are both set to switchport mode dynamic auto. What is the result?

- **A.** Both ports become err-disabled
- **B.** The link becomes an EtherChannel
- **C.** A trunk forms, because both sides support DTP
- **D.** The link stays an access link

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

dynamic auto only responds to DTP. A trunk forms with desirable–auto, desirable–desirable, or trunk–auto/desirable, but not with auto–auto.

- **A:** Incorrect. A DTP mismatch does not err-disable ports.
- **B:** Incorrect. DTP does not form port channels.
- **C:** Incorrect. Auto waits for the other side to start negotiation.
- **D:** Correct. Two auto ports never start negotiation, so no trunk forms.

Source: https://en.wikipedia.org/wiki/Dynamic_Trunking_Protocol

</details>

### Question 5 (IP Routing)

Which TWO statements correctly compare VRRP and HSRP? Select TWO.

- **A.** VRRP can use a router's real interface address as the virtual IP
- **B.** VRRP preemption is disabled by default
- **C.** HSRP uses the terms master and backup
- **D.** VRRP is an open standard, while HSRP is Cisco proprietary
- **E.** HSRP supports only IPv6 networks

<details>
<summary>Show the answer and explanation</summary>

**Correct answers: A, D**

VRRP is an IETF standard with master and backup roles, preemption on by default, and an optional real-IP owner. HSRP is Cisco proprietary with active and standby roles, and preemption is off by default.

- **A:** Correct. In VRRP, the address owner can use its own interface IP.
- **B:** Incorrect. VRRP preemption is enabled by default.
- **C:** Incorrect. HSRP uses active and standby.
- **D:** Correct. VRRP is defined by the IETF; HSRP is Cisco's protocol.
- **E:** Incorrect. HSRP supports both IPv4 and IPv6.

Source: https://datatracker.ietf.org/doc/html/rfc5798

</details>

### Question 6 (IP Routing)

Which statement about OSPFv3 for IPv6 is correct?

- **A.** OSPFv3 cannot run on the same router as OSPFv2
- **B.** OSPFv3 uses broadcast to 255.255.255.255 to find neighbors
- **C.** OSPFv3 is enabled per interface and uses link-local addresses
- **D.** OSPFv3 requires a separate IPv6 router ID format that is 128 bits long

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

OSPFv3 is configured per interface (ipv6 ospf 1 area 0), uses link-local addresses for neighbor communication and multicast FF02::5/FF02::6, and still uses a 32-bit router ID.

- **A:** Incorrect. Both can run at the same time for IPv4 and IPv6.
- **B:** Incorrect. OSPFv3 uses the IPv6 multicast addresses FF02::5 and FF02::6.
- **C:** Correct. OSPFv3 is configured on interfaces and uses link-local addresses as sources.
- **D:** Incorrect. The router ID is still a 32-bit value written like an IPv4 address.

Source: https://datatracker.ietf.org/doc/html/rfc5340

</details>

### Question 7 (Network Services and Security)

In show ip nat translations, which address type is the private address of an internal host as it appears inside the network?

- **A.** Inside local
- **B.** Outside global
- **C.** Inside global
- **D.** Outside local

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Inside local = real private address of the inside host. Inside global = its translated public address. Outside global = the real address of the external host. Outside local = how the external host appears inside.

- **A:** Correct. Inside local is the address assigned to the inside host.
- **B:** Incorrect. Outside global is the real address of the outside host.
- **C:** Incorrect. Inside global is the public address that represents the inside host outside.
- **D:** Incorrect. Outside local is how an outside host appears to the inside network.

Source: https://datatracker.ietf.org/doc/html/rfc3022

</details>

### Question 8 (Network Services and Security)

After TACACS+ authentication succeeds, administrators should get their privilege level from the server. Which AAA command enables this?

- **A.** username admin privilege 15 secret only
- **B.** aaa authentication login default group tacacs+
- **C.** aaa accounting exec default start-stop group tacacs+
- **D.** aaa authorization exec default group tacacs+ local

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

AAA separates authentication (who you are), authorization (what you may do, such as exec privilege and commands), and accounting (what you did).

- **A:** Incorrect. This uses a local account, not the server.
- **B:** Incorrect. This handles authentication only.
- **C:** Incorrect. Accounting records sessions; it does not grant privileges.
- **D:** Correct. Exec authorization assigns the session's privilege from the server.

Source: https://datatracker.ietf.org/doc/html/rfc8907

</details>

### Question 9 (AI, and Network Operations and Management)

Which approach describes declarative infrastructure as code?

- **A.** Files define the desired end state, and a tool makes devices match it
- **B.** A monitoring system sends alerts when configurations differ
- **C.** A script lists every command step by step without checking the current state
- **D.** An engineer types commands on each device in the right order

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Declarative IaC describes the desired state (for example VLANs and interfaces) in version-controlled files. The tool calculates and applies the needed changes.

- **A:** Correct. Declarative tools focus on what the result should be.
- **B:** Incorrect. Monitoring alone does not define or apply state.
- **C:** Incorrect. That is an imperative approach.
- **D:** Incorrect. That is manual, imperative management.

Source: https://en.wikipedia.org/wiki/Infrastructure_as_code

</details>

### Question 10 (AI, and Network Operations and Management)

How does an agentic AI system in network operations differ from a simple chatbot?

- **A.** It can only answer questions about network documentation
- **B.** It plans steps and uses tools, such as show commands, to reach a goal
- **C.** It replaces routing protocols such as OSPF and EIGRP in the data plane of each router
- **D.** It works only offline and cannot access any network devices

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

An AI agent breaks a goal into steps and uses tools (APIs, CLI, ticketing) to collect data and take actions. In network operations this needs guardrails: limited permissions, logging, and human approval for changes.

- **A:** Incorrect. That describes a basic question-and-answer assistant.
- **B:** Correct. Agentic AI acts toward a goal through tools, usually with guardrails and human approval.
- **C:** Incorrect. Agentic AI does not replace routing protocols.
- **D:** Incorrect. Agents are useful precisely because they can access tools and data.

Source: https://en.wikipedia.org/wiki/Intelligent_agent

</details>


## Want more practice?

The full course has **6 timed practice exams, 60 questions each (360 in total)**, weighted like the 5 v2.0 domains, with "Select TWO" questions, scenario stems, an explanation for every option and a source link for every question:

[CCNA 200-301 v2.0 Practice Exams 2027: 6 Full Mock Exams (Udemy)](https://www.udemy.com/course/ccna-200-301-v20-practice-exams-2027-6-full-mock-exams/?referralCode=98D1572F9830F960A386)

This repository is free and stays free. The full practice course is ours (paid, on Udemy). It is not affiliated with, endorsed by or sponsored by Cisco Systems, Inc. Cisco and CCNA are trademarks of Cisco Systems, Inc. Questions were written with AI assistance and checked against the official exam topics and the linked sources.

## Related free question sets

- [CompTIA Security+ SY0-801 (V8): 10 free practice questions](../comptia-security-plus-sy0-801/README.md)
- [ISACA CCS Cybersecurity Specialist: 10 free practice questions](../isaca-ccs/README.md)

[← All certifications](../README.md)
