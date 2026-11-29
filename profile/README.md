# agentic-suite

**Open-source, harness-agnostic security for AI agents.**

> **Shipped:** [agentdrill](https://github.com/agentic-suite/agentsec-agentdrill) **v0.1.0**,
> [agentwatch](https://github.com/agentic-suite/agentsec-agentwatch) **v0.3.0**,
> [agentpolicy](https://github.com/agentic-suite/agentsec-agentpolicy) **v0.1.0**,
> [agentinbox](https://github.com/agentic-suite/agentsec-agentinbox) **v0.1.0**, and
> [agentkeys](https://github.com/agentic-suite/agentsec-agentkeys) **v0.1.0**.
>
> These releases shipped from their own repositories, which are now **archived**. All development continues in
> one repository, [agentsec-core](https://github.com/agentic-suite/agentsec-core), where each tool is a component (`agentsec.policy`, `agentsec.watch`, …).
>
> - **agentinbox v0.1.0** — the **approval control plane** for consequential agent actions: decision-ready
>   cards, terminal / desktop / CI / signed-webhook answers (no chat platform required), timeout = deny,
>   escalation, flood protection, and hash-chained evidence. Shipped on PyPI
>   (`pip install agentsec-agentinbox`) with SBOM + SHA256SUMS; field-tested end to end
>   (**47 PASS / 6 FAIL** — 4 known container test-setup/env issues + 2 study cases by design; one product
>   defect found, fixed, and field-verified) — see the
>   [release notes](https://github.com/agentic-suite/agentsec-agentinbox/blob/v0.1.0/docs/release/v0.1.0/RELEASE_NOTES.md)
>   and the [field test report](https://github.com/agentic-suite/agentsec-agentinbox/blob/v0.1.0/docs/field-test/v0.1.0/FIELD_TEST_REPORT.md).
>
> - **agentpolicy v0.1.0** — the local-first **Cedar policy decision point** (allow / deny / ask / rate-limit /
>   redact). Deterministic, explainable, auditable, fail-closed. Shipped on PyPI
>   (`pip install agentsec-agentpolicy`) with SBOM + SHA256SUMS + SLSA provenance; field-tested end to end
>   (**97/97 field units PASS**, Claude Code + Codex CLI exercised live) — see the
>   [release notes](https://github.com/agentic-suite/agentsec-agentpolicy/blob/v0.1.0/docs/reference/release-notes-v0.1.0.md)
>   and the [field test report](https://github.com/agentic-suite/agentsec-agentpolicy/blob/v0.1.0/docs/field-test/v0.1.0/FIELD_TEST_REPORT.md).
> - **agentdrill v0.1.0** — the adversarial-testing engine: versioned attack packs run against your deployed
>   stack in CI, with honest, published results (**misses included**). Field-tested end to end (73/73 units;
>   19/19 agents across 8 frameworks; cross-OS parity 100%) — see the
>   [field test report](https://github.com/agentic-suite/agentsec-agentdrill/blob/v0.1.0/docs/field-test/v0.1.0/FIELD_TEST_REPORT.md).
> - **agentwatch v0.3.0** — the vendor-neutral telemetry + security-event layer (OTel GenAI records, local
>   hash-chained store, replay, 43 detectors, operator console). v0.3.0 is the identity & structure release —
>   the org, repos, package import, and CLI are renamed (renames only, no code change); the v0.2.0 field test
>   remains the latest field validation (92 PASS · 0 FAIL across 94 cases). See the
>   [CHANGELOG](https://github.com/agentic-suite/agentsec-agentwatch/blob/main/CHANGELOG.md) and the
>   [v0.3.0 migration guide](https://github.com/agentic-suite/agentsec-agentwatch/blob/main/docs/release/v0.3.0/migration-guide.md).
>
> - **agentkeys v0.1.0** — the **never-in-context credential broker**: agents hold opaque `akref:` references,
>   real secrets stay in your keychain / credential file / vault, and short-lived, audience-/tool-/session-bound
>   tokens are injected **only at egress** (child env, HTTP header, RFC 8693 exchange). `agentkeys revoke` kills
>   all of an agent's access in **≤1s**, replay-verified (**p95 0.017ms · max 0.031ms** at N=100 per scope,
>   100/100 replays refused). It closes the two coverage-map rows nobody owned — **unified revocation** and
>   **stdio MCP credential handling** — because the MCP spec still tells local servers to read credentials from
>   the environment. Shipped on PyPI (`pip install agentsec-agentkeys`) with an SBOM; **this release is
>   unsigned** (no Sigstore/SLSA — stated, not hidden) and **not yet published to the trust ladder's top rung**:
>   the ≤1s claim is *field-tested*, not *verified*, until a third party re-runs the public benchmark. Field test
>   end to end: **71 PASS · 0 FAIL · 3 WARN** across 74 cases, all five blocking scenarios green; the three WARNs
>   are named limitations (no naive-human fresh-box install median; Claude Code not logged in headlessly; Cursor
>   has no headless CLI surface). See the
>   [release notes](https://github.com/agentic-suite/agentsec-agentkeys/blob/v0.1.0/docs/release/v0.1.0/RELEASE_NOTES.md),
>   the [field test report](https://github.com/agentic-suite/agentsec-agentkeys/blob/v0.1.0/docs/field-test/v0.1.0/FIELD_TEST_REPORT.md),
>   the [security audit](https://github.com/agentic-suite/agentsec-agentkeys/blob/v0.1.0/docs/release/v0.1.0/SECURITY_AUDIT.md),
>   and the [benchmark](https://github.com/agentic-suite/agentsec-agentkeys/blob/v0.1.0/bench/README.md).
>
AI coding agents and MCP clients now hold shell access, filesystem access, credentials, and tool
integrations — and today's tooling rarely lets a security team *see*, *stop*, or *undo* what an
agent does. We're building the missing layer: one coherent, Apache-2.0 ecosystem that gives any
harness the four capabilities that matter.

| Capability | What it means |
|---|---|
| **Monitor** | Structured, OpenTelemetry-compatible telemetry for every agent tool call |
| **Alert** | Policy-driven detection of risky behavior, in real time |
| **Block / limit** | Allow / deny / ask / rate-limit / redact enforcement |
| **Revoke** | Credential brokering and one-action revocation |

## One repository: agentsec-core (v0.1.0 in progress)

The tools above each grew their own copy of the same building blocks: seven hash-chained evidence logs, eight
approval flows, six sets of framework adapters, four signing models, and four exit-code tables that disagree.
**agentsec-core** replaces those copies with one shared set of primitives, so the stack composes instead of
running side by side.

- **Nothing is lost.** For each primitive, one existing copy is the base, and every feature of the other copies
  is ported into it. A feature is dropped only with a written waiver.
- **One repo, one namespace.** Every tool repo has been brought into `agentsec-core` and renamed into
  `agentsec` (`agentsec.core`, `agentsec.policy`, `agentsec.watch`, and so on). The old per-tool names are
  dropped, not aliased, and the old repos are archived.
- **Platform-independent.** The primitives depend on no agent framework, model or vendor. Thin adapters cover
  Claude Code hooks, Codex CLI, LangGraph, OpenAI Agents SDK, CrewAI, PydanticAI, ADK, AutoGen, LlamaIndex,
  smolagents and MCP.

| # | Primitive | What every tool gets |
|---|---|---|
| P1 | Evidence ledger | Hash-chained and append-only; keyed signing with key rotation; retention and legal holds that keep the chain verifiable; RFC 3161 notarization; AAT, OCSF and CloudEvents exports; offline verification |
| P2 | Decision model | `allow / deny / ask / rate_limit / redact`, with reason, provenance and ledger reference |
| P3 | Approval protocol | Timeout means deny; bound to the exact action; dual control, step-up, break-glass, escalation, flood protection |
| P4 | Guard adapters | One tool-call model, mapping 1:1 to MCP `tools/call` |
| P5 | Drive adapters | `run(agent, scenario) → trajectory`, for testing agents |
| P6 | Trajectory model | One schema shared by testing, telemetry and evaluation |
| P7 | Judge interface | Rubric scoring, with calibration against human labels |
| P8 | Telemetry | OpenTelemetry spans on a pinned GenAI semantic-conventions version |
| P9 | Budget | Cost scopes with warn, downgrade or hard stop; split across child agents |
| P10 | Evidence reporter | Results files as the source of truth; counts recomputed at read time; a stale-audit for every number in prose |

Out of scope for the core: policy engines, credential backends, process control, MCP transport, UIs and
attack packs. Those stay in their tools.

| Release | Target | Scope |
|---|---|---|
| Consolidate + design | 2026-11-29 → 12-04 | Every tool repo brought in and renamed, sources archived (done 2026-11-29); confirm the inventory; decision records; interfaces and contract tests |
| v0.1.0 | 2026-12-24 | All tool repos consolidated into `agentsec-core` and renamed; the primitives with agentpolicy's features ported; `agentsec.policy` on the core |
| Next waves | 2027-01 → 03 | watch, then keys, inbox and halt, then drill and gate, each moved onto the core |

> **Status:** consolidation is done: every tool's code is in `agentsec-core`, renamed, with its test suite
> passing, and the old repositories are archived. v0.1.0 is **in progress**. The repository is private during
> development and opens when its release criteria are met. Dates are targets and will move if capacity changes.

## The stack

Every tool below is a component of [agentsec-core](https://github.com/agentic-suite/agentsec-core) (`src/agentsec/<component>/`), published as its own
`agentsec-<component>` package. The last releases from the old, now archived, repositories are linked for history.

| Component | Role | Status |
|---|---|---|
| `agentsec.core` | Shared core: evidence ledger, decisions, approvals, adapters, telemetry, budgets, evidence reports | **v0.1.0 in progress** (private during development) |
| `agentsec.watch` | OTel GenAI telemetry + security-event schema | last release **v0.3.0** ([archived repo](https://github.com/agentic-suite/agentsec-agentwatch)); in agentsec-core |
| `agentsec.policy` | Cedar PDP: allow/deny/ask/rate-limit/redact | last release **v0.1.0** ([archived repo](https://github.com/agentic-suite/agentsec-agentpolicy)); in agentsec-core, moving onto the core in v0.1.0 |
| `agentsec.gate` | MCP OAuth 2.1 authorization proxy | planned; seeded in agentsec-core |
| `agentsec.keys` | Never-in-context credential broker + revocation (refs → egress-bound tokens; `revoke` ≤1s; stdio MCP virtualization) | last release **v0.1.0** ([archived repo](https://github.com/agentic-suite/agentsec-agentkeys), [PyPI](https://pypi.org/project/agentsec-agentkeys/0.1.0/), unsigned); in agentsec-core |
| [agentseatbelt](https://github.com/agentic-suite/agentsec-agentseatbelt) | Portable local enforcement, macOS-first | planned |
| [agentkernel](https://github.com/agentic-suite/agentsec-agentkernel) | Linux eBPF visibility + enforcement | planned |
| `agentsec.halt` | Universal kill-switch + evidence preservation (composed stop across process/credentials/gateway/sandbox; proof-of-stop receipt) | not yet released ([archived repo](https://github.com/agentic-suite/agentsec-agenthalt)); in agentsec-core |
| [policyweave](https://github.com/agentic-suite/agentsec-policyweave) | One Cedar policy → every harness format | planned |
| `agentsec.drill` | Continuous adversarial testing — reproducible attack packs vs. deployed defenses, honest published results | last release **v0.1.0** ([archived repo](https://github.com/agentic-suite/agentsec-agentdrill)); in agentsec-core |
| [agentcomply](https://github.com/agentic-suite/agentsec-agentcomply) | SOC 2 / ISO 42001 evidence automation | planned |
| `agentsec.inbox` | Ask-gate consumer — the approval control plane for consequential agent actions (terminal/desktop/CI/webhook; no chat platform required) | last release **v0.1.0** ([archived repo](https://github.com/agentic-suite/agentsec-agentinbox)); in agentsec-core |
| [agentdiff](https://github.com/agentic-suite/agentsec-agentdiff) | Dry-run "would-have-blocked" conversion | planned |

> Status reflects reality. Each component is published as it becomes usable, not before. The earlier
> prototypes (mcplex, agent-tooltrust, ai-loopguard, ai-tierforge, agent-eval-forge) are
> archived too; their code is in agentsec-core.

## Principles

- **Harness-agnostic** — Tier 1 coding agents, agent frameworks, and generic MCP clients.
- **Adopt, don't rebuild** — we build on existing OSS (LiteLLM, agent-scan, sandbox-runtime, Cedar, eBPF tooling).
- **No ML in enforcement paths** — deterministic, auditable policy decisions.
- **No paywalled enforcement, no proprietary formats** — Apache-2.0, open schema, portable policy.
- **Honest results** — [agentdrill](https://github.com/agentic-suite/agentsec-agentdrill) publishes a public,
  reproducible benchmark against the deployed stack, including what we miss (v0.1.0: 73/73 field units, every
  pass grounded).

## Get started

**Install a shipped tool:**

```sh
pip install agentsec-agentpolicy    # policy decision point — then: agentpolicy init
pip install agentsec-agentinbox     # approval control plane — then: agentinbox init
pip install agentsec-agentdrill     # adversarial testing — then: agentdrill quickstart
pip install agentsec-agentwatch     # telemetry + security events
```

**One command installs the Wave 0 stack for Claude Code** — recording first, monitor-only by default:

```sh
npx @agentic-suite/cli init
```

It installs the Claude Code hooks and a local daemon, records every tool call (arguments redacted
by default), and enforces nothing until you opt in. `agentsec init --enforce` turns on the policy
gates.

> **Status:** these are the last releases from the archived repositories and are **installable today**; the one-command CLI **ships with Wave 0
> and is not yet published**. This is the intended UX, published early so we can be held to it.

## Get involved

- Read [`CONTRIBUTING.md`](https://github.com/agentic-suite/.github/blob/main/CONTRIBUTING.md)
- Report vulnerabilities per [`SECURITY.md`](https://github.com/agentic-suite/.github/blob/main/SECURITY.md)
- Build with us — see the org's pinned repositories and discussions.

Licensed under the [Apache License 2.0](https://github.com/agentic-suite/.github/blob/main/LICENSE).
