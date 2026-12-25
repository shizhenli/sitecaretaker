---
title: "WordPress Launch Speed Audit: Page Weight, LCP and Go-Live Checks"
seoTitle: "WordPress Launch Speed Audit Checklist for Small Sites | SiteCaretaker"
description: "A practical WordPress launch speed audit: page weight budgets, LCP calculations, hero image limits, third-party requests and the pre-launch checks that prevent a slow go-live."
keyword: "wordpress launch speed audit"
targetKeyword: "wordpress launch speed audit"
publishDate: 2026-12-22
updatedDate: 2026-12-22
draft: false
category: "Speed Audits"
readingTime: "9 min read"
readMinutes: 9
featuredToolPath: "/tools/page-weight-budget/"
featuredTool: "/tools/page-weight-budget/"
faqs:
  - q: "What should I check before a WordPress site goes live?"
    a: "Check forms end to end, SSL and HTTPS redirects, a real backup restore, a 301 redirect map, search engine visibility, analytics, mobile page weight and LCP. Tick a check only when there is evidence such as a test submission, a restore log or a mobile speed report."
  - q: "What is a realistic LCP budget for a local service website?"
    a: "Aim for 2.5 seconds or less on mobile for the 75th percentile of visits. Local service sites often serve visitors on 4G, so a 240 KB hero image can consume most of the budget before server delay and render work are counted."
  - q: "Does a speed review include implementing the fixes?"
    a: "No. The $99 speed review is a written diagnostic with page weight, LCP, request count and the three highest-impact fixes. Implementation is quoted separately so you can use the report yourself or have the work scoped and scheduled."
  - q: "Why not just install a caching plugin and call the site fast?"
    a: "Caching helps repeat visits and server response time, but it does not shrink an oversized hero image, remove unused scripts or fix a slow third-party embed. Measure the page weight and LCP first, fix the largest causes, then use caching to protect the result."
---

A WordPress launch usually fails on the details nobody assigned: a form that sends to an old mailbox, a backup that was never restored, an HTTPS page that still loads one script over plain HTTP, or a homepage hero that takes four seconds on a phone. A launch speed audit turns those details into a short list of evidence-based checks before the domain points at the new site.

This guide covers the speed side of that audit: how to set a page weight budget, how to estimate LCP from the assets you control, how to read the hero image budget and which go-live checks belong beside the numbers. The free [page weight and speed budget calculator](/sitecaretaker/tools/page-weight-budget/) follows the same arithmetic.

## Start with a transfer-weight budget, not a file-size guess

The first useful measurement is the transfer weight of the page: the bytes that actually cross the network after compression. Open the browser network panel, disable cache, reload the page and filter by image, script, stylesheet and font. Record the transferred size for the hero image, all other images, scripts, CSS and fonts. File sizes on disk are usually much larger than the transfer size and will lead you to the wrong decision.

For a local service page, a practical starting budget is a hero image under about 220 KB on mobile, other images under 900 KB, scripts under 300 KB and CSS plus fonts under 200 KB. That is not a universal law, but it is a useful boundary for a page that has to load fast on 4G. The calculator adds those weights and shows the total before evaluating LCP.

## Estimate LCP from the LCP element

Largest Contentful Paint is the time until the largest visible element is rendered. On most service homepages that element is the hero image or the headline beside it. The estimate has four parts: the server response delay, the time to transfer the hero file, a small render allowance and a little extra for third-party scripts that compete for the connection.

Take a page with a 240 KB hero, 1.6 Mbps mobile connection, 700 ms server delay and six third-party requests. The transfer rate works out to about 160 KB per second after protocol overhead, so the hero takes 1.5 seconds. Add 0.7 seconds of server delay, 0.25 seconds of render work and 0.18 seconds for third parties, and the LCP estimate is 2.63 seconds against a 2.5 second target. The margin is negative by 0.13 seconds. That is close enough that a small hero resize or a host upgrade would fix it, and it is much cheaper to fix before launch than after a customer complains.

The same page also has a full load estimate of roughly 11.45 seconds on that connection. Full load is less important than LCP for perceived speed, but it is a useful warning that the rest of the page is heavy. If other images are lazy-loaded below the fold, check that the hero is not lazy-loaded; delaying the LCP image is a common cause of a slow launch.

## Compare three common launch scenarios

