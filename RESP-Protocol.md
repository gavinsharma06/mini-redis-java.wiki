# RESP Protocol

[Home](Home) · [Architecture](Architecture) · [Roadmap & Milestones](Roadmap-and-Milestones)

**Completed:** RESP2 response serialization for five result types. **Planned:** request parsing and transport. No real-client compatibility claim is established by the serializer alone.

## Response encoding

`RespSerializer.serialize(CommandResult)` returns a UTF-8 `byte[]`. In the examples below, `\r\n` denotes the actual carriage-return and line-feed bytes, not four literal characters.

| Result type | Wire representation | Example |
| --- | --- | --- |
| `StatusResult` | `+<value>\r\n` | `+OK\r\n` |
| `IntegerResult` | `:<decimal long>\r\n` | `:42\r\n` |
| `ErrorResult` | `-ERR <message>\r\n` | `-ERR Value is not a valid number\r\n` |
| `NullResult` | Null bulk string | `$-1\r\n` |
| `StringResult` | `$<UTF-8 byte count>\r\n<content>\r\n` | `$5\r\nhello\r\n` |

### Bulk strings: bytes, empty values, and line breaks

The length prefix counts UTF-8 payload bytes, excluding the header and trailing CRLF. It does not use Java `String.length()`.

```text
StringResult("é")       -> $2\r\né\r\n
StringResult("")        -> $0\r\n\r\n
NullResult              -> $-1\r\n
StringResult("a\r\nb")  -> $4\r\na\r\nb\r\n
```

Empty and missing values have different encodings. Embedded CRLF remains part of a bulk-string payload. Storage and serialization use Java strings; this is not a guarantee of arbitrary binary-byte fidelity.

## Serializer failures

| Input | Behavior |
| --- | --- |
| Status or error text containing CR or LF | `IllegalArgumentException` |
| Java null result reference | `NullPointerException` |
| Unsupported implementation of `CommandResult` | `IllegalArgumentException` |

These failures are developer-facing exceptions, not serialized client error responses. Null payload fields inside string/status/error objects have no explicit supported contract. A normal unknown command is different: the dispatcher returns an `ErrorResult`, which is serialized normally.

## Request parsing — planned

There is no parser for request arrays, bulk-string arguments, partial input, or malformed frames. The dispatcher accepts a name and a `List<String>` that a Java caller has already assembled. No request-byte example should be interpreted as something MiniRedis currently accepts.

When parsing is implemented, this section should document the accepted request subset, byte-length rules, incomplete-versus-invalid input behavior, and regression evidence. Request arrays and response arrays are separate capabilities; response arrays are also absent today.

## TCP integration — planned

There are no sockets, client read/write loop, connection lifecycle rules, or server entry point. A later single-client server and selected-command `redis-cli` demonstration are the current next integration milestones. Network exception handling, pipelining, and client compatibility must be documented from the eventual implementation.

## Implementation references

[Serializer](https://github.com/gavinsharma06/mini-redis-java/blob/b5a80569b542afe02d4991db10bea39bfd49a6a1/src/main/java/dev/miniredis/RespSerializer.java) · [Byte-level tests](https://github.com/gavinsharma06/mini-redis-java/blob/b5a80569b542afe02d4991db10bea39bfd49a6a1/src/test/java/dev/miniredis/RespSerializerTest.java)
