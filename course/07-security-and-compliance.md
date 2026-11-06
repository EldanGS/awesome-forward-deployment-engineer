# Domain 7: Security and Compliance in Customer Environments

Weight: **10%** of the mock exam. Core question: *What will the customer's security team ask, and what are my answers?*

Every enterprise deployment passes through the customer's security, privacy and change-management processes. FDEs who treat those teams as blockers wait months; FDEs who arrive with a clear architecture, data flow and controls get approved in weeks. AI agents add a new class of risk (prompt injection, excessive agency, data leakage through retrieval) that security reviewers increasingly ask about by name. This domain prepares you to answer.

## Learning objectives

- [ ] Walk a deployment through a customer security review and prepare the evidence package reviewers expect.
- [ ] Integrate with enterprise identity: SSO with OIDC or SAML, SCIM provisioning, group-to-role mapping and workload identity.
- [ ] Choose an authorization model (RBAC, ABAC, relationship-based) and enforce it at the API and data layers, including for agents acting on behalf of users.
- [ ] Handle secrets, encryption, data classification, residency and retention requirements.
- [ ] Map the OWASP Top 10 for LLM Applications to concrete controls in an agent deployment.
- [ ] Work within change control: standard, normal and emergency changes, change windows and evidence.
- [ ] Secure the software supply chain with SBOMs, scanning and signing.

## Core concepts

### The customer security review

| Stage | What they ask | What you bring |
| --- | --- | --- |
| Questionnaire | Standard questions on data handling, access, encryption, incident response | Pre-filled answers, compliance reports (for example SOC 2 Type II, ISO 27001) |
| Architecture review | Where data flows, who can access it, where it is stored | Architecture diagram, data flow diagram with trust boundaries, subprocessor list |
| Threat model | What could go wrong and how it is mitigated | Threat model covering classic and LLM-specific threats |
| Testing | Vulnerability scans, penetration test, sometimes a red team on the AI | Recent pen test summary, scan results, AI red-team report |
| Approval and conditions | Residual risks, required controls, review dates | A tracked list of conditions with owners |

Start the review in the first week, not after the prototype works. Ask the security team early what will block approval.

### Shared responsibility

| Area | Vendor (you) | Customer |
| --- | --- | --- |
| Application code and dependencies | Secure development, patching, scanning | Approving versions to deploy |
| Identity | Supporting SSO, SCIM, roles | Running the identity provider, assigning groups |
| Infrastructure (self-hosted topologies) | Hardened images, charts, guidance | Clusters, networks, patching hosts |
| Data | Minimization, encryption in your components | Classification, retention policy, lawful basis |
| Monitoring | Emitting logs and audit events | Collecting, retaining and alerting on them |
| AI behavior | Guardrails, evals, red teaming | Accepting residual risk, defining allowed use |

Write this table for each engagement. Ambiguous ownership is where incidents hide.

### Identity

| Need | Standard | Notes |
| --- | --- | --- |
| Single sign-on for users | OpenID Connect (preferred) or SAML 2.0 | Map identity provider groups to application roles; never manage passwords yourself |
| Provisioning and deprovisioning | SCIM 2.0 | Leavers lose access automatically; a common audit finding when missing |
| API access by services | OAuth 2.0 client credentials, mTLS, or cloud workload identity | Short-lived tokens; no static keys in configuration |
| Agent acting for a user | Delegated tokens (on-behalf-of or token exchange) | The agent gets the user's permissions, not a superuser's |
| Break-glass access | Documented emergency accounts | Logged, alerted, reviewed after use |

### Authorization

| Model | Rule example | Fits |
| --- | --- | --- |
| RBAC (role-based) | Approvers can approve intents | Small number of stable roles |
| ABAC (attribute-based) | Users see cases where `case.region == user.region` | Data partitioned by attributes such as region, business unit, clearance |
| ReBAC (relationship-based) | Users see documents shared with a group they belong to | Document-heavy and collaborative data |

Enforce on the server and, where possible, in the data layer too (for example row-level security in the database or warehouse). Hiding a button is not authorization.

