# Changelog — mirror of https://www.fuel-prices.eu/research/

This copy contains D1–D3 only. The entries below are the changelog of the source, https://www.fuel-prices.eu/research/data/CHANGELOG.md (entries about station-level data, D4, do not apply to this copy).

Versions are named `YYYY-MM` (a suffix such as `.1` marks a revision within the month). Within a month, files are rebuilt on schedule (D1 weekly, D2/D3 daily, D4 monthly); the version changes when
the method or the coverage changes. Every change of method is listed here.

## 2026-12.2 — D1 pre-tax, tax-share and HICP inflation-adjusted companion panel (25 December 2026)

- **New companion file in D1: `fp-d1-eu-weekly-pretax-real.zip` / `.csv.gz` / `.parquet`** (29,741 rows, same country-week keys as `fp-d1-eu-weekly-panel`).
  Adds net-of-tax prices from the European Commission Weekly Oil Bulletin (`Prices wo taxes` sheet, checked cell by cell at build time),
  total tax wedge (EUR/L and % share of pump price), Eurostat monthly HICP all-items index (`prc_hicp_minr`, 2015 = 100), and inflation-adjusted
  real pump and pre-tax EUR/L prices in constant 2026-11 euros (computed strictly for euro-area and euro-pegged periods, with no extrapolation
  after the latest published Eurostat HICP month).
- **Zero breaking changes:** `fp-d1-eu-weekly-panel` and `fp-d1-eu-weighted-average` (and D2–D4) keep their exact filenames, columns and values.

## 2026-12.1 — Iceland withdrawn; October station files published (22 December 2026)

- **Iceland (D2) withdrawn.** The source publishes no licence and the Icelandic live pages of fuel-prices.eu were closed on 15 December 2026.
  The Icelandic rows (2 June 2025 – 15 December 2026) are no longer in D2. No other market changed.
- **D4: October 2026 is now published for France, Italy, Spain and Croatia.** The monthly build of 2 November stopped on a false alarm: the
  freshness check counted 48 hours in UTC across the change to winter time (25 October) and rejected 12 Spanish rows. It now uses the same local
  clock as the snapshot. Rows outside the threshold are left out and counted instead of stopping the whole month.
- **D4: the file of the current month is marked as partial** in the manifest and on /research/. The first files of December held 1 December only.
- **Citation:** the READMEs and `CITATION.cff` now cite the current files through https://www.fuel-prices.eu/research/ with their version, as the page
  does. The Zenodo DOI is for the archived snapshots (latest: version 2026-11, 2 November 2026).
- **Notes added:** petrol at exactly 1.990 EUR/L in France (a real price cap), suspect prices left out of D2 and D4, and the country code of the
  United Kingdom (`UK` in D1, `GB` in D2).

## 2026-12 — monthly version (1 December 2026)

- New month, same method and coverage as 2026-11.3.

## 2026-11.3 — source terms of the United Kingdom corrected (9 November 2026)

- **United Kingdom (D2): `source_terms` no longer names an open licence.** It now says: "Source: Fuel Finder (Department for Energy
  Security and Net Zero). No open licence is published for this source; fuel-prices.eu does not grant a licence for these data."
  Since version 2026-09.5 it named the Open Government Licence v3.0, which we had read from the footer of GOV.UK pages; the developer
  guidelines of the UK Fuel Finder service ask users not to redistribute raw API data, and no open licence for the prices is published
  (read on 8 November 2026). The attribution statement of that licence is removed from the README, the CSV footer and the LICENSE file
  of the copies. The UK rows stay in D2 as aggregates computed by fuel-prices.eu (mean, median, p10, p90, number of stations); no figure
  changed, and no other market changed.

## 2026-11.2 — UK and Romania regional aggregates removed from D3 (8 November 2026)

- **D3: UK and Romania regional aggregates removed (source licence review, 8 Nov 2026).** The regional rows of the United Kingdom
  (nations) and Romania (counties) are no longer in D3. Their national daily statistics remain in D2, unchanged. D1, D2 and D4 are
  not affected; no other market changed.

