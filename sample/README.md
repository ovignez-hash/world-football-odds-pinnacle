# Football custom files: free sample (20 matches)

These 20 matches show the tables I deliver as **custom files**: every price move before and during the match, opening and
closing prices with their times, corners, snapshots of other bookmakers, team statistics, line-ups, events and minute-by-minute
statistics. All tables join on `Match_ID`.

**The file on sale for Football All-in-One is a different one**: one row per match, with the opening and closing odds of Pinnacle, Bet365,
Unibet, Betfair and Betsson. Its free sample is in `../opening_closing_sample/`: **[→ Get the opening & closing file on Whop](https://whop.com/oliviersportsdata/football-all-in-one-opening-closing-odds/?utm_source=github&utm_medium=sample_readme&utm_campaign=all_in_one_open_close&utm_content=whop_custom_files)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/ylkgqx?utm_source=github&utm_medium=sample_readme&utm_campaign=all_in_one_open_close&utm_content=custom_files).

**To order the tables of this folder**, send your list (competitions, seasons, bookmakers, markets) to
contact@oliviersportsdata.com: I confirm the coverage first, then build the file from the same data, with the same checks.

| Match_ID | Code | Season | Stage | Kickoff_UTC (date) | Match | Result |
|---|---|---|---|---|---|---|
| 13084137 | ENG_PL | 2026/27 | Regular Season | 2026-09-20 | Man City - Sunderland | 5-3 |
| 12071061 | ENG_PL | 2026/27 | Regular Season | 2026-09-20 | Fulham - Man Utd | 1-1 |
| 10927640 | ESP_LL | 2025/26 | Regular Season | 2026-05-10 | Barcelona - Real Madrid | 2-0 |
| 10178367 | GER_BL | 2025/26 | Regular Season | 2026-02-28 | Borussia Dortmund - Bayern Munich | 2-3 |
| 12064253 | SCO | 2026/27 | Regular Season | 2026-09-20 | Celtic - Rangers | 0-1 |
| 10446551 | TUR | 2025/26 | Regular Season | 2026-04-26 | Galatasaray - Fenerbahce | 3-0 |
| 10127430 | NED | 2025/26 | Regular Season | 2026-03-22 | Feyenoord - Ajax | 1-1 |
| 6025486 | WC_2022 | 2022 | Final | 2022-12-18 | Argentina - France | 2-2 · 3-3 aet · 4-2 pens |
| 4853744 | WC_2022 | 2022 | Group Stage | 2022-11-22 | Argentina - Saudi Arabia | 1-2 |
| 11854567 | UEFA_CL | 2025/26 | Final | 2026-05-30 | PSG - Arsenal | 1-1 · 1-1 aet · 4-3 pens |
| 8481075 | EURO_2024 | 2024 | Final | 2024-07-14 | Spain - England | 2-1 |
| 10915678 | LIBERTA | 2025 | Final | 2025-11-29 | Palmeiras - Flamengo | 0-1 |
| 10253281 | FIFA_CWC | 2025 | Final | 2025-07-13 | Chelsea - PSG | 3-0 |
| 11703478 | ARG | 2026 | Group Stage | 2026-04-19 | River Plate - Boca Juniors | 0-1 |
| 11143901 | BRA | 2026 | Regular Season | 2026-04-12 | Fluminense - Flamengo | 1-2 |
| 11064209 | USA | 2025 | Final | 2025-12-06 | Inter Miami CF - Vancouver Whitecaps | 3-1 |
| 11248363 | JPN | 2026 | Group Stage | 2026-03-21 | Avispa Fukuoka - Gamba Osaka | 2-2 · 14-13 pens |
| 11942493 | JPN | 2026 | Final | 2026-06-06 | Kashima Antlers - Vissel Kobe | 2-0 · agg 2-5 |
| 10891062 | KSA | 2025/26 | Regular Season | 2026-05-12 | Al-Nassr Riyadh - Al Hilal Riyadh | 1-1 |
| 11815078 | MAR | 2025/26 | Regular Season | 2026-05-09 | Raja Casablanca - WAC Casablanca | 0-1 |

## Files

| File | Rows here | One row per | Format |
|---|---|---|---|
| Ultimate_Matches.csv / .xlsx | 20 | match | CSV + XLSX |
| Ultimate_Opening_Closing_Odds.csv / .xlsx | 20 | match: opening and closing price with its time, per bookmaker and market, corners included | CSV + XLSX |
| Ultimate_Team_Stats.csv / .xlsx | 40 | match x team | CSV + XLSX |
| Ultimate_Coverage.csv / .xlsx | 898 | competition x season: what my records hold, in %, up to September 30, 2026 | CSV + XLSX |
| odds_timestamped/Ultimate_Odds_Timestamped_<CODE>.csv.gz | 53,192 | price update (bookmaker x market x time) | 17 gzip CSV |
| bookmaker_snapshots/Ultimate_Bookmaker_Snapshots_<CODE>.csv.gz | 1,474 | snapshot of another bookmaker (match x book x market x snapshot) | 17 gzip CSV |
| events/Ultimate_Events_<CODE>.csv.gz | 1,165 | match event | 17 gzip CSV |
| lineups/Ultimate_Lineups_<CODE>.csv.gz | 834 | player in a match squad | 17 gzip CSV |
| minute_stats/Ultimate_Minute_Stats_<CODE>.csv.gz | 11,144 | statistic x team x minute | 17 gzip CSV |

Load in pandas: `pd.read_csv("Ultimate_Matches.csv", dtype={"Season": str, "Match_ID": str})`. The `.csv.gz` files are read directly.
Comma-separated, UTF-8 with BOM, "." decimals.

## Corrected on December 24, 2026

- 311 timestamped quotes out of 55,392 are taken out or corrected: old prices sent again during the match, and Bet365 totals listed under a line 0.25 goal off.
- Betfair: until December 17, 2025 the source recorded two price lists one after the other. Only the main one, with the better prices, is kept: 1,900 quotes are taken out, and the closing price is corrected on 1 match.
- Left empty because the price was too old or contradicted by the other bookmakers: Betfair closing on 1 match.
- 103 snapshots of the other bookmakers out of 1,554 are taken out or corrected: a sign reversed on the handicap, a book whose feed had become unreliable, or a time counted from a wrong kickoff.
- Team statistics: 12 values on 4 matches are left empty or corrected: 0-0 and 50-50 written by default when nothing was recorded, or a record that stopped before the end.

## Rules applied to every cell

- **Times** are ISO 8601 UTC with the T and the Z (`2026-09-20T15:30:00Z`), plus a Unix epoch column.
  Excel and LibreOffice keep this form as text: it is never converted into a local date.
- **No cell that a spreadsheet can rewrite.** Scores, minutes and shoot-outs are separate integer columns
  (never "1-0", "90+2" or "73:02"). Formations are digits: `4231` means 4-2-3-1, `442` means 4-4-2
  ("4-4-2" in a cell becomes 04/04/2002 in French Excel). Handicap lines are decimals (`-0.25`, never "0.0,-0.5").
  Seasons are `2016/17` or `2019`. Leading "-", "+", "=" or "@" are removed from names.
- Every cell of every file was audited against these Excel conversion patterns at write time: **0 risky cells**.
- **Empty cell = absent from the source, or not proven.** Nothing is imputed, interpolated or averaged across bookmakers.
- A suspended price ("-") is an empty cell with `Suspended = 1`: kept, not deleted.

## Pre-match, in-play and closing

- A quote is **Pre-match** when it carries no score AND was recorded before the kickoff anchor K. Everything
  else is **In-play**.
- **K** is the scheduled kickoff. When Bet365's live clock (tick time minus its minute, minutes 1 to 15) shows
  that the match started before the scheduled time, K is that start minus 2 minutes. Without a Bet365 live clock,
  K is also bounded by the first quote that carries a score, minus 2 minutes. K is never later than the scheduled
  kickoff, so a delayed kickoff closes the market at the scheduled time.
- **Opening** = first valid pre-match quote, **Closing** = last valid pre-match quote, per bookmaker and market,
  each with its own time. A closing price is never an in-play price.
- The source records a quote when the price changes. A `_Close_Time` hours before kickoff therefore means the
  price did not move after that time, or that the bookmaker stopped quoting the market: the data cannot tell the
  two apart. Compare the `_Close_Time` columns before comparing closing prices across books.
- **Closing prices are compared with the other bookmakers.** One that is too old, or contradicted by them, is left empty
  rather than wrong.
- **Prices that cannot exist are taken out** (wrong margin, impossible line), and so are the old prices that the feed sends
  again during a match.
- **Bet365's full-time total since October 26, 2025**: the feed often gives the same two prices a second time, under a line
  0.25 goal off. The wrong one is taken out when Pinnacle or Betsson prove it at the same moment.

## Other bookmakers: snapshots, not closing prices

`Ultimate_Bookmaker_Snapshots_<CODE>` adds the bookmakers that are not in the main tables. The records keep only three
snapshots per bookmaker and market (the first price, one around kickoff, the last one): this table delivers the first price
when it is pre-match (`Open`) and the latest snapshot that is still pre-match (`Last_Pre_Match`: no score, no match clock,
taken before the scheduled kickoff). **It is a dated snapshot, not a closing price**: check `Minutes_Before_Kickoff` before
comparing. Handicaps published with the sign reversed and 1X2 prices in the wrong order are put right, or left out when
nothing proves the right order.

## Column dictionary

### Ultimate_Matches

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). The key shared by every table. |
| `Competition_Code` | One code per competition (90 codes, table *Competitions and coverage*): ENG_PL, UEFA_CL, ARG, JPN... |
| `Confederation / Country / Competition` | AFC, CAF, CONCACAF, CONMEBOL, FIFA and UEFA; the country of a domestic league (empty for an international competition); the competition's name. |
| `Team_Type / Division` | Club or National; division level of a domestic league (1 = top flight, 2 = second division; empty for an international competition). |
| `Season` | 2016/17 form for seasons played across two years (stays text in Excel), a single year for seasons or editions played within a calendar year (2019). For an international competition: its edition (2023/24 for the European club competitions, 2022 for a World Cup...). |
| `Tournament` | Name of a tournament inside a season when a league plays more than one: Apertura, Clausura, Finalizacion, Liga Profesional, Copa de la Liga, 100 Year Vision League, Copa Diego Maradona, Adecuacion, MLS is Back. The pack chapters say which league plays which. Empty everywhere else (always for the European leagues and the international competitions). |
| `Stage` | 28 values: Championship Round, Europe Play-off Round, Fifth Place, Final, First Round, First Stage, Group Stage, Knockout Round Play-offs, League Phase, League Stage, Play-In, Play-Offs, Play-off for Quarter-finals, Preliminary Round, Promotion/Relegation Play-offs, Qualification Round, Quarter-finals, Regular Season, Relegation Play-outs, Relegation Round, Round One, Round of 16, Round of 32, Second Phase, Second Stage, Semi-final Groups, Semi-finals, Third Place. The pack chapters say which competition plays which stage. |
| `Round` | Matchday number given by the source, when the source's numbering is reliable for that season and stage; empty otherwise and always empty in knockout stages. |
| `Leg` | Knockout stages only. 1 and 2 in a two-legged tie (home and away reversed; the second leg decides), 3 for a deciding third match. Empty for a single match and outside knockout stages. |
| `Kickoff_UTC / Kickoff_Epoch` | Scheduled kickoff, ISO 8601 UTC and Unix seconds. |
| `Home_Team_ID / Home_Team / Home_Team_Country (Away_...)` | Source team id (text), team name, team country as the source's 2-letter code. |
| `Home_Goals_HT / Away_Goals_HT` | Half-time score. |
| `Home_Goals_90 / Away_Goals_90` | Score after 90 minutes plus added time: the score 1X2, handicap and total markets settle on. |
| `Result_90` | H, D or A after 90 minutes. |
| `Extra_Time / Home_Goals_AET / Away_Goals_AET` | 1 when extra time was played; then the score after extra time (cumulative). |
| `Penalty_Shootout / Home_Penalties / Away_Penalties` | 1 when the match ended with a penalty shoot-out; then the shoot-out score. |
| `Home_Aggregate / Away_Aggregate` | Aggregate score of a two-legged tie, when the source gives it. |
| `Home_Table_Position / Away_Table_Position` | League or group positions given by the source for the match. |
| `Home_Formation / Away_Formation` | Formation as digits: 4231 = 4-2-3-1, 442 = 4-4-2. |
| `Home_Manager / Away_Manager / Referee / Referee_Country` | Names as given; country as a 2-letter code. |
| `Stadium / Stadium_City / Stadium_Country / Stadium_Capacity` | Venue as given by the source (a few restored or emptied, see the pack chapters). |
| `Stadium_Latitude / Stadium_Longitude` | Venue coordinates (decimal degrees). |
| `Neutral_Venue` | 1 when the stadium's country is not the home team's country, 0 when it is, empty when one of the two is unknown. |
| `Has_Lineups / Has_Minute_Stats / Has_Match_Stats` | 1 when the tables hold both starting elevens / minute-by-minute statistics / team statistics. |

