# Agentic OS Labs

**An operating system for agents that can be trusted with real work.**

Agents are learning to use our computers, codebases, documents, accounts and the web. What is missing is an operating layer that treats agent work as a first-class workload: what a task is allowed to do, what it may spend, what it actually changed, and how it can be continued or undone.

We are building that layer, in the open.

## What we believe

- **The task is the primitive.** Not a chat and not a process. An agent task is scoped, budgeted, resumable and attributable.
- **Authority is explicit.** Capabilities are granted per task as leases, not per app at install time. Delegation only narrows them.
- **Every effect is recorded.** File writes, shell commands, network calls, messages and desktop actions pass one mediated seam — so they can be inspected, audited and, where possible, undone.
- **Idle is free.** A parked task holds no capacity. A running phase binds inference, tools, storage or human attention — and pays for them.
- **One runtime, many workflows.** Code, desktop work and domain applications run on the same core. Editors and interfaces are surfaces, not the product.
- **Local and cloud together.** The cloud can provide models, tools and control; the device enforces local effects under the same lease and journal.
- **Open by default.** Safety code must be auditable. We build on open specs and open protocols.

## What we are building

- **Agentic OS** — the runtime and control plane: task scheduling, capability providers, scoped leases, budgets, effect ledger, approvals and continuity.
- **Tessera** — the context and memory layer: captures large tool output, makes it searchable and analysable, preserves provenance, and resumes bounded state across sessions. Designed for every workflow, not only code.
- **Workspace** — a fast native editor and agent workspace where the runtime meets code and everyday work.

## Status

Early design and first builds. Specs, source and tests land here as they become ready.

---

*Agentic OS Labs — agents that can be trusted with real work.*
