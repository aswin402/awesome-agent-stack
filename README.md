<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Awesome][awesome-shield]][awesome-url]
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![CC0-1.0 License][license-shield]][license-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/aswin402/awesome-agent-stack">
    <img src="images/logo.svg" alt="Logo" width="88" height="88">
  </a>

  <h3 align="center">Awesome Agent Stack</h3>

  <p align="center">
    A curated directory of AI coding agent harnesses, MCP servers, SKILL.md ecosystems, memory layers, code graphs, agent browsers, sandboxes, and local inference engines.
    <br />
    <strong>345 curated resources across 27 categories</strong>
    <br />
    <a href="https://github.com/aswin402/awesome-agent-stack/blob/main/docs/ARCHITECTURE.md"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="#resources">Browse Resources</a>
    &middot;
    <a href="https://github.com/aswin402/awesome-agent-stack/issues/new?labels=enhancement&template=submit-resource.md">Submit Resource</a>
    &middot;
    <a href="https://github.com/aswin402/awesome-agent-stack/issues/new?labels=bug&template=dead-link.md">Report Dead Link</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#why-this-collection">Why This Collection</a></li>
        <li><a href="#related-collections">Related Collections</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li><a href="#legend">Legend</a></li>
    <li>
      <a href="#resources">Resources</a>
      <ul>
        <li><a href="#terminal-coding-agents">💻 Terminal Coding Agents & IDEs (21)</a></li>
        <li><a href="#multi-agent-orchestration">🕸️ Multi-Agent Orchestrators & Fleets (18)</a></li>
        <li><a href="#opencode-ecosystem">🧩 OpenCode Plugins & Extensions (9)</a></li>
        <li><a href="#spec-driven-workflows">📋 Spec-Driven Dev & Task Planning (7)</a></li>
        <li><a href="#agent-frameworks-os">🏗️ Agent Frameworks, OS & Assistants (22)</a></li>
        <li><a href="#mcp-directories-sdks">🧭 MCP: Directories, SDKs & Gateways (7)</a></li>
        <li><a href="#mcp-code-memory">🔌 MCP: Code Intelligence, Files & Memory (12)</a></li>
        <li><a href="#mcp-web-browser-search">🌐 MCP: Web, Browser & Search (7)</a></li>
        <li><a href="#mcp-productivity-design">🧰 MCP: Docs, Slack & Design (5)</a></li>
        <li><a href="#skills-registries">🗂️ Skills: Directories & Registries (6)</a></li>
        <li><a href="#skills-coding-engineering">🛠️ Skills: Coding, Planning & Workflows (19)</a></li>
        <li><a href="#skills-writing-research-plugins">✍️ Skills: Research, Writing & Plugins (10)</a></li>
        <li><a href="#skills-prompts-security">🔐 Skills: Optimization, Prompts & Security (6)</a></li>
        <li><a href="#agent-memory-stores">🧠 Memory: Agent Memory Stores & Brains (19)</a></li>
        <li><a href="#knowledge-graphs-rag">🔗 Memory: Knowledge Graphs & RAG (13)</a></li>
        <li><a href="#token-compression-analytics">📉 Context Compression & Token Analytics (9)</a></li>
        <li><a href="#code-intelligence">🔎 Code Intelligence, Semantic Grep & Review (15)</a></li>
        <li><a href="#agent-browsers">🌍 Agent-Native & Headless Browsers (13)</a></li>
        <li><a href="#crawlers-scraping-search">🕷️ Web Crawlers, Scrapers & Transcripts (12)</a></li>
        <li><a href="#sandboxes-eval-infra">🛡️ Sandboxes, Routing, Evals & Guardrails (14)</a></li>
        <li><a href="#local-inference-research">⚡ Local Inference, Kernels & Research (24)</a></li>
        <li><a href="#open-models-ollama">🤗 Open-Weight Models (Hugging Face & Ollama) (23)</a></li>
        <li><a href="#ai-playgrounds-chat">💬 AI Chat & Model Playgrounds (11)</a></li>
        <li><a href="#vector-graph-search">🗄️ Vector, Graph & Embedded Databases (13)</a></li>
        <li><a href="#agent-dev-doc-tools">📄 Document, AST & Security Tooling (8)</a></li>
        <li><a href="#trading-quant-agents">📈 Trading Agents, Quant & Finance MCPs (6)</a></li>
        <li><a href="#trading-crypto-skills">🪙 Skills: Trading & On-Chain Wallets (16)</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#architecture">Architecture</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

**Awesome Agent Stack** maps the end-to-end engineering stack for building and running autonomous AI coding and research agents: harnesses, Model Context Protocol (MCP) servers, reusable `SKILL.md` skills, persistent memory and token compression tools, codebase knowledge graphs, agent-native headless browsers, microVM sandboxes, and local LLM inference.

All entries live in [`data/resources.json`](data/resources.json) as structured data and compile cleanly into this `README.md` via `scripts/generate_readme.py`.

### Why This Collection

- **Data-first & machine-readable:** Every resource is stored in [`data/resources.json`](data/resources.json) — ready for scripts, web directories, or MCP servers.
- **Clean, deduplicated links:** Zero tracking query parameters (`utm_*`, `ref=`), zero duplicate URLs, and consistent inline stack badges.
- **CI-verified maintenance:** Automated schema/README sync validation on every PR plus scheduled weekly link checks via `lychee`.

### Related Collections

- [**awesome-ui**](https://github.com/aswin402/awesome-ui) — Modern React, Tailwind, shadcn/ui, AI-native UI, animation, 3D, Flutter, and design resources.
- [**awesome-code-video**](https://github.com/aswin402/awesome-code-video) — Programmatic video engines, motion skills, AI video/image generation, voice, and avatars.

### Built With

* [![JSON][json-shield]][json-url]
* [![Python][python-shield]][python-url]
* [![GitHub Actions][gha-shield]][gha-url]
* [![Markdown][md-shield]][md-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LEGEND -->
## Legend

Inline badges communicate stack, capabilities, and scope at a glance:

| Badge | Tag Key | Meaning |
| :---: | :--- | :--- |
| 🦀 | `rust` | Rust |
| 🐍 | `python` | Python |
| 📇 | `ts` | TypeScript / JavaScript |
| ⚡ | `c` | C / C++ |
| 🔌 | `mcp` | MCP server / SDK |
| 🧩 | `skill` | Agent skill / plugin |
| 🏠 | `local` | Local-first / self-hosted |
| 🧠 | `memory` | Memory / context / graph |
| 🌐 | `browser` | Browser / web crawling |
| 📦 | `oss` | Open source repository |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- RESOURCES -->
## Resources

<a id="terminal-coding-agents"></a>
### 💻 Terminal Coding Agents & IDEs

_CLI/TUI coding agents, agentic IDEs, and developer companions._

- [**adolfousier/opencrabs**](https://github.com/adolfousier/opencrabs) 📦 — The all-in-one AI agent living in your terminal. Build landing, mobile apps, backends, manages files, deep research, schedule tasks and events. Self-improving, self-healing, fully autonomous. TUI, CLI and Daemon. Connect to your favorite channels.
- [**AtomicBot-ai/atomic-agent**](https://github.com/AtomicBot-ai/atomic-agent) 🏠 🧠 📦 — Local First Ai Agent. Optimized for Local Ai models. Long context window. Proper tools callings. Runs privately on your device.
- [**can1357/oh-my-pi**](https://github.com/can1357/oh-my-pi) 🐍 🧩 🌐 📦 — AI Coding agent for the terminal — hash-anchored edits, optimized tool harness, LSP, Python, browser, subagents, and more.
- [**cocktailpeanut/hermes-mod**](https://github.com/cocktailpeanut/hermes-mod) 📦 — Open-source repository cocktailpeanut/hermes-mod.
- [**code-yeongyu/oh-my-openagent**](https://github.com/code-yeongyu/oh-my-openagent) 🧠 📦 — omo/lazycodex: The coding agent for tokenmaxxers;the one and only agent harness for complex codebases. For your Codex, for your OpenCode.
- [**Dicklesworthstone/pi_agent_rust**](https://github.com/Dicklesworthstone/pi_agent_rust) 🦀 📦 — High-performance AI coding agent CLI written in Rust with zero unsafe code.
- [**DietrichGebert/ponytail**](https://github.com/DietrichGebert/ponytail) 📦 — Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.
- [**earendil-works/pi**](https://github.com/earendil-works/pi) 📦 — AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI.
- [**Hermes Atlas**](https://hermesatlas.com/) — Community map of 100+ tools and extensions for Hermes Agent.
- [**ML AI Code**](https://code.ml.ai/) — AI software engineering environment with verifiable execution.
- [**Nano-Collective/nanocoder**](https://github.com/Nano-Collective/nanocoder) 🐍 📦 — An open coding agent for your terminal, built by a community collective rather than a company. Bring your own model, keep your code on your machine, and owe nothing to anyone.
- [**nousresearch/hermes-agent**](https://github.com/nousresearch/hermes-agent) 📦 — The agent that grows with you.
- [**OpenHands/OpenHands**](https://github.com/OpenHands/OpenHands) 📦 — OpenHands: AI-Driven Development.
- [**opensquilla/opensquilla**](https://github.com/opensquilla/opensquilla) 🧠 📦 — OpenSquilla — Token-Efficient AI Agent with same budget, higher intelligence density.
- [**proxysoul/Empryo**](https://github.com/proxysoul/Empryo) 📦 — Empryo issue tracker + SoulForge (v2). Empryo is the graph-powered AI coding agent that edits symbols, not strings: AST surgery, full LSP, a live code genome. Get it at https://empryo.com.
- [**rlaope/oh-my-hermes**](https://github.com/rlaope/oh-my-hermes) 📦 — The coding harness with Hermes Agent wired into IDE.
- [**shadcn/improve**](https://github.com/shadcn/improve) 📦 — Use your most capable model to audit your codebase and write plans for cheaper models to execute.
- [**Two-Weeks-Team/vibeCat**](https://github.com/Two-Weeks-Team/vibeCat) 🧠 📦 — macOS desktop companion for solo developers — an AI coding partner that watches your screen, hears your voice, remembers context, and proactively helps. Built for Gemini Live Agent Challenge 2026.
- [**Waishnav/devspace**](https://github.com/Waishnav/devspace) 📦 — Turn ChatGPT into Codex and enjoy ChatGPT usage separately :).
- [**xai-org/grok-build**](https://github.com/xai-org/grok-build) 📦 — SpaceXAI's coding agent harness and TUI. Fullscreen, mouse interactive, extensible.
- [**yorgai/ORG2**](https://github.com/yorgai/ORG2) 🦀 📦 — Open-source Cursor-style agent IDE — but built for reviewability and control. Built-in rust harness; supports 10+ CLIs.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="multi-agent-orchestration"></a>
### 🕸️ Multi-Agent Orchestrators & Fleets

_Parallel agent fleets, multiplexers, kanban managers, and autonomous workflow loops._

- [**BloopAI/vibe-kanban**](https://github.com/BloopAI/vibe-kanban) 📦 — Get 10X more out of Claude Code, Codex or any coding agent.
- [**Brainwires**](https://brainwires.dev/) — AI coding agent framework and orchestration toolkit.
- [**bytedance/deer-flow**](https://github.com/bytedance/deer-flow) 🧩 🧠 📦 — An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.
- [**Forsy-AI/agent-apprenticeship**](https://github.com/Forsy-AI/agent-apprenticeship) 📦 — The living ecosystem where AI agents run automated workflow loops on any task, improve through execution, and turn each run into reusable work experience + data to improve future agents.
- [**google/ax**](https://github.com/google/ax) 📦 — Google's open agentic orchestration runtime.
- [**loops!**](https://loops.elorm.xyz/) — Collection of pre-built autonomous coding agent loops and workflows.
- [**msitarzewski/agency-agents**](https://github.com/msitarzewski/agency-agents) 📦 — A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. Each agent is a specialized expert with personality, processes, and proven deliverables.
- [**multica-ai/multica**](https://github.com/multica-ai/multica) 🧩 📦 — The open-source managed agents platform. Turn coding agents into real teammates — assign tasks, track progress, compound skills.
- [**ogulcancelik/herdr**](https://github.com/ogulcancelik/herdr) 📦 — agent multiplexer that lives in your terminal.
- [**OrchestratorInc/agent-orchestrator**](https://github.com/OrchestratorInc/agent-orchestrator) 📦 — Open-source (Apache-2.0) orchestrator for Claude Code, Codex & 30+ coding agents. Plan, run and supervise agent teams from task to merged PR. Desktop (macOS, Windows, Linux) + iPhone & Android apps.
- [**PrimeIntellect-ai/prime-agent**](https://github.com/PrimeIntellect-ai/prime-agent) 📦 — A self-improving RLM agent for coding workflows and long-running autonomous tasks.
- [**rerun-build/rerun**](https://github.com/rerun-build/rerun) 🏠 📦 — AI coworkers that run your work. Self-hostable, AGPL-3.0.
- [**sopaco/cowork-forge**](https://github.com/sopaco/cowork-forge) 📦 — AI-powered software development system that automates the entire lifecycle from requirements analysis to code delivery through specialized agent collaboration.
- [**stablyai/orca**](https://github.com/stablyai/orca) 📦 — Orca is the ADE for working with a fleet of parallel agents. Run any coding agent with your own subscription. Available on desktop and mobile.
- [**tim-osterhus/millrace**](https://github.com/tim-osterhus/millrace) 📦 — Turns repeatable, domain-agnostic workflows into graph-driven loops.
- [**truefoundry/trueforge**](https://github.com/truefoundry/trueforge) 📦 — The open-source agent harness - the runtime layer that turns an LLM into a working agent.
- [**vercel-labs/eve-software-factory-template**](https://github.com/vercel-labs/eve-software-factory-template) 📦 — Meet Foreman, an eve Software Factory.
- [**yeachan-heo/oh-my-claudecode**](https://github.com/yeachan-heo/oh-my-claudecode) 📦 — Teams-first Multi-agent orchestration for Claude Code.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="opencode-ecosystem"></a>
### 🧩 OpenCode Plugins & Extensions

_Plugins, subagent packs, context pruners, notifiers, and UI extensions for OpenCode._

- [**awesome-opencode/awesome-opencode**](https://github.com/awesome-opencode/awesome-opencode) 🧩 📦 — A curated list of awesome plugins, themes, agents, projects, and resources for https://opencode.ai.
- [**backnotprop/plannotator**](https://github.com/backnotprop/plannotator/tree/main/apps/opencode-plugin) 🧩 📦 — plannotator/apps/opencode-plugin at main · backnotprop/plannotator.
- [**derekbar90/opencode-conductor**](https://github.com/derekbar90/opencode-conductor) 📦 — Open-source repository derekbar90/opencode-conductor.
- [**mohak34/opencode-notifier**](https://github.com/mohak34/opencode-notifier) 🧩 📦 — OpenCode plugin for desktop notifications and sounds on permission, completion, and error events.
- [**opensoft/oh-my-opencode**](https://github.com/opensoft/oh-my-opencode) 🔌 🧩 📦 — #1 OpenCode Plugin- Battery included. ASYNC SUBAGENTS (YES LIKE CLAUDE CODE) · Curated agents with proper models · Crafted tools like LSP/AST included · Curated MCPs · Claude Code Compatible Layer — Steroids for your OpenCode. The Best LLM Agent Experience is Here.
- [**spoons-and-mirrors/subtask2**](https://github.com/spoons-and-mirrors/subtask2) 📦 — A stronger opencode /command handler.
- [**Tarquinen/opencode-dynamic-context-pruning**](https://github.com/Tarquinen/opencode-dynamic-context-pruning) 🧩 🧠 📦 — Dynamic context pruning plugin for OpenCode - intelligently manages conversation context to optimize token usage.
- [**vtemian/micode**](https://github.com/vtemian/micode) 🧩 📦 — RPI OpenCode Plugin.
- [**vtemian/octto**](https://github.com/vtemian/octto) 📦 — Interactive brainstorming UI for OpenCode agents - multi-question forms, decisions, and real-time feedback.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="spec-driven-workflows"></a>
### 📋 Spec-Driven Dev & Task Planning

_Spec-driven development toolkits, meta-prompting harnesses, and structured task managers._

- [**affaan-m/ECC**](https://github.com/affaan-m/ECC) 🧩 🧠 📦 — The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.
- [**agent0ai/dox**](https://github.com/agent0ai/dox) 📦 — Self-documenting AGENTS.md.
- [**bmad-code-org/BMAD-METHOD**](https://github.com/bmad-code-org/BMAD-METHOD) 📦 — Breakthrough Method for Agile Ai Driven Development.
- [**eyaltoledano/claude-task-master**](https://github.com/eyaltoledano/claude-task-master) 📦 — An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf, Roo, and others.
- [**Fission-AI/OpenSpec**](https://github.com/Fission-AI/OpenSpec) 📦 — Spec-driven development (SDD) for AI coding assistants.
- [**github/spec-kit**](https://github.com/github/spec-kit) 📦 — Toolkit to help you get started with Spec-Driven Development.
- [**gsd-build/get-shit-done**](https://github.com/gsd-build/get-shit-done) 🧠 📦 — A light-weight and powerful meta-prompting, context engineering and spec-driven development system for Claude Code by TÂCHES.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="agent-frameworks-os"></a>
### 🏗️ Agent Frameworks, OS & Assistants

_SDKs, agent operating systems, personal assistants, and self-evolving research loops._

- [**AIsa**](https://aisa.one/) — Capability and payment infrastructure layer for the agentic economy.
- [**algorithmicsuperintelligence/openevolve**](https://github.com/algorithmicsuperintelligence/openevolve) 📦 — Open-source implementation of AlphaEvolve.
- [**BuilderIO/agent-native**](https://github.com/BuilderIO/agent-native) 📦 — A framework for building agent-native applications.
- [**cosmicstack-labs/mercury-agent**](https://github.com/cosmicstack-labs/mercury-agent) 🧠 📦 — Soul-driven AI agent with permission-hardened tools, token budgets, and multi-channel access. Runs 24/7 from CLI or Telegram.
- [**DeepExperience/Harness-R1**](https://github.com/DeepExperience/Harness-R1) 📦 — Official Repository of Harness-R1: Learning to Edit Executable Runtime Harnesses from Agent Failure Trajectories.
- [**ethanplusai/sellbird**](https://github.com/ethanplusai/sellbird) 📦 — Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.
- [**EverMind-AI/Raven**](https://github.com/EverMind-AI/Raven) 🧠 📦 — The memory-first self-improving agent harness built on EverOS.
- [**flow-engineer/flow**](https://github.com/flow-engineer/flow) 📦 — One framework to bring your product to Claude, ChatGPT, the terminal, WhatsApp, iMessage, Telegram and your own app.
- [**github/copilot-sdk**](https://github.com/github/copilot-sdk) 📦 — Multi-platform SDK for integrating GitHub Copilot Agent into apps and services.
- [**langchain-ai/langgraph**](https://github.com/langchain-ai/langgraph) 🐍 📦 — Build resilient agents.
- [**langgenius/dify**](https://github.com/langgenius/dify) 🏠 🧠 📦 — Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.
- [**librefang/librefang**](https://github.com/librefang/librefang) 🦀 📦 — LibreFang is an open-source agent operating system written in Rust.
- [**mastra-ai/mastra**](https://github.com/mastra-ai/mastra) 📇 📦 — Mastra is the modern TypeScript framework for AI-powered applications and agents.
- [**Mintplex-Labs/anything-llm**](https://github.com/Mintplex-Labs/anything-llm) 🏠 📦 — Stop renting your intelligence. Own it with AnythingLLM. Everything you need for a powerful local-first agent experience.
- [**muellerberndt/mini-agi**](https://github.com/muellerberndt/mini-agi) 📦 — MiniAGI is a simple general-purpose AI agent based on the OpenAI API.
- [**Rose22/openlumara**](https://github.com/Rose22/openlumara) 🧠 📦 — AI agent framework, written from scratch (not based on openclaw), focused on stripping it down to the bare necessities, optimizing token count, reducing security risks. modular so you can enable only exactly what you need.
- [**Shubhamsaboo/awesome-llm-apps**](https://github.com/Shubhamsaboo/awesome-llm-apps) 🧠 📦 — 100+ AI Agent & RAG apps you can actually run — clone, customize, ship.
- [**taracodlabs/aiden**](https://github.com/taracodlabs/aiden) 🧠 🌐 📦 — Aiden — Autonomous AI agent that operates your computer with prompts: browser control, terminal execution, workflows, tools, recovery systems, and persistent memory. Built solo. AGPL-3.0.
- [**teambition/CoPaw**](https://github.com/teambition/CoPaw) 📦 — Your Personal AI Assistant; easy to install, deploy on your own machine or on the cloud; supports multiple chat apps with easily extensible capabilities.
- [**tinyhumansai/openhuman**](https://github.com/tinyhumansai/openhuman) 📦 — Your Personal AI super intelligence. Private, Simple and extremely powerful.
- [**webfuse-com/awesome-autoresearch**](https://github.com/webfuse-com/awesome-autoresearch) 📦 — A curated list of autonomous improvement loops, research agents, and autoresearch-style systems inspired by Karpathy's autoresearch.
- [**zhayujie/CowAgent**](https://github.com/zhayujie/CowAgent) 🧩 🧠 📦 — Open-source super AI assistant & Agent Harness. Plans tasks, runs tools and skills, self-evolves with memory and knowledge. Multi-model, multi-channel. Lightweight, extensible, one-line install. (formerly chatgpt-on-wechat).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="mcp-directories-sdks"></a>
### 🧭 MCP: Directories, SDKs & Gateways

_MCP server registries, Rust/Python SDKs, discovery CLIs, and agentic gateways._

- [**agentgateway/agentgateway**](https://github.com/agentgateway/agentgateway) 🔌 📦 — Next Generation Agentic Proxy for AI Agents and MCP servers.
- [**Chipp MCP Server**](https://mcpservers.org/servers/chipp-mcp) 🔌 — MCP server integration listed in Awesome MCP Servers.
- [**modelcontextprotocol/rust-sdk**](https://github.com/modelcontextprotocol/rust-sdk) 🦀 🔌 🧠 📦 — The official Rust SDK for the Model Context Protocol.
- [**NovadaLabs/novada-mcp**](https://github.com/NovadaLabs/novada-mcp) 🔌 📦 — Open-source repository NovadaLabs/novada-mcp.
- [**PrefectHQ/fastmcp**](https://github.com/PrefectHQ/fastmcp) 🐍 🔌 📦 — The fast, Pythonic way to build MCP servers and clients.
- [**PulseMCP**](https://www.pulsemcp.com/servers) 🔌 🧠 — Daily-updated directory tracking 14,000+ Model Context Protocol servers.
- [**rust-mcp-stack/mcp-discovery**](https://github.com/rust-mcp-stack/mcp-discovery) 🦀 🔌 📦 — A command-line tool written in Rust for discovering and documenting MCP Server capabilities.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="mcp-code-memory"></a>
### 🔌 MCP: Code Intelligence, Files & Memory

_MCP servers for semantic code graphs, AST editing, filesystem access, and persistent memory._

- [**0xK3vin/MegaMemory**](https://github.com/0xK3vin/MegaMemory) 🔌 🧠 📦 — Persistent project knowledge graph for coding agents. MCP server with semantic search, in-process embeddings, and web explorer.
- [**aswin402/headroom-mcp**](https://github.com/aswin402/headroom-mcp) 🔌 🧠 📦 — MCP server wrapper for Headroom LLM context and tool-output compression.
- [**ckanthony/Chisel**](https://github.com/ckanthony/Chisel) 🦀 🐍 🔌 🧩 🧠 📦 — Rust powered precision file tools for AI agents thats minimize context use: patch-based edits, kernel-enforced path confinement. Dramatically fewer tokens than naive read/write. MCP Server or embeddable, bring your own MCP (Rust, Python, Nodejs). Come with Skills.md (npx skills add ckanthony/Chisel).
- [**ClickHouse/loom**](https://github.com/ClickHouse/loom) 🐍 🔌 🏠 🧠 📦 — Self-hosted MCP server that gives a team's coding agents a shared code index and call graph, plus memory linked to the code it names and flagged when that code changes.
- [**DeusData/codebase-memory-mcp**](https://github.com/DeusData/codebase-memory-mcp) 🔌 🧠 📦 — High-performance code intelligence MCP server. Indexes codebases into a persistent knowledge graph — average repo in milliseconds. 158 languages, sub-ms queries, 99% fewer tokens. Single static binary, zero dependencies.
- [**Forge MCP**](https://forgemcp.dev/) 🔌 — Terminal-focused MCP server built for AI coding agents.
- [**Jakedismo/codegraph-rust**](https://github.com/Jakedismo/codegraph-rust) 🦀 🔌 🧠 📦 — 100% Rust implementation of code graphRAG with blazing fast AST+FastML parsing, surrealDB backend and advanced agentic code analysis tools through MCP for efficient code agent context management.
- [**oraios/serena**](https://github.com/oraios/serena) 🔌 📦 — A powerful MCP toolkit for coding, providing semantic retrieval and editing capabilities - the IDE for your agent.
- [**repowise-dev/repowise**](https://github.com/repowise-dev/repowise) 🔌 📦 — Codebase intelligence for AI and humans: code health scores, auto-generated docs, git analytics, dead code detection, and architectural decisions via MCP.
- [**rust-mcp-stack/rust-mcp-filesystem**](https://github.com/rust-mcp-stack/rust-mcp-filesystem) 🦀 🔌 📦 — Blazing-fast, asynchronous MCP server for seamless filesystem operations.
- [**suatkocar/codegraph**](https://github.com/suatkocar/codegraph) 🦀 🔌 🧠 📦 — Codebase intelligence MCP server — semantic code graph with vector search. Native Rust, 32 languages, 44 tools, sub-second indexing.
- [**tirth8205/code-review-graph**](https://github.com/tirth8205/code-review-graph) 🔌 🏠 🧠 📦 — Local-first code intelligence graph for MCP and CLI. Builds a persistent map of your codebase so AI coding tools read only what matters, with benchmarked context reductions on reviews and large-repo workflows.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="mcp-web-browser-search"></a>
### 🌐 MCP: Web, Browser & Search

_MCP servers for headless browser automation, SearXNG search, web crawling, and deep research._

- [**Chromewright MCP**](https://mcpservers.org/servers/bnomei/chromewright) 🔌 🌐 — MCP server for Chromium/Playwright browser automation.
- [**ihor-sokoliuk/mcp-searxng**](https://github.com/ihor-sokoliuk/mcp-searxng) 🔌 📦 — MCP Server for SearXNG.
- [**KnockOutEZ/wigolo**](https://github.com/KnockOutEZ/wigolo) 🔌 🏠 🌐 📦 — The go-to web for your AI coding agent — local-first search, fetch, crawl & research over MCP. No API keys, no cloud, $0/query. Public beta.
- [**native-devtools-mcp**](https://protodex.io/servers/sh3ll3x3c-native-devtools-mcp.html) 🔌 🌐 — MCP server exposing native browser/code developer tools to AI agents.
- [**nhrbuilds/flashbrowse**](https://github.com/nhrbuilds/flashbrowse) 🦀 🐍 🔌 🧠 🌐 📦 — Token-compressed, AXTree-native headless browser and MCP server for AI agents. Sub-100ms CDP automation in pure Rust. Zero Python.
- [**u14app/deep-research**](https://github.com/u14app/deep-research) 🔌 📦 — Use any LLMs (Large Language Models) for Deep Research. Support SSE API and MCP server.
- [**varlabz/searxng-mcp**](https://github.com/varlabz/searxng-mcp) 🔌 📦 — SearxNG Search with MCP / CLI.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="mcp-productivity-design"></a>
### 🧰 MCP: Docs, Slack & Design

_MCP integrations for Office docs, Slack, design inspiration, icons, and curated tools._

- [**aimino-tech/opendocswork-mcp**](https://github.com/aimino-tech/opendocswork-mcp) 🦀 🔌 🏠 📦 — Rust-native MCP server for Office document processing (Excel, Word, PowerPoint). Sub-millisecond, local-first, open source.
- [**icons8/icons8-mcp**](https://github.com/icons8/icons8-mcp) 🔌 📦 — Massive icon packs for vibe-coding.
- [**Nutlope/inspo**](https://github.com/Nutlope/inspo) 🔌 📦 — Real websites for your coding agent to learn design from, searchable over MCP.
- [**pipeabellos/thetoolforthat**](https://github.com/pipeabellos/thetoolforthat) 🔌 📦 — 500+ curated tools, resources, and agencies for builders and creators. With MCP server for AI coding agents.
- [**slack-samples/bolt-js-slack-mcp-server**](https://github.com/slack-samples/bolt-js-slack-mcp-server) 📇 🔌 🧠 📦 — A sample app that features an agent that leverages Slack's MCP.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="skills-registries"></a>
### 🗂️ Skills: Directories & Registries

_Open marketplaces, registries, and hubs for discovering and installing SKILL.md packs._

- [**davepoon/buildwithclaude**](https://github.com/davepoon/buildwithclaude) 🧩 📦 — A single hub to find Claude Skills, Agents, Commands, Hooks, Plugins, and Marketplace collections to extend Claude Code, Claude Desktop, Agent SDK and OpenClaw.
- [**LobeHub Skills**](https://lobehub.com/skills) 🧩 — Agent skills marketplace compatible with Claude Code, Codex, and Cursor.
- [**majiayu000/claude-skill-registry**](https://github.com/majiayu000/claude-skill-registry/tree/main/skills/development/render-output) 🧩 📦 — claude-skill-registry/skills/development/render-output at main · majiayu000/claude-skill-registry.
- [**skills-hub.ai**](https://skills-hub.ai/) 🧩 — Free AI skills directory with one-command setup for Claude Code & Cursor.
- [**skills.sh**](https://skills.sh/) 🧩 — Open directory and CLI registry for AI coding agent skills.
- [**SkillsMD**](https://skillsmd.dev/) 🧩 — Open registry for discovering and installing SKILL.md agent skills.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="skills-coding-engineering"></a>
### 🛠️ Skills: Coding, Planning & Workflows

_Production engineering, planning, PRD, token-saving, and multi-agent coding skill packs._

- [**addyosmani/agent-skills**](https://github.com/addyosmani/agent-skills) 🧩 📦 — Production-grade engineering skills for AI coding agents.
- [**anthropics/skills**](https://github.com/anthropics/skills) 🧩 📦 — Official Anthropic repository of reusable Agent Skills for Claude and coding agents.
- [**browser-act/skills**](https://github.com/browser-act/skills) 🧩 🌐 📦 — Browser automation CLI built for AI agents. Break through anti-bot walls, hand off to humans across platforms when stuck. Parallel multi-task execution, independent multi-session operation, isolated multi-account browsing.
- [**BuilderIO/skills**](https://github.com/BuilderIO/skills) 🧩 📦 — Skills for coding agents.
- [**Bun Runtime (ECC)**](https://lobehub.com/skills/affaan-m-ecc-bun-runtime) 📇 🧩 — Agent skill for fast JavaScript/TypeScript tooling, bundling, and testing with Bun.
- [**ComposioHQ/awesome-claude-skills**](https://github.com/ComposioHQ/awesome-claude-skills) 🧩 📦 — A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows.
- [**google-labs-code/stitch-skills**](https://github.com/google-labs-code/stitch-skills) 🔌 🧩 📦 — A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.
- [**Jeffallan/claude-skills**](https://github.com/Jeffallan/claude-skills) 🧩 📦 — 66 Specialized Skills for Full-Stack Developers. Transform Claude Code into your expert pair programmer.
- [**juliusbrussee/caveman**](https://github.com/juliusbrussee/caveman) 🧩 🧠 📦 — why use many token when few token do trick. Viral skill + proxy for coding agents that cuts 65% of tokens by talking like a caveman.
- [**mattpocock/skills**](https://github.com/mattpocock/skills) 🧩 📦 — Skills for Real Engineers. Straight from my .agents directory.
- [**multica-ai/andrej-karpathy-skills**](https://github.com/multica-ai/andrej-karpathy-skills) 🧩 📦 — A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.
- [**obra/superpowers**](https://github.com/obra/superpowers) 🧩 📦 — An agentic skills framework & software development methodology that works.
- [**OthmanAdi/planning-with-files**](https://github.com/OthmanAdi/planning-with-files) 🧩 🧠 📦 — Persistent file-based planning for AI coding agents and long-running agentic tasks. Crash-proof markdown plans that survive context loss and /clear, plus a deterministic completion gate and multi-agent shared state on disk. Manus-style. Works with Claude Code, Codex CLI, Cursor, Kiro, OpenCode and 60+ agents via the SKILL.md standard.
- [**PRD Skill (awesome-copilot)**](https://lobehub.com/skills/github-awesome-copilot-prd) 🧩 — Agent skill for drafting structured Product Requirements Documents before coding.
- [**Project Planner (awesome-llm-apps)**](https://lobehub.com/skills/shubhamsaboo-awesome-llm-apps-project-planner) 🧩 — Agent skill for decomposing software specs into phased implementation plans.
- [**shanraisshan/claude-code-best-practice**](https://github.com/shanraisshan/claude-code-best-practice) 🧩 📦 — from vibe coding to agentic engineering - practice makes claude perfect.
- [**sickn33/agentic-awesome-skills**](https://github.com/sickn33/agentic-awesome-skills) 🧩 📦 — Installable GitHub library of 1,900+ agentic skills for Claude Code, Cursor, Codex CLI, Autohand Code, Gemini CLI, Antigravity, and more. Includes specialized plugins, installer CLI, bundles, workflows, and official/community skill collections.
- [**skill-creator (anthropics/skills)**](https://www.skills.sh/anthropics/skills/skill-creator) 🧩 — Installable agent skill `skill-creator` from `anthropics/skills` on skills.sh.
- [**VoltAgent/awesome-claude-code-subagents**](https://github.com/VoltAgent/awesome-claude-code-subagents) 🧩 📦 — A collection of 100+ specialized Claude Code subagents covering a wide range of development use cases.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="skills-writing-research-plugins"></a>
### ✍️ Skills: Research, Writing & Plugins

_Skills and plugins for academic/web research, reports, marketing, clear writing, and doc conversion._

- [**anthropics/knowledge-work-plugins**](https://github.com/anthropics/knowledge-work-plugins) 🧩 📦 — Open source repository of plugins primarily intended for knowledge workers to use in Claude Cowork.
- [**ayghri/i-have-adhd**](https://github.com/ayghri/i-have-adhd) 🧩 📦 — A skill to stop your coding agent from burying the answer. ADHD-friendly output.
- [**blader/humanizer**](https://github.com/blader/humanizer) 🧩 📦 — Agent skill that removes signs of AI-generated writing from text.
- [**coreyhaines31/marketingskills**](https://github.com/coreyhaines31/marketingskills) 🧩 📦 — Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.
- [**Imbad0202/academic-research-skills**](https://github.com/Imbad0202/academic-research-skills) 🧩 📦 — Academic Research Skills for Claude Code: research → write → review → revise → finalize.
- [**mvanhorn/last30days-skill**](https://github.com/mvanhorn/last30days-skill) 🧩 📦 — AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary.
- [**openai/plugins**](https://github.com/openai/plugins) 🧩 📦 — OpenAI Plugins.
- [**spotify/portal-ai-plugins**](https://github.com/spotify/portal-ai-plugins/tree/main/plugins/shunt) 🧩 📦 — portal-ai-plugins/plugins/shunt at main · spotify/portal-ai-plugins.
- [**TheoRata/Report-Skill**](https://github.com/TheoRata/Report-Skill) 🧩 📦 — A Claude Code skill that turns long-form agent output into a designed HTML report — TOC, callouts, framed figures, footnotes, light/dark themes, and one-click export back to Markdown.
- [**yusufkaraaslan/Skill_Seekers**](https://github.com/yusufkaraaslan/Skill_Seekers) 🧩 📦 — Convert documentation websites, GitHub repositories, and PDFs into Claude AI skills with automatic conflict detection.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="skills-prompts-security"></a>
### 🔐 Skills: Optimization, Prompts & Security

_Skill optimizers, skill security scanners, cybersecurity skills, and prompt engineering guides._

- [**Agent Command Kit**](https://mission-control-prompts.vercel.app/) 🧩 — Curated prompt and command kit for organizing coding agent workflows.
- [**asgeirtj/system_prompts_leaks**](https://github.com/asgeirtj/system_prompts_leaks) 🧩 📦 — Extracted system prompts from Anthropic - Claude Fable 5, Opus 4.8, Claude Code, Claude Design. OpenAI - ChatGPT GPT-5.6, Codex GPT-5.6, GPT-5.5. Google - Gemini 3.5 Flash, 3.1 Pro, Antigravity. xAI - Grok, Cursor, Copilot, VS Code, Perplexity, and more. Updated regularly.
- [**dair-ai/Prompt-Engineering-Guide**](https://github.com/dair-ai/Prompt-Engineering-Guide) 🧩 🧠 📦 — Guides, papers, lessons, notebooks and resources for prompt engineering, context engineering, RAG, and AI Agents.
- [**microsoft/SkillOpt**](https://github.com/microsoft/SkillOpt) 🧩 📦 — SkillOpt is a text-space optimizer that trains reusable natural-language skills for frozen LLM agents through trajectory-driven edits, validation-gated updates, and deployable best_skill.md artifacts.
- [**mukul975/Anthropic-Cybersecurity-Skills**](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) 🧩 📦 — 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITRE ATT&CK, NIST CSF 2.0, MITRE ATLAS, D3FEND, NIST AI RMF & MITRE F3 (Fight Fraud) · agentskills.io standard · Works with Claude Code, GitHub Copilot, Codex CLI, Cursor, Gemini CLI & 20+ platforms · 29 security domains · Apache 2.0.
- [**NVIDIA/SkillSpector**](https://github.com/NVIDIA/SkillSpector) 🧩 📦 — Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, and security risks.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="agent-memory-stores"></a>
### 🧠 Memory: Agent Memory Stores & Brains

_Persistent cross-session memory servers, databases, and markdown/file-based project brains._

- [**0xranx/OpenContext**](https://github.com/0xranx/OpenContext) 🧩 🧠 📦 — A personal context store for AI agents and assistants—reuse your existing coding agent CLI (Codex/Claude/OpenCode) with built‑in Skills/tools and a desktop GUI to capture, search, and reuse project knowledge across agents and repos.
- [**bholmesdev/hubble.md**](https://github.com/bholmesdev/hubble.md) 📦 — The best notepad for you and your agents.
- [**CaviraOSS/OpenMemory**](https://github.com/CaviraOSS/OpenMemory) 🏠 🧠 📦 — Local persistent memory store for LLM applications including claude desktop, github copilot, codex, antigravity, etc.
- [**ClawDB**](https://clawdb.dev/) 🧠 — Dedicated memory database layer for autonomous AI agents.
- [**CyrusNuevoDia/capn-hook**](https://github.com/CyrusNuevoDia/capn-hook) 🧠 📦 — Dynamic memory for coding agents: chart discoveries as you explore, cache-bust when files change.
- [**Felo-Inc/memclaw**](https://github.com/Felo-Inc/memclaw) 🧠 📦 — Persistent project memory for AI coding agents — isolated workspaces per project, web dashboard to review what your agent remembers, team collaboration. Free to use.
- [**garrytan/gbrain**](https://github.com/garrytan/gbrain) 📦 — Garry's Opinionated OpenClaw/Hermes Agent Brain.
- [**iwe-org/iwe**](https://github.com/iwe-org/iwe) 🧠 📦 — Markdown memory system for you and your AI agent.
- [**karpathy/llm-wiki**](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 🧠 📦 — Andrej Karpathy's pattern for maintaining a persistent LLM-curated personal wiki.
- [**letta-ai/letta**](https://github.com/letta-ai/letta) 🧠 📦 — Platform for stateful agents: AI with advanced memory that can learn and self-improve over time.
- [**mem0ai/mem0**](https://github.com/mem0ai/mem0) 🧠 📦 — Universal memory layer for AI Agents.
- [**MemTensor/MemOS**](https://github.com/MemTensor/MemOS) 🧩 🧠 📦 — Self-evolving memory OS for LLM & AI Agents: ultra-persistent memory, hybrid-retrieval, and cross-task skill reuse, with 35.24% token savings.
- [**mindmuxai/brain.md**](https://github.com/mindmuxai/brain.md) 🧠 📦 — A persistent, file-based memory layer for coding agents — give Claude Code, Codex & others a project brain (durable decisions, requirements, constraints) via a zero-dependency CLI.
- [**rohitg00/agentmemory**](https://github.com/rohitg00/agentmemory) 🧠 📦 — #1 Persistent memory for AI coding agents based on real-world benchmarks.
- [**Sediment**](https://sediment.sh/) 🧠 — Persistent semantic memory layer designed for AI agents.
- [**TencentCloud/TencentDB-Agent-Memory**](https://github.com/TencentCloud/TencentDB-Agent-Memory) 🧩 🧠 📦 — TencentDB Agent Memory is a team-level memory hub for AI Agents — turning conversations, docs, and code into four reusable memory assets (Chat Memory, Skill, LLM-Wiki, Code-Graph) that are governed, shared, and equipped across agents and frameworks.
- [**thedotmack/claude-mem**](https://github.com/thedotmack/claude-mem) 🧠 📦 — Persistent Context Across Sessions for Every Agent – Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More.
- [**vectorize-io/hindsight**](https://github.com/vectorize-io/hindsight) 🧠 📦 — Hindsight: Agent Memory That Learns.
- [**volcengine/OpenViking**](https://github.com/volcengine/OpenViking) 🧩 🧠 📦 — Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="knowledge-graphs-rag"></a>
### 🔗 Memory: Knowledge Graphs & RAG

_GraphRAG engines, real-time knowledge graphs, ontology builders, and incremental context layers._

- [**automataIA/graphrag-rs**](https://github.com/automataIA/graphrag-rs) 🦀 🏠 🧠 📦 — GraphRAG-rs is a high-performance, state-of-the-art Rust implementation of GraphRAG (Graph-based Retrieval Augmented Generation) that builds knowledge graphs from documents and enables natural language querying with configurable entity extraction and local LLM integration.
- [**cocoindex-io/cocoindex**](https://github.com/cocoindex-io/cocoindex) 📦 — Incremental engine for long horizon agents.
- [**evokoa/pgcontext**](https://github.com/evokoa/pgcontext) 🧠 📦 — A full AI search engine, built into Postgres.
- [**getzep/graphiti**](https://github.com/getzep/graphiti) 🧠 📦 — Build Real-Time Knowledge Graphs for AI Agents.
- [**GoogleCloudPlatform/knowledge-catalog**](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf) 📦 — knowledge-catalog/okf at main · GoogleCloudPlatform/knowledge-catalog.
- [**NVIDIA/auto-ontology**](https://github.com/NVIDIA/auto-ontology) 🐍 🧠 📦 — Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.
- [**open-metadata/openmetadata**](https://github.com/open-metadata/openmetadata) 🦀 🧠 📦 — The Open Context Layer for Data and AI, OpenMetadata is the open platform for building trusted data context and business semantics for humans, AI assistants, and agents.
- [**run-llama/llama_index**](https://github.com/run-llama/llama_index) 🐍 📦 — LlamaIndex is the document processing platform for AI.
- [**semantica-agi/semantica**](https://github.com/semantica-agi/semantica) 🧠 📦 — Graph-Native Infrastructure for Context and Accountable AI Systems.
- [**StarTrail-org/LEANN**](https://github.com/StarTrail-org/LEANN) 🏠 🧠 📦 — MLsys2026]: RAG on Everything with LEANN. Enjoy 97% storage savings while running a fast, accurate, and 100% private RAG application on your personal device.
- [**topoteretes/cognee**](https://github.com/topoteretes/cognee) 🏠 🧠 📦 — Cognee is the open-source AI memory platform for agents. Give your AI agents persistent long-term memory across sessions with a self-hosted knowledge graph engine.
- [**VectifyAI/OpenKB**](https://github.com/VectifyAI/OpenKB) 📦 — OpenKB: Open LLM Knowledge Base.
- [**yifanfeng97/Hyper-Extract**](https://github.com/yifanfeng97/Hyper-Extract) 📦 — Hypergraph is more powerful. Transform unstructured text into structured knowledge with LLMs. Graphs, hypergraphs, and spatio-temporal extractions — with one command.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="token-compression-analytics"></a>
### 📉 Context Compression & Token Analytics

_Tool-output compressors, compact prompt formats, cost controllers, and session token trackers._

- [**chopratejas/headroom**](https://github.com/chopratejas/headroom) 🔌 🧠 📦 — Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 60-95% fewer tokens, same answers. Library, proxy, MCP server.
- [**JayPokale/Chisle**](https://github.com/JayPokale/Chisle) 🧠 📦 — Cut your AI coding agent's token bill on three axes: terse prose, YAGNI-first code, and tool-output compression. Claude Code, Pi, Cursor, Codex, Gemini + 8 more. Zero deps, published benchmarks including the runs it loses.
- [**junhoyeo/tokscale**](https://github.com/junhoyeo/tokscale) 🧠 📦 — A CLI tool for tracking token usage from OpenCode, Claude Code, 🦞OpenClaw, Pi, Codex, Gemini, Cursor, AmpCode, Factory Droid, Kimi, and more! • 🏅Global Leaderboard + 2D/3D Contributions Graph.
- [**kenn-io/agentsview**](https://github.com/kenn-io/agentsview) 🏠 🧠 📦 — Local-first session search, analytics, insights, and token use statistics for coding agents, supporting Claude Code, Codex, and more than 20 other agents.
- [**microsoft/TokenEconomizer**](https://github.com/microsoft/TokenEconomizer) 🧠 📦 — Experience-Driven Black-Box Cost Control for Coding Agents.
- [**mksglu/context-mode**](https://github.com/mksglu/context-mode) 🔌 🧠 📦 — Context window optimization for AI coding agents. Sandboxes tool output (98% reduction), persists session memory, and enforces routing across 17 platforms via MCP + hooks.
- [**rtk-ai/rtk**](https://github.com/rtk-ai/rtk) 🦀 🧠 📦 — CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies.
- [**supercompress/supercompress**](https://github.com/supercompress/supercompress) 🧠 📦 — Query-aware context compression for LLMs and coding agents. Cut ~65% of input tokens.
- [**toon-format/toon**](https://github.com/toon-format/toon) 📇 🧠 📦 — Token-Oriented Object Notation (TOON) – compact, human-readable serialization of JSON data for LLM prompts. TypeScript SDK, CLI, benchmarks.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="code-intelligence"></a>
### 🔎 Code Intelligence, Semantic Grep & Review

_Zero-server code graphs, semantic code search, automated wikis, and AI code review tools._

- [**abhigyanpatwari/GitNexus**](https://github.com/abhigyanpatwari/GitNexus) 📦 — GitNexus: The Zero-Server Code Intelligence Engine.
- [**alibaba/open-code-review**](https://github.com/alibaba/open-code-review) 📦 — Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.
- [**AsyncFuncAI/deepwiki-open**](https://github.com/AsyncFuncAI/deepwiki-open) 🧠 📦 — Open Source DeepWiki: AI-Powered Wiki Generator for GitHub/Gitlab/Bitbucket Repositories.
- [**can1357/jegrep**](https://github.com/can1357/jegrep) 📦 — Semantic grep: find code by describing what you're looking for, powered by Jev.
- [**colbymchenry/codegraph**](https://github.com/colbymchenry/codegraph) 🏠 🧠 📦 — Pre-indexed code knowledge graph for Claude Code, Codex, Cursor, OpenCode, and Hermes Agent — fewer tokens, fewer tool calls, 100% local.
- [**Egonex-AI/Understand-Anything**](https://github.com/Egonex-AI/Understand-Anything) 🧠 📦 — Graphs that teach > graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.
- [**harlan-zw/ripide**](https://github.com/harlan-zw/ripide) 🧠 📦 — IDE-like refactoring for agents - ~2x faster with ~50% less tokens. Works with TS, Vue, React & more.
- [**ix-infrastructure/Ix**](https://github.com/ix-infrastructure/Ix) 📦 — Understand any codebase instantly. System intelligence for codebases, built for humans and AI.
- [**JordanCoin/codemap**](https://github.com/JordanCoin/codemap) 🧠 📦 — a project brain for your AI. Give LLMs instant architectural context without burning tokens.
- [**millionco/react-doctor**](https://github.com/millionco/react-doctor) 📦 — Your agent writes bad React. This catches it.
- [**minishlab/semble**](https://github.com/minishlab/semble) 🧠 📦 — Fast and Accurate Code Search for Agents. Uses ~98% fewer tokens than grep+read.
- [**sentrux/sentrux**](https://github.com/sentrux/sentrux) 🦀 📦 — Real-time architectural sensor that helps AI agents close the feedback loop, enabling recursive self-improvement of code quality. Pure Rust.
- [**sopaco/deepwiki-rs**](https://github.com/sopaco/deepwiki-rs) 🦀 🧠 📦 — Turn code into clarity. Generate accurate technical docs and AI-ready context in minutes—perfectly structured for human teams and intelligent agents.
- [**trailhq/Graft**](https://github.com/trailhq/Graft) 🧠 📦 — Turbocharge Claude Code, Cursor, Codex, Gemini & every coding agent: faster, cheaper, with contextual understanding specific to your codebase.
- [**zvec-ai/zvec-grep**](https://github.com/zvec-ai/zvec-grep) 🏠 📦 — Local-first search across your workspace, built for humans and AI agents.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="agent-browsers"></a>
### 🌍 Agent-Native & Headless Browsers

_Fast headless browsers, CDP harnesses, in-page GUI agents, and experimental browser engines._

- [**alibaba/page-agent**](https://github.com/alibaba/page-agent) 📇 📦 — JavaScript in-page GUI agent. Control web interfaces with natural language.
- [**browser-use/browser-harness**](https://github.com/browser-use/browser-harness) 🌐 📦 — Browser Harness | Self-healing harness that enables LLMs to complete any task.
- [**citrolabs/ego-lite**](https://github.com/citrolabs/ego-lite) 🌐 📦 — The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config.
- [**cloudflare/kitesurf**](https://github.com/cloudflare/kitesurf) 🌐 📦 — Kitesurf is an experimental browser engine that runs on Cloudflare Workers.
- [**dajofrey/Netzhaut**](https://github.com/dajofrey/Netzhaut) ⚡ 🌐 📦 — Web Browser Engine written in C.
- [**GSD Browser**](https://opengsd.net/products/gsd-browser) 🌐 — Lightweight agent-oriented browser automation tool from Open GSD.
- [**h4ckf0r0day/obscura**](https://github.com/h4ckf0r0day/obscura) 🌐 📦 — The headless browser for AI agents and web scraping.
- [**lexmount/moli**](https://github.com/lexmount/moli) 🦀 🌐 📦 — Best headless browser for AI agents. Lite, Fast, High-Compatibility. Built in Rust.
- [**lightpanda-io/browser**](https://github.com/lightpanda-io/browser) 🌐 📦 — Lightpanda: the headless browser designed for AI and automation.
- [**paul-nameless/agweb**](https://github.com/paul-nameless/agweb) 🌐 📦 — A browser built for agents - no focus stealing, a tiny footprint, all tabs in one view.
- [**Strawberry Browser**](https://strawberrybrowser.com/) 🌐 — AI-native agentic browser for automated research and web tasks.
- [**Swarm Rebuild**](https://chromewebstore.google.com/detail/swarm-rebuild/diaeaocnhdhbknkbfbnkjikfcgokainm) — Chrome extension for inspecting and rebuilding web interfaces with agents.
- [**vercel-labs/agent-browser**](https://github.com/vercel-labs/agent-browser) 🌐 📦 — Browser automation CLI for AI agents.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="crawlers-scraping-search"></a>
### 🕷️ Web Crawlers, Scrapers & Transcripts

_LLM-friendly crawlers, HTML-to-Markdown converters, YouTube transcript extractors, and metasearch._

- [**Apify**](https://apify.com/) 🌐 — Full-stack web scraping, crawling, and browser automation cloud platform.
- [**apify/crawlee**](https://github.com/apify/crawlee) 📇 🧠 🌐 📦 — Crawlee—A web scraping and browser automation library for Node.js to build reliable crawlers. In JavaScript and TypeScript. Extract data for AI, LLMs, RAG, or GPTs. Download HTML, PDF, JPG, PNG, and other files from websites. Works with Puppeteer, Playwright, Cheerio, JSDOM, and raw HTTP. Both headful and headless mode. With proxy rotation.
- [**D4Vinci/Scrapling**](https://github.com/D4Vinci/Scrapling) 🐍 🌐 📦 — An adaptive Web Scraping framework that handles everything from a single request to a full-scale crawl!
- [**ItzCrazyKns/Vane**](https://github.com/ItzCrazyKns/Vane) 📦 — Vane is an AI-powered answering engine.
- [**jdepoix/youtube-transcript-api**](https://github.com/jdepoix/youtube-transcript-api) 🐍 🌐 📦 — This is a python API which allows you to get the transcript/subtitles for a given YouTube video. It also works for automatically generated subtitles and it does not require an API key nor a headless browser, like other selenium based solutions do!
- [**jethronap/rust-webscraper**](https://github.com/jethronap/rust-webscraper) 🦀 🌐 📦 — A rudimentary web scraper written in Rust.
- [**mrslbt/rippr**](https://github.com/mrslbt/rippr) 🧠 📦 — YouTube transcript ripper for RAG, LLM workflows, and AI research. Chrome extension. Multiple output formats.
- [**neon-mmd/websurfx**](https://github.com/neon-mmd/websurfx) 📦 — An open source alternative to searx which provides a modern-looking, lightning-fast, privacy respecting, secure meta search engine.
- [**only_scraper**](https://docs.rs/only_scraper/latest/only_scraper/) 🦀 🌐 📦 — Rust crate `only_scraper` documentation on docs.rs.
- [**projectdiscovery/katana**](https://github.com/projectdiscovery/katana) 🌐 📦 — A next-generation crawling and spidering framework.
- [**supermemoryai/markdowner**](https://github.com/supermemoryai/markdowner) 🧠 📦 — A fast tool to convert any website into LLM-ready markdown data. Built by https://supermemory.ai.
- [**unclecode/crawl4ai**](https://github.com/unclecode/crawl4ai) 🐍 🌐 📦 — Crawl4AI: Open-source LLM Friendly Web Crawler & Scraper.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="sandboxes-eval-infra"></a>
### 🛡️ Sandboxes, Routing, Evals & Guardrails

_MicroVM sandboxes, multi-model routers, structured output libraries, tracing, and session guards._

- [**567-labs/instructor**](https://github.com/567-labs/instructor) 🐍 📦 — structured outputs for llms.
- [**9Router**](https://9router.com/) — Free multi-provider AI router with smart fallback for Claude, Codex, and more.
- [**AGGIB/Stroq**](https://github.com/AGGIB/Stroq) 🏠 📦 — Find known secrets in your AI coding agent sessions (Claude Code, Codex, Cursor), then guard the next one with local hooks that trace risky commands to the content that dictated them. Open source, no telemetry.
- [**astrid-runtime/astrid**](https://github.com/astrid-runtime/astrid) 📦 — Astrid is a portable, capability-secure operating system for composable software.
- [**daytonaio/daytona**](https://github.com/daytonaio/daytona) 📦 — Daytona is a Secure and Elastic Infrastructure for Running AI-Generated Code.
- [**dottxt-ai/outlines**](https://github.com/dottxt-ai/outlines) 🐍 📦 — Structured Outputs.
- [**future-agi/future-agi**](https://github.com/future-agi/future-agi) 🏠 📦 — Open-source, end-to-end platform for evaluating, observing, and improving LLM and AI agent applications. Tracing · Evals · Simulations · Datasets · Gateway · Guardrails. Self-hostable. Apache 2.0.
- [**langfuse/langfuse**](https://github.com/langfuse/langfuse) 📦 — Open source AI engineering platform: LLM evals, observability, metrics, prompt management, playground, datasets. Integrates with OpenTelemetry, LangChain, OpenAI SDK, LiteLLM, and more. 🍊YC W23.
- [**libracoder/kiri**](https://github.com/libracoder/kiri) 📦 — A small, fast container runtime for macOS, Windows and Linux.
- [**stanfordnlp/dspy**](https://github.com/stanfordnlp/dspy) 🐍 📦 — DSPy: The framework for programming—not prompting—language models.
- [**superagent-ai/gateway**](https://github.com/superagent-ai/gateway) 🦀 🧠 📦 — A tiny Rust gateway for running coding agents across model providers safely.
- [**superradcompany/microsandbox**](https://github.com/superradcompany/microsandbox) 🏠 📦 — easy, fast and local-first microVM runtime.
- [**TencentCloud/CubeSandbox**](https://github.com/TencentCloud/CubeSandbox) 📦 — Instant, Concurrent, Secure & Lightweight Sandbox for AI Agents.
- [**vibrantlabsai/ragas**](https://github.com/vibrantlabsai/ragas) 🐍 🧠 📦 — Supercharge Your LLM Application Evaluations 🚀.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="local-inference-research"></a>
### ⚡ Local Inference, Kernels & Research

_Rust/C/Python inference engines, KV-cache & quantization, OCR, tokenizers, and attention research._

- [**AarambhDevHub/aarambh-studio**](https://github.com/AarambhDevHub/aarambh-studio) 🦀 🐍 📦 — Decoder-only LLM built from scratch in pure Rust using Candle — no Python, no PyTorch. Gated DeltaNet + sparse attention, fine-grained MoE, native video/document understanding, long-horizon tool agents, quantization-aware training. Scales: Tiny (25M) to Large (1.3B).
- [**alexzhang13/rlm**](https://github.com/alexzhang13/rlm) 📦 — General plug-and-play inference library for Recursive Language Models (RLMs), supporting various sandboxes.
- [**baidu/Unlimited-OCR**](https://github.com/baidu/Unlimited-OCR) 📦 — Unlimited OCR Works: Welcome the Era of One-shot Long-horizon Parsing.
- [**classifier.dev**](https://classifier.dev/) — Fast lightweight text classification models and benchmarks.
- [**EricLBuehler/mistral.rs**](https://github.com/EricLBuehler/mistral.rs) 🦀 📦 — Fast, flexible LLM inference.
- [**FareedKhan-dev/kimi-k3-in-c**](https://github.com/FareedKhan-dev/kimi-k3-in-c) ⚡ 📦 — A 2.78-trillion-parameter Kimi K3 running inference on a single CPU in 8.24 GB of RAM. Portable C99: no BLAS, no framework, no GPU.
- [**FlashML-org/FreeToken**](https://github.com/FlashML-org/FreeToken) 🏠 🧠 📦 — FreeToken brings datacenter-scale model serving to your desktop. Run massive models locally, fast and efficiently.
- [**huggingface/candle**](https://github.com/huggingface/candle) 🦀 📦 — Minimalist ML framework for Rust.
- [**HySparse2 (arXiv)**](https://arxiv.org/abs/2609.26368) — Paper on hybrid sparse attention with two-level KV cache sharing.
- [**JustVugg/colibri**](https://github.com/JustVugg/colibri) ⚡ 📦 — Run GLM-5.2 (744B MoE) on a 25GB-RAM consumer machine — pure C, zero deps, experts streamed from disk. Tiny engine, immense model. 🐦.
- [**karpathy/llama2.c**](https://github.com/karpathy/llama2.c) ⚡ 📦 — Inference Llama 2 in one file of pure C.
- [**karpathy/nanoGPT**](https://github.com/karpathy/nanoGPT) 🐍 📦 — The simplest, fastest repository for training/finetuning medium-sized GPTs.
- [**karpathy/rustbpe**](https://github.com/karpathy/rustbpe) 🦀 🧠 📦 — The missing tiktoken training code.
- [**komaksym/GPT-2.5**](https://github.com/komaksym/GPT-2.5) 📦 — Modern, improved reproduction of the prominent GPT 2 (124M).
- [**LMCache/LMCache**](https://github.com/LMCache/LMCache) 📦 — LMCache: Supercharge Your LLM with the Fastest KV Cache Layer.
- [**lyogavin/airllm**](https://github.com/lyogavin/airllm) 🐍 📦 — AirLLM 70B inference with single 4GB GPU.
- [**marcelroed/gigatoken**](https://github.com/marcelroed/gigatoken) 🧠 📦 — Language model tokenization at GB/s.
- [**NVIDIA/RULER**](https://github.com/NVIDIA/RULER) 🧠 📦 — This repo contains the source code for RULER: What’s the Real Context Size of Your Long-Context Language Models?
- [**Prefrontal-AI/latent-sparse-attention**](https://github.com/Prefrontal-AI/latent-sparse-attention) 🧠 📦 — Code for Latent Sparse Attention: Towards Subquadratic Ultra-Long Context Attention.
- [**robertknight/ocrs**](https://github.com/robertknight/ocrs) 🦀 📦 — Rust library and CLI tool for OCR (extracting text from images).
- [**SGLang Fast Engine Recovery**](https://www.lmsys.org/blog/2026-08-21-sglang-fast-recovery) — LMSYS engineering post on sub-second SGLang inference restarts via weight cache.
- [**superlinked/sie**](https://github.com/superlinked/sie) 📦 — Open-source inference server and production cluster for all the models your agent needs.
- [**Tiiny-AI/PowerInfer**](https://github.com/Tiiny-AI/PowerInfer) 🏠 📦 — High-speed Large Language Model Serving for Local Deployment.
- [**tonbistudio/turboquant-pytorch**](https://github.com/tonbistudio/turboquant-pytorch) 🐍 📦 — From-scratch PyTorch implementation of Google's TurboQuant (ICLR 2026) for LLM KV cache compression. 5x compression at 3-bit with 99.5% attention fidelity.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="open-models-ollama"></a>
### 🤗 Open-Weight Models (Hugging Face & Ollama)

_Notable open-weight checkpoints on Hugging Face, Ollama models, and edge-scale local LLMs._

- [**bottlecapai/ThinkingCap-Qwen3.6-27B**](https://huggingface.co/bottlecapai/ThinkingCap-Qwen3.6-27B) — Open-weight model checkpoint on Hugging Face (bottlecapai/ThinkingCap-Qwen3.6-27B).
- [**cactus-compute/needle**](https://github.com/cactus-compute/needle) 📦 — 26m agentic model for tiny devices.
- [**cloudnathan5/Dory1.0-4B-GGUF**](https://huggingface.co/cloudnathan5/Dory1.0-4B-GGUF) 🏠 — Open-weight model checkpoint on Hugging Face (cloudnathan5/Dory1.0-4B-GGUF).
- [**distilbert/distilgpt2**](https://huggingface.co/distilbert/distilgpt2) — Open-weight model checkpoint on Hugging Face (distilbert/distilgpt2).
- [**GnLOLot/MiniCPM5-1B-Claude-Opus-Fable5-V2-Thinking-GGUF**](https://huggingface.co/GnLOLot/MiniCPM5-1B-Claude-Opus-Fable5-V2-Thinking-GGUF) 🏠 — Open-weight model checkpoint on Hugging Face (GnLOLot/MiniCPM5-1B-Claude-Opus-Fable5-V2-Thinking-GGUF).
- [**LiquidAI/LFM2.5-1.2B-Instruct**](https://huggingface.co/LiquidAI/LFM2.5-1.2B-Instruct) — Open-weight model checkpoint on Hugging Face (LiquidAI/LFM2.5-1.2B-Instruct).
- [**LiquidAI/LFM2.5-230M**](https://huggingface.co/LiquidAI/LFM2.5-230M) — Open-weight model checkpoint on Hugging Face (LiquidAI/LFM2.5-230M).
- [**LiquidAI/LFM2.5-350M**](https://huggingface.co/LiquidAI/LFM2.5-350M) — Open-weight model checkpoint on Hugging Face (LiquidAI/LFM2.5-350M).
- [**moondream/parakeet-redux**](https://huggingface.co/moondream/parakeet-redux) — Open-weight model checkpoint on Hugging Face (moondream/parakeet-redux).
- [**Ollama: functiongemma**](https://ollama.com/library/functiongemma) 🏠 — Local LLM runnable via `ollama run functiongemma`.
- [**Ollama: granite4**](https://ollama.com/library/granite4) 🏠 — Local LLM runnable via `ollama run granite4`.
- [**Ollama: lfm2.5-thinking**](https://ollama.com/library/lfm2.5-thinking) 🏠 — Local LLM runnable via `ollama run lfm2.5-thinking`.
- [**Ollama: minicpm-v4.6**](https://ollama.com/library/minicpm-v4.6) 🏠 — Local LLM runnable via `ollama run minicpm-v4.6`.
- [**Ollama: smollm2**](https://ollama.com/library/smollm2) 🏠 — Local LLM runnable via `ollama run smollm2`.
- [**openbmb/MiniCPM5-1B-GGUF**](https://huggingface.co/openbmb/MiniCPM5-1B-GGUF) 🏠 — Open-weight model checkpoint on Hugging Face (openbmb/MiniCPM5-1B-GGUF).
- [**OpenSenseNova/SenseNova-Loop**](https://github.com/OpenSenseNova/SenseNova-Loop) 📦 — Open-source repository OpenSenseNova/SenseNova-Loop.
- [**Pokee-Isaac 28B**](https://explainx.ai/blog/pokee-isaac-28b-10m-context-agentic-model-august-2026) 🧠 — Overview of the 28B agentic model supporting 10M-token context on a single GPU.
- [**prism-ml/Ternary-Bonsai-2-27B-mlx-2bit**](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-mlx-2bit) — Open-weight model checkpoint on Hugging Face (prism-ml/Ternary-Bonsai-2-27B-mlx-2bit).
- [**sensenova/SenseNova-Loop-9B-Preview**](https://huggingface.co/sensenova/SenseNova-Loop-9B-Preview) — Open-weight model checkpoint on Hugging Face (sensenova/SenseNova-Loop-9B-Preview).
- [**sentence-transformers/all-MiniLM-L6-v2**](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) — Open-weight model checkpoint on Hugging Face (sentence-transformers/all-MiniLM-L6-v2).
- [**SupraLabs/Supra2-100M-Instruct**](https://huggingface.co/SupraLabs/Supra2-100M-Instruct) — Open-weight model checkpoint on Hugging Face (SupraLabs/Supra2-100M-Instruct).
- [**tencent/Qwen3.8-27B-DSpine-b16**](https://huggingface.co/tencent/Qwen3.8-27B-DSpine-b16) — Open-weight model checkpoint on Hugging Face (tencent/Qwen3.8-27B-DSpine-b16).
- [**volotat/mini-AGI**](https://github.com/volotat/mini-AGI) 📦 — Continual learning model trained from scratch on 8GB VRAM laptop with batch-1 stream of data.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="ai-playgrounds-chat"></a>
### 💬 AI Chat & Model Playgrounds

_Hosted LLM chat interfaces, ultra-fast inference playgrounds, and AI tool directories._

- [**AUI (Apollo-1)**](https://www.aui.io/) — Neuro-symbolic AI model focused on structured reasoning and tool reliability.
- [**Bytez**](https://bytez.com/) — Open-source AI model hub and inference playground.
- [**DeepSeek**](https://chat.deepseek.com/) — Web chat interface for DeepSeek reasoning and coding models.
- [**Google AI Studio**](https://aistudio.google.com/) — Fast web prototyping environment for Gemini models and structured prompts.
- [**Google Gemini**](https://gemini.google.com/app) — Google's multimodal AI assistant for coding, research, and content creation.
- [**GroqCloud Playground**](https://console.groq.com/) — Ultra-fast LPU inference playground for open-weight LLMs.
- [**Kimi AI**](https://www.kimi.com/) 🧠 — Moonshot AI assistant for long-context reasoning, research, and coding.
- [**Perplexity**](https://www.perplexity.ai/) — AI-powered answer engine with live web citations and deep research.
- [**There's An AI For That**](https://theresanaiforthat.com/) — Large searchable directory tracking AI tools across use cases.
- [**Venice AI**](https://venice.ai/) — Privacy-focused AI chat and image generation platform.
- [**Z.ai**](https://chat.z.ai/) — Free AI chatbot and coding agent platform powered by GLM-5 models.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="vector-graph-search"></a>
### 🗄️ Vector, Graph & Embedded Databases

_High-performance vector indexes, document-graph DBs, SQLite/Postgres engines, and search backends._

- [**chroma-core/chroma**](https://github.com/chroma-core/chroma) 📦 — Search infrastructure for AI.
- [**cube-js/cube**](https://github.com/cube-js/cube) 📦 — Cube Core is open-source semantic layer for AI, BI and embedded analytics.
- [**FerresDB**](https://www.ferres.io/) 🦀 — High-performance vector search database written in Rust.
- [**lancedb/lancedb**](https://github.com/lancedb/lancedb) 📦 — Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
- [**meilisearch/meilisearch**](https://github.com/meilisearch/meilisearch) 📦 — A lightning-fast search engine API bringing AI-powered hybrid search to your sites and applications.
- [**petgraph/petgraph**](https://github.com/petgraph/petgraph) 🦀 📦 — Graph data structure library for Rust.
- [**quickwit-oss/tantivy**](https://github.com/quickwit-oss/tantivy) 🦀 📦 — Tantivy is a full-text search engine library inspired by Apache Lucene and written in Rust.
- [**RyanCodrai/turbovec**](https://github.com/RyanCodrai/turbovec) 🦀 🐍 📦 — A vector index built on TurboQuant, written in Rust with Python bindings.
- [**surrealdb/surrealdb**](https://github.com/surrealdb/surrealdb) 📦 — A scalable, distributed, collaborative, document-graph database, for the realtime web.
- [**tree-sitter/tree-sitter-graph**](https://github.com/tree-sitter/tree-sitter-graph) 📦 — Construct graphs from parsed source code.
- [**tursodatabase/libsql**](https://github.com/tursodatabase/libsql) 🦀 📦 — libSQL is a fork of SQLite that is both Open Source, and Open Contributions.
- [**tursodatabase/turso**](https://github.com/tursodatabase/turso) 🦀 📦 — A SQL database in Rust: SQLite-compatible, now also speaking Postgres (experimental). The LLVM of databases.
- [**valeriansaliou/sonic**](https://github.com/valeriansaliou/sonic) 📦 — Fast, lightweight & schema-less search backend. An alternative to Elasticsearch that runs on a few MBs of RAM.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="agent-dev-doc-tools"></a>
### 📄 Document, AST & Security Tooling

_PDF/Office-to-Markdown tools, structural AST search, reverse engineering, and AI pentesting._

- [**ast-grep/ast-grep**](https://github.com/ast-grep/ast-grep) 🦀 📦 — A CLI tool for code structural search, lint and rewriting. Written in Rust.
- [**datalab-to/marker**](https://github.com/datalab-to/marker) 🐍 📦 — Convert PDF to markdown + JSON quickly with high accuracy.
- [**hugohe3/ppt-master**](https://github.com/hugohe3/ppt-master) 📦 — AI generates a real, editable PowerPoint from any document — native shapes & animations, speaker notes voiced as audio narration, and the option to follow your own .pptx template, not slide images · by Hugo He.
- [**iOfficeAI/OfficeCLI**](https://github.com/iOfficeAI/OfficeCLI) 🏠 📦 — OfficeCLI is the first and best Office suite purpose-built for AI agents to read, edit, and automate Word, Excel, and PowerPoint files. Free, open-source, single binary, no Office installation required.
- [**microsoft/markitdown**](https://github.com/microsoft/markitdown) 🐍 📦 — Python tool for converting files and office documents to Markdown.
- [**morluto/rea**](https://github.com/morluto/rea) 📦 — Reverse engineer anything with agents, from app behavior down to native binaries.
- [**PostHog/posthog**](https://github.com/PostHog/posthog) 🔌 🧠 📦 — PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.
- [**usestrix/strix**](https://github.com/usestrix/strix) 📦 — Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="trading-quant-agents"></a>
### 📈 Trading Agents, Quant & Finance MCPs

_Quantitative finance libraries, prediction-market & crypto agents, and financial MCP directories._

- [**dvictor357/gmgn-minicpm**](https://github.com/dvictor357/gmgn-minicpm) 🏠 📦 — Run MiniCPM5-1B on-device as a read-only GMGN crypto research agent — a local tool-calling bridge over gmgn-cli. No cloud LLM, no API cost.
- [**Finance MCP Servers**](https://mcpservers.org/category/finance) 🔌 — Directory of 1,200+ financial data, trading, and fintech MCP servers.
- [**goldmansachs/gs-quant**](https://github.com/goldmansachs/gs-quant) 📦 — gs-quant/gs_quant at master · goldmansachs/gs-quant.
- [**HKUDS/Vibe-Trading**](https://github.com/HKUDS/Vibe-Trading) 📦 — Vibe-Trading: Your Personal Trading Agent".
- [**linq-team/kalshi-agent**](https://github.com/linq-team/kalshi-agent) 📦 — A prediction market trading agent for Kalshi, accessible via iMessage. Built on Linq Blue and Claude.
- [**Unusual Whales API & MCP**](https://unusualwhales.com/public-api) 🔌 — Options flow, dark pool, and stock market data API with MCP server.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="trading-crypto-skills"></a>
### 🪙 Skills: Trading & On-Chain Wallets

_Installable agent skills for trading signals, backtesting, quantitative analysis, and agentic wallets._

- [**agentic-wallet (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/agentic-wallet) 🧩 — Installable agent skill `agentic-wallet` from `coinbase/agentic-wallet-skills` on skills.sh.
- [**authenticate-wallet (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/authenticate-wallet) 🧩 — Installable agent skill `authenticate-wallet` from `coinbase/agentic-wallet-skills` on skills.sh.
- [**backtesting-trading-strategies (jeremylongshore/tons-of-skills-marketplace)**](https://www.skills.sh/jeremylongshore/tons-of-skills-marketplace/backtesting-trading-strategies) 🧩 — Installable agent skill `backtesting-trading-strategies` from `jeremylongshore/tons-of-skills-marketplace` on skills.sh.
- [**binance-trading-signal (binance/binance-skills-hub)**](https://www.skills.sh/binance/binance-skills-hub/binance-trading-signal) 🧩 — Installable agent skill `binance-trading-signal` from `binance/binance-skills-hub` on skills.sh.
- [**fund (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/fund) 🧩 — Installable agent skill `fund` from `coinbase/agentic-wallet-skills` on skills.sh.
- [**llm-trading-agent-security (affaan-m/ecc)**](https://www.skills.sh/affaan-m/ecc/llm-trading-agent-security) 🧩 — Installable agent skill `llm-trading-agent-security` from `affaan-m/ecc` on skills.sh.
- [**monetize-service (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/monetize-service) 🧩 — Installable agent skill `monetize-service` from `coinbase/agentic-wallet-skills` on skills.sh.
- [**pay-for-service (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/pay-for-service) 🧩 — Installable agent skill `pay-for-service` from `coinbase/agentic-wallet-skills` on skills.sh.
- [**query-onchain-data (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/query-onchain-data) 🧩 — Installable agent skill `query-onchain-data` from `coinbase/agentic-wallet-skills` on skills.sh.
- [**search-for-service (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/search-for-service) 🧩 — Installable agent skill `search-for-service` from `coinbase/agentic-wallet-skills` on skills.sh.
- [**send-usdc (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/send-usdc) 🧩 — Installable agent skill `send-usdc` from `coinbase/agentic-wallet-skills` on skills.sh.
- [**trade (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/trade) 🧩 — Installable agent skill `trade` from `coinbase/agentic-wallet-skills` on skills.sh.
- [**trading-analysis (gracefullight/stock-checker)**](https://www.skills.sh/gracefullight/stock-checker/trading-analysis) 🧩 — Installable agent skill `trading-analysis` from `gracefullight/stock-checker` on skills.sh.
- [**trading-signal (binance/binance-skills-hub)**](https://www.skills.sh/binance/binance-skills-hub/trading-signal) 🧩 — Installable agent skill `trading-signal` from `binance/binance-skills-hub` on skills.sh.
- [**tradingview-quantitative (hypier/tradingview-quantitative-skills)**](https://www.skills.sh/hypier/tradingview-quantitative-skills/tradingview-quantitative) 🧩 — Installable agent skill `tradingview-quantitative` from `hypier/tradingview-quantitative-skills` on skills.sh.
- [**x402 (coinbase/agentic-wallet-skills)**](https://www.skills.sh/coinbase/agentic-wallet-skills/x402) 🧩 — Installable agent skill `x402` from `coinbase/agentic-wallet-skills` on skills.sh.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

Follow these steps to work with the collection locally, validate edits, or build downstream tools from `data/resources.json`.

### Prerequisites

- **Python 3.9+** (standard library only — zero third-party packages required)
- **Git** (optional: `jq` for ad-hoc CLI filtering)

### Installation

1. Clone the repository:
   ```sh
   git clone https://github.com/aswin402/awesome-agent-stack.git
   cd awesome-agent-stack
   ```
2. Verify the dataset and generated documentation:
   ```sh
   python3 scripts/generate_readme.py --check
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Usage

### Regenerating Documentation

After adding or updating entries in `data/resources.json`, run:

```sh
python3 scripts/generate_readme.py
```

This validates every URL, category, and tag, sorts entries alphabetically, and updates `README.md`, `docs/SCHEMA.md`, and `docs/ARCHITECTURE.md`.

### Querying `data/resources.json`

```sh
# Filter entries in the 'terminal-coding-agents' category with jq
jq '.items[] | select(.category == "terminal-coding-agents") | {name, url}' data/resources.json

# Find all entries tagged 'rust'
jq '.items[] | select(.tags | index("rust")) | .name' data/resources.json
```

_For the complete schema specification and programmatic integration examples, see [docs/SCHEMA.md](docs/SCHEMA.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)._

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ARCHITECTURE -->
## Architecture

```text
awesome-agent-stack/
├── data/resources.json            # Single source of truth (metadata, legend, categories, items)
├── scripts/generate_readme.py     # Zero-dependency validator + README/docs generator
├── docs/
│   ├── ARCHITECTURE.md            # System design, CI pipeline, programmatic consumption & troubleshooting
│   └── SCHEMA.md                  # Full JSON schema, category IDs, tag reference & validation rules
├── images/logo.svg                # Repository hero emblem
├── .github/
│   ├── ISSUE_TEMPLATE/            # Submit Resource & Dead Link issue templates
│   ├── PULL_REQUEST_TEMPLATE.md   # Contributor PR checklist
│   └── workflows/                 # PR validation (validate.yml) & weekly link checks (links.yml)
├── CONTRIBUTING.md                # Contribution guidelines
├── LICENSE                        # CC0 1.0 Universal
└── README.md                      # Auto-generated curated directory
```

```text
data/resources.json ──▶ scripts/generate_readme.py ──▶ README.md + docs/*.md ──▶ GitHub Actions CI
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Structured JSON dataset (`data/resources.json`) with automated generator
- [x] Automated PR schema/sync validation & weekly `lychee` dead-link checking
- [x] Complete `docs/SCHEMA.md` and `docs/ARCHITECTURE.md` documentation
- [ ] Searchable static web directory powered directly by `data/resources.json`
- [ ] Lightweight MCP server exposing curated search to AI coding agents

See the [open issues](https://github.com/aswin402/awesome-agent-stack/issues) for proposed additions and dead-link reports.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are what keep curated collections fresh and valuable. Any high-signal additions or dead-link fixes are **greatly appreciated** — please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b add/resource-name`)
3. Add your entry to `data/resources.json` and run `python3 scripts/generate_readme.py`
4. Verify everything passes (`python3 scripts/generate_readme.py --check`)
5. Commit your Changes (`git commit -m 'Add resource-name'`)
6. Push to the Branch (`git push origin add/resource-name`)
7. Open a Pull Request

### Top contributors:

<a href="https://github.com/aswin402/awesome-agent-stack/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=aswin402/awesome-agent-stack" alt="contrib.rocks image" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the **CC0 1.0 Universal** license. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Maintained by **[@aswin402](https://github.com/aswin402)**

Project Link: [https://github.com/aswin402/awesome-agent-stack](https://github.com/aswin402/awesome-agent-stack)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* Inspired by the visual legend & curation format of [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)
* README layout powered by [othneildrew/Best-README-Template](https://github.com/othneildrew/Best-README-Template)
* Link health checking powered by [lycheeverse/lychee](https://github.com/lycheeverse/lychee)
* Badges provided by [Shields.io](https://shields.io) and [Awesome](https://awesome.re)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[awesome-shield]: https://awesome.re/badge-flat2.svg
[awesome-url]: https://awesome.re
[contributors-shield]: https://img.shields.io/github/contributors/aswin402/awesome-agent-stack.svg?style=for-the-badge
[contributors-url]: https://github.com/aswin402/awesome-agent-stack/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/aswin402/awesome-agent-stack.svg?style=for-the-badge
[forks-url]: https://github.com/aswin402/awesome-agent-stack/network/members
[stars-shield]: https://img.shields.io/github/stars/aswin402/awesome-agent-stack.svg?style=for-the-badge
[stars-url]: https://github.com/aswin402/awesome-agent-stack/stargazers
[issues-shield]: https://img.shields.io/github/issues/aswin402/awesome-agent-stack.svg?style=for-the-badge
[issues-url]: https://github.com/aswin402/awesome-agent-stack/issues
[license-shield]: https://img.shields.io/github/license/aswin402/awesome-agent-stack.svg?style=for-the-badge
[license-url]: https://github.com/aswin402/awesome-agent-stack/blob/main/LICENSE
[json-shield]: https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white
[json-url]: https://www.json.org/
[python-shield]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
[gha-shield]: https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white
[gha-url]: https://github.com/features/actions
[md-shield]: https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white
[md-url]: https://www.markdownguide.org/