### Ultimate_Opening_Closing_Odds

| Column | Meaning |
|---|---|
| `Match_ID ... Neutral_Venue` | Identity and result of the match, copied from Ultimate_Matches so the file stands alone. |
| `{Book}_{Market}_Open_*` | Opening: first valid pre-match quote of that bookmaker and market (no suspended, empty, out-of-range or unreadable price; valid line for handicaps and totals). |
| `{Book}_{Market}_Close_*` | Closing: last valid pre-match quote. Never an in-play quote. |
| `*_Home / *_Draw / *_Away` | 1X2: home win, draw, away win. Asian handicap: home side and away side. |
| `*_Line` | Handicap line of the HOME team, or total line, as a decimal; split lines averaged (0.0,-0.5 -> -0.25). |
| `*_Over / *_Under` | Over and Under the line. |
| `*_Open_Time / *_Close_Time` | Time of the opening / closing quote, ISO 8601 UTC. |
| `Empty cells` | No valid pre-match quote for that bookmaker and market on that match. |

### Ultimate_Coverage

| Column | Meaning |
|---|---|
| `Competition_Code / Country / Competition / Season` | One row per competition and season (edition). |
| `Matches` | Matches delivered for that season. |
| `Lineups_Pct / Minute_Stats_Pct / Match_Stats_Pct / Events_Pct` | Share of those matches (%) with both starting elevens / minute-by-minute statistics / team statistics / at least one event. |
| `Bet365_Pct ... Betsson_Pct` | Share of matches (%) with an FT 1X2 closing price from that bookmaker; empty when the bookmaker was not collected for that season (see the pack chapters). |
| `Snapshots_Pct` | Share of matches (%) with at least one snapshot of another bookmaker. |

