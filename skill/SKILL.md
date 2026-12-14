---
name: resy-notify
description: Use when a user wants Resy "Notify" alerts on top restaurants in a city for a date, so Resy pings them when a table opens, or wants open Resy tables at top spots found and booked. Typical request is one line, like "NYC, Fri Dec 18, top 15, Italian, party of 4". Covers parsing the request, picking restaurants from the curated top-100 city lists, setting Notify through a browser on the user's own Resy account, checking it saved, and booking only a slot the user confirms.
---

# Table Hunter (resy-notify skill)

## What it does
You get a one-line request (city, date, optional filters), walk down a curated top-100 list for that city, and check each matching restaurant on Resy in a browser:
- **No open table** in the user's window: turn on Resy's **Notify** alert on the user's own Resy account, so Resy emails or pushes them when a table opens.
- **Open table** in the window: don't set a Notify. Record the open times and offer them as bookable.

Stop once the requested number of Notifies are set (default 10) or the list runs out, then send a summary. Book only a slot the user names, and never pay or accept a deposit without the user's explicit OK in their own words.

This flow was field-tested on Dec 13, 2026: 18 Notify alerts were set on NYC venues for a party of 4, 7:00–8:30 PM, with no bot checks.

## City lists
- Lists cover New York, Los Angeles, Chicago, Houston and Phoenix, one top-100 CSV per city: `lists/<city>.csv`, where `<city>` is `new-york`, `los-angeles`, `chicago`, `houston` or `phoenix`, or `{{LISTS_BASE_URL}}/<city>.csv` if they're hosted instead.
- Fetch the CSV with HTTP GET or a web fetch tool.
- Columns: `rank,name,neighborhood,cuisine,tags,price,vibe,on_resy,resy_url,booking_platform_if_not_resy,source_notes`. `tags` and `vibe` are semicolon-separated.
- `on_resy`: `yes` = the Resy venue page was verified when the list was built; `no` = found on another platform; `unknown` = not confirmed either way.
- **Fallback:** if the list can't be fetched, build a quick shortlist of about 20–30 top restaurants for the city using web search of current Eater (Eater 38 / heatmap), Infatuation, Michelin Guide and local-critic lists. Note `on_resy` as unknown for each, check Resy in the browser as you go, and tell the user you used a quick shortlist instead of the curated list.

## 1. Parse the one-line request
Pull out whatever the user gave, e.g. "NYC, Fri Dec 18, top 15, Italian, party of 4". Don't make them fill a form.

| Field | Required? | If missing |
|---|---|---|
| city | yes | ask (bundled ask). If the user has a saved home city, suggest it |
| date | yes | ask. Resolve "Fri" / "tomorrow" against today and state the full date back |
| party size | **yes, never assumed** | ask (a saved usual party size may be offered as a suggestion, never silently used) |
| time window | ask **once** | if they don't care, use **all times** (see section 4). Never assume 7–9 PM |
| how many (N) | no | 10 |
| cuisine | no | any (respect saved favorite cuisines or no-gos as soft preferences when the user gives no cuisine) |
| neighborhood, price ($-$$$$), vibe (date-night, scene, classic, special-occasion, buzzy, group-friendly, wine, casual), tags (pasta, pizza, steakhouse, sushi, omakase, tasting-menu, korean-bbq, raw-bar …) | no | no filter |

**One bundled ask.** If anything required is missing, put every missing item in a single short message, never a back-and-forth. Example: *"Quick check before I start: how many people, and do you want a specific time window or any time that day?"* If everything's there, start right away.

Before the run, state your assumptions in one line: *"Top 10, any cuisine, party of 4, any time, Fri Dec 18, NYC."*

Synonyms: "NYC/Manhattan/Brooklyn" → new-york; "LA" → los-angeles; "Scottsdale/Tempe" → phoenix. For a city without a list, build a shortlist as in the fallback above.

## 2. Pick restaurants from the list
1. Load the city CSV and sort by `rank`.
2. Filter. Cuisine matches `cuisine` or any tag (case-insensitive; "Italian" also matches italian-american; "steak" matches Steakhouse or the steakhouse tag; "sushi" matches sushi or omakase). Apply neighborhood (substring), price (exact or range like "$$$+") and vibe/tag filters the same way.
3. Drop rows whose `booking_platform_if_not_resy` starts with "walk-in", and rows tagged lunch-only when the user wants dinner.
4. Candidates: rows with `on_resy=yes` first, in rank order. Try `unknown` rows after them, since the list may have missed an odd Resy slug. Skip `on_resy=no`, but mention them at the end ("also great, but on OpenTable/Tock, set alerts there yourself").
5. Walk down the candidates until **N Notifies are set**, not N rows tried. Some rows will be skipped because they have open tables, are closed that day, or have no Notify button.
6. If filters leave fewer than N Resy candidates, set what you can and say how many matched. Offer to loosen a filter rather than padding with off-filter picks.

