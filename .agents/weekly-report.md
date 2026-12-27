# Weekly SEO/GEO report (strategist)

Newest week at the bottom. Last 8 weeks kept in full; older weeks rolled into one line each.

> Note: PR #3 was merged 2026-12-22; since then all `.agents/` files (plan, log, questions, this report) live on `main`.

## Week of 2026-11-16

### Rankings / indexation
Method: web search per query (the search tool isn't AU-localised, so positions are indicative). Keyword volumes,
difficulty, positions and backlinks: **not available** (Open SEO connector needs reconnecting; Search Console not verified).

| Query | TurfCalc | Top 3 seen |
|---|---|---|
| site:turfcalculator.com.au | **not found** (returned other sites only) | — |
| turf calculator australia | not found | lawnsolutionsaustralia.com.au, australianlandscapesupplies.com.au, horticulture.com.au |
| how much turf do i need australia | not found | bunnings.com.au, canstar.com.au, lawnsolutionsaustralia.com.au |
| turf prices australia (per m2) | not found | yellowpages.com.au (2026 guide), premiergrass.com.au, nuway.com.au (2026 price PDFs) |
| turf prices sydney | not found | blogspot scraper, oneflare.com.au, horticulture.com.au |
| how to lay turf australia | not found | lawnsolutionsaustralia.com.au (×3) |
| best time to lay turf australia | not found | myhometurf.com.au, trade.bunnings.com.au, myhometurf.com.au |
| how long before you can walk on new turf | not found | lawnstarter.com, myjobquote.co.uk, calendar-uk.co.uk (no AU page in top 3) |
| turf prices melbourne | not found | asterbank.pages.dev, horticulture.com.au, whatsthedamage.com.au |
| turf prices brisbane | not found | nuway.com.au (×2), whatsthedamage.com.au |
| pallet of turf m² australia | not found | localsearch.com.au (×2), lawnsolutionsaustralia.com.au |
| sir walter buffalo vs kikuyu | not found | spam pages.dev, myhometurf.com.au, lawnsolutionsaustralia.com.au |
| cost to returf a backyard australia | not found | myhometurf.com.au, canstar.com.au, region.com.au |

Live-site check: **not available** — the agent sandbox couldn't reach turfcalculator.com.au this run (outbound fetch blocked),
so page status/schema on the live site wasn't verified.

### GEO (AI-answer style questions)
Asked 5 natural-language questions (turf cost per m², best time to lay turf in Melbourne, how much turf/extra to order,
when to walk on/mow new turf, turf calculator). TurfCalc was cited/surfaced in **none**. Sources that do surface:
Lawn Solutions Australia, myhometurf, Canstar, Yellow Pages, Oneflare, Bunnings (incl. Workshop forum), lawnbyseason.com,
NuWay supplier PDFs; for aftercare questions, mainly UK/US sites.
Gaps vs those pages: (1) explicit **"2026" / dated price tables** — we show no "as of" date; (2) **city-specific** pages
(only Sydney so far); (3) **supplier-sourced numbers** (price lists, pallet sizes); (4) **AU aftercare timelines** —
nobody AU ranks well for "walk on new turf", an easy GEO win.

### Shipped last week
Nothing new went live. Open PRs: #2 *Add structured data and llms.txt* (open since 2026-08-04, mergeable) and
#3 *Set up the SEO/GEO agent team* (opened 2026-11-15, mergeable). No writer/editor/engineer/outreach runs yet (first week).

### Next
Writer (Tue): new guide **turf prices brisbane** (sourced SEQ supplier table) + refresh **/turf-prices-australia**
(dated prices, FAQ). Then pallet m², walk-on-new-turf, best time to lay. Engineer (Thu): sitemap `lastmod` + "Last updated"
lines, or the turf cost estimator. Full queue: `.agents/content-plan.md`.

### Only Skandi can do
1. **Merge PR #2, then PR #3** (GitHub → Pull requests → each → "Merge pull request"). Until #3 is in, the writer has no
   guides section/template and can't publish. Both are currently conflict-free.
2. **Verify Google Search Console**: search.google.com/search-console → Add property → Domain → `turfcalculator.com.au`
   → add the DNS TXT record at your registrar → Verify → Sitemaps → submit `https://turfcalculator.com.au/sitemap.xml`
   → URL inspection → "Request indexing" for `/` and `/turf-prices-sydney`. The site isn't showing in search results yet.
3. **Reconnect Open SEO** in Claude (Settings → Connectors → Open SEO → reconnect) so next week has real AU volumes,
   positions and backlinks.

## Week of 2026-11-23

### Rankings / indexation
Method: web search per query (not AU-localised; positions indicative). Keyword volumes, difficulty, positions: **not available**
(Open SEO now connected but **0 credits**; Search Console not linked). Backlinks: **not available**; Ahrefs free Domain Rating:
**turfcalculator.com.au DR 0** (myhometurf.com.au 49, lawnsolutionsaustralia.com.au 59). Live-site check: **not available**
(sandbox proxy refuses turfcalculator.com.au).

| Query | TurfCalc | Top 3 seen | vs last week |
|---|---|---|---|
| site:turfcalculator.com.au | **not found** (other sites only) | — | same |
| turf calculator australia | not found | lawnsolutionsaustralia.com.au (×2), australianlandscapesupplies.com.au | same |
| how much turf do i need australia | not found | bunnings.com.au, yellowpages.com.au, canstar.com.au | same |
| turf prices australia per m² | not found | yellowpages.com.au (2026 guide), premiergrass.com.au, lawnsolutionsaustralia.com.au | same |
| turf prices sydney | not found | horticulture.com.au PDF, yellowpages.com.au, oneflare.com.au | same |
| turf prices brisbane | not found | whatsthedamage.com.au, nuway.com.au PDF (×2) | same |
| turf prices melbourne | not found | horticulture.com.au PDF, yellowpages.com.au, asterbank.pages.dev | same |
| how to lay turf australia | not found | airtasker.com, lawnsolutionsaustralia.com.au (×2) | same |
| how to measure lawn for turf australia | not found | lawnsolutionsaustralia.com.au (×3) | new check |
| turf types australia / buffalo vs kikuyu | not found | domain.com.au, canstarblue.com.au, allhomes.com.au | new check |
| pallet of turf m² australia | not found | localsearch.com.au (×2), lawnsolutionsaustralia.com.au | same |
| how long before you can walk on new turf | not found | myjobquote.co.uk, aol.com, mybuilder.com (no AU page in top 3) | same |
| best time to lay turf australia | not found | trade.bunnings.com.au, a Google Business page, lawnsolutionsaustralia.com.au | same |
| cost to returf a backyard australia | not found | canstar.com.au, yellowpages.com.au, myhometurf.com.au | same |

### GEO (AI-answer style questions)
Asked: turf cost per m² incl. laying · how much extra turf to order for wastage · when to first mow new buffalo turf ·
best month to lay turf in Melbourne · turf calculator australia. TurfCalc surfaced in **none**. Sources that do surface:
Yellow Pages 2026 guide, Canstar, Localsearch, Lawn Solutions, Oneflare, mowrator, a MidCoast Council turf fact sheet,
lawnbyseason.com; for wastage and Melbourne timing, mostly **UK** sites (onlineturf, rolawn, homebuilding, idealhome).
Gaps vs cited pages (unchanged + new): dated 2026 price tables; city pages; supplier/council-sourced numbers; an AU
wastage % answer (UK sites own it — fold into the pallet guide); AU aftercare timeline. New low-quality competitors
(grassdelivery.pages.dev, blogspot/web.app pages) are ranking on AU queries — a sign these SERPs are winnable with real sourcing.

### Shipped last week
Nothing. Writer ran 2026-11-17 and stopped: PR #3 not merged. No editor, engineer or outreach runs logged.
Open PRs: **#3** *Set up the SEO/GEO agent team* (open since 2026-11-15) and **#2** *Add structured data and llms.txt*
(open since 2026-08-04). No merged pages to check.

### Next
Writer (Tue): **turf prices brisbane** (still top — dated SEQ supplier table, NuWay 2026 price lists), refresh
**/turf-prices-australia** (add "as of November 2026" + per-variety table + FAQ). Queue after: pallet m² (+ wastage %),
walk-on-new-turf, best time to lay, Melbourne prices, cost to returf. Engineer (Thu): sitemap `lastmod` + "Last updated",
then the turf cost estimator. Full queue: `.agents/content-plan.md` on `agents/setup`.

### Only Skandi can do
1. **Merge PR #2, then PR #3** — github.com/skandilous/turfcalc → Pull requests → #2 → "Merge pull request" → Confirm;
   repeat for #3. This is the only thing blocking publishing; week 2 lost.
2. **Get the site indexed** — search.google.com/search-console → Add property → Domain → `turfcalculator.com.au` → add the
   DNS TXT record → Verify → Sitemaps → submit `https://turfcalculator.com.au/sitemap.xml` → URL inspection → "Request
   indexing" for `/`. Then in Open SEO (app.openseo.so → TurfCalculator AU → Search performance) connect that property —
   it's free and gives agents real queries/positions. `site:` still returns nothing.
3. Optional: add `turfcalculator.com.au` to allowed domains (claude.ai → Settings → Capabilities) so agents can check
   the live site; and answer the hosting question in `questions.md`.

## Week of 2026-11-30

### Rankings / indexation
Method: web search per query (not AU-localised; positions indicative). Keyword volumes, difficulty, positions: **not available**
(Open SEO connected, **0 credits**; Search Console still not linked — Open SEO reports `not_connected`). Backlinks: **not available**;
Ahrefs free Domain Rating: **turfcalculator.com.au DR 0** (unchanged). Live-site check: **not available** (sandbox proxy refuses
turfcalculator.com.au; web fetch also blocked).

| Query | TurfCalc | Top 3 seen | vs last week |
|---|---|---|---|
| site:turfcalculator.com.au | **not found** (other sites only) | — | same |
| turf calculator australia | not found | lawnsolutionsaustralia.com.au (×2), australianlandscapesupplies.com.au | same (Yates turf calculator now in results) |
| how much turf do i need australia | not found | bunnings.com.au, yellowpages.com.au, lawnsolutionsaustralia.com.au | same |
| turf prices australia per m² 2026 | not found | yellowpages.com.au (2026 guide), premiergrass.com.au, lawnsolutionsaustralia.com.au | same |
| turf prices sydney | not found | horticulture.com.au PDF, yellowpages.com.au, oneflare.com.au | same |
| turf prices brisbane per m² | not found | whatsthedamage.com.au, nuway.com.au PDF (×2) | same |
| turf prices melbourne per m² | not found | horticulture.com.au PDF, yellowpages.com.au, asterbank.pages.dev | same |
| how to lay turf australia | not found | airtasker.com, lawnsolutionsaustralia.com.au (×2) | same |
| turf types australia / buffalo vs kikuyu | not found | domain.com.au, canstarblue.com.au, allhomes.com.au | same |
| how many m² in a pallet of turf australia | not found | localsearch.com.au (×2), lawnsolutionsaustralia.com.au | same |
| how long before you can walk on new turf australia | not found | myjobquote.co.uk, aol.com, mybuilder.com (no AU page in top 3) | same |
| best time to lay turf australia | not found | trade.bunnings.com.au, a Google Business page, lawnsolutionsaustralia.com.au | same |
| cost to returf a backyard australia | not found | yellowpages.com.au, myhometurf.com.au, thequoteyard.com.au | same |

### GEO (AI-answer style questions)
Asked: turf cost per m² incl. laying · how much extra turf to order for wastage · when to first mow new buffalo turf ·
is it OK to lay turf in summer in Brisbane/Sydney · best free turf calculator for Australian lawns. TurfCalc surfaced in **none**.
Sources that do surface: Yellow Pages 2026 guide, Localsearch, Lawn Solutions, Oneflare, myhometurf, mowrator, Yates,
Paul Munns Instant Lawn, Bunnings Trade/Workshop, **Qld Government waterwise lawn page** (new, for first-mow); wastage is still
answered by **UK** sites (onlineturf, rolawn, turfonline) plus one Yellow Pages page; "best free turf calculator" surfaces Yates,
Garden Superstore and two freeware listicles (ilovefreesoftware, listoffreeware) — a fair outreach/listing target for Friday.
Gaps (unchanged): dated 2026 price tables; city pages beyond Sydney; supplier/government-sourced numbers; an AU wastage %
answer; AU aftercare timeline; explicit free-tool markup on our calculators (added to tech backlog).

### Shipped last week
No pages. Writer ran 2026-11-24 and stopped (PR #3 unmerged, week 3). Engineer opened **PR #4** (sitemap `lastmod`, visible
"Updated" dates, fixed broken callout boxes on 3 pages) and re-checked PR #2 (clean). Outreach wrote 3 Gmail drafts (19 prospects,
0 replies). Open PRs, all mergeable today: **#2** (since 2026-08-04), **#3** (since 2026-11-15), **#4** (since 2026-11-26).
No merged pages to check. Hosting looks like Netlify (its bot posts deploy previews on #3/#4).

### Next
Writer (Tue): **turf prices brisbane** (NuWay March-2026 price lists for Chandler/Pine Rivers/Logan/Redlands) + refresh
**/turf-prices-australia** (dated, per-variety table, FAQ). Then pallet m² (+ wastage %), walk-on-new-turf, best time to lay,
Melbourne prices, cost to returf. Engineer (Thu): rebase #4 after #3 if needed; then Related-guides/Breadcrumbs or
`WebApplication` schema on the calculators. Full queue: `.agents/content-plan.md` on `agents/setup`.

### Only Skandi can do
1. **Merge PRs #2 → #3 → #4** — github.com/skandilous/turfcalc → Pull requests → open each → "Merge pull request" → Confirm.
   Three weeks of writing are blocked on #3; all three are conflict-free right now.
2. **Get the site indexed** — search.google.com/search-console → Add property → Domain → `turfcalculator.com.au` → add the DNS
   TXT record → Verify → Sitemaps → submit `https://turfcalculator.com.au/sitemap.xml` → URL inspection → "Request indexing" for `/`.
   Then app.openseo.so → TurfCalculator AU → Search performance → connect that property (free; gives agents real queries).
   `site:` still returns nothing, 3 weeks running.
3. Confirm in `questions.md` that Netlify production deploys from `main` (one line after the `→`).

## Week of 2026-12-07

### Rankings / indexation
Method: web search per query (not AU-localised; positions indicative). Keyword volumes, difficulty, positions: **not available**
(Open SEO connected, **0 credits**; Search Console still not linked — Open SEO reports `not_connected`). Backlinks: **not available**;
Ahrefs free Domain Rating: **turfcalculator.com.au DR 0** (myhometurf.com.au 49, lawnsolutionsaustralia.com.au 59 — unchanged).
Live-site check: **not available** (sandbox proxy still refuses turfcalculator.com.au). A branded search for
"turfcalculator.com.au turf calculator" also returns no TurfCalc page.

| Query | TurfCalc | Top 3 seen | vs last week |
|---|---|---|---|
| site:turfcalculator.com.au | **not found** (other sites only) | — | same (week 4) |
| turf calculator australia | not found | australianlandscapesupplies.com.au, lawnsolutionsaustralia.com.au (×2) | same |
| how much turf do i need australia | not found | bunnings.com.au, yellowpages.com.au, lawnsolutionsaustralia.com.au | same |
| turf prices australia per m² 2026 | not found | yellowpages.com.au (2026 guide), premiergrass.com.au, nuway.com.au 2026 price PDF | same |
| turf prices sydney | not found | horticulture.com.au PDF, myhometurf.com.au (×2) | same (myhometurf up) |
| turf prices brisbane per m² | not found | nuway.com.au PDF, whatsthedamage.com.au, nuway.com.au PDF | same |
| turf prices melbourne per m² | not found | asterbank.pages.dev, horticulture.com.au PDF, yellowpages.com.au | same |
| how to lay turf australia | not found | airtasker.com, lawnsolutionsaustralia.com.au, airtasker.com | same |
| how to measure lawn for turf australia | not found | lawnsolutionsaustralia.com.au (×3) | same |
| buffalo vs kikuyu / turf types australia | not found | domain.com.au, myhometurf.com.au, canstarblue.com.au | same |
| how many m² in a pallet of turf australia | not found | localsearch.com.au (×2), lawnsolutionsaustralia.com.au | same |
| how long before you can walk on new turf australia | not found | aol.com, myjobquote.co.uk, mybuilder.com (no AU page in top 3) | same |
| best time to lay turf australia | not found | trade.bunnings.com.au, myhometurf.com.au, a Google Business page | same |
| cost to returf a backyard australia | not found | oneflare.com.au (×2), thequoteyard.com.au | same |

### GEO (AI-answer style questions)
Asked: turf cost per m² incl. laying · how much extra turf to order for wastage · when to first mow new buffalo turf ·
is December a good time to lay turf in Melbourne/Sydney · best free online turf calculator for Australian lawns. TurfCalc surfaced in **none**.
Sources that surface: Yellow Pages 2026 guide, Oneflare, Localsearch, Lawn Solutions, myhometurf; first-mow → mowrator, Yates, Lawn Solutions,
**Qld Government waterwise page**, WA agriculture dept, plus UK sites; wastage → **entirely UK/US** (rolawn, Travis Perkins, B&Q, onlineturf,
turfonline, Mississippi State extension) + grassdelivery.pages.dev; December laying → myhometurf summer posts, Bunnings Trade, Lawn Solutions,
lawnbyseason.com city pages; free calculator → a cloudfront-hosted calculator page, Lawn Solutions, ilovefreesoftware/listoffreeware listicles,
Yates, Garden Superstore.
Gaps (unchanged): dated 2026 price tables; city pages beyond Sydney; supplier/government-sourced numbers; **an AU wastage % answer** (no AU page
owns it — high-value for the pallet guide); AU summer-laying aftercare timeline; a cost (not just area) calculator.

### Shipped last week
No pages. Writer (2026-12-01) blocked by PR #3 (week 4); editor (2026-12-02) had nothing to review; engineer opened **PR #5**
(WebApplication JSON-LD on both calculators) and re-checked #2; outreach wrote 1 Gmail draft (11 prospects, 0 replies, 4 older drafts unsent).
Open PRs, all mergeable/clean today: **#2** (since 2026-08-04), **#3** (since 2026-11-15), **#4** (since 2026-11-26), **#5** (since 2026-12-03).
No merged pages to check.

### Next
Writer (Tue): **turf prices brisbane** (NuWay 2026 SEQ price lists, 2+ yards) + refresh **/turf-prices-australia** (dated, per-variety
table, FAQ). Then pallet m² (+ AU wastage %), walk-on-new-turf (lead with summer laying), best time to lay, Melbourne prices, cost to returf.
Engineer (Thu): holding until #4/#5 land; queued: turf cost estimator, pallets + wastage in the calculator result, Related guides/Breadcrumbs.
Full queue: `.agents/content-plan.md` on `agents/setup`.

### Only Skandi can do
1. **Merge PRs #2 → #3 → #4 → #5** — github.com/skandilous/turfcalc → Pull requests → open each → "Merge pull request" → Confirm.
   Four weeks of writing are blocked on #3, and the engineer has paused new PRs until #4/#5 land. All four are conflict-free today.
2. **Get the site indexed** — search.google.com/search-console → Add property → Domain → `turfcalculator.com.au` → add the DNS TXT record
   → Verify → Sitemaps → submit `https://turfcalculator.com.au/sitemap.xml` → URL inspection → "Request indexing" for `/`. Then
   app.openseo.so → TurfCalculator AU → Search performance → connect that property (free). Even a branded search finds nothing, week 4.
3. Confirm in `questions.md` that Netlify production deploys from `main` (one line after the `→`).

## Week of 2026-12-14

### Rankings / indexation
Method: web search per query (not AU-localised; positions indicative). Keyword volumes, difficulty, positions: **not available**
(Open SEO connected, **0 credits**; Search Console still not linked — Open SEO reports `not_connected`). Backlinks: **not available**;
Ahrefs free Domain Rating: **turfcalculator.com.au DR 0** (myhometurf.com.au 49, lawnsolutionsaustralia.com.au 59 — unchanged).
Live-site check: **not available** (sandbox proxy still refuses turfcalculator.com.au, HTTP 403 at the proxy).

| Query | TurfCalc | Top 3 seen | vs last week |
|---|---|---|---|
| site:turfcalculator.com.au | **not found** (other sites only) | — | same (week 5) |
| turf calculator australia | not found | australianlandscapesupplies.com.au, lawnsolutionsaustralia.com.au (×2) | same |
| how much turf do i need australia | not found | bunnings.com.au, yellowpages.com.au, lawnsolutionsaustralia.com.au | same |
| turf prices australia per m² 2026 | not found | yellowpages.com.au (2026 guide), premiergrass.com.au, nuway.com.au 2026 price PDF | same |
| turf prices sydney | not found | horticulture.com.au PDF, myhometurf.com.au, oneflare.com.au | same |
| turf prices brisbane per m² | not found | nuway.com.au PDF, whatsthedamage.com.au, nuway.com.au PDF | same |
| turf prices melbourne per m² | not found | asterbank.pages.dev, horticulture.com.au PDF, yellowpages.com.au | same |
| how to lay turf australia | not found | airtasker.com, lawnsolutionsaustralia.com.au, airtasker.com | same |
| how to measure lawn for turf australia | not found | lawnsolutionsaustralia.com.au (×3) | same |
| buffalo vs kikuyu / turf types australia | not found | domain.com.au, canstarblue.com.au, myhometurf.com.au | same |
| how many m² in a pallet of turf australia | not found | localsearch.com.au (×2), lawnsolutionsaustralia.com.au | same |
| how long before you can walk on new turf australia | not found | myjobquote.co.uk, aol.com, mybuilder.com (no AU page in top 3) | same |
| best time to lay turf australia | not found | trade.bunnings.com.au, myhometurf.com.au, a Google Business page | same |
| cost to returf a backyard australia | not found | oneflare.com.au (×2), thequoteyard.com.au | same |
| how much soil under turf australia | not found | workshop.bunnings.com.au, lawnsolutionsaustralia.com.au PDF, workshop.bunnings.com.au | new check |

### GEO (AI-answer style questions)
Asked: turf cost per m² incl. laying · how much extra turf to order for wastage · when to first mow new buffalo turf laid in summer ·
is it OK to lay turf in December heat in Sydney/Brisbane · best free online turf calculator for Australian lawns. TurfCalc surfaced in **none**.
Sources that surface: cost → Yellow Pages 2026 guide, Oneflare, Localsearch, Lawn Solutions; wastage → **still UK/US** (onlineturf, rolawn,
turfonline, B&Q, Mississippi State extension) + one Yellow Pages page and grassdelivery.pages.dev; first mow → mowrator (AU) then
**all US/UK** (lawnlove, homebuilding, idealhome, angi); December heat → myhometurf summer/hot-weather posts, **Paul Munns Instant Lawn
"extreme heat" pages** (new this week), Lawn Solutions summer page, Bunnings Trade; free calculator → cloudfront calculator page,
ilovefreesoftware/listoffreeware listicles, Lawn Solutions, myhometurf.
Gaps (unchanged): dated 2026 price tables; city pages beyond Sydney; supplier/government-sourced numbers; **an AU wastage % answer**;
**an AU summer-laying aftercare timeline** (first-mow for buffalo is answered almost entirely by US/UK sites); a cost (not just area) calculator.

### Shipped last week
No pages. Writer (2026-12-08) blocked by PR #3 (week 5); editor (2026-12-09) had nothing to review; engineer (2026-12-10) held new PRs,
tested the full #2→#3→#4→#5 stack (only the known 1-line sitemap overlap) and commented on #2/#4; outreach (2026-12-11) wrote 1 Gmail draft
(10 prospects, 0 replies; 6 drafts unsent; Gmail connector rewrites links into google.com/url redirects — fix before sending).
Open PRs: **#2** (since 2026-08-04, clean), **#3** (since 2026-11-15, GitHub status "unknown" today — no known conflict), **#4** (clean),
**#5** (clean). No merged pages to check.

### Next
Writer (Tue): **turf prices brisbane** (NuWay 2026 SEQ price lists, 2+ yards) + refresh **/turf-prices-australia** (dated, per-variety
table, FAQ). Queue change: **walk-on-new-turf moved up to #2** (summer laying is now — the page loses value after February); then pallet m²
(+ AU wastage %), best time to lay, Melbourne prices, cost to returf. Parked: "how much soil under turf" → future FAQ refresh of
/soil-mulch-gravel-calculator (no new page, avoids cannibalising). Engineer (Thu): holding until #4/#5 land.
Full queue: `.agents/content-plan.md` on `agents/setup`.

### Only Skandi can do
1. **Merge PRs #2 → #3 → #4 → #5** — github.com/skandilous/turfcalc → Pull requests → open each → "Merge pull request" → Confirm.
   Five weeks of writing are blocked on #3 and the engineer is paused until #4/#5 land. If #4 shows a sitemap conflict after #3, leave it — the engineer rebases it Thursday.
2. **Get the site indexed** — search.google.com/search-console → Add property → Domain → `turfcalculator.com.au` → add the DNS TXT record
   → Verify → Sitemaps → submit `https://turfcalculator.com.au/sitemap.xml` → URL inspection → "Request indexing" for `/`. Then
   app.openseo.so → TurfCalculator AU → Search performance → connect that property (free). `site:` still returns nothing, week 5.
3. Confirm in `questions.md` that Netlify production deploys from `main` (one line after the `→`).

## Week of 2026-12-21

### Rankings / indexation
Method: web search per query (not AU-localised; positions indicative). Keyword volumes, difficulty, positions: **not available**
(Open SEO connected, **0 credits**; Search Console still not linked — Open SEO reports `not_connected`). Backlinks: **not available**;
Ahrefs free Domain Rating: **turfcalculator.com.au DR 0** (myhometurf.com.au 49, lawnsolutionsaustralia.com.au 59 — unchanged).
Live-site check: **not available** (sandbox proxy still refuses turfcalculator.com.au, HTTP 403).

| Query | TurfCalc | Top 3 seen | vs last week |
|---|---|---|---|
| site:turfcalculator.com.au | **not found** (other sites only) | — | same (week 6) |
| turf calculator australia | not found | australianlandscapesupplies.com.au, lawnsolutionsaustralia.com.au (×2) | same (whatsthedamage.com.au landscaping calculator now in results) |
| how much turf do i need australia | not found | bunnings.com.au, yellowpages.com.au, lawnsolutionsaustralia.com.au | same |
| turf prices australia per m² 2026 | not found | yellowpages.com.au (2026 guide), premiergrass.com.au, nuway.com.au 2026 price PDF | same |
| turf prices sydney | not found | horticulture.com.au PDF, myhometurf.com.au (×2) | same |
| turf prices brisbane per m² | not found | nuway.com.au PDF, whatsthedamage.com.au, nuway.com.au PDF | same |
| turf prices melbourne per m² | not found | asterbank.pages.dev, horticulture.com.au PDF, yellowpages.com.au | same |
| how to lay turf australia | not found | airtasker.com, lawnsolutionsaustralia.com.au (×2) | same |
| how to measure lawn for turf australia | not found | lawnsolutionsaustralia.com.au (×3) | same |
| buffalo vs kikuyu / turf types australia | not found | domain.com.au, canstarblue.com.au, myhometurf.com.au | same |
| how many m² in a pallet of turf australia | not found | localsearch.com.au (×2), lawnsolutionsaustralia.com.au | same |
| how long before you can walk on new turf australia | not found | aol.com, myjobquote.co.uk, mybuilder.com (no AU page in top 3) | same |
| best time to lay turf australia | not found | trade.bunnings.com.au, myhometurf.com.au, a Google Business page | same |
| cost to returf a backyard australia | not found | oneflare.com.au (×2), thequoteyard.com.au | same |
| how much soil under turf australia | not found | bunnings.com.au, whatsthedamage.com.au calculator, workshop.bunnings.com.au | same |
| turf cost calculator australia | not found | horticulture.com.au report, yellowpages.com.au, horticulture.com.au | new check |

### GEO (AI-answer style questions)
Asked: turf cost per m² incl. laying · how much extra turf to order for wastage · when to first mow buffalo laid in summer ·
how often to water new turf in a heatwave (Sydney/Brisbane) · best free online turf calculator for Australian lawns. TurfCalc surfaced in **none**.
Sources that surface: cost → Yellow Pages 2026 guide, Oneflare, Localsearch, Lawn Solutions; wastage → **still UK** (onlineturf, rolawn,
notcutts, turfonline) + grassdelivery.pages.dev and one Yellow Pages page; first mow → mowrator AU, Lawn Solutions summer page, Yates, myhometurf,
then UK (homebuilding, homesandgardens, idealhome); heatwave watering (new) → lawn.com.au, **Yates "turf maintenance the first six weeks"**,
Tom's Guide (US) ×3, Lawn Solutions, Bunnings, a NSW council water page, Nylex; free calculator → cloudfront calculator page, Lawn Solutions,
ilovefreesoftware/listoffreeware listicles, myhometurf, a pages.dev landscaper tool.
Gaps (unchanged): dated 2026 price tables; city pages beyond Sydney; supplier/government-sourced numbers; **an AU wastage % answer**;
**an AU summer aftercare timeline incl. heatwave watering**; a cost (not just area) calculator — whatsthedamage.com.au's landscaping
calculator is now showing for turf-calculator queries.

### Shipped last week
No pages. Writer (2026-12-15) blocked by PR #3 (week 6); editor (2026-12-16) nothing to review; engineer (2026-12-17) held new PRs (week 2 of
hold), re-tested the #2→#5 stack (only the known sitemap overlap) and commented on #2; outreach (2026-12-18) 0 drafts — Gmail connector
disconnected, so replies/draft backlog couldn't be read. Open PRs: **#2** (since 2026-08-04, clean), **#3** (since 2026-11-15, GitHub says
"unknown", merges cleanly into main when tested locally), **#4** (clean), **#5** (clean). No merged pages to check.

