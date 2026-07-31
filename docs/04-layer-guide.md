# 4 — Layer Guide

## 4.1 What is a Layer?

A Layer is an ordered, named collection of modules with a shared execution context, lifecycle hooks, and routing rules. While modules are the leaves of computation, layers are the primary composition unit through which pipelines are structured. A layer defines:

- Which modules run, and in what order (or in parallel)

- The conditions under which the layer is activated (StratyxScript-based routing rules)

- The error handling strategy for the layer as a whole

- Lifecycle hooks for initialization, signal arrival, completion, and error conditions

- The execution model for modules within the layer (sequential, parallel, conditional branches)

Layers are stacked vertically in the runtime configuration. The Orchestration Layer determines which layers are activated for a given signal, and in what order. Activated layers execute in priority order, passing payloads between them.

## 4.2 Layer Anatomy

A complete layer definition with all configurable sections:

import { defineLayer } from '@stratyx/runtime';

export default defineLayer({
  // ── meta ──────────────────────────────────────────────────────
  meta: {
    id: 'commerce.checkout',
    description: 'Handles purchase intent — cart validation through order creation',
    type: 'feature',          // 'core' | 'feature' | 'middleware' | 'terminal'
    priority: 10,             // Higher priority layers activate first
    version: '1.3.0',
  },

  // ── activation ────────────────────────────────────────────────
  // StratyxScript expression: layer activates only when this resolves true.
  activateWhen: "signal.intent == 'commerce.purchase' AND payload.cart.total > 0",

  // ── modules ───────────────────────────────────────────────────
  // Executed in declaration order unless overridden by routing.
  modules: [
    { module: cartValidatorModule, execution: 'sequential' },
    { module: inventoryCheckModule, execution: 'sequential' },
    {
      // Parallel branch: payment auth and fraud check run concurrently.
      parallel: [
        paymentAuthModule,
        fraudDetectionModule,
      ],
      // Both must complete before orderCreatorModule runs.
      joinStrategy: 'all',
    },
    { module: orderCreatorModule, execution: 'sequential' },
    { module: confirmationDispatchModule, execution: 'sequential' },
  ],

  // ── hooks ─────────────────────────────────────────────────────
  hooks: {
    onInit: async (ctx) => {
      ctx.log('info', 'Commerce checkout layer initialized');
    },
    onSignal: async (payload, ctx) => {
      ctx.log('debug', 'Checkout layer received signal', { sessionId: ctx.session.id });
    },
    onComplete: async (result, ctx) => {
      ctx.emit('checkout.completed', { orderId: result.body.orderId });
    },
    onError: async (error, ctx) => {
      ctx.emit('checkout.failed', { reason: error.message });
      ctx.log('error', 'Checkout layer error', { error: error.message });
    },
  },
});

## 4.3 Layer Types

| Type | Always Active? | Primary Role | Typical Modules |
| --- | --- | --- | --- |
| Core | Yes — for every signal | Normalization, intent classification, session initialization. Run first in the stack regardless of intent. | Normalizer, Classifier, Session Manager, Payload Validator |
| Feature | No — activated by intent match or explicit routing rule | Domain-specific business logic. One feature layer is typically activated per signal based on the resolved intent. | Order Processor, Support Triage, Document Analyzer |
| Middleware | Configurable — typically always active | Cross-cutting concerns that apply across many or all signal types. Run after Core, before Feature layers. | Auth Validator, Rate Limiter, Request Logger, PII Redactor |
| Terminal | Yes — always the last layer | Produces the final response payload, closes the request context, and emits the response over the transport. Only one terminal layer runs per signal. | Response Formatter, Error Response Builder, Session Closer |

## 4.4 Layer Composition

Layers are declared in the runtime configuration and composed into an ordered stack. The following YAML configuration shows a complete multi-layer stack:

layers:
  # Core layers run first, always, for every signal
  - path: ./layers/core.layer.ts
    type: core
    priority: 100

  # Middleware layers run after core, before feature layers
  - path: ./layers/auth.middleware.layer.ts
    type: middleware
    priority: 90

  - path: ./layers/rate-limit.middleware.layer.ts
    type: middleware
    priority: 85

  # Feature layers — activated by intent match
  - path: ./layers/commerce.layer.ts
    type: feature
    priority: 50
    activateWhen: "signal.intent STARTS_WITH 'commerce.'"

  - path: ./layers/support.layer.ts
    type: feature
    priority: 50
    activateWhen: "signal.intent STARTS_WITH 'support.'"

  - path: ./layers/general.layer.ts
    type: feature
    priority: 10
    activateWhen: "signal.intent == 'general.fallback'"

  # Terminal layer always runs last
  - path: ./layers/terminal.layer.ts
    type: terminal
    priority: 0

When a signal arrives, the Orchestration Layer evaluates the activateWhen StratyxScript expression for each non-core, non-terminal layer. Layers with expressions evaluating to true are added to the activation set for this execution. Layers are then executed in descending priority order.

## 4.5 Inter-Layer Communication

Modules communicate across layer boundaries through the session-scoped event bus using ctx.emit(). Events emitted by a module in one layer can be consumed by any other layer listening for that event type within the same session scope.

// In commerce.checkout layer, orderCreatorModule emits:
ctx.emit('order.created', {
  orderId: 'ord_01J2K...',
  total: 149.99,
  currency: 'USD',
});

// In notifications.layer, any module can subscribe:
hooks: {
  onSignal: async (payload, ctx) => {
    ctx.on('order.created', async (data) => {
      // Trigger confirmation email dispatch
      await ctx.emit('email.send', {
        template: 'order-confirmation',
        orderId: data.orderId,
      });
    });
  },
}

| Note Events emitted via ctx.emit() are session-scoped. They are not broadcast across sessions or runtime instances. For cross-session or cross-instance messaging, use the external message bus integration (configured under runtime.messageBus in stratyx.config.ts ). |
| --- |

## 4.6 Layer Isolation & Error Boundaries

Each layer runs inside an isolated execution scope. Errors thrown by modules within a layer are caught at the layer boundary and handled according to the following escalation policy:

- The module's own onError() handler is invoked first (if declared). If it returns a valid output, execution continues with the next module in the layer.

- If the module has no onError() handler, or if onError() itself throws, the layer's hooks.onError hook is invoked.

- If the layer's onError hook does not resolve the error, the Orchestration Layer receives the error with the full trace context attached.

- The Orchestration Layer routes the error to the terminal layer, which constructs an appropriate error response.

In all cases, a MODULE_FAILED provenance event is emitted with the error details and the current trace state, ensuring the failure is fully recorded even when handled gracefully.

Stratyx 2.x Documentation   ·   Section 5: StratyxScript Reference