### Ultimate_Team_Stats

| Column | Meaning |
|---|---|
| `Match_ID / Side / Team_ID / Team` | Two rows per match: Home and Away. |
| `Goals ... Action_Areas` | Full-match totals as given by the source (29 statistics, including Possession_Pct, Shots_On_Target, Dangerous_Attacks, Corners, Corners_HT, Yellow_Cards, Red_Cards, xG). Empty when the source does not give that statistic for the match. After extra time the totals include it (Goals = score after extra time; shoot-outs excluded). |

### Ultimate_Odds_Timestamped_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). |
| `Book` | Bet365, Pinnacle, Unibet, Betfair, Betsson (Betfair = the Betfair Sportsbook, not the exchange). |
| `Market` | FT_1X2, FT_Asian_Handicap, FT_Total_Goals, FT_Total_Corners, HT_1X2, HT_Asian_Handicap, HT_Total_Goals, HT_Total_Corners (HT = first half). |
| `Phase` | Pre-match or In-play (rule below). |
| `Timestamp_UTC / Epoch` | Time the price was recorded, ISO 8601 UTC and Unix seconds. |
| `Minute / Second` | Match clock given by the bookmaker at that quote (integers). Unibet and Betsson give mm:ss. Empty when the bookmaker gives no numeric clock (Pinnacle almost never does) and on pre-match quotes, where Bet365 sometimes sends minute 0 just before kickoff. |
| `Score_Home / Score_Away` | Score at that quote (integers); empty pre-match and when the bookmaker sends a partial score (Betfair often does). |
| `Corners_Home / Corners_Away` | Corner count at that quote, corner markets only. |
| `Line` | Handicap line of the HOME team, or total line (decimal). Empty for 1X2. |
| `Price_Home / Price_Draw / Price_Away / Price_Over / Price_Under` | Decimal prices. Empty when suspended, absent, out of range or unreadable. |
| `Suspended` | 1 when the bookmaker showed the market suspended at that quote, else 0. |

