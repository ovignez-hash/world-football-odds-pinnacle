# ⚽ Football All-in-One Opening & Closing Odds — Pinnacle + 4 Books (free sample)

**Free sample: 20 matches out of 201,825, in the same 142 columns as the full file.**

The full file: 201,825 football matches from 90 competitions on five continents, August 2016 to November 30, 2026. Opening and closing odds of Pinnacle (from September 2018), Bet365 (the whole period), Unibet (from April 2017), Betsson (from July 2022) and Betfair (from November 2023). One row per match: 1X2, Over/Under goals and Asian handicap, plus the half-time markets of Bet365, each price with the time it was recorded (UTC), next to the score.

⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/football-all-in-one-opening-closing-odds/?utm_source=github&utm_medium=repo&utm_campaign=all_in_one_open_close&utm_content=whop_readme_top)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/ylkgqx?utm_source=github&utm_medium=repo&utm_campaign=all_in_one_open_close&utm_content=readme_top) — monthly updates available

---

## What's in this sample

| File | Content |
|---|---|
| `opening_closing_sample/Football_All_in_One_Opening_Closing_Odds_Sample.csv` | 20 matches, 142 columns, UTF-8 with BOM |
| `opening_closing_sample/Football_All_in_One_Opening_Closing_Odds_Sample.xlsx` | The same rows in Excel, typed |

The same matches as in the other folders of this repository.

```python
import pandas as pd
df = pd.read_csv("opening_closing_sample/Football_All_in_One_Opening_Closing_Odds_Sample.csv", dtype={"Match_ID": str})
```

## The full file

|  |  |
|---|---|
| Matches | 201,825 |
| Competitions | 90: 72 leagues, 18 international |
| Prices | 9,337,764, decimal, each with its time (UTC) |
| Columns | 142 |
| Format | One CSV, one Excel workbook per competition, README, list of the fixtures left out |

- The top two divisions of England, Spain, Italy, Germany, France and Portugal: 46,401 matches
- 44 other European top divisions, from the Eredivisie to the Süper Lig: 94,510 matches
- 9 leagues of the Americas, from the Brasileirão to MLS: 31,682 matches
- 7 leagues of Asia and Africa, from the Saudi Pro League to J1 League: 17,689 matches
- 18 international competitions, from the World Cup to the Champions League: 11,543 matches

## Coverage, book by book (full file)

Matches with a closing price, and median time of the first and last 1X2 price before kickoff.

| Book | From | 1X2 | Over/Under | Handicap | First price | Last price |
|---|---|---:|---:|---:|---:|---:|
| Pinnacle | Sep 2018 | 148,021 | 148,247 | 60,176 | 3 days | 4 minutes |
| Bet365 | Aug 2016 | 194,852 | 194,377 | 194,317 | 5 days | 25 minutes |
| Unibet | Apr 2017 | 169,201 | 169,815 | – | 45 hours | 1.6 hours |
| Betfair (Sportsbook) | Nov 2023 | 40,125 | – | – | 6 days | 10 minutes |
| Betsson | Jul 2022 | 76,104 | 64,437 | – | 4 hours | 10 minutes |

## Said plainly

Stated up front rather than discovered after paying.

- Not every bookmaker covers the whole period. Bet365: from August 2016. Unibet: from April 15, 2017. Pinnacle: from September 27, 2018, and from June 23, 2023 for the handicap. Betsson: from July 3, 2022. Betfair: from November 3, 2023.
- Known gaps, with no price or almost none: Pinnacle from August 22 to December 7, 2023; Betfair from October 22, 2024 to September 15, 2025. From late June to August 23, 2026, only Bet365 has prices, without its half-time 1X2. So for the World Cup 2026, Bet365 covers the 104 matches, the four other books only the group stage, in part.
- The opening is the first price recorded, not always the first one published. Median on the 1X2: Bet365 5 days before kickoff, Pinnacle 3 days, Betfair 6 days, Unibet 45 hours, Betsson 4 hours.
- One opening and one closing price per market, not every move in between. No live odds.
- Betfair is the Sportsbook, not the Exchange: 1X2 only. Until December 17, 2025 the source recorded two Betfair price lists one after the other: only the main one, with the better prices, is used. Unibet and Betsson: 1X2 and Over/Under, no handicap.
- Russia after March 7, 2022 and Belarus after November 28, 2021: Pinnacle only. Unibet has no price for Moldova and North Macedonia, one match for Albania, none for Montenegro after May 2022. Pinnacle has none for Albania from October 29, 2022 to September 11, 2024.
- Venezuela: no Unibet price from July 16, 2024 to November 9, 2025.
- Half-time markets: Bet365 only. Over/Under from December 2016 (none from November 2019 to August 2020), 1X2 from January 2018, handicap from August 2020.
- Half-time score missing on 296 matches, nearly all in the older African and Asian club cups.
- 2,929 matches have no price at all: they stay in the file with their score.
- 32 matches were interrupted and finished on another day, and the feed has no price from before the first kickoff: their odds are left empty. The README lists them.
- Bet365's Over/Under since October 26, 2025: the source often shifted the line by 0.25 goal. 583 openings and closings were corrected against Pinnacle and Betsson; 664 others could not be checked and are kept as published.
- Odds settle on the 90 minutes: extra time is in separate columns.
- The data starts on August 28, 2016, so the seasons under way on that date are incomplete. It runs through November 30, 2026.
- No corners, cards, player props or match statistics here: corners and cards are in separate files.

