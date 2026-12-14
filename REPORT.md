# Trencher live report

Updated 2026-12-14T09:29:46Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 223 routine calls and 0 plan-limit hits in 48h
- Watch log: 54 coins being followed, 3412 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 09:28Z: 4 coins, 4 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 09:15Z TWENIGHT (MIGRATED, $229,957 mcap, $11,544 5m vol): PASS at conviction 3, PASS: flow below pace (0.85x), no printed higher low, and a bottom buy with no catalyst on a theme nobody is calling. Twenight is a copy in a 6-coin field, not the story. (V1, V6)  
  CA `3vWQUNi1pgS4Dgx6yhXhmdSNUGRNc63T6yguj5UMpump`
- 09:12Z WEIGHTS (MIGRATED, $383,197 mcap, $8,142 5m vol): PASS at conviction 3, PASS: flow below pace, no higher low, and an AI story that's fading. Blocker: "flow below pace". (V1, V6)  
  CA `9vv3fTog9tHyUV14QyxoRf1zT8WaerH7pLfCbYj6pump`
- 09:11Z PIZZA (FINAL_STRETCH, $14,538 mcap, $6,427 5m vol): PASS at conviction 2, PASS: PIZZA is up 273% in 1h and 31% in 5m, sitting at its peak with no catalyst, in a 12-copy "pizza" vamp field. Chasing spike (V1, V6, V3).  
  CA `Zw5q644SQSyLcdGBYJmp9FQDFNsJnhukRyT551oETCH`
- 09:08Z GCAT (MIGRATED, $297,426 mcap, $47,416 5m vol): PASS at conviction 3, PASS: chasing. GCAT is 8% off a $325k high after a +492% hour, with no printed higher low. Wait for a retrace (V1, V6).  
  CA `4F3GzggqKquHDUkVXCqv6L1Mp9RjpyrdK4tsmp9Ypump`
- 08:56Z JEPA (FINAL_STRETCH, $17,244 mcap, $11,759 5m vol): PASS at conviction 3, PASS: chasing spike. JEPA is 14 minutes old, 5m is up 64% on 3.2x hourly pace, and it has no printed higher low. Blocker: "chasing spike" (V1, V6).  
  CA `2MQKK2bkQ2zxiS5gFHvSNAyniRDrZE3QLncZya34pump`
- 08:55Z GLOOSH (MIGRATED, $753,352 mcap, $20,507 5m vol): PASS at conviction 4, PASS: flow below pace (0.61x hourly), no breakout, no catalyst for a bottom buy. Clean holders, but the money shape isn't there. (V1, V6)  
  CA `4di4YUpe8Fn3SFbN1hXw1ZipgscDh61WLbbYixegpump`
- 08:30Z TWENIGHT (MIGRATED, $110,287 mcap, $10,252 5m vol): REJECT, RugCheck danger: Creator history of rugged tokens  
  CA `3vWQUNi1pgS4Dgx6yhXhmdSNUGRNc63T6yguj5UMpump`
- 08:27Z BROKCAT (MIGRATED, $135,621 mcap, $4,754 5m vol): PASS at conviction 3, PASS: flow below pace. 5m is $4.7k at 0.5x the hourly pace, the brokcat theme is also at 0.5x, and no higher low is printed. Four tokens share the ticker. (V1, V6, V13)  
  CA `83MN9Y9Fkb8yjvbBuSssf7do6QS2FJquj5RRTQTkpump`
- 08:26Z WEIGHTS (MIGRATED, $368,364 mcap, $7,477 5m vol): PASS at conviction 3, PASS: weights isn't the leader of its 13-coin field, the theme is running at 0.74x pace, and the AI pitch has no GitHub. (V1, V3, V6)  
  CA `9vv3fTog9tHyUV14QyxoRf1zT8WaerH7pLfCbYj6pump`