## 2026-11.1 — Austria withdrawn (7 November 2026)

- **Austria (D2) withdrawn.** E-Control, which runs the Spritpreisrechner, states that its data may not be used by third parties
  (apps, websites, analyses: "Leider nein", FAQ on www.e-control.at/spritpreisrechner, read on 7 November 2026) and that the price
  reports are published only on its own website. The Austrian rows (21 July – 6 November 2026) are no longer in D2, and the live
  Austrian data are no longer shown on fuel-prices.eu. Austria remains in D1 (EU Weekly Oil Bulletin, CC BY 4.0). No other market changed.

## 2026-10.2 — Italian history corrected from the official MIMIT source (30 October 2026)

- **Italy (D2, D3, D4): the daily station history was rebuilt from the official MIMIT archive** (quarterly files 2026 Q2–Q3, IODL 2.0).
  Until this version our import kept, for each station and fuel code, the LAST row of the MIMIT file, so the standard diesel or petrol
  series of some stations picked up other products (Blue Diesel, HVO, attended-service prices); and the row dated D held the file of D−1/D−2
  before 23 September 2026. Each day now carries the official file of that day, base product self-service first. 1,752,421 station-day
  values changed; the daily national diesel average moves by up to about 3 cents (2 August 2026: €2.108 → €2.099).
- **D4 September 2026 (Italy) republished.** Three rows of 26 September 2026 (station 51910 LPG, station 55763 diesel and petrol) carry
  `collected_at` and `source_updated_at` empty: their values match the official MIMIT file of that day, but our own read time and the
  timestamp we had stored for them were stale.

## 2026-10.1 — source terms of Iceland; withdrawn markets; copies cleaned (1 October 2026)

- **Iceland (D2): `source_terms` now says that the source publishes no licence**, like Austria, Denmark, Romania and Slovenia. Until this
  version it named the MIT License of the gasvaktin project; that licence covers gasvaktin's code, not the prices, which gasvaktin collects
  from the fuel companies' websites. Only our aggregates are published (no station-level prices). No values changed.
- **Withdrawn on 1 October 2026:** Türkiye, Lithuania, Moldova, Serbia, North Macedonia, Montenegro and Bosnia and Herzegovina — until now
  described here as "excluded pending licence review" — are withdrawn from fuel-prices.eu, as are Portugal and Andorra: their sources do not
  allow republication. Australia and Sweden stay excluded pending licence review.
- **Copies:** the D2/D3 rows of these markets, which were in versions 2026-09.4 to 2026-09.8, have been removed from every earlier commit of the
  Hugging Face and GitHub copies (history rewritten; the commit identifiers of those copies changed). The Zenodo record never contained them.

## DOI active (28 September 2026; no data changed)

- The Zenodo record of D1–D3 is published: **https://doi.org/10.5281/zenodo.22978598** (all versions; this first version: https://doi.org/10.5281/zenodo.22978599).
  `CITATION.cff`, the READMEs and /research/ cite it again (it had been withdrawn on 27 September 2026 while the record was a draft).
  D4 is not part of the record and is still cited through https://www.fuel-prices.eu/research/.

## 2026-09.9 — Lithuania excluded pending licence review; terms of the sources that publish no licence (27 September 2026, night)

- **Lithuania is excluded from D2 and D3 pending licence review.** Its rows are no longer in the files (Lithuania 360 D2 rows and 20,278 D3 rows, as of 27 September 2026). Why: the energy agency (Lietuvos energetikos agentūra, ena.lt) states "all rights reserved" ("© 2026 VšĮ Lietuvos energetikos agentūra. Visos teisės saugomos", read on 27 September 2026).
  The live pages of fuel-prices.eu still show Lithuania.
