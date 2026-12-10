---
name: "prospect-audit"
description: "Audit a local business or coach prospect (website, ads and tracking, reviews) and draft Xavvi's one page audit plus an outreach email draft. Use when given a business name and website to audit or prospect."
---

# Prospect Audit

Run Xavvi's 15 minute prospect audit for Xavvi Digital. You check three things, score them, pick the single biggest leak, and draft a one page audit and an outreach message. Xavvi reviews and sends. You never send anything yourself.


## Inputs

- Required: business name and website URL.
- Optional: contact name, email, city or country, type (local or coach), and where the lead came from.
- A list of prospects (for example a CSV from the Scraper v2.0 pipeline): run one prospect at a time, in order, and give a short summary table at the end.
- If the type is not given, decide it from the site. A shop, clinic, restaurant or trade is local. Courses, programs, consulting or events are coach.

## Hard rules

- Never submit a form, start a chat, call, or send a test enquiry. Mark "Fast reply" as "Not tested" and leave it for Xavvi.
- Never send an email or message. Only create drafts.
- Never log in to any account, and never scrape Upwork.
- Only write what you actually saw. If a check could not be done, say so and score it "Not checked". Do not guess numbers.
- Writing: simple words, no en dashes or em dashes, human tone, no filler.
- Lead with one leak, not ten.

## Tools

Use Claude in Chrome (load the chrome-browser skill first). Load these tools in one ToolSearch call: tabs_context_mcp, tabs_create_mcp, tabs_close_mcp, navigate, computer, find, get_page_text, javascript_tool, resize_window. Work in a new tab and close it when done. If the browser is not available, use WebFetch for the site and say which checks you could not run.

Browser lessons from testing:
- Never run a JavaScript loop that waits more than about 10 seconds. Long waits freeze the tab and the call times out. Use the `computer` wait action (up to 10 seconds) and then read the page.
- To save a screenshot as proof, take it with `save_to_disk: true`, then copy the saved file into the prospect folder.

## Check 1: Website and mobile

1. Try to resize the window to phone size (about 390 x 844) and open the site. If the screenshot still shows a desktop layout (the window is often maximized and will not shrink), do not retry. Take a desktop screenshot instead and use the phone preview image on the PageSpeed report as the mobile view. Say so in the scorecard.
2. Score these:
   - Headline above the fold says who they help and the result. Weak if it is a logo, a slogan or "Welcome".
   - One clear next step (one main button). Weak if there are many competing links or no button.
   - Phone view: readable text, tappable button, click to call link (`tel:`) for local businesses.
   - Speed: open `https://pagespeed.web.dev/analysis?url=<URL>&form_factor=mobile`. The test takes 30 to 60 seconds. Wait with the `computer` wait action (10 seconds at a time) and take a small screenshot (scale 0.6) until the score circles show. Read the Performance score from the screenshot. Then use `find` with "First Contentful Paint, Largest Contentful Paint, Total Blocking Time, Speed Index" to get the timings, and look for "Avoid enormous network payloads" to get the page size. The first set of values in the page is mobile. Good is 70 or more. Weak is 50 to 69. Missing is under 50. Quote Largest Contentful Paint in seconds in the audit, because owners understand seconds better than a score.
   - Form: present and short (5 fields or fewer). Do not submit it.
3. Local: service area on the page, a booking or quote option. Coach: one clear offer on the opt in or booking page.

## Check 2: Ads and tracking

1. Meta Ad Library: open `https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ALL&q=<business name>`. Note whether they have active ads, how many, and the newest start date. Open one ad and compare its offer to the landing page. A "Call now" ad has no landing page, so note the offer and that calls need call tracking. A keyword search can miss ads, so if you find none, say "none found by name search", not "no ads".
2. Tracking: on the website, wait 3 seconds after load, then run this with javascript_tool. It reads what actually loaded and fired. Do not rely on read_network_requests: it only records requests made after its first call, so it usually misses the page load.

```
await new Promise(r => setTimeout(r, 3000));
const e = performance.getEntriesByType('resource').map(r => r.name);
const html = document.documentElement.outerHTML;
const ids = re => [...new Set(html.match(re) || [])];
({
  pixelHits: e.filter(n => /facebook\.com\/tr/.test(n)).map(n => (n.match(/[?&]id=(\d+)/) || [])[1] + ' ' + (n.match(/ev=([^&]+)/) || [])[1]),
  pixelIdsInCode: ids(/fbq\(['"]init['"],\s*['"]\d+/g),
  ga4: ids(/G-[A-Z0-9]{6,12}/g),
  gtm: ids(/GTM-[A-Z0-9]{4,10}/g),
  oldUA: ids(/UA-\d+-\d+/g),
  googleAds: ids(/AW-\d+/g),
  gaHits: e.filter(n => /collect/.test(n)).map(n => (n.match(/[?&]tid=([^&]+)/) || [])[1]).filter(Boolean),
  tel: [...document.querySelectorAll('a[href^="tel:"]')].length,
  bookLinks: [...document.querySelectorAll('a')].filter(a => /book|appointment|schedule/i.test(a.innerText)).map(a => a.href).slice(0, 5),
  chat: e.filter(n => /podium|birdeye|leadconnector|intercom|tawk|drift|chat/i.test(n)).map(n => n.split('?')[0]).slice(0, 3)
})
```

   - Meta Pixel: note each pixel ID in the code, which ones actually fire, and which events (PageView, Lead, Schedule).
   - GA4 and Tag Manager: count the IDs. More than one of each is a mess, not a strength.
   - Old Universal Analytics (`UA-`) tags stopped working in July 2023. Any still loading is dead weight.
   - Booking links that go to another domain (for example a dental booking portal or Calendly) mean bookings are probably not tracked on the main site unless they set it up there.
   - A chat or text widget is a plus for speed to lead. Note it.
   - Conversions API cannot be seen from outside. Write "Ask on the call".
