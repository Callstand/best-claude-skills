# Setup facts: connecting Callstand

Checked on 2026-12-18 against callstand.com's live skill and guide pages and the Callstand server code. Every repo in this org takes install steps from this file only. Anything marked **UNCONFIRMED** must not be published until it's checked.

## The connector

- **MCP server URL:** `https://callstand.com/mcp` (remote, streamable HTTP, sign-in with OAuth).
- **Account:** sign-in creates a free Callstand account if you don't have one.

## Claude (claude.ai and the desktop app)

1. Open **Settings → Connectors → Add custom connector** and paste `https://callstand.com/mcp`.
2. Click **Connect**, then create your free Callstand account or sign in on the page that opens.
3. Ask, for example: "Use the Callstand Hook Examples skill to write 8 hooks for my video about …".

Source: the "Use it inside your AI" block on every callstand.com/skills/<handle> page.

## Claude Code

Run this once in your terminal, then type `/mcp` inside Claude Code and sign in to Callstand:

```bash
claude mcp add --transport http callstand https://callstand.com/mcp
```

Source: callstand.com/guides/how-to-install-skills-in-claude-code and callstand.com/guides/how-to-add-mcp-server-to-claude.

## ChatGPT (web)

1. Open **Plugins**, select **+**, then **Add custom MCP server**, and enter `https://callstand.com/mcp`. Older accounts may show **Settings → Apps** or **Connectors** instead.
2. Choose **OAuth**, accept the risk notice, select **Create**, and sign in or create your free Callstand account.
3. In a new chat, type `@` and pick Callstand.

Source: callstand.com/skills/<handle> pages. **UNCONFIRMED:** the exact ChatGPT menu names change often and vary by plan. They weren't checked inside ChatGPT in this run.

## Also documented on callstand.com (not needed for the Claude repos)

- Codex: add `[mcp_servers.callstand]` with `url = "https://callstand.com/mcp"` to `~/.codex/config.toml`, then run `codex mcp login callstand`.
- Cursor: `{ "mcpServers": { "callstand": { "url": "https://callstand.com/mcp" } } }` in `.cursor/mcp.json`.
- Gemini CLI: `{ "mcpServers": { "callstand": { "httpUrl": "https://callstand.com/mcp" } } }` in `~/.gemini/settings.json`, then `/mcp auth callstand`.

## Pricing and credits

- **Free skills** (open-source, loaded with `get_skill`) cost nothing. `find_skills` and `get_skill` keep working with zero credits.
- **Callstand skills** cost **$0.50 per run** (strategize, draft or critique), paid from prepaid credits. 100 credits = $1.00.
- **Free credits on sign-up.** The skill pages say "Free credits when you sign up." The sign-in page code says "500 free credits to start, no card needed". **UNCONFIRMED** whether 500 is still the live amount, so public copy says "free credits on sign-up" without a number.
- **Buying credits:** at https://callstand.com/dashboard#credits (Stripe checkout). Packs: $10 = 1,000 credits, $25 = 2,500, $50 = 5,000, or a custom amount from $5 to $2,000. Card processing (about 4% + $0.30) is added to the charge.
- **When credits run out**, a paid call returns `error: "Insufficient credits."` with a `top_up_url` (currently https://callstand.com/dashboard#credits). Show that link to the user.

## Connector tools (schemas as served on 2026-12-18)

| Tool | Required fields | Optional fields | Returns |
|---|---|---|---|
| `list_my_experts` | none | none | Callstands this account can use, with `prices_usd` per verb and `your_access` |
| `find_skills` | none (`task` empty = browse all) | `task`, `limit` (1 to 20, default 8) | Results typed `free_skill` or `expert_callstand`, each with handle, name, description, price and how to use it |
| `get_skill` | `handle` | none | A free skill's full SKILL.md with author, license and source. Free. |
| `strategize` | `capability`, `business`, `goal` | `offer`, `audience`, `past_results`, `constraints` (object), `max_price` | A prioritized plan |
| `draft` | `capability`, `business`, `goal` | `artifact`, `offer`, `audience`, `past_results`, `constraints` (object), `max_price` | A finished deliverable |
| `critique` | `capability`, `business`, `artifact` | `goal`, `offer`, `audience`, `constraints` (object), `max_price` | What to fix, what's fine, what to skip |
| `check_balance` | none | none | `credits`, `usd_value`, `top_up_at` |

Response from strategize, draft and critique (server code): `status`, `actions` (numbered steps), `deliverable`, `skip`, `message`, `price_charged_usd`, `credits_remaining`.

- `status: "needs_input"` comes back with `needs: [{field, description}]` when a required field is missing. Ask the user for those fields and retry. No credits are charged.
- `max_price` (USD) rejects the call free of charge if the price is higher.
- A Callstand the account can't access returns a message to request access at callstand.com/p/<handle>.

## Field mapping for connector skills

All verbs share the same fields, so a connector skill puts the user's facts into them:

- `capability`: the skill handle, e.g. `cover-letter-examples`
- `business`: who the user is or what they do (for career skills: their role and background)
- `goal`: the outcome they want (e.g. "get an interview for the Senior PM role at …")
- `audience`: who will read the result (hiring manager, viewers, buyers)
- `offer`: the specific thing being pushed (the job, the product, the video)
- `past_results`: extra real context (job description, past results, stories)
- `constraints`: limits such as length, tone or deadline
- `artifact`: the user's existing draft (required for critique)
