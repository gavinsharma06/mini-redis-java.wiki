# Architecture

[Home](Home) · [Commands](Storage-Engine-and-Commands) · [Engineering Decisions](Engineering-Decisions)

## Current execution path

The code separates command execution from response encoding. A Java caller supplies the command name and an already-separated `List<String>` of arguments; no component currently reads requests from a byte stream.

```mermaid
flowchart LR
    Caller["Java caller or unit test"] -->|"name and arguments"| Dispatcher["CommandDispatcher"]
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
| `CommandDispatcher` | Command selection, exact arity checks, store calls, typed results, numeric error translation | Tokenization, socket reads, request framing |
| `CommandResult` and five implementations | Status, string, integer, null, or error representation | Network transport |
| `RespSerializer` | Encoding a supported result as response bytes | Executing commands or parsing requests |
| `Clock` | Time read by the store; system UTC by default | Scheduling cleanup |

`CommandResult` is an open marker interface. The serializer selects supported implementations using `instanceof`; an unfamiliar implementation fails explicitly. Result objects carry values, but have no shared execution method.

## State and error flow

One store instance owns two private maps. The dispatcher holds a supplied store reference. Instances do not share a global database, and there is no disk-backed state.

Store-level numeric failures throw Java exceptions. The dispatcher catches `NumberFormatException` and `ArithmeticException` for `INCR` and `EXPIRE`, returning `ErrorResult`. Arity errors and unknown commands also produce normal error results. Serializer integration errors remain Java exceptions; a future server boundary must decide how to handle them.

The current `HashMap` operations and multi-step mutations have no synchronization. No thread safety or command atomicity across concurrent callers is established.

## Future integration seams — planned

A request parser would supply the dispatcher's name/argument input. A TCP layer would own client lifecycle and byte I/O. Persistence would require explicit write/replay semantics around state changes. These are integration boundaries to document when implemented, not existing modules or settled designs.

## Implementation references

[Store](https://github.com/gavinsharma06/mini-redis-java/blob/b5a80569b542afe02d4991db10bea39bfd49a6a1/src/main/java/dev/miniredis/MiniRedisStore.java) · [Dispatcher](https://github.com/gavinsharma06/mini-redis-java/blob/b5a80569b542afe02d4991db10bea39bfd49a6a1/src/main/java/dev/miniredis/CommandDispatcher.java) · [Result interface](https://github.com/gavinsharma06/mini-redis-java/blob/b5a80569b542afe02d4991db10bea39bfd49a6a1/src/main/java/dev/miniredis/CommandResult.java) · [Serializer](https://github.com/gavinsharma06/mini-redis-java/blob/b5a80569b542afe02d4991db10bea39bfd49a6a1/src/main/java/dev/miniredis/RespSerializer.java)
