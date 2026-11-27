# Awesome Agent Stack — Data Schema

This document specifies the structure and validation rules enforced on [`data/resources.json`](../data/resources.json) by [`scripts/generate_readme.py`](../scripts/generate_readme.py).

## Top-Level Structure

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `title` | `string` | Yes | Human-readable collection title rendered in the hero block. |
| `repo_name` | `string` | Yes | GitHub repository slug. |
| `github_user` | `string` | Yes | GitHub owner username used for shields and links. |
| `tagline` | `string` | Yes | One-sentence summary of the collection. |
| `about` | `string` | Yes | Markdown overview rendered under **About The Project**. |
| `legend` | `LegendEntry[]` | Yes | Ordered list of inline tag definitions (`key`, `emoji`, `label`). |
| `categories` | `Category[]` | Yes | Ordered list of category definitions (`id`, `title`, `emoji`, `description`). |
| `items` | `ResourceItem[]` | Yes | All curated resources in this collection. |
| `sister_repos` | `[string, string][]` | No | Related repositories shown under **Related Collections**. |

## Resource Item Fields

| Field | Type | Required | Rules |
| :--- | :--- | :---: | :--- |
| `name` | `string` | Yes | Concise display name (or `owner/repo` for GitHub repositories). |
| `url` | `string` | Yes | Valid `http://` or `https://` URL, unique across the collection, no tracking params (`utm_*`, `srsltid`, etc.). |
| `description` | `string` | Yes | Single-sentence factual description without promotional hype or invite links. |
| `category` | `string` | Yes | Must match one of the `Category ID` values listed below. |
| `tags` | `string[]` | No | Zero or more keys from the **Allowed Tags** table below. |

### Example Entry

```json
{
  "name": "adolfousier/opencrabs",
  "url": "https://github.com/adolfousier/opencrabs",
  "description": "The all-in-one AI agent living in your terminal. Build landing, mobile apps, backends, manages files, deep research, schedule tasks and events. Self-improving, self-healing, fully autonomous. TUI, CLI and Daemon. Connect to your favorite channels.",
  "category": "terminal-coding-agents",
  "tags": [
    "oss"
  ]
}
```

## Allowed Categories

| Category ID | Emoji | Title | Current Count |
| :--- | :---: | :--- | ---: |
| `terminal-coding-agents` | 💻 | Terminal Coding Agents & IDEs | 21 |
| `multi-agent-orchestration` | 🕸️ | Multi-Agent Orchestrators & Fleets | 18 |
| `opencode-ecosystem` | 🧩 | OpenCode Plugins & Extensions | 9 |
| `spec-driven-workflows` | 📋 | Spec-Driven Dev & Task Planning | 7 |
| `agent-frameworks-os` | 🏗️ | Agent Frameworks, OS & Assistants | 22 |
| `mcp-directories-sdks` | 🧭 | MCP: Directories, SDKs & Gateways | 7 |
| `mcp-code-memory` | 🔌 | MCP: Code Intelligence, Files & Memory | 11 |
| `mcp-web-browser-search` | 🌐 | MCP: Web, Browser & Search | 7 |
| `mcp-productivity-design` | 🧰 | MCP: Docs, Slack & Design | 5 |
| `skills-registries` | 🗂️ | Skills: Directories & Registries | 6 |
| `skills-coding-engineering` | 🛠️ | Skills: Coding, Planning & Workflows | 19 |
| `skills-writing-research-plugins` | ✍️ | Skills: Research, Writing & Plugins | 10 |
| `skills-prompts-security` | 🔐 | Skills: Optimization, Prompts & Security | 6 |
| `agent-memory-stores` | 🧠 | Memory: Agent Memory Stores & Brains | 19 |
| `knowledge-graphs-rag` | 🔗 | Memory: Knowledge Graphs & RAG | 13 |
| `token-compression-analytics` | 📉 | Context Compression & Token Analytics | 9 |
| `code-intelligence` | 🔎 | Code Intelligence, Semantic Grep & Review | 15 |
| `agent-browsers` | 🌍 | Agent-Native & Headless Browsers | 13 |
| `crawlers-scraping-search` | 🕷️ | Web Crawlers, Scrapers & Transcripts | 12 |
| `sandboxes-eval-infra` | 🛡️ | Sandboxes, Routing, Evals & Guardrails | 14 |
| `local-inference-research` | ⚡ | Local Inference, Kernels & Research | 24 |
| `open-models-ollama` | 🤗 | Open-Weight Models (Hugging Face & Ollama) | 23 |
| `ai-playgrounds-chat` | 💬 | AI Chat & Model Playgrounds | 11 |
| `vector-graph-search` | 🗄️ | Vector, Graph & Embedded Databases | 13 |
| `agent-dev-doc-tools` | 📄 | Document, AST & Security Tooling | 8 |
| `trading-quant-agents` | 📈 | Trading Agents, Quant & Finance MCPs | 6 |
| `trading-crypto-skills` | 🪙 | Skills: Trading & On-Chain Wallets | 16 |

## Allowed Tags (`legend`)

| Key | Badge | Meaning |
| :--- | :---: | :--- |
| `rust` | 🦀 | Rust |
| `python` | 🐍 | Python |
| `ts` | 📇 | TypeScript / JavaScript |
| `c` | ⚡ | C / C++ |
| `mcp` | 🔌 | MCP server / SDK |
| `skill` | 🧩 | Agent skill / plugin |
| `local` | 🏠 | Local-first / self-hosted |
| `memory` | 🧠 | Memory / context / graph |
| `browser` | 🌐 | Browser / web crawling |
| `oss` | 📦 | Open source repository |

## Automated Validation Rules

Running `python3 scripts/generate_readme.py --check` verifies:

1. All required top-level and per-item fields are present and non-empty.
2. Every `url` uses `http`/`https` with a valid host and zero forbidden tracking query parameters (`utm_*`, `srsltid`, `login-source`, etc.).
3. No duplicate URLs exist (normalized by lowercase host, trimmed trailing slash, and query string).
4. Every `category` exists in `categories` and every tag in `tags` exists in `legend`.
5. `README.md`, `docs/SCHEMA.md`, and `docs/ARCHITECTURE.md` match the exact output generated from `data/resources.json`.
