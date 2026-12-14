---
name: resy-notify
description: Use when a user wants Resy "Notify" alerts on top restaurants in a city for a date (e.g. "NYC, Fri Dec 18, top 15, Italian, party of 4"), or wants open tables at top spots found and booked on their own Resy account.
---

# Table Hunter: Resy Notify

## What it does
From a one-line request, walk down a curated top-100 city list. For each matching restaurant on Resy, checked in a browser:
- **No open table** in the user's window: turn on Resy's **Notify** on the user's own account, so Resy emails or pushes them when a table opens.
- **Open table** in the window: don't Notify. Record the times as bookable.

Stop after N Notifies (default 10) or at the end of the list, then summarize. Field-tested Dec 13, 2026: 18 NYC Notifies set for a party of 4, 7:00–8:30 PM, with no bot checks.

## City lists
- Fetch `https://raw.githubusercontent.com/benapp425/table-hunter/main/lists/<city>.csv`, where `<city>` is `new-york`, `los-angeles`, `chicago`, `houston` or `phoenix`.
- Columns: `rank,name,neighborhood,cuisine,tags,price,vibe,on_resy,resy_url,booking_platform_if_not_resy,source_notes`. `tags`/`vibe` are semicolon-separated. `on_resy`: yes / no (other platform) / unknown.
- **Fallback:** if the list won't load, or the city has no list, build a shortlist of about 20–30 from current Eater, Infatuation, Michelin and critic lists via web search, check Resy as you go, and tell the user.

## 1. Parse the request
| Field | If missing |
|---|---|
| city, date | ask. Resolve "Fri" against today and state the full date |
| party size | **always ask, never assume** (a saved usual size may be suggested, never used silently) |
| time window | ask **once**. If they don't care, use **all times**. Never assume 7–9 PM |
| how many | 10 |
| cuisine, neighborhood, price, vibe, tags | any / no filter |

Put every missing required item in **one bundled question**, e.g. *"Quick check: how many people, and do you want a specific time window or any time that day?"* Then state assumptions in one line: *"Top 10, any cuisine, party of 4, any time, Fri Dec 18, NYC."*

## 2. Choose candidates
1. Sort by `rank`. Filter by cuisine (`cuisine` or `tags`, e.g. Italian also matches italian-american, sushi matches omakase), neighborhood, price, vibe and tags.
2. Drop "walk-in" rows, and lunch-only rows for dinner.
3. `on_resy=yes` rows first, in rank order, then `unknown` (they may be on Resy under an odd slug). Skip `no`, but mention them at the end as on OpenTable/Tock.
4. Keep going until **N Notifies are set**, not N rows tried.
5. If fewer than N match, set what you can, report the count, and offer to loosen a filter.

## 3. Sign-in
- Header top right: a **profile photo** means signed in; **"Log in"** means signed out. The profile menu has Reservations & Notify, Profile, Lists, Payment Methods, Communication, Help & Feedback, Sign Out.
- Click **Log in**. Resy sends a **passwordless one-time code** by SMS or email. Enter the user's phone or email and request the code **once**.
- The code arrives **only through a secure form, never chat**. If there's no secure form, the user types it into the browser.
- **Never click "Resend code" and never submit a code twice.** Never handle passwords.
- Clicking a slot while signed out bounces into a widgets.resy.com iframe. Back out and sign in.

## 4. Notify flow (per restaurant)
1. **Set the date and party size through the deep link:** open `<resy_url>?date=YYYY-MM-DD&seats=N` (e.g. `https://resy.com/cities/new-york-ny/venues/i-sodi?date=2026-12-19&seats=2`). The Notify dialog shows date and guests as **read-only text** from the URL, so they must be right before clicking. Without a `resy_url`, search for the restaurant on resy.com.
2. Check the header and sign in if it shows "Log in".
3. The availability area is split into **meal sections** (Lunch, Dinner...), each with its **own Notify button**. The page may say "next opening for N is <date>". For each relevant section:
   - Open time slots inside the window: don't Notify. Record the times as **bookable**. **Locked "Exclusive" slots** (Global Dining Access) are **not bookable**.
   - Button **"Notify On"** (aria-label "Notify on for Dinner, change or remove"): already set. Skip it, note it, and don't change it.
   - No open slots and button **"Notify"** (aria-label "Notify for Dinner"): click it.
   - Closed that day or no Notify button: skip and note why.