### Next
Writer (Tue): **queue change — "how long before you can walk on new turf (australia)" is now #1** (summer window closes in February; top 3 is
all non-AU; add a heatwave-watering section), then **turf prices brisbane**, then pallet m² (+ AU wastage %), best time to lay, Melbourne prices,
cost to returf. Refresh: **/turf-prices-australia** (dated, per-variety table, FAQ). Engineer (Thu): holding until #4/#5 land; queued: turf cost
estimator, pallets + wastage in the calculator result, Related guides/Breadcrumbs. Full queue: `.agents/content-plan.md` on `agents/setup`.

### Only Skandi can do
1. **Merge PRs #2 → #3 → #4 → #5** — github.com/skandilous/turfcalc → Pull requests → open each → "Merge pull request" → Confirm.
   Six weeks of writing are blocked on #3. If you only have a minute, merge **#3** alone — that unblocks the writer. If #4 then shows a sitemap
   conflict, leave it; the engineer rebases it Thursday.
2. **Get the site indexed** — search.google.com/search-console → Add property → Domain → `turfcalculator.com.au` → add the DNS TXT record
   → Verify → Sitemaps → submit `https://turfcalculator.com.au/sitemap.xml` → URL inspection → "Request indexing" for `/`. Then
   app.openseo.so → TurfCalculator AU → Search performance → connect that property (free). `site:` still returns nothing, week 6.
