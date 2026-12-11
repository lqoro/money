# Trencher live report

Updated 2026-12-11T18:55:28Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 292 routine calls and 0 plan-limit hits in 48h
- Watch log: 74 coins being followed, 3679 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 18:55Z: 6 coins, 6 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 18:55Z FOOL (MIGRATED, $34,980 mcap, $3,487 5m vol): REJECT, Top 10 hold 25.4% ex-pool (>25%) (V13)  
  CA `G4UACkXKz47Czs2NF9yBL72a5KUo8XSd1bjDDi6mETCH`
- 18:53Z FOOLCOIN (DIP, $65,730 mcap, $11,787 5m vol): PASS at conviction 2, PASS: theme pace 0.58x, no catalyst, vamp field of 15, website doesn't show this CA. Blocker: theme volume below pace. (V1, V6, V13)  
  CA `C1HUv14xJRzUzwZvQmMPE1dpjpkN8911xwzW5PobnSGm`
- 18:51Z ENSHRINC (FINAL_STRETCH, $12,029 mcap, $8,792 5m vol): PASS at conviction 2, PASS: sellers at 3:1 on the 5m, the project site shows a different CA, and the tech is a 1-day-old wallet LARP. Blocker: "dead story" plus sell-side flow. (V1, V3, V6)  
  CA `8YBqYKgm5juQ3evXWsHzdr99tfGPzm6g6r3TLMaTpump`
- 18:50Z BITPE (MIGRATED, $73,627 mcap, $6,686 5m vol): PASS at conviction 2, PASS: BITPE is down 97% from a $2.39M peak, -48% on the 5m, with no printed higher low, no catalyst, and a site that doesn't show the CA. Blocker: "falling knife" (V1, V3, V6).  
  CA `4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump`
- 18:43Z PUMPY (FINAL_STRETCH, $13,810 mcap, $32,073 5m vol): REJECT, Top 10 hold 25.2% ex-pool (>25%) (V13)  
  CA `2EUTWoPgA3DSso2BT3D67yjSmprPoXTc8JNiuAp3pump`
- 18:29Z DSP (MIGRATED, $545,069 mcap, $7,145 5m vol): PASS at conviction 2, PASS: DoShiPepe dumped 27% off a 0.2h-old spike on $7.1k 5m flow with no printed higher low, and its site taxes every trade 3% in and 3% out. Blockers: no higher low, chasing spike, narrative dead (V1, V6, V13).  
  CA `EsSzJa8xsyehSvVsNUy6t1KxMXgZYYaJKBAqyJxT3bid`
- 18:23Z Rent (FINAL_STRETCH, $15,975 mcap, $6,946 5m vol): REJECT, Top 10 hold 27.0% ex-pool (>25%) (V13)  
  CA `6vod8N7zFykjRmtX1SCGnaDoavXRnTdNjQ9HG8v5pump`
