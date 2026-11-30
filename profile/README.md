# agentic-suite

## Put AI agents to real work. Stay in charge of every move they make.

Your agents can already write and ship code, change infrastructure, answer customers and spend money. The hard part isn't getting them to act. It's letting them act on things that matter without crossing your fingers.

agentic-suite is one open-source suite for the whole life of an agent. **Build** an agent once, as a versioned definition of its job, model, tools and limits. **Run** it anywhere: on a laptop, in CI, on a schedule or as a long-running service. **Improve** it with tests that show whether a change helps before it ships. And **govern** every agent you run, whether you built it here or with any other framework: a readable policy decides what it may do, a person approves anything that can't be undone, credentials never sit in the agent's hands, one command stops it, and a tamper-evident record proves what happened and who allowed it.

## What the suite does

| You want to… | agentic-suite lets you… |
|---|---|
| **Build agents** | Describe an agent once: its job, model, tools, instructions, memory, budget and the policy it runs under. Or bring the framework you already use |
| **Run agents** | Run agents on a laptop, in CI, on a schedule, on events or as services, with checkpoints, retries, multi-agent workflows and handoffs to people |
| **Make agents better** | Test agents against real scenarios and ship a change only when the numbers say it helps, with rollback |
| **See every agent** | Know every agent, who owns it, what it loads and what it can reach, including the ones nobody signed off on |
| **Set the rules once** | One policy across every agent, harness and team, previewed against real history before it goes live |
| **Keep people in charge** | Irreversible actions wait for a person, answered from a terminal, IDE, CI, chat or phone. Silence means no |
| **Keep secrets out of agents** | Agents get a credential for one call, to one server, for one session. Revoke it all in a second |
| **Stop trouble fast** | Pause, quarantine or kill an agent or a whole fleet, with a receipt of what stopped and what didn't |
| **Control spend** | Cap money, requests and calls per task, team or fleet, and choose which models each agent may use |
| **Pass the audit** | Evidence anyone can verify offline, and compliance reports that say what is evidenced and what isn't |
| **Know your defences work** | Replay real attacks against your own setup, judged by independent witnesses, misses published |
| **Build on it** | Open specs, an SDK and a control API, so your tools and products plug into the same decisions, approvals and evidence |

Open source (Apache-2.0). Local-first, with no account needed. Deterministic where it counts: no model decides what an agent is allowed to do.

## Start here: agentgovern-core

**[agentgovern-core](https://github.com/agentic-suite/agentgovern-core)** is the core of the suite. It governs what agents do and builds or runs nothing itself. Every action an agent proposes goes through one flow:

```
intake → decide → approve → enforce → record
```

A Cedar policy decides. People approve what can't be undone. Credentials are added at the moment of use and never held by the agent. Stops reach the agent and everything it spawned. One ledger records it all, and evidence bundles verify offline. It works with Claude Code, Codex CLI, LangGraph, the OpenAI Agents SDK, PydanticAI and any MCP client, with more agents and frameworks in each release. The rest of the suite builds on it.

**Status:** 0.1.0 is being built, with a target of 2026-12-15. The repository is private until its release gates pass.

## Coming next

The suite will add a product that builds, runs and improves agents, governed by agentgovern-core from the first run. Around the core, it will add an IDE approval panel, a GitHub Action, an npm launcher, open specs with conformance kits, shared policy and attack packs, published attack results, and a plugin template. These are planned, with no code yet.

## Get involved

- Read [CONTRIBUTING.md](https://github.com/agentic-suite/.github/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/agentic-suite/.github/blob/main/CODE_OF_CONDUCT.md)
- Report vulnerabilities privately per [SECURITY.md](https://github.com/agentic-suite/.github/blob/main/SECURITY.md)

Licensed under the [Apache License 2.0](https://github.com/agentic-suite/.github/blob/main/LICENSE).
