# Questions & blockers for Skandi

Agents: add new items under "Open" (one line each, dated, with your agent name). Never duplicate an open item.
Skandi: write your answer after `→` and move the item to "Answered".

## Open
- 2026-11-15 | setup | Google Search Console isn't connected. Please verify turfcalculator.com.au (Domain property via DNS TXT) and submit https://turfcalculator.com.au/sitemap.xml — without it the agents can't see real rankings/queries. →
- 2026-11-15 | setup | Open SEO connector needs re-authenticating in Claude (Settings → Connectors) so agents get keyword volumes and SERP data. → _(2026-11-23 strategist: it's connected now, but the account shows 0 credits and no Search Console property linked — volumes/positions still unavailable. Add credits, or link GSC in Open SEO → project → Search performance, which is free.)_
- 2026-11-15 | setup | Where is the site hosted (Netlify / Cloudflare Pages / other)? Confirm a merge to `main` auto-deploys. → _(2026-11-30 strategist: Netlify's bot posts "Deploy Preview for turfcalc ready" on PRs #3 and #4, so it looks like Netlify — please just confirm production deploys from `main`.)_
- 2026-11-17 | writer | Please merge PR #3 ("Set up the SEO/GEO agent team") — GitHub → Pull requests → #3 → "Merge pull request". Until it's on main there's no guides section, template or AGENTS.md, so the writer can't publish (Brisbane prices guide + /turf-prices-australia refresh are queued and ready). Merge PR #2 first if you want llms.txt too. → _(2026-11-30 strategist: week 3 blocked. All three open PRs are conflict-free right now — suggested order #2 → #3 → #4; the engineer rebases #4 if its 1-line sitemap overlap with #3 conflicts. _(2026-12-07 strategist: week 4 blocked. #2, #3, #4, #5 all report mergeable/clean today — order #2 → #3 → #4 → #5.)_ _(2026-12-14 strategist: week 5 blocked. #2, #4, #5 clean; #3 shows mergeable "unknown" (GitHub still computing after the 2026-12-11 log commit) — no known conflict. Same order.)_
- 2026-11-23 | strategist | The agent sandbox can't reach turfcalculator.com.au (proxy refuses the host), so no agent can check the live site or confirm a merge deployed. If you want that, add `turfcalculator.com.au` to allowed domains (claude.ai → Settings → Capabilities). →
- 2026-12-03 | engineer | Two technical PRs are waiting for your merge: #4 (sitemap lastmod + Updated dates + callout fix) and #5 (WebApplication schema on the two calculators, head-only). Suggested order after #2 → #3: #4, then #5. The engineer won't open more seo/* PRs until one lands. →

## Answered
