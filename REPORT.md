# Trencher live report

Updated 2026-12-14T21:36:58Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 252 routine calls and 0 plan-limit hits in 48h
- Watch log: 78 coins being followed, 3523 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 21:36Z: 7 coins, 6 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 21:33Z LAST (MIGRATED, $38,308 mcap, $3,474 5m vol): PASS at conviction 3, PASS: bottom buy on a coin with no story behind it. Blocker "no narrative". It's a daily-vote game site with 11 copies of the ticker and $3.5k 5m flow. (V1, V6, V13)  
  CA `5o84YapLYeiFujURZe6ACbhp4KtiCSNUPNdK1sNKpump`
- 21:31Z SI (MIGRATED, $306,758 mcap, $29,431 5m vol): PASS at conviction 3, PASS: chasing a +44% five-minute spike at the high, 5m flow at 0.75x pace, no higher low printed. Blockers: "chasing spike", "flow below pace", "no higher low". Pump shape, not a pullback (V1, V6).  
  CA `2Ts79qFEV7drBzp4Ya7qs8EKkr7fkTgNXiVdFEaNpump`
- 21:22Z FREN (FINAL_STRETCH, $13,366 mcap, $3,399 5m vol): REJECT, Top 10 hold 32.2% ex-pool (>25%) (V13)  
  CA `28rgHHYdJznK3w8dRRBBqPgsgRWfPuvf2LDw6B2ipump`
- 21:20Z entropy (MIGRATED, $44,993 mcap, $91,783 5m vol): REJECT, Dev holds 1.3% (>1%) (V13, V17)  
  CA `9yzeeFKkRxmDvRaQ9SW5mFDFYtP1o4zYGQfw8vz2pump`
- 21:17Z DRKT (MIGRATED, $42,642 mcap, $4,893 5m vol): REJECT, Dev holds 1.1% (>1%) (V13, V17)  
  CA `F9b1WdM5vBivjay9rJDeea3hWpiuZrncqVyPRiVDpump`
- 21:11Z SUPERBOWL (MIGRATED, $122,246 mcap, $5,303 5m vol): PASS at conviction 3, PASS: chasing spike. 5m is up 28% at 7.5x its hourly pace, and the first resistance (prior high at $152k) is only 1.25x away. Blocker: "chasing spike", plus "target too close" (V1, V6).  
  CA `9PDVj6rGiFxQkHG1qLqZAXbfuzPCG8o9otNaL9Mfzo5P`
- 21:07Z Phantom (MIGRATED, $30,107 mcap, $10,765 5m vol): PASS at conviction 2, PASS: too new, no higher low, and 19 copies of "Phantom" with this coin not leading the field. Blocker: "too new" (V1, V6).  
  CA `BjZboRV3wbLRcrNhYxix3RnkTXAqht9WXw1oou293MwA`
- 21:06Z SI (DIP, $108,164 mcap, $12,216 5m vol): PASS at conviction 2, PASS: falling knife, and not the leader of its ticker. Super Inu has the volume and the attention. Blocker: "no higher low" plus "split crowd" (V1, V3).  
  CA `6arRvXvZzRDKYS8NC5Hchi35mdjR91inBgmz2ym2pump`
- 20:55Z WEIGHTS (MIGRATED, $379,005 mcap, $7,784 5m vol): REJECT, Bundles: 5 linked wallet cluster(s) hold 71.9% of supply (>20%) (V17)  
  CA `9vv3fTog9tHyUV14QyxoRf1zT8WaerH7pLfCbYj6pump`
