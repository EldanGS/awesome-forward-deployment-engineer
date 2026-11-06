# Domain 6: Reliability, Observability and Field Debugging

Weight: **10%** of the mock exam. Core question: *How do I know it is working, and fix it when I cannot see the box?*

Once a deployment is live, the customer measures you by how it behaves on a bad day. FDEs often own reliability for systems they cannot log in to: the cluster belongs to the customer, the network is behind a proxy you have never seen, and the only window is a screen share with an operator who has twenty minutes. This domain covers instrumenting systems so they explain themselves, running incidents calmly and debugging through other people's hands.

## Learning objectives

- [ ] Define service level indicators and objectives for an AI-backed workflow, including quality, not just uptime.
- [ ] Instrument services and agents with OpenTelemetry traces, metrics and structured logs, and route them through a collector.
- [ ] Capture LLM-specific telemetry (tokens, latency to first token, tool calls, cost, quality scores) and connect it to traces.
- [ ] Run an incident with clear roles, severity, customer communication and a timeline.
- [ ] Write a blameless postmortem with contributing factors and tracked actions.
- [ ] Debug a system you cannot access directly, using diagnostic bundles, scripted checks and disciplined hypotheses.
- [ ] Recognize the failure modes typical of enterprise networks and environments.
- [ ] Write a runbook that someone else can execute at 3 a.m.

## Core concepts

### Service level objectives for AI workflows

| SLI | Measures | Example SLO |
| --- | --- | --- |
| Availability | Requests that succeed (non-5xx, no timeout) | 99.5% of agent requests succeed over 28 days |
| Latency | Time to first token, end-to-end task time | 95% of chat responses start within 2 s; 90% of triage tasks finish within 30 s |
| Freshness | Age of the data the system reasons over | Supplier mart is less than 26 hours old 99% of the time |
| Quality | Share of sampled outputs that pass review or automated graders | At least 92% of sampled triage decisions graded correct each week |
| Escalation | Share of tasks handed to humans | Below 20% for the low-risk class |
| Cost | Spend per task or per day | Below $0.04 per triage, alert at 150% of budget |

Agree SLOs with the customer in writing. An **error budget** (the allowed failure) tells you when to stop shipping features and work on reliability.

### Signals and methods

| Signal | Use | Questions it answers |
| --- | --- | --- |
| Traces | Follow one request across services, model calls and tools | Where did this slow or wrong answer come from? |
| Metrics | Aggregates over time | Is it getting worse? Are we within SLO? |
| Logs | Discrete events with context | What exactly happened at this step? |
| Evaluations | Quality scores attached to traces | Is the system still right, not just up? |

Two checklists help when a dashboard is all you have. **RED** for request-driven services: rate, errors, duration. **USE** for resources: utilization, saturation, errors (CPU, memory, GPU, disk, network, connection pools).

### OpenTelemetry in practice

OpenTelemetry provides vendor-neutral APIs and SDKs, the OTLP wire protocol and a collector that receives, processes and exports telemetry to whatever backend the customer runs. That neutrality is exactly what an FDE needs: instrument once, export to Datadog at one customer, Grafana at another, Splunk at a third.

```python
from opentelemetry import trace

tracer = trace.get_tracer("triage-agent")


def triage(case):
    with tracer.start_as_current_span("triage_case") as span:
        span.set_attribute("case.id", case.id)
        span.set_attribute("case.type", case.type)
        with tracer.start_as_current_span("chat chat-default") as llm_span:
            llm_span.set_attribute("gen_ai.operation.name", "chat")
            llm_span.set_attribute("gen_ai.request.model", "chat-default")
            response = gateway.chat(model="chat-default", messages=build_messages(case))
            llm_span.set_attribute("gen_ai.usage.input_tokens", response.usage.prompt_tokens)
            llm_span.set_attribute("gen_ai.usage.output_tokens", response.usage.completion_tokens)
        return parse(response)
```

The `gen_ai.*` attributes follow the OpenTelemetry semantic conventions for generative AI, which most LLM observability tools understand. Never put raw prompts or outputs containing customer data into span attributes unless the customer has approved that telemetry destination; capture them, if at all, in a store inside their boundary.

A collector that receives OTLP, redacts a sensitive attribute and exports to the customer's backend:

```yaml
receivers:
  otlp:
    protocols:
      grpc: {}
      http: {}
processors:
  batch: {}
  attributes/redact:
    actions:
      - key: user.email
        action: hash
exporters:
  otlphttp:
    endpoint: https://otel.customer.internal:4318
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [attributes/redact, batch]
      exporters: [otlphttp]
```

### Structured logging

| Practice | Why |
| --- | --- |
| JSON logs with fixed keys (`ts`, `level`, `service`, `trace_id`, `event`) | Searchable in any log platform |
| Include `trace_id` and `span_id` | Jump from a log line to the full trace |
| Log events, not prose | `event=tool_call tool=late_purchase_orders duration_ms=412 rows=12` |
| Redact at the source | Secrets and personal data never reach the log pipeline |
| Version and config at startup | Every incident starts with "what was running?" |

### Incident response

