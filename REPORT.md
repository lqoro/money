# Trencher live report

Updated 2026-12-25T13:17:20Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 207 routine calls and 0 plan-limit hits in 48h
- Watch log: 69 coins being followed, 3190 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 13:16Z: 3 coins, 2 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 13:10Z Imagine (DIP, $961,458 mcap, $792 5m vol): REJECT, 5m volume $792 is dead (<$2,000) (V1)  
  CA `EpFTb2XcGiMyGLykZ9VYmyPWz2AHEwAggqSbwJpypump`
- 13:08Z HIVE (MIGRATED, $43,422 mcap, $12,656 5m vol): PASS at conviction 3, PASS — flow at 0.82x pace, 43 minutes old, entry would sit far above any printed higher low, and a 4.5% bundle inside a 14-copy hive field. Blockers: flow below pace, too new, mid-range, no bottom-buy catalyst (V1, V3, V6).  
  CA `x8UMiFUa6zfCNvhcVbSFng7osqmGhANi1nXn5XxEx1Z`
- 13:02Z ZECT (MIGRATED, $435,915 mcap, $2,854 5m vol): REJECT, Top 10 hold 25.8% ex-pool (>25%) (V13)  
  CA `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump`
- 13:01Z KEKMAS (MIGRATED, $315,986 mcap, $3,229 5m vol): REJECT, RugCheck danger: Creator history of rugged tokens  
  CA `4L5kLF18XA1BjHj1gR3N2KCdQxP6CiMpcoBMzggdpump`
- 12:54Z HELP (MIGRATED, $2,683,318 mcap, $10,441 5m vol): REJECT, RugCheck danger: Top 10 holders high ownership  
  CA `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG`
- 12:53Z FKFS (MIGRATED, $161,718 mcap, $5,448 5m vol): PASS at conviction 3, PASS: chasing spike. FKFS's last 5m candle is up 41% and the coin is still bouncing off an hour low. No higher low has printed yet and no story is attached. Wait for the retrace (V1, V6).  
  CA `CFDzXqtLz8dPQFUjhcsC2sXuFVHkv3hSjBuMaKBpump`
- 12:49Z DSI (MIGRATED, $373,357 mcap, $7,043 5m vol): REJECT, LP only 59% burned/locked (V2, V3, V6)  
  CA `3Uc8RDJb3nyeVAqXTJyGpW6DpDUomce6TdkMvXuvpump`
- 12:41Z RACCT (DIP, $127,109 mcap, $2,437 5m vol): REJECT, Top 10 hold 27.6% ex-pool (>25%) (V13)  
  CA `8RXajqePTQccu34s3pmD4BMnHh152xuEzZgoqrhKPDGt`
- 12:40Z ZBOND (MIGRATED, $42,730 mcap, $6,178 5m vol): PASS at conviction 3, PASS: flow below pace, no catalyst, 0.6-day-old domain. Farm-shaped copy in a 7-copy field. (V1, V6, V13)  
  CA `AeUtyij6nnZm3yRd2FZaWWkhYJ48Br1aZfKDKDxwpump`
