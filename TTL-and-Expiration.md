# TTL & Expiration

[Home](Home) · [Commands](Storage-Engine-and-Commands) · [Testing & Quality](Testing-and-Quality)

## Time representation

`EXPIRE key seconds` accepts whole seconds. For a live key with a positive TTL, the store computes:

```text
ttlMillis = multiplyExact(seconds, 1000)
expiresAt = addExact(clock.instant().toEpochMilli(), ttlMillis)
```

The expiration map stores the resulting absolute epoch-millisecond deadline. The constructor accepts a `Clock`; the default is `Clock.systemUTC()`. This is wall-clock time, not a monotonic elapsed-time source. There is no special clock-jump handling or background scheduling.

## Lazy expiration

`expireIfNeeded` deletes both map entries when `expiresAt <= now`. The key is expired at the deadline, not just after it. `GET` and `EXISTS` call this helper; `DEL`, `INCR`, and `expire` reach it through `exists`.

```mermaid
flowchart TD
    Access["Expiration-aware access"] --> Deadline{"Deadline present?"}
    Deadline -->|"No"| Continue["Continue operation"]
    Deadline -->|"Yes"| Due{"expiresAt <= now?"}
    Due -->|"No"| Continue
    Due -->|"Yes"| Remove["Remove value and deadline"]
    Remove --> Missing["Continue with missing-key behavior"]
```

Expired entries can remain physically stored until accessed or overwritten. No periodic sweep exists. Logical expiration therefore does not guarantee immediate memory reclamation.

## Mutation rules

| Operation | Behavior |
| --- | --- |
| `SET` | Removes old expiration metadata, then stores the value |
| `DEL` on a live key | Removes value and metadata; returns `1` |
| `DEL` on an expired key | Lazy cleanup runs; returns `0` |
| `INCR` on a live key | Updates only the value map, preserving its deadline |
| `INCR` on an expired key | Cleans up, then creates a fresh counter at `1` |
| `EXPIRE` with positive seconds | Replaces the deadline relative to the current clock |
| `EXPIRE` with zero or negative seconds | Immediately deletes a live key; returns `1` |
| `EXPIRE` on missing or expired keys | Returns `0`; no new deadline is assigned |

### Overflow preserves the previous deadline

Positive-TTL multiplication and deadline addition both use exact arithmetic. A new deadline is stored only after both succeed. On a live key, either overflow leaves the value and previous deadline intact. Store callers receive `ArithmeticException`; dispatcher callers receive the overflow `ErrorResult`.

## Example timeline

```text
t=0s   SET counter 10       value="10", no deadline
t=0s   EXPIRE counter 5     deadline=t=5s
t=2s   INCR counter         value="11", deadline still t=5s
t=5s   GET counter          lazy cleanup; NullResult
t=5s   INCR counter         value="1", no deadline
```

Tests advance `MutableClock` rather than sleeping. Regression coverage checks first access at expiration through `GET`, `INCR`, and `DEL`, deadline replacement, delete/recreate, and both overflow paths.

## Scope boundary

There is an `EXPIRE` command but no `TTL` query command, millisecond expiration command, conditional expiration flags, active cleanup worker, or persistence of deadlines. The roadmap's broader “TTL-style behavior” does not imply those features exist.

## Implementation references

[Store and expiration helper](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/MiniRedisStore.java) · [TTL regression tests](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/test/java/dev/miniredis/MiniRedisStoreTest.java) · [MutableClock](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/test/java/dev/miniredis/MutableClock.java)
