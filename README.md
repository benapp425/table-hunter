# resy-notify

Curated top-100 restaurant lists for the five biggest US cities (New York, Los Angeles, Chicago, Houston, Phoenix), plus the Table Hunter agent skill that sets **Resy "Notify"** alerts on a user's own Resy account for top restaurants that are fully booked, and points out the ones with open tables.

Any AI assistant that can drive a browser can use the skill.

## Contents
- `lists/<city>.csv`: top-100 lists for `new-york`, `los-angeles`, `chicago`, `houston`, `phoenix`
- `lists/<city>.README.md`: sources, ranking method and caveats for each list
- `skill/SKILL.md`: the `resy-notify` skill

## CSV schema
`rank,name,neighborhood,cuisine,tags,price,vibe,on_resy,resy_url,booking_platform_if_not_resy,source_notes`

| Column | Meaning |
|---|---|
| rank | Synthesized rank, 1 = strongest consensus. Not any single publication's order. |
| name, neighborhood | Restaurant name and neighborhood |
| cuisine | Primary cuisine (e.g. Italian, Japanese, Steakhouse) |
| tags | Semicolon-separated sub-tags (pasta, pizza, steakhouse, sushi, omakase, tasting-menu, michelin, lunch-only …) |
| price | $ to $$$$ |
| vibe | Semicolon-separated (date-night, scene, classic, special-occasion, buzzy, group-friendly, neighborhood, wine, casual) |
| on_resy | `yes` = the Resy venue page loaded for this restaurant on Dec 13, 2026; `no` = another booking platform found instead; `unknown` = not confirmed (often walk-in counters) |
| resy_url | Verified Resy venue page. Append `?date=YYYY-MM-DD&seats=N` to deep-link. |
| booking_platform_if_not_resy | Other platform link found, or "walk-in" where sources describe a counter-service spot |
| source_notes | Which lists support the pick, and how Resy presence was checked |

## Sources
Lists were synthesized from 2025–2026 coverage: NYT 100 Best Restaurants in NYC (2025), LA Times 101 Best Restaurants (2025), Chicago magazine's 50 Best Restaurants (2026), the Michelin Guides for New York, California, Chicago (2025), Texas (2025) and the Southwest (2026), Eater Houston 38 (2026), Houston Chronicle Top 100, Phoenix New Times Top 50 (2026), and widely cited editorial picks. Some lower-ranked entries come from editorial consensus and should be spot-checked. See each city README.

Resy presence was checked by fetching guessed `resy.com` venue URLs and by web search, and every `on_resy=yes` URL was confirmed by fetching it. No URLs were invented.

## Per-city completeness (checked Dec 13, 2026)
| City | Rows | on_resy = yes | yes in top 50 | no (other platform) |
|---|---|---|---|---|
| New York | 100 | 63 | 35 | 4 |
| Los Angeles | 100 | 24 | 17 | 6 |
| Chicago | 100 | 13 | 8 | 15 |
| Houston | 100 | 18 | 12 | 11 |
| Phoenix | 100 | 7 | 6 | 12 |

Chicago and Phoenix lean on Tock and OpenTable, so fewer of their top restaurants are on Resy. Lists go stale as restaurants open, close and switch platforms. Re-verify before relying on them.

## License
MIT. See [LICENSE](LICENSE).

## Disclaimers
- This project is **not affiliated with, endorsed by or sponsored by Resy** or American Express. "Resy" is a trademark of its owner and is used here only to describe the service the skill works with.
- Restaurant names and rankings come from third-party publications and are used for identification. Rankings are editorial syntheses and opinions, not endorsements.
- The skill works through Resy's normal web pages in a browser on the user's own account. Users are responsible for following Resy's terms of service. It doesn't bypass bot checks, and it never books, pays or accepts deposits without the user's explicit confirmation.
- Provided "as is", without warranty.