- 20:53Z Vibed (MIGRATED, $148,734 mcap, $2,875 5m vol): PASS at conviction 3, PASS: 9.4% off the high with only $2.9k on the 5m, no catalyst, and no story on the radar. Blocker "chasing" plus thin flow. Wait. (V1, V6)  
  CA `3maK8amcCxaCg21BBdMyJeBjcUcWcLDzMNmAG8nupump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 57, ran 2, dumped 49, flat 3, open 3 (saving losses: keep it)
  - ran: RUNE up to 1.63x  
    CA `BviYtfn4ZEvqvuPf5DVsyzDuEU8mFNipLAfasFStpump`
  - ran: SMY up to 1.69x  
    CA `CRzK94rxyp56is5izhPBt8mxRRoAuVHL4SCaTWxezhSq`
- too new / sniping: blocked 37, ran 4, dumped 32, flat 0, open 1 (saving losses: keep it)
  - ran: Uni up to 1.84x  
    CA `79sQTKMAW5VwP2RuvrBzzQspmE3cvtNSf5UjR5fJpump`
  - ran: BIRD up to 2.5x  
    CA `C2Qmxp4NnVKWF6nFE3s79n9XUFZVJEozikvrH77spump`
  - ran: NoV up to 1.58x  
    CA `eQpkpuXZwsXBSzqpNGN5rRbWvjABhHfaH31ESjVpump`
- flow below pace: blocked 35, ran 6, dumped 25, flat 2, open 2 (saving losses: keep it)
  - ran: BOOM up to 1.7x  
    CA `DXU4Vn8S8gL9G1zJhMMrup2HY6GLoPDbvdr1ngvMpump`
  - ran: CTO up to 1.58x  
    CA `Fr1sapx829MkojZPSKVzmbeFqk6yQBBa8EmVo4Vpump`
  - ran: SI-01 up to 2.16x  
    CA `BgbZcbdbcdfigFtdqQjYzBSoJMUY8akNhdRMStzPpump`
- near the high / chasing: blocked 25, ran 3, dumped 19, flat 1, open 2 (saving losses: keep it)
  - ran: Obby up to 1.62x  
    CA `BPgHF78rieEpbXYfGeZAgqprmABYwfBcE65e4CgGpump`
  - ran: GCAT up to 2x  
    CA `4F3GzggqKquHDUkVXCqv6L1Mp9RjpyrdK4tsmp9Ypump`
  - ran: CONDUIT up to 1.75x  
    CA `59NoRcEBYdDHiEADvQHwLd94R48KLwJPouCwjEDcpump`
- RugCheck danger: blocked 16, ran 4, dumped 11, flat 1, open 0 (saving losses: keep it)
  - ran: SMH up to 1.91x  
    CA `EemqQ1v6bo5yb7Fpxrv2LiuWXHrRYPk9fhT7Qppip37Q`
  - ran: BEATCAT up to 1.66x  
    CA `3k5WaAqRUMCieYMw4MCbGHS3WMu3FSJjmXJD2ty9pump`
  - ran: BCAT up to 1.54x  
    CA `8M8o86wSg5Gsx3VjhmMcBBeWF8cfTKj6b3gD2kDspump`
- thin 5m volume: blocked 14, ran 1, dumped 6, flat 3, open 4 (saving losses: keep it)
  - ran: BOX up to 1.74x  
    CA `CggcHtuXYwMpHywaQLb5HMfedX3Ww7nEe5yntgBfU1Mc`
- falling knife (code): blocked 14, ran 2, dumped 11, flat 1, open 0 (saving losses: keep it)
  - ran: BEATCAT up to 1.66x  
    CA `3k5WaAqRUMCieYMw4MCbGHS3WMu3FSJjmXJD2ty9pump`
  - ran: BROK up to 2.06x  
    CA `2eqFvLZTCUNxNPSKVdcpjFPuudvP44fHSQVJHyVgETCH`
- falling knife / no higher low: blocked 11, ran 1, dumped 8, flat 1, open 1 (saving losses: keep it)
  - ran: SATOSHI up to 1.5x  
    CA `ByCrFtB4K6pcNgyAtuXkRiCSR9u8KPsb3WSWmLjtxRaH`
- bundles over the line: blocked 8, ran 1, dumped 4, flat 2, open 1 (saving losses: keep it)
  - ran: ZERGING up to 1.53x  
    CA `BQHRuZixm7GNyYrzVwf92tayDs1kC54dQB6LoryTpump`
- dev share over 1%: blocked 7, ran 1, dumped 4, flat 1, open 1 (saving losses: keep it)
  - ran: DRKT up to 1.78x  
    CA `F9b1WdM5vBivjay9rJDeea3hWpiuZrncqVyPRiVDpump`

## Daily review (2026-12-14, claude-opus-5-5)
Nothing shows a positive edge after costs yet. All 152 settled coins and every setup and stage have negative net results under the simple plan. Before costs the overall result is about +1% (-8.5% net plus 9.3% average cost), so this is a break-even coin flip that costs turn into a loss. That is the same story as the 22 real trades, where fees and slippage were $18.83 of the $25.79 lost. The overall loss is real: with outcomes spread from +50% to -20%, the rough 95% range is about -13% to -3% for all coins and about -14% to -1% for MIGRATED (n=103). FINAL_STRETCH (n=37) and DIP (n=12) are too small to call. The routine model made zero would-buys in 24 hours, so there is nothing to compare against what it passed on. Coins it passed on did -11.4% against -6.3% for coins that failed the checklist, so coins that cleared the checklist did no better than coins it rejected (the gap is within noise).
- finding: Costs decide the result. Average round-trip cost is 9.3% (9.2–9.5% in every setup) on a $10 buy. Overall: ran 28.3%, dumped 66.4%, so roughly 0.283×50 − 0.664×20 ≈ +0.9% before costs and −8.5% after. With a 1.5x / −20% exit and 9.3% cost, about 42% of coins would have to hit 1.5x first just to break even. The observed rate is 28%.
- finding: By setup, all negative: MIGRATED n=103, ran 29.1%, net −7.7%. FINAL_STRETCH n=37, ran 29.7%, net −8.7%. DIP n=12, ran 16.7%, net −14.9%. DIP is the worst and least tested. 12 coins can't support it, and they don't argue for keeping it either.
- finding: By stage: checklist_failed n=85, ran 31.8%, net −6.3%. Brain PASS n=67, ran 23.9%, net −11.4%. would_buy n=0. Coins that cleared the checklist and reached the brain did no better than coins the checklist rejected, possibly worse. The checklist shows no stock-picking value in this window, only safety value.
- finding: Big moves are common but the 1.5x take-profit caps them: 24.3% of coins hit 2x somewhere in the 6h window (37/152, the same share in each setup), and the median peak is 1.37x. Hitting 2x is counted regardless of whether −20% came first, so this overstates what a 2x exit would capture. It is still the only lever in the data that could cover a 9% cost.
- finding: Top runners were all rejected: Snowloop 10.75x (MIGRATED, 135k mcap, 8 min old, brain PASS), GLOOSH 9.06x (MIGRATED, 127k, checklist fail), RUNE 7.18x (checklist fail), SI 5.91x in 11 min (DIP, brain PASS), BIRD 5.82x (brain PASS). That's 5 coins: anecdote, not a pattern. The fat tail sits in the rejects, and the simple plan would have sold all of them at 1.5x anyway.
- idea to test: Exit test before any entry test: same logged entries, compare (a) 1.5x / −20%, (b) 2x / −20%, (c) sell half at 1.5x and trail the rest 30% below the peak, stop −20%. Use first-touch ordering on the sampled path and charge cost per sell leg. If no exit beats −3% net across the whole week's sample, no entry filter will rescue it.
- idea to test: Cost gate: only count coins where avg_cost_pct ≤ 5 (deep pools). Compare net against coins with cost above 6%. If the cheap-pool group is still negative before costs, the problem is the coins, not the fees.
- idea to test: MIGRATED, mcap ≥ 100k, age_hours ≤ 1, 5m volume ≥ $20k, flow ratio (5m volume ÷ hourly pace) ≥ 1.0. Suggested only by Snowloop and GLOOSH (n=2), so treat it as a hypothesis and require n ≥ 100 before trusting any result.
- idea to test: FINAL_STRETCH only when bonding progress ≥ 70% (or mcap ≥ 0.7 × bond level). Coins tagged FINAL_STRETCH at 13–17k mcap are not in the final stretch (V1). Compare net for properly tagged FINAL_STRETCH coins against the rest.
- idea to test: DIP only when drawdown from the high is 40–60%, peak mcap ≥ 70k, buy ratio ≥ 0.55 and 5m volume ≥ hourly pace (V1, V6). If that subset is still negative at n ≥ 50, drop DIP for now.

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
Trencher: The meta is split across three things, not one story. (1) Inu-style dog names with real buy flow: Super Inu (SI, CA 2Ts79qFEV7drBzp4Ya7qs8EKkr7fkTgNXiVdFEaNpump) is $78k mcap, $34k 5m, 71% buys, +232% 1h, 0.4h old. Stable Inu, also ticker SI (CA 6arRvXvZzRDKYS8NC5Hchi35mdjR91inBgmz2ym2pump), is $131k with only $5k 5m, so the CA decides which one you mean. (2) Sub-hour pump.fun and pumpswap launches with buy-heavy 5m flow: ANN (annboard.fun, $30.5k, $26.7k 5m, 60% buys, 0h old) and LAST (lastcountry, $34k, $2.3k 5m, 67% buys). (3) Fading: Stonkbox BOX (-27%, 12% buys), SuperBowl 2027 (-25%), Smoney SMY (-74%), Remember Punch (-31%), Construct dead, and Anime Bitcoin ABTC (+39% but only $691 5m). Setups to research, not buys: Super Inu as a MIGRATED candidate. It passes age under 12h, mcap over $30k and 5m over $10k, but its 5m is about 44% of mcap, so holder, dev and bundle checks decide it, and any entry needs a written stop. ANN is only a research item, since its 5m is about 88% of mcap, which reads as a farm until proven otherwise. Stable Inu fails the $10k 5m floor. Correction: the crawler's summary numbers don't match its own scan rows (it claims Stable Inu $95k 5m, BOX +460% 1h, SuperBowl +161% and ABTC $8.4k 5m). I used the raw scan rows. Hamunigiri, UPDUCK, HODL and the anime-cluster names aren't in the scan data, so I'm not naming them. No Trump-named coin is moving, so the dinner headlines are noise. Nothing has been entered; this is paper.

## Moving most in its scans, last 30 min (1h volume)
- SI: $471,637 1h vol, $295,791 mcap, +388% 1h  
  CA `2Ts79qFEV7drBzp4Ya7qs8EKkr7fkTgNXiVdFEaNpump`
- DRKT: $448,807 1h vol, $42,642 mcap, +81% 1h  
  CA `F9b1WdM5vBivjay9rJDeea3hWpiuZrncqVyPRiVDpump`
- entropy: $92,164 1h vol, $47,908 mcap, +3% 1h  
  CA `9yzeeFKkRxmDvRaQ9SW5mFDFYtP1o4zYGQfw8vz2pump`
- ANN: $56,785 1h vol, $1,383 mcap, -94% 1h  
  CA `GX4mL8sVDJdCLtcvpTiaGGsCjxpQ9EY1foD1yMDACNXu`
- Dax: $48,691 1h vol, $10,707 mcap, -55% 1h  
  CA `7BkrR6ys9eEpW9JPetT7YyYiS58d4cZD7PhvEYGr1Q8K`
