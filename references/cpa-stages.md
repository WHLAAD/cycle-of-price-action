# CPA stage reference

Use this reference when classifying a chart. Each stage opens with Oliver Kell's own definition from his official site, followed by how this skill turns it into observable evidence. Kell trades with discretion and publishes no numeric thresholds in his free material; every number below is a skill heuristic (see [kell-sources.md](kell-sources.md)). Structure and cycle location outweigh any single number.

## Read the market cycle first

Kell starts top-down: weekly chart, then the index, then the stock's daily chart. Classify the benchmark index (QQQ for growth, SPY for broad) with the same six stages before judging any stock. Use `benchmark_context` from the calculator.

- **CORRECTION**: the index closes below its daily EMA20. Kell does not trade, or reduces size, during index corrections below the 20 EMA. In a poor environment he trades only one or two stocks with capped exposure.
- **RECOVERING**: the index has made its first close back above EMA10 and EMA20 (an index Wedge Pop) after a decline, but the daily up cycle is not complete. Kell treats a confirmed index Wedge Pop as "an up cycle until further notice", so this is constructive but early.
- **UP CYCLE**: the index is above EMA20 with EMA10 above EMA20 and a rising SMA50 (`daily_up_cycle`). This is Kell's stated daily up-cycle marker.

State the environment in every report. It changes how aggressive the action can be, not the stock's own stage.

## Shared evidence

- **Respected moving average.** Kell says a stock "will usually let you know which moving average is of importance". Check recent pullbacks in `recent_daily_bars` and name the EMA (10 or 20) the stock has held. Use it for support entries and trailing exits.
- **Short-term trend.** Price above EMA10 and EMA20, EMA10 above EMA20, both rising.
- **Context.** Price relative to SMA50, SMA200 and the weekly EMA10 (`weekly_trend`). Price under declining longer averages means overhead supply.
- **Volume is confirmation, not a gate.** Expanding volume on pops and breakouts, and quiet volume while a stock rests, add confidence. Weak volume lowers confidence and grade; by itself it does not cancel a valid trigger. Heuristic reference: RelVol of 1.3 or more is strong confirmation.
- **Conviction.** A decisive close sits in the upper part of the day's range (`close_location`, 0 = low, 1 = high). A close near the low on a trigger day makes the trigger provisional.
- **Leadership.** Compare `relative_strength` 20d and 63d, and `since_benchmark_low_63d`: did the stock advance with the latest index up-leg? Kell will not buy a flag in a stock that did not advance during the previous index move higher. This is benchmark-relative performance, not RSI.

## 1. Reversal Extension

Kell: "The bottom-fishing phase. Where capitulation gives way to fresh accumulation and the cycle begins again."

Evidence:

- A clear preceding decline.
- Price stretched far below falling EMA10/EMA20 (heuristic: `Ext10 <= -1.5` or `Ext20 <= -2.0` ATR).
- Capitulation: a wide range, heavy volume, a hammer or reversal bar, or an undercut of a prior low or support that closes back above it.
- A strong close off the low.

Action: **WATCH / WAIT FOR TRIGGER**. Kell confirms a Reversal Extension with the Wedge Pop that follows it. A daily Reversal Extension on its own is not a BUYABLE NOW setup in this skill; the next buy point is the Wedge Pop.

Invalidation: a decisive close below the reversal low.

Do not call a falling stock a Reversal Extension only because it is oversold. Without capitulation and a reversal bar it is still a downtrend.

## 2. Wedge Pop

Kell: "The breakout phase — when price launches out of consolidation with conviction. The highest-probability long entry."

Definition used here: after a decline or a Reversal Extension, price tightens into a wedge (narrowing ranges around or under flattening EMAs), then makes its **first decisive daily close back above both EMA10 and EMA20**.

Evidence:

- `ema_events.latest_close_back_above_ema10_and_ema20` is recent, with many closes below EMA20 in the 20 bars before it. That makes it the first reclaim, not a whipsaw around the averages.
- A few bars of tightening before the pop.
- The pop closes in the upper part of its range; range or volume expansion strengthens it.
- Leadership versus the index is improving.
- Little overhead supply nearby.

