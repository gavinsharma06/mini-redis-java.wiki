# Engineering Decisions

[Home](Home) · [Architecture](Architecture) · [Roadmap & Milestones](Roadmap-and-Milestones)

This is a record of observable choices, not a reconstructed design debate. The repository has no `docs/DECISIONS.md` at this baseline. Implementation effects below follow from the code; historical intent is recorded only where documentation or history supports it.

## Implemented choices

| Choice | Evidence | Consequence and limit |
| --- | --- | --- |
| Developer-written Java core | Repository ownership instructions and README | Gavin Sharma writes production Java; ChatGPT teaches and Codex scribes/reviews |
| Two private `HashMap` instances | `MiniRedisStore` | Values and deadlines are separate; mutation paths must maintain both; no synchronization |
| Injected `Clock`, UTC default | Store constructors; history `a91d205`; clock-based tests | Tests can control time; production still uses wall-clock deadlines |
| Lazy expiration | `expireIfNeeded`, `get`, `exists` | Access cleans up expired entries; idle expired entries may remain allocated |
| Typed results outside the store | `CommandResult`, dispatcher; history `3aeee1f` | Execution results can be encoded independently; the open interface requires unsupported-type handling |
| Central error constants | `ErrorResult`; history `d40975e` | Dispatcher wording is shared; tests retain literal expected messages |
| Checked numeric arithmetic | `incrementExact`, `multiplyExact`, `addExact` | Overflow fails before the live value or new deadline is written |
| UTF-8 bulk-string byte lengths | Serializer; history `634f88b` | Unicode framing uses bytes rather than character counts; storage remains string-based |
| Reject CR/LF in simple responses | Serializer; history `e3b012a` | Status/error text cannot inject line boundaries; bulk strings still preserve line breaks |
| Parse one stream request into a record | `RespRequestParser`, `ParsedCommand`; PR #9 | Framing is separate from command semantics; clean EOF returns Java null and malformed input raises `IOException` |
| Bounded request dimensions | Parser constants; history `c309082` | Array count, per-element payload and header length are capped; no aggregate request budget or timeout |
| ASCII decimal headers | `isAsciiDecimal`; history `5b2d8d4` | Signed, Unicode-digit and malformed numeric headers are rejected before parsing lengths |
| Strict UTF-8 payload decoding | Decoder with `CodingErrorAction.REPORT`; history `67530e7` | Invalid payload bytes fail instead of being replaced silently; arbitrary binary requests are unsupported |

These choices are compatible with a small, testable educational core. The exact reasons for choosing two maps over a combined entry type, an open interface over a sealed hierarchy, or a dispatcher chain over command handlers are **not recorded**. Their observable consequences should not be presented as the developer's original rationale.

## Long-term direction, not implemented decisions

The authoritative roadmap PDF recommends a hand-built Java core, a simple initial TCP server, append-only persistence before optional snapshots, and an optional Spring Boot admin/monitoring layer. These are roadmap recommendations. No networking model, persistence format, durability policy, or Spring Boot module is implemented or finalized in the repository.

The roadmap names thread-per-client and pools as possibilities; it does not prove either has been selected. Pub/sub, replication, and clustering remain stretch topics.

## Decisions to record when the code reaches them

| Topic | Decision needing explicit evidence |
| --- | --- |
| Parser/server boundary | Connection handling after parser failure, timeouts, aggregate request budgets and any change to the accepted request subset |
| TCP | Client lifecycle, I/O strategy, exception handling and shutdown |
| Multiple clients | Execution/synchronization model and command-level safety guarantees |
| Persistence | Record format, ordering, flush policy, replay, corruption and expiration recovery |
| Optional admin layer | What it observes and how it stays outside the command execution path |

For each new decision, record the problem, chosen behavior, alternatives actually considered, tradeoff, source/test links, and implementation status. The developer can add original rationale later; no clarification is required to document today's behavior accurately.

## Evidence

[Ownership and philosophy](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/README.md) · [Implementation](https://github.com/gavinsharma06/mini-redis-java/tree/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis) · [History through baseline](https://github.com/gavinsharma06/mini-redis-java/commits/b41b099a4bfd17d531be4bd31c35282e70c36097)

Roadmap reference: *MiniRedis Roadmap — portfolio and deep learning plan*, `miniredis_roadmap.pdf`, especially pages 3 and 9. The supplied PDF is not tracked or publicly linked in this repository.