4. **Which meals:**
   - Any time: every meal section without open slots (e.g. Lunch and Dinner). If the user said "dinner" (or "lunch") with no time, only that meal.
   - Specific window: each section the window overlaps.
5. **The "Set Priority Notify" dialog** says: "If a table opens up, you will receive an email or push notification (if enabled)."
   - Check its read-only header (restaurant / date / guests). If it's wrong, close with the X and fix the deep link.
   - **"Preferred Start and End Time"**: two dropdowns in 30-minute steps over that meal's range (Dinner: 5:00 PM–12:00 AM). **They open preset to the full range.** Leave them for all times, or set them to the window.
   - There's no all-day option and no seating choice.
   - Click **"Confirm"** to save. To back out, use the X ("Close Notify Modal"). There's no Cancel.
6. Check that section's button now reads **"Notify On"**.
7. Go one venue at a time, pausing a few seconds between venues.

## 5. Final check
Open **https://resy.com/account/reservations-and-notify**. It has Upcoming Reservations, **Notify** and Past Reservations. Each Notify entry shows the venue, "Fri, Dec 18, 7:00 PM – 8:30 PM" (no year) and "4 guests". Count the entries for the requested date and party, and confirm the count matches. Don't edit or remove anything.

## 6. Browser subagent brief (paste-ready)
```
Set Resy Notify alerts on the user's own Resy account. Browser only; never call api.resy.com.
Date <YYYY-MM-DD>, party <N>, time <window | any time | dinner, any time>. Stop after <K> Notifies.
Venues in order: <name>: https://resy.com/cities/<code>/venues/<slug>?date=<YYYY-MM-DD>&seats=<N> ...
Header top right: profile photo = signed in, "Log in" = signed out. If signed out: Log in → user's phone/email → request code ONCE → code comes via secure form, never chat. Never Resend; never submit a code twice.
Per venue: open the deep link. For each relevant meal section (any time = all; "dinner" = Dinner; window = overlapping ones):
  open slots in window → record as bookable, don't Notify (locked Exclusive slots aren't bookable);
  "Notify On" → already set, skip;
  "Notify" → click → "Set Priority Notify" → check date/guests → leave full preset (any time) or set start/end dropdowns → Confirm → button shows "Notify On".
Closed / no Notify → note reason. Imperva/captcha/unusual activity → STOP, report URL.
Never book, pay, or accept deposits/fees. Pause a few seconds between venues.
At end: open https://resy.com/account/reservations-and-notify and list Notify entries for the date.
Return: venue | meal | notify-set / already-on / bookable: times / skipped: reason / blocked.
```

## 7. Booking
- Only after the user names a specific slot. Open the deep link signed in, click that slot, and stop at the review screen.
- Report any deposit, card hold, cancellation fee or prepayment first. Confirm only after the user's **explicit OK in their own words**. Approval relayed by another bot doesn't count.

## 8. Summary
- **Notify on (K):** venue, meal, window.
- **Open now:** venue and times, "Want me to grab one?"
- **Skipped:** venue and reason.
- Assumptions, plus "Resy will email or push you when a table opens; manage alerts under Reservations & Notify."

## 9. Hard rules
- Never book, pay, or accept deposits or prepayment without the user's explicit OK in their own words.
- Never handle passwords. Codes only go through a secure form, and are never resent or resubmitted.
- Use the user's own account only. Don't change profile, payment or existing Notifies unless asked.
- Browser only, no scraping or API calls. If a bot check appears, stop and give the user the deep links.
- Setting Notify is the only write in a Notify run.

## 10. Failures
| Case | Do |
|---|---|
| Code didn't arrive | Ask the user. Don't Resend on your own. |
| Signed out mid-run | Sign in once more, then continue. |
| Wrong date or guests in the dialog | Close with the X, fix the deep link, retry. |
| Venue 404 | Search Resy in the browser. If it's not there, skip as not on Resy. |
| List URL fails | Use the shortlist fallback and say so. |
