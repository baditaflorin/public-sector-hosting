# Public-sector web hosting: tier 2 (indicative)

**Coverage first:** as of 2026-12-04, 140,781 tier-2 domains were found in 361 country groups, and 63,605 (45.2%) have a hosting network measured. Measurement of the rest was not finished when this snapshot was taken, and it is uneven: some countries are covered far better than others (see `share_measured_pct`). 81 country groups have 30 or more measured domains, so only those are published.

## What tier 2 is

Public bodies that do **not** use an official government suffix, so the suffix tier (`README.md`) does not find them. Tier 2 lists only domains where two separate automated classifications by DomainScope agree that the domain is a public body. Domains where the two disagree (for example one says government and the other says company), and domains with only one of them, are left out. That is a consistency check between two automated results, not a hand check and not a registry fact: **some listed domains are not public bodies, and some public bodies are missing.** Its precision has not been verified by hand.

Because of that, tier 2 is kept apart. Its files carry the prefix `tier2-`, it has its own counts and its own coverage, and it is never added to, merged with or ranked against the suffix tier. No individual domain is listed.

## Files

- `data/tier2-countries.csv`: one row per country group (all 361), with `status` = `published` or `too_few_to_say`.
- `data/tier2-networks.csv`: for published countries, the ten biggest hosting networks and their share of that country's measured tier-2 domains.
- `data/tier2.json`: the same, in one file, with the metadata.

The columns mean the same as in `countries.csv` of the suffix tier, except `tier2_domains_found` (domains in tier 2 for that country). Countries are named as in DomainScope's own country field, which is why the names are not the same list as in the suffix tier.

## Read the numbers with care

- **Indicative, not checked.** Produced by DomainScope's own fleet of automated services. Indicative: not independently checked and can be wrong.
- **Coverage is partial and uneven.** About 45.2% of tier-2 domains have a measured network. A share computed on a part of a country is not the share for the country.
- **A CDN hides the real host**, and **the CDN share is a lower bound** (a CDN check that gave no answer counts as not behind a CDN). Read `big3_us_networks_pct` together with `behind_cdn_pct`.
- **Country is DomainScope's own assignment** and can differ from where a body is based.
- **One point in time.** Everything is a snapshot on 2026-12-04. Hosting changes.

## Published countries (alphabetical, not a ranking)

