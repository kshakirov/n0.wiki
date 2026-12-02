# Architecture

[Русский](https://github.com/kshakirov/n0/wiki/Architecture-RU) · [Home](https://github.com/kshakirov/n0/wiki/Home)

## Execution model

```text
TCP → node:net → Buffer + state arrays + output arena
                       ↓ synchronous N-API
                 n0-core::parse_http_req
                  ├─ header automaton
                  └─ body automaton → written payload portion
                       ↓
                 JS portion handler → socket

Router prototype: runner → compiler → mutable candidate decoder
(no connection to the HTTP URI parser yet)
```

During Header, JS accumulates input and the Rust header parser starts from its initial state on every call. After headers, Body state survives calls through an Int32Array. A new network portion starts at input offset zero; the first body portion starts after the header delimiter. Finished closes the demo connection. The demo echoes payload bytes; it is not a production HTTP response implementation.

The event-loop thread runs Rust synchronously. No worker pool, per-byte JS callback, or io_uring implementation is present. Component contracts are in [Components](https://github.com/kshakirov/n0/wiki/Components); ownership is in [Memory Model](https://github.com/kshakirov/n0/wiki/Memory-Model).
