# RETRACE --- Technical Architecture

> Status: Proposed architecture; decisions marked **ADR required** must
> be validated by the proof of concept.

## 1. Architecture goals

-   Make supported simulated executions reproducible.
-   Keep the execution engine independent from the UI and transport
    layer.
-   Make every persisted execution explainable and versioned.
-   Separate controlled simulation from imported production telemetry.
-   Support real-time UI updates without making the frontend
    authoritative.
-   Keep the first deployment local-first and inexpensive.
-   Permit future runtime adapters without leaking simulator-specific
    types across the product.

## 2. High-level architecture

``` mermaid
flowchart TB
    UI[RETRACE Studio<br/>React + TypeScript]
    CLI[RETRACE CLI]
    API[Axum API Gateway]
    WS[WebSocket Event Stream]
    CORE[retrace-core]
    SIM[retrace-sim]
    EVENTS[retrace-events]
    REPLAY[retrace-replay]
    FAULTS[retrace-faults]
    CAUSAL[retrace-causality]
    OTEL[retrace-otel]
    DB[(SQLite Metadata)]
    JOURNAL[(Append-only Event Segments)]
    ART[(Local Artifacts)]

    UI --> API
    UI <--> WS
    CLI --> API
    API --> CORE
    API --> SIM
    API --> REPLAY
    API --> FAULTS
    API --> CAUSAL
    API --> OTEL
    SIM --> EVENTS
    REPLAY --> EVENTS
    FAULTS --> SIM
    CAUSAL --> EVENTS
    API --> DB
    EVENTS --> JOURNAL
    API --> ART
```

The API coordinates operations. The simulation engine owns simulated
execution. The event subsystem owns event validation and durable journal
writing. The frontend visualizes server-authoritative state.

## 3. Crate responsibilities and dependency direction

### `retrace-core`

Owns stable domain concepts and interfaces:

-   ProjectId, ScenarioId, RunId, ServiceId, EventId.
-   Scenario and service definitions.
-   Run status and lifecycle.
-   Event envelope and schema version.
-   Fault policy model.
-   Invariant definitions and violation model.
-   Engine capability declarations.
-   Error types and shared result types.

Must not depend on Axum, SQLite, React, or a specific simulator
implementation.

### `retrace-sim`

Owns controlled execution:

-   Virtual clock abstraction.
-   Deterministic scheduler contract.
-   Simulated service actors.
-   Message transport abstraction.
-   Seeded random source.
-   External-input boundary.
-   Run lifecycle and cancellation.
-   Runtime adapter interface.

Evaluate Turmoil and MadSim behind an adapter. Do not expose either
library's types through public product APIs.

### `retrace-events`

Owns event contracts and persistence:

-   Event envelope validation.
-   Event type registry.
-   Schema versioning.
-   Append-only journal writer.
-   Segment rotation and checksums.
-   Event indexing metadata.
-   Journal reader and integrity verification.

Event writes must be ordered according to the simulator's explicit
logical ordering contract. Avoid assuming wall-clock timestamps uniquely
order events.

### `retrace-replay`

Owns deterministic re-execution:

-   Replay manifest.
-   Scenario and engine version checks.
-   Seed and input restoration.
-   Fault schedule restoration.
-   Replay runner.
-   Event comparison.
-   Mismatch diagnostics.
-   Branch creation metadata.

Initial replay strategy is deterministic re-execution from the
beginning. Snapshot restoration is not a v0.1 requirement.

### `retrace-faults`

Owns fault policy validation and scheduling:

-   Network delay.
-   Message drop.
-   Message duplication.
-   Service crash.
-   Service restart.
-   Fault target selectors.
-   Fault activation windows in virtual time or logical event positions.
-   Deterministic policy evaluation.

Fault policies must be serializable, versioned, and included in the
replay manifest.

### `retrace-causality`

Owns event relationship construction:

-   Parent-child event links.
-   Message send/receive links.
-   Explicit dependency links.
-   Logical ordering constraints.
-   Observed and inferred edge labels.
-   Causal subgraph extraction for incident inspection.

Do not infer causation from timestamps alone. Do not present a partial
order as a total order unless the execution contract establishes it.

### `retrace-otel`

Owns external telemetry ingestion:

-   OTLP receiver or supported import path.
-   Trace and span normalization.
-   Resource and service extraction.
-   Attribute mapping.
-   Imported telemetry storage.
-   Historical topology reconstruction.

Imported spans are not simulator events and must not be passed to
deterministic replay as if they were complete execution inputs.

### `retrace-api`

Owns application transport and orchestration:

