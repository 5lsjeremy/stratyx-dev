# 12 — Onboarding & Developer Guide

## 12.1 Learning Path

The following four-week learning progression is designed for software engineers with TypeScript or Python experience who are new to the Stratyx platform.

| Week | Focus | Goals & Activities | Completion Criteria |
| --- | --- | --- | --- |
| Week 1 | Foundations & Quickstart | Read Sections 1–2. Install the runtime. Build a working hello-world pipeline. Write your first custom module. Run the test suite. | A working pipeline that classifies a text signal and returns a structured response. All tests pass. |
| Week 2 | Layers, Routing & StratyxScript | Read Sections 3–5. Build a multi-layer pipeline with at least two feature layers. Write StratyxScript routing rules. Use the StratyxScript REPL for debugging. | A pipeline with at least two feature layers activated by different intent patterns. StratyxScript expressions used for routing and tested in the REPL. |
| Week 3 | Temporal Engine, Provenance & Streaming | Read Sections 6–9. Implement a streaming module. Schedule a deferred task with ctx.schedule(). Query the provenance ledger using StratyxScript. Run stratyx verify on a trace. | A streaming module with backpressure handling. At least one scheduled task. A verified provenance trace. |
| Week 4 | Production & Advanced Patterns | Read Sections 10–12. Configure PostgreSQL provenance backend. Set up observability (metrics + health endpoints). Implement the circuit breaker pattern for an external module. Prepare a production build. | A production-deployable project with PostgreSQL provenance, health endpoints configured, and a circuit-broken external module. |

## 12.2 Key Mental Models

These five mental models, once internalized, unlock an intuitive understanding of Stratyx and significantly reduce the time spent debugging and designing.

- "Everything is a signal." Treat every input as a signal, regardless of its transport origin. A WebSocket message, a gRPC call, an event bus message, a scheduled task firing — all are signals. This unification simplifies reasoning about how data enters the system and ensures the same routing, provenance, and schema validation logic applies universally.

- "Intent, not instruction." Declare what you want to happen, not how to make it happen. Define that a commerce.purchase intent should activate the checkout layer — not the specific sequence of function calls. The runtime resolves the how. This declarative stance makes routing rules readable, testable, and composable without deep knowledge of the execution internals.

- "Immutable payloads, mutable sessions." A payload flowing through the pipeline is never modified in place. Modules produce new payloads; the runtime merges them. Sessions, on the other hand, are the sanctioned location for mutable state — slot values, conversation history, accumulated context. When you need to remember something across module executions, put it in the session. When you need to pass data between modules in the same turn, return it in the payload.

- "Trust the trace." When debugging a pipeline, the provenance trace is the authoritative account of what happened, in what order, with what data. Before making assumptions about why a pipeline produced unexpected output, read the trace. The trace tells you exactly which modules executed, what each received as input (via inputHash), what each returned as output (via outputHash), and in what temporal order. Every answer to "what happened?" is in the trace.

- "Time is a first-class citizen." The runtime maintains three independent time domains simultaneously. When you write code that depends on order — "A happened before B," "this event is within the last hour," "replay from this point" — always ask which time domain you mean. Wall clock for human-readable scheduling and TTL. Logical time for within-session ordering. Causal time for distributed, multi-session ordering. Choosing the wrong domain is one of the most common sources of subtle bugs in distributed agent systems.

## 12.3 Common Patterns

### Pattern: Classifier → Feature Layer Fan-out → Aggregation

The most common architectural pattern in Stratyx. The core layer classifies the intent; multiple feature layers handle sub-domains (commerce, support, content); the terminal layer aggregates. Use multi-route ambiguity strategy when signals can validly span multiple domains.

### Pattern: External Enrichment with Circuit Breaker

When an external module calls a potentially unreliable third-party service, wrap it with the built-in circuit breaker policy. Configure via meta.retryPolicy and meta.circuitBreaker in the module definition. The circuit opens after N consecutive failures and remains open for a configured duration, protecting the pipeline from cascading failures caused by a slow or unavailable dependency.

### Pattern: Multi-Turn Session with Slot Filling

For agents that need to collect information across multiple turns (e.g., collecting name, date, and preference before booking), use session slots as the accumulation mechanism. Each turn's module reads the current slot state from ctx.session.slots, fills additional slots based on the signal, and writes them back. The routing rule checks for required slot completeness before routing to the terminal action layer.

