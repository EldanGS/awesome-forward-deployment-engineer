# Domain 8: Stakeholders, Writing and Driving Adoption

Weight: **10%** of the mock exam. Core question: *Who needs to believe this works, and how do I prove it to them?*

Software that nobody uses produces no outcome. Most stalled FDE engagements do not fail technically; they fail because the sponsor lost interest, the users went back to the spreadsheet, a blocker nobody mapped said no, or nobody could show what changed. This domain covers mapping stakeholders, writing so that busy people act, training users, and measuring impact honestly enough that the customer's finance team will believe it.

## Learning objectives

- [ ] Build a stakeholder map with influence, interest, position and what each person needs to see.
- [ ] Set a communication cadence and write weekly executive updates that lead with the answer.
- [ ] Write a narrative decision memo in the six-page style and run a meeting around it.
- [ ] Design a training and enablement plan built on champions, not on the FDE.
- [ ] Instrument and report an adoption funnel and retention, not just logins.
- [ ] Measure business impact against a baseline with a credible comparison group, and state the limits of the claim.
- [ ] Deliver bad news early, handle scope disputes and run the final readout.

## Core concepts

### Stakeholder mapping

| Stakeholder | Typical role | What they need | Risk if ignored |
| --- | --- | --- | --- |
| Executive sponsor | VP or C-level who funds the work | Evidence the metric moves; no surprises | Budget withdrawn at renewal |
| Champion | Manager or senior operator who wants it to work | Early access, credit, influence on the roadmap | No one advocates internally |
| End users | People whose daily work changes | Less toil, trust in outputs, a voice | Quiet non-adoption |
| IT and platform | Run the infrastructure | Supportable, standard, documented | Deployment blocked or deprioritized |
| Security and privacy | Approve risk | Clear data flows and controls (Domain 7) | Go-live delayed indefinitely |
| Legal, compliance, works councils or unions | Approve policy and labor impact | Early consultation, clear scope | Late veto |
| Finance | Validates value | Defensible numbers | Impact claims dismissed |

Place each person on an influence and interest grid, and record their current position (supporter, neutral, skeptic, blocker) and what would move them. Revisit the map monthly; people change roles and minds.

### Communication cadence

| Cadence | Audience | Format | Purpose |
| --- | --- | --- | --- |
| Daily or several times a week | Champion and core users | Short standup or chat thread | Unblock, gather feedback |
| Weekly | Sponsor and steering group | Written update, 5 minutes to read | Status, metric, risks, asks |
| Monthly | Steering committee | Narrative memo plus discussion | Decisions on scope, expansion, resources |
| Quarterly | Executive sponsor and their leadership | Business review with impact numbers | Renewal, expansion, strategic alignment |

### The weekly executive update

Lead with the answer. A busy executive should get the point from the first three lines.

```text
Subject: Claims triage pilot, week 4: on track, one decision needed by Friday

Status: On track. Median triage time for pilot team is 5.1 hours (baseline 46 hours, target 4).
This week: Northeast team onboarded (14 adjusters, 11 active daily). Accuracy on weekly sample 94%.
Risk: Policy system API rate limit caps us at 800 claims/day; full rollout needs 2,000.
Ask: Approve the IT change request CR-1182 to raise the limit, or we slip regional rollout by 3 weeks.
Next week: Evaluate escalation reasons; draft expansion plan for Southeast.
```

Rules: one status word (on track, at risk, off track), the metric against baseline and target, no more than three items per section, one explicit ask with a deadline and the consequence of not deciding.

### Narrative memos

For decisions that matter (expanding to new sites, moving to autonomous actions, renewing), write a narrative memo instead of a slide deck. Amazon popularized the six-page format read silently at the start of the meeting; the principle generalizes: full sentences force complete reasoning, and silent reading puts everyone on the same page before discussion.

| Section | Content |
| --- | --- |
| Context | Why this matters now, in the customer's terms |
| What we did | The work so far, briefly |
| Results | Metrics with baseline, comparison and confidence, including what did not work |
| Options | Two or three real options with costs, benefits and risks |
| Recommendation | Which option and why |
| Risks and mitigations | What could go wrong next |
| Asks | Decisions, resources, approvals needed, with dates |
| Appendix | Data, methods, FAQs |

