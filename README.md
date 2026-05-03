# FB-marketing-agent-

# Pickld Meta Ads Agent

A Claude Code agent that runs Meta (Facebook/Instagram) ads for an Australian Shopify pickleball store. Uses Meta's official Ads MCP server (released April 2026) — direct OAuth, no third-party SaaS.

## What you need

- A Meta Business account with admin access to a Meta ad account
- (Optional) A Shopify store with the Facebook & Instagram Sales Channel enabled
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) installed

## Setup (10 minutes, one-time)

**1. Clone the repo**
\`\`\`bash
git clone https://github.com/<your-username>/pickld-meta-ads-agent.git
cd pickld-meta-ads-agent
\`\`\`

**2. Add the MCP servers**
\`\`\`bash
claude mcp add --transport http meta-ads https://mcp.facebook.com/ads
claude mcp add --transport http shopify https://mcp.shopify.com/admin
\`\`\`

**3. Launch Claude Code from the repo folder**
\`\`\`bash
claude
\`\`\`

On first run, a browser window opens for each MCP. Sign in with **your own** Meta Business and Shopify accounts. Tokens are stored on your machine — they never touch this repo.

**4. Verify**

In Claude Code, type:
\`\`\`
/mcp
\`\`\`
Both servers should show **connected**. Then ask Claude:
> List my Meta ad accounts and their currencies.

If you see your account, you're done.

## Daily use

From inside the repo folder, run \`claude\` and use:

- \`/weekly-review\` — full 7-day performance audit
- \`/pause-fatigued\` — find and propose pausing tired creatives
- \`/launch\` — guided campaign launch with approval gates

Or just ask in plain English:
- *"Pull the last 14 days of campaign performance, sorted by ROAS."*
- *"Which paddle SKU is converting best from Meta this month?"*
- *"Audit the catalog — any out-of-stock products still active?"*

## What's in the repo

| File | What it does |
|------|--------------|
| \`CLAUDE.md\` | Project context Claude loads every session — brand, products, audience, guardrails |
| \`.mcp.json\` | MCP server config (Meta + Shopify) |
| \`docs/strategy.md\` | The advertising playbook |
| \`docs/tracking-checklist.md\` | Pixel + CAPI + catalog verification routine |
| \`.claude/skills/\` | Workflows: weekly review, fatigue audit, launch, catalog health |
| \`.claude/commands/\` | Slash commands |

## Adapting this for a different store

This agent is built for Pickld specifically. To use it for another store:

1. Edit \`CLAUDE.md\` — replace brand name, products, brands, audience, AOV, currency, geographic targeting
2. Edit \`docs/strategy.md\` — update price bands, seasonal calendar, creative principles
3. The skills in \`.claude/skills/\` are mostly portable — they only reference brand-specific details where called out

## Safety

- The agent **never launches campaigns live** — always created paused for human review in Ads Manager
- Budget changes >20% in one go require explicit approval
- Pauses on ad sets with >$500/7d spend require explicit approval
- All decisions are made in chat before execution

## Troubleshooting

| Problem | Fix |
|---------|-----|
| MCP shows "disconnected" | Re-run \`claude mcp add ...\` and re-authenticate |
| "Connector disabled" on Meta MCP | Meta's beta rollout is gradual — fall back to \`https://mcp.pipeboard.co/meta-ads-mcp\` (free tier available) |
| "Account is restricted" | Issue in Meta Business Manager (payment/policy) — fix at source, not in the agent |
| Agent suggests something off | Tell it. Decisions get saved to memory and it stops doing it. |

## License

MIT. Adapt freely.
