# 5 — StratyxScript Reference (Query Signal Language)

## 5.1 Overview

Query Signal Language (StratyxScript) is Stratyx's declarative query language for filtering, transforming, and routing signals and payloads. StratyxScript was introduced in Stratyx 2.x to replace the ad-hoc filter expressions used in 1.x, which were inconsistent between modules and difficult to reason about, test, or compose.

StratyxScript is used in three primary contexts within the runtime:

- Layer activation rules — determining which layers activate for a given signal

- Module input extraction — pulling typed values from the payload envelope into module inputs

- Provenance queries — querying the ledger for historical execution data

StratyxScript syntax draws inspiration from JSONPath for path traversal, SQL for filter and projection syntax, and adds Stratyx-specific temporal operators and type-checking functions that integrate natively with the tripartite temporal model.

## 5.2 Basic Syntax

Signal selectors — access top-level signal envelope fields:

signal.id                   -- Unique signal ID (string)
signal.source               -- Transport source identifier
signal.intent               -- Resolved intent ID (string)
signal.timestamp.wall       -- Wall clock ISO timestamp
signal.timestamp.logical    -- Logical clock tick (integer)
signal.sessionId            -- Associated session ID

Payload path access — traverse the payload body using dot notation and bracket indexing:

payload.body.user.email          -- Nested object path
payload.body.items[0].price      -- Array index access
payload.body.items[*].qty        -- Wildcard: all items' qty values
payload.headers["x-locale"]      -- Header access (bracket notation for hyphenated keys)
payload.meta.priority            -- Payload metadata fields

Filter expression (WHERE clause):

WHERE signal.intent == "commerce.purchase" AND payload.body.cart.total > 100

Projection (SELECT clause):

SELECT signal.id, payload.body.user.id AS userId, payload.meta.priority AS prio

## 5.3 StratyxScript Operators

| Category | Operator | Description | Example |
| --- | --- | --- | --- |
| Comparison | == | Strict equality (type-aware) | signal.intent == "greet" |
| != | Strict inequality | payload.status != "cancelled" |  |
| > | Greater than (numeric) | payload.body.amount > 100 |  |
| < | Less than (numeric) | payload.body.qty < 10 |  |
| >= | Greater than or equal | payload.body.rating >= 4.5 |  |
| <= | Less than or equal | signal.timestamp.logical <= 100 |  |
| Logical | AND | Both conditions must be true | intent == "buy" AND amount > 0 |
| OR | Either condition must be true | intent == "buy" OR intent == "order" |  |
| NOT | Negates the expression | NOT signal.intent STARTS_WITH "test." |  |
| String | CONTAINS | Substring match (case-sensitive) | payload.body.text CONTAINS "urgent" |
| STARTS_WITH | Prefix match | signal.intent STARTS_WITH "support." |  |
| ENDS_WITH | Suffix match | payload.body.email ENDS_WITH "@acme.com" |  |
| MATCHES | Regular expression match (ECMAScript syntax) | payload.body.sku MATCHES "^[A-Z]{3}-\d{6}$" |  |
| Array | IN | Value is in the given list | payload.body.locale IN ["en-US", "en-GB"] |
| ANY | At least one array element matches predicate | ANY(payload.body.tags, t => t == "vip") |  |
| ALL | All array elements match predicate | ALL(payload.body.items, i => i.qty > 0) |  |
| COUNT() | Returns array length as numeric | COUNT(payload.body.items) > 0 |  |
| Temporal | BEFORE(t) | Timestamp is before the given time expression | signal.timestamp.wall BEFORE("2026-07-01T00:00:00Z") |
| AFTER(t) | Timestamp is after the given time expression | signal.timestamp.wall AFTER("2026-01-01T00:00:00Z") |  |
| WITHIN(duration) | Timestamp is within the given ISO 8601 duration from now | signal.timestamp.wall WITHIN("PT1H") |  |
| DURING(window) | Timestamp falls within a named time window | signal.timestamp.wall DURING("business-hours") |  |
| Existence | EXISTS | Path exists in the payload (non-null, non-undefined) | EXISTS payload.body.promoCode |
| IS_NULL | Path is explicitly null | payload.body.shippingAddress IS_NULL |  |
| IS_DEFINED | Path exists, even if null | payload.body.optionalField IS_DEFINED |  |
| Type | IS_TYPE(name) | Value is of the given type: string, number, boolean, array, object | payload.body.metadata IS_TYPE("object") |

## 5.4 StratyxScript in Routing Rules

StratyxScript expressions are the standard way to express layer activation conditions and within-layer conditional routing. The following example shows a complete routing manifest:

routing:
  # High-value purchase routing — priority 1 (evaluated first)
  - when: "signal.intent == 'commerce.purchase' AND payload.body.cart.total > 1000"
    route: commerce.vip-checkout
    priority: 1

  # Standard purchase routing
  - when: "signal.intent == 'commerce.purchase' AND payload.body.cart.total > 0"
    route: commerce.checkout
    priority: 2

  # Support routing — wildcard intent namespace match
  - when: "signal.intent STARTS_WITH 'support.'"
    route: support.triage
    priority: 3

  # International locale routing
  - when: "signal.intent STARTS_WITH 'support.' AND NOT payload.headers['x-locale'] STARTS_WITH 'en'"
    route: support.international-triage
    priority: 2

  # Temporal routing — after-hours signals route to async queue
  - when: "NOT signal.timestamp.wall DURING('business-hours')"
    route: async.after-hours-queue
    priority: 5

  # Default fallback — always matches if no higher-priority rule matched
  - default: general.fallback

