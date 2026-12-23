# Awesome Forward Deployment Engineer [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<!--lint disable awesome-git-repo-age-->

> A curated list of guides, repositories, tools, interview prep and certifications for **Forward Deployed Engineers (FDEs)**: software engineers who embed with customers, decompose messy problems, integrate their data, and ship production software and AI agents on the customer's infrastructure.

Popularized at Palantir and now hired by OpenAI, Anthropic, Scale AI, Sierra, Ramp, Google and many AI startups, the FDE role mixes full-stack engineering, data engineering, deployment and consulting. This list collects the best free material to learn it, plus a complete **certification prep course**.

**Start here:**

- [Forward Deployed Engineer Certification Prep Course](course/README.md) - 9 domains, hands-on labs, review questions, 60-question mock exam and a simulated customer deployment capstone.
- [Free and paid certifications](certifications.md) - Free credentials, paid certificate programs and the Palantir, Kubernetes, cloud, data platform and AI certifications worth holding as an FDE, with exam facts.
- [Free AI Certifications Tracker](free-certifications/README.md) - 132 free credentials from FAANG, Big Tech and frontier AI labs, ordered as a study path for this role, with checkboxes to track your progress.

## Contents

- [Understand the Role](#understand-the-role)
  - [Essays](#essays)
  - [Roadmaps and Handbooks](#roadmaps-and-handbooks)
  - [Companies Hiring FDEs](#companies-hiring-fdes)
- [Free Courses from Top AI Companies](#free-courses-from-top-ai-companies)
  - [Google, DeepMind and Kaggle](#google-deepmind-and-kaggle)
  - [Meta](#meta)
  - [Amazon and AWS](#amazon-and-aws)
  - [Apple](#apple)
  - [Netflix](#netflix)
  - [Microsoft](#microsoft)
  - [NVIDIA](#nvidia)
  - [OpenAI](#openai)
  - [Anthropic](#anthropic)
  - [IBM](#ibm)
  - [Oracle](#oracle)
  - [Salesforce](#salesforce)
- [Palantir Foundry and AIP](#palantir-foundry-and-aip)
- [Data Engineering and Integration](#data-engineering-and-integration)
  - [Learning](#learning)
  - [Ingestion and Transformation](#ingestion-and-transformation)
  - [Orchestration](#orchestration)
  - [Query Engines](#query-engines)
- [Rapid Prototyping](#rapid-prototyping)
- [Production AI Agents](#production-ai-agents)
  - [Design Guides](#design-guides)
  - [Frameworks and SDKs](#frameworks-and-sdks)
  - [Model Context Protocol](#model-context-protocol)
  - [Durable Workflows](#durable-workflows)
  - [Model Serving and Gateways](#model-serving-and-gateways)
- [Deployment on Customer Infrastructure](#deployment-on-customer-infrastructure)
- [Security and Identity](#security-and-identity)
- [Observability and Incident Response](#observability-and-incident-response)
- [Customer Skills and Writing](#customer-skills-and-writing)
- [Interview Preparation](#interview-preparation)
  - [FDE and Decomposition](#fde-and-decomposition)
  - [Coding](#coding)
  - [System Design and Behavioral](#system-design-and-behavioral)
- [AI Engineering Learning](#ai-engineering-learning)
- [Cloud Samples](#cloud-samples)
- [Related Awesome Lists](#related-awesome-lists)

## Understand the Role

### Essays

- [A Day in the Life of a Palantir Forward Deployed Software Engineer](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1) - First-hand account of the original FDE role at Palantir.
- [Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87) - Palantir explains product developers versus forward deployed Deltas.
- [Who Wants to be a Delta?](https://blog.palantir.com/who-wants-to-be-a-delta-8d2ea948035) - Palantir on the mindset and skills of forward deployed engineers.
- [Trading Margin for Moat](https://a16z.com/services-led-growth/) - Andreessen Horowitz on why the FDE became the hottest job in AI startups.
- [What are Forward Deployed Engineers?](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers) - The Pragmatic Engineer's deep dive into the role, pay and companies hiring $.
- [Forward Deployed Engineers by Marty Cagan](https://www.svpg.com/forward-deployed-engineers/) - SVPG on how FDEs fit with product teams.
- [Understanding Forward Deployed Engineering](https://www.barry.ooo/posts/fde-culture) - Hex CEO Barry McCardel on FDE culture and when it works.
- [WTF is a forward deployed engineer?](https://posthog.com/blog/forward-deployed-engineer) - PostHog's plain-language explanation of the role.
- [Forward Deployed Engineering at Vannevar Labs](https://vannevarlabs.com/blog/2024/08/29/forward-deployed-engineering) - How a defense tech company runs forward deployed engineering.
- [Forward Deployed Engineers and the future of software engineering](https://latent.space/p/forward-deployed-engineers-aiewf) - Latent Space conversation on FDEs in the AI era.
- [The Dirty Secret of Forward Deployed Engineering](https://ai.engineer/talks/the-dirty-secret-of-forward-deployed-engineering) - AI Engineer conference talk on what the job is really like.
- [Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir) - Nabeel Qureshi's essay on Palantir's forward deployed culture.

### Roadmaps and Handbooks

- [Awesome FDE Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap) - Roadmap covering AI agents, enterprise data architecture, and consulting skills for aspiring FDEs.
- [Forward Deployed Engineer Roadmap (Amit Shekhar)](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap) - Step-by-step FDE roadmap with a companion blog post for each topic.
- [Forward Deployed Engineer Roadmap (thecoder8890)](https://github.com/thecoder8890/forward-deployed-engineer-roadmap) - Practical roadmap spanning coding, systems design, customer problem solving, and deployment.
- [Awesome FDE Resources](https://github.com/global-fde/awesome-fde-resources) - Curated FDE resources, tools, practices, case studies, and job opportunities.
- [Awesome FDE](https://github.com/libaice/Awesome-FDE) - Curated list of FDE resources, hiring companies, and core skills.
- [AI Engineer Notebooks](https://github.com/calmrocks/ai-engineer-notebooks) - Framework-free Colab notebooks covering the AI engineer and FDE skill set, from tool calling and RAG to evals and customer craft.
- [Forward Deployed Engineer Full Course](https://github.com/adityatandon15/Forward-Deployed-Engineer-Full-Course) - Notes and code from the CoderArmy Forward Deployed Engineer course series.
- [FDEBook](https://github.com/FDEInfra/FDEBook) - OpenFDE knowledge hub and community handbook for forward deployed engineers.
- [The FDE Handbook](https://github.com/RichardXu001/the-fde-handbook) - Open-source playbook on delivering enterprise AI as an FDE (Chinese and English).
- [FDE Guidance Book](https://github.com/xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer) - Popular beginner guide to the FDE role (in Chinese).
- [Forward Deployed Engineering Guide](https://github.com/yeasy/forward_deployed_engineering_guide) - Best-practice guide to forward deployed engineering (in Chinese).
- [FDE Dispatch Data Hub](https://fdedispatch.com/fde-data/) - Monthly CC BY 4.0 datasets on forward deployed engineer skills, pay, locations, and job titles across public job boards.

### Companies Hiring FDEs

- [Palantir careers](https://www.palantir.com/careers/) - The company that defined the forward deployed software engineer role.
- [OpenAI careers](https://openai.com/careers/search/) - Forward deployed engineering roles on OpenAI's go-to-market and deployment teams.
- [Anthropic careers](https://www.anthropic.com/careers) - Forward deployed and applied AI engineering roles.
- [Scale AI careers](https://scale.com/careers) - Forward deployed roles building data and AI solutions for enterprises and government.
- [Sierra jobs](https://sierra.ai/jobs) - Agent engineering roles building customer-facing AI agents.
- [Ramp careers](https://ramp.com/careers) - Fintech hiring forward deployed engineers for customer automation.

## Free Courses from Top AI Companies

Free courses, learning paths and official tutorials from FAANG, Big Tech and the frontier AI labs only. Items marked *Free badge* or *Free certificate* award a credential at no cost; the rest are free to learn. Paid programs are in [certifications](certifications.md#paid-certificate-programs).

### Google, DeepMind and Kaggle

- [Google Skills catalog](https://www.skills.google/catalog) - Google's renamed Cloud Skills Boost catalog of on-demand courses, labs, learning paths, and skill badges, with many AI items free to start. Free badge.
- [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) - Interactive self-paced introduction to core ML concepts such as regression, classification, embeddings, and LLM basics with visualizations and exercises.
- [Introduction to Machine Learning Problem Framing](https://developers.google.com/machine-learning/problem-framing) - Short course on deciding whether a problem needs ML and translating a business need into a well-defined ML task.
- [Beginner: Introduction to Generative AI learning path](https://www.skills.google/paths/118) - Free microlearning path covering generative AI, LLMs, and responsible AI fundamentals on Google Skills. Free badge.
- [Introduction to Large Language Models](https://www.skills.google/course_templates/539) - Short course explaining what LLMs are, where they fit, and how prompt tuning improves their output. Free badge.
- [Vector Search and Embeddings](https://www.skills.google/course_templates/939) - Hands-on look at embeddings, semantic and hybrid search, and retrieval-augmented generation using Google's vector search service. Free badge.
- [Build Your First Agent with Agent Development Kit (ADK)](https://www.skills.google/course_templates/1563) - Introductory hands-on course that sets up an ADK environment and builds agents in Python and YAML. Free badge.
- [Build intelligent agents with Agent Development Kit (ADK)](https://www.skills.google/course_templates/1382) - Longer intermediate course pairing ADK concepts with labs on tools, multi-agent patterns, and deployment (page returned 403 to automated checks due to rate limiting). Free badge.
- [Build Agent Skills with Google](https://www.skills.google/course_templates/1832) - Intermediate course on building reusable agent skills across ADK and Google's agent tooling. Free badge.
- [Responsible AI: Applying AI Principles with Google Cloud](https://www.skills.google/course_templates/388) - Explains how Google operationalizes responsible AI and offers a framework teams can adapt for their own governance. Free badge.
- [Google Cloud Machine Learning & AI training hub](https://cloud.google.com/learn/training/machinelearning-ai) - Landing page that maps Google Cloud AI and ML courses and paths by role and experience level.
- [Gemini API Cookbook](https://github.com/google-gemini/cookbook) - Official notebooks and guides demonstrating Gemini API features such as function calling, grounding, and multimodal input.
- [Generative AI on Google Cloud samples](https://github.com/GoogleCloudPlatform/generative-ai) - Large official repository of notebooks and sample apps for RAG, agents, evaluation, and Gemini on Google Cloud.
- [Agent Development Kit documentation](https://adk.dev/) - Official docs and tutorials for Google's open-source ADK framework, now hosted at adk.dev.
- [5-Day Gen AI Intensive Course with Google](https://www.kaggle.com/learn-guide/5-day-genai) - Self-paced version of Google's intensive on foundation models, prompting, embeddings, agents, and MLOps for gen AI with codelabs and whitepapers.
- [5-Day AI Agents Intensive Course with Google](https://www.kaggle.com/learn-guide/5-day-agents) - Self-paced intensive on agent architecture, tools, memory, evaluation, and production deployment with hands-on labs.

### Meta

- [Llama Cookbook](https://github.com/meta-llama/llama-cookbook) - Meta's official recipes for inference, fine-tuning, RAG, and end-to-end use cases with Llama models.
- [Meta AI developer hub (Llama docs)](https://dev.meta.ai/) - Meta's developer portal for Llama models and tools, which the former llama.com docs now redirect to.

### Amazon and AWS

- [AWS Skill Builder](https://skillbuilder.aws/) - AWS's learning platform with a large free tier of digital courses, learning plans, and free microcredential labs. Free badge.
- [AWS AI courses and training hub](https://aws.amazon.com/ai/learn/) - Entry point to AWS's AI and generative AI training by role, including free Skill Builder content.
- [MLU-Explain](https://mlu-explain.github.io/) - Interactive visual essays from Machine Learning University that explain core ML concepts.
- [AWS Educate](https://aws.amazon.com/education/awseducate/) - Free self-paced cloud and AI learning for students and newcomers, including labs and earnable badges. Free badge.
- [Amazon Bedrock Workshop](https://github.com/aws-samples/amazon-bedrock-workshop) - Official hands-on workshop notebooks covering prompting, RAG, agents, and model customization with Amazon Bedrock.
- [Amazon Bedrock AgentCore samples](https://github.com/awslabs/agentcore-samples) - Official samples for taking agents to production with AgentCore runtime, gateway, memory, and identity (repo renamed from amazon-bedrock-agentcore-samples).

### Apple

- [Apple Developer: AI & Machine Learning](https://developer.apple.com/machine-learning/) - Apple's hub for on-device ML frameworks, tools, models, and WWDC sessions.

### Netflix

- [Metaflow tutorials](https://docs.metaflow.org/getting-started/tutorials) - Official tutorials for Netflix's open-source framework for building and operating ML and AI workflows.

### Microsoft

- [Microsoft Learn training](https://learn.microsoft.com/en-us/training/) - Microsoft's free catalog of modules, learning paths, and career paths with sandbox labs. Free badge.
- [Microsoft Learn AI learning hub](https://learn.microsoft.com/en-us/ai/) - Curated AI learning journeys for building and deploying AI apps and agents on Microsoft platforms.
- [Training for AI engineers (career path)](https://learn.microsoft.com/en-us/training/career-paths/ai-engineer) - Role-based collection of Learn paths for designing and implementing AI solutions on Azure. Free badge.
- [Get started with AI applications and agents on Azure](https://learn.microsoft.com/en-us/training/paths/get-started-ai-apps-agents/) - Introductory Learn path on building AI apps and agents with Azure and Microsoft Foundry. Free badge.
- [Develop generative AI apps on Microsoft Foundry](https://learn.microsoft.com/en-us/training/paths/develop-generative-ai-apps/) - Learn path covering prompt flows, RAG, fine-tuning, and evaluation of gen AI apps in Microsoft Foundry. Free badge.
- [Develop AI Agents on Azure](https://learn.microsoft.com/en-us/training/paths/develop-ai-agents-azure/) - Learn path on building, extending, and orchestrating AI agents with Foundry Agent Service and SDKs. Free badge.
- [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) - Twenty-one lesson course on building generative AI applications, from prompting to RAG and agents.
- [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) - Lesson series on agent design patterns, tool use, multi-agent systems, and production concerns.
- [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners) - Open curriculum on Model Context Protocol fundamentals with multi-language server and client examples.

### NVIDIA

- [NVIDIA DLI self-paced training](https://www.nvidia.com/en-us/training/self-paced-courses/) - Catalog of NVIDIA Deep Learning Institute online courses, including a set of free introductory ones.
- [AI Learning Essentials](https://www.nvidia.com/en-us/learn/ai-learning-essentials/) - NVIDIA's curated starting point of free AI courses, tutorials, and resources by skill level.
- [Generative AI Explained (DLI)](https://learn.nvidia.com/courses/course-detail?course_id=course-v1:DLI+S-FX-07+V1) - Free no-code DLI course on how generative AI works, its applications, and its challenges (detail page is JS-rendered).

### OpenAI

- [OpenAI Academy](https://academy.openai.com/) - OpenAI's free learning hub with courses, livestreams, and community clubs on using and building with AI. Free certificate.
- [OpenAI Academy courses](https://academy.openai.com/pages/courses) - Course catalog including Build with AI (Codex and the OpenAI API) and pathway courses that award completion certificates. Free certificate.
- [OpenAI Cookbook](https://developers.openai.com/cookbook) - Official example code and guides for common OpenAI API tasks, now hosted on developers.openai.com.
- [OpenAI API documentation](https://developers.openai.com/api/docs) - Official guides for the OpenAI platform covering models, tools, agents, and evaluation.

### Anthropic

- [Claude Academy](https://academy.claude.com/) - Anthropic's renamed learning hub for working and building with Claude, hosting AI Fluency and capabilities courses. Free certificate.
- [Anthropic courses catalog (Skilljar)](https://anthropic.skilljar.com/) - Full catalog of free Anthropic courses on Claude, Claude Code, the API, MCP, and agents with completion certificates. Free certificate.
- [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api) - Developer course on the Claude API covering prompting, tool use, RAG, and agent patterns. Free certificate.
- [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol) - Hands-on course on building MCP servers and clients that expose tools, resources, and prompts. Free certificate.
- [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) - Practical course on using Claude Code for agentic software development workflows. Free certificate.
- [Introduction to agent skills](https://anthropic.skilljar.com/introduction-to-agent-skills) - Short course on packaging reusable instructions and scripts as agent skills for Claude. Free certificate.
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) - Official notebooks and recipes for Claude features such as tool use, retrieval, and agents (renamed from anthropic-cookbook).
- [MCP: Build Rich-Context AI Apps with Anthropic](https://www.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic) - Company-partnered short course on building MCP servers and clients for context-rich AI apps.

### IBM

- [IBM SkillsBuild learning catalog](https://skillsbuild.org/learning-catalog) - IBM's free learning platform with AI, data, and cloud courses that award digital badges. Free badge.

### Oracle

- [Become an OCI AI Foundations Associate (learning path)](https://mylearn.oracle.com/ou/learning-path/become-an-oci-ai-foundations-associate/147781) - Free Oracle MyLearn path on AI, ML, and generative AI fundamentals on OCI that prepares for the free associate exam.

### Salesforce

- [Become an Agentblazer Champion 2026](https://trailhead.salesforce.com/content/learn/trails/become-an-agentblazer-champion-2026) - Trailhead trail on Agentforce fundamentals and agent building that earns the Agentblazer Champion status badge. Free badge.

## Palantir Foundry and AIP

- [Palantir Learn](https://learn.palantir.com/) - Free official Foundry and AIP training paths and certification prep.
- [Associate exam guides](https://learn.palantir.com/page/associate-exam-guides) - Official guides for Palantir's associate certification exams.
- [Foundry documentation](https://www.palantir.com/docs/foundry/) - Official Foundry platform documentation.
- [Ontology overview](https://www.palantir.com/docs/foundry/ontology/overview/) - How Foundry models business objects, links and actions.
- [AIP overview](https://www.palantir.com/docs/foundry/aip/overview/) - Palantir's AI Platform for agents and LLM workflows on the Ontology.
- [Ontology SDK overview](https://www.palantir.com/docs/foundry/ontology-sdk/overview/) - Build external apps against the Ontology.
- [Palantir developer community](https://community.palantir.com/) - Forum for Foundry and AIP builders.
- [Foundry Platform Python SDK](https://github.com/palantir/foundry-platform-python) - Official Python SDK for the Foundry platform APIs.
- [Foundry Platform TypeScript SDK](https://github.com/palantir/foundry-platform-typescript) - Official TypeScript client for the Foundry platform APIs.
- [Ontology SDK for TypeScript](https://github.com/palantir/osdk-ts) - TypeScript Ontology SDK libraries for building apps on a Foundry Ontology.
- [Ontology Starter React App](https://github.com/palantir/ontology-starter-react-app) - Starter React app wired to a Foundry Ontology via OSDK.
- [Palantir MCP](https://github.com/palantir/palantir-mcp) - Palantir's MCP server for connecting AI tools to Foundry.
- [AIP Community Registry](https://github.com/palantir/aip-community-registry) - Community-built applications and projects that use Palantir AIP.
- [Terraform Provider for Palantir Foundry](https://github.com/palantir/terraform-provider-palantir-foundry) - Terraform provider for managing Palantir Foundry resources as code.
- [PySpark Style Guide](https://github.com/palantir/pyspark-style-guide) - Conventions for PySpark code distilled from Palantir's work across many customer deployments.
- [Blueprint](https://github.com/palantir/blueprint) - Palantir's React UI toolkit for data-dense desktop web apps.
- [Conjure](https://github.com/palantir/conjure) - Strongly typed HTTP/JSON API definition and code generation toolchain.
- [Palantir Ontology Strategy](https://github.com/Leading-AI-IO/palantir-ontology-strategy) - Guide to the concepts and strategy behind Palantir's Ontology.

## Data Engineering and Integration

### Learning

- [Awesome Data Engineering](https://github.com/igorbarinov/awesome-data-engineering) - Curated list of data engineering tools.

### Ingestion and Transformation

- [Airbyte](https://github.com/airbytehq/airbyte) - Open-source ELT platform with hundreds of source and destination connectors.
- [dlt](https://github.com/dlt-hub/dlt) - Python library for loading data from APIs and databases into warehouses.
- [Meltano](https://github.com/meltano/meltano) - Declarative, code-first data integration engine built on Singer connectors.
- [dbt](https://github.com/dbt-labs/dbt) - SQL-first transformation framework that brings software engineering practices to analytics.
- [Jaffle Shop](https://github.com/dbt-labs/jaffle-shop) - Sandbox dbt project for practicing transformation workflows.
- [SQLMesh](https://github.com/SQLMesh/sqlmesh) - Data transformation framework with virtual environments, backwards compatible with dbt.
- [SQLGlot](https://github.com/tobymao/sqlglot) - SQL parser and transpiler for moving queries between dialects.
- [Great Expectations](https://github.com/fivetran/great_expectations) - Data quality testing and validation framework.

### Orchestration

- [Dagster](https://github.com/dagster-io/dagster) - Asset-oriented orchestrator for building and observing data pipelines.
- [Apache Airflow](https://github.com/apache/airflow) - Platform for authoring, scheduling and monitoring workflows.
- [Prefect](https://github.com/PrefectHQ/prefect) - Python workflow orchestration framework for resilient pipelines.

### Query Engines

- [DuckDB](https://github.com/duckdb/duckdb) - In-process analytical database, ideal for fast local data exploration.
- [Polars](https://github.com/pola-rs/polars) - Fast DataFrame query engine written in Rust.
- [Apache Spark](https://github.com/apache/spark) - Unified engine for large-scale distributed data processing.
- [Trino](https://github.com/trinodb/trino) - Distributed SQL query engine for federating queries across data sources.
- [Databricks SDK for Python](https://github.com/databricks/databricks-sdk-py) - Official Python SDK for automating Databricks workspaces.

## Rapid Prototyping

- [FastAPI](https://github.com/fastapi/fastapi) - High-performance Python API framework.
- [Full Stack FastAPI Template](https://github.com/fastapi/full-stack-fastapi-template) - Production-ready template combining FastAPI, React, PostgreSQL, and Docker.
- [Next.js](https://github.com/vercel/next.js) - React framework for full-stack web apps.
- [shadcn/ui](https://github.com/shadcn-ui/ui) - Copy-in, customizable React components for fast, polished UIs.
- [Vercel AI SDK](https://github.com/vercel/ai) - TypeScript AI SDK for streaming chat, tool calling, and agent UIs.
- [Supabase](https://github.com/supabase/supabase) - PostgreSQL platform with auth, storage, and APIs for quick backends.
- [Streamlit](https://github.com/streamlit/streamlit) - Turn Python scripts into shareable data apps quickly.
- [Gradio](https://github.com/gradio-app/gradio) - Build quick web demos for ML and LLM apps in Python.
- [Appsmith](https://github.com/appsmithorg/appsmith) - Open-source Retool alternative for internal tools and admin panels.
- [ToolJet](https://github.com/ToolJet/ToolJet) - Open-source low-code platform for internal tools and business apps.

## Production AI Agents

### Design Guides

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) - Anthropic's guide to workflows versus agents and composable patterns.
- [A practical guide to building agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) - OpenAI guide to agent design, orchestration and guardrails.
- [Agents by Chip Huyen](https://huyenchip.com/2025/01/07/agents.html) - Essay on agent planning, tools, failure modes and evaluation.
- [Your AI product needs evals](https://hamel.dev/blog/posts/evals/) - Hamel Husain on building evaluation systems that drive iteration.
- [What we learned from a year of building with LLMs](https://applied-llms.org/) - Practitioner lessons on operating LLM products.
- [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) - Principles for building LLM-powered software that is reliable enough for production customers.

### Frameworks and SDKs

- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - OpenAI's lightweight framework for multi-agent workflows.
- [OpenAI Agents SDK for TypeScript](https://github.com/openai/openai-agents-js) - TypeScript version of the OpenAI Agents SDK, including voice agents.
- [Claude Agent SDK for Python](https://github.com/anthropics/claude-agent-sdk-python) - Python SDK for building agents on the Claude Code agent harness.
- [Claude Agent SDK for TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript) - TypeScript SDK for building agents on the Claude Code agent harness.
- [Agent Skills](https://github.com/anthropics/skills) - Anthropic's public repository of Agent Skills.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Low-level framework for building stateful, controllable agent graphs.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Type-safe Python agent framework from the Pydantic team.
- [Agent Development Kit (ADK)](https://github.com/google/adk-python) - Google's code-first Agent Development Kit for building and deploying agents.
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Microsoft's framework for building and orchestrating agents in Python and .NET.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Framework for orchestrating role-based multi-agent systems.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Framework for document processing, retrieval, and agents over enterprise data.
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook) - Examples and guides for the OpenAI API.

### Model Context Protocol

- [Model Context Protocol docs](https://modelcontextprotocol.io/) - Official MCP documentation and quickstarts.
- [MCP reference servers](https://github.com/modelcontextprotocol/servers) - Reference MCP servers for common systems.
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) - Official Python SDK for MCP servers and clients.
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Official TypeScript SDK for MCP servers and clients.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - Large community directory of MCP servers.

### Durable Workflows

- [Temporal](https://github.com/temporalio/temporal) - Durable execution platform for long-running, fault-tolerant workflows and agents.
- [Temporal Python samples](https://github.com/temporalio/samples-python) - Sample applications for the Temporal Python SDK.
- [Restate](https://github.com/restatedev/restate) - Durable execution runtime for resilient services and agent workflows.
- [Inngest](https://github.com/inngest/inngest) - Workflow orchestration for durable step functions and AI workflows.

### Model Serving and Gateways

- [vLLM](https://github.com/vllm-project/vllm) - High-throughput, memory-efficient LLM inference and serving engine.
- [SGLang](https://github.com/sgl-project/sglang) - High-performance serving framework for LLMs and multimodal models.
- [Ollama](https://github.com/ollama/ollama) - Simple local runner for open-weight models.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - Portable C/C++ LLM inference that runs on CPUs and modest hardware.
- [Text Embeddings Inference](https://github.com/huggingface/text-embeddings-inference) - Fast server for embedding and reranking models.
- [KServe](https://github.com/kserve/kserve) - Kubernetes-native model inference platform for predictive and generative AI.
- [LiteLLM](https://github.com/BerriAI/litellm) - AI gateway that exposes 100+ LLM APIs in one format with cost tracking and guardrails.

## Deployment on Customer Infrastructure

- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) - Classic tutorial for bootstrapping Kubernetes manually to learn its internals.
- [Kubernetes](https://github.com/kubernetes/kubernetes) - Production-grade container orchestration.
- [K3s](https://github.com/k3s-io/k3s) - Lightweight Kubernetes distribution suited to edge and constrained customer sites.
- [Helm](https://github.com/helm/helm) - Package manager for Kubernetes applications.
- [Argo CD](https://github.com/argoproj/argo-cd) - Declarative GitOps continuous delivery for Kubernetes.
- [Zarf](https://github.com/zarf-dev/zarf) - Package manager for shipping Kubernetes workloads into air-gapped environments.
- [Terraform](https://github.com/hashicorp/terraform) - Infrastructure-as-code tool for provisioning cloud and on-prem resources.
- [Terraform AWS EKS module](https://github.com/terraform-aws-modules/terraform-aws-eks) - Widely used Terraform module for provisioning Amazon EKS clusters.
- [Awesome Compose](https://github.com/docker/awesome-compose) - Docker Compose samples for common application stacks.
- [Awesome Kubernetes](https://github.com/ramitsurana/awesome-kubernetes) - Curated list of Kubernetes resources.
- [Awesome Docker](https://github.com/veggiemonk/awesome-docker) - Curated list of Docker resources and projects.
- [The Twelve-Factor App](https://12factor.net/) - Methodology for portable, configurable services that deploy cleanly anywhere.

## Security and Identity

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) - The most critical security risks for LLM applications and agents.
- [OWASP Top 10 for LLM Applications project](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications) - Source for the OWASP Top 10 risks for LLM applications.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - Toolkit for adding programmable guardrails to LLM conversational systems.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Prompt, agent, and RAG testing with red teaming and vulnerability scanning.
- [Keycloak](https://github.com/keycloak/keycloak) - Open-source identity and access management with SSO, OIDC, and SAML.
- [authentik](https://github.com/goauthentik/authentik) - Self-hosted identity provider for SSO across apps.
- [OAuth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy) - Reverse proxy that puts OIDC/OAuth2 authentication in front of internal apps.
- [Ory Kratos](https://github.com/ory/kratos) - Headless, cloud-native identity and user management.

## Observability and Incident Response

- [Google SRE books](https://sre.google/books/) - Free online editions of Google's site reliability engineering books.
- [PagerDuty incident response](https://response.pagerduty.com/) - Open incident response process used by many engineering teams.
- [Atlassian incident management handbook](https://www.atlassian.com/incident-management/handbook) - Practical incident roles, communication and postmortems.
- [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) - Vendor-neutral pipeline for receiving, processing, and exporting telemetry.
- [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) - Microservice demo app for learning OpenTelemetry end to end.
- [SigNoz](https://github.com/SigNoz/signoz) - OpenTelemetry-native observability platform for logs, metrics, and traces.
- [Grafana](https://github.com/grafana/grafana) - Dashboards for metrics, logs, and traces.
- [Prometheus](https://github.com/prometheus/prometheus) - Metrics monitoring system and time series database.
- [Sentry](https://github.com/getsentry/sentry) - Error tracking and performance monitoring.
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM tracing, evals, and prompt management.
- [Phoenix](https://github.com/Arize-ai/phoenix) - Open-source AI observability and evaluation.
- [DeepEval](https://github.com/confident-ai/deepeval) - Pytest-style evaluation framework for LLM applications.
- [OpenAI Evals](https://github.com/openai/evals) - Framework and registry for evaluating LLMs and LLM systems.
- [MLflow](https://github.com/mlflow/mlflow) - Platform for tracking, evaluating, and deploying ML models and LLM apps.
- [Post-mortems](https://github.com/danluu/post-mortems) - Collection of public postmortems for learning from real outages.
- [Postmortem Templates](https://github.com/dastergon/postmortem-templates) - Collection of postmortem templates.
- [Awesome SRE](https://github.com/dastergon/awesome-sre) - Curated site reliability and production engineering resources.
- [How They SRE](https://github.com/upgundecha/howtheysre) - Public resources on how organizations practice SRE.

## Customer Skills and Writing

- [The Trusted Advisor](https://trustedadvisor.com/) - Maister, Green and Galford on earning client trust $.
- [Working Backwards](https://workingbackwards.com/) - Amazon's PR/FAQ and narrative-writing practices $.
- [Amazon 2017 shareholder letter](https://www.aboutamazon.com/news/company-news/2017-letter-to-shareholders) - Why six-page narratives beat slide decks.
- [Amazon leadership principles](https://www.amazon.jobs/content/en/our-workplace/leadership-principles) - Common source of behavioral interview themes like ownership and customer obsession.
- [McKinsey interviewing guide](https://www.mckinsey.com/careers/interviewing) - Official guide to case interviews, useful for structured problem solving.
- [FDEOps](https://github.com/suboss87/FDEOps) - Forward deployed engineering skills packaged for AI coding agents.
- [fdestack](https://github.com/Dan-Cleary/fdestack) - Claude Code skill pack for customer discovery, scoping, value framing, POCs, and integration work.

## Interview Preparation

### FDE and Decomposition

- [Palantir FDE interview guide](https://www.tryexponent.com/guides/palantir-forward-deployed-engineer-interview) - Exponent's breakdown of the Palantir FDE loop.
- [Decomposition interview](https://www.tryexponent.com/blog/decomposition-interview) - How the decomposition round works and how to practice it.
- [Palantir case interview guide](https://www.hackingthecaseinterview.com/pages/palantir-case-interview) - Frameworks for Palantir-style case questions.
- [FDE Decomposition Interview Guide](https://github.com/pingananth/fde-decomp-interview-guide) - Rubrics, frameworks, and sample questions for decomposition and client-simulation rounds.
- [FDE Interview Fieldbook](https://github.com/dataPro-lgtm/fde-interview-fieldbook) - Source-backed FDE interview fieldbook with cases, scorecards, and role research.
- [Google FDE Interview Guide](https://github.com/YagyanshB/google-fde-interview-guide) - Preparation guide for Google's forward deployed engineer interview loop.
- [AI Engineer Interview Handbook](https://github.com/bicced/ai-engineer-interview-handbook) - Open-source AI engineer and FDE interview handbook covering LLMs, RAG, agents, MCP, evals, and company-specific notes.

### Coding

- [NeetCode roadmap](https://neetcode.io/roadmap) - Structured roadmap of coding interview problems.
- [Tech Interview Handbook](https://github.com/yangshun/tech-interview-handbook) - Concise coding interview preparation materials.
- [Coding Interview University](https://github.com/jwasham/coding-interview-university) - Complete CS study plan for software engineering interviews.
- [NeetCode solutions](https://github.com/neetcode-gh/leetcode) - Solutions for the NeetCode problem lists in many languages.
- [Interviews](https://github.com/kdn251/interviews) - Data structures, algorithms, and interview questions in one place.

### System Design and Behavioral

- [System Design Primer](https://github.com/donnemartin/system-design-primer) - Free, comprehensive guide to large-scale system design.
- [System Design 101](https://github.com/ByteByteGoHq/system-design-101) - Visual explanations of system design concepts.
- [Awesome System Design Resources](https://github.com/ashishps1/awesome-system-design-resources) - Free system design concepts and interview resources.
- [Awesome Behavioral Interviews](https://github.com/ashishps1/awesome-behavioral-interviews) - Tips and resources for behavioral interviews.

## AI Engineering Learning

- [LLM Course](https://github.com/mlabonne/llm-course) - Roadmaps and Colab notebooks from LLM fundamentals to LLM engineering.
- [Made With ML](https://github.com/GokuMohandas/Made-With-ML) - Course on developing, deploying, and iterating on production ML applications.
- [AI Engineering Hub](https://github.com/patchy631/ai-engineering-hub) - In-depth tutorials on LLMs, RAG, and real-world agent applications.
- [RAG Techniques](https://github.com/NirDiamant/RAG_Techniques) - Notebooks demonstrating advanced RAG techniques.
- [GenAI Agents](https://github.com/NirDiamant/GenAI_Agents) - Tutorials and implementations of agent techniques.
- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) - Guides and papers on prompt engineering, context engineering, RAG, and agents.
- [LLMs from Scratch](https://github.com/rasbt/LLMs-from-scratch) - Build a GPT-style LLM in PyTorch step by step.
- [AI Engineering book resources](https://github.com/chiphuyen/aie-book) - Resources accompanying Chip Huyen's book AI Engineering.
- [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps) - Large collection of runnable agent and RAG app examples.

## Cloud Samples

- [Azure Search OpenAI Demo](https://github.com/Azure-Samples/azure-search-openai-demo) - Reference RAG app on Azure AI Search and Azure OpenAI.

## Related Awesome Lists

- [Awesome AI Architect](https://github.com/EldanGS/awesome-ai-architect) - Sister list for AI architecture, governance and the free certifications tracker.
- [Awesome AI Engineering](https://github.com/EldanGS/awesome-ai-engineering) - Sister list for pre-sales AI engineers who run discovery, demos and POCs.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first, and follow the [Code of Conduct](code-of-conduct.md).

Found a dead link, an archived repository or a retired exam? [Open an issue](https://github.com/EldanGS/awesome-forward-deployment-engineer/issues/new/choose).
