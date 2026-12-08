# CCAR-F practice questions (Claude Certified Architect – Foundations): 10 free questions with explanations

10 original practice questions for the **Claude Certified Architect – Foundations (CCAR-F)** exam. They are written in the scenario style of the official exam guide. Every question explains every answer option. These are not real exam questions.

## CCAR-F facts (from the official exam guide, v1.0, July 2026)

| Item | Value |
| --- | --- |
| Questions | 60, multiple-choice and multiple-response |
| Scenarios | 4, drawn at random from a bank of 6 |
| Time | 120 minutes |
| Passing score | 720 on a scaled 100 to 1,000 scale |
| Delivery | Proctored. Anthropic currently offers the certification through its partner program, so check your eligibility on the official Anthropic certification page before you plan your exam |

| Domain | Weight |
| --- | --- |
| Agentic Architecture and Orchestration | 27% |
| Tool Design and MCP Integration | 18% |
| Claude Code Configuration and Workflows | 20% |
| Prompt Engineering and Structured Output | 20% |
| Context Management and Reliability | 15% |

## Questions

### Question 1 (Agentic Architecture & Orchestration)

Scenario: Developer Productivity with Claude. You defined a test-writer subagent in the Agent SDK with the description "Helper agent." Claude rarely delegates test writing to it, even when asked to "add unit tests for the parser." What is the most likely fix?

- **A.** Rename the subagent to "agent-1" so it appears first in the list.
- **B.** Move all of the test-writing instructions into the main agent's system prompt instead.
- **C.** Add more tools to the subagent so it looks more capable.
- **D.** Write a description that says when Claude should use the subagent.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

An AgentDefinition needs a description (when to use the agent) and a prompt (its system prompt), and can restrict tools. The description is what Claude reads when deciding whether to delegate. Exam guide: Domain 1 (Agentic Architecture & Orchestration), Task Statement 1.3. Reference: Claude Agent SDK docs, 'Subagents in the SDK' (AgentDefinition, what subagents inherit, parallel subagents).

- **A:** Incorrect. Names and order are not how delegation decisions are made.
- **B:** Incorrect. That removes the benefit of a specialized subagent instead of fixing the delegation signal.
- **C:** Incorrect. Tools do not tell Claude when the subagent is appropriate.
- **D:** Correct. Claude uses the AgentDefinition description to decide when to delegate. A vague description gives it no reason to choose the subagent.

</details>

### Question 2 (Agentic Architecture & Orchestration)

Scenario: Developer Productivity with Claude. Your developer agent must generate the same boilerplate (handler, validation, tests, docs entry) for each of 40 new API endpoints, all following one known template. Which decomposition is most suitable?

- **A.** One prompt that generates all 40 endpoints at once.
- **B.** An open-ended investigation of the codebase before each endpoint, so the agent can discover again how endpoints are built.
- **C.** A fixed prompt chain applied per endpoint: handler, then validation, then tests, then docs.
- **D.** Dynamic decomposition that re-plans the steps for each endpoint from scratch.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Select prompt chaining for predictable multi-step work, and dynamic decomposition for open-ended investigation. Exam guide: Domain 1 (Agentic Architecture & Orchestration), Task Statement 1.6. Reference: Claude API docs, 'Prompting best practices' (be clear and direct, use examples, long-context tips).

- **A:** Incorrect. Attention dilutes across such a large output.
- **B:** Incorrect. The template is already known.
- **C:** Correct. The steps are predictable and identical for each endpoint, which suits prompt chaining.
- **D:** Incorrect. Re-planning a known template adds cost and variation.

</details>

### Question 3 (Agentic Architecture & Orchestration)

Scenario: Developer Productivity with Claude. You fork an agent session to try two refactoring approaches in parallel in the same project directory. Afterwards, files contain a mix of both approaches. What explains this?

- **A.** The second fork should have used --continue.
- **B.** The forks shared the same session ID.
- **C.** Forking is broken and should copy files too.
- **D.** Forking branches the conversation history, not the files on disk.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Fork creates a new session with a copy of the history. It does not branch the filesystem; to branch and revert file changes, use file checkpointing or separate working copies. Exam guide: Domain 1 (Agentic Architecture & Orchestration), Task Statement 1.7. Reference: Claude Agent SDK docs, 'Work with sessions' (continue, resume, fork).

