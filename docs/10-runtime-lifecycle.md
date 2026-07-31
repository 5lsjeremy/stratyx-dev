# 10 — Runtime Lifecycle

## 10.1 Startup Sequence

The Stratyx runtime startup is a fully synchronous, ordered initialization sequence. Each step must complete successfully before the next begins. A failure at any step halts startup with a detailed error report indicating the failed step and the specific validation that failed.

- Load and validate stratyx.config.ts. Parse the configuration file, apply defaults, and validate all required fields. Unknown keys emit warnings (not errors). Invalid values — e.g., an unknown store type, an invalid port number — cause immediate startup failure.

- Initialize provenance backend. Connect to the configured provenance store (memory, postgres, s3, or custom). For postgres, run pending schema migrations. Verify write access by writing a RUNTIME_STARTING sentinel event.

- Initialize temporal engine and synchronize clocks. Initialize the wall-clock source, create the session logical clock factory, and initialize the vector clock registry. For distributed deployments, synchronize the vector clock with the cluster's shared state.

- Register and validate all intent schemas. Load all files from the configured intents directory. Validate each intent schema against the intent type definition. Check for ID conflicts. Build the wildcard-aware routing trie.

- Load payload schema registry. Load all payload schema definitions. Build the schema compatibility matrix for version checking. Validate all @MAJOR.MINOR.PATCH version strings.

- Instantiate and validate all module definitions. Load all module files from the modules directory and any explicitly referenced module paths. Validate input/output schemas. Validate side-effect class declarations against the module's dependency graph. Verify module version strings follow semver. Register each module in the module version registry.

- Compose layers and validate routing graph. Load all layer definition files. Compose each layer's module pipeline. Validate that all referenced module IDs exist in the registry. Compile and validate all StratyxScript activation expressions. Check for routing loops (a layer A whose only route leads back to layer A via events).

- Start session manager and restore in-progress sessions. Initialize the session store connection. Query for sessions in OPENING or ACTIVE state from the previous runtime instance. Restore these sessions and resume their logical clocks from the last persisted snapshot.

- Bind Edge Layer transports. Start the HTTP server (default port 4200), WebSocket server (same port, separate path), and gRPC server (default port 50051) as configured. Register all transport adapters.

- Emit RUNTIME_READY event. Write the RUNTIME_READY provenance event. Update the /readyz health endpoint to return HTTP 200. The runtime is now accepting signals.

## 10.2 Request Processing Lifecycle

The following describes the complete lifecycle of a single request from signal receipt to response emission:

- Transport receipt. The transport adapter (HTTP, WebSocket, gRPC) receives the raw payload and normalizes it to a JSON-compatible structure.

- Edge processing. Schema detection, encoding normalization, size validation, and Payload Envelope construction. The SIGNAL_RECEIVED provenance event is emitted.

- Session resolution. Determine whether the signal belongs to an existing session (via session token or session ID in the payload headers) or requires a new session. Create or restore the session accordingly.

- Intent resolution. Core Layer executes: normalization, classification, confidence thresholding. The INTENT_RESOLVED provenance event is emitted.

- Layer activation evaluation. All non-core, non-terminal layers' activateWhen StratyxScript expressions are evaluated. The activation set is assembled and ordered by priority.

- Middleware layer execution. Auth, rate limiting, and other middleware layers execute in priority order. A middleware layer may reject the signal (e.g., unauthorized) — in this case, execution skips to the terminal layer with an error payload.

- Feature layer execution. The selected feature layer (or layers, in multi-route mode) executes its module pipeline. Provenance events are emitted for each module start, completion, and payload mutation.

- Terminal layer execution. The terminal layer formats the response payload, serializes it according to the transport's content type, and emits it via the response transport.

- Provenance flush. Any buffered provenance events are flushed to the storage backend. The SESSION_CLOSED event is emitted if the session was closed by the terminal layer.

- Response delivery. The serialized response is written to the transport channel. HTTP connections are released. WebSocket channels remain open for the next signal in the session.

## 10.3 Session Lifecycle

Sessions are the multi-turn execution context that links related signals from the same user or agent interaction. A session persists slot values, conversation history, logical clock state, and accumulated provenance events across multiple signal/response turns.

| State | Description | Transitions To |
| --- | --- | --- |
| OPENING | Session has been created but has not yet received its first signal. Brief transient state. | ACTIVE (on first signal), EXPIRED (if no signal arrives before session TTL) |
| ACTIVE | Normal operating state. Session is receiving and processing signals. | DRAINING (on explicit close request), EXPIRED (on TTL expiry) |
| DRAINING | A close request has been received. No new signals are accepted. In-flight processing completes normally. | CLOSED (when all in-flight executions complete) |
| CLOSED | All execution complete. Session data may be archived. A SESSION_CLOSED provenance event is the final event in the trace. | Terminal — no further transitions |
| EXPIRED | Session TTL elapsed while in OPENING or ACTIVE state. In-flight requests are terminated. Equivalent to CLOSED for provenance purposes, but tagged with closeReason: 'ttl-expired'. | Terminal — no further transitions |

## 10.4 Hot Reload Lifecycle

Hot reload enables zero-downtime module updates in development and controlled production environments. The following steps describe the hot reload process triggered by a module file change:

- The file system watcher detects a change to a module file

- The new module definition is loaded and validated against the module contract (schema compliance, side-effect declarations, version string)

- The version bump is validated: a breaking schema change must increment the major version

- The new module version is registered in the module registry alongside the existing version

- In-flight sessions that are currently executing the old module version are allowed to complete with the old version

