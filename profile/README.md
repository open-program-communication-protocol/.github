# Open Program Communication Protocol (OPCP)

Programs that find each other and hand each other content: a file, a selection, an image, a link. Any program, not only the ones that were written to know each other.

No central broker: each program publishes what it accepts and the others talk to it directly. Local first, designed for any operating system.

> [!WARNING]
> Work in progress. The core and the first transport binding are drafted; the desktop profile is next.

- **[opcp](https://github.com/open-program-communication-protocol/opcp)**, the specification: core, bindings and profiles.
- **[opcp-rs](https://github.com/open-program-communication-protocol/opcp-rs)**, the reference implementation in Rust: library and `opcp` command line.

The specification is under Apache-2.0; opcp-rs, under MIT or Apache-2.0.
