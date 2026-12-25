# RETRACE --- Agent and Contribution Guide

## 1. Mission

Build RETRACE as a coherent Rust-first distributed-systems debugging
product. Agents must work against shared contracts and must not
independently invent incompatible domain models, APIs, or event formats.

## 2. Human technical lead

The project owner is responsible for: - Architecture decisions and ADR
approval. - Scope control. - Contract approval. - Integration and code
review. - Security and release acceptance.

Agents may propose alternatives, but must document trade-offs and wait
for approval before changing frozen contracts.

## 3. Agent workstreams

### Agent A --- Rust simulation engine

Owns: - `retrace-core` contributions related to simulation contracts. -
`retrace-sim`. - Virtual clock. - Scheduler. - Simulated actors and
messaging. - Runtime adapter evaluation.

Deliverables: - Unit and property tests. - Runtime comparison notes. -
Example deterministic scenario. - No direct frontend coupling.

### Agent B --- Events, replay, and fault engine

Owns: - `retrace-events`. - `retrace-replay`. - `retrace-faults`.

Deliverables: - Versioned event model implementation following approved
schema. - Journal writer/reader. - Replay manifest and equivalence
checks. - Fault policy validation and tests. - Mismatch diagnostics.

Coordinate closely with Agent A because replay correctness depends on
simulator contracts.

### Agent C --- Frontend Studio

Owns: - `apps/studio`. - Design system. - Application shell and
navigation. - Topology editor. - Timeline and event inspector. - Replay
and comparison workspaces.

Deliverables: - Responsive, accessible interface. - API-generated types
where possible. - Loading, empty, error, disconnected, and large-data
states. - No fabricated backend behavior presented as real
functionality.

### Agent D --- API, storage, and integration

Owns: - `retrace-api`. - SQLite adapters. - WebSocket protocol
implementation. - OpenAPI. - Application orchestration.

Deliverables: - Contract-compliant endpoints. - Persistence and recovery
tests. - WebSocket reconnect behavior. - Integration tests. - No
arbitrary scenario execution inside API process.

### Agent E --- QA, research, and observability

Owns: - Runtime research and comparative benchmarks. - End-to-end
tests. - Example payment-system scenario. - OpenTelemetry integration
prototype. - Documentation and reproducibility reports.

Deliverables: - Evidence-based runtime recommendation. - Regression
tests. - Reproducible demo instructions. - OTLP import validation. -
Performance baselines.

For a smaller team, combine workstreams, but retain ownership
boundaries.

## 4. Contract-first rules

Before parallel implementation, approve: - Rust domain types and IDs. -
Event envelope and event schema version. - Scenario configuration
format. - Replay manifest. - Fault policy schema. - REST OpenAPI
specification. - WebSocket message envelope and message kinds. - Error
response format. - Frontend API type-generation strategy.

If a contract change is necessary: 1. Explain why. 2. Identify affected
modules. 3. Propose migration/versioning. 4. Add or update tests. 5.
Obtain technical-lead approval. 6. Update documentation before dependent
work proceeds.

## 5. Definition of done for every task

-   Implementation matches the approved contract.
-   Tests cover normal and failure behavior.
-   No hidden mock data in production paths.
-   Errors are explicit and actionable.
-   Logging does not expose secrets.
-   Documentation is updated.
-   Formatting and lint checks pass.
-   No unrelated files or dependencies are changed.
-   The agent reports files changed, tests run, results, and known
    limitations.
-   The corresponding item(s) in `.kanso/todos/` are updated (see
    Section 11).
-   If code files were modified and `graphify-out/` exists, run
    `graphify update .` (see Section 12).

## 6. Rust standards

-   Prefer explicit types and domain IDs over loosely typed strings.
-   Avoid `unwrap()` and `expect()` in recoverable runtime paths.
-   Keep async boundaries deliberate.
-   Do not use wall-clock time in deterministic simulation logic.
-   Do not use unseeded randomness in controlled execution.
-   Keep simulator-specific dependencies behind adapters.
-   Use structured errors.
-   Document invariants and concurrency assumptions.
-   Add tests for ordering, cancellation, failure, and recovery.

## 7. Frontend standards

