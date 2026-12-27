# Claude skills I use

The skills behind my videos on Instagram ([@liaichi.ai](https://www.instagram.com/liaichi.ai/)) and the app I'm building, [Pilooot](https://pilooot.io).

A **skill** is a folder with one file, `SKILL.md`. The top says what it does and when to use it; the rest is your instructions. Claude reads the description and uses the skill by itself when the job comes up, the same way every time.

## Start your own

Copy [`template/SKILL.md`](template/SKILL.md) into `~/.claude/skills/my-skill/SKILL.md`, change the description and the steps, and open Claude Code.

## Plan before you build: the PRD

AI builds what you say, not what you mean. Before any code, I write one page: what it is, what done means, the hard rules, what's not in version 1, and the work cut into slices. Copy [`template/PRD.md`](template/PRD.md), let Claude grill you one question at a time, then give the PRD to your AI at the start of every session.

## Make an AI series in Darija

The steps and prompts behind my test episode "Lalla Maticha f l-hanout" (a tomato and a potato arguing about prices): story, characters, voice, motion, edit. All with Claude and ElevenLabs. [Read the guide](guides/ai-darija-series/).

## Run a Shopify store with Claude

How to connect Claude to your Shopify store, what it can and can't do, the method I'd follow (read first, one question at a time, you approve every change), competitor research, and the official plugins, skills and MCP servers. [Read the guide](guides/claude-shopify/).

## From my videos

The prompts and links I promise in my videos, one folder per video.

| Video | Folder |
|---|---|
| Nod: the free, open source agent from n8n | [videos/nod-n8n-agent](videos/nod-n8n-agent/) |
| 3 prompts that turn any lesson into a revision sheet | [videos/3-prompts-revision](videos/3-prompts-revision/) |
| 3 AI skills to learn before 2027 | [videos/3-ai-skills-2027](videos/3-ai-skills-2027/) |
| 3 n8n words to know | [videos/n8n-3-words](videos/n8n-3-words/) |
| CLAUDE.md: your rules for Claude Code | [videos/claude-md](videos/claude-md/) |
| Claude for SEO: Search Console, Composio and 2 skills | [videos/claude-seo](videos/claude-seo/) |
| Codex: OpenAI's coding agent, even on the free plan | [videos/codex-free](videos/codex-free/) |
| Claude free got stronger: Sonnet 5.6 | [videos/claude-sonnet-free](videos/claude-sonnet-free/) |
| Study mode in ChatGPT: let it quiz you | [videos/chatgpt-study-mode](videos/chatgpt-study-mode/) |

## The ones I use, and where they come from

All free. Each link goes to the original author.

| What I use it for | Skill | Source |
|---|---|---|
| Plan before code: Claude asks me one question at a time | grilling, to-spec, to-tickets | [mattpocock/skills](https://github.com/mattpocock/skills) |
| Edit my videos: cuts, captions, cards | video-use | [browser-use/video-use](https://github.com/browser-use/video-use) |
| Videos and animations made from HTML | hyperframes | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) |
| Short films made in code (the Pilooot intro film) | lemo-opuscar | [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) |
| Videos with React | Remotion skills | [remotion-dev/skills](https://github.com/remotion-dev/skills) |
| Word, Excel, PowerPoint, PDF, and writing new skills | docx, xlsx, pptx, pdf, skill-creator | [anthropics/skills](https://github.com/anthropics/skills) |
| Architecture and flow diagrams | archify | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| Excalidraw diagrams | excalidraw-diagram | [coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill) |
| Find more skills | find-skills | [vercel-labs/skills](https://github.com/vercel-labs/skills) |

More coming. Follow [@liaichi.ai](https://www.instagram.com/liaichi.ai/) for the videos.
