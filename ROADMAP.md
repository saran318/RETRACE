# RETRACE --- Roadmap and Milestones

## Planning assumptions

-   Initial target: approximately 16 weeks to an open-source v0.1.
-   A small team or multiple coding agents work in parallel after
    contracts are frozen.
-   Schedule is a planning estimate, not a delivery guarantee.
-   The first two weeks are a technical validation gate.

## Milestone 0 --- Technical proof of concept (Weeks 1--2)

**Goal:** prove that controlled deterministic execution and replay are
feasible with the chosen Rust runtime approach.

Tasks: - Read Turmoil and MadSim documentation and source where
necessary. - Implement the same small service interaction in both
candidates if practical. - Add a virtual-time scenario. - Add seeded
randomness. - Inject message delay and message loss. - Record an event
sequence. - Re-execute and compare event histories. - Measure throughput
and runtime compatibility. - Write ADR-001 selecting or rejecting each
candidate.

Exit criteria: - Reproducible test passes repeatedly. - Known
nondeterministic boundaries are documented. - Runtime decision has
evidence and trade-offs.

## Milestone 1 --- Rust core and event model (Weeks 3--4)

Tasks: - Create Cargo workspace. - Implement core IDs, domain types,
errors, and schema versions. - Implement controlled scheduler and
virtual clock abstraction. - Implement service actors and message
transport. - Implement event envelopes and append-only journal. - Add
correctness/property tests.

Exit criteria: - A multi-service scenario runs locally. - Event ordering
is explicit and stable. - Journal can be read and integrity-checked.

## Milestone 2 --- Faults and replay (Weeks 5--6)

Tasks: - Implement deterministic fault schedules. - Implement delay,
drop, duplication, crash, and restart semantics. - Create replay
manifest. - Implement deterministic re-execution. - Implement event
equivalence and mismatch diagnostics. - Implement branch metadata and
full re-execution with changed policy.

Exit criteria: - Same manifest reproduces equivalent event history. -
Altered fault policy creates a distinguishable branch. - Mismatch tests
fail with useful diagnostics.

## Milestone 3 --- API, SDK, CLI, and persistence (Weeks 7--8)

Tasks: - Axum REST API. - WebSocket event notifications. - SQLite
metadata persistence. - Journal segment index. - Rust SDK for supported
scenario authoring. - CLI for local project/run/replay operations. -
OpenAPI and API contract tests.

Exit criteria: - Example can be run and replayed through CLI/API. - UI
can subscribe to execution updates. - Data survives restart.

## Milestone 4 --- Studio frontend (Weeks 9--11)

Tasks: - Design tokens and application shell. - Project overview. -
Topology editor. - Live run status. - Execution timeline. - Event
inspector. - Replay controls. - Empty, loading, error, and disconnected
states. - Keyboard and accessibility basics.

Exit criteria: - A user can create, run, inspect, and replay a scenario
without using the CLI.

## Milestone 5 --- Investigation workflow (Weeks 12--13)

Tasks: - Causal graph based on observed event relationships. - Edge
provenance labels. - Invariant violation inspector. - Run comparison. -
Branch workflow. - Fault policy editor. - Exportable incident report.

Exit criteria: - The flagship payment scenario can be investigated
visually end-to-end.

## Milestone 6 --- Telemetry integration (Week 14)

Tasks: - OTLP ingestion. - Span/resource normalization. - Service
topology reconstruction. - Trace timeline and detail view. - Clear
separation of imported telemetry and simulator event data.

Exit criteria: - An OpenTelemetry sample trace can be imported and
inspected.

## Milestone 7 --- Hardening and v0.1 release (Weeks 15--16)

Tasks: - Correctness and regression suite. - Performance baselines. -
Storage recovery tests. - Resource limits and safe execution
boundaries. - Documentation and tutorials. - Example project and
screenshots. - Release packaging and versioning. - Known limitations and
security notes.

Exit criteria: - Clean local installation works. - Flagship
demonstration is repeatable. - Core correctness tests pass. -
Limitations are transparent. - v0.1 release candidate is tagged.

## Post-v0.1 candidates

Prioritize only after observing real usage: - More fault types and
workload models. - Snapshot-assisted replay, with precise semantics. -
More language SDKs. - Additional OTLP signals. - Containerized isolated
runner. - Kubernetes integration. - Multi-user collaboration. - Remote
execution workers. - Advanced state-space exploration. - AI-assisted
evidence-grounded incident summaries.

## Release gates

Do not advance solely because a calendar week has ended. Each milestone
requires: - Tests passing. - Documentation updated. - Interfaces
reviewed. - Demo scenario working. - Known limitations recorded.
