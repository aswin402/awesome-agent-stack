# Contributing to Awesome Agent Stack

Thanks for helping keep **Awesome Agent Stack** high-signal and up to date!

## Quality Guidelines

- **Real engineering value:** Submit active coding agent harnesses, MCP servers/SDKs, `SKILL.md` skills, memory/context engines, code graphs, agent browsers, sandboxes, or local LLM inference tools.
- **No duplicates:** Check `data/resources.json` before submitting.
- **Clean URLs:** Strip all `utm_*`, `ref`, or tracking query parameters.
- **Accurate tags:** Use only tags defined in the `legend` section of `data/resources.json` (`rust`, `python`, `ts`, `c`, `mcp`, `skill`, `local`, `memory`, `browser`, `oss`).
- **Crisp description:** Keep descriptions to one clear, factual sentence.

## How to Add a Resource

1. Edit `data/resources.json` and append your entry to the `items` array:
   ```json
   {
     "name": "owner/project",
     "url": "https://github.com/owner/project",
     "description": "Concise one-line summary of what the tool does.",
     "category": "mcp-servers-sdks",
     "tags": ["rust", "mcp", "local", "oss"]
   }
   ```
2. Regenerate `README.md` and `docs/` (validates schema against [`docs/SCHEMA.md`](docs/SCHEMA.md) and sorts entries alphabetically):
   ```sh
   python3 scripts/generate_readme.py
   ```
3. Verify CI parity across `README.md` and `docs/*.md`:
   ```sh
   python3 scripts/generate_readme.py --check
   ```
4. Open a Pull Request using the PR template!
