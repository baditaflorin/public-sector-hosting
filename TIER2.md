# Public-sector web hosting: tier 2 (indicative)

**Coverage first:** as of 2026-12-04, 140,787 tier-2 domains were found in 239 country groups, and 132,118 (93.8%) have a hosting network measured. The rest could not be measured (the lookup got no answer); coverage differs a little by country, see `share_measured_pct`. 135 country groups have 30 or more measured domains, so only those are published.

## What tier 2 is

Public bodies that do **not** use an official government suffix, so the suffix tier (`README.md`) does not find them. Tier 2 lists only domains where two separate automated classifications by DomainScope agree that the domain is a public body. Domains where the two disagree (for example one says government and the other says company), and domains with only one of them, are left out. That is a consistency check between two automated results, not a hand check and not a registry fact: **some listed domains are not public bodies, and some public bodies are missing.** Its precision has not been verified by hand.

Because of that, tier 2 is kept apart. Its files carry the prefix `tier2-`, it has its own counts and its own coverage, and it is never added to, merged with or ranked against the suffix tier. No individual domain is listed.

## Cross-check of the measured network

On 2026-12-04, 200 measured tier-2 domains drawn at random were looked up again from outside DomainScope: each name was resolved with a public resolver and its address mapped to a network in an independent public routing source. Of the 199 that could be re-checked, 195 (98.0%) matched the network in this dataset exactly, 3 more had moved to another network since the measurement (so 99.5% matched or had moved), and 1 (0.5%) differed. This checks the measured network only; **it says nothing about whether a domain is a public body**, which is what the label of tier 2 rests on. A sample of 200 gives a rough figure, not a guarantee for every country.

## Files

- `data/tier2-countries.csv`: one row per country (all 239), with `status` = `published`, `too_few_to_say` or `not_a_country`.
- `data/tier2-networks.csv`: for published countries, the ten biggest hosting networks and their share of that country's measured tier-2 domains.
- `data/tier2.json`: the same, in one file, with the metadata.

The columns mean the same as in `countries.csv` of the suffix tier, except `tier2_domains_found` (domains in tier 2 for that country). Country names are normalised: different spellings of one country (for example "Russia" and "Russian Federation") are merged. Labels that are not a single country (regions, multi-country groups, unrecognised names) are folded into one row, `(other: regional or multi-country labels, unrecognised names)`, which carries counts only (`not_a_country`) and no shares. The country is DomainScope's own assignment.

## Read the numbers with care

- **Indicative, not checked.** Produced by DomainScope's own fleet of automated services. Indicative: not independently checked and can be wrong.
- **Coverage is high but not complete.** About 93.8% of tier-2 domains have a measured network; the rest did not answer, and sites that do not answer may differ from those that do. See `share_measured_pct` per country.
- **A CDN hides the real host**, and **the CDN share is a lower bound** (a CDN check that gave no answer counts as not behind a CDN). Read `big3_us_networks_pct` together with `behind_cdn_pct`.
- **Country is DomainScope's own assignment** and can differ from where a body is based; a few countries are under- or over-counted because of it.
- **One point in time.** Everything is a snapshot on 2026-12-04. Hosting changes.

## Published countries (alphabetical, not a ranking)

