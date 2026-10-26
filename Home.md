# MiniRedis Engineering Wiki

The engineering reference for MiniRedis: how its command core stores data, handles time, parses requests, and produces RESP response bytes. For the project introduction and setup, start with the [README](https://github.com/gavinsharma06/mini-redis-java#readme).

**Documented baseline:** `main` at [`b41b099`](https://github.com/gavinsharma06/mini-redis-java/commit/b41b099a4bfd17d531be4bd31c35282e70c36097), reviewed October 25, 2026.

MiniRedis now parses RESP request bytes from an `InputStream` into `ParsedCommand`, alongside its existing command dispatcher, in-memory store, typed results, and RESP2 response serializer. Java callers can compose these components; a TCP server and running Redis-compatible endpoint are still planned.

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

Completed behavior is grounded in source, tests, and Git history. The roadmap PDF supplies the long-term vision; its older status descriptions and target resume claims do not establish completion. The README at the documented commit and the older local handoff describe request parsing as planned; the merged implementation in PR #9 takes precedence for current behavior.

Gavin Sharma writes MiniRedis's production Java by hand. ChatGPT assists with teaching; Codex assists as a documentation scribe and reviewer. Features become completed claims only when Gavin's implementation and supporting evidence exist.

No persistence, multiple-client handling, concurrency guarantees, background expiration, or data types beyond strings are implemented at this baseline. See the [milestone ledger](Roadmap-and-Milestones) for future scope.

## Keeping this Wiki current

Each topic owns its detailed contract. Update that page and the milestone ledger when behavior changes; keep this page as an index. Source links pin the documented implementation so later code changes do not silently change the evidence. Request framing belongs on RESP Protocol; transport belongs on Architecture; recovery guarantees belong on Engineering Decisions and the storage/TTL pages. Keep the baseline and test evidence synchronized when refreshing these pages.
