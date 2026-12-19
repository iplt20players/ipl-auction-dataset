# IPL auction dataset 2018-2027

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25362035.svg)](https://doi.org/10.5281/zenodo.25362035)

Every IPL contract from 2018 to 2027 beside what the player did that season, and how hard each franchise bid for every player sold at the auctions of those years. Version 1, from the data of 2026-12-16. By [iplt20players.com](https://iplt20players.com), an independent IPL publication, under CC BY 4.0.

Who publishes it and how its figures are checked: https://iplt20players.com/about.

The same files are on the dataset's page, https://iplt20players.com/data, on GitHub, https://github.com/iplt20players/ipl-auction-dataset, on Kaggle, https://www.kaggle.com/datasets/qrjcz56mnjrxb/ipl-auction-dataset, and on Zenodo, https://doi.org/10.5281/zenodo.25362034.

## What it answers

- **Who was worth the money.** `player_seasons.csv` puts each player's price beside his matches, runs and wickets that season, his rate against the IPL in the same overs, and what he cost per match, per run and per wicket.
- **How hard teams fought.** `auction_bids.csv` has a row for every franchise that bid for each player sold at the 10 auctions from 2018 to 2027: how many bids it made, how far it went, and whether it won or came second.
- **Who rose and who fell.** Each season's price sits beside the season before's, with the change in lakh and in percent.

The three files join on `player_id`, and `player_seasons.csv` and `auction_bids.csv` on `season` and `player_id` as well.

## Files

| File | Rows | One row per | What it holds |
|---|---|---|---|
| `players.csv` | 621 | One player | Every player the other two files name: who he is and his ids elsewhere. |
| `player_seasons.csv` | 2,237 | One player and season | Value for money and price history: each player's contract in a season beside what he did in it. |
| `auction_bids.csv` | 1,944 | One sale and bidding team | The bidding war: every franchise that bid for each player sold at an auction. |

`datapackage.json` describes the same files and columns as a [Frictionless Data Package](https://specs.frictionlessdata.io/data-package/); `dataset-metadata.json` is the same for Kaggle.

### players.csv

| Column | Type | Meaning |
|---|---|---|
| `player_id` | integer | The player's id on iplt20players.com. |
| `name` | string | The name the site uses for him. |
| `full_name` | string | His full name, where known. |
| `country` | string | The country he plays for, or is from. |
| `role` | string | Batter, Wicketkeeper, Bowler, All-rounder, Batting all-rounder or Bowling all-rounder. |
| `born` | date | Date of birth, YYYY-MM-DD. |
| `batting_hand` | string | right or left. |
| `bowling_style` | string | As in "Right-arm fast". |
| `bowling_kind` | string | pace or spin. |
| `cricsheet_id` | string | His identifier in Cricsheet's people register. |
| `espncricinfo_id` | integer | His player id on ESPNcricinfo. |
| `wikidata_id` | string | His Wikidata item, as in "Q1234". |
| `url` | string | His page on iplt20players.com; empty for a player with no page. |

### player_seasons.csv

| Column | Type | Meaning |
|---|---|---|
| `season` | integer | The IPL season, 2018 to 2027. |
| `player_id` | integer | players.csv's player_id. |
| `name` | string | The player's name, for reading. |
| `team` | string | The franchise's code, the same in every season (PBKS for Kings XI Punjab too): the team of his contract, or of most of his matches when he had none. |
| `team_name` | string | The franchise's name that season. |
| `price_lakh` | integer | What he was paid that season, in lakh (100 lakh is 1 crore). |
| `price_rupees` | integer | The same price in rupees. |
| `purse_lakh` | integer | What the contract took from the team's purse, in lakh, where it differs from the pay: an overseas buy above the mini-auction cap, whose bid the purse pays while he is paid the cap. Empty elsewhere. |
| `how` | string | How he came to hold the contract: auction, rtm (right to match at the auction), retained, draft (picked by a new franchise before a mega auction), traded, replacement, carried (kept from the season before between mega auctions). Empty when he played with no contract in the data. |
| `contract_since` | integer | The season the contract began; a carried or retained contract keeps it. |
| `previous_price_lakh` | integer | His price the season before, in lakh, with any team. Empty when he had no contract then. |
| `price_change_lakh` | integer | price_lakh less previous_price_lakh. |
| `price_change_pct` | integer | The change as a whole percent of previous_price_lakh. |
| `left_ipl` | string | 2027 only: retired, or withdrew (left the IPL to play elsewhere) after his team kept or bought him. Empty elsewhere. |
| `team_matches` | integer | The matches his team played that season, play-offs included. |
| `matches` | integer | The matches he played that season, for any team. |
| `runs` | integer | Runs he scored. |
| `balls_faced` | integer | Balls he faced. |
| `strike_rate` | number | Runs per 100 balls faced, two decimals. |
| `bat_vs_league_pct` | integer | His strike rate against the IPL's batters' in the same overs that season, as a whole percent above (+) or below (-). Read it with balls_faced. |
| `wickets` | integer | Wickets he took. |
| `balls_bowled` | integer | Legal balls he bowled. |
| `overs` | string | The same balls in overs, cricket's way: 47.2 is 47 overs and 2 balls. |
| `runs_conceded` | integer | Runs off his bowling, wides and no-balls included. |
| `economy` | number | Runs conceded per over, two decimals. |
| `bowl_vs_league_pct` | integer | How much cheaper than the IPL's bowlers in the same overs that season he was, as a whole percent: +8 is 8% fewer runs per ball, -5 is 5% more. Read it with balls_bowled. |
| `catches` | integer | Catches he held, as a wicketkeeper too. |
| `rupees_per_match` | integer | price_rupees per match he played. Empty when he played none. |
| `rupees_per_run` | integer | price_rupees per run he scored. Empty with no runs. |
| `rupees_per_wicket` | integer | price_rupees per wicket he took. Empty with no wickets. |

### auction_bids.csv

| Column | Type | Meaning |
|---|---|---|
| `season` | integer | The auction's season, 2018 to 2027. |
| `player_id` | integer | players.csv's player_id. |
| `name` | string | The player's name, for reading. |
| `set` | string | The auction set he was called in, as the official list prints it ("BA1"). 2027 only. |
| `base_price_lakh` | integer | His base price, in lakh. 2027 only. |
| `result` | string | sold: the file holds sales only. |
| `sold_price_lakh` | integer | The winning bid, in lakh. For an overseas buy above the mini-auction cap his pay is the cap (player_seasons.csv's price_lakh). |
| `winner` | string | The buying franchise's code. |
| `rtm` | boolean | The winner used a right to match to keep its former player. |
| `bidders` | integer | How many franchises bid for him, the winner included. |
| `bidding_team` | string | The franchise this row is about. |
| `team_bids` | integer | How many bids it made for him. |
| `team_last_bid_lakh` | integer | Its highest bid for him, in lakh. |
| `won` | boolean | This franchise bought him. |
| `underbidder` | boolean | This franchise lost with the highest bid of the losers. |

## Units

- Money is in lakh, as the IPL announces it: 1 lakh is ₹100,000 and 100 lakh is ₹1 crore (₹10 million). `price_rupees` and the `rupees_per_` columns are in rupees.
- Teams are franchise codes that stay the same through renamings: `DC` is Delhi Daredevils in 2018, `PBKS` is Kings XI Punjab until 2020, `RCB` is Royal Challengers Bangalore until 2023. `team_name` gives each season's name.
- Rates have two decimals. An empty cell is a missing value; booleans are `true` and `false`.

## Rate against the IPL in the same overs

Batting got faster across these seasons, so a strike rate of 140 meant more in 2018 than in 2026. `bat_vs_league_pct` compares a batter's runs with what the IPL's batters scored that season from the same number of balls in the same phases (powerplay, overs 1-6; middle, 7-15; death, 16-20). +20 means he scored 20% faster than the IPL did in the overs he batted. `bowl_vs_league_pct` does the same for runs conceded per legal ball, signed so that + is better: +10 means 10% cheaper than the IPL's bowlers in the same overs.

It is the measure my comparison pages rank on (https://iplt20players.com/players/compare), here for one season at a time. A season of 12 balls can read +80 or -60, so read it with `balls_faced` or `balls_bowled`: my pages rank a career only from 500 balls faced or 600 bowled.

## Coverage and gaps

- Prices from 2018 to 2027; performance from 2018 to 2026. The 2027 rows have prices and no figures: the season has not been played.
- A season's figures are for all his matches that season, play-offs included. `team_matches` counts his contract team's matches.
- From 2025 every squad member has a contract. Before 2025 the contracts cover auction buys, mega-auction retentions and what follows from them, and a replacement signing has none, since no source I hold gives its fee: 147 rows are a player who played with no contract, with `how` and the price columns empty.
- Set and base price come from the official auction list, which I hold for 2027 only.
- `auction_bids.csv` holds sales only (1,027 of them): unsold players drew no bids. Tejasvi Dahiya (KKR, 2026) has no bids in the feed and so no row.
- 62 of the 621 players have no page on the site (bought, never played): their `url` is empty.
- Retirements and withdrawals after the 2027 auction are in `left_ipl`; the contract stays as it was.
- This is a one-off snapshot. I fix errors in a new version and don't promise updates.

## Sources and credit

- Ball-by-ball data: [Cricsheet](https://cricsheet.org), under the [Open Data Commons Attribution License](https://opendatacommons.org/licenses/by/1-0/) (ODC-BY). Every match figure here is worked out from it.
- Auction sales and bids, and player profiles (birth date, batting hand, bowling style): [Cricbuzz](https://www.cricbuzz.com).
- Retentions, trades, squads and the 2027 auction list: [IPLT20.com](https://www.iplt20.com), kept by hand where no feed gives them.
- Full names, Wikidata ids and the profile facts Cricbuzz lacks: [Wikidata](https://www.wikidata.org). ESPNcricinfo and Cricsheet ids: Cricsheet's people register.

The contracts are my own records, built from these sources. Every source the site uses is on https://iplt20players.com/about#sources.

## Licence

[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0): `LICENSE` holds the legal code. You may share and adapt the data for any purpose, commercial included, if you credit iplt20players.com and link https://iplt20players.com/data. Credit Cricsheet too when you use the match figures.

## Cite as

iplt20players.com (2026). IPL auction dataset 2018-2027, version 1 [Data set]. https://iplt20players.com/data (DOI 10.5281/zenodo.25362035). Licensed under CC BY 4.0.
