# Top 100: Los Angeles

File: lists/los-angeles.csv. Built Dec 13, 2026.

## Sources
- Los Angeles Times "101 Best Restaurants in L.A." 2025 (ranked, fetched via joinpearl.co's full-ranking mirror, which also shows 2026 Michelin awards).
- Michelin Guide California 2025/2026, plus editorial consensus (Bestia, Mother Wolf, Gjelina, Felix, Jon & Vinny's, Horses, Spago, Musso & Frank, Matū).

## Ranking method
The LA Times list puts many counter-service and taco spots high (its #1 is Mercado La Paloma). This bot is for reservations, so reservation-taking restaurants from the LAT list (in LAT order) and Resy-relevant staples go first, and LAT's walk-in picks fill ranks ~72-100. Several LAT picks are outside the city (Torrance, Costa Mesa, Hermosa Beach, Long Beach, Anaheim). Resy coverage in LA is thinner than in NY, and many top LA tasting menus use Tock or OpenTable.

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