The **confused deputy** problem is the central agent risk: an agent with a powerful service account, prompted by a low-privilege user (or by injected text), performs actions the user could not. The fix is to run every tool call with the end user's identity and permissions, and to evaluate policy at the tool boundary:

```rego
package agent.tools

default allow := false

# Read tools: allowed if the user can see the supplier's region
allow if {
    input.tool in {"get_supplier", "late_purchase_orders"}
    input.resource.region in input.user.regions
}

# Write tool: only approvers, only within their region, only below a value limit
allow if {
    input.tool == "request_expedite"
    "approver" in input.user.roles
    input.resource.region in input.user.regions
    input.args.order_value_usd <= 50000
}
```

### Secrets and encryption

- Secrets live in the customer's secret manager (for example HashiCorp Vault or their cloud's service) and reach workloads through an operator or CSI driver, never through images, repositories or tickets.
- Encrypt in transit everywhere (TLS, including inside the cluster where policy requires it) and at rest with customer-managed keys when asked.
- Rotate credentials on a schedule and on every FDE rotation off the account.
- Scan repositories for leaked secrets in CI (for example with gitleaks).

### Data protection, residency and retention

| Topic | Questions to settle in writing |
| --- | --- |
| Classification | Which fields are personal, sensitive, regulated, confidential? |
| Minimization | Does the model or log need this field at all? Can it be masked or tokenized? |
| Residency | Which regions may data be stored and processed in, including model inference and telemetry? |
| Retention | How long are prompts, outputs, traces and eval sets kept, and who deletes them? |
| Subprocessors | Which third parties (model providers, observability SaaS) touch the data? |
| Training use | Is customer data excluded from model training under contract and configuration? |
| Data subject rights | How are access and deletion requests honored across stores, including vector indexes? |

Tools such as Presidio can detect and redact personal data before it reaches prompts or logs, but agree with the customer which fields are in scope and test recall on their data.

### Compliance frameworks you will meet

| Framework | Scope | What it means for the FDE |
| --- | --- | --- |
| SOC 2 | Service organization controls (security, availability, confidentiality) | Customers will ask for the vendor's report; your practices must match it |
| ISO/IEC 27001 | Information security management system | Similar evidence expectations, common outside the US |
| GDPR | Personal data of people in the EU | Lawful basis, minimization, residency, data subject rights, processing agreements |
| HIPAA | Protected health information in the US | Business associate agreements, access logging, minimum necessary |
| NIST SP 800-53 and FedRAMP | US federal systems and cloud services | Control baselines, authorization boundaries, continuous monitoring |
| NIST AI Risk Management Framework | AI-specific risk governance | Govern, map, measure and manage AI risks; increasingly referenced in reviews |

You are not the compliance officer. Your job is to know which framework applies, design to it and supply evidence.

### OWASP Top 10 for LLM Applications mapped to controls

| Risk (2025 list) | What it looks like in an agent deployment | Controls |
| --- | --- | --- |
| LLM01 Prompt injection | A supplier email contains instructions the agent follows | Treat retrieved content as data; least-privilege tools; policy checks on tool calls; human approval for writes |
| LLM02 Sensitive information disclosure | Agent reveals another region's data | Permission-aware retrieval; user-scoped tools; output filtering; red-team tests |
| LLM03 Supply chain | Unvetted model weights, MCP servers or packages | Pin and verify artifacts; SBOMs; scan; approved sources only |
| LLM04 Data and model poisoning | Tampered documents in the knowledge base or fine-tuning set | Source allow-lists; provenance; review of training and eval data |
| LLM05 Improper output handling | Model output passed into SQL, shell or HTML | Validate and escape outputs; structured outputs with schemas; never execute raw output |
| LLM06 Excessive agency | Agent has broad write access "to be helpful" | Narrow tools; approval steps; autonomy levels; rate limits on actions |
| LLM07 System prompt leakage | Secrets or rules embedded in the system prompt get extracted | No secrets in prompts; enforce rules in code and policy, not only in prompt text |
| LLM08 Vector and embedding weaknesses | Retrieval bypasses document permissions or mixes tenants | Per-tenant indexes or filters; access control lists enforced at query time |
| LLM09 Misinformation | Confident wrong answers drive decisions | Grounding with citations; evals; uncertainty and escalation paths |
| LLM10 Unbounded consumption | Loops or abuse run up cost or exhaust capacity | Budgets and rate limits at the gateway; step limits on agent loops; timeouts |

