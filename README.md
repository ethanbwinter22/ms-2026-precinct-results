# Mississippi 2026 general election: precinct results

Certified precinct-level results of Mississippi's November 3, 2026 general election for **U.S. Senate** (Scott Colom,
Cindy Hyde-Smith, Ty Pinkins) and **U.S. House** (all four districts), for every precinct in all 82 counties.

## Files

| File | Rows | What |
|---|---|---|
| `ms_2026_general_precinct_results.csv` | 10,395 | Long format: one row per precinct × contest × candidate (Senate and House) |
| `ms_2026_senate_precinct_wide.csv` | 1,731 | U.S. Senate only, one row per precinct |
| `LICENSE` | | CC BY 4.0 |

Both files are UTF-8 CSV with a header row.

## Source

Each county's certified Official Recapitulation (the County Recapitulation Report signed by the county election
commission) for the 2026 general election. The recaps are scanned PDFs, one per county; they are not included here.
Statewide and district checks use the Mississippi Secretary of State's Certification of Vote for each race, signed
November 30, 2026 (<https://www.sos.ms.gov/elections-voting/election-results>).

## How it was made

- **U.S. Senate.** An LLM transcribed the recaps. Every county's precinct results add up to its certified recap total,
  and the state totals match the Secretary of State's certification. A separate blind LLM re-read of 316 precinct lines
  (948 vote cells, about 18% of the statewide vote, including every precinct in 10 counties), by readers who never saw
  the transcription, found no transcription errors.
- **U.S. House.** Every cell was read twice, independently: by OCR of the recap grid and by an LLM reading page
  crops or, for columns OCR could not read or place, by two independent LLM reads of the page crops. Of 6,087 cells,
  6,025 had two agreeing reads: 5,829 by OCR and an LLM read, 196 by two LLM reads. Where the reads disagreed (62 cells, about 1% of those read), the value was settled by hand from a zoomed image of the scan.
  A blind re-read of 162 precinct lines found no transcription errors.

## Totals check

Precinct rows sum exactly to:

- each county recap's printed TOTAL column, for every candidate, in all 82 counties (Senate) and every county ×
  district (House);
- the certified statewide Senate result: Colom (D) 480,153, Hyde-Smith (R) 472,122, Pinkins (I) 20,469;
- the certified result in each House district:

| District | Republican | Democrat | Third candidate |
|---|---|---|---|
| 1 | Trent Kelly 141,401 | Cliff Johnson 99,147 | Johnny Baucom (LIB) 3,390 |
| 2 | Ron Eller 73,941 | Bennie G. Thompson 169,048 | Bennie Foster (IND) 6,004 |
| 3 | Michael Guest 147,295 | Michael A. Chiaradio 106,650 | Erik Kiehle (LIB) 3,225 |
| 4 | Mike Ezell 133,614 | Jeffrey Hulum III 79,367 | Carl Boyanton (IND) 6,726 |

## Notes

- **Vote types.** Each precinct total includes all vote types. The recaps give no absentee or affidavit breakdown.
- **County totals** are checked against each county's certified recap. The state certifies statewide and district
  totals only.
- **Split precincts.** Three precincts span House districts 2 and 3: Hinds "Precinct 16" and "Precinct 46", and
  Madison "Canton National Guard Armory". Each has House rows for both districts and one set of Senate rows.
- **Precinct names and IDs.** Names are as printed on the recaps. `precinct_id` is assigned by this dataset and is
  not a state code.

## Columns

`ms_2026_general_precinct_results.csv`

| Column | Type | Description |
|---|---|---|
| `county` | text | County name |
| `county_fips` | text | 5-digit county FIPS code (`28001`–`28163`) |
| `precinct_id` | text | Stable precinct ID for this dataset: county FIPS, a hyphen, and a 3-digit number within the county (e.g. `28001-001`) |
| `precinct_name` | text | Precinct name as printed on the county recap |
| `contest` | text | `U.S. Senate` or `U.S. House` |
| `district` | text | U.S. House district (`1`–`4`); blank for the Senate |
| `candidate` | text | Candidate name |
| `party` | text | `DEM`, `REP`, `IND` (independent) or `LIB` (Libertarian) |
| `votes` | integer | Total votes for the candidate in the precinct (all vote types) |

`ms_2026_senate_precinct_wide.csv`

| Column | Type | Description |
|---|---|---|
| `county`, `county_fips`, `precinct_id`, `precinct_name` | text | As above |
| `colom_dem` | integer | Scott Colom (DEM) |
| `hyde_smith_rep` | integer | Cindy Hyde-Smith (REP) |
| `pinkins_ind` | integer | Ty Pinkins (IND) |
| `total` | integer | Sum of the three |

## How to cite

Ethan Winter (2026). *Mississippi 2026 general election: precinct results* [dataset].
<https://github.com/ethanbwinter22/ms-2026-precinct-results>. Licensed CC BY 4.0.

## License

[CC BY 4.0](LICENSE). You may share and adapt the data for any purpose, with attribution.
