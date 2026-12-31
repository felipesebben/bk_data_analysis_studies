# Data quality notes

One section per source. Fill them in as you collect (Ch. 1: how the data were born decides what they can tell you).

For each source answer:

- **What it is:** who produced it, and why.
- **Coverage:** which places and years, and what is missing.
- **Unit and level:** what one row is (precinct, county, county-district piece, facility).
- **How it was collected:** official count, volunteers, model, news monitoring.
- **Possible biases:** what kind of place or record is more or less likely to appear.
- **Download:** link, date, file name, license.
- **Known problems found:** typos, duplicates, odd values, changes between downloads.

---

## 2026 House results (state election offices)

- What it is: official election-night results published by each state's election office. They stay unofficial (provisional) until the state certifies them.
  - Virginia: Virginia Department of Elections results site, one CSV with all races.
  - Texas: Texas Secretary of State election-night results app (2025-current), all races. No download button.
  - Georgia: Georgia Secretary of State results site (same platform as Virginia), one Excel file with statewide and county sheets.
  - Ohio: Ohio Secretary of State live results site, one Excel file with all November 2026 contests, one tab per election group. Unofficial.
  - Arizona: Arizona results site (Enhanced Voting platform), one Excel file with all contests. Official, last updated 2026-11-23 7:14 PM.
  - Iowa: Iowa Secretary of State results site, detailed Excel (one sheet per contest) and summary CSV. Official, last updated 2026-11-24 1:42 PM.
  - Oregon: Oregon Secretary of State results site (with the county clerks' association), CSV exports statewide and per county. Unofficial, last updated 2026-11-28 12:15 PM PT. Site statistics: 2,010,140 ballots counted, 3,104,929 active registered voters (64.74%). No write-in results.
- Coverage: statewide results for each state. Check each state's status (official or not).
  - Texas: 254/254 counties reporting; unofficial. Official canvass reports are listed in the API but not yet published.
- Unit and level: may vary across states.
  - Virginia: precinct level, with locality (county or independent city) and district IDs.
  - Texas: county × district piece (a county split among districts has one piece per district; Harris has 9). Each candidate has a party code (`DEM`/`REP`) and votes (`V`; `EV` is probably early votes).
  - Georgia: county × contest × candidate (`County Results` sheet), total votes only. Party is `Rep`/`Dem`/`Ind`. Vote modes exist only statewide (`Total Votes by Group` sheet).
  - Ohio: wide table, one row per county and one column per candidate, under merged office/district headers. Two total rows (totals, percentages) sit above the county rows and must be skipped. Sheet `U.S. Congress`: row 1 office headers (merged), row 2 column names, rows 5-92 counties; columns A-H are county information, I-O the Senate race, P-BD the 15 House districts. Cells are integers.
- How it was collected:
  - Virginia: CSV file downloaded manually.
  - Texas: JSON from the app's own API. Found by opening the app's main JS file and searching for `api`. Payload is base64-encoded JSON.
- Possible biases: provisional numbers can change until certification, so the download date matters.
- Download:
  - Virginia: https://enr.elections.virginia.gov/cdn/results/d2c804ee-4ec2-46bb-91d7-5b41526eab03/Election%20Results_ab226c36-0939-4ded-a2a0-84d95c8b7ae3.csv (checked 2026-11-20; the site says last updated 2026-11-19). The file name contains random codes, so the link may change when results are updated.
  - Arizona: https://app.enhancedvoting.com/cdn/results/01000000-0496-9e5d-0291-08dbda35db79/All%20Results_615b7b36-8aa0-4d53-b794-893ba26c4528.xlsx (downloaded by hand 2026-11-28, saved as `data/raw/results_2026/az_2026_general_2026-11-28.xlsx`).
  - Oregon: https://results.oregonvotes.gov/ResultsExport.aspx (buttons only, no file URL). Statewide export saved as `data/raw/results_2026/or_2026_general_2026-11-28.csv`, downloaded by hand 2026-11-28.
  - Iowa: https://electionresults.iowa.gov/IA/127077/web.345435/#/summary (downloaded by hand 2026-11-28; `detailxlsx.zip` and `summary.zip`, unzipped and saved as `data/raw/results_2026/ia_2026_general_2026-11-28.xlsx` and `ia_2026_summary_2026-11-28.csv`).
  - Texas: base `https://goelect.txelections.civixapps.com/api-ivis-system/api/s3/enr/`, endpoints `electionConstants` (list of elections; 2026 General = ID `53815`) and `election/countyInfo/53815` (county results). Checked 2026-11-21; the API says last updated 2026-11-04 22:48:37, data version `enr/53815/117/`.
  - Georgia: https://results.sos.ga.gov/cdn/results/09378a07-e6cf-4f66-be7c-ca4aa534f99a/Total%20Votes%20Results_b4156d6b-fdd0-46b8-885a-2cb1b8c0349b.xlsx (checked 2026-11-21, rechecked 2026-11-28). Random codes in the link, as in Virginia, so it may change when results are updated.
    - **Official results.** On 2026-11-28 the results page (https://results.sos.ga.gov/results/public/Georgia/elections/11032026GeneralAndSpecialElection) said "Official Results", last updated 2026-11-20 12:50 PM. The link was unchanged, and the file was identical, cell by cell, to the 2026-11-21 copy. So the file checked on 2026-11-21 was already the final version. Georgia is the first state in the project with certified results.
- **Freeze download, 2026-12-05** (Run 1 files; README section 7). Only headers and page status were looked at.
  - Virginia: https://enr.elections.virginia.gov/cdn/results/d2c804ee-4ec2-46bb-91d7-5b41526eab03/Election%20Results_bc6404a9-2c2e-4567-a083-0801e5c44213.csv, downloaded by hand 2026-12-05, saved as `data/raw/results_2026/va_2026_general_2026-12-05.csv`. Unofficial; the site's API (`/results/public/api/elections/virginia/2026-November-General`) says last updated 2026-11-25 14:37 UTC. **The file name changed** since 2026-11-20 (same folder, new code after `Election Results_`); the old link still serves the older file, which differs in 7 U.S. House rows. Always take the current link from the API's `reports` list (`blobName`), not from these notes. District totals for Check 4: `/ballot-items` under the same API address (all 32 contests in one response), saved 2026-12-26 as `data/raw/results_2026/va_2026_ballot_items_2026-12-26.json`. On 2026-12-28 the API reported `lastUpdated` 2026-12-04T21:18:35Z, which is before the CSV download but does not match the 2026-11-25 value recorded above; the reason is unknown.
  - Georgia: same link as on 2026-11-21 (see below), downloaded by hand 2026-12-05, saved as `data/raw/results_2026/ga_2026_general_2026-12-05.xlsx`. Byte-for-byte identical to what the link served on 2026-12-05. Official.
  - Texas: `https://goelect.txelections.civixapps.com/api-ivis-system/api/s3/enr/election/countyInfo/53815`, downloaded 2026-12-05 12:26 (local time, UTC-3), saved as `data/raw/results_2026/tx_2026_general_2026-12-05.json` (4,349,849 bytes). One JSON field, `upload`, holding base64-encoded JSON. To download again: open the URL in a browser and save it (Ctrl+S). TODO: check whether the official canvass reports are published yet. Access on 2026-12-28: opening `election/53815` in a browser returned `{"error":"turnstile_token_invalid"}`, and `capitol.texas.gov` showed a block page, so the "open and save" method may no longer work. Script requests to `election/53815` and `electionConstants` got 403 the same day.
  - Texas (district totals for Check 4): `https://goelect.txelections.civixapps.com/api-ivis-system/api/s3/enr/election/53815`, taken 2026-12-28 from the browser while the results page (`/ivis-enr-ui/races`) loaded it: DevTools, Network tab, Copy response. Saved as `data/raw/results_2026/tx_2026_statewide_2026-12-28.json` (1,649,008 bytes, file saved 10:22 local time, UTC-3). Opening the address directly fails (see above). Eleven text fields: `Version` (`enr/53815/118/`), `Districted`, `Federal`, `Home`, `Lookups`, `OfficeSummary`, `Race`, `StateWide`, `StateWideQ`, `ReportList`, `ElementControl`. Its `Home` field says `LastUpdatedTime` Dec 08, 2026 20:22:55 (time zone not stated). Check 4 (2026-12-28): all 86 U.S. House candidates match the 12-05 county file, but 85 county sums are lower than these totals (median 0.3%, largest 8.3%). Likely different versions, not confirmed. A HAR export of the county page (`data/raw/goelect.txelections.civixapps.com.har`, not committed) held no `countyInfo` request. TODO: get a county file and statewide totals from the same moment, or use the official canvass.
  - Texas (second county download): `https://goelect.txelections.civixapps.com/api-ivis-system/api/s3/enr/election/countyInfo/53815`, taken 2026-12-31 from the browser's Network tab (Copy response), pasted into the Claude Code chat and written unchanged to `data/raw/results_2026/tx_2026_general_2026-12-31.json` (4,350,097 bytes). 254 counties, same 700 U.S. House county by candidate rows as the 12-05 file, 496 with different votes. Used only under the freeze date exception (README change log, 2026-12-31). The 12-05 file is kept.
  - Oregon: https://results.oregonvotes.gov/ResultsExport.aspx, CSV option, one button per file (ASP.NET postback, no file URL; downloaded with a short script that replays the button presses), 2026-12-05 12:26–12:33 local time. The page said "Unofficial", results last updated 2026-12-05 7:15 AM PT. Statewide export saved as `data/raw/results_2026/or_2026_general_2026-12-05.csv`; the 36 county exports as `data/raw/results_2026/or_counties_2026-12-05/or_2026_<county>_2026-12-05.csv` (lowercase, `_` for spaces). All 37 files have the same 15-column header. The Multnomah export differs from the 2026-11-28 copy, so Oregon results were still being updated; the 2026-11-28 Oregon files are kept as a record but not used.
  - Ohio: `liveresults.ohiosos.gov` now redirects to https://www.ohiosos.gov/data; https://data.ohiosos.gov/portal/past-election-results?election=2026 did not work in the browser. The 2026-11-28 file is kept for Run 1.
  - Arizona, Iowa: 2026-11-28 files kept (official then).
  - Two unnamed files (`detail.xlsx`, `summary.csv`) were byte-for-byte copies of the 2026-11-28 Iowa files and were deleted.
- Known problems found:
  - Virginia: some rows have `United States Of America` as `DistrictName`. Checked 2026-11-28: they are all U.S. Senate rows (`DistrictType` `state`). Filter House rows on `DistrictType == "congressional"`.
  - Virginia: the `Locality` code is the county part of the FIPS code with the leading zeros dropped. Evidence: Accomack County = `1` (FIPS 51001), Fairfax County = `59` (FIPS 51059), Alexandria city = `510` (FIPS 51510).
    - Fix in the prepare step: pad the code to 3 digits and add the state code in front (`51` + `001` = `51001`).
    - Take the state codes from an official source, not typed by hand: the MEDSL 2024 files have `state_po` and `state_fips`, which give a lookup table from state abbreviation to state FIPS code (VA → `51`).
    - Keep all FIPS codes as text, not numbers. Stored as a number, Arizona's `04` becomes `4` and breaks the 5-digit code.
    - Check: every 5-digit code built for 2026 must also appear in the 2024 file and in the TIGER county shapes. A code that doesn't match points to a padding error or a special case.
  - Virginia: read with `encoding="latin1"`. Locality code to FIPS confirmed for all 133 localities against MEDSL 2024. Write-in rows have a blank `TOTAL_VOTES`. Check 4 (2026-12-28): in U.S. House rows all write-in precinct values are blank, while the API publishes write-in totals for all 11 districts, so the CSV does not record write-ins. Named candidates match exactly (36 rows, 0 differences). `DistrictId` is an internal code; take the district number from `DistrictName`.
  - Texas: county IDs are 1–254 in the SOS's own alphabetical order, not FIPS.
    - The formula `48 + (2 × id − 1)` works for 244 counties and fails for 9 (Madison through McMullen, IDs 154–162): Census FIPS sorts "Mc" as "Mac", before Madison; the SOS list does not. Checked against the MEDSL 2024 Texas file.
    - Fix in the prepare step: join to FIPS on county name, not on a formula. One name differs: SOS `LASALLE` vs MEDSL `LA SALLE`. Check that all 254 counties match.
  - Texas: the API reports 202 of 200 precincts reporting.
  - Texas: new congressional map in 2026 (2025 redistricting). Confirmed by comparing the SOS 2026 district chart with MEDSL 2024: Anderson 6 → 5, Angelina 17 → split 15/27. Counties' districts differ between years, so build a `districts_changed` flag in the prepare step (see Findings in `data_availability.md`).
  - Texas: unlike Virginia's precinct-level file, results are county × district pieces. No need to add precincts up, but the pieces of a split county must be summed for the county total.
  - Georgia: each contest has two extra rows with no party, `Total Votes` and `Ballots Cast`. Drop them, or the county total counts votes twice.
  - Georgia: county names end in " County" (`Appling County`). Remove the suffix and upper-case to match MEDSL (all 159 match).
  - Georgia: some office names are bilingual (Spanish text added). Filter U.S. House rows on the start of the name, `US House of Representatives`.
  - Georgia: **Check 4 passed** (2026-12-05, frozen file): `County Results` summed by `Contest ID` + `Choice ID` equals `Total Votes` for all 28 House candidate rows (outer merge: 0 differences, 0 unmatched).
  - Georgia: `Choice ID` is **not** a candidate ID. It is a ballot-position code reused across contests (`23` = Republican, `24` = Democrat in many districts). A candidate is identified only by `Contest ID` + `Choice ID`.
  - Georgia: District 14's contest ID is `USH14R`, not `USH14`. Don't build the district number by stripping `USH`; take it from the office name.
    - Only two contests in the whole file have an `R` suffix: `USH14R` and `SHD158R` (State House District 158).
    - Hypothesis tested and **rejected**: `R` = "regular election for a seat that also had a special election in 2026". It fits GA-14 (Marjorie Taylor Greene resigned in January 2026 and the seat was filled by a special election), but not State House District 158: Larry Parrish has held it since 2019 and was re-elected unopposed in 2026, with no vacancy (source: https://www.multistate.us/elections/district?st=GA&chamber=House&d=158, checked 2026-12-14).
    - The meaning of `R` is **unknown**, and it doesn't affect the analysis. `USH14R` is the only District 14 House contest in the file, which is the 2026-11-03 general election file, so it is the November 2026 general we compare with 2024. The file's only `Special` office is a district attorney special primary, so there is no second District 14 House contest to double count.

## 2024 House results

- What it is: precinct-level 2024 general election returns compiled by MEDSL (MIT Election Data and Science Lab), hosted on Harvard Dataverse.
- Coverage: results for all states in 2024. Each file has every race (president, Senate, state races).
- Unit and level: precinct level, but each row also has the FIPS code, county and state.
- How it was collected: MEDSL collected the official results from each state and county, converted them to one format and checked them against official totals (according to the GitHub notes). It is a secondary source: the numbers are a copy of the official numbers. Downloaded as one CSV file per state.
- Possible biases: `votes` may contain the string `*` where small jurisdictions redact vote counts to prevent identifying voters. This could lead to totals being undercounted for counties, which can bias their share if the redacted votes lean one way. 
  - In pandas, the whole column is read as `text`, so a sum either raises an error or joins the strings together. We'll probably need to use `to_numeric()` to convert strings to numbers and `*` to `NaN`.
  - Quick check: Virginia sample does not contain any `*` in `US HOUSE` rows. Texas has none either.
- Download: https://doi.org/10.7910/DVN/NYTPDU (version 1.0, license CC0 1.0)
  - Virginia: file `2024-va-precinct-general`, downloaded 2026-11-20.
  - Texas: file `2024-tx-precinct-general` (Dataverse file ID 13731167), checked 2026-11-21.
  - Georgia: file `2024-ga-precinct-general` (Dataverse file ID 13731164), checked 2026-11-21.
  - Ohio: file `2024-oh-precinct-general` (Dataverse file ID 13731161), checked 2026-11-28.
  - Arizona: file `2024-az-precinct-general` (Dataverse file ID 13731136), checked 2026-11-28.
  - Oregon: file `2024-or-precinct-general` (Dataverse file ID 13731150), checked 2026-11-28.
  - Iowa: file `2024-ia-precinct-general` (Dataverse file ID 13731166), checked 2026-11-28.
- Known problems found:
  - District codes have 3 digits here, while Virginia's 2026 CSV stores them as 2-digit text in `DistrictName` (`'02'`). Standardize before joining.
  - Texas: 960 `US HOUSE` rows have `special = TRUE`, from a special U.S. House election held on the same day. Drop them, or the same voters are counted twice.
  - Texas: a loose "HOUSE" filter also catches `STATE HOUSE` (150 districts). Filter on `office == "US HOUSE"` exactly (38 districts).
  - Texas: `mode` is only `TOTAL`.
  - Georgia: 2 `US HOUSE` rows belong to the pseudo-county `STATE FLOATING` (no `county_fips`, districts 6 and 11, 0.2% of House votes). They can't be assigned to a county, so they drop out. `mode` is only `TOTAL`, no `special = TRUE` House rows, no `*`.
  - Ohio: every precinct lists all 15 U.S. House districts, 94% of rows with 0 votes. Filter `votes > 0` before deriving county districts.
  - Arizona 2026: the `Precinct` column holds county names; one is `Yavapai County Elections`. Drop `Ballots Cast`, `Over Votes`, `Under Votes`.
  - Arizona 2024: `mode` differs by county (8 counties labelled only `ELECTION DAY`, apparently complete totals). Sum all modes; drop `TOTAL VOTES CAST`, `OVERVOTES`, `UNDERVOTES`.
  - Oregon 2024: blank or inconsistent `party_detailed` / `party_simplified` (about a third of candidate rows blank). Assign party by district and candidate name. Drop `TOTAL VOTES CAST`, `CAST VOTES`, `OVERVOTES`, `UNDERVOTES`.
  - Oregon 2026: statewide export has no county column; `PrecinctsReporting` values look inconsistent (`0/218` for District 1).
  - Oregon 2026 county exports: no county column (take it from the file name), and a trailing comma in data rows (read with `index_col=False`). Candidate figures checked against the statewide file for Multnomah: all 10 House lines match a statewide line and none exceeds it.
  - Oregon: **Check 4 passed** (2026-12-19, frozen files of 2026-12-05): the 36 county exports, stacked and summed by `ContestID` + `CandidateID`, equal the statewide export for all 20 House candidate rows (outer merge: 0 differences, 0 unmatched). All 36 files have the statewide 15-column header, and the `ContestID` x `ContestName` pairs of the 6 districts are the same in both.
  - Oregon: `CandidateID` 9901 is `Write-in` in every district, so a candidate is identified only by `ContestID` + `CandidateID`. The 2026-12-05 export has a Write-in row with votes in all 6 House districts (the 2026-11-28 note "No write-in results" no longer holds). Write-ins drop out of the two-party share in Prepare.
  - Oregon county file names: spaces became `_` (`hood_river`). Take the county by removing the fixed prefix `or_2026_` and suffix `_2026-12-05`, not by splitting on `_`.
  - Iowa 2026: no party in the county workbook (join from the summary CSV); drop the `Total:` row; use `Total Votes` columns only.
  - Iowa 2024: sum the `ELECTION DAY` and `ABSENTEE` modes. `US HOUSE` rows with no candidate name (3,306) are all write-ins.
  - Ohio: 26 of 88 counties have a different set of districts in 2026 than in 2024 (see Findings in `data_availability.md`).
  - Ohio: downloaded by hand on 2026-11-28 (`data/raw/results_2026/oh_2026_general_2026-11-28.xlsx`); the site returns 403 to automated requests, so the Collect step stays manual for Ohio.
  - Ohio: the unofficial file leaves 102,148 UOCAVA absentee and provisional ballots outstanding (columns G and H add up to the same figure as the page). The numbers should change in the official canvass: look for the official file before the Collect step.
  - Ohio: no last-updated time on the page. Closest evidence: the Excel file's internal date, 2026-11-13 16:42:08.

### Comments

- `office`: `US HOUSE` is the US House race.
- `county_fips`: stored as a string. It's the Census 5-digit code: the first 2 digits are the state code and the last 3 are the county code. For Alaska and Louisiana it identifies boroughs and parishes; for Connecticut it identifies planning regions.
- `mode`: the voting mode. It is set to `TOTAL` when the results are not broken down by mode.
  - The Virginia 2024 file doesn't break results down by mode: `mode` is only `TOTAL`.
- Party fields:
  - `party_detailed`: the candidate's detailed party. In states with fusion voting, such as New York, a candidate can run on several party lines, and these are reported as such. 
  - `party_simplified`: standardized party label.
  - Which field we'll use: `party_simplified`, because it standardizes party names across states. 
- `candidate`: candidate name, standardized within each state. Overvotes and undervotes must be removed, because they are invalid votes and are not part of the final count. Should write-ins be excluded? States seem to have different rules on how they count them.
  - Our outcome is R / (R + D), so we can safely ignore write-ins.
- `special`: boolean flag for special elections. In Virginia, `TRUE` returns local elections such as school board members. We should keep `FALSE` and/or filter `office` to `US HOUSE`.
- `stage`: string with the stage of the election. When `office` = `US HOUSE`, it is only `GEN`.
- `district`: district identifier. Values differ by election. For `US HOUSE`, it is zero-padded to 3 digits.
- `magnitude`: numeric; the number of candidates a voter may select for an office. Can be more than 1. In Virginia, `US HOUSE` rows have only 1.

## 2020 and 2022 House results (placebo)

- What it is:
- Coverage:
- Unit and level:
- How it was collected:
- Possible biases:
- Download:
- Known problems found:

## PNNL IM3 Open Source Data Center Atlas (main treatment)

- What it is:
- Coverage:
- Unit and level:
- How it was collected:
- Possible biases:
- Download:
- Known problems found:

## FracTracker data center database (robustness treatment)

- What it is:
- Coverage:
- Unit and level:
- How it was collected:
- Possible biases:
- Download:
- Known problems found:

## Census TIGER county shapes

- What it is:
- Coverage:
- Unit and level:
- How it was collected:
- Possible biases:
- Download:
- Known problems found:

## Census ACS (controls, used in Stage 2)

- What it is:
- Coverage:
- Unit and level:
- How it was collected:
- Possible biases:
- Download:
- Known problems found:

---

## Dropped observations log

Every row removed from the analysis, and why. Needed for the check on dropped races (README section 9, item 5).

| Step | What was dropped | How many | Reason |
|------|------------------|----------|--------|
| | | | |
