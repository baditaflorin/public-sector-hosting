# Public-sector web hosting: tier 2 (indicative)

**Coverage first:** as of 2026-12-04, 140,796 tier-2 domains were found in 229 country groups, and 136,149 (96.7%) have a hosting network measured. The rest could not be measured (the lookup got no answer); coverage differs a little by country, see `share_measured_pct`. 138 country groups have 30 or more measured domains, so only those are published.

## What tier 2 is

Public bodies that do **not** use an official government suffix, so the suffix tier (`README.md`) does not find them. Tier 2 lists only domains where two separate automated classifications by DomainScope agree that the domain is a public body. Domains where the two disagree (for example one says government and the other says company), and domains with only one of them, are left out. That is a consistency check between two automated results, not a hand check and not a registry fact: **some listed domains are not public bodies, and some public bodies are missing.** Its precision has not been verified by hand.

Because of that, tier 2 is kept apart. Its files carry the prefix `tier2-`, it has its own counts and its own coverage, and it is never added to, merged with or ranked against the suffix tier. No individual domain is listed.

## Cross-check of the measured network

On 2026-12-04, 200 measured tier-2 domains drawn at random were looked up again from outside DomainScope: each name was resolved with a public resolver and its address mapped to a network in an independent public routing source. Of the 199 that could be re-checked, 195 (98.0%) matched the network in this dataset exactly, 3 more had moved to another network since the measurement (so 99.5% matched or had moved), and 1 (0.5%) differed. This checks the measured network only; **it says nothing about whether a domain is a public body**, which is what the label of tier 2 rests on. A sample of 200 gives a rough figure, not a guarantee for every country.

## Files

- `data/tier2-countries.csv`: one row per country (all 229), with `status` = `published`, `too_few_to_say` or `not_a_country`.
- `data/tier2-networks.csv`: for published countries, the ten biggest hosting networks and their share of that country's measured tier-2 domains.
- `data/tier2.json`: the same, in one file, with the metadata.

The columns mean the same as in `countries.csv` of the suffix tier, except `tier2_domains_found` (domains in tier 2 for that country). A country is identified by the ISO 3166-1 code DomainScope holds for the domain (`country_code`, alpha-2); only where a domain has none is its country name matched to a code. Different spellings of one country (for example "Russia" and "Russian Federation", or "Moldova" and "Republic of Moldova") therefore end up in one row with one name, the same name the suffix tier uses, so the two tiers join on `country_code` (empty only for a few territories without an ISO code). Labels that are not a single country (regions, multi-country groups, unrecognised names) are folded into one row, `(other: regional or multi-country labels, unrecognised names)`, which carries counts only (`not_a_country`) and no shares. The country is DomainScope's own assignment.

## Read the numbers with care

- **Indicative, not checked.** Produced by DomainScope's own fleet of automated services. Indicative: not independently checked and can be wrong.
- **Coverage is high but not complete.** About 96.7% of tier-2 domains have a measured network; the rest did not answer, and sites that do not answer may differ from those that do. See `share_measured_pct` per country.
- **A CDN hides the real host**, and **the CDN share is a lower bound** (a CDN check that gave no answer counts as not behind a CDN). Read `big3_us_networks_pct` together with `behind_cdn_pct`.
- **Country is DomainScope's own assignment** and can differ from where a body is based; a few countries are under- or over-counted because of it.
- **One point in time.** Everything is a snapshot on 2026-12-04. Hosting changes.

## Published countries (alphabetical, not a ranking)

