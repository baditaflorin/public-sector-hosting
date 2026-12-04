# Public-sector web hosting (v0)

**Coverage first:** as of 2026-12-02, 59,379 public-sector domains were found in 84 country groups, and 52,816 (88.9%) have a hosting network measured. 81 of the 84 country groups have 30 or more measured domains, so only those are published; the other 3 have too few to say. This is a first slice, not a census of public bodies: the rule below finds public bodies by domain suffix and misses those that do not use one.

## What this is

For each country, how the websites of public bodies are hosted: which networks carry them, how much sits on the three biggest US networks, and how much is behind a content delivery network (CDN). Public services depend on a handful of providers that nobody maps; this is a first public look.

It is a description, not a judgement. It does not rank countries or call any hosting choice good or bad, and it lists no individual domain. Hosting networks are named as they are registered in the public routing registries; a few of them are operated by public bodies themselves, and that is shown as registered.

## Files

- `data/countries.csv`: one row per country group (all 84), with `status` = `published` or `too_few_to_say`.
- `data/networks.csv`: for published countries, the ten biggest hosting networks and their share of that country's measured domains.
- `data/public-sector-hosting.json`: the same, in one file, with the metadata.
- `data/tier2-countries.csv`, `data/tier2-networks.csv`, `data/tier2.json`: a second, separate and indicative tier, described in `TIER2.md`. It is never added to the numbers on this page.

Columns of `countries.csv`:

| Column | Meaning |
|---|---|
| `public_domains_found` | Domains that match the public-sector rule below |
| `domains_measured` | Of those, domains whose hosting network was measured |
| `share_measured_pct` | `domains_measured` / `public_domains_found` |
| `big3_us_networks_pct` | Share of measured domains on networks operated by Cloudflare, Amazon or Microsoft (matched by network name) |
| `behind_cdn_pct` | Share of measured domains detected behind a CDN |

**Not in v0: "hosted abroad".** A share of domains whose server is in another country was left out on purpose. For a site behind a CDN the server address is the CDN's, so the figure would mostly measure CDN use, not where public data lives. It will come back once CDN-fronted sites can be separated.

Countries with fewer than 30 measured domains are listed as `too_few_to_say` and carry no shares, because a share of a handful of domains says nothing.

## How "public-sector domain" is defined

By domain suffix, so anyone can check it: `.gov`, `.gov.xx`, `.gob.xx`, `.gouv.xx`, `.go.xx`, `.govt.xx` (where `xx` is a two-letter country code), `.gv.at`, `.gc.ca`, `.admin.ch`, `.bund.de` and `.europa.eu`. The rule is a starting point with a known bias: **countries whose public bodies do not use such suffixes are under-counted, not clean.** A small number of matches for a country does not mean it has few public bodies. Read the `public_domains_found` column as "found by this rule", never as the number of public bodies.

## Read the numbers with care

- **Coverage is partial.** About 88.9% of the domains found have a measured network. Countries differ a lot; see `share_measured_pct`.
- **A CDN hides the real host.** For a domain behind a CDN the measured network is the CDN's, not the host's. A CDN-fronted site can therefore look "on a big US network" while its content lives elsewhere. Read `big3_us_networks_pct` together with `behind_cdn_pct`.
- **The CDN share is a lower bound.** For some domains the CDN check gave no answer, and those count as not behind a CDN.
- **One point in time.** Everything is a snapshot on 2026-12-02. Hosting changes.
- **The United States (.gov) is large.** It is the biggest group by far; it is shown as its own row, not mixed into other countries.
- **Counts can differ by a few domains** between files, because they were read in two steps seconds apart.
- Produced by DomainScope's own fleet of automated services. Indicative: not independently checked and can be wrong.

## Published countries (alphabetical, not a ranking)

