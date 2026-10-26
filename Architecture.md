# Architecture

[Home](Home) · [Commands](Storage-Engine-and-Commands) · [Engineering Decisions](Engineering-Decisions)

## Current execution path

The code separates request framing, command execution, and response encoding. `RespRequestParser.parse(InputStream)` reads one RESP array of bulk strings and returns a `ParsedCommand` record. A Java caller passes its `commandName()` and `arguments()` to the dispatcher, then may serialize the resulting `CommandResult`.

```mermaid
flowchart TD
    Input["InputStream request bytes"] --> Parser["RespRequestParser"]
    Parser --> Parsed["ParsedCommand: name and arguments"]
    Parsed --> Caller["Java caller or unit test"]
    Caller -->|"name and arguments"| Dispatcher["CommandDispatcher"]
    Dispatcher -->|"store operation"| Store["MiniRedisStore"]
    Clock["Injected Clock"] --> Store
    Store --> Values["HashMap: string values"]
    Store --> Expiry["HashMap: expiration deadlines"]
    Dispatcher --> Result["CommandResult"]
    Result --> Serializer["RespSerializer"]
    Serializer --> Bytes["UTF-8 response bytes"]
```

The diagram shows composition by the caller. There is no application entry point wiring these objects into a server, and returning response bytes does not send them anywhere.

## Responsibilities and boundaries

| Component | Owns | Does not do |
| --- | --- | --- |
| `MiniRedisStore` | String values, expiration metadata, numeric mutation, lazy expiration | Command parsing or RESP encoding |
| `RespRequestParser` | RESP array/bulk-string framing, strict UTF-8 payload decoding, bounded lengths | Command support/arity validation or socket lifecycle |
| `ParsedCommand` | Command name and argument list | Dispatching or validating command semantics |
| `CommandDispatcher` | Command selection, exact arity checks, store calls, typed results, numeric error translation | Tokenization, socket reads, request framing |
| `CommandResult` and five implementations | Status, string, integer, null, or error representation | Network transport |
| `RespSerializer` | Encoding a supported result as response bytes | Executing commands or parsing requests |
| `Clock` | Time read by the store; system UTC by default | Scheduling cleanup |

`CommandResult` is an open marker interface. The serializer selects supported implementations using `instanceof`; an unfamiliar implementation fails explicitly. Result objects carry values, but have no shared execution method.

## State and error flow

One store instance owns two private maps. The dispatcher holds a supplied store reference. Instances do not share a global database, and there is no disk-backed state.

Parser framing, truncation and decoding failures surface as `IOException`; clean EOF before the next request returns Java null. These are separate from command errors and do not automatically produce RESP error responses.

Store-level numeric failures throw Java exceptions. The dispatcher catches `NumberFormatException` and `ArithmeticException` for `INCR` and `EXPIRE`, returning `ErrorResult`. Arity errors and unknown commands also produce normal error results. Serializer integration errors remain Java exceptions; a future server boundary must decide how to handle them.

The current `HashMap` operations and multi-step mutations have no synchronization. No thread safety or command atomicity across concurrent callers is established.

## Future integration seams — planned

The parser now supplies dispatcher-ready input, but no server loop connects parsing, dispatch and serialization automatically. A TCP layer would own client lifecycle, stream I/O and boundary exception policy. Persistence would require explicit write/replay semantics around state changes. Those layers remain planned.

## Implementation references

[Parser](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/RespRequestParser.java) · [ParsedCommand](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/ParsedCommand.java) · [Store](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/MiniRedisStore.java) · [Dispatcher](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/CommandDispatcher.java) · [Result interface](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/CommandResult.java) · [Serializer](https://github.com/gavinsharma06/mini-redis-java/blob/b41b099a4bfd17d531be4bd31c35282e70c36097/src/main/java/dev/miniredis/RespSerializer.java)
