# Facebook Scraping Starter Pack

I scraped 1,400+ posts from 8 top Facebook creators using only Apify free credits, and the data became the training set for a content engine that ships 30 posts a week. The 50-line scraper, the free-account rotation script, the SQL queries that surface the highest-signal insights, and the analysis pipeline that turns scraped JSONL into a voice profile a Claude or GPT system prompt can actually use.

---

> **Part of the AI BrandFactory open toolkit.**
> Free to use and adapt with attribution.
> More tools, templates, and AI systems at [aibrandfactory.com](https://www.aibrandfactory.com)

---

## What's Inside

- Why scraping public Facebook posts is the cheapest content-strategy data in 2026. What a top creator's feed shows (hooks, structure, cadence, engagement by format). What you cannot scrape (private, behind logins, PII). Legal posture: public data only, respect rate limits, no impersonation.
- The Apify stack and why it wins over rolling your own. Apify Actors are managed scrapers that handle rotating proxies, captcha walls, and Facebook DOM changes. Free tier ships $5/month per account. The 3 actors that matter for Facebook (Pages, Post, Comments) and when to reach for each.
- The free-account rotation strategy. How indie operators pull 1,400+ posts on the free tier across accounts. The rotation script that watches balance and switches when one runs out. Three pre-warming steps (verify email, claim credits, install actor). For indie operators, not enterprise.
- The 50-line production scraper. A single-file Python script using requests plus apify-client. Balance check, actor invocation, JSONL output, retry logic. Full code in one block plus a section-by-section walkthrough. Drop your token into .env, point at creator pages, run once.
- The data pipeline that turns JSONL into insight. Cleaning (dedupe by post ID, drop deleted, normalise to UTC). Load into SQLite or DuckDB in 6 lines. 5 queries that surface the highest-signal patterns: top hooks, engagement by format, posting times, viral velocity, comment-to-like.
- Building a voice profile from 1,400 scraped posts. The pipeline that turns raw scrape data into a voice pack a model can use. Phrase frequency tables. Sentence-length distribution. Emoji patterns. The 5 traits that make a creator distinct. How to bake output into a Claude or GPT prompt.

## Files

- `playbook.md` — full playbook source in Markdown
- `playbook.pdf` — rendered PDF for download / sharing
- `copy.json` — title, hook, benefits, schema for re-publishing
- `image-prompts.json` — Gemini prompts for the brand 4 images (cover, hero, og, notion-cover)
- `embedded-prompts.json` — Gemini prompts for the embedded tactical visuals


## Read or Download

- Live page: [files.aibrandfactory.com/playbooks/facebook-scraping-starter-pack](https://files.aibrandfactory.com/playbooks/facebook-scraping-starter-pack)
- Notion duplicatable template: [https://massiveimpact.notion.site/Facebook-Scraping-Starter-Pack-34ffb27e663481c5b315fa5500361c35](https://massiveimpact.notion.site/Facebook-Scraping-Starter-Pack-34ffb27e663481c5b315fa5500361c35)

## Use

Fork this repo, edit `playbook.md` for your own audience or customize the prompts in `image-prompts.json` to re-skin for your brand. Attribution required per LICENSE.

## License

Free to use with attribution. See [LICENSE](LICENSE) for details.

Built by [AI BrandFactory](https://www.aibrandfactory.com), tools and systems for AI-powered content businesses.
