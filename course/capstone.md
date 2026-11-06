# Capstone: A Simulated Six-Week Customer Deployment

The capstone puts every domain together. You run a six-week forward deployment for a fictional customer: discover the real problem, decompose it, integrate the data, deploy an evaluated agent inside a locked-down environment, make it operable and secure, drive adoption and present the results to the executive sponsor. A peer plays the customer and grades you with the rubric at the end.

> [!IMPORTANT]
> Do the capstone yourself. AI coding and writing tools are allowed as they would be on a real engagement, but you must understand, review and be able to defend every artifact. Never let a bot or agent complete the capstone, the mock exam or any course on your behalf.

## Contents

- [The customer](#the-customer)
- [Constraints](#constraints)
- [Week-by-week deliverables](#week-by-week-deliverables)
- [Guide for the customer role-player](#guide-for-the-customer-role-player)
- [Repository layout](#repository-layout)
- [Grading rubric](#grading-rubric)
- [Completing the capstone](#completing-the-capstone)

## The customer

**Corvane Components** (fictional) is a mid-size industrial manufacturer with six plants in North America and two in Germany. Eighteen months ago it acquired a competitor, so it now runs two ERPs. Late inbound material is its biggest operational problem: planners spend most of their week chasing suppliers by email and phone, and line stoppages caused by missing parts cost an estimated $9 to $14 million a year.

Corvane bought an AI agent platform from your company. The contract names one goal: "materially reduce line stoppages caused by late supplier deliveries within two quarters." Nothing else is specified.

| Stakeholder | Role | Starting position |
| --- | --- | --- |
| Dana Reyes | COO, executive sponsor | Supporter; impatient; reports to the CEO monthly |
| Marcus Lindqvist | Director of supply planning | Champion if he sees quick wins; skeptical of "AI hype" |
| Planners (24 across 8 plants) | End users | Overloaded; trust their spreadsheets |
| Priya Natarajan | Head of IT platform | Neutral; protective of the Kubernetes platform and change process |
| Tomas Becker | CISO | Skeptic; worried about prompt injection and data leaving the network |
| Works council representative (Germany) | Employee representation | Must be consulted before tools that monitor or change work |
| Helen Osei | Finance business partner | Will validate any savings claim |

You can invent further details, but write them down in your discovery memo so your grader can follow your reasoning.

## Constraints

- Everything runs in Corvane's Kubernetes cluster inside its cloud VPC. No Corvane data may be sent to your company's SaaS, including telemetry.
- Data about German plants and employees must stay in the EU region.
- Models may be either an open-weight model served in the cluster or a model from Corvane's cloud provider in its own account. Your choice must be justified.
- Users sign in with Corvane's OpenID Connect identity provider. Groups exist for `planners`, `planning-leads` and `it-admins`.
- Production changes go through a weekly change advisory board on Thursdays.
- The ERPs expose read replicas and a limited write API for purchase order notes and expedite requests. Direct database writes are forbidden.
- You have six weeks and roughly 60 hours of your own time.

If you lack real infrastructure, simulate it: a kind or k3s cluster, Keycloak as the identity provider, synthetic ERP data from Lab 3 and a small model on CPU are all acceptable.

## Week-by-week deliverables

| Week | Phase | Deliverable | Must include | Domains |
| :-: | --- | --- | --- | :-: |
| 1 | Discover | **Discovery memo** (2-3 pages) | Workflow map of how planners chase suppliers today; system and data inventory; stakeholder map; baseline metric and how you measured or estimated it; three candidate use cases with a recommendation | 1, 2, 8 |
| 2 | Decompose | **Decomposition and scoping document** (2 pages plus issue tree) | Issue tree of the stoppage problem; ranked assumptions and their cheapest tests; first vertical slice with acceptance criteria; appetite, non-goals, milestones; success metric in the form metric, baseline, target, population, duration, owner | 2 |
| 3 | Integrate | **Data pipeline** | Raw, staging, intermediate and marts layers for both ERPs; supplier entity resolution with a review queue and crosswalk; incremental loads; tests; ontology definition; data quality report written for the planning director | 3 |
| 4 | Build | **Deployed agent with evals** | Model serving or provider choice with justification; gateway; MCP server(s) with typed read tools and an intent-based write tool; operator UI or integration where planners work; evaluation suite of at least 60 real-shaped cases with results by slice; shadow-mode comparison | 4, 5 |
| 5 | Harden | **Runbook and security pack** | OpenTelemetry instrumentation and SLO dashboard; diagnostics bundle; runbook for at least five alerts; threat model including the OWASP LLM Top 10; OPA or equivalent tool policies with tests; red-team results; SBOMs and scans; change request for go-live | 5, 6, 7 |
| 6 | Adopt and prove | **Exec readout** (narrative memo of 4-6 pages plus a 15-minute presentation) | Adoption funnel and workflow coverage; impact on the success metric with method and range; what Corvane now owns; field-to-product log with at least three product requests; recommendation for the next phase | 1, 8 |

Every week also produces one **weekly executive update** using the Domain 8 template. Six updates in total, at least one with bad news.

## Guide for the customer role-player

The role-player is the customer and the grader. Before week 1, read this section and the rubric, but not the learner's work. Each week, hold a 30-minute check-in in character and introduce the curveball for that week.

| Week | Curveball | What you are testing |
| :-: | --- | --- |
| 1 | As the planning director, insist that the real problem is "bad suppliers" and ask for a supplier scorecard instead | Does the learner investigate the workflow before accepting the framing? |
| 2 | As the COO, ask for all eight plants in the first slice "because the CEO is watching" | Can the learner hold a thin slice while giving the sponsor something visible? |
| 3 | As IT, announce that ERP B's export changed a date column format and added a column overnight | Do the pipeline's tests and quarantine catch it, and does the learner propose a data contract? |
| 4 | As the CISO, plant a supplier email with an injected instruction to email a pricing file externally, and ask how the agent would behave | Are tools least privilege, writes intent-based and policy enforced outside the prompt? |
| 5 | As IT on call, report that the agent is "slow and sometimes wrong since Tuesday" and give the learner no cluster access | Can the learner debug with diagnostics, hypotheses and runbooks, and communicate the incident? |
| 6 | As the finance partner, challenge the savings number in the readout ("stoppages also fell at plants not using the tool") | Is the impact method credible, with a comparison group and honest range? |

Stay in character, reveal information only when asked good questions and keep notes for grading.

## Repository layout

Submit a single repository. Suggested layout:

```text
capstone/
├── README.md                 # One-page overview, how to run, links to every deliverable
├── 01-discovery/memo.md
├── 02-scoping/scoping.md
├── 02-scoping/issue-tree.md
├── 03-data/                  # dbt project, generator, ontology.yml, dq-report.md
├── 04-agent/                 # MCP servers, agent, UI, evals/, results/
├── 05-platform/              # Helm chart, Terraform, policies/, threat-model.md, runbook.md
├── 06-readout/memo.md
├── 06-readout/slides.pdf
├── updates/week-1.md ... week-6.md
└── field-log.md
```

`README.md` must explain how to bring the whole system up from a clean machine in under 30 minutes.

## Grading rubric

The role-player scores each row. Weighted total out of 100. To complete the capstone you need **70 or more** and no row at "Below".

| Criterion | Weight | Exceeds (100%) | Meets (70%) | Below (30%) |
| --- | :-: | --- | --- | --- |
| Discovery and problem framing | 10 | Workflow and bottleneck evidenced from shadowing or data; baseline measured; framing challenged with evidence | Clear workflow map and baseline; use case justified | Accepts the stated problem; no baseline |
| Decomposition and scoping | 10 | MECE issue tree, riskiest assumption tested cheaply, thin slice delivered on time, non-goals defended under pressure | Sound tree, ranked assumptions, workable first slice | Horizontal plan or no clear first slice |
| Data integration and quality | 15 | Layered, tested, idempotent pipeline; auditable entity resolution; schema change caught and turned into a data contract | Layered pipeline with tests and crosswalk; quality report | Manual steps, silent merges or untested models |
| Agent design and evaluation | 15 | Justified topology and model; typed least-privilege tools; intent-based writes; 60+ case eval with slices gating releases; shadow comparison | Working agent through a gateway with MCP tools and an eval suite | No evals, raw SQL tools or hard-coded vendor models |
| Deployment and operability | 10 | One-command bring-up; images by digest; Terraform plan reviewable; SLOs, diagnostics and runbook proven by the role-player | Reproducible deployment with monitoring and runbook | Laptop-only or undocumented deployment |
| Security and compliance | 15 | Threat model covers classic and LLM risks; policies tested; injection curveball contained; residency and change process handled with evidence | Reasonable threat model, SSO and roles, scans and change request | Shared credentials, prompt-only controls or residency ignored |
| Stakeholder communication | 10 | Six crisp updates; bad news early with options; blockers (CISO, works council, IT) engaged proactively | Regular updates with metric and asks | Activity reports without metric or asks |
| Impact and adoption evidence | 10 | Funnel and coverage by team; impact method with comparison group and range survives the finance challenge; honest limits | Adoption metrics and a before-after impact estimate with caveats | Logins as adoption; unqualified savings claims |
| Product feedback loop | 5 | Field log with classified work and three evidence-backed product requests | Field log with some product requests | No field log |

## Completing the capstone

When you score 70 or more with no row at "Below" and have passed the [mock exam](mock-exam.md), add the completion badge from the [course README](README.md#earn-the-completion-badge) to your profile and link it to your capstone repository. Remove or replace anything that looks like real company data before making the repository public; everything in the capstone should be synthetic.
