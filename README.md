# Oriane

A search engine over public social video for AI agents. Find posts, reels, shorts, carousels, and creator profiles by what is shown, said, or written on screen, and by captions, hashtags, mentions, engagement, sentiment, and location, across Instagram, TikTok, and YouTube. Named public accounts and posts can also be fetched on demand.

## Setup

Install the plugin and enter your Oriane API key when prompted.

- Create an account: https://app.oriane.xyz/signup?utm_source=claude-code&utm_medium=distribution
- Create an API key: https://app.oriane.xyz/billing/subscription?tab=api&utm_source=claude-code&utm_medium=distribution
- REST API docs: https://connect.oriane.xyz/rest/docs

## What is included

- Remote MCP server at `https://connect.oriane.xyz/mcp` (Streamable HTTP, credit-metered paid service)
- `oriane-search` skill playbook covering query trees, projections, visual similarity, sentiment filters, shadow reach, and live or batch acquisition

## Data sources, legal basis, and opt-out

- Sources: public videos and profiles of public Instagram, TikTok, and YouTube accounts, read as a logged-out visitor. Oriane never logs in and does not index private accounts, private videos, or stories. Profiles are indexed from 5,000 followers, and email addresses are limited to public addresses associated with the account.
- Legal basis: under the GDPR, Oriane relies on legitimate interest (Article 6(1)(f)), documented in a Legitimate Interest Assessment. See [Platform risk and compliance](https://www.oriane.xyz/compliance) and the [privacy policy](https://www.oriane.xyz/privacy-cookies).
- Opt-out: any creator or brand can stop being indexed at any time on the [opt-out page](https://www.oriane.xyz/opt-out). Requests to access, correct, or delete personal data go to privacy@oriane.xyz.
