# agentic-suite

**Libraries and SDKs that make the agents you build governed, secure and observable.**

Agents can already ship code, change infrastructure, answer customers and spend money. agentic-suite is the code you build them with so you stay in charge. Keep your framework: LangGraph, LangChain, the OpenAI Agents SDK, PydanticAI or your own. agentic-suite adds what none of them provides. A readable policy decides what an agent may do, a person approves what can't be undone, the agent never holds your credentials, one command stops it, and a tamper-evident record shows who allowed what.

Open source (Apache-2.0), local-first, and deterministic where it counts: no model decides what an agent is allowed to do.

## What you get

| | |
|---|---|
| **See** | Every agent, its owner, what it loads and what it can reach, including the ones nobody approved |
| **Decide** | One policy across every agent and team, previewed against real history before it goes live |
| **Approve** | Irreversible actions wait for a person, in the terminal, IDE, CI, chat or on a phone. Silence means no |
| **Protect** | Credentials scoped to one call and one session, never held by the agent, revoked in a second |
| **Stop** | Pause, quarantine or kill an agent or a fleet, with a receipt of what stopped |
| **Spend** | Caps on money, requests and calls per task, team or fleet, and which models each agent may use |
| **Prove** | Telemetry and evidence anyone can verify offline, and compliance reports that say what is and isn't evidenced |
| **Test** | Real attacks replayed against your own setup, judged by independent witnesses, misses published |
| **Extend** | Open specs, an SDK and a control API, so your tools plug into the same decisions, approvals and evidence |

agentic-suite is not an agent framework. It never plans, orchestrates or runs your agents. It sits beside the framework you already use.

## Start with agentgovern-core

[**agentgovern-core**](https://github.com/agentic-suite/agentgovern-core) runs every agent action through one flow: **intake → decide → approve → enforce → record**. It works with Claude Code, Codex CLI, LangGraph, the OpenAI Agents SDK, PydanticAI and any MCP client. Every other repo in the suite builds on it.

**Status:** 0.1.0 is being built, with a target of 2026-12-15.

## Repositories

| Repo | Role | Arrives | Status |
|---|---|---|---|
| [agentgovern-core](https://github.com/agentic-suite/agentgovern-core) | Governance engine, CLI and library | 0.1.0 | **Building** |
| agentgovern-ide | Approvals inside VS Code and JetBrains | 0.1.0 | Planned |
| agentgovern-spec | Open specs and conformance kits for other vendors | 0.2.0 | Planned |
| agentgovern-js | `npx agentgovern` and TypeScript types | 0.2.0 | Planned |
| agentgovern-action | Approvals and attack checks in GitHub pull requests | 0.2.0 | Planned |
| agentgovern-packs | Signed policy and attack packs | 0.2.0 | Planned |
| agentgovern-results | Published, rerunnable attack results | 0.2.0 | Planned |
| agentgovern-plugin-template | Start your own adapter, channel or backend | 0.2.0 | Planned |

## Get involved

[Contributing](https://github.com/agentic-suite/.github/blob/main/CONTRIBUTING.md) · [Code of conduct](https://github.com/agentic-suite/.github/blob/main/CODE_OF_CONDUCT.md) · [Security](https://github.com/agentic-suite/.github/blob/main/SECURITY.md) · [Apache-2.0](https://github.com/agentic-suite/.github/blob/main/LICENSE)
