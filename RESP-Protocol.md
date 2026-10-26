# RESP Protocol

[Home](Home) · [Architecture](Architecture) · [Roadmap & Milestones](Roadmap-and-Milestones)

**Completed:** RESP arrays of UTF-8 bulk-string requests and RESP2 response serialization for five result types. **Planned:** TCP transport and a selected-command client demonstration. Protocol components alone do not establish real-client interoperability.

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

## Request parsing

`RespRequestParser.parse(InputStream)` consumes one request and returns `ParsedCommand(String commandName, List<String> arguments)`. The first array element is the command name; the rest are arguments. The parser preserves text and leaves command recognition and arity to the dispatcher.

### Accepted request subset

```text
*2\r\n$3\r\nGET\r\n$4\r\nname\r\n
```

This parses to command name `GET` and arguments `["name"]`. As in the response examples, `\r\n` denotes CRLF bytes. The array count includes the command name. Bulk-string lengths count payload bytes, so `Montréal` requires length `9` in UTF-8.

| Input property | Current behavior |
| --- | --- |
| Top-level request | Non-empty array beginning with `*` |
| Array elements | Only `$` bulk strings; no nested arrays or other RESP element types |
| Header numbers | Non-empty ASCII decimal digits, parsed within Java `int` range; signs, whitespace and Unicode digits rejected |
| Empty payload | `$0\r\n\r\n` is preserved as an empty string |
| Payload containing CRLF | Preserved; payload length determines its boundary |
| Payload encoding | Strict UTF-8 decoding; malformed/truncated sequences raise an `IOException` subtype |
| Header and payload terminators | CRLF required; bare LF or invalid terminators rejected |
| Null arrays/bulk strings | Unsupported; negative header numbers rejected |
| Inline commands | Unsupported |

A one-element array yields a command with no arguments. `PING` is used in parser tests to demonstrate that shape; it is not an implemented dispatcher command. The parser does not reject an empty command-name payload itself; command handling remains the dispatcher's responsibility. `ParsedCommand` is a record, but the parser does not defensively copy its argument list, so it is not a deep-immutability guarantee.

### EOF and stream boundaries

| Situation | Result |
| --- | --- |
| EOF before the next request starts | Java null: clean end of input, not `NullResult` |
| EOF in a header | `IOException` |
| Fewer payload bytes than declared | `IOException("Incomplete bulk string")` |
| Missing or invalid payload CRLF | `IOException` |
| Multiple consecutive requests | Each call consumes one request; subsequent calls read the next |

The parser reads synchronously from an `InputStream`. It can wait for required bytes; it is not a resumable parser returning an “incomplete” state. Truncated input at EOF is an exception. There is no socket timeout, recovery/resynchronization policy, or client processing loop. Consecutive-request unit tests do not establish network pipelining support.

### Resource limits

| Limit | Value | Scope |
| --- | ---: | --- |
| Array elements | 1,024 | Includes command name: at most 1,023 arguments |
| Bulk-string payload | 1,048,576 bytes | Per element |
| Header line | 64 bytes | Excludes CRLF; the initial `*` is read separately, while an element header includes `$` |

Oversized declarations are rejected before payload reads/allocation for that element. There is no separate total-request byte budget, connection timeout, or store memory cap. These limits bound individual parsing dimensions; they are not a complete resource-exhaustion guarantee.

Framing/length failures throw `IOException`; malformed UTF-8 decoding also surfaces through that checked exception boundary. The parser never converts these failures into `ErrorResult` or sends a response. A future server must define the connection/error policy. Request arrays are supported, but response-array serialization remains absent.

## TCP integration — planned

There are no sockets, client read/write loop, connection lifecycle rules, or server entry point. A later single-client server and selected-command `redis-cli` demonstration are the current next integration milestones. Network exception handling, pipelining, and client compatibility must be documented from the eventual implementation.

## Implementation references

[Parser](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/RespRequestParser.java) · [ParsedCommand](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/ParsedCommand.java) · [Parser tests](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/test/java/dev/miniredis/RespRequestParserTest.java) · [Serializer](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/RespSerializer.java) · [Byte-level tests](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/test/java/dev/miniredis/RespSerializerTest.java)