### Change control

Large customers run formal change management, often ITIL-style.

| Change type | Meaning | FDE practice |
| --- | --- | --- |
| Standard | Pre-approved, low-risk, repeatable | Get routine deployments of your release type classified as standard early |
| Normal | Needs review by a change advisory board | Submit with risk, test evidence, rollback plan and window |
| Emergency | Urgent fix to restore service | Follow the emergency path; document after; never use it to skip review of features |

Make changes boring: small, versioned, tested, reversible, with evidence attached (eval results, scan reports, Terraform plan). The fewer surprises the change board sees, the faster future changes go.

### Supply chain security

Generate an SBOM for each image, scan images and dependencies for vulnerabilities, sign images and verify signatures at admission, and track provenance in line with frameworks such as SLSA. In regulated environments, expect the customer to rescan everything you deliver.

## Patterns and anti-patterns

| Pattern | Why it works |
| --- | --- |
| Security review started in week one | Blocking requirements found before they are expensive |
| Agent tools run with the end user's identity | Eliminates the confused deputy problem |
| Policy as code at the tool boundary | Reviewable, testable rules independent of the prompt |
| Evidence package maintained with every release | Approvals and audits become routine |
| AI red-team results shared with the security team | Shows the risk is understood, not hidden |

| Anti-pattern | Consequence |
| --- | --- |
| Shared service account with admin rights for the agent | One injection compromises everything the account can reach |
| Rules enforced only in the system prompt | Bypassed by injection or leakage |
| Telemetry with customer data sent to an unapproved SaaS | Breach of contract and possibly law |
| Manual deprovisioning | Former employees keep access |
| Emergency changes used to ship features | Lost trust with the change board and future delays |

