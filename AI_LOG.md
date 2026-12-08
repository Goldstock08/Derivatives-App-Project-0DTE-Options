# AI log

Three records in one file: how you used AI, what the critic found, and your examiner practice. Add
rows as you go; the rubric (criterion 5) looks for this file.

## 1. AI use
One row per meaningful use, as the syllabus requires. It also shows which parts you need to be able
to explain at the demo.

| Date | Who | Tool and model | What we asked | What we kept or changed | How we checked it |
|---|---|---|---|---|---|
| 2026-11-18 | Grant Hemingway | Text-to-speech voice generator | Read the team's 18 close-of-day joke lines aloud | Kept the audio clips as generated; the lines themselves were written by the team | Listened to each clip in the app |
| 2026-12-01 | Tristan Jones | Claude (Cowork), Anthropic, claude-opus-5-5 | Review the app against RUBRIC.md, find numbers that are wrong or untested, and fix them | Kept: `breakeven` moved to `pricing.py`; new tests for breakeven, theta per step, fair game and N(d2); theta wording; vol and rate bounds; `width="stretch"` replacing a deprecated argument. Changed nothing in the game logic | Ran pytest (21 passed); planted two bugs in `game.py` (wrong step length, extra drift) and the new tests failed; played a full day in Streamlit AppTest with no exceptions; checked theta vs one-step repricing by hand |
| 2026-12-02 | Koby Goldstein | Claude, Anthropic, claude-opus-5-5 | Write a test of how the Greeks change through the day; fix faint text and squashed charts | Kept the test, moving the theta check to r = 0 after it failed by 2% (the r·K term); kept the CSS and chart-sizing fixes in app.py, no game or pricing logic changed | Ran pytest (22 passed); broke the gamma and vega formulas on purpose and the test failed; compared screenshots of the app before and after |
| 2026-12-07 | Curtis Roberts | Claude (Anthropic), claude-opus-5-5 | Fix the critic's open finding that unspent cash earns no interest while the option and the path use r | Kept: `cash_growth` in `pricing.py`; `settle` and `equity` grow unspent cash by e^(r·Δt); new `interest` field on each day; README Method, Tests and Limitations updated. Game path and pricing unchanged | Hand calculation (7,500 at 4% for 1/252 year = 1.1906) in a new test; removed the growth on purpose and the test failed; pytest 24 passed; fair-game Monte Carlo test still passes |
| 2026-12-07 | Curtis Roberts | Claude (Anthropic), claude-opus-5-5 | Fix a usability bug: changing volatility, rate, open or seed in the sidebar silently did nothing until Start a new week, so the numbers on screen did not match the inputs | Kept: `assumptions_differ` in `game.py` and a sidebar warning in `app.py`; no pricing or game logic changed | New unit test (percent to decimal, float noise, each input changed); Streamlit AppTest: no warning at start, warning after changing volatility, gone after Start a new week; pytest 25 passed |
| 2026-12-07 | Curtis Roberts | Claude (Anthropic), claude-opus-5-5, plus a separate Claude session as the critic | Run the critic before the demo, fix its findings, make the sidebar warning readable, capture backup screenshots | Kept: interest shown in the settled status line and week report; P&L tile renamed Option P&L; the warning lists the inputs still in play and has readable colors; two new tests. No pricing or game logic changed | pytest 27 passed; changed `equity()` to use all 13 steps on purpose and the new test failed; checked on screen that Option P&L 1,124.44 + interest 1.19 = profit 1,125.63 (seed 1) |

## 2. Critic review
Run the critic agent in a **new chat session**, before each milestone and before the demo. Log every
finding, including the ones you decide not to fix, and say why. Check each finding yourself: a
second agent's opinion is not proof.