- 18:21Z BAGWORKER (DIP, $40,669 mcap, $10,416 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.26x the hour's pace, under 0.6x)  
  CA `J82agapD9Wk6LTX4U9S38WkAHK1D1hjgDN49i8dNpump`
- 18:19Z NOTHING (DIP, $86,612 mcap, $5,009 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.29x the hour's pace, under 0.6x)  
  CA `6mWFYDJdbhuspkYuZFar1drnJTWUwfrewZaMFmhspump`
- 18:12Z FOOL (MIGRATED, $130,272 mcap, $34,408 5m vol): REJECT, Bundles: 10 linked wallet cluster(s) hold 100.0% of supply (>20%) (V17)  
  CA `BVV11QtdnKktVaznTovMWcxUygr4xPSVXJyaSCmtpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 60, ran 11, dumped 47, flat 0, open 2 (saving losses: keep it)
  - ran: TITCOIN up to 1.6x  
    CA `DrwU1kpogCaEXETzfJUSuqCdBYNqCaJPnUyD6DoCRvZG`
  - ran: REVBTC up to 1.68x  
    CA `F46b9KbV7XJLYgcPkxXbcrYVVqgm8J9cgUqF9Mbppump`
  - ran: SPATE up to 1.61x  
    CA `MoHJTmimimWxwHWiPBK7NP4KZ9iqJS3kQMUaWbapump`
- flow below pace: blocked 35, ran 8, dumped 22, flat 3, open 2 (saving losses: keep it)
  - ran: REVBTC up to 1.68x  
    CA `F46b9KbV7XJLYgcPkxXbcrYVVqgm8J9cgUqF9Mbppump`
  - ran: CLAWDE up to 1.58x  
    CA `HScgBMFKFLQnN3LkU4mBmDTfrSiwzRzGT3ZM5a3apump`
  - ran: SC up to 1.5x  
    CA `J8xJDFv4WL4JaFqWqiEwmE5NY44mYcCH7ZxjxmeJJXbU`
- too new / sniping: blocked 26, ran 8, dumped 18, flat 0, open 0 (saving losses: keep it)
  - ran: smol up to 1.59x  
    CA `DjX2YyVube5P5mRWj6pn22AHMxV3KExyJGGA9fgWpump`
  - ran: CLAWDE up to 1.58x  
    CA `HScgBMFKFLQnN3LkU4mBmDTfrSiwzRzGT3ZM5a3apump`
  - ran: KIMERA up to 2.73x  
    CA `ozaqrPhFxstdCscpb8aVdb3jiFQ1i3PzunY8Zjvpump`
- near the high / chasing: blocked 22, ran 3, dumped 16, flat 2, open 1 (saving losses: keep it)
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
  - ran: 401K up to 1.9x  
    CA `6B7QsVr6wCd1WxkwknFxoZAymgA9WaRcscew1Wcnpump`
  - ran: shrine up to 1.57x  
    CA `GSkt2iFermTb28Xqxzh4cUMisHNb5VsZvEr7Dm36pump`
- RugCheck danger: blocked 18, ran 2, dumped 14, flat 2, open 0 (saving losses: keep it)
  - ran: QNTS up to 1.73x  
    CA `BBMpZ9mse6hiG2SyWVBSgZFwNqRQSoZ8PaarMzvZpump`
  - ran: JIZZMAS2 up to 1.83x  
    CA `6yfv6ZqxzgjjXMjhp16broTfoKy8qczxZcj7vCaxpump`
- bundles over the line: blocked 17, ran 4, dumped 12, flat 1, open 0 (saving losses: keep it)
  - ran: TOEVID19 up to 1.7x  
    CA `DJV8XfdDBUBtJbLL4ihkEg3aWgzFqB9ienufYbYpqmSC`
  - ran: Netunyehu up to 1.65x  
    CA `6nrFaPDmeEaBkckP7kN1eERvJJJJM6cFnaUHgsrZpump`
  - ran: memecoins up to 1.6x  
    CA `Ais1D9iQ4EQ16pZYTdKVqX41bTNwhSw9dRT59CTJpump`
- falling knife (code): blocked 17, ran 6, dumped 10, flat 0, open 1 (mixed)
  - ran: SHRINCS up to 2.31x  
    CA `4r4ohWwRwi4hnb69BbKuE3yH7P63RtVCywA6CrARpump`
  - ran: bob up to 1.59x  
    CA `A3H3i6NApqJhuW17dXV6jdfKcJPmrRdz9dyAufWBXqnD`
  - ran: MOONCAT up to 1.64x  
    CA `HrXVHg2C2ckdaKtVL9N1Ls8BjTi5v9gkV4XhXErcETCH`
- other: blocked 16, ran 1, dumped 14, flat 1, open 0 (saving losses: keep it)
  - ran: Soul up to 1.57x  
    CA `ADEapem5SXduKzGhzYYfh89fXwGFC8Tk27tUTihLpump`
- falling knife / no higher low: blocked 11, ran 3, dumped 5, flat 2, open 1 (mixed)
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
  - ran: QWOJAK up to 1.62x  
    CA `3qq6eo1QGTAs9idejNJkLfjUFibRpQofHSozcjhQpump`
  - ran: Koji up to 1.51x  
    CA `24DAbYi94FaFHLHk4JQpD6oGpTRh1Gs6X3WBuRWQpump`
- thin 5m volume: blocked 10, ran 2, dumped 6, flat 1, open 1 (saving losses: keep it)
  - ran: smol up to 1.59x  
    CA `DjX2YyVube5P5mRWj6pn22AHMxV3KExyJGGA9fgWpump`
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
Trencher read: the meta is fresh pumpswap launches under about 2 hours old, pulling real money on joke and bagholder themes. FOOL ("greater-fool asset", pumpswap, $150k cap, $30k 5m, 64% buys, +72% 1h), BAGWORKER ($45k cap, $10.8k 5m, 59% buys, +98% 1h) and NOTHING ("Buy and Do Nothing", $92k cap, $4.5k 5m, 71% buys, -23% 1h) carry the theme, and the newest launches are pulling the most fresh money: BELIEVE ($119k cap, $55k 5m, 75% buys, +285% 1h, 0.2h old) and RENT ($15.6k cap, $8.9k 5m, +581% 1h). Fading: the Punch cluster (Remember Punch on Raydium, -61% 1h, $4.5k 5m; Nietzschean Punch at $1.3k with zero 5m volume and -98.5% 1h, so the crawler's $150k figure for it is wrong), Mog (-76% 1h, $296 5m) and Baby Quantum Cat ($131k cap on $151 of 5m volume, so the quantum headlines aren't showing up in the flow). Same-ticker copies (FOOL on three CAs, PUNCH on three) are a vamp pattern, so the original has to be found first (V1, V6). Setups to research, not buy: the pumpswap FOOL CA (BVV11...pump) is the only FOOL with real flow and fits the MIGRATED screen (under 12h, over $30k cap, over $10k 5m); BELIEVE and BAGWORKER also fit that screen, but BELIEVE's +285% hour is a chase risk. Any name that passes the mint/freeze, LP, dev, holder and bundle checks gets a probe at conviction 5 at most, initials at 2x, stop at -30%, and out if 5m volume drops under $10k. Crawler-only names (Hedgemas, Justice for Punch) are not in scan_movers, so I'm not sizing anything off them. This is paper only and not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- BELIEVE: $296,280 1h vol, $1,094 mcap, -96% 1h  
  CA `6jHK9vduJLZbmCA1SdgNHx3kggsQ1kV6RoF3n6xdpump`
- FOOLCOIN: $209,848 1h vol, $65,730 mcap, +52% 1h  
  CA `C1HUv14xJRzUzwZvQmMPE1dpjpkN8911xwzW5PobnSGm`
- PUNCH: $65,107 1h vol, $1,085 mcap, -100% 1h  
  CA `F2W7NDb6xRnPf1iyvRosmp3V5kfqnKM3aKJGkiP8pump`
- FOOL: $63,692 1h vol, $23,083 mcap, -64% 1h  
  CA `FeRhe6ffcjGpdPTrXbG1v7aumPnFbHMx4GzWhbEVETCH`
- BCAT: $55,707 1h vol, $55,387 mcap, -10% 1h  
  CA `BfYb7sdw9kLajKh4iRdtD4LT2bGgjN5k2MV7mPJ1ETCH`
