# CLAUDE.md: your rules for Claude Code

From my Short on Instagram [@liaichi.ai](https://www.instagram.com/liaichi.ai/), Facebook and YouTube (Liaichi AI), cut from Claude 101.

Every Claude Code session starts empty: Claude remembers nothing from last time. That's why CLAUDE.md exists: a file with your rules, the way you work and your project's commands. Claude reads it at the start of every session.

## An example

Put it at the root of your project as `CLAUDE.md`:

```markdown
# CLAUDE.md

## How I work
- No code before a spec

## Don't
- Never read .env

## Commands
- npm run dev  ·  npm test
```

Keep it short and true. Add a line the day Claude gets something wrong twice.

## Context, not a law

Claude reads CLAUDE.md and tries to follow it, but nothing forces it. If you need a rule that can't be broken (for example, never run `git push --force`), use a **hook**: a command that runs automatically, and can block an action.

## Links

- Claude 101 in Darija (CLAUDE.md, skills, MCP, hooks, my process): https://youtu.be/EyOxkbyFqUI
- Official docs, CLAUDE.md: https://code.claude.com/docs/en/memory
- Official docs, hooks: https://code.claude.com/docs/en/hooks
- A template for skills: [template/SKILL.md](../../template/SKILL.md)
