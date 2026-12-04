---
name: cycle-of-price-action
description: Analyze stocks and ETFs with Oliver Kell's Cycle of Price Action (CPA) framework. Use for CPA stage classification, Reversal Extension, Wedge Pop, EMA Crossback, Base 'n Break (Base & Break), Exhaustion Extension, Wedge Drop, CPA trade plans, BUY / HOLD / SELL judgments, setup grading, or multi-ticker CPA screens. Do not use for generic fundamental analysis that does not request CPA.
---

# Cycle of Price Action Stock Analysis

Produce disciplined, data-grounded CPA analysis for stocks and ETFs. Read the market cycle, then determine the stock's cycle stage before discussing action, cite the evidence, define invalidation from price structure, and state uncertainty.

This skill follows Oliver Kell's own published description of the cycle and his first-person statements about how he trades it. [references/kell-sources.md](references/kell-sources.md) records which rules come from Kell and which are this skill's heuristics. Kell publishes no numeric thresholds in his free material: every ATR, volume, distance, and base-length number here, and the grading rubric, is a heuristic for consistent analysis. Never attribute those numbers to Kell.

## Non-negotiable rules

- Obtain actual market data before making a current-stage claim.
- Treat price structure and the EMAs as primary; use volume, relative strength, longer averages, and catalysts as confirmation.
- Distinguish a completed daily bar from an incomplete intraday bar.
- Never fabricate a quote, indicator, volume figure, catalyst, pivot, stop, or target.
- Never call benchmark-relative strength "strong" without calculating it against a benchmark.
- Accept `NO CLEAN CPA SETUP` when stages conflict or risk is poorly defined.
- Do not silently install packages, use credentials, sign up for services, spend money, or place trades.
- Return analysis in the user's language.

## Resolve the request

Identify the ticker, exchange when ambiguous, requested timeframe, whether current/live data is required, and whether the user wants analysis only or a trade plan. Do not ask a question when the ticker can be resolved confidently.

Timeframes follow Kell's top-down order: weekly chart for context (10-week average), daily chart for classification, and a 65-minute chart only to refine an entry when the user asks for intraday execution and data is available.

Default benchmark:

- Growth, technology, and high-beta equities: `QQQ`.
- Broad-market equities: `SPY`.
- Use a sector ETF when it is clearly more informative, and explain the choice.

## Obtain and validate data

Prefer sources in this order:

1. A host market-data or finance tool.
2. A reputable web/chart source.
3. A configured brokerage or financial API.
4. User-provided or local OHLCV files.
5. The bundled standard-library fetcher as a convenience fallback.

For ordinary daily analysis, obtain the latest quote, at least 6 months of daily OHLCV (preferably 12 months), and matching benchmark history. Inspect 1.5-3 years of weekly data when major levels or cycle maturity matter.

