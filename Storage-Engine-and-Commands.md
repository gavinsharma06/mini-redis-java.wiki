# Storage Engine & Commands

[Home](Home) · [Architecture](Architecture) · [TTL & Expiration](TTL-and-Expiration)

## Storage model

`MiniRedisStore` holds `Map<String, String>` values and a separate `Map<String, Long>` of expiration deadlines, both backed by `HashMap`. Keys retain normal Java string equality: command names are case-insensitive, but keys are case-sensitive. Integer counters are stored as decimal strings, not as a separate data type.

Operations address one key. Hash-map access has expected constant cost; string hashing, numeric parsing, and encoding add work dependent on input length. There are no benchmark-backed performance claims, memory limits, eviction policy, or concurrency guarantees.

## Dispatcher contract

Arguments below exclude the command name. Arity is exact; optional flags and multi-key forms are unsupported.

| Command | Arguments | Successful result | Missing or expired key | TTL effect |
| --- | --- | --- | --- | --- |
| `SET` | `key value` | `StatusResult("OK")` | Creates the value | Clears any previous deadline |
| `GET` | `key` | `StringResult(value)` | `NullResult` | Checks expiration |
| `EXISTS` | `key` | `IntegerResult(1)` | `IntegerResult(0)` | Checks expiration |
| `DEL` | `key` | `IntegerResult(1)` | `IntegerResult(0)` | Removes value and deadline |
| `INCR` | `key` | `IntegerResult(newValue)` | Creates string `"1"`, returns `1` | Preserves a live key's deadline; recreated counters have none |
| `EXPIRE` | `key seconds` | `IntegerResult(1)` | `IntegerResult(0)` | Replaces deadline; non-positive seconds delete a live key |

An expired key is checked and removed lazily before expiration-aware operations proceed. `SET` overwrites directly and removes the previous deadline. See [TTL & Expiration](TTL-and-Expiration) for boundary and overflow behavior.

### Numeric behavior

`INCR` parses a live value with `Long.parseLong`, then calls `Math.incrementExact`. Invalid or out-of-range numeric strings fail parsing; incrementing `Long.MAX_VALUE` fails arithmetic. The live value is written only after both steps succeed, so these failures leave it unchanged. Successful increments normalize the stored text through `String.valueOf`.

`EXPIRE` parses seconds as a Java `long` before calling the store. Even for a missing key, malformed numeric input produces a dispatcher error. The store checks key existence before calculating a positive deadline.

### Error results

| Condition | Constant in `ErrorResult` | Exact message |
| --- | --- | --- |
| Wrong argument count | `INVALID_ARITY` | `Valid arguments not found` |
| Unknown command | `INVALID_COMMAND` | `command not available / incorrect command` |
| Numeric parsing failure | `INVALID_NUMBER` | `Value is not a valid number` |
| Checked arithmetic overflow | `ILLEGAL_OVERFLOW` | `Overflow Occurred, Game Over` |

These are MiniRedis's current messages. They do not establish exact Redis error-message compatibility. The serializer adds the RESP `-ERR ` prefix.

## Java usage

This uses existing APIs from Java code; it is not a CLI or a server startup example.

```java
MiniRedisStore store = new MiniRedisStore();
CommandDispatcher dispatcher = new CommandDispatcher(store);
dispatcher.dispatch("SET", java.util.List.of("counter", "41"));
CommandResult result = dispatcher.dispatch("INCR", java.util.List.of("counter"));
byte[] response = new RespSerializer().serialize(result); // :42\r\n
```

The public Java API does not define a general null-input validation contract. Examples assume non-null command names, argument lists, keys, and values. RESP requests cannot yet reach this API because request parsing is unimplemented.

## Implementation references

[Store](https://github.com/gavinsharma06/mini-redis-java/blob/b5a80569b542afe02d4991db10bea39bfd49a6a1/src/main/java/dev/miniredis/MiniRedisStore.java) · [Dispatcher](https://github.com/gavinsharma06/mini-redis-java/blob/b5a80569b542afe02d4991db10bea39bfd49a6a1/src/main/java/dev/miniredis/CommandDispatcher.java) · [Error constants](https://github.com/gavinsharma06/mini-redis-java/blob/b5a80569b542afe02d4991db10bea39bfd49a6a1/src/main/java/dev/miniredis/ErrorResult.java)
