# Compiling Postgres to WASM with PGlite

## Speaker
- **Name:** Sam Willis
- **Affiliation:** N/A

## Abstract
The presentation explores efforts to develop a compact WASM version of Postgres. It describes project goals and methodology, including obstacles encountered and insights gained, with discussion of future optimization possibilities and potential contributions to upstream projects. The team created a sub-3MB WASM build supporting reactivity, synchronization, and dynamic extension loading for browser and server-side JavaScript runtimes (Node, Bun, Deno). Development involved adapting single-user mode for wire protocol support, restructuring the event loop, and enabling capabilities such as pg_notify, RLS, and event triggers. The presentation examines persistence and extension implementation in detail, covering support for widely-used extensions like pgvector and PostGIS. Future possibilities discussed include storage abstraction and modularization for optimizing embeddable builds.

## Tags
- internals
- extensions
- developer-experience

## Links
- [Schedule](https://www.pgevents.ca/events/pgconfdev2025/schedule/session/301/)
