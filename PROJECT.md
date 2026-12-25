# RETRACE --- Project Specification

> **Working codename:** RETRACE\
> **Release target:** Open-source v0.1\
> **Product ambition:** Production-quality developer tool\
> **Architecture:** Rust-first, local-first, visual-first

## 1. Product vision

RETRACE is a developer-focused distributed-systems debugging and
deterministic simulation laboratory. It helps engineers construct
controlled distributed-system scenarios, inject failures, record
execution histories, reproduce failures inside a controlled runtime,
inspect event causality, and compare alternative executions.

RETRACE is not merely a monitoring dashboard, log viewer, chaos-testing
wrapper, or AI chatbot. Its core value is a connected workflow:

1.  Model a distributed application.
2.  Execute it in a controlled simulation environment.
3.  Inject deterministic faults.
4.  Record an immutable execution history.
5.  Replay the same execution and verify reproducibility.
6.  Inspect event relationships and invariant violations.
7.  Branch from a reproducible scenario with changed fault conditions.
8.  Compare outcomes.

## 2. Problem statement

Distributed applications are difficult to debug because failures can
depend on timing, concurrency, message delivery, retries, partial
failures, and interactions among services. Logs and traces provide
valuable evidence, but they do not automatically recreate the internal
execution state that produced a failure.

RETRACE addresses this by owning a controlled simulation runtime for
supported workloads, while also accepting external telemetry for
historical investigation.

### Two distinct operating modes

**A. Controlled simulation and replay**

-   RETRACE owns the scheduler, virtual clock, event queue, seeded
    randomness, and supported service interfaces.
-   Execution inputs and fault policies are recorded.
-   Replay re-executes a scenario from its initial conditions and
    verifies event-history equivalence under documented invariants.
-   Branching initially means re-execution with modified scenario or
    fault configuration, not arbitrary restoration of process memory.

**B. External telemetry investigation**

-   Ingest OpenTelemetry traces and related supported telemetry.
-   Reconstruct observed spans, service relationships, timing, and
    available attributes.
-   Display historical evidence and inferred relationships.
-   Do not claim that imported telemetry alone enables deterministic
    re-execution of an arbitrary production binary.

## 3. Target users

-   Backend and platform engineers.
-   Distributed-systems developers.
-   Reliability and test engineers.
-   Engineers building event-driven and microservice applications.
-   Students and researchers learning distributed-systems failure modes.

## 4. Product principles

1.  **Correctness before spectacle:** replay guarantees must be tested
    and precisely scoped.
2.  **Evidence before inference:** distinguish recorded facts from
    inferred causal relationships.
3.  **Local-first by default:** the first useful product must run
    locally without paid cloud infrastructure.
4.  **Rust owns the execution core:** simulation, scheduling, event
    recording, replay, and fault policies belong in Rust.
5.  **Frontend is a first-class product:** deliver a polished,
    interactive engineering workspace, not a generic admin dashboard.
6.  **Explicit contracts:** modules and agents share versioned schemas
    and APIs.
7.  **Safe by design:** never execute untrusted scenario code inside the
    API process.

## 5. Core user workflow

1.  Create a project.
2.  Define services and communication links in the topology studio.
3.  Configure a workload and correctness invariants.
4.  Configure a fault policy (for example, message delay, message loss,
    or service crash).
5.  Start an execution.
6.  Watch service state and event activity in real time.
7.  Inspect a detected invariant violation.
8.  Replay the run with the same inputs, seed, engine version, and fault
    schedule.
9.  Verify that the replay matches the recorded execution according to
    the supported equivalence rules.
10. Create a new branch with a changed fault policy.
11. Compare the original and branched outcomes.
12. Export an investigation report.

## 6. v0.1 scope

### Must-have

-   Local project management.
-   Service topology model and visual editor.
-   Controlled Rust simulation runtime.
-   Virtual clock and deterministic event scheduler.
-   Seeded randomness with recorded seed.
-   Service actors and deterministic message-passing abstraction.
-   Append-only execution event journal.
-   Execution metadata and versioned scenario definitions.
-   Initial fault types: network delay, message drop, message
    duplication, service crash, service restart.
-   Replay by deterministic re-execution.
-   Replay equivalence verification.
-   Timeline and event inspector.
-   Service state visualization.
-   Basic causal relationships from explicit message and parent-event
    links.
-   User-defined or built-in invariants.
-   Branch execution with changed fault configuration.
-   Side-by-side execution comparison.
-   Rust SDK and CLI for supported workloads.
-   OpenTelemetry trace ingestion for historical inspection.
-   Local persistence and exportable reports.
-   Automated correctness and integration tests.

### Explicitly out of scope for v0.1

-   Instruction-level deterministic hypervisor.
-   Guaranteed replay of arbitrary production binaries.
-   Arbitrary process-memory snapshots and restoration.
-   Kubernetes cluster orchestration.
-   Multi-host distributed simulation.
-   Hosted multi-tenant SaaS.
-   AI-generated root-cause conclusions.
-   Full replacement for Jaeger, Grafana, or commercial APM tools.
-   Untrusted user-code execution inside the API process.

## 7. Flagship demonstration

Build a fictional payment application containing:

-   API Gateway
-   Payment Service
-   Inventory Service
-   Message Broker
-   Notification Service

Demonstration sequence:

1.  Run a healthy transaction.
2.  Inject a controlled message delay or message loss.
3.  Trigger an invariant violation, such as payment accepted while
    inventory remains unchanged.
