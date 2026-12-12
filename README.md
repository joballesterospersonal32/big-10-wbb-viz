# Style, Strength, and the Big Ten

A public NCAA women’s basketball dashboard for Purdue’s **Boiler Up, Hammer Data Challenge**. It names how teams play, rates how good they are after the schedule is taken out, and asks whether the Big Ten’s record matches that strength.

**Live site:** [https://joballesterospersonal32.github.io/big-10-wbb-viz/](https://joballesterospersonal32.github.io/big-10-wbb-viz/)

The contest entry is that page. This README is the lab notebook behind it: what the dashboard is, how the data were cleaned, and how style, adjusted net, and the conference tables were built.

---

## The competition

Boiler Up, Hammer Data Challenge is Purdue’s campus data-visualization contest ahead of the Big Ten Academic Alliance Love Data Week championship.

Students use the official **NCAA women’s basketball** files to answer a question of their choice. The submission is a visualization that is **public on the web with no login**. Any tool is allowed. Extra public data is allowed; this project uses only the provided wehoop/ESPN files.

- **Deadline:** 11:59 p.m. on December 11, 2026
- **Showcase:** January 22, 2027 (at least one author must be available to present if selected)
- **BTAA championship:** February 8–12, 2027
- Details: [purdue.edu/idata/lovedata](https://www.purdue.edu/idata/lovedata/)

Judges review the visualization. There is no required methods paper, so the short “how this was made” notes live **on the dashboard**.

---

## What this project is

One HTML page, two questions:

1. Does a team’s play style tell you how good it is, once schedule strength is accounted for?
2. Does the Big Ten’s record match its strength?

The first half of the page is **style and quality**. Every eligible team-season (2017–2026, 10+ regular-season games) gets a play-style name from five offensive rates and an **adjusted net** rating from scores. The map, style cards, and style-against-style table use those two numbers.

The second half is **how the Big Ten measures up**. Conference rank is the mean adjusted net of a league’s teams — the same rating that colors the map. Nonconference games then show whether the Big Ten’s win record matches that ranking.

There is one rating, not two. If adjusted net changes, the map color, style leftovers, and conference tables change with it.

---

## What the dashboard shows

### Style of play

- **Map.** One dot per team-season. Right is faster pace than other teams that year; up is more threes. Color is adjusted net (green better than average, red worse). Season and conference filters. Click a team for that season’s rates, record, style, and percentiles.
- **Five style cards.** Paint & Putbacks, Splash & Retreat, Push the Pace, Slow & Solo, Pass Masters. Click a card to highlight those teams. Counts follow the map filters. The five styles are not the four corners of the chart; the map only shows two of the five rates.
- **Style Against Style.** After team quality and home court are known, does style still decide games? Each cell is leftover win rate versus the win rate expected from the two adjusted-net ratings and home court (shown in points on the page). Cells with fewer than 30 games are gray. The table uses every regular season.

**Finding.** Style barely moves the needle. The typical cell is about **0.6 points** from what the ratings already predicted (50,497 regular-season games). How well a team plays still dominates how it plays.

### How the Big Ten measures up

- **Conference ranking.** Leagues ordered by mean adjusted net. All seasons pools 2017–2026 (the Big Ten is 148 team-seasons). Click a row for that league’s roster.
- **Big Ten vs Everyone.** Nonconference games only, from the Big Ten’s side: win percentage, average margin, and game count by opponent conference. Own Season and Site (home / away / neutral) filters.
- **Conference Against Conference.** Full nonconference grid. Color is the row’s win percentage; the number is games. Big Ten sits first. Cream cells have fewer than 30 games on All seasons, fewer than 8 in a single year.

**Finding.** The Big Ten is a **top-five league, not the strongest**. Mean adjusted net **+12.3**, fifth behind the SEC, Big 12, Pac-12, and ACC. Its 76% nonconference record is mostly mid-majors and home games (87% home vs 56% away). Against the four leagues ranked above it it is 180–203 (47%).

---

## Source data

NCAA women’s basketball files (wehoop / ESPN). We read the parquet copies; they match the CSVs. Raw files are never edited. Cleaned tables land in `act1/output/`.

| File | Use |
| --- | --- |
| `team_box` | Counting stats; two rows per game |
| `games` | Final status, scores, home/away, conference ids, overtime, neutral site, `conference_competition` |
| `teams` | **Not used.** It is today’s conference and would mislabel older seasons |

Join `team_box` to `games` on `game_id`. That join is required for opponent defensive rebounds, opponent possessions, overtime minutes, and margin.

Raw dump: 120,032 team-box rows (60,016 boxed games), seasons 2006–2026. `games` has 114,705 rows including postponed and canceled games with no box; those never join. `season_type` 2 is regular season; 3 is postseason.

---

## Season window: 2017–2026

Drop 2006–2016. Box scores exist for under 2% of final games in 2006–2013 and about 30% in 2014–2016, almost only power conferences. Coverage is 93%+ from 2017 on. Including the early years would make the map a small, biased cloud.

That cut removes **5,996** boxed games. **54,020** remain before the other gates.

Regular season and postseason both stay in the cleaned game table. **Ratings, clustering, and the conference tables use regular season only.**

---

## Data cleaning

A game is dropped entirely when either team fails a rule. Latest freeze: **53,920 games**, 2017–2026. Report: `act1/output/freeze_report.csv`.

A game stays in only if it is a finished box-score game with two sides:

- Exactly two distinct `team_id` rows, matching `home_id` and `away_id`
- Completed and `STATUS_FINAL` (drops **1** forfeit)
- Schedule scores match the box
- No equal scores (**18** games from 7 January 2017 recorded as 0–0)
- No null or negative counting stats; made cannot exceed attempted
- Drop zero FGA (**3** games)
- Made shots add to the score: `2 × FGM + 3PM + FTM = team_score` (**76** games). `FGM` already includes threes
- Assists cannot exceed field goals made (**1** game)
- Possessions in **25–160** (**1** game with ~781 possessions)
- Join the other team’s defensive rebounds and possessions; drop a zero-denominator style rate (0 games)

| Rule | Games removed | Games left |
| --- | ---: | ---: |
| outside_2017_2026 | 5,996 | 54,020 |
| not_final | 1 | 54,019 |
| equal_score | 18 | 54,001 |
| zero_fga | 3 | 53,998 |
| points_mismatch | 76 | 53,922 |
| assists_exceed_field_goals | 1 | 53,921 |
| implausible_possessions | 1 | 53,920 |
| all other gates | 0 | 53,920 |

**Games kept: 53,920.** Eligible team-seasons on the map: **3,535** (10+ regular-season games).

Inactive and non-D1 opponents stay in. Dropping them would throw out real D1 games. Conference labels for those opponents can be missing; those games still feed adjusted net and are dropped only from the conference tables.

---

## How box scores become style

The files have no possession column. Estimate it, then turn counting stats into rates.

```
possessions = FGA − OREB + TO + 0.44 × FTA
minutes     = 40 + 5 × overtime periods
pace        = possessions / minutes × 40
```

`0.44` is the usual Dean Oliver weight on free throws. Overtime comes from `status_type_alt_detail` (`OT`, `2OT`, …). Pace is on a 40-minute scale so overtime is not “faster” only because the game lasted longer.

Rates are summed to the **team-season**, then **z-scored within that season** so 2017 pace is not mixed with 2026, and so pace (~70) does not dominate three-point rate (~0.3).

| Rate | Formula | What it describes |
| --- | --- | --- |
| Pace | possessions / minutes × 40 | How fast the team plays |
| Three-point attempt rate | 3PA / FGA | How much of the offense is threes |
| Free-throw rate | FTA / FGA | How often the team gets to the line |
| Assist rate | AST / FGM | How much scoring is shared |
| Offensive rebound rate | OREB / (OREB + opponent DREB) | Second-chance dependence |

Opponent DREB comes from the other team’s box row. Using only a team’s own rebounds would not be a true rate.

**Left out of clustering:** points, field-goal percentage, and margin (style is *how*, not *how well*); turnover rate (a result, not a play call); steal rate (defense). Styles are offensive identities.

---

## The five play styles

K-means on the five within-season z-scores (`n_init=10`, `random_state=0`). Tried k = 4, 5, 6. **k = 5** wins (silhouette 0.148 vs 0.146 and 0.143). That silhouette is low: groups overlap, and a team near a border could reasonably fit two.

A team is assigned to the **nearest center** (Euclidean distance on all five z-scores). Names come from the center, not from who wins. The map is only pace vs threes, so a style is not a box on that chart.

Dashboard counts (regular season, 2017–2026, 10+ games):

| Style | Team-seasons | Identity | Example |
| --- | ---: | --- | --- |
| Paint & Putbacks | 736 | Inside, contact, extra chances | South Carolina 2023 |
| Splash & Retreat | 621 | Space and live with the miss | Villanova 2019 |
| Push the Pace | 571 | They run | Iowa 2023 |
| Slow & Solo | 794 | Slow and one-on-one | NC State 2024 |
| Pass Masters | 813 | Walk it up and pass | UConn 2023 |

Cluster centers (within-season z), from `act1/build_style.py`:

| Style | Pace | Threes | FT | Assist | Oreb |
| --- | ---: | ---: | ---: | ---: | ---: |
| Paint & Putbacks | +0.43 | −0.99 | +1.01 | −0.46 | +0.87 |
| Splash & Retreat | −0.35 | +1.11 | −0.80 | +0.45 | −1.15 |
| Push the Pace | +1.23 | +0.32 | +0.30 | −0.29 | −0.31 |
| Slow & Solo | −0.51 | −0.32 | −0.30 | −0.74 | −0.09 |
| Pass Masters | −0.49 | +0.13 | −0.22 | +0.99 | +0.40 |

The map uses **pace on x** and **three-point rate on y** (within-season z). Those two rates are almost uncorrelated (~−0.06), so the cloud is not a diagonal smear. Clicking a style is a filter on the cloud, not a region of the axes.

---

## Adjusted net

Adjusted net is **how good a team was**, not how they played. It is not KenPom, a poll, or win percentage. The only inputs are regular-season final scores from the freeze.

**Definition.** A team’s estimated point advantage over an average team that season, after opponent strength and home court are taken out. **+12** means about 12 points better than average.

**Why raw margin is not enough.** A team that feasts on weak opponents looks elite. A team that plays a brutal conference and wins by 4 looks average. Adjusted net tries to take the schedule out.

**Fit.** One ridge regression per season (`alpha = 5`, no intercept) on regular-season score margin. Conference and nonconference both count.

```
home score − away score  ≈  home rating − away rating + home-court edge
```

Home-court edge is about **+4.6** points. Neutral games get **0**. Every team’s rating is solved at once, so beating weak teams adds little and a close loss to a strong team costs little. Ridge pulls extreme estimates toward the middle.

**Example.** Purdue is home against a +6 opponent and wins by 10.

```
10 ≈ Purdue’s rating − 6 + 4.6
Purdue’s rating ≈ +11.4
```

A 10-point home win over a +6 team is an 11-point team, not a blowout of a weak slate. That is why **Gardner-Webb 2023** (29–4, about +9) can rank below **NC State 2023** (20–11, about +19).

Adjusted net is **not** a clustering feature. A 10–20 Paint & Putbacks team keeps that style name and gets a low rating.

On the page it is the **color** of the map, the average on each style card, the expected-win input to Style Against Style, and the input to conference rank.

---

## Conference views

No second rating. Conference rank is the **mean adjusted net** of eligible teams (10+ games) in that league that season.

A team’s league is **that season’s conference id** on its games, not the `teams` file. Realignment is handled correctly: West Virginia 2026 stays Big 12; USC / UCLA / Oregon / Washington are Pac-12 in 2024 and Big Ten in 2025–2026. Five ESPN holes are labeled by hand: Hartford 2023 Independent, Texas A&M–Corpus Christi 2023 Southland, Chicago State 2023–24 Independent, Dayton 2024 Atlantic 10.

**Big Ten vs Everyone** and **Conference Against Conference** use only nonconference games (`conference_competition` is false) with both sides named: **17,755** games. **2,124** regular-season games with a missing conference name are left out of those tables but still feed adjusted net. A conference does not play itself in the grid, so the diagonal is empty.

All-seasons gold numbers:

- Big Ten: **148** team-seasons, mean adjusted net **+12.35** (table shows +12.3)
- Order: SEC, Big 12, Pac-12, ACC, Big Ten, Big East
- Big Ten nonconference: **1,584** games, **1,200–384 (75.8%)**; home 87.3%, away 55.6%

Season menus on the map, ranking, Big Ten vs Everyone, and the conference grid are **independent**.

---

## Files

| Path | Role |
| --- | --- |
| `act1/site/index.html` | Dashboard |
| `act1/site/data.js` | Page payload |
| `act1/build_style.py` | Freeze, ratings, styles, conference tables, writes `data.js` |
| `act1/output/freeze_report.csv` | Drop counts |
| `act1/output/team_games.parquet` | Cleaned team-game rows |
| `act1/output/team_seasons.parquet` | Team-season rates, styles, adjusted net, conference |
| `act1/output/act1.json` | Same payload as `data.js` |
| `act1/output/act3_*.parquet` | Conference ranking, Big Ten vs everyone, matrix |
| `style_rate_correlations.ipynb` | EDA and data checks |
| `Act 1.md` / `Act 3.md` | Build checklists (already executed) |

Act 4 (comeback lookup from play-by-play) is in the original plan and is **not** in this entry.

---

## Run it locally

The public URL is GitHub Pages (`index.html` + `data.js` only). To view the same files on a machine:

```
cd act1/site
python -m http.server 8788
```

Open [http://127.0.0.1:8788/](http://127.0.0.1:8788/). Rebuild after changing the pipeline:

```
python act1/build_style.py
```

Do not change freeze drop rules without updating this README and the method notes on the page.
