# Creator Playbooks

Creators are people. Show what their public posts say and show, with links, and leave every decision about them to the user:

- Never give a creator a score, rating, rank, tier, or verdict such as "safe", "risky", or "best fit", and never drop one because of a number the user did not set.
- List creators alphabetically by handle. Posts can be sorted by views, date, or visual similarity; people cannot.
- When the user asks who is best, put the evidence side by side in that same order and ask which topics matter most to them.
- Never infer health, religion, politics, ethnicity, or sexual orientation, and never look for contact details beyond the public `profileEmails`.
- Public email addresses come only from public Instagram, TikTok, and YouTube profile pages read as a logged-out visitor (not from the platforms' official APIs), held under GDPR legitimate interest (Article 6(1)(f); see https://www.oriane.xyz/compliance). Any creator or brand can opt out of indexing at https://www.oriane.xyz/opt-out or request access, correction, or deletion at privacy@oriane.xyz.

## Creators who post about a topic

1. Search posts on the topic with P1 (`basic`). Add views, followers, country, or language ranges only when the user gives them. Exclude spam and brand/retailer handles (see below).
2. Group the posts by handle. If there are more creators than the user wants to read, narrow the topic, place, language, or period with them instead of cutting the list by a metric.
3. For the creators the user wants to look at, read recent posts on the topic (`default`, small page, `profileHandle.exactMatch` + `platform` AND the topic, `publishedAt` desc).
4. Present one row per creator, alphabetically: handle, platform, followers as returned, number of matching posts found, 2 linked posts with their own views, and one verbatim quote or on-screen text that shows the topic. State the filters used and `totalCount`.

## Brand fit evidence

A dossier of quotes and links per topic, for the user to judge.

1. **Agree on the topics.** Take them from the user or their brief: values, product claims, competitors, past partnerships, alcohol, profanity, and so on. Turn each into the words creators really say and write, in their language, plus a visual description when it can be seen on camera.
2. **Confirm the account** with `search_profiles` (`handle.exactMatch` + `platform.includes`, `basic`).
3. **Search each topic inside the account:** top-level `"or"` of named angles (`transcript`, `onScreenText`, `caption`, `hashtags`), each with the account filter repeated, `default`, small page. For things shown rather than said, add a `visualSimilarity` angle. `matchedQueries` tells which angle matched.
4. **Read recent posts too** (P4, `default`, `publishedAt` desc), so that the dossier also covers what the topic searches missed.
5. **Report per topic:**
   - posts on the topic out of posts reviewed, and the period they cover;
   - up to 3 verbatim quotes in the original language, with a translation when needed, each with date, views, and link; for the exact moment use `full` on at most 3 posts and cite the `transcriptChunks` time or the frame;
   - evidence in both directions: posts that support the topic and posts that contradict it, including satire, quoting someone else, or an old post followed by a different position;
   - when nothing was found, "no posts on this topic among N reviewed", never "safe". Name the gaps: videos under 5K views have no transcript, and visual search covers about 90 days.
6. **Close with open questions** the evidence does not answer, not with a recommendation.

## Creator or brand account

Treat an account as a brand or retailer only on what it says about itself: the brand name in its handle, or commercial wording in its bio (`official`, `shop`, `store`, `free shipping`, `checkout`, `order now`, `buy now`). When unclear, say so. Exclude studio and platform handles (`netflix`, `disneyplus`, `primevideo`, and regional variants) when measuring organic coverage.
