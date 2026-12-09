# Trencher live report

Updated 2026-12-09T01:39:23Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 333 routine calls and 0 plan-limit hits in 48h
- Watch log: 75 coins being followed, 3663 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 01:38Z: 4 coins, 3 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 01:39Z MAXI (FINAL_STRETCH, $12,970 mcap, $17,392 5m vol): PASS at conviction 3, PASS: four-minute-old copy in a 12-coin ticker field, last 5m candle +137%, no radar mention, no catalyst. Blocker: chasing spike and no catalyst (V1, V6, V13).  
  CA `7mpx3SGhvj3SpJzjM7dE3TkY6YT9JRzYYhC5L4THpump`
- 01:37Z RUMORS (MIGRATED, $114,635 mcap, $9,828 5m vol): REJECT, Bundles: 10 linked wallet cluster(s) hold 93.3% of supply (>20%) (V17)  
  CA `3UwrENcuTMYZfD7z4XGYkD9VKBG5m2Qs355TfbNrpump`
- 01:32Z UEI (MIGRATED, $602,718 mcap, $2,678 5m vol): PASS at conviction 2, PASS: 5m flow at 0.45x its hourly pace, the ticker is shared by 24 copies, and nothing is catalysing a bottom buy. Blocker: "flow below pace" plus "bottom buy: theme pace 0.58x, no catalyst" (V1, V6, V13).  
  CA `9djms1XRzFfGYBbZAnBKHtFHemJtmat9DDq2N4rZpump`
- 01:28Z bullieve (MIGRATED, $261,464 mcap, $3,710 5m vol): PASS at conviction 3, PASS: 5m flow at 0.69x pace, no catalyst, and the team's site doesn't show this CA. The crowd is leaving, not arriving. (V1, V3, V6)  
  CA `v6VrXG7w7ANDYfEBtQ2Y8Yegbmss4WCStGDinQepump`
- 01:19Z AMEP (MIGRATED, $1,030,373 mcap, $67,451 5m vol): PASS at conviction 2, PASS: chasing the spike at the top of a 16x hour. AMEP is the volume leader of a 24-copy political-party field, but it is 3% off its high after a +34% 5m candle, with no printed higher low and flow at 0.97x pace. Blocker: "chasing spike" (V1, V6).  
  CA `GEYjEhRHQcvxU1qPoa4TvpE1NACGhQ5oBK4TfMUcpump`
- 01:11Z Whopper (FINAL_STRETCH, $14,892 mcap, $9,636 5m vol): PASS at conviction 2, PASS: split crowd. Whopper is one of 18 copies, and WHOPPER leads the theme by 5m volume, not this coin. Top 10 at 21% and 5m flow under the $10k bar (V1, V3, V6).  
  CA `GnBDsNRJVHUmNP5A7HJqyFLy3pHs9X4QLYyyDmu3pump`
- 01:04Z WCAT (FINAL_STRETCH, $20,498 mcap, $21,097 5m vol): REJECT, Top 10 hold 28.3% ex-pool (>25%) (V13)  
  CA `D7QVV6hX38Jje1GPXoJoivDBtXEPwmiSdHhYeCK5pump`
- 01:01Z BITCAT (MIGRATED, $295,178 mcap, $2,625 5m vol): PASS at conviction 3, PASS: flow below pace (5m at 0.59x hourly, $2.6k on 5m), and the theme is fading. Twenty-three copies of one ticker, the leader is down 16.5% in an hour, and the site is a 0.3-day-old domain that doesn't show this CA. A bottom buy with no catalyst is a dead bag. (V1, V6, V13)  
  CA `EiM3h4mnZR9xuWysArnUSJoR577gWNxDfY2QLFTYpump`
- 00:51Z RUMORS (MIGRATED, $69,523 mcap, $9,579 5m vol): REJECT, Bundles: 1 linked wallet cluster(s) hold 77.8% of supply (>20%) (V17)  
  CA `3UwrENcuTMYZfD7z4XGYkD9VKBG5m2Qs355TfbNrpump`