| Date | Commit reviewed | Finding | Severity (high/med/low) | What we did | Test added |
|---|---|---|---|---|---|
| 2026-12-01 | main as downloaded 2026-12-01 (zip; replace with hash) | Term sheet said theta is "time decay over the next half-hour", but the value is theta × Δt. At the money at 15:30 the option actually loses about twice that (price ∝ √T) | med | Reworded the term sheet and the Method note; theta itself is unchanged and correct | `test_theta_per_step_is_only_a_first_order_estimate` |
| 2026-12-01 | same | README claims the bet is "fair before luck", but no test checked it | med | Added Monte Carlo checks through the game engine: discounted mean payoff = premium, ITM frequency = N(d2), 4-SE tolerance | `test_engine_is_a_fair_game_before_luck`, `test_call_finishes_in_the_money_with_probability_n_d2` |
| 2026-12-01 | same | `breakeven` was a formula inside `app.py`, untested (AGENTS.md: formulas go in modules) | med | Moved to `pricing.py` with input checks | `test_breakeven_matches_class_example` |
| 2026-12-01 | same | Volatility had no upper bound and the rate had no bounds at all | low | Volatility 1–200%, rate −5% to 20% | none (widget bounds) |
| 2026-12-01 | same | `use_container_width` is deprecated in Streamlit and scheduled for removal; could break on Community Cloud | low | Replaced with `width="stretch"` | none; smoke-tested a full day in AppTest |
| 2026-12-01 | same | Unspent cash earns no interest while the option and the path use r | low | Not fixed (about 0.016% per day of the unspent cash at 4%); documented in Limitations | none |
| 2026-12-07 | 7147721 | Follow-up to the 2026-12-01 interest finding above: now fixed. Unspent cash grows by e^(r·Δt) | low | Fixed in 7147721; Limitations updated | `test_unspent_cash_earns_the_risk_free_rate`, `test_no_interest_when_everything_is_staked_or_rate_is_zero` |
| 2026-12-07 | 0f33d31 | After settlement the P&L tile (option only) and the status line and week report "profit" (includes interest) differ by the interest, e.g. 1,124.44 vs +1,125.63; `interest` was computed but never shown, and at the displayed breakeven the day's profit is +1.19, not 0 | low | Tile renamed Option P&L; status line and week report now show the interest; term sheet and README breakeven wording updated | `test_day_profit_is_option_pnl_plus_interest` |
| 2026-12-07 | 0f33d31 | Mid-session interest in `Game.equity()` (header Bankroll) had no test; using all 13 steps instead of `steps_taken` would pass every test | low | Added a hand-calculated test (7,500 earns 0.5495 after 6 steps); confirmed it fails with the planted bug | `test_header_bankroll_accrues_interest_step_by_step` |
| 2026-12-07 | 0f33d31 | The stale-inputs warning says the old inputs are still in use but never shows them, and the sidebar shows only the new ones | low | Warning now lists open, volatility, rate and seed in play; also fixed its dark-on-dark colors found in the screenshots | none (display only; checked in a screenshot) |
| 2026-12-07 | 0f33d31 | This section still listed the interest finding as "Not fixed", and the 2026-12-01 commit cell is a placeholder | low | Added the follow-up row above; old rows left unchanged per AGENTS.md. The 2026-12-01 review was of the code before ab82055 | none |

This review was run in Claude (Cowork), not the repo's `critic` agent. The 2026-12-07 rows come from a separate Claude session given the repo's `critic.agent.md` instructions, with no access to the work being reviewed. It found nothing serious; we checked each finding ourselves before fixing it.

## 3. Examiner practice
Before the demo, run the examiner agent with `RUBRIC.md` and paste its report here. Practice scores
do not determine grades.

- Date and commit reviewed: 2026-12-07, main at `efe78c4`. Run with Claude (Anthropic, claude-opus-5-5) following `.github/agents/examiner.agent.md`; Curtis Roberts answered; the rest of the team is to practise before the demo. Read-only review: the examiner did not run the tests or open a deployed app.
- Team members (3-5), GitHub usernames, and own-commit links: see the criterion 7 table below.
- Evidence inspected: RUBRIC.md, README.md, AGENTS.md, AI_LOG.md, game.py, pricing.py, app.py, tests/, commit history. Could not see: a deployed Streamlit app (README link is still a placeholder), the live demo, test output from the team's own run.

Practice round 1 (Curtis Roberts answered; needed hints on questions 2, 3 and 5): the answers named the topic but missed the bankroll half of the question, gave time in minutes instead of years, gave no specific independent check until prompted, said a volatility change reprices immediately, and gave only a general limitation. Feedback was given after each attempt.

Practice round 2, same five questions, asked again after feedback (Curtis Roberts answered; answers to 1 and 2 closely follow wording given in round 1 feedback):

