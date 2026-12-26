# Trencher live report

Updated 2026-12-26T14:30:35Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 207 routine calls and 0 plan-limit hits in 48h
- Watch log: 37 coins being followed, 3194 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 14:30Z: 6 coins, 4 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 14:30Z Clara (MIGRATED, $59,845 mcap, $9,996 5m vol): REJECT, Bundles: 4 linked wallet cluster(s) hold 70.3% of supply (>20%) (V17)  
  CA `CYeX1v1jRLzZ4dEnfkNznc6XiyGucAAL3LrJqMK9pump`
- 14:25Z Pyon (MIGRATED, $121,472 mcap, $6,299 5m vol): PASS at conviction 2, PASS. Pyon is up 26% on the 5m at 4x its hourly pace, with 19 same-ticker copies and a 4.8% bundle cluster. That's a chase into a vamp field, not a pullback (V1, V3, V6).  
  CA `75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump`
- 14:09Z Clara  (MIGRATED, $35,239 mcap, $20,976 5m vol): REJECT, Top 10 hold 28.1% ex-pool (>25%) (V13)  
  CA `FJjsekFi4D5W8jkpMegwR2PiWPMhnGbE4ADheqSdpump`
- 13:48Z SCREENR (FINAL_STRETCH, $14,046 mcap, $43,859 5m vol): PASS at conviction 2, PASS. Four-minute-old copy-ticker spike, up 682% on 5m, with no printed higher low and a day-old site that doesn't show this CA. Blocker: "chasing spike" (V1, V6, V13).  
  CA `5H9oGHsMbsKN7SNUsYLCdBKYHzbAcN2VNd699SF9pump`
- 13:48Z Laifu (FINAL_STRETCH, $16,362 mcap, $7,799 5m vol): REJECT, Top 10 hold 29.0% ex-pool (>25%) (V13)  
  CA `EoyBk4D8tRS2wykAQR1D1JyoMZg2XU71JkENr2xJpump`
- 13:48Z WLCCC (MIGRATED, $225,341 mcap, $8,183 5m vol): PASS at conviction 3, PASS. Volume spike at 4.5x pace, and the prior high is only 1.21x away. Chasing a spike into a target too close to pay (V1, V6).  
  CA `hnnqquBhsDMByZ8mX2WUoxBTPGH8oL9Z7EbpsiCpump`
- 13:28Z Freenet (MIGRATED, $277,830 mcap, $4,780 5m vol): REJECT, Bundles: 10 linked wallet cluster(s) hold 20.9% of supply (>20%) (V17)  
  CA `4fLuSiBTiMsJRmYqnY5sGuVsaDR7UwRt3cZTur4npump`
- 13:20Z ZECT (MIGRATED, $104,979 mcap, $2,036 5m vol): PASS at conviction 2, PASS. ZECT is 82% off its $592k peak with $2k of 5m volume and a 0.44 buy share, and its theme runs at half pace. Blocker: "flow below pace" plus no catalyst. Dip gate failed. (V1, V6, V13)  
  CA `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump`
- 13:03Z e/acc (FINAL_STRETCH, $12,380 mcap, $13,390 5m vol): REJECT, Top 10 hold 27.8% ex-pool (>25%) (V13)  
  CA `39J8Azm7RiGTbqpuTnChZCJ4qBP7z9nnpyiAY9vopump`
