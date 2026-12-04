# agentic-suite

**The end-to-end suite for AI agents: build, govern, deploy, monitor.**

Agents can already ship code, change infrastructure, answer customers and spend money. With agentic-suite you write only the business logic: the tool functions that hold your rules. The suite builds the agent on the framework you choose (LangGraph, the OpenAI Agents SDK, PydanticAI, CrewAI and others) and supplies the SDKs it needs. It checks every action against your policy and deploys the agent to the runtime you use, Amazon Bedrock first. While the agent runs, the suite records and monitors every model and tool call. A readable policy decides what an agent may do, a person approves what can't be undone, the agent never holds your credentials, one command stops it, and a tamper-evident record shows who allowed what.

Open source (Apache-2.0), local-first, and deterministic where it counts: no model decides what an agent is allowed to do.

## What you get

| | |
|---|---|
| **Build** | Pick a framework and write your tool functions. The suite generates the project and supplies the framework, model and SaaS SDKs, a local run with mocked services, and tests |
| **Deploy** | Deploy the agent to the runtime you use, Amazon Bedrock first, then Kubernetes and other hosted runtimes |
| **Monitor** | Telemetry of every model and tool call, exported to the tools you already use, with session replay and metrics |
| **See** | Every agent, its owner, what it loads and what it can reach, including the ones nobody approved |
| **Decide** | One policy across every agent and team, previewed against real history before it goes live |
| **Approve** | Irreversible actions wait for a person: in the terminal, through a webhook to your own UI, in CI, chat, the IDE, on a phone, or the customer inside your app. Silence means no |
| **Protect** | Credentials scoped to one call and one session, never held by the agent, revoked in a second |
| **Stop** | Pause, quarantine or kill an agent or a fleet, with a receipt of what stopped |
| **Spend** | Caps on money, requests and calls per task, team or fleet, and which models each agent may use |
| **Prove** | Telemetry and evidence anyone can verify offline, and compliance reports that say what is and isn't evidenced |
| **Test** | Real attacks replayed against your own setup, judged by independent witnesses, misses published |
| **Extend** | Open specs, an SDK and a control API, so your tools plug into the same decisions, approvals and evidence |

agentic-suite is not an agent framework or a hosting platform. It builds your agent on the framework you choose, deploys it to the runtime you use (Amazon Bedrock first), and governs and monitors it while it runs. The framework still plans and orchestrates the agent's steps.

## Start with agentgovern-core

[**agentgovern-core**](https://github.com/agentic-suite/agentgovern-core) runs every agent action through one flow: **intake → decide → approve → enforce → record**. Every other repo in the suite builds on it.

**Status:** planned, no code yet.

- **0.1.0** (target 2026-12-15): govern a LangGraph agent and Claude Code locally. Declare each tool's risk, generate a starting policy, run it in shadow, approve in the terminal, verify the evidence offline.
- **0.1.1**: the builder MVP. Govern a Python agent on LangGraph, LangChain, PydanticAI or the OpenAI Agents SDK from its first line, test it in pytest, and ship it as one container with webhook approvals, credential leases and stops.
- **0.2.0**: production for one team: Kubernetes, more frameworks, TypeScript, Codex CLI and other coding agents, customers as policy inputs.
- **0.3.0**: agent products with many customers: multi-tenant service, hosted runtimes (AgentCore, Foundry, Vertex), governance for agents in any language.

## Repositories

| Repo | Role | Arrives | Status |
|---|---|---|---|
| [agentgovern-core](https://github.com/agentic-suite/agentgovern-core) | Governance engine, CLI and library; framework adapters as extras | 0.1.0 | **Building** |
| agentbuilder-core | The builder: you write the business logic, it generates the agent and deploys it to Bedrock | Not set | Planned |
| agentgovern-ide | Approvals inside VS Code and JetBrains | 0.2.0 | Planned |
| agentgovern-spec | Open specs and conformance kits for other vendors | 0.2.0 | Planned |
| agentgovern-js | TypeScript client, `npx agentgovern`, LangGraph.js and Vercel AI SDK wrappers | 0.2.0 | Planned |
| agentgovern-action | The agent release gate on pull requests; approvals as check runs | 0.2.0 | Planned |
| agentgovern-packs | Signed policy and attack packs | 0.2.0 | Planned |
| agentgovern-results | Published, rerunnable attack results | 0.2.0 | Planned |
| agentgovern-plugin-template | Start your own adapter, channel or backend | 0.2.0 | Planned |
| agentgovern-deploy | Signed images, Helm chart and sidecar, hosted-runtime recipes | 0.2.0 | Planned |
| agentgovern-examples | Reference governed agents for every framework and runtime | 0.2.0 | Planned |
| langchain-agentgovern | LangChain partner package for the core adapters | 0.2.0 | Planned |
| agentgovern-gateway | Governance for agents in any language, through the gateways they already use | 0.3.0 | Planned |

Each repo is created when its first feature starts.

## Get involved

[Contributing](https://github.com/agentic-suite/.github/blob/main/CONTRIBUTING.md) · [Code of conduct](https://github.com/agentic-suite/.github/blob/main/CODE_OF_CONDUCT.md) · [Security](https://github.com/agentic-suite/.github/blob/main/SECURITY.md) · [Apache-2.0](https://github.com/agentic-suite/.github/blob/main/LICENSE)