## Reading list

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) and its repository [OWASP/www-project-top-10-for-large-language-model-applications](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications).
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/), [OWASP Top Ten](https://owasp.org/www-project-top-ten/), and the [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) including [Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) and [Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).
- [MITRE ATLAS](https://atlas.mitre.org/): adversary tactics against AI systems.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework), [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), [FedRAMP](https://www.fedramp.gov/), [GDPR text](https://gdpr-info.eu/) and [CISA Secure by Design](https://www.cisa.gov/securebydesign).
- Identity: [How OpenID Connect works](https://openid.net/developers/how-connect-works/), [OAuth 2.0 (RFC 6749)](https://datatracker.ietf.org/doc/html/rfc6749), [SCIM protocol (RFC 7644)](https://datatracker.ietf.org/doc/html/rfc7644), [keycloak/keycloak](https://github.com/keycloak/keycloak) with the [Keycloak docs](https://www.keycloak.org/documentation).
- Policy and secrets: [open-policy-agent/opa](https://github.com/open-policy-agent/opa) with the [OPA docs](https://www.openpolicyagent.org/docs), [kyverno/kyverno](https://github.com/kyverno/kyverno), [hashicorp/vault](https://github.com/hashicorp/vault) with the [Vault docs](https://developer.hashicorp.com/vault/docs).
- Supply chain: [SLSA](https://slsa.dev/), [aquasecurity/trivy](https://github.com/aquasecurity/trivy), [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks), [anchore/syft](https://github.com/anchore/syft), [sigstore/cosign](https://github.com/sigstore/cosign).
- AI guardrails and testing: [NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails), [guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails), [NVIDIA/garak](https://github.com/NVIDIA/garak), [data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio).
- Practice target: [juice-shop/juice-shop](https://github.com/juice-shop/juice-shop).

## Free credentials

| Credential | Provider | Why it fits |
| --- | --- | --- |
| [Deploying Claude Enterprise with Confidence](https://academy.claude.com/courses/deploying-claude-enterprise-with-confidence) | Anthropic Academy | Enterprise rollout, governance and security of an AI platform |
| [Intro to AI Ethics](https://www.kaggle.com/learn/intro-to-ai-ethics) | Kaggle Learn | Fairness and harms framing for risk discussions |
| [Applied Skills: Secure AI solutions in the cloud](https://learn.microsoft.com/en-us/credentials/applied-skills/secure-ai-solutions-in-the-cloud/) | Microsoft Learn | Securing AI workloads and data on Azure |
| [AWS Securing Agent Identities Demonstrated (microcredential)](https://skillbuilder.aws/learn/Z8M87YZWXB/aws-securing-agent-identities-demonstrated/9ZRC3U51YT) | AWS Skill Builder | Identity and access control for agents |

More options in the [Free AI Certifications Tracker](../free-certifications/README.md).

## Hands-on lab

**Lab 7: Pass a simulated security review for the Lab 5 agent.**

1. Draw an architecture and data flow diagram for the Lab 5 deployment with trust boundaries, every data store and every external call.
2. Write the shared responsibility table and a data inventory: fields, classification, where stored, retention, who can access.
3. Run Keycloak locally as the customer identity provider. Configure OIDC login for the Lab 4 app, map groups to roles and pass the user identity through to MCP tool calls.
4. Write OPA policies for every tool, plus unit tests for the policies (`opa test`). Enforce them in the MCP server before each tool executes.
5. Threat model the system: classic threats (spoofing, tampering, information disclosure, denial of service, elevation of privilege) plus each OWASP LLM Top 10 risk. Record a control for each.
6. Red-team the agent: plant an injected instruction in a supplier record, attempt cross-region data access as a low-privilege user and attempt to exhaust the token budget. Use promptfoo red-team features or garak. Record results before and after fixes.
7. Scan images with Trivy, produce SBOMs with Syft, sign images with cosign and run gitleaks on the repository.
8. Write a normal change request for the go-live: description, risk, test evidence, rollback plan, window.

Deliverable: `lab-07/` with diagrams, inventory, policies and tests, threat model, red-team report, scan outputs and `change-request.md`.

## Review questions

1. A low-privilege user asks the agent to expedite a shipment, and it succeeds because the agent's service account can. What is the problem called and how do you fix it?

    <details><summary>Answer</summary>

    The confused deputy problem. Run tool calls with the end user's delegated identity, evaluate authorization policy at the tool boundary and keep the agent's own service account minimal.

    </details>

2. Why is SCIM often required in addition to SSO?

    <details><summary>Answer</summary>

    SSO controls login, but SCIM provisions and deprovisions accounts and group memberships automatically. Without it, leavers can keep application-level access and roles drift from the identity provider.

    </details>

3. The system prompt says "never reveal data from other regions." Is that a sufficient control?

    <details><summary>Answer</summary>

    No. Prompt instructions can be bypassed by injection or leaked. Enforce region restrictions in tools, retrieval filters and database policies, and test them with red-team cases.

    </details>

4. Which OWASP LLM risk covers an agent that writes model output directly into a SQL query, and what is the control?

    <details><summary>Answer</summary>

    LLM05 Improper output handling. Use structured outputs validated against schemas, parameterized queries through typed tools, and never execute raw model output.

    </details>

5. The customer requires EU residency. Name three components whose region you must check besides the database.

    <details><summary>Answer</summary>

    Model inference endpoints, telemetry and log destinations, vector indexes and backups. Also eval datasets, caches and any SaaS subprocessors.

    </details>

6. When is an emergency change appropriate?

    <details><summary>Answer</summary>

    Only to restore service or close an urgent security exposure. It follows the customer's emergency path, is documented afterward and is never used to ship features faster.

    </details>

7. What evidence should accompany a normal change request for a new agent version?

    <details><summary>Answer</summary>

    Description and risk assessment, eval results against the previous version, security scan and SBOM, deployment plan (for example a Terraform plan or Helm diff), rollback plan and the proposed window.

    </details>
