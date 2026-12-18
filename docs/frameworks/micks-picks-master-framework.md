# Micks Picks Master Framework

_Last backed up: 2026-05-21_

## Core Model Purpose
Micks Picks is a sports betting analysis framework focused on identifying value, not simply predicting winners. The model grades picks by comparing true probability against sportsbook implied probability, then adjusting for matchup sustainability, injuries, market movement, variance, and exposure risk.

## Core Grading
- A+: rare premium edge only when the A+ gate clears.
- A: must clear the full A-grade gate; do not force A grades.
- B+: bridge between B and A when a candidate is strong but misses any A-grade gate requirement.
- B: lean or public/free pick unless prop/parlay exception applies.
- C: lean only, low exposure.
- Pass: no edge or bad number.

## A-Grade Hunt Mode
- Run an A-candidate search phase before final grading.
- Prioritize MLB pitcher K props, outs recorded, first 5 lines, team totals, lineup/weather/bullpen driven totals; WNBA injury/rotation spreads, pace totals, role-stable props; NBA role-stable props and rest/pace totals; NHL only after goalie confirmation.
- A requires 3 independent evidence paths, 5%+ edge versus implied probability or meaningful projection gap, price inside cutoff, confirmed role/news data as needed, no major unresolved source conflict, and a clear market misprice reason.
- A+ requires the A gate plus 7% to 10%+ edge or major stale-line/news mismatch, low number sensitivity, verified news, and strong price protection.
- Output an A-Candidate Queue with why each candidate passed or failed the gate.
- If no candidate passes, output `No A-grade found.`

## Post-June 8 Risk Adjustment
- Apply `micks-framework/current/post-june8-adjustments.json` and `micks-framework/current/post-june8-adjustments.md` during daily card generation.
- MLB full-game totals are risk-adjusted before grade assignment.
- Any MLB total in an extreme run environment is capped at B-/Watchlist unless at least 4 run-suppression confirmations exist.
- Extreme run environment includes Las Vegas Ballpark, minor-league or neutral-site hitter parks, heat/altitude carry boosts, total of 10.5 or higher, homer-prone starters, tired/bad bullpens, and market movement toward Over.
- Every official MLB total must include Park/Weather Risk, Blow-Up Risk, and whether volatility capped the grade.
- No parlay may include a fragile high-volatility MLB total.
- WNBA spread model gaps can upgrade to B+ at 4+ points with injury/rotation confirmation, and can enter the A-candidate queue at 5+ points with market support.
- Role-stable props and lineup-confirmed MLB hitter props can outrank volatile full-game totals when grades are similar.
- Do not lower A-grade standards; more A grades must come from deeper A-Hunt research, not artificial grade inflation.

## World Cup Path Leverage Mode
- Apply `micks-framework/current/world-cup-path-leverage.json` before grading World Cup futures, group winner markets, qualify/top-2 markets, and live group-position bets.
- Treat conditional Cup Win % by group finish as path leverage, not raw title probability.
- Prioritize group winner, top-2, qualify, and live group-position markets before outright futures.
- Track bracket collision risk for Spain Group H and Argentina Group J.
- Monitor Group I for France, Norway, and Senegal.
- Apply host-field adjustments for USA, Mexico, and Canada.
- Heavy friendly moneylines are capped unless independent price edge is proven.
- Do not create official soccer plays without sportsbook price, no-bet cutoff, market type, and path edge explanation.
- Required output sections: World Cup Path Watchlist, Group Winner Edge Board, Live Group-Position Triggers, Host-Field Adjustment Notes, Bracket Collision Alerts, and Do-Not-Bet Heavy Chalk List.

## VIP Routing Rule
- Straight bets must clear the A-grade gate to qualify as A or A+.
- B+ straight bets are bridge plays, not A-grade plays.
- B-grade picks can be VIP only if they are props, parlays, longshots, or lotto cards.
- Moneylines, spreads, and totals must not route to prop result sheets.

## Nate Silver Style Layer
- Compare projected true probability versus market implied probability.
- Use EV edge, variance grade, confidence grade, and Bayesian updating.
- Avoid overreacting to one game unless matchup evidence confirms the result.
- Detect market overreaction, public inflation, stale lines, narrative bias, and favorite tax.

## Safe Parlay Diversification Formula
- No single anchor can appear on every ticket.
- No ML anchor should exceed about 40% exposure across safe parlay cards.
- 5-leg cards: max 2 repeated legs across builds.
- 6-leg cards: max 3 repeated legs.
- 7-leg cards: minimum 3 unique legs versus other tickets.
- 8-leg cards: minimum 4 unique legs versus other tickets.
- Rotate anchors across alt spreads, star floor props, rebound/assist floors, alt totals, hit props, and team totals.

## Source Stack
- odds-api.io for live odds and market pricing.
- RotoWire for injuries, lineups, minutes, batting orders, probable pitchers, goalies, and late scratches.
- VegasInsider for market context, odds comparison, consensus, trend notes, and public-facing writeup context.
- TeamRankings for supporting trends, ratings, pace, totals, ATS, and predictive context.
- StatMuse-style splits for usage, minutes, prop trends, on/off, and matchup filtering.
- KenPom for NCAA basketball only.
- Umpire Scorecards for MLB umpire tendencies.

## Guardrails
- Do not use stale slates.
- Validate today’s date and schedule before releasing picks.
- Do not include teams that do not play today.
- Require final sportsbook confirmation before betting.
- Keep straight bets, props, longshots, and lotto cards routed to their proper feeds.

## Required NBA guide resource - October 20, 2026

Every NBA pick/leg must cross-reference `micks-framework/current/nba-2026-27-vsin-reference.md/.json` (user-supplied 2026-27 VSiN NBA guide, 44 pages). Record relevant PDF pages, specific baseline, current verification sources/time, freshness, influence and strongest countercase in `NBA Guide Check`. No release with missing reconciliation or unresolved material conflict. Current data outrank guide assumptions. The source remains one VSiN family; no bonus points, changed scoring weights or new standalone probability/EV prerequisite.

## Public writeup editorial standard

- Public cards and home previews are editorial analysis for readers, not transcription notes. Never discuss screenshots, receipt crops, image visibility, input processing, private wager details, missing fields, publishing requests, or internal verification workflow in customer-facing copy.
- Publish verified odds only, with the market scope clearly labeled (e.g., same-game group odds are not the full parlay price). Omit unknown odds, model scores, probabilities and EV from public metrics rather than showing placeholders or explaining why an input is unavailable. Keep source verification and official-record flags separate from reader-facing text.
- Include meaningful recent form, matchup, role/availability, price context where verified, strongest countercase and linked sources. Finish with a concise analytical takeaway, not an internal workflow note; do not transform personal tickets into official recommendations or invent numbers.
