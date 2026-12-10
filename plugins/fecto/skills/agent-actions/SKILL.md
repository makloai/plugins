---
name: agent-actions
description: "Use when the owner wants AI assistants (ChatGPT, Claude, Gemini, Perplexity, browser agents) to book, check times, ask for a quote or order on their site, not just find it, or when a work item says the site gives agents no way to act. Finds what the site already does, builds Fecto Actions for it (the site's own endpoint, Cal.com, Calendly, Acuity, its form, or a filled-in link), has Fecto test them in a mode that changes nothing, publishes them at fecto.ai/a/<domain>, and adds the lines that tell agents. Needs Fecto MCP; the site's repo helps."
---

# Let AI agents act on the site



## Start
This skill runs with the Fecto MCP server. Once it is connected and the owner has signed in, call `get_skill("agent-actions")` and follow the steps it returns: they are the current ones, and this copy carries only the outline.

Not connected yet: in Claude Code, `claude plugin marketplace add makloai/plugins && claude plugin install fecto@makloai`, then `/mcp` to sign in; in Codex, `codex plugin marketplace add makloai/plugins && codex plugin add fecto@makloai`, then `codex mcp login fecto`. Or open fecto.ai, check the site, and choose your agent.

## Never
- Never publish a write action without the owner's yes.
- Never let an endpoint act on an unsigned call, or do anything real when fecto-test is 1.
- Never take payment or card details in an action: return needs_person with the site's payment page.
- Never put secrets, API keys or customer data in action config, descriptions or replies.
- Never point an action at another business's site.
