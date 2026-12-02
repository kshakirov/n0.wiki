# Memory Model

[Русский](https://github.com/kshakirov/n0/wiki/Memory-Model-RU) · [Home](https://github.com/kshakirov/n0/wiki/Home)

Node owns the input Buffer and output Buffer. The addon borrows &[u8] and &mut [u8] for a synchronous call; it does not retain those references. Copying into the arena is intentional: chunk framing is removed. This is not an end-to-end zero-copy body pipeline.

JS stores header results, request phase and body state on the connection. bodyState is [status, networking_input, current_value, arena_ptr, delimiter_context]. The addon reconstructs Rust state, then writes it back. arena_ptr resets for each body call; current_value persists. The handler receives arena.subarray(0, written), a view retaining the arena's backing memory if kept.

Headers are accumulated with Buffer.concat until recognized. The demo allocates an arena per data event; no buffer pool is implemented. Router compilation allocates nested vectors; matching owns mutable copies, and drain moves suffix bytes. Length fields are bounded by their byte widths; overflow policy remains unfinished. Do not infer allocation totals from throughput or RSS.

[Implementation contracts](https://github.com/kshakirov/n0/wiki/Components) · [Model](https://github.com/kshakirov/n0/blob/dev-optimized/nuxmv/body_parse_automaton_ver_5.smv)