- **Austria, Denmark, Romania and Slovenia stay** as aggregates computed by fuel-prices.eu: their sources publish no licence, the files hold only
  our statistics (mean, median, p10, p90, number of stations) and no station-level price is republished. `source_terms` of these rows now says
  so ("No licence published by the source; aggregates computed by fuel-prices.eu (mean, median, p10, p90, number of stations); no station-level
  prices republished"; it said "No licence published by the source; fuel-prices.eu publishes only its own aggregate statistics").
- No figure changed for the markets that stay.
- The entry for the first release again states the coverage of that release (D2: 20 markets, D3: 9 countries); versions 2026-09.5 to 2026-09.8
  recomputed it from the current files after each exclusion.

## 2026-09.8 — five more markets excluded pending licence review; source terms of Greece, Iceland and Romania (27 September 2026, evening)

- **Serbia, North Macedonia, Montenegro, Bosnia and Herzegovina and Moldova are excluded from D2 pending licence review.** Their rows are no
  longer in the files (Serbia 384 D2 rows; North Macedonia 285 D2 rows; Montenegro 285 D2 rows; Bosnia and Herzegovina 285 D2 rows; Moldova 2,564 D2 rows, as of 27 September 2026). They were the five single-price markets (one national price per day); none of them is in D3. Why, per market
  (terms checked on 27 September 2026):
  - Serbia: the ministry website (must.gov.rs) is licensed CC BY-NC-ND 3.0 Serbia (non-commercial, no derivatives), which is not compatible with CC BY 4.0; our daily price was read from a third-party price site (nafta.hr).
  - North Macedonia: our daily price was read from a third-party price site (mk.fuelo.net), not from the regulator; terms not verifiable.
  - Montenegro: our daily price was read from a third-party price site (nafta.hr), not from the government; no licence.
  - Bosnia and Herzegovina: our daily price was read from a third-party price site (ba.fuelo.net); terms not verifiable.
  - Moldova: the regulator (ANRE, anre.md) states "all rights reserved".
  The live pages of fuel-prices.eu still show these markets. D2 now starts on 2024-07-03 (the Greek series); before, it started with Moldova (2 September 2021).
- **Source terms corrected in `source_terms`** (all rows, not only new ones): Greece is **CC BY 4.0** (the Fuel Price Observatory, fuelprices.gr, is listed
  under CC BY 4.0 by the Ministry of Economy and Development on data.gov.gr; it said "No licence published"); Iceland is the **MIT License** of the
  gasvaktin project (it said "No licence published"); Romania: no licence is published by the source (it said "Licence not verified").
- No figure changed for the markets that stay.

## 2026-09.7 — Italy dated by the MIMIT file (27 September 2026)

- **Italy (D2, D3, D4): the date of a row is now the date of the MIMIT daily file** ("Estrazione del …": the prices in force at about
  08:00 that day, which MIMIT publishes the next morning at about 09:45 Bucharest time). Until this version the Italian snapshot ran at
  09:46, before fuel-prices.eu read the new file (10:20), so the row dated D held the file of D−2: the row published as 27 September 2026
  held the prices of 25 September. The snapshot now runs after each read of the file (07:40, 10:40, 13:40 Bucharest time) and writes the
  file's own date; a second run on the same file rewrites the same day with the same prices.
- **Corrected rows.** 23, 24 and 25 September 2026 now hold the MIMIT files of those days (published before this version as 25, 26 and
  27 September); 26 September 2026 is the file of that day (mean of the station prices: petrol 95 2.1603 EUR/L, diesel 2.3582 EUR/L, the
  same as the self-service-or-served average of the MIMIT file, 2.1603 and 2.3581). The rows published for 23 and 24 September before
  this version mixed the file of two days earlier with prices reported on the day itself and are replaced. The latest Italian row is now
  the day before the build.
- **Known limitation.** Italian rows before 23 September 2026 still lag the source: from 8 September 2026 mostly by two days (the file
  of D−2, plus the prices that stations reported on day D itself), before that by an irregular number of days. They will be rebuilt
  exactly from MIMIT's archive of daily files when the July–September 2026 quarter is published (MIMIT publishes each quarter's archive
  in the first days of the next quarter).
- Lithuania (read and snapshotted on the day of its file) and Andorra (prices in force, read every two hours) do not have this lag.

