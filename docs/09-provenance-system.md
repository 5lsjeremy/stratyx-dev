# 9 — Provenance System

## 9.1 Design Goals

The Stratyx provenance system is designed around three non-negotiable guarantees:

- Full auditability. Every execution event — signal receipt, module start, module completion, external call, session state change — produces a provenance record. There are no gaps in the event record. It is not possible to configure the runtime to suppress events in production.

- Tamper-evidence. The provenance record is a hash-chained linked list. Every event cryptographically commits to its content and to the hash of the previous event. Any modification of any event — including deletion — is detectable by verifying the chain hash, which can be done by the stratyx verify command or any third party holding the chain.

- Reproducibility. The provenance ledger records sufficient information to exactly reproduce any pipeline execution: the input payload, every module's inputs and outputs (as hashes), all external call responses (as content), and the full temporal context. The replay engine (Section 8.7) uses this data.

## 9.2 The Provenance Ledger

The provenance ledger stores Traces. A Trace is a sequence of ProvenanceEvents linked in a hash chain. The chain is anchored at the SIGNAL_RECEIVED event, which contains the hash of the raw signal payload. Every subsequent event's chainHash field is computed as:

chainHash(event_N) = SHA-256(
  event_N.eventId    +
  event_N.type       +
  event_N.timestamp  +
  event_N.inputHash  +
  event_N.outputHash +
  event_(N-1).chainHash
)

This construction ensures that modifying any event invalidates the chain hash of that event and all subsequent events. The stratyx verify command recomputes each chain hash and compares it to the stored value, reporting the first index at which the chain breaks.

## 9.3 Provenance Event Types

| Event Type | Emitted When | Key Fields |
| --- | --- | --- |
| SIGNAL_RECEIVED | A signal arrives at the Edge Layer and a Payload Envelope is created | signalId, source, schemaId, payloadHash |
| INTENT_RESOLVED | The intent classifier resolves the signal to a typed intent | intentId, confidence, classifierId, ambiguityCount |
| MODULE_STARTED | A module begins execution | moduleId, moduleVersion, inputHash, layerId |
| MODULE_COMPLETED | A module completes execution successfully | moduleId, inputHash, outputHash, durationMs |
| MODULE_FAILED | A module's execute() or executeStream() throws an error | moduleId, errorCode, errorMessage, inputHash |
| LAYER_ACTIVATED | A layer's activateWhen condition evaluates to true | layerId, layerVersion, activationRuleId |
| LAYER_COMPLETED | All modules in a layer complete execution | layerId, durationMs, moduleCount |
| PAYLOAD_MUTATED | A module returns an output that mutates the running payload | moduleId, previousHash, newHash, mergeStrategy |
| SESSION_OPENED | A new session is created for an incoming signal | sessionId, origin, initialPayloadHash |
| SESSION_CLOSED | A session is closed explicitly or expires | sessionId, closeReason, turnCount, durationMs |
| SCHEDULED_TASK_CREATED | A module calls ctx.schedule() and the task is persisted | taskId, targetModule, triggersAt, payloadHash |
| EXTERNAL_CALL_MADE | An external module initiates an external service call | moduleId, endpoint, requestHash, callId |
| EXTERNAL_CALL_RETURNED | The external call completes (success or failure) | callId, statusCode, responseHash, durationMs |

## 9.4 ProvenanceEvent Schema

{
  "eventId": "evt_01J2K9XP4Q5R6S7T8U9V",   // Unique event ID (runtime-generated)
  "type": "MODULE_COMPLETED",                // One of the event types in the table above
  "traceId": "trc_01J2K9XNRY5P6Q7A2D4H",   // Trace this event belongs to
  "sessionId": "ses_01J2K9XN0Y4W5D8C1F3E", // Session this event belongs to
  "timestamp": {
    "wall": "2026-07-30T01:18:05.234Z",
    "logical": 7
  },
  "moduleId": "core.classifier",            // Present for module-level events
  "moduleVersion": "2.1.0",
  "layerId": "core",                        // Layer in which the event occurred
  "inputHash": "sha256:abc123def456...",    // SHA-256 of the serialized input payload
  "outputHash": "sha256:789012ghi345...",   // SHA-256 of the serialized output payload
  "durationMs": 42,                         // Execution duration (MODULE_COMPLETED only)
  "parentEventId": "evt_01J2K9XP4Q5R6S7T", // Immediately preceding event in the trace
  "chainHash": "sha256:xyz789uvw012..."     // Chain integrity hash (see Section 9.2)
}

