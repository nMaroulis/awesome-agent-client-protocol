# Awesome Agent Client Protocol (ACP)

A curated list of awesome frameworks, tools, agents, and resources for the [Agent Client Protocol (ACP)](https://agentclientprotocol.com/), the open standard for IDE-Agent interoperability.

The Agent Client Protocol (ACP) does for AI agents what the Language Server Protocol (LSP) did for code intelligence: it completely decouples the code editor from the AI agent. Build your agent once, and let users run it in Zed, IntelliJ, PyCharm, WebStorm, and any future ACP-compatible editor.

## Contents

* [Official Resources](#official-resources)
* [Editors & IDEs](#editors--ides)
* [Agents](#agents)
* [Cloud & Hybrid Agents](#cloud--hybrid-agents)
* [Local & Open-Source Agents](#local--open-source-agents)


* [Frameworks & SDKs](#frameworks--sdks)
* [Model Context Protocol (MCP) Integration](#model-context-protocol-mcp-integration)

## Official Resources

* [ACP Official Website](https://agentclientprotocol.com/) - The core documentation, guides, and specification for the protocol.
* [ACP GitHub Repository](https://github.com/agentclientprotocol/agent-client-protocol) - The core repository maintained by the creators (JetBrains and Zed).
* [The ACP Registry](https://github.com/agentclientprotocol/registry) - The official JSON registry where developers can publish their agents for discovery inside IDEs.

## Editors & IDEs

Code editors that natively support the Agent Client Protocol as clients.

* [Zed](https://zed.dev/) - A high-performance, multiplayer code editor from the creators of Atom. Features native, visually rich ACP integration.
* [JetBrains IDEs](https://www.jetbrains.com/acp/) - Full ACP support via the official JetBrains AI tooling (IntelliJ IDEA, PyCharm, WebStorm, Rider, etc.).
* [oxi](https://github.com/maziluiosif/oxi) - Native Rust/egui coding-agent desktop app that acts as an ACP client for Claude Code, Cursor and Codex, side by side with local GGUF models (llama-server, Ollama, LM Studio) and hosted APIs.
* [Clew](https://github.com/RutaTang/Clew) - Open-source Integrated Understanding Environment (IUE) for reading, exploring, and understanding AI-generated and human-written code, with ACP agents.

## Clients & Remote Access

Clients that carry an ACP session beyond the machine it runs on.

* [acpantenna](https://github.com/fboldo/acpantenna) - CLI channel that connects a running ACP agent to a browser or phone over an end-to-end encrypted relay, with Matrix, Discord, Telegram and IRC bridges.
* [a2acode](https://github.com/kanywst/a2acode) - Serves an ACP agent over the A2A protocol so other agents can call it, with each permission request passed to the remote caller to answer.
* [Ducoro](https://ducoro.ai/) - Local-first personal AI Chief of Staff workspace (Apple silicon macOS desktop app plus macOS, Windows and Linux background service) that acts as an ACP client for Antigravity, Cursor, Devin, Grok Build, Kimi Code, OpenCode and Qoder CLI alongside Claude Code, Codex and BYOK/local models, organizing ongoing goals into calm local Spaces with recurring schedules, interactive HTML Boards, and end-to-end encrypted mobile web approvals (`app.ducoro.ai`). Free for BYO subscriptions and local models, with optional hosted memberships.
* [Gerdr](https://github.com/gerdr-dev/gerdr) - Open-source (MIT) desktop, browser and phone GUI acting as an ACP client for Gemini CLI, Antigravity CLI, opencode, pi and any ACP agent, alongside Claude Code and Codex, in splits and tabs; the phone app connects over an end-to-end encrypted relay or Tailscale.
* [loom](https://github.com/aaen-studios/loom) - Open-source (MIT), self-hosted desktop and iPhone app acting as an ACP client for Claude Code, Codex, OpenCode, Gemini CLI and other agents it installs from the ACP Registry; agents can answer with charts, tables, forms and small tools drawn natively, and the phone reaches a desktop instance end to end over Wi-Fi or Tailscale, or a server over TLS.
* [Meldom](https://meldom.com/acp-agents) - Paid, closed-source desktop app for macOS and Windows that runs ACP Registry agents beside Claude Code, Codex and OpenCode, each chat in its own isolated workspace, with an iPhone app and an Android beta for following and answering those chats away from the desk.
* [Veynode](https://github.com/Veynode/veynode) - Open-source (AGPL-3.0) ACP client for Claude Code, Codex, OpenCode and other ACP agents on your own Mac, Windows and Linux computers, with the chats of all of them in one list in any browser or on a phone, over an end-to-end encrypted gateway that you can host yourself.
* [Verre](https://github.com/EveningStudy/verre) - Open-source (MIT) ~14 MB native Rust and Tauri 2 desktop and headless web (`verre serve`) ACP client for 20+ ACP agents alongside Claude Code and Codex, with zero prompt/MCP injection, per-thread raw JSON wire logs, side-by-side linked child sessions, and private mobile remote approvals over LAN or Tailscale.

## Agents

Autonomous coding assistants that implement the ACP server specification.

### Cloud & Hybrid Agents

* [Claude Agent](https://github.com/agentclientprotocol/registry) - Anthropic's reference implementation bringing Claude's orchestration into the IDE.
* [Gemini CLI](https://github.com/agentclientprotocol/registry) - Google's reference implementation showing the full potential of ACP agent integration.
* [Augment Code](https://www.augmentcode.com/) - High-performance AI agent built for enterprise codebases.
* [Mistral Vibe](https://mistral.ai/) - An AI coding agent powered by state-of-the-art Mistral coding models.
* [Kit](https://github.com/speakeasy-api/kit) - Rust coding agent that serves ACP over stdio with `kit acp` and can delegate subtasks to other ACP agents.

### Local & Open-Source Agents

Agents designed to run locally, prioritizing privacy and local LLM inference (Ollama, LM Studio).

* [Cline](https://github.com/cline/cline) - The gold standard open-source autonomous coding agent. Supports massive multi-tool orchestration, local models, and seamless ACP integration.
* [Goose](https://block.github.io/goose/) - A local, extensible, open-source AI agent built by Block. Designed to run offline and seamlessly plug into IDEs via ACP.
* [DeepAgents](https://github.com/langchain-ai/deepagentsjs) - A batteries-included AI coding agent framework powered by LangChain, natively supporting ACP and multi-agent routing.
* [ProtoAgent](https://github.com/yourusername/protoagent) *(Work in Progress)* - A Python-based, open-source orchestration layer specifically built to route ACP requests to local LLMs (Ollama) with integrated MCP tool support.
* [happysnaker/qq-ai-bot](https://github.com/happysnaker/qq-ai-bot) - A production-grade QQ ↔ AI bridge for OneBot 11 / NapCat / LLOneBot that connects ACP-compatible local agents to QQ with persistent sessions and progress streaming.
* [QwenAudio/qwen-audio-agent](https://github.com/QwenAudio/qwen-audio-agent) - A realtime full-duplex voice client for ACP agents: talk to Claude Code, Codex, OpenCode and more like a phone call, with barge-in, spoken task results, and voice permission gates.
* [Octomind](https://github.com/muvon/octomind) - An open-source (Apache-2.0) AI coding agent runtime in Rust: one binary, any model provider (including local Ollama), MCP-native. Runs as an ACP agent over stdio via `octomind acp`.
* [ZenCODE](https://github.com/gerardogrisolini/ZenCODE) - Native-Swift coding agent in a single binary with no Node runtime (macOS, Linux, WSL, Raspberry Pi); any OpenAI-compatible provider or a ChatGPT/Claude subscription, with parallel sub-agents on a task graph. Runs as an ACP agent over stdio via `zen --acp`, including in Xcode 27.
* [Piⁿ](https://github.com/zhexusun10/Pi-n) - MIT-licensed coding workbench built on Pi. Enable ACP access and launch [`pi-n-acp`](https://github.com/zhexusun10/Pi-n/blob/main/docs/t3-code.md) over stdio to use a single Pi session or run independent tasks in parallel from T3 Code, even with the workbench closed.
* [freehand-acp-bridge](https://github.com/ashfsdd/freehand-acp-bridge) - MIT-licensed ACP stdio bridge that lets DS Bot and other ACP clients use the native Windows FreeHand CLI (no WSL needed), with a live model picker, resumable sessions and cancel handling.

## Frameworks & SDKs

Libraries and tools to help you build your own ACP-compatible agent.

* **[Python SDK](https://github.com/agentclientprotocol/agent-client-protocol/tree/main/sdk/python)** - The official Python software development kit for building ACP servers.
* **[TypeScript SDK](https://github.com/agentclientprotocol/agent-client-protocol/tree/main/sdk/typescript)** - The official TypeScript library for Node.js agent development.
* **[Rust Crate](https://crates.io/crates/agent-client-protocol)** - The core Rust types and primitives for ACP.
* **[Kotlin SDK](https://github.com/agentclientprotocol/agent-client-protocol/tree/main/sdk/kotlin)** - JVM support for building agents.

## Model Context Protocol (MCP) Integration

ACP and MCP are designed to work together. Use ACP to connect the Agent to the IDE, and use MCP to connect the Agent to the outside world (Databases, Git, APIs).

* [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) - The open standard that allows ACP agents to securely access external data sources and tools.
* [MCP Servers Directory](https://github.com/modelcontextprotocol/servers) - A repository of pre-built MCP tools (GitHub, Postgres, Slack, Google Drive) that can be exposed to your ACP agents.

---

## Contributing

Contributions are very welcome! If you have built an agent, written a tutorial, or know of a tool that uses the Agent Client Protocol, please open a Pull Request.

Please read the [Contribution Guidelines](CONTRIBUTING.md) before submitting.

---

*This list is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).*
