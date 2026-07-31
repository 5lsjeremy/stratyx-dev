# 7 — Intent Routing

## 7.1 Intent Resolution Pipeline

Intent resolution is the process by which a raw, unstructured signal is transformed into a typed, named directive that the routing graph can act upon. The following steps describe the complete resolution pipeline in execution order:

- Signal ingestion at Edge Layer. The raw transport payload arrives. The Edge Layer normalizes the encoding, detects the content type, and emits a canonical Payload Envelope with the raw body intact.

- Normalization. The normalization module (part of the Core Layer) standardizes the signal body — text encoding, language detection, character set normalization, and schema coercion — producing a clean, well-formed signal body.

- Intent classifier invocation. The configured intent classifier module receives the normalized signal body. The classifier may use any classification strategy: rule-based matching, ML model inference, embedding similarity, or a hybrid approach. The default classifier in Stratyx uses a configurable transformer-based NLP model.

- Confidence thresholding. The classifier returns one or more (intent, confidence) pairs. The runtime applies the configured confidenceThreshold (default: 0.70). Intents below the threshold are discarded. If no intents exceed the threshold, the signal is resolved as general.unknown.

- Intent registry lookup. The surviving intent(s) are looked up in the intent registry. Registry entries define the handler route, priority, and any required slot definitions. Unregistered intents fall through to the default handler.

- Intent-to-layer routing. The Orchestration Layer evaluates the StratyxScript routing rules for all registered layers and activates those whose activateWhen expressions match the resolved intent and payload.

## 7.2 Intent Schema

Every resolved intent conforms to the standard intent type definition. This schema is the interface between the classifier module and the routing system — custom classifiers must return this structure.

// Intent type definition (TypeScript)
interface ResolvedIntent {
  id: string;              // Fully-qualified intent ID, e.g., "commerce.purchase"
  namespace: string;       // Namespace prefix, e.g., "commerce"
  confidence: number;      // [0.0, 1.0] classification confidence score
  entities: Array<{
    type: string;          // Entity type, e.g., "product", "date", "person"
    value: unknown;        // Extracted entity value
    span?: [number, number]; // Character span in source text [start, end]
    confidence?: number;   // Per-entity confidence (if available from classifier)
  }>;
  slots: Record<string, unknown>;  // Named slot values extracted by the classifier
  raw: string;             // The original raw signal body (for diagnostic purposes)
  classifierId: string;    // ID of the module that produced this intent
  classifierVersion: string; // Version of that module
}

## 7.3 Intent Registry

The intent registry is the centralized map from intent IDs to handler routes and metadata. It is loaded at startup from the configured intents directory and can be updated via hot reload in development or the management API in production.

# intents/commerce.intents.yaml
intents:
  - id: commerce.purchase
    description: "User intends to complete a product purchase"
    route: commerce.checkout
    priority: 10
    requiredSlots: [cartId]
    fallbackRoute: commerce.cart-recovery  # If required slots are missing

  - id: commerce.refund
    description: "User requests a refund on a past order"
    route: commerce.refund-handler
    priority: 10
    requiredSlots: [orderId]

  - id: commerce.*              # Wildcard: matches any commerce.* intent not explicitly listed
    route: commerce.general
    priority: 1

  - id: "*"                    # Global fallback — matches any unregistered intent
    route: general.fallback
    priority: 0

Wildcard matching follows specificity ordering: an exact match (commerce.purchase) always wins over a namespace wildcard (commerce.*), which always wins over the global wildcard (*). Within the same specificity level, priority is used as the tiebreaker.

## 7.4 Custom Intent Classifiers

Replace the default intent classifier by registering a module with the role: 'intent-classifier' declaration. The runtime will use this module in place of the built-in classifier for all intent resolution. The module must accept the standard classifier input and return the standard intent schema.

export const customClassifierModule = defineModule({
  meta: {
    id: 'custom.semantic-classifier',
    version: '1.0.0',
    role: 'intent-classifier',   // Declares this as a classifier replacement
    sideEffects: 'external',     // LLM call is an external side effect
    execution: 'async',
  },
  input: schema({
    text: z.string(),
    locale: z.string().optional(),
    sessionHistory: z.array(z.string()).optional(),
  }),
  output: schema({
    intents: z.array(z.object({
      id: z.string(),
      confidence: z.number(),
      entities: z.array(z.any()),
      slots: z.record(z.unknown()),
    })),
    raw: z.string(),
  }),
  async execute({ input, ctx }) {
    // Custom classification logic — embed, compare, or call an LLM
    const results = await myEmbeddingClassifier.classify(input.text);
    return { intents: results, raw: input.text };
  },
});

