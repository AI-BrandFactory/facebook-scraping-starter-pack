# Facebook Scraping Starter Pack

**The 50-line Python scraper, the free-account rotation script, the SQL queries, and the analysis pipeline I used to pull 1,400+ posts from 8 top Facebook creators on Apify free credits, then turn the data into a voice profile a Claude or GPT system prompt could actually use.**

---

## Who this is for

I needed a content engine. Not a vague "post more" engine. A real one that ships 30 posts a week in a recognisable voice. The kind of voice that gets stopped at the scroll because it sounds like a person, not a content calendar.

The fastest way to build that engine is not to write more. It is to study the people who already do it well, programmatically, in a way you can actually query. So I picked 8 top creators in the niche, scraped 1,400+ public posts off their pages using Apify, cleaned the data, and ran 5 queries that told me everything I needed to know in roughly an evening.

Total spend: zero. The whole pipeline ran on Apify free credits across rotated accounts.

If you are an indie hacker studying a niche before you ship, a content strategist building a voice training set for a client, an agency operator who wants to benchmark a creator's output before pitching their team, or anyone who has ever stared at a creator feed and wondered what the actual pattern is underneath, this playbook is for you.

Seven parts. Dev-to-builder. Code blocks are copy-paste runnable.

> **Brought to you by AI BrandFactory.** AI BrandFactory is a free lead magnet library for founders, marketers, and operators. Playbooks, prompts, frameworks, and checklists at [files.aibrandfactory.com](https://files.aibrandfactory.com). Browse the full set at [aibrandfactory.com](https://www.aibrandfactory.com).

---

## What is in this playbook

- **Part 1**, Why Scrape Facebook in 2026
- **Part 2**, The Apify Stack and Why It Wins
- **Part 3**, Free-Account Rotation Strategy
- **Part 4**, The 50-Line Production Scraper
- **Part 5**, Data Pipeline From Scrape to Insight
- **Part 6**, Building a Voice Profile From 1,400 Posts
- **Part 7**, Compliance, Ethics, and Sustainability

---

## Part 1, Why Scrape Facebook in 2026

The public feed of a high-performing creator is the cheapest content-strategy dataset on the planet. Every post they have published in the last year sits behind a public URL. The like count, comment count, share count, post type, timestamp, and the actual text are all visible in the page source if you know how to ask.

That is a goldmine, and almost nobody mines it. Most people study creators by reading their feed. Two posts. Maybe four. Then they generalise. That is fine for vibe but useless for pattern recognition.

When you have 200 posts per creator across 8 creators in a structured table, the actual signal jumps out at you. Hook formulas you would never spot reading two at a time. Sentence-length distributions that make one creator's voice feel like a podcast and another feel like a Twitter thread. Posting cadences that map to engagement spikes you can plan around.

### What you can actually learn from public posts

Five categories of signal sit in the public feed and nowhere else at this price.

**Hook formulas.** What does each creator's first line do, structurally? Are they opening with a number, a contrarian claim, a personal story timestamp, a year, a question? When you have 200 first lines from one creator side by side, the template becomes obvious. You can then write 30 of your own that fit the same template without sounding like a knockoff.

**Post structure.** Length distribution by post type. Paragraph break patterns. Where the creator drops the punchline versus the setup. Which posts use a list and which run as prose. Whether they end on a question, a CTA, or silence.

**Posting cadence.** What time of day the high-engagement posts go out. Which day of the week consistently outperforms. Whether they batch (5 posts on Tuesday) or evenly distribute (1 a day for 7 days). This stuff is invisible until you put timestamps in a column.

**Engagement patterns by format.** Text-only versus image versus video versus link share. Which format gets shares, which gets comments, which gets reactions but no real engagement. The format-mix decision feels arbitrary until you have data.

**Comment-to-like ratio.** This one is underrated. A post with 500 likes and 200 comments is doing something fundamentally different from a post with 500 likes and 5 comments. The first sparked discussion. The second sparked applause. You want to know which posts in a creator's history did which, because the answer tells you what their audience actually wants to argue about.

### What you cannot scrape and should not try

Public means public. The minute you wander past public, you are in legal and ethical trouble.

You cannot scrape private profiles. Closed groups are off limits. DMs are off limits. Comments behind a "view more" wall that requires login are technically scrapable but you should not, because Facebook's ToS treats login-walled content as private.

You cannot scrape personally identifying information about commenters and republish it. The display name and public profile picture of a comment are visible in the public feed, but you should not be building a database of "people who commented on creator X's post about Y" and selling it to anyone. That is a privacy violation regardless of where the data sits.

You cannot scrape and republish the raw post content as your own. Scraping is for analysis, not for content theft.

### The legal posture, stated plainly

Public data only. Respect ToS rate limits. Do not impersonate the creators you study. Do not republish their words. Use the data to learn the patterns, then write your own posts that fit the patterns.

That is the entire ethical frame. We will revisit it in Part 7 with a checklist.

---

## Part 2, The Apify Stack and Why It Wins

You have two options for scraping Facebook in 2026. Roll your own headless-browser scraper with Puppeteer or Playwright, or use a managed actor service like Apify.

I have built both. Apify wins. It is not close.

### Why managed beats DIY

Facebook's anti-scrape posture has gotten serious. The DOM changes weekly. The class names are obfuscated and rotated. Captcha walls trigger after roughly 30 requests from the same IP. Some content is gated behind login walls that require session cookies you cannot easily script around without violating ToS.

Writing your own scraper means signing up to maintain it. Forever. Every time Facebook ships a frontend change, your scraper breaks and you spend a Saturday tracing through a minified bundle to find the new selectors. Every time your IP gets flagged, you swap proxies. Every time the captcha pattern changes, you rebuild that path.

Apify Actors are managed scrapers maintained by Apify and the actor authors. When Facebook ships a DOM change, the actor maintainers patch it within days. The proxy rotation is built in. The captcha handling is built in. You pay them to deal with the maintenance burden, and the price of that maintenance is shockingly low.

### The free tier ($5 a month per account)

Every Apify account ships with $5 of free credits per month. That refills automatically on the first of the month. You do not need a credit card to claim the free tier. You verify your email and you are in.

$5 sounds tiny until you do the math on the actual actors.

The Facebook Posts Scraper bills at roughly $5 per 1,000 posts on the free tier. So one free-tier account can pull about 1,000 posts a month before it hits zero. Two accounts pulls 2,000. Three pulls 3,000. The rotation strategy in Part 3 is built around this arithmetic.

The Facebook Comments Scraper bills at $2.50 per 1,000 comments. Comments are cheaper than posts because there is less per-item processing.

For most indie operators studying a niche, $5 a month is enough. You scrape one creator in depth, then run analysis. You scrape another the next month. You build the dataset over a quarter, not in a single overnight batch.

### The 3 actors that matter

Apify ships hundreds of actors. For Facebook content-strategy work, three of them carry the entire load.

**1. Facebook Posts Scraper** (`apify/facebook-posts-scraper`). Input is a list of public page URLs and a date range. Output is a JSON array of posts, each with text, URL, timestamp, like count, comment count, share count, reaction breakdown (like/love/haha/wow/care/sad/angry counts), media URLs, video transcripts where available, and external link metadata. This is the workhorse. 90 percent of your scraping budget goes here.

**2. Facebook Post Scraper** (`apify/facebook-post-scraper`). Singular. Input is a single post URL. Output is the deep version of that post including all visible engagement metrics. Useful when you have already pulled a list of post URLs from Posts Scraper and you want richer data on the top 50.

**3. Facebook Comments Scraper** (`apify/facebook-comments-scraper`). Input is a post URL. Output is the comment thread including nested replies up to 3 levels, with commenter display name, comment text, like count, timestamp, and threading depth. Use this to study which posts spark discussion, which arguments get repeated, and how the original poster responds in the comments (which is where most thread-format creators deliver the actual value).

For a first pass, you only need actor 1. Add actor 3 once you want to study comment behaviour.

![Apify stack architecture diagram showing the 5 stages from Apify Actors through Free Tier, Account Rotation, JSONL Output, to Analysis Pipeline](embedded-visuals/embedded-1.jpg)

---

## Part 3, Free-Account Rotation Strategy

Here is the honest version. The Apify free tier is generous, and at small volume you can stay free indefinitely if you rotate accounts. This is not a hack. Apify's Terms allow one account per email address. Multiple humans in a household legitimately have multiple email addresses. Indie operators in startup mode with no revenue legitimately need the free tier to validate before they pay.

If you are running this at scale for a client engagement, pay for a Starter plan. It is $29 a month and it removes the headache. The rotation pattern is for solo builders in pre-revenue mode.

### The arithmetic

One free account: ~1,000 posts a month before credits run out.

Two free accounts: ~2,000 posts a month.

Three free accounts: ~3,000 posts a month, which is more than you need for any single niche-study project.

I ran my 1,400-post pull across two accounts. Account A handled the first 4 creators (~700 posts). Account B picked up the last 4 (~700 posts). Total spend: zero dollars, total time: about 90 minutes of unattended runtime.

### The pre-warming sequence for new accounts

Every new Apify account needs three steps before it is useful. Skip any of these and your first scrape fails or stalls.

**Step 1, verify the email.** You cannot run actors on an unverified account. Apify sends a verification email within minutes. Click through it.

**Step 2, claim the free credits.** New accounts get the $5 free credit allocation automatically, but it sometimes does not appear in the Billing dashboard until you visit the Plans page. Visit Console > Billing > Plans. The free tier should show as active with $5 of available credits. If it does not, click "Activate Free Plan" once.

**Step 3, install the starter actor.** Go to the Apify Store, find Facebook Posts Scraper, and click "Try for free." This adds the actor to your account so the API can call it. If you skip this step, your script will throw a 404 when it tries to invoke the actor by ID.

Do all three steps for each account before you run anything.

### The rotation script

The rotation logic is simple. Before you start a job, check the balance on Account A. If the balance is above the estimated cost of the job, run on Account A. If it is below, switch to Account B. If Account B is also low, fail fast and tell the operator to add another account or wait until the first of the month.

![Free-account rotation flow diagram with balance check, decision diamond, and switch-account loop back to balance check](embedded-visuals/embedded-2.jpg)

```python
from apify_client import ApifyClient
import os

ACCOUNTS = [
    {"name": "primary", "token": os.getenv("APIFY_TOKEN_A")},
    {"name": "secondary", "token": os.getenv("APIFY_TOKEN_B")},
]

def get_balance(token):
    client = ApifyClient(token)
    user = client.user().get()
    return float(user.get("balance", 0) or 0)

def pick_account(estimated_cost_usd):
    for acct in ACCOUNTS:
        balance = get_balance(acct["token"])
        print(f"{acct['name']}: ${balance:.2f}")
        if balance >= estimated_cost_usd:
            return acct
    raise RuntimeError(
        "All accounts low. Add a third account or wait for monthly refill."
    )
```

The cost estimate is straightforward. Posts Scraper bills around $0.005 per post on the free tier (the listed $5 per 1,000 number, plus a $0.006 actor-start fee per run). For a 200-post pull, your estimate is roughly $1.00 to $1.20. Pad it to $1.50 for safety.

### When you should pay instead

Three signals tell you to upgrade.

You are running this for a client and a $29 spend is invisible against the engagement fee. Pay.

You need more than 3,000 posts a month consistently. Rotation gets clunky past 3 accounts. Pay.

You need date-filtered scrapes (only posts newer than X). The date filter add-on costs an extra $2 per 1,000 posts on free tier and is included in Starter. Pay.

For everything else, rotation is fine.

---

## Part 4, The 50-Line Production Scraper

Here is the entire scraper. One file. Save as `scrape.py` and we will run it after the walkthrough.

```python
"""scrape.py - pull public Facebook posts via Apify and write JSONL."""
import os, json, time
from pathlib import Path
from apify_client import ApifyClient

ACTOR_ID = "apify/facebook-posts-scraper"
OUT_DIR = Path("scraped_data")
OUT_DIR.mkdir(exist_ok=True)

PAGES = [
    "https://www.facebook.com/creator-one-public-page/",
    "https://www.facebook.com/creator-two-public-page/",
    # add the public page URLs of the 8 creators you want to study
]

def estimate_cost(num_pages, posts_per_page=200):
    return num_pages * posts_per_page * 0.005 + num_pages * 0.006

def scrape_page(client, page_url, posts_per_page=200, retries=3):
    run_input = {
        "startUrls": [{"url": page_url}],
        "resultsLimit": posts_per_page,
        "captionText": True,
    }
    for attempt in range(1, retries + 1):
        try:
            run = client.actor(ACTOR_ID).call(run_input=run_input)
            posts = list(client.dataset(run["defaultDatasetId"]).iterate_items())
            print(f"  ok: {len(posts)} posts from {page_url}")
            return posts
        except Exception as e:
            print(f"  attempt {attempt} failed: {e}")
            if attempt == retries:
                raise
            time.sleep(15 * attempt)

def main():
    token = os.environ.get("APIFY_API_TOKEN")
    if not token:
        raise SystemExit("Set APIFY_API_TOKEN in .env")
    client = ApifyClient(token)
    user = client.user().get()
    balance = float(user.get("balance", 0) or 0)
    cost = estimate_cost(len(PAGES))
    print(f"balance: ${balance:.2f}, estimated cost: ${cost:.2f}")
    if balance < cost:
        raise SystemExit("Insufficient balance. Switch accounts or wait.")
    out_path = OUT_DIR / f"posts_{int(time.time())}.jsonl"
    with out_path.open("w", encoding="utf-8") as f:
        for url in PAGES:
            print(f"scraping {url}")
            for post in scrape_page(client, url):
                post["_source_page"] = url
                f.write(json.dumps(post, ensure_ascii=False) + "\n")
    print(f"wrote {out_path}")

if __name__ == "__main__":
    main()
```

That is 50 lines counting the imports and the comment block. It does the entire job.

### Section by section

**The imports and constants.** Standard library plus `apify-client`. The actor ID is the official Apify Facebook Posts Scraper. Output goes to a `scraped_data/` directory next to the script.

**The PAGES list.** Drop the public page URLs of the creators you want to study. The script does not care how many you put in the list. It will scrape each in sequence and write everything to a single timestamped JSONL file.

**`estimate_cost`.** Multiplies pages by post-per-page target by the per-post billing rate, plus a per-run actor-start fee. Errs on the conservative side. Use it before you call the actor so you do not get halfway through and run out of credits mid-batch.

**`scrape_page`.** Wraps the actor call with retry logic. Three attempts, exponential backoff (15 seconds, 30 seconds, 45 seconds). Most transient failures are Apify infrastructure blips that resolve on retry. If it fails three times in a row, something real is wrong and you want it to surface, not silently swallow.

**`main`.** Loads the token from environment, checks balance, refuses to run if balance is below estimated cost, then loops through pages and writes each post as a JSONL line. The `_source_page` field is added so downstream analysis can group posts by creator without parsing URLs out of the post data.

### The .env file

Create a `.env` file next to the script with your Apify token:

```
APIFY_API_TOKEN=your_apify_token_here
```

Get the token from Console > Settings > Integrations > API tokens. Click "Create new token" and give it a descriptive name like "facebook-scraper-local."

Run the script with `python scrape.py` and you will get a JSONL file in `scraped_data/` containing every post it pulled. Each line is one post, ready to pipe into Part 5.

---

## Part 5, Data Pipeline From Scrape to Insight

Raw JSONL is not insight. You need to clean it, load it into something queryable, and run the queries that surface signal.

### The cleaning step

Three operations cover almost every cleaning case.

**Dedupe by post ID.** Apify occasionally returns the same post twice if it appears in multiple page sections. Group by `postId` and keep one copy per ID.

**Drop deleted posts.** Sometimes a post is in the feed but the text is empty because the creator removed it. Filter out anything with no `text` field or a text length under 5 characters.

**Normalise timestamps to UTC.** Apify returns ISO-8601 timestamps in the page's timezone. Parse them as UTC and store as Unix epoch seconds. Makes time-of-day analysis trivial later.

```python
import json
from datetime import datetime
from pathlib import Path

def clean(in_path, out_path):
    seen = set()
    with Path(in_path).open(encoding="utf-8") as f_in, \
         Path(out_path).open("w", encoding="utf-8") as f_out:
        for line in f_in:
            post = json.loads(line)
            pid = post.get("postId")
            text = (post.get("text") or "").strip()
            if not pid or pid in seen or len(text) < 5:
                continue
            seen.add(pid)
            ts = post.get("time")
            post["_ts_epoch"] = int(datetime.fromisoformat(
                ts.replace("Z", "+00:00")
            ).timestamp()) if ts else None
            f_out.write(json.dumps(post, ensure_ascii=False) + "\n")
```

### Loading into DuckDB in 6 lines

DuckDB reads JSONL natively. You do not need a schema. You do not need to load it into Postgres. You do not need a notebook. You need 6 lines.

```python
import duckdb
con = duckdb.connect("posts.duckdb")
con.execute("""
    CREATE OR REPLACE TABLE posts AS
    SELECT * FROM read_json_auto('scraped_data/cleaned/*.jsonl')
""")
print(con.execute("SELECT COUNT(*) FROM posts").fetchone())
```

That gives you a queryable table called `posts` with every column DuckDB inferred from the JSON. From here, the queries do the heavy lifting.

### The 5 queries that surface signal

![Insight queries map showing the 5 query tiles: Top Hooks, Engagement By Format, Posting Time, Viral Velocity, and Comment Ratio with sample output shapes](embedded-visuals/embedded-3.jpg)

**Query 1, Top hooks.** What is the first line of the highest-engagement posts?

```sql
SELECT
    SUBSTRING(text FROM 1 FOR POSITION(CHR(10) IN text || CHR(10)) - 1) AS hook,
    likesCount + commentsCount + sharesCount AS engagement
FROM posts
WHERE LENGTH(text) > 50
ORDER BY engagement DESC
LIMIT 50;
```

This pulls the first line of each post (everything before the first newline) and ranks by total engagement. Read the top 50 hooks side by side and the patterns become obvious. You will see the year-opener pattern, the "Unpopular opinion" pattern, the "Most people get this wrong" pattern, and roughly 4 others depending on the niche.

**Query 2, Engagement by post format.** Text vs image vs video vs link share.

```sql
SELECT
    CASE
        WHEN media IS NOT NULL AND media != '[]' THEN 'media'
        WHEN link IS NOT NULL THEN 'link_share'
        ELSE 'text_only'
    END AS format,
    COUNT(*) AS posts,
    AVG(likesCount + commentsCount + sharesCount) AS avg_engagement
FROM posts
GROUP BY format
ORDER BY avg_engagement DESC;
```

You will probably find that text-only posts dominate engagement. Most operators do not believe this until they see it in their own creator data.

**Query 3, Posting time patterns.** Day-of-week and hour-of-day.

```sql
SELECT
    EXTRACT(DOW FROM TO_TIMESTAMP(_ts_epoch)) AS day_of_week,
    EXTRACT(HOUR FROM TO_TIMESTAMP(_ts_epoch)) AS hour,
    AVG(likesCount + commentsCount) AS avg_engagement
FROM posts
WHERE _ts_epoch IS NOT NULL
GROUP BY day_of_week, hour
ORDER BY avg_engagement DESC
LIMIT 20;
```

The top 20 day-hour combinations tell you when this creator's audience is awake and engaged. If you are operating in the same timezone, these are the slots you steal.

**Query 4, Viral velocity.** Likes per hour in the first 6 hours.

This one needs a little more setup because Apify does not give you per-hour engagement, just the current totals. But you can approximate viral velocity by looking at the ratio of likes to age-of-post for posts that are at least 7 days old (the engagement curve has flattened by then).

```sql
SELECT
    text,
    likesCount,
    (NOW() - TO_TIMESTAMP(_ts_epoch))::INTEGER AS age_seconds,
    likesCount * 3600.0 / GREATEST((NOW() - TO_TIMESTAMP(_ts_epoch))::INTEGER, 3600) AS likes_per_hour
FROM posts
WHERE _ts_epoch < EXTRACT(EPOCH FROM NOW() - INTERVAL '7 days')
ORDER BY likes_per_hour DESC
LIMIT 30;
```

The posts at the top of this list went viral. Read them and figure out what they have in common.

**Query 5, Comment-to-like ratio.** Discussion versus applause.

```sql
SELECT
    text,
    likesCount,
    commentsCount,
    commentsCount * 1.0 / GREATEST(likesCount, 1) AS comment_ratio
FROM posts
WHERE likesCount > 50
ORDER BY comment_ratio DESC
LIMIT 30;
```

Posts at the top of this list sparked argument. They either had a contrarian claim, a direct question, or a controversial reframing. These are the posts you study when you want to write a discussion-spawning post deliberately.

---

## Part 6, Building a Voice Profile From 1,400 Posts

Insight queries are useful. A voice profile is more useful. The voice profile is what you actually feed to a Claude or GPT system prompt to get drafts in someone's recognisable tone.

A voice profile is five tables. Build them once per creator. Bake the output into a system prompt.

### Table 1, Frequency-of-phrase

What 3-grams and 5-grams appear repeatedly in this creator's posts? These are their signature phrases. The ones you cannot fake.

```python
from collections import Counter
import re

def ngrams(text, n):
    words = re.findall(r"\w+", text.lower())
    return [" ".join(words[i:i+n]) for i in range(len(words) - n + 1)]

def top_phrases(posts, n=3, top_k=30):
    counter = Counter()
    for post in posts:
        counter.update(ngrams(post["text"], n))
    return counter.most_common(top_k)
```

Run for n=3, n=4, n=5. Strip out generic phrases (the top of the list will be filler like "is going to" and "the way you"). The interesting phrases sit between rank 10 and rank 50. Things like "here's the thing" or "real talk" or "I've said this before" or "let me be direct."

Those are the phrases that go straight into the system prompt as recurring lexicon.

### Table 2, Sentence-length distribution

How often does this creator use short punchy sentences versus medium versus long? Calculate the histogram.

```python
def sentence_lengths(posts):
    buckets = {"short": 0, "medium": 0, "long": 0, "very_long": 0}
    for post in posts:
        for sent in re.split(r"[.!?]+", post["text"]):
            n = len(sent.split())
            if n < 4: continue
            if n <= 8: buckets["short"] += 1
            elif n <= 18: buckets["medium"] += 1
            elif n <= 30: buckets["long"] += 1
            else: buckets["very_long"] += 1
    return buckets
```

Some creators run 60 percent short, 30 percent medium, 10 percent long. They sound punchy. Others run 20/40/30/10 and they sound conversational. The distribution goes into the system prompt as a target rhythm.

### Table 3, Emoji usage

Which emojis does this creator actually use, how often, and in what position (start of post, middle, end)? Top 10 emojis with frequency counts. This is what makes a creator's posts immediately recognisable when you scroll past them.

### Table 4, Opening pattern

Group posts by the type of first 5 words. You will find roughly 6 to 8 buckets per creator. "I [action]." "Most people [verb]." "Year. I was..." "Unpopular opinion:" "Quick question:" and so on. Count which buckets appear in their top 50 highest-engagement posts. Those are the openings to imitate.

### Table 5, CTA shape

How does this creator end their posts? Do they ask a question, drop a "comments below" tag, link to their lead magnet, or end on a one-line declaration with no CTA at all? Pull the last 100 characters of every post in the top 50 by engagement and bucket them. The most common CTA shape becomes the default ending pattern in your system prompt.

### Baking it into a system prompt

The five tables get summarised into a system prompt block. Something like this.

```
You are writing in the voice of [Creator Persona Reference].

Sentence rhythm target:
- Short (under 8 words): 60 percent
- Medium (9-18 words): 28 percent
- Long (19-30 words): 9 percent
- Very long (30+): 3 percent

Recurring phrases this voice uses (use 1 to 2 per post, not more):
- "Here's the thing"
- "Real talk"
- "Let me be direct"
- "Most [people/coaches/agencies] get this wrong"

Opening pattern (pick one per post):
1. Year-opener: "[Year]. I was [situation]."
2. Contrarian: "Unpopular opinion: [claim]"
3. Direct question: "Quick question: [question]"

Emoji usage: 0 to 2 per post. Approved set: [list from Table 3].

CTA shape: end on a question that invites a one-word response, or "Drop a [emoji] if you've been there."
```

That prompt, paired with a writing brief, will produce drafts that sound recognisably like the studied creator without ever copying their actual words. You are training the model on the underlying patterns, not the surface text. That is the difference between voice study and content theft.

---

## Part 7, Compliance, Ethics, and Sustainability

Three buckets to keep this work honest and durable.

### Compliance, the do's

- Scrape only public data. Pages, public posts, public comments on public posts.
- Respect Apify's rate limits. The actors handle most of this for you. Do not try to outsmart them by parallel-running 50 actors at once.
- Use a placeholder `.env` file in any code you ship publicly. Real tokens never go into a repo.
- Re-read Apify's Terms of Service at signup and once a year. They evolve.
- Use the data for analysis. Build voice profiles, build engagement benchmarks, build pattern libraries. That is the legitimate use.

### Compliance, the don'ts

- Do not scrape private profiles, closed groups, or login-walled content. The technical workarounds exist. The legal posture does not.
- Do not republish raw scraped post text as your own content. Scraping is for analysis, not for content theft.
- Do not build databases of personally identifying information about commenters and sell or share them. Public visibility of a comment does not make the commenter's identity yours to monetise.
- Do not impersonate the creators you study. You are learning the patterns. You are writing in your own voice with structural inspiration.
- Do not run the scraper in a loop polling live feeds. That is what triggers IP bans and ToS strikes.

![Compliance checklist with two columns: DO list including scrape public posts only and respect rate limits, DO NOT list including scrape private profiles and store commenter PII](embedded-visuals/embedded-4.jpg)

### Sustainability

This work has a half-life. A scraped voice profile from 6 months ago is stale. Creators evolve. Their audience evolves. The platform evolves.

The sustainable cadence is to re-scrape every 90 days. One Sunday afternoon a quarter, you run the rotation script across the same 8 creators, regenerate the 5 voice profile tables, and update your system prompts. Anything more frequent is wasted credits and ToS exposure. Anything less frequent and your data drifts off the current voice.

If you are running this for a client engagement, set a quarterly calendar reminder. Treat the voice profile like any other dataset that needs periodic refresh.

### The Apify ToS angle

Apify's Terms allow free-tier accounts. They allow account holders to run the actors made available to them. They do not allow you to circumvent paid tiers via automated mass-account creation, nor to abuse their infrastructure with parallel runs that exceed reasonable indie use.

Two free accounts run by the same human, used in serial rotation for a personal niche-study project, sit comfortably in the spirit of the free tier. Twenty free accounts run by a script for a paying client, used to dodge the Starter plan, do not. You know which side of that line you are on.

Pay when you should. The $29 Starter plan is not the obstacle you think it is. The data is worth it.

---

## What ships in the GitHub repo

The repo at github.com/AI-BrandFactory/facebook-scraping-starter-pack ships the working stack.

- `scrape.py`: the 50-line scraper from Part 4.
- `rotate.py`: the multi-account balance check and account picker from Part 3.
- `clean.py`: the dedupe-and-normalise step from Part 5.
- `analyze.py`: the 5 SQL queries wrapped as Python functions, plus the voice profile builders from Part 6.
- `.env.example`: the placeholder env file with `APIFY_API_TOKEN=your_apify_token_here` and the rotation slots.
- `requirements.txt`: pinned versions of `apify-client` and `duckdb`.
- `README.md`: the setup walkthrough.

Clone it on a Sunday. Get a usable voice training set by the following weekend.

---

## A quick note on the niche I studied

I picked 8 creators in the online-business space. High-engagement Facebook pages, all public, all individuals who post consistently. The dataset I pulled became the training set for a content engine that now ships 30 posts a week in a voice that consistently passes AI detection on first run.

The same methodology works for any niche where the creators post on public Facebook pages. SaaS founder content. Real estate operators. Fitness coaches. Local home-service businesses. The pattern recognition layer is identical. The voice you train is whatever you study.

That is the whole pipeline.

---

> **Want more like this?** AI BrandFactory is the free playbook library for founders, marketers, and operators who want shipping-grade frameworks instead of theory. Browse the full set at [aibrandfactory.com](https://www.aibrandfactory.com).

---

## Built by AI BrandFactory

This playbook is part of AI BrandFactory's open toolkit. Production-grade systems, frameworks, and templates for founders, agency operators, marketers, and developers shipping AI-powered businesses in 2026.

### What else is in the library

50+ playbooks across content, copy, ads, SaaS, agency operations, AI systems, and more. All free, all production-grade, all packaged for solo operators.

Browse the full set: [**files.aibrandfactory.com/playbooks**](https://files.aibrandfactory.com/playbooks)

### What we built it for

We ship lead magnets that beginners can use and pros can adapt. Every playbook in the library follows the same standards: no AI fluff, no consultancy speak, real source attribution, working code or templates where applicable, and beginner-friendly explanations layered with operator-grade depth.

### How to use this

- Read it through once
- Pick the 1 to 2 things that apply to your project right now
- Ship them this week
- Come back for the next layer when you are ready

### License

Free to use with attribution. Adapt freely. Cite back to AI BrandFactory when you publish, train, or remix.

### Stay in touch

[**aibrandfactory.com**](https://www.aibrandfactory.com) for new playbooks every week.

[**github.com/AI-BrandFactory**](https://github.com/AI-BrandFactory) for the open-source repos.

Questions, feedback, or you have shipped something cool with this? [**piyush@winmassiveimpact.com**](mailto:piyush@winmassiveimpact.com).

---

*Built with care by the AI BrandFactory team.*
