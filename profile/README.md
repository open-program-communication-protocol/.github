# Open Program Communication Protocol (OPCP)

OPCP lets programs find each other, send each other content and use each other's operations, without an intermediary. A program that adopts it says what it accepts and which operations it offers; any other program (an app, a script, an agent, whatever) can discover it and use them.

The goal is that programs publish their APIs over OPCP, so that each program can focus on what it does best and take the rest from the others: a code editor could show a repository's history with the Git client already on the machine, or a chat app could remove the background of a photo with the image editor you use. Content needs no adaptation; using operations means adapting to the API the other program publishes, which can be discovered at run time.

Local first, designed for any operating system, and later for other devices over the network.

Why not MCP: MCP connects an AI application to the tools of the servers it has been configured with. OPCP connects programs with each other: any program can discover what is on the machine, hand it content and use its operations, with nothing to configure and no agent in between. A program that already offers MCP tools can offer the same ones as OPCP operations: names, descriptions and input schemas carry over. Agents are welcome too: with [opcp-mcp](https://github.com/open-program-communication-protocol/opcp-mcp), an MCP client can send content to other programs and receive it as a target, such as a conversation that shows up in their "Send to" menus.

> [!WARNING]
> Draft (version 0).

- **[opcp](https://github.com/open-program-communication-protocol/opcp)**, the specification: core, bindings and profiles.
- **[opcp-rs](https://github.com/open-program-communication-protocol/opcp-rs)**, the reference implementation in Rust: library and `opcp` command line, on Linux for now.
- **[opcp-mcp](https://github.com/open-program-communication-protocol/opcp-mcp)**, an MCP server that lets an MCP client send and receive content over OPCP.

All three are under Apache-2.0.

## Demos

**[An agent draws with a person in a pane of another program](https://open-program-communication-protocol.github.io/opcp/demos/agent-draws-in-pane.html).** A Claude Code session in Telier is asked to draw a title in the style of a hand-made sketch. It sees the drawing and draws in it through Telier's operations, and redraws it when the person corrects it with the pen.

https://github.com/user-attachments/assets/ce406782-5df3-4856-9fd2-360bec3bc94c

**[An agent uses an operation of a program it has never seen](https://open-program-communication-protocol.github.io/opcp/demos/agent-calls-operation.html).** A Claude Code agent with no context is asked to add a task to "my todo list". It finds the running program, reads its manifest and calls its operation. The program is a JSON manifest and a few lines of shell.

https://github.com/user-attachments/assets/73c47f7e-e264-469d-8761-a941e5dd517e

**["Send to…" from a file manager](https://open-program-communication-protocol.github.io/opcp/demos/file-manager-send-to.html).** From Dolphin's context menu, a file goes to a Claude Code session, which has adopted OPCP, and then to Kate, which has not and is launched through its desktop entry.

https://github.com/user-attachments/assets/24ffff8b-920d-49a3-b017-7bd30c41faf9

**[An agent puts a file in a pane of another program](https://open-program-communication-protocol.github.io/opcp/demos/agent-sends-to-pane.html).** A Claude Code agent with no context is asked to open a file in a given pane of Telier, a terminal and editor workspace. It lists the pane as a target of the running instance and delivers the file there.

https://github.com/user-attachments/assets/c77eff82-9844-4a59-88da-487c7f56159c
