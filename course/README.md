# Forward Deployed Engineer Certification Prep Course

A free, open, self-paced course that prepares you for the **Forward Deployed Engineer (FDE)** role: the engineer who embeds with a customer, ships production software and AI agents on the customer's infrastructure, integrates their messy data, prototypes in days and owns the outcome, not just the code. Companies such as Palantir, OpenAI, Anthropic, Scale AI, Sierra and Ramp hire for this role under names like Forward Deployed Engineer, Forward Deployed Software Engineer, Deployment Strategist, Applied AI Engineer and Agent Engineer. The course combines:

- **9 domains** with learning objectives, core concepts, decision frameworks and curated reading from GitHub and official docs.
- **Hands-on labs** you can run on a laptop with open-source tools and free tiers.
- **Free credentials** mapped to each domain from the [Free AI Certifications Tracker](../free-certifications/README.md).
- **Review questions** per domain, a **60-question mock exam** and a **capstone** simulated customer deployment.

> [!IMPORTANT]
> This is a study course, not an interview dump. All questions and scenarios are original. Never memorize leaked interview questions or real exam content, and never let a bot or agent take a course, quiz, credential exam or interview for you. Credentials earned by an agent on your behalf are misrepresentation, and every provider listed here forbids it.

## Contents

- [Who this is for](#who-this-is-for)
- [What makes the FDE role different](#what-makes-the-fde-role-different)
- [Exam blueprint](#exam-blueprint)
- [Study plans](#study-plans)
- [Domains](#domains)
- [How to use this course](#how-to-use-this-course)
- [Earn the completion badge](#earn-the-completion-badge)

## Who this is for

| You are | Start at |
| --- | --- |
| Backend or full-stack engineer who wants to work closer to customers | Domain 1, then follow the 12-week plan. |
| Solutions engineer or sales engineer who wants to own production code | Domains 4, 5 and 6 first, then the rest. |
| Data engineer or analytics engineer | Skim Domain 3, start properly at Domain 4. |
| Consultant or deployment strategist with some coding | Domains 2, 4 and 9 first, then the rest. |
| Already shipping agents for customers | Take the [mock exam](mock-exam.md) first and study your weakest domains. |

Prerequisites: comfort writing production code in Python or TypeScript, SQL, Git, the command line, HTTP APIs and basic cloud concepts (networks, identity, managed services). You do not need prior Kubernetes or data-platform experience; the labs build it.

## What makes the FDE role different

| Dimension | Product engineer | Solutions engineer | Consultant | Forward deployed engineer |
| --- | --- | --- | --- | --- |
| Primary customer | Many users through one product | Prospects during a sale | One client, per engagement | One customer at a time, in depth |
| Ships to production | Yes, in the vendor's environment | Rarely; demos and proofs of concept | Sometimes; often hands off | Yes, often in the customer's environment |
| Measured by | Product metrics | Revenue closed | Billable delivery | Customer outcome reached and kept |
| Writes code that goes back into the product | Always | Rarely | Never | Regularly, through the feedback loop |
| Time horizon | Quarters | Weeks | Contract term | Weeks to first value, months to adoption |

The FDE sits on the line between a bespoke project and a product. The job is to deliver a real result for one customer while turning what you learn into reusable product, so the next deployment is faster.

## Exam blueprint

The mock exam and the review questions follow this weighting. It mirrors what FDE hiring loops and on-the-job performance reviews emphasize in late 2026: scoping ambiguous problems, wrangling data, shipping working software fast, running AI agents safely inside customer environments and driving adoption.

| # | Domain | Weight | Mock exam items | Core question an FDE must answer |
| :-: | --- | :-: | :-: | --- |
| 1 | [The FDE Operating Model](01-fde-operating-model.md) | 10% | 6 | What outcome do I own, and what goes back into the product? |
| 2 | [Problem Decomposition and Scoping](02-problem-decomposition.md) | 13% | 8 | What is the smallest thing that proves value this week? |
| 3 | [Data Integration and Pipelines](03-data-integration.md) | 15% | 9 | How do I turn the customer's real data into a trustworthy model of their world? |
| 4 | [Rapid Full-Stack Prototyping](04-rapid-prototyping.md) | 10% | 6 | How do I put working software in front of users in days? |
| 5 | [Production AI Agents on Customer Infrastructure](05-production-ai-agents.md) | 15% | 9 | How does an agent run, safely and measurably, inside their network? |
| 6 | [Reliability, Observability and Field Debugging](06-reliability-and-field-debugging.md) | 10% | 6 | How do I know it is working, and fix it when I cannot see the box? |
| 7 | [Security and Compliance in Customer Environments](07-security-and-compliance.md) | 10% | 6 | What will the customer's security team ask, and what are my answers? |
| 8 | [Stakeholders, Writing and Driving Adoption](08-stakeholders-and-adoption.md) | 10% | 6 | Who needs to believe this works, and how do I prove it to them? |
| 9 | [FDE Interview Preparation](09-interview-preparation.md) | 7% | 4 | Can I show all of the above under interview conditions? |

Passing standard for the mock exam: **70%** overall and at least **60%** in every domain.

## Study plans

| Plan | Hours per week | Schedule |
| --- | :-: | --- |
| Sprint | 15-20 | 5 weeks: two domains per week, mock exam and a compressed capstone in week 5. |
| Standard | 8-10 | 12 weeks: see [study-plan.md](study-plan.md). |
| Part-time | 4-5 | 20 weeks: one domain every two weeks, capstone over the last two. |

## Domains

Each domain file has the same structure:

1. **Learning objectives** you can check off.
2. **Core concepts** with tables, decision frameworks and short code or config snippets.
3. **Patterns and anti-patterns** seen in real deployments.
4. **Reading list** from GitHub and official documentation.
5. **Free credentials** to earn for this domain.
6. **Hands-on lab** with a concrete deliverable.
7. **Review questions** with hidden answers.

After the domains:

- [Mock exam](mock-exam.md): 60 scenario questions, 120 minutes.
- [Capstone](capstone.md): a simulated six-week customer deployment with a grading rubric.
- [Vendor certifications](../certifications.md): which paid credential to take next and how this course maps to it.

## How to use this course

1. Fork the repository so you can tick checkboxes and keep notes.
2. Take the [mock exam](mock-exam.md) cold to find your baseline. Do not look at the answers yet.
3. Work through the domains in order. Do every lab: the FDE role is judged on what you shipped, not what you read.
4. Earn the free credentials listed in each domain as you go.
5. Retake the mock exam. Aim for 80% before you start interviewing.
6. Complete the [capstone](capstone.md) and ask a peer to play the customer and grade it with the rubric.

## Earn the completion badge

When you pass the mock exam and complete the capstone, add this badge to your profile README and link it to your capstone repository:

```markdown
[![Forward Deployed Engineer Prep](https://img.shields.io/badge/Forward%20Deployed%20Engineer-Prep%20Complete-5f3dc4)](https://github.com/EldanGS/awesome-forward-deployment-engineer/tree/main/course)
```

The badge is a self-declared record of study, not an employer or vendor certification. Pair it with a credential from [certifications.md](../certifications.md) and a public capstone repository for a signal hiring managers can verify.