### Ultimate_Bookmaker_Snapshots_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). The key shared by every table. |
| `Book` | Bookmaker name exactly as the source spells it. The 5 books of the main tables are not repeated here. |
| `Market` | FT_1X2, FT_Asian_Handicap, FT_Total_Goals (full time). |
| `Snapshot` | Open = the first price the source kept for that book, when it is pre-match. Last_Pre_Match = the latest of the source's three snapshots (first price, around kickoff, last price) that is still pre-match; it can be the same tick as Open. NOT a guaranteed closing price: see Minutes_Before_Kickoff. |
| `Timestamp_UTC / Epoch` | Time of the snapshot, ISO 8601 UTC and Unix seconds. |
| `Minutes_Before_Kickoff` | Whole minutes between the snapshot and the scheduled kickoff (always >= 0). |
| `Line` | Handicap (home team's line) or total line, decimal; split lines averaged. Empty for 1X2. |
| `Price_Home / Price_Draw / Price_Away / Price_Over / Price_Under` | Decimal prices. |

### Ultimate_Events_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Event_Order` | Source event id; position of the event in the source timeline (gaps = summary lines not delivered). |
| `Minute / Added_Time` | Match minute and added time (90+3 -> 90 and 3), integers. |
| `Event_Type` | Goal, Assist, Yellow Card, Red Card, Substitution, Corner, Shot On Target, Shot Off Target, Offside, Race To Corners, Missed Penalty, Penalty Shootout Scored, Penalty Shootout Missed. |
| `Type_Ordinal` | The source's match-wide count for that event type (1st, 2nd...); a team's kick number in a shoot-out. |
| `Team_Side / Team` | Home or Away, and the team name as written in the event. |
| `Player / Player_2` | Substitution: player on / player off. Goal: scorer / assist provider. |
| `Race_Target` | N in 'Race to N corners'. |
| `Detail` | Goal type: Shot, Header, Penalty, Own Goal, Free Kick. |
| `Extra_Time` | 1 when the source tags the event 'ET' (extra time). The source puts the tag only on goals, yellow cards, red cards and corners: other events of extra time carry 0. The tag also appears on 103 events of matches with `Extra_Time` = 0 in Matches. To tell extra time, use the match's `Extra_Time` with `Minute` / `Added_Time`. |

### Ultimate_Lineups_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Side / Team_ID / Team` | Match and team. |
| `Starter` | 1 = starting eleven, 0 = substitute. |
| `Lineup_Order` | Order in the source's team sheet. |
| `Player_ID / Player / Player_Country` | Source player id (text), name, 2-letter country code. |
| `Shirt_Number` | Shirt number. |
| `Position / Position_Group` | Position as given (Goalkeeper, Defender, Midfielder, Forward and detailed roles) and its group. |

### Ultimate_Minute_Stats_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Side / Stat` | Match, team side and statistic: Attacks, Possession_Pct, Dangerous_Attacks, Shots_Off_Target, Corners, Shots_On_Target, Substitutions, Action_Areas, Goals, Yellow_Cards, Passing_Accuracy, Penalties, Red_Cards, xG, Crosses, Crossing_Accuracy, Key_Passes, Corners_HT, Score_HT (half-time score), Throw_Ins, Free_Kicks, Goal_Kicks, Score_Ap (shoot-out score, at minute 120); 11 and 12 (4 rows: statistics the source names only by a number). |
| `Minute / Value` | Match minute and the running value at that minute: cumulative count, or running percentage for Possession_Pct, Passing_Accuracy and Crossing_Accuracy. Negative on 2,139 rows of 25 matches played the night the clocks went back in Europe: see *Said plainly - known limitations* in the Americas chapter. |
| `Timestamp_UTC / Epoch` | Time the value was recorded. Empty on the matches played before 2021-05-10: the source gives no time for them. |

## Licence and contact

- This sample is free to explore and evaluate. Do not resell or redistribute the files.
- Custom files: single-user commercial licence. Use the data as you wish, including the models, predictions and products you sell.
- A question, an invoice or a custom extract: contact@oliviersportsdata.com

Olivier - Olivier Sports Data, From Chicken Area 🐔