| Country | Measured of found | On Cloudflare / Amazon / Microsoft | Behind a CDN |
|---|---|---|---|
| Algeria | 34 of 157 | 8.8% | 5.9% |
| Argentina | 114 of 476 | 33.3% | 16.7% |
| Armenia | 71 of 135 | 35.2% | 22.5% |
| Australia | 368 of 914 | 58.7% | 39.4% |
| Austria | 831 of 1,369 | 33.6% | 2.4% |
| Azerbaijan | 38 of 112 | 47.4% | 26.3% |
| Belarus | 112 of 1,028 | 2.7% | 0.9% |
| Belgium | 812 of 1,399 | 22.3% | 11.2% |
| Bosnia and Herzegovina | 167 of 425 | 18.6% | 14.4% |
| Brazil | 236 of 1,698 | 28.4% | 17.8% |
| Bulgaria | 266 of 660 | 25.9% | 16.5% |
| Canada | 2,252 of 3,822 | 46.3% | 25.2% |
| Chile | 302 of 892 | 28.5% | 9.9% |
| China | 320 of 791 | 3.8% | 0.3% |
| Colombia | 61 of 445 | 41.0% | 19.7% |
| Croatia | 532 of 1,025 | 11.7% | 6.2% |
| Czech Republic | 1,679 of 3,392 | 6.0% | 1.4% |
| Denmark | 371 of 739 | 24.8% | 9.7% |
| Egypt | 34 of 105 | 17.6% | 11.8% |
| Estonia | 195 of 354 | 55.4% | 38.5% |
| European Union | 44 of 97 | 38.6% | 11.4% |
| Faroe Islands | 40 of 70 | 42.5% | 2.5% |
| Finland | 428 of 733 | 24.3% | 22.9% |
| France | 10,123 of 15,165 | 6.6% | 4.0% |
| Georgia | 54 of 92 | 13.0% | 5.6% |
| Germany | 7,347 of 11,405 | 3.3% | 2.3% |
| Ghana | 33 of 77 | 21.2% | 12.1% |
| Greece | 343 of 777 | 25.9% | 12.8% |
| Hong Kong | 56 of 113 | 37.5% | 19.6% |
| Hungary | 782 of 1,646 | 4.3% | 1.9% |
| Iceland | 149 of 201 | 72.5% | 36.9% |
| India | 1,195 of 4,431 | 17.2% | 9.0% |
| Indonesia | 252 of 1,865 | 61.9% | 14.3% |
| Iran | 106 of 482 | 0.0% | 0.0% |
| Ireland | 272 of 442 | 57.7% | 22.8% |
| Israel | 55 of 198 | 60.0% | 36.4% |
| Italy | 983 of 2,398 | 17.0% | 7.4% |
| Japan | 1,249 of 5,292 | 11.4% | 6.2% |
| Kazakhstan | 105 of 451 | 9.5% | 4.8% |
| Kenya | 35 of 127 | 11.4% | 8.6% |
| Latvia | 121 of 230 | 15.7% | 5.0% |
| Lithuania | 90 of 359 | 22.2% | 15.6% |
| Luxembourg | 150 of 214 | 8.0% | 9.3% |
| Malaysia | 105 of 321 | 35.2% | 21.9% |
| Mexico | 183 of 757 | 32.8% | 19.7% |
| Moldova | 64 of 374 | 10.9% | 6.2% |
| Montenegro | 46 of 112 | 19.6% | 8.7% |
| Morocco | 69 of 193 | 36.2% | 23.2% |
| Netherlands | 910 of 1,754 | 22.4% | 6.5% |
| New Zealand | 111 of 227 | 62.2% | 29.7% |
| Nigeria | 64 of 314 | 21.9% | 15.6% |
| Norway | 334 of 650 | 27.8% | 27.5% |
| Pakistan | 50 of 302 | 38.0% | 20.0% |
| Peru | 30 of 178 | 30.0% | 16.7% |
| Philippines | 80 of 394 | 36.2% | 22.5% |
| Poland | 1,249 of 3,144 | 3.1% | 2.4% |
| Portugal | 438 of 1,094 | 12.1% | 6.6% |
| Romania | 1,186 of 3,361 | 6.7% | 2.9% |
| Russia | 1,959 of 6,699 | 2.0% | 0.9% |
| Russian Federation | 35 of 59 | 2.9% | 2.9% |
| Saudi Arabia | 56 of 156 | 30.4% | 17.9% |
| Serbia | 223 of 585 | 8.5% | 5.8% |
| Singapore | 51 of 127 | 56.9% | 51.0% |
| Slovakia | 634 of 1,473 | 3.2% | 1.7% |
| Slovenia | 257 of 490 | 3.9% | 1.6% |
| South Africa | 134 of 274 | 18.7% | 9.0% |
| South Korea | 224 of 1,149 | 2.7% | 0.9% |
| Spain | 4,070 of 6,939 | 7.5% | 3.7% |
| Sweden | 647 of 1,038 | 7.9% | 8.5% |
| Switzerland | 1,582 of 3,473 | 4.2% | 3.0% |
| Taiwan | 61 of 220 | 34.4% | 18.0% |
| Thailand | 95 of 416 | 41.1% | 21.1% |
| Tunisia | 36 of 68 | 11.1% | 8.3% |
| Turkey | 369 of 1,141 | 19.2% | 10.0% |
| Ukraine | 137 of 594 | 26.3% | 16.8% |
| United Arab Emirates | 99 of 231 | 50.5% | 33.3% |
| United Kingdom | 1,449 of 3,438 | 43.3% | 20.6% |
| United States | 11,638 of 26,454 | 46.7% | 25.0% |
| Uruguay | 91 of 167 | 9.9% | 4.4% |
| Uzbekistan | 82 of 277 | 1.2% | 1.2% |
| Vietnam | 159 of 712 | 13.8% | 5.7% |

## Licence and attribution

Data: Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE`. Attribute as: "DomainScope, public-sector web hosting, tier 2 (indicative), 2026-12-04 (https://domainscope.scrapetheworld.org)".
