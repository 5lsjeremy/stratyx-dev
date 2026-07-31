# 3 — Module Guide

## 3.1 What is a Module?

Modules are the atomic execution units of Stratyx. Every computation performed by the runtime — whether classifying an intent, calling an external API, formatting a response, or writing to a database — occurs inside a module. A module is a self-contained, independently versioned, and schema-validated functional unit.

Each module declares exactly four contracts that the runtime enforces at startup validation and at execution time:

- Input schema — the typed structure the module expects to receive

- Output schema — the typed structure the module guarantees to produce

- Side-effect class — one of pure, stateful, or external

- Execution contract — one of sync, async, or streaming

These declarations are not documentation — they are enforced. A module that returns output not matching its declared schema causes a SCHEMA_VIOLATION error at runtime. A module that makes an external call without declaring external side-effects is rejected at startup validation.

## 3.2 Module Anatomy

The following is a complete, production-ready module definition demonstrating all standard sections:

import { defineModule, schema } from '@stratyx/runtime';
import { z } from 'zod';

export const classifierModule = defineModule({

  // ── meta ──────────────────────────────────────────────────────
  // Unique identifier, semantic version, and discovery metadata.
  meta: {
    id: 'core.classifier',
    version: '2.1.0',
    description: 'Classifies raw text input into a typed intent',
    tags: ['nlp', 'core', 'classification'],
    sideEffects: 'pure',
    execution: 'async',
  },

  // ── input ─────────────────────────────────────────────────────
  // Schema validated at execution time. Input is always read-only.
  input: schema({
    text: z.string().min(1).max(8192),
    locale: z.string().optional().default('en-US'),
    sessionHistory: z.array(z.string()).optional(),
  }),

  // ── output ────────────────────────────────────────────────────
  // Schema validated against the returned value before the next
  // module receives the payload.
  output: schema({
    intent: z.string(),
    confidence: z.number().min(0).max(1),
    entities: z.array(z.object({
      type: z.string(),
      value: z.unknown(),
      span: z.tuple([z.number(), z.number()]).optional(),
    })),
    metadata: z.record(z.unknown()),
  }),

  // ── execute ───────────────────────────────────────────────────
  // The primary execution handler. Receives validated input and
  // a fully-populated context object. Must return validated output.
  async execute({ input, ctx }) {
    ctx.log('debug', 'Classifier invoked', { text_length: input.text.length });

    const result = await ctx.store.get('model:classifier');
    const classification = await result.classify(input.text, input.locale);

    return {
      intent: classification.topLabel,
      confidence: classification.topScore,
      entities: classification.entities ?? [],
      metadata: { modelVersion: result.version, locale: input.locale },
    };
  },

  // ── onError ───────────────────────────────────────────────────
  // Optional. Invoked when execute() throws. Can return a fallback
  // output or re-throw to propagate the error up the layer stack.
  async onError({ error, input, ctx }) {
    ctx.log('warn', 'Classifier failed, using fallback intent', { error: error.message });
    return {
      intent: 'general.unknown',
      confidence: 0,
      entities: [],
      metadata: { fallback: true, reason: error.message },
    };
  },

  // ── onTimeout ─────────────────────────────────────────────────
  // Optional. Invoked when the module exceeds its configured timeout.
  async onTimeout({ input, ctx }) {
    ctx.log('error', 'Classifier timed out');
    return {
      intent: 'general.timeout',
      confidence: 0,
      entities: [],
      metadata: { timeout: true },
    };
  },
});

## 3.3 Module Context (ctx)

Every module execution receives a ctx object that provides access to runtime capabilities. The context is read-only with respect to the current payload — it cannot mutate the incoming payload — but it provides write access to session state and the event bus.

| Property / Method | Type | Description |
| --- | --- | --- |
| ctx.session | Session | Current session object. Read slot values, history, and session metadata. |
| ctx.trace | Trace | Current trace context. Contains trace.id and trace.events[]. |
| ctx.clock | TemporalClock | Temporal engine API. See Section 8.3 for full reference. |
| ctx.emit(event, data) | void | Emit a named event on the session-scoped event bus. Consumed by other layers listening for this event type. |
| ctx.log(level, message, meta?) | void | Structured log at the specified level. Log entries are automatically correlated with the current trace ID. |
| ctx.store | StoreClient | Access to the runtime key-value store. Used for model loading, configuration caching, and shared state (stateful modules only). |
| ctx.schedule(spec) | Promise<ScheduledTask> | Schedule a deferred module execution. See Section 8.5 for full specification. |
| ctx.payload | PayloadEnvelope | The full current payload envelope, including all headers and metadata, beyond the typed input schema. |

