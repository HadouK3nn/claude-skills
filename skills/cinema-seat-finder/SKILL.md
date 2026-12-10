---
name: "cinema-seat-finder"
description: "Find the best open cinema seats (eye level, middle) across Ayala Malls and SM Cinema branches for a movie, dates and time window. Use when asked to find, compare or recommend movie seats."
---

# Cinema Seat Finder (Ayala All Access + SM Cinema)

Scan every showtime for a movie at the cinemas the user names, read each seat map, and recommend the best seats by date and time. Works with Claude in Chrome. Never buys tickets.

## 1. Confirm the inputs (ask only for what is missing)
- Movie title
- Cinemas (for example: Ayala Center Cebu, Ayala Malls Central Bloc, SM City J Mall Cebu)
- Number of seats (default 2, side by side, no aisle between)
- Time window (default afternoon and evening: shows starting 1:00 PM to about 10:00 PM; skip morning and after 11 PM)
- Dates (default: the first week of release through the last bookable date)
- Whether to keep a process log for a video (default: ask once)

## 2. Seat rules (Xavvi's preferences, apply in this order)
1. **Two-level halls** (a clear vertical gap splits the rows, for example Ayala Center Cebu rows A to J lower, K to R upper): use the **upper level only**. Eye-level target = the middle row of the upper level (row N at Ayala Center Cebu).
2. **Single-level halls**: use rows from the middle of the hall back. Eye-level target = the row about 2/3 of the way back.
3. **Never pick the last row** unless nothing else exists.
4. **Middle**: the pair's centre must be within 25% of the hall's centre line. Prefer 0 to 7%.
5. Rank pairs by distance from the eye-level target row first, then by closeness to centre. Start at eye level and move outward. Do not favour the back row.
6. Be honest about quality: a pair at the aisle edge of the middle block is "edge of middle", not "centre".

Known hall layouts (verify each run, they can change):
- Ayala Center Cebu Cinemas 1, 2, 3: 18 rows, two levels (A to J, K to R). Target row N.
- Ayala Malls Central Bloc Cinema 4: 16 rows A to P, single level. Target row L.
- Ayala Malls Central Bloc Cinema 2: 12 rows A to L. Target row I. Cinema 1: 8 rows (A-Luxe), often sold out.
- SM City J Mall Cebu Cinema 2: 7 rows A to G, 14 seats per row. Target row F. Centre = seats 7-8 / 8-9.

## 3. Sites and how they behave
**Ayala Malls cinemas: ayalaallaccess.com** (the old sureseats.com and ayalamallscinemas.com.ph are dead or broken; do not force past security errors)
- Film page: find the link on the homepage containing the movie name (for example /films/Avengers-Doomsday/HO00000111).
- Click "Select cinemas", tick the malls (up to 5), close the panel.
- Date tabs: click them with JavaScript (`[role="tab"]` whose text ends with "16 DEC"), because off-screen tabs often ignore clicks.
- Collect showtime links: `a[href*="/order/showtimes/"]` gives /order/showtimes/<id>/seats.
- Seat maps open **without login**.
- Seat numbers count **down from left to right** (for example K11, K10 ... K5). Explain this when giving seat numbers.

**SM Cinema: smcinema.com**
- Same platform style. Film page /films/<Movie>/<id>, "Add cinemas" then search the branch name.
- Showtime links go to /order/showtimes/<id>/tickets.
- **Requires sign-in** to see seats. Claude never types passwords or creates the account itself. If the user wants an account, open /sign-up, fill only the non-password fields they give you, and leave the password, the terms consent box, the Sign up click and any verification code to them.
- After sign-in, check the header says "Hi, <name>". If it still says "Sign in", the user signed in elsewhere (app, other browser or profile): ask them to sign in inside the Claude tab group.
- Seats appear only after choosing a ticket quantity: click + twice, then "Select seats". SM auto-selects 2 seats as a short hold. Nothing is bought; holds expire. Tell the user this.

## 4. Scanning method (fast)
Read seats from the DOM, not screenshots. Each seat is `svg.v-seat-picker-seat[role="button"]` with `aria-label` like "Normal seat K10"; free seats have class `--available` (on SM, also count `--selected` as free).

Scan many shows in one go by loading each seat page in a hidden same-site iframe, waiting for the seat SVGs, scanning, then removing the frame. Store results on `window.__results` and poll, because the JavaScript tool times out after about 45 seconds. Run Ayala and SM in two tabs at the same time. For SM, the iframe script also clicks + twice and "Select seats" before scanning.

Scanner core (adapt the row rules per hall):
```js
// Read every seat: row, number, x position, free or not
const seats=[...doc.querySelectorAll('svg.v-seat-picker-seat[role="button"]')].map(e=>{
  const m=e.getAttribute('aria-label').match(/([A-Z]+)(\d+)$/); const r=e.getBoundingClientRect();
  return {row:m[1], num:+m[2], x:r.left, w:r.width, avail:/--available|--selected/.test(e.getAttribute('class'))};
});
// Group by row, find the hall's centre line
const rows={}; seats.forEach(s=>(rows[s.row]=rows[s.row]||[]).push(s));
const mn=Math.min(...seats.map(s=>s.x)), mx=Math.max(...seats.map(s=>s.x)), mid=(mn+mx)/2;
// For each allowed row: two touching free seats (no aisle), offset from centre in %
// keep offset <= 25, rank by |rowIndex - targetRow| then offset
```
Detect two-level halls by measuring the vertical gap between rows (`getBoundingClientRect().top`); a gap over 1.5x the normal row spacing marks the split.

Always spot-check one result with a screenshot before reporting, and re-check any seat the user questions.

## 5. Output
- One section per date: every afternoon/evening show with its best 2 to 4 pairs, labelled (centre, edge of middle, side, one row ahead/behind eye level). Say plainly when a day has nothing good.
- A top 5 table: date and time, cinema and hall, seats, one-line reason. Include the best early option and the best overall.
- State the check time and that seats change fast.
- Use simple language and no en or em dashes.

## 6. Optional video log
If the user wants to make content from the run: keep PROCESS_LOG.md as a storyboard table (step, what Claude did, what happened, screenshot), save key screenshots with numbered names (dead ends, cinema picker, showtimes, seat map, sold-out check, good seats, login wall), keep RESULTS.md and the scanner script, and send a zip. Include roadblocks and how they were handled; they make the best story beats.

## Safety
- Never enter passwords, card details or verification codes. Never complete a purchase.
- Do not bypass browser security errors or bot checks.
- Close the tabs you opened when done.