-   Axum routes.
-   WebSocket sessions.
-   Authentication boundary (local mode first).
-   Project/scenario/run application services.
-   Persistence adapters.
-   Runtime lifecycle management.
-   Request validation and rate limits.
-   Structured errors.

The API process must not execute arbitrary user-provided code directly.

### `retrace-sdk`

Owns the supported Rust integration surface:

-   Service and scenario authoring helpers.
-   Deterministic message interfaces.
-   Explicit nondeterminism adapters.
-   Event instrumentation helpers.
-   Invariant registration.
-   Version compatibility.

The SDK must document what is and is not controlled by the simulator.

## 4. Determinism model

Determinism is a property of a defined execution boundary, not a magic
property of Rust or async code.

A reproducible run requires control or capture of all relevant
nondeterministic inputs:

1.  Scenario definition and version.
2.  Workload and input data.
3.  Engine/runtime version.
4.  Seeded random source and algorithm version.
5.  Virtual clock behavior.
6.  Scheduler tie-breaking rules.
7.  Message delivery and ordering decisions.
8.  Fault policy and activation decisions.
9.  External responses or recorded external inputs.
10. Any supported environment/configuration values that affect
    execution.

### Virtual clock

-   Simulated operations use logical/virtual time.
-   Wall-clock time is reserved for operational metadata and UI display.
-   Timers are registered with the virtual scheduler.
-   Advancing virtual time must be deterministic.

### Scheduler

-   Maintain an explicit ordered event queue.
-   Define a stable tie-break rule for equal logical timestamps.
-   Record scheduler decisions when required for diagnosis.
-   Do not depend on incidental host thread scheduling for simulated
    ordering.

### Randomness

-   Use a documented seeded PRNG.
-   Store seed and PRNG algorithm/version in the replay manifest.
-   Avoid unseeded system randomness in the controlled execution path.

### External inputs

-   External network, filesystem, clock, environment, and service calls
    are nondeterministic unless abstracted, simulated, or captured.
-   The SDK must make these boundaries explicit.
-   Replay must fail clearly when required inputs are unavailable; never
    silently substitute new values.

## 5. Event model

Every event should have a stable envelope and a typed payload.

Illustrative Rust model:

``` rust
pub struct EventEnvelope {
    pub schema_version: u16,
    pub event_id: EventId,
    pub run_id: RunId,
    pub logical_time: u64,
    pub sequence: u64,
    pub service_id: ServiceId,
    pub event_kind: EventKind,
    pub parent_event_id: Option<EventId>,
    pub correlation_id: Option<String>,
    pub causation_id: Option<String>,
    pub payload: EventPayload,
}
```

This is a conceptual schema, not a final API commitment. Prefer typed
IDs over raw strings in implementation. Define serialization and
compatibility rules before implementation.

### Event categories

-   RunStarted / RunCompleted / RunFailed.
-   ServiceStarted / ServiceStopped / ServiceCrashed / ServiceRestarted.
-   MessageSent / MessageDelivered / MessageDropped / MessageDuplicated.
-   TimerScheduled / TimerFired.
-   StateTransition.
-   FaultActivated / FaultDeactivated.
-   InvariantChecked / InvariantViolated.
-   CheckpointCreated.
-   ReplayStarted / ReplayCompleted / ReplayMismatch.
-   ExternalInputCaptured.

### Event ordering

Use a logical ordering contract such as `(logical_time, sequence)`
within a run. The sequence assignment authority must be explicit. Do not
rely on timestamps alone.

### Journal properties

-   Append-only segments.
-   Schema version per event.
-   Segment metadata and checksums.
-   Crash-safe flush policy documented.
-   Bounded buffering and backpressure.
-   Indexes for run, service, event kind, logical time, and correlation
    identifiers as appropriate.
-   Journal integrity verification.
-   Retention and export policies.

## 6. Replay manifest and verification

A replay manifest should contain:

-   Run ID and parent run ID if branched.
-   Scenario ID and immutable scenario version/hash.
-   Engine version and runtime adapter/version.
-   SDK compatibility version.
-   PRNG algorithm/version and seed.
-   Initial input references and content hashes.
-   Fault policy version and content hash.
-   Relevant configuration/environment capture.
-   Event schema version.
-   Replay equivalence policy.

### Replay process

1.  Load and validate the manifest.
2.  Verify required scenario, engine, and input versions.
3.  Initialize a fresh controlled runtime.
4.  Restore seed, virtual-time configuration, and fault schedule.
5.  Re-execute the scenario.
6.  Compare event streams using the defined equivalence policy.
7.  Report first mismatch, mismatch category, and nearby events.
8.  Persist replay result and diagnostic artifacts.

