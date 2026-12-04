# v22.8.55 (shipped live · Thu Dec 3, 2026 · 7:58 PM CST · commit f536666)

Built on the live v22.8.54 tree (`/workspace/vs-v54`, md5 `c75aa806f8b013b412055de354941c0b`, kept as rollback). Shipped to GitHub Pages (`Soulofmico/venneysports` `main`, hosting only). No functions, Firestore rules, `firebase.json`, or Firestore fields were changed. The invite code is not written anywhere. The changelog PDF was kept locally and was not pushed (the connector cannot take it byte-safely).

- **Live** `index.html` md5: `1f7f6446bf448c2d522dd489028b0ff2` (2,233,168 bytes), commit [`f5366667b0b33a02fec2813cfa1a2f21117d6a55`](https://github.com/Soulofmico/venneysports/commit/f5366667b0b33a02fec2813cfa1a2f21117d6a55). Same bytes as the security-cleared durable copy `/workspace/outbox/sec_review/cleared_builds/v22_8_55_1f7f6446.html`. Local `VenneySports.html` and `v22_8_55.html` are byte-identical copies but were not part of the Pages commit (v22.8.54 also shipped only `index.html`). This folds I1–I5, I8, and VEN-117 into the live-odds candidate `4e49ce8a8edd77424dfa280c35db20a8` (2,230,125 bytes). Built with `python3 src/build.py --skip-scores --skip-injuries --skip-tennis`.
- Previous candidate (live-odds refresh, t1063u / t1065u): md5 `4e49ce8a8edd77424dfa280c35db20a8` (2,230,125 bytes).
- Previous candidate (injury chevrons, t1062u): md5 `77084b18363f1d771d9a10d31ee9bd92` (2,218,848 bytes). `VenneySports.html` and `v22_8_55.html` were byte-identical copies. That followed stage **(c)** (`8407b85c3580a140eab0f5f87b8428c2`, 2,216,926 bytes). Built with `python3 src/build.py --skip-scores --skip-injuries --skip-tennis`.
- Stage **(b)** (league-wide scoring / ESPN closing totals + two-team passing yards): md5 `bd878af29700a473a944ae798fb9b748` (2,200,553 bytes). Skip-flag rebuild. This is the passing-fix follow-up to `c7308b11da8da9923c63df9ab8dbf4cf` (passing had used a too-strict flag intersection and showed "no passing-yard totals" when the team story used a fallback condition).
- Stage **(a)** wording fix (double "this"): md5 `b83aeb93092e69f94bf52b10445fdf23` (2,188,256 bytes). Skip-flag rebuild.
- Previous build (plain-language research block): md5 `d988fad1ffda644013dee562fdb880b0` (2,188,028 bytes).
- Previous cleared build (after W1/W3/W4): md5 `31f4d7a09d313c0a051f2f0df3c4e308` (2,180,074 bytes).
- Scores / injuries / teams_extra snapshots are unchanged on (a), (b), and (c) skip-flag rebuilds (`5e327ff9…`, `a811af7a…`, `04b85038…`).
- `TERMS_VERSION` stays `2026-12-03` (not bumped). Privacy Policy, request caps, and Open-Meteo credit are unchanged from the W1/W3/W4 build. No new network hosts.


## Shipped live (Thu Dec 3, 2026 · 7:58 PM CST)

Hosting-only GitHub Pages push of the cleared `index.html` (md5 `1f7f6446bf448c2d522dd489028b0ff2`) via `push_files` to `Soulofmico/venneysports` `main`. Commit [`f5366667b0b33a02fec2813cfa1a2f21117d6a55`](https://github.com/Soulofmico/venneysports/commit/f5366667b0b33a02fec2813cfa1a2f21117d6a55). Docs follow in a second commit. `TERMS_VERSION` stays `2026-12-03`. No Firebase, functions, or rules changes. CNAME was left in place. Rollback HTML: v22.8.54 commit [`5c42115`](https://github.com/Soulofmico/venneysports/commit/5c421153a4cf0faaf9d2b1c8518713f6ac32432f) (md5 `c75aa806f8b013b412055de354941c0b`), and the earlier cleared candidate copy `/workspace/outbox/sec_review/cleared_builds/v22_8_55_77084b18.html` (md5 `77084b18363f1d771d9a10d31ee9bd92`).



## Live-odds refresh on the game page (t1063u / t1065u)

Shipped in this live build. Hosting-only. `TERMS_VERSION` stays `2026-12-03`. No new network hosts. No Firebase, functions, or rules changes. The 10-minute Odds API proxy cache (Firestore `odds_cache/{id}` in `functions/oddsProxyLogic.js`, TTL `cacheTtlMs` 10 minutes in `oddsProxyCore.js`) is already shared across all users and Cloud Function instances: a fresh cache is served without an upstream call and without reserving daily-budget credits.

What it does:

- Opening a live game page (sportsbook detail or ESPN game page) or the Live tab, when that league has a game in progress and the local 10-minute cache is stale, fetches that league once through the existing proxy (`h2h,spreads,totals` in region `us`, 3 credits). At most one auto-fetch per open per league. If a request is already in flight, a second auto-fetch is skipped. Failures stay quiet and keep the cached snapshot.
- A **Refresh live odds** button is on the game-page odds card (not on Odds-list cards). Same behavior as the Odds-page button: 60-second refusal with "Live odds were refreshed less than a minute ago. No credits used.", otherwise a forced refresh and "Live odds updated (3 credits)." English and Spanish.
- While that live game page or the Live tab stays open and visible, odds refresh every 10 minutes (one timer, no stacking). The interval is `max(ODDS_TTL, 10 minutes)` so it never undershoots the proxy cache. Hiding the tab or leaving the page stops the timer; coming back re-arms it and fetches only if the cache is stale.
- Banner wording, when the line is still pregame: "Last pregame line, saved at {time}. Scores are live; tap Refresh for current odds." After a refresh, if books still have not posted in-play lines (`last_update` at or before tip-off): "Sportsbooks haven't posted live lines for this game yet · as of {time}." The ● Live line badge is unchanged: fetch in the last 3 minutes, books updated after kickoff, and not offline. If books did post in-play lines but the fetch is older than 3 minutes, the banner says "Last line, saved at {time}..." so it is not called a pregame line.

Credit math (3 credits per league upstream call):

- Per league per hour with someone watching: 6 windows × 3 = **18 credits/hour**.
- Per league per day if it stayed live and visible 24 hours: **432 credits**. A typical NBA evening (6–8 hours) is about **108–144 credits** for NBA alone. Four live leagues for 8 hours: **576 credits**, vs the proxy daily budget of 3,300.
- Because the proxy cache is shared, **N concurrent users on the same league still cost about 18 credits/hour, not N × 18**. A rare race of two function instances missing the cache at the same instant could double-spend once (6 credits instead of 3).

Screenshots (375px, mocked proxy, 0 real credits) are under `screenshots/v22_8_55_odds_*`. Tests: `v22_8_55_live_odds_refresh_test.js` (30/30) and the i18n key check.

## Security follow-ups (I1–I5, I8) and VEN-117 college logos

Folded into this same candidate on top of `4e49ce8a` and shipped live. `TERMS_VERSION` stays `2026-12-03`. No new network hosts. No Firebase, functions, or rules changes. Skip-flag rebuild; scores and injuries snapshots unchanged (`5e327ff9…`, `a811af7a…`).

- **I1** — Injury season-stat fetches use `irPool` with `IR_STAT_CONCURRENCY = 5` instead of an uncapped `Promise.all`.
- **I2** — Season, athlete id, and team id in ESPN injury overview and depth-chart URLs are passed through `encodeURIComponent`.
- **I3** — `irOpen` and per-game open maps are `Object.create(null)`. Expand-panel ids are `ir_x_{sanitizedGid}_{index}` (no spaces or markup).
- **I4** — `irLoad` skips null or non-object entries in `sum.injuries` and in each team's injury list; `athlete` must be an object.
- **I5** — `IR_ST` no longer treats "workout" as Out (dropped the unanchored `/out/`) or day-to-day (word-boundary `/day/`). `irHead` refresh onclick uses `escJs`. `irLogoUrl` allows only `https://a.espncdn.com/i/teamlogos/…` and safe relative paths such as `ncaa/500/278.png`.
- **I8** — Weather league cache `vs_wx_lg_v1` is pruned on read and write: drop entries older than 7 days, cap at 16 newest keys.
- **VEN-117** — Cause: `logoHtml` / `VSLogo.matchNcaa` required location+nickname ("Fresno State Bulldogs"). Odds, scores, and short names like "Fresno State" or "Fresno St" missed ESPN id 278, even though `https://a.espncdn.com/i/teamlogos/ncaa/500/278.png` is a valid 500×500 logo (HTTP 200). The ESPN game page (`trLogo`) only used `team[3]` from the scoreboard logo href; when ESPN omitted that path, it did not look up the logo by name or team id. Fix: unique exact location/short match in `matchNcaa`; `VSLogo.teamUrl` falls back name → ESPN id; `trLogo`, trends packing, and `gdFromOdds` use it. Schools with no logo in `logo_data` (scores snapshot: Mitchell Mariners, Mission Patriots, North Central (MN) Rams; plus 13 other tiny schools in the Odds API participants list, including Occidental Tigers) render a generic initials badge, not an empty slot. All 138 NCAAF and 154 NCAAB names in `snapshot_full.json` already resolved; the location-only fix covers "Fresno State" and other "X State" short names. Test: `v22_8_55_college_logo_test.js`.

Tests added or extended: `v22_8_55_injury_security_test.js`, `v22_8_55_college_logo_test.js`, I8 cases in `v22_8_55_weather_unit_test.js`. Wired into `run_suites_v22_8_55.sh`.

## What changed (owner request t1051u)

On the game page of an **NFL or college football** game (open it from Trends or Odds), two new cards sit above the injury report:

### 1. Game-day weather

- Temperature, feels-like, wind speed (and gusts when notably higher), chance of rain or snow, and the conditions (Clear, Overcast, Rain, Snow, ...) at kickoff, plus a line for the first 3 hours (temp range, top wind, expected precipitation). Chips mark Cold, Hot, Windy, Wet.
- Final games say "At kickoff" and show the precipitation amount instead of a chance.
- A game more than 15 days away shows "The forecast shows up about two weeks before the game."
- Fixed domes (Superdome, Ford Field, U.S. Bank, Allegiant, and college domes such as the JMA Wireless Dome and Fargodome): **nothing is shown**. Retractable roofs (AT&T, Mercedes-Benz, Lucas Oil, NRG, State Farm): shown with "This stadium has a retractable roof. The roof may be closed, so outdoor weather may not apply." If the weather service is down or the venue is unknown, the card hides itself.

### 2. "How the teams have played in these conditions"

After owner feedback (pt1056u), this block is written in plain sentences for regular people, not as a table first.

- For each team: every **finished outdoor game this season** (regular season + postseason, before this game), matched to the weather at that game's kickoff.
- The lead is keyed to **today's forecast**: rain or snow, the cold, the wind, or the heat. If several flags apply, games that match all of them are preferred; if none do, the first flag that has games is used. If the forecast is mild (or missing), outdoor games are used.
- First line: "{team}, last time in {cond} ({date} at {place}): Won/Lost/Tied {pf}-{pa}." Example from live data, Jacksonville at Chicago, Dec 6: "Jacksonville Jaguars, last time in rain or snow (Nov 5 at Baltimore): Won 33-10."
- Second line: "This season, in {n} games like today's weather: won {w}, lost {l}, averaged {pf} points scored and {pa} allowed." One game uses the singular "This season, in 1 game like today's weather…". Ties are named when they happened. (The earlier "like this this season" wording was fixed so "this" is not repeated.)
- Under 3 games gets a yellow "small sample" label. Zero games in that condition says "No games like today's weather yet this season" (never a 0-0 or invented number). A team with no finished outdoor weather at all still says "No finished outdoor games with weather data yet this season."
- The previous detailed table (All outdoor games, Cold, Rain or snow, Windy, Hot, with W-L, averages, counts, and "Like today" tags) is behind a **See all conditions** expander, collapsed by default. A game can still count in several rows.
- "Left out: N indoor, retractable-roof or unlocated games" says how many finished games were skipped.
- Footer and Open-Meteo credit are unchanged: "Informational only, not betting advice ..."

## Security-review follow-up (W1, W3, W4)

Applied in this rebuild; still not deployed.

### W1 — Privacy Policy line (EN and ES)

Added to section "5. Third-party services" in `src/legal.html` and `src/legal-es.html`, immediately after the ESPN line. The in-app Privacy Policy is built from those files (`<!--LEGAL-->` in `src/shell.html` via `src/build.py`). No other legal pages were edited. `TERMS_VERSION` was not changed.

English:

> **Open-Meteo** (api.open-meteo.com, archive-api.open-meteo.com, and geocoding-api.open-meteo.com) supplies the weather forecast and past-game weather shown on NFL and college football game pages. Your device sends it a stadium's location (or a US city name) and a game time, not your own location.

Spanish:

> **Open-Meteo** (api.open-meteo.com, archive-api.open-meteo.com y geocoding-api.open-meteo.com) proporciona el pronóstico del clima y el clima de juegos pasados que se muestran en las páginas de juegos de la NFL y del fútbol americano universitario. Tu dispositivo le envía la ubicación de un estadio (o el nombre de una ciudad de EE. UU.) y la hora de un juego, no tu propia ubicación.

### W3 — request fan-out cap

Open-Meteo (forecast, archive, and geocoding) requests are now limited:

- At most **3** in flight at once (a global queue, not 4+4 for two teams).
- At most **36** Open-Meteo HTTP requests per game-page open (cache hits and in-flight duplicates do not count). Leftover past games are left out of the research block, never filled in with invented numbers.
- At most **20** past games looked up per team (the most recent ones).
- Geocode results stay cached in `localStorage` (`vs_wx_v1`) and identical in-flight lookups share one request (two teams in the same city do not fire twice).
- Forecast and past-weather lookups for the same place and hour are also de-duplicated.
- On HTTP 429: one retry after `Retry-After` (or 2 seconds), wait capped at 8 seconds. A second 429 stops further Open-Meteo calls for that page. Archive does not fall through to the forecast API after a 429. ESPN schedule requests are not counted in this cap.

### W4 — credit on the research block

The research block footer now starts with the same "Weather data by Open-Meteo.com" credit link as the weather card (`rel="noopener noreferrer"`), then the existing informational / not-betting-advice line.

## Where the data comes from (all real, nothing estimated)


| Need | Source | Browser-safe? |
|---|---|---|
| Venue (name, city, state, ESPN indoor flag) of the game | ESPN scoreboard `competitions[0].venue` (already loaded by the game page) | yes (already used) |
| Past games, scores, venues | ESPN team schedule `teams/{id}/schedule?season=YYYY&seasontype=2` and `3` | yes (CORS `*`) |
| Forecast / conditions at kickoff | Open-Meteo forecast API `api.open-meteo.com/v1/forecast` (hourly, F, mph, inches, GMT) | yes (CORS `*`, verified) |
| Weather at past games | Open-Meteo archive API `archive-api.open-meteo.com/v1/archive` (falls back to the forecast API's recent days when the archive has not caught up yet) | yes (CORS `*`, verified) |
| Stadium location, roof type | Static table of 32 NFL stadiums + 8 international NFL venues in `src/weather.js` (roof: open / fixed dome / retractable; coordinates checked against Open-Meteo city centres, all within 15 km). Source script: `build-notes/nfl_stadiums.py` | n/a (static) |
| College stadium location | Open-Meteo geocoding `geocoding-api.open-meteo.com/v1/search` by ESPN venue **city + state** (US only, state must match, biggest city wins). Cached forever | yes (CORS `*`, verified) |

**College coverage check** (`build-notes/college_venue_coverage.py`, all FBS venues on this season's ESPN scoreboards, Aug 29 to Dec 6): 151 venues, 149 located by city (the 2 misses are Aviva Stadium Dublin and Wembley; Wembley is in the NFL table, Aviva is "not shown"). City-centre coordinates are within a few miles of the stadium, so the weather is the city's weather, not the exact field. ESPN flags 8 venues as indoor (AT&T, Alamodome, Allegiant, Fargodome, Ford Field, JMA Wireless Dome, Lucas Oil, Mercedes-Benz). College domes in past games are recognised by the stadium name (`dome`, `kibbie`, `tropicana field`, ...) and the NFL table; an unusual college dome that ESPN does not flag and whose name has none of those words would be counted as outdoor.

**CORS check from the real origin:** `scripts/wx_live_probe.js` serves the built page at `https://venneysports.com/` (route interception) and lets ESPN + Open-Meteo through over the real network, so Chrome enforces real CORS from that origin. Result: forecast, archive and geocoding all load, zero blocked requests, zero page errors, on 7 real upcoming NFL and college games (Dec 5 and Dec 6). curl also shows `access-control-allow-origin: *` on all three Open-Meteo hosts and on the ESPN schedule endpoint.

**Independent cross-check:** `build-notes/crosscheck_history.py` re-computes a team's history in Python (own stadium lookup, own thresholds). For JAX (id 30) before Dec 6: Python gave 11 games, 8-3, scored 29.5 allowed 17.0, rain 2-0 (37.5 / 8.5), no cold/windy/hot games; the in-app card showed exactly the same.

## Caching and request volume

- Forecast: kept in `localStorage` key `vs_wx_v1` for 30 minutes (6 hours for a finished game). Past-game weather and college city coordinates never change, so they are kept for good (capped at 400 / 300 entries; the whole key stays well under 100 KB).
- First open of a game page: 1 forecast request + up to about 20 past-game requests (4 at a time) + a few geocoding requests for college. Re-opening, or reloading the app, makes 0 new requests (tested). Open-Meteo's free limit is 600 per minute and 10,000 per day per IP, far above this.
- `vs_wx_v1` holds only weather numbers and city coordinates (no account data, nothing synced, no new Firestore field).

## Network / CSP changes (for the security bot)

- The app has **no Content-Security-Policy** (no meta tag, GitHub Pages sends none), so there is no `connect-src` to edit. New browser `fetch` GET requests (no headers, no cookies, no body, no preflight) go to:
  - `https://api.open-meteo.com/v1/forecast`
  - `https://archive-api.open-meteo.com/v1/archive`
  - `https://geocoding-api.open-meteo.com/v1/search`
  - plus the existing ESPN hosts `site.web.api.espn.com` (team schedule, game summary, athlete overview) and `sports.core.api.espn.com` (already used for odds and depth charts; now also closing totals and NFL player statistics). No new hosts.
- If a CSP is ever added, `connect-src` must include those three Open-Meteo hosts.
- No new script, font, image or iframe. One new visible link: `https://open-meteo.com/` (credit, `rel="noopener noreferrer"`).
- What leaves the device: a stadium's lat/long (or a US city name) and a date. Never the user's location, account, or IDs.

## Before this can ship (remaining)

1. **Open-Meteo's free API is for non-commercial use** (CC BY 4.0 data, credit link shown on both cards). Fine for the free beta; if Premium/Stripe goes live, a paid Open-Meteo plan is needed (history uses their Historical API, Professional plan). The hosts live in one `API` constant at the top of `src/weather.js`.
2. `VEN-106` lawyer review of the legal pages is still open (the new Open-Meteo line is in the Privacy Policy now).

## Files

Changed or added in `/workspace/vs-v55`:

- `src/weather.js`: venue/roof table and lookup, geocoding, Open-Meteo calls, cache, window math, history buckets, the two cards, the W3 cap / 429 handling and W4 shared credit helper, plus the plain-language last-game sentences, focus-condition picker, collapsed "See all conditions" expander, league scoring / closing totals / two-team passing, neutral-site wording, and natural multi-flag condition phrases. Hooks the game page by wrapping `renderGameDetail`; wrapped in try/catch so weather can never break the page. All API text goes through `esc()`.
- `src/i18n-wx-en.js`, `src/i18n-wx-es.js`: weather strings (`wx.*`), including league, passing, lastOutdoors, neutral-site, and combined-condition keys.
- `src/i18n-ir-en.js`, `src/i18n-ir-es.js`: injury-report strings (`ir.*`), included from `src/build.py`.
- `src/app14.js`: injury report tabs, severity sort, expander, NFL/NHL/NBA averages.
- `src/shell.html`: CSS for `.wx-*` and the injury tabs / expander (`.ir-tabs`, `.ir-exp`).
- `src/legal.html`, `src/legal-es.html`: W1 Open-Meteo third-party line after ESPN.
- `src/shell.html`: CSS for the cards (`.wx-*`, reuses `.gd-card`, `.gd-h`, `.gd-src`).
- `src/build.py`: version label `v22.8.55`, includes the new files, writes `v22_8_55.html`.
- `index.html`, `VenneySports.html`, `v22_8_55.html`: rebuilt (current md5 `77084b18363f1d771d9a10d31ee9bd92`).
- `CHANGELOG.md`, `changelog-work/gen.py` (+ regenerated `changelog-work/changelog.html`): v22.8.55 candidate entry, including the W1/W3/W4 follow-up. The PDF in `docs/` was not regenerated.
- `docs/v22_8_55_NOTES.md` (this file), `docs/LEGAL_TEXT_PROPOSED_v22_8_55.md` (now marked applied; TERMS_VERSION not bumped).
- `build-notes/` (kept name on purpose, not wiped on box replacement): `nfl_stadiums.py`, `college_venue_coverage.py`, `crosscheck_history.py`.
- `scripts/wx_live_probe.js`: real-network CORS probe. `scripts/wx_live_research_shots.js`: 375px EN/ES live shots of the research block for one NFL and one college game.
- `screenshots/`: 375px images (listed below).

Tests in `/workspace/vs-test` (new): `v22_8_55_weather_unit_test.js`, `v22_8_55_weather_browser_test.js`, `run_suites_v22_8_55.sh`; the v22.8.53 and v22.8.54 suites were copied to `v22_8_55_*` pointing at this tree (the i18n key test now also covers the catalogs and 5 `wx.*` keys).

## Tests (local, no deploy)

- `v22_8_55_weather_unit_test.js` **108/108** (was 94, then 103 after league helpers, then 108 after L2/L3): venue/roof rules for all 32 NFL stadiums and domes, thresholds (40/85/15 mph/0.05 in edges), window maths and null handling, W-L-T and averages, last-game metadata, focus-condition fallback and intersection, plain last-game / season sentences, collapsed expander still holding the full table, small-sample and "no games like today's weather yet this season" wording (no invented scores), escaping of hostile text, EN/ES key and `{placeholder}` parity, source hygiene (only ESPN + Open-Meteo hosts, no eval, no Firebase), build output. Also W1 exact legal lines and an un-bumped TERMS_VERSION; W3 geocode in-flight dedupe and persistent cache, a concurrency cap of 3, a per-page cap (leftovers get `om-cap`, no invented numbers), 429 retried once then stop-on-second-429; W4 research-block credit.
- `v22_8_55_weather_browser_test.js` **47/47** (375px, mocked ESPN + Open-Meteo, EN and ES; 43 after wording, 47 after league + passing): exact lead sentences (JAX last time in rain or snow, Nov 22 at Orchard Park, Lost 14-21; season line "This season, in 2 games like today's weather: won 1, lost 1, averaged 17.0 / 19.0"), expander collapsed by default with the full table still inside, CHI has no invented record, dome hides both cards, retractable shows the note, NBA has none, college lead sentences (Tennessee last time in the wind at College Station, Won 22-7; Kentucky last time in rain or snow at Columbia, Lost 3-30), hostile venue text escaped, cache reuse, Open-Meteo 500 hides the weather card and shows "isn't available right now" (never a fake 0-0), no sideways scroll, no page errors. Spanish uses "la última vez" / "Ver todas las condiciones" with no English fallback. Concurrent Open-Meteo requests stay at or under 3, session total under the 36 cap.
- `v22_8_55_injury_test.js` **45/45** (was 32; added collapsed-by-default chevrons, 36px target, click + Enter expand, EN/ES aria-labels) (375px, mocked ESPN): Away/Home tabs and counts, one team at a time, severity sort, NFL QB/WR per-game averages (no fake 0 rec yards on a QB, no invented kicker yards), expand shows comment + last updated, NHL skater per-game G/A/P/SOG/+/- and goalie SV%/GAA, empty state "No reported injuries.", college unsupported, NBA averages still work, EN and ES, no sideways scroll, no new hosts.
- `v22_8_55_i18n_keys_test.js` **25/25** (EN/ES parity, including `ir.*`).
- - Existing suites ported to v55, re-run after this rebuild: i18n keys 17/17, profile sign-in banner 30/30, consent wording 18/18, favorites welcome 12/12, keep signed in 17/17, auth stall 13/13, proxy route 6/6, notice 28/28, review fixes 35/35, security 47/47, odds proxy 46/46, reviews 114/114, audit 38/38, placeholder 20/20, group access 31/31, functions security 16/16, beta founding 12/12. Invite was not re-run this pass (it temporarily flips `VS_INVITE_ONLY` and rebuilds with `--skip-*`, which would change this candidate's md5).
- Three v22.8.53-era suites fail the same way on the **live v22.8.54 tree** (checked by pointing them at it), so they are stale expectations, not v55 regressions: `consent_test` (7 failures about the old long privacy notice; v55 shows the same 7), `trial_test` (an old click is blocked by the 21+ screen), `features_test` (needs a file `/workspace/outbox/FIRESTORE_RULES_v47_r4_PASTE_THIS.txt` that no longer exists).
- The 14 oldest suites in `run_suites_v22_8_53.sh` (v22.8.30 to v22.8.39) test the frozen `/workspace/vs-notif` tree, not this one, so they were not re-run.

## Screenshots (375 px, `/workspace/vs-v55/screenshots/`)

- Mocked 375px (browser suite): `v22_8_55_gamepage_en_375.png`, `v22_8_55_gamepage_es_375.png`, `v22_8_55_weather_card_en_375.png`, `v22_8_55_weather_card_es_375.png`, `v22_8_55_research_card_en_375.png`, `v22_8_55_research_card_es_375.png`, `v22_8_55_research_college_en_375.png`.
- Real live data (real Open-Meteo/ESPN, Thu Dec 3, 2026, America/Chicago): JAX @ CHI at Soldier Field (rain, 48°F, 92% chance) and SDSU @ Boise State (cold, 38°F):
  - `v22_8_55_live_NFL_CHI_research_en_375.png`, `v22_8_55_live_NFL_CHI_research_es_375.png`, `v22_8_55_live_NFL_CHI_weather_en_375.png`, `v22_8_55_live_NFL_CHI_weather_es_375.png`
  - `v22_8_55_live_NCAAF_BOIS_research_en_375.png`, `v22_8_55_live_NCAAF_BOIS_research_es_375.png`, `v22_8_55_live_NCAAF_BOIS_weather_en_375.png`, `v22_8_55_live_NCAAF_BOIS_weather_es_375.png`
- Earlier live page shots (weather-card era, still in the folder): `v22_8_55_NFL_DEN_en_375.png`, `v22_8_55_NFL_CHI_en_375.png`, `v22_8_55_NFL_CHI_es_375.png`, `v22_8_55_NCAAF_n0_en_375.png`, `v22_8_55_NCAAF_n2_en_375.png`, `v22_8_55_NCAAF_n3_en_375.png`.
- Stage (a) wording (frozen): `v22_8_55_wording_NFL_CHI_research_en_375.png`, `v22_8_55_wording_NFL_CHI_research_es_375.png`.
- Stage (b) league + passing (frozen, live data, Thu Dec 3, 2026, America/Chicago): `v22_8_55_league_NFL_CHI_research_{en,es}_375.png`, `v22_8_55_league_NCAAF_BOIS_research_{en,es}_375.png`.
- Injury chevrons, collapsed and expanded (mocked 375px, t1062u): `v22_8_55_injury_NFL_tabs_{en,es}_375.png` (collapsed), `v22_8_55_injury_NFL_expanded_{en,es}_375.png`, `v22_8_55_injury_NHL_{en,es}_375.png` (collapsed), `v22_8_55_injury_NHL_expanded_{en,es}_375.png`, plus `v22_8_55_injury_NFL_home_en_375.png`, `v22_8_55_injury_NHL_goalie_en_375.png`, `v22_8_55_injury_empty_en_375.png`.
- Stage (c) injury report (mocked 375px): `v22_8_55_injury_NFL_tabs_en_375.png`, `v22_8_55_injury_NFL_tabs_es_375.png`, `v22_8_55_injury_NFL_home_en_375.png`, `v22_8_55_injury_NHL_goalie_en_375.png`, `v22_8_55_injury_NHL_es_375.png`, `v22_8_55_injury_empty_en_375.png`.



## Stage (a) — wording fix (t1057u)

The season line no longer repeats "this". English is "This season, in {n} games like today's weather: won {w}, lost {l}, averaged {pf} points scored and {pa} allowed." (singular: "This season, in 1 game like today's weather: …"). Spanish: "Esta temporada, en {n} juegos con clima como el de hoy: …". The lead and the zero-games line were cleaned the same way. Frozen wording-stage screenshots: `v22_8_55_wording_NFL_CHI_research_en_375.png` and `_es_375.png`.

## Stage (b) — league Over/Under + passing (t1058u)

On the research card, after the two team stories:

- **Around the league:** this season's finished outdoor games for the same league (NFL or NCAAF) and the same focus condition, average combined points vs all outdoor games. Example from live JAX @ CHI (Thu Dec 3, 2026, America/Chicago): "Games in rain or snow this season averaged 34.3 total points vs 44.1 in all outdoor games: scoring tends to run lower." Sample size and a "weather is still gathering" note when not every outdoor game has weather yet (Open-Meteo leftover budget after the two team histories; 6-hour scoreboard cache).
- **Closing totals:** "went over / went under / pushed" is shown only when an ESPN closing total exists (`sports.core.api.espn.com`, already used by `trends.js`). Prefer `close.total.alternateDisplayValue`, else `overUnder`. Never invented. Live CHI example: "Of 6 games with an ESPN closing total, 3 went over and 3 went under."
- **Passing in this weather:** ESPN box-score `netPassingYards` for **these two teams only** (cap 12), not a league-wide passing average (that is not cheap). A note says so. Uses the same focus-condition fallback as the team stories (`focusRows`). Live CHI: Jaguars 213 yards in 2 games, Bears 163 in 1 game.
- Caps added: `maxOdds` 24, `maxBox` 12, `lgSmall` 8. Team histories still run first so they keep Open-Meteo budget.
- Frozen stage-(b) screenshots: `v22_8_55_league_NFL_CHI_research_{en,es}_375.png`, `v22_8_55_league_NCAAF_BOIS_research_{en,es}_375.png`.

## Stage (c) — injury report depth, team switch, NFL/NHL averages (t1059u / t1060u)

The game-page injury report now shows **one team at a time**, with Away / Home tabs (logo, abbreviation, and count, e.g. "JAX (4)"). Default is the away team when they have listed players.

Each player row is compact (status, name, position, jersey, and key season averages). **Tap "More details"** to expand: body part / injury type, estimated return, comment, practice status, and last updated — **only when the ESPN feed actually has those fields**. Practice and comment are not in the usual summary injury JSON; when they are absent, nothing is invented. Last updated comes from `injury.date` (shown in America/Chicago).

Players are sorted by severity: Out / IR / Suspended, then Doubtful, Questionable, Day-to-day (DTD), then Probable. Starters still sort slightly ahead within a status. Empty teams say **"No reported injuries."**

**Season averages** (real ESPN numbers only; if a lookup 404s or has no games, the compact row stays blank and the expander can say "Season averages are not available."):

| League | Source (existing hosts only) | What is shown | What is not |
|---|---|---|---|
| NBA / WNBA | `site.web.api.espn.com` common/v3 `athletes/{id}/overview` (already used) | min, pts, reb, ast, and stl+blk when the combined average is 1.5+ | nothing invented if the overview has no games |
| NFL | `sports.core.api.espn.com` `seasons/{year}/types/2/athletes/{id}/statistics/0` (same host as depth charts) | By position: QB pass yds/g and pass TD/g (plus rush when they have rush yards); RB rush yds/g and rush TD/g (plus rec when they have receptions); WR/TE rec yds/g and rec TD/g (plus rush when present). Other positions only show a line if they actually have those yards. | No games-played on the overview (totals only), so overview is not used. College football still has no ESPN injury report. Defensive stats (tackles, sacks) are not on the compact line. 0 rec yards for a QB are omitted, not shown as 0.0. Regular season (`types/2`) only. |
| NHL | same overview host as basketball | Skaters: goals, assists, points, shots, and plus/minus **per game** (season +/- total is added in the expander). Goalies: save percentage and GAA. | If the overview has no games, nothing is shown. Skater TOI and special-teams splits are not on the compact line. |
| Other leagues (MLB, soccer, college) | unchanged | MLB/soccer still get role/impact from depth charts when that feature is on. College: ESPN still does not publish injury reports. | No new stat lines for MLB or soccer in this pass. |

No new hosts. English and Spanish (new catalogs `src/i18n-ir-en.js`, `src/i18n-ir-es.js`).

## Security-review polish (L2, L3; folded into the stage (c) build)

From the review of `d988fad1` (non-blocking):

- **L2 — neutral-site games:** ESPN's `neutralSite` flag is stored on each finished game. Bowls, title games, and international games use "vs {opp} in {city}" (or "vs {opp}" if the city is missing), never "at home vs X" and never only "at {city}". Regular home/away wording is unchanged.
- **L3 — natural condition wording:** a mild day now says "last time outdoors", not "last time in outdoor weather". Two or more flags read as weather, e.g. "rainy or snowy and cold weather" or "cold, rainy or snowy and windy weather", not "rain or snow and the cold". Single flags stay "the cold", "rain or snow", "the wind", "the heat".
- **Unused CORE constant:** that finding applied to `d988fad1`, before stage (b). `CORE` / `sports.core.api.espn.com` is now used for ESPN closing totals (and, in stage (c), NFL player statistics). It was **not** removed.

`TERMS_VERSION` is still `2026-12-03`.

## Injury report chevrons (t1062u)

Compact player rows are unchanged (status, name, position, jersey, role/impact, and the short season-average line). Each player now has a 36px pull-down chevron (`▾` / `▴`) on the same line as the name, collapsed by default. Tapping it (or pressing Enter/Space when focused) reveals the extra details: injury / body part, estimated return, comment, practice status, last updated, and any fuller season averages (for example NHL season +/-) that do not already sit on the compact line. The control is a real `<button type="button">` with `aria-expanded`, `aria-controls`, and an English or Spanish aria-label ("More details for {name}" / "Hide details for {name}"). `esc()` is used on names and free text. No new hosts.


## Limitations

- College weather is for the venue's **city**, not the exact stadium. International college venues (e.g. Dublin) are "not shown". An unrecognised college dome would be treated as outdoor in past games.
- "Weather at kickoff" is model data (forecast for upcoming games, reanalysis for past games), not a sensor at the stadium. Wind is the 10 m wind; the "windy" row uses the average over the first 3 hours.
- Past games use the kickoff hour plus 2 hours; delays are not known. Games in retractable stadiums are left out of history because the roof state is unknown.
- Only this season's finished games are used (so early in the season, or for a team on a short schedule, samples are small; they are labeled).
- Weather and research appear on the game page only (not on the Trends list or the Odds quick-detail), and only for NFL and NCAAF.
- Not on the shipping path yet: the Open-Meteo commercial-use decision (above). The Privacy Policy line is in this candidate.