## 2026-09.6 — one rule for partial days, D4 freshness check, national-currency prices, station count (27 September 2026)

- **Partial days (D2 `flag = low_coverage`).** One rule, the same in D2, in the /news/ series and in the /press/ records: a day is partial when
  `n` is below 80% of the median `n` of that market and fuel over the days within 30 days before and after it (details in the D2 README).
  Before: D2 flagged days below 50% of the usual count, /news/ dropped days below 60%. Flags changed on 60 market-fuel-days:
  - AT Diesel: now partial 2026-07-22, 2026-07-23, 2026-07-24, 2026-07-25, 2026-07-26, 2026-07-27, 2026-09-25, 2026-09-26
  - AT Super 95 (E10): now partial 2026-07-22, 2026-07-23, 2026-07-24, 2026-07-25, 2026-07-26, 2026-09-25, 2026-09-26
  - DK Petrol 98/100 (premium): now partial 2026-07-10, 2026-07-11, 2026-07-12, 2026-07-13
  - FR Diesel: now partial 2026-06-10, 2026-06-13, 2026-06-16, 2026-06-19, 2026-06-25, 2026-08-22
  - FR Petrol 95 (SP95-E10): now partial 2026-06-16, 2026-06-19, 2026-06-25, 2026-08-22
  - FR E85 (superethanol): now partial 2026-06-06
  - FR LPG: now partial 2026-06-06
  - FR Petrol 95 (SP95, E5): now partial 2026-06-06
  - IS Diesel: now partial 2025-06-05, 2025-08-12, 2025-08-18, 2025-08-19, 2025-11-24, 2026-07-02, 2026-07-03; no longer partial 2026-02-22, 2026-03-03
  - IS Petrol 95 (E5): now partial 2025-06-05, 2025-08-12, 2025-08-18, 2025-08-19, 2025-11-24, 2026-06-04; no longer partial 2026-02-22, 2026-03-03
  - IT Diesel: now partial 2026-06-25
  - IT LPG: now partial 2026-06-25
  - IT Petrol 95: now partial 2026-06-25
  - IT Petrol 98: now partial 2026-06-25, 2026-08-22
  - LT Diesel: now partial 2026-04-08, 2026-06-11
  - LT LPG: now partial 2026-04-08, 2026-06-11
  - LT Petrol 95: now partial 2026-04-08, 2026-06-11
- **D2 "national coverage from"** (README and /research/) follows the new flags: AT 2026-07-22 → 2026-07-27; IT 2026-06-25 → 2026-06-26; LT 2026-04-08 → 2026-04-09.
- **No row outside the freshness threshold, no row written after its day (D2, D3, D4).** Three writers of the daily station history
  broke the published rule for some rows: (1) the French snapshot let a price set at the source after midnight into the same day without
  the 6-hour check (25 and 26 September 2026, one E85 row each, read 6 h 19 min before the 09:35 snapshot); (2) the snapshot of every
  market also wrote "anchor" rows back into days that had already been snapshotted, adding rows and overwriting prices with prices set
  after that day's snapshot — the run of 27 September alone rewrote 10–26 September: France 2,022 prices and 91 added rows, Italy 11,049
  prices and 14 rows, United Kingdom 4,939 and 2, Austria 644 and 1 (also Australia, Portugal and Andorra, which are not in these files);
  (3) an older French writer added rows for the current day at about 03:00 without the 6-hour check (27 September: 7 rows that had left the
  feed by 09:35). All three are fixed. The history is restored to its state before the 27 September runs (database copy of 03:30 that day),
  and the French rows written after their day or outside the threshold are removed (24–27 September: 120 rows). The build now stops if any
  D4 row has `collected_at` older than the snapshot time minus the threshold.
  Limitation: before 27 September the same "anchor" rows had already overwritten some prices in days already snapshotted (every daily run
  reached back up to about two weeks); they cannot be told apart after the fact and remain.
