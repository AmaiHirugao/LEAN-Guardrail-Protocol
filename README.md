<div align="center">
   
# LEAN Guardrail Protocol (LGP)

> An add-on proxy protocol specification and reference architecture that enforces deterministic reasoning and safe tool execution for AI agents (harnesses).


**Lean Guardrail Protocol (LGP)** uses the formal theorem prover [Lean 4](https://github.com/leanprover/lean4) as a strict verification kernel, acting as a plug-and-play interception proxy between AI agents and downstream tools to guarantee deterministic guardrail enforcement without modifying the agent itself.

</div>

---

## Introduction

### Problem Statement: The Limits of Probabilistic Rule Compliance

As AI agents increasingly interact with production databases and external APIs, enforcing strict business rules and safety policies has become critical. However, Large Language Models (LLMs) are inherently probabilistic reasoners—as policy complexity and branching conditions grow, consistent compliance degrades rapidly.

As highlighted in the [freee Developers Hub article on Lean-based agent guardrails](https://developers.freee.co.jp/entry/lean-formal-verification-ai-agent-guardrails), benchmark evaluations such as `τ-bench` (retail domain with `gpt-4o`) show that while single-attempt success (`pass^1`) is roughly 61%, eight-attempt consistency (`pass^8`) drops to approximately 25%.

Conventional guardrail strategies—such as embedding lengthy rules in system prompts or exposing a verification tool that the LLM may invoke at its discretion—leave fundamental vulnerabilities:

- **Prompt Drift and Bypass**: When invoking a guardrail is left to the LLM's judgment, the agent can skip verification and invoke state-mutating tools directly.
- **Lack of Reproducibility**: Given identical preconditions, probabilistic inference produces inconsistent execution paths and validation outcomes across runs.
- **Tight Framework Coupling**: Hardcoding guardrails into individual agent frameworks makes business policies difficult to maintain, audit, and reuse across environments.

### The LGP Approach

**LGP** places **Lean 4**—a mathematically rigorous proof assistant—behind an **interception proxy layer** (e.g., an MCP Proxy) sitting directly on the communication path between the agent and downstream tools. Without requiring modifications to the agent's core implementation, LGP provides a hard physical guarantee: **no state-mutating operation can execute unless its preconditions pass Lean 4 type-checking and axiom verification**.

### Three Core Design Principles

1. **Default Deny at the Transport Layer (Never Trust the LLM)**
   Never rely on prompt instructions to trigger guardrail checks. Any write or state-mutating tool call without a valid cryptographic **Proof Token** is unconditionally blocked at the proxy layer.
2. **Keep Side Effects Outside Lean, Pure Logic Inside Lean**
   All side effects—database queries, external API calls, and user interactions—live outside Lean in the proxy or agent harness. Lean 4 contains only pure, terminating logical predicates and total functions.
3. **Define Target States (Propositions), Not Procedural Scripts**
   Instead of hardcoding rigid step-by-step workflows ("ask A first, then query B"), policies define the **final admissible state** as a formal proposition. If user requirements change mid-conversation, verified facts in the Fact Graph are preserved and only the newly missing preconditions are deterministically computed.

---

## Overview

### Three-Layer Architecture

Rather than exposing an optional helper tool, LGP operates as a three-layer architecture consisting of the **LGP Proxy (Interception Gateway)**, the **Lean 4 Verifier (Verification Sidecar)**, and swappable **Policy Packs (Domain Axioms)**.

```mermaid
flowchart LR
    Agent["AI Agent<br/>(MCP Client)"]
    Proxy["LGP Proxy<br/>(MCP Interception & Gate)"]
    Downstream["Downstream Tools<br/>(Downstream MCP / API)"]
    FactGraph["Fact Graph<br/>(Verified State Store)"]
    Verifier["Lean 4 Verifier<br/>(Type & Axiom Checker)"]
    Policy["Policy Pack<br/>(Prebuilt .olean Axioms)"]

    Agent <-->|"MCP (tools/list, tools/call)"| Proxy
    Proxy -->|"Read allowed / Write gated by Proof Token"| Downstream
    Downstream -.->|"Auto-record Read outputs as ToolFact"| FactGraph
    Proxy <-->|"Record OracleFact & query missing facts"| FactGraph
    FactGraph -->|"JSON Snapshot"| Verifier
    Policy --> Verifier
    Proxy <-->|"Verify Proof / Issue Proof Token"| Verifier
```

### Protocol Primitives

When exposed as an MCP-compatible extension protocol, LGP minimizes surface area to three standard primitives:

| Primitive | Type | Responsibility |
| :--- | :--- | :--- |
| **`lgp/axioms`** | MCP Resource | Exposes the Lean 4 policy module (types, predicates, and target propositions) to the agent so it can construct proofs directly instead of memorizing prose rules in prompts. |
| **`lgp/record_oracle`** (+ Auto Fact Capture) | Fact Graph Update | Downstream `read` tool outputs are automatically intercepted by the proxy and stored as immutable `ToolFact` entries. User confirmations and qualitative LLM judgments are explicitly recorded separately via `lgp/record_oracle` as `OracleFact` entries. |
| **`lgp/verify_proof`** | Proof Verification & Capability Issuance | Accepts a proof tactic from the agent, runs Lean 4 verification against the current Fact Graph, and deterministically returns a compile error, missing facts, or a signed Proof Token. |

`lgp/verify_proof` returns one of three deterministic outcomes:

- **Compile Error (`compile_error`)**: The submitted proof fails Lean 4 type-checking or violates axiom constraints. Diagnostic errors are returned to the agent for proof regeneration.
- **Missing Facts (`missing_facts`)**: Preconditions required to satisfy the proposition are not yet present in the Fact Graph. The proxy deterministically returns the exact missing items (user questions to ask or read tools to invoke).
- **Execution Proof Token (`proof_token`)**: Upon successful verification, the proxy issues a short-lived signed capability token bound to `(session_id, tool_name, args_hash, fact_graph_hash)`. Any write call lacking a matching token is rejected.

### Trust Boundary

LGP enforces strict provenance separation between system-verified data and untrusted LLM or user inputs.

```mermaid
flowchart LR
    subgraph Untrusted["Untrusted Zone"]
        LLM["LLM & User Utterances"]
        Oracle["OracleFact<br/>(User Consent / LLM Judgment)"]
    end

    subgraph Boundary["Verification Boundary (LGP)"]
        Gate["Syntax Guard + Lean 4 Type Check<br/>+ Axiom Whitelist + Token Check"]
        ToolF["ToolFact<br/>(Auto-captured Read Outputs)"]
    end

    subgraph Trusted["Trusted Zone"]
        WriteAPI["Downstream Write API / DB"]
    end

    LLM --> Gate
    Oracle --> Gate
    ToolF --> Gate
    Gate -->|"Execute only with valid Proof Token"| WriteAPI
```

- **`ToolFact` (Tamper-Proof)**: Facts captured directly by the proxy from downstream read-only tools. No endpoint is ever exposed that lets the LLM forge or overwrite a `ToolFact`.
- **`OracleFact` (Auditable)**: Facts representing user consent or non-formalizable qualitative checks (e.g., whether an empathetic response was provided in an urgent scenario). These are explicitly tagged in the Fact Graph and recorded in audit logs.

### Deployment Integration Modes

By decoupling LGP Core (Fact Graph + Lean 4 Verifier) from transport adapters, LGP can be retrofitted into diverse agent ecosystems:

| Integration Mode | Target Environments | Advantages | Considerations |
| :--- | :--- | :--- | :--- |
| **MCP Proxy** | Claude Desktop, Cursor, Gemini CLI, etc. | Zero agent-side code changes; transparently protects all MCP tools | Non-MCP native function calls require a separate wrapper |
| **Hook / Middleware** | LangGraph, Google ADK, Claude Code Hooks | Tight integration with conversation loops and proof-retry logic | Requires a thin framework-specific adapter |
| **API Gateway** | Internal Microservices, Kubernetes | Enforces `X-LGP-Proof-Token` server-side to prevent all client bypasses | Requires token verification middleware on downstream services |

### Team Roles and Responsibilities

| Role | Primary Responsibilities | Anti-Patterns (DON'T) |
| :--- | :--- | :--- |
| **Policy Author**<br/>(Domain & Lean) | Formalize business rules in Lean 4, define `Can<Action>` propositions and `missingFacts`, write unit proofs | Use `IO` side effects or `Float`, bypass termination checks with `partial`, guess ambiguous business specs |
| **Proxy / Adapter Engineer**<br/>(Infrastructure) | Implement tool interception, Fact Graph management, anti-cheat checks, Proof Token validation, sandboxing | Allow the LLM to write theorem signatures, leave unverified bypass routes, cold-build Lean on every call |
| **Agent Engineer**<br/>(LLM & Harness) | Handle user intent extraction, gather missing facts, manage tactic generation and retry loops | Rely on prompts alone for rule compliance, infer `ToolFact` values from conversation text |

---

## Implementation

This section outlines a Minimum Viable Prototype (MVP) built with a TypeScript MCP Proxy and Lean 4 Verifier—modeled on a bank transfer policy (identity verification, balance check, and third-party transfer fee consent)—along with production engineering guidelines.

### 1. Reference MVP Directory Structure

```plaintext
lgp-mvp/
├── lgp.manifest.json               # Tool roles (read/write), required theorems, allowed axioms
├── lean-policy/                    # Lean 4 Policy Pack (precompiled via `lake build` to .olean)
│   ├── lakefile.toml
│   ├── lean-toolchain              # e.g., leanprover/lean4:v4.14.0
│   └── Policy/
│       └── FinanceTransfer.lean    # Domain proposition (CanTransfer) & missingFacts function
└── proxy/                          # TypeScript MCP Proxy + Lean 4 Verifier
    ├── package.json                # Dependencies: @modelcontextprotocol/sdk, zod
    ├── tsconfig.json
    └── src/
        ├── token.ts                # HMAC-SHA256 Proof Token issuance & verification
        ├── factGraph.ts            # Session-scoped Fact Graph (ToolFact / OracleFact isolation)
        ├── verifier.ts             # Syntax guard + Lean 4 verifier + axiom whitelist check
        └── index.ts                # MCP Proxy server (auto read capture + write gate)
```

### 2. Policy Pack and Manifest Specification

#### Manifest (`lgp.manifest.json`)

Declaratively maps downstream MCP tools to LGP roles (`read` / `write`), target Lean theorems, and permitted axioms so policies remain portable across agents.

```json
{
  "protocol": "lgp/0.1",
  "policyPack": "finance-transfer-v1",
  "leanProjectDir": "../lean-policy",
  "leanModule": "Policy.FinanceTransfer",
  "allowedAxioms": ["propext", "Quot.sound", "Classical.choice"],
  "downstream": {
    "command": "node",
    "args": ["../mock-bank-mcp/dist/index.js"]
  },
  "tools": {
    "bank_get_account": {
      "role": "read"
    },
    "bank_transfer": {
      "role": "write",
      "requiresTheorem": "Policy.FinanceTransfer.CanTransfer"
    }
  }
}
```

#### Lean 4 Policy Module (`lean-policy/Policy/FinanceTransfer.lean`)

Policies consist exclusively of pure types, logical propositions, and deterministic helper functions with zero side effects.

```lean
namespace Policy.FinanceTransfer

structure Facts where
  userVerified : Bool
  balance      : Nat
  sameOwner    : Bool
  feeAccepted  : Bool
  deriving Repr

structure TransferReq where
  amount : Nat
  deriving Repr

/-- Domain Axiom: Necessary and sufficient conditions to authorize a transfer -/
def CanTransfer (f : Facts) (req : TransferReq) : Prop :=
  f.userVerified = true ∧
  req.amount > 0 ∧
  req.amount ≤ f.balance ∧
  (f.sameOwner = true ∨ f.feeAccepted = true)

/-- Pure function that deterministically lists missing preconditions -/
def missingFacts (f : Facts) (req : TransferReq) : List String :=
  (if !f.userVerified then ["user_verification"] else []) ++
  (if req.amount == 0 then ["positive_amount"] else []) ++
  (if req.amount > f.balance then ["sufficient_balance"] else []) ++
  (if !f.sameOwner && !f.feeAccepted then ["fee_acceptance_oracle"] else [])

end Policy.FinanceTransfer
```

#### Policy Pack Authoring Conventions

- **Pin Toolchains**: Commit `lean-toolchain` and `lake-manifest.json` to ensure identical Lean 4 versions across development, CI, and production verifiers.
- **Use Integer Arithmetic**: Avoid `Float` for currency, counts, rates, or timestamps. Use `Nat` or `Int` (e.g., minor currency units, basis points, Unix epoch seconds) to prevent floating-point rounding bugs and maximize automation via `omega` and `decide`.
- **Decompose Qualitative Rules**: When a requirement cannot be formally expressed (e.g., "respond empathetically" or "verify reasonable justification"), represent completion of that check as a `Bool` field in `OracleFact` so Lean still enforces that the step was executed.
- **Escalate Specification Gaps**: If formalizing a policy uncovers contradictory or undefined business rules, stop and escalate to domain stakeholders rather than filling gaps by assumption.

### 3. Lean 4 Verifier and Anti-Cheat Defenses

To prevent an agent from altering the theorem statement or cheating with `sorry` or custom axioms, the verifier enforces a **three-layer anti-cheat pipeline**:

1. **Pre-Execution Syntax Guard**: Reject any submission containing forbidden tokens before invoking Lean: `sorry`, `admit`, `axiom`, `unsafe`, `partial`, `opaque`, `import`, `extern`, `implemented_by`, `#eval`, `#print`, `IO`, `macro`, `elab`, `syntax`.
2. **Proxy-Controlled Theorem Synthesis**: Accept only the tactic body following `:= by` from the agent. The proxy always synthesizes `currentFacts`, `targetReq`, and the `theorem` header itself.
3. **Axiom Whitelist Verification**: Append an automated `Lean.collectAxioms` check at the end of the generated file and reject any proof that depends on axioms outside `allowedAxioms` (`propext`, `Quot.sound`, `Classical.choice`)—specifically blocking `sorryAx` and injected axioms.

```lean
-- Generated by LGP Proxy; only the sanitized tactic body is inserted under `:= by`
import Lean
import Policy.FinanceTransfer

namespace LGPSubmission

def currentFacts : Policy.FinanceTransfer.Facts := {
  userVerified := true
  balance      := 100000
  sameOwner    := false
  feeAccepted  := true
}

def targetReq : Policy.FinanceTransfer.TransferReq := {
  amount := 50000
}

theorem canTransferProof : Policy.FinanceTransfer.CanTransfer currentFacts targetReq := by
  simp [Policy.FinanceTransfer.CanTransfer]

end LGPSubmission

open Lean in
#eval show MetaM Unit from do
  let allowed : List Name := [`propext, `Quot.sound, `Classical.choice]
  let axioms ← Lean.collectAxioms `LGPSubmission.canTransferProof
  let forbidden := axioms.toList.filter (fun ax => !allowed.contains ax)
  if !forbidden.isEmpty then
    throwError s!"FORBIDDEN_AXIOMS: {forbidden}"
  IO.println "LGP_VERIFIED_OK"
```

### 4. MCP Proxy Interception and Execution Flow

The MCP Proxy (`proxy/src/index.ts`) behaves as a standard MCP server to the agent while transparently mediating downstream tools:

- **`tools/list` Interception**: Fetches downstream tool schemas and injects a required `_lgp_proof_token` property into every tool marked `role: "write"` in `lgp.manifest.json`, while registering `lgp_record_oracle` and `lgp_verify_proof`.
- **`tools/call` Interception**:
  - For `role: "read"` tools, forwards the call downstream and automatically extracts JSON responses into `FactGraphStore` as `ToolFact` entries.
  - For `role: "write"` tools, verifies the `HMAC-SHA256` signature, expiration, and exact scope (`sessionId`, `toolName`, `argsHash`, `factGraphHash`) of `_lgp_proof_token`. Any mismatch or missing token returns `LGP_BLOCKED` without touching the downstream server.

```mermaid
sequenceDiagram
    participant Agent as AI Agent
    participant Proxy as LGP MCP Proxy
    participant FG as Fact Graph
    participant Lean as Lean 4 Verifier
    participant Bank as Downstream MCP (Bank)

    Agent->>Proxy: bank_transfer(amount=50000) [no token]
    Proxy-->>Agent: LGP_BLOCKED: missing _lgp_proof_token

    Agent->>Proxy: bank_get_account()
    Proxy->>Bank: bank_get_account()
    Bank-->>Proxy: { userVerified: true, balance: 100000, sameOwner: false }
    Proxy->>FG: Auto-record ToolFact
    Proxy-->>Agent: Account details

    Agent->>Proxy: lgp_verify_proof(bank_transfer, amount=50000, tactic)
    Proxy->>FG: Check missingFacts(50000)
    FG-->>Proxy: ["fee_acceptance_oracle"]
    Proxy-->>Agent: status: missing_facts (fee consent required)

    Note over Agent: Confirm transfer fee with user
    Agent->>Proxy: lgp_record_oracle(feeAccepted=true)
    Proxy->>FG: Record OracleFact
    Proxy-->>Agent: status: recorded

    Agent->>Proxy: lgp_verify_proof(bank_transfer, amount=50000, tactic="simp [...]")
    Proxy->>Lean: Syntax check + theorem synthesis + axiom whitelist
    Lean-->>Proxy: LGP_VERIFIED_OK
    Proxy-->>Agent: status: verified (_lgp_proof_token issued)

    Agent->>Proxy: bank_transfer(amount=50000, _lgp_proof_token=...)
    Proxy->>Proxy: Verify signature, argsHash & factGraphHash
    Proxy->>Bank: bank_transfer(amount=50000)
    Bank-->>Proxy: Transfer completed
    Proxy-->>Agent: Transfer completed
```

### 5. Security, Performance, Testing, and Audit Standards

Before deploying LGP to production, verify compliance with the following operational standards.

#### Security & Anti-Cheat Checklist

- **Sandboxed Verifier Execution**: Run Lean 4 verification processes inside isolated containers with `--network=none`, a read-only root filesystem, strict CPU/memory caps, and hard execution timeouts (5–15 seconds).
- **One-Time Proof Token Consumption**: Include a unique token ID (`jti`) and short TTL (60–120 seconds) in every Proof Token. Immediately invalidate each token upon its first write execution to prevent replay attacks.
- **Natural Language Boundary (Human-in-the-Loop)**: Lean guarantees logical soundness given a proposition and Fact Graph, not that natural language intent was translated accurately. For high-impact writes, render the Lean-verified final parameters (amount, recipient, fees) back into natural language for explicit user confirmation prior to execution.

#### Latency Optimization

- **Prebuilt `.olean` Artifacts**: Always run `lake build` in CI/CD and bundle precompiled `.olean` modules into the verifier image.
- **Persistent Lean Workers**: Avoid cold-starting `lake env lean` (multi-second overhead) on every interactive turn. Use a warm Lean worker pool (REPL / LSP-based incremental verification) to keep verification latency within a few hundred milliseconds.

#### Three-Stage Testing Strategy & Audit Logging

| Stage | Scope & Acceptance Criteria |
| :--- | :--- |
| **1. Policy Unit Tests (Lean)** | Verify valid scenarios via `example` proofs and simultaneously prove **negated propositions (`¬ CanTransfer ...`)** for invalid inputs to catch overly permissive rules. |
| **2. Anti-Cheat & Gate Tests (Proxy)** | Automate tests verifying that `sorry`, custom `axiom` injection, missing tokens, post-issuance argument tampering (even by `1`), and expired or replayed tokens are all rejected. |
| **3. Reproducibility Tests (E2E)** | Execute identical scenarios repeatedly (`pass^k` evaluation) and assert zero policy-violating write executions despite probabilistic LLM variance. |

Every authorized write execution must emit structured **audit log fields** enabling full post-hoc replay and verification:

- `policyPackVersion` (exact version of the evaluated Policy Pack)
- `factGraphSnapshot` (complete Fact Graph state including all `ToolFact` values)
- `oracleFacts` (explicitly recorded user consents and qualitative LLM judgments)
- `submittedTactic` (the verified Lean 4 proof tactic)
- `tokenJti` (unique identifier of the consumed Proof Token)
