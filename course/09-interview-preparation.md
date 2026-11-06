# Domain 9: FDE Interview Preparation

Weight: **7%** of the mock exam. Core question: *Can I show all of the above under interview conditions?*

FDE interview loops test the same things the job demands: can you write working code quickly, break down a vague problem, design a system under real customer constraints and earn the trust of a skeptical stakeholder. Formats differ by company and change often, so this domain teaches the skills each round probes and gives original practice prompts. Do not hunt for leaked questions; interviewers rotate them, and memorized answers fall apart at the first follow-up.

> [!IMPORTANT]
> Prepare and interview as yourself. Using an AI assistant, agent or another person to answer live interview questions or complete an assessment on your behalf is dishonest, usually breaks the hiring company's rules and will surface on the job within weeks.

## Learning objectives

- [ ] Describe the common FDE interview rounds and what each one evaluates.
- [ ] Solve practical coding problems (parsing, transforming, integrating, debugging) cleanly within 45 minutes while talking through trade-offs.
- [ ] Run a decomposition interview using the loop from Domain 2 and keep the interviewer engaged as a customer.
- [ ] Design a system under customer constraints: restricted networks, legacy systems, messy data, compliance.
- [ ] Prepare a story bank that covers ownership, ambiguity, customer conflict, technical depth and failure.
- [ ] Handle customer role-play scenarios with empathy and a plan.
- [ ] Ask questions that reveal how the company actually runs its forward deployed teams.

## Core concepts

### The typical loop

| Round | Usually tests | Strong signal | Weak signal |
| --- | --- | --- | --- |
| Recruiter or hiring manager screen | Motivation, fit with travel and customer work | Specific reasons you want customer-facing engineering | "I want to do less coding" or "more coding, no meetings" |
| Coding | Practical programming fluency | Working, readable code; tests or checks; clear narration | Silent coding, unhandled edge cases, no validation |
| Decomposition | Structuring ambiguity into a plan | Clarifies goal and users, finds the bottleneck, proposes a thin first slice | Jumps to a solution or a technology |
| System design | Architecture under constraints | States constraints first; justifies trade-offs; covers data, security, operations | Generic cloud diagram ignoring the customer's environment |
| Customer or behavioral | Ownership, communication, judgment | Concrete stories with measurable outcomes and honest reflection | Vague "we did" stories with no personal decision |
| Build exercise or take-home (some companies) | Shipping speed and quality | Small, working, documented, tested | Over-engineered or unfinished |

### Coding rounds

FDE coding problems tend to be practical rather than puzzle-heavy: parse a log or file format, reconcile two datasets, call and paginate an API, implement a small rate limiter or cache, write a scheduler, fix a buggy function. Algorithmic fundamentals (hash maps, sorting, graphs, intervals, heaps) still matter because they appear inside practical problems.

A reliable approach:

1. Restate the problem and confirm input and output with one concrete example.
2. Ask about scale, malformed input and what should happen on errors.
3. Describe the approach and its complexity in two sentences before typing.
4. Write clean code with clear names; handle the main edge cases explicitly.
5. Run through the example by hand, then add one or two test cases.
6. Discuss what you would change for production: validation, logging, streaming large inputs, concurrency.

Original practice prompts (write each in under 45 minutes):

- Given two CSV exports of customer accounts from different systems with inconsistent IDs and name formats, produce a matched list, an unmatched list from each side and a confidence score per match.
- Implement a client for a paginated REST API with rate limiting that retries on 429 and 5xx with backoff and resumes from the last page after a crash.
- Parse a multi-line application log, group entries by request ID and report the slowest ten requests with their slowest step.
- Given a list of shift assignments with start and end times, find all workers double-booked and the overlapping intervals.
- Implement an in-memory key-value store with time-to-live per key and a method returning the number of live keys at any timestamp.
- Given a directed graph of service dependencies, return a safe deploy order, or report the cycle if none exists.

### Decomposition rounds

The interviewer gives an open problem ("a city wants to reduce emergency response times," "a retailer is losing money on returns") and plays the customer. You are evaluated on structure, curiosity and judgment, not on a right answer.

| Phase (about 45 minutes) | Time | What to do |
| --- | :-: | --- |
| Clarify | 5-8 min | Goal, metric, users, scale, what success looks like, what has been tried |
| Map | 8-10 min | Current workflow, where time or money is lost, what data exists |
| Structure | 8-10 min | Issue tree; pick the branch with the most impact and the most actionable data |
| Propose | 10-12 min | Options, then a first slice with acceptance criteria and a metric |
| Risks and next steps | 5 min | Riskiest assumptions, cheapest tests, how you would expand |

Habits that score well: think aloud, write the structure where the interviewer can see it, check in ("does that match what you see in your operation?"), use rough numbers, and change course gracefully when the customer reveals new information. Technology should appear late and only as needed.

### System design rounds

FDE system design differs from product system design in one way: the environment is given, and it is hostile. Start by asking for constraints.

| Constraint to ask about | Why it changes the design |
| --- | --- |
| Where it must run (SaaS, customer cloud, on premises, air-gapped) | Model choice, packaging, update process |
| Data sources and their access paths | Pipeline design and freshness |
| Identity and permissions model | Authorization and agent delegation |
| Compliance regime | Residency, logging, retention, approvals |
| Scale and latency needs | Batch versus streaming, serving capacity |
| Who will operate it after you leave | Simplicity, observability, runbooks |

Original practice prompts:

- Design an agent that helps a regional utility's call center answer outage questions, running entirely in the utility's data center, using their outage management system and crew dispatch data.
- Design a pipeline and review tool that extracts obligations from 200,000 legacy supplier contracts for a manufacturer whose legal team must approve every extracted clause.
- Design a system that lets field engineers on oil platforms with intermittent connectivity query maintenance manuals and equipment history.
- Design the integration layer that lets one agent platform serve twenty customers, each with its own identity provider, data warehouse and network restrictions.

Cover in each: constraints, architecture diagram, data flow, model and serving choice, tools and permissions, evals, observability, security, rollout plan with autonomy levels and what you would build first.

### Behavioral and customer rounds

Build a **story bank** of eight to ten stories from your own experience, each told in about two minutes using situation, task, action, result and learning. Tag each story with the competencies it shows.

| Competency | Prompt to find your story |
| --- | --- |
| Ownership of an outcome | When did you keep going after your part was technically done? |
| Ambiguity | When did you start with an unclear problem and define it yourself? |
| Customer conflict | When did a customer or stakeholder want something you thought was wrong? |
| Technical depth | What is the hardest bug or design problem you solved, in detail? |
| Speed | When did you ship something useful far faster than expected? How? |
| Failure | When did something you built fail in front of users? What changed afterward? |
| Influence without authority | When did you change a decision you did not own? |
| Saying no | When did you decline a request, and how did the relationship fare? |

Make "I" explicit, quantify results, and include what you would do differently. Interviewers probe two or three levels deep; only real stories survive.

### Customer role-play

Some loops include a role-play: the interviewer is an upset or skeptical customer. Original practice scenarios:

- The customer's head of operations says the agent made a wrong decision that cost them a key account and wants it switched off today.
- The customer's IT lead refuses to open a firewall port your deployment needs and says your product "should work without it."
- An executive asks you to commit to a go-live date in front of their board, but a data dependency is unresolved.
- A user tells you privately that their manager is forcing adoption and the tool makes their job harder.

A strong response: listen and acknowledge, separate facts from interpretation, propose an immediate safe step (for example drop to human approval), agree on how to investigate, commit to a specific follow-up time and do not promise what you do not control.

### Questions to ask the company

| Question | What the answer reveals |
| --- | --- |
| How do field learnings get into the product, and can you give a recent example? | Whether the feedback loop is real |
| What share of an FDE's time is building versus meetings and travel? | Day-to-day reality |
| How are FDEs evaluated: customer outcomes, revenue, product contributions? | Incentives |
| How long is a typical engagement, and how are rotations handled? | Burnout risk and growth |
| What happens when a customer asks for something the product should not do? | Support for saying no |

## Patterns and anti-patterns

| Pattern | Why it works |
| --- | --- |
| Narrate trade-offs while coding | Interviewers grade reasoning, not just output |
| Ask for constraints before designing | Shows field experience and prevents generic answers |
| Story bank prepared and rehearsed aloud | Fluent, specific answers under pressure |
| Mock interviews with peers playing customers | Builds comfort with interruption and pushback |
| Timed practice | Matches the real pressure of a 45-minute round |