- **A:** Incorrect. --continue would not branch at all.
- **B:** Incorrect. Forks get their own session IDs.
- **C:** Incorrect. The documented behavior is that forks branch the conversation only.
- **D:** Correct. File edits in one fork are real and visible to the other; use checkpointing, git branches or separate worktrees to isolate files.

</details>

### Question 4 (Tool Design & MCP Integration)

Scenario: Developer Productivity with Claude. Your team needs Claude Code to read and update Jira tickets. A developer proposes building a custom MCP server for Jira. What is the better default?

- **A.** Use an existing, maintained Jira MCP server, and reserve custom servers for team-specific workflows.
- **B.** Build the custom server, because custom servers are always faster.
- **C.** Skip MCP and let Claude call the Jira REST API with curl through Bash.
- **D.** Paste a Jira export into CLAUDE.md every morning, so Claude always has the current ticket list in context.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Choose existing community MCP servers for standard integrations such as Jira, and build custom servers for team-specific needs. Exam guide: Domain 2 (Tool Design & MCP Integration), Task Statement 2.4. Reference: Claude Code docs, 'Connect Claude Code to tools via MCP' (local, project and user scopes; .mcp.json; environment variable expansion).

- **A:** Correct. Standard integrations are usually well covered; building your own adds maintenance for no gain.
- **B:** Incorrect. Speed is not the main concern, and building it costs time.
- **C:** Incorrect. Raw API calls lose structured tool descriptions and safer, scoped access.
- **D:** Incorrect. Static exports go stale quickly and waste context.

</details>

### Question 5 (Tool Design & MCP Integration)

Scenario: Claude Code for Continuous Integration. Your CI agent must find every place in the codebase that logs the error message "PAYMENT_TIMEOUT". Which built-in tool is the best first choice?

- **A.** Edit, adding a marker comment next to each occurrence so the agent can find them later
- **B.** Glob, with the pattern **/PAYMENT_TIMEOUT*
- **C.** Read, starting with the largest files
- **D.** Grep

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Use Grep for searching code content across a codebase, for example locating error messages or callers of a function. Exam guide: Domain 2 (Tool Design & MCP Integration), Task Statement 2.5. Reference: Claude Code docs, 'Tools reference' (Read, Write, Edit, Bash, Grep, Glob).

- **A:** Incorrect. Edit changes files; it is not a search tool.
- **B:** Incorrect. Glob matches file names, not file contents.
- **C:** Incorrect. Reading files blindly is slow and uses context.
- **D:** Correct. Grep searches file contents for patterns such as error messages.

</details>

### Question 6 (Claude Code Configuration & Workflows)

Scenario: Developer Productivity with Claude. A developer says Claude Code ignores the team's logging rules in one service, but follows them elsewhere. You suspect a memory file is not being loaded. What is the quickest way to check which memory files the session has loaded?

- **A.** Delete and recreate CLAUDE.md.
- **B.** Run claude -p "what files do you see?"
- **C.** Run /memory in the session.
- **D.** Check the CI logs.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

The /memory command helps verify which memory files are loaded and diagnose inconsistent behavior across sessions. Exam guide: Domain 3 (Claude Code Configuration & Workflows), Task Statement 3.1. Reference: Claude Code docs, 'How Claude remembers your project' (CLAUDE.md locations, @imports, .claude/rules/, path-specific rules).

- **A:** Incorrect. This does not tell you what was loaded.
- **B:** Incorrect. This starts a different session and relies on the model's answer.
- **C:** Correct. /memory shows the loaded memory files and lets you open them.
- **D:** Incorrect. CI logs do not show the developer's interactive session.

</details>

### Question 7 (Claude Code Configuration & Workflows)

Scenario: Claude Code for Continuous Integration. In a CI-driven repair loop, Claude's first fix for a failing test does not work. What is the most useful input for the next iteration?

- **A.** The exact test failure output from the latest run.
- **B.** A new session with the original request only.
- **C.** The full CI log from the beginning of the pipeline, including dependency installation, so Claude has every possible detail.
- **D.** A message saying "it still fails, try harder".

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Test-driven iteration: write tests first, then iterate by sharing test failures with Claude. Exam guide: Domain 3 (Claude Code Configuration & Workflows), Task Statement 3.5. Reference: Claude Code docs, 'Best practices for Claude Code'.

