Scoring amendment (September 29, 2026): use micks-110-v2-2026-09-29 in candidate-scoring-and-writeup-standard.md. It supersedes legacy daily factor allocations; retain source scans, sport gates, modes and release thresholds.

User-directed method restoration (September 18, 2026): research-readiness.md controls. Use the established sources, scans, guides and 110-point handicap. No new standalone win-probability, numerical EV or model-validation prerequisite for daily picks.

# Standard command: Run Micks Picks for today's slate

Effective: 2026-09-18. Permanent, user-requested workflow.

The command **“run micks picks for today's slate”** (including capitalization, apostrophe and minor wording variants) means execute this entire workflow. It is an on-demand research command, not a recurring task and not a claim that monitoring is running.

## Start with the current state

1. Resolve the slate date in America/New_York unless Darren supplies a different date. Timestamp research and prices. Exclude completed games from pregame recommendations; label future-day positions separately.
2. Load `framework.md/.json`, `candidate-scoring-and-writeup-standard.md`, `source-registry.md`, `reference-guide-inventory.md`, `market-intelligence-layer.md/.json`, applicable sport modules, `progressive-knowledge.md/.json`, and recent recorded releases/results. Read the Market AI Replica, Futures Lab, Favorite Inflation, and active adjustment modules where applicable. Recover missing modules from the other Micks repository instead of silently omitting them.
3. Preserve the user's mode settings. NFL is in standard mode; Recovery Mode+ remains active for non-NFL daily candidates. Do not re-enable NFL recovery mode or disable another sport's mode without instruction.
4. Audit what was actually released, what was actually bet, and what was only watched. A screenshot of available odds is not a wager receipt. A missed price is not a loss, win, or push in the betting ledger.

## Late-season NFL: playoff stakes and lineup incentives

Before locking an NFL side, total, prop, or teaser leg, check that week's official NFL clinching scenarios and current standings for both teams. Record each team's status: can clinch its division, can clinch a playoff berth, seeding only, already clinched, facing elimination, already eliminated, or no verified scenario. Write out the exact win/tie and outside-game conditions, and timestamp what is known before kickoff. An excluded game can affect a permitted matchup's scenario without becoming a pick.

Translate each material scenario into a plausible football effect (starter workload, late-game decisions, urgency or rest) and a countercase. Recheck linked games that finish before kickoff. Use incentives as context within the existing matchup, personnel and situation factors; do not assign an automatic point bonus, assume a motivated team will cover, or retroactively revise a posted line. Flag copies of the same incentive-sensitive matchup across teaser tickets, including opposing sides and a total tied to the same game script.

## Inventory and research every applicable lane

Build a dated sport/event inventory before selecting picks. Include MLB, NFL, college football/basketball, NBA/WNBA, NHL, soccer, tennis, golf, motorsports, CFL/UFL, UFC/DWCS/boxing and other markets actually on the available board. Classify each lane as active, no scheduled event, already started/closed, or coverage unavailable. An empty or failed API is not proof of no events; cross-check a league source when needed. Never claim worldwide completeness from a limited league list.

Address Master Picks, Props Lab, first-half/first-five/team-total and other derivatives, NRFI/YRFI, Futures Lab, Lotto Parlays, Longshots, watch/live-only candidates, passes and Pick of the Day. Empty sections are valid outputs.

Use the cumulative source registry, including:

- VSiN main, current analysis, models/ratings, Circa sheets, opening/current prices, ticket/handle splits, props, F5, first-inning tools and JOLT/VOLT where applicable.
- All four required Doc's URLs: main/free picks, statistics, videos and AI-v3. Also check the three legacy free-pick listing pages. Record the actual selection; titles and marketing claims earn no confirmation.
- Action Network, Covers, TeamRankings, StatMuse and the applicable Sports Reference sites.
- Primary league/team injury, lineup, roster, starter, goalie, rotation and game-status evidence; current beat reporting when material.
- MLB: Savant, FanGraphs, pitcher command/velocity/whiffs, opponent contact/K profile, probable and confirmed starters, batting orders, last two days of individual relief usage (three where obtainable), availability uncertainty, umpire assignment/profile, park/weather/roof, pitch count and leash.
- Basketball: minutes, usage, role, pace, efficiency, travel/rest, injury timing, expansion-team volatility and recent cover margins.
- Football: QB/OL health, pace/pass rate, pressure, efficiency, explosive plays, role/opportunity and weather. NFL adds the mandatory guide reconciliation below.
- Soccer: xG, starting XI/goalkeeper, fixture congestion and exact market/settlement; tennis: surface, hold/break, fatigue and match status; combat: active bout and weigh-in confirmation; motorsports: entry, practice/qualifying, starting position and race status.

