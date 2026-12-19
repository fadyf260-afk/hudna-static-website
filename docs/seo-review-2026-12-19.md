# SEO review — 19 December 2026

## Verified baseline

Search Console property: `sc-domain:hudnaapp.com`. Search type: Web (text), selected range: 3 months. Chart data shown: 25 October–17 December 2026; last update approximately 3.5 hours before inspection.

- 7 clicks, 292 impressions, 2.4% CTR, average position 9.3.
- This is a cumulative period, not a matched-period comparison with the earlier 139 impressions / 3 clicks export. No growth percentage is inferred.
- Indexing overview: 29 indexed, 1 not indexed. The report's update date was not captured; these counts are not a reconciliation of the current sitemap.
- URL Inspection confirms `/blog/eating-from-boredom/` is indexed and served over HTTPS. No repeat indexing request submitted.
- GA4 was not inspected; no traffic or conversion claims are made.

Page results actually shown (clicks / impressions):

| Path | Clicks | Impressions |
| --- | ---: | ---: |
| / | 4 | 126 |
| /terms/ | 1 | 24 |
| /delete-account/ | 1 | 3 |
| /blog/ | 1 | 2 |
| /en/ | 0 | 33 |
| /blog/guilt-after-eating/ | 0 | 29 |
| /en/about/ | 0 | 22 |
| /contact/ | 0 | 18 |
| /en/delete-account/ | 0 | 11 |
| /blog/eating-from-boredom/ | 0 | 9 |
| /en/contact/ | 0 | 7 |
| /about/ | 0 | 7 |
| /en/blog/stress-eating-gentle-pause/ | 0 | 5 |
| /en/privacy-policy/ | 0 | 4 |
| /blog/support-someone-emotional-eating/ | 0 | 4 |
| /en/blog/emotional-hunger-or-physical-hunger/ | 0 | 2 |
| /blog/emotional-hunger-or-physical-hunger/ | 0 | 2 |
| /blog/talk-to-doctor-eating-concerns/ | 0 | 1 |
| /blog/stress-eating-gentle-pause/ | 0 | 1 |
| /blog/sleep-tiredness-emotional-eating/ | 0 | 1 |
| /blog/mindful-eating-gentle-guide/ | 0 | 1 |
| /blog/what-is-emotional-eating/ | 0 | 1 |

Missing pages in this table are not evidence of an indexing failure or a measured zero. Page and property aggregates should not be summed as interchangeable totals. The visible query sample was mainly branded or ambiguous: هدنه (44 impressions), hudna (35), هدنة (28), تطبيق جوع (12). Only 10 of 11 query rows were inspected; no complete query export was obtained.

## Publishing decision and changes

Two Arabic articles were already published this week: `/blog/food-comments-family-gatherings/` on 13 December and `/blog/work-stress-emotional-eating/` on 16 December (present in origin/main and live HTTP 200). Rather than add two more overlapping pages without supporting query evidence, this run strengthens their contextual discovery.

Both had zero incoming links from other article bodies, though they were linked from the blog index. Added one relevant contextual link to each:

- `stress-eating-gentle-pause` → `work-stress-emotional-eating`.
- `support-someone-emotional-eating` → `food-comments-family-gatherings`.

Edited `blog/posts.json` and rebuilt the two article pages. Content remains editable through admin. No titles, publication dates, tracking, policy text, or medical claims changed. Additional publication deferred deliberately; the two existing publications are not claimed as work performed by this run.

## Validation

- `npm run build`: passed, 15 published Arabic articles.
- `npm run check:seo`: passed, 31 indexable pages.
- `npm run package:pages`: passed.
- Pre-deployment live sitemap and robots: HTTP 200; all 31 sitemap URLs HTTP 200 with correct HTML language and self canonical. Present hreflang references resolve to existing pages and are reciprocal. No errors found in this audit.
- Published commit `ee6ad9d84125bc3b6de424bd8ca36ae4ec380ac0` to main. [GitHub Actions run 50463170646](https://github.com/fadyf260-afk/hudna-static-website/actions/runs/50463170646) completed successfully, including build, SEO checks, packaging and Pages deployment.
- Post-deployment fetches of both changed articles returned HTTP 200 and confirmed the new target links in live HTML.
- Non-blocking Actions warning: several v4 actions target deprecated Node 20 and were forced onto Node 24. Deployment succeeded; review supported action versions in a separate maintenance change rather than combining it with editorial work.

## Measurement and next review

Hypothesis: relevant contextual links help readers and crawlers discover the two new articles. Check their URL Inspection status and page-level impressions/clicks over subsequent weeks; do not infer causality or promise rankings from this small sample. Onward-reading changes cannot be quantified without a verified consent-based analytics setup.

- 26 December: mobile experience, Google Play path, live links and indexing follow-up.
- 2 January 2027: first scheduled 28-day review versus the preceding equal-length period, separately reporting non-brand queries, language, device, and incomplete data.
- 9 January: full 28-day review of the 12 December content improvements.

Official references consulted: [crawlable links and descriptive anchors](https://developers.google.com/search/docs/crawling-indexing/links-crawlable), [localized versions](https://developers.google.com/search/docs/specialty/international/localized-versions), [sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).