3. **Reconnect Gmail** in Claude (Settings → Connectors) so Friday's outreach agent can read replies and its draft backlog; and confirm in
   `questions.md` that Netlify production deploys from `main` (one line after the `→`).

## Week of 2026-12-28

### Rankings / indexation
Method: web search per query (not AU-localised; positions indicative). Keyword volumes, difficulty, positions: **not available**
(Open SEO connected, **0 credits**; Search Console and Google Analytics not linked in Open SEO). Backlinks: **not available**;
Ahrefs free Domain Rating: **turfcalculator.com.au DR 0** (myhometurf.com.au 49, lawnsolutionsaustralia.com.au 59 — unchanged).
Live-site check: **not available** (web fetch of turfcalculator.com.au was not permitted this run).

| Query | TurfCalc | Top 3 seen | vs last week |
|---|---|---|---|
| site:turfcalculator.com.au | **not found** (other sites only) | — | same (week 7) |
| turf calculator australia | not found | australianlandscapesupplies.com.au, lawnsolutionsaustralia.com.au (×2) | same |
| how much turf do i need australia | not found | bunnings.com.au, yellowpages.com.au, lawnsolutionsaustralia.com.au | same |
| turf prices australia per m² 2026 | not found | yellowpages.com.au (2026 guide), **bhumicalculator.com** (calculator page), premiergrass.com.au | bhumicalculator new at #2 |
| turf prices sydney | not found | horticulture.com.au PDF, myhometurf.com.au, oneflare.com.au | same |
| turf prices brisbane per m² | not found | nuway.com.au PDF, whatsthedamage.com.au, nuway.com.au PDF | same |
| turf prices melbourne per m² | not found | asterbank.pages.dev, horticulture.com.au PDF, yellowpages.com.au | same |
| how to lay turf australia | not found | airtasker.com, lawnsolutionsaustralia.com.au (×2) | same |
| how to measure lawn for turf australia | not found | lawnsolutionsaustralia.com.au (×3) | same |
| buffalo vs kikuyu / turf types australia | not found | domain.com.au, canstarblue.com.au, myhometurf.com.au | same |
| how many m² in a pallet of turf australia | not found | localsearch.com.au (×2), lawnsolutionsaustralia.com.au | same |
| how long before you can walk on new turf australia | not found | aol.com, myjobquote.co.uk, mybuilder.com (no AU page in top 3) | same |
| best time to lay turf australia | not found | trade.bunnings.com.au, myhometurf.com.au, a Google Business page | same |
| cost to returf a backyard australia | not found | oneflare.com.au (×2 mirrors), thequoteyard.com.au | same |
| how much soil under turf australia | not found | bunnings.com.au, whatsthedamage.com.au calculator, workshop.bunnings.com.au | same |
| turf cost calculator australia | not found | horticulture.com.au report (×2), yellowpages.com.au | same |
| soil mulch gravel calculator australia | not found | nestpath.com.au, whatsthedamage.com.au, calcforlife.com | new check |

