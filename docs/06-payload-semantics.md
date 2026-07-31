# 6 — Payload Semantics

## 6.1 The Payload Envelope

Every signal processed by the Stratyx runtime is wrapped in a Payload Envelope from the moment it enters the Edge Layer. The envelope is the universal data carrier — it flows through every module and layer unchanged in structure, with only the body and specific metadata fields subject to controlled mutation between modules.

{
  "stratyx": "2.0",                              // Envelope format version (runtime-set)
  "id": "pay_01J2K9XMQR3VZAP4B7N6SW8F",        // Unique payload ID (runtime-generated)
  "session": "ses_01J2K9XN0Y4W5D8C1F3E",       // Associated session ID
  "trace": "trc_01J2K9XNRY5P6Q7A2D4H",         // Trace ID for this execution
  "timestamp": {
    "wall": "2026-07-30T01:18:00.000Z",         // UTC wall-clock time of signal ingestion
    "logical": 42,                              // Logical clock tick at ingestion
    "causal": "A:1,B:2,C:0"                    // Vector clock state (causal domain)
  },
  "schema": "com.example.ChatRequest@1.2.0",   // Payload body schema (reverse-DNS + semver)
  "headers": {
    "source": "web-client",                    // Transport source identifier
    "locale": "en-US",                         // Request locale
    "x-request-id": "req_abc123"              // User-defined headers (x- prefix)
  },
  "body": {
    // User-defined content — validated against the declared schema
    "text": "I need help with my order",
    "userId": "usr_xyz789"
  },
  "meta": {
    "ttl": 30000,                              // Time-to-live in milliseconds
    "priority": "normal",                     // Scheduling priority
    "tags": ["web", "authenticated"],         // Routing and observability tags
    "mergeStrategy": "merge-deep"             // How modules' output merges into next payload
  }
}

## 6.2 Schema Versioning

Payload schemas use reverse-DNS namespacing combined with semantic versioning to create globally unique, evolution-trackable identifiers. The format is: com.acme.ProductName@MAJOR.MINOR.PATCH.

The runtime enforces schema compatibility on ingestion. A payload claiming schema com.acme.Order@2.1.0 must have a body that validates against the schema registered under that identifier in the schema registry.

| Change Type | Version Bump | Breaking? | Examples |
| --- | --- | --- | --- |
| New optional field added to body | MINOR (x.N.x) | No — existing payloads remain valid | Adding body.shippingInstructions? |
| Bug fix or constraint loosening | PATCH (x.x.N) | No — constraints become less restrictive | Removing a minimum length requirement |
| Required field removed | MINOR (x.N.x) | No — existing payloads still valid | Making a required field optional |
| Required field added | MAJOR (N.x.x) | Yes — old payloads fail validation | Adding a required body.userId |
| Field type changed | MAJOR (N.x.x) | Yes — type mismatch on old payloads | Changing amount from string to number |
| Field renamed or removed | MAJOR (N.x.x) | Yes — existing downstream modules break | Renaming body.userEmail to body.email |

## 6.3 Payload Mutation Rules

Payloads are immutable within a module execution. A module receives a read-only view of the incoming payload and returns a new payload object. The runtime then merges the returned payload into the pipeline's running payload using the declared mergeStrategy.

| Merge Strategy | Behavior | Use When |
| --- | --- | --- |
| replace | The module's returned body completely replaces the previous body. Headers and meta from the input envelope are preserved. | The module produces an entirely new payload structure unrelated to the input |
| merge-deep | Deep recursive merge: the module's returned fields are merged into the existing body. New fields are added; existing fields are overwritten only where the module explicitly returns them. | The module enriches or augments the payload (most common strategy) |
| patch | RFC 6902 JSON Patch semantics. The module returns an array of patch operations rather than a full body. Maximum precision and minimum payload size. | High-frequency, small updates to large payloads; streaming partial updates |

## 6.4 Payload Headers

Payload headers carry signal-level metadata that persists across all modules in a pipeline. Reserved headers are set by the runtime and cannot be overwritten by modules. User-defined headers must use the x- prefix convention.

| Header | Type | Set By | Description |
| --- | --- | --- | --- |
| source | string | Edge Layer | Transport source identifier (e.g., http, websocket, grpc, event-bus) |
| locale | string | Edge Layer | BCP 47 locale tag derived from transport headers or payload body |
| encoding | string | Edge Layer | Body encoding: json, msgpack, proto3 |
| auth.principal | string | Auth Middleware | Authenticated principal identifier (set after auth middleware validates the token) |
| auth.scopes | string[] | Auth Middleware | Granted OAuth scopes for this request |
| x-* | any | Caller / Modules | User-defined headers. Preserved across all module executions. Visible in StratyxScript via payload.headers["x-your-key"] |

## 6.5 Payload TTL & Priority

The meta.ttl field specifies the maximum number of milliseconds the payload may remain in the pipeline before being rejected. TTL is measured from the ingestion wall-clock timestamp. Payloads that reach the Orchestration Layer after their TTL has expired are rejected with a PAYLOAD_EXPIRED provenance event — they are never passed to feature layers.

| Priority Level | Queue Behavior | Typical TTL | Use Cases |
| --- | --- | --- | --- |
| critical | Bypasses all queuing; executed immediately ahead of all queued payloads | 5,000 ms | Safety alerts, payment fraud triggers, system health signals |
| high | Front of the standard queue; dequeued before normal and low | 15,000 ms | Interactive user requests, real-time responses |
| normal | Standard FIFO queue | 30,000 ms | Most API requests and conversational turns |
| low | Dequeued only when no normal or higher payloads are waiting | 300,000 ms | Background analytics, asynchronous enrichment, batch processing |

## 6.6 Payload Streaming

When a payload carries a streaming response (produced by a streaming module), the envelope is extended with a stream block that describes the chunk's position in the stream sequence:

{
  "stratyx": "2.0",
  "id": "pay_01J2K9YCHUNK003",
  "session": "ses_01J2K9XN0Y4W5D8C1F3E",
  "trace": "trc_01J2K9XNRY5P6Q7A2D4H",
  "schema": "com.example.StreamChunk@1.0.0",
  "stream": {
    "streamId": "stm_01J2K9XMTOKEN",   // Identifies the logical stream
    "chunkId": 3,                       // Monotonically increasing chunk index
    "totalChunks": null,                // null when total is unknown (open-ended stream)
    "isLast": false,                    // true on the final chunk
    "encoding": "utf-8"                 // Chunk content encoding
  },
  "body": {
    "token": " order"                   // The chunk content
  }
}

| Tip When isLast: true is received, the client should close the stream listener and process the complete assembled output. The runtime guarantees that isLast is emitted exactly once per streamId , even in error scenarios (the final chunk in an error case will carry an error field in the body). |
| --- |

Stratyx 2.x Documentation   ·   Section 7: Intent Routing