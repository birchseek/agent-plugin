# BirchSeek for AI agents

[BirchSeek](https://birchseek.com) writes SEO articles for your site and checks each claim against
the page it cites. This repository connects it to your agent: the MCP server address, a plugin
manifest for each agent platform, and a skill for the approval loop. BirchSeek itself is a hosted,
closed-source service with paid plans.

## Key facts

- What it is: BirchSeek writes SEO articles for your site. It checks each factual claim against a page
  it read, and publishes an article after your approval.
- Who it is for: Companies and people who publish on their own site, and agencies that publish for
  clients.
- Main difference: A claim that no source confirms stops the draft. Four approval gates wait for you by
  default: topic, brief, draft and publish.
- Price: Solo is $79 a month, Business $149 and Agency $499, or about 20% less billed yearly. An article
  costs 28 credits and 1 for each AI image, 2 by default. Solo has 700 credits a month.
- What is free: There is no free plan and no trial. The website audit, the SEO tools and the demo
  dashboard are free and need no account.
- How to start: Sign in with an email code at https://birchseek.com/login/, choose a plan and add your
  site. An AI agent connects at https://api.birchseek.com/v1/mcp. If you have no account, it can open
  one with POST https://api.birchseek.com/v1/api/accounts and give you a link to accept it
  ([how](https://birchseek.com/docs/agents/#open-an-account-for-the-person)).

## Connect

The MCP server is `https://api.birchseek.com/v1/mcp` (Streamable HTTP). Your client registers itself,
BirchSeek opens in your browser, you choose the scopes and select **Allow**. The `publish` scope is
off until you turn it on.

## Install

### Claude Code

```sh
claude plugin marketplace add birchseek/agent-plugin
claude plugin install birchseek@birchseek
```

Then run `/mcp`, select `plugin:birchseek:birchseek` and sign in.

The plugin for Claude uses `https://api.birchseek.com/v1/mcp/directory`. It leaves out the tools that
make images with AI, the tools that take a password or key (connect your site in the BirchSeek
dashboard), the autopilot settings and the backlink exchange. An article started there gets no AI
images. For all tools, add the server yourself:

```sh
claude mcp add --transport http birchseek https://api.birchseek.com/v1/mcp
```

The whole server has more than 150 tools. For a client that loads each tool into its context, use
`https://api.birchseek.com/v1/mcp/core` in any command here. It has the 24 tools that take an article
from the keyword to the publish.

### Claude on the web and Claude Desktop

Open **Customize**, **Connectors**, **Add custom connector**. Name it BirchSeek and paste
`https://api.birchseek.com/v1/mcp`.

### Codex

```sh
codex plugin marketplace add birchseek/agent-plugin
codex plugin add birchseek@birchseek
```

Or the server only:

```sh
codex mcp add birchseek --url https://api.birchseek.com/v1/mcp
codex mcp login birchseek
```

### Cursor and Grok Build

Add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "birchseek": { "url": "https://api.birchseek.com/v1/mcp" } } }
```

### Gemini CLI

```sh
gemini extensions install https://github.com/birchseek/agent-plugin
```

### VS Code

Run **MCP: Add Server**, choose **HTTP**, and paste `https://api.birchseek.com/v1/mcp`.

### Cline and other clients

Add a remote server with the type `streamableHttp`:

```json
{
  "mcpServers": {
    "birchseek": { "type": "streamableHttp", "url": "https://api.birchseek.com/v1/mcp" }
  }
}
```

A client without OAuth takes a token from **Settings, Account, API tokens** in BirchSeek as the header
`Authorization: Bearer bsk_mcp_...`.

## Check it

Ask your agent: "List my BirchSeek projects." It calls `list_projects` and shows them.

## Who writes the articles

BirchSeek's own server writes the articles, not your agent. It sends your topic, your brand notes and
the text of the source pages to AI models: OpenAI's gpt-6.3-astra writes and edits the text, with
Anthropic's Claude as the second choice, and smaller models that BirchSeek reaches through OpenRouter
do checks and rankings. Your agent sees the drafts and
the claims, and you approve them. See the [privacy policy](https://birchseek.com/privacy-policy/).

## What the agent can do

- Read your Search Console queries, analytics, articles and results
- Research keywords and queue them
- Write an article through eight steps, with your approval at the topic, brief, draft and publish gates
- Fix claims that do not pass, edit sections and change the images
- Publish to your connected site, when you gave the `publish` scope

The skill tells the agent to ask you before each call that spends credits, publishes, mails someone,
deletes something or ends access.

## Docs

- [Guide for AI agents](https://birchseek.com/docs/agents/)
- [Quickstart](https://birchseek.com/docs/quickstart/)
- [MCP server reference](https://birchseek.com/docs/mcp/)
- [Safe agentic publishing](https://birchseek.com/docs/safe-agentic-publishing/)
- [Support](https://birchseek.com/docs/contact/)
- [Privacy policy](https://birchseek.com/privacy-policy/)

`skills/` and `plugins/birchseek/skills/` hold the same skill, the second one with the words for
Claude. Change both.

## License

MIT