- **D1 national-currency columns** are now computed from the Commission's EUR price before rounding × `eur_rate`, rounded once at the end,
  and re-checked cell by cell at build time. 15,063 national-currency cells changed (largest: 0.205 HUF per litre, HU 2022-11-21); EUR prices and exchange rates are unchanged.
- **Station count** on /research/: distinct stations with at least one price on the latest
  full-coverage day of each station feed. Before, it was the sum over markets of the largest `n` of a single fuel on the last day of the file,
  which undercounted stations and, when the build ran before the morning snapshots, counted only the markets already snapshotted that day.
- **Citation (27 September 2026, afternoon; no data changed):** the DOI announced in version 2026-09.5 is withdrawn from `CITATION.cff` and the
  READMEs until the long-term deposit is published — it was reserved but did not resolve yet. Cite the record title and https://www.fuel-prices.eu/research/;
  the DOI will be announced here and on the page once it is active.

## 2026-09.5 — licences of the sources, fuel codes, method notes (26 September 2026, night)

- **Australia, Türkiye and Sweden are excluded from D2 and D3 pending licence review.** Their rows are no longer in the files
  (Australia 371 D2 rows and 1,448 D3 rows; Türkiye 276 D2 rows and 22,632 D3 rows; Sweden 13,200 D2 rows, as of 26 September 2026). They may return in a later version once the terms of their sources are verified; the live pages of fuel-prices.eu are not affected.
- **United Kingdom:** `source_terms` now states the licence of the UK Fuel Finder data, the Open Government Licence v3.0, with the attribution statement it
  requires ("Contains public sector information licensed under the Open Government Licence v3.0"); it wrongly said "No licence published by the source".
  *Corrected in 2026-11.3: no open licence is published for the UK Fuel Finder prices; `source_terms` no longer names one.*
- **Fuel codes no longer cross fuel families:** UK premium diesel is now `diesel_premium` (was `sp98`). New column **`fuel_family`**
  (`petrol`, `diesel`, `lpg`, `ethanol_e85`) in D2 and D3, for comparisons across markets. Figures unchanged.
- **D3:** new column `flag` = `few_stations` when a region-day rests on 3 to 9 stations.
- **Method notes** in the READMEs and CSV footers: the statistics are **unweighted** (arithmetic mean of the stations), and the snapshot time of
  each feed is given in Bucharest time (`date` = calendar day in Europe/Bucharest).
- The citation recommended for D1–D3 now names the combined record of the three tables (see 2026-09.6 for the DOI). D4 files are unchanged and still carry version 2026-09.4.

## 2026-09.4 — spreadsheet-safe text cells in the CSV files (26 September 2026, evening)

- In the CSV and ZIP files, a text cell that begins with `=`, `+`, `-`, `@`, a tab or a carriage return now starts with an apostrophe (`'`),
  so that Excel or LibreOffice do not run it as a formula (OWASP "CSV injection"). Numbers, including negative ones, are never changed.
- It matters for D4 Spain, where some station brands are `-` or start with `+` (for example `+B Energias`). The Parquet files keep the raw text.
- No figure changed.

## 2026-09.3 — stations that left a feed are no longer carried forward (26 September 2026, night)

- **Rule.** A station price enters the daily snapshot only if fuel-prices.eu read it from the source feed in the 48 hours before
  the snapshot (France 6 hours from 24 September 2026, United Kingdom 168, Lithuania 96 hours). The anchor point on the day the source says the price was set is kept (it is real history).
  Why the exceptions: the UK importer moves its read time only when the price in EUR changes, so an unchanged price looks
  about 66 hours old on a Monday morning and about 114 hours old after Easter; Lithuania publishes on working days only.
  France is tighter: its feed has been re-read in full every 72 minutes since 23 September 2026, and stations often drop a fuel
  (out of stock, or SP95-E5 withdrawn); with 48 hours, 101 SP95 prices that were no longer in the feed still counted on 26 September
  (10th percentile 1.990 instead of about 2.12). For France, 48 hours applies up to 23 September 2026 (the feed was then read every 10–18 hours).