- All new sessions and new signal arrivals in existing sessions are routed to the new module version

- The old module version's reference count is tracked; when it reaches zero (no in-flight sessions using it), it is garbage-collected from the registry

| Note Hot reload is enabled by default in development mode. In production mode it is disabled by default and must be explicitly enabled with runtime.hotReload: true . Use the hot-reload management API endpoint ( POST /admin/reload ) to trigger hot reload in production without file-system watchers. |
| --- |

## 10.5 Graceful Shutdown

The shutdown sequence ensures no in-flight requests are dropped and no provenance data is lost. Initiate with SIGTERM or the stratyx stop CLI command.

- Stop accepting new signals. Close the listening socket on all transport ports. Update /readyz to return HTTP 503. Signals arriving at the transport after this point receive an HTTP 503 or connection refused error.

- Drain active sessions. Allow all ACTIVE sessions to complete their current in-flight signal processing. New signals to these sessions are rejected with a "runtime draining" error. The drain timeout (default: 30 seconds) is configurable via runtime.drainTimeoutMs. Sessions not completing within the drain window are forcefully terminated with state persistence.

- Flush provenance buffer. Flush all buffered provenance events to the storage backend. Wait for backend confirmation of write completion.

- Snapshot temporal state. Persist the current temporal engine state (logical clock values for all active sessions, vector clock registry) to the temporal store for recovery on next startup.

- Close storage connections. Gracefully disconnect from all storage backends (provenance store, session store, temporal store).

- Emit RUNTIME_SHUTDOWN event. Write the final RUNTIME_SHUTDOWN sentinel provenance event. The provenance backend connection is closed immediately after this write.

## 10.6 Health & Observability

The Stratyx runtime exposes standard health endpoints and OpenTelemetry-compatible metrics on a separate admin port (default: 4201).

| Endpoint | Method | Description | Success Criteria |
| --- | --- | --- | --- |
| /healthz | GET | Liveness probe. Returns HTTP 200 if the process is alive and the event loop is not blocked. | HTTP 200. Kubernetes liveness probe: restarts the pod on non-200. |
| /readyz | GET | Readiness probe. Returns HTTP 200 only when the runtime has completed startup (after step 10) and is not draining. | HTTP 200. Kubernetes readiness probe: removes pod from service on non-200. |
| /metrics | GET | Prometheus-compatible metrics exposition in OpenMetrics format. Scraped by OpenTelemetry collector. | HTTP 200 with metric data. Scrape interval: 15s recommended. |

Key metrics exposed via /metrics:

| Metric Name | Type | Description |
| --- | --- | --- |
| stratyx_signal_throughput_total | Counter | Total signals processed, labeled by source and intent namespace |
| stratyx_intent_resolution_latency_ms | Histogram (p50, p95, p99) | End-to-end latency of the intent resolution pipeline in milliseconds |
| stratyx_module_execution_duration_ms | Histogram (p50, p95, p99) | Module execution time, labeled by module ID and version |
| stratyx_session_count | Gauge | Current number of sessions by state (ACTIVE, DRAINING) |
| stratyx_provenance_write_latency_ms | Histogram | Provenance event write latency to the storage backend |
| stratyx_module_error_total | Counter | Total module errors, labeled by module ID and error code |
| stratyx_external_call_duration_ms | Histogram | External call latency from external modules, labeled by endpoint domain |

## 10.7 Error Taxonomy

| Error Code | Layer | Description | Recovery Strategy |
| --- | --- | --- | --- |
| SIGNAL_INVALID | Edge | Incoming signal fails schema detection, size limits, or encoding normalization | Reject at Edge. Return HTTP 400. No session created. Log for diagnostics. |
| INTENT_UNRESOLVABLE | Orchestration | No intent exceeds the confidence threshold and no fallback route is configured | Route to general.fallback if configured, else return HTTP 422 with the low-confidence candidates. |
| SCHEMA_VIOLATION | Execution | A module's returned output does not match its declared output schema | Invoke onError() handler. If unhandled, propagate to layer error boundary. Emit MODULE_FAILED event. |
| MODULE_TIMEOUT | Execution | A module exceeds its configured execution timeout (default: 5000ms for async, 10000ms for external) | Invoke onTimeout() handler. If unhandled, treat as MODULE_FAILED and propagate. |
| MODULE_CRASH | Execution | A module throws an uncaught synchronous exception (not a Promise rejection) | Isolate within module execution context. Invoke onError(). Emit MODULE_FAILED with stack trace hash. |
| LAYER_ERROR | Execution | A layer's error boundary is triggered (module error not resolved by module's own onError handler) | Invoke layer's onError hook. If unresolved, propagate to Orchestration Layer with full trace context. |
| ROUTING_LOOP | Orchestration | A circular routing path is detected at runtime (event emission creates a cycle) | Terminate the cyclic execution. Emit error event with cycle description. This is a configuration error — fix routing rules. |
| PROVENANCE_WRITE_FAILED | Persistence | The provenance backend returns an error on event write | Buffer events in memory and retry with exponential backoff. Alert via observability exporter. Do not drop events. |
| TEMPORAL_INCONSISTENCY | Temporal | A vector clock merge produces a state inconsistent with causal ordering guarantees | Log the inconsistency with full clock state. Fall back to wall-clock ordering for this event. Alert for investigation. |
| SESSION_EXPIRED | Orchestration | A signal arrives for a session that has expired or been closed | Create a new session if the signal is stateless-compatible. Return HTTP 410 (Gone) if session continuity is required. |

Stratyx 2.x Documentation   ·   Section 11: Examples