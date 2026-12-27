# Claude for SEO: Search Console, Composio and 2 skills

From my Short on Instagram [@liaichi.ai](https://www.instagram.com/liaichi.ai/), Facebook and YouTube (Liaichi AI).

My site went from 0 to 65,000 impressions on Google in 3 months (Google Search Console, Web, late Oct to late Dec 2026). I do the SEO work with Claude. Claude points me to where the work is and makes it faster. The SEO work itself is still mine.

## Is Composio free?

Yes. The Free plan is $0, with no credit card, and gives you 10,000 tool calls a month ([composio.dev/pricing](https://composio.dev/pricing)). One tool call is one action, for example reading one Search Console report.

## Connect Claude to Search Console

1. Make a free account on [Composio](https://composio.dev) and connect your Google Search Console there.
2. Add Composio to Claude as a custom connector. On the free Claude plan you get **one** custom connector ([Claude help](https://support.claude.com/en/articles/11175166)), so this is the one.
3. Ask Claude about your site.

## The 3 questions I ask Claude

```
Which of my pages have a lot of impressions but few clicks?
```

```
Which keywords am I on page 2 for (position 11 to 20)?
```

```
Which pages are dropping this month?
```

Then fix what it finds, one page at a time. A low CTR (people see you on Google but don't click) usually means the title and the description need work.

## The 2 SEO skills I use

Both are free and run in Claude Code. Each link goes to the original author.

| What I use it for | Skill | Source |
|---|---|---|
| Audit the whole site: reads the pages, finds what's missing (titles, schema, speed, links) | claude-seo | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| Write a blog post from the topic and the keywords I found in Search Console | claude-blog | [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog) |

I read everything and change it before I publish. Claude can add things that aren't true.

## Links

- Composio pricing: https://composio.dev/pricing
- Claude custom connectors (limits per plan): https://support.claude.com/en/articles/11175166
- Google Search Console: https://search.google.com/search-console
