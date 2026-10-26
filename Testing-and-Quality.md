# Testing & Quality

[Home](Home) · [TTL & Expiration](TTL-and-Expiration) · [RESP Protocol](RESP-Protocol)

## Verification baseline

At the documented baseline, test source contains 95 `@Test` methods. Existing local Surefire XML reports dated October 25, 2026 record **95 tests, zero failures, zero errors, and zero skipped**. Those reports were inspected for this documentation work; the suite was not rerun. They are local evidence, not an independent assertion of the latest GitHub Actions result.

| Suite | Tests | Main evidence |
| --- | ---: | --- |
| `MiniRedisStoreTest` | 30 | Basic storage, numeric failures and unchanged values, expiration boundaries, TTL mutations and overflow regressions |
| `CommandDispatcherTest` | 23 | Typed command results, arity checks, unknown commands, case-insensitive command names, numeric error translation |
| `CommandResultTest` | 2 | Status and string payload access |
| `RespSerializerTest` | 14 | Exact response bytes, UTF-8 length, empty/null distinction, embedded CRLF, rejected simple-response line breaks, unsupported/null input |
| `RespRequestParserTest` | 26 | Request shapes, empty/multiline/multibyte payloads, consecutive commands, clean EOF, malformed framing/numeric headers, resource limits, invalid UTF-8 |
| **Total** | **95** | Unit behavior across the existing command pipeline |

## Deterministic time

TTL tests inject fixed clocks or the test-only `MutableClock`. Advancing that clock tests the expiration boundary without real-time sleeps. Separate regressions establish first access through `GET`, `INCR`, or `DEL`, and preservation of an old deadline after either multiplication or addition overflow.

The store tests establish missing/expired-key semantics. Dispatcher tests cover command-level validation and error mapping. Equivalent delegation behavior does not need to be repeated at every layer merely to increase the count.

## Build and CI

The Maven project targets Java 21 and declares JUnit Jupiter 5.11.4 as a test dependency. With JDK 21 selected:

```powershell
.\mvnw.cmd test
.\mvnw.cmd -B package --file pom.xml
```

GitHub Actions is configured on pushes to `main` and pull requests targeting `main`. Its Ubuntu job installs Temurin 21, caches Maven dependencies, and runs `bash ./mvnw -B package --file pom.xml`.

## What the evidence does not establish

Parser tests use in-memory streams; there is no automated parser → dispatcher → serializer integration test or live client/network test. Concurrent-access, recovery, durability and performance tests are also absent. Parsing tests cover oversized-limit rejection; they do not establish acceptance at every exact limit, all short-read stream behaviors, or connection-level resource safety. No coverage percentage or benchmark result is recorded here. The current configuration does not define a dedicated formatter, static-analysis gate, or security scanner.

Passing unit tests support the stated contracts; they do not demonstrate full Redis compatibility or production readiness.

## Updating quality claims

After a behavior change, record the relevant suite and actual run outcome, then update this table if counts change. Keep local verification distinct from CI status. For a server milestone, add evidence for the complete request/response path before claiming client interoperability; for persistence, add restart/recovery evidence before claiming durability.

## Implementation references

[Test sources](https://github.com/gavinsharma06/mini-redis-java/tree/b41b099a4bfd17d531be4bd31c35282e70c36097/src/test/java/dev/miniredis) · [Maven configuration](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/pom.xml) · [CI workflow](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/.github/workflows/maven.yml)