Writing principles that apply to every FDE document: short sentences, concrete numbers with units and baselines, active voice, no unexplained acronyms, and one idea per paragraph.

### Training and enablement

| Element | Purpose |
| --- | --- |
| Champions program | One trained power user per team who answers questions and collects feedback |
| Train the trainer | Champions run sessions; the FDE coaches them |
| Task-based training | Teach "how to clear today's exception queue," not "tour of the menus" |
| Office hours | A predictable time for questions in the first weeks |
| Documentation in four kinds | Tutorials (learning), how-to guides (tasks), reference (facts), explanation (why) |
| In-product help | Tooltips and links at the point of use |
| Feedback channel | One place to report problems, with visible responses |

The handover test: can a new user become productive without the FDE in the room?

### Measuring adoption

| Stage | Definition (example) |
| --- | --- |
| Access | Has an account |
| Activated | Completed one real task |
| Weekly active | Completed tasks in at least one day this week |
| Habitual | Active three or more days per week for four consecutive weeks |
| Workflow coverage | Share of all eligible cases handled through the system |

Report the funnel by team and by cohort (users who started in the same week). A rising login count with flat workflow coverage means people look but do not rely on it. Product analytics tools can instrument this, or a simple events table in your own database queried weekly.

### Measuring impact credibly

| Method | When to use | Caveat |
| --- | --- | --- |
| Before and after | Quick early signal | Confounded by seasonality, staffing and other changes |
| Comparison group | Some teams use the system, similar teams do not yet | Teams must be comparable; check pre-period trends |
| Staggered rollout (difference in differences) | Rollout naturally happens team by team | Compare changes, not levels; needs a stable metric definition |
| Randomized assignment | Cases or users can be randomly assigned | Most credible; needs agreement and enough volume |
| Time and motion study | Manual work with no system logs | Small samples; observer effects |

Agree the metric definition and the method with the sponsor and finance before results come in. Report ranges, and say what the numbers do not show. Overclaiming once costs more credibility than a modest, defensible result.

### Hard conversations

| Situation | Approach |
| --- | --- |
| You will miss a date | Tell the sponsor as soon as you know, with the cause, the new date and options to recover |
| Results are weaker than hoped | Show the data, what you learned and the next experiment; do not bury it in an appendix |
| A stakeholder wants something out of scope | Acknowledge the need, show the trade-off, offer to scope it separately (Domain 2) |
| Users resist | Find out what the tool costs them (time, status, control); fix that before pushing harder |
| The customer's team blames your platform | Separate facts from interpretation; review logs together; own your part quickly |

### The final readout

Every phase ends with a readout to the sponsor: the problem, the baseline, what was built, the measured impact with method, adoption, what the customer now owns, open risks, and the recommended next phase. Turn it into a written document the sponsor can forward to their own leadership without you.

## Patterns and anti-patterns

| Pattern | Why it works |
| --- | --- |
| Map blockers in week one, not week eight | Security, legal and labor concerns addressed while cheap |
| Weekly written update, same format every week | Builds a reliable record and trust |
| Champions own training | Adoption survives the FDE's departure |
| Agree impact method with finance up front | Results are accepted rather than relitigated |
| Bad news early with options | Sponsors can act while it still helps |

| Anti-pattern | Consequence |
| --- | --- |
| Status reports full of activity, no metric | Sponsor cannot tell whether to keep funding |
| Slide decks with fragments instead of reasoning | Decisions made on impressions |
| Training as a one-off demo | Users forget and revert |
| Counting logins as adoption | False confidence; surprise at renewal |
| Claiming all improvement as caused by the system | Finance discounts every future number |

## Reading list