## One real match

Barcelona – Real Madrid, October 25, 2026, kickoff 20:00 UTC, 1–2. Price of Barcelona to win:

| Book | Opening | at (UTC) | Closing | at (UTC) |
|---|---|---|---|---|
| Pinnacle | 1.719 | Oct 11, 20:25 | 1.606 | Oct 25, 19:59 |
| Bet365 | 1.571 | Oct 11, 13:15 | 1.55 | Oct 25, 19:41 |
| Unibet | 1.60 | Oct 24, 20:02 | 1.56 | Oct 25, 19:41 |
| Betfair | 1.44 | Oct 18, 20:03 | 1.53 | Oct 25, 19:50 |
| Betsson | 1.58 | Oct 25, 19:47 | 1.52 | Oct 25, 19:56 |

## Football Stats & Game Info (free sample)

The `stats_game_info_sample/` folder holds the same 20 matches in the format of another file: **[Football Stats & Game Info on Whop](https://whop.com/oliviersportsdata/football-stats-game-info/?utm_source=github&utm_medium=repo&utm_campaign=football_stats&utm_content=whop_readme_section)** (also on [Gumroad](https://sportsdataolivier.gumroad.com/l/iapco?utm_source=github&utm_medium=repo&utm_campaign=football_stats&utm_content=readme_section)), 201,825 matches from the same 90 competitions, 117 columns. Shots, corners, cards, possession, attacks, fouls and xG of both teams, full time and first half, plus formations, managers, referee, stadium and league position before the match. No odds in it: it uses the same `Match_ID`, so the two files join in one line.

| File | Content |
|---|---|
| `stats_game_info_sample/Football_Stats_Game_Info_Sample.csv` | 20 matches, 117 columns, UTF-8 with BOM |
| `stats_game_info_sample/Football_Goals_Cards_Corners_Sample.csv` | The 365 goals, corners, cards and missed penalties of these matches, with their minute |
| `stats_game_info_sample/Detailed_Stats_Sample.csv` | The 5 matches of the 13 divisions with detailed statistics, 98 columns |
| `stats_game_info_sample/Football_Stats_Game_Info_Sample.xlsx` | The matches in Excel, typed |

```python
import pandas as pd
odds = pd.read_csv("opening_closing_sample/Football_All_in_One_Opening_Closing_Odds_Sample.csv", dtype={"Match_ID": str})
stats = pd.read_csv("stats_game_info_sample/Football_Stats_Game_Info_Sample.csv", dtype={"Match_ID": str})
df = odds.merge(stats[["Match_ID"] + [c for c in stats.columns if c not in odds.columns]], on="Match_ID")
```

## Every price move, live odds, corners, stats: custom files

The other files of this repository show what I hold beyond the opening and the closing: every price move before and during the match, corners, line-ups, events, team and minute-by-minute statistics, bookmaker snapshots, on a few matches. They are not part of the opening & closing file: I deliver them as custom files.

The 5 bookmakers of the file are my own deliberate selection, made to keep it readable: other international and local bookmakers are available for many competitions, and you can keep only the countries, leagues, seasons and markets you need. Send your list (competitions, seasons, bookmakers, markets) to [contact@oliviersportsdata.com](mailto:contact@oliviersportsdata.com): I confirm the coverage first, then build the file from the same data, with the same checks.

## In this repository

| Path | What it is |
|---|---|
| `opening_closing_sample/` | The free 20-match sample of the opening & closing file |
| `stats_game_info_sample/` | The same 20 matches in the format of the Football Stats & Game Info file |
| `sample/` | A few matches in the format of my custom files: every price move, live odds, corners, line-ups, events, statistics |
| `Ultimate_Verify_Before_You_Buy.ipynb` | Notebook on the timestamped data the custom files are cut from (October 2026) |

Also on [Hugging Face](https://huggingface.co/datasets/oliviersportsdata/World-Football-Timestamped-Odds-Pinnacle-Match-Stats), with a table viewer.

---

## Licence

Sample: free to explore and evaluate.
Full file: single commercial user. Use the data as you wish, including the models, predictions and products you sell.
Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**This public sample is free. If you are evaluating a purchase, I can also prepare a short tailored sample once we have agreed on the scope and the price: up to 25 matches, either from a list of your choice or picked at random by me within the scope described in your message. Larger or multi-season custom extracts are paid services.**

A question before buying: contact@oliviersportsdata.com

---

👉 ⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/football-all-in-one-opening-closing-odds/?utm_source=github&utm_medium=repo&utm_campaign=all_in_one_open_close&utm_content=whop_readme_bottom)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/ylkgqx?utm_source=github&utm_medium=repo&utm_campaign=all_in_one_open_close&utm_content=readme_bottom) 👈

*Olivier Sports Data — From Chicken Area 🐔*
Hand-built historical sports market data.