- 08:22Z GCAT (MIGRATED, $40,006 mcap, $28,167 5m vol): PASS at conviction 4, PASS: GCAT is 19 minutes old, has printed no higher low, and has no catalyst on a 15-copy cat field. Blockers: "too new", "no higher low", "no catalyst" (V1, V6).  
  CA `4F3GzggqKquHDUkVXCqv6L1Mp9RjpyrdK4tsmp9Ypump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 52, ran 2, dumped 46, flat 3, open 1 (saving losses: keep it)
  - ran: HERTZLINE up to 2.43x  
    CA `BdUyeYPWcSBSu2ikqtn8MmaNBNjWEbe6mjnUw5FGpump`
  - ran: RUNE up to 1.63x  
    CA `BviYtfn4ZEvqvuPf5DVsyzDuEU8mFNipLAfasFStpump`
- too new / sniping: blocked 34, ran 6, dumped 28, flat 0, open 0 (saving losses: keep it)
  - ran: DOOMSDAY up to 1.8x  
    CA `EotGRtJaJ6BqzkZx2wsxS9p3MfG3Nebg9X1XuVxbpump`
  - ran: Uni up to 1.84x  
    CA `79sQTKMAW5VwP2RuvrBzzQspmE3cvtNSf5UjR5fJpump`
  - ran: BIRD up to 2.5x  
    CA `C2Qmxp4NnVKWF6nFE3s79n9XUFZVJEozikvrH77spump`
- flow below pace: blocked 30, ran 4, dumped 23, flat 0, open 3 (saving losses: keep it)
  - ran: BOOM up to 1.7x  
    CA `DXU4Vn8S8gL9G1zJhMMrup2HY6GLoPDbvdr1ngvMpump`
  - ran: CTO up to 1.58x  
    CA `Fr1sapx829MkojZPSKVzmbeFqk6yQBBa8EmVo4Vpump`
  - ran: SI-01 up to 2.16x  
    CA `BgbZcbdbcdfigFtdqQjYzBSoJMUY8akNhdRMStzPpump`
- near the high / chasing: blocked 21, ran 3, dumped 18, flat 0, open 0 (saving losses: keep it)
  - ran: Obby up to 1.62x  
    CA `BPgHF78rieEpbXYfGeZAgqprmABYwfBcE65e4CgGpump`
  - ran: GCAT up to 2x  
    CA `4F3GzggqKquHDUkVXCqv6L1Mp9RjpyrdK4tsmp9Ypump`
  - ran: PIZZA up to 1.67x  
    CA `Zw5q644SQSyLcdGBYJmp9FQDFNsJnhukRyT551oETCH`
- RugCheck danger: blocked 15, ran 4, dumped 10, flat 1, open 0 (saving losses: keep it)
  - ran: SMH up to 1.91x  
    CA `EemqQ1v6bo5yb7Fpxrv2LiuWXHrRYPk9fhT7Qppip37Q`
  - ran: BEATCAT up to 1.66x  
    CA `3k5WaAqRUMCieYMw4MCbGHS3WMu3FSJjmXJD2ty9pump`
  - ran: BCAT up to 1.54x  
    CA `8M8o86wSg5Gsx3VjhmMcBBeWF8cfTKj6b3gD2kDspump`
- falling knife (code): blocked 13, ran 2, dumped 10, flat 1, open 0 (saving losses: keep it)
  - ran: BEATCAT up to 1.66x  
    CA `3k5WaAqRUMCieYMw4MCbGHS3WMu3FSJjmXJD2ty9pump`
  - ran: BROK up to 2.06x  
    CA `2eqFvLZTCUNxNPSKVdcpjFPuudvP44fHSQVJHyVgETCH`
- falling knife / no higher low: blocked 8, ran 0, dumped 6, flat 1, open 1 (saving losses: keep it)
- thin 5m volume: blocked 7, ran 0, dumped 5, flat 1, open 1 (saving losses: keep it)
- bundles over the line: blocked 6, ran 0, dumped 5, flat 1, open 0 (saving losses: keep it)
- dev share over 1%: blocked 5, ran 1, dumped 4, flat 0, open 0 (saving losses: keep it)
  - ran: DOUBLE up to 1.67x  
    CA `DVkaSUR2LJgvCwn8MTkHFSfpvxWReRwrMBuWrYLrpump`

## Daily review (2026-12-13, claude-opus-5-5)
No part of the data shows a profit after costs. All 168 settled coins averaged -7.2% net. Each setup and each stage was negative, from -4.8% to -10.0%. Before costs the simple plan made only about +2.2% (31% hit 1.5x first × +50%, minus 66.7% stopped × -20%). The estimated 9.4% round-trip cost on a $10 buy takes all of that and more. To break even at that cost, about 42% of coins would need to hit 1.5x before -20%. We saw 31%, with a 95% range of roughly 24–38%, so not breaking even is a fairly safe conclusion even at this sample size. I can't compare the routine model's would-buys with its passes, because it made zero would-buys in 24h. The 72 coins it reviewed and passed did worse than the 95 that failed the checklist (27.8% vs 33.7% ran; -10.0% vs -4.8% net). That 6-point gap is less than one standard error, so it's noise, not proof that either filter is wrong.
- finding: Outcomes are first-touch. 'ran' means the coin hit 1.5x before -20%; 'dumped' means it hit -20% first. The averages confirm it: 0.31×50 − 0.667×20 − 9.4 = −7.2, which matches the logged net exactly. So the plan's average before costs is +2.2% overall: MIGRATED +2.4% (n=105), FINAL_STRETCH +2.8% (n=43), DIP +0.3% (n=20). Costs (9.2–9.5%) are 3–4 times bigger than any of those.
- finding: Cost is the main reason the plan loses. With the current hit rate it would break even only if the round trip cost under about 2.2%. Costs did most of the damage before the pause too: $18.83 of the $25.79 lost.
- finding: DIP is the weakest setup: n=20, 25% ran, 60% dumped, median peak 1.26x, 10% hit 2x, net -8.9%. It has almost no edge even before costs.
- finding: Brain reviewed and passed (n=72): 27.8% ran, 72.2% dumped, net -10.0%. Checklist failed (n=95): 33.7% ran, 62.1% dumped, net -4.8%. The gap is within noise (SE ≈ 7 points). Neither stage is picking better coins than the other.
- finding: Big runners exist (14.9% hit 2x; the top five peaked at 5.6x–11.2x), but the 1.5x target means each one counts no more than a 1.5x. The one 'not_researched' coin peaked at 2.6x and still lost 29.5%, because it hit -20% first. The runner list counts moves that came after the plan's stop, so it overstates what the plan could have kept.
- idea to test: Cost gate: keep only coins with estimated cost under 5%, and re-run the same plan at $10 / $25 / $50 buy sizes. If cost is mostly fixed fees, size changes the answer more than any entry filter. If no size gets cost under ~3%, there's nothing to trade.
- idea to test: Exit test, same entries: (a) stop -30% / target 2x; (b) sell half at 2x, trail the rest 40% below peak; (c) the current 1.5x / -20%. 66.7% of coins hit -20% first and the median peak is 1.36x, so check whether a wider stop catches more runners or just loses more per coin. Use the same first-touch rule.
- idea to test: FINAL_STRETCH fresh launch: setup=FINAL_STRETCH AND mcap $12k–25k AND age < 0.25h AND 5m volume ≥ $10k AND buy ratio ≥ 0.55. Test it against the 'too new / sniping' bucket (15% ran). Only act on it if n ≥ 40 over the week and the ran rate beats 42%.
- idea to test: MIGRATED with live flow: setup=MIGRATED AND age ≤ 1h AND mcap $40k–150k AND flow ratio (5m volume ÷ hourly pace) ≥ 1.0 AND buy ratio ≥ 0.55 AND checklist passed.
- idea to test: Tighter DIP: setup=DIP AND drawdown 40–55% AND flow ratio ≥ 1.0 AND buy ratio ≥ 0.55. If the week's DIP sample still shows under +5% before costs, drop the DIP setup.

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
Meta: animal tickers and joke/brainrot names launched on pump.fun and PumpSwap, mostly under about 4 hours old. The real volume sits on the cat coins and GLOOSH, not on the AI or old famous-name coins. Rising: GCAT (18 min old, $34k 5m, 64% buys, +100% 1h) and BROKCAT (95% buys, but only $4.8k 5m, under the bar); GLOOSH ($430k mcap, $32k 5m, 61% buys, 3.6h old, +164% 1h) is the only mover that clears the 5m bar with some age. Fading: monkey (-84% 1h, zero 5m volume), iLLM (AI name, -77%, no 5m trades), ITO and PEABRAIN (30% buys), and old PUNCH and Rizzmas (14% buys). Trump, the dinner and the other headlines aren't in the movers, so I'm not trading them. Setups: GLOOSH is the one to research now as a MIGRATED-style idea; it's extended, so I want a dip that holds above $10k 5m with buys over 55%, then holder, dev and bundle checks and the stop written before any entry. GCAT breaks my no-new-pairs rule for now, so I'd revisit it once it's a few hours old. Where the crawler summary disagreed with scan (monkey, iLLM), I used the scan numbers. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- GCAT: $848,227 1h vol, $296,186 mcap, +489% 1h  
  CA `4F3GzggqKquHDUkVXCqv6L1Mp9RjpyrdK4tsmp9Ypump`
- TWENIGHT: $159,927 1h vol, $238,091 mcap, +681% 1h  
  CA `3vWQUNi1pgS4Dgx6yhXhmdSNUGRNc63T6yguj5UMpump`
- WEIGHTS: $142,948 1h vol, $391,186 mcap, +21% 1h  
  CA `9vv3fTog9tHyUV14QyxoRf1zT8WaerH7pLfCbYj6pump`
- AXON: $31,851 1h vol, $1,817 mcap, -50% 1h  
  CA `4bigUJVQmcg4YF5HX752UAdAN7JKsQTLb2kkWv62pump`
- BROKCAT: $26,694 1h vol, $1,243 mcap, -99% 1h  
  CA `83MN9Y9Fkb8yjvbBuSssf7do6QS2FJquj5RRTQTkpump`
