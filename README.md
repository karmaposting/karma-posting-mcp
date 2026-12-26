# KARMA Posting MCP server

[KARMA Posting](https://karmaposting.com) is an autonomous, industry-specific AI social media marketing (SMM) agent. Its Marketing Intelligence Engine learns the business, applies industry-specific marketing expertise and turns brand context into strategy, weekly content, posts and branded visuals for 8 social platforms. The KARMA MCP integration provides AI assistants with access to supported social media workflows, including reading posts and saving drafts.

This is a hosted (remote) MCP server. There is nothing to install. This repository holds its documentation and its [MCP Registry](https://registry.modelcontextprotocol.io) card; the server code is not published here.

- **Server URL:** `https://app.karmaposting.com/api/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.0 with PKCE and dynamic client registration. No API key is needed.
- **Registry name:** `io.github.karmaposting/karma-posting`

## What you need

A KARMA Posting account with at least one brand. To save a draft, connect the social network in KARMA first.

## Connect

1. In your AI app, add a custom connector (remote MCP server) and paste `https://app.karmaposting.com/api/mcp`.
2. KARMA opens in the browser. Sign in, choose the brand and press **Allow**.
3. Ask, for example: "What posts are planned for this week in KARMA?"

Claude Code:

```sh
claude mcp add --transport http karma-posting https://app.karmaposting.com/api/mcp
```

Google Antigravity (the server and the skills together, as a plugin):

```sh
agy plugin install https://github.com/karmaposting/karma-posting-mcp
```

## Tools

| Tool | What it does | Changes data |
| --- | --- | --- |
| `get_brand` | The brand's name, time zone and connected networks | No |
| `list_posts` | Posts planned between two dates: text, network, status and time | No |
| `get_post` | One post with its text for every network, its status and its link once it is published | No |
| `create_draft` | Saves a finished text as a draft for the chosen connected networks | Yes, saves a draft |

Instagram, TikTok and Pinterest drafts need a photo: pass a direct link in `image_url`.

## Skills

Three ready-made instructions for AI agents that work with this server:

```sh
npx skills add karmaposting/karma-posting-mcp
```

| Skill | What it does |
| --- | --- |
| [karma-post-draft](skills/karma-post-draft/SKILL.md) | Writes a post in the brand's tone and saves it as a draft |
| [karma-week-review](skills/karma-week-review/SKILL.md) | Shows what is planned, what waits for approval and which days are empty |
| [karma-published-report](skills/karma-published-report/SKILL.md) | Builds a report of published posts with links |

## What it cannot do

It cannot publish or delete posts. The owner opens each draft in KARMA and approves it there.

## Examples

- "Show me the posts waiting for my approval in KARMA."
- "Write a short post about our Friday opening hours and save it to KARMA as a LinkedIn draft."
- "What did we publish on Instagram last week? Give me the links."

## Disconnect

Open [app.karmaposting.com/app/mcp](https://app.karmaposting.com/app/mcp) and disconnect the app. Its access ends right away.

## Support

contact@karmaposting.com · [Privacy policy](https://karmaposting.com/privacy-policy?lang=en) · [Terms](https://karmaposting.com/terms-conditions?lang=en)