| Severity | Definition (example) | Response |
| --- | --- | --- |
| SEV1 | Workflow down or producing harmful output for many users | Page immediately, incident commander assigned, customer updates every 30 minutes |
| SEV2 | Major degradation or a subset of users affected | Respond within an hour, updates every 2 hours |
| SEV3 | Minor issue with workaround | Next business day |

Roles, even if one person holds several: **incident commander** (coordinates, decides), **operations** (hands on keyboard), **communications** (customer and internal updates), **scribe** (timeline). The first decision is usually mitigation, not root cause: roll back, disable a feature flag, drop to a lower autonomy level or fail over to a fallback model. For agents, a kill switch that returns the workflow to human handling is part of the design, not an afterthought.

Customer updates follow a fixed shape: what is affected, what we know, what we are doing, when the next update comes. Say what you do not know.

### Blameless postmortems

A postmortem explains how the system and process allowed the failure, not who to blame. Sections: summary, impact (users, duration, data), timeline, detection (how and how fast), contributing factors, what went well, what was lucky, action items with owners and dates. Share it with the customer; a candid postmortem usually raises trust.

### Debugging without access

Field debugging is often done through someone else's keyboard. Prepare for it before the first incident.

| Technique | How |
| --- | --- |
| Diagnostics bundle | Ship a script or command (`app diag`) that collects versions, config with secrets redacted, health checks, recent logs, resource usage and connectivity tests into one archive the customer can review and send |
| Scripted checks | Give operators copy-paste commands with expected output, so a screen share takes minutes |
| Health and readiness endpoints with detail | `/healthz` for liveness, `/readyz` listing each dependency and its status |
| Feature flags and log levels changeable at runtime | Raise verbosity for one component without a redeploy |
| Reproduce outside | Rebuild the failing state locally with synthetic data shaped like theirs |
| Hypothesis log | Write each hypothesis, the test and the result; stops circular debugging across shifts |
| Bisect | Change one thing at a time; split the path in half (gateway reachable? model reachable? tool reachable?) |

### Failure modes of enterprise environments

| Symptom | Common cause | Check |
| --- | --- | --- |
| TLS errors to internal or external services | Corporate TLS-inspecting proxy with its own root CA | Is the customer CA in the container trust store? |
| Works on the VM, fails in the pod | Proxy variables (`HTTPS_PROXY`, `NO_PROXY`) not set in the pod, or a NetworkPolicy | Compare environment and policies |
| Intermittent timeouts on large responses | MTU mismatch on VPN or overlay network | Test with different payload sizes |
| Token or signature validation fails | Clock skew | Check NTP on nodes |
| Name resolution fails for some hosts | Split-horizon DNS | Resolve from inside the pod |
| 429 errors at peak hours | Gateway or provider rate limits, shared quota | Gateway metrics per key |
| Slow model responses at certain times | GPU contention from other tenants, or batch jobs | GPU utilization and queue depth |
| Answers suddenly worse | Model or prompt change, stale data, retrieval index not refreshed | Version diff, data freshness SLI, eval rerun |

### Runbooks

A runbook entry has: alert name, what it means, impact, first checks (copy-paste commands), mitigations in order of safety, escalation contacts and links to dashboards. Test it by having someone who did not write it follow it.

## Patterns and anti-patterns

| Pattern | Why it works |
| --- | --- |
| Instrument with OpenTelemetry from the first deployment | Telemetry follows the customer's backend choice |
| Quality SLO alongside availability SLO | Catches the "up but wrong" failures specific to AI |
| Kill switch to human handling | Fast, safe mitigation for agent misbehavior |
| Diagnostics bundle shipped with every release | Turns hour-long screen shares into minutes |
| Postmortems shared with the customer | Builds trust and makes action items stick |

| Anti-pattern | Consequence |
| --- | --- |
| Logging raw prompts with customer data to your own SaaS | Data leak and broken contract |
| Debugging by changing several things at once | Fixes that cannot be explained or repeated |
| Root-causing before mitigating | Longer outage for users |
| Alerts without runbooks | Pages that no one knows how to act on |
| Dashboards only the FDE understands | Customer cannot operate the system after handover |

## Reading list

