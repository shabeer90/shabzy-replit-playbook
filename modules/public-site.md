# Public sites

For any project with pages people find through search or share. Rules 11 and 22 in [PLAYBOOK.md](../PLAYBOOK.md#the-rules) are the rules; this is the launch baseline, what to do once Google can see the site, and the optional growth work.

## SEO and GEO baseline (launch gate)

- One canonical host, with the other redirecting via 308. The `metadataBase`/canonical tag on every page.
- `sitemap.xml` and `robots.txt` generated from the database or content source. IndexNow on publish if you want Bing. Source sitemap modification dates from actual content records; omit optional dates when none exist, rather than substituting the build time (rule 9).
- JSON-LD per page type (Organization, WebSite, Product/Review, BreadcrumbList, FAQ), through the escaping helper.
- Self-hosted fonts, and `next/image` limited to a host allowlist in `config/`.
  Check that the required font files ship in the production output. For generated graphics, load those files in the renderer and wait for fonts before capture.
  *On Impact Connect:* the poster renderer needed production font paths, embedded WOFF2 files and `document.fonts.ready`. The source fix alone did not prove the fonts shipped or rendered correctly in a live release.
- A test that every page template has a title, description, canonical, H1 and JSON-LD.
- Response headers, checked separately from the HTML: compression on text responses, long caching for fingerprinted assets, revalidation for HTML. Check the production server and the published site separately (rule 17). Use the host's own settings where they're enough ([Adam Accounting lesson 3](../learnings/adam-accounting.md#3-correct-html-did-not-establish-correct-file-delivery)).
- Search Console and Bing Webmaster verified on day one. Export links and queries weekly.
- Internal links: every sitemap page linked from at least a few others.
- Missing image paths return a real 404, with `Cache-Control: no-store`, not the SPA's HTML.
  *On Impact Connect:* missing uploads could fall through to the application response. Explicit missing-asset handling now returns 404 without caching; that doesn't tell us what browsers had already cached.
- Social preview tags use absolute HTTPS image URLs and a raster format supported by the target sharing services. Fetch and decode the image, check its intended dimensions, and compare Open Graph, Twitter and JSON-LD references.
  *On Impact Connect:* generated blog previews needed a PNG derivative and absolute metadata URLs. The production-bundle smoke test decodes a 1200×630 PNG and checks that the references agree.
- For AI assistants (GEO), each page answers its main question plainly near the top, with specific, attributed facts. AI crawlers are allowed in `robots.txt` unless the owner decides otherwise.
- Public article text, public profile content and displayed statistics are available in initial HTML without JavaScript. Use the same public data and access rules for ordinary visitors and crawlers, including unfamiliar user agents. Test the served content, not just metadata or an excerpt.
  *On Impact Connect:* full article and public founder content replaced incomplete crawler output, with statistics from the API's shared cache. HTTP checks cover ordinary visitors and named and unknown crawlers; they do not prove indexing or rankings.

**Private portals are an exception to the public indexing baseline.** Put `noindex` in initial HTML before JavaScript and in app-owned response directives (`X-Robots-Tag`), including app-controlled redirects and errors. Set crawler rules at hostname-root `/robots.txt`, not just inside a portal subpath. Scope them to private routes on a shared host, so the public pages stay crawlable; blanket disallow belongs only on wholly private hosts. Keep private URLs out of public sitemaps.

Crawler instructions are not access controls. Protected routes still need authentication. Disallowing a crawl can stop the crawler reading `noindex`; a blocked URL may still appear in search. Neither directive guarantees immediate removal.

*On Ihsan:* the private staff portal needed its own initial HTML and response directives, with root robots rules scoped so its public pages stayed crawlable.

## After launch: indexed first, then clicked

Work in this order. Each step is wasted effort until the one before it has moved.

1. **Get the pages indexed.** A page Google hasn't read can't rank for anything.
2. **Fix pages that rank but get no clicks.** A query at position 20 or better with no clicks is a listing problem: the title or H1 doesn't say what people searched for.
3. **List and link more of the page type that already ranks.**
4. **Head terms last.** A broad term at position 60 needs links from other sites. Rewriting the page won't move it.

*On Cogniscore:* comparison pages ranked 4 to 10 and earned 26 of 31 clicks in 90 days. Guides had the most impressions (1,632) at positions 60 to 90 and earned none. Indexed pages went from 77 on 24 Nov to 531 on 8 Dec 2026, the fortnight most of the fixes below shipped. Clicks stayed low (34 in the 90 days to 12 Dec), so this proves indexing moved, not that traffic did. By 22 Dec, 573 pages were indexed. Weekly impressions rose by about half in each of two December weeks (812 to 1,280, then 1,182 to 1,765) while clicks went from 5 to 8, because 65% of impressions came from positions past 50. Indexing grows impressions. Only position grows clicks. ([Cogniscore lessons 26 to 32](../learnings/cogniscore.md#26-the-sitemap-lost-two-thirds-of-its-pages-to-one-column))

### Measure it weekly, from Search Console

- A scheduled job reads the Search Console API with a read-only service account and commits a report to the repo. Search Console data lags about three days. GitHub's scheduled runs can start hours late, so nothing should depend on the exact hour.
  *On Cogniscore:* the Monday 07:00 UTC run started at 03:10 the next day.
- Compare the last 7 days with the 7 before, both from one run's daily series. Subtracting two overlapping 90-day totals measures a few days and labels them a week.
- The report sections that actually drove work:
  - **seen but never clicked:** queries at position 20 or better with no clicks, and the page that ranks;
  - **two of our pages on one query;**
  - **a title missing the searched words,** for queries at a good position;
  - **URL inspection** on a rotating slice of the sitemap, since the API has a daily quota **(check current docs)**;
  - **pages linked from fewer than 3 others;**
  - **pages with no impressions,** split into not indexed, too few links, and indexed and linked but still earning nothing.
- Trust Search Console over GA4 when analytics waits for cookie consent.
- A query with under about 50 impressions a week is noise. Change one thing per page and judge it after two reports.

### Indexing

- **Test the sitemap's size against the database.** A sitemap built from a query fails quietly.
  *On Cogniscore:* the query named a column the live table didn't have, the whole products query failed, and the sitemap listed 30 URLs instead of 94.
- **The sitemap and the build read one page list, from one function.** When each works out the set itself, they drift.
  *On Cogniscore:* the sitemap advertised a ranking page the build had never made (a 404), and listed one comparison URL while the build made 406, because it read a table nobody filled.
- **Unknown URLs answer a real 404, tested on the built server.** In the Next.js App Router, a `loading.tsx` above a dynamic route streams a 200 before the page can call `notFound()`, so the URL becomes a soft 404: a 200 with `noindex`. An e2e test requests a made-up slug on every dynamic route and asserts the status. Seen on Next 15.5 **(check current docs)**.
- **Every internal link is built by the function that builds the canonical URL,** and a test fails on links built by hand.
  *On Cogniscore:* comparison URLs sort the two slugs and 308 the other order. Five places didn't sort. Search Console recorded 23 redirecting URLs holding 432 impressions and 9 of the site's 20 clicks.
- **Pick related links by category, not by top score.** Linking the top three by score meant the lowest-scoring brands were linked from nowhere.
- **Don't link pages you don't want indexed, and `noindex` them.**
  *On Cogniscore:* an "Also compare" list linked 263 comparisons of brands with no category in common. Google crawled them and declined to index them: 83 of 91 URLs in one failed validation were these.
- **Breadcrumbs:** every crumb except the last needs a URL, or Search Console reports a missing `item`.
- **No year in a URL.** Put the year in the title, so the URL survives next year's update. (General advice, not measured.)

### Search Console housekeeping

- Request indexing by hand for the few pages that matter most. It's the only direct lever. IndexNow reaches Bing, not Google. First check each page live: it answers 200, has no `noindex` in the HTML or the `x-robots-tag` header, and is in the sitemap.
- Don't start a validation on rows that are true by design: redirects (http, www, a reversed slug), pages you `noindex` on purpose, and 404s for things you removed. They fail every time. When a "some fixes failed" email arrives, check each listed URL live instead: a 404 or redirect is fine if the URL is out of the sitemap and nothing on the site links to it.
  *On Cogniscore:* the 6 failed 404s were suspended brands, comparisons with them, and two URLs no build makes; the 17 failed redirects all ended on a 200. None was in the sitemap or linked from 11 hub pages checked.
- Read the Page indexing report with the filter set to "All submitted pages" as well as "All known pages". Submitted means the sitemap, so noindex, redirect and 404 rows there should be 0. Rows under known pages only are usually the URLs you excluded on purpose.
  *On Cogniscore:* noindex showed 39 under known pages (the excluded cross-category comparisons) and 0 under submitted pages.
- A validation takes three to four weeks. Cogniscore's ran 25 Nov to 19 Dec and 26 Nov to 22 Dec.
- Before removing or suspending an item, look at what its pages earn in Search Console. Its pages go with it.
  *On Cogniscore:* suspending one brand redirected the comparison that had led all comparisons on impressions in November (214 at position 5.5).
- "Crawled - currently not indexed" on a healthy page that answers 200 and is in the sitemap is Google's judgement of the page. A failed validation there isn't a bug.
- Generated `/opengraph-image` URLs turn up as "Crawled - currently not indexed". That's harmless.

### Titles and headings

- For a query ranking 5 to 20 with no clicks, put the searched words in that page's title. A test keeps every title under the length Google shows (Cogniscore allows 62 characters).
- A page about a brand or product names it in the title, the H1 and the text of links pointing at it ("<Brand> review", not "View full score").
  *On Cogniscore:* brand pages didn't name their brand, and Google ranked a comparison page for "healthy yeti" instead: 107 impressions at 7.6, no clicks.

### What not to do

- Don't add a rating or shop fields (`aggregateRating`, `shippingDetails`) you can't fill truthfully, just to clear a Search Console warning.
- Don't prune pages while the indexed count is still climbing.
- An audit compares what ranks with what's published. Checking each page's mechanics found nothing on Cogniscore while its best-ranking page type was missing from the sitemap.

### Image costs

- `next/image` keeps an optimised image for `minimumCacheTTL` (60 seconds by default in Next 15), then fetches the original again, and every redeploy starts with an empty cache. With originals served `no-cache` from Supabase Storage, Cogniscore used 11.6 GB of cached egress against a 5 GB free quota.
- Set `minimumCacheTTL` (Cogniscore uses 30 days), shrink images to 1200px when they're uploaded, and upload them with a year's `cache-control`. Cogniscore's 187 stored images went from 148 MB to 27 MB.

## Growth

Optional; use what fits.

- **UTM tags** on every link you post: `utm_source`, `utm_medium=social` and a campaign per post. The site records them on arrival.
- **Click tracking** to partners: signed, single-use tokens (HMAC plus a nonce), so the counts can't be inflated.
- **Cookie consent** that's accurate. The banner wording must match what's actually stored, including any fingerprint.
- **Reddit and forums:** a project skill that finds threads, checks each community's rules, and drafts replies **for the owner to post by hand**. Never automate posting.
- **Short video (Instagram and TikTok):**
  - a 30-day plan from real numbers;
  - a mix of reel types: trust, education, top-of-category, data;
  - every fact re-read on the day it's posted;
  - nothing automated until a few reels have worked.

  *On Cogniscore:* `social/30-day-plan.md`.
