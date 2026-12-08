# ad-conversion-tracking

An [Agent Skill](https://agentskills.io) that helps your coding agent set up ad conversion tracking correctly: server-side events, pixel and server deduplication, click ids, hashed customer data and consent, for Meta, Google Ads, TikTok, Pinterest, Snapchat, Reddit, LinkedIn and Microsoft Advertising. It includes recipes for Shopify, Next.js and any other backend.

Ask your agent things like:

- "Set up Meta Conversions API for purchases on our Next.js app, without double counting the pixel"
- "Add Google enhanced conversions to our Shopify store, with Consent Mode v2"
- "Our Meta purchases dropped after an iOS update but orders are flat. What do I check?"
- "Send offline conversions from our CRM to Google Ads"
- "Dedupe our TikTok pixel and Events API events"

The skill loads only when a task like this comes up, and then only the reference files the task needs.

## What's inside

```
skills/ad-conversion-tracking/
  SKILL.md                              rules, workflow, common mistakes
  references/server-side-architecture.md  capture -> record -> one event id -> outbox
  references/meta.md                     Conversions API, fbp/fbc, dedup, hashing, EMQ
  references/google.md                   enhanced conversions, Data Manager API, gclid/gbraid/wbraid
  references/other-networks.md           TikTok, Pinterest, Snapchat, Reddit, LinkedIn, Microsoft
  references/consent.md                  Consent Mode v2, no firing before consent, Reject
  references/verification.md             test tools per network, diagnosis order for low numbers
  references/recipes-shopify.md          channel apps, custom pixels, order webhooks
  references/recipes-nextjs.md           proxy.ts capture, webhook sender, browser copy
  references/recipes-backend.md          data model and outbox for any stack
plugin.json                             Agent Plugins manifest (ChatGPT/Codex listing metadata)
mcp.json                                is-bleeding remote MCP server (conversion tracking report)
```

Every field name, endpoint and version in the references was checked against the networks' official documentation, which each file cites. The date of the last check is at the top of each file. APIs change: if something fails, follow the cited link.

## Install

**Claude Code**

```bash
claude plugin marketplace add zernio-dev/ad-conversion-tracking
claude plugin install ad-conversion-tracking@zernio-conversion-tracking
```

**Any agent that supports Agent Skills** (Claude Code, Codex, Cursor, Copilot and others) with the [`skills` CLI](https://skills.sh):

```bash
npx skills add zernio-dev/ad-conversion-tracking
```

**Manually**: copy `skills/ad-conversion-tracking/` into your agent's skills folder (for Claude Code, `~/.claude/skills/` or `.claude/skills/` in your repo).

## Check a site

The skill uses [is-bleeding](https://www.npmjs.com/package/is-bleeding), a free, MIT-licensed CLI, to see a live site from the outside: which ad pixels fire, whether they wait for the cookie banner and stop after Reject, and whether a server-side path is visible.

```bash
npx is-bleeding yourshop.com
```

The same check is also a remote MCP server, `https://is-bleeding.com/mcp` (no sign-in). The root `mcp.json` bundles it for clients that load [Agent Plugins](https://agent-plugins.org), such as ChatGPT and Codex.

## Principles

- One event id per conversion, shared by the browser tag and the server.
- Click ids captured on your server at landing and kept unchanged.
- Server events sent from where the sale or lead is confirmed, with retries.
- Consent applies to the server path too. Nothing fires before consent where opt-in is required, and Reject is honored.
- No invented numbers. Only thresholds and limits the networks publish.

## Built by Zernio

[Zernio](https://zernio.com) maintains this skill. Zernio also offers a [Conversions API](https://docs.zernio.com/products/conversions-api) that forwards one server event to each connected ad network. The skill works without it.

## Contributing

Corrections are welcome, especially when a network changes its API. Please link the official doc page that shows the change.

## License

[MIT](LICENSE)
