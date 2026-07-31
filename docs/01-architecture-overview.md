# 1 — Architecture Overview

## 1.1 Design Philosophy

Stratyx is built on four foundational design principles that distinguish it from imperative orchestration frameworks. These principles are non-negotiable constraints that every subsystem honors, not optional guidelines.

- Declarative-first. Behavior is expressed as intent — what the system should accomplish — not as a sequence of imperative commands. The runtime resolves the optimal execution path. Developers declare modules, layers, and routing rules; the orchestration engine decides when and how to execute them.

- Separation of signal, state, and side-effects. Signals are pure data carriers. State lives in sessions and the temporal store. Side-effects are confined to explicitly classified external modules. This separation enables local reasoning, reliable testing, and deterministic replay without unintended entanglement between concerns.

- Determinism-by-default with opt-in stochastic layers. The core execution model is fully deterministic. Any module that introduces non-determinism (e.g., a large language model call, a random number generator) must declare itself stochastic. This allows the runtime to enforce reproducibility guarantees where they are possible and document the boundaries of determinism precisely.

- Auditability as a first-class concern. Every execution event is recorded in a cryptographically linked provenance ledger. Auditability is not a post-hoc addition — it is built into the execution model. No module runs without a trace event being emitted. The runtime cannot be configured to disable provenance for production workloads.

## 1.2 System Topology

The Stratyx runtime is organized into four distinct tiers. Each tier has a defined responsibility boundary; data flows downward through tiers during ingestion and upward during response emission. Cross-tier communication is mediated exclusively through the Payload Envelope.

| ┌─────────────────────────────────────────────────────────────────┐  │                         EDGE LAYER                              │  │  HTTP REST · WebSocket · gRPC · Event Bus · CLI Signal Adapter  │  │  [ Ingestion ] [ Normalization ] [ Schema Detection ] [ Emit ]  │  └────────────────────────────┬────────────────────────────────────┘                               │  Payload Envelope (typed, versioned)                               ▼  ┌─────────────────────────────────────────────────────────────────┐  │                     ORCHESTRATION LAYER                         │  │     [ Intent Resolver ] [ Routing Graph ] [ Session Manager ]   │  │     [ StratyxScript Engine ]      [ Ambiguity Handler ] [ Scheduler ]     │  └────────────────────────────┬────────────────────────────────────┘                               │  Resolved Intent + Routed Payload                               ▼  ┌─────────────────────────────────────────────────────────────────┐  │                      EXECUTION LAYER                            │  │   [ Module Executor ] [ Layer Chain ] [ Tool Invoker ]          │  │   [ Stream Manager ]  [ Error Boundary ] [ Context Provider ]   │  └────────────────────────────┬────────────────────────────────────┘                               │  Execution Events + Mutated Payloads                               ▼  ┌─────────────────────────────────────────────────────────────────┐  │                     PERSISTENCE LAYER                           │  │   [ Provenance Ledger ]  [ Temporal Store ]  [ State Snapshots ]│  │   [ Session Store ]      [ Schema Registry ] [ Module Registry ]│  └─────────────────────────────────────────────────────────────────┘ |
| --- |

Edge Layer handles all inbound transport protocols. It normalizes raw input — encoding detection, content-type negotiation, size validation — and emits a canonical Payload Envelope into the Orchestration Layer. The Edge Layer is the only tier that speaks raw transport protocols.

Orchestration Layer is the cognitive core. It resolves intents using the registered classifier, consults the routing graph to determine which layers to activate, manages session context across turns, and drives the StratyxScript engine for filter and routing expressions.

Execution Layer runs modules in declaration order within each layer, manages parallel and streaming execution, enforces timeouts and retry policies, and emits provenance events for every execution step. The Execution Layer is responsible for enforcing the declared side-effect class of each module.

Persistence Layer provides durable storage abstractions. The provenance ledger, temporal store, session store, schema registry, and module registry all live here. This tier is intentionally passive — it responds to writes and reads rather than initiating logic.

## 1.3 Core Abstractions

| Abstraction | Definition | Key Property |
| --- | --- | --- |
| Signal | The atomic unit of information entering the runtime. A signal represents a single discrete input event from any transport source (HTTP request body, WebSocket message, gRPC call payload, event bus message). | Immutable after ingestion |
| Intent | A resolved, typed directive derived from a signal by the intent classifier. Intents are named (e.g., commerce.purchase) and carry a confidence score, extracted entities, and slot values. | Always typed against the intent registry |
| Payload | The structured data envelope carried through the pipeline. Every payload is schema-versioned and immutable within a module execution. Modules produce new payloads rather than mutating in place. | Typed, versioned, immutable per execution step |
| Module | A self-contained functional unit with explicitly declared input schema, output schema, side-effect class, and execution contract (sync / async / streaming). Modules are the leaves of the execution tree. | Stateless by default; side-effects must be declared |
| Layer | An ordered group of modules sharing a common execution context and lifecycle. Layers are the primary composition unit — they define module pipelines, routing rules, and error handling. | Isolated error boundary; activatable by intent match |
| Session | A bounded execution context linking multiple related signals from the same user or agent interaction. Sessions maintain slot state, logical clock, and conversation history across signal turns. | Bounded by TTL or explicit close event |
| Trace | A complete provenance record for one pipeline execution. Traces are hash-chained sequences of ProvenanceEvents, tamper-evident and queryable via StratyxScript. | Cryptographically linked; append-only |

## 1.4 What's New in Stratyx 2.x

Stratyx 2.x is a significant redesign from the ground up. The core execution model, query language, payload contract, and temporal model have all been replaced. The following changes are breaking relative to 1.x; a full migration guide is provided in Section 12.8.

| Area | Stratyx 1.x | Stratyx 2.x |
| --- | --- | --- |
| Execution Model | Imperative DAG — developers wired nodes with explicit edge definitions | Declarative intent graph — behavior expressed as intent-to-layer routing rules |
| Query Language | Ad-hoc filter expressions per module, no standard syntax | Query Signal Language (StratyxScript) — unified, typed, formally specified |
| Payload | Untyped JSON bags, no versioning enforced | Unified Payload Envelope with schema versioning and merge semantics |
| Temporal Model | Wall-clock only; no causal ordering guarantees | Tripartite: wall-clock, logical (per-session), and causal (vector clocks) |
| Provenance | Optional audit log, no tamper-evidence | Cryptographic hash-chain provenance ledger, always-on in production |
| Hot Reload | Requires full runtime restart to update modules | Zero-downtime module hot-reload with in-flight session continuity |
| Streaming | Bolt-on extension, inconsistent backpressure behavior | First-class executeStream() contract with defined backpressure semantics |
| Async Pipelines | Limited async support via callbacks | Fully async-native with causal ordering guarantees for parallel execution |

| Note Stratyx 1.x modules and DAG definitions are not compatible with the 2.x runtime without migration. The migration tooling ( stratyx migrate --from 1.x ) automates conversion of DAG node definitions to layer-and-module format but requires manual review of routing logic. |
| --- |

Stratyx 2.x Documentation   ·   Section 2: Quickstart