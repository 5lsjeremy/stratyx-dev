# 8 — Temporal Engine

## 8.1 Overview

The Stratyx 2.x temporal engine is a complete redesign of the 1.x wall-clock-only timer. It is inspired by distributed systems theory — specifically the work on logical clocks (Lamport 1978) and vector clocks — adapted for the agent orchestration domain where sessions span multiple machines, and module execution order matters causally even when wall-clock ordering is ambiguous.

The temporal engine serves four purposes in the runtime:

- Ordering — establishing the causal sequence of events across parallel and distributed executions

- Scheduling — enabling modules to defer execution to future wall-clock or logical clock positions

- Querying — powering the temporal operators in StratyxScript (BEFORE, AFTER, WITHIN, DURING)

- Replay — enabling deterministic re-execution of any session from any point in its logical clock history

## 8.2 The Three Time Domains

| Domain | Representation | Monotonic? | Cross-Session? | Primary Uses |
| --- | --- | --- | --- | --- |
| Wall Clock | ISO 8601 UTC timestamp string | No — subject to NTP adjustments, leap seconds | Yes — globally comparable | TTL enforcement, audit logs, human-readable scheduling, SLA measurement |
| Logical Time | 64-bit unsigned integer; monotonically increasing per session | Yes — strictly monotonic within a session | No — independent per session | Causal ordering within a session, replay checkpointing, slot filling sequences |
| Causal Time (Vector Clock) | Map of node IDs to counters: {"A": 3, "B": 1, "C": 0} | Partial order only — concurrent events are unordered | Yes — distributed across all runtime nodes | Distributed session ordering, multi-node provenance, fork/merge causality |

All three time domains are present in every Payload Envelope (see Section 6.1) and every ProvenanceEvent (see Section 9.4). Modules can read all three domains via ctx.clock but should advance only the logical clock within their execution scope.

## 8.3 The clock Context API

| Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| ctx.clock.now() | () => TemporalSnapshot | { wall: string, logical: number, causal: VectorClock } | Returns the current value of all three time domains simultaneously. This is an atomic read — the three values are guaranteed consistent with each other. |
| ctx.clock.advance(n?) | (n?: number) => number | New logical clock value | Advances the session's logical clock by n ticks (default: 1). Used by modules that perform multiple logical operations in a single execution to create checkpointable intermediate states. |
| ctx.clock.compare(t1, t2) | (t1: TemporalSnapshot, t2: TemporalSnapshot) => -1 \| 0 \| 1 \| 'concurrent' | Causal order relationship | Compares two temporal snapshots using vector clock comparison. Returns -1 (t1 happened-before t2), 0 (identical), 1 (t2 happened-before t1), or 'concurrent' (neither happened-before the other). |
| ctx.clock.snapshot() | () => Promise<string> | Snapshot ID | Captures the full temporal state of the current session to the temporal store. Returns a snapshot ID that can be used to restore this state during replay. Snapshots are automatically created at session open and close. |
| ctx.clock.parse(expr) | (expr: string) => TemporalSnapshot | Parsed snapshot | Parses a temporal expression string (ISO 8601 timestamp, ISO 8601 duration, or logical tick reference like logical:42) into a comparable TemporalSnapshot. |

## 8.4 Temporal Ordering in Pipelines

When the runtime executes modules in parallel (using a parallel block in a layer definition), it must guarantee causal ordering of their outputs before passing the merged payload to the next sequential module. The temporal engine handles this as follows:

- Before spawning parallel module executions, the runtime records the current logical clock value L

- Each parallel module execution receives a copy of the temporal snapshot at L

- Each module advances the logical clock independently within its execution fork

- When all parallel modules complete (governed by the layer's joinStrategy: all or first), the runtime merges the vector clocks of all forks using component-wise maximum (the standard vector clock merge operation)

- The merged vector clock is assigned to the combined output payload, establishing a happened-after relationship with all parallel forks

- The logical clock is set to the maximum logical tick across all forks, plus one, to reflect the merge event

## 8.5 Scheduling & Deferred Execution

Modules schedule future execution using ctx.schedule(). Scheduled tasks are persisted to the temporal store and survive runtime restarts. The scheduler runs as a background service polling for tasks whose trigger conditions have become true.

// Schedule a one-time reminder notification
const task = await ctx.schedule({
  module: 'notifications.send',
  // 'at' can reference any of the three time domains
  at: {
    wall: new Date(Date.now() + 3600_000),  // 1 hour from now (wall clock)
    // OR: logical: ctx.clock.now().logical + 100  (100 logical ticks from now)
  },
  payload: {
    schema: 'com.example.Reminder@1.0.0',
    body: {
      userId: ctx.session.slots.userId,
      message: 'Your appointment is in 1 hour.',
      channel: 'push',
    },
  },
  meta: {
    label: 'appointment-reminder',
    sessionId: ctx.session.id,
    retryPolicy: { maxAttempts: 3, backoff: 'exponential' },
  },
});

ctx.log('info', 'Scheduled reminder', { taskId: task.id, scheduledAt: task.triggersAt });

Recurring schedules using cron-style expressions:

// Schedule a daily digest — runs every day at 09:00 UTC
await ctx.schedule({
  module: 'digest.generate',
  cron: '0 9 * * *',            // Standard cron expression
  timezone: 'America/New_York', // Evaluated in the specified timezone
  payload: { schema: 'com.example.DigestRequest@1.0.0', body: {} },
  meta: { label: 'daily-digest' },
});

## 8.6 Temporal Queries in StratyxScript

The four temporal operators in StratyxScript (BEFORE, AFTER, WITHIN, DURING) can be applied against all three time domains. The domain is determined by the path used: signal.timestamp.wall evaluates in the wall-clock domain, signal.timestamp.logical in the logical domain, and signal.timestamp.causal in the vector clock domain.

-- Wall-clock temporal queries
WHERE signal.timestamp.wall AFTER("2026-01-01T00:00:00Z")
WHERE signal.timestamp.wall WITHIN("PT30M")              -- Within the last 30 minutes
WHERE signal.timestamp.wall DURING("business-hours")     -- Named window

-- Logical time queries (within-session ordering)
WHERE signal.timestamp.logical >= 10 AND signal.timestamp.logical <= 50

-- Combined multi-domain temporal query
WHERE signal.timestamp.wall WITHIN("PT1H")
  AND signal.timestamp.logical > 5
  AND signal.intent STARTS_WITH "support."

## 8.7 Time Travel & Replay

The temporal engine supports full session replay from any logical clock position. This is the mechanism underlying the StratyxScript REPL's \load command and the stratyx replay CLI command.

# Replay a complete session from the beginning
stratyx replay --session ses_01J2K9XN0Y4W5D8C1F3E

# Replay from a specific logical clock position
stratyx replay --session ses_01J2K9XN0Y4W5D8C1F3E --from-logical 42

# Replay in dry-run mode (no side effects executed)
stratyx replay --session ses_01J2K9XN0Y4W5D8C1F3E --dry-run

# Replay with a patched payload at a specific tick (for debugging)
stratyx replay --session ses_01J2K9XN0Y4W5D8C1F3E \
  --from-logical 15 \
  --patch-payload '{"body":{"debugFlag":true}}'

| Warning Replay re-executes all modules from the specified clock position. Modules declared external will make real external calls during replay unless --dry-run is specified or replayMode: 'recorded-responses' is set in the config. In recorded-responses mode, the provenance ledger's recorded external call responses are injected in place of live calls. |
| --- |

Stratyx 2.x Documentation   ·   Section 9: Provenance System