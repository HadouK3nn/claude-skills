---
name: "triple-aaa-proposal"
description: "Write a Triple AAA (Ads, AI, Automation) proposal for a prospect after a sales call: a proposal doc, a Gmail draft and a vault note. Use when Xavvi asks for a proposal or quote."
---

# Triple AAA Proposal

Turns a sales call into three things, in this order:
1. A proposal doc Xavvi can edit and export to PDF or Word
2. A short follow-up email saved as a Gmail draft (never sent)
3. A proposal note in the XavviVault, logged in the Vault Log

## The offer (confirmed by Xavvi on 2026-11-23)

Brand: Triple AAA (Ads, AI, Automation) by Xavvi Digital. Lead with Xavvi personally, not the agency, so the prospect knows he builds the system himself and won't hand them to juniors. Mention "Xavvi Digital" only in the footer and sign-off.

Who it's for: local service businesses (roofing, landscaping, handyman, contractors, studios, clinics) and coaches.

Core message: "The ad is only 20% of the job." Most agencies run the ads and stop. The other 80% is what happens after the click: fast follow-up, booking, reminders and a CRM that doesn't leak leads. Xavvi builds the whole system behind the ads.

Delivery: done with you. Xavvi builds it, the client stays involved and learns to run it.

The three pillars (keep the AI part concrete):
- Ads: Meta and Google campaign setup and strategy
- AI: AI-written follow-up that replies to new leads in minutes, AI-assisted ad copy
- Automation: GoHighLevel CRM, automated booking, appointment reminders, lead routing

Tiers (USD, one-time, payment plans available):

| Tier | Price | What's included | Best for |
|---|---|---|---|
| Starter | $[STARTER_PRICE] | Ads strategy and campaign setup (Meta or Google), AI lead follow-up setup, 30-day support and optimisation | Already has a CRM |
| Growth (Most Popular) | $[GROWTH_PRICE] | Everything in Starter, plus full automation build and GoHighLevel CRM setup (booking, reminders, lead routing) | No real system behind their ads |
| Done-for-You | $[DFY_PRICE] | Full Growth build, plus 30 days of active management | Wants it built and run for the first month |

Monthly management after launch: available, quoted per client. Never invent a monthly price. Write "Ongoing monthly management is available after launch. We'll agree the scope and price together." unless Xavvi gives a number.

Ad spend is paid by the client directly to Meta or Google and is not included in the tier price. Say this clearly in every proposal.

Call to action: book a free strategy call, or reply to accept. Booking link (Google Calendar booking page "Xavvi Digital"): https://calendar.app.google/pcs4suCPfWMbyWHo6
The booking page is set to 60 minutes as of 2026-11-23. Match the call length in the proposal to the page; if Xavvi changes it to 30 minutes, say 30.

The source of truth for the offer is the vault note `20_Agency/Offers/Triple AAA.md`. If it disagrees with this skill, use the vault note and tell Xavvi.

## Step 1: Gather the call details

Collect these before writing. Look first, ask second:
- Google Meet call: search Google Drive for "Notes by Gemini" docs with the prospect's name and read the summary and next steps. Use the transcript only to check a specific detail.
- Prospect notes in the vault (10_Clients or 20_Agency) and any Prospect Audit Kit audit for them.
- If there is no call record, ask Xavvi.

You need:
1. Business name, owner name, location and niche
2. Their main problem in their own words (what's costing them jobs or leads)
3. What they have now: ads, website or landing page, CRM, booking, follow-up
4. Their goal (leads, booked jobs, revenue) and timeline
5. Budget signals and which tier fits (recommend one, and say why)
6. Xavvi's own take: what he noticed on the call that the prospect may not see. Always ask for this if it isn't in the notes, because it makes the proposal personal.

If the prospect is outside the US, still quote in USD and say so once ("All prices are in USD").

## Step 2: Pick the recommended tier
- Has a CRM and just needs leads and follow-up: Starter
- Leads are coming in but leaking (slow replies, no booking, no reminders): Growth
- No time, wants it built and run: Done-for-You
Show all three tiers in the proposal, mark the recommended one, and explain the pick in one or two sentences tied to their problem.

## Step 3: Write the proposal doc

Create it as a Claude doc (Docs artifact type) titled "Triple AAA Proposal for <Business name>". Xavvi exports it to PDF or Word himself. If he names a file format, make that instead.

Sections, in order:
1. **Prepared for**: business, owner, date, "Prepared by Xavvi"
2. **What I heard**: their problem and goal in their words, 3 to 5 short lines. This proves Xavvi listened.
3. **What's really going on**: Xavvi's take. Use the 20% / 80% idea and point to the specific leaks in their setup.
4. **The plan**: the three pillars applied to their business, with concrete examples ("New leads get a text in under 5 minutes", not "AI-powered engagement").
5. **Your options**: the tier table, recommended tier marked, plus the ad spend note and the monthly management line.
6. **Timeline**: a simple week-by-week build, for example Week 1 setup and access, Week 2 build and test, Week 3 launch, then 30 days of support. Adjust to the tier.
7. **Proof**: 2 or 3 results that fit their niche, each with its date range (see Proof rules).
8. **Next step**: one clear action (reply to accept or book a call) and what happens right after.

Length: about 1 to 2 pages. Short paragraphs and lists.

## Step 4: Gmail draft
Create a draft with the Gmail connector. Never send it. Under 120 words, opens with "Hi <first name>,", thanks them for the call, names their main problem in one line, says which tier Xavvi recommends and why in one line, links the proposal or says it's attached, and ends with the one next step. Sign off as Xavvi. Xavvi attaches the exported PDF himself.

## Step 5: Vault note and log
- Save a note at `20_Agency/Proposals/<YYYY-MM-DD> <Business name>.md` (create the folder if missing) with frontmatter `type: proposal`, `prospect`, `date`, `tier_recommended`, `status: sent-pending` (pending, sent-pending, won, lost), the proposal doc link and a short summary.
- Follow the vault rules in the vault's CLAUDE.md, and add one line to `00_Dashboard/Vault Log.md`.
- If the prospect becomes a client, the vault's "new client" flow takes over.

## Proof rules
- Only use results that are in the vault or that Xavvi confirms. Never invent or round up numbers.
- Always attach the date range to a number. Keep the current proof list in the vault, one entry per result:
  - [Client, niche, location]: [result, for example leads and cost per lead], [date range]. Verified in [source] on [date].
  - [Platform reputation, for example Upwork rating and Job Success score].
  - [Testimonial, short version, with the client's permission].
- Pick proof that matches the prospect's niche or problem.

## Writing rules
- Simple, clear words a busy owner understands. No jargon unless the prospect used it.
- No en dashes or em dashes anywhere.
- Bold, confident and personal, but no hype, no fake urgency and no guarantees of results. Say what Xavvi will build and how he'll measure it, never "we guarantee X leads".
- Follow current Meta and Google ad policies in anything you promise. For health, wellness or other special category clients, avoid claims about health outcomes and flag policy limits on targeting.
- Prices exactly as in the tier table. Never discount unless Xavvi says so.

## Before you finish
- Check every number against its source and every price against the tier table.
- Search the doc and email for dashes and remove them.
- Tell Xavvi: the doc link, which tier you recommended and why, anything you left as a placeholder (monthly price), and that the Gmail draft is waiting for him.