1. What financial question does the app answer, and why does it matter? Answer: what happens to a bankroll if you buy a fairly priced same-day option every morning and let it ride all week; near the close delta turns into a switch and theta accelerates, so a fair bet still usually expires worthless. Feedback: accurate; the reason a fair bet usually expires worthless is that breakeven sits beyond the strike by the premium, not delta and theta.
2. What formula gives the 0.51 premium at 9:30, with what inputs and units? Answer: Black-Scholes with spot 100, strike 100 (the morning open), volatility 0.20 and rate 0.04 as annual decimals, and T = 1/252 of a year split into 13 half-hour steps. Feedback: complete. Follow-up on why T must be in years was not answered; explained afterward (volatility and the rate are annual, so T enters as σ²T, rT and σ√T in years).
3. How do you know the premium and the game are right? Answer: the code reproduces a textbook example from Chapter 15, and the interest is checked against a hand calculation. Feedback: correct; name the source (Hull) and the number (7,500 at 4% for one day earns 1.19).
4. What happens if volatility changes from 20% to 40%? Answer: nothing changes mid-week and a warning says the new inputs are not in use yet; after a new week starts, the option price moves in the same direction. Feedback: correct timing; add that the premium roughly doubles, 0.51 to 1.01, because an at-the-money premium is close to proportional to volatility.
5. Name one limitation and one team decision. Answer: constant volatility through the week and no bid-ask spread. The team decision was not answered; explained afterward (the strike is each morning's open so every bet starts at the money; the path uses the same volatility as the price so the game is fair).

Practice round 3 (2026-12-08; all four members answered):

Koby: Described the daily 0DTE strategy and near-expiry Greeks. Follow-up: said the options are Black–Scholes priced, and most weeks end at zero while a few make a lot.
Koby: Identified Black–Scholes, spot and strike of 100, annual volatility 0.20, annual rate 0.04, time of 1/252 year split into 13 half-hours, and a premium of about $0.51.
Curtis: Cited Hull Chapter 15 prices, a gamma-scaling test, and a 5,000-day fair-game test. Follow-up: explained discounting because the premium is paid at 09:30 and payoff received at 16:00.
Grant: Explained volatility is fixed midweek. Follow-up: described the sidebar warning, that changed inputs take effect with a new week, and that doubling volatility roughly doubles the premium.
Tristan: Identified the missing bid–ask spread. Explained that using the same volatility for pricing and the path supports the fair-game setup and same-seed replay; noted real volatility is not constant.

| Criterion | Level | Maximum | Awarded | Evidence and next step |
|---|---|---|---|---|
| 1. Finance | 4 | 25 | 25 | Bounded question, Black-Scholes fits a European same-day option, units and conventions stated, scenario labels and limitations in README. Next: state the question the same way in the demo as in the README. |
| 2. Verification | 4 | 25 | 25 | Tests against Hull Ch. 15, finite differences, put-call parity, class breakeven example, hand-calculated interest, fair-game and N(d2) Monte Carlo with 4-SE tolerance; planted-bug checks logged. Next: bring the pytest output (25 passed) to the demo. |
| 3. Working app | not assessed | 10 | not assessed | No deployed link to inspect; run instructions and requirements are present. Next: deploy on Streamlit Community Cloud, put the link in README, keep screenshots as a backup. |
| 4. Data and privacy | 4 | 10 | 10 | No market data; every number is labeled a model value; photo licenses in assets/desk/SOURCES.txt. Next: none beyond keeping the labels on screen. |
| 5. Agent supervision | 3 | 10 | 8.5 | AI use rows, a critic review with fixes and one justified non-fix (since closed), this examiner run. Gaps: README "AI use" is a placeholder; one AI-log row is missing its first columns; the repo's own critic agent has not been run. Next: fill README AI use and run the critic before the demo. |
| 6. Group presentation and demo (practice) | 3 | 15 | 12.75 | All four members answered questions on the financial purpose, calculation, checks, changed inputs, limitations, and design decisions. Some points needed prompting, including the distinction between discounted expected payoff and realized bankroll. Next: rehearse that distinction and demonstrate a check and changed-input case. |

Assessed subtotal: 81.25 of 85 available points (criteria 1, 2, 4, 5, and 6). No complete total, because criterion 3 is not assessed.

| Student | GitHub username | Own-account commit link | Criterion 7 (5 or 0) |
|---|---|---|---|
| Curtis Roberts | curtrob32 | [7147721](https://github.com/Goldstock08/Derivatives-App-Project-0DTE-Options/commit/714772148fde4688e9fef81174db7db77149d994) | 5 |
| Koby Goldstein | Goldstock08 | [ab82055](https://github.com/Goldstock08/Derivatives-App-Project-0DTE-Options/commit/ab8205533a650ac06f8dcdf2c906f1e344da8000) | 5 |
| Grant Hemingway | Treemonkey1234 | [59de7d9](https://github.com/Goldstock08/Derivatives-App-Project-0DTE-Options/commit/59de7d9f06b6db0a6c08ea6a68aa7846723a4e63) | 5 |
| Tristan Jones | aguywithabackhoe / bertolikimberly | [ad077fb](https://github.com/Goldstock08/Derivatives-App-Project-0DTE-Options/commit/ad077fbe3039da006ac419f698bfda16c810c835) | 5 |

These are practice estimates; the instructor determines grades. This review does not prove numerical correctness, privacy compliance, or that every student understands the whole app.