Replay equivalence must be explicit. Some volatile metadata (for
example, wall-clock creation time or generated run IDs) may be excluded,
while logical event ordering and semantic payloads should be compared.

## 7. Branch semantics

A branch is initially a new execution derived from a parent run's
scenario and inputs, with a changed configuration or fault policy.

It is not an arbitrary memory snapshot.

Branch metadata should include:

-   Parent run ID.
-   Branch point reference (initially a logical event or scenario
    phase).
-   Changed scenario/fault configuration.
-   New seed policy (same seed by default unless explicitly changed).
-   Engine version.
-   Comparison relationship.

For v0.1, implement full re-execution from the beginning with a changed
policy. A UI may present the selected event as the investigation focus
without claiming the engine resumed from an exact process snapshot.

## 8. Fault model

Initial fault types:

  -----------------------------------------------------------------------
  Fault                               Semantics to define
  ----------------------------------- -----------------------------------
  Network delay                       Add deterministic virtual delay to
                                      matching messages

  Message drop                        Drop matching messages according to
                                      policy

  Message duplication                 Deliver multiple copies with stable
                                      identifiers

  Service crash                       Stop a simulated service at a
                                      defined logical point

  Service restart                     Restart according to documented
                                      state-retention semantics
  -----------------------------------------------------------------------

Each fault must define: - Target selector. - Activation window. -
Probability or deterministic match rule. - Seed interaction if
probabilistic. - Priority and tie-breaking. - Event evidence emitted. -
Replay representation.

For the first prototype, prefer deterministic explicit fault schedules
over probabilistic policies. Add probabilistic policies only after
replay correctness is established.

## 9. Causal analysis model

Build a directed graph from evidence:

-   Explicit parent/child event IDs.
-   Message send-to-receive relationships.
-   Correlation and causation IDs.
-   Service dependency metadata.
-   Logical ordering constraints.

Every edge should carry provenance, such as `observed_message_link`,
`explicit_parent`, or `inferred_dependency`.

The UI must visually distinguish observed relationships from inferred
ones. A timestamp difference alone is not a causal edge.

## 10. API contracts

Proposed REST endpoints:

  Method   Path                                        Purpose
  -------- ------------------------------------------- -------------------
  POST     `/api/v1/projects`                          Create project
  GET      `/api/v1/projects`                          List projects
  GET      `/api/v1/projects/{project_id}`             Get project
  POST     `/api/v1/projects/{project_id}/scenarios`   Create scenario
  GET      `/api/v1/scenarios/{scenario_id}`           Get scenario
  POST     `/api/v1/runs`                              Start run
  GET      `/api/v1/runs/{run_id}`                     Run details
  POST     `/api/v1/runs/{run_id}/cancel`              Cancel run
  GET      `/api/v1/runs/{run_id}/events`              Query events
  POST     `/api/v1/runs/{run_id}/replays`             Start replay
  POST     `/api/v1/runs/{run_id}/branches`            Create branch run
  GET      `/api/v1/runs/{run_id}/causality`           Get causal graph
  POST     `/api/v1/telemetry/otlp`                    OTLP ingestion

All endpoints are provisional. Publish OpenAPI before frontend/backend
parallel implementation.

### WebSocket

Proposed path:

`/api/v1/ws/runs/{run_id}`

Message envelope:

``` json
{
  "schema_version": 1,
  "message_id": "stable-id",
  "run_id": "run-id",
  "kind": "event.recorded",
  "sequence": 42,
  "payload": {}
}
```

Initial message kinds:

-   `run.started`
-   `run.progress`
-   `service.state_changed`
-   `event.recorded`
-   `fault.activated`
-   `invariant.violated`
-   `replay.started`
-   `replay.completed`
-   `replay.mismatch`
-   `run.completed`
-   `run.failed`

Define reconnect, missed-message recovery, backpressure, and ordering
behavior. WebSocket messages are notifications; durable event history
remains authoritative.

## 11. Persistence architecture

### SQLite

Store: - Projects and project settings. - Scenario metadata and
immutable versions. - Run metadata and status. - Replay manifests. -
Branch relationships. - Telemetry import metadata. - Journal segment
index and offsets.

### Event segments

Store append-only event data in versioned segment files initially. The
journal writer should: - Rotate segments by size or configured
threshold. - Maintain checksums and metadata. - Support bounded
buffers. - Define durability/flush guarantees. - Recover or identify
truncated segments. - Support export and integrity verification.

Do not store huge event payloads as unbounded SQLite rows by default.
Re-evaluate storage after measuring real workloads.

## 12. Frontend architecture

### Application workspaces

