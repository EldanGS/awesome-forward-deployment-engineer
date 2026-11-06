# Domain 1: The FDE Operating Model

Weight: **10%** of the mock exam. Core question: *What outcome do I own, and what goes back into the product?*

The forward deployed engineer is defined less by a tech stack than by a way of working. You sit with one customer, you write production code against their real systems, and you are accountable for a business result. At the same time you are the product team's sensor in the field: the patterns you see at one customer should make the next deployment cheaper. This domain covers that dual mandate and how to tell when the FDE model is the right tool at all.

## Learning objectives

- [ ] Explain the FDE role and contrast it with product engineering, solutions engineering, professional services and management consulting.
- [ ] Describe the engagement lifecycle from discovery to handover and the exit criteria for each phase.
- [ ] Distinguish an output (a feature shipped) from an outcome (a metric moved and sustained) and write outcome-based success criteria.
- [ ] Explain the two-sided pairing of a business-facing deployment lead and an engineering-facing FDE (the "echo and delta" model).
- [ ] Run a field-to-product feedback loop: classify custom work, write product requests with evidence and recognize when a hack should become a feature.
- [ ] Decide when a customer problem warrants an FDE, a solutions engineer, a partner or a self-serve path.
- [ ] Track engagement health with a small set of leading and lagging indicators.

## Core concepts

### What an FDE actually does

An FDE takes a vendor platform (a data platform, an agent platform, a model API) and makes it produce value inside one customer's workflow. In practice the week mixes four kinds of work:

| Work type | Typical share | Examples |
| --- | :-: | --- |
| Build | 40-60% | Data pipelines, agent tools, internal apps, integrations, evals |
| Discover | 10-20% | Shadowing operators, reading SOPs, mapping systems, finding the real metric |
| Operate | 10-20% | Deployments, on-call for the deployment, debugging in the customer's environment |
| Translate | 10-20% | Exec updates, product requests, training users, writing docs |

The mix shifts through the engagement: discovery-heavy at the start, build-heavy in the middle, operate and translate heavy at the end.

### The engagement lifecycle

| Phase | Goal | Exit criteria | Typical length |
| --- | --- | --- | --- |
| 0. Qualify | Decide whether to engage | A named sponsor, a named workflow, data access path agreed, success metric drafted | 1-2 weeks |
| 1. Discover | Understand the work and the data | Workflow map, system inventory, baseline metric measured, first use case chosen | 1-2 weeks |
| 2. Wedge | Prove value on one narrow slice | Real users doing real work with the tool at least once per week | 2-4 weeks |
| 3. Harden | Make the wedge production grade | Security review passed, monitoring and runbook in place, on-call path agreed | 2-6 weeks |
| 4. Expand | Add adjacent workflows and users | Second and third use cases live; usage is not driven by the FDE | Months |
| 5. Hand over | Customer or support team owns operation | Runbook exercised by someone else, custom code either productized or documented | 2-4 weeks |

Two rules govern the lifecycle. First, **time to first value** beats completeness: a narrow tool used daily is worth more than a broad one demoed monthly. Second, **every phase ends with an artifact** someone else can read (memo, map, runbook, readout), because FDEs rotate and engagements outlive them.

### Outputs versus outcomes

An output is something you did. An outcome is a change in the customer's world that they care about and would pay for again.

| Output (weak) | Outcome (strong) |
| --- | --- |
| Deployed a claims triage agent | Median claim triage time fell from 2 days to 3 hours for 80% of claims, sustained for 4 weeks |
| Built a supplier risk dashboard | Procurement replaced the weekly spreadsheet; 12 of 14 category managers use it weekly |
| Integrated 9 data sources | Planners stopped reconciling inventory by hand; reconciliation tickets dropped 70% |

Write success criteria in the form **metric, baseline, target, population, duration, owner**. If you cannot measure the baseline in week one, measuring it is your first deliverable.

### The two-sided pairing: echo and delta

Palantir popularized a pairing that many AI companies now copy in some form. One person faces the business: understands the operation, owns the relationship and translates goals into problems (Palantir has called this profile "Echo", often titled deployment strategist). The other faces the technology: builds the pipelines, apps and integrations (called "Delta", the forward deployed software engineer). Product engineers ("Dev") build the core platform.

