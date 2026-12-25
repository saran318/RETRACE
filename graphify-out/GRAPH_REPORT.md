# Graph Report - ReTrace  (2026-12-24)

## Corpus Check
- Corpus is ~6,732 words - fits in a single context window. You may not need a graph.

## Summary
- 76 nodes · 108 edges · 11 communities
- Extraction: 76% EXTRACTED · 24% INFERRED · 0% AMBIGUOUS · INFERRED: 26 edges (avg confidence: 0.94)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- API, Studio & Milestones 3-4
- Spec, PoC & ADR Planning
- Product Modes & Principles
- Milestones 5-7 & Backlog
- Faults & Replay Subsystem
- Flagship Payment Demo
- Agent Governance & Rules
- Deterministic Simulation Core
- Core & Replay Milestones
- Event Schema & Journal
- Core & SDK Architecture

## God Nodes (most connected - your core abstractions)
1. `retrace-api` - 14 edges
2. `Flagship Payment System Demo` - 9 edges
3. `retrace-sim` - 8 edges
4. `retrace-events` - 7 edges
5. `RETRACE` - 6 edges
6. `retrace-replay` - 6 edges
7. `apps/studio (RETRACE Studio Frontend)` - 6 edges
8. `Milestone 3: API, SDK, CLI, and Persistence (Weeks 7-8)` - 6 edges
9. `retrace-core` - 5 edges
10. `retrace-faults` - 5 edges

## Surprising Connections (you probably didn't know these)
- `retrace-otel` --implements--> `Operating Mode B: External Telemetry Investigation`  [INFERRED]
  ARCHITECTURE.md → PROJECT.md
- `Non-Negotiable Product Truth` --semantically_similar_to--> `Product Principles`  [INFERRED] [semantically similar]
  AGENTS.md → PROJECT.md
- `First Proof-of-Concept Design` --conceptually_related_to--> `Flagship Payment System Demo`  [INFERRED]
  ARCHITECTURE.md → PROJECT.md
- `Determinism Model` --rationale_for--> `Operating Mode A: Controlled Simulation and Replay`  [INFERRED]
  ARCHITECTURE.md → PROJECT.md
- `Agent E: QA, Research, and Observability` --references--> `Flagship Payment System Demo`  [EXTRACTED]
  AGENTS.md → PROJECT.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **RETRACE Rust Crates** — architecture_retrace_core, architecture_retrace_sim, architecture_retrace_events, architecture_retrace_replay, architecture_retrace_faults, architecture_retrace_causality, architecture_retrace_otel, architecture_retrace_api, architecture_retrace_sdk [EXTRACTED 1.00]
- **Flagship Payment System Demo Services** — project_api_gateway, project_payment_service, project_inventory_service, project_message_broker, project_notification_service [EXTRACTED 1.00]
- **Controlled Simulation and Replay Pillars** — architecture_virtual_clock, architecture_deterministic_scheduler, architecture_event_envelope, architecture_replay_manifest, architecture_fault_model, architecture_append_only_journal [INFERRED 0.95]

## Communities (11 total, 0 thin omitted)

