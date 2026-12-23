# AWS Agent Tokenomics Framework

Technical reference introduction to the **Agent Tokenomics Framework**, an open-source (Apache 2.0) reference implementation from AWS for optimizing, governing, and observing token costs in multi-agent AI applications running on [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/) and the [Strands Agents SDK](https://strandsagents.com).

- **Announcement:** [Introducing Agent Tokenomics Framework: govern and optimize agentic AI costs on Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/opensource/introducing-agent-tokenomics-framework-govern-and-optimize-agentic-ai-costs-on-amazon-bedrock-agentcore/) (AWS Open Source Blog, December 7, 2026; Dhammika Sriyananda, Rajdeep Banerjee, Ray Strickland)
- **Repository:** [awslabs/agent-tokenomics-framework](https://github.com/awslabs/agent-tokenomics-framework) ([Apache-2.0 License](https://github.com/awslabs/agent-tokenomics-framework/blob/main/LICENSE))
- **Code-level docs:** [Developer Guide](https://github.com/awslabs/agent-tokenomics-framework/blob/main/docs/DEVELOPER_GUIDE.md)

---

## 1. What It Is

Multi-agent applications accumulate token spend across multi-step reasoning loops, repeated tool calls, and expanding conversation context. Cutting cost once is straightforward; preventing regressions across deploys and catching runaway sessions before delayed billing alarms fire is harder.

The **Agent Tokenomics Framework** provides working code, infrastructure-as-code, UIs, and design patterns that separate a lean **application plane** (serving users and enforcing optimization/governance patterns) from a **control plane** (analytics, usage plans, live feature flags, A/B benchmarking, and an optimization advisor). It builds on native AgentCore and Strands primitives (prompt caching, hooks, execution limits, memory) and layers on dollarized cost metering, runtime feature flags, usage plans, A/B benchmarks, and an Advisor agent.

---

## 2. The Three Pillars

| Pillar | Core Question | Implementation in the Framework |
| --- | --- | --- |
| **Optimization** | *What do I fix first to reduce cost?* | Runtime-toggleable patterns in the application plane: [prompt-cache placement](https://github.com/awslabs/agent-tokenomics-framework/blob/main/docs/optimisation-patterns/prompt-caching.md), [context management](https://github.com/awslabs/agent-tokenomics-framework/blob/main/docs/optimisation-patterns/context-management.md) (tool-history masking + Strands sliding-window and summarizing conversation managers), [model routing by step complexity](https://github.com/awslabs/agent-tokenomics-framework/blob/main/docs/optimisation-patterns/model-routing.md) (LLM-as-a-judge routing simple steps to cheaper models), system-prompt optimization (removing repeated instructions into a frozen, versioned prompt), and [conversation memory](https://github.com/awslabs/agent-tokenomics-framework/blob/main/docs/optimisation-patterns/conversation-memory.md) via Amazon Bedrock AgentCore Memory as a baseline for measuring caching and context savings. |
| **Governance** | *How do I keep spend within limits?* | In-loop usage plans authored in the control plane: **per-user daily and monthly quotas**, **per-minute throttles**, **per-agent ceilings**, and **per-session budgets**. Enforced *before every model call* via Strands `BeforeModelCallEvent` hooks attached to both the orchestrator and all specialist agents, paired with Strands iteration/token limits and Bedrock `maxTokens` output caps. When a limit trips, the run halts cleanly with an explanatory message. Because calls go directly to Bedrock, prompt caching remains intact. |
| **Observability** | *How do I prove a change saved money?* | After every turn, the application plane emits a structured usage event (input/output/cache tokens, model IDs, dollarized cost, user/session/agent tags, and any limit hit) to **Amazon EventBridge**. An **AWS Lambda** metrics consumer aggregates events into an **Amazon DynamoDB** Metrics table — the single source of truth for spend/savings dashboards (by agent, user, and time window), governance reports, and the Advisor. Includes **A/B benchmarking** that replays identical multi-turn conversations across baseline vs. candidate feature sets and reports input/output tokens, cost per session, model calls, and signed cost gain. |

---

## 3. The Four Components

1. **Sample Agentic Application (Application Plane)**
   - A supervisor-based multi-agent e-commerce customer-support application built with the Strands Agents SDK and hosted on Amazon Bedrock AgentCore Runtime.
   - Uses a **Claude Sonnet 5.5** orchestrator routing shopper requests to two **Claude Haiku 5.5** specialist agents: an **Order agent** (status, tracking, history) and a **Knowledge agent** (policy and how-to questions).
   - Deliberately includes repeated loops, delegation, and a large stable system prompt so each optimization pattern has meaningful surface area to act on. Enforces control-plane usage plans on every turn.

2. **Tokenomics Control Plane**
   - Single-pane-of-glass admin UI built with React and the Cloudscape Design System, allowing operators to observe cost, enforce limits, and prove savings without modifying or redeploying agent code.
   - Core views: **Token analytics** (dollarized spend/savings by agent, user, time window), **Token governance** (usage plans and enforcement event log), **Feature flags** (live toggles for optimization patterns, picked up on the next turn and targetable by user tier/type), **Benchmarking** (baseline vs. candidate A/B runs), and **Activity log** (audit trail of who changed flags, plans, or benchmarks and when).

3. **Tokenomics Advisor**
   - A read-only conversational Strands agent running on its own Amazon Bedrock AgentCore Runtime inside the admin UI.
   - Answers plain-language questions (*"what should I fix next?"*, *"why did cost jump this week?"*, *"which agent costs the most?"*) grounded in four data sources: the DynamoDB Metrics table, current feature flags, governance settings, and an **Amazon Bedrock Knowledge Base on Amazon S3 Vectors** storing the catalog of tokenomics design patterns.

4. **Tokenomics Agent Skill**
   - A shift-left developer tool packaged in the open Agent Skills format ([skills/agent-tokenomics/](https://github.com/awslabs/agent-tokenomics-framework/tree/main/skills/agent-tokenomics)) for Kiro and other compatible AI coding editors.
   - Reads your agent codebase during development and recommends where to place prompt-cache breakpoints, route steps to smaller models, or add budget and output caps before deployment.

---

## 4. Deployment & Infrastructure

The framework deploys entirely into your own AWS account using the **AWS CDK** — nothing is centrally hosted.

- **Core AWS services:** Amazon Bedrock AgentCore Runtime, Amazon Bedrock AgentCore Memory, Amazon Bedrock (model access required for **Claude Sonnet 5.5**, **Claude Haiku 5.5**, and **Amazon Nova Lite**, plus Bedrock Knowledge Base on Amazon S3 Vectors), Amazon DynamoDB, Amazon EventBridge, AWS Lambda, API Gateway, Amazon Cognito (Chat UI and Admin UI sign-in), Amazon S3, and Amazon CloudFront.
- **Supported Regions:** `us-east-1` (N. Virginia), `us-east-2` (Ohio), `us-west-2` (Oregon).
- **Prerequisites:** AWS CLI v2, Python 3.12+, Node.js 20.19+ or 22.12+ (with npm), and a running container runtime (Docker, Finch, or Podman) to build ARM64 agent images.
- **End-to-end deploy / teardown:**

```bash
git clone https://github.com/awslabs/agent-tokenomics-framework
cd agent-tokenomics-framework
bash scripts/deploy-all.sh

# Tear down all resources when done
bash scripts/destroy-all.sh
```

Single-plane redeploys are also supported via `bash scripts/deploy-app-plane.sh` and `bash scripts/deploy-control.sh`.

---

## 5. Related but Separate AWS Offerings

These two AWS services address adjacent governance layers and are **not** part of the Agent Tokenomics Framework:

- **[Amazon Bedrock Gateway](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-gateway-guide.html)** *(preview — request-access release)*
  - A centrally managed proxy endpoint for governing model inference across callers using the Anthropic Messages, OpenAI Responses, or OpenAI Chat Completions APIs (direct `InvokeModel`/`Converse` callers must switch APIs to route through it).
  - Supports IAM and IdP-authenticated caller mapping ([principal spend limits & cost reporting](https://docs.aws.amazon.com/bedrock/latest/userguide/gateway-cost-by-principal.html)), spend and rate limits by user/group/IAM role/session/attribute, model aliases and access controls, multi-provider routing/failover, and cost/usage visibility (response headers, S3/OpenTelemetry logs, CloudTrail).
  - *Distinction:* Bedrock Gateway enforces inference governance at a central proxy boundary; Agent Tokenomics Framework enforces quotas *in-loop* inside the agent while calling Bedrock directly, and adds agent-level feature flags, A/B benchmarking, and the Advisor.

- **[AWS Greenlight](https://aws.amazon.com/greenlight/)** *(preview)*
  - An automated reasoning service for enforcing **behavioral bounds** on AI agents. Starts deny-by-default, drafts rules from procedures, security standards, AWS Context graphs, and past tool traces, mathematically verifies and reconciles policy conflicts before human sign-off, and deterministically checks every tool call and network path outside the agent.
  - *Distinction:* Greenlight governs *what actions, tools, and network paths* an agent is allowed to use; Agent Tokenomics Framework governs *token spend and cost efficiency*.

---

## 6. Reported Results & Evidence Caveats

- **Partner-reported results ([SourceFuse](https://aws.amazon.com/blogs/opensource/introducing-agent-tokenomics-framework-govern-and-optimize-agentic-ai-costs-on-amazon-bedrock-agentcore/)):** Samarpan Bhattacharya (VP – Application Development and SaaS, SourceFuse) reported **30,000–45,000 tokens avoided per run** and a **70–80% reduction in revision token usage** in specific deterministic workflows through deterministic workflows and targeted agent execution.
- **No AWS sample-app benchmarks published:** Neither the December 7, 2026 AWS blog post nor the repository README publishes quantitative token or dollar savings numbers from the sample e-commerce application itself. Teams must run the built-in A/B benchmarking harness on their own representative workloads to measure actual savings.

---

## 7. Architectural Portability Beyond AWS

While the reference code targets Amazon Bedrock AgentCore and the Strands Agents SDK, AWS explicitly notes that the underlying architectural patterns are stack-agnostic:

- **In-loop pre-call quota enforcement:** Any agent loop with pre-LLM hooks or middleware can check per-user/per-session/per-agent budgets before dispatching a model call without breaking direct-call prompt caching.
- **Dollarized event pipeline:** Emitting turn-level token + model + dollarized-cost events to a message bus (EventBridge, Kafka, Pub/Sub, SQS) and aggregating into a queryable metrics store works with any model provider or orchestrator.
- **Runtime feature flags & identical-input A/B cost replay:** Separating optimization toggles from agent deploys and replaying fixed conversation suites against a baseline applies equally to non-AWS agent stacks.

---

## 8. What It Does Not Close (Known Gap)

The framework attributes spend by **user, session, and agent** and enforces automated usage-plan ceilings, but it **does not provide project-level cost attribution tied to a human approval workflow** (e.g., mapping spend to cost centers or project codes with budget-request, sign-off, and exception-approval gates). Closing that gap requires custom glue — such as propagating project/cost-center metadata through identity claims and event tags, and integrating usage-plan updates with an external ticketing or approval system.

---

## References

1. AWS Open Source Blog (Dec 7, 2026): [Introducing Agent Tokenomics Framework: govern and optimize agentic AI costs on Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/opensource/introducing-agent-tokenomics-framework-govern-and-optimize-agentic-ai-costs-on-amazon-bedrock-agentcore/)
2. GitHub Repository: [awslabs/agent-tokenomics-framework](https://github.com/awslabs/agent-tokenomics-framework) (Apache 2.0)
3. Amazon Bedrock Gateway Documentation: [Amazon Bedrock Gateway](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-gateway-guide.html) & [Set a spending limit and report costs by IAM principal](https://docs.aws.amazon.com/bedrock/latest/userguide/gateway-cost-by-principal.html)
4. AWS Greenlight Product Page: [Automated reasoning for AI agents – AWS Greenlight](https://aws.amazon.com/greenlight/)
