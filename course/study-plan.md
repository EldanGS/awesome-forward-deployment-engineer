# 12-Week Study Plan

The standard plan for the [Forward Deployed Engineer Prep Course](README.md): 8 to 10 hours per week for 12 weeks. Each week has reading, a lab, a free credential and a checkpoint. Labs 3 to 8 build on each other into one fictional customer deployment, so keep the same repository throughout and treat it as your portfolio.

> [!IMPORTANT]
> Do the work yourself. Never let a bot or agent take a course, quiz, credential exam or the mock exam on your behalf. Using AI tools to help you learn and build is fine; having them earn credentials for you is not.

## Contents

- [Before you start](#before-you-start)
- [Week-by-week plan](#week-by-week-plan)
- [Weekly rhythm](#weekly-rhythm)
- [Adjusting the plan](#adjusting-the-plan)
- [Progress tracker](#progress-tracker)

## Before you start

1. Fork the repository and create a `portfolio/` repository of your own for lab work.
2. Set up a laptop environment: Python 3.12 or later with uv, Node.js LTS, Docker, kind or k3s, Terraform and a code editor.
3. Take the [mock exam](mock-exam.md) cold. Record your score per domain in the tracker below. Do not read the answers.
4. Find a study partner. Labs 2, 6, 8 and 9 need someone to play the customer.

## Week-by-week plan

| Week | Focus | Read | Lab | Free credential | Checkpoint |
| :-: | --- | --- | --- | --- | --- |
| 1 | [Domain 1: Operating model](01-fde-operating-model.md) | Palantir on Dev versus Delta, Pragmatic Engineer and SVPG on FDEs, a16z on services-led growth | Lab 1: engagement charter and field log | OpenAI Academy Scope AI Solutions | Domain 1 review questions at 80% or above |
| 2 | [Domain 2: Decomposition](02-problem-decomposition.md) | Shape Up chapters on shaping and appetite, The Mom Test summary, HBR premortem | Lab 2: decompose an ambiguous request | Salesforce Agentforce Agent Planning | Present your scoping doc to your partner in 10 minutes |
| 3 | [Domain 3: Data integration, part 1](03-data-integration.md) | dbt project structure guide, DuckDB CSV docs, Kimball techniques | Lab 3 steps 1-3: generator, sources, staging | Kaggle Learn Intro to SQL and Advanced SQL | `dbt build` passes on staging |
| 4 | Domain 3, part 2 | dbt data tests and semantic layer, Palantir Ontology overview, awesome-falsehood | Lab 3 steps 4-8: entity resolution, marts, ontology, quality report | Kaggle Data Cleaning or Advanced SQL | Domain 3 review questions at 80% or above |
| 5 | [Domain 4: Rapid prototyping](04-rapid-prototyping.md) | FastAPI tutorial, full-stack FastAPI template, Twelve-Factor App | Lab 4: ship the triage tool in three days | Anthropic Academy Claude Code in Action | Tool runs with `docker compose up` behind SSO |
| 6 | [Domain 5: Agents, part 1](05-production-ai-agents.md) | Anthropic on building agents and writing tools, OpenAI agents guide, MCP introduction | Lab 5 steps 1-5: cluster, model server, gateway, MCP server, agent | Anthropic Academy Introduction to MCP | Agent answers five supplier questions correctly through the gateway |
| 7 | Domain 5, part 2 | vLLM and LiteLLM docs, Kubernetes network policies, Terraform state, Zarf docs | Lab 5 steps 6-9: egress policy, evals, Helm, Terraform, offline bundle | Microsoft Applied Skills: Deploy cloud-native apps using Azure Container Apps | Eval suite of 40 cases with results by slice |
| 8 | [Domain 6: Reliability](06-reliability-and-field-debugging.md) | SRE book chapters on SLOs, incidents and postmortems; OpenTelemetry Collector docs | Lab 6: instrument, break and fix without access | AWS MLOps Demonstrated microcredential | Runbook followed successfully by your partner |
| 9 | [Domain 7: Security and compliance](07-security-and-compliance.md) | OWASP Top 10 for LLM Applications, OWASP Authorization cheat sheet, NIST AI RMF overview | Lab 7: simulated security review | Microsoft Applied Skills: Secure AI solutions in the cloud | Red-team findings fixed and retested |
| 10 | [Domain 8: Stakeholders and adoption](08-stakeholders-and-adoption.md) | Amazon 2017 letter, Google Technical Writing One, Diataxis | Lab 8: drive and prove adoption | Salesforce Change Management for AI Implementation | Expansion memo reviewed by your partner |
| 11 | [Domain 9: Interviews](09-interview-preparation.md) and mock exam | Tech Interview Handbook behavioral guide, system design primer | Lab 9: full mock loop; retake the [mock exam](mock-exam.md) | Anthropic Academy Building with the Claude API | Mock exam 70% overall and 60% per domain |
| 12 | [Capstone](capstone.md) readout and polish | Your own notes and weakest-domain reading | Finish capstone weeks 5-6 deliverables, present the exec readout | Any remaining credential from your weakest domain | Capstone scores "meets" or above on every rubric row |

The capstone simulates six weeks of customer work. Labs 3 to 8 build on one fictional manufacturer with two ERPs, the same shape as the capstone customer, so in the standard plan you reuse that work, write the discovery and scoping documents for the capstone scenario, and use week 12 to assemble, fill gaps and present. If you want to run all six capstone weeks from scratch with a role-player, extend the plan to 14 weeks.

## Weekly rhythm

| Day | Activity | Time |
| --- | --- | :-: |
| 1 | Read the domain file and the top two reading list items | 2 h |
| 2 | Start the lab | 2 h |
| 3 | Continue the lab; note every workaround in your field log | 2 h |
| 4 | Work on the free credential | 1-2 h |
| 5 | Finish the lab deliverable, answer the review questions without looking, then check | 1-2 h |

Keep a single `field-log.md` across all weeks, as you would on a real engagement: what broke, what you learned, what should be a product feature.

## Adjusting the plan

| Situation | Adjustment |
| --- | --- |
| Strong data background | Compress weeks 3 and 4 into one; spend the extra week on Domain 5 |
| New to Kubernetes | Add a week before week 6 working through LFS158 and a kind cluster tutorial |
| Interviewing soon | Move week 11 to week 6 and repeat Lab 9 every two weeks |
| Coming from consulting or sales engineering | Spend extra time on Labs 4 and 5; the code quality bar is higher than in demos |
| Less than 8 hours per week | Use the 20-week part-time plan in the [course README](README.md#study-plans) |

## Progress tracker

Copy this table into your fork and update it weekly.

| Domain | Baseline mock score | Review questions | Lab done | Credential earned | Final mock score |
| --- | :-: | :-: | :-: | :-: | :-: |
| 1. FDE Operating Model | | | [ ] | [ ] | |
| 2. Problem Decomposition and Scoping | | | [ ] | [ ] | |
| 3. Data Integration and Pipelines | | | [ ] | [ ] | |
| 4. Rapid Full-Stack Prototyping | | | [ ] | [ ] | |
| 5. Production AI Agents on Customer Infrastructure | | | [ ] | [ ] | |
| 6. Reliability, Observability and Field Debugging | | | [ ] | [ ] | |
| 7. Security and Compliance in Customer Environments | | | [ ] | [ ] | |
| 8. Stakeholders, Writing and Driving Adoption | | | [ ] | [ ] | |
| 9. FDE Interview Preparation | | | [ ] | [ ] | |
