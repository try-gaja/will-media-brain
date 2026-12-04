---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-26 | company | site pages, the subdomains makers, future4cities and newmediacademy | Firecrawl scrape, 10 calls, waitFor 3000 to 5000 | the home, cosa-facciamo and Future4Cities counters render as 0, the academy counters as broken numbers; the cosa-facciamo video behind a cookie consent; Playwright locked by a parallel session |
| 2026-11-26 | company | press, the LinkedIn company page, the leaders' profiles | Exa search 5 calls, Exa fetch 1, Firecrawl query 1 | none; the LinkedIn slug is not in the footer, read from the Contatti FAQ |
| 2026-11-26 | competitors | the three competitors' brand pages, the group services page, a news site of the field | Firecrawl scrape 10 calls, Exa fetch 2 | ciaopeople.com failed on an SSL certificate error on both tools, ciaopeople.it answered; factanza.it is a placeholder, the live site is factanza.com |
| 2026-11-26 | competitors | the field in four clusters, the press, price lists, job ads | Exa search, 10 calls | none |
| 2026-11-26 | audience | the partnership page, a 49-page PDF deck, one article | Firecrawl scrape, 3 calls | none; LinkedIn job pages did not render, read the group's careers hub as indexed |
| 2026-11-26 | audience | client releases, trade press, profiles | Exa search, 8 calls | none |
| 2026-11-26 | audience deep | buyer surveys, job ads, public bodies' papers and tenders | Exa search 17, Firecrawl 2 | Reddit refused by Firecrawl as unsupported, by Exa fetch on old.reddit.com, and Playwright held by another session: no thread read |
| 2026-11-26 | narrative | the home counters, cosa-facciamo, the Meta and LinkedIn ad libraries | the Chrome browser, 7 page loads, Playwright held by another session | Firecrawl reads the home counters as 0, the browser as 9, 4.7M, 1.6M, 83M; the Meta keyword query returns unrelated advertisers, the exact phrase "willmedia.it" isolates Will; the LinkedIn advertiser filter does not apply |
| 2026-11-26 | narrative | partnership, chi-siamo, Future4Cities, the YouTube page of the business-model video | Firecrawl scrape, 4 calls; Exa search, 10 | the cookie-gated video read through its YouTube transcript |
| 2026-11-26 | voice | the stylesheets, the font loader and the logo files of a WordPress site on the Outgrid theme | curl, 5 files and 4 downloads | none; the colour tokens are the theme's `--uicore-*` variables; four press-kit URLs answer 301 to the home |
| 2026-11-26 | voice | the home and chi-siamo pages, branding format | Firecrawl, 5 calls | the branding read swaps primary and accent between the two pages; the files win |
| 2026-11-26 | voice | the LinkedIn company page and the leaders' posts | Exa search, 6 calls | posts returned as their first lines only |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
