# MBB RAPM — D1 Men's Basketball Player Ratings

Season-long, opponent- and teammate-adjusted player impact ratings (RAPM) for all of
Division I men's basketball, plus a fully static explorer site with a page for every
team (including a dedicated Stanford page).

## What the rating means

**RAPM** (regularized adjusted plus-minus) is each player's effect on point margin per
100 possessions. Every constant-lineup stint of every game becomes a ridge-regression
row whose predictors are the ten players on the floor, so each coefficient is
automatically adjusted for teammate and opponent quality. The ridge penalty λ (chosen
by game-grouped cross-validation) shrinks low-minute players toward average, so thin
samples can't top the leaderboard. A second two-rows-per-stint model splits the rating
into **ORAPM** (offense) and **DRAPM** (defense), with RAPM = ORAPM + DRAPM.

## Quick start

```bash
# R deps: hoopR, arrow, dplyr, readr      Python deps:
pip install -r requirements.txt

make season YEAR=2026        # 2026 == the 2025-26 season (hoopR convention)
open site/index.html
```

Re-run any prior season with `make season YEAR=2025` etc. Every artifact is
partitioned by season. Each page on the site has a season dropdown in the header
(leaderboard, team index, every team page, Stanford, about), and clicking a player
opens a modal with his season-by-season rating history (`site/data/history.js`).
Root pages (`index.html`, ...) are aliases for the latest season; every season also
has suffixed pages (`index-2025.html`, `teams/2025/<id>.html`, ...).

### Season availability

Lineup RAPM needs substitution events in ESPN's play-by-play. A season is published
when (nearly) all of its games carry them and pass lineup QA. 2025–26 is the season
published here. Guards: games with <10 sub events are excluded outright, and a
season with zero usable games aborts with an explanation. Other seasons:
`make season YEAR=<year>`.

## Pipeline

| Stage | Code | What it does |
|---|---|---|
| 1 Fetch | `R/fetch_data.R` | hoopR pbp / player box / team box / D1 teams → `data/raw/*.parquet` (cached) |
| 2 Lineups | `src/mbbrapm/lineups.py` | Reconstructs the 10 on-court players for every event from sub text (directional "X subbing in/out" and paired "X subs in for Y" formats), starters, and stat-forced corrections |
| 3 Stints | `src/mbbrapm/stints.py` | Constant-lineup 5v5 stints with points + possession proxy (FGA − OREB + TO + 0.44·FTA) |
| 4 RAPM | `src/mbbrapm/rapm.py` | Sparse ridge: overall margin model + O/D split; λ via GroupKFold CV; non-D1 opponents collapsed to one column |
| 5 Validate | `src/mbbrapm/validate.py` | Reconstructed minutes vs box minutes (bad games excluded); team-level RAPM vs net margin / win% |
| 6 Site | `src/mbbrapm/site.py` | Static HTML: leaderboard w/ search-sort-filter, player modal (rating breakdown, season-phase trend chart, multi-year history) on leaderboard *and* team pages, lineup explorer (2- to 5-player combos), team pages w/ top lineups, Stanford page, about/validation page, CSV export |

The leaderboard has a **model toggle** between three regression families fit on the
same design matrices: **ridge** (canonical RAPM; smooth shrinkage, everyone rated),
**lasso** (L1; most players exactly zero, only clearly-supported impacts survive,
α = 0.02 margin / 0.01 O/D), and **elastic net** (the blend, α = 0.05/0.02,
l1_ratio = 0.5). Each gets its own ratings parquet, JS data file, CSV, rating
breakdown, and team-correlation entry on the About page. Team pages, trends, and
history always use ridge.

The player modal's **season trend** splits the season's games into two date-based
halves and refits the O/D ridge model on each (same λ), showing 1st/2nd-half RAPM
with an inline chart; phases under 30 minutes are greyed as thin samples. The
**lineup explorer** aggregates every 2-, 3-, 4-, and 5-player same-team combination's
raw on-court numbers (possession floors of 100/75/50/50 by size) with team, size,
player, and possession filters.

`make test` runs the unit suite (fixture-game lineup/stint reconstruction, star
recovery, and shrinkage behavior). Validation numbers for the published season live
on the site's About page and in `data/processed/validation_<season>.json`.

## Layout

```
R/fetch_data.R          data pull (R/hoopR)
src/mbbrapm/            python package: config, io, lineups, stints, rapm, validate, site
templates/              jinja2 templates for the static site
data/raw|processed/     season-partitioned caches and outputs (gitignored)
site/                   generated static site (host on GitHub Pages or open locally)
run.py                  one-season orchestrator
```

## Caveats

- ESPN pbp quality varies; games failing minute reconciliation are excluded and counted
  in `data/processed/lineup_qa_<season>.json`.
- Players who almost always share the floor are statistically hard to separate; ridge
  keeps them stable, but read their O/D splits with care.
- Possessions are estimated with the standard box proxy, not tracked possessions.
