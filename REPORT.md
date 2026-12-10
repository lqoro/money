# Trencher live report

Updated 2026-12-10T13:04:50Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 274 routine calls and 0 plan-limit hits in 48h
- Watch log: 60 coins being followed, 3731 filed, 0 would-buys (6h follow, sampled every 2 min)

## Scorecard (after fees)
- 22 closed, 3 won (14%), net $-25.79
- Per trade (expectancy) $-1.17; avg win $+1.43, avg loss $-1.58
- Gross $-6.96; costs $18.83 (fees $14.66 + slippage $4.17), on top of a gross loss
- Give-back: peaked 1.36x on average, banked 0.86x
- Hit 1.5x+ and still closed red: 2
  - CPU peaked 1.63x, $-0.43  
    CA `5JbRYEz844bwnKbGx4dRHhrJ6zjrJ194CKdDXtzwgaXo`
  - FLOAT peaked 1.64x, $-0.76  
    CA `Bv1a7cEj5aRnJQhMw4kRQqAFesMSd5LwcDnUzq52BMmr`
- By exit:
  - time stop: 10, 1 won, net $-8.24, fees+slip $8.34, peak 1.22x → 0.87x
  - stop loss: 9, 0 won, net $-21.73, fees+slip $7.78, peak 1.08x → 0.65x
  - trailing stop: 2, 2 won, net $+4.21, fees+slip $2.04, peak 3.32x → 1.72x
  - other: 1, 0 won, net $-0.03, fees+slip $0.67, peak 1.4x → 0.99x

## Open positions
- none

## Recent trades
- 06:19Z CLOSE AAPLCAT -31% ($-3.14), fees $0.73  
  CA `GYKnd6jGUSQoBUnj6LdGCBtCWYDgr2Zd6QwNPcy5pump`
- 07:37Z BUY ANAKIN $10.01, fees $0.36  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 08:22Z SELL ANAKIN for $8.58, fees $0.34  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 08:22Z CLOSE ANAKIN -14% ($-1.43), fees $0.70  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:10Z BUY ANAKIN $10.00, fees $0.36  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:55Z SELL ANAKIN for $7.98, fees $0.33  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:56Z CLOSE ANAKIN -20% ($-2.02), fees $0.69  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 20:22Z BUY Slingoor $10.00, fees $0.39  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`
- 20:24Z SELL Slingoor for $7.14, fees $0.34  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`
- 20:25Z CLOSE Slingoor -29% ($-2.86), fees $0.74  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`

## Last closes
- HYPERCHAN: -5% ($-0.49), time stop: 45 min and only 1.05x  
  CA `3ApVr1xphYMpi9dn3rpqU4hwvpmCQDVwxET1rdCDpump`
- PILLSEY: -31% ($-3.59), stop loss -20% hit (0.78x)  
  CA `J5jxG3PFaWpj6BLEQExyC6FSqSvaTKNdQ9G3sZwBpump`
- Leverhedge: -3% ($-0.32), time stop: 76 min and only 1.06x  
  CA `FWatMYieKhRuJ1yuTcmVG1njRhZWwqHwjR11pBympump`
- PAWCAT: +1% ($+0.07), time stop: 45 min and only 1.10x  
  CA `762ZqBCd5m2q3QJ5UPkFL5rqdEUeygNkfTZrpGEZpump`
- BLUE: -30% ($-2.98), stop loss -20% hit (0.78x)  
  CA `CPoGSmcjprCvzA2MFYLJMpQkGjmgVzKg4RVwMdrzpump`
- SIS: -31% ($-3.31), stop loss -20% hit (0.76x)  
  CA `FdKdpz11GsTofLaNiddrhxrsE4APZYSSfLFqQ9YKpump`
- AAPLCAT: -31% ($-3.14), stop loss -20% hit (0.76x)  
  CA `GYKnd6jGUSQoBUnj6LdGCBtCWYDgr2Zd6QwNPcy5pump`
- ANAKIN: -14% ($-1.43), time stop: 45 min and only 0.94x  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- ANAKIN: -20% ($-2.02), time stop: 45 min and only 0.88x  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- Slingoor: -29% ($-2.86), stop loss -20% hit (0.79x)  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`