- **A:** Correct. Sharing concrete test failures guides progressive improvement.
- **B:** Incorrect. The new session loses the earlier attempt and its result.
- **C:** Incorrect. Mostly noise; the relevant failure gets lost.
- **D:** Incorrect. No information about what failed.

</details>

### Question 8 (Prompt Engineering & Structured Output)

Scenario: Claude Code for Continuous Integration. Developers dismiss many automated review findings, but you cannot tell which kinds of code trigger the dismissed ones. What should you add to each finding to enable this analysis?

- **A.** A random ID.
- **B.** The model's overall confidence for the whole pull request.
- **C.** A longer explanation for each finding, so developers understand it better and dismiss fewer findings overall.
- **D.** A detected_pattern field naming the code construct that triggered the finding.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Adding detected_pattern fields to structured findings enables analysis of false-positive patterns when developers dismiss findings. Exam guide: Domain 4 (Prompt Engineering & Structured Output), Task Statement 4.4. Reference: Claude API docs, 'Structured outputs' and 'Strict tool use'.

- **A:** Incorrect. IDs help tracking but do not show what triggered the finding.
- **B:** Incorrect. A single score per PR cannot locate the problem patterns.
- **C:** Incorrect. Longer text does not support systematic analysis.
- **D:** Correct. Tracking the triggering pattern lets you find systematic false-positive sources.

</details>

### Question 9 (Prompt Engineering & Structured Output)

Scenario: Structured Data Extraction. Your extractor often returns null for the "delivery address" field on documents where the address is spread across several lines with labels like "Ship to:". What is the most effective change?

- **A.** Make the field required and non-nullable, so that the model cannot return null and has to find an address somewhere in the document.
- **B.** Add examples of documents where the address appears in different layouts, with the correct extraction.
- **C.** Remove "Ship to:" labels before sending the document.
- **D.** Ask Claude to "look harder for addresses".

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Add few-shot examples showing correct extraction from documents with varied formats to address empty or null extraction. Exam guide: Domain 4 (Prompt Engineering & Structured Output), Task Statement 4.2. Reference: Claude API docs, 'Prompting best practices' (be clear and direct, use examples, long-context tips).

- **A:** Incorrect. This invites fabrication.
- **B:** Correct. Few-shot examples of varied formats address empty or null extraction of required fields.
- **C:** Incorrect. You remove a useful signal.
- **D:** Incorrect. Too vague.

</details>

### Question 10 (Context Management & Reliability)

Scenario: Developer Productivity with Claude. Phase 1 of an investigation (mapping the payment flow) is complete. Phase 2 will use new subagents to examine three components in depth. How should Phase 2 begin?

- **A.** Put a summary of Phase 1 findings in each new subagent's prompt.
- **B.** Start Phase 2 subagents with no background so they are unbiased.
- **C.** Run /compact in the coordinator and assume the subagents see the result.
- **D.** Give each Phase 2 subagent the full Phase 1 transcript.

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Summarize key findings from one exploration phase before spawning subagents for the next phase, injecting summaries into initial context. Exam guide: Domain 5 (Context Management & Reliability), Task Statement 5.4. Reference: Claude Agent SDK docs, 'Subagents in the SDK' (AgentDefinition, what subagents inherit, parallel subagents).

- **A:** Correct. Subagents start fresh, so a concise summary gives them the needed background without the verbose history.
- **B:** Incorrect. They would repeat Phase 1 work.
- **C:** Incorrect. Subagents do not inherit the coordinator's context.
- **D:** Incorrect. The transcript is long and mostly irrelevant detail.

</details>

## More practice

Full course with 360 scenario questions in 6 exams of 60 (36 Select TWO questions, every option explained, a documentation reference on every question): [Claude Certified Architect Foundations CCAR-F Practice Exams (Udemy)](https://www.udemy.com/course/claude-certified-architect-foundations-ccar-f-practice-exams-tt/?referralCode=4C99A614364EED0F46D3)

*Disclosure: the course is ours (paid, on Udemy). Not affiliated with or endorsed by Anthropic. Questions were written with AI assistance and checked against the current Anthropic documentation.*

[← All certifications](../README.md)
