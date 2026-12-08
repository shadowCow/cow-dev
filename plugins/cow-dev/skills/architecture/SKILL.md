---
name: architecture
description: Ports-and-adapters structure for programs. Use when writing, adding, or restructuring production code.
---

# Architecture: ports and adapters

Apply to new or modified code; don't restructure existing code unprompted. The repo's `docs/` overrides layout and naming here.

## Roles

- **main**: slim entry point. Reads config (env, args, config files), builds adapters, wires them up, starts. Nothing else.
- **core**: application logic. Exposes a defined **application API** (use cases / services) for inbound adapters; everything else in core is internal.
- **outbound ports**: interfaces core needs to call. Defined in core, in core's domain terms — no technology types (SQL rows, HTTP responses, file handles).
- **inbound adapters**: what external clients (users or other programs) call to drive the application: HTTP, CLI, UI, message consumers. They translate requests into calls on core's application API and results back out.
- **outbound adapters**: implement outbound ports against external systems: filesystem, database, network, clock, randomness, environment.

## Thin adapters

Adapters are thin translation layers: convert between the external representation (HTTP request, CLI args, SQL rows, API payloads) and core's terms, then call through. Keep logic in them to the minimum the translation needs.

Anything interesting goes in core: business rules, validation beyond parsing, decisions and branching on domain state, orchestration of multiple calls or ports, retries/fallback policy, sequencing, and aggregation. If an adapter calls more than one core operation or port to fulfil one request, or makes a decision a test of the application would care about, that logic belongs in core.

Test: could you swap this adapter for another technology (HTTP → CLI, Postgres → files) without re-implementing any behavior? If not, move the behavior into core.

## Dependency rules

| Component         | May depend on |
|-------------------|---------------|
| main              | everything |
| inbound adapters  | core's application API; outbound ports (implementations injected by main) |
| outbound adapters | core |
| core              | nothing in adapters or main |

Adapters never depend on each other.

## Core purity

Core does no I/O and doesn't touch the clock, randomness, or environment directly — only through outbound ports. Pure third-party libraries are fine; libraries that do I/O are not.

## Suggested layout

```
src/
├── main.<ext>
├── core/
│   └── ports/
└── adapters/
    ├── inbound/<name>/
    └── outbound/<name>/
        ├── real…
        └── fake…
```

## Fakes

Every outbound port has a functional fake next to its real adapter. It's a first-class adapter: main may wire it in (e.g. dev or demo mode). Real and fake pass the same contract tests; see the `test-guidelines` skill.

## Programs and packages

- Each program has its own main, core, and adapters.
- A CLI that is part of the program is an inbound adapter. A client for a remote server is its own program; the server's API is an outbound port of that client.
- A library has no main; its public API is its inbound adapter.
- A tiny single-file script is exempt.
- **Shared packages** (code shared between programs) don't follow the strict program structure: no main, usually no inbound adapters. They still keep in-process and out-of-process code separate, and follow the `test-guidelines` skill. Typically either:
  - **pure domain logic** — effectively a named core. Any component may depend on it, including core.
  - **out-of-process protocol code** (e.g. a client for a third-party API) — I/O goes through ports with fakes, like outbound adapters. Only adapters may depend on its I/O parts; core stays pure.

## Enforcement

Where the language has a reasonable tool (e.g. dependency-cruiser, eslint-plugin-boundaries, import-linter, ArchUnit), propose an automated import-boundary check and document it in `docs/`. Otherwise, rely on review.
