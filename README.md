# ads-blueprint-audit

Find it, price it, fix it. One Claude Code command that reads your Google Ads account through the API, puts a dollar figure on every leak, builds a dashboard you can actually read, then fixes the list after one approval. Dry runs shown, nothing enabled, nothing deleted, your ads and pages never rewritten.

Want the walkthrough, more free blueprints and the prompts from my other videos? Join the [free Automatable community](https://jonocatliff.com/skool-free/github/ads-blueprint-audit).

```
git clone https://github.com/youtube-jono/ads-blueprint-audit.git
cd ads-blueprint-audit
python3 -m pip install -r requirements.txt
python3 -m playwright install chromium
cp .env.example .env
claude
/audit
```

Needs Claude Code and Python 3.10 or newer.

## Connect Google Ads first (once, about 10 minutes)

The audit reads your account through the Google Ads API. Five values go in `.env`, and there is no developer token any more (Google retired them on 10 September 2026):

1. A Google Cloud project with the Google Ads API enabled and Explorer access. The click-by-click walkthrough is the Claude Code master class on my channel: https://youtube.com/@jonocatliff
2. An OAuth desktop client from that project, downloaded as `credentials.json` into this folder
3. `python3 code/get_refresh_token.py` - sign in, paste the printed token into `.env`
4. `python3 code/list_accounts.py` - every account you can reach, with spend. Put the one to audit in `.env`
5. `python3 code/test_connection.py` - green means go

Stuck on an error? Every one is in `references/google-ads-setup.md` with its fix, and Claude reads that file when you paste the error. Optional: a free PageSpeed Insights key (`PAGESPEED_API_KEY` in `.env`) adds Lighthouse speed scores for your landing pages.

## What `/audit` does

- Reads everything: tracking, settings, campaigns and ad groups, ads and assets, landing pages, keywords and search terms, budgets, Google's auto-apply
- Prices every finding in dollars, worst first, each with a certainty grade
- Writes `audit-report.html` (the dashboard), `audit-report.md` (the checklist) and `context/audit-results.md` (the findings)
- Waits for your go on the report, then fixes every scripted item, dry run first, one tick per verified fix
- Walks the clicks only you can make one at a time, and verifies each one through the API

Built for local service businesses. E-commerce or something else? It still runs - take the thresholds with a grain of salt.

Some fixes route to commands in the full blueprint (landing pages, ad copy, keyword restructures, the daily search-terms pass). Claude names them on the checklist and leaves them for you. Everything I teach publicly is free. The rest lives in the community: https://jonocatliff.com/skool-free/github/ads-blueprint-audit

The paid community helps you optimize it: the full 18-part landing page, the daily search-terms pass, the fortnightly ad tests, and 5 live calls a week with me. Get started on a free 7-day trial: https://jonocatliff.com/skool/github/ads-blueprint-audit