Log source URL/file, event date, publication/as-of time if available, retrieval time, observed facts and status: CURRENT, STALE, INACCESSIBLE, NOT APPLICABLE or SUPPORTING ONLY. A successful HTTP response, blank interactive table or subscription heading is not verified data. Try a lawful accessible alternative for a material gap; never bypass access controls. Distinguish source coverage from candidate verification and disclose unresolved gaps.

## Cross-reference all applicable guides and systems

Find originals using `reference-guide-inventory.md`, including the persistent Reference Guides folder. Read relevant pages, not just a prior summary. Inventory newly supplied guides and preserve dated provenance. Mark guides unrelated to the day's sport NOT APPLICABLE; do not fabricate a baseball or college guide because only NFL publications were supplied.

For every NFL candidate from Week 2 onward, produce the Guide/System Reconciliation Table and Fantasy Projection Delta Board in `nfl-post-week1-reconciliation.md/.json`: VSiN guide prior, Fantasy Life magazine prior, current role/efficiency, current Fantasy Life weekly projection/utilization, current VSiN system/model, updated independent Micks projection, exact price and strongest contradiction. Compare like units and time horizons; annual targets are not a weekly target forecast. Apply the existing staged role-versus-efficiency weights. Current verified health/role overrides stale priors. Missing numeric inputs stay unknown.

For **every NBA candidate**, use `nba-2026-27-vsin-reference.md/.json`: applicable team preview pages (14-43), Makinen ratings (13), and futures/awards/incentives (4-12) where relevant. Complete `NBA Guide Check` before release, including each NBA parlay leg: guide premise/page, actual access basis, verified current roster/health/minutes/usage and market sources/time, freshness state, influence and strongest contradiction. No generic VSiN name-drop. Resolve guide-internal price/author differences explicitly. Current evidence overrides priors; missing reconciliation or unresolved material conflict means WATCH/BLOCKED. WNBA remains separate. Preserve scoring weights, modes and source-family deduplication. Include an NBA Guide Reconciliation Table and the candidate audit objects in dated run outputs.

Systems require an exact rule, sample period/size, market, price assumptions and plausible mechanism. Do not shop for a favorable historical trend. VSiN publications are one family; Fantasy Life publications are one family. Repeated reporting of one fact is one evidence path.

## Build and score the card

1. Complete the established source-and-scan handicap, cross-referencing guides and systems. Document matchup, game script and price judgment; no newly required standalone probability model or numerical EV. Attribute any outside projections.
2. Verify the matchup, player opportunity and failure paths. Compare alternative market expressions instead of automatically stacking a side, prop and parlay.
3. Check exact current prices and movement, then outside confirmation. Book/date/market/line/odds must match. Different articles' prices are not a verified opening-to-current series. Record benchmark prices separately from executable user-book quotes and from genuine closing prices.
4. Apply the current v2 110-point factors (35/20/15/10/10/10/10) using the evidence and documented handicapping judgment; score advantage, not research completeness. Do not equate the score with a win probability or impose new probability/calibration gates. Disclose material missing research; do not invent confirmation points or numerical forecasts.
5. Run Progressive Fade and Favorite Inflation: distinct SU versus ATS/run-line 5/10/20 windows, comparable line bands, margin versus closing expectations, rest/travel, current role changes and reset conditions. Missing closing data cannot establish or clear an alert.
6. Apply Market context v2 (reference context 5, verified movement/timing 3, ticket/handle 2) without double-counting. Ordinary line movement does not establish sharp action. Run the 100-point Market AI Replica in shadow only; it does not replace the official framework.
7. Apply Failure Score, sport caps, units, correlation and card limits. Non-NFL recovery releases require 82/110 and Failure Score 7/10. NFL follows the existing standard-mode gate. Futures use their separate 100-point model/EV/portfolio gates.
8. Recheck news and current price before release. Every release needs a justified Best Number, playable range and no-bet cutoff. For a blocked candidate, use “not established—no bet until regraded” instead of implying that a better price alone authorizes a bet.