- **Before,** every price ever seen got a new daily row, so stations that had dropped out of a feed months earlier kept their last
  price in the history. Those copied rows were removed from the station histories (D2, D3 and D4 rebuilt from them):

  | market | rows removed |
  |---|---|
  | AT | 27,939 |
  | AU | 11,200 |
  | DK | 131 |
  | ES | 93,600 |
  | FR | 112,581 |
  | GB | 154 |
  | HR | 222 |
  | IT | 160,468 |
  | LT | 126 |
  | SI | 100 |

  Portugal and Andorra were cleaned too but are not in these files. Limitation: a station that left a feed and came back before
  26 September 2026 keeps the copied rows of its absence; they cannot be told apart from real prices after the fact.
- **Effect on 26 September 2026** (EUR per litre; old = version 2026-09.2, new = this version):

  | market | fuel | n old | n new | mean old | mean new | median old | median new | p10 old | p10 new | p90 old | p90 new |
  |---|---|---|---|---|---|---|---|---|---|---|---|
  | AT | Diesel | 2,298 |  | 2.1964 |  | 2.2180 |  | 2.0550 |  | 2.2690 |  |
  | AT | Super 95 (E10) | 2,085 |  | 1.9142 |  | 1.9190 |  | 1.8490 |  | 1.9790 |  |
  | ES | Diesel | 12,047 | 11,289 | 1.9164 | 1.9304 | 1.9590 | 1.9690 | 1.7490 | 1.7800 | 2.0490 | 2.0490 |
  | ES | LPG | 1,015 | 996 | 1.0940 | 1.0963 | 1.1250 | 1.1250 | 0.9390 | 0.9390 | 1.1890 | 1.1890 |
  | ES | Petrol 95 | 11,292 | 10,933 | 1.9201 | 1.9311 | 1.9690 | 1.9790 | 1.7651 | 1.7890 | 2.0540 | 2.0540 |
  | ES | Petrol 98 | 5,626 | 5,494 | 2.0814 | 2.0885 | 2.1390 | 2.1390 | 1.8590 | 1.8990 | 2.1990 | 2.1990 |
  | FR | Diesel | 9,919 | 9,031 | 2.3818 | 2.3961 | 2.3990 | 2.3990 | 2.2500 | 2.2500 | 2.4990 | 2.4990 |
  | FR | Petrol 95 (SP95-E10) | 8,044 | 7,127 | 2.1471 | 2.1659 | 2.1650 | 2.1720 | 1.9900 | 1.9900 | 2.2790 | 2.2810 |
  | FR | E85 (superethanol) | 4,085 | 3,893 | 0.8947 | 0.8953 | 0.8690 | 0.8690 | 0.8480 | 0.8490 | 0.9970 | 0.9970 |
  | FR | LPG | 1,643 | 1,505 | 1.0514 | 1.0498 | 1.0390 | 1.0390 | 0.9690 | 0.9690 | 1.1528 | 1.1512 |
  | FR | Petrol 95 (SP95, E5) | 3,583 | 2,782 | 2.1754 | 2.2223 | 2.2190 | 2.2330 | 1.9900 | 2.1305 | 2.2990 | 2.2990 |
  | FR | Petrol 98 (SP98) | 8,421 | 7,168 | 2.2313 | 2.2687 | 2.2690 | 2.2800 | 1.9900 | 1.9900 | 2.3790 | 2.3900 |
  | IT | Diesel | 22,104 | 21,183 | 2.3267 | 2.3604 | 2.3440 | 2.3590 | 2.2880 | 2.2990 | 2.3970 | 2.4100 |
  | IT | LPG | 4,740 | 4,588 | 0.7565 | 0.7563 | 0.7490 | 0.7490 | 0.6890 | 0.6921 | 0.8490 | 0.8490 |
  | IT | Petrol 95 | 22,032 | 21,172 | 2.1437 | 2.1603 | 2.1570 | 2.1590 | 2.1090 | 2.1190 | 2.1990 | 2.1990 |
  | IT | Petrol 98 | 1,374 | 1,305 | 2.2479 | 2.2649 | 2.2890 | 2.2990 | 1.9990 | 2.0794 | 2.3890 | 2.3890 |

