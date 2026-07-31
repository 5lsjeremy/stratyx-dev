# 2 — Quickstart

## 2.1 Prerequisites

Before installing Stratyx, verify the following runtime and infrastructure requirements are satisfied.

| Requirement | Minimum | Recommended | Notes |
| --- | --- | --- | --- |
| Node.js | 20.0.0 LTS | 22.x LTS | Required for TypeScript-native runtime |
| Python | 3.12.0 | 3.12.x | Alternative runtime target; full feature parity |
| RAM | 2 GB | 8 GB+ | Per runtime instance; scale with session volume |
| Disk | 500 MB | 20 GB+ | Additional storage for provenance ledger in production |
| Redis | 7.0 (optional) | 7.2+ | Required for distributed session store across multiple runtime instances |
| PostgreSQL | 15 (optional) | 16+ | Recommended provenance persistence backend for production |

| Tip For local development, neither Redis nor PostgreSQL is required. The runtime defaults to in-memory session storage and provenance store. These are not suitable for production or multi-instance deployments. |
| --- |

## 2.2 Installation

Install the Stratyx runtime and CLI using your preferred package manager:

# Node.js / TypeScript (npm)
npm install @stratyx/runtime @stratyx/cli

# Node.js / TypeScript (pnpm)
pnpm add @stratyx/runtime @stratyx/cli

# Python
pip install stratyx-runtime

# Python with optional extras
pip install "stratyx-runtime[postgres,redis]"

Verify the installation by checking the CLI version:

stratyx --version
# Stratyx CLI v2.4.1 · Runtime v2.4.1 · Node.js v22.3.0

| Warning Do not mix CLI and runtime versions across minor versions (e.g., CLI 2.3.x against runtime 2.4.x). Always install matching versions. The CLI version is enforced at startup — a mismatch will prevent the runtime from starting. |
| --- |

## 2.3 Initializing a Project

Use the stratyx init command to scaffold a new project. The --template flag selects the starting template. Available templates are: minimal, conversational, pipeline, and full.

stratyx init my-agent --template minimal
cd my-agent
stratyx dev

The scaffolded project has the following directory structure:

my-agent/
├── stratyx.config.ts        # Runtime configuration (required)
├── modules/                # Custom module definitions
│   └── example.module.ts   # Example classifier module
├── layers/                 # Layer composition files
│   └── core.layer.ts       # Core layer definition
├── intents/                # Intent schema registry
│   └── default.intents.ts  # Default intent definitions
├── payloads/               # Payload schema definitions
│   └── base.payload.ts     # Base payload schema
├── tests/                  # Test files for modules and layers
│   └── example.test.ts
└── .stratyx/                # Runtime state, schema cache & hot-reload watch files
    ├── module-registry.json
    └── temporal.snapshot

| File / Directory | Purpose | Committed to VCS? |
| --- | --- | --- |
| stratyx.config.ts | Primary runtime configuration. All top-level settings live here. | Yes |
| modules/ | All module definitions. Files are auto-discovered at startup. | Yes |
| layers/ | Layer compositions. Referenced explicitly in config. | Yes |
| intents/ | Intent schema registry entries. | Yes |
| payloads/ | Payload schema definitions used for validation. | Yes |
| .stratyx/ | Runtime state, caches, and hot-reload metadata. Generated at runtime. | No — add to .gitignore |

## 2.4 Your First Pipeline

The following example builds a minimal pipeline that receives a text signal, classifies its intent, and returns a structured response. This demonstrates the complete configuration and execution model at its simplest.

stratyx.config.ts — Runtime configuration:

import { defineConfig } from '@stratyx/runtime';

export default defineConfig({
  runtime: {
    mode: 'development',
    port: 4200,
    logLevel: 'debug',
  },
  layers: [
    './layers/core.layer.ts',
  ],
  provenance: {
    enabled: true,
    store: 'memory',         // Use 'postgres' in production
  },
  temporal: {
    clock: 'logical',        // Options: 'wall' | 'logical' | 'causal' | 'all'
  },
  intents: {
    registry: './intents/default.intents.ts',
  },
});

layers/core.layer.ts — Minimal layer definition:

import { defineLayer } from '@stratyx/runtime';
import { normalizerModule } from '../modules/normalizer.module';
import { classifierModule } from '../modules/classifier.module';
import { responderModule } from '../modules/responder.module';

export default defineLayer({
  meta: {
    id: 'core',
    description: 'Core processing layer — always active',
    type: 'core',
  },
  modules: [
    normalizerModule,    // Step 1: normalize raw text input
    classifierModule,    // Step 2: resolve intent from normalized text
    responderModule,     // Step 3: generate structured response
  ],
  hooks: {
    onInit: async (ctx) => {
      ctx.log('info', 'Core layer initialized');
    },
    onError: async (error, ctx) => {
      ctx.log('error', `Core layer error: ${error.message}`, { traceId: ctx.trace.id });
    },
  },
});

Invoking the pipeline — HTTP request:

curl -X POST http://localhost:4200/signal \
  -H "Content-Type: application/json" \
  -d '{
    "schema": "com.example.TextSignal@1.0.0",
    "body": { "text": "Hello, I need help with my order" }
  }'

Sample response:

{
  "stratyx": "2.0",
  "traceId": "trc_01J2K9XMQR3VZAP4B7N6",
  "sessionId": "ses_01J2K9XN0Y4W5D8C1F3E",
  "intent": {
    "id": "support.order_inquiry",
    "confidence": 0.94,
    "entities": [{ "type": "topic", "value": "order" }]
  },
  "body": {
    "message": "I'd be happy to help with your order. Could you provide your order number?"
  }
}

## 2.5 Running & Testing

| Command | Description |
| --- | --- |
| stratyx dev | Start the development server with hot-reload enabled on localhost:4200 |
| stratyx test | Run all tests in the tests/ directory using the Stratyx test runner |
| stratyx test module core.classifier | Run tests for a specific module, injecting mock context |
| stratyx qsl | Open the interactive StratyxScript REPL for live query testing against loaded payloads |
| stratyx build | Compile and bundle the project for production deployment |
| stratyx start | Start the runtime in production mode (no hot-reload, optimized logging) |

Stratyx 2.x Documentation   ·   Section 3: Module Guide