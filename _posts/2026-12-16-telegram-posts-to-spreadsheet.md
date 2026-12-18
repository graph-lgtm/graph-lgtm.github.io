---
layout: post
title: "Export posts from a public Telegram channel to a spreadsheet, without an account or a bot"
description: "Three ways to get Telegram channel posts as rows, what the public web preview can and cannot give you, and a scheduled setup that delivers only new posts."
date: 2026-12-16 14:00:00 +0200
tags: [telegram, web-scraping, python, apify]
series: Public data notes
---

Someone asks for "the last six months of posts from these twelve Telegram channels, in Excel, with dates and view counts". It sounds like a ten-minute job. It usually is not, because Telegram gives you three doors into channel content and each one has a catch.

## The three ways to get channel posts

**1. Telegram Desktop, Export chat history.** Works for any channel you are a member of, produces HTML or JSON, includes media. The catches: one channel at a time, by hand, from a logged-in account, and the JSON is nested in a way that needs cleaning before it becomes a table. Fine for one archive, painful for twelve channels every week.

**2. The Telegram API (Telethon, Pyrogram, or the Bot API).** The most complete source: comments, reactions per user, full media. The catches: you need an `api_id` and `api_hash` tied to a phone number, a login code, session files to protect, and a quiet respect for the flood limits. A bot can only read channels it has been added to as an admin. For a research project with a developer on it, this is the right tool. For "I just need the rows", it is a lot of ceremony.

**3. The public web preview.** Every public channel has a page at `https://t.me/s/<username>` that shows its posts to anyone, no login. It paginates backwards (`?before=<message id>`), 20 posts per page, and it has a server-side search (`?q=<word>`) that returns only matching posts. No account, no phone number, nothing tied to you.

The third door is the one that scales for public channels. Its limits are worth knowing before you build on it:

- Public channels only. Private channels, and public ones whose owners turned the preview off, show nothing.
- Posts and their metadata, not the comment threads under them.
- View counts are rounded the way Telegram shows them ("12.3K", "1.2M"). Reactions come as emoji and totals.
- Media comes as links to Telegram's CDN. Those links are not guaranteed to stay valid, so download what you need soon after the run.

## Turning the preview into rows

I packaged the third approach as an Apify Actor, [Telegram Channel Scraper](https://apify.com/graphphd/telegram-channel-scraper). You paste channel usernames or links, set a cap, press Start, and get one row per post: `id`, `url`, `channel`, `date`, `text`, `textHtml`, `views`, `author` (the post signature when the channel uses one), `forwardedFrom`, `replyToUrl`, `links`, `hashtags`, `mentions`, photos, videos, documents, poll question, reactions and a `scrapedAt` timestamp. The dataset downloads as JSON, CSV or Excel, or you read it through the API.

*Availability, December 2026: the Store page of this Actor opens in mid-January 2027. Apify lets a new account publish five Actors per month, and the first five went ahead of it. Until then it runs by invitation: [open an issue](https://github.com/graph-lgtm/telegram-channel-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The input and output below apply unchanged.*

The input for the "twelve channels, six months" request:

```json
{
  "channels": ["durov", "telegram", "https://t.me/bloomberg"],
  "lastNDays": 180,
  "maxPostsPerChannel": 5000,
  "maxResults": 50000,
  "includeChannelInfo": true,
  "includeMedia": true
}
```

`includeChannelInfo` adds one row per channel with the title, description and subscriber count, which is handy as a lookup sheet. Filters run before anything is saved or charged:

- `keywords` uses Telegram's own channel search, one pass per keyword, newest first. Searching a 40,000-post channel for "ceasefire" reads only the matching posts, not the whole history.
- `excludeKeywords`, `minViews`, `onlyWithMedia`, `oldestDate`, `newestDate` and `afterMessageId` narrow things further.

## Only new posts, every morning

The request that follows "give me the archive" is "keep it updated". Switch on `onlyNew` and give the watch a name:

```json
{
  "channels": ["durov", "telegram"],
  "lastNDays": 7,
  "onlyNew": true,
  "stateName": "newsroom-watch"
}
```

The Actor remembers the post ids it already delivered under that `stateName` and the next run saves only posts it has not seen. Skipped posts cost nothing. Put the run on a daily schedule in Apify Console, attach an integration (Slack, email, Google Sheets, Make, Zapier, n8n), and the morning run becomes a short list of what is new.

## The same thing from Python

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("graphphd/telegram-channel-scraper").call(run_input={
    "channels": ["durov", "telegram"],
    "lastNDays": 30,
    "maxPostsPerChannel": 500,
})
rows = client.dataset(run["defaultDatasetId"]).list_items().items
print(len(rows), "posts")
for post in rows[:3]:
    print(post["date"], post["views"], post["text"][:80])
```

More examples (Node.js, curl, a sample of the output) are in the [GitHub repository](https://github.com/graph-lgtm/telegram-channel-scraper).

## What it costs

$1.50 per 1,000 posts, plus $0.001 per run, the same on every Apify plan. The twelve-channel archive above, at perhaps 1,500 posts per channel, is 18,000 posts, about $27. The daily watch on the same channels, which typically yields 50 to 150 new posts a day, is a few cents a day. The free Apify plan's monthly credit covers a first test run.

## A note on what you do with it

The preview shows what channel owners chose to publish to everyone, but posts can still mention people. Keep the data for the purpose you collected it for, do not republish personal details, and read Telegram's terms before you build a product on top of it. The Actor does not touch private channels, does not log in as anyone, and does not bypass anything the channel owner has restricted.