- [Amazon 2017 shareholder letter](https://www.aboutamazon.com/news/company-news/2017-letter-to-shareholders): includes the reasoning behind narrative memos and high standards in writing.
- [Google Technical Writing courses](https://developers.google.com/tech-writing), starting with [Technical Writing One](https://developers.google.com/tech-writing/one).
- [Diataxis](https://diataxis.fr/): the four kinds of documentation.
- [Write the Docs guide](https://www.writethedocs.org/guide/): documentation practice for teams.
- [Atlassian Team Playbook](https://www.atlassian.com/team-playbook): facilitation plays for kickoffs, stakeholder alignment and retrospectives.
- [The Mom Test](https://www.momtestbook.com/): learning from users without leading them.
- [PostHog/posthog](https://github.com/PostHog/posthog) and [growthbook/growthbook](https://github.com/growthbook/growthbook): open-source product analytics and experimentation for adoption and impact measurement.
- [squidfunk/mkdocs-material](https://github.com/squidfunk/mkdocs-material) and [meta/docusaurus](https://github.com/meta/docusaurus): documentation sites customers can host themselves.

## Free credentials

| Credential | Provider | Why it fits |
| --- | --- | --- |
| [AI Leadership](https://academy.openai.com/public/courses/ai-leadership-kaf7k) | OpenAI Academy | How executives think about AI adoption |
| [Change Management for AI Implementation](https://trailhead.salesforce.com/content/learn/modules/change-management-for-ai-implementation) | Salesforce Trailhead | Driving adoption and managing resistance |
| [Create business value from AI](https://learn.microsoft.com/en-us/training/modules/create-business-value/) | Microsoft Learn | Linking AI work to measurable value |
| [AI Fluency: Framework and Foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations) | Anthropic Academy | Teaching users to work effectively with AI |
| [Technical Writing One](https://developers.google.com/tech-writing/one) | Google for Developers | Clear writing for technical audiences (free course, no certificate) |

More options in the [Free AI Certifications Tracker](../free-certifications/README.md).

## Hands-on lab

**Lab 8: Drive and prove adoption for the Lab 4 tool.**

1. Write a stakeholder map for the fictional customer from Labs 3 to 5: at least eight people with role, influence, interest, position and what would move them.
2. Instrument the Lab 4 app with an events table (or PostHog): user, team, event, case ID, timestamp. Generate four weeks of synthetic usage for four teams with staggered start dates and realistic drop-off.
3. Build an adoption report: funnel by team, weekly active users, cohort retention and workflow coverage.
4. Generate a synthetic baseline metric (for example time to resolve an exception) for eight weeks before and four weeks after each team's start. Estimate impact with a difference-in-differences comparison and state the range and caveats.
5. Write four weekly executive updates using the template, including one week with bad news and a decision request.
6. Write a four-to-six page narrative memo recommending whether to expand to two more plants, using your results.
7. Write a training plan with a champions program and one task-based tutorial and one how-to guide for the tool.

Deliverable: `lab-08/` with `stakeholders.md`, the analysis notebook or SQL, `updates/` with four updates, `expansion-memo.md` and `training-plan.md`.

## Review questions

1. Logins to the tool doubled this month, but workflow coverage stayed at 20%. What do you conclude?

    <details><summary>Answer</summary>

    People are looking but not relying on it for their work. Investigate which steps still happen elsewhere (shadow users, check exports and drop-off points) and fix the gaps before claiming adoption.

    </details>

2. What belongs in the first three lines of a weekly executive update?

    <details><summary>Answer</summary>

    The status in one word, the headline metric against baseline and target, and the most important ask or risk. The reader should know what to do without reading further.

    </details>

3. Why prefer a narrative memo over slides for an expansion decision?

    <details><summary>Answer</summary>

    Full prose forces complete reasoning, exposes weak logic, and can carry data, options and risks in context. Reading it silently at the start of the meeting aligns everyone before discussion.

    </details>

4. The pilot team's cycle time fell 30% after launch, but a reorganization happened the same month. How do you make the impact claim credible?

    <details><summary>Answer</summary>

    Use a comparison group: compare the change in the pilot team with the change in similar teams not yet using the system over the same period (difference in differences), check that pre-period trends were similar, and report a range with the caveat about the reorganization.

    </details>

5. You learn on Tuesday that a dependency will push go-live by three weeks. When and how do you tell the sponsor?

    <details><summary>Answer</summary>

    Immediately, not at the next scheduled update. State the cause, the new date and two or three options to recover time or reduce impact, with a recommendation.

    </details>

6. What is the purpose of a champions program?

    <details><summary>Answer</summary>

    To make adoption self-sustaining: trained power users in each team answer questions, run training and channel feedback, so usage does not depend on the FDE being present.

    </details>

7. Name the four kinds of documentation in the Diataxis framework.

    <details><summary>Answer</summary>

    Tutorials (learning-oriented), how-to guides (task-oriented), reference (information-oriented) and explanation (understanding-oriented).

    </details>
