<style>
/* --- OPTIONAL DARK MODE TOGGLE --- */
:root {
  --bg: #ffffff;
  --fg: #222222;
  --accent: #4a7aff;
  --card-bg: #f5f5f5;
}

[data-theme="dark"] {
  --bg: #0d1117;
  --fg: #e6edf3;
  --accent: #7aa2ff;
  --card-bg: #161b22;
}

body {
  background: var(--bg);
  color: var(--fg);
}

a {
  color: var(--accent);
}

.card {
  background: var(--card-bg);
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  border: 1px solid #ddd;
}

.toggle-btn {
  cursor: pointer;
  padding: 0.4rem 0.8rem;
  border-radius: 6px;
  background: var(--card-bg);
  border: 1px solid #ccc;
  display: inline-block;
  margin-bottom: 1rem;
}
</style>

<script>
function toggleTheme() {
  const current = document.documentElement.getAttribute("data-theme");
  const next = current === "dark" ? "light" : "dark";
  document.documentElement.setAttribute("data-theme", next);
}
</script>

<div class="toggle-btn" onclick="toggleTheme()">🌗 Toggle Dark Mode</div>

# 🌌 Stratyx 2.x Developer Documentation

Welcome to the official documentation for **Stratyx 2.x**, a modular, declarative agent‑orchestration runtime designed for high‑throughput AI pipelines, deterministic temporal reasoning, and cryptographic provenance.

This site contains the full reference manual, module guide, runtime architecture, and onboarding materials for developers building with Stratyx.

---

# 🚀 Quick Navigation

<div class="card">

## 📚 Core Documentation
- [Architecture Overview](01-architecture-overview.md)
- [Quickstart](02-quickstart.md)
- [Module Guide](03-module-guide.md)
- [Layer Guide](04-layer-guide.md)

</div>

<div class="card">

## 🧠 Language Reference
- [StratyxScript Reference](05-stratyx-script-reference.md)
- [Payload Semantics](06-payload-semantics.md)
- [Intent Routing](07-intent-routing.md)

</div>

<div class="card">

## ⚙️ Runtime Systems
- [Temporal Engine](08-temporal-engine.md)
- [Provenance System](09-provenance-system.md)
- [Runtime Lifecycle](10-runtime-lifecycle.md)

</div>

<div class="card">

## 🧪 Examples & Onboarding
- [Example Pipelines](11-examples.md)
- [Developer Guide](12-onboarding.md)

</div>

<div class="card">

## 📄 Download
- [Full PDF Manual](Astryx%202.x%20Documentation.pdf)

</div>

---

# 🌠 Welcome to Stratyx 2.x

Stratyx 2.x introduces a fully redesigned execution model, a typed Query Signal Language, a deterministic temporal engine, and a unified payload envelope.  
This documentation covers everything you need to build robust, auditable, and high‑performance agent pipelines.

---

# 🔥 Highlights

- Declarative-first orchestration
- Intent-driven routing graph
- Deterministic temporal model (wall, logical, causal)
- Cryptographic provenance ledger
- Unified payload envelope with schema versioning
- Async + streaming module execution
- Zero-downtime hot reload
- Typed StratyxScript for routing, filtering, and queries

---

# 🧭 Getting Started

If you're new to Stratyx, begin with:

1. [Quickstart](02-quickstart.md)
2. [Architecture Overview](01-architecture-overview.md)
3. [Module Guide](03-module-guide.md)

These three sections will give you everything you need to scaffold your first Stratyx project.

---

# 🛠️ Developer Workflow

Stratyx provides a full CLI and runtime toolchain:

- `stratyx init` — scaffold a new project
- `stratyx dev` — run with hot reload
- `stratyx test` — module & layer testing
- `stratyx qsl` — interactive StratyxScript REPL
- `stratyx build` — production bundling

---

## 📦 Repository Structure

A typical Stratyx project includes:

    modules/      # Module definitions
    layers/       # Layer compositions
    intents/      # Intent registry
    payloads/     # Payload schemas
    tests/        # Module & layer tests
    .stratyx/     # Runtime state (ignored in VCS)

---

## 🧩 Extending Stratyx

Stratyx is designed for:

- Multi-agent orchestration
- LLM pipelines
- Event-driven systems
- Temporal scheduling
- Streaming document analysis
- Auditable enterprise workflows

Explore the examples section for real-world patterns.

---

## 💬 Feedback & Contributions

Found an issue or want to contribute?

**https://github.com/5lsjeremy/stratyx-dev**