Trigger: the daily close back above both EMAs. If the pop closes weakly, or falls back below EMA20 within a session or two, call it provisional or failed.

Stop reference: the pop day's low or the low of the tightening.

Action: **BUYABLE NOW** on the pop close or the next session, when the entry rule in [reporting-and-risk.md](reporting-and-risk.md) is met. If price has already run away from the pop, use **WATCH** for the first EMA Crossback.

## 3. EMA Crossback

Kell: "Pullbacks to key moving averages. Where strong stocks pause before the next leg up."

Definition used here: after a Wedge Pop or an established advance, the first or an early pullback into the EMA the stock respects (10 or 20). The pullback holds that EMA (no decisive close below it), then a support or resumption bar appears.

Evidence:

- EMA10 above EMA20, or crossing up. Kell's daily up-cycle marker (`daily_up_cycle`) strengthens it.
- EMA20 rising or flattening.
- The pullback comes on lighter volume.
- Price is within about 0.5 ATR of the EMA (heuristic), or briefly undercuts it and closes back above.
- A support bar that closes in the upper part of its range.

Trigger: the support bar at the EMA, or a break above its high.

Stop reference: just below the low made at the EMA. Kell buys support against the 10 or 20 EMA "and will use that low as my stop".

Penalties: repeated deep tests, heavy-volume closes below EMA20, a falling EMA20, or a pullback that slices through to SMA50.

## 4. Base 'n Break

Kell: "Constructive consolidation followed by continuation. How to identify trend continuation vs. failure."

Definition used here: an advancing stock rests in a constructive range, then closes above the range pivot.

Evidence:

- An objective pivot.
- Quiet consolidation: tightening ranges, lighter volume (stocks that "consolidate/rest on low volume"), and support from the respected EMA and preferably SMA50.
- A breakout close above the pivot with expanding range or volume (heuristic: RelVol of 1.3 or more is strong).
- Leadership versus the index.

Base length: Kell publishes no minimum. Multi-week bases are generally more reliable. Accept a short flag only in a stock that led the latest index advance.

Failure: a close back inside the base within one or two sessions makes the breakout failed or provisional.

Stop reference: the breakout pivot or the breakout day's low. Kell uses "the breakout pivot or day's low as my stop".

Distinguish an early base from a late-stage base after a mature run.

## 5. Exhaustion Extension

Kell: "The climactic top. Identifying when a trend has gone too far, too fast — and acting on it."

Evidence:

- A mature advance followed by acceleration: consecutive wide-range up days, gaps, climactic volume.
- Price stretched far above EMA10 (heuristic: `Ext10 >= +2.0` or `Ext20 >= +3.0` ATR).
- A weekly close far above the weekly EMA10 (`weekly_trend`) makes it stronger.

Action: **TRIM / EXTENDED** for holders. Kell sells "into extensions from the Daily 10EMA" in pieces and uses no fixed targets. No new buys. Not an automatic short.

## 6. Wedge Drop

Kell: "The downtrend signal. When breakouts roll over and a new downtrend begins. How to exit before the damage."

Definition used here: after an advance, often after an Exhaustion Extension or a failed breakout, the first decisive close below the EMA the stock respects, and especially below both EMA10 and EMA20.

Evidence:

- `ema_events.latest_close_below_ema10_and_ema20` is recent, after many closes above EMA20.
- A close near the day's low, above-average volume, lower highs, EMA10 rolling over, weakening leadership.
- The stronger version breaks EMA20, bounces weakly, is rejected at the EMAs and resumes lower.

Action: **DEFENSIVE / EXIT RISK** for longs. Kell uses "the 10/20EMA as a trailing stop" and exits when "the reason for buying is no longer present". Do not recommend a short unless the user explicitly asks for bearish analysis.

## Transitional charts

When evidence spans stages, name one primary stage and one secondary or developing stage. Common transitions: Reversal Extension to Wedge Pop, Wedge Pop to EMA Crossback, EMA Crossback to Base 'n Break, Exhaustion Extension to Wedge Drop. Reduce confidence when the transition lacks a confirmed trigger.
