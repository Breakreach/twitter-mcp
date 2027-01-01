# X (Twitter) MCP Server

Post to X (Twitter), schedule tweets with images, a GIF or a video, read the replies and answer them, and read what each post did, from Claude, ChatGPT, Cursor or any client that speaks the Model Context Protocol.

```
You: tweet this announcement now, and schedule the follow-up for tomorrow at 9
Claude: [post_to_x] Posted. [schedule_x_post] Scheduled for Dec 2, 9:00.
```

The post goes out through the X API on a connected account. The tools say `x`, the package says `twitter`, because people still search for both.

How this server compares with the other X MCP servers, official or not: [X MCP servers compared](https://www.breakreach.com/mcp/x).

## Install

The server runs over stdio and needs one environment variable: a Breakreach API key, which is what holds your connected X account. Sign up at [breakreach.com](https://www.breakreach.com), start the trial, connect your X account, then take the key from **Settings → API & MCP**. Breakreach is a paid service: without an active trial or plan the API answers 402.

**Claude Code**

```bash
claude mcp add twitter --env BREAKREACH_API_KEY=br_your_key -- npx -y @breakreach/twitter-mcp
```

**Claude Desktop** — `claude_desktop_config.json`

```json
{
  "mcpServers": {
    "twitter": {
      "command": "npx",
      "args": ["-y", "@breakreach/twitter-mcp"],
      "env": { "BREAKREACH_API_KEY": "br_your_key" }
    }
  }
}
```

**Cursor** — `~/.cursor/mcp.json`, same block as above.

**ChatGPT, and anything that wants a remote server**: ChatGPT connectors cannot run a local command, so point it at the hosted Breakreach server instead, `https://api.breakreach.com/mcp`, which covers X and 20 other networks behind OAuth. Step by step: [post to X from ChatGPT](https://www.breakreach.com/connect/post-to-x-from-chatgpt), [post to X from Claude](https://www.breakreach.com/connect/post-to-x-from-claude); other clients: [breakreach.com/agents](https://www.breakreach.com/agents).

## Tools

| Tool | What it does |
| --- | --- |
| `list_x_accounts` | The connected X accounts and their ids. Call it first. |
| `post_to_x` | Post now: text alone, or with up to 4 images, a GIF or a video. |
| `schedule_x_post` | Put it on the calendar at a time, at the next free slot, or as a draft. |
| `get_next_x_slot` | The next free slot in the posting schedule. |
| `upload_x_media` | A local file to an https URL X can fetch. |
| `list_x_posts` | Drafts, scheduled, published and failed, with their ids. |
| `get_x_post_metrics` | Views, likes, replies, reposts. |
| `get_x_insights` | Impressions, likes, replies, reposts, quotes and bookmarks for one post, on X alone. |
| `get_x_account_stats` | Followers, post count, recent views and likes per account. |
| `list_x_comments` | Recent replies under your posts, with the ids needed to answer. |
| `reply_to_x_comment` | A public reply under a reply. |

Every tool is named after the network, so an assistant reaches for the right one without being told which server to use. Set `BREAKREACH_WORKSPACE` if the account has several workspaces and you want one of them by default.

## What X allows, and what this does about it

These are the platform's rules, not ours, and they are the part that usually breaks a home-made integration:

- **280 characters**, counted the way X counts them: a link is 23 whatever its length, and most emoji are 2.
- **Media.** Up to 4 images, or one GIF, or one video. When a video or GIF is sent with images, it goes out alone.
- **A failed upload fails the post.** If X refuses a file, nothing is posted, rather than a post going out without its media.
- **Duplicates are refused.** X rejects a post identical to one the account sent recently.
- **One post per call.** There is no thread tool here: a long text is not split into a chain of posts.
- **No direct messages**, and nothing that follows, likes or reposts for you. It publishes, and it answers replies under your own posts.

## Why a single-network server

An assistant handed two dozen tools spread over twenty-one networks spends its first turn working out which one it wants. Handed `post_to_x`, it posts. If you do want every network in one place (X, Instagram, TikTok, LinkedIn, YouTube, Facebook, Threads, Pinterest, Bluesky, Reddit, Telegram, Discord, Slack, Mastodon, Pixelfed, WordPress, Ghost, Dev.to, Hashnode, Tumblr, Google Business Profile), that is the hosted server at `https://api.breakreach.com/mcp`.

Sister servers, same shape: [instagram-mcp](https://github.com/Breakreach/instagram-mcp), [linkedin-mcp](https://github.com/Breakreach/linkedin-mcp), [tiktok-mcp](https://github.com/Breakreach/tiktok-mcp), [youtube-mcp](https://github.com/Breakreach/youtube-mcp), [facebook-mcp](https://github.com/Breakreach/facebook-mcp), [threads-mcp](https://github.com/Breakreach/threads-mcp), [pinterest-mcp](https://github.com/Breakreach/pinterest-mcp).

## Questions people actually ask

**Is it free?** This server is MIT licensed, and free to use and change. It talks to Breakreach, which is paid: plans start at $29 a month and there is a 7-day trial. The key needs one of the two, for reading as well as publishing.

**Is it X or Twitter?** The same network. The package is named `twitter-mcp` because that is still what people type; the tools are named after X.

**Do I need an X developer account or to pay for the X API?** No. The X API access is Breakreach's; you connect your account once.

**Can it search tweets or read someone else's timeline?** No. It publishes on your account and reads your own posts and the replies under them.

**Can it run without Breakreach?** No. The X API access, the request signing and the chunked media upload live there. An X integration is mostly that work, not the HTTP call.

## Build it yourself

```bash
npm install
npm run build
node scripts/smoke.mjs   # MCP handshake, then the tool list
```

MIT licensed. Issues and pull requests welcome.