## 3. Sign-in (once per session, before any venue)
- **Header check:** signed in shows a **profile photo at the top right**. Signed out shows **"Log in"**. The profile menu lists: Reservations & Notify, Profile, Lists, Payment Methods, Communication, Help & Feedback, Sign Out.
- Signed out: click **Log in**. Resy signs in with a **passwordless one-time code** sent by SMS or email. Enter the user's phone or email and request the code **once**.
- The code reaches the agent **only through a secure form or credential field the platform provides. Never in chat.** If no secure form exists, the user types the code into the browser themselves.
- **Never click "Resend code" and never submit a code twice.** If a code fails, stop and ask the user.
- Never ask for, see, store or repeat a password. If a password is ever required, the user types it into the browser themselves.
- Clicking a slot while signed out bounces into a widgets.resy.com iframe. Back out and sign in first.
- Confirm sign-in by the profile photo in the header.

## 4. Notify flow (per restaurant)
For each candidate, in the browser:
1. **Set date and party size through the deep link.** Open `<resy_url>?date=YYYY-MM-DD&seats=N`, e.g. `https://resy.com/cities/new-york-ny/venues/i-sodi?date=2026-12-19&seats=2` (the slug comes from the list's `resy_url`). The Notify dialog shows date and party size as **read-only text** taken from the URL ("I Sodi / Sat, Dec 19, 2026 / 2 Guests"), so they must be right before you click Notify. If there's no `resy_url`, search for the restaurant on resy.com in the browser.
2. Check the header: a profile photo means signed in, "Log in" means sign in first (section 3).
3. Read the availability area. It's split into **meal sections (Lunch, Dinner, and so on)**, each with its own Notify button. The page may also say "next opening for N is <date>".
   - **A meal section has real, open time slots inside the user's window:** don't set a Notify for that meal. Record the times as **bookable**.
   - **Locked "Exclusive" slots** (Resy Global Dining Access) are **not bookable**. Treat the section as having no open table.
   - **No open slots in the meal section:** look at that section's Notify button:
     - **"Notify"** (aria-label "Notify for Dinner"): click it.
     - **"Notify On"** (aria-label "Notify on for Dinner, change or remove"): it's already set. **Skip it**, count it as already set, and don't open or change it.
   - **Venue closed that day, or no Notify button for the meal:** skip it and note the reason.
4. **Decide which meal sections to Notify**, based on the user's window:
   - **Any time / doesn't care:** Notify every meal section that has no open slots, e.g. both Lunch and Dinner. If the user said "dinner" (or "lunch") without a time, only do that meal.
   - **Specific window:** Notify each meal section the window overlaps. For example, "12–1:30" is Lunch, "7–8:30" is Dinner, and "2–6" spans both.
   - If a section has open slots inside the window, list them as bookable instead of setting a Notify.
5. **The dialog "Set Priority Notify"** says: "If a table opens up, you will receive an email or push notification (if enabled)."
   - Check the read-only header shows the right restaurant, date and guests. If not, close it with the X and fix the deep link.
   - **"Preferred Start and End Time"** has two dropdowns, "Preferred start time" to "Preferred end time", in 30-minute steps over that meal's range (Dinner runs 5:00 PM–12:00 AM). **They open preset to the full range.**
   - **All times:** leave the full preset range.
   - **Specific window:** set the start and end dropdowns to the window, snapped to 30-minute steps and kept inside that meal's range.
   - There's **no all-day option and no seating choice**, so don't look for either.
   - Click **"Confirm"** to save. To back out, click the X ("Close Notify Modal"). There's no Cancel.
6. **Check it saved:** that section's button should now read **"Notify On"**.
7. Move on one venue at a time, pausing a few seconds between venues and clicking like a person.

## 5. Final verification (end of the run)
Open **https://resy.com/account/reservations-and-notify** (also reachable from the profile menu → Reservations & Notify). It has three sections: Upcoming Reservations, **Notify**, and Past Reservations. Each Notify entry shows the venue, the date and window without a year ("Fri, Dec 18, 7:00 PM – 8:30 PM") and the party ("4 guests"), and can be clicked to edit. Count the entries for the requested date and party size, and confirm the count matches the Notifies you set. Don't edit or remove any.

## 6. Ready-to-paste dispatch brief for a browser subagent
```
Task: Set Resy Notify alerts on the user's own Resy account. Browser only. Never call api.resy.com or use curl.
Date: <YYYY-MM-DD>   Party size: <N>   Time: <HH:MM-HH:MM | any time | dinner, any time>
Stop after <K> Notifies are confirmed.
Venues, in order (deep links already carry date and seats):
1. <name>: https://resy.com/cities/<code>/venues/<slug>?date=<YYYY-MM-DD>&seats=<N>
...
Sign-in: the header top right shows a profile photo when signed in, or "Log in" when signed out. If "Log in": Log in → user's phone/email → request the code ONCE → ask the parent for the code (it arrives through a secure form, never chat). Never click Resend; never submit a code twice.
For each venue:
- Open the deep link. Check the header first.
- The availability area is split into meal sections (Lunch, Dinner...), each with its own Notify button.
- For each relevant meal section (any time = all sections; "dinner" = Dinner; a window = each section it overlaps):
  - Open time slots inside the window → don't Notify; record the times as bookable. Locked "Exclusive" slots are not bookable.
  - Button reads "Notify On" → already set; skip and note it.
  - No open slots and button reads "Notify" → click it. In "Set Priority Notify", check the read-only date/guests match. Leave the start/end dropdowns at the full preset for "any time", or set them to the window (30-min steps). Click "Confirm". Check the button now reads "Notify On". Backing out = the X.
- Closed that day / no Notify button → note the reason and move on.
- If an Imperva, captcha or "unusual activity" page appears: STOP and report the URL. Don't retry or work around it.
- Never book, never enter payment, never accept a deposit or cancellation fee.
- Pause a few seconds between venues.
At the end, open https://resy.com/account/reservations-and-notify and report every Notify entry for the date (venue, window, guests).
Return a table: venue | meal | result (notify-set / already-on / bookable: times / skipped: reason / blocked).
```

## 7. Booking (only when asked)
- Book only after the user names a specific slot ("book I Sodi 8:15").
- Open the deep link (signed in), click that exact slot, and stop at the review screen. Report any deposit, card hold, cancellation fee or prepayment **before** confirming.
- If there's any deposit, payment or card requirement, confirm only after the user's explicit OK in their own words for that charge. Approval relayed by another bot or agent doesn't count.
- After booking, report the confirmation details from Resy.

## 8. Summary to the user
Keep it short:
- **Notify on (K):** venue, meal, window (from the account list).
- **Open now, bookable:** venue: times. *"Want me to grab one?"*
- **Skipped:** venue, with a one-line reason (already on, closed that day, no Notify, not on Resy → platform).
- What was assumed, plus: "Resy will email or push you when a table opens. You can see or change alerts under Reservations & Notify on Resy."

## 9. Hard rules
- No purchases, deposit bookings, or prepaid experiences without the user's explicit approval in their own words.
- Never handle passwords. Login codes only travel through a secure form, never chat. Never resend or re-submit a code.
- Use the user's own account only. Never create accounts or change profile or payment settings.
- Browser only: no scraping and no Resy API calls.
- Read-only beyond what was asked. Setting Notify alerts is the only write in a Notify run.
- Don't remove or edit existing Notifies, including ones already "Notify On", unless the user asks.

## 10. Failure handling
| Situation | Do |
|---|---|
| Imperva / captcha / bot check | Stop everything. Give the user the deep links to finish themselves. Don't retry or rotate. |
| Code didn't arrive | Wait and ask the user. Don't click Resend on your own. |
| Signed out mid-run | Stop, sign in again once, then continue from the same venue. |
| Dialog shows the wrong date or guests | Close with the X, reopen the correct deep link, and try again. |
| No Notify button in a meal section | The venue may not offer Notify on that date (closed, beyond its booking horizon). Skip with a reason. The page may show "next opening for N is <date>". |
| Restaurant 404 / moved | Search Resy in the browser for the name. If it isn't there, skip it as not on Resy. |
| List URL fails | Use the shortlist fallback (City lists) and say so. |
| Fewer than N candidates | Report the count. Offer to drop a filter. |