- 00:47Z UEI (MIGRATED, $813,441 mcap, $5,054 5m vol): PASS at conviction 3, PASS: 9.9% off the high is inside the chase line, 5m flow is at 0.85x pace, and UEI is one of 22 copies with no catalyst. Blocker: chasing. (V1, V6, V13)  
  CA `9djms1XRzFfGYBbZAnBKHtFHemJtmat9DDq2N4rZpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 48, ran 7, dumped 39, flat 0, open 2 (saving losses: keep it)
  - ran: SAT up to 1.53x  
    CA `8nxmvwSQgw9v3j3XCsdQHhBw8uL1QBy3msjy5FdEpump`
  - ran: Washington up to 1.7x  
    CA `7tAKytCP2uCy4JunrEnkjET1freXopABM7fk3Dgjz3Eu`
  - ran: ZOGE up to 1.67x  
    CA `61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4`
- flow below pace: blocked 45, ran 5, dumped 34, flat 3, open 3 (saving losses: keep it)
  - ran: SCHROD up to 1.84x  
    CA `467MibxQuzAGcHPCyCrisDMkgq457Do2fR42E12qpump`
  - ran: BITCOINER up to 2.31x  
    CA `CKwQRjstPx26hpUQ4smZHAPziNTemFERyMq5qiwhpump`
  - ran: GYAT up to 1.57x  
    CA `91Nq6nJzGHPBoTxP4XxwxXmo3z8WnUrkdjr8XXN3pump`
- too new / sniping: blocked 37, ran 6, dumped 31, flat 0, open 0 (saving losses: keep it)
  - ran: B00B5 up to 2.5x  
    CA `H9WstqV6xgafTAy3sESr5xTMbmpTd6zXJon8fYztpump`
  - ran: SAT up to 1.53x  
    CA `8nxmvwSQgw9v3j3XCsdQHhBw8uL1QBy3msjy5FdEpump`
  - ran: Pseudonymous up to 1.73x  
    CA `9nxuKW9f5Sy1n2vbBcT7qjXGoYiuSZnpBsD9o3pEpump`
- near the high / chasing: blocked 32, ran 5, dumped 26, flat 0, open 1 (saving losses: keep it)
  - ran: Cockroach up to 1.6x  
    CA `GypF641gjmrUcpq7yUscUpqNQa1UVP6fJ8aYAttQiGmT`
  - ran: SCHROD up to 1.84x  
    CA `467MibxQuzAGcHPCyCrisDMkgq457Do2fR42E12qpump`
  - ran: AMC up to 1.88x  
    CA `3DuN1KoUwu3tq2YEax5ohh41aPZtXpeczT4V3HQtpump`
- RugCheck danger: blocked 25, ran 2, dumped 21, flat 1, open 1 (saving losses: keep it)
  - ran: CALL up to 2.74x  
    CA `Co4btUArXeb9EMYtVkjBisW7ct6n4P44SdKPMjjCpump`
  - ran: AMERICA up to 1.51x  
    CA `7EK4WVCMmr5pRhfCSnDb7uXzseFKL8Yf48grRvCupump`
- other: blocked 17, ran 7, dumped 10, flat 0, open 0 (mixed)
  - ran: Bog up to 1.58x  
    CA `8fXxZWYUjGozVrfdwC1Rfk8KLhdDHi8891jA7qgppump`
  - ran: CRYPTO up to 1.64x  
    CA `ESNaFc88jcTwq2S9UKcn3XkmpY3jP21fytUYGfvBGZX5`
  - ran: Even up to 2.06x  
    CA `5WmWUoRaA8VLgwpv4rjnbFEnchtbW6nnuXqYxKuYpump`
- falling knife (code): blocked 15, ran 3, dumped 12, flat 0, open 0 (saving losses: keep it)
  - ran: AXOLOTL up to 1.74x  
    CA `BftctwdVFddZUKLVxbdmnBf8S7v4ctMToLzSYZNHpump`
  - ran: PFP up to 1.58x  
    CA `HCXaBi8H7JT7BTVvLjKMZkugV9fC9w4BHyUAbpxipump`
  - ran: Shitcoin up to 1.55x  
    CA `26fF1MMy3w1m2VniEcGDX1W9a2bUG412LsSWgERQpump`
- bundles over the line: blocked 11, ran 1, dumped 6, flat 2, open 2 (saving losses: keep it)
  - ran: FISHBILL up to 3.29x  
    CA `9e3mYNHGRyAkY32n5zN4DEHGHnKMGeRnYWkodo9opump`
- falling knife / no higher low: blocked 3, ran 0, dumped 2, flat 1, open 0 (too few played out to judge)
- vamp / copycat: blocked 3, ran 0, dumped 3, flat 0, open 0 (saving losses: keep it)

## Daily review (2026-12-08, claude-opus-5-5)
No edge after costs. Every bucket in the last 24h lost money on the simple plan: all 197 settled coins averaged -11.4% net, and each setup and stage was between -10.5% and -14.3%. Before costs the plan is about flat (roughly -2%). The real killer is the ~9.5% round trip on a $10 buy: at 1.5x / -20% you need about a 42% hit rate to break even, and the observed rate is 24%. With n=197 (one day, correlated coins) the standard error on the average is about 2 points, so "negative" is solid for the plan as a whole. Sub-buckets like DIP (n=14) tell you nothing yet. The routine model logged zero would-buys, so its picks can't be compared with anything. The 108 coins it researched and passed on did slightly worse than the 89 the checklist cut (-12.2% vs -10.5% net) and hit 2x far less often (10.2% vs 25.8%). So the funnel is removing volatility, not losers. Keep watching. Nothing here justifies turning buying back on.
- finding: All coins (n=197): 23.9% hit the simple plan's +50% target, 70.6% hit the stop, median peak 1.26x, 17.3% touched 2x, avg net -11.4% with 9.5% avg cost. Before costs that's about -1.9%, roughly flat. Costs do almost all of the damage, which matches the live record: $18.83 of the $25.79 loss was fees and slippage, about $0.86 per trade, or ~8.6% of a $10 buy.
- finding: Break-even math: at a +50% target, a -20% stop and a 9.5% round trip, you need p*50 - (1-p)*20 >= 9.5, so p >= ~42%. Observed p is 24%. No setup comes close: MIGRATED 24.7%, FINAL_STRETCH 24.3%, DIP 14.3%.
- finding: By setup, all negative. MIGRATED n=146: 24.7% won, -10.9% net. FINAL_STRETCH n=37: 24.3% won, 75.7% stopped, -12.6% net. DIP n=14: 2 winners, -14.3% net. DIP has the highest median peak (1.37x), but at n=14 that's noise.
- finding: The checklist and the brain sort coins by variance, not by expected value. Checklist-failed (n=89): 25.8% hit 2x, -10.5% net. Researched and passed by the brain (n=108): 10.2% hit 2x, -12.2% net. The 2x gap (23 vs 11 coins, z≈2.9) is real for this day, but both groups lose money, and the rejected coins are younger and smaller, so they also rug harder.
- finding: In checklist_failed, hit_2x (25.8%) is above 'ran' (24.7%). So some coins hit -20% first and then ran: these young coins whipsaw through a 20% stop. A tight stop on sub-hour coins mostly buys stop-outs.
- idea to test: Cost gate: skip when estimated round-trip cost_pct > 5%. Then compare net by cost bucket (<5, 5–8, 8–12, >12). If the low-cost bucket is still negative, no entry rule will save $10 sizing.
- idea to test: Size test: re-run the sim at $10, $25 and $50 with each coin's pool cost model. If most of the cost is a fixed fee, find the size where cost drops below ~4%, then check whether the -20% loss at that size still fits the per-conviction loss budget.
- idea to test: Exit-shape test on the same entries: (a) the current 1.5x / -20%; (b) sell half at 2x and trail the rest 30% from peak, -25% stop; (c) sell half at 1.5x and trail the rest. Count the stop if the coin crossed it before the target. Only (b) or (c) can capture the 17% of coins that touched 2x.
- idea to test: Age split within MIGRATED: age_hours < 0.25 vs 0.25–2 vs 2–12. Expect the youngest band to have the fattest tails and the most stop-before-target whipsaws. Test a -30% stop for the youngest band against skipping it entirely.
- idea to test: V6 band: MIGRATED with mcap >= 70k and <= 11M, AND 5m volume >= $10k, vs MIGRATED with mcap 30–70k. Report n, win share and net for each.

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
The meta is thin. Fresh pump.fun/PumpSwap launches under about 1 hour old are where the volume is, but only one coin carries real flow. AMEP ("The American Party", $1.02M cap, $62k 5m, 74% buys, +1616% 1h, 0.9h old) is the only mover with serious 5m volume. It's a political-sounding name, so the first check is whether any politician posted its CA. It is already up about 17x in an hour, so chasing it is exit-liquidity risk. The next tier is Whopper ($12.9k cap, $9.8k 5m, 60% buys, 0.3h old) and GITCHECKR ($8.7k cap, $7.7k 5m, 58% buys, +412% 1h, dev-tool name that needs a GitHub/LARP check); both sit near the $10k 5m bar. Fading or dead: ButtInu (scan shows $1.1k cap, zero 5m volume, -99.65% 1h, so the crawler's $274k figure is wrong and it's not a setup), Cloudfart (21% buys), Mads (20% buys), FomoPay (-94%), and the mascot/cat copies (MOG and qCATS at zero 5m). Research only, nothing bought, holder/dev/bundle checks not yet run: AMEP only on a pullback that holds with buyers back in, invalidation under the prior 5m low, probe size at most; Whopper only if 5m holds above $10k through a dip, probe size at most. Not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- AMEP: $846,667 1h vol, $1,023,542 mcap, +1616% 1h  
  CA `GEYjEhRHQcvxU1qPoa4TvpE1NACGhQ5oBK4TfMUcpump`
- RUMORS: $332,337 1h vol, $108,277 mcap, +173% 1h  
  CA `3UwrENcuTMYZfD7z4XGYkD9VKBG5m2Qs355TfbNrpump`
- ButtInu: $88,346 1h vol, $1,141 mcap, -100% 1h  
  CA `Ht4pgij1phv6uzNPTCdvncd7DC9oZQhmBLgPS7Lpump`
- Whopper: $75,492 1h vol, $12,944 mcap, +537% 1h  
  CA `GnBDsNRJVHUmNP5A7HJqyFLy3pHs9X4QLYyyDmu3pump`
- UEI: $70,379 1h vol, $593,540 mcap, -29% 1h  
  CA `9djms1XRzFfGYBbZAnBKHtFHemJtmat9DDq2N4rZpump`
