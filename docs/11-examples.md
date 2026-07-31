# 11 — Examples

## 11.1 Example: Conversational Support Agent

This example demonstrates a multi-turn support agent with triage, knowledge lookup, and escalation capabilities. The agent maintains slot state across turns (e.g., the user's account ID and issue type) and routes escalations to a human agent queue.

Layer definitions (support.layer.ts):

export default defineLayer({
  meta: { id: 'support.triage', type: 'feature', priority: 30 },
  activateWhen: "signal.intent STARTS_WITH 'support.'",
  modules: [
    triageModule,        // Classify the support sub-intent and fill account slot
    knowledgeLookupModule,  // Search the knowledge base for matching articles
    {
      // Conditional branch: escalate if confidence of automated resolution is low
      conditional: {
        when: "output.knowledgeLookup.confidence < 0.60",
        then: [escalationQueueModule],
        else: [automatedResponseModule],
      }
    },
  ],
  hooks: {
    onComplete: async (result, ctx) => {
      ctx.emit('support.turn.completed', {
        resolvedAutomatically: result.body.resolvedAutomatically,
        sessionId: ctx.session.id,
      });
    },
  },
});

StratyxScript routing rules for the support layer stack:

routing:
  - when: "signal.intent == 'support.escalation' OR (session.slots.escalationRequested == true)"
    route: support.escalation-handler
    priority: 39
  - when: "signal.intent STARTS_WITH 'support.' AND EXISTS session.slots.accountId"
    route: support.triage
    priority: 35
  - when: "signal.intent STARTS_WITH 'support.'"
    route: support.account-identification  # Collect accountId first
    priority: 30

Sample session trace (abbreviated):

ses_01J2K9XN0Y4W5D8C1F3E  turn=1  intent=support.order_inquiry  confidence=0.91
  LAYER_ACTIVATED   support.account-identification
  MODULE_COMPLETED  account.slot-filler  slots_filled=[accountId]
  PAYLOAD_MUTATED   session.slots.accountId = "acc_xyz789"
  LAYER_COMPLETED   support.account-identification  (423ms)

ses_01J2K9XN0Y4W5D8C1F3E  turn=2  intent=support.order_inquiry  confidence=0.93
  LAYER_ACTIVATED   support.triage
  MODULE_COMPLETED  triage             confidence=0.89
  MODULE_COMPLETED  knowledge-lookup   article="order-status-faq"  confidence=0.82
  MODULE_COMPLETED  automated-response message_length=312
  LAYER_COMPLETED   support.triage  (891ms)

## 11.2 Example: E-Commerce Order Pipeline

This example shows a complete purchase processing pipeline from cart validation through order confirmation dispatch. Each stage transforms the payload; the full payload state is shown at key stages.

Layer chain overview:

Signal: commerce.purchase intent
  │
  ├─ [1] cartValidatorModule     — validates cart exists, items in stock
  ├─ [2] inventoryCheckModule    — external: reserves inventory (with rollback on failure)
  ├─ [3] paymentAuthModule       ─┬─ parallel
  │       fraudDetectionModule   ─┘
  ├─ [4] orderCreatorModule      — creates the order record
  └─ [5] confirmationDispatchModule — external: sends email + push notification

Payload transformation at each stage:

// Stage 1: Input payload (body)
{ "cartId": "crt_abc", "userId": "usr_xyz", "paymentToken": "tok_..." }

// Stage 2: After cartValidatorModule (merge-deep)
{ "cartId": "crt_abc", "userId": "usr_xyz", "paymentToken": "tok_...",
  "cart": { "items": [...], "total": 149.99, "currency": "USD" } }

// Stage 3: After inventoryCheckModule (merge-deep)
{ ..., "inventory": { "reserved": true, "reservationId": "res_001", "expiresAt": "..." } }

// Stage 4: After parallel payment auth + fraud detection (merge-deep both outputs)
{ ..., "payment": { "authorized": true, "authCode": "AUTH_12345" },
        "fraud":   { "riskScore": 0.04, "approved": true } }

// Stage 5: After orderCreatorModule (merge-deep)
{ ..., "order": { "id": "ord_01J2K9...", "status": "CONFIRMED", "createdAt": "..." } }

// Stage 6: After confirmationDispatchModule (response payload)
{ "orderId": "ord_01J2K9...", "status": "CONFIRMED", "confirmationSent": true }

## 11.3 Example: Streaming Document Analysis

This example processes a large uploaded document using streaming modules to avoid loading the entire document into memory. The document is chunked, analyzed in parallel, and results are aggregated.

// documentChunkerModule — produces a stream of chunk payloads
async *executeStream({ input, ctx }) {
  const doc = await ctx.store.get(`upload:${input.documentId}`);
  const chunks = doc.chunk({ size: 2048, overlap: 128 }); // chars

  for (const [idx, chunk] of chunks.entries()) {
    yield {
      chunkId: idx,
      text: chunk.text,
      charStart: chunk.start,
      isLast: idx === chunks.length - 1,
    };
    ctx.emit('chunk.ready', { chunkId: idx, streamId: input.streamId });
  }
}

// analysisAggregatorModule — collects chunk analysis results
// and assembles the final document-level summary
async execute({ input, ctx }) {
  const results = await ctx.store.getAll(`analysis:${input.streamId}:*`);
  const merged = results
    .sort((a, b) => a.chunkId - b.chunkId)
    .reduce((acc, r) => mergeAnalysis(acc, r.analysis), {});
  return { summary: merged, chunkCount: results.length };
}

Provenance tracking across chunks: Each chunk analysis module execution emits a MODULE_COMPLETED event tagged with the streamId and chunkId. The aggregator emits a final MODULE_COMPLETED event with the outputHash of the merged result, providing a single verifiable hash for the complete document analysis.

## 11.4 Example: Temporal Scheduling & Reminders

This example demonstrates an agent that books appointment reminders using the temporal engine's scheduling capability, uses wall clock for delivery, and logical time for causal ordering of multi-step reminder chains.

// In the appointment.booking module:
async execute({ input, ctx }) {
  const appointment = await createAppointment(input);

  // Schedule primary reminder (1 hour before appointment)
  const reminder1 = await ctx.schedule({
    module: 'reminders.send',
    at: { wall: new Date(appointment.startsAt - 3600_000) },
    payload: {
      schema: 'com.example.Reminder@1.0.0',
      body: { userId: input.userId, type: 'appointment-1h', appointmentId: appointment.id },
    },
    meta: { label: 'reminder-1h', sessionId: ctx.session.id },
  });

  // Schedule follow-up reminder (1 day before), causally after primary
  // The logical offset (+2) ensures causal ordering in the trace
  const reminder24 = await ctx.schedule({
    module: 'reminders.send',
    at: { wall: new Date(appointment.startsAt - 86400_000) },
    payload: {
      schema: 'com.example.Reminder@1.0.0',
      body: { userId: input.userId, type: 'appointment-24h', appointmentId: appointment.id,
              followedBy: reminder1.id }, // Establishes causal link
    },
    meta: { label: 'reminder-24h' },
  });

  ctx.clock.advance(2); // Advance logical clock to reflect two scheduling operations

  return {
    appointmentId: appointment.id,
    remindersScheduled: [reminder24.id, reminder1.id],
    nextReminderAt: reminder24.triggersAt,
  };
}

## 11.5 Example: Multi-Intent Routing

Signal: "Cancel my order and give me a refund." — dual intent resolution, forked execution, merged response.

Intent resolution output:

{
  "intents": [
    { "id": "commerce.cancel-order", "confidence": 0.88, "slots": { "impliedOrderId": null } },
    { "id": "commerce.refund",       "confidence": 0.81, "slots": { "impliedOrderId": null } }
  ],
  "ambiguityStrategy": "multi-route"
}

Forked execution:

Fork A: commerce.cancel-order → [orderLookupModule, cancellationModule]
         traceId: trc_FORK_A   parentTrace: trc_PARENT
Fork B: commerce.refund       → [orderLookupModule, refundInitiatorModule]
         traceId: trc_FORK_B   parentTrace: trc_PARENT

Terminal layer merge:

async mergeMultiIntent(results, ctx) {
  // Both forks completed successfully
  const cancelResult = results.find(r => r.intentId === 'commerce.cancel-order');
  const refundResult  = results.find(r => r.intentId === 'commerce.refund');

  return {
    message: `Your order ${cancelResult.body.orderId} has been cancelled. `
           + `A refund of ${refundResult.body.refundAmount} ${refundResult.body.currency} `
           + `will appear within 5-7 business days.`,
    actions: [
      { type: 'order-cancelled', orderId: cancelResult.body.orderId },
      { type: 'refund-initiated', refundId: refundResult.body.refundId },
    ],
  };
}

Stratyx 2.x Documentation   ·   Section 12: Onboarding & Developer Guide