## Event-time missing-information regrade — user direction September 29, 2026

For every remaining event with a verified start time on an on-demand Micks Picks slate, perform a dedicated pregame scan **45 minutes before the event**. Group games with the same start time, but preserve each distinct 45-minute checkpoint. When automation capacity is available, schedule the one-time checks for that day's verified start times. This is an event-specific regrade, not a blind reminder or a claim of continuous monitoring.

At each checkpoint, revisit every missing item from the candidate chart: current executable user-book price and market identity; Circa/VSiN reference and named handicapper positions; confirmed lineup, starter/goalie, injury, role/minutes or XI; bullpen, weather/roof, umpire and relevant sport-specific gates; authentic movement and splits. Update each 110-point factor, Failure Score, grade, best number, no-bet cutoff and units with timestamp. Use v2 evidence states: missing optional evidence is UNKNOWN with no invented points; unassessable core factors make the candidate UNGRADED, while mandatory missing confirmations separately block release. A late quote alone does not earn matchup or confirmation points. Report official release or explicit NO BET with additions, removals and changes. Preserve the earlier score for audit. Do not treat a sportsbook screenshot as a wager receipt.

If a start time changes, move the check to 45 minutes before the verified new start when possible. If the check cannot be scheduled or executed, disclose that promptly; do not imply monitoring is active. Exclude already-started games from pregame release.

## Required output every run

- Date/time, scope, source/guide coverage and material verification gaps.
- Scored candidate chart: sport, game, exact market and price, book, scoring version, each factor and rationale, score/grade and provisional/final/UNGRADED status, five Failure Score dimensions, missing evidence, release blockers, units, disposition and reasons.
- Official releases and total exposure, or explicit **NO BET**. No A-grade found when applicable. No forced Pick of the Day.
- Player-specific matchup analysis, expected winning game script, strongest failure path, price sensitivity and why a candidate is official/watch/pass. Use the tiered writeup lengths in the controlling scoring standard for releases; avoid filler on passes.
- First alternates and exact remaining verification/price requirements, added/removed picks and explanations.
- Explicit disposition for props, derivatives, NRFI/YRFI, futures, parlays and longshots. Keep future cards and TBD-unit tickets distinct from today's executable exposure.
- Dated report, source audit and machine-readable candidate record in `micks-framework/runs/YYYY-MM-DD/`. Produce section import payloads plus a complete payload using existing schemas; only official, approved releases belong in active import records.

Publishing to a website follows existing session authorization and the live endpoint validation workflow. The standard command itself does not mean a bet was placed or an alert was scheduled. A report-only run must not silently replace the active website card.

## Progressive knowledge after each run

Use `progressive-knowledge.md/.json`. Freeze release odds, units, grade and reasoning. Append verified results/CLV and classify process errors separately from ordinary variance. Review 20/50/100 official plays by sport, market, grade and timing; report actual sample counts and missing data. Prefer prospective shadow evaluation before changing model weights. Never rewrite earlier grades, count an unplayed selection, increase stakes to recover losses, or make a permanent tactical rule from one result.


## Mandatory NBA prop matchup correction — November 5, 2026

For every NBA player prop, including each parlay leg and Spurs spreadsheet recommendation, load [opponent-adjusted prop analysis](nba-opponent-adjusted-props.md). This applies to both “Run Vegas Picks” and “Run Micks Picks”. Research opponent defense against the player's position/actual role and statistic, likely defenders, current injuries and rotation, projected minutes/opportunities and independent current statistical projections before choosing a prop. Then compare the exact line/odds and validate with spreadsheet distributions. Averages, hit rates and minutes-only arithmetic do not establish opponent-specific edge. Record source windows, projection assumptions, disagreements and missing core inputs; incomplete matchup/projection work remains WATCH/UNGRADED. Preserve current 110-point weights, consideration overrides, source-family rules and release modes. No retrospective upgrades or fabricated forecasts.
