---
layout: post
title: "Watch Workday, Greenhouse, Lever and Ashby career sites and get only the new jobs"
description: "Company career sites publish jobs before aggregators do. How to turn a list of Workday and ATS career pages into a daily feed of new postings, with filters, and what it costs."
date: 2026-12-16 14:20:00 +0200
tags: [jobs, automation, python, apify]
series: Public data notes
---

Job aggregators are convenient and late. A posting appears on the company's own career site first, often a day or two before it is indexed elsewhere, and some postings never leave the career site at all. If you track hiring at a set of companies, for recruiting, sales, competitive research or your own search, the career sites are the source.

The good news is that most career sites are not bespoke. They run on a handful of systems, and each system has a public, machine-readable list of open jobs behind the page you see.

## Where the jobs actually live

**Workday.** Any career site on `myworkdayjobs.com` (`nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite`, `adobe.wd5.myworkdayjobs.com/external_experienced`) is a Workday site. The page is a JavaScript app, but it reads its list from a JSON endpoint that returns 20 jobs per request with title, location, a posted-date text and a path to the posting. Posted dates come as "Posted 3 Days Ago" or "Posted 30+ Days Ago", so they are approximate by design.

**Applicant tracking systems with public boards.** Greenhouse (`boards.greenhouse.io/<company>`), Lever (`jobs.lever.co/<company>`), Ashby (`jobs.ashbyhq.com/<company>`), SmartRecruiters, Workable, Recruitee, BambooHR and Personio all expose a public JSON list of open positions for every company that uses them. The field names differ, the idea is the same: one record per job with title, location, department, employment type, posted or updated date and the URL to apply.

Between Workday and those eight ATS systems you cover most companies with more than a few hundred employees.

## A watchlist instead of a scraper

Two Actors do the reading: [Workday Jobs Scraper](https://apify.com/graphphd/workday-jobs-scraper) for Workday sites and [ATS Jobs Scraper](https://apify.com/graphphd/ats-jobs-scraper) for the eight ATS boards. Both return flat rows with the same shape run after run, both take filters, and both have an "only new rows" mode. A watchlist is three steps.

*Availability, December 2026: ATS Jobs Scraper is live in the Store. The Store page of Workday Jobs Scraper opens in mid-January 2027, because Apify lets a new account publish five Actors per month. Until then it runs by invitation: [open an issue](https://github.com/graph-lgtm/workday-jobs-scraper/issues/new) with the email of your Apify account and I will share it with you.*

**1. List the sites.** Workday takes career site URLs; the ATS Actor takes board URLs or `system:slug` shorthands and lets you mix systems in one run:

```json
{
  "boards": [
    "https://boards.greenhouse.io/stripe",
    "https://jobs.ashbyhq.com/notion",
    "lever:spotify",
    "smartrecruiters:Visa"
  ],
  "maxJobsPerBoard": 500,
  "maxResults": 2000
}
```

**2. Filter before you pay.** Big companies have thousands of open positions; you usually want a slice. Title keywords and exclusions, location keywords and a posting-age window run before any row is saved or charged:

```json
{
  "careerSiteUrls": ["https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"],
  "titleKeywords": ["engineer", "developer"],
  "titleExclude": ["Senior", "Principal", "Director", "Manager"],
  "locationKeywords": ["Remote", "United States"],
  "postedWithinDays": 14,
  "includeDescription": false
}
```

Descriptions are optional for a reason: fetching the full text means one more request per job and slows the run. Turn `includeDescription` on when you need the text, for example to match required skills.

**3. Deliver only what is new.** Add `onlyNew` and a `stateName`:

```json
{
  "careerSiteUrls": ["https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"],
  "titleKeywords": ["engineer"],
  "postedWithinDays": 14,
  "onlyNew": true,
  "stateName": "nvidia-engineering"
}
```

The first run delivers the current list. Every later run under the same `stateName` delivers only jobs that were not delivered before, and the skipped ones cost nothing. One detail that matters at scale: with `onlyNew` on, the per-site cap counts new jobs, so a site with 3,000 open positions and a cap of 100 still gives you the 100 newest unseen jobs instead of 100 jobs you already have.

Schedule the run daily in Apify Console and attach an integration (Slack, email, Google Sheets, Make, Zapier, n8n). The result is a short morning message: "7 new postings matching your filters", with links.

## What a row looks like

Workday rows carry `title`, `url`, `company`, `site`, `location`, `postedOnText`, `postedAt`, `postedDaysAgo`, `postedAtApproximate`, `bulletFields` (the extra facts the site shows, such as job type and requisition id) and `scrapedAt`. ATS rows carry `ats`, `company`, `title`, `url`, `location` and `locations`, `department`, `employmentType`, `workplaceType`, `remote`, `publishedAt`, `updatedAt`, `requisitionId` and `postedDaysAgo`. Redacted samples and runnable Python, Node.js and curl examples are in the GitHub repositories: [workday-jobs-scraper](https://github.com/graph-lgtm/workday-jobs-scraper) and [ats-jobs-scraper](https://github.com/graph-lgtm/ats-jobs-scraper).

To see real output before running anything: [Tech job postings with full descriptions from 47 company career pages](https://huggingface.co/datasets/wferewrgg/ats-jobs-tech-companies-2026-12) on Hugging Face holds 5,317 postings from Stripe, Airbnb, Coinbase, Databricks, OpenAI, Anthropic, Notion and forty other companies, collected with one run of the ATS Actor for four cents of platform usage. The dataset card has the exact input.

## From Python, into one table

```python
import os
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

workday = client.actor("graphphd/workday-jobs-scraper").call(run_input={
    "careerSiteUrls": ["https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"],
    "titleKeywords": ["engineer"], "postedWithinDays": 14,
})
ats = client.actor("graphphd/ats-jobs-scraper").call(run_input={
    "boards": ["https://boards.greenhouse.io/stripe", "lever:spotify"],
    "postedWithinDays": 14,
})

frames = []
for run in (workday, ats):
    rows = client.dataset(run["defaultDatasetId"]).list_items().items
    frames.append(pd.DataFrame(rows)[["company", "title", "location", "url", "postedDaysAgo"]])
jobs = pd.concat(frames).sort_values("postedDaysAgo")
jobs.to_excel("new-jobs.xlsx", index=False)
print(len(jobs), "jobs")
```

## Cost

Workday Jobs Scraper is $1 per 1,000 jobs, ATS Jobs Scraper is $1.50 per 1,000 jobs, each plus $0.001 per run. A daily watch over twenty companies that yields a couple of hundred new matching jobs a day costs around $0.20 to $0.30 a day. The first full pull of a large site is the expensive part, and the filters are there to keep it small.

## Things that bite

- Workday sites rate-limit aggressive clients. The Actor paces itself and lets you add a delay between requests; running from your laptop in a loop every minute is how you get blocked.
- "Posted 30+ Days Ago" is not a date. Treat `postedAtApproximate: true` rows as "older than a month", nothing more precise.
- A few Greenhouse and Lever boards are embedded in custom career pages. The board slug is still there, in the page source or the apply links, and the `system:slug` form takes it directly.
- Job boards are public, but the postings are the companies' content. Use them to find jobs or understand hiring, not to republish them as your own listings.