## 7.5 Ambiguity Resolution

When multiple intents from the classifier exceed the confidence threshold, the runtime must resolve ambiguity before routing. The intents.ambiguityStrategy configuration key controls this behavior.

| Strategy | Behavior | Best For |
| --- | --- | --- |
| highest-confidence | Select the single intent with the highest confidence score. Simplest strategy — deterministic and fast. | Most production use cases where one clear intent is expected |
| user-prompt | Emit a disambiguation prompt to the user (via terminal layer) listing the candidate intents. Wait for a follow-up signal to clarify. Requires multi-turn session support. | Conversational agents where user confirmation is acceptable |
| weighted-vote | Each candidate intent "votes" with a weight proportional to its confidence. The intent with the highest weighted vote count (normalized across the candidate set) is selected. | Ensemble classifiers where multiple models each contribute scores |
| multi-route | Fork execution: each qualifying intent triggers its own layer activation in parallel. Results are merged by the terminal layer using a configured merge function. | Signals that genuinely contain multiple intents (see Section 7.6) |

## 7.6 Multi-Intent Signals

Some signals naturally contain multiple independent intents — "Cancel my order and send me a refund confirmation." In this case, the runtime forks the execution graph: each resolved intent activates its own layer chain in parallel, and the results are merged by the terminal layer before the response is emitted.

The fork/merge lifecycle for multi-intent signals:

- Classifier returns multiple intents, each above the confidence threshold

- Ambiguity strategy is set to multi-route

- The Orchestration Layer creates a forked execution context for each intent

- Each fork runs its activated layer chain independently with a shared session reference but separate trace IDs (linked by a parent trace)

- Both forks emit their results as sub-payloads tagged with their intent ID

- The terminal layer's mergeMultiIntent(results[]) function combines the sub-payloads into a single response

- The unified response is returned to the caller

## 7.7 Intent Routing Configuration (Full Example)

# stratyx.config.yaml (routing section)
intents:
  registry: ./intents/
  confidenceThreshold: 0.72
  ambiguityStrategy: multi-route
  ambiguityMinConfidence: 0.65      # Minimum confidence to qualify for multi-route fork
  maxForks: 4                       # Maximum parallel forks for multi-intent signals

routing:
  rules:
    # Tier 1: Critical system intents (priority 100)
    - id: rule.system.healthcheck
      when: "signal.intent == 'system.healthcheck'"
      route: system.health
      priority: 100

    # Tier 2: Authenticated commerce (priority 50-59)
    - id: rule.commerce.vip
      when: "signal.intent == 'commerce.purchase' AND EXISTS payload.headers['auth.scopes'] AND payload.body.cart.total >= 5000"
      route: commerce.vip-checkout
      priority: 59

    - id: rule.commerce.standard
      when: "signal.intent == 'commerce.purchase'"
      route: commerce.checkout
      priority: 50

    - id: rule.commerce.refund
      when: "signal.intent == 'commerce.refund'"
      route: commerce.refund-handler
      priority: 50

    - id: rule.commerce.wildcard
      when: "signal.intent STARTS_WITH 'commerce.'"
      route: commerce.general
      priority: 40

    # Tier 3: Support intents (priority 30-39)
    - id: rule.support.escalated
      when: "signal.intent == 'support.escalation'"
      route: support.escalation-handler
      priority: 39

    - id: rule.support.international
      when: "signal.intent STARTS_WITH 'support.' AND NOT payload.headers.locale STARTS_WITH 'en'"
      route: support.international-triage
      priority: 35

    - id: rule.support.standard
      when: "signal.intent STARTS_WITH 'support.'"
      route: support.triage
      priority: 30

    # Tier 4: After-hours routing (priority 20)
    - id: rule.after-hours
      when: "NOT signal.timestamp.wall DURING('business-hours') AND NOT signal.intent STARTS_WITH 'system.'"
      route: async.after-hours-queue
      priority: 20

    # Default fallback (priority 0 — always matches)
    - id: rule.fallback
      default: true
      route: general.fallback
      priority: 0

  timeWindows:
    business-hours:
      timezone: "America/New_York"
      schedule: "Mon-Fri 09:00-18:00"

Stratyx 2.x Documentation   ·   Section 8: Temporal Engine