3. Scoring:
   - Good: one clean setup (one GTM, one GA4, one pixel) and a lead, call or booking event you can see.
   - Weak: tracking is present but messy (duplicate GA4, GTM or pixels, a pixel in the code that never fires, dead UA tags), or no lead event and no ads running.
   - Missing: no pixel and no GA4 at all, or ads are running but you see no lead, call or booking event being sent. This is the strongest lead.
   - Keep the full list of IDs in a "Raw tracking found" section of the scorecard. Put only the plain English version in the audit.

## Check 3: Reviews and trust

- Local: search the business on Google Maps. Note the rating, review count, newest review date, whether the owner replies, and whether hours, photos, website link and a call or booking button are set. Compare it with the top nearby competitor for the same search. Good is 4.5 or higher with more reviews than competitors. Weak is under 4.0, fewer than 20 reviews, or nothing new in 6 months.
- Coach: check the site and their main social page. Look for testimonials with real names and results, at least one case study with numbers, and a post in the last 2 weeks.

## Pick the biggest leak

Choose the check with the worst score and the clearest proof. Tie breaker order: running ads with no tracking, then a broken or confusing mobile page, then weak reviews.

Fit rule: recommend outreach only if at least one check is Weak or Missing and they can afford ads (they already run ads, or have a real shop, clinic or paid offer). If not, say "Skip" and why.

## Outputs

Save everything in a folder named `prospects/<business-slug>/`:

1. `scorecard.md` with this table:

| Check | Score | What I saw (one line) | Proof | Fix I would offer |
| --- | --- | --- | --- | --- |
| Website and mobile | Good / Weak / Missing / Not checked | | screenshot name or URL | |
| Ads and tracking | | | | |
| Reviews and trust | | | | |

Then add: Biggest leak, Fit (Reach out or Skip, with the reason), Fast reply: Not tested (note any chat or text widget), a "Raw tracking found" section with every ID and score, and a "Limits of this run" section listing anything you could not check or had to work around.

2. `audit.md`, the one page audit. Use this template:

```
# Quick audit for [Business name]
Prepared by Xavvi, Xavvi Digital  ·  [Date]

## The short version
You are [running ads / getting traffic], but [biggest leak in one plain sentence].
That means some of the people you pay to reach are slipping away before they [call or book / sign up or book a call].

## What I found
1. Website and mobile: [score]. [one line]
2. Ads and tracking: [score]. [one line]
3. Reviews and trust: [score]. [one line]

If a check scores Good, say so warmly. Praise for what they do well makes the rest read as help, not an attack.

## The one fix I would start with
[2 or 3 plain sentences on what changes for them, not how it is built.]

## Why I can help
INCO Studio, a hospitality interior design studio in Sydney, had a free guide but no tracking, no CRM pipeline and no follow up, on a budget of about A$800 a month.
I built the full system from Meta ad to booked site review: a quiz landing page, GA4, Meta Pixel and Conversions API tracking, and a GoHighLevel pipeline with hot lead alerts and nurture.
The first campaign brought 16 leads at A$18 per lead with a 4.9% click rate, and every lead was counted once across GA4, Meta and GoHighLevel.

Full case study: xavvidigital.com/work/inco-studio

## Next step
If this is useful, I can walk you through the fix on a 15 minute call. [Booking link]
```

3. Screenshots: save them in the folder if the tool can save files. If not, list what each screenshot showed so Xavvi can grab it.

4. Outreach draft: if a contact email is known and Gmail is connected, create a Gmail draft (never send). Otherwise put the message in `message.md`, with the public phone number and the likely contact route at the top. Do not take a contact name from directory or review sites; use "Hi," unless the name is on the business's own site or given to you.
   - Before finishing, count the words with a command (for example `wc -w` on the body) and check the files for en dashes and em dashes. Trim until the email body is under 80 words. Do not guess the count. Rules: under 80 words, opens with "Hi [Name]," (or "Hi," if no name), names the one leak, mentions the INCO A$18 per lead result, asks for a 15 minute call, signed "Xavvi" then "Xavvi Digital". Subject: "Quick audit for [Business name]". Also write a WhatsApp version under 40 words that asks permission before sending the audit.

## Finish

Reply with a short summary: the scores, the biggest leak, Reach out or Skip, and where the files and draft are. For a batch, give one table row per prospect, sorted with Reach out first.