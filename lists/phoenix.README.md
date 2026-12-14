# Top 100: Phoenix (incl. Scottsdale, Tempe, Mesa, Paradise Valley)

File: lists/phoenix.csv. Built Dec 13, 2026.

## Sources
- Phoenix New Times "The top 50 restaurants in Phoenix right now" (Aug 20, 2026, fetched).
- Michelin Guide Southwest debut (Aug 27, 2026): no Arizona stars, 7 Bib Gourmands, 12 Selected (fetched via Phoenix New Times).
- azcentral's "100 essential restaurants" 2025 (fetch failed, not used directly), plus editorial consensus for Scottsdale/Paradise Valley fine dining and steakhouses.

## Ranking method
Michelin Bib/Selected and New Times special-occasion picks come first, then other fine dining and steakhouses, then neighborhood favorites, then counter spots. Honest note: metro Phoenix doesn't have 100 widely acclaimed reservation-worthy restaurants. Ranks ~70-100 are solid local favorites or counters, not destination dining. Resy coverage is low (most of the Valley uses OpenTable), so only a handful are Notify-eligible.

## Columns
- rank: synthesized rank (1 = strongest consensus). Not any one publication's order.
- name, neighborhood
- cuisine: primary cuisine, one value (e.g. Italian, Japanese, Steakhouse, Mexican).
- tags: semicolon-separated sub-tags to filter on (pasta, pizza, steakhouse, sushi, omakase, tasting-menu, korean-bbq, raw-bar, bbq, tacos, michelin, michelin-bib, lunch-only ...).
- price: $ to $$$$.
- vibe: semicolon-separated (date-night, scene, classic, special-occasion, buzzy, group-friendly, neighborhood, wine, casual).
- on_resy: yes = a resy.com venue page loaded and was titled for this restaurant on Dec 13, 2026; no = no Resy page found and a booking link on another platform (OpenTable, Tock, SevenRooms) turned up in search; unknown = neither confirmed (many of these are walk-in counters).
- resy_url: the verified venue page. Add ?date=YYYY-MM-DD&seats=N to deep-link.
- booking_platform_if_not_resy: other platform link found, "walk-in" per the sources, or "Tock (unverified)" from general knowledge.
- source_notes: which lists support the pick, then how Resy presence was checked.

## How Resy presence was checked
1. Guessed slugs from the name and fetched https://resy.com/cities/<city-code>/venues/<slug>. A real venue page carries the title "Book Your <Name> Reservation Now on Resy", and unknown slugs return 404.
2. For misses, ran a web search and took any resy.com/opentable/exploretock/sevenrooms link whose slug contains every word of the name, then fetched Resy links again to confirm.
3. Walk-in counter spots weren't checked.
Search found old resy.com links for some places whose pages now 404. Those are marked unknown with a note, since they may have left Resy.
Every on_resy=yes URL was fetched and confirmed. No URLs were made up. A "no" or "unknown" can still be a miss, because Resy sometimes uses odd slugs (e.g. city suffixes). The skill tells the agent to search Resy in the browser before skipping a restaurant.

## Caveats
- Entries tagged "editorial consensus" come from Eater/Infatuation/Michelin coverage as I know it. I didn't re-fetch those articles, so spot-check for closures before publishing.
- Michelin star counts are only specific where a fetched 2025/2026 source confirmed them. Otherwise the tag is just "michelin".
- Re-verify every few months. Restaurants open, close and switch booking platforms often.