### Pattern: Async Webhook Response with Deferred Payload

For long-running operations (document processing, batch jobs), accept the signal and immediately return an acknowledgment with a task ID. Use ctx.schedule() to queue the actual processing. When processing completes, emit the result via the session event bus or an external webhook. The provenance trace links the original signal to the deferred task and its eventual completion.

## 12.4 Common Pitfalls

| Pitfall | What Happens | How to Avoid |
| --- | --- | --- |
| Mutating the input payload directly | The mutation is silently ignored (inputs are frozen). The module's output is missing the expected changes. Debugging is confusing because the input looks modified in the module code but not in the next module. | Always return a new object from execute(). Never assign to input.*. Enable strict TypeScript mode — readonly types on inputs will catch this at compile time. |
| Blocking the event loop in a module | The module's synchronous blocking call (e.g., a CPU-intensive loop, a synchronous file read) blocks all other signal processing in the runtime, causing latency spikes across all concurrent sessions. | Declare CPU-intensive modules with execution: 'async' and use await with setImmediate() yield points for long loops. Use worker threads for truly CPU-bound work. |
| Ignoring TTL in payload design | A payload with a short TTL (e.g., 5 seconds) is created and then queued behind a batch of low-priority payloads. By the time it is dequeued, it has expired — the user receives a timeout error even though the system was not truly overloaded. | Set TTL proportionally to the expected processing time plus queue depth at the declared priority. Use high or critical priority for time-sensitive signals. Monitor stratyx_payload_expired_total metric. |
| Overloading the Core Layer | Adding business logic modules to the Core Layer means they run for every single signal, including health checks, system events, and unauthenticated requests — degrading throughput and making the Core Layer brittle. | Core Layer modules must be lightweight (normalization, classification, session initialization only). All business logic belongs in Feature Layers with appropriate activateWhen guards. |
| Skipping output schema validation in module definitions | Modules without declared output schemas bypass the runtime's schema validation. If a module returns unexpected data, downstream modules fail with cryptic errors rather than a clear SCHEMA_VIOLATION at the source. | Always declare the output schema. Use the strictest Zod definitions possible. Run stratyx test module <id> to verify schema compliance before deployment. |

## 12.5 Debugging Guide

Step 1: Inspect the session. Use stratyx inspect session ses_XXX to view the current session state: slot values, logical clock, active layers, and the most recent signal/response pairs.

$ stratyx inspect session ses_01J2K9XN0Y4W5D8C1F3E
Session: ses_01J2K9XN0Y4W5D8C1F3E
  State:      ACTIVE
  Turns:      3
  Logical:    clock=14
  Slots:      { accountId: "acc_xyz789", issueType: "order-status" }
  Last intent: support.order_inquiry (confidence: 0.93)
  Last trace:  trc_01J2K9XNRY5P6Q7A2D4H

Step 2: Read the trace. Use stratyx inspect trace trc_XXX to view every provenance event in the trace, in logical order, with input/output hashes and durations.

Step 3: Use the StratyxScript REPL. Load the trace into the StratyxScript REPL and run queries against the payload state at any point in execution. Use \explain to understand why a routing rule did or did not activate.

Step 4: Check module test output. Run stratyx test module <id> — if the module passes in isolation, the issue is in how the payload reaches the module (schema extraction, merge strategy, StratyxScript path). If the module fails, the bug is in the module logic itself.

Step 5: Replay with --dry-run. If the above steps don't pinpoint the issue, use stratyx replay --session ses_XXX --from-logical <tick> --dry-run to re-execute from a known good state and observe where behavior diverges.

## 12.6 Configuration Reference

// stratyx.config.ts — fully annotated
import { defineConfig } from '@stratyx/runtime';

