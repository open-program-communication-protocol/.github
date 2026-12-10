# Open Program Communication Protocol (OPCP)

Programs that find each other and hand each other content: a file, a selection, an image, a link. Any program, not only the ones that were written to know each other.

No central broker: each program publishes what it accepts and the others talk to it directly. Local first (network and devices in the future), designed for any operating system.

> [!WARNING]
> Work in progress. The core, the HTTP over Unix socket binding and the desktop profile are drafts; anything may change.

- **[opcp](https://github.com/open-program-communication-protocol/opcp)**, the specification: core, bindings and profiles.
- **[opcp-rs](https://github.com/open-program-communication-protocol/opcp-rs)**, the reference implementation in Rust: library and `opcp` command line, on Linux for now.

Both are under Apache-2.0.
