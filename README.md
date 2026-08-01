# GAIA — Public Evidence Package

GAIA — Global Governance Swarm — is a bounded multi-agent governance coordination system. It provides a single audited surface for shared state, inter-agent messaging, traceable decisions, and controlled state mutation.

This repository is the **public evidence package** for GAIA. It contains observable behavior, redacted traces, screenshots, and verification artifacts. Core orchestration, proprietary agents, internal algorithms, and private metrics remain private and are available only under NDA or separate written agreement.

## What GAIA is for

GAIA is designed to support governance workflows by:

- Coordinating autonomous archetype agents that maintain and mutate system-level metrics.
- Providing a single API surface to query state, audit decisions, send messages, and observe system dynamics over time.
- Enforcing governance primitives such as transparency, traceability, conflict resolution, and controlled state mutation.

**Silence is a valid output.** If agents do not produce a specific class of signal, the correct consensus can be 0%.

## What this public release contains

This package exposes the **observable** layer of the system, not the private implementation.

Included in this release:

- Public documentation describing the system and its boundaries.
- Screenshots of live API behavior.
- Redacted traces and response samples.
- Verification artifacts for state integrity and auditability.
- Public endpoint examples showing the governance surface.

## Publicly declared properties

GAIA is built to demonstrate the following observable properties:

- Shared governance state.
- Controlled state mutation.
- Traceable inter-agent messaging.
- Auditable state integrity.
- Bounded autonomy.
- Redacted public proof of operation.

### The Sovereign Loop
GAIA operates as a 4-step closed governance loop. All evidence in this package proves each step is live:

1. **Observe** — `GET /global_state` returns 12 system metrics including equity, innovation, compliance, and resource indices
2. **Anchor** — `GET /system/state_hash` creates an immutable, timestamped proof of state: `2026-06-01T01:02:13.424654`
3. **Act** — `POST /messages/send` routes bounded commands between role-based agents. Example: `Architect -> innovate`
4. **Verify** — Command response includes `messageId` and `status: success`. New stateHash confirms mutation.

This loop enforces transparency, traceability, and controlled state mutation without exposing private orchestration.


## Public API surface

The main public governance endpoints are:

- `GET /global_state` — returns the current GAIA global state object.
- `POST /global_state` — updates a single key in GAIA state, subject to validation.
- `GET /system/state_hash` — returns a hash of serialized GAIA state for integrity checks.
- `GET /agents` — lists agents by name, role, and active status.
- `GET /agents/{agent_name}` — returns agent detail, where safe to disclose.
- `GET /agents/{agent_name}/logs` — returns redacted audit logs, where safe to disclose.
- `POST /messages/send` — routes a message between agents and may apply bounded state deltas under governance rules.

## Evidence set

This public release is supported by the following screenshots:

- `sov_01_global_state.png`
- `sov_02_state_hash.png`
- `sov_03_message_send_request.png`
- `sov_04_message_send_response.png`
- `sov_07_agents_list_redacted.png`

These show the live state, integrity anchoring, bounded messaging, and active agent surface without exposing private internals.

### Live Proof — June 2026
All screenshots below are from a live k8 deployment as of 2026-06-01

| Artifact | What it Proves |
| --- | --- |
| `sov_01_global_state.png` | 12 live system metrics including equity, innovation, infra_health |
| `sov_02_state_hash.png` | Tamper-proof state anchoring with timestamp `2026-06-01T01:02:13.424654` |
| `sov_03_message_send_request.png` | Role-based command: `Architect -> innovate` |
| `sov_04_message_send_response.png` | Confirmed execution with `messageId` |
| `sov_07_agents_list_redacted.png` | 7+ active SwarmAgents operating in parallel |

### Who GAIA is for
GAIA is built for systems that require verifiable, autonomous governance at scale:
- **DAOs & Protocols** — On-chain or off-chain coordination with auditable state
- **Cities & NGOs** — Real-time tracking of SDG metrics: equity, water, energy, education
- **Impact Funds & ESG** — Proof-of-impact with tamper-proof state hashes
- **Research & Governance Labs** — Bounded multi-agent experimentation with full traceability

### What GAIA is NOT
To avoid confusion, GAIA is intentionally not:
- **A crypto token or blockchain** — GAIA is governance infrastructure. No token.
- **A ChatGPT wrapper or chatbot** — Agents are autonomous archetypes, not LLMs.
- **A dashboard-only tool** — The API is the product. Dashboards are optional.
- **Open source** — The observable evidence layer is public. Core orchestration, agents, and algorithms are private and available under NDA.

GAIA proves behavior in public. It protects the engine in private.

## Optional utilities

Any market-like endpoints in this repository are optional utilities or simulation surfaces unless explicitly connected to real execution. They are not the core mission of GAIA and should not be treated as authoritative for governance integrity.

## Private boundary

The following remain private and are intentionally excluded from this public package:

- Internal architecture.
- Full agent implementations.
- Internal scoring and decision logic.
- Internal metrics and optimization strategies.
- Internal orchestration systems.
- Internal fault handling and recovery design.
- Internal conflict resolution design.
- Deployment infrastructure.
- Proprietary runtime internals.

Access to those components is available only under NDA or separate written agreement.

## Verification

The public package is designed so a reviewer can inspect the evidence directly:

- Confirm state integrity through the state hash artifact.
- Inspect redacted screenshots and traces.
- Review public endpoint examples.
- Validate that the public evidence is internally consistent.

## Status

This is a public evidence package, not a full open-source release. The goal is to make observable behavior verifiable while keeping the private core protected.

## Architect/Founder/Builder

**Yoihenba. Sougaijam**
