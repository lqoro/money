# Trencher live report

Updated 2026-12-04T09:32:43Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 327 routine calls and 20 plan-limit hits in 48h
- Watch log: 52 coins being followed, 3991 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 09:32Z: 6 coins, 6 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 09:29Z OPCAT (DIP, $181,285 mcap, $2,651 5m vol): PASS at conviction 3, PASS: OP_CAT is a DIP at 44.5% off its $327k peak, but the cat theme runs at 0.68x its hourly pace, the owner's bottom-buy gate needs 1x, and no catalyst printed. Blocker: "theme volume below pace". (V1, V13)  
  CA `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh`
- 09:20Z SI (MIGRATED, $48,507 mcap, $20,988 5m vol): PASS at conviction 2, PASS: chasing spike, 8 minutes past migration, no higher low. Blocker "chasing spike" (5m volume 5.7x pace, 5m candle -16.5%). (V1, V6)  
  CA `GCgWQ21gwAF7YejX6o4P7h51kswCiyP7rTbcMd187wtJ`
- 09:10Z Jesus (MIGRATED, $444,222 mcap, $12,594 5m vol): PASS at conviction 3, PASS: flow below pace, no breakout, and a 11-copy "so did Jesus" field splits the crowd. Not a probe. (V1, V6)  
  CA `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump`
- 09:05Z Banger (MIGRATED, $39,329 mcap, $7,186 5m vol): REJECT, Top 10 hold 26.2% ex-pool (>25%) (V13)  
  CA `A28Pp7bx9GxAEFTEb9Yn4582f2g1yvXYjaJjrzzpump`