## Last scan
- 13:04Z: 4 coins, 4 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 13:01Z HOLD (DIP, $1,277,700 mcap, $3,590 5m vol): REJECT, LP only 34% burned/locked (V2, V3, V6)  
  CA `qrzxt6CX2C9HNefCEhjTotiHa7FyEFy5Ji7DMKRpump`
- 13:01Z HYPNOTOAD (MIGRATED, $67,512 mcap, $4,537 5m vol): REJECT, Top 10 hold 30.6% ex-pool (>25%) (V13)  
  CA `4EGLtq4btMyUajdAsbgNLVUzvspCQkTogTfo7zPcETCH`
- 12:46Z TWODRAWERS (MIGRATED, $34,096 mcap, $8,314 5m vol): PASS at conviction 2, PASS: twodrawers is 26 minutes old, flow is below pace, and it's a vamp field where it isn't the leader. Blockers: "too new", "flow below pace", "split crowd". Wait. (V1, V3, V6)  
  CA `6wXyBKNPNCEFygKEFkL1yS726s8DaGTipfHmXG85m1BJ`
- 12:41Z QEPE (DIP, $800,955 mcap, $14,750 5m vol): PASS at conviction 3, PASS: mid-range DIP, no printed higher low within 12%, and the site is a 1.5-day-old explorer lookalike that doesn't show this CA. Blocker "mid-range" (V1, V3, V6).  
  CA `A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL`
- 12:38Z TWO (MIGRATED, $2,158,770 mcap, $5,991 5m vol): PASS at conviction 3, PASS: TWO trades at 0.45x its hourly pace with sellers two to one, and no live story behind it. Blockers: flow below pace, bottom-buy theme gate. (V1, V6)  
  CA `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump`
- 12:30Z RUNEBELL (MIGRATED, $40,623 mcap, $2,153 5m vol): REJECT, Top 10 hold 32.6% ex-pool (>25%) (V13)  
  CA `HyqD2h4a4tKgLnMeQEtDtf8CRkYpzjk7wetoVcAhpump`
