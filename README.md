# Oriane

Find out what people show and say about a product, brand, place or topic in public video, with the quotes, frames and links behind every answer. Oriane reads what is on screen, what is spoken and what is written, so it also finds the videos that never tag or name you in the caption.

It covers public videos on Instagram, TikTok and YouTube, from Oriane's own index of public pages. The data does not come from the platforms' official APIs.

## What you can do

- **Search inside videos** by meaning, spoken words, on-screen text, caption, hashtag, mention, title or audio, or by what they look like, described in words or shown in an image.
- **Narrow it down** by platform, format, language, place, date, views, engagement and sentiment, and combine any of these in one query.
- **Measure a topic**: how many posts, how many views and how much engagement for a whole query, including shadow reach, the views of videos that say a brand name but never write it.
- **Find creators** by what they post about, their bio, audience size or place.
- **Look up public accounts and posts live**, one by one or in large background batches, when you need numbers fresher than the index.

## Ask in your own words

- "Which videos say our brand name out loud but never write it in the caption?"
- "Find videos where someone pours latte art, and show me the frames."
- "What do people complain about when they review robot vacuums? Quote them and link the posts."
- "What has this creator said about sustainability? Quotes for and against, with dates."
- "Break down this video: the hook, the pacing and the on-screen text."

## What is included

- **Oriane MCP server**, connected remotely at `https://connect.oriane.xyz/mcp`: search by meaning, speech, on-screen text and image, counts and totals for a whole query, and live lookup of public accounts and posts you name.
- **`oriane-search` skill**, which teaches Claude how to search well, spend few credits and back every finding with a link.

Everything only reads public content. Nothing is posted, published or changed on any platform.

## People in the results

Creators are listed alphabetically with their public figures. The skill tells Claude to give no score, rating or verdict on a person: for brand fit, it collects dated quotes and links per topic, for and against, and the decision stays with you.

## Setup

Install the plugin and enter your Oriane API key when prompted. Oriane is a paid service billed in credits.

- Create an account: https://app.oriane.xyz/signup?utm_source=claude-code&utm_medium=distribution
- Create an API key: https://app.oriane.xyz/billing/subscription?tab=api&utm_source=claude-code&utm_medium=distribution
- REST API docs: https://connect.oriane.xyz/rest/docs

## What it sends

Each tool call sends its arguments and your API key to `connect.oriane.xyz` over HTTPS. The plugin reads no files and no other credentials from your computer. See the [privacy policy](https://www.oriane.xyz/privacy-cookies) for what Oriane keeps, and [contact us](https://www.oriane.xyz/contact-us) for support.

## Data sources, legal basis, and opt-out

- Sources: public videos and profiles of public Instagram, TikTok, and YouTube accounts, read as a logged-out visitor and not through the platforms' official APIs. Oriane never logs in and does not index private accounts, private videos, or stories. Profiles are indexed from 5,000 followers, and email addresses are limited to public addresses associated with the account.
- Legal basis: under the GDPR, Oriane relies on legitimate interest (Article 6(1)(f)), documented in a Legitimate Interest Assessment. See [Platform risk and compliance](https://www.oriane.xyz/compliance) and the [privacy policy](https://www.oriane.xyz/privacy-cookies).
- Opt-out: any creator or brand can stop being indexed at any time on the [opt-out page](https://www.oriane.xyz/opt-out). Requests to access, correct, or delete personal data go to privacy@oriane.xyz.
