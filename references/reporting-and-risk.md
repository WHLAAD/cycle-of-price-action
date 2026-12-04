# CPA reporting and risk reference

Use this reference for full single-ticker reports, trade plans, grades, intraday analysis, and multi-ticker screens.

## Setup quality grade

This is an internal rubric, not an official Oliver Kell grade. Its weights follow what Kell stresses: structure and the EMAs first, leadership and the index environment next, volume as confirmation.

- Price structure and stage clarity: 0-25.
- EMA behavior (respected EMA held, EMA10 vs EMA20, slopes): 0-20.
- Leadership versus the benchmark (20d, 63d, since the index low): 0-15.
- Market environment (index UP CYCLE / RECOVERING / CORRECTION): 0-10.
- Volume confirmation: 0-10.
- Cycle location and overhead supply: 0-10.
- Risk definition and entry efficiency: 0-10.

Map totals to grades:

- A+: 95-100
- A: 90-94
- A-: 85-89
- B+: 80-84
- B: 75-79
- B-: 70-74
- C: 60-69
- D: 50-59
- F: below 50

A high grade means clean setup quality, not certainty of profit.

## Risk and reward

When both an entry reference and structural stop exist, report entry, stop, risk per share, risk percent, and 1R/2R/3R prices. Compare nominal R levels with actual chart resistance; do not imply that a mathematical R target is realistic when major resistance intervenes.

Keep trigger, invalidation, and stop conceptually distinct:

- Trigger: observable event that activates the setup.
- Invalidation: chart evidence that disproves or materially weakens the setup.
- Stop reference: a possible execution level derived from structure, which may be tighter than thesis invalidation.

Do not personalize position size without the user's portfolio constraints. Do not imply that chart stops protect against earnings gaps.

### Entry efficiency

Kell says nearly all his losers came from buying "too extended from the moving averages", and that in one case "3-4% above the moving averages ... was too much". The skill turns this into a heuristic: a fresh entry is efficient when price is within about 0.5 ATR of the trigger pivot or the respected EMA, and `Ext10 <= +1.0` ATR. Further away, use WATCH for the next Crossback or tight area instead of BUYABLE NOW. Mention the percentage distance from EMA10 and EMA20 as well, because that is how Kell phrases it.

### Stops by setup (Kell's practice)

- Wedge Pop: the pop day's low or the low of the tightening.
- EMA Crossback: the low made at the respected EMA.
- Base 'n Break: the breakout pivot or the breakout day's low.

### Building and exiting a position (Kell's practice)

- Buy in pieces. After a follow-through day, add and raise the stop to that day's low.
- Trail with the respected 10 or 20 EMA. A decisive close below it is the exit signal.
- Sell into extensions from the daily 10 EMA in pieces (see Exhaustion Extension). Kell uses no fixed targets; report R multiples and resistance only as reference, never as a target.
- Exit when the reason for buying is gone: a failed pop, a close back inside the base, or a Wedge Drop.

### Market environment and exposure

When the index is in CORRECTION (below its daily EMA20), mark at most one or two names BUYABLE NOW in a screen, and say that Kell reduces size and caps exposure in this environment. In RECOVERING, note that the index cycle is early. Do not convert this into a personal position size.

## Single-ticker report

Use this shape when the user wants a full analysis:

```markdown
## <TICKER> — CPA Analysis

**As of:** <date/time + timezone>
**Session:** <pre-market / regular / after-hours / closed>
**Latest bar:** <date and complete/intraday>
**Primary CPA stage:** <stage>
**Secondary stage:** <stage or none>
**Confidence:** <High / Medium / Low>
**CPA setup grade:** <A+ ... F>
**CPA action state:** <one allowed state>
**Market environment:** <benchmark: UP CYCLE / RECOVERING / CORRECTION, with evidence>
**Respected EMA:** <EMA10 / EMA20 / none yet>

### Why this stage
<3-6 concrete observations tied to actual data>

### Trend structure
| Item | Reading | Interpretation |
|---|---:|---|
| Price | ... | ... |
| EMA10 | ... | ... |
| EMA20 | ... | ... |
| SMA50 | ... | ... |
| SMA200 | ... | ... |
| ATR(14) | ... | ... |
| Relative volume | ... | ... |
| 20d RS vs benchmark | ... | ... |
| 63d RS vs benchmark | ... | ... |
| RS since benchmark low | ... | ... |
| Weekly close vs weekly EMA10 | ... | ... |
| Close location in day's range | ... | ... |

### Key levels
- Trigger / pivot: ...
- Preferred entry area: ...
- Invalidation: ...
- Structural stop reference: ...
- Nearest support: ...
- Nearest resistance: ...

### Risk / reward
<entry, stop, risk/share, risk %, R levels as reference, and intervening resistance>

### Exit plan
<trailing EMA, sell-into-extension condition, and what removes the reason for buying>

### Bull case vs failure case
<2-4 observable conditions for each>

### CPA verdict
<concise classification, action, key level, and what would change the stage>

### Sources
<actual market-data, chart, and catalyst sources>
```

If an objective level does not exist, say so. End with the required financial-analysis disclaimer from `SKILL.md`.

## Multi-ticker screen

Use the same timestamp and benchmark convention when possible. Open the screen with one line on the market environment for each benchmark used (UP CYCLE / RECOVERING / CORRECTION and the evidence).

| Rank | Ticker | CPA stage | Grade | Action state | Trigger | Invalidation | RS | Key reason |
|---:|---|---|---|---|---:|---:|---|---|

Rank by stage clarity, early and efficient location, leadership versus the benchmark, clearly defined risk, and volume confirmation. Do not rank a ticker higher merely because it has risen more. Add brief notes for the strongest setups and any Exhaustion Extension or Wedge Drop names.

## Intraday and extended-hours handling

CPA is primarily a daily and swing framework.

During the U.S. session:

1. Use the latest completed daily bar for stable indicators.
2. Present current intraday price and volume separately as provisional.
3. Label today's daily candle incomplete.
4. Do not confirm a daily breakout before the close unless the user explicitly wants intraday execution analysis.

Pre-market and after-hours prices and volume must be labeled separately. Treat extended-hours breakouts as provisional.

## Earnings and gaps

When a major catalyst gap exists, identify the catalyst, state whether the gap is holding, measure extension, and distinguish fresh institutional demand from late-stage exhaustion. Do not label a stock buyable merely because it gapped up. If earnings are imminent and known, mention event risk.

## Failure shields

- Stale data: state the stale date and do not answer a current question as though data were live.
- Hallucinated level: recompute any level that cannot be traced to OHLC, an average, a gap, or a pivot.
- Incomplete candle: keep all current-day signals provisional.
- False breakout: if price trades above a pivot but closes back inside, call it provisional or failed.
- Late-stage chase: after a mature and extended run, prefer wait or trim over a fresh ideal-entry label.
- Falling knife: oversold conditions alone do not establish Reversal Extension, and a Reversal Extension alone is not a buy.
- Laggard flag: a flag or base in a stock that did not advance with the latest index up-leg is not a Base 'n Break buy.
- Heuristic as rule: never present an ATR, volume, or base-length number as Kell's rule (see [kell-sources.md](kell-sources.md)).
- Relative strength: calculate performance versus the benchmark; absolute price appreciation is insufficient.