- [Site Reliability Engineering book](https://sre.google/sre-book/table-of-contents/), especially [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/), [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/), [Managing Incidents](https://sre.google/sre-book/managing-incidents/) and [Postmortem Culture](https://sre.google/sre-book/postmortem-culture/).
- [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) and [Implementing SLOs](https://sre.google/workbook/implementing-slos/).
- [OpenTelemetry documentation](https://opentelemetry.io/docs/), the [Python guide](https://opentelemetry.io/docs/languages/python/), the [Collector](https://opentelemetry.io/docs/collector/) and the [generative AI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/).
- [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector), [open-telemetry/opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib), [open-telemetry/opentelemetry-demo](https://github.com/open-telemetry/opentelemetry-demo) and [open-telemetry/semantic-conventions](https://github.com/open-telemetry/semantic-conventions).
- LLM observability: [langfuse/langfuse](https://github.com/langfuse/langfuse) with the [Langfuse docs](https://langfuse.com/docs), [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix), [traceloop/openllmetry](https://github.com/traceloop/openllmetry).
- Backends: [prometheus/prometheus](https://github.com/prometheus/prometheus), [grafana/grafana](https://github.com/grafana/grafana), [grafana/loki](https://github.com/grafana/loki), [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger).
- Load testing: [grafana/k6](https://github.com/grafana/k6).
- Incidents: [PagerDuty Incident Response](https://response.pagerduty.com/), [Atlassian incident handbook](https://www.atlassian.com/incident-management/handbook), [Atlassian on postmortems](https://www.atlassian.com/incident-management/postmortem), [danluu/post-mortems](https://github.com/danluu/post-mortems), [upgundecha/howtheysre](https://github.com/upgundecha/howtheysre), [dastergon/awesome-sre](https://github.com/dastergon/awesome-sre).
- Debugging: [The USE Method](https://www.brendangregg.com/usemethod.html), [Linux performance](https://www.brendangregg.com/linuxperf.html) and [A debugging manifesto](https://jvns.ca/blog/2022/12/08/a-debugging-manifesto/).

## Free credentials

| Credential | Provider | Why it fits |
| --- | --- | --- |
| [Optimize AI Application Performance](https://academy.openai.com/public/courses/optimize-ai-application-performance-1k50h) | OpenAI Academy | Latency, cost and quality tuning |
| [AWS MLOps Demonstrated (microcredential)](https://skillbuilder.aws/learn/JWNE2TPE6J/aws-mlops-demonstrated/FV55WQPV8G) | AWS Skill Builder | Deploying, monitoring and debugging models on SageMaker AI |
| [Applied Skills: Deploy cloud-native apps using Azure Container Apps](https://learn.microsoft.com/en-us/credentials/applied-skills/deploy-cloud-native-apps-using-azure-container-apps/) | Microsoft Learn | Deploying and operating containerized services |

More options in the [Free AI Certifications Tracker](../free-certifications/README.md).

## Hands-on lab

**Lab 6: Instrument, break and fix the Lab 5 deployment without touching it.**

1. Add OpenTelemetry instrumentation to the agent, MCP server and API. Emit `gen_ai.*` attributes for model calls and spans for every tool call. Run a collector in the cluster exporting to Jaeger (traces) and Prometheus (metrics), and to Langfuse or Phoenix for LLM traces.
2. Define four SLOs (availability, latency, freshness, quality) and build one dashboard showing them with burn rate.
3. Write a diagnostics command that collects versions, redacted config, readiness of every dependency, recent error logs and DNS and TLS checks into a tarball.
4. Ask a peer to secretly inject three faults: for example a wrong `NO_PROXY` value, a NetworkPolicy blocking the MCP server and a stale mart that stops refreshing.
5. You may not run `kubectl` yourself. Debug only by asking your peer to run commands you write and by reading the diagnostics bundle. Keep a hypothesis log.
6. For each fault, write a runbook entry. For the worst one, write a blameless postmortem and a customer-facing incident update.

Deliverable: `lab-06/` with instrumentation changes, collector config, dashboard export, diagnostics script, hypothesis log, runbook and postmortem.

## Review questions

1. The agent is up and fast, but users say answers got worse this week. Which SLI should have caught it, and what do you check first?

    <details><summary>Answer</summary>

    A quality SLI from sampled grading or online evals. Check what changed: model or prompt versions through the gateway, data freshness of the sources the agent reads, and whether the retrieval index or marts refreshed. Rerun the eval suite against the current configuration.

    </details>

2. Why use OpenTelemetry rather than a vendor's proprietary agent?

    <details><summary>Answer</summary>

    Instrumentation is written once and the collector exports to whichever backend each customer runs. It avoids lock-in and avoids installing agents the customer's security team may reject.

    </details>

3. A SEV1 starts: the agent is approving refunds it should escalate. What is the first action?

    <details><summary>Answer</summary>

    Mitigate: trigger the kill switch or drop to a lower autonomy level so a human handles approvals, then communicate impact to the customer. Root cause analysis comes after the harm stops.

    </details>

4. Calls to an internal API fail with certificate errors from the pod but work from the operator's laptop. Likely cause?

    <details><summary>Answer</summary>

    The customer's corporate root CA (often for a TLS-inspecting proxy or internal PKI) is trusted on laptops but missing from the container's trust store. Mount the CA bundle into the image or pod.

    </details>

5. What goes into a diagnostics bundle, and what must stay out?

    <details><summary>Answer</summary>

    In: versions, redacted configuration, dependency readiness, recent logs, resource usage, DNS and TLS checks. Out: secrets, tokens and customer data. The customer should be able to inspect the bundle before sending it.

    </details>

6. What makes a postmortem blameless, and why share it with the customer?

    <details><summary>Answer</summary>

    It analyzes how systems and processes allowed the failure rather than assigning individual fault, so people report honestly. Sharing it shows candor, explains the fixes and keeps action items accountable, which usually increases trust.

    </details>

7. Why keep a written hypothesis log during field debugging?

    <details><summary>Answer</summary>

    It prevents retesting the same idea, lets others take over across shifts or time zones and enforces one change at a time, so the eventual fix is understood.

    </details>