- 08:24Z Jesus (DIP, $224,785 mcap, $7,676 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.51x the hour's pace, under 0.6x)  
  CA `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump`
- 08:19Z Lucy (FINAL_STRETCH, $20,087 mcap, $1,539 5m vol): REJECT, 5m volume $1,539 is dead (<$2,000) (V1)  
  CA `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump`
- 08:19Z Banger (MIGRATED, $56,812 mcap, $4,543 5m vol): REJECT, Top 10 hold 27.9% ex-pool (>25%) (V13)  
  CA `A28Pp7bx9GxAEFTEb9Yn4582f2g1yvXYjaJjrzzpump`
- 08:12Z OPCAT (DIP, $130,141 mcap, $3,338 5m vol): PASS at conviction 3, PASS: bottom buy on a theme that isn't moving. Cat meta runs at 0.95x its hourly pace, no catalyst, and entry is ~89% above the higher low. (V1, V6, owner bottom-buy rule)  
  CA `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh`
- 08:06Z Schrödinger (MIGRATED, $175,543 mcap, $69,812 5m vol): REJECT, Bundles: 2 linked wallet cluster(s) hold 80.3% of supply (>20%) (V17)  
  CA `9DReGGDKtFHbiB3dBiTQLpuoEiSBcWMHFyMPCdZVpump`
- 07:55Z KROOBERT (MIGRATED, $77,653 mcap, $5,114 5m vol): PASS at conviction 3, PASS: target too close (the $91k peak is only 1.17x away), mid-range entry 30% above the printed higher low, and a 0.99h-old migration still bleeding off its spike. Copycat ticker with a CA the site doesn't show. (V1, V3, V6)  
  CA `5mY22SG46PY6nnawsqM6E4HL2fh1ECKNRqiEFd2Ppump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 45, ran 3, dumped 40, flat 1, open 1 (saving losses: keep it)
  - ran: LIANG up to 1.68x  
    CA `h649hRTwuLGWh68BzEq8EZqburVdLoiX8ckRcV3pump`
  - ran: XD up to 1.62x  
    CA `2P3wTPT3NawZXrNigzkPe2hQs8a77FURACUttyEMpump`
  - ran: QUBITS up to 1.58x  
    CA `2m9EQzaCtXHE9U8fzNPXnvjYBnCu5dtbsU1xAyYLpump`
- near the high / chasing: blocked 40, ran 8, dumped 31, flat 0, open 1 (saving losses: keep it)
  - ran: PRESS up to 2.29x  
    CA `12QViARZuCwnvpKxMf7LnWrHVrnwHoKNV8KJhH6wpump`
  - ran: BFT's Legacy up to 2.2x  
    CA `CErNiZYiLPJEtWd5GD4JTYbYMHgkoXAy8mvCHAxQpump`
  - ran: GIGAPILL up to 1.68x  
    CA `7pUEvMgHXN9osYrNQSQWXLZKYShafmnfrzWEE9Xrpump`
- flow below pace: blocked 36, ran 9, dumped 24, flat 1, open 2 (saving losses: keep it)
  - ran: R.I.P-Buffett up to 1.53x  
    CA `3RZeRUhQVALrP8uZ8X7VsobF49EzxDemdN4NCqqSpump`
  - ran: BUFFETT up to 1.55x  
    CA `HU4p5DG7Mh2f5YNr368SziociRYec5vQcDJNWFfopump`
  - ran: MUSKDI up to 1.56x  
    CA `7FTXtipUx2wjSSEwzAgHLRrKxEtJsEipX4qj4nfcpump`
- too new / sniping: blocked 29, ran 5, dumped 24, flat 0, open 0 (saving losses: keep it)
  - ran: CKIT up to 1.72x  
    CA `Gqr6EdyfKTxjVKGg2wMFEuWH4n45YtoFBWs5L4qupump`
  - ran: BALUN up to 3.77x  
    CA `Gq5eW7Mog4tAizybKLjdkZqtpp4XpWbVzCNEeBuvVnxz`
  - ran: JEW up to 2.05x  
    CA `7zQJq9wkH76egyhpdvVgPXbGqSHvb8jcemNhHkDTpump`
- falling knife (code): blocked 21, ran 1, dumped 19, flat 1, open 0 (saving losses: keep it)
  - ran: qOMPUTE up to 1.91x  
    CA `ADJXyxwPGhM2RcG8v8brVKAwiP4VrvXiJrHpYkwQpump`
- bundles over the line: blocked 20, ran 2, dumped 17, flat 1, open 0 (saving losses: keep it)
  - ran: QI up to 1.54x  
    CA `6BtodjPi4BaFPecCpKFxvSiwXLtsh4PmLJKUGqSycvi3`
  - ran: ELON up to 1.9x  
    CA `CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump`
- RugCheck danger: blocked 19, ran 4, dumped 15, flat 0, open 0 (saving losses: keep it)
  - ran: SI up to 2.15x  
    CA `4CojtjxHuk2eCeokxPYkteyNHMnc8hpnEhLRUeRepump`
  - ran: Neko up to 1.65x  
    CA `8YVwnrqKTCgo6Fzy5YEVby6DEj3Dx2GhDeE8SfHDyTd9`
  - ran: Sola-tan up to 2.81x  
    CA `CiFyofnScZUZPL61x72eg4grWQavESSGLiYNQLU3dCit`
- falling knife / no higher low: blocked 16, ran 1, dumped 14, flat 1, open 0 (saving losses: keep it)
  - ran: SLOP up to 1.56x  
    CA `SKa94xktNx5V9gd6mURuutmSf9rK41vr6MXXqLKpump`
- other: blocked 14, ran 4, dumped 10, flat 0, open 0 (saving losses: keep it)
  - ran: CI up to 1.94x  
    CA `8XmGkxLSWq4neFYT6a6iJFqwme5fR9AzNXZ89vewpump`
  - ran: mop up to 1.51x  
    CA `3yMDbF2zcw2RRiL9QiyUyFm4Cnnn66doRPZ8tqoUpump`
  - ran: HAMSTER up to 1.63x  
    CA `AFZ8nS744vgTPtsS37qTCipu9Dh2oGfrTrFZeJmcpump`
- dev share over 1%: blocked 12, ran 2, dumped 8, flat 1, open 1 (saving losses: keep it)
  - ran: KURO up to 2.08x  
    CA `ENvhv8MaUaKypZA184qYRinwBk8g18tvHeXyotvCpump`
  - ran: VAEL up to 2.73x  
    CA `Fa9ASfq1oTMkC9yVwXjFbHPCcdnkFZHy9aZ9DE1qpump`

## Daily review (2026-12-03, claude-opus-5-5)
Nothing has a positive edge after costs. Under the simple plan (sell at 1.5x or -20%), all 221 settled coins averaged -9.4% net against a 9.7% estimated round trip, so before costs they were about flat (+0.3%). The best groups before costs were FINAL_STRETCH (+4.9%, n=31) and coins the model reviewed and passed on (+4.2%, n=102). Costs wipe out both, and n=31 from one day dominated by one news meta (Buffett coins) is too small to trust: the error band is about ±5 points. I can't say whether the model's buys beat its passes, because it logged zero would-buys in 24h. Its passes averaged -5.5% net versus -12.8% for coins the checklist blocked, and it passed on the three best runners it saw: pup 21.4x, PQC 12.3x and SIE 8.7x. As of today the answer is no edge.
- finding: Costs decide everything. The average round trip is 9.7% for a $10 buy. A simple plan that wins +50% and loses -20% needs about a 43% win rate to break even at that cost. The best group's rate was 35.5% (FINAL_STRETCH).
- finding: By setup: FINAL_STRETCH n=31, 35.5% ran, net -5.2% (+4.9% before costs). MIGRATED n=160, 30.0% ran, net -8.4% (+1.3% before costs). DIP n=30, 0% ran, 3.3% hit 2x, median peak 1.11x, net -19.0% (-10% before costs).
- finding: DIP is the clearest failure in the data: 0 of 30 ran, 46.7% dumped and about 53% just sat flat and bled costs. The house rule that a deep dip on a strong narrative is still a buy has no support today.
- finding: The checklist helps a little. Coins it blocked (n=119) netted -12.8% with 71.4% dumped. Coins that reached the model (n=102) netted -5.5% with 56.9% dumped. The 7-point gap is about 1.5–2 standard errors: suggestive, not proven. Both groups hit 2x at about the same rate (22.7% vs 21.6%), so the checklist cuts dumps, not upside.
- finding: Peaks: the median peak is only 1.27x, yet 22.2% of all coins reached 2x at some point. The upside is a small fat tail. Because the 1.5x exit caps winners, the mean doesn't depend on a few outliers, but the plan also gives up most of that tail.
- idea to test: Drop DIP as a setup if the week matches today: setup == DIP has ran% < 10% and net < -10% over n ≥ 100. If so, retire the setup rather than retune it.
- idea to test: Cost-gated entry: only count candidates where the estimated round_trip_cost_pct ≤ 5%. Compare net% against the ungated group. Re-run the sim at $10, $25 and $50 notional to see whether fixed fees or pool slippage drives the cost.
- idea to test: Base case for the week: setup in {FINAL_STRETCH, MIGRATED} AND checklist passed. Report net% by mcap bucket (<$50k, $50–150k, >$150k) and age bucket (<0.5h, 0.5–3h, >3h). Promote only a bucket with ran% ≥ 43% and n ≥ 50 that is positive after costs.
- idea to test: Loosen flow below pace for testing: checklist passed except flow_ratio below pace, AND buy_ratio ≥ 0.55 AND 5m_volume ≥ $10k. Promote only if net% beats the base case.
- idea to test: Test removing near the high / chasing: compare coins blocked only for drawdown_from_high < X against the base case. Drop the rule if net% isn't worse.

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
The meta is thin and split, and the scan contradicts the crawler in places. Two themes repeat across movers: fresh absurdist or pun names (Simulation Inu, Banger, Funny Money, Cartoon Money, Naughty List) and person or name coins (Lucy, Jesus). Quantum/crypto-tech names (PQBTC down 63% on the hour, QI, OP_CAT on only $2k of 5m volume) and government/animal satire (SUZY, ACR at $3B with $687 on 5m) are fading or dead. Only two movers clear $10k on 5m: Simulation Inu ($22k, 61% buys, $51k cap, about six minutes old) and Jesus (So Did Jesus, $12.6k, +83% on the hour, $444k cap, but only 50% buys on 5m). Setups to research now: Simulation Inu for a full checklist pass, initials at 2x, stop below the launch range, probe size if the checks come back unclean; Jesus for the same pass, with conviction kept low because the flow is split. The crawler's numbers don't match the scan: Jesus is up 83% not down 34%, Banger is $40k with 45% buys, Lucy has $102 on 5m not $7k, OP_CAT buys are 64% not 33%, and Schrödinger's Dog (SCHR) is not in the scan at all, so I can't use it. Trump and dinner headlines are news, not flow, and no mover is riding them.

## Moving most in its scans, last 30 min (1h volume)
- Jesus: $189,704 1h vol, $444,222 mcap, +83% 1h  
  CA `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump`
- SI: $45,198 1h vol, $51,417 mcap, +21% 1h  
  CA `GCgWQ21gwAF7YejX6o4P7h51kswCiyP7rTbcMd187wtJ`
- OPCAT: $21,824 1h vol, $181,285 mcap, +47% 1h  
  CA `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh`
- Banger: $17,692 1h vol, $39,864 mcap, -11% 1h  
  CA `A28Pp7bx9GxAEFTEb9Yn4582f2g1yvXYjaJjrzzpump`
- gantry: $11,058 1h vol, $5,774 mcap, -1% 1h  
  CA `gantvf5v19wTrn6E6trASDnb2EtW5F7mJMELZMBw4h2`