## 5.5 StratyxScript in Module Inputs

Modules can declare StratyxScript extraction expressions directly in their input schema definition, allowing the runtime to automatically populate module inputs from the payload envelope without requiring the module to manually navigate the payload:

input: schema({
  // Static StratyxScript path extraction
  userId: qsl('payload.body.user.id'),
  cartTotal: qsl('payload.body.cart.total'),
  locale: qsl('payload.headers["x-locale"]', { default: 'en-US' }),

  // StratyxScript with type coercion
  itemCount: qsl('COUNT(payload.body.cart.items)', { type: 'number' }),

  // Standard Zod field (populated from direct module input binding, not StratyxScript)
  sessionId: z.string(),
}),

## 5.6 StratyxScript REPL

Running stratyx qsl opens an interactive REPL for developing and debugging StratyxScript expressions against real trace data or synthetic payloads.

$ stratyx qsl
Stratyx StratyxScript REPL v2.4.1 — type \help for commands
qsl> \load trc_01J2K9XMQR3VZAP4B7N6
Loaded trace trc_01J2K9XMQR3VZAP4B7N6 (14 events, 3 payloads)

qsl> SELECT signal.intent, payload.body.cart.total WHERE payload.body.cart.total > 50
Result: { intent: "commerce.purchase", cart_total: 149.99 }

qsl> \explain signal.intent STARTS_WITH 'support.'
Execution plan:
  1. FIELD_ACCESS  signal.intent  [O(1)]
  2. STARTS_WITH   "support."     [O(n) where n = len(value)]
  Estimated cost: TRIVIAL

qsl> \history
1: SELECT signal.intent, payload.body.cart.total WHERE ...
2: \explain signal.intent STARTS_WITH 'support.'

| REPL Command | Description |
| --- | --- |
| \load <trace-id> | Load a trace from the provenance ledger into the REPL context for querying |
| \load --file <path> | Load a payload JSON file into the REPL context |
| \eval <expression> | Evaluate a StratyxScript expression against the current context |
| \explain <expression> | Show the execution plan for a StratyxScript expression without evaluating it |
| \history | Show the command history for the current REPL session |
| \clear | Clear the current context |
| \exit | Exit the REPL |

## 5.7 StratyxScript Grammar (EBNF)

The formal grammar for core StratyxScript constructs. All productions are case-insensitive for keywords (operators and function names).

query          ::= select_clause? where_clause? order_clause?
                 | where_clause

select_clause  ::= "SELECT" projection ("," projection)*
projection     ::= path ("AS" identifier)?

where_clause   ::= "WHERE" expression

order_clause   ::= "ORDER" "BY" path ("ASC" | "DESC")?

expression     ::= conjunction ("OR" conjunction)*
conjunction    ::= negation ("AND" negation)*
negation       ::= "NOT"? comparison
comparison     ::= path operator value
                 | path temporal_op temporal_arg
                 | path existence_op
                 | path type_op "(" string ")"
                 | "(" expression ")"
                 | array_func "(" path "," lambda ")" operator value
                 | "COUNT" "(" path ")" operator number

operator       ::= "==" | "!=" | ">" | "<" data-id="860" | ">=" | "<=" data-id="861"
                 | "CONTAINS" | "STARTS_WITH" | "ENDS_WITH"
                 | "MATCHES" | "IN"

temporal_op    ::= "BEFORE" | "AFTER" | "WITHIN" | "DURING"
temporal_arg   ::= "(" string ")"    (* ISO 8601 timestamp, duration, or window name *)

existence_op   ::= "EXISTS" | "IS_NULL" | "IS_DEFINED"
type_op        ::= "IS_TYPE"
array_func     ::= "ANY" | "ALL"

lambda         ::= identifier "=>" expression

path           ::= segment ("." segment | "[" (number | "*" | string) "]")*
segment        ::= "signal" | "payload" | "session" | identifier
identifier     ::= [a-zA-Z_][a-zA-Z0-9_]*
string         ::= '"' [^"]* '"'
number         ::= [0-9]+ ("." [0-9]+)?
value          ::= string | number | "true" | "false" | "null"
                 | "[" value ("," value)* "]"

## 5.8 StratyxScript Error Codes

| Error Code | Category | Description | Common Cause |
| --- | --- | --- | --- |
| StratyxScript_PARSE_ERROR | Parse | Expression could not be parsed against the StratyxScript grammar | Syntax error, unmatched parentheses, unknown keyword |
| StratyxScript_TYPE_MISMATCH | Type | Operator applied to incompatible types (e.g., string compared with > operator) | Numeric operator on a string path, or string operator on a numeric path |
| StratyxScript_PATH_NOT_FOUND | Runtime | The specified path does not exist in the current payload (and no default was provided) | Optional field accessed without EXISTS guard or { default } option |
| StratyxScript_TIMEOUT | Runtime | StratyxScript expression evaluation exceeded the configured timeout (default: 50ms) | Complex MATCHES regex, very large arrays, deeply nested path traversal |
| StratyxScript_UNDEFINED_FUNCTION | Parse | A function name used in the expression is not registered in the StratyxScript function registry | Typo in built-in function name, or custom function not registered |

Stratyx 2.x Documentation   ·   Section 6: Payload Semantics