| Country | Measured of found | On Cloudflare / Amazon / Microsoft | Behind a CDN |
|---|---|---|---|
| Albania | 41 of 41 | 41.5% | 43.9% |
| Algeria | 155 of 157 | 8.4% | 9.7% |
| Andorra | 45 of 46 | 24.4% | 17.8% |
| Angola | 44 of 45 | 22.7% | 15.9% |
| Argentina | 465 of 476 | 25.8% | 20.0% |
| Armenia | 130 of 135 | 33.8% | 27.7% |
| Aruba | 34 of 35 | 47.1% | 20.6% |
| Australia | 886 of 914 | 57.2% | 45.3% |
| Austria | 1,341 of 1,371 | 30.9% | 4.0% |
| Azerbaijan | 109 of 112 | 46.8% | 38.5% |
| Bangladesh | 191 of 197 | 30.4% | 28.3% |
| Belarus | 1,026 of 1,030 | 1.0% | 0.6% |
| Belgium | 1,355 of 1,400 | 19.6% | 12.0% |
| Benin | 75 of 75 | 17.3% | 17.3% |
| Bermuda | 34 of 35 | 26.5% | 26.5% |
| Bolivia | 48 of 49 | 31.2% | 25.0% |
| Bosnia and Herzegovina | 416 of 428 | 15.6% | 14.9% |
| Brazil | 1,662 of 1,698 | 31.2% | 31.2% |
| Bulgaria | 639 of 660 | 19.1% | 15.3% |
| Burkina Faso | 55 of 56 | 7.3% | 3.6% |
| Cameroon | 101 of 104 | 8.9% | 6.9% |
| Canada | 3,726 of 3,823 | 44.0% | 28.3% |
| Cayman Islands | 32 of 33 | 31.2% | 12.5% |
| Chile | 881 of 892 | 25.2% | 15.1% |
| China | 676 of 792 | 3.7% | 1.9% |
| Colombia | 430 of 445 | 25.8% | 20.9% |
| Costa Rica | 49 of 52 | 24.5% | 20.4% |
| Croatia | 1,007 of 1,025 | 9.6% | 6.8% |
| Cyprus | 51 of 52 | 62.7% | 62.7% |
| Czechia | 3,279 of 3,393 | 6.0% | 2.4% |
| Côte d'Ivoire | 139 of 143 | 14.4% | 17.3% |
| Democratic Republic of the Congo | 95 of 97 | 17.9% | 15.8% |
| Denmark | 725 of 740 | 22.2% | 10.1% |
| Dominican Republic | 49 of 51 | 53.1% | 40.8% |
| Ecuador | 61 of 63 | 32.8% | 29.5% |
| Egypt | 100 of 106 | 25.0% | 20.0% |
| Estonia | 349 of 354 | 42.4% | 34.7% |
| Ethiopia | 35 of 37 | 17.1% | 14.3% |
| European Union | 96 of 99 | 31.2% | 15.6% |
| Faeroe Islands | 69 of 70 | 50.7% | 4.3% |
| Finland | 714 of 733 | 23.2% | 27.5% |
| France | 14,757 of 15,184 | 6.7% | 4.8% |
| French Polynesia | 31 of 32 | 25.8% | 19.4% |
| Georgia | 98 of 102 | 16.3% | 11.2% |
| Germany | 11,160 of 11,405 | 3.9% | 3.4% |
| Ghana | 73 of 77 | 26.0% | 23.3% |
| Greece | 765 of 777 | 25.6% | 14.6% |
| Greenland | 32 of 32 | 34.4% | 25.0% |
| Guatemala | 48 of 48 | 33.3% | 25.0% |
| Honduras | 38 of 42 | 26.3% | 26.3% |
| Hong Kong | 109 of 115 | 40.4% | 30.3% |
| Hungary | 1,627 of 1,646 | 4.6% | 2.9% |
| Iceland | 195 of 201 | 69.7% | 40.5% |
| India | 4,323 of 4,431 | 21.1% | 14.2% |
| Indonesia | 1,417 of 1,865 | 39.0% | 29.7% |
| Iran | 474 of 483 | 0.6% | 0.8% |
| Iraq | 58 of 62 | 56.9% | 39.7% |
| Ireland | 426 of 442 | 51.6% | 27.0% |
| Israel | 192 of 199 | 47.4% | 45.8% |
| Italy | 2,363 of 2,398 | 14.0% | 7.1% |
| Jamaica | 36 of 40 | 30.6% | 25.0% |
| Japan | 5,200 of 5,292 | 9.8% | 6.4% |
| Jordan | 41 of 41 | 43.9% | 29.3% |
| Kazakhstan | 439 of 451 | 8.0% | 6.8% |
| Kenya | 121 of 127 | 14.0% | 14.0% |
| Kosovo | 41 of 44 | 41.5% | 41.5% |
| Kuwait | 31 of 34 | 29.0% | 25.8% |
| Kyrgyzstan | 70 of 70 | 12.9% | 12.9% |
| Latvia | 226 of 230 | 21.7% | 14.2% |
| Liechtenstein | 37 of 37 | 21.6% | 0.0% |
| Lithuania | 350 of 359 | 12.6% | 11.4% |
| Luxembourg | 212 of 214 | 12.3% | 15.1% |
| Madagascar | 38 of 38 | 13.2% | 10.5% |
| Malawi | 30 of 32 | 6.7% | 6.7% |
| Malaysia | 311 of 321 | 34.1% | 29.9% |
| Mali | 33 of 33 | 15.2% | 12.1% |
| Malta | 47 of 49 | 57.4% | 53.2% |
| Mauritania | 34 of 37 | 29.4% | 26.5% |
| Mauritius | 43 of 43 | 37.2% | 25.6% |
| Mexico | 734 of 757 | 26.0% | 23.0% |
| Moldova | 408 of 414 | 8.6% | 6.9% |
| Monaco | 43 of 44 | 4.7% | 9.3% |
| Mongolia | 61 of 61 | 27.9% | 26.2% |
| Montenegro | 110 of 112 | 20.9% | 15.5% |
| Morocco | 191 of 193 | 39.8% | 34.0% |
| Myanmar | 30 of 34 | 46.7% | 50.0% |
| Namibia | 30 of 30 | 0.0% | 3.3% |
| Nepal | 55 of 59 | 20.0% | 23.6% |
| Netherlands | 1,732 of 1,758 | 21.8% | 8.0% |
| New Zealand | 220 of 227 | 57.3% | 37.3% |
| Nigeria | 305 of 314 | 25.2% | 22.0% |
| North Macedonia | 78 of 78 | 21.8% | 17.9% |
| Norway | 638 of 650 | 28.7% | 30.3% |
| Oman | 40 of 44 | 25.0% | 22.5% |
| Pakistan | 293 of 302 | 28.0% | 24.2% |
| Palestine | 57 of 60 | 29.8% | 24.6% |
| Panama | 38 of 39 | 31.6% | 23.7% |
| Peru | 176 of 178 | 17.6% | 14.8% |
| Philippines | 366 of 394 | 35.0% | 30.1% |
| Poland | 3,095 of 3,146 | 3.6% | 3.4% |
| Portugal | 1,070 of 1,094 | 10.5% | 7.2% |
| Puerto Rico | 30 of 30 | 33.3% | 33.3% |
| Qatar | 46 of 46 | 54.3% | 28.3% |
| Republic of Cabo Verde | 30 of 31 | 16.7% | 6.7% |
| Romania | 3,333 of 3,361 | 7.7% | 6.5% |
| Russia | 6,676 of 6,758 | 1.3% | 1.0% |
| Rwanda | 34 of 37 | 20.6% | 14.7% |
| San Marino | 32 of 33 | 9.4% | 3.1% |
| Saudi Arabia | 150 of 157 | 24.7% | 19.3% |
| Senegal | 98 of 101 | 16.3% | 14.3% |
| Serbia | 568 of 585 | 6.5% | 5.6% |
| Seychelles | 33 of 34 | 24.2% | 21.2% |
| Singapore | 120 of 127 | 60.8% | 58.3% |
| Slovakia | 1,462 of 1,475 | 3.7% | 2.6% |
| Slovenia | 482 of 490 | 5.0% | 3.9% |
| South Africa | 273 of 274 | 20.1% | 13.2% |
| South Korea | 1,156 of 1,178 | 8.8% | 7.2% |
| Spain | 6,566 of 6,939 | 7.9% | 5.3% |
| Sri Lanka | 114 of 118 | 25.4% | 22.8% |
| Sweden | 1,022 of 1,038 | 9.3% | 11.7% |
| Switzerland | 3,424 of 3,474 | 5.9% | 6.2% |
| Taiwan | 216 of 220 | 34.7% | 27.8% |
| Tajikistan | 62 of 65 | 3.2% | 3.2% |
| Thailand | 392 of 416 | 31.4% | 25.0% |
| The Gambia | 31 of 31 | 41.9% | 12.9% |
| Togo | 38 of 39 | 18.4% | 21.1% |
| Tunisia | 65 of 68 | 9.2% | 9.2% |
| Turkey | 1,112 of 1,150 | 18.2% | 15.6% |
| Ukraine | 577 of 595 | 20.6% | 19.9% |
| United Arab Emirates | 226 of 231 | 47.3% | 33.6% |
| United Kingdom | 3,357 of 3,467 | 41.1% | 24.9% |
| United States | 25,118 of 26,464 | 44.4% | 30.9% |
| Uruguay | 161 of 167 | 9.3% | 6.2% |
| Uzbekistan | 273 of 277 | 7.3% | 7.0% |
| Venezuela | 55 of 59 | 36.4% | 36.4% |
| Vietnam | 700 of 712 | 13.4% | 11.6% |
| Yemen | 60 of 61 | 35.0% | 28.3% |
| Zimbabwe | 83 of 85 | 28.9% | 20.5% |

## Licence and attribution

Data: Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE`. Attribute as: "DomainScope, public-sector web hosting, tier 2 (indicative), 2026-12-04 (https://domainscope.scrapetheworld.org)".