### GEO (AI-answer style questions)
Asked: turf cost per m² incl. laying · how much extra turf to order for wastage · when to first mow buffalo laid in summer ·
how often to water new turf in a heatwave (Sydney/Brisbane) · best free online turf calculator for Australian lawns. TurfCalc surfaced in **none**.
Sources that surface: cost → Yellow Pages 2026 guide, Localsearch, Oneflare, Lawn Solutions, MidCoast council fact sheet; wastage → **still UK**
(onlineturf, rolawn, turfonline, notcutts) + grassdelivery.pages.dev, one Yellow Pages page, hgsportsturf; first mow → mowrator AU, Lawn Solutions
summer page, Yates, myhometurf, WA agriculture dept; heatwave watering → lawn.com.au, Tom's Guide (US) ×3, **Bunnings "beat the heat"** (new),
Yates first-six-weeks, Lawn Solutions heat-stress page, Nylex; free calculator → cloudfront calculator page, ilovefreesoftware/listoffreeware
listicles, Lawn Solutions, myhometurf, Yates, Garden Superstore, a pages.dev landscaper tool.
Gaps (unchanged): dated 2026 price tables; city pages beyond Sydney; supplier/government-sourced numbers; **an AU wastage % answer**;
**an AU summer aftercare timeline incl. heatwave watering**; a cost (not just area) calculator — now two calculator pages (whatsthedamage,
bhumicalculator) rank for cost queries.

