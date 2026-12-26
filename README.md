# Rolling Paradise: the Grid Iron league

The shared league timeline for Grid Iron, played ahead by the league runner with the game's own engine
([jamesmhoag/rollingparadise](https://github.com/jamesmhoag/rollingparadise), `tools/league/`), and published here on
GitHub Pages for the game to read. The plan: `docs/LEAGUE-SERVER.md` in the game's repo.

- `league.json`: the seasons played, the live season (where new players start), which seasons keep broadcasts
- `seasons/<n>/schedule.json`: the season's league days and their games
- `seasons/<n>/results.json`: scores, standings and every man's season line
- `seasons/<n>/games/<key>.json.gz`: each game's full playing (the live season and the next only)
- `state/store.json.gz`: what the league carries from season to season (rosters, the injured list, the staffs)

Play it from Actions → League (Grid Iron) → Run workflow.