### Community 0 - "API, Studio & Milestones 3-4"
Cohesion: 0.16
Nodes (17): Agent C: Frontend Studio, Agent D: API, Storage, and Integration, Agent E: QA, Research, and Observability, apps/cli (RETRACE CLI), apps/studio (RETRACE Studio Frontend), Frontend State Boundaries, Axum REST API (/api/v1/*), retrace-api (+9 more)

### Community 1 - "Spec, PoC & ADR Planning"
Cohesion: 0.20
Nodes (12): Todo Kanso Tracking Protocol, ADR-001 Simulation Runtime Selection, Architecture Decision Records (ADRs 1-10), First Proof-of-Concept Design, todo-list.md (Todo Kanso Task List), RET-1..RET-9: Ready Milestone 0 Tasks, PROJECT.md (Project Specification), Repository Layout (+4 more)

### Community 2 - "Product Modes & Principles"
Cohesion: 0.22
Nodes (9): Non-Negotiable Product Truth, Branch Semantics (Full Re-Execution), Causal Analysis Model and Provenance, retrace-causality, Operating Mode A: Controlled Simulation and Replay, Operating Mode B: External Telemetry Investigation, Product Principles, RETRACE (+1 more)

### Community 3 - "Milestones 5-7 & Backlog"
Cohesion: 0.25
Nodes (8): RET-58..RET-67: Backlog Post-v0.1 Tasks, RET-38..RET-44: Ready Milestone 5 Tasks, RET-45..RET-49: Ready Milestone 6 Tasks, RET-50..RET-57: Ready Milestone 7 Tasks, Milestone 5: Investigation Workflow (Weeks 12-13), Milestone 6: Telemetry Integration (Week 14), Milestone 7: Hardening and v0.1 Release (Weeks 15-16), Post-v0.1 Candidates

### Community 4 - "Faults & Replay Subsystem"
Cohesion: 0.40
Nodes (6): Agent A: Rust Simulation Engine, Agent B: Events, Replay, and Fault Engine, Fault Model, Replay Manifest and Equivalence Verification, retrace-faults, retrace-replay

### Community 5 - "Flagship Payment Demo"
Cohesion: 0.33
Nodes (6): API Gateway (Payment Demo), Inventory Service (Payment Demo), Message Broker (Payment Demo), Notification Service (Payment Demo), Flagship Payment System Demo, Payment Service (Payment Demo)

### Community 6 - "Agent Governance & Rules"
Cohesion: 0.50
Nodes (4): Contract-First Rules, AGENTS.md (Agent and Contribution Guide), Graphify Knowledge Graph Rules, Human Technical Lead

### Community 7 - "Deterministic Simulation Core"
Cohesion: 0.67
Nodes (4): Determinism Model, Deterministic Scheduler, retrace-sim, Virtual Clock

### Community 8 - "Core & Replay Milestones"
Cohesion: 0.50
Nodes (4): RET-10..RET-15: Ready Milestone 1 Tasks, RET-16..RET-21: Ready Milestone 2 Tasks, Milestone 1: Rust Core and Event Model (Weeks 3-4), Milestone 2: Faults and Replay (Weeks 5-6)

### Community 9 - "Event Schema & Journal"
Cohesion: 0.67
Nodes (3): Append-Only Segmented Event Journal, EventEnvelope and Logical Ordering, retrace-events

### Community 10 - "Core & SDK Architecture"
Cohesion: 0.67
Nodes (3): ARCHITECTURE.md (Technical Architecture), retrace-core, retrace-sdk

## Knowledge Gaps
- **25 isolated node(s):** `ARCHITECTURE.md (Technical Architecture)`, `v0.1 Scope and Exclusions`, `API Gateway (Payment Demo)`, `Payment Service (Payment Demo)`, `Inventory Service (Payment Demo)` (+20 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `retrace-api` connect `API, Studio & Milestones 3-4` to `Product Modes & Principles`, `Core & SDK Architecture`, `Faults & Replay Subsystem`, `Deterministic Simulation Core`?**
  _High betweenness centrality (0.305) - this node is a cross-community bridge._
- **Why does `Flagship Payment System Demo` connect `Flagship Payment Demo` to `API, Studio & Milestones 3-4`, `Spec, PoC & ADR Planning`, `Product Modes & Principles`, `Milestones 5-7 & Backlog`?**
  _High betweenness centrality (0.176) - this node is a cross-community bridge._
- **Why does `retrace-sim` connect `Deterministic Simulation Core` to `API, Studio & Milestones 3-4`, `Spec, PoC & ADR Planning`, `Faults & Replay Subsystem`, `Event Schema & Journal`, `Core & SDK Architecture`?**
  _High betweenness centrality (0.157) - this node is a cross-community bridge._
- **What connects `ARCHITECTURE.md (Technical Architecture)`, `v0.1 Scope and Exclusions`, `API Gateway (Payment Demo)` to the rest of the system?**
  _25 weakly-connected nodes found - possible documentation gaps or missing edges._