| Country | Measured of found | On Cloudflare / Amazon / Microsoft | Behind a CDN |
|---|---|---|---|
| Algeria | 51 of 54 | 0.0% | 0.0% |
| Argentina | 1,661 of 1,861 | 19.1% | 13.8% |
| Australia | 600 of 649 | 70.8% | 32.5% |
| Austria | 902 of 958 | 41.2% | 1.4% |
| Bahrain | 76 of 84 | 82.9% | 5.3% |
| Bangladesh | 1,038 of 1,110 | 15.5% | 9.9% |
| Bolivia | 220 of 249 | 16.8% | 9.1% |
| Brazil | 409 of 507 | 23.7% | 12.7% |
| Cambodia | 176 of 180 | 31.8% | 23.3% |
| Canada | 264 of 308 | 22.0% | 15.9% |
| Chile | 288 of 409 | 28.5% | 11.8% |
| China | 1,957 of 3,473 | 0.1% | 0.0% |
| Colombia | 2,494 of 2,610 | 65.1% | 7.1% |
| Costa Rica | 215 of 233 | 38.6% | 26.5% |
| Czechia | 180 of 185 | 16.7% | 11.1% |
| Dominican Republic | 396 of 406 | 66.9% | 43.7% |
| Ecuador | 716 of 800 | 8.9% | 5.9% |
| Egypt | 242 of 270 | 23.1% | 6.6% |
| El Salvador | 140 of 156 | 79.3% | 65.7% |
| Fiji | 30 of 40 | 6.7% | 16.7% |
| France | 360 of 425 | 6.1% | 13.6% |
| Ghana | 261 of 270 | 4.6% | 0.8% |
| Greece | 386 of 414 | 38.1% | 11.1% |
| Guatemala | 238 of 244 | 38.2% | 29.4% |
| Honduras | 71 of 77 | 19.7% | 11.3% |
| Hong Kong | 348 of 400 | 5.2% | 37.1% |
| India | 2,323 of 2,579 | 10.8% | 2.3% |
| Indonesia | 1,705 of 1,790 | 29.0% | 20.5% |
| Iran | 43 of 50 | 0.0% | 0.0% |
| Iraq | 133 of 137 | 57.1% | 28.6% |
| Ireland | 63 of 67 | 71.4% | 42.9% |
| Israel | 115 of 139 | 10.4% | 13.0% |
| Italy | 142 of 239 | 19.0% | 23.9% |
| Japan | 241 of 526 | 29.0% | 16.6% |
| Jordan | 161 of 165 | 6.8% | 1.2% |
| Kazakhstan | 85 of 91 | 3.5% | 2.4% |
| Kenya | 417 of 442 | 8.4% | 8.6% |
| Kuwait | 64 of 70 | 35.9% | 10.9% |
| Laos | 56 of 63 | 12.5% | 8.9% |
| Latvia | 147 of 148 | 2.0% | 0.0% |
| Lebanon | 101 of 106 | 34.7% | 27.7% |
| Macao | 43 of 107 | 2.3% | 2.3% |
| Malaysia | 545 of 719 | 17.1% | 11.6% |
| Mexico | 2,005 of 2,200 | 14.7% | 11.2% |
| Mongolia | 193 of 197 | 1.0% | 1.0% |
| Morocco | 84 of 104 | 31.0% | 20.2% |
| Myanmar | 136 of 148 | 23.5% | 14.7% |
| Nepal | 1,146 of 1,159 | 0.3% | 0.2% |
| New Zealand | 388 of 431 | 51.3% | 40.7% |
| Nicaragua | 58 of 74 | 20.7% | 12.1% |
| Nigeria | 514 of 557 | 21.0% | 14.4% |
| Oman | 95 of 100 | 4.2% | 2.1% |
| Pakistan | 498 of 523 | 17.1% | 14.1% |
| Panama | 136 of 140 | 13.2% | 8.1% |
| Paraguay | 242 of 257 | 13.2% | 10.7% |
| Peru | 870 of 1,019 | 9.4% | 5.7% |
| Philippines | 919 of 987 | 54.3% | 30.4% |
| Poland | 395 of 429 | 6.8% | 15.2% |
| Portugal | 151 of 188 | 17.9% | 4.0% |
| Qatar | 71 of 83 | 47.9% | 2.8% |
| Romania | 71 of 78 | 4.2% | 4.2% |
| Russia | 150 of 156 | 0.0% | 0.0% |
| Saudi Arabia | 260 of 312 | 8.5% | 7.7% |
| Singapore | 311 of 356 | 86.8% | 73.0% |
| Slovakia | 41 of 57 | 0.0% | 0.0% |
| South Africa | 257 of 422 | 13.7% | 3.1% |
| South Korea | 1,005 of 1,129 | 0.3% | 0.3% |
| Spain | 134 of 198 | 23.1% | 25.4% |
| Sri Lanka | 285 of 297 | 9.1% | 4.9% |
| Switzerland | 178 of 191 | 9.6% | 7.3% |
| Taiwan | 188 of 636 | 6.4% | 7.4% |
| Thailand | 5,579 of 5,912 | 46.5% | 20.8% |
| Tunisia | 100 of 183 | 1.0% | 0.0% |
| Turkey | 1,553 of 1,673 | 3.3% | 2.4% |
| Ukraine | 1,941 of 2,023 | 62.1% | 42.2% |
| United Arab Emirates | 318 of 362 | 24.2% | 13.5% |
| United Kingdom | 2,116 of 2,250 | 43.9% | 33.1% |
| United States (.gov) | 9,732 of 10,085 | 46.9% | 31.4% |
| Uzbekistan | 36 of 38 | 0.0% | 0.0% |
| Vietnam | 493 of 546 | 2.2% | 2.4% |
| Zimbabwe | 49 of 51 | 4.1% | 4.1% |

## Cross-check of the measured network

On 2026-12-04, 200 measured domains drawn at random from this tier were looked up again from outside DomainScope: each name was resolved with a public resolver and its address mapped to a network in an independent public routing source. Of the 199 that could be re-checked, 192 (96.5%) matched the network in this dataset exactly, 5 more had moved to another network since the measurement (so 99.0% matched or had moved), and 2 (1.0%) differed. This checks the measured network only. A sample of 200 gives a rough figure, not a guarantee for every country.

## A second tier, kept apart

`TIER2.md` covers public bodies that do not use an official government suffix, found a different way and therefore less certain. Its files carry the prefix `tier2-`, it has its own counts and its own coverage, and it is never added to, merged with or ranked against the suffix tier above.

## Licence and attribution

Data: Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE`. Attribute as: "DomainScope, public-sector web hosting v0, 2026-12-02 (https://domainscope.scrapetheworld.org)".

## Updates and corrections

This is a snapshot (v0). A new snapshot will be published when measurement coverage has grown; no schedule is promised. If you spot an error, open an issue.