export default defineConfig({

  runtime: {
    mode: 'production',         // 'development' | 'production' | 'test'
    port: 4200,                 // HTTP + WebSocket port (default: 4200)
    adminPort: 4201,            // Health + metrics port (default: 4201)
    grpcPort: 50051,            // gRPC port (default: 50051, set false to disable)
    logLevel: 'info',           // 'debug' | 'info' | 'warn' | 'error'
    hotReload: false,           // Enable hot reload in production (default: false)
    drainTimeoutMs: 30000,      // Graceful shutdown drain timeout (default: 30s)
  },

  layers: [                     // Ordered list of layer file paths
    './layers/core.layer.ts',
    './layers/auth.middleware.layer.ts',
    './layers/commerce.layer.ts',
    './layers/support.layer.ts',
    './layers/terminal.layer.ts',
  ],

  modules: {
    autoDiscover: true,         // Auto-load all *.module.ts files in modules/ (default: true)
    paths: ['./modules/'],      // Additional explicit module directories
  },

  intents: {
    registry: './intents/',     // Intent schema registry directory
    confidenceThreshold: 0.72,  // Minimum confidence for intent resolution (default: 0.70)
    ambiguityStrategy: 'highest-confidence',  // See Section 7.5
    maxForks: 4,                // Max parallel forks for multi-route strategy
  },

  payloads: {
    registry: './payloads/',    // Payload schema directory
    strictVersioning: true,     // Reject payloads with unregistered schema versions
  },

  temporal: {
    clock: 'all',               // 'wall' | 'logical' | 'causal' | 'all'
    sessionLogicalClockStart: 0, // Starting value for session logical clocks
    snapshotInterval: 100,       // Auto-snapshot every N logical ticks
  },

  provenance: {
    enabled: true,              // Cannot be false in production mode
    store: 'postgres',          // 'memory' | 'postgres' | 's3' | 'custom'
    postgres: {
      connectionString: process.env.DATABASE_URL,
      poolSize: 10,
    },
    bufferSize: 100,            // Events buffered before force-flush (default: 100)
    flushIntervalMs: 1000,      // Auto-flush interval (default: 1000ms)
  },

  observability: {
    metrics: { enabled: true, path: '/metrics' },
    tracing: { enabled: true, exporter: 'otlp', endpoint: process.env.OTEL_ENDPOINT },
    health: { liveness: '/healthz', readiness: '/readyz' },
  },

  security: {
    auth: {
      enabled: true,
      provider: 'jwt',          // 'jwt' | 'api-key' | 'custom'
      jwksUri: process.env.JWKS_URI,
      requiredScopes: ['stratyx:read'],
    },
    payloadSizeLimit: '10mb',   // Max raw payload size (default: 10mb)
    rateLimiting: {
      enabled: true,
      windowMs: 60000,
      maxRequests: 1000,
    },
  },
});

## 12.7 CLI Reference

| Command | Syntax | Description |
| --- | --- | --- |
| stratyx init | stratyx init <name> [--template <tpl>] | Scaffold a new Stratyx project. Templates: minimal, conversational, pipeline, full. |
| stratyx dev | stratyx dev [--port <n>] | Start the development server with hot reload and debug logging. |
| stratyx build | stratyx build [--out <dir>] | Compile and bundle the project for production. Outputs to dist/ by default. |
| stratyx start | stratyx start [--config <path>] | Start the runtime in production mode. Reads from dist/. |
| stratyx test | stratyx test [--watch] [--coverage] | Run the test suite. Supports watch mode and coverage reporting. |
| stratyx test module | stratyx test module <module-id> | Run tests for a specific module with mock context injection. |
| stratyx qsl | stratyx qsl [--trace <id>] | Open the interactive StratyxScript REPL. Optionally pre-load a trace by ID. |
| stratyx inspect session | stratyx inspect session <session-id> | Display the current state of a session: slots, clock, last intent, last trace. |
| stratyx inspect trace | stratyx inspect trace <trace-id> [--format json\|table] | Display all provenance events in a trace in logical order. |
| stratyx verify trace | stratyx verify trace <trace-id> | Cryptographically verify the hash chain integrity of a trace. |
| stratyx verify all | stratyx verify all [--within <duration>] [--exit-on-broken] | Verify all traces within a time window. Exits non-zero if any chain is broken. |
| stratyx replay | stratyx replay --session <id> [--from-logical <n>] [--dry-run] | Replay a session from a logical clock position, optionally in dry-run mode. |
| stratyx export provenance | stratyx export provenance [--session <id>] [--format json] [--output <file>] | Export provenance data to a file for compliance or audit purposes. |
| stratyx module list | stratyx module list [--filter <tag>] | List all registered modules with their versions and side-effect classes. |
| stratyx module add | stratyx module add <module-id> [--template <tpl>] | Scaffold a new module file in the modules directory. |
| stratyx module remove | stratyx module remove <module-id> | Remove a module from the registry and delete its file (with confirmation prompt). |
| stratyx layer list |  | List all registered layers with their types, priorities, and activation conditions. |
| stratyx version |  | Display the CLI version, runtime version, and Node.js/Python version. |