4.  Record the complete supported execution history.
5.  Replay using the same scenario version, seed, engine version, and
    fault schedule.
6.  Verify replay equivalence.
7.  Inspect the causal chain using recorded message and event
    relationships.
8.  Branch with a modified fault policy.
9.  Compare the branch against the original run.

The demo must clearly label simulated behavior and must not imply it is
a real production incident.

## 8. Proposed technology stack

  ------------------------------------------------------------------------
  Layer                   Technology              Responsibility
  ----------------------- ----------------------- ------------------------
  Core                    Rust                    Domain model and
                                                  execution contracts

  Async/runtime           Tokio                   Async infrastructure and
                                                  supported runtime
                                                  integration

  Simulation              Turmoil and/or MadSim   Controlled execution
                          evaluation; custom      
                          abstractions as needed  

  HTTP/WebSocket          Axum                    API and live updates

  Frontend                React, TypeScript, Vite Studio application

  Styling                 Tailwind CSS            Design system

  2D graph                React Flow              Editable service
                                                  topology

  3D visualization        Three.js / React Three  Optional 3D topology
                          Fiber                   mode

  State                   Zustand                 Client-side workspace
                                                  state

  Server data             TanStack Query          API state and caching

  Charts                  ECharts                 Metrics and execution
                                                  analytics

  Editor                  Monaco Editor           Scenario/configuration
                                                  editing

  Persistence             SQLite                  Projects and metadata

  Event storage           Append-only segmented   Execution journal
                          files initially         

  Telemetry               OpenTelemetry OTLP      External trace ingestion

  Testing                 Rust tests, property    Correctness and quality
                          tests, integration      
                          tests, frontend tests   
  ------------------------------------------------------------------------

Technology selections are proposed baselines. Runtime library selection
must follow the proof of concept and documented ADR.

## 9. Repository layout

``` text
retrace/
├── apps/
│   ├── studio/                 # React + TypeScript frontend
│   └── cli/                    # Developer CLI
├── crates/
│   ├── retrace-core/            # Domain types and contracts
│   ├── retrace-sim/             # Simulation runtime
│   ├── retrace-events/          # Event schema and journal
│   ├── retrace-replay/          # Replay and verification
│   ├── retrace-faults/          # Fault policies and injection
│   ├── retrace-causality/       # Event dependency analysis
│   ├── retrace-otel/            # OpenTelemetry ingestion
│   ├── retrace-api/             # Axum API and WebSockets
│   └── retrace-sdk/             # Rust user-facing SDK
├── examples/
│   └── payment-system/
├── docs/
│   ├── architecture/
│   ├── adr/
│   ├── api/
│   ├── event-schemas/
│   └── research/
├── tests/
├── Cargo.toml
├── Cargo.lock
├── README.md
├── PROJECT.md
├── ARCHITECTURE.md
├── ROADMAP.md
└── AGENTS.md
```

## 10. v0.1 acceptance criteria

A release candidate is acceptable only when:

-   A user can create and run the example payment system locally.
-   The simulator uses a controlled virtual clock and deterministic
    scheduling rules.
-   A scenario's seed, inputs, fault policy, engine version, and
    scenario version are persisted.
-   The same supported scenario can be replayed and its event history
    compared.
-   Replay verification reports mismatches rather than silently passing.
-   At least the initial fault types can be configured and tested.
-   The UI can display topology, execution timeline, event details, and
    service states.
-   An invariant violation can be inspected with supporting event
    evidence.
-   A branch can be run with a changed fault policy and compared with
    the original.
-   OTLP traces can be imported and viewed as historical telemetry,
    clearly separated from simulator replay.
-   Data survives application restart.
-   The documented local setup works on a clean supported development
    environment.
-   Automated tests cover scheduler determinism, event ordering, fault
    semantics, replay equivalence, and API integration.
-   Known limitations are documented.

## 11. Product risks

  -----------------------------------------------------------------------
  Risk                                Mitigation
  ----------------------------------- -----------------------------------
  Runtime does not expose enough      Prototype Turmoil and MadSim;
  control                             retain adapter boundary

  Hidden nondeterminism               Control time, randomness,
                                      scheduling, and external inputs

  Replay semantics are overstated     Publish explicit supported
                                      guarantees

  Event storage grows rapidly         Segment, index, bound, and prune
                                      data

  Causal graph implies false          Track observed vs inferred edges
  certainty                           

  UI complexity                       Separate topology, execution,
                                      fault, and incident workspaces

  Parallel agent integration fails    Freeze shared contracts before
                                      parallel implementation

  Unsafe user workloads               Keep execution local and sandboxed;
                                      never run arbitrary code in API
                                      process
  -----------------------------------------------------------------------

## 12. Naming and project status

RETRACE is a working codename. Research identified an existing product
using this name. Before public release, choose a distinct name and
perform trademark, package, domain, and repository-name checks. Do not
assume the working codename is legally available.

## 13. Immediate next milestone

Do not begin full parallel implementation immediately.

First complete a two-week technical proof of concept:

-   Evaluate Tokio Turmoil and MadSim.
-   Model a small multi-service payment workflow.
-   Control time, randomness, scheduling, and message delivery.
-   Record an event journal.
-   Re-execute the scenario.
-   Verify event-history equivalence.
-   Inject one or two faults and demonstrate a reproducible failure.
-   Record performance and integration findings.
-   Write an Architecture Decision Record selecting the runtime
    direction.

Only after this milestone should the team freeze the crate contracts and
begin parallel product development.
