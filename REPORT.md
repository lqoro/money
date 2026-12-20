# Trencher live report

Updated 2026-12-20T00:59:19Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 198 routine calls and 0 plan-limit hits in 48h
- Watch log: 65 coins being followed, 3024 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 00:59Z: 4 coins, 4 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 00:59Z three (MIGRATED, $975,732 mcap, $2,262 5m vol): REJECT, Bundles: 10 linked wallet cluster(s) hold 29.3% of supply (>20%) (V17)  
  CA `FeMbDoX7R1Psc4GEcvJdsbNbZA3bfztcyDCatJVJpump`
- 00:45Z SANTANA (MIGRATED, $134,738 mcap, $2,084 5m vol): PASS at conviction 2, PASS: SANTANA has $2.1k of 5m flow at 0.12x its hourly pace, and the site shows "CA: TBA" (blocker: thin flow). Farm-shaped setup, not a bottom buy. (V1, V6, V13)  
  CA `EyA6CRknJtAASQnP4U3Kst2KoxQpSzcYfvzygGYopump`
- 00:44Z Jade (FINAL_STRETCH, $14,074 mcap, $25,048 5m vol): PASS at conviction 2, PASS: chasing spike. Jade is up 586% in 5m, three minutes old, with no socials and no story anyone is telling. Blocker: chasing spike, too new. (V1, V6)  
  CA `Bko3KKq7UqMt31axr69zaG5PBpk984tHnDFzfrKQpump`
- 00:41Z ataky (FINAL_STRETCH, $19,105 mcap, $30,403 5m vol): PASS at conviction 2, PASS: copy of a same-ticker pair, LARP-style AI site on a 1-day-old domain, 5m flow at 0.51 buys and a 5x volume spike. Blocker: "vamp field". (V1, V3, V13)  
  CA `4E5ojAxWowDXqsqbh49EZ5n3hUASB2ATDThkYwWFpump`
- 00:35Z BOOBILLIONS (MIGRATED, $160,705 mcap, $10,357 5m vol): PASS at conviction 2, PASS — 5m flow at 0.41x its hourly pace, no catalyst, and no printed higher low on a coin four copies deep. Blocker: "flow below pace" (V1, V6, V13).  
  CA `9ey1Gmz9391ptEEiBDLJCg5JAVjQZ1faAeYxusBwpump`
- 00:35Z LIPREADER (MIGRATED, $54,532 mcap, $53,369 5m vol): REJECT, Top 10 hold 25.2% ex-pool (>25%) (V13)  
  CA `FKk7SPEQcRK1tuyBJ61s7VimFxKBJjbL9mCNrYh5pump`
- 00:34Z OS (MIGRATED, $134,245 mcap, $8,407 5m vol): PASS at conviction 3, PASS: OS is 4.9% off its high, flow is 0.6x pace, and it's one of 8 same-ticker copies. Blocker: chasing / flow below pace. (V1, V6, V13)  
  CA `42fEcC8RE3XeZTsm7LNxcqeNiaSffRbQfRt26FQ1pump`
- 00:32Z RATTLED (FINAL_STRETCH, $13,747 mcap, $20,172 5m vol): PASS at conviction 2, PASS — 11-minute-old pump.fun spike riding an "Anthropic language" claim. The site is 2.4 hours old and the GitHub repo is 2.4 days old with 20k stars. Blockers: too new, no catalyst, no live meta. (V1, V3, V13)  
  CA `3pku6G1XDcR3wnDbRGspMPrYAXyAFdorNUaUpRATTLED`
- 00:26Z COIL (MIGRATED, $54,460 mcap, $16,865 5m vol): PASS at conviction 2, PASS: chasing spike, no printed higher low, and the first resistance is only 1.17x away. Seven copies of "coil" and a 0.3-day-old site that still says "CA Coming soon" (V1, V3, V6).  
  CA `BuBCt27MhC4LjF5Xdzp3juvfu6Qa3tVAxpSz8vEYCoiL`