| Asset or check | Desktop-only review | Lab-only speed audit | Scoped launch audit |
| --- | --- | --- | --- |
| Hero image size | Ignored if it looks sharp | Measured in a lab report | Resized to the displayed size and given a KB budget |
| LCP target | Checked on a fast office line | Measured once on a test device | Measured on the mobile connection most visitors use |
| Third-party scripts | Left until a complaint | Listed with no owner | Counted, ranked and assigned a fix or removal |
| Forms | Tested visually | Not part of the speed score | Test submission and inbox confirmation recorded |
| Backups | Assumed | Not checked | Restored to a separate folder and opened |
| Redirects | Missing | Not checked | 301 map tested against old URLs |
| Evidence | Screenshot of a score | Lab report only | Device report, restore log and test submission |

A lab score can be useful, but it does not replace the evidence list. A strong score with a broken form is still a failed launch.

## Step-by-step launch speed audit

1. Open the staging site on a phone or a throttled browser profile and record transfer sizes for the hero, images, scripts, CSS and fonts.
2. Enter those weights, the server delay and the mobile connection speed into the [page weight and speed budget calculator](/sitecaretaker/tools/page-weight-budget/). Compare the estimated LCP with the target and note the hero image budget.
3. Compress or resize the hero to fit the budget and serve a modern format such as WebP or AVIF. Keep the correct dimensions so the browser does not download extra pixels.
4. Audit third-party requests: chat widgets, maps, review feeds, booking embeds, tag managers and tracking pixels. Remove what does not earn its place and defer what can wait.
5. Check the server: PHP version, caching, compression and redirect chains. A server delay above 700 ms deserves attention before you touch theme code.
6. Run the pre-launch checklist with the [launch QA scorer](/sitecaretaker/tools/launch-qa-scorer/). Tick forms, SSL, backups, redirects, search visibility and analytics only when each has evidence.
7. After launch, rerun the same measurements on the live domain and keep the before-and-after numbers in the handover notes.

That last step is what turns an audit into a record. A launch report that shows a hero reduced from 640 KB to 180 KB, LCP from 3.1 to 2.2 seconds and a form test delivered to the real inbox is much more useful than a single score screenshot.

## Where launches usually go wrong

The most common speed mistake is treating the homepage as the whole site. Service pages, contact pages and landing pages often carry heavy forms, maps or images that never appear on the home page. Pick the three pages that matter to enquiries and measure each one. The second mistake is adding a caching plugin before fixing the assets. Cache protects a good result; it does not shrink a 600 KB hero or remove a chat widget that loads on every page.

The third mistake is leaving Google's "discourage search engines from indexing this site" setting on after launch. This is not a speed issue, but it belongs in the same launch audit because it can hide a successful launch from search for weeks. The QA scorer weights this check at eight points and treats it as a visible item so someone owns the final toggle.

## What to do with the findings

A speed audit should end with a short list, not a redesign proposal. Name the heaviest asset, the page where it appears and the expected LCP improvement if it changes. Then separate the work into what can be done before launch and what can wait for the next care cycle. A hero resize and a third-party removal are usually pre-launch work; replacing a page builder or changing hosts is a project that needs its own scope.

If the build itself is still being planned, the free [WordPress scope estimator](/sitecaretaker/tools/wp-scope-estimator/) can turn the page list, migration, copywriting and integrations into build hours and a year-one budget. That helps you see whether the speed work belongs inside the build or in a separate phase before launch.

## Frequently Asked Questions

### What should I check before a WordPress site goes live?

Check forms end to end, SSL and HTTPS redirects, a real backup restore, a 301 redirect map, search engine visibility, analytics, mobile page weight and LCP. Tick a check only when there is evidence such as a test submission, a restore log or a mobile speed report.

### What is a realistic LCP budget for a local service website?

Aim for 2.5 seconds or less on mobile for the 75th percentile of visits. Local service sites often serve visitors on 4G, so a 240 KB hero image can consume most of the budget before server delay and render work are counted.

### Does a speed review include implementing the fixes?

No. The $99 speed review is a written diagnostic with page weight, LCP, request count and the three highest-impact fixes. Implementation is quoted separately so you can use the report yourself or have the work scoped and scheduled.

### Why not just install a caching plugin and call the site fast?

Caching helps repeat visits and server response time, but it does not shrink an oversized hero image, remove unused scripts or fix a slow third-party embed. Measure the page weight and LCP first, fix the largest causes, then use caching to protect the result.

If you want the measurement and the fix list written up for your site, [request a scoped speed review](/sitecaretaker/pro-kit/). The review is $99, confirmed in writing by email before any payment, and there is no auto-renewal or instant download pack.
