# Oriane

Search Instagram, TikTok and YouTube contents and creators.

Oriane gives AI agents search over Instagram, TikTok and YouTube posts, reels, shorts, carousels and creators: captions, transcripts, on-screen text, hashtags, mentions, visual similarity, engagement, sentiment and location. It also fetches named accounts and posts live.

This repository holds two things:

- The connection to the Oriane MCP server at `https://connect.oriane.xyz/mcp` (Streamable HTTP, header `Authorization: Bearer <API key>`), written in the manifest format of each agent platform.
- The Oriane skill in [`skills/oriane-search/`](skills/oriane-search/), which teaches an agent how to search Oriane and fetch named accounts and posts live.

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
