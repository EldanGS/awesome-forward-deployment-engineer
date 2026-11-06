# Domain 5: Production AI Agents on Customer Infrastructure

Weight: **15%** of the mock exam. Core question: *How does an agent run, safely and measurably, inside their network?*

The defining FDE assignment of the mid-2020s is putting an AI agent into a customer's real workflow: connected to their systems, running where their security team allows, measured against their outcome. That means choosing a deployment topology, serving or routing to models, designing tools the model can use reliably, exposing customer systems through the Model Context Protocol, evaluating before and after launch, and packaging all of it for Kubernetes, Terraform and sometimes networks with no internet at all.

## Learning objectives

- [ ] Choose a deployment topology (vendor API, cloud-hosted model in the customer's account, self-hosted in a VPC, on premises, air-gapped) from the customer's constraints.
- [ ] Size and serve open-weight models with vLLM, and use Ollama or llama.cpp for development and edge cases.
- [ ] Put an LLM gateway such as LiteLLM in front of all model traffic for routing, keys, budgets, fallbacks and logging.
- [ ] Decide between a deterministic workflow and an agent, and pick an agent framework on explicit criteria.
- [ ] Design tools that models call correctly, and expose customer systems as MCP servers with authentication and least privilege.
- [ ] Build an evaluation suite from real cases and use it as a release gate.
- [ ] Deploy the stack on Kubernetes with Helm and provision infrastructure with Terraform in a reviewable way.
- [ ] Package and update a deployment for an air-gapped environment.

## Core concepts

### Deployment topologies

| Topology | Model runs | Data leaves customer boundary? | Typical customer | Main FDE work |
| --- | --- | --- | --- | --- |
| A. Vendor SaaS API | Vendor's cloud | Yes, under contract and retention terms | Startups, mid-market, low-sensitivity data | Integration, evals, prompt and tool design |
| B. Cloud-hosted model in customer's account | Customer's cloud provider (for example Amazon Bedrock, Azure OpenAI, Vertex AI) | Stays in the customer's cloud tenancy and region | Enterprises standardized on one cloud | Private networking, IAM, quotas, regional availability |
| C. Self-hosted open-weight model in customer VPC | Customer's GPUs in their cloud | No | Regulated industries, cost-sensitive high volume | Serving, scaling, GPU capacity, upgrades |
| D. On premises | Customer data center | No | Manufacturing, healthcare, public sector | Hardware sizing, drivers, internal registries |
| E. Air-gapped | Isolated network, no internet | No, and nothing comes in except through a controlled transfer | Defense, critical infrastructure, classified work | Offline bundles, supply-chain verification, update process |

Decision rule: start from the customer's data classification and security policy, not from model preference. Then pick the most capable model that topology permits, and design so the topology can change later (the gateway pattern below makes that cheap).

### Serving open-weight models

| Server | Use for | Key features |
| --- | --- | --- |
| vLLM | Production GPU serving | Paged attention for KV cache efficiency, continuous batching, tensor parallelism, OpenAI-compatible API |
| Ollama | Developer laptops, demos, small edge boxes | One-command model pulls, simple REST API, CPU and GPU |
| llama.cpp | CPU or constrained hardware, quantized models | GGUF quantization, minimal dependencies, server mode |

GPU memory sizing, as a first approximation:

```text
weights_GB   ~ parameters (billions) x bytes per parameter
               FP16/BF16 = 2 bytes, 8-bit = 1 byte, 4-bit ~ 0.5-0.6 bytes
kv_cache_GB  grows with context length x concurrent sequences x layers x hidden size
total_GB     ~ weights + KV cache + runtime overhead (10-20%)

Example: 70B model in BF16  ~ 140 GB weights -> multiple 80 GB GPUs with tensor parallelism
         70B model at 4-bit ~ 35-42 GB weights -> one 80 GB GPU with room for KV cache
          8B model in BF16  ~ 16 GB weights   -> one 24-48 GB GPU
```

Always benchmark with the customer's real prompt lengths and concurrency. Long retrieval contexts, not parameter count, are often what exhausts memory.

### The LLM gateway

Route every model call through one gateway. It gives a single OpenAI-compatible endpoint for all apps, per-team virtual keys and budgets, fallbacks across providers or deployments, central logging and one place to change models.

```yaml
# litellm config.yaml
model_list:
  - model_name: chat-default
    litellm_params:
      model: hosted_vllm/llama-3.1-8b-instruct
      api_base: http://vllm.inference.svc.cluster.local:8000/v1
  - model_name: chat-large
    litellm_params:
      model: azure/large-model-deployment
      api_base: os.environ/AZURE_API_BASE
      api_key: os.environ/AZURE_API_KEY

router_settings:
  fallbacks: [{"chat-default": ["chat-large"]}]

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

Applications ask for `chat-default`, never for a vendor model name. Swapping a model becomes a gateway change plus an eval run, not a code change in every service. In an air-gapped topology, the fallback list simply contains only local deployments.

### Workflow or agent?

| Use a deterministic workflow when | Use an agent when |
| --- | --- |
| Steps are known and stable | The path depends on what the model finds along the way |
| Errors are expensive and must be explainable step by step | Tasks are open-ended and vary case to case |
| Latency and cost must be predictable | Some variance in cost and latency is acceptable |
| An LLM is needed only for one step (classify, extract, draft) | The model needs to choose among many tools iteratively |

Most production systems are hybrids: a workflow that calls an LLM at specific steps, with a bounded agent loop where flexibility pays off. Add autonomy one step at a time and only when evals show it helps.

### Choosing an agent framework

| Framework | Strength | Consider when |
| --- | --- | --- |
| Plain SDK calls with a small loop | Full control, fewest dependencies | The agent is simple or the environment restricts packages |
| OpenAI Agents SDK | Handoffs, guardrails, tracing built in | OpenAI-compatible models, multi-agent handoffs |
| Claude Agent SDK | The harness behind Claude Code: tools, subagents, permissions, context management | File and command heavy agents, long-running tasks |
| LangGraph | Explicit state graphs, checkpoints, human-in-the-loop interrupts | Complex branching workflows that need durable state |
| Pydantic AI | Typed inputs and outputs, dependency injection, model-agnostic | Python teams that want strong typing and testability |
| Google ADK | Multi-agent composition, Google Cloud integration | Customers on Google Cloud |
| smolagents | Minimal, code-acting agents | Experiments and lightweight agents |

Selection criteria: works with the model topology you are allowed, supports the customer's language and packaging constraints, has tracing that fits your observability stack, supports human approval steps and can be debugged by the customer's engineers after you leave.

### Designing tools

Models call tools based on names, descriptions and schemas. Treat tools as an interface for a new colleague who reads only the docstring.

| Principle | Example |
| --- | --- |
| Few, high-level tools beat many low-level ones | `find_late_shipments(supplier, since)` rather than raw SQL access |
| Clear names and descriptions with when-to-use guidance | "Use this to look up a purchase order by its ID. Do not use for searching by supplier." |
| Typed, constrained parameters | Enums for status, date formats stated, limits on page size |
| Responses sized for context | Return the fields needed and a summary, with pagination, not 10,000 rows |
| Actionable errors | "Supplier not found. Did you mean ACME-EU or ACME-US?" |
| Separate read and write tools | Write tools create intents that require approval (see Domain 4) |
| Idempotency keys on writes | Retries do not duplicate actions |

### The Model Context Protocol

MCP standardizes how AI applications (clients) connect to tools, resources and prompts exposed by servers. For an FDE it is the cleanest way to give an agent access to customer systems: build one MCP server per system or domain, and any compliant client can use it.

| Element | Meaning |
| --- | --- |
| Tools | Functions the model can call |
| Resources | Data the application can read into context |
| Prompts | Reusable prompt templates |
| Transports | `stdio` for local subprocesses; Streamable HTTP for remote servers |
| Authorization | OAuth-based authorization for HTTP transports, so the server knows which user is calling |

A minimal server exposing a read tool over the official Python SDK (version 2 naming; version 1 calls the class `FastMCP` under `mcp.server.fastmcp`):

```python
from mcp.server.mcpserver import MCPServer

mcp = MCPServer("supplier-data")


@mcp.tool()
def late_purchase_orders(supplier_id: str, days: int = 30) -> list[dict]:
    """List purchase orders for one supplier that were received late in the last N days.

    Use for questions about a specific supplier's delivery performance.
    """
    if not 1 <= days <= 365:
        raise ValueError("days must be between 1 and 365")
    return repo.late_orders(supplier_id=supplier_id, days=days, limit=50)


if __name__ == "__main__":
    mcp.run(transport="streamable-http", host="0.0.0.0", port=8080)
```

Field rules for MCP in customer environments: authenticate every remote server and pass the end user's identity through so source-system permissions apply; scope each server to the minimum data and actions; log every tool call with user, arguments and result size; pin and review third-party servers like any other dependency; and never expose a server to the internet that was written for local `stdio` use.

### Evaluation as a release gate

Evals turn "it seems good" into evidence the customer's risk team will accept.

1. **Collect cases** from shadow mode and real tickets: inputs, the correct outcome and why. Start with 50 to 200 and grow continuously.
2. **Define graders** per criterion: exact match or code checks where possible (correct tool called, correct ID returned), rubric-based LLM judges where necessary, calibrated against human labels.
3. **Track slices**: performance by case type, language, customer segment and difficulty, not just one average.
4. **Gate releases**: any change to prompt, model, tool or retrieval reruns the suite in CI and blocks regressions beyond a set threshold.
5. **Monitor online**: sample production traces for human review, track user corrections and escalation rates, and feed failures back into the case set.

```yaml
# promptfooconfig.yaml (sketch)
providers:
  - id: openai:chat:chat-default
    config:
      apiBaseUrl: http://litellm.gateway.svc:4000/v1
prompts: [file://prompts/triage.txt]
tests:
  - vars: {email: file://cases/delay_notice_01.txt}
    assert:
      - type: is-json
      - type: javascript
        value: JSON.parse(output).reason === "carrier_capacity"
      - type: llm-rubric
        value: The summary names the new delivery date and does not invent one.
```

### Kubernetes and Terraform in someone else's account

| Concern | Practice |
| --- | --- |
| Namespaces and quotas | One namespace per component group; resource quotas agreed with the platform team |
| GPU scheduling | Dedicated GPU node pool, taints and tolerations, `nvidia.com/gpu` resource requests |
| Network | Default-deny NetworkPolicy; explicit egress only to the gateway, model servers and approved systems |
| Secrets | External Secrets Operator or the customer's vault, never values in manifests |
| Packaging | Helm chart with a values file per environment; images by digest, not `latest` |
| Delivery | GitOps (for example Argo CD) where the customer runs it; otherwise a documented `helm upgrade` procedure |
| Infrastructure | Terraform modules, remote state in the customer's backend, every `plan` reviewed by the customer before `apply` |

A vLLM deployment fragment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm
  namespace: inference
spec:
  replicas: 1
  selector:
    matchLabels: {app: vllm}
  template:
    metadata:
      labels: {app: vllm}
    spec:
      tolerations:
        - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
      containers:
        - name: vllm
          image: registry.customer.internal/vllm/vllm-openai@sha256:<digest>
          args: ["--model", "/models/llama-3.1-8b-instruct", "--served-model-name", "llama-3.1-8b-instruct"]
          ports: [{containerPort: 8000}]
          resources:
            limits: {nvidia.com/gpu: 1}
          volumeMounts: [{name: models, mountPath: /models, readOnly: true}]
      volumes:
        - name: models
          persistentVolumeClaim: {claimName: model-weights}
```

And a default-deny egress policy for the agent namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: agent-egress
  namespace: agents
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: gateway}
    - to:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: kube-system}
      ports: [{protocol: UDP, port: 53}]
```

### Air-gapped deployments

| Step | Practice |
| --- | --- |
| Bundle | Package images, Helm charts, model weights, Python wheels and docs into one versioned bundle (tools such as Zarf exist for this) |
| Verify | Generate an SBOM, scan images, sign artifacts and publish checksums the customer verifies on the inside |
| Transfer | Use the customer's approved transfer process (data diode, scanned media); expect days of lead time |
| Host | Push into the customer's internal registry (for example Harbor) and artifact stores |
| Run | No phone-home telemetry, no license servers on the internet, no runtime downloads (disable model hub fetches) |
| Update | A predictable release cadence, delta bundles, and a rollback bundle always staged |
| Support | Debug through logs and diagnostics bundles the customer exports (see Domain 6) |

Test the bundle on a machine with networking disabled before you ship it. The first hidden internet dependency is always found the hard way otherwise.

### Autonomy levels

| Level | Agent does | Human does | Use when |
| --- | --- | --- | --- |
| 0. Shadow | Recommends, nothing executes | Decides and acts as before | Building eval data and trust |
| 1. Draft | Prepares actions | Approves each one | Early production |
| 2. Supervised | Executes low-risk classes automatically | Approves the rest, reviews samples | Evals show stable accuracy on the low-risk class |
| 3. Autonomous with audit | Executes within policy | Reviews exceptions and audits | Mature, well-monitored, reversible actions |

Move up a level only with evidence from evals and monitoring, and agree the criteria with the customer in advance.

## Patterns and anti-patterns

| Pattern | Why it works |
| --- | --- |
| Gateway in front of every model call | Model swaps, budgets and logging in one place |
| Tools built on the ontology or semantic layer | Agents reason over business objects with built-in permissions |
| Evals from real shadow-mode cases | Measures what the customer cares about, not benchmark trivia |
| Write tools that create approvable intents | Safe path from Level 1 to Level 3 autonomy |
| Images by digest, charts versioned, Terraform plans reviewed | Reproducible, auditable deployments the customer trusts |

| Anti-pattern | Consequence |
| --- | --- |
| Hard-coded vendor model names across services | Every model change is a multi-repo migration |
| One giant "run SQL" tool | Unpredictable queries, permission bypass, data leaks |
| Launching on vibes without an eval suite | Regressions reach users; no evidence for the risk committee |
| `latest` image tags in customer clusters | Unreproducible incidents |
| Hidden internet dependencies in an air-gapped bundle | Failed install on site and a lost week |
| Agent credentials with broad service-account access | Any prompt injection becomes a full compromise |

## Reading list

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) and [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic).
- [A practical guide to building agents (OpenAI)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf).
- [Model Context Protocol](https://modelcontextprotocol.io/) with the [specification](https://modelcontextprotocol.io/specification), [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk), [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) and [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector).
- [vllm-project/vllm](https://github.com/vllm-project/vllm) and the [vLLM docs](https://docs.vllm.ai/); [ollama/ollama](https://github.com/ollama/ollama) with the [Ollama docs](https://docs.ollama.com/); [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp).
- [BerriAI/litellm](https://github.com/BerriAI/litellm) and the [LiteLLM proxy quick start](https://docs.litellm.ai/docs/proxy/quick_start).
- Agent frameworks: [openai/openai-agents-python](https://github.com/openai/openai-agents-python), [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python), [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) with the [LangGraph docs](https://docs.langchain.com/oss/python/langgraph/overview), [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai), [google/adk-python](https://github.com/google/adk-python), [huggingface/smolagents](https://github.com/huggingface/smolagents).
- [Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview): tool schemas and the tool-call loop.
- Evals: [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo), [UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai), [confident-ai/deepeval](https://github.com/confident-ai/deepeval), [openai/evals](https://github.com/openai/evals) and [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/).
- Platform: [Kubernetes docs](https://kubernetes.io/docs/home/), [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/), [helm/helm](https://github.com/helm/helm), [argoproj/argo-cd](https://github.com/argoproj/argo-cd), [external-secrets/external-secrets](https://github.com/external-secrets/external-secrets), [Terraform docs](https://developer.hashicorp.com/terraform/docs) and [Terraform state](https://developer.hashicorp.com/terraform/language/state).
- Local and edge clusters: [kubernetes-sigs/kind](https://github.com/kubernetes-sigs/kind), [k3s-io/k3s](https://github.com/k3s-io/k3s), [rancher/rke2](https://github.com/rancher/rke2).
- Air-gapped: [zarf-dev/zarf](https://github.com/zarf-dev/zarf) with the [Zarf docs](https://docs.zarf.dev/), [goharbor/harbor](https://github.com/goharbor/harbor), [anchore/syft](https://github.com/anchore/syft), [sigstore/cosign](https://github.com/sigstore/cosign).

## Free credentials

| Credential | Provider | Why it fits |
| --- | --- | --- |
| [Building with the Claude API](https://academy.claude.com/courses/building-with-the-claude-api) | Anthropic Academy | Tool use, structured outputs, agents |
| [Introduction to Model Context Protocol](https://academy.claude.com/courses/introduction-to-model-context-protocol) and [MCP: Advanced Topics](https://academy.claude.com/courses/model-context-protocol-advanced-topics) | Anthropic Academy | Building and securing MCP servers |
| [Agents and Workflows](https://academy.openai.com/public/courses/agents-and-workflows-y0qoc) | OpenAI Academy | When to use an agent versus a workflow |
| [Applied Skills: Develop an agent with integrated tools](https://learn.microsoft.com/en-us/credentials/applied-skills/develop-an-agent-with-integrated-tools/) | Microsoft Learn | Tool-using agents assessed in a live lab |
| [AWS Agentic AI Demonstrated (microcredential)](https://skillbuilder.aws/learn/GTGKXBWUGU/aws-agentic-ai-demonstrated/SJK9ZKVCYU) | AWS Skill Builder | Agents on Bedrock AgentCore, assessed in a live AWS account |

More options in the [Free AI Certifications Tracker](../free-certifications/README.md).

## Hands-on lab

**Lab 5: Deploy a supplier-performance agent into a locked-down cluster.**

Runs on a laptop with 16 GB of RAM using a small model on CPU; use a GPU and vLLM if you have one.

1. Create a local cluster with kind or k3s. Create namespaces `inference`, `gateway`, `tools` and `agents`.
2. Deploy a model server in `inference`: Ollama with a small instruct model on CPU, or vLLM on a GPU. Pin the image by digest.
3. Deploy LiteLLM in `gateway` with a `chat-default` alias pointing at your model server and a virtual key for the agent.
4. Build an MCP server in `tools` that exposes three read tools over the Lab 3 marts (`get_supplier`, `late_purchase_orders`, `supplier_on_time_rate`) and one write tool (`request_expedite`) that only creates an intent row.
5. Build the agent in `agents` with a framework of your choice. It answers questions such as "which suppliers got worse this quarter and why?" and may propose expedites.
6. Apply a default-deny egress NetworkPolicy to `agents` that allows only DNS, the gateway and the MCP server. Prove that `curl` to an external site fails from the agent pod.
7. Write 40 evaluation cases (questions, expected tool calls, expected facts) and run them with promptfoo or Inspect through the gateway. Record pass rate by slice.
8. Package the deployment as a Helm chart, and write a Terraform configuration (Kubernetes and Helm providers) that creates namespaces and installs the chart. Run `terraform plan` and save the output as if for customer review.
9. Bonus: build an offline bundle (images, chart, model weights, checksums) and install it on a cluster with egress fully blocked.

Deliverable: `lab-05/` with the chart, Terraform, MCP server, agent, eval suite and results, plus `architecture.md` with a diagram and the topology decision.

## Review questions

1. A hospital will not allow patient data to leave its cloud tenancy but is standardized on one hyperscaler. Which topology is the default starting point?

    <details><summary>Answer</summary>

    Topology B: a cloud-hosted model in the customer's own account and region, reached through private networking. It keeps data in the tenancy without the cost of operating GPUs. Move to self-hosted only if required models or policy rule it out.

    </details>

2. Why should applications call `chat-default` through a gateway instead of a vendor model name?

    <details><summary>Answer</summary>

    It decouples apps from models. Swapping, upgrading or falling back between models becomes a gateway change validated by evals, with central budgets, keys and logs, instead of code changes in every service.

    </details>

3. A 70B-parameter model must run on one 80 GB GPU. What do you need to do?

    <details><summary>Answer</summary>

    Quantize, for example to 4-bit, which brings weights to roughly 35 to 42 GB and leaves room for KV cache. In BF16 the weights alone are about 140 GB and would need tensor parallelism across several GPUs. Benchmark with real context lengths and concurrency.

    </details>

4. What is wrong with giving an agent a single `run_sql` tool over the warehouse?

    <details><summary>Answer</summary>

    It invites unpredictable and expensive queries, bypasses row-level permissions unless carefully constrained, returns oversized results and widens the blast radius of prompt injection. High-level, typed, permissioned tools are safer and more reliable.

    </details>

5. How should a remote MCP server in a customer environment handle identity?

    <details><summary>Answer</summary>

    Require authentication (OAuth-based authorization for HTTP transports), carry the end user's identity through to source systems so their permissions apply, scope the server to minimum data and actions, and log every tool call with user and arguments.

    </details>

6. When is it acceptable to move an agent from "draft" to "supervised" autonomy?

    <details><summary>Answer</summary>

    When evals and production monitoring show stable, agreed accuracy on a defined low-risk class of actions, the actions are reversible or bounded, and the customer has signed off on the criteria in advance. Higher-risk classes stay at human approval.

    </details>

7. Name three things that commonly break an air-gapped install.

    <details><summary>Answer</summary>

    Runtime downloads (model hub fetches, package installs), telemetry or license checks that call the internet, and images referenced by tag from public registries instead of the internal registry. Test the bundle with networking disabled.

    </details>

8. What should happen in CI when someone changes the agent's system prompt?

    <details><summary>Answer</summary>

    The evaluation suite reruns through the same gateway and model, results are compared by slice against the last release, and the change is blocked if any agreed threshold regresses.

    </details>