## 12.8 Migration from Stratyx 1.x

Migration from Stratyx 1.x to 2.x is a significant undertaking due to the complete redesign of the execution model. The automated migration tooling handles the mechanical conversions; manual review is required for routing logic and any custom filter expressions.

- Run the migration analyzer. stratyx migrate analyze --from 1.x scans your existing codebase and produces a migration report listing all DAG node definitions, filter expressions, and module signatures that require conversion.

- Convert DAG nodes to module definitions. Each 1.x DAG node becomes a 2.x module with an explicit input and output schema. Run stratyx migrate convert-dag ./dag-nodes/ to auto-generate module stubs. Manually add schema declarations to each stub.

- Convert DAG edges to layer definitions. The connections between DAG nodes become the module ordering within a layer. Group related nodes into logical layers. Each 1.x DAG pipeline typically maps to one or more feature layers.

- Replace ad-hoc filter expressions with StratyxScript. Every custom filter expression in 1.x must be rewritten as a StratyxScript expression. Use the StratyxScript REPL to test each expression against representative payloads before deploying.

- Adopt the Payload Envelope. Wrap all existing untyped JSON payloads with the 2.x envelope structure. Define schema IDs for each payload type. Register schemas in the payloads directory.

- Enable the provenance system. Set provenance.enabled: true in the new config. Configure a storage backend (start with memory for testing, switch to postgres before production).

- Update module signatures to the 2.x API. Replace the 1.x handler(input, context) signature with the 2.x execute({ input, ctx }) destructured form. Update context API calls: context.emit → ctx.emit, context.log → ctx.log, etc.

- Test against production traces. Export a sample of 1.x production traces, replay them against the 2.x runtime using stratyx replay, and compare output payloads. Investigate any divergence in behavior.

| Important The 2.x runtime cannot run 1.x module files — they will fail at startup validation. Complete the module conversion before attempting to start the 2.x runtime with a migrated project. The migration tooling creates backup copies of all original 1.x files in .stratyx/migration-backup/ before making changes. |
| --- |

## 12.9 Getting Help

The Stratyx developer community spans several channels. When seeking help, always include the output of stratyx version, a sanitized excerpt of your stratyx.config.ts, and the relevant trace ID (if the issue is a runtime behavior question).

| Resource | Best For | Response Time |
| --- | --- | --- |
| GitHub Discussions (github.com/stratyx-io/stratyx/discussions) | Architecture questions, design guidance, feature requests, sharing patterns | Community-driven; typically 24-48h |
| Discord Server (discord.gg/stratyx) | Real-time help, quick questions, community support, release announcements | Often minutes during business hours |
| GitHub Issues (github.com/stratyx-io/stratyx/issues) | Bug reports with reproducible examples. Use the bug report template. | Triaged within 2 business days |
| Enterprise Support (support.stratyx.io) | Production incidents, SLA-backed support, private security disclosures | Per contract SLA |

Writing a good bug report: A useful bug report includes (1) the Stratyx version string from stratyx version, (2) a minimal reproducible example — the smallest config, module, and signal that triggers the bug, (3) the exact error output or unexpected behavior description, (4) a trace ID if the bug manifests at runtime, and (5) the expected vs. actual behavior. Reports without a reproducible example take significantly longer to triage.

| Note For security vulnerabilities, do not open a public GitHub Issue. Use the private security disclosure process at security.stratyx.io or email security@stratyx.io with the subject line [SECURITY] . The team acknowledges disclosures within 24 hours and targets a patch within 14 days for confirmed critical vulnerabilities. |
| --- |

Stratyx 2.x Documentation   ·   Version 2.x Release Candidate   ·   July 2026
 This document is the primary authoritative reference for the Stratyx 2.x runtime.
 All content is original. No content is derived from or reproduced from external sources.