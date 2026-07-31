# Stratyx 2.x Developer Documentation

Welcome to the official documentation for **Stratyx 2.x**, a modular, declarative agent‑orchestration runtime designed for high‑throughput AI pipelines, deterministic temporal reasoning, and cryptographic provenance.

This site contains the full reference manual, module guide, runtime architecture, and onboarding materials for developers building with Stratyx.

---

<div style="display:flex; gap:2rem;">

  <div style="flex:0 0 250px; border-right:1px solid #ddd; padding-right:1rem;">

## 📚 Documentation Navigation

### **Core**
- [Architecture Overview](architecture.md)
- [Quickstart](quickstart.md)
- [Module Guide](modules.md)
- [Layer Guide](layers.md)

### **Language**
- [StratyxScript Reference](stratyxscript.md)
- [Payload Semantics](payloads.md)
- [Intent Routing](intents.md)

### **Runtime Systems**
- [Temporal Engine](temporal.md)
- [Provenance System](provenance.md)
- [Runtime Lifecycle](lifecycle.md)

### **Examples**
- [Example Pipelines](examples.md)

### **Onboarding**
- [Developer Guide](onboarding.md)

### **Download**
- [📄 Full PDF Manual](../manual.pdf)

  </div>

  <div style="flex:1; padding-left:1rem;">

## 🚀 Welcome to Stratyx 2.x

Stratyx 2.x introduces a fully redesigned execution model, a typed Query Signal Language, a deterministic temporal engine, and a unified payload envelope.  
This documentation covers everything you need to build robust, auditable, and high‑performance agent pipelines.

### 🔥 Highlights of Stratyx 2.x

- **Declarative-first orchestration**
- **Intent-driven routing graph**
- **Deterministic temporal model (wall, logical, causal)**
- **Cryptographic provenance ledger**
- **Unified payload envelope with schema versioning**
- **Async + streaming module execution**
- **Zero-downtime hot reload**
- **Typed StratyxScript for routing, filtering, and queries**

### 🧭 Getting Started

If you're new to Stratyx, begin with:

1. [Quickstart](quickstart.md)
2. [Architecture Overview](architecture.md)
3. [Module Guide](modules.md)

These three sections will give you everything you need to scaffold your first Stratyx project.

### 🛠️ Developer Workflow

Stratyx provides a full CLI and runtime toolchain:

- `stratyx init` — scaffold a new project
- `stratyx dev` — run with hot reload
- `stratyx test` — module & layer testing
- `stratyx qsl` — interactive StratyxScript REPL
- `stratyx build` — production bundling

### 📦 Repository Structure

A typical Stratyx project includes:

