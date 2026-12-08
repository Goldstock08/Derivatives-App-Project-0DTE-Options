# 0DTE Week

MSF 8615 Derivatives, Villanova University · Team: Curtis Roberts, Koby Goldstein, Tristan Jones, Grant Hemingway

**Live app:** [Streamlit link, once deployed]

## The question
If you buy a fairly priced at-the-money 0DTE call or put each morning and bet the cash again through Friday, what happens to the bankroll, and how do the Greeks change as the clock runs out?

## Inputs and outputs
- **Inputs:** call or put, a stake of 25%, 50%, or 100% of the hypothetical bankroll, and a click that advances the session 30 minutes. A new week also takes Monday's open, annual volatility, the risk-free rate, and a random seed.
- **Outputs:** the Black-Scholes mark, breakeven spot, profit versus premium, and the four Greeks at the current spot and time. One chart shows the spot against the strike and breakeven. One shows delta across spot. One shows delta, gamma, vega, and theta together, each divided by its value at 09:30. Friday's bankroll is the score.

## Data
No market file. Every price is a model value from the assumptions in the sidebar, and every underlying move is a draw from that same volatility. The bankroll is hypothetical. Label on screen: European, no dividend, constant volatility, no bid-ask, no overnight gap.

| File in `data/` | Source | Date and time saved | Terms of use: can it be public? |
|---|---|---|---|
| none | Model inputs only. Nothing was downloaded. | | |

- Save market data as dated files, for example `cboe_spx-options_2026-10-20.csv`, and show the date
  on screen.
- Licensed data (Bloomberg, FactSet, Risk.net, WRDS, ...) does not go into a public repository or
  into AI tools. Keep it in `data/licensed/` (ignored by git) and run your code on it yourself.
- Hypothetical inputs and stress scenarios are fine. Label them as such.

## Method
Each morning's option is struck at that morning's spot and priced with the Black-Scholes-Merton formula for a European call or put on a non-dividend underlying (Hull, Chapter 15; the worked example is the price check in `tests/test_pricing.py`). Delta, gamma, vega, and theta are the partial derivatives of that price. Theta is the derivative as calendar time moves forward, so it equals minus the derivative with respect to time left.

One session is 1/252 of a year, split into 13 half-hours. A click draws a standard normal Z and sets

log(S_new / S) = (r − ½ σ²) Δt + σ √Δt · Z

with Δt = 1/(252 × 13) and the same σ that set the premium. At 16:00 the option pays its intrinsic value. Cash left is the unspent bankroll, grown at the risk-free rate over the session (a factor of e^(r/252)), plus the number of units times that payoff. The next morning opens at today's close. There is no overnight move.

Because the option is bought at the volatility used to draw the path, the bet is fair before luck. Breakeven still sits beyond the strike by the premium, so a long option often expires worthless. Letting the winnings ride is how a week ends at zero or at a large multiple of the 10,000 starting cash.

## Tests
Run `pytest`. Each test compares the code with a number checked independently:
- `tests/test_pricing.py`: Black-Scholes prices match Hull's Chapter 15 example; put-call parity holds. Greeks match a finite-difference bump of the same formula. The Black-Scholes PDE residual is about zero. At zero time left the price is the intrinsic payoff. One session is 1/252 of a year.
- `tests/test_game.py`: the same seed replays the same day; the first step matches the risk-neutral draw rebuilt from that seed; settled cash equals unspent bankroll plus units times intrinsic value; unspent cash earns e^(r/252) − 1 per session (hand calculation: 7,500 at 4% earns 1.1906), and nothing when the stake is 100% or r = 0; the header bankroll accrues that interest step by step (hand calculation: 7,500 earns 0.5495 after 6 of 13 half-hours); day profit equals the Option P&L at 16:00 plus interest (identity); `assumptions_differ` flags sidebar inputs that differ from the week in play (so the app can warn that they are not applied yet) and ignores float noise from percent conversion; the next morning opens at the previous close.
- `tests/test_pricing.py`, breakeven: the class Ch. 10 example (K = 405: call premium 17.65 gives 422.65; put premium 20 gives 385), and the option's P&L is zero at that spot (the day's profit there is the interest on unspent cash).
- `tests/test_pricing.py`, theta: theta times one half-hour matches the actual repricing over the next step within 3% at 09:30, but at the money with one step left the option loses about twice that figure. The app labels theta as a first-order rate for this reason.
- `tests/test_game.py`, fair game: across 5,000 fixed seeds played through the engine, the discounted mean payoff of an all-in call or put equals the Black-Scholes premium within 4 standard errors, and an at-the-money call finishes in the money with frequency N(d2). Tolerance and limit: 4 standard errors (about ±7% of the premium), so these checks catch a wrong clock, volatility scaling or settlement, not a drift error smaller than that.

The agent skill in `.agents/skills/check-the-numbers/` tells coding agents how to add checks like these.

## How to run
In a GitHub Codespace, or in VS Code on your laptop (first follow
[`docs/local-setup.md`](docs/local-setup.md); this also works where Codespaces are blocked):
```
pip install -r requirements.txt
pytest
streamlit run app.py
```
New to Streamlit? [`docs/streamlit.md`](docs/streamlit.md) explains how an app works (the script
reruns from top to bottom on every click), with caching, layout and deployment.

## Limitations
The path is a scenario, not an observed price. Volatility is constant, so there is no smile and no jump. The player is long and unhedged, with no bid-ask and with fractional units. A half-hour is one thirteenth of a trading day, not 30 calendar minutes. The score is one seeded week of a fair game, not evidence of an edge. Fair here means risk-neutral: the path drifts at r, not at a real-world expected return. Theta on screen is an instantaneous rate scaled to one half-hour; near 16:00 the actual half-hour loss of an at-the-money option is larger (about twice at 15:30).

## AI use
We used AI coding assistants (GitHub Copilot and Claude) to explain the starter code, review the app for wrong or untested numbers, and draft fixes and tests. We kept a change only after checking it against an independent number: Hull's Chapter 15 example, a hand calculation, an identity, or a Monte Carlo test. For most new tests we also broke the code on purpose and confirmed the test failed. A separate critic agent reviewed the code on 2026-12-01 and 2026-12-07, and we practiced the demo questions with the examiner agent. Every use, each critic finding and what we did about it, and the examiner report are logged in [`AI_LOG.md`](AI_LOG.md). We are responsible for every number in the app and can explain each one.

## Team contributions
| Name | GitHub username | Main contributions |
|---|---|---|
| Curtis Roberts | curtrob32 | Unspent cash now earns the risk-free rate over the session, closing the critic finding left open, with a hand-calculation test (7,500 at 4% earns 1.1906); a sidebar warning when inputs differ from the week in play, with a unit test; pre-demo critic run with its four findings fixed and two new tests; backup screenshots; 0DTE presentation research on delta, gamma and theta |
| Koby Goldstein | Goldstock08 | Test that at-the-money gamma, theta and vega scale with √(time left) through the session, plus the vega = S²σT·Γ identity; readability fixes on the paper sections and taller, uncrowded charts |
| Tristan Jones | | Review fixes: breakeven moved to `pricing.py` with a class-example test; fair-game and N(d2) Monte Carlo tests; theta labeling; input bounds |
| Grant Hemingway | Treemonkey1234 | Developed and executed main idea for app|

---

## Project objective: explain and verify
The team can explain what the app computes, why the method fits the question, and how each
displayed number was verified, and every member presents part of the group demo. The team is
responsible for the output, whoever or whatever wrote the code. The evidence: tests against
independent numbers (`tests/`) and `AI_LOG.md` (AI use, the critic's review, examiner practice),
scored against [`RUBRIC.md`](RUBRIC.md). Every member also makes at least one commit under their
own GitHub account (criterion 7).

## Files in this repository
| File | Who uses it | What it is for |
|---|---|---|
| `README.md` | You | This page: the question, data, method, checks, limitations and team |
| `AI_LOG.md` | You | How you used AI, the critic's findings and your fixes, and examiner practice |
| `RUBRIC.md` | You read it | How the app is graded |
| `AGENTS.md` | The agent | Standing rules it reads every session. Add a rule when it repeats a mistake |
| `PLAN.md` | The agent | Notes on the current task, so a new session can pick up where the last one stopped |
| `app.py`, `pricing.py`, `tests/`, `data/` | Code | The page, the formulas, the checks, the dated data files |
| `docs/` | You, when needed | Guides: [laptop setup](docs/local-setup.md), [coding agents](docs/agent-setup.md), [Streamlit](docs/streamlit.md), [git as a team](docs/git-and-teamwork.md) |

To read a `.md` file with its formatting: on github.com, click it. In a Codespace, right-click it
and choose **Open Preview** (Ctrl+Shift+V).

## Working with agents
Set up the agent you want with [`docs/agent-setup.md`](docs/agent-setup.md): GitHub Copilot (free
for students), Antigravity CLI, Codex or Claude Code. All of them read `AGENTS.md`. Use each tool's
built-in plan mode to plan a step. Two review helpers live in `.github/agents/`:
- `critic`: adversarial review in a new session; cannot edit files; findings go in `AI_LOG.md`
- `examiner`: asks practice questions for the group demo and scores them against `RUBRIC.md`

In Copilot, pick them from the agent menu. In other tools, start a new session and ask the agent
to read the file and follow it (`docs/agent-setup.md` has the prompt).

## Working as a team
See [`docs/git-and-teamwork.md`](docs/git-and-teamwork.md): pull before you start, one owner per
file, push when a piece of work is done, and what to do when git reports a merge conflict.
