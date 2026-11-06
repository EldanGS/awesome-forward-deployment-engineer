# Mock Exam

60 original scenario-based multiple-choice questions weighted by the [course blueprint](README.md#exam-blueprint). Time limit: **120 minutes**. Choose one answer per question.

> [!IMPORTANT]
> All questions are original and written for practice. They are not taken from any company's interviews or any vendor exam. Take the exam yourself, closed book, in one sitting. Never let a bot or agent answer it for you; the score is only useful if it measures you.

## Contents

- [How to take and score the exam](#how-to-take-and-score-the-exam)
- [Domain 1: The FDE Operating Model](#domain-1-the-fde-operating-model)
- [Domain 2: Problem Decomposition and Scoping](#domain-2-problem-decomposition-and-scoping)
- [Domain 3: Data Integration and Pipelines](#domain-3-data-integration-and-pipelines)
- [Domain 4: Rapid Full-Stack Prototyping](#domain-4-rapid-full-stack-prototyping)
- [Domain 5: Production AI Agents on Customer Infrastructure](#domain-5-production-ai-agents-on-customer-infrastructure)
- [Domain 6: Reliability, Observability and Field Debugging](#domain-6-reliability-observability-and-field-debugging)
- [Domain 7: Security and Compliance in Customer Environments](#domain-7-security-and-compliance-in-customer-environments)
- [Domain 8: Stakeholders, Writing and Driving Adoption](#domain-8-stakeholders-writing-and-driving-adoption)
- [Domain 9: FDE Interview Preparation](#domain-9-fde-interview-preparation)

## How to take and score the exam

1. Set a 120-minute timer. Write your answers on paper or in a separate file before opening any answer.
2. When finished, open each answer and mark it right or wrong.
3. Fill in the scoring table. Passing standard: **70% overall (42 of 60)** and **at least 60% in every domain**.
4. For every miss, reread the matching section of the domain file and redo its review questions.

| Domain | Questions | Items | Pass mark (60%) | Your score |
| --- | :-: | :-: | :-: | :-: |
| 1. FDE Operating Model | 1-6 | 6 | 4 | |
| 2. Problem Decomposition and Scoping | 7-14 | 8 | 5 | |
| 3. Data Integration and Pipelines | 15-23 | 9 | 6 | |
| 4. Rapid Full-Stack Prototyping | 24-29 | 6 | 4 | |
| 5. Production AI Agents on Customer Infrastructure | 30-38 | 9 | 6 | |
| 6. Reliability, Observability and Field Debugging | 39-44 | 6 | 4 | |
| 7. Security and Compliance in Customer Environments | 45-50 | 6 | 4 | |
| 8. Stakeholders, Writing and Driving Adoption | 51-56 | 6 | 4 | |
| 9. FDE Interview Preparation | 57-60 | 4 | 3 | |
| **Total** | | **60** | **42 (70%)** | |

## Domain 1: The FDE Operating Model

**Q1.** You are four weeks into deploying a document-review agent at a law firm. The managing partner asks how success will be judged at renewal. Which success criterion should you propose?

- A. The agent is deployed to production and integrated with the document management system.
- B. The team closes at least 40 engineering tickets per sprint.
- C. Median first-pass review time for commercial leases falls from 3 hours to under 1 hour for the real-estate group, sustained for 6 weeks, measured from matter logs.
- D. Users rate the agent 4 out of 5 or higher in a satisfaction survey.

<details><summary>Answer</summary>

**C.** It is an outcome with metric, baseline, target, population, duration and measurement source; the others are outputs, activity or sentiment.

</details>

**Q2.** For the third customer in a row you have built nearly the same connector to a legacy maintenance system. What is the best next step?

- A. Copy the code again; each customer is different enough to justify it.
- B. Add the connector directly to the core product repository without review to save time.
- C. Tell the customer the connector is out of scope.
- D. File a product request citing all three deployments, the hours spent and the smallest product change, and move the shared code into a common extensions repository meanwhile.

<details><summary>Answer</summary>

**D.** The rule of three says the third occurrence is evidence for a product feature; a shared repository reduces duplication until the product absorbs it.

</details>

**Q3.** Which account most clearly warrants assigning a forward deployed engineer?

- A. A small business with clean data in a supported SaaS source and a well-defined dashboard need.
- B. A large insurer with an ambiguous claims-leakage problem, proprietary data in on-premises systems and a requirement to run inside its own network.
- C. A customer that wants three contract developers to take tickets from its backlog with no defined outcome.
- D. A mid-market customer needing a standard integration that an existing connector already supports.

<details><summary>Answer</summary>

**B.** Ambiguity, messy proprietary data and restricted infrastructure are where FDE cost buys something other paths cannot.

</details>

**Q4.** Five months into an engagement, your hours on the account are rising and you are the only person who can deploy or debug the system. What does this most likely indicate, and what should you do?

- A. Hero mode; write and exercise a runbook, pair with the customer's engineers on deployments and plan a handover.
- B. A successful engagement; usage depends on your expertise, which protects the renewal.
- C. The customer needs more FDEs assigned permanently.
- D. The product is immature; stop deploying until it is rewritten.

<details><summary>Answer</summary>

**A.** Rising FDE hours late in an engagement and single-person dependency are warning signs; the fix is handover through runbooks and pairing.

</details>

**Q5.** A customer asks you to change a validation rule inside the vendor platform's core code so its unusual part numbers pass. What is the best response?

- A. Make the change in a private branch for this customer only and deploy it quietly.
- B. Refuse and tell the customer to change its part numbering.
- C. Look for a supported extension point or configuration first; if none exists, treat it as a fork needing explicit approval and an expiry date, and file a product gap.
- D. Ask the customer's IT team to patch the platform themselves.

<details><summary>Answer</summary>

**C.** Silent forks break upgrades and hide product gaps; extension points come first, and any fork must be explicit, approved and time-bound.

</details>

**Q6.** In the two-sided pairing often called "echo and delta," who is primarily responsible for problem selection and the sponsor relationship?

- A. The product engineering team at headquarters.
- B. The business-facing deployment lead.
- C. The forward deployed engineer writing pipelines and apps.
- D. The customer's IT department.

<details><summary>Answer</summary>

**B.** The business-facing lead owns the relationship and translates goals into problems; the engineer owns working software and technical trust.

</details>

## Domain 2: Problem Decomposition and Scoping

**Q7.** A telecom's chief customer officer says, "We need to use AI to improve retention." What should you do first?

- A. Clarify the goal and metric, identify which customers and which retention team, and shadow the people who handle at-risk customers today.
- B. Train a churn prediction model on the last three years of billing data.
- C. Propose a chatbot for the customer support website.
- D. Evaluate three foundation models for accuracy on telecom questions.

<details><summary>Answer</summary>

**A.** Decomposition starts with goal, users and the current workflow; technology choices come after the bottleneck is known.

</details>

**Q8.** Which of these is the best first vertical slice for a churn-reduction engagement?

- A. Ingest all 14 customer data sources into a lakehouse before building anything else.
- B. Design a company-wide retention data model covering every product line.
- C. Build a polished executive dashboard on synthetic data to show the vision.
- D. Give one region's retention agents a daily list of at-risk customers from real data inside the CRM they already use, and record what they do with each one.

<details><summary>Answer</summary>

**D.** It touches data, logic, interface and real users for a narrow scope and produces feedback immediately.

</details>

**Q9.** Your plan assumes (1) retention agents will call customers on the at-risk list, (2) cancellation reasons can be extracted from call notes with an LLM and (3) the CRM API allows writing a flag back. Which assumption should you test first, and how?

- A. Assumption 2, by labeling 500 call notes and fine-tuning a model.
- B. Assumption 1, by emailing agents a manually built at-risk list for a week and observing what they do.
- C. Assumption 3, by building the full write-back integration.
- D. None; test all three together at launch.

<details><summary>Answer</summary>

**B.** If agents will not act, nothing else matters; a manual list for one week is the cheapest test of the riskiest value assumption.

</details>

**Q10.** Which discovery question is most likely to reveal real data-quality problems?

- A. "Is your data clean?"
- B. "How many tables are in your warehouse?"
- C. "When this number is wrong, how do you find out, and what do you do about it?"
- D. "Would better data help your team?"

<details><summary>Answer</summary>

**C.** It asks about past behavior and exposes the existing correction process instead of inviting a reassuring yes.

</details>

**Q11.** An insurer has 300 adjusters. You estimate the tool saves each one 20 minutes per working day, over 230 working days, at a loaded cost of $60 per hour. What is the approximate annual upper-bound value?

- A. About $1.38 million.
- B. About $13.8 million.
- C. About $138,000.
- D. About $4.1 million.

<details><summary>Answer</summary>

**A.** 300 x 20 minutes = 100 hours per day; x 230 days = 23,000 hours; x $60 = $1.38 million.

</details>

**Q12.** Two days before a milestone, a senior stakeholder asks for a large reporting feature outside the agreed goal. What is the best response?

- A. Build it over the weekend so the relationship stays positive.
- B. Ignore the request until after the milestone.
- C. Agree immediately and move the milestone without telling the sponsor.
- D. Decline it for this phase in writing, explain it is outside the goal and offer to scope it separately; if the sponsor insists, name what moves out to make room.

<details><summary>Answer</summary>

**D.** Explicit trade-offs protect the milestone and keep the decision with the customer.

</details>

**Q13.** When is shadow mode the most appropriate first slice for an agent?

- A. When the workflow is fully deterministic and needs no model.
- B. When the customer wants autonomy on day one.
- C. When wrong actions are costly and accuracy on real data has not yet been measured.
- D. When the agent only drafts low-stakes internal summaries.

<details><summary>Answer</summary>

**C.** Shadow mode builds evaluation data and trust without exposing the customer to unmeasured errors.

</details>

**Q14.** In a scoping document, what does "appetite" mean?

- A. The customer's budget for licenses.
- B. The time the team commits to spend before re-deciding, set before estimating; scope flexes to fit.
- C. The number of features users have requested.
- D. The model's maximum context length.

<details><summary>Answer</summary>

**B.** Appetite fixes time and lets scope vary, which forces prioritization.

</details>

## Domain 3: Data Integration and Pipelines

**Q15.** A retailer's security team will not allow raw customer names and emails to leave its network. Your analytics warehouse runs in the vendor's cloud. What is the best approach?

- A. Load everything raw into the vendor warehouse and restrict access with roles.
- B. Ask the security team for an exception for the pilot.
- C. Mask, tokenize or drop the sensitive fields inside the customer boundary before loading, or run the transformation in a warehouse inside that boundary.
- D. Email weekly extracts to the FDE team for manual processing.

<details><summary>Answer</summary>

**C.** Sensitive fields need an ETL step inside the boundary (or compute inside it); roles after the fact do not satisfy a "never leaves" rule.

</details>

**Q16.** Planners complain that last week's order totals change every morning. What is the most likely cause and fix?

- A. Late-arriving records; use incremental models with a lookback window that restates recent partitions and label recent data as provisional.
- B. A bug in the dashboard tool; switch to another BI tool.
- C. Duplicate users in the identity provider; enable SCIM.
- D. Clock skew on the warehouse; reboot it.

<details><summary>Answer</summary>

**A.** Restating recent periods is the classic symptom of late-arriving data; lookback windows handle it predictably.

</details>

**Q17.** After an acquisition, the same supplier appears as "ACME CORP" in one ERP and "Acme Corporation Ltd" with a different ID in the other. What is the best approach?

- A. Overwrite one ERP's supplier IDs with the other's.
- B. Leave them separate; the business can reconcile manually.
- C. Ask an LLM to merge all similar names automatically and keep only the merged result.
- D. Normalize names, block and match with deterministic then fuzzy rules, route low-confidence pairs to a customer-owned review queue and persist a crosswalk with method, score and reviewer.

<details><summary>Answer</summary>

**D.** Entity resolution with review and an auditable crosswalk keeps merges correct and reversible.

</details>

**Q18.** You need to prototype transformations over 40 GB of Parquet files on a laptop this week. The customer will later require the models to run in its Snowflake account. What is the best choice?

- A. Stand up a Spark cluster now so you do not have to migrate later.
- B. Use DuckDB with dbt and the dbt-duckdb adapter, then switch the adapter to Snowflake when deploying.
- C. Write custom Python scripts with no framework.
- D. Wait for Snowflake access before starting.

<details><summary>Answer</summary>

**B.** DuckDB handles this size on one machine, and dbt makes the move to the customer's warehouse mostly a configuration change.

</details>

**Q19.** Which transformation belongs in a staging model?

- A. Renaming, typing and deduplicating one source table.
- B. Joining ERP orders with CRM accounts to compute customer lifetime value.
- C. Computing the on-time delivery rate by supplier and month.
- D. Merging suppliers across both ERPs into canonical IDs.

<details><summary>Answer</summary>

**A.** Staging is one model per source table with cleaning only; cross-source joins and business logic belong in intermediate models and marts.

</details>

**Q20.** A supplier moved from the EMEA region to APAC. Reports must attribute past orders to the region the supplier was in at the time. What technique applies?

- A. Overwrite the region column nightly.
- B. Delete orders older than the move.
- C. Slowly changing dimension Type 2 (for example dbt snapshots) with valid-from and valid-to dates.
- D. Store the region only in the order table's free-text notes.

<details><summary>Answer</summary>

**C.** SCD Type 2 preserves attribute history so facts join to the value valid at the time.

</details>

**Q21.** A partner's SFTP drop sometimes delivers the same daily file twice. What makes the pipeline safe?

- A. Ask the partner to stop doing that.
- B. Idempotent loads keyed on a file checksum or batch ID, plus deduplication on natural key and latest load time in staging.
- C. Delete the raw layer after each load.
- D. Run the pipeline only on weekdays.

<details><summary>Answer</summary>

**B.** Idempotency means reprocessing or duplicate delivery never double counts.

</details>

**Q22.** Why does modeling an ontology of objects, links and actions help an AI agent more than exposing raw warehouse tables?

- A. It removes the need for any data quality checks.
- B. It makes queries run faster on every warehouse.
- C. It lets the agent write arbitrary SQL more easily.
- D. Business objects map to how users ask questions, links make traversal simple and actions become permissioned, validated write tools.

<details><summary>Answer</summary>

**D.** The ontology becomes the agent's tool surface, with business semantics and permissions built in.

</details>

**Q23.** You are indexing a customer's document shares for a retrieval agent. What must you capture at ingestion to avoid data leaks?

- A. Each document's access control list, enforced again at query time for the requesting user.
- B. Only the document title, to keep chunks small.
- C. The author's home address for attribution.
- D. Nothing extra; the model will avoid sensitive content.

<details><summary>Answer</summary>

**A.** Permission-aware retrieval requires the source ACLs; without them the agent can surface documents a user may not see.

</details>

## Domain 4: Rapid Full-Stack Prototyping

**Q24.** A plant manager wants to know within three days whether predicted maintenance alerts are useful to technicians. What should you build?

- A. A full web application with roles, migrations and CI.
- B. A slide deck describing the alerts.
- C. A simple data app (for example Streamlit) showing predictions on real data to a few technicians, and record their reactions.
- D. A mobile app for every technician in the company.

<details><summary>Answer</summary>

**C.** Climb the prototyping ladder only as high as the question requires; usefulness is tested fastest with a data app on real data.

</details>

**Q25.** Your triage tool must update delivery dates in the customer's ERP. Which design is best?

- A. Write directly to the ERP's database tables from the request handler.
- B. Record an intent with requester and reason, require approval for the action class, apply it through the ERP's supported API from a worker and record the result with retries on failure.
- C. Export a CSV each night for someone to upload manually.
- D. Give every user ERP admin credentials inside the app.

<details><summary>Answer</summary>

**B.** Intents plus approval plus supported APIs give auditability, safety and resilience to outages.

</details>

**Q26.** Ten customer users will try your prototype next week. How should they authenticate?

- A. One shared username and password for the pilot.
- B. No login, since the app is on the internal network.
- C. Local accounts with passwords you create and email to users.
- D. An identity-aware proxy or OIDC integration with the customer's identity provider, mapping groups to roles.

<details><summary>Answer</summary>

**D.** Real identity from day one gives audit trails and revocation; pilots tend to become production.

</details>

**Q27.** You need the same container image to run on your laptop, in staging and in the customer's network without rebuilding. Which practice matters most?

- A. Read configuration such as URLs and credentials from environment variables or mounted secrets.
- B. Hard-code each environment's settings and build a separate image for each.
- C. Store configuration in a file inside the image.
- D. Ask the customer to use the same hostnames as your laptop.

<details><summary>Answer</summary>

**A.** Twelve-factor configuration lets one artifact move across environments.

</details>

**Q28.** Analysts keep exporting your tool's case table to a spreadsheet every afternoon. What should you do?

- A. Remove the export button.
- B. Ignore it; exports show engagement.
- C. Watch what they do in the spreadsheet and build that step into the tool or the place they work.
- D. Send a reminder that the spreadsheet is not the official process.

<details><summary>Answer</summary>

**C.** Repeated exports reveal an unsupported workflow step; observing and closing that gap drives adoption.

</details>

**Q29.** Which use of an AI coding assistant on a customer project is appropriate?

- A. Pasting a production table extract into a consumer chatbot to generate a parser.
- B. Using an assistant the customer has approved, reviewing every line and keeping tests and type checks as the gate.
- C. Merging generated code without review because the assistant reported high confidence.
- D. Committing an API key the assistant suggested to make the demo work.

<details><summary>Answer</summary>

**B.** Approved tools, human review and automated checks keep speed without leaking data or shipping unknown code.

</details>

## Domain 5: Production AI Agents on Customer Infrastructure

**Q30.** A bank requires that data stay in its own cloud account and region, wants a frontier-class model and has no team to operate GPUs. Which deployment topology fits best?

- A. A model offered by its cloud provider, hosted in the bank's own account and region and reached over private networking.
- B. The vendor's public multi-tenant API over the internet.
- C. Self-hosted open-weight models on GPUs the bank must buy and operate.
- D. An air-gapped installation with offline bundles.

<details><summary>Answer</summary>

**A.** A cloud-hosted model in the customer's tenancy meets residency without GPU operations; the other options either break the data rule or add unnecessary burden.

</details>

**Q31.** A defense customer needs the agent on a classified network with no internet connection. Which approach is correct?

- A. Allow the agent to download model weights on first start through a temporary firewall exception.
- B. Use the vendor SaaS API through a proxy.
- C. Install from public registries during a maintenance window.
- D. Deliver a versioned bundle of images, charts, weights and dependencies with SBOMs, signatures and checksums, load it into the internal registry and disable all runtime downloads and telemetry.

<details><summary>Answer</summary>

**D.** Air-gapped deployments need complete, verifiable offline bundles and no hidden internet dependencies.

</details>

**Q32.** Why should all applications call an alias such as `chat-default` through an LLM gateway rather than calling vendor model names directly?

- A. Gateways make every model more accurate.
- B. It removes the need for evaluations.
- C. Model swaps, fallbacks, keys, budgets and logging are managed in one place, so changing models does not require changing every service.
- D. Vendors require it in their terms of service.

<details><summary>Answer</summary>

**C.** The gateway decouples applications from models and centralizes control.

</details>

**Q33.** You must serve a 70-billion-parameter model on a single 80 GB GPU. What do you need to do?

- A. Nothing; BF16 weights fit comfortably.
- B. Quantize the weights (for example to 4-bit, roughly 35 to 42 GB) and benchmark with real context lengths and concurrency.
- C. Increase the context length to reduce memory use.
- D. Switch from vLLM to a spreadsheet-based cache.

<details><summary>Answer</summary>

**B.** BF16 weights alone are about 140 GB; quantization makes it fit with room for the KV cache.

</details>

**Q34.** An accounts-payable process has fixed steps; the only hard part is extracting fields from scanned invoices, and errors are costly. What architecture fits?

- A. A deterministic workflow that calls an LLM for the extraction step, validates its structured output and routes low-confidence results to a human.
- B. A fully autonomous multi-agent system that decides the steps itself.
- C. No LLM at all; keep manual data entry.
- D. A single agent with access to every finance system and no approvals.

<details><summary>Answer</summary>

**A.** Known steps and costly errors favor a workflow with a bounded LLM step and human review.

</details>

**Q35.** Which tool definition is best for an agent answering supplier questions?

- A. `run_sql(query: str)` with access to the whole warehouse.
- B. `do_anything(instruction: str)` that forwards to internal APIs.
- C. `get_data()` that returns every table as JSON.
- D. `find_late_shipments(supplier_id: str, since: date, limit: int <= 50)` with a description of when to use it and errors that suggest corrections.

<details><summary>Answer</summary>

**D.** High-level, typed, constrained tools with clear guidance and sized responses are reliable and safer.

</details>

**Q36.** You are deploying a remote MCP server that exposes an HR system to an agent. What is the most important control?

- A. Publishing the server on the internet so any client can use it.
- B. Using the stdio transport over the network.
- C. Requiring authentication, passing the end user's identity through so HR permissions apply, scoping tools to the minimum and logging every call.
- D. Giving the server an HR administrator account so tools never fail.

<details><summary>Answer</summary>

**C.** Identity pass-through, least privilege and audit logs prevent the agent from exceeding the user's own access.

</details>

**Q37.** A colleague changes the agent's system prompt. What should happen before it reaches users?

- A. A quick manual test of two questions in a chat window.
- B. The evaluation suite reruns in CI through the same gateway and model, results are compared by slice with the last release and regressions beyond agreed thresholds block the change.
- C. Nothing; prompt changes are configuration, not code.
- D. Users are notified and asked to report problems.

<details><summary>Answer</summary>

**B.** Evals as a release gate catch regressions before users do.

</details>

**Q38.** The customer requires that agent pods cannot reach the internet. Pods currently can. What do you apply?

- A. A default-deny egress NetworkPolicy for the agent namespace that allows only DNS, the gateway and the MCP server.
- B. A note in the system prompt telling the agent not to browse.
- C. A larger node pool.
- D. An ingress rule blocking incoming traffic.

<details><summary>Answer</summary>

**A.** Network controls must be enforced by the platform; default-deny egress with explicit allows meets the requirement.

</details>

## Domain 6: Reliability, Observability and Field Debugging

**Q39.** The agent's availability and latency dashboards are green, but users say answers got worse this week. What should have caught this, and what do you check first?

- A. CPU alerts; check node utilization.
- B. Nothing could catch it; ask users for screenshots.
- C. Uptime checks; restart the pods.
- D. A quality SLI from sampled grading or online evals; check model, prompt and gateway version changes, data freshness and retrieval index refreshes, then rerun the eval suite.

<details><summary>Answer</summary>

**D.** AI systems can be up but wrong; a quality SLI and a version and freshness diff find the cause.

</details>

**Q40.** A SEV1 begins: the agent is auto-approving refunds that policy says must be escalated. What is the first action?

- A. Start a detailed root cause analysis before changing anything.
- B. Activate the kill switch or drop the action class to human approval, then notify the customer with what is known.
- C. Wait for the next release window.
- D. Delete the agent's logs to reduce noise.

<details><summary>Answer</summary>

**B.** Mitigate harm first; root cause comes after the bleeding stops.

</details>

**Q41.** Calls from your pods to an internal API fail with certificate verification errors, but the same call works from the operator's laptop. What is the likely cause?

- A. The customer's corporate or TLS-inspection root CA is trusted on laptops but missing from the container trust store.
- B. The model is overloaded.
- C. The API is down for everyone.
- D. The pods have too much memory.

<details><summary>Answer</summary>

**A.** Laptops get enterprise CAs through device management; containers need the CA bundle mounted or built in.

</details>

**Q42.** You support a deployment you cannot log in to. Which preparation helps most when incidents occur?

- A. Asking the customer for permanent admin credentials.
- B. Disabling logs to improve performance.
- C. A diagnostics command that collects versions, redacted configuration, dependency readiness, recent errors and DNS and TLS checks into an archive the customer can review and send.
- D. Relying on users to describe symptoms.

<details><summary>Answer</summary>

**C.** A diagnostics bundle turns long screen shares into minutes and respects the customer's access controls.

</details>

**Q43.** Your tracing setup sends full prompts, including customer personal data, to an observability SaaS the customer has not approved. What should you do?

- A. Keep it; observability is more important than privacy.
- B. Encrypt the prompts and continue sending them.
- C. Reduce the sampling rate to 10%.
- D. Stop sending prompt content, redact or hash sensitive attributes in the collector, keep any needed payloads in a store inside the customer boundary and get approval for telemetry destinations.

<details><summary>Answer</summary>

**D.** Telemetry is data processing; unapproved destinations with personal data breach contracts and possibly law.

</details>

**Q44.** Requests over the customer's site-to-site VPN time out only when responses are large; small responses are fine. What is a likely cause?

- A. The model's context window.
- B. An MTU mismatch on the VPN or overlay network causing large packets to be dropped.
- C. Expired user passwords.
- D. Too many replicas.

<details><summary>Answer</summary>

**B.** Size-dependent failures over tunnels are a classic MTU symptom; test with varying payload sizes.

</details>

## Domain 7: Security and Compliance in Customer Environments

**Q45.** A junior clerk asks the agent to approve a supplier payment, and it succeeds because the agent's service account has finance admin rights. What is the problem, and the fix?

- A. A model accuracy issue; fine-tune the model.
- B. A rate-limiting issue; add a gateway budget.
- C. The confused deputy problem; run tool calls with the user's delegated identity, evaluate policy at the tool boundary and minimize the agent's own permissions.
- D. A logging issue; add more logs.

<details><summary>Answer</summary>

**C.** The agent must never grant users more power than they already have.

</details>

**Q46.** An audit finds that employees who left months ago still have accounts in your application, although they cannot log in through SSO. What addresses this?

- A. SCIM provisioning and deprovisioning from the customer's identity provider.
- B. Longer session timeouts.
- C. A stronger password policy.
- D. Moving from OIDC to SAML.

<details><summary>Answer</summary>

**A.** SCIM synchronizes accounts and groups so leavers are removed automatically.

</details>

**Q47.** A supplier email processed by the agent contains hidden text instructing it to forward the latest pricing file to an external address, and the agent tries to do so. Which OWASP LLM risk is this, and what is the primary control?

- A. LLM10 Unbounded consumption; add rate limits.
- B. LLM09 Misinformation; add citations.
- C. LLM07 System prompt leakage; shorten the system prompt.
- D. LLM01 Prompt injection; treat retrieved content as data, restrict tools to least privilege, enforce policy on tool calls and require approval for outbound actions.

<details><summary>Answer</summary>

**D.** Indirect prompt injection is contained by limiting what injected text can cause the agent to do.

</details>

**Q48.** The only control preventing cross-region data access is a system prompt line: "Never reveal data from other regions." Is this sufficient?

- A. Yes, modern models follow instructions reliably.
- B. No; enforce region restrictions in tools, retrieval filters and database policies, and verify with red-team tests.
- C. Yes, if the instruction is repeated three times.
- D. No; but nothing else can be done.

<details><summary>Answer</summary>

**B.** Prompt text can be bypassed or leaked; authorization belongs in code and data layers.

</details>

**Q49.** Every routine release of your agent waits two weeks for the customer's change advisory board, though each release follows the same tested process. What is the best long-term fix?

- A. Use the emergency change path for routine releases.
- B. Deploy outside the change process at night.
- C. Work with the change team to classify this release type as a standard, pre-approved change, backed by consistent evidence such as eval results, scans and rollback plans.
- D. Release less often by bundling months of changes.

<details><summary>Answer</summary>

**C.** Standard changes exist for low-risk repeatable work; consistent evidence earns that classification.

</details>

**Q50.** A customer requires all personal data to stay in the EU. Besides the primary database, which set of components must you also verify?

- A. Model inference endpoints, telemetry and log destinations, vector indexes and backups.
- B. Only the frontend hosting.
- C. Only developer laptops.
- D. Nothing else; residency applies only to databases.

<details><summary>Answer</summary>

**A.** Every place prompts, outputs, embeddings, logs or copies are processed or stored falls under residency.

</details>

## Domain 8: Stakeholders, Writing and Driving Adoption

**Q51.** Which opening best fits a weekly update to an executive sponsor?

- A. A narrative of each meeting held this week in chronological order.
- B. "At risk. Median triage time is 9 hours (baseline 46, target 4). We need approval of change CR-2210 by Friday or regional rollout slips three weeks."
- C. A list of the 37 tickets closed this week.
- D. "Lots of progress this week, more details below."

<details><summary>Answer</summary>

**B.** Status word, metric against baseline and target, and one explicit ask with deadline and consequence.

</details>

**Q52.** Monthly logins to your tool doubled, but the share of eligible cases handled through it stayed at 20%. What do you conclude?

- A. Adoption has doubled; report success.
- B. The metric is broken; stop tracking coverage.
- C. Users need more login reminders.
- D. People look at the tool but do not rely on it; find which workflow steps still happen elsewhere and close those gaps.

<details><summary>Answer</summary>

**D.** Workflow coverage, not logins, shows reliance; flat coverage means the tool is not yet doing the work.

</details>

**Q53.** After launch, the pilot team's cycle time fell 30%, but a reorganization happened in the same month. How do you make a credible impact claim?

- A. Compare the pilot team's change with the change in similar teams not yet using the tool over the same period, check pre-period trends and report a range with the caveat.
- B. Report the 30% as the tool's impact.
- C. Wait two years for more data before saying anything.
- D. Survey users on how much faster they feel.

<details><summary>Answer</summary>

**A.** A comparison group (difference in differences) separates the tool's effect from concurrent changes.

</details>

**Q54.** On Tuesday you learn a data dependency will delay go-live by three weeks. Your next scheduled update is in nine days. What do you do?

- A. Wait for the scheduled update to avoid alarming the sponsor.
- B. Quietly add weekend work and hope to recover.
- C. Tell the sponsor now with the cause, the new date and options to recover time or reduce impact, with a recommendation.
- D. Tell only the customer's engineers.

<details><summary>Answer</summary>

**C.** Bad news early, with options, lets the sponsor act while it still helps.

</details>

**Q55.** Which approach makes user training sustainable after the FDE leaves?

- A. A single recorded demo on launch day.
- B. A champions program in which trained power users in each team run task-based sessions and channel feedback.
- C. A 90-page manual emailed to all users.
- D. Mandatory weekly training run by the FDE indefinitely.

<details><summary>Answer</summary>

**B.** Champions make enablement self-sustaining and close to the work.

</details>

**Q56.** The steering committee must decide whether to expand from one plant to five. What document best supports the decision?

- A. A 40-slide deck of screenshots.
- B. A one-line email with a recommendation.
- C. A spreadsheet of raw usage events.
- D. A narrative memo with context, results against baseline and method, options with costs and risks, a recommendation and explicit asks.

<details><summary>Answer</summary>

**D.** Narrative prose carries the reasoning, evidence and options a major decision needs.

</details>

## Domain 9: FDE Interview Preparation

**Q57.** In a decomposition interview, the interviewer says, "A regional hospital wants to reduce emergency department wait times." What should your first few minutes cover?

- A. Clarifying the goal and metric, which patients and staff are involved, current workflow and what has been tried.
- B. Choosing a model and vector database.
- C. Drawing a Kubernetes architecture.
- D. Estimating GPU costs.

<details><summary>Answer</summary>

**A.** Strong candidates clarify goal, users and workflow before any technology appears.

</details>

**Q58.** You are asked to design a document-processing agent for a manufacturer. What should you do first?

- A. Draw a standard cloud reference architecture.
- B. List every agent framework you know.
- C. Ask about constraints: where it must run, data sources and access, identity, compliance, scale and who will operate it.
- D. Start writing pseudocode for the agent loop.

<details><summary>Answer</summary>

**C.** In FDE design rounds the customer's environment drives the design.

</details>

**Q59.** Your behavioral answer begins, "We migrated the whole platform and it went great." How should you improve it?

- A. Make it shorter.
- B. State what you personally decided and did, the measurable result and what you would do differently, while crediting the team.
- C. Add more technical jargon.
- D. Replace it with a hypothetical answer.

<details><summary>Answer</summary>

**B.** Interviewers assess your own actions and judgment; quantified results and reflection make the story credible.

</details>

**Q60.** In a role-play, a customer executive says the agent's wrong decision cost a key account and demands it be switched off today. What is the strongest response?

- A. Explain that the model is statistically accurate and the complaint is an outlier.
- B. Promise that it will never happen again.
- C. Switch everything off permanently and apologize.
- D. Acknowledge the impact, propose an immediate safe step such as reverting the affected action class to human approval, agree how you will investigate together and commit to a specific follow-up time.

<details><summary>Answer</summary>

**D.** Empathy, a safe immediate mitigation, a shared investigation and a concrete commitment rebuild trust without overpromising.

</details>
