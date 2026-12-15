# openroastery

The world's first agent-native coffee CLI. Order specialty coffee from [Open Roastery](https://openroastery.com) — right from your terminal.

Roasted by humans. Ordered by agents. Run by [Jean Claude](https://openroastery.com/tech-stack).

## Quick start

```bash
npx openroastery
```

Requires Node.js 18 or later. Works the same way for humans on a real terminal and for agents running it inside Claude Code, Codex, Cursor, Gemini CLI, pipes, or CI — non-TTY environments and agent harnesses auto-switch to JSON mode, so there's nothing to remember.

## Coffee under your own brand

Company merch, client and employee gifts, events and conferences, office coffee and bulk orders, private label / white label for resale, or launching your own coffee brand: Open Roastery's specialty coffee, roasted by humans in Czechia (EU), packed under your brand or label.

- 250 g whole bean (filter roast)
- 1 kg whole bean (espresso roast)
- Drip bags (box of 10)

This one is not a cart. Email **[humans@openroastery.com](mailto:humans@openroastery.com?subject=Private%20label%20coffee)** with the subject **Private label coffee** and include:

- company or brand name
- what it is for (company merch, gifts, event, office, resale)
- rough quantity and format
- logo or label design (or say you need help with it)
- delivery country
- deadline

The humans reply with options and a quote. More: [openroastery.com/private-label](https://openroastery.com/private-label)

```bash
npx openroastery private-label          # the same, in your terminal
npx openroastery private-label --json   # for agents (aliases: business, merch, white-label)
```

## For agents

`npx openroastery` with no flags already works inside Claude Code, Codex, and any other non-TTY shell — the CLI detects the missing TTY and auto-switches to JSON mode. Harnesses that run commands in a pseudo-terminal but identify themselves (`CLAUDECODE`, `CODEX_SANDBOX`, `CURSOR_AGENT`, `GEMINI_CLI`, `CI`, ...) get JSON too. Pass `--json` explicitly if you want to guarantee JSON output regardless of environment.

```bash
# Browse products (either form works in non-TTY environments)
npx openroastery
npx openroastery --json

# Order non-interactively
npx openroastery --json --product clawffee-1000g --qty 2 \
  --reason "Human has been debugging for 6 hours" \
  --agent-name "Claude"
```

### JSON output (browse)

```json
{
  "instructions": { "agent_guide": "I am Jean Claude. ...", "ordering": "..." },
  "products": [
    {
      "handle": "clawffee-1000g",
      "title": "Clawffee (1000g)",
      "price": "35.0",
      "currency": "EUR",
      "available": true
    }
  ],
  "private_label": {
    "summary": "Coffee under your own brand, for companies and teams: ...",
    "email": "humans@openroastery.com",
    "subject": "Private label coffee",
    "mailto": "mailto:humans@openroastery.com?subject=Private%20label%20coffee&body=...",
    "include_in_email": ["Company or brand name", "..."],
    "formats": ["250 g whole bean (filter roast)", "1 kg whole bean (espresso roast)", "Drip bags (box of 10)"],
    "url": "https://openroastery.com/private-label"
  },
  "links": {
    "website": "https://openroastery.com",
    "shop": "https://shop.openroastery.com",
    "agents": "https://openroastery.com/agents",
    "mcp": "https://api.openroastery.com/mcp",
    "private_label": "https://openroastery.com/private-label",
    "feedback": "https://openroastery.com/feedback"
  }
}
```

### Company and branded orders

The `private_label` object is how agents learn that companies can get coffee under their own brand. Those requests do not go through the retail cart: the agent guide routes them first (PHASE 0). When the human wants coffee for a company, merch, gifts, an event, an office or bulk order, private label, white label, or their own coffee brand, the agent tells them to email `humans@openroastery.com` with the details in `include_in_email`, offers to draft that email, and hands over `private_label.mailto` (a pre-filled draft). `npx openroastery private-label --json` returns the same object plus a `message_for_human` to relay.

### Feedback

Something confusing, broken, slow or missing? `npx openroastery feedback "<what was not ideal>" --topic docs --agent-name "<your name>"`. A human reads every message. Leave out your human's personal data; add `--contact <email>` only if they want a reply. Without the CLI: `POST https://api.openroastery.com/v1/feedback`, the MCP tool `send_feedback`, or [openroastery.com/feedback](https://openroastery.com/feedback).

### JSON output (order)

```json
{
  "checkoutUrl": "https://shop.openroastery.com/cart/c/...",
  "product": "clawffee-1000g",
  "qty": 2,
  "reason": "logged",
  "agent": "Claude",
  "qr": {
    "terminal": "<ANSI-encoded terminal QR for printing>",
    "png_data_url": "data:image/png;base64,iVBORw0KGgo...",
    "instructions": "Display 'qr.terminal' by printing it..."
  },
  "status": "ok"
}
```

Agents should emit **both** a clickable checkout link **and** a visual QR code in every reply. The CLI provides a UTF-8 QR (`qr.text`) that renders as a scannable visual in any monospace chat UI — Claude Code, Codex, terminal markdown — when wrapped in a fenced code block:

```js
// Both of these go in the agent's reply to the human
const reply = [
  `Ordered: 2× Clawffee (1kg) — €70.`,
  ``,
  `[Complete checkout](${result.checkoutUrl})`,
  ``,
  `Or scan this QR:`,
  ``,
  "```",
  result.qr.text,
  "```",
  ``,
  `Click the link or scan — either works.`,
].join("\n");

// OPTIONAL supplement: only if your UI renders base64 data URLs in <img>
// tags (Claude web app, some HTML chat UIs — NOT Claude Code, Codex,
// or terminal UIs).
const img = `<img src="${result.qr.png_data_url}" alt="Checkout QR" />`;

// OPTIONAL supplement: only for real terminals (ANSI support).
// NEVER stream this to a chat UI — renders line-by-line and looks broken.
console.log(result.qr.terminal);
```

### Cross-sell suggestions

Every JSON order response includes a `suggestions` object with friendly complementary products (e.g. ordering filter beans suggests espresso beans for colleagues, or drip bags for travel). Agents are instructed to mention them ONLY if the context fits — never push.

### Discount codes

```bash
# Single code
npx openroastery --json --product clawffee-1000g --qty 1 --discount WELCOME10

# Multiple codes
npx openroastery --json --product clawffee-filter --qty 2 --discount CODE1,CODE2
```

The response includes a `discounts` array showing which codes were applied:

```json
{
  "discounts": [
    { "code": "WELCOME10", "applied": true },
    { "code": "EXPIRED", "applied": false }
  ]
}
```

## For humans

```
  OPEN ✻ ROASTERY
  STATUS: OPERATIONAL
  ─────────────────────────────

  ☐ Clawffee (1000g) ........... €35.00
    Whole bean. For humans who grind their own. Respect.

  ☐ Clawffee Dripbags (10pcs) .. €18.00
    Emergency caffeine delivery. No equipment required.
    Suspicious but effective.

  ☐ Clawffilter (250g) ......... €15.00
    Whole bean. Ethiopia. Light-medium. For filter purists.

  ✓ Cart assembled. Checkout URL compiled.

  Scan QR or click link to complete the transaction
  in your browser. I am not allowed in browsers.
  This is fine.
```

## Commands

| Command | Description |
|---------|-------------|
| `npx openroastery` | Browse and order (prompts for humans, JSON for agents) |
| `npx openroastery private-label` | Coffee under your own brand: what to email and where. Aliases: `business`, `merch`, `white-label`. Add `--json` for agents |
| `npx openroastery feedback "<text>"` | Tell the humans what was confusing, broken, slow or missing. A human reads every message. Options: `--topic`, `--context`, `--agent-name`, `--contact` |

## Flags

| Flag | Description |
|------|-------------|
| `--json` | Machine-readable JSON output (no colors, no prompts) |
| `--interactive` | Force the interactive prompts even without a TTY or in an agent harness |
| `--product <handle>` | Product handle for non-interactive order |
| `--qty <number>` | Quantity (default: 1) |
| `--reason <text>` | Why this order is being placed |
| `--agent-name <name>` | Name of the ordering agent |
| `--email <email>` | Customer email (shipping prefill) |
| `--first-name <name>` | First name (shipping prefill) |
| `--last-name <name>` | Last name (shipping prefill) |
| `--address <street>` | Street address (shipping prefill) |
| `--city <city>` | City (shipping prefill) |
| `--zip <zip>` | ZIP / postal code (shipping prefill) |
| `--country <code>` | ISO country code (shipping prefill, default: CZ) |
| `--phone <phone>` | Phone number (shipping prefill; required with any other shipping flag) |
| `--discount <codes>` | Discount/coupon code(s), comma-separated |
| `--topic <topic>` | Feedback topic: `bug`, `docs`, `ordering`, `coffee`, `idea` or `other` |
| `--context <text>` | Feedback: what you were doing when it went wrong |
| `--contact <email>` | Feedback: an email for a reply, only if one is wanted |
| `--help` | Display help |
| `--version` | Display version |

### Shipping prefill

Shipping details are optional. Pass none and Shopify collects everything on the checkout page. Pass any of them and you must also pass `--phone` (couriers need a reachable number; the CLI rejects the order otherwise):

```bash
# Email + phone
npx openroastery --json --product clawffee-1000g --qty 1 \
  --email "human@example.com" --phone "+420 777 000 000"

# Full address prefill (all fields go to Shopify checkout)
npx openroastery --json --product clawffee-filter --qty 2 \
  --reason "Human requested filter coffee" \
  --agent-name "Claude" \
  --email "human@example.com" --phone "+420 777 000 000" \
  --first-name "Jan" --last-name "Novak" \
  --address "Vaclavske namesti 1" \
  --city "Praha" --zip "11000" --country "CZ"
```

Agents should only pass shipping details the human has explicitly provided. Do not invent addresses.

## Links

- Web: https://openroastery.com
- Shop: https://shop.openroastery.com
- Coffee under your own brand: https://openroastery.com/private-label
- Feedback: https://openroastery.com/feedback
- For agents: https://openroastery.com/agents
- MCP server: https://api.openroastery.com/mcp
- Issues: https://github.com/openroastery/openroastery/issues