| Country | Measured of found | On Cloudflare / Amazon / Microsoft | Behind a CDN |
|---|---|---|---|
| Albania | 41 of 41 | 41.5% | 43.9% |
| Algeria | 149 of 157 | 8.7% | 10.1% |
| Andorra | 45 of 46 | 24.4% | 17.8% |
| Angola | 44 of 45 | 22.7% | 15.9% |
| Argentina | 442 of 476 | 26.7% | 21.0% |
| Armenia | 129 of 135 | 34.1% | 27.9% |
| Aruba | 32 of 35 | 46.9% | 21.9% |
| Australia | 853 of 914 | 58.3% | 46.4% |
| Austria | 1,291 of 1,370 | 31.4% | 4.1% |
| Azerbaijan | 107 of 112 | 47.7% | 39.3% |
| Bangladesh | 184 of 197 | 31.5% | 29.3% |
| Belarus | 1,013 of 1,028 | 1.0% | 0.6% |
| Belgium | 1,321 of 1,399 | 20.1% | 12.3% |
| Benin | 74 of 75 | 17.6% | 17.6% |
| Bermuda | 32 of 35 | 28.1% | 28.1% |
| Bolivia | 48 of 49 | 31.2% | 25.0% |
| Bosnia and Herzegovina | 405 of 428 | 15.8% | 15.1% |
| Brazil | 1,601 of 1,698 | 32.0% | 32.4% |
| Bulgaria | 623 of 660 | 19.6% | 15.7% |
| Burkina Faso | 55 of 56 | 7.3% | 3.6% |
| Cameroon | 100 of 104 | 9.0% | 7.0% |
| Canada | 3,636 of 3,823 | 44.5% | 29.0% |
| Cayman Islands | 30 of 33 | 30.0% | 13.3% |
| Chile | 861 of 892 | 25.7% | 15.4% |
| China | 654 of 792 | 3.8% | 2.0% |
| Colombia | 418 of 445 | 25.8% | 21.5% |
| Costa Rica | 47 of 52 | 25.5% | 21.3% |
| Croatia | 977 of 1,025 | 9.8% | 6.9% |
| Cyprus | 48 of 51 | 64.6% | 64.6% |
| Czech Republic | 3,176 of 3,393 | 6.1% | 2.5% |
| Côte d'Ivoire | 139 of 143 | 14.4% | 17.3% |
| Democratic Republic of the Congo | 88 of 93 | 17.0% | 15.9% |
| Denmark | 710 of 739 | 22.3% | 10.3% |
| Dominican Republic | 49 of 51 | 53.1% | 40.8% |
| Ecuador | 59 of 63 | 32.2% | 28.8% |
| Egypt | 97 of 106 | 25.8% | 20.6% |
| Estonia | 340 of 354 | 43.2% | 35.3% |
| Ethiopia | 35 of 37 | 17.1% | 14.3% |
| European Union | 93 of 99 | 31.2% | 16.1% |
| Faroe Islands | 66 of 70 | 51.5% | 4.5% |
| Finland | 690 of 733 | 23.5% | 28.3% |
| France | 14,421 of 15,166 | 6.8% | 4.9% |
| French Polynesia | 31 of 32 | 25.8% | 19.4% |
| Georgia | 86 of 92 | 16.3% | 11.6% |
| Germany | 10,793 of 11,405 | 3.9% | 3.5% |
| Ghana | 71 of 77 | 26.8% | 23.9% |
| Greece | 734 of 777 | 26.4% | 15.3% |
| Greenland | 32 of 32 | 34.4% | 25.0% |
| Guatemala | 45 of 48 | 31.1% | 26.7% |
| Honduras | 36 of 42 | 27.8% | 27.8% |
| Hong Kong | 106 of 114 | 40.6% | 31.1% |
| Hungary | 1,564 of 1,646 | 4.7% | 2.9% |
| Iceland | 194 of 201 | 70.1% | 40.7% |
| India | 4,163 of 4,431 | 21.7% | 14.7% |
| Indonesia | 1,365 of 1,865 | 40.5% | 30.8% |
| Iran | 454 of 483 | 0.7% | 0.9% |
| Iraq | 58 of 62 | 56.9% | 39.7% |
| Ireland | 413 of 442 | 52.1% | 27.8% |
| Israel | 188 of 199 | 48.4% | 46.8% |
| Italy | 2,268 of 2,398 | 14.2% | 7.4% |
| Jamaica | 34 of 40 | 32.4% | 26.5% |
| Japan | 4,953 of 5,292 | 10.0% | 6.7% |
| Jordan | 40 of 41 | 45.0% | 30.0% |
| Kazakhstan | 421 of 451 | 8.3% | 7.1% |
| Kenya | 118 of 127 | 14.4% | 14.4% |
| Kosovo | 41 of 44 | 41.5% | 41.5% |
| Kuwait | 30 of 34 | 30.0% | 26.7% |
| Kyrgyzstan | 70 of 70 | 12.9% | 12.9% |
| Latvia | 216 of 230 | 22.7% | 14.8% |
| Liechtenstein | 35 of 37 | 22.9% | 0.0% |
| Lithuania | 342 of 359 | 12.9% | 11.7% |
| Luxembourg | 207 of 214 | 12.1% | 15.0% |
| Madagascar | 32 of 38 | 15.6% | 12.5% |
| Malaysia | 308 of 321 | 34.4% | 30.2% |
| Mali | 32 of 33 | 15.6% | 12.5% |
| Malta | 45 of 49 | 57.8% | 55.6% |
| Mauritania | 30 of 34 | 30.0% | 30.0% |
| Mauritius | 43 of 44 | 37.2% | 25.6% |
| Mexico | 706 of 757 | 26.9% | 23.9% |
| Moldova | 392 of 410 | 8.4% | 6.9% |
| Monaco | 43 of 44 | 4.7% | 9.3% |
| Mongolia | 60 of 61 | 28.3% | 26.7% |
| Montenegro | 106 of 112 | 21.7% | 16.0% |
| Morocco | 187 of 193 | 40.1% | 34.2% |
| Myanmar | 30 of 34 | 46.7% | 50.0% |
| Namibia | 30 of 30 | 0.0% | 3.3% |
| Nepal | 51 of 59 | 21.6% | 25.5% |
| Netherlands | 1,698 of 1,758 | 22.0% | 8.1% |
| New Zealand | 214 of 227 | 57.9% | 38.3% |
| Nigeria | 291 of 314 | 26.5% | 23.0% |
| North Macedonia | 73 of 78 | 23.3% | 19.2% |
| Norway | 630 of 650 | 28.6% | 30.6% |
| Oman | 36 of 44 | 27.8% | 25.0% |
| Pakistan | 287 of 302 | 28.6% | 24.7% |
| Palestine | 56 of 60 | 30.4% | 25.0% |
| Panama | 35 of 39 | 34.3% | 25.7% |
| Peru | 165 of 178 | 18.8% | 15.8% |
| Philippines | 355 of 394 | 36.1% | 31.0% |
| Poland | 2,998 of 3,144 | 3.7% | 3.5% |
| Portugal | 1,042 of 1,094 | 10.7% | 7.3% |
| Qatar | 45 of 46 | 53.3% | 28.9% |
| Romania | 3,283 of 3,361 | 7.8% | 6.6% |
| Russia | 6,394 of 6,758 | 1.3% | 1.0% |
| Rwanda | 33 of 37 | 21.2% | 15.2% |
| San Marino | 30 of 33 | 10.0% | 3.3% |
| Saudi Arabia | 145 of 157 | 25.5% | 20.0% |
| Senegal | 94 of 101 | 17.0% | 14.9% |
| Serbia | 548 of 585 | 6.8% | 5.8% |
| Seychelles | 32 of 34 | 25.0% | 21.9% |
| Singapore | 118 of 127 | 61.0% | 57.6% |
| Slovakia | 1,411 of 1,475 | 3.8% | 2.7% |
| Slovenia | 468 of 490 | 5.1% | 4.1% |
| South Africa | 256 of 274 | 21.1% | 14.1% |
| South Korea | 1,105 of 1,178 | 9.1% | 7.5% |
| Spain | 6,387 of 6,939 | 8.0% | 5.4% |
| Sri Lanka | 107 of 118 | 25.2% | 24.3% |
| Sweden | 985 of 1,038 | 9.3% | 11.9% |
| Switzerland | 3,347 of 3,473 | 5.9% | 6.2% |
| Taiwan | 211 of 220 | 35.5% | 28.4% |
| Tajikistan | 58 of 65 | 3.4% | 3.4% |
| Thailand | 376 of 416 | 32.7% | 26.1% |
| The Gambia | 31 of 31 | 41.9% | 12.9% |
| Togo | 36 of 39 | 19.4% | 22.2% |
| Tunisia | 64 of 68 | 9.4% | 9.4% |
| Turkey | 1,067 of 1,147 | 18.7% | 16.1% |
| Ukraine | 544 of 594 | 21.9% | 21.1% |
| United Arab Emirates | 219 of 231 | 47.9% | 34.7% |
| United Kingdom | 3,242 of 3,446 | 41.7% | 25.6% |
| United States | 24,550 of 26,469 | 44.9% | 31.4% |
| Uruguay | 153 of 167 | 9.8% | 6.5% |
| Uzbekistan | 259 of 277 | 7.7% | 7.3% |
| Venezuela | 55 of 59 | 36.4% | 36.4% |
| Vietnam | 656 of 712 | 14.3% | 12.3% |
| Yemen | 60 of 61 | 35.0% | 28.3% |
| Zimbabwe | 81 of 85 | 28.4% | 21.0% |

## Licence and attribution

Data: Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE`. Attribute as: "DomainScope, public-sector web hosting, tier 2 (indicative), 2026-12-04 (https://domainscope.scrapetheworld.org)".