1.  Overview --- projects, runs, recent incidents.
2.  Topology Studio --- service graph and configuration.
3.  Execution Lab --- timeline, replay controls, event inspector.
4.  Chaos Lab --- fault policy builder and experiment setup.
5.  Incident Explorer --- causal graph and run comparison.
6.  Telemetry Explorer --- imported OTLP traces.

### Shared UI systems

-   Global navigation and project switcher.
-   Command palette.
-   Run status and connection indicator.
-   Notification/event stream.
-   Reusable inspector panels.
-   Keyboard shortcuts.
-   Accessible focus and interaction states.

### Frontend state boundaries

-   TanStack Query: server-owned data and cache.
-   Zustand: transient workspace state, selected nodes, panel layout,
    local view preferences.
-   URL state: shareable project/run/workspace navigation where
    appropriate.
-   WebSocket: live notifications and incremental execution updates.
-   Durable event data: fetched from API, not treated as frontend-only
    state.

### Visual direction

Use a dark, high-contrast engineering workspace with restrained accent
colors. Make topology, timelines, causal relationships, and event
inspection the primary visual elements. Avoid turning every screen into
a KPI dashboard. 3D topology is optional and must not compromise
usability, accessibility, or performance; provide a 2D graph mode.

## 13. Security and isolation

-   Local-only mode is the first deployment target.
-   Never execute arbitrary scenario source inside the API process.
-   Use a separate controlled runner or sandbox boundary for
    user-defined workloads.
-   Apply CPU, memory, wall-clock, virtual-event, and artifact-size
    limits.
-   Validate scenario and telemetry payloads.
-   Restrict file access to project-scoped directories.
-   Redact secrets from event payloads.
-   Avoid persisting credentials in journals.
-   Authenticate remote access before enabling non-local deployments.
-   Apply upload size limits and rate limits to OTLP ingestion.
-   Treat telemetry attributes and service names as untrusted input.

## 14. Testing strategy

### Core correctness

-   Scheduler tie-breaking is stable.
-   Virtual clock advances according to contract.
-   Seeded randomness repeats.
-   Message delivery/drop/duplication semantics are correct.
-   Fault schedules repeat.
-   Event ordering and journal integrity hold.
-   Replay matches original execution for deterministic scenarios.
-   Replay reports first mismatch for deliberately altered inputs.
-   Branch metadata and parent links are correct.
-   Causal edges include provenance.

### Integration

-   Example payment system runs end-to-end.
-   REST and WebSocket contracts work together.
-   Cancellation is reliable.
-   Application restart preserves run metadata and event history.
-   OTLP import is separated from simulator replay.

### Frontend

-   Topology editing and validation.
-   Large timeline rendering and pagination.
-   Event inspector correctness.
-   WebSocket reconnect behavior.
-   Replay and branch workflow.
-   Keyboard navigation and accessible controls.

### Performance

Establish baselines rather than inventing targets prematurely.
Measure: - Events per second. - Scheduler overhead. - Journal write
throughput. - Replay speed versus original execution. - Memory per
active run. - Timeline rendering with large event counts. - Causal graph
construction and rendering.

## 15. Architecture decisions requiring ADRs

Create an ADR for each:

1.  Simulation runtime selection: Turmoil vs MadSim vs custom scheduler.
2.  Actor and message execution model.
3.  Determinism boundary and replay equivalence.
4.  Event schema and serialization format.
5.  Event journal durability and segmentation.
6.  Branch semantics and checkpoint roadmap.
7.  OTLP ingestion strategy.
8.  Local runner isolation.
9.  Frontend 2D/3D topology architecture.
10. Desktop packaging strategy, if/when needed.

## 16. First proof-of-concept design

Build a small payment flow with three to five simulated services.

Prototype requirements: - Controlled virtual clock. - Stable event
scheduler. - Seeded random source. - Deterministic message transport. -
One explicit network delay fault. - One explicit message-drop fault. -
Append-only event history. - Re-execution from the same manifest. -
Event equivalence check. - A concise report showing original and replay
event sequences.

Evaluate Turmoil and MadSim against the same workload. Record
compatibility, instrumentation access, determinism behavior, developer
ergonomics, testability, and performance.

Do not select a runtime based only on README claims. Verify behavior in
executable tests.

## 17. Definition of done

The architecture is ready for parallel product implementation when: -
Runtime proof of concept is complete. - ADR records the selected
execution strategy. - Shared Rust domain types are frozen for the first
milestone. - Event schema is versioned. - OpenAPI is published. -
WebSocket contract is documented. - Example scenario format is agreed. -
Replay equivalence policy is testable. - Agent ownership and integration
boundaries are documented.