| Role | Owns | Failure mode when missing |
| --- | --- | --- |
| Business-facing lead | Sponsor relationship, problem selection, adoption, renewals | Engineers build the wrong thing very efficiently |
| Forward deployed engineer | Working software in production, data correctness, technical trust | Great slides, no running system |
| Product engineering | Reusable platform, roadmap, quality bar | Every deployment becomes a one-off fork |

Many companies merge the first two roles into one person. If you are both, schedule the business work explicitly or the build work will crowd it out.

### The product feedback loop

The FDE's second customer is their own product team. Every piece of custom work should be classified:

| Class | Definition | Action |
| --- | --- | --- |
| Configuration | Achievable with existing product settings | Document it; if it was hard to find, file a usability issue |
| Extension | Built on public extension points (APIs, SDKs, plugins, tools) | Keep it in a shared repo; tag it for reuse |
| Workaround | Built around a product limitation | File a product gap with evidence and the workaround's cost |
| Fork | Changes to core product code for one customer | Avoid; needs explicit approval and an expiry date |

A useful heuristic is the **rule of three**: the first time you build something, build it for the customer; the second time, copy it and note the similarity; the third time, propose it as a product feature with the three deployments as evidence. A good product request names the customer, the workflow, the frequency, the current workaround, the cost of the workaround and the smallest product change that removes it.

### When to use an FDE

FDEs are expensive. Use them where their cost buys something nothing else can.

| Signal | Points to FDE | Points elsewhere |
| --- | --- | --- |
| Problem is ambiguous and the customer cannot specify it | Yes | Solutions engineer if the problem is well specified |
| Value depends on integrating proprietary, messy data | Yes | Self-serve if data is already clean and in a supported source |
| Deployment must run in the customer's VPC, on premises or air-gapped | Yes | Managed SaaS onboarding if the customer accepts multi-tenant cloud |
| Contract value or strategic value justifies months of senior engineering | Yes | Partner or systems integrator for long tail accounts |
| The work would teach the product something new | Yes | Professional services if it is repeatable delivery of known patterns |
| Customer wants staff augmentation with no outcome owner | No | Consulting or staffing firm |

### Engagement health metrics

| Metric | Type | Healthy signal |
| --- | --- | --- |
| Time to first value | Leading | Real user task completed in under 30 days |
| Weekly active users in the target population | Leading | Rising, and not dependent on the FDE prompting them |
| Workflow coverage | Leading | Share of the target workflow's steps the system handles |
| Business metric versus baseline | Lagging | Moving toward target, measured the same way as the baseline |
| Custom code ratio | Structural | Falling over time as product absorbs patterns |
| FDE hours per week | Structural | Falling after hardening; rising hours late in an engagement is a warning |

## Patterns and anti-patterns

| Pattern | Why it works |
| --- | --- |
| Sit with the operators before writing code | The workflow on paper is rarely the workflow in practice |
| Ship a thin vertical slice to one real user in the first two weeks | Converts skepticism into feedback and earns access to more data |
| Keep a field log of every workaround and its cost | Turns anecdotes into product evidence |
| Define the exit before you enter | Prevents engagements that never end and never scale |
| Treat the customer's engineers as future owners | Pair with them, review their code, hand them the runbook |

| Anti-pattern | Consequence |
| --- | --- |
| Hero mode: the FDE is the only one who can run it | The deployment dies when you rotate off |
| Demo-ware: polished screens on synthetic data | Trust collapses the first time real data appears |
| Saying yes to every request | Scope sprawls, nothing reaches production, the product forks |
| Measuring activity (tickets, commits) instead of outcomes | Leadership cannot justify renewal |
| Silent forks of the product | Upgrades break the customer and the product team never learns |
| Building before a sponsor commits to a metric | Success cannot be declared, so it never is |

## Reading list

