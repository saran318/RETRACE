---
kanso: list
---

## Doing
- [ ] RET-1 Read Turmoil and MadSim documentation and source where necessary #milestone-0 #proof-of-concept
  Notes:
  Web research complete (Turmoil 0.7.x vs MadSim 0.2.34+). Local crate source not yet inspected because rustc/cargo are not installed on this Windows host.

## Ready
- [ ] RET-2 Implement the same small service interaction in both candidates if practical #milestone-0 #proof-of-concept
- [ ] RET-3 Add a virtual-time scenario #milestone-0 #proof-of-concept
- [ ] RET-4 Add seeded randomness #milestone-0 #proof-of-concept
- [ ] RET-5 Inject message delay and message loss #milestone-0 #proof-of-concept
- [ ] RET-6 Record an event sequence #milestone-0 #proof-of-concept
- [ ] RET-7 Re-execute and compare event histories #milestone-0 #proof-of-concept
- [ ] RET-8 Measure throughput and runtime compatibility #milestone-0 #proof-of-concept
- [ ] RET-9 Write ADR-001 selecting or rejecting each candidate #milestone-0 #proof-of-concept
- [ ] RET-10 Create Cargo workspace #milestone-1 #core-and-event-model
- [ ] RET-11 Implement core IDs, domain types, errors, and schema versions #milestone-1 #core-and-event-model
- [ ] RET-12 Implement controlled scheduler and virtual clock abstraction #milestone-1 #core-and-event-model
- [ ] RET-13 Implement service actors and message transport #milestone-1 #core-and-event-model
- [ ] RET-14 Implement event envelopes and append-only journal #milestone-1 #core-and-event-model
- [ ] RET-15 Add correctness/property tests #milestone-1 #core-and-event-model
- [ ] RET-16 Implement deterministic fault schedules #milestone-2 #faults-and-replay
- [ ] RET-17 Implement delay, drop, duplication, crash, and restart semantics #milestone-2 #faults-and-replay
- [ ] RET-18 Create replay manifest #milestone-2 #faults-and-replay
- [ ] RET-19 Implement deterministic re-execution #milestone-2 #faults-and-replay
- [ ] RET-20 Implement event equivalence and mismatch diagnostics #milestone-2 #faults-and-replay
- [ ] RET-21 Implement branch metadata and full re-execution with changed policy #milestone-2 #faults-and-replay
- [ ] RET-22 Axum REST API #milestone-3 #api-sdk-cli-persistence
- [ ] RET-23 WebSocket event notifications #milestone-3 #api-sdk-cli-persistence
- [ ] RET-24 SQLite metadata persistence #milestone-3 #api-sdk-cli-persistence
- [ ] RET-25 Journal segment index #milestone-3 #api-sdk-cli-persistence
- [ ] RET-26 Rust SDK for supported scenario authoring #milestone-3 #api-sdk-cli-persistence
- [ ] RET-27 CLI for local project/run/replay operations #milestone-3 #api-sdk-cli-persistence
- [ ] RET-28 OpenAPI and API contract tests #milestone-3 #api-sdk-cli-persistence
- [ ] RET-29 Design tokens and application shell #milestone-4 #studio-frontend
- [ ] RET-30 Project overview #milestone-4 #studio-frontend
- [ ] RET-31 Topology editor #milestone-4 #studio-frontend
- [ ] RET-32 Live run status #milestone-4 #studio-frontend
- [ ] RET-33 Execution timeline #milestone-4 #studio-frontend
- [ ] RET-34 Event inspector #milestone-4 #studio-frontend
- [ ] RET-35 Replay controls #milestone-4 #studio-frontend
- [ ] RET-36 Empty, loading, error, and disconnected states #milestone-4 #studio-frontend
- [ ] RET-37 Keyboard and accessibility basics #milestone-4 #studio-frontend
- [ ] RET-38 Causal graph based on observed event relationships #milestone-5 #investigation-workflow
- [ ] RET-39 Edge provenance labels #milestone-5 #investigation-workflow
- [ ] RET-40 Invariant violation inspector #milestone-5 #investigation-workflow
- [ ] RET-41 Run comparison #milestone-5 #investigation-workflow
- [ ] RET-42 Branch workflow #milestone-5 #investigation-workflow
- [ ] RET-43 Fault policy editor #milestone-5 #investigation-workflow
- [ ] RET-44 Exportable incident report #milestone-5 #investigation-workflow
- [ ] RET-45 OTLP ingestion #milestone-6 #telemetry-integration
- [ ] RET-46 Span/resource normalization #milestone-6 #telemetry-integration
- [ ] RET-47 Service topology reconstruction #milestone-6 #telemetry-integration
- [ ] RET-48 Trace timeline and detail view #milestone-6 #telemetry-integration
- [ ] RET-49 Clear separation of imported telemetry and simulator event data #milestone-6 #telemetry-integration
- [ ] RET-50 Correctness and regression suite #milestone-7 #hardening-v0-1
- [ ] RET-51 Performance baselines #milestone-7 #hardening-v0-1
- [ ] RET-52 Storage recovery tests #milestone-7 #hardening-v0-1
- [ ] RET-53 Resource limits and safe execution boundaries #milestone-7 #hardening-v0-1
- [ ] RET-54 Documentation and tutorials #milestone-7 #hardening-v0-1
- [ ] RET-55 Example project and screenshots #milestone-7 #hardening-v0-1
- [ ] RET-56 Release packaging and versioning #milestone-7 #hardening-v0-1
- [ ] RET-57 Known limitations and security notes #milestone-7 #hardening-v0-1

## Backlog
- [ ] RET-58 More fault types and workload models #post-v0-1
- [ ] RET-59 Snapshot-assisted replay, with precise semantics #post-v0-1
- [ ] RET-60 More language SDKs #post-v0-1
- [ ] RET-61 Additional OTLP signals #post-v0-1
- [ ] RET-62 Containerized isolated runner #post-v0-1
- [ ] RET-63 Kubernetes integration #post-v0-1
- [ ] RET-64 Multi-user collaboration #post-v0-1
- [ ] RET-65 Remote execution workers #post-v0-1
- [ ] RET-66 Advanced state-space exploration #post-v0-1
- [ ] RET-67 AI-assisted evidence-grounded incident summaries #post-v0-1