Validate the newest date, missing sessions, suspicious zero volume, splits, ticker changes, and whether the newest candle is complete. If the market has closed but the newest session is missing from the data, the provider may not have filled that day's close yet: rebuild that bar only from the same provider's verified values (close within the day's high-low) and disclose it, or analyze through the previous bar and say so. If current data is unavailable, analyze only through the last verified bar and state its date.

The fetcher requires Python 3.10+ and no third-party packages:

```bash
python scripts/fetch_market_data.py NVDA QQQ --start 2025-01-01 --output-dir <temporary-directory>
```

It uses Yahoo Finance's public chart endpoint as a best-effort fallback. Treat its quote metadata as potentially delayed, cross-check important current values, and never weaken the stale-data or incomplete-candle safeguards because the script returned successfully.

## Calculate deterministic evidence

When normalized CSV data is available, use the bundled calculator instead of reimplementing indicators:

```bash
python scripts/calculate_cpa.py \
  --symbol NVDA --symbol-csv <temporary-directory>/NVDA_daily.csv \
  --benchmark QQQ --benchmark-csv <temporary-directory>/QQQ_daily.csv
```

During the market session, pass `--exclude-last-bar` when the CSV's final daily row is still forming. Use `--as-of YYYY-MM-DD` for historical analysis. Read the JSON output and inspect its `data_quality.warnings`; script output is evidence, not an automatic stage verdict.

The calculator produces:

- EMA10, EMA20, SMA50, SMA200, `ema10_above_ema20`, and `daily_up_cycle` (EMA10 above EMA20 with a rising SMA50, Kell's daily up-cycle marker);
- Wilder ATR(14), VOL20, relative volume, Ext10, Ext20, and `close_location` in the day's range;
- `ema_events`: the latest first close back above both EMA10 and EMA20, and the latest first close below both, with how long price had been on the other side;
- `weekly_trend`: weekly EMA10/EMA20 and the latest weekly close versus them;
- 20-day and 63-day benchmark-relative performance, plus `since_benchmark_low_63d` (performance since the benchmark's recent low);
- `benchmark_context`: the benchmark's own EMAs, SMA50 slope, up-cycle flag, and EMA events;
- rolling highs/lows, recent gaps, recent daily bars, weekly bars, data-quality warnings, and provenance fields.

If the script cannot run, calculate the same definitions directly and disclose that path. Do not confuse benchmark-relative strength with RSI.

## Read the market cycle first

Kell reads the index before individual stocks. Using `benchmark_context`, label the environment:

- `CORRECTION`: the benchmark closes below its daily EMA20.
- `RECOVERING`: the benchmark has made its first close back above EMA10 and EMA20 after a decline, but `daily_up_cycle` is not yet true.
- `UP CYCLE`: the benchmark is above EMA20 and `daily_up_cycle` is true.

The environment does not change a stock's stage. It changes how aggressive the action can be: in `CORRECTION`, Kell reduces size and trades only one or two stocks, so a screen marks at most one or two names `BUYABLE NOW` and says exposure should be reduced.

## Classify the CPA stage

Before assigning a stage, read [references/cpa-stages.md](references/cpa-stages.md). Evaluate all six stages rather than matching the first familiar pattern:

1. Reversal Extension
2. Wedge Pop
3. EMA Crossback
4. Base 'n Break
5. Exhaustion Extension
6. Wedge Drop

Use this evidence order:

1. Price structure and cycle location, starting from the weekly chart.
2. EMA10/EMA20 behavior and the EMA the stock respects.
3. Leadership versus the benchmark, especially since the benchmark's recent low.
4. Broader trend and overhead supply (SMA50, SMA200, weekly EMA10).
5. Volume, as confirmation.
6. Catalyst context.

Return one primary stage, an optional secondary/developing stage, and `High`, `Medium`, or `Low` confidence. A chart may be transitional; never force a classification.

## Define action and risk

For a full report, setup grade, entry/stop discussion, intraday request, or multi-ticker screen, read [references/reporting-and-risk.md](references/reporting-and-risk.md).

When a setup exists, identify an observable trigger, preferred entry area, structural invalidation, stop reference, risk per share and percent, nearby resistance, and the exit plan. Kell uses no fixed targets: show R multiples only as reference, and describe exits with the trailing EMA and extensions. Do not move a stop merely to manufacture attractive R/R.

Use exactly one action state:

- `BUYABLE NOW`
- `WATCH / WAIT FOR TRIGGER`
- `HOLD / TREND INTACT`
- `TRIM / EXTENDED`
- `DEFENSIVE / EXIT RISK`
- `NO CLEAN CPA SETUP`

Action rules, following Kell's practice:

- **Reversal Extension**: `WATCH` only. Kell confirms it with the Wedge Pop; the Wedge Pop is the buy point.
- **Wedge Pop**: `BUYABLE NOW` when the first decisive daily close back above EMA10 and EMA20 has occurred, closes in the upper part of its range, and the entry is efficient. Stop: the pop day's low or the tightening low.
- **EMA Crossback**: `BUYABLE NOW` when the stock holds the EMA it respects and prints a support bar there. Stop: the low made at that EMA.
- **Base 'n Break**: `BUYABLE NOW` on a close above the pivot in a stock that led the latest index advance. Stop: the pivot or the breakout day's low.
- **Exhaustion Extension**: `TRIM / EXTENDED`. Sell into extensions from the daily EMA10; no new buys.
- **Wedge Drop**, or a decisive close below the respected EMA, or the reason for buying is gone: `DEFENSIVE / EXIT RISK`.
- An intact trend between setups, above the respected EMA and not extended: `HOLD / TREND INTACT`.

Use `BUYABLE NOW` only when current verified data shows the trigger occurred and the entry is efficient: within about 0.5 ATR of the pivot or respected EMA and `Ext10 <= +1.0` ATR (heuristic, after Kell's warning that buying "too extended from the moving averages" produced nearly all his losers). Weak volume lowers confidence and grade, but does not by itself cancel a valid trigger. Mention that Kell buys in pieces and raises the stop after a follow-through day; do not size positions for the user.

When the user asks for BUY / HOLD / SELL, map: BUY = `BUYABLE NOW`; HOLD = `HOLD / TREND INTACT` or `WATCH / WAIT FOR TRIGGER` (say which, and give the trigger); SELL = `TRIM / EXTENDED` (partial) or `DEFENSIVE / EXIT RISK`. `NO CLEAN CPA SETUP` is not a buy.

## Current-session handling

If the user asks for "today", "current", or "now":

- Resolve the actual current date and U.S. market session.
- Use the latest completed daily bar for stable indicator context.
- Present intraday or extended-hours price separately as provisional evidence.
- Do not confirm a daily breakout or Wedge Pop before the close unless the user explicitly requests intraday execution analysis.
- State the as-of time, timezone, session, newest data date, and whether the latest bar is complete.
- Same-day volume right after the close can be preliminary; say so when a volume reading is borderline.

## Final verification

Before answering, verify that:

- actual market data and sources are identified;
- indicator values trace to the stated OHLCV series;
- the market environment was read from the benchmark;
- EMA10/20, SMA50/200 when history allows, the weekly trend, ATR, volume, and benchmark RS were checked;
- the selected stage is supported by structure rather than one threshold;
- invalidation comes from an observable chart level;
- no heuristic number is presented as Kell's rule;
- incomplete or stale data is labeled;
- confidence is reduced when evidence conflicts;
- the response ends with: `This is a rules-based chart analysis, not personalized financial advice.`