- [Dev versus Delta: Demystifying Engineering Roles at Palantir](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87): the original description of the product engineer and forward deployed engineer split.
- [What are Forward Deployed Engineers, and why are they so in demand?](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers): industry survey of how AI companies structure the role.
- [Forward Deployed Engineers (SVPG)](https://www.svpg.com/forward-deployed-engineers/): a product-management view of when the model helps and when it hurts.
- [Trading Margin for Moat (a16z)](https://a16z.com/services-led-growth/): the economics of services-led growth in AI startups.
- [Do Things that Don't Scale](https://paulgraham.com/ds.html): the founder-level argument for hands-on, unscalable early work.
- [Palantir AIP overview](https://www.palantir.com/docs/foundry/aip/overview/): an example of the kind of platform FDEs deploy.
- [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) and [openai/openai-cookbook](https://github.com/openai/openai-cookbook): the reusable patterns applied AI FDEs adapt per customer.

## Free credentials

| Credential | Provider | Why it fits |
| --- | --- | --- |
| [Palantir learning paths and certifications](https://learn.palantir.com/) | Palantir | Free Foundry and AIP training used by Palantir's own deployment teams |
| [Scope AI Solutions](https://academy.openai.com/public/courses/scope-ai-solutions-kjplw) | OpenAI Academy | Framing customer AI problems before building |
| [Applied AI Foundations](https://academy.openai.com/public/courses/applied-ai-foundations-szsmv) | OpenAI Academy | Shared vocabulary with applied AI teams |
| [AI Fluency for Builders](https://academy.claude.com/courses/ai-fluency-for-builders) | Anthropic Academy | How builders should collaborate with AI systems |
| [Create business value from AI](https://learn.microsoft.com/en-us/training/modules/create-business-value/) | Microsoft Learn | Business framing for AI deployments |

More options in the [Free AI Certifications Tracker](../free-certifications/README.md).

## Hands-on lab

**Lab 1: Engagement charter and field log for a simulated customer.**

Scenario: a regional logistics company (invent the details) has bought an AI agent platform. The COO says dispatchers "spend too long on exceptions." You have two weeks to show value.

1. Write a one-page **engagement charter**: sponsor, target workflow, user population, success metric in the form metric, baseline, target, population, duration, owner; out of scope; exit criteria for the wedge phase.
2. Draw the **lifecycle plan** for the engagement as a table with phases, dates, exit criteria and the artifact each phase produces.
3. Create a **field log** as a CSV or Markdown table with columns: date, request, class (configuration, extension, workaround, fork), hours spent, reuse potential, product request link.
4. Invent eight plausible customer requests (for example "export to their legacy TMS", "Spanish language support", "custom approval step") and classify each one. For every workaround, draft a product request using the template in Core concepts.
5. Write a half-page note to your manager recommending whether this account needs an FDE at all, using the decision table above.

Deliverable: `lab-01/` folder with `charter.md`, `lifecycle.md`, `field-log.md` and `staffing-note.md`.

## Review questions

1. A sponsor says the engagement succeeded because "the agent is live." Why is that insufficient, and what would you ask for instead?

    <details><summary>Answer</summary>

    "Live" is an output. Ask for an outcome: which metric moved, from what baseline to what value, for which user population, over what period, measured by whom. If no baseline exists, propose measuring the current state now so renewal can be justified later.

    </details>

2. You have built the same CSV-to-ontology mapping tool for three customers. What should you do next?

    <details><summary>Answer</summary>

    Apply the rule of three: write a product request citing all three deployments, the hours each took, the workaround's ongoing cost and the smallest product change (for example a generic mapping UI) that would remove it. Move the shared code into a common extensions repository in the meantime.

    </details>

3. A customer has clean data in a supported SaaS source, a well-specified use case and a small contract. Do they need an FDE?

    <details><summary>Answer</summary>

    Probably not. Clean data, a clear specification and low contract value point to self-serve onboarding with solutions engineering support. FDE time should go where ambiguity, messy data or restricted infrastructure make other paths fail.

    </details>

4. What is the risk of an FDE quietly patching core product code for one customer?

    <details><summary>Answer</summary>

    The customer becomes a fork: upgrades break them, other customers do not benefit, and the product team never learns about the gap. Forks need explicit approval, an owner and an expiry date, and the underlying need should become a product request.

    </details>

5. Name two leading and one lagging indicator of engagement health.

    <details><summary>Answer</summary>

    Leading: time to first value, weekly active users in the target population, workflow coverage. Lagging: the business metric compared with its baseline (for example cycle time or cost per case).

    </details>

6. In a merged role where you are both the business-facing lead and the engineer, what is the most common failure and how do you prevent it?

    <details><summary>Answer</summary>

    Build work crowds out business work, so sponsor alignment, problem selection and adoption drift. Prevent it by scheduling fixed blocks for stakeholder meetings, weekly readouts and user shadowing, and by reviewing the success metric every week.

    </details>

7. Why should every lifecycle phase end with a written artifact?

    <details><summary>Answer</summary>

    FDEs rotate and engagements outlive individuals. Written artifacts (discovery memo, decomposition, runbook, readout) let the customer, the next FDE and the product team continue without relying on one person's memory.

    </details>