- 12:16Z HOLD (DIP, $1,132,044 mcap, $2,376 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.46x the hour's pace, under 0.6x)  
  CA `qrzxt6CX2C9HNefCEhjTotiHa7FyEFy5Ji7DMKRpump`
- 12:16Z HYPNOTOAD (MIGRATED, $58,689 mcap, $4,538 5m vol): REJECT, Top 10 hold 28.0% ex-pool (>25%) (V13)  
  CA `4EGLtq4btMyUajdAsbgNLVUzvspCQkTogTfo7zPcETCH`
- 12:02Z BUDDY (FINAL_STRETCH, $13,462 mcap, $4,522 5m vol): PASS at conviction 3, PASS: BUDDY is a +71% 5m spike in a 16-copy dog field, with $4.5k 5m flow and a website that points at a BTC transaction. Chasing, and the story isn't on the radar.  
  CA `5Y7PUzZbSQbzgDjtPh69wTGZERd5EX5oMmvECU5METCH`
- 11:59Z SC (MIGRATED, $252,280 mcap, $4,030 5m vol): PASS at conviction 2, PASS — 5m flow is $4.0k at 0.73x the hourly pace (under the $10k bar), no breakout printing, cat theme fading. Farm until proven otherwise. (V1, V6, V13)  
  CA `J8xJDFv4WL4JaFqWqiEwmE5NY44mYcCH7ZxjxmeJJXbU`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 55, ran 9, dumped 41, flat 3, open 2 (saving losses: keep it)
  - ran: TITCOIN up to 1.6x  
    CA `DrwU1kpogCaEXETzfJUSuqCdBYNqCaJPnUyD6DoCRvZG`
  - ran: ICG up to 1.94x  
    CA `Cov9gqJS1HZijHTSoDFtpQZ2FMocBmAuC8xVFq3gMiCG`
  - ran: NOTHING up to 1.6x  
    CA `DBeuipgi8twJCRBKysC5fFDdtJWw6bN9FDZr8g7Ypump`
- flow below pace: blocked 35, ran 6, dumped 26, flat 1, open 2 (saving losses: keep it)
  - ran: NOTHING up to 1.6x  
    CA `DBeuipgi8twJCRBKysC5fFDdtJWw6bN9FDZr8g7Ypump`
  - ran: AMEP up to 1.55x  
    CA `GEYjEhRHQcvxU1qPoa4TvpE1NACGhQ5oBK4TfMUcpump`
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
- too new / sniping: blocked 33, ran 11, dumped 22, flat 0, open 0 (saving losses: keep it)
  - ran: Tailed up to 2.82x  
    CA `EqYLjp6VnVh1iMe6kiauLtQxRK112irzeuJdfMTApump`
  - ran: Cloudfart up to 1.81x  
    CA `FcE74BhsrixNsSBszAbsDJoogSgmBxf3zYR8ctSJpump`
  - ran: Engrave up to 1.81x  
    CA `5Xj6mbahDa2cBVs37GZ1EchDfSqALBwcTdXDW8vSpump`
- near the high / chasing: blocked 31, ran 4, dumped 26, flat 1, open 0 (saving losses: keep it)
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: QC up to 1.98x  
    CA `9bjzgPbgjgmKV7XAf3vaYwwvGDPFPbbR48avTi8Z2bTh`
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
- RugCheck danger: blocked 23, ran 3, dumped 16, flat 3, open 1 (saving losses: keep it)
  - ran: AMERICA up to 1.51x  
    CA `7EK4WVCMmr5pRhfCSnDb7uXzseFKL8Yf48grRvCupump`
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: QNTS up to 1.73x  
    CA `BBMpZ9mse6hiG2SyWVBSgZFwNqRQSoZ8PaarMzvZpump`
- other: blocked 12, ran 4, dumped 7, flat 1, open 0 (mixed)
  - ran: Tamtry up to 2.26x  
    CA `jEmmHvxtPyp8RxSxuXKenZH5dGqFVB3piotA84ipump`
  - ran: FomoPay up to 2.02x  
    CA `Agp5NRZeR3HVKq2zTfd2HWwMR7H8tJRwk4zet2Jmpump`
  - ran: 401P up to 1.55x  
    CA `4qVQGS7ebgknk1KuJi7RW9Fdtm1UKVUv54a63Uyvpump`
- bundles over the line: blocked 12, ran 0, dumped 11, flat 0, open 1 (saving losses: keep it)
- falling knife (code): blocked 12, ran 2, dumped 9, flat 0, open 1 (saving losses: keep it)
  - ran: Shitcoin up to 1.55x  
    CA `26fF1MMy3w1m2VniEcGDX1W9a2bUG412LsSWgERQpump`
  - ran: SHRINCS up to 2.31x  
    CA `4r4ohWwRwi4hnb69BbKuE3yH7P63RtVCywA6CrARpump`
- falling knife / no higher low: blocked 9, ran 1, dumped 4, flat 3, open 1 (saving losses: keep it)
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
- thin 5m volume: blocked 7, ran 1, dumped 5, flat 1, open 0 (saving losses: keep it)
  - ran: smol up to 1.59x  
    CA `DjX2YyVube5P5mRWj6pn22AHMxV3KExyJGGA9fgWpump`

## Daily review (2026-12-10, claude-opus-5-5)
No edge after costs yet. All 172 settled coins average -5.8% net on the simple plan (1.5x take-profit / -20% stop) against a 9.5% average round-trip cost. No setup or stage comes out positive. Before costs, the coins that passed the checklist (+6.3%), FINAL_STRETCH (+6.3%) and MIGRATED (+4.9%) are slightly positive, so cost is what's killing these trades, not entries. That is the same story as the 22 real trades, where $18.83 of the $25.79 loss was fees and slippage. The routine model made zero would-buys out of 86 reviews, so there is nothing to compare against the coins it passed on. The real comparison is checklist-pass (-3.2%) vs checklist-fail (-8.5%). With n=86 per arm and outcomes spread across roughly -30% to +40%, that 5pp gap is about one standard error, which is noise. DIP is the only result that looks real, and it says don't trade DIP.
- finding: Costs are bigger than any signal. Average round-trip cost is about 9.5% on every setup (9.5-9.7%). Before costs: all +3.7%, MIGRATED +4.9%, FINAL_STRETCH +6.3%, checklist-pass +6.3%, checklist-fail +1.0%, DIP -10.7%. After costs, every bucket is negative.
- finding: DIP is bad: n=17, 5.9% ran (1 coin), 70.6% dumped, 0% hit 2x, median peak 1.21x, net -20.2%. It is the worst bucket by far, and 0/17 hitting 2x is hard to blame on noise. It matches the earlier note that dips with fading volume are falling knives.
- finding: MIGRATED: n=107, 31.8% ran, 57.0% dumped, 24.3% hit 2x, median peak 1.36x, net -4.6%. It's the biggest bucket and closest to break-even after FINAL_STRETCH.
- finding: FINAL_STRETCH: n=48, 37.5% ran, 62.5% dumped, 27.1% hit 2x, median peak 1.30x, net -3.4%. Highest run rate and highest dump rate together, so the outcomes are all-or-nothing.
- finding: The checklist helps a little and the sample can't confirm it. Pass: n=86, 34.9% ran, net -3.2%. Fail: n=86, 26.7% ran, net -8.5%. The 5.3pp gap is within about 1 standard error at this n.
- idea to test: Drop DIP: setup == DIP -> skip. Check it holds on the full week (need n >= 50 DIP to call it closed). If it gets kept in any form, test only drawdown 40-55% with 5m volume >= 1h pace and buy ratio >= 0.55, and expect it to fail.
- idea to test: Cost gate: skip when estimated round-trip cost for the planned size > 5%. Equivalently, require liquidity above whatever level gives <= 5% cost. Break even before costs is about +5-6%, so this decides whether anything can work. Report net by cost bucket (<5%, 5-10%, >10%).
- idea to test: Size test: recompute net_pct at $25 and $50 buy sizes. If cost is mostly a fixed per-trade fee, larger size lowers cost %. If it is pool slippage, it won't. Every "is there an edge" answer depends on which one it is.
- idea to test: Two exit plans side by side on the same price paths: (a) current 1.5x / -20%; (b) sell half at 2x, stop -30%, rest on a trailing 35% from peak, with time stop at 6h. 22.7% hit 2x and the tail reaches 10-24x, so a 1.5x cap may be giving away the only edge. Count the loss when both levels are crossed between samples, as now.
- idea to test: MIGRATED by mcap band: setup == MIGRATED AND checklist == pass. Compare mcap 30-70k vs 70k-11M (V6 floor). Also compare age_hours <= 2 vs 2-12. Require 5m volume >= $10k in both.

## Rules it changed from results and skips
- 11-02 23:38Z tightened: DIP gate: flow at least 0.7x the hourly pace plus a printed higher low (DIPs 0 for 5 (-$6.70), every one bought before the higher low held (HEXN x2, SIS, Something, Leverhedge). The code line is now aligned to the owner's 0.7x.)
- 11-02 23:38Z dropped: Never-green cut at under 0.92x in the first 10 minutes (It works as a tighter stop than the owner's code-enforced 20%, which I was told not to set. Replaced by a thesis exit (sell when the printed higher low breaks) plus the existing time-based check at minute 10 (under 1.05x with flow under pace).)
- 11-02 23:38Z added: Thesis exit: sell when the printed higher low the entry rested on breaks (HEXN #2, SIS and AAPLCAT all broke the higher low first and then slid through the stop to -27% to -31%. This exit is set by structure, not by a percent.)
- 11-03 02:40Z tightened: Entries above ~$1M mcap (was capped at 7; now a probe at most, and only with a breakout printing) (10 trades above $1M: Something, CATBOT re-entry, FLOAT, HYPERCHAN x2, Leverhedge, PAWCAT, AAPLCAT, ANAKIN x2. Only one closed green, PAWCAT at +0.7%; the rest lost between -3% and -31%. Only FLOAT got past 1.3x, and it gave it all back. This goes below the owner's 7 floor for this band only. 10 samples with one scratch win is the strongest pattern in the book, and on a ~$74 wallet each of these was mostly fees. The floor still stands under $1M.)
- 11-03 02:40Z added: Buy close to the structure: entry within ~12% above the printed higher low, otherwise PASS 'mid-range' (The 20% stop is set by the owner, so I fix the entry instead. The 9 stop exits filled at -59, -38, -36, -27, -31, -30, -31, -31 and -29%, about -35% on average after fees and gaps. HEXN #2, with its invalidation 13% under entry, was the smallest of them. Entering near the level lets the thesis-break exit fire before the price gaps through the hard stop.)
- 11-03 02:40Z dropped: All retired fee/size/minimum-position fragments (The code fee check owns this now (target must pay 3x the round trip, round trip capped at 20% of the position), so per the owner's instruction these are no longer learned rules.)
- 11-03 05:41Z tightened: DIP flow gate set to ≥0.7x hourly pace (owner gate, also the code param) (DIPs 0 for 5, −$6.70. Falling-knife (code) skips: 30 blocked, 5 ran, 22 dumped. The owner's Oct 30 note sets 0.7x.)
- 11-03 05:41Z dropped: All retired fee/size/friction/minimum-position text (Code now enforces the fee check (target ≥3x round trip, round trip ≤20% of the position), so these notes are removed from the rules.)

## Recent lessons
- [2026-10-30 10:53] Expected: HYPERCHAN, the clean flow leader of the HYPE meta at about $2M, would break its 4-hour range and run toward $3M. What happened: it peaked at 1.18x, never broke out, and the 45-minute time stop sold it at 1.05x on market cap, which is still a 4.9% loss after fees. The shallow-band leader rule did its job (clean holders, real flow, no dump), so it stays. What failed was the clock: my written rule is to exit if still under 1.0x at 45 min, but this one closed green on market cap, and a 1.5x move on a $2M coin rarely happens in 45 minutes (V1 talks about small new pairs, V6 about $70k–$11M runners). Next time, for MIGRATED entries above about $1M that are holding their range, give the time stop more room (about 90 min) and still exit if price closes back under the range low. One flat scratch is a sample of one, not a reason to drop the setup.
- [2026-10-30 21:37] Expected PILLSEY, the flow leader in the pump.fun meta at $125k 5m, to break its $414k high toward 1.5x; it peaked at 1.32x, never reached initials, fell back through the -20% stop inside 18 minutes, and the half-hold on review only made the loss bigger (-31%). It sat about 20% under the high, so it passed my pullback rule, but I bought right after a +31% five-minute candle at 4.2x the hourly pace, which is chasing a spike, not buying a pullback (V1, V6), and it fits my "near-high skips mostly dump" data. Next time a coin that is up more than ~25% in the last 5 minutes counts as "chasing" even if it's 20% off the high: wait for that candle to retrace and a higher low to form. And once a trade has hit ~1.3x, an early-shakeout stop review sells all of it instead of trimming half.
- [2026-10-31 19:21] Expected: a clean DIP on the proven Leverhedge original (top 10 at 4.6%, a higher low holding, buys 0.73 of the 5m flow) would retest the $1.71M high, with initials at 1.5x (V1 big buys on a dip, V6/V13 clean holders). What happened: it peaked at 1.28x, just under my 1.3x break-even trigger, then faded, and I used the over-$1M extension to hold past 45 min. The time stop sold it at 76 min at 1.06x mcap, which came out -3.2% after fees. This confirms the time-stop rule and refines the extension: "green on mcap" now means at least 1.08x so the ~5.5% round trip is covered, otherwise exit at 45 min. One near-miss at 1.28x isn't enough data to lower the 1.3x break-even trigger.
- [2026-10-31 22:25] Expected: PAWCAT, the clean cat-meta flow leader 24% off its high, would break the $4.05M high toward ~$5M. What happened: it peaked at 1.11x, never got near the $4.05M break, and the 45-min time stop closed it flat (+$0.07). That fits my shallow-band cap and my "target at least 1.5x" rule: a $3M coin needing a high break plus extension was a slow 1.3–1.6x idea at best. So the rule stays and the stop worked as intended (V1). Next time, on $3M+ migrated coins, rate the trade on how far the first resistance is ($4.05M = 1.32x, under the 1.5x initials target), not on the extension past it, and PASS with blocker "target below initials" unless the break is already happening.
- [2026-11-01 03:30] Expected: BLUE, the flow leader in a 14-coin same-ticker field, would bounce off its 0.618 base 36.6% below the high. Instead it never went green (peak 0.99x), the stop review fired at 11 minutes, and I closed at −29.8%, worse than the −20% stop. That makes 6 of 6 stop reviews closing worse than the stop. This confirms two of my rules. "Confirm the entry": a fib touch with fading pace is a guess, not a printed higher low (V1, V6). "Stop review defaults to SELL": a probe that never went green should be sold at the stop with no review delay. A noted bundle cluster plus fading pace is a PASS, not a probe, because a 14-copy vamp field splits the crowd even for the leader (V1, V3).
- [2026-11-01 05:24] Expected: SIS, the original SpaceX "SI" rebrand coin, to bounce off a higher low at 0.000679 to 1.5x initials, with $42.5k on the 5m at 1.16x pace and clean holders. What happened: it peaked at 1.01x, broke the higher low within 11 minutes, and the stop review read narrative_dead and sold at −31% for −$3.31, which makes DIPs 0 for 5. This confirms my rules that a DIP needs a confirmed higher low and that stop reviews sell at once (V1). It also confirms that a story already half-priced at $760k after $3.2M of 24h volume is a crowd leaving, not arriving, so next time a DIP whose catalyst has already printed (a news rebrand) rates a probe at most until the reclaim above the pullback high prints (V1, V5).
- [2026-11-01 06:19] Expected AAPLCAT, 36% off its $1.8M high with a printed higher-low base, clean holders and $12.6k on the 5m, to retest the peak at about 1.57x. It peaked at 1.01x, broke the 0.000981 higher low, and the "unclear" stop review sold at −31% instead of −20%. That makes 7 of 7 stop reviews closing worse than the stop. This confirms my existing rules rather than adding a new one: the proven band needs 5m at or above the hourly pace and a meta with the crowd still arriving (V1, V6). I bought with pace under the hourly average and a cooling meta, so next time a band entry with flow below pace is a PASS (blocker "flow below pace"), not a probe, and a broken higher low sells right away.
- [2026-11-02 08:22] I expected ANAKIN, the clean 5m-volume leader 34% off its $6.05M high with a 63% buy share, to retest the high for about 1.5x. It never reached 1.05x, the time stop sold it at 0.95x on mcap, and fees plus slippage turned that into −14%. I took the buy share as the bounce and never saw a printed higher low, so the money shape was only half there. The lesson backs my existing rule, not a new ban: a buy share is not a higher low (V1 says big buys on a dip are bullish, but only once they hold a level). Next time a MIGRATED dip buy needs a printed higher low above the hourly low before entry, and the 45-minute time stop did its job by cutting it small.
- [2026-11-02 10:56] I re-entered ANAKIN at $4.49M expecting a breakout through the 0.0043 range high to carry toward a retest of the $6.05M peak. That target was only 1.35x away, so I sized it as a probe. It peaked at 1.08x, failed back into the range and hit the 45-minute time stop at 0.88x for −20%. This was my second loss on the same coin and it backs my existing re-entry rule rather than adding a new one: buying back a coin that already burned me needs it to reclaim its prior high (here the $6.05M peak) with flow at or above pace, and a range-high break 1.35x under that peak is a mid-range entry (V1 plan the exit, V6 only trade when everything lines up).
- [2026-11-02 20:25] I expected Slingoor, a clean MIGRATED leader with $25k of 5m flow at pace and a 0.77 buy share, to retest its $408k high from $304k. It never went green (0.98x peak) and hit the -20% stop in 2 minutes, a -$2.86 probe. My own thesis admitted there was no printed higher low after a peak only 6 minutes old, so this confirms the money-shape rule: buy share and flow are not structure (V1, V6). Next time a MIGRATED pullback with no higher low above the hourly low is a PASS with blocker "no higher low", not a probe. This is one loss, so it adds no new ban beyond the rule I already have.

## Meta right now
Trencher: The trenches are trading fresh pump.fun dog and animal concepts under about 3 hours old, plus a thin wave of names about the trenches themselves, while most older movers are bleeding. Dog/animal is the one rising theme: The First Crypto Dog (BUDDY, 0.2h old, +178% 1h, $14.8k cap, 69% buys, $4.0k 5m) leads. HypnoToad shows the vamp pattern: the pumpswap original (4EGL..., +20% 1h, 53% buys, $5.1k 5m) is holding, and the pumpfun copy (87Aw...) is down 82%. The trench-name theme is small: TRENCHES (+17% 1h, 70% buys, $10k cap, $2.2k 5m) is the only one of these holding, while CONFESS fell from $79k of 1h volume to $1.5k of 5m volume and is down 22%, so it is fading. Older names are fading or dead: INGOT (-72% 1h, $10 of 5m volume), SoulDesk, 2027, Asami, Justice for Pablo, and HOLD Act (14h old, $1.1M cap, -25% 1h, 98% buys on only $2.4k 5m, a policy-named coin that needs a political-ties check). The crawler's Trump, Fed and Quantum headlines don't show up in these movers, and its Quantum Pepe, TwoStrangers and Tappr figures don't match scan_movers, so I'm not using them. Nothing here clears the $10k 5m bar, so these are research only, not buys: BUDDY first, then HYPNOTOAD (4EGL...), then TRENCHES, each with holder, dev and bundle checks before any size. Not financial advice; paper only.

## Moving most in its scans, last 30 min (1h volume)
- TWO: $158,736 1h vol, $2,180,089 mcap, -8% 1h  
  CA `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump`
- QEPE: $148,334 1h vol, $783,756 mcap, +33% 1h  
  CA `A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL`
- TWODRAWERS: $133,281 1h vol, $35,346 mcap, +46% 1h  
  CA `6wXyBKNPNCEFygKEFkL1yS726s8DaGTipfHmXG85m1BJ`
- Snowball: $114,274 1h vol, $17,965 mcap, -28% 1h  
  CA `EEs92bG1KTFK3qTzWSd436MrBonJqbRs4wsnqMUepump`
- TWODRAWERS: $106,164 1h vol, $3,619 mcap, +10% 1h  
  CA `EsqvBDeWoxgajm8JEhqDu3FceutYoiYuSzVRLsQ7pump`
