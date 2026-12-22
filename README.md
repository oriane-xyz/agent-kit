# Oriane

Search Instagram, TikTok and YouTube contents and creators.

Oriane gives AI agents search over Instagram, TikTok and YouTube posts, reels, shorts, carousels and creators: captions, transcripts, on-screen text, hashtags, mentions, visual similarity, engagement, sentiment and location. It also fetches named accounts and posts live.

This repository holds two things:

- The connection to the Oriane MCP server at `https://connect.oriane.xyz/mcp` (Streamable HTTP, header `Authorization: Bearer <API key>`), written in the manifest format of each agent platform.
- The Oriane skill in [`skills/oriane-search/`](skills/oriane-search/), which teaches an agent how to search Oriane and fetch named accounts and posts live.

## Install

First get an API key: [sign up](https://app.oriane.xyz/signup?utm_source=agent-kit&utm_medium=distribution), then [create a key](https://app.oriane.xyz/billing/subscription?tab=api&utm_source=agent-kit&utm_medium=distribution). The Free plan includes API and MCP access.

Where a step below says that the key comes from `ORIANE_APIKEY`, set it before you start the agent, for example in `~/.bashrc` or `~/.zshrc`:

```sh
export ORIANE_APIKEY="<your key>"
```

Then ask your agent something like "Find the most viewed TikToks of the last month where someone makes matcha on camera".

### Claude Code

Run this inside Claude Code and paste the key when it asks:

```text
/plugin install oriane --marketplace oriane-xyz/agent-kit
```

If it does not ask, run `/plugin configure oriane@oriane`.

For Claude on the web, desktop and mobile, see [llms-install.md](llms-install.md#claude-web-desktop-mobile).

### Codex

The key comes from `ORIANE_APIKEY`. The first command adds the server, the second one the skill:

```sh
codex mcp add oriane --url https://connect.oriane.xyz/mcp --bearer-token-env-var ORIANE_APIKEY
npx skills add oriane-xyz/agent-kit --skill oriane-search -a codex -g
```

### Gemini CLI

Paste the key when it asks:

```sh
gemini extensions install https://github.com/oriane-xyz/agent-kit
```

### Qwen Code

The key comes from `ORIANE_APIKEY`. Choose `oriane` when it asks for a plugin:

```sh
qwen extensions install oriane-xyz/agent-kit
```

### Kimi Code

The key comes from `ORIANE_APIKEY`. Run this inside Kimi Code, then `/reload`:

```text
/plugins install https://github.com/oriane-xyz/agent-kit
```

### Factory

The key comes from `ORIANE_APIKEY`:

```sh
droid plugin marketplace add oriane-xyz/agent-kit
droid plugin install oriane@agent-kit
```

### Junie

Add the server to `~/.junie/mcp/mcp.json`, with your key in place of the placeholder:

```json
{
  "mcpServers": {
    "oriane": {
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer YOUR_ORIANE_APIKEY" }
    }
  }
}
```

Then add the skill:

```sh
npx skills add oriane-xyz/agent-kit --skill oriane-search -a junie -g
```

### Other agents

Cursor, VS Code, Windsurf, Cline, Kilo Code, OpenCode, Zed and more are in [llms-install.md](llms-install.md#2-add-the-server). You can also ask your agent to follow that file.

## For agents installing Oriane

Follow [llms-install.md](llms-install.md). It explains how to get the API key from the user, how to configure each client, how to check the connection and how to install the skill.

## Tools

| MCP tool | REST route | Use |
| --- | --- | --- |
| `search_contents` | `POST /rest/contents/search` | Find posts, reels, shorts and carousels |
| `search_profiles` | `POST /rest/profiles/search` | Find creators and accounts |
| `acquire_contents` | `POST /rest/contents/acquire` | Fetch named posts, or the latest posts of named accounts, live |
| `acquire_profiles` | `POST /rest/profiles/acquire` | Fetch named accounts live |
| `acquire_contents_task` | `POST /rest/contents/acquire/task` | The same for large batches, in the background |
| `acquire_profiles_task` | `POST /rest/profiles/acquire/task` | The same for large batches, in the background |
| `get_acquired_contents` | `GET /rest/contents/acquire/task/{taskId}` | Read the posts a task fetched |
| `get_acquired_profiles` | `GET /rest/profiles/acquire/task/{taskId}` | Read the accounts a task fetched |
| `get_tasks` | `GET /rest/tasks` | List the acquisition tasks |
| `get_task` | `GET /rest/tasks/{taskId}` | Status of one task |
| `create_asset` | `POST /rest/assets` | Create a text or image asset for visual search |
| `get_wallet` | `GET /rest/wallet` | Credits available |
| `get_wallet_pricing` | `GET /rest/wallet/pricing` | Current credit costs |
| `get_workspace` | `GET /rest/workspace` | Workspace the API key belongs to |

Search reads the Oriane index and is the default. Acquisition fetches named targets live, for numbers fresher than the index or accounts it does not cover, and tasks do the same for large batches.

The REST API lives at `https://connect.oriane.xyz/rest`. Its reference is at [connect.oriane.xyz/rest/docs](https://connect.oriane.xyz/rest/docs).

Oriane is a paid service billed in credits. Sign up on [app.oriane.xyz](https://app.oriane.xyz/signup?utm_source=agent-kit&utm_medium=distribution), then create an API key at [app.oriane.xyz](https://app.oriane.xyz/billing/subscription?tab=api&utm_source=agent-kit&utm_medium=distribution).

## Data sources, legal basis, and opt-out

- Sources: public videos and profiles of public Instagram, TikTok, and YouTube accounts, read as a logged-out visitor and not through the platforms' official APIs. Oriane never logs in and does not index private accounts, private videos, or stories. Profiles are indexed from 5,000 followers, and email addresses are limited to public addresses associated with the account.
- Legal basis: under the GDPR, Oriane relies on legitimate interest (Article 6(1)(f)), documented in a Legitimate Interest Assessment. See [Platform risk and compliance](https://www.oriane.xyz/compliance) and the [privacy policy](https://www.oriane.xyz/privacy-cookies).
- Opt-out: any creator or brand can stop being indexed at any time on the [opt-out page](https://www.oriane.xyz/opt-out). Requests to access, correct, or delete personal data go to privacy@oriane.xyz.

## License

MIT-0, see [LICENSE](LICENSE).