- 12:25Z Imagine (DIP, $898,015 mcap, $2,987 5m vol): REJECT, Dev holds 1.9% (>1%) (V13, V17)  
  CA `EpFTb2XcGiMyGLykZ9VYmyPWz2AHEwAggqSbwJpypump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 53, ran 7, dumped 40, flat 4, open 2 (saving losses: keep it)
  - ran: Christmas up to 2.14x  
    CA `3gBsjiKtDyftVgf9SQH7vpgMVFYuZG65SWdzL8y9pump`
  - ran: RESIST up to 2.38x  
    CA `2u6j2HGmT6GvkLYNXnahSakb224FPLjThZyQfXUbznfc`
  - ran: Christmas up to 1.73x  
    CA `3ikRLUUYS153cHXEgmcZuayt6y9De2gtbR6pp2VFpump`
- RugCheck danger: blocked 35, ran 8, dumped 24, flat 0, open 3 (saving losses: keep it)
  - ran: ICEFROG up to 1.81x  
    CA `8LLRMDqzLQ2QSJRLfhND349W5D6TWhsLgtvkZEhUpump`
  - ran: ZOLC up to 1.53x  
    CA `HB2dpKwaJteUxvCSnHRqRqtny1z5n4pDbkX8SW1wpump`
  - ran: KEKIUS up to 1.64x  
    CA `6JoK3xvAc9xn5Tg3yG55kAherNwhTkTER84nyUFzpump`
- too new / sniping: blocked 31, ran 3, dumped 25, flat 2, open 1 (saving losses: keep it)
  - ran: Zclassic up to 1.77x  
    CA `GA8v1o5FMpfBmxReMVN9X4suiE99YGkSbTwqCwiZCASH`
  - ran: BIT up to 1.6x  
    CA `569Km53Gy6mgr5fvDAfFJS7WP2gnk6C5df1LzB92Dbit`
  - ran: XMASMOON up to 1.71x  
    CA `4begi4sT8xAHeeqwEZEoa9qPUrtGLD6bn3wKKAPKpump`
- flow below pace: blocked 29, ran 3, dumped 26, flat 0, open 0 (saving losses: keep it)
  - ran: CLANKER up to 1.65x  
    CA `F8mgpdnore7BpgzNuQPizTfasCGpmYW1YwSiybeVvqGK`
  - ran: NICHOLAS up to 1.63x  
    CA `Cy5LN1GxraWVjVM9f43no4XVu31wdokJFCbbJtFFpump`
  - ran: CI up to 1.5x  
    CA `GQAthKNHV9coigwCivcALtMy7vHigLsPypeWEnBKpump`
- near the high / chasing: blocked 22, ran 2, dumped 18, flat 1, open 1 (saving losses: keep it)
  - ran: KEKIUS up to 2.38x  
    CA `3NB4NWyVC3zDyQzGmDeBWnwY4hZ9vLH6eUwcy3urpump`
  - ran: RIFFLE up to 2.23x  
    CA `CNXbwB4ZeT2FepTyTVuyRttb23WSt8MFpQYueG1Apump`
- bundles over the line: blocked 20, ran 2, dumped 15, flat 2, open 1 (saving losses: keep it)
  - ran: Shoggoth up to 2.14x  
    CA `2SdS1R8DnK3DFeSWNubNyhotyyK4K6LfhsLZ7uQ3pump`
  - ran: JYNX up to 1.6x  
    CA `23Hgu9qrgp9F7RVEmedgZvd43RApjWMKjEP3wEG5pump`
- falling knife (code): blocked 18, ran 2, dumped 16, flat 0, open 0 (saving losses: keep it)
  - ran: KolMas up to 1.87x  
    CA `3hZDcUFZLUUj6wyUmharAmySu5X7NhhXdddbCXvdpump`
  - ran: GOAT up to 1.51x  
    CA `6bctRewKLjwwx8GqeRB1iywLgQz2HZGVjKKMNouZpump`
- falling knife / no higher low: blocked 13, ran 2, dumped 10, flat 1, open 0 (saving losses: keep it)
  - ran: RIFFLE up to 2.23x  
    CA `CNXbwB4ZeT2FepTyTVuyRttb23WSt8MFpQYueG1Apump`
  - ran: STACK up to 1.79x  
    CA `4qz4JjW7zv8mr1PT3o7szqSce72gFz8vuAaZMBQstack`
- dev share over 1%: blocked 10, ran 1, dumped 8, flat 0, open 1 (saving losses: keep it)
  - ran: STAMPED up to 1.57x  
    CA `6jWn6hCQSzDHG7FvQ7sLYiWN5xExsKMW3qLj529bpump`
- thin 5m volume: blocked 8, ran 2, dumped 4, flat 0, open 2 (saving losses: keep it)
  - ran: $PASS up to 1.5x  
    CA `8Y2x8vgv9qvqN3qPSw2cLxF8mtQGhw3zWtq68xmxpump`
  - ran: Ladder up to 1.6x  
    CA `4MXBHE2wsq96Yb8AWfTALkBnj61SrU69dKJQFNm5pump`

## Daily review (2026-12-25, claude-opus-5-5)
Nothing shows a positive edge after costs. All 194 settled coins netted -7.1% on the simple plan. The best setup, MIGRATED, netted -6.2% (n=136). Before costs the whole sample made about +2.2% (net -7.1 plus 9.3 cost), and with roughly ±5pp of noise at this n that gross number can't be told apart from zero. The net loss, though, is clearly real: about -7 ±2.4pp standard error, and the coins are correlated (same day, same Christmas meta, repeated tickers), so the true uncertainty is bigger. The question about the routine model can't be answered: it made 0 would-buys in 24h. The coins it researched and passed on did no better than the coins the checklist rejected (-9.8% vs -5.9%, n=62 vs 132), and that gap is within noise. The ~9.3% round-trip cost on a $10 buy is the main problem, not coin selection. Stay paused.
- finding: Costs decide the result. Average round trip is 9.3% of a $10 buy; gross is about +2.2% (MIGRATED ~+3.0, FINAL_STRETCH ~+1.7, DIP ~-1.5). No setup beats its own cost.
- finding: MIGRATED: n=136, ran 30.9%, hit 2x 25.7%, net -6.2%. Least bad, still negative.
- finding: FINAL_STRETCH: n=32, ran 28.1%, hit 2x 18.8%, net -8.0%, cost 9.7% (the highest; thinner bonding-curve pools).
- finding: DIP: n=26, ran 19.2%, hit 2x 7.7%, net -10.8%. Worst on every measure. Buying pullbacks didn't work in this sample.
- finding: Stages: checklist_failed n=132, ran 31.1%, net -5.9%. brain_passed n=62, ran 24.2%, hit 2x 16.1%, net -9.8%. The coins that cleared the checklist and were researched did no better, maybe worse, than the rejects. The ~3.9pp gap has a standard error of ~5pp, so it isn't significant, but nothing says the checklist is picking winners either. Its value shows up as avoided rugs, not better returns.
- idea to test: Cost gate: within setup=MIGRATED, compare net among coins with est_cost_pct ≤ 5% against the rest. If cheap-to-trade coins aren't positive net, no selection rule will save a $10 size. Also re-cost the same entries at $25 and $50 to see whether fixed fees or slippage dominates.
- idea to test: Exit variant on the same logged entries (no new selection): sell half at 1.5x, hold the rest to 3x or a trailing stop 30% off the peak, stop -20%, same rule that the loss counts when both levels are crossed between samples. This tests whether the 77% follow-through from 1.5x to 2x pays for the extra drawdown. Report by setup.
- idea to test: Young MIGRATED bucket: setup=MIGRATED AND age_hours < 1 AND mcap 40k–200k AND 5m_volume ≥ 10k, net vs MIGRATED with age_hours 1–12. Pre-register it now, since the hint comes from a list picked by outcome.
- idea to test: Flow confirmation: setup=MIGRATED AND flow_ratio (5m vol / (1h vol/12)) ≥ 1.5 AND buy_ratio ≥ 0.55 AND drawdown_from_high between 15% and 50%, vs MIGRATED baseline net -6.2%.
- idea to test: Retire or narrow DIP: test DIP only where drawdown 40–55% AND flow_ratio ≥ 1.0 AND peak mcap ≥ 150k. If the week's data still shows DIP net below MIGRATED, drop the setup.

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
The trenches are thin and split across several small themes, not one. Rising: fresh pump.fun names with buy-heavy flow, HIVE (Hivemind, 0.7h old, $46k cap, +75% 1h, 55% buys, $12.9k 5m) and FKFS (Fat Kid Fatter Stacks, +72% 1h, 74% buys, $10.2k 5m), plus ZBOND (+71%, 64% buys, $6.2k 5m, under the bar). Help/charity names are mixed: HELP SOMEBODY has $10.8k 5m and 72% buys on a $2.7M cap but is down 12% 1h, while THE HELPING BULL runs on $394 5m and JESUS is quiet, and the holiday KEKMAS (+47%) is fading now that Christmas is today. Fading: jellyball -74%, Example -89%, TRANSPARENCY -59%, Mootoo -45% at 12% buys, and ZECT (the privacy/ZEC name) at -11% on $3k 5m, so ZEC is not carrying volume in this scan. Setups to research now: HIVE as a small probe only if its 5m holds above $10k with the stop written first; FKFS on a pullback that keeps its 5m volume; HELP SOMEBODY as a watch only if its 5m stays above $10k. The crawler's summary numbers (ZECT $36.5k 5m, zbond +1075%, the "Example" +405%, STAMP $13.9k) don't match scan_movers, so I used scan_movers only; holder, dev and bundle checks still run on each before any entry. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- HIVE: $185,737 1h vol, $45,752 mcap, +75% 1h  
  CA `x8UMiFUa6zfCNvhcVbSFng7osqmGhANi1nXn5XxEx1Z`
- HELP: $139,340 1h vol, $2,738,471 mcap, -12% 1h  
  CA `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG`
- DSI: $92,635 1h vol, $376,251 mcap, -13% 1h  
  CA `3Uc8RDJb3nyeVAqXTJyGpW6DpDUomce6TdkMvXuvpump`
- jellyball: $71,185 1h vol, $2,800 mcap, -82% 1h  
  CA `E29Nt88AEkPTv3gjTB9JkcSii2HBNv1jL3T86HsRpump`
- ZECT: $67,634 1h vol, $438,577 mcap, -11% 1h  
  CA `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump`