- 00:25Z WAVE (MIGRATED, $317,299 mcap, $5,449 5m vol): REJECT, LP only 59% burned/locked (V2, V3, V6)  
  CA `5V9ATsr78UaZzGxyhvifduHAUuxTmfG3mMLB7ghwpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- RugCheck danger: blocked 52, ran 9, dumped 42, flat 0, open 1 (saving losses: keep it)
  - ran: BTCAT up to 1.66x  
    CA `GTWpAYZSJjAsUAk5t67UZ3m7oRULXPL9PZ3sVXEXpump`
  - ran: BITTY up to 2.22x  
    CA `46BuLg1b9Awrc3UGBxgM7uJJLXe72uRhRL37SPHApump`
  - ran: e/opt up to 1.69x  
    CA `2FW6N66hr2LkN6ZFcb1Vw3DivZwwt6ooDGuD7KkJpump`
- top 10 over 25%: blocked 33, ran 2, dumped 27, flat 4, open 0 (saving losses: keep it)
  - ran: Stonkuals up to 1.53x  
    CA `31xDYosnrGU9dnXTiNVzo66EMvAobkeVhztXsFsoJGHM`
  - ran: Demy up to 1.69x  
    CA `2ypT9oPiBSYydfgXry1CjRYF2xy2ydQDCTTGYmwZpump`
- flow below pace: blocked 25, ran 6, dumped 17, flat 0, open 2 (saving losses: keep it)
  - ran: Ollie up to 1.51x  
    CA `Az8u8yBpY2mgch5DH4sQd1RFgTRg6eabKwtDPK5Vpump`
  - ran: LUIGI up to 1.5x  
    CA `3qQ6vda3rgrTaBVMnZQLdgjbo1bowgzD6gsWY6Copump`
  - ran: SI up to 1.97x  
    CA `6RmDL8XbpvLvG8sraFDD4ugnRNPVkbyUtW5QNN5ipump`
- near the high / chasing: blocked 20, ran 3, dumped 15, flat 1, open 1 (saving losses: keep it)
  - ran: Candle up to 1.83x  
    CA `7eWkaEgc73wnBCdZY8KGeYTgHJD8xJP4jU2hoJNUpump`
  - ran: SHRINK up to 2.3x  
    CA `5ic6BDbu4eQXJ1UdkNbMbHqPTX1t2asa8QDkPX2Dpump`
  - ran: goldcoin up to 1.96x  
    CA `8MWLRQLobnBeY95fW6yaBsgoiAZad57aDWCcQUHTpump`
- too new / sniping: blocked 20, ran 3, dumped 16, flat 0, open 1 (saving losses: keep it)
  - ran: 1B up to 1.54x  
    CA `4cpRQyQ9fLPKMNdceSR4o8it8ixGpySuDZLd1LnHpump`
  - ran: MERSE up to 1.7x  
    CA `4cHgcC9GaPKP2Q7jDYizUXJngZxk9mmmKgy8zCbxpump`
  - ran: Q48 up to 1.73x  
    CA `3BsakLoKJq8sNyXL3rtETH38apYusuN3jG9pd9KTpump`
- falling knife (code): blocked 16, ran 0, dumped 15, flat 0, open 1 (saving losses: keep it)
- bundles over the line: blocked 13, ran 0, dumped 9, flat 1, open 3 (saving losses: keep it)
- thin 5m volume: blocked 10, ran 1, dumped 6, flat 2, open 1 (saving losses: keep it)
  - ran: RATTLE up to 1.62x  
    CA `AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump`
- dev share over 1%: blocked 9, ran 0, dumped 6, flat 0, open 3 (saving losses: keep it)
- other: blocked 8, ran 3, dumped 5, flat 0, open 0 (mixed)
  - ran: COLOSSE up to 2.09x  
    CA `8kgzKczQzxQpCPdZus8iN8SpWbZgWCWhRAFFEnZ3pump`
  - ran: SILAS up to 2.3x  
    CA `8zCwscwWUcPCjFDFBEgbyeYRptuEsCf5HbWEpYkkpump`
  - ran: WEWO up to 1.76x  
    CA `2TFz3WsTiQaaHfh2Pnj2VVoBRid1tkRDVJCZfPdKpump`

## Daily review (2026-12-19, claude-opus-5-5)
Nothing shows a positive after-cost edge. Every setup and every stage loses money under the simple plan: all coins -10.9% (n=185), MIGRATED -9.4% (n=138), FINAL_STRETCH -13.5% (n=35), DIP -20.0% (n=12). The losses are clearly real, not noise. With n=185 and a standard error of about 2 points, -10.9% is far from zero. The problem is mostly cost. Before costs the universe is about flat (-1.5% overall, about 0% on MIGRATED), and the estimated 9.4% round trip on a $10 buy turns that into a loss. That matches the 22 real trades, where fees and slippage ($18.83) did far more damage than price ($6.96). I can't say whether the routine model's would-buys beat its passes, because it logged zero would-buys in 24h (all 74 researched coins got PASS). Its passes also did no better than the checklist failures: 23.0% ran / -11.2% versus 25.2% / -10.6%. So right now neither the checklist nor the brain separates winners from losers on this metric.
- finding: The cost hurdle is very high for this plan. At about 9.4% round trip, a +50%/-20% bracket nets about +40.6% on a win and -29.4% on a loss. That needs roughly a 42% hit rate to break even. The observed rate is 24.3% (n=185), and gross P&L before costs is about -1.5%. No filter on these fields can find an extra 18 points of hit rate in a universe that is flat before costs.
- finding: MIGRATED is the least bad: n=138, 26.1% ran, median peak 1.36x, 22.5% hit 2x, net -9.4%, about 0% before costs. FINAL_STRETCH: n=35, 22.9% ran, 77.1% dumped, net -13.5%. DIP: n=12, 8.3% ran, 75% dumped, net -20.0%. DIP is worst, but 12 coins is too few to call it.
- finding: Fat tail versus bracket: 20% of all coins reached 2x within 6h (MIGRATED 22.5%), yet the simple plan still averages -10.9%. Either the -20% stop fires before the run, or the +50% cap throws the tail away. Without knowing whether the low came before the high, we can't tell which.
- finding: Stages: checklist_failed n=111, 25.2% ran, -10.6%. brain PASS n=74, 23.0% ran, -11.2%. The 2-point gap is well inside the roughly 5-point standard error. Coins that cleared the checklist did no better than coins that failed it.
- finding: Skip rules that are earning their keep. Baseline for comparison: 24% ran, measured as peak ≥1.5x, not net. RugCheck danger: 80 blocked, 12 ran (15%), 67 dumped (84%). Falling knife (code): 15 blocked, 0 ran, 14 dumped. Chasing near the high: 15 blocked, 1 ran, 13 dumped. Dev over 1%: 7 blocked, 0 ran. Vamp: 5 blocked, 0 ran, worst prints 0.22-0.60x. Top 10 over 25%: 4 of 29 settled ran (14%), 22 dumped.
- idea to test: Cost gate first. Replay only coins whose estimated round trip is under 4% (deeper pools, likely mcap ≥ $100k) and check whether the near-zero MIGRATED gross holds while cost halves. If gross drops just as much, there is no edge at any size.
- idea to test: Exit-shape test on MIGRATED (all checklist outcomes), using the full path: (a) stop -30% / take 2x; (b) sell half at 1.5x, trail the rest at -35% from peak; (c) the current 1.5x / -20%. Keep a variant only if it beats (c) by more than 5 points net across the week, not just one day.
- idea to test: Turn off DIP (setup == DIP) for the week's replay. Confirm the -20% holds with n ≥ 40 before making it permanent.
- idea to test: FINAL_STRETCH with mcap 10-20k and age < 1h, as a separate cohort. Inspired by Santa and RATTLE, so it carries high survivorship risk. Score it with the outliers removed and see whether the median net beats -10%.
- idea to test: MIGRATED, age ≤ 2h, 5m volume ≥ $10k, buy ratio ≥ 0.55, flow ratio ≥ 1.0, drawdown from high between 15% and 50%. Test whether the ran share beats 35% with net > 0 after cost, on at least 30 coins.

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
Trencher read: this is not quiet. Volume is concentrated in fresh pumpswap launches with strong buy ratios, so there is real flow to study. Four themes are moving across several coins. (1) Christmas/holiday names: SANTABALLS ($36.8k 5m, 0.70 buys, +460% 1h, $230k mcap), Christmas Asset "CA" (0.40 buys, +43% 1h, sellers leading 5m), STONKmas (fading, -99% 1h, $0 5m), Solmas (pumpfun, 0.04 buys, dead flow). Christmas is six days out, so it can peak early (V5). (2) Person/AI-named launches: DECLAUDE ($4.8k 5m, 0.63 buys, -41% 1h, $209k mcap) is already pulling back from its run, and the "Yann deClaude" copy is -82% (V1). (3) Ratty/rattle names: RATTLED ($17.6k 5m, 0.60 buys, +725% 1h, $14k mcap, pumpfun, 12 min old) and PROOF (Rattle Proof, $412 5m, stalled). Fresh and fast, so a flash coin. (4) Tetsuo/Open Source/OSTR: WAVE (+491% 1h, 0.79 buys, $315k) and OS (+144% 1h, 0.76 buys, 12 min old) are fresh pumpswap runners with organic-looking buy ratios. Fading: bl0b (-74% 1h, 0.38 buys), Santa Claus (21h old, $2.3k 5m), three.ws (flat, $739 5m), Tuzki ($596 5m).

Setups to research, not buy: SANTABALLS, only if 5m volume holds above $10k with buys over 0.5 through the first pullback (V1, V6). RATTLED, only with the hold-above-$10k 5m test, since it's a 12-minute-old pumpfun name at $14k mcap and that's the thin edge of the trenches (V1, V13). OS/WAVE, as research only, since their 5m volume is under the $10k bar. Holder, dev and bundle checks run on each before any size (V13, V17). No coin here is named for a hack or exploit, so nothing is blocked on that rule.

## Moving most in its scans, last 30 min (1h volume)
- BOOBILLIONS: $306,565 1h vol, $141,805 mcap, +193% 1h  
  CA `9ey1Gmz9391ptEEiBDLJCg5JAVjQZ1faAeYxusBwpump`
- SANTANA: $205,375 1h vol, $132,496 mcap, +111% 1h  
  CA `EyA6CRknJtAASQnP4U3Kst2KoxQpSzcYfvzygGYopump`
- OS: $167,450 1h vol, $133,957 mcap, +144% 1h  
  CA `42fEcC8RE3XeZTsm7LNxcqeNiaSffRbQfRt26FQ1pump`
- ataky: $71,265 1h vol, $19,105 mcap, +994% 1h  
  CA `4E5ojAxWowDXqsqbh49EZ5n3hUASB2ATDThkYwWFpump`
- LIPREADER: $71,034 1h vol, $51,095 mcap, +112% 1h  
  CA `FKk7SPEQcRK1tuyBJ61s7VimFxKBJjbL9mCNrYh5pump`
