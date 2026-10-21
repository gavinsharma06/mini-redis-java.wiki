# MiniRedis Engineering Wiki

The engineering reference for MiniRedis: how its command core stores data, handles time, and produces RESP response bytes. For the project introduction and setup, start with the [README](https://github.com/gavinsharma06/mini-redis-java#readme).

**Documented baseline:** `main` at [`b5a8056`](https://github.com/gavinsharma06/mini-redis-java/commit/b5a80569b542afe02d4991db10bea39bfd49a6a1), reviewed October 20, 2026.

MiniRedis currently runs through Java method calls. Its completed pipeline is command dispatch, in-memory execution, typed results, and RESP2 response serialization. Request parsing and a TCP server are still planned; there is no running Redis-compatible endpoint.

## Explore the engineering

| Page | Questions it answers |
| --- | --- |
| [Architecture](Architecture) | Where does state live? How do the components interact? |
| [Storage Engine & Commands](Storage-Engine-and-Commands) | What does each command accept, return, and change? |
| [TTL & Expiration](TTL-and-Expiration) | When is a key expired, and how do updates affect its deadline? |
| [RESP Protocol](RESP-Protocol) | Which response bytes are produced? Where does protocol support stop? |
| [Testing & Quality](Testing-and-Quality) | What is tested, how is time controlled, and what does CI run? |
| [Engineering Decisions](Engineering-Decisions) | Which choices are observable, and which rationales remain undocumented? |
| [Roadmap & Milestones](Roadmap-and-Milestones) | What is complete, what comes next, and how does that relate to the original roadmap? |

Read Architecture → Storage → TTL → RESP for the execution path. Use Testing and Engineering Decisions when reviewing changes.

## Scope and evidence

Completed behavior is grounded in source, tests, and Git history. The roadmap PDF supplies the long-term vision; its older status descriptions and target resume claims do not establish completion. The local handoff snapshot is supporting context and contains stale merge notes.

The project is educational and developer-authored. AI assists with documentation and review. Features become completed claims only when the developer's implementation and supporting evidence exist.

No persistence, multiple-client handling, concurrency guarantees, background expiration, or data types beyond strings are implemented at this baseline. See the [milestone ledger](Roadmap-and-Milestones) for future scope.

## Keeping this Wiki current

Each topic owns its detailed contract. Update that page and the milestone ledger when behavior changes; keep this page as an index. Source links pin the documented implementation so later code changes do not silently change the evidence. Publishing and the feature-to-page update map live in `docs/WIKI_PUBLISHING.md` in the project repository.
