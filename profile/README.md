# agentic-suite

**Build, run and govern AI agents that do real work.**

Agents can already ship code, change infrastructure, answer customers and spend money. agentic-suite lets you hand them that work and stay in charge. Build an agent once, run it anywhere, and improve it with tests that prove each change helps. Every action it takes is governed: a readable policy decides what it may do, a person approves what can't be undone, it never holds your credentials, one command stops it, and a tamper-evident record shows who allowed what.

Open source (Apache-2.0), local-first, and deterministic where it counts: no model decides what an agent is allowed to do.

## What you can do

| | |
|---|---|
| **Build and run** | Define an agent as a versioned spec, or bring your own framework. Run it on a laptop, in CI, on a schedule or as a service |
| **Improve** | Test against real scenarios; ship a change only when the numbers say it helps, with rollback |
| **See** | Every agent, its owner, what it loads and what it can reach, including the ones nobody approved |
| **Decide** | One policy across every agent and team, previewed against real history before it goes live |
| **Approve** | Irreversible actions wait for a person, in the terminal, IDE, CI, chat or on a phone. Silence means no |
| **Protect** | Credentials scoped to one call and one session, never held by the agent, revoked in a second |
| **Stop** | Pause, quarantine or kill an agent or a fleet, with a receipt of what stopped |
| **Prove** | Evidence anyone can verify offline, compliance reports, and attack tests whose misses are published |

## Two halves, one suite

One half **builds and runs** agents, and may use models to plan, judge and route. The other half, **agentgovern-core**, **governs** them. It never builds or runs anything, and it uses no model to decide. Everything the first half does goes through the second. Agents built anywhere else are governed the same way.

## Start with agentgovern-core

[**agentgovern-core**](https://github.com/agentic-suite/agentgovern-core) runs every agent action through one flow: **intake → decide → approve → enforce → record**. It works with Claude Code, Codex CLI, LangGraph, the OpenAI Agents SDK, PydanticAI and any MCP client, and the rest of the suite builds on it.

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
| agentbuilder-core | Build, run and improve agents | Later | Planned |

## Get involved

[Contributing](https://github.com/agentic-suite/.github/blob/main/CONTRIBUTING.md) · [Code of conduct](https://github.com/agentic-suite/.github/blob/main/CODE_OF_CONDUCT.md) · [Security](https://github.com/agentic-suite/.github/blob/main/SECURITY.md) · [Apache-2.0](https://github.com/agentic-suite/.github/blob/main/LICENSE)
