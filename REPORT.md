# Trencher live report

Updated 2026-12-11T20:27:40Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 289 routine calls and 0 plan-limit hits in 48h
- Watch log: 79 coins being followed, 3694 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 20:27Z: 1 coins, 1 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 20:26Z TRUMP (MIGRATED, $136,200 mcap, $153,701 5m vol): PASS at conviction 2, PASS. Wrong token: this is a 6-minute-old copycat with the TRUMP ticker, not the official mint (6p6x…). Vamp field, 16 same-ticker coins. (V1, V3, V13)  
  CA `3CvrWupdTaTezCMDT9KnoMx2dXHzC7QMEDs89CtNpump`
- 20:23Z QSATOSHI (MIGRATED, $290,720 mcap, $48,603 5m vol): REJECT, Top 10 hold 37.2% ex-pool (>25%) (V13)  
  CA `WMezW2ZwRvSj3n4oeNyRLWN6yuAEJrYs2bc14edpump`
- 20:17Z Pepe (MIGRATED, $37,567 mcap, $2,568 5m vol): PASS at conviction 3, PASS: flow at 0.37x pace on a 28-minute-old pump.fun migration, 16% off its high with no printed higher low, and 18 "pepe" copies splitting the crowd. Blocker: flow below pace. Let it bleed out. (V1, V6)  
  CA `7Er1ixGLadDqxENnVLPQjmS53SDH17GBuQnLUY3kpump`
- 20:12Z KEYSTONE (MIGRATED, $39,068 mcap, $13,840 5m vol): PASS, PASS — brain unavailable, not trading blind.  
  CA `9pk8nz8SWVvDW6tPz4dDTW7pQrZ7oYY6TWA8fmURqBTC`
- 20:11Z STRANGERS (FINAL_STRETCH, $11,623 mcap, $21,292 5m vol): PASS at conviction 2, PASS: 5 minutes old, up 600% on the candle at 12x its hourly pace, the seventh copy of the ticker, and the site's domain is 0 days old and doesn't show this CA. That's a chase on a farm-shaped chart (V1, V6, V13).  
  CA `5yRwXk8mTnPS6GxbFxafmBBgD7EtUaLsA8ZRnRN4pump`
- 20:10Z hacked (no setup, $66,690 mcap, $3 5m vol): REJECT, Hack story ("hack" in the name or ticker): these tend to go down, owner rule  
  CA `FK7bc3fR8UL8uogN2u8J9yEpEbQJKR7yKsp3G8rvpump`
- 20:04Z Rent (MIGRATED, $32,803 mcap, $5,301 5m vol): REJECT, Top 10 hold 26.5% ex-pool (>25%) (V13)  
  CA `6vod8N7zFykjRmtX1SCGnaDoavXRnTdNjQ9HG8v5pump`
- 19:56Z BITPE (MIGRATED, $89,266 mcap, $2,053 5m vol): PASS at conviction 2, PASS: 96% off a $2.39M high is a grave, not a dip, and the CA isn't on its own site. Blocker: no dip structure, no catalyst. (V1, V6, V13)  
  CA `4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump`
- 19:52Z BAGWORKER (DIP, $37,844 mcap, $2,750 5m vol): PASS at conviction 3, PASS: dead story and no catalyst. Bagworker's theme runs at 0.17x its hourly pace, and the site doesn't show this CA. Bottom buy blocked (V1, V13).  
  CA `J82agapD9Wk6LTX4U9S38WkAHK1D1hjgDN49i8dNpump`
