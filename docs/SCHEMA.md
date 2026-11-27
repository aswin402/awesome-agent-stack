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
  "category": "coding-agents-harnesses",
  "tags": [
    "oss"
  ]
}
```

## Allowed Categories

| Category ID | Emoji | Title | Current Count |
| :--- | :---: | :--- | ---: |
| `coding-agents-harnesses` | 🤖 | Coding Agents & Harnesses | 77 |
| `mcp-servers-sdks` | 🔌 | MCP Servers, SDKs & Directories | 30 |
| `agent-skills` | 🧩 | Agent Skills, Plugins & Prompting | 41 |
| `memory-context-tokens` | 🧠 | Memory, Context & Token Optimization | 41 |
| `code-intelligence` | 🕸️ | Code Intelligence & Code Graphs | 15 |
| `browsers-scraping` | 🌐 | Agent Browsers, Crawlers & Scraping | 25 |
| `sandboxes-eval-infra` | 🛡️ | Sandboxes, Routing & Eval Infra | 14 |
| `local-inference-research` | ⚡ | Local Inference, Kernels & Research | 24 |
| `models-playgrounds` | 🤗 | Open Models & Playgrounds | 34 |
| `vector-graph-search` | 🔍 | Vector, Graph & Search Infrastructure | 13 |
| `agent-dev-doc-tools` | 📄 | Document & Dev Tooling for Agents | 8 |
| `trading-quant-agents` | 📈 | Trading, Finance & On-Chain Agents | 22 |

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