## 3.4 Side-Effect Classes

Side-effect class is the single most important module declaration. It determines caching eligibility, retry policy applicability, and replay safety.

| Class | External Calls? | Session State? | Cacheable? | Replay Safe? |
| --- | --- | --- | --- | --- |
| pure | No | Read-only | Yes — same inputs always yield same outputs | Yes — unconditionally |
| stateful | No | Read + Write | No — output depends on mutable session state | Yes — with session snapshot |
| external | Yes | Read + Write | No — external responses are non-deterministic | Partial — with recorded responses |

| Warning Declaring a module pure when it makes external calls (HTTP requests, database reads, file I/O) is a contract violation. The runtime validates this at startup by analyzing the module's dependency graph. Violations prevent the runtime from starting. |
| --- |

## 3.5 Async & Streaming Modules

For use cases that produce output incrementally — such as LLM token streaming, progressive document analysis, or real-time data feeds — modules declare the streaming execution contract and implement executeStream() instead of execute().

export const streamingResponderModule = defineModule({
  meta: {
    id: 'llm.streaming-responder',
    version: '1.0.0',
    sideEffects: 'external',
    execution: 'streaming',
  },
  input: schema({ prompt: z.string(), maxTokens: z.number().default(2048) }),
  output: schema({ token: z.string(), isLast: z.boolean() }),

  // executeStream receives a WritableStream-compatible writer.
  // The runtime manages backpressure: await writer.write() before
  // producing the next chunk. The runtime will signal the upstream
  // producer to slow down if the downstream consumer is behind.
  async *executeStream({ input, ctx }) {
    const stream = await ctx.store.get('llm:provider').stream(input.prompt);

    for await (const chunk of stream) {
      yield { token: chunk.text, isLast: chunk.done };
      if (chunk.done) break;
    }
  },
});

The executeStream() function is an async generator. Each yield emits a chunk to the downstream layer. The runtime enforces backpressure by pausing the generator when the downstream consumer's buffer is full, preventing memory exhaustion on large or slow streams.

## 3.6 Module Versioning & Hot Reload

Every module declares a semantic version in its meta.version field. The runtime maintains a version registry mapping module IDs to their active version. Multiple versions of the same module can coexist in the registry, with the routing graph specifying which version a given layer uses.

Version compatibility rules:

- Patch (x.x.N): Bug fixes only. Input/output schemas are identical. Hot-reload safe — the runtime swaps the implementation immediately.

- Minor (x.N.x): Backward-compatible additions to the output schema. Downstream modules must tolerate additional fields. Hot-reload safe with a brief validation window.

- Major (N.x.x): Breaking schema changes. A new major version is treated as a new module requiring explicit routing update. The old version remains active until all sessions using it are closed.

Hot reload process: When a module file changes on disk (in development mode or when using the hot-reload API in production), the runtime performs the following steps atomically:

- Load and validate the new module definition against the module contract

- Validate the new version's schemas are compatible with the declared version bump

- Register the new version in the module registry

- Allow in-flight sessions to complete using the previous version

- Route all new sessions to the new version

- Garbage-collect the old version once no in-flight sessions reference it

## 3.7 Module Testing

The Stratyx test runner provides first-class module testing with automatic mock context injection and schema validation.

# Run all tests for a specific module
stratyx test module core.classifier

# Run all tests with coverage
stratyx test --coverage

# Run tests in watch mode during development
stratyx test --watch

A typical module test file:

import { testModule, mockCtx } from '@stratyx/test';
import { classifierModule } from '../modules/classifier.module';

describe('core.classifier', () => {
  it('classifies a support intent with high confidence', async () => {
    const ctx = mockCtx({
      store: {
        'model:classifier': { classify: async () => ({
          topLabel: 'support.order_inquiry',
          topScore: 0.94,
          entities: [],
        }), version: '2.1.0' }
      }
    });

    const result = await testModule(classifierModule, {
      input: { text: 'I need help with my order' },
      ctx,
    });

    expect(result.intent).toBe('support.order_inquiry');
    expect(result.confidence).toBeGreaterThan(0.8);
    // Output schema is validated automatically by testModule()
  });
});

Stratyx 2.x Documentation   ·   Section 4: Layer Guide