## 9.5 Provenance Storage Backends

| Backend | Config Value | Suitability | Notes |
| --- | --- | --- | --- |
| Memory | memory | Development & testing only | In-process storage. Lost on restart. Zero configuration. Default when no backend is specified. |
| PostgreSQL | postgres | Production default | Full SQL queryability. Schema migrations managed by Stratyx. Supports StratyxScript-to-SQL translation for provenance queries. Requires PostgreSQL 15+. |
| Amazon S3 / Compatible | s3 | Long-term archival | Append-only. One JSON-L file per trace. Cost-effective for compliance archival. Not suitable for real-time StratyxScript queries (requires batch export first). |
| Custom | custom | Enterprise integrations | Implement the ProvenanceBackend interface: append(event), getTrace(traceId), query(qslExpr). Register via provenance.backend in config. |

## 9.6 Querying Provenance

The PostgreSQL backend exposes the provenance ledger as a queryable data source via StratyxScript. The syntax extends core StratyxScript with a FROM provenance clause:

-- Retrieve all events for a specific trace, ordered by logical time
SELECT * FROM provenance
WHERE traceId == "trc_01J2K9XNRY5P6Q7A2D4H"
ORDER BY timestamp.logical ASC

-- Find all MODULE_FAILED events in the last 24 hours
SELECT eventId, moduleId, timestamp.wall FROM provenance
WHERE type == "MODULE_FAILED"
  AND timestamp.wall WITHIN("PT24H")
ORDER BY timestamp.wall DESC

-- Count external calls per session for auditing
SELECT sessionId, COUNT(eventId) AS externalCallCount FROM provenance
WHERE type == "EXTERNAL_CALL_MADE"
  AND timestamp.wall AFTER("2026-07-01T00:00:00Z")

-- Find all sessions where a specific module failed
SELECT DISTINCT sessionId FROM provenance
WHERE type == "MODULE_FAILED" AND moduleId == "commerce.payment-auth"

## 9.7 Chain Verification

# Verify a complete trace chain
$ stratyx verify trace trc_01J2K9XNRY5P6Q7A2D4H

Verifying trace trc_01J2K9XNRY5P6Q7A2D4H...
  Events found:    14
  Chain status:    VALID
  First event:     evt_01J2K9XP001 (SIGNAL_RECEIVED)
  Last event:      evt_01J2K9XP014 (SESSION_CLOSED)
  Duration:        1,247ms (wall) / 14 logical ticks
  Verification:    All 14 chain hashes match. No tampering detected.

# Example of a broken chain
$ stratyx verify trace trc_BROKEN_EXAMPLE

Verifying trace trc_BROKEN_EXAMPLE...
  Events found:    22
  Chain status:    BROKEN
  Break index:     7
  Break event:     evt_BROKEN_007 (MODULE_COMPLETED)
  Expected hash:   sha256:abc123...
  Stored hash:     sha256:xyz789...
  WARNING: Events at index 7 and all subsequent events cannot be trusted.

## 9.8 Provenance in CI/CD

Integrating the provenance system with CI/CD pipelines enables compliance reporting, regression detection, and audit trail automation.

# Export all traces from a date range as JSON
stratyx export provenance --from 2026-07-01 --to 2026-07-30 --format json \
  --output ./audit/july-2026.jsonl

# Export a specific session's provenance for a support ticket
stratyx export provenance --session ses_01J2K9XN0Y4W5D8C1F3E \
  --format json --output ./support/trace-export.json

# Verify all traces produced in the last 24 hours (use in nightly CI job)
stratyx verify all --within PT24H --exit-on-broken

| Tip Use stratyx verify all --within PT24H --exit-on-broken in a nightly CI job to automatically detect any provenance chain integrity failures. A non-zero exit code indicates a broken chain and should trigger an alert. This is especially important in regulated industries where audit trail integrity must be continuously validated. |
| --- |

Stratyx 2.x Documentation   ·   Section 10: Runtime Lifecycle