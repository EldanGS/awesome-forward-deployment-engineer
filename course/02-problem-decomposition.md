# Domain 2: Problem Decomposition and Scoping

Weight: **13%** of the mock exam. Core question: *What is the smallest thing that proves value this week?*

Customers rarely bring FDEs a specification. They bring a pain ("our analysts drown in vendor contracts"), a mandate ("we need an AI strategy for underwriting") or a symptom ("the plant keeps missing ship dates"). The FDE's distinctive skill is turning that ambiguity into a sequenced plan with a first slice small enough to ship in days. Several FDE hiring loops test this directly with an open-ended decomposition interview, but the skill matters far more on the job than in the interview.

## Learning objectives

- [ ] Run a structured discovery conversation that separates goals, users, workflows, data and constraints.
- [ ] Build an issue tree that breaks an ambiguous goal into mutually exclusive, collectively exhaustive sub-problems.
- [ ] Identify the riskiest assumption in a plan and design the cheapest test for it.
- [ ] Slice a solution into vertical increments and choose a first slice that real users can touch within two weeks.
- [ ] Estimate effort and value with order-of-magnitude reasoning and state the uncertainty.
- [ ] Write a scoping document with goals, non-goals, appetite, milestones and open questions.
- [ ] Say no, or "not yet", to requests without losing the sponsor.

## Core concepts

### The decomposition loop

Use the same loop in a customer workshop, a whiteboard interview or your own head. Each step has a question that must be answered before moving on.

| Step | Question | Output |
| --- | --- | --- |
| 1. Goal | What decision or outcome changes if this works? | One-sentence goal with a metric |
| 2. Users | Who does the work today, and who benefits from it being better? | Named personas with volumes (for example 40 adjusters, 1,200 claims per day) |
| 3. Workflow | What are the steps today, and where is time or money lost? | Current-state workflow with the bottleneck marked |
| 4. Data | What data exists for each step, where does it live and how good is it? | System inventory and data access path |
| 5. Constraints | What cannot change: regulation, systems, budget, timeline, politics? | Constraint list with owners |
| 6. Options | What are three different ways to attack the bottleneck? | Options with rough cost, value and risk |
| 7. Slice | What is the smallest version that proves the riskiest assumption? | First slice with acceptance criteria |
| 8. Measure | How will we know, and when? | Metric, baseline, target, review date |

Spend more time in steps 1 to 3 than feels comfortable. Most failed deployments solved the wrong bottleneck well.

### Asking good discovery questions

| Weak question | Stronger question | Why |
| --- | --- | --- |
| "Would an AI assistant help you?" | "Walk me through the last case you handled yesterday." | Past behavior is evidence; hypothetical enthusiasm is not |
| "What features do you want?" | "Where did you lose the most time last week?" | Locates the bottleneck instead of collecting a wish list |
| "Is the data clean?" | "When this number is wrong, how do you find out, and what do you do?" | Reveals data quality and the existing correction process |
| "Who approves this?" | "Who can stop this from going live, and what would they need to see?" | Surfaces hidden vetoes (security, legal, works council) |
| "How important is this?" | "What happens if we do nothing for six months?" | Tests urgency and budget reality |

### Issue trees

An issue tree breaks a goal into branches that do not overlap and together cover the problem. For a goal such as "reduce late shipments at a manufacturer by half":

```text
Reduce late shipments by 50%
├── Orders are promised with unrealistic dates
│   ├── Sales quotes ignore current capacity
│   └── Lead times in the ERP are stale
├── Production runs late
│   ├── Material shortages
│   │   ├── Supplier delays not visible in time
│   │   └── Inventory records inaccurate
│   └── Unplanned machine downtime
└── Finished goods ship late
    ├── Carrier capacity not booked early
    └── Paperwork and compliance holds
```

Then attach to each leaf: how much of the problem it explains (from data or estimates), whether the customer can act on it and whether you have data for it. The leaf with high impact, available data and a willing owner is your first slice.

### Riskiest assumption first

Every plan rests on assumptions. Rank them by **how likely they are to be wrong** times **how much of the plan collapses if they are**.

| Assumption type | Example | Cheapest test |
| --- | --- | --- |
| Value | Planners will act on early supplier delay warnings | Send a manual daily email of predicted delays for one week and watch what they do |
| Data | Supplier ship notices exist and arrive before the delay | Pull one month of notices and join them to receipts |
| Feasibility | An LLM can extract delay reasons from supplier emails | Label 50 emails, run a prompt, measure accuracy |
| Adoption | Planners will use a new screen instead of the ERP | Put the signal inside the tool they already use |
| Viability | The saving exceeds the cost of running the system | Back-of-envelope cost per prediction versus cost per late order |

### Slicing the work

A good slice is **vertical** (touches every layer needed to deliver value: data, logic, interface, user), **thin** (one workflow, one user group, one site) and **real** (real data, real users, real decisions).

| Slicing technique | Use when |
| --- | --- |
| Walking skeleton | You need end-to-end plumbing before any feature depth |
| Concierge or human-in-the-loop | Automation is uncertain; a human does the hard step while the system does the rest |
| Read-only first | Writing back to systems of record needs approvals you do not have yet |
| One site, one team, one product line | Variation across the business is large; prove it where the sponsor is strongest |
| Shadow mode | The system makes recommendations alongside humans; compare before it acts |
| Batch before real time | A nightly job proves value before streaming infrastructure is justified |

Typical sequencing for an AI agent deployment: shadow mode on one team, then human-approved actions, then autonomous actions for the low-risk subset, then expansion.

### Estimation under uncertainty

FDEs constantly estimate value and effort with poor information. Use order-of-magnitude reasoning and show the arithmetic so the customer can correct your inputs.

```text
Value of faster claim triage
  1,200 claims/day x 15 min saved/claim = 300 hours/day
  300 hours/day x 250 working days       = 75,000 hours/year
  75,000 hours x $55 loaded cost         = about $4.1M/year upper bound
  Assume 40% of claims are eligible      = about $1.6M/year realistic
```

State ranges, not points, and label each input as measured, estimated or assumed.

### The scoping document

Keep it to two pages. Sections:

1. **Problem**: who has it, how often, what it costs.
2. **Goal and metric**: metric, baseline, target, review date.
3. **Non-goals**: what this phase deliberately excludes.
4. **Appetite**: how much time the team will spend before re-deciding (fixed time, variable scope).
5. **Approach**: the chosen option and why the others lost.
6. **Milestones**: dated, each with a demo to real users.
7. **Risks and open questions**: with owners and dates.
8. **Dependencies**: access, approvals, people.

### Prioritization and saying no

| Request type | Response |
| --- | --- |
| Inside the goal, cheap | Do it, mention it in the weekly update |
| Inside the goal, expensive | Put it on the roadmap with an estimate; ask what it displaces |
| Outside the goal, cheap | Park it in a visible backlog; revisit at the next milestone |
| Outside the goal, expensive | Decline for this phase in writing; offer to scope it as a separate phase |

The phrase that keeps sponsors on side: "Yes, and here is what moves to make room for it." It turns a refusal into a trade-off the customer owns.

## Patterns and anti-patterns

| Pattern | Why it works |
| --- | --- |
| Shadow the work before the workshop | Workshops describe the official process; shadowing reveals the real one |
| Quantify the bottleneck before proposing a fix | Prevents optimizing a step that is not on the critical path |
| Pick a first slice the sponsor will personally see | Builds political capital for harder slices |
| Write non-goals explicitly | Gives you something to point at when scope creeps |
| Fixed time, variable scope | Protects the date that matters; trims features instead |

| Anti-pattern | Consequence |
| --- | --- |
| Boiling the ocean: a platform before a use case | Months pass without a user; sponsor loses interest |
| Solution first: "let's add an agent" before the bottleneck is known | Technology looking for a problem |
| Horizontal slicing: all the data, then all the logic, then the UI | Nothing usable until the end; integration risk lands last |
| Hiding uncertainty in point estimates | Trust breaks at the first miss |
| Treating the loudest stakeholder's request as the priority | The real bottleneck goes unaddressed |

## Reading list

- [Shape Up](https://basecamp.com/shapeup): appetite, fixed time and variable scope, and shaping work before building it.
- [The Mom Test](https://www.momtestbook.com/): asking customers questions that produce evidence rather than compliments.
- [Performing a Project Premortem (HBR)](https://hbr.org/2007/09/performing-a-project-premortem): surfacing failure modes before they happen.
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents): start with the simplest pattern that works and add autonomy only when needed.
- [Patterns for building LLM-based systems and products](https://eugeneyan.com/writing/llm-patterns/): a catalog of options to consider at step 6 of the loop.
- [A practical guide to building agents (OpenAI)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf): criteria for when a workflow suits an agent.
- [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer): the structured approach to open-ended design questions, which carries over to decomposition.

## Free credentials

| Credential | Provider | Why it fits |
| --- | --- | --- |
| [Scope AI Solutions](https://academy.openai.com/public/courses/scope-ai-solutions-kjplw) | OpenAI Academy | Turning business problems into scoped AI work |
| [Agentforce Agent Planning](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-planning) | Salesforce Trailhead | Planning agent use cases, guardrails and success measures |
| [Discovering High-Value Opportunities for Agentic AI](https://learning.sap.com/courses/discovering-high-value-opportunities-for-agentic-ai) | SAP Learning | Opportunity sizing for agents in enterprise processes |
| [Building Effective Human-Agent Teams](https://academy.claude.com/courses/building-effective-human-agent-teams) | Anthropic Academy | Designing where humans stay in the loop |

More options in the [Free AI Certifications Tracker](../free-certifications/README.md).

## Hands-on lab

**Lab 2: Decompose an ambiguous customer request into a two-week plan.**

Pick one of these original prompts (or invent your own) and work alone for 90 minutes, then present to a peer for 20.

- A county public health department wants to "use AI to respond faster to disease outbreaks."
- A mid-size insurer wants to "cut the cost of handling small commercial claims."
- A hospital network wants to "get nurses out of paperwork."

Steps:

1. Write the one-sentence goal and metric. List three questions you would need answered before trusting it.
2. Build an issue tree at least three levels deep. Mark each leaf with impact (high, medium, low), data availability and an owner.
3. List five assumptions and rank them by likelihood of being wrong times impact. Design the cheapest test for the top two.
4. Choose a first slice using the slicing table. Write acceptance criteria a real user can verify.
5. Do a Fermi estimate of value, labeling each input as measured, estimated or assumed.
6. Write the two-page scoping document using the template above.
7. Have your peer play the sponsor and add two out-of-scope requests. Respond to each in writing using the prioritization table.

Deliverable: `lab-02/` with `issue-tree.md`, `assumptions.md`, `scoping-doc.md` and `responses.md`.

## Review questions

1. A COO asks you to "build an AI platform for operations." What is your first move?

    <details><summary>Answer</summary>

    Do not build a platform. Ask which operational outcome matters most, then shadow the people doing that work to find the bottleneck. Propose one narrow use case with a metric; a platform emerges from several working use cases, not the other way round.

    </details>

2. What makes a slice "vertical", and why does it matter?

    <details><summary>Answer</summary>

    It cuts through every layer needed to deliver value (data, logic, interface and a real user) for a narrow scope. It matters because it produces feedback and value early and surfaces integration risk at the start rather than the end.

    </details>

3. Your plan depends on planners acting on early warnings, on supplier data arriving in time and on an LLM classifying emails accurately. Which do you test first?

    <details><summary>Answer</summary>

    The one most likely to be wrong with the biggest impact. Usually that is the value or data assumption, not the model: if planners will not act or the data arrives too late, model accuracy is irrelevant. A one-week manual warning email and a one-month data join are cheap tests.

    </details>

4. Why ask "walk me through the last case you handled" instead of "what would help you"?

    <details><summary>Answer</summary>

    Past behavior is evidence about the real workflow, its exceptions and its tools. Questions about hypothetical futures produce polite enthusiasm and feature wish lists that do not predict usage.

    </details>

5. When is shadow mode the right first slice for an agent?

    <details><summary>Answer</summary>

    When the cost of a wrong action is high or unknown, when accuracy has not been measured on real data, or when users and approvers need evidence before granting autonomy. The agent recommends, humans decide, and you compare the two to build an evaluation set and trust.

    </details>

6. A stakeholder asks for a large feature outside the agreed goal two days before a milestone. How do you respond?

    <details><summary>Answer</summary>

    Decline it for the current phase in writing, explain that it falls outside the agreed goal and offer to scope it as a separate phase with an estimate. If the sponsor insists, make the trade-off explicit: name what moves out to make room.

    </details>

7. What is "appetite" in a scoping document?

    <details><summary>Answer</summary>

    The amount of time the team is willing to spend before re-deciding, set before estimating. Time is fixed and scope flexes to fit, which protects the date and forces prioritization.

    </details>

8. Why label estimate inputs as measured, estimated or assumed?

    <details><summary>Answer</summary>

    It shows the customer which numbers to correct, makes uncertainty visible and prevents a back-of-envelope figure from being quoted later as a commitment.

    </details>