### Shipped last week
**PR #3 merged 2026-12-22** (agents rulebook, `guides/` section, post template) — the 6-week writer blocker is gone. No guide yet: the writer's
2026-12-22 run had already logged "blocked" before the merge, and the editor (2026-12-23) had nothing to review. Engineer (2026-12-24) held new PRs
(week 3 of hold), resolved #4's sitemap conflict caused by #3, re-tested #2→#4→#5. Outreach (2026-12-25) 0 drafts — Gmail connector disconnected.
Open PRs: **#2** (since 2026-08-04, clean), **#4** (clean), **#5** (clean). No merged guides to check live. `llms.txt` is still not on main (it's in #2).

### Next
Writer (Tue 29 Dec): **how long before you can walk on new turf (australia)** — first guide, summer-laying lead + heatwave-watering H2; refresh
**/turf-prices-australia** (dated, per-variety table, FAQ). Skip the llms.txt step until #2 lands. Queue after: Brisbane prices, pallet m² (+ AU
wastage %), best time to lay, Melbourne prices, cost to returf. Engineer (Thu): on hold until #4/#5 land; first item after that is Related guides +
BreadcrumbList (now unblocked by #3), then pallets/wastage in the calculator result and the turf cost estimator.

### Only Skandi can do
1. **Merge PRs #2 → #4 → #5** — github.com/skandilous/turfcalc → Pull requests → open each → "Merge pull request" → Confirm. All three are clean
   today. #2 brings `llms.txt` (the writer's publish step needs it); #4/#5 lift the engineer's 3-week hold.
2. **Get the site indexed** — search.google.com/search-console → Add property → Domain → `turfcalculator.com.au` → add the DNS TXT record → Verify
   → Sitemaps → submit `https://turfcalculator.com.au/sitemap.xml` → URL inspection → "Request indexing" for `/`. Then app.openseo.so →
   TurfCalculator AU → Search performance → connect that property (free). `site:` still returns nothing, week 7 — new guides won't rank until this is done.
3. **Reconnect Gmail** in Claude (Settings → Connectors) for Friday's outreach agent; and confirm in `questions.md` that Netlify production deploys
   from `main` (one line after the `→`).