- 19:49Z Up (MIGRATED, $48,831 mcap, $4,608 5m vol): REJECT, Bundles: 1 linked wallet cluster(s) hold 78.1% of supply (>20%) (V17)  
  CA `EzNy6heqTvQbs4P9LghKwSv8bx9hoREG5e7z2dexpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 61, ran 11, dumped 47, flat 0, open 3 (saving losses: keep it)
  - ran: TITCOIN up to 1.6x  
    CA `DrwU1kpogCaEXETzfJUSuqCdBYNqCaJPnUyD6DoCRvZG`
  - ran: REVBTC up to 1.68x  
    CA `F46b9KbV7XJLYgcPkxXbcrYVVqgm8J9cgUqF9Mbppump`
  - ran: SPATE up to 1.61x  
    CA `MoHJTmimimWxwHWiPBK7NP4KZ9iqJS3kQMUaWbapump`
- flow below pace: blocked 37, ran 9, dumped 24, flat 3, open 1 (saving losses: keep it)
  - ran: REVBTC up to 1.68x  
    CA `F46b9KbV7XJLYgcPkxXbcrYVVqgm8J9cgUqF9Mbppump`
  - ran: CLAWDE up to 1.58x  
    CA `HScgBMFKFLQnN3LkU4mBmDTfrSiwzRzGT3ZM5a3apump`
  - ran: SC up to 1.5x  
    CA `J8xJDFv4WL4JaFqWqiEwmE5NY44mYcCH7ZxjxmeJJXbU`
- too new / sniping: blocked 26, ran 7, dumped 19, flat 0, open 0 (saving losses: keep it)
  - ran: CLAWDE up to 1.58x  
    CA `HScgBMFKFLQnN3LkU4mBmDTfrSiwzRzGT3ZM5a3apump`
  - ran: KIMERA up to 2.73x  
    CA `ozaqrPhFxstdCscpb8aVdb3jiFQ1i3PzunY8Zjvpump`
  - ran: lil up to 1.97x  
    CA `AqwpLaAAxyXoGWBNDB82EnjHTwURRqSWNhhV2fCApump`
- near the high / chasing: blocked 22, ran 3, dumped 16, flat 2, open 1 (saving losses: keep it)
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
  - ran: 401K up to 1.9x  
    CA `6B7QsVr6wCd1WxkwknFxoZAymgA9WaRcscew1Wcnpump`
  - ran: shrine up to 1.57x  
    CA `GSkt2iFermTb28Xqxzh4cUMisHNb5VsZvEr7Dm36pump`
- bundles over the line: blocked 19, ran 4, dumped 12, flat 1, open 2 (saving losses: keep it)
  - ran: TOEVID19 up to 1.7x  
    CA `DJV8XfdDBUBtJbLL4ihkEg3aWgzFqB9ienufYbYpqmSC`
  - ran: Netunyehu up to 1.65x  
    CA `6nrFaPDmeEaBkckP7kN1eERvJJJJM6cFnaUHgsrZpump`
  - ran: memecoins up to 1.6x  
    CA `Ais1D9iQ4EQ16pZYTdKVqX41bTNwhSw9dRT59CTJpump`
- RugCheck danger: blocked 18, ran 2, dumped 14, flat 2, open 0 (saving losses: keep it)
  - ran: QNTS up to 1.73x  
    CA `BBMpZ9mse6hiG2SyWVBSgZFwNqRQSoZ8PaarMzvZpump`
  - ran: JIZZMAS2 up to 1.83x  
    CA `6yfv6ZqxzgjjXMjhp16broTfoKy8qczxZcj7vCaxpump`
- other: blocked 16, ran 2, dumped 13, flat 1, open 0 (saving losses: keep it)
  - ran: Soul up to 1.57x  
    CA `ADEapem5SXduKzGhzYYfh89fXwGFC8Tk27tUTihLpump`
  - ran: BF up to 1.91x  
    CA `BDRvftTVRckjufGAaLP7yaF2sG85e5XQ8hwq1hipump`
- falling knife (code): blocked 15, ran 5, dumped 10, flat 0, open 0 (saving losses: keep it)
  - ran: SHRINCS up to 2.31x  
    CA `4r4ohWwRwi4hnb69BbKuE3yH7P63RtVCywA6CrARpump`
  - ran: bob up to 1.59x  
    CA `A3H3i6NApqJhuW17dXV6jdfKcJPmrRdz9dyAufWBXqnD`
  - ran: MOONCAT up to 1.64x  
    CA `HrXVHg2C2ckdaKtVL9N1Ls8BjTi5v9gkV4XhXErcETCH`
- dev share over 1%: blocked 9, ran 1, dumped 8, flat 0, open 0 (saving losses: keep it)
  - ran: PEQE up to 1.53x  
    CA `3dvqCcwrP2FLrbHFBpvArf57GAbrChXBTzCXeo82pump`
- thin 5m volume: blocked 8, ran 1, dumped 6, flat 1, open 0 (saving losses: keep it)
  - ran: SKETCHY up to 1.77x  
    CA `GPR5AEz8mY3zbB5qfx5mNWGGG78oBWB5o5tddAVYgrxV`

## Daily review (2026-12-11, claude-opus-5-5)
Nothing has a positive edge after costs yet. All 199 settled coins averaged -8.9% net against a 9.4% average round-trip cost, so before costs they barely broke even (about +0.5%). Coins that passed the checklist and were turned down by the brain did best: about +4.7% before costs, but -4.6% after. With a spread of about 30 points per trade, the error margin is about 2 points on 199 coins and about 3 points on 94. These rows all come from one day, some coins appear more than once, and the coins are not independent, so confidence is low. Fees eat the edge. Real fills were about $0.86 a trade ($18.83 over 22 trades), the same as this 9.4% model at $10. The question "did would-buys beat passes" can't be answered: the routine model made 0 would-buys out of 94 coins it reviewed. Its passes did beat the checklist failures (-4.6% vs -12.8% net, a gap of only about 1.9 standard errors), but that credits the checklist, not the brain. The brain also passed on 3 of the day's top 5 runners: NOVA at 7.2x, another NOVA at 5.4x and bob at 4.7x. That is hindsight, but it shows it never chose to buy.
- finding: Overall (n=199, 24h): 27.1% hit +50% before -20%, 65.8% hit the stop first, median peak 1.26x, net -8.9%, cost 9.4%. The 9.4% cost is the whole problem; before costs the plan is about flat.
- finding: DIP is the worst setup: n=19, 5.3% ran (1 coin), 78.9% dumped, median peak 1.06x, net -21.9% (about -12.6% before costs). 1 of 19 still has a wide 95% range (about 0–26%), but it is well below MIGRATED's 29.7%. 'Attention still there' isn't showing up in these entries.
- finding: MIGRATED: n=145, 29.7% ran, net -7.1%. FINAL_STRETCH: n=35, 28.6% ran, 17.1% hit 2x, net -9.4%. The two are statistically the same, and both lose after costs.
- finding: By stage: the brain reviewed and passed on n=94 (31.9% ran, 57.4% dumped, net -4.6%). Checklist failures n=105 (22.9% ran, 73.3% dumped, net -12.8%). The checklist is filtering in the right direction. Would-buys: n=0.
- finding: Across all coins, 25.1% hit 2x at some point, against 27.1% that hit +50% before -20%. So most coins that reached +50% went on to 2x, and some may have hit 2x only after first crossing -20%. A 1.5x target with a -20% stop may sell too early and stop out too early, but this could be order or definition noise (see data_issues).
- idea to test: Turn off DIP by default. Test only: setup==DIP AND drawdown between 40% and 60% AND flow_ratio(5m vs 1h pace) >= 1.0 AND buy_ratio >= 0.55. If the full week shows under 15% ran, retire the setup.
- idea to test: Cost gate: est_round_trip_cost_pct <= 5 (or the pool liquidity that implies it). Split brain_passed rows into cost thirds and check whether the ~+4.7% before-cost edge survives in the cheapest third.
- idea to test: Young migrated window: setup==MIGRATED AND age_hours <= 1 AND 30k <= mcap <= 150k AND checklist passed AND vol_5m >= 10k. Compare with MIGRATED age > 1h. It came out of the top-5 anecdote, so it needs a full week to prove itself.
- idea to test: Exit grid on the same rows: 1.5x/-20 vs 2x/-20 vs 2x/-30 vs initials at 2x plus a trailing stop. Fill stops at the first sampled price below the stop, not at exactly -20. Accept a variant only if it wins in at least 5 of 7 days, not just on the weekly total.
- idea to test: Brain conviction gate: log conviction 1–10 even in watch-only and treat conviction >= 5 as would_buy. Compare net for conviction >= 5 vs conviction <= 4 among brain-reviewed coins.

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
Meta, from scan_movers (the crawler write-up disagrees with the scan on several names, so I'm using the scan): live flow is fresh pumpswap launches under 2 hours old, pulling money on self-aware trench jokes and animal mascots. Rising: "had to take profit sir" ($155k cap, $29.8k 5m, 80% buys, +374% 1h), TENSO ($37k cap, $35k 5m, 56% buys, 6 min old) and Goatcoin (pump.fun, $18k cap, $10.5k 5m, +557% 1h) carry the joke and animal themes. Jokes with buyers but thinning 5m flow: "Buy and Do Nothing" ($99k cap, $5.5k 5m, 71% buys) and Bagworker ($54k, $2.9k 5m); RentCoin ($32k cap, $8k 5m, 66% buys) sits just under the $10k bar. Fading: the Punch cluster (Remember Punch at 10 hours old with $89 5m, Justice for Punch -99%), the Pill and TwoPills pump.fun launches with almost no 5m flow, Pumpy the Rhino at zero 5m, and hako at -86%. Setups to research, not buy: TENSO fits the MIGRATED screen (under 12h, over $30k cap, over $10k 5m); "had to take profit sir" fits it too but +374% in an hour is a chase; Goatcoin is the FINAL_STRETCH-style candidate, still below bond. Any name must pass the mint/freeze, LP, dev, holder and bundle checks before a probe at conviction 5 at most, initials at 2x, stop at -30%, out if 5m volume drops under $10k. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- QSATOSHI: $371,367 1h vol, $288,613 mcap, +316% 1h  
  CA `WMezW2ZwRvSj3n4oeNyRLWN6yuAEJrYs2bc14edpump`
- TRUMP: $252,617 1h vol, $136,825 mcap, +145% 1h  
  CA `3CvrWupdTaTezCMDT9KnoMx2dXHzC7QMEDs89CtNpump`
- https: $199,028 1h vol, $1,063 mcap, -99% 1h  
  CA `9ZE8uWVPFPgSeVurGsp9HYUyQxBZn6FQc7Y3iXtNpump`
- Pepe: $83,392 1h vol, $37,567 mcap, +59% 1h  
  CA `7Er1ixGLadDqxENnVLPQjmS53SDH17GBuQnLUY3kpump`
- Rent: $79,990 1h vol, $34,117 mcap, -12% 1h  
  CA `6vod8N7zFykjRmtX1SCGnaDoavXRnTdNjQ9HG8v5pump`