| Anti-pattern | Consequence |
| --- | --- |
| Memorizing leaked questions | Collapses at the first follow-up; may breach agreements |
| Leading with technology in decomposition | Signals solution-first thinking |
| "We" stories with no personal decision | Interviewer cannot assess you |
| Overpromising in role-play | Shows the exact behavior that damages customer trust |
| Ignoring operations and security in design | Signals you have not owned a deployment |

## Reading list

- [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) and its [behavioral interview guide](https://www.techinterviewhandbook.org/behavioral-interview/).
- [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university): a fundamentals study plan.
- [NeetCode roadmap](https://neetcode.io/roadmap): structured practice by pattern.
- [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) and [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101).
- [What are Forward Deployed Engineers, and why are they so in demand?](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers): how companies describe the role and its loops.
- [Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87): useful background for the role distinctions interviewers expect you to understand.
- Revisit Domains 2, 5 and 8 of this course: they are the substance behind the decomposition, design and customer rounds.

## Free credentials

| Credential | Provider | Why it fits |
| --- | --- | --- |
| [Python](https://www.kaggle.com/learn/python) and [Advanced SQL](https://www.kaggle.com/learn/advanced-sql) | Kaggle Learn | Fluency for practical coding rounds |
| [Palantir learning paths and certifications](https://learn.palantir.com/) | Palantir | Platform familiarity valued in Palantir-style loops |
| [Building with the Claude API](https://academy.claude.com/courses/building-with-the-claude-api) | Anthropic Academy | Evidence of applied LLM engineering |

More options in the [Free AI Certifications Tracker](../free-certifications/README.md).

## Hands-on lab

**Lab 9: Run a full mock loop.**

Find two peers and trade roles. Each round is timed and graded with the rubric below.

1. Coding (45 minutes): pick one practice prompt you have not seen. Solve it on a shared editor while narrating. Peer grades correctness, clarity, edge cases and communication.
2. Decomposition (45 minutes): peer chooses a prompt and plays the customer, revealing information only when asked.
3. System design (60 minutes): pick a design prompt. Produce a diagram and a one-page summary afterward.
4. Behavioral and role-play (45 minutes): peer asks three competency questions from your story bank list and runs one role-play scenario.
5. Write a self-assessment for each round and a two-week improvement plan targeting your weakest round.

Rubric for each round, scored 1 to 4:

| Criterion | 1 | 4 |
| --- | --- | --- |
| Structure | No visible approach | Clear, stated approach followed throughout |
| Technical quality | Incorrect or incomplete | Correct, clean, edge cases handled |
| Customer focus | Ignores users and constraints | Grounds every choice in users and constraints |
| Communication | Silent or rambling | Concise, checks in, adapts to feedback |
| Judgment | Overpromises or over-engineers | Right-sized, honest about risk |

Deliverable: `lab-09/` with your story bank, code from the coding round, the design summary, peer scores and the improvement plan.

## Review questions

1. In a decomposition interview, the interviewer says "assume you can use any AI model." Should you start by choosing one?

    <details><summary>Answer</summary>

    No. Clarify the goal, users, workflow and data first. The model choice is a late detail that depends on constraints you have not yet learned.

    </details>

2. What is the first thing to do in an FDE system design round?

    <details><summary>Answer</summary>

    Ask about the constraints: where it must run, data sources and access, identity, compliance, scale and who will operate it. The environment drives the design.

    </details>

3. Your coding solution works on the example. What should you do before saying you are done?

    <details><summary>Answer</summary>

    Walk through it with an edge case or two (empty input, malformed rows, duplicates), state its complexity and mention what you would add for production, such as validation, logging or streaming.

    </details>

4. Why do "we" stories score poorly in behavioral rounds?

    <details><summary>Answer</summary>

    The interviewer cannot tell what you personally decided or did. Make your own actions and reasoning explicit while crediting the team.

    </details>

5. In a role-play, an angry customer demands the agent be switched off today. What is a strong first response?

    <details><summary>Answer</summary>

    Acknowledge the impact, propose an immediate safe step such as reverting to human approval for the affected action class, agree on how you will investigate together and commit to a specific follow-up time. Do not argue or promise a root cause before you have evidence.

    </details>

6. Which question best tests whether a company's FDE-to-product feedback loop is real?

    <details><summary>Answer</summary>

    Ask for a recent, specific example of a field learning that became a product feature, and how long it took. Vague answers suggest the loop exists only on paper.

    </details>
