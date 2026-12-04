# Roadmap

> **Status:** planned, no code yet. Every release is a target until it ships with its results files. The detailed plan, with the release of every requirement, lives in the [agentgovern-core roadmap](https://github.com/agentic-suite/agentgovern-core/blob/main/docs/prd/09-roadmap.md).

agentic-suite is the end-to-end suite for AI agents: build, govern, deploy, monitor. It integrates with the frameworks and runtimes teams already use and never rebuilds them. The builder (agentbuilder-core) has no release assigned yet. Each release has one claim a builder can say out loud.

| Release | What a builder can say | Repos |
|---|---|---|
| **0.1.0** (target 2026-12-15) | "I govern my LangGraph agent and my Claude Code locally." | agentgovern-core |
| **0.1.1** | "I wrote a decent agent, governed it from the first line, tested it and shipped it." | agentgovern-core |
| **0.2.0** | "It runs in production on Kubernetes, my team operates it, and it works with the framework we use." | core, plus spec, js, action, packs, results, plugin-template, deploy, examples, langchain-agentgovern, ide |
| **0.3.0** | "We sell an agent product on it: many customers, cloud agent platforms, high availability." | core, plus gateway |
| **Later** | "We can pin it, get it reviewed, and use it for payments, real-time and cross-company agents." | core |

## 0.1.0 — govern a LangGraph agent and Claude Code

Declare each tool's risk where you define it, generate a starting Cedar policy, run it in shadow, then enforce. Decisions explain themselves; irreversible actions wait for a person in the terminal, bound to the exact action, and timeout means deny. A tamper-evident ledger and evidence bundles anyone can verify offline. Claude Code guarded and approved, live-verified. agentgovern attacks itself and publishes its misses.

## 0.1.1 — the builder MVP

LangChain `create_agent` middleware, PydanticAI and the OpenAI Agents SDK beside LangGraph. Model-call cost and budgets per thread and task. Approvals through a signed webhook to Slack, an admin tool or your own UI, and in CI. Agents hold references, never secrets: credential leases for in-process tools, container secret backends, revoke in a second. Pause, quarantine and kill with a receipt; an egress allow-list. One headless container. A pytest test kit and `agentgovern test` in CI. Three reference agents, including a refunds agent, and a design partner running one for a week.

## 0.2.0 — production for one team

Kubernetes sidecar, cloud secret managers, chat and phone approvals, step-up and quorum. Taint labels for untrusted input, memory and retrieval rules, the customer an agent serves as a policy input, and that customer approving inside your app. Delegation across services. CrewAI, Microsoft Agent Framework, Google ADK, LlamaIndex, smolagents and Strands; Codex CLI and other coding agents; TypeScript through agentgovern-js. Event subscriptions, a local control API, an extension SDK, compliance reports, backtests and attack packs against your deployed stack, with results anyone can rerun.

## 0.3.0 — commercial agents

A multi-tenant, highly available service with SSO and roles. Agents on AWS Bedrock AgentCore, Microsoft Foundry and Google Vertex AI, stopped through the layers that reach them, with receipts that say `confirmed` only when the runtime confirms. Cloud agent identities, durable workflows, fleet stops, gradual policy rollout, data residency. Governance for agents in any language through the gateways they already use.

## Later

Stable contracts and a long-term-support line (1.0), commercial readiness (a second maintainer, an independent security review), trust between companies' agents, run attestations, agent payment mandates, real-time agents, earned autonomy, Windows, and browser and computer-use agents.

## Honesty

Status is published as it really is, in each repository's README. Every public number comes from a results file, misses included.
