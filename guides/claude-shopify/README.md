# Claude + Shopify: how to start

From my videos on Instagram [@liaichi.ai](https://www.instagram.com/liaichi.ai/), Facebook and YouTube (Liaichi AI).

This guide is about the method, not copy-paste prompts: how to connect Claude to a Shopify store, what Claude can and can't do with that connection, and how I'd work with it day to day. Everything here was checked on Shopify's and Anthropic's own pages in December 2026. Tools change fast, so check the links before you rely on a detail.

## 1. Pick your door

| You are | Use | Where |
|---|---|---|
| A store owner who chats with Claude | The **Shopify connector** for Claude, made by Shopify | claude.ai, the Claude app |
| A developer building themes, apps or custom code | The **Shopify AI Toolkit** (plugin, skill or Dev MCP server) | Claude Code |
| Someone who wants ready-made business routines | Anthropic's **Small Business** plugin, which works with Shopify | Claude |

Shopify also has its own assistant inside the admin, Sidekick. This guide is about Claude.

## 2. Connect Claude to your store

1. Open the [Shopify connector page](https://claude.com/connectors/shopify) and click **Add to Claude**, or find Shopify in the connectors list in Claude's settings.
2. Sign in to your store and approve the access Shopify asks for. Claude only works within the access you approve.
3. Ask a first question to check it works, for example: "What's my shop's name and how many products do I have?"

No store yet? You can still start: the connector can build a store preview from a description of what you sell.

Before you start, check that the connector is available on your Claude plan. Free users can add one custom connector ([Claude help](https://support.claude.com/en/articles/11175166)); for connectors from the directory, check in your own app.

## 3. What Claude can do with the connection

From the [connector listing](https://claude.com/connectors/shopify) (made by Shopify, listed April 2026) and [Shopify's guide to running a store with AI agents](https://www.shopify.com/blog/how-to-start-and-run-a-shopify-store-with-ai-agents):

| Job | What it looks like |
|---|---|
| Start a store | Describe what you sell, Claude creates the store and adds products |
| Catalog | Add and update products, collections and product images |
| Inventory | Check stock levels across locations, update them |
| Discounts | Create discount codes |
| Orders and customers | Review orders and customer details |
| Analytics | Ask about sales, orders, products, customers and fulfillment |

What stays in the Shopify admin ([Shopify Help Center](https://help.shopify.com/en/manual/ai-powered-tools/connecting-ai-tools/shopify-connector-for-claude)): refunds, cancellations, capturing payments, marking orders as paid, and settings like your plan, payments, taxes and domains. Analytics answers are read-only: Claude reads that data and doesn't change it.

## 4. The method

How I'd work with it:

1. **Read first.** Start by asking questions only. Give Claude permission to change things later, once you trust its answers.
2. **One question at a time.** Shopify itself recommends this for analytics: a single clear question gives a clear answer. Stacking five comparisons in one message is where answers get messy.
3. **Claude proposes, you approve.** For anything that changes the store (a price, a discount, a product), let Claude draft it, read it, then say yes.
4. **Check the numbers.** For a decision that matters, open the same report in your Shopify admin and compare.
5. **Turn a repeated question into a routine.** If you ask the same thing every Monday, save it as a skill (see section 7).

## 5. Questions to start with

Analytics (Shopify's own examples come first):

```
Show my total sales for the last 30 days, broken down by product.
```

```
Compare my average order value this month with last month.
```

```
Which products sold the most last week, and which ones didn't sell at all?
```

Catalog and operations:

```
Which products are running low on stock?
```

```
List my products that have no description or only one image.
```

```
Draft a 15% discount code for my winter collection. Show it to me before you create it.
```

## 6. Research your competitors

The Shopify connector only sees your store. For competitors, Claude uses the web:

- **Claude's web search**, built into Claude ([how to turn it on](https://support.claude.com/en/articles/10684626-enabling-and-using-web-search)). Ask it to compare prices, product ranges and how a competitor presents a product next to yours.
- **Firecrawl**, a verified connector for searching and extracting web pages ([listing](https://claude.com/connectors/firecrawl), sign-in required) when you need to read many pages.

Anything from the web can be wrong or out of date. Open the competitor's page yourself before you change a price because of it.

## 7. Plugins, skills and MCP servers worth knowing

| What | For | How to get it |
|---|---|---|
| Shopify connector | Store owners: run the store from a chat | [claude.com/connectors/shopify](https://claude.com/connectors/shopify) |
| Small Business plugin (Anthropic) | 43 ready-made routines like a Monday brief, restocking and a weekly marketing review ("what competitors changed"). Every routine starts in approval mode. Works with Shopify among 37 partner connectors | [claude.com/plugins/small-business](https://claude.com/plugins/small-business) |
| Shopify AI Toolkit (Shopify) | Developers: Shopify docs and API schemas, validating GraphQL and Liquid code, store tasks through Shopify CLI | In Claude Code: `claude plugin install shopify-ai-toolkit@claude-plugins-official` ([docs](https://shopify.dev/docs/api/ai-toolkit)) |
| `shopify` skill (Shopify) | The same toolkit as a skill, for tools without plugins | `npx skills add Shopify/shopify-ai-toolkit`, update with `npx skills update` |
| Shopify Dev MCP server | Developers who prefer MCP; runs locally, no sign-in | `claude mcp add --transport stdio shopify-dev-mcp -- npx -y @shopify/dev-mcp@latest` ([docs](https://shopify.dev/docs/api/ai-toolkit)) |
| Customer Accounts MCP and the catalog/cart endpoint | Developers building a shopping agent for a store's customers | [Shopify docs](https://shopify.dev/docs/apps/build/storefront-mcp/servers/customer-account) |
| claude-seo (`seo-ecommerce`, `seo-shopify`) | Product page SEO, product schema, a full crawl of a Shopify storefront | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| claude-blog | Blog posts for your store from the keywords you find | [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog) |

## 8. Stay safe

- Give the connector the smallest access that does the job, and only turn on write access when you need it.
- Read what a plugin or skill does before you install it. Community skills can be great, but anyone can publish one. The official ones above come from Shopify and Anthropic.
- The Shopify AI Toolkit's [README](https://github.com/Shopify/shopify-ai-toolkit) explains what usage data it sends and how to opt out. Read it if you care about privacy.
- Never paste passwords, API keys or customers' personal data into a chat.

## Links

- Shopify connector for Claude: https://claude.com/connectors/shopify
- Shopify Help Center, the connector: https://help.shopify.com/en/manual/ai-powered-tools/connecting-ai-tools/shopify-connector-for-claude
- Shopify, running a store with AI agents: https://www.shopify.com/blog/how-to-start-and-run-a-shopify-store-with-ai-agents
- Shopify AI Toolkit: https://shopify.dev/docs/api/ai-toolkit
- Claude for Small Business: https://claude.com/plugins/small-business
