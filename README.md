# makloai plugins

makloai's marketplace of plugins for Claude Code and Codex. Fecto is an SEO, AEO and GEO agent skill: it checks how Google and AI assistants (ChatGPT, Claude, Perplexity) read a site, makes the fixes as pull requests, and is paid only when the result shows up.

| Plugin | What it does |
| --- | --- |
| [fecto](plugins/fecto) | Fix your website for a result you pay for only when Fecto's published checks prove it on the live site. |

## Install

Claude Code:

```
claude plugin marketplace add makloai/plugins
claude plugin install fecto@makloai
```

Codex:

```
codex plugin marketplace add makloai/plugins
codex plugin add fecto@makloai
```

Any agent that reads the open Agent Skills format (Cursor, Gemini CLI, Copilot, OpenCode and others), skills only:

```
npx skills add makloai/plugins
```

Most Fecto skills also need the Fecto MCP server: `https://fecto.ai/api/mcp`.

Each plugin's README covers its setup after install.

## Layout

```
.claude-plugin/marketplace.json   the marketplace: one entry per plugin
plugins/<name>/                   one plugin each
  .claude-plugin/plugin.json
  skills/, .mcp.json, README.md, ...
```

To add a plugin, create `plugins/<name>/` with its own `.claude-plugin/plugin.json`, add an entry with `"source": "./plugins/<name>"` to `.claude-plugin/marketplace.json`, and check with:

```
claude plugin validate --strict .
```