- **D1:** the fixed conversion rate is applied from the day it was fixed: HRK 7.53450 from 12 July 2022 (3 January – 11 July 2022
  now use the ECB HRK reference rate of the bulletin date), BGN 1.95583 from 8 July 2025 (before: the ECB BGN rate, 1.9558).
  Only `eur_rate` and the national-currency columns of those weeks change; the EUR prices are the Commission's and are unchanged.
- **D2 market table** (README and /research/): first day, last day and number of days now come from the
  same set of days (all published days, including `low_coverage`); the first day with national coverage is a separate column (`f_cov`).
- **D2 preview** on /research/: ranked in EUR only among markets with an ECB euro rate or a fixed parity, without Sweden's list prices.

## 2026-09.2 — ZIP downloads (26 September 2026, evening)

- Data unchanged. **Every CSV is now also published as a `.zip`** (one CSV inside, same content as the `.csv.gz`), because
  macOS Archive Utility cannot open the `.csv.gz` files ("Error 79": it mistakes the CSV for an mtree archive listing).
  On a Mac or PC, download the ZIP; `.csv.gz` and Parquet stay at the same URLs for scripts (pandas, R, Python).
- The gzip header of every `.csv.gz` now carries the final file name (`….csv`) instead of a temporary one (`….csv.tmp`).
  The decompressed content is byte-identical, so the SHA-256 of the `.csv.gz` files changed but the data did not.
- The download table on /research/ lists the ZIP next to the `.csv.gz` and the Parquet file.

## 2026-09.1 — bulletin aligned with the Commission history file (26 September 2026, evening)

- **D1 now matches the European Commission's history file cell by cell**, and the build fails if a single cell differs
  (29,363 country-weeks and 2,170 weighted averages checked at build time). A weekly job re-aligns the last 52 weeks after each
  bulletin, so later revisions by the Commission reach the file within a week.
- **Corrected values** (27 cells revised by the Commission after first publication, which our archive had kept), in EUR/L, old → new:
  - DK 2025-12-29 diesel: 1.855 → 1.700
  - DK 2025-12-29 petrol: 1.922 → 1.885
  - HU 2025-12-29 diesel: 1.479 → 1.452
  - HU 2025-12-29 petrol: 1.448 → 1.423
  - RO 2026-01-05 diesel: 1.528 → 1.472
  - RO 2026-01-05 petrol: 1.489 → 1.424
  - DK 2026-02-16 diesel: 1.873 → 1.727
  - DK 2026-02-16 petrol: 1.962 → 1.911
  - HU 2026-03-16 diesel: 1.638 → 1.613
  - HU 2026-03-16 petrol: 1.537 → 1.534
  - DK 2026-04-06 diesel: 2.559 → 2.369
  - DK 2026-04-06 petrol: 2.323 → 2.272
  - BG 2026-04-20 diesel: 1.756 → 1.774
  - BG 2026-04-20 petrol: 1.470 → 1.478
  - NL 2026-05-11 diesel: 2.309 → 2.288
  - NL 2026-05-11 petrol: 2.341 → 2.378
  - EE 2026-06-01 diesel: 1.802 → 1.799
  - EE 2026-06-01 petrol: 1.812 → 1.785
  - BG 2026-06-08 diesel: 1.666 → 1.588
  - BG 2026-06-08 petrol: 1.530 → 1.518
  - NL 2026-07-06 diesel: 2.021 → 2.072
  - NL 2026-07-06 petrol: 2.203 → 2.245
  - RO 2026-07-06 diesel: 1.813 → 1.814
  - RO 2026-07-13 diesel: 1.806 → 1.800
  - RO 2026-07-13 petrol: 1.652 → 1.651
  - RO 2026-07-20 diesel: 1.888 → 1.821
  - RO 2026-07-20 petrol: 1.721 → 1.666
