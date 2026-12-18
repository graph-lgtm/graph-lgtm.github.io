---
layout: post
title: "App Store and Google Play reviews in one table, and only the new ones each week"
description: "What Apple and Google actually expose for app reviews, how to filter by stars, date and keywords before you pay, and a weekly only-new digest for any app."
date: 2026-12-16 14:40:00 +0200
tags: [app-store, python, data, apify]
series: Public data notes
---

Reviews are the cheapest user research there is, and the stores make them surprisingly awkward to read in bulk. The developer consoles show your own app only. The public pages show a handful of "most helpful" reviews. Anyone who wants a table of reviews for an app they do not own, or a weekly list of new one-star reviews for their own app, ends up building the same small pipeline. Here is what that pipeline has to deal with, and a packaged version of it.

## What the two stores actually expose

**Apple App Store.** Besides the app page, Apple publishes a public customer-reviews feed per app and per country storefront, newest first, 50 reviews per page, up to 10 pages. So the ceiling is the 500 most recent reviews per country, and a popular app's US storefront turns over that window in days. Each entry has the star rating, title, text, app version, date, reviewer nickname and the helpful-vote counts. The feed is also moody: it answers with an empty page to addresses that query it often, which includes every datacenter. When that happens the app page still carries about ten featured reviews, which is better than nothing but is not the feed.

**Google Play.** No feed, but the public app page can be asked for reviews sorted by newest or most relevant, for a language and country, with developer replies attached. There is no hard ceiling like Apple's 500, so "all reviews since October" is a real query there.

Both stores return rating distributions, version, price and category on the app record itself, which is useful context for the review rows.

## One dataset, two stores

Two Actors do the reading: [App Store Scraper](https://apify.com/graphphd/app-store-scraper) and [Google Play Scraper](https://apify.com/graphphd/google-play-scraper). Each returns `app` rows (details, ratings histogram, price, version) and `review` rows in one dataset, with filters that run before a row is saved or charged.

*Availability, December 2026: App Store Scraper is live in the Store. The Store page of Google Play Scraper opens in mid-January 2027, because Apify lets a new account publish five Actors per month. Until then it runs by invitation: [open an issue](https://github.com/graph-lgtm/google-play-scraper/issues/new) with the email of your Apify account and I will share it with you.*

The App Store input for "recent one- and two-star reviews of Instagram in the US and the UK":

```json
{
  "apps": ["com.burbn.instagram"],
  "countries": ["us", "gb"],
  "includeDetails": true,
  "includeReviews": true,
  "reviewStars": ["1", "2"],
  "reviewsSince": "2026-11-01",
  "maxReviewsPerApp": 500
}
```

Apps can be given as App Store URLs, numeric ids or bundle ids; `searchQueries` and `developerIds` work too when you do not have the ids yet. Reviews are read through Apify Proxy by default, because of the feed's habit with datacenter addresses; when the feed still comes back empty the Actor falls back to the page reviews and marks those rows `source: "page"` so you can tell them apart.

The Google Play input for the same idea:

```json
{
  "appIds": ["com.instagram.android"],
  "language": "en",
  "country": "us",
  "includeReviews": true,
  "scores": ["1", "2"],
  "reviewsSince": "2026-11-01",
  "reviewsSort": "newest",
  "maxReviewsPerApp": 2000
}
```

Both Actors also take `reviewKeywords`, so "crash", "login" or "subscription" can be a filter instead of a spreadsheet search afterwards.

## The weekly digest

Add `onlyNew` and a `stateName` to either input and run it on a weekly schedule:

```json
{
  "appIds": ["com.instagram.android"],
  "includeReviews": true,
  "scores": ["1", "2"],
  "reviewsSort": "newest",
  "onlyNew": true,
  "stateName": "instagram-low-stars"
}
```

The Actor remembers the review ids it delivered under that name and the next run saves only new ones, free of charge for the skipped ones. Attach an integration in Apify Console (Slack, email, Google Sheets, Make, Zapier, n8n) and the Monday run is a list of this week's complaints, with the store link on every row. For Apple, keep the schedule tighter than the feed's turnover for the app: daily for an app with thousands of reviews a week, weekly for a quiet one.

## Merging both stores in Python

The field names differ between the stores, so normalise them once:

```python
import os
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

ios = client.actor("graphphd/app-store-scraper").call(run_input={
    "apps": ["com.burbn.instagram"], "countries": ["us"],
    "includeDetails": False, "includeReviews": True, "maxReviewsPerApp": 200,
})
android = client.actor("graphphd/google-play-scraper").call(run_input={
    "appIds": ["com.instagram.android"], "includeDetails": False,
    "includeReviews": True, "maxReviewsPerApp": 200, "reviewsSort": "newest",
})

def rows(run):
    return [r for r in client.dataset(run["defaultDatasetId"]).list_items().items if r["type"] == "review"]

a = pd.DataFrame(rows(ios)).rename(columns={"rating": "stars", "date": "at"})
a["store"] = "ios"
g = pd.DataFrame(rows(android)).rename(columns={"score": "stars", "createdAt": "at"})
g["store"] = "android"

cols = ["store", "stars", "at", "text", "url"]
reviews = pd.concat([a[cols], g[cols]]).sort_values("at", ascending=False)
print(reviews.groupby("store")["stars"].mean())
reviews.to_csv("reviews.csv", index=False)
```

Runnable copies of this, plus Node.js and curl versions and redacted output samples, are in the GitHub repositories: [app-store-scraper](https://github.com/graph-lgtm/app-store-scraper) and [google-play-scraper](https://github.com/graph-lgtm/google-play-scraper).

If you want to see real output before running anything: [App Store reviews of finance apps, five storefronts](https://huggingface.co/datasets/wferewrgg/app-store-finance-reviews-2026-12) on Hugging Face holds 4,973 reviews of 149 banking, crypto, budgeting, investing and money-transfer apps from the US, UK, Germany, France and Ukraine, all from one run of the App Store Actor. The dataset card has the exact input and the run cost eight cents.

## Cost

Both Actors charge $0.10 per 1,000 rows, with no per-run fee, on every Apify plan. Five thousand reviews are fifty cents. The proxy traffic the App Store Actor uses is included in that price. The free Apify plan's monthly credit is enough to try either one.

## Three things to keep straight

- Apple's 500-per-country window means a complete history of a big app is not available from the feed, from anyone. Start the weekly digest now rather than hoping to backfill later.
- Reviewer nicknames are personal data in the legal sense in many places. Keep them if you need to deduplicate, drop them before you share the table, and do not build profiles of reviewers.
- Developer replies on Google Play (`replyText`, `repliedAt`) are gold for support research: they tell you what the company considers answered. Apple's feed does not include replies.