-   Use strict TypeScript.
-   Reuse design tokens and components.
-   Keep server state separate from transient UI state.
-   Treat backend event history as authoritative.
-   Support large timelines with pagination or virtualization.
-   Provide keyboard-accessible graph and inspector interactions.
-   Keep 2D topology usable even if 3D mode is unavailable.
-   Do not invent execution results or claim replay success from UI
    state alone.

## 8. Git and integration workflow

Suggested branches: - `main`: stable integration. - `feat/sim-*` -
`feat/replay-*` - `feat/api-*` - `feat/studio-*` - `feat/otel-*`

Rules: - Small, reviewable pull requests. - No direct pushes to main. -
CI must pass before merge. - Avoid simultaneous edits to shared contract
files. - Integrate vertical slices frequently. - Keep a working
end-to-end demo at each major milestone.

## 9. Required agent completion report

Every agent reports:

``` text
Task:
Owned modules:
Files changed:
Contracts used:
Tests added:
Commands executed:
Test results:
Known limitations:
Breaking changes:
Follow-up tasks:
```

## 10. Non-negotiable product truth

-   Imported OpenTelemetry traces are historical telemetry, not
    deterministic execution recordings.
-   Replay guarantees apply only within the documented controlled
    execution boundary.
-   A branch is initially a new execution with changed inputs/policy,
    not arbitrary process-memory restoration.
-   Causal relationships must show evidence/provenance.
-   Never claim a feature is complete without implementation and tests.

## 11. Todo Kanso tracking

Whenever you start, change the status of, or complete a task, update
`.kanso/todos/todo-list.md` (or the task's own `.md` file in
`.kanso/todos/` if one exists):

-   **Mark completed work done:** move the item to `## Done`, change
    `- [ ] ` to `- [x] `, and append `done:YYYY-MM-DD` with today's
    ISO date.
-   **Keep status accurate:** use only `## Backlog`, `## Ready`,
    `## Doing`, `## Review`, and `## Done`.
-   **Only mark done when verified:** do not check off a task until it
    satisfies Section 5 (Definition of done) and Section 10
    (Non-negotiable product truth).
-   **Preserve Todo Kanso metadata:** keep existing `RET-N` addresses
    and lower-case kebab-case `#labels` intact. Never invent or write
    `id`, `ref`, `parent`, or new addresses (Todo Kanso assigns
    addresses on Refresh).
-   **Log concise context:** add two-space-indented `Notes:` lines under
    an item when recording verification results, blockers, or follow-up
    pointers.
-   **Add untracked completed work:** if finished work has no matching
    item yet, add a new `- [x] <title> #<label> done:YYYY-MM-DD` line
    under `## Done` (without an address).
-   **Keep format valid:** preserve `kanso: list` front matter in
    `todo-list.md` and keep single-task files' YAML front matter valid
    between `---` lines.
-   **Report the update:** mention which to-do item(s) were updated in
    your completion summary.

## 12. Graphify knowledge graph

When working with the codebase, architecture, file relationships, or
project docs, follow the `graphify` skill rules:

-   **Query before grepping:** when `graphify-out/graph.json` exists,
    first run `graphify query "<question>"` (CLI) or `query_graph`
    (MCP). Use `graphify path "<A>" "<B>"` / `shortest_path` for
    relationships and `graphify explain "<concept>"` / `get_node` for
    focused concepts.
-   **Use the wiki when present:** if `graphify-out/wiki/index.md`
    exists, navigate it instead of reading raw files.
-   **Use the report sparingly:** read `graphify-out/GRAPH_REPORT.md`
    only for broad architecture reviews or when `query` / `path` /
    `explain` do not surface enough context.
-   **Keep the graph current:** after modifying code files in a session
    (once `graphify-out/` exists), run `graphify update .` (AST-only,
    no API cost). For doc, paper, or image changes, run
    `/graphify --update` manually.
-   **Stay honest with graph evidence:** never invent edges or hide
    cohesion scores; cite `source_location` when referencing facts from
    the graph, and mark uncertain links as `AMBIGUOUS`.
-   **Current repo note:** `graphify-out/` has not been generated yet;
    run `/graphify` when ready to build the initial graph (and
    `graphify hook install` once a git repository is initialized, if
    auto-rebuild on commit is wanted).