- 12:58Z Pyon (DIP, $80,864 mcap, $2,041 5m vol): PASS at conviction 2, PASS: Pyon is a mid-range bounce off a 48% dip, with no catalyst, a fading joke meme, $2k 5m flow under the $10k bar, a 4.8% bundle cluster and a fan-account X. Blocker: mid-range (V1, V6, V13).  
  CA `75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 46, ran 8, dumped 31, flat 7, open 0 (saving losses: keep it)
  - ran: RESIST up to 2.38x  
    CA `2u6j2HGmT6GvkLYNXnahSakb224FPLjThZyQfXUbznfc`
  - ran: Christmas up to 1.73x  
    CA `3ikRLUUYS153cHXEgmcZuayt6y9De2gtbR6pp2VFpump`
  - ran: JESUS up to 1.65x  
    CA `8zD4ckMYmxGU9oMBtV2YeJAdyJMS5kduN2C63bTepump`
- RugCheck danger: blocked 34, ran 5, dumped 29, flat 0, open 0 (saving losses: keep it)
  - ran: ULTRON up to 1.78x  
    CA `ALXj4BYUA19qwPsdamekep1Dr7tpPXwYtEToou8gpump`
  - ran: TRANSPARENCY up to 2.04x  
    CA `AeS7E2ZdxCdMScgTMFzeAUG4g377yvwkwYvAhzLRpump`
  - ran: STARKT up to 1.61x  
    CA `AUbALvvRHsxNBTWdhzjj7JTCRFNzzdjk6yAuYJSBpump`
- flow below pace: blocked 24, ran 3, dumped 19, flat 1, open 1 (saving losses: keep it)
  - ran: CI up to 1.5x  
    CA `GQAthKNHV9coigwCivcALtMy7vHigLsPypeWEnBKpump`
  - ran: JELLYINU up to 1.63x  
    CA `C9VuAHASjyagP4bdSdLV8z2XsuHYLo1qiamYwAnEpump`
  - ran: PEPE++ up to 1.71x  
    CA `5FsVPJKQKmhN4LhTBSsFwfHBS9fyb7BZhMpodbx2pump`
- near the high / chasing: blocked 23, ran 3, dumped 17, flat 2, open 1 (saving losses: keep it)
  - ran: RIFFLE up to 2.23x  
    CA `CNXbwB4ZeT2FepTyTVuyRttb23WSt8MFpQYueG1Apump`
  - ran: Pyon up to 1.68x  
    CA `75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump`
  - ran: TFLY up to 1.98x  
    CA `H2u3sszKhW6PoM4uK73Q6cTesZFttVZB1fFo6yzipump`
- too new / sniping: blocked 22, ran 2, dumped 16, flat 4, open 0 (saving losses: keep it)
  - ran: BIT up to 1.6x  
    CA `569Km53Gy6mgr5fvDAfFJS7WP2gnk6C5df1LzB92Dbit`
  - ran: XMASMOON up to 1.71x  
    CA `4begi4sT8xAHeeqwEZEoa9qPUrtGLD6bn3wKKAPKpump`
- bundles over the line: blocked 20, ran 0, dumped 17, flat 1, open 2 (saving losses: keep it)
- falling knife (code): blocked 12, ran 2, dumped 8, flat 1, open 1 (saving losses: keep it)
  - ran: ZQASH up to 1.59x  
    CA `67xChm6KNRBuWXrW74Xarp3VayzYgC4x2Eiug9qpump`
  - ran: JELLYINU up to 1.63x  
    CA `C9VuAHASjyagP4bdSdLV8z2XsuHYLo1qiamYwAnEpump`
- falling knife / no higher low: blocked 9, ran 3, dumped 3, flat 2, open 1 (mixed)
  - ran: RIFFLE up to 2.23x  
    CA `CNXbwB4ZeT2FepTyTVuyRttb23WSt8MFpQYueG1Apump`
  - ran: STACK up to 1.79x  
    CA `4qz4JjW7zv8mr1PT3o7szqSce72gFz8vuAaZMBQstack`
  - ran: FMM up to 2.14x  
    CA `CV7xZTRa6RtoxPdmF7ZijjDq9nML84hGXZXTGW97pump`
- other: blocked 9, ran 3, dumped 6, flat 0, open 0 (saving losses: keep it)
  - ran: log(x)ball up to 3.01x  
    CA `D6mm4f4r5dJQqxqpXWuRVMqbuyBjhw3Ywhdex84spump`
  - ran: ZTRADE up to 2.36x  
    CA `EpHMyMWEu5eECwfr1koDPiBiT7e5zAUuU8Ef91JNpump`
  - ran: TEX up to 2.12x  
    CA `5YxYkQhDy9dAb4tk3MUngR8unHpXWJneRMfXFGuACTEX`
- dev share over 1%: blocked 7, ran 1, dumped 6, flat 0, open 0 (saving losses: keep it)
  - ran: STAMPED up to 1.57x  
    CA `6jWn6hCQSzDHG7FvQ7sLYiWN5xExsKMW3qLj529bpump`

## Daily review (2026-12-26, claude-opus-5-5)
No edge after costs. Under the simple plan, every setup and every stage loses money once costs come out. Before costs the whole set is roughly break-even: about +1.3% gross, which becomes -8.1% after the 9.4% round-trip cost. FINAL_STRETCH looks least bad at about +6.6% gross and -3.1% net, but that is only 34 coins. With a 1.5x / -20% payoff the standard error is around ±5 points, so it can't be told apart from MIGRATED (-8.4%) or from zero. This is one day of data, and much of it is the same fading Christmas meta, so the outcomes are correlated and the effective sample is smaller than 189. The question of whether would-buys beat passes can't be answered: would_buy is n=0, meaning the routine model passed on every coin it reviewed. Its passes did slightly better than the checklist rejects (30.1% vs 25.0% ran, -7.4% vs -8.6% net), which is within noise. 4 of the 5 biggest runners were its passes, but the simple plan caps any winner at +50%, so missing them shows up as a missed tail, not as lost average.
- finding: Costs are the main problem, not coin picking. The average round trip is 9.4% on a $10 buy while gross edge is about +1.3% (n=189). Breaking even on a 1.5x/-20% plan at 9.4% cost needs roughly 40%+ of coins to hit 1.5x first; the actual figure is 27%. The live record says the same thing: $18.83 of the $25.79 lost was fees and slippage.
- finding: FINAL_STRETCH is the strongest setup but still negative: n=34, 32.4% ran, 55.9% dumped, median peak 1.52x, 23.5% hit 2x, net -3.1%. The gap to MIGRATED (n=129, 26.4% ran, net -8.4%) is about 5 points, which is within one standard error.
- finding: DIP is clearly the worst: n=26, 23.1% ran, 76.9% dumped, only 7.7% hit 2x, net -13.3%, about -3.9% even before costs. It is the only setup whose gross is clearly below zero.
- finding: The routine model made zero BUY calls. Its 73 PASSes had 30.1% ran, 67.1% dumped, median peak 1.52x, 24.7% hit 2x and -7.4% net. The 116 checklist rejects had 25.0% ran, median peak 1.24x, 19.0% hit 2x and -8.6% net. The checklist adds a little; the model adds nothing we can measure, because it never chose anything.
- finding: The right tail is real but the simple plan can't reach it. 21.2% of all coins touched 2x, yet the median peak is only 1.28x. The top runners were BAT 97.7x (blocked at checklist), STUPIDINU 56.9x, TAPP 19.6x, GOAT 12.0x and ZQASH 7.6x (all four passed by the model). Four of the five were MIGRATED or FINAL_STRETCH coins under 30 minutes old and under $65k market cap. They took 140 to 320 minutes to peak (ZQASH took 16), so data lag would not have kept us out. These are picked by outcome, so the bucket's base rate is unknown.
- idea to test: Exit test, before any entry rule: re-run every logged coin with a runner exit. Sell 50% at 2x (initials), trail the rest 35% off the high, hard stop at -25%, sell everything at 6h. Use real costs and fill stops at the sampled price when it gaps through. Compare against the 1.5x/-20% plan by setup. If no exit shape makes the full set's gross beat its cost, no entry filter will rescue it.
- idea to test: Cost gate: only coins with est_round_trip_cost_pct ≤ 4% at the intended size. Also recompute every coin's cost at $10, $25 and $50 to see whether the 9.4% is mostly fixed fees (which drop as size grows) or slippage (which grows with size).
- idea to test: FINAL_STRETCH & checklist pass & 5m volume ≥ $10k & buy ratio ≥ 0.55 & flow ratio (5m vs 1h pace) ≥ 1.0, tested with both exits. Accept only if n ≥ 60 for the week and net > 0 with the lower confidence bound above -2%.
- idea to test: Young migrated bucket: setup=MIGRATED & age ≤ 1h & 30k ≤ mcap ≤ 150k & checklist pass & 5m volume ≥ $10k. Report the base rate for the whole bucket, not just the runners, plus net under the runner exit. This is where the top runners came from, so test whether it holds for every coin in it.
- idea to test: Retire DIP unless a sub-bucket proves itself: keep only DIP & drawdown 35–55% from high & flow ratio ≥ 1.0 & buy ratio ≥ 0.55. If that bucket is still under 0% gross for the week, disable DIP entirely.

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
Meta read from scan_movers, not the news. The two live themes are (1) fresh pump.fun/PumpSwap launches under 5 hours old with brand or tech names (Freenet 4.7h, MemeTapp 0.5h, royaldex 0.4h, Zplit 0.9h, TFLY 2.8h, GROK 3.2h, zMeme 4.1h), mostly thin 5m flow, and (2) a privacy/Zcash sliver (ZECT, 52h, $104k mcap, +57% 1h, buy ratio 0.32). The fading side is the old and the joke coins: ZOGE, Imagine, PIE, BBLX and Grotlings have almost no 5m volume, and Aileak.Zip is down 94% in an hour with 5m volume at $10. The Trump, Christmas, Pepe and Doge headlines show up in none of the movers, so the news is not the meta. Setups to research, not buy: Freenet ($278k mcap, $4.8k 5m, 0.53 buys) is the only one with real size, but it is below the $10k 5m bar and its +466% claim does not match the +17% in scan_movers, so I'm using the scan number. MemeTapp and royaldex are very early and very thin, so they are lottery tickets at most. Bankless, Fuku chan and the crawler's Aileak numbers are not in scan_movers, so I can't verify them. Holder, dev and bundle checks still need to run on any name before entry. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- Clara : $87,005 1h vol, $36,912 mcap, +52% 1h  
  CA `FJjsekFi4D5W8jkpMegwR2PiWPMhnGbE4ADheqSdpump`
- Clara: $83,680 1h vol, $60,777 mcap, +143% 1h  
  CA `CYeX1v1jRLzZ4dEnfkNznc6XiyGucAAL3LrJqMK9pump`
- Pyon: $18,977 1h vol, $122,077 mcap, +46% 1h  
  CA `75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump`
- MEMETAPP: $16,843 1h vol, $4,007 mcap, -39% 1h  
  CA `EvAn44Kjq2TRqDzqN5ZKgwZTfoyNwpYvVVYDiYv8TAPP`
- BTC3: $14,765 1h vol, $4,727 mcap, -9% 1h  
  CA `3BYsH9QPhkdfwgWrT8xpwBC9Qc5XnF1xeyh9gaMV5dp9`