- **Rounding:** 1,604 older cells were 0.001 EUR/L too high (the import rounded twice: 1.2345 → 1.235); now rounded half-up once, like the Commission's EUR/1000 L ÷ 1000.
- **Added:** Spain 2013-04-08 (diesel 1.374), which was missing.
- **Portugal added** to D1 (Commission data, CC BY 4.0; 1,085 weeks). Portugal stays excluded from D2–D4 (its live source restricts reuse).
- **United Kingdom 2005–2020 added** from the Commission file (790 weeks), with a new column `in_eu` (false from 1 February 2020). The four empty
  UK weeks of 2026 were removed (they were not bulletin data).
- **Currencies:** Bulgaria is in EUR from the first bulletin of 2026 (was BGN until 2 March 2026); Croatia is in HRK until 2022 (was EUR);
  Slovenia, Cyprus, Malta, Slovakia, Estonia, Latvia and Lithuania carry their former currency before the euro. Fixed parities are used where they
  apply (BGN 1.95583; HRK 7.53450 in 2022; the irrevocable conversion rates from the day they were fixed); otherwise the ECB rate of the bulletin date.
- **D4:** implausible prices (placeholders such as 8.888, 4.999, 0.01) are removed with the site's price floor and the D2 rule; the count per file is in the D4 README.

## 2026-09 — metadata revision (26 September 2026, afternoon)

- D2/D3 data unchanged. The start date of each market in the D2 README and the market table on /research/
  is now the **first day with national coverage** (no `low_coverage` flag), the same definition used on /press/ (records) and /news/.
  Changed: Austria 21 Jul → 22 Jul 2026, Italy 24 Jun → 25 Jun 2026, Australia 13 Jul → 3 Aug 2026 (the earlier days stay in the file, flagged `low_coverage`; see `f_any`).
- Wording: the national feeds are collected as often as each feed updates, from every 30 minutes to once a day (was: "several times a day").

## 2026-09 — first release (26 September 2026)

- D1 EU Weekly Oil Bulletin panel, 2005-01-03 to 2026-09-21, 26 countries with prices (Portugal excluded) and 4 empty UK weeks, plus the Commission's EU27 and euro-area weighted averages.
- D2 national daily statistics for 20 markets; D3 regional daily statistics for 9 countries; D4 station-level monthly files for France, Italy, Spain and Croatia.
- Excluded from all files: Portugal, Andorra. Germany appears only as bulletin rows in D1.
- Exchange rates: ECB euro reference rates (daily fixing of the date, or the last fixing before it). The bulletin exchange rates stored in our
  database were **not** used: for older weeks they are stored with only 3 decimals (e.g. HUF 0.002 EUR), which would distort national-currency prices.

### Known gaps

- Days without data inside the period of each station market: DK 2026-08-22; ES 2026-08-22; FR 2026-06-07, 2026-06-08, 2026-06-11, 2026-06-14, 2026-06-15, 2026-06-21, 2026-11-25; GB 2026-08-22; RO 2026-05-23, 2026-10-30.
- Station-level daily snapshots cover the whole national network only from: AT 2026-07-27, DK 2026-07-10, ES 2026-06-26, FR 2026-06-06, GB 2026-06-26, HR 2026-08-05, IS 2025-06-02, IT 2026-06-26, LT 2026-04-09, RO 2026-05-21, SI 2026-08-05. Earlier isolated records are not published.
- Regional statistics for France, Italy and Spain start later than the national ones (ES 2026-06-26, FR 2026-06-06, IT 2026-06-24), because older snapshots refer to station
  identifiers that the feeds have since replaced.
- `source_updated_at` and `collected_at` (D4) exist from 26 September 2026 onward.
- Days on which a feed failed are missing (no interpolation); partial days carry `flag = low_coverage` in D2 (rule since 2026-09.6: below 80% of the local median `n`; until 2026-09.5: 25–50% of the usual number of stations).
- France: the feed does not publish brands.
- Serbia, North Macedonia, Moldova: no ECB reference rate, so EUR columns are empty (these markets are excluded since version 2026-09.8).
