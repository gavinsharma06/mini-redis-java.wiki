# Roadmap & Milestones

[Home](Home) · [Engineering Decisions](Engineering-Decisions) · [Testing & Quality](Testing-and-Quality)

## Two views of the plan

The authoritative long-term vision is *MiniRedis Roadmap — portfolio and deep learning plan* (`miniredis_roadmap.pdf`, 12 pages, supplied by the developer). Its checkpoint sequence appears on pages 4–5. The PDF is not tracked in this repository; no public download is available here.

Its historical baseline lists five commands and 14 tests and proposes designing the dispatcher next. Those statements have been superseded by the code. The current baseline has six commands, TTL, typed results, response serialization, and 69 tests. The PDF's target resume claim is aspirational, not a description of today's implementation.

## Original roadmap ledger

| Original checkpoint | Vision | Current evidence/status |
| --- | --- | --- |
| 0. Foundation | String store and tested commands | **Completed:** `SET`, `GET`, `EXISTS`, `DEL`, `INCR`; numeric failure handling |
| 1. Command Core | Dispatcher, results, consistent errors | **Completed checkpoint behavior:** dispatcher and five result types; input is name plus argument list, not a separate command object |
| 2. TTL | Metadata, expiration behavior and boundary tests | **Completed:** lazy expiration and `EXPIRE`; a `TTL` query command is absent |
| 3. Data Structures | Lists, sets, hashes; possibly sorted sets later | **Planned:** strings remain the only stored value type |
| 4. RESP + TCP | Parser, serializer, server and client demonstration | **Partial:** response serialization complete; parser, TCP and client demonstration planned |
| 5. Multiple Clients | Concurrent clients and defensible safety model | **Planned:** no server or concurrency policy |
| 6. Persistence | Append-only log/replay first; optional snapshots later | **Planned:** no persistence or recovery implementation |
| 7. Portfolio Polish | Docker, CI, benchmarks, metrics and demo | **Partial:** Maven wrapper and CI exist; Docker, metrics, benchmark report and server demo do not |
| 8. Stretch Systems | Pub/sub, replication, clustering exploration | **Stretch:** no implementation |

This ledger avoids an overall completion percentage: the roadmap checkpoints have unequal and still-evolving scope.

## Current agreed next milestones

The README and current handoff prioritize request parsing and a first server demonstration ahead of additional data structures. That changes the near-term sequence without removing the PDF's long-term scope.

```mermaid
flowchart LR
    Core["Complete: command core and TTL"] --> Encoding["Complete: response serializer"]
    Encoding --> Parsing["Next: request parsing"]
    Parsing --> TCP["Planned: single-client TCP"]
    TCP --> Demo["Planned: selected-command redis-cli demo"]
    Demo --> Reassess["Reassess remaining roadmap scope"]
```

| Next checkpoint | Evidence required before calling it complete |
| --- | --- |
| RESP request parsing | Defined request subset; tests for valid, malformed and incomplete input; requests produce dispatcher-ready input |
| Single-client TCP server | Implemented entry point and client lifecycle; tested request → dispatch → response-byte path |
| Selected-command `redis-cli` demonstration | Reproducible interaction with MiniRedis; exact supported commands and compatibility limits recorded |
| Reassess broader roadmap | Choose the next bounded slice among data structures, multiple clients, persistence and portfolio work; record the decision |

These are completion criteria, not proposed Java implementations. There is no fixed delivery schedule. The roadmap's optional Spring Boot admin layer stays outside the current milestones.

## Completed checkpoints in Git

| Milestone | History anchor |
| --- | --- |
| Numeric parsing and increment overflow | [`d752d15`, PR #2 merge](https://github.com/gavinsharma06/mini-redis-java/commit/d752d15) |
| Dispatcher and typed command results | [`0f1d745`, PR #3 merge](https://github.com/gavinsharma06/mini-redis-java/commit/0f1d745) |
| Clock-driven TTL and store behavior | [`1f7df95`, PR #4 merge](https://github.com/gavinsharma06/mini-redis-java/commit/1f7df95) |
| `EXPIRE` dispatch | [`c882a1d`, PR #5 merge](https://github.com/gavinsharma06/mini-redis-java/commit/c882a1d) |
| TTL regressions | [`faaa3e0`, PR #6 merge](https://github.com/gavinsharma06/mini-redis-java/commit/faaa3e0) |
| Shared error messages | [`053168d`, PR #7 merge](https://github.com/gavinsharma06/mini-redis-java/commit/053168d) |
| RESP response serialization | [`b5a8056`, PR #8 merge](https://github.com/gavinsharma06/mini-redis-java/commit/b5a80569b542afe02d4991db10bea39bfd49a6a1) |

The current merge history resolves the local snapshot's conflicting older notes that the serializer PR was still pending.

## Updating milestone status

Promote a planned feature only after its code and appropriate tests exist. Link the implementation or merge, update the owning technical page, and state compatibility or durability limits. Record changed sequencing here rather than rewriting the original roadmap as though it always matched current priorities.
