# ARCHITECTURE.md

> **Documentation applies to generation [8306](https://github.com/grigoriitropin/vehir-platform/releases/tag/8306).**

## 1. Design model

Vehir is designed around agent–computer interaction rather than human
terminal workflows. Every layer favors explicit structure, machine
discoverability, and fail-closed verification over implicit conventions:

- **Structured I/O end to end.** Capabilities accept and return JSON
  documents validated against code-derived contracts. Failures carry
  cataloged error codes, descriptions, and remediation hints.
- **Everything is a package.** The compiler, loader, microkernel,
  reconciler, services, enforcers, and tools are all named packages in
  one dependency graph.
- **Declarative reconciliation.** Desired top-level artifacts are
  declared in `declared-build-state.json`. Reconciliation resolves the
  transitive dependency closure, compiles objects, runs verification
  gates, and materializes a new generation.
- **Immutable generations.** Reconcile never mutates the running
  generation in place. A verified generation is promoted atomically by
  repointing the `current` symlink; previous generations remain intact
  for inspection and rollback.
- **Gradual, fail-closed enforcement.** Whole-universe invariants move
  through `warning` → `ratchet` (no new regressions while debt shrinks)
  → `active` (blocking). Active gates fail closed and refuse promotion.

## 2. Boot chain & runtime

Vehir runs as a single unprivileged Linux x86-64 user-space process with
no external dynamic linker or libc dependency:

```
execute-compact-binary → boot launcher → kernel → supervisor → managed services
```

- **First-stage launcher & native loading.**
  `libexec/execute-compact-binary-originating-matching-manifest` is the
  native ELF entry point. It derives the store root from its own
  executable path, expands relocatable `@/...` paths, validates and
  decodes `etc/boot-launch.json`, and hands off a prepared boot record to
  the second-stage launcher. Rather than using a system dynamic linker,
  Vehir resolves each target's transitive object closure from
  `bin/objlib/`, maps the objects, applies relocations, and transfers
  control directly; unresolved dependencies fail hard.
- **User-space microkernel & arenas.**
  The kernel initializes a managed memory arena (configured in
  `etc/boot-launch.json`, default 4 GiB) backed by a branching-tree
  allocator. Worker arenas are granted from this pool and reclaimed when
  workers exit.
- **Concurrent workers & admission control.**
  Workers run as concurrent OS threads sharing the process address space
  and coordinate through shared-memory rings and futex doorbells.
  Connection-driven collectors enforce capacity-based admission against
  the arena budget (always admitting at least one worker so small arenas
  cannot deadlock, and deferring additional concurrent workers when
  demand would exceed pool capacity minus reserve).
- **Service supervision.**
  The supervisor launches and monitors services declared in
  `etc/vsm/vsm-services.d/` (the MCP server and the experimental database
  service) through the same loader and worker model.

## 3. Source model, compiler & reconciliation

- **Packages, segments, and sidecars.**
  The source tree (`sources/`, 2,108 packages in generation 8306) is
  organized into semantic segment directories marked by `anchor.json`
  (managed via `manage-source-anchor-segment-directories`). Each package
  is written in either **IPM** (canonical structured IR) or **IPY**
  (typed pseudo-Python surface syntax lowered to the same IR), and may
  carry an `errors.json` sidecar defining its error catalog entries.
- **Source editing and code-intelligence tools.**
  - `render-unified-package-source-content` — unified route-addressed
    rendering for IPM and IPY with blast-radius summaries, error-sidecar
    reads, and live compiler/type-policy diagnostics.
  - `modifying-source-package-through-unified-source-patch-transactions` —
    atomic route-based source patches (`create`, `edit`, `delete`) and
    error-sidecar updates (`add-package-error`, `remove-package-error`),
    gated by syntax and policy-ratchet checks before publication.
  - `search-content-within-package-sources` and
    `locate-symbol-callers-across-package-graph` — full-tree source
    search across generations and reverse caller lookup.
  - `render-compiler-instruction-reference-through-shared-backend` and
    `validate-identifier-against-naming-policy-standard` — live
    compiler-backed instruction reference and naming-policy validation.
- **Self-hosting native compiler.**
  The compiler (`compile-process-starting-stdin-inside-native-elf-image`)
  is itself a package in the graph. It lowers IPM and IPY directly to
  x86-64 machine code, emitting native objects into `bin/objlib/` and
  standalone ELF executables where declared (such as
  `execute-compact-binary`).
- **Content-addressed storage and immutable generations.**
  Sources (`source-objects/`) and compiled artifacts (`objects/`) are
  deduplicated by SHA-256 digest and written atomically
  (write-to-temp-then-rename). Each generation (`generations/N/`) is an
  immutable directory holding its resolved sources, objects, policy
  manifest (`bin/tool-policy.json`), materialized error definitions
  (`error-definitions/`), configuration (`etc/`), analysis verdict, and
  lineage metadata.
- **Declarative reconciliation and generation history.**
  Top-level targets are maintained in
  `etc/reconcile/reconcile.d/declared-build-state.json` (via
  `manage-declared-build-state-package-records`).
  `reconcile-declared-build-state-record` computes the transitive package
  closure, derives `compiler_identity` from the running compiler object
  and compiler source closure, reuses unchanged artifacts by build ID,
  compiles updated targets, runs whole-universe verification gates, and
  switches `current` atomically only when all blocking gates pass.
  `manage-generation-history-through-verified-lineage` exposes generation
  history (`log`), lineage/evidence and kernel-age inspection (`inspect`),
  cross-generation and `scratch` package diffs (`diff`), and audited
  `rollback`.

## 4. Verification & enforcement

Vehir enforces invariants at three points: before source publication,
across the whole package graph during reconciliation, and against live
behavior via runtime checks.

- **Three-stage gate progression.**
  All 58 whole-universe static enforcers (in generation 8306) are
  declared in one policy registry (`declare-enforcement-policy-modes-registry`)
  and move along three severity levels:
  - **`warning`** (4 checks) — reported during reconciliation without
    blocking promotion; used to observe new rules before locking them in.
  - **`ratchet`** (37 checks) — compared against the parent generation;
    existing debt may stay or shrink, while any new violation blocks
    promotion.
  - **`active`** (17 checks) — fail-closed; any violation aborts
    reconciliation and leaves `current` untouched.
- **What static enforcers cover.**
  Structural and call-graph integrity (dangling calls, arity mismatches,
  duplicate functions, self-recursion, dead/unreachable code, undeclared
  variables), gradual native typing (`i64`, `str`, `ptr` compatibility
  under ratchets plus active core type semantics), naming policy, error
  catalog completeness, syscall and I/O monopolies, tool contracts, and
  source/object/memory budgets.
- **Pre-publication feedback.**
  Before writing a source edit, the unified patch editor validates syntax
  and runs the shared native type-policy comparison against the package's
  exact predecessor, rejecting regressions immediately instead of waiting
  for reconciliation.
- **Runtime verification suite.**
  `verify-declared-runtime-checks-against-expectations` runs end-to-end
  behavioral checks against the active generation (startup launcher
  validation, HTTP loopback headers and Bearer auth, MCP protocol
  negotiation, unified source editing and restoration, journal ordering,
  and storage codecs), returning a structured per-check report.

## 5. MCP boundary, observability & export

- **MCP entry point.**
  Public capabilities are exposed through one MCP tool (`shell`) over a
  loopback-only HTTP server (`127.0.0.1`, port in `etc/mcp/listen.json`,
  default `8765`). Requests require strict HTTP/JSON-RPC 2.0 framing,
  loopback-only headers, and an `Authorization: Bearer <token>` header
  backed by `<store-root>/secrets/mcp-access-token` (auto-generated on
  first start). Supports MCP `2025-06-18`, `2025-11-25`, and `2026-07-28`
  (`server/discover`).
- **Contracts and errors.**
  Reconciliation derives tool request contracts into `bin/tool-policy.json`
  and rejects unknown operations or fields before dispatch. Capabilities
  and argument trees are discovered at runtime via
  `render-public-capability-catalog-entry-details` (`list`, `inspect`).
  Errors are defined in per-package `errors.json` sidecars and gated by
  `error_catalog_completeness`.
- **Observability.**
  - `query-journal-records-returning-filtered-timeline` — lists services
    and queries generation logs by service, time window, limit, and
    interleaved MCP traffic (`var/mcp-log/mcp.jsonl`). Journal verbosity
    is controlled via `etc/journal.json` (`{"verbosity": 0..5}`, default
    `2`, read per write; `0` disables normal entries).
  - `report-kernel-memory-allocation-region-counters` / `...-state` —
    live arena capacity, usage, free regions, and grant/return counters.
- **Export and experimental database.**
  `export-generation-toward-relocatable-target` materializes a `stable`
  generation (`generations/N/`, `objects/`, `source-objects/`, and
  `database-pool/` filtered by `privacy_scope: public|all`) using
  relocatable `@/...` paths. Generation 8306 also includes an embedded
  transactional database service (`127.0.0.1:8766`); it is early and
  experimental.

## 6. Architectural boundaries

Key structural boundaries of generation 8306:

- **Platform target.** Linux x86-64 only.
- **Shared worker address space.** Workers run as OS threads in one
  process without hardware memory isolation; severe worker faults or
  runaway operations can affect or terminate the kernel, and there is no
  graceful kernel shutdown or per-tool timeout.
- **Sequential build execution.** Reconciliation compiles packages
  sequentially inside one worker.
- **Unenforced cross-segment boundaries and global publication lock.**
  Segments organize packages by topic without enforcing call boundaries
  between them, and source edits serialize on a single global publication
  lock.
- **Legacy and type-coverage debt.** Legacy IPM code paths, incomplete
  native-type coverage, and partial tool-contract derivation remain
  across the tree under `ratchet` enforcement.
