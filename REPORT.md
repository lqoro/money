# Trencher live report

Updated 2026-12-26T01:22:32Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 198 routine calls and 0 plan-limit hits in 48h
- Watch log: 75 coins being followed, 3062 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 01:21Z: 6 coins, 5 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 01:18Z ZOGE (MIGRATED, $1,876,897 mcap, $2,706 5m vol): PASS at conviction 3, PASS: ZOGE is 9% off its $2.06M high (chasing), first resistance is only 1.1x away, and 5m flow is $2.7k, far under $10k. Blocker: chasing / target too close / flow below pace (V1, V6).  
  CA `61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4`
- 01:17Z ZC (FINAL_STRETCH, $17,813 mcap, $25,106 5m vol): PASS at conviction 2, PASS — 0.7-day-old domain, a 1-star repo and "AI/agent" claims on a Zcash copycat that's 4 names deep, with 5m volume at 8.3x pace and flat flow. Blocker: dead story / LARP (V1, V6, V13).  
  CA `E6LZCrWqJTCG9ap3hFe956PRNkMgZ2Jyx2Btx3fBpump`
- 01:17Z CI (FINAL_STRETCH, $12,680 mcap, $47,638 5m vol): PASS at conviction 3, PASS: chasing spike, no higher low, and 25 copies in the field. A 615% 5m candle at 12x hourly pace is a spike, not a base. (V1, V6)  
  CA `2EzC2xfEaXzLJqSz24HNbn3ZZk6pvuV65XRNeWVbpump`
- 01:14Z Pepe++ (MIGRATED, $146,988 mcap, $93,575 5m vol): REJECT, RugCheck danger: Creator history of rugged tokens  
  CA `B47DbJqBipHYEVUfhTiRaa8huYAaAHbnYWEvcpLLpump`
- 01:12Z PIE (MIGRATED, $969,938 mcap, $2,603 5m vol): REJECT, Top 10 hold 25.2% ex-pool (>25%) (V13)  
  CA `aqQRs3UJmHs7ktoLo46HZAzvG9P3oCoZ41nENqFbory`
- 00:53Z FROSTY (FINAL_STRETCH, $19,410 mcap, $41,631 5m vol): PASS at conviction 2, PASS: 4-minute-old pump.fun copy in a 16-coin "frosty tech" field, up 709% on the last candle, buys 695 vs sells 686. Chasing a spike with no structure (V1, V6, V13).  
  CA `HfvKLuzB1CwxMufAYFNGj1amKucmgsXT42ChoQaZpump`
- 00:51Z JELLYPAY (MIGRATED, $124,114 mcap, $136,139 5m vol): REJECT, RugCheck danger: Creator history of rugged tokens  
  CA `GgTKAkYMRC82BzwAHYeN5mB2mHyfDxD3wYjAz3kRpump`
- 00:47Z SPACE (FINAL_STRETCH, $13,277 mcap, $18,245 5m vol): PASS at conviction 2, PASS — chasing spike. SPACE is up 412% on the 5m at 12x its hourly pace, 2 minutes old, with no printed higher low. Blocker: "chasing spike" (and too new). Wait and see. (V1, V6)  
  CA `k9zDNqBUguXWSK2eCn6fPp9DKcjwMx3W6Qm5mkSpump`
- 00:44Z Scanny (DIP, $42,084 mcap, $4,830 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.20x the hour's pace, under 0.6x)  
  CA `FLweqpDc9sFvPTksDo5kcotVfSvBovADH4bGQGFHpump`
- 00:34Z GENESIS (DIP, $34,910 mcap, $4,079 5m vol): PASS at conviction 3, PASS: chasing spike. GENESIS is up 247% on the 5m with 5m volume at 3.3x its hourly pace, and the theme is at 0.17x pace with no catalyst. Every bottom-buy gate fails. (V1, V6, V13)  
  CA `HFM7vTd3u9C1VXtJ9NgtPjmmsoJqmbbQhrUx5DKFpvde`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 44, ran 7, dumped 31, flat 5, open 1 (saving losses: keep it)
  - ran: Christmas up to 2.14x  
    CA `3gBsjiKtDyftVgf9SQH7vpgMVFYuZG65SWdzL8y9pump`
  - ran: RESIST up to 2.38x  
    CA `2u6j2HGmT6GvkLYNXnahSakb224FPLjThZyQfXUbznfc`
  - ran: Christmas up to 1.73x  
    CA `3ikRLUUYS153cHXEgmcZuayt6y9De2gtbR6pp2VFpump`
- RugCheck danger: blocked 33, ran 6, dumped 27, flat 0, open 0 (saving losses: keep it)
  - ran: thitcho up to 2.37x  
    CA `FH4XtdffUYVbpGDc24fq1mhSFmioWq9F5ykmTULQpump`
  - ran: PQSOL up to 1.59x  
    CA `H1qCdzitM2CcFmXpWavTE3GGZmpUeMY5dPQruqPppump`
  - ran: ULTRON up to 1.78x  
    CA `ALXj4BYUA19qwPsdamekep1Dr7tpPXwYtEToou8gpump`
- flow below pace: blocked 26, ran 4, dumped 21, flat 0, open 1 (saving losses: keep it)
  - ran: CLANKER up to 1.65x  
    CA `F8mgpdnore7BpgzNuQPizTfasCGpmYW1YwSiybeVvqGK`
  - ran: NICHOLAS up to 1.63x  
    CA `Cy5LN1GxraWVjVM9f43no4XVu31wdokJFCbbJtFFpump`
  - ran: CI up to 1.5x  
    CA `GQAthKNHV9coigwCivcALtMy7vHigLsPypeWEnBKpump`
- too new / sniping: blocked 25, ran 2, dumped 21, flat 2, open 0 (saving losses: keep it)
  - ran: BIT up to 1.6x  
    CA `569Km53Gy6mgr5fvDAfFJS7WP2gnk6C5df1LzB92Dbit`
  - ran: XMASMOON up to 1.71x  
    CA `4begi4sT8xAHeeqwEZEoa9qPUrtGLD6bn3wKKAPKpump`
- near the high / chasing: blocked 21, ran 2, dumped 18, flat 1, open 0 (saving losses: keep it)
  - ran: KEKIUS up to 2.38x  
    CA `3NB4NWyVC3zDyQzGmDeBWnwY4hZ9vLH6eUwcy3urpump`
  - ran: RIFFLE up to 2.23x  
    CA `CNXbwB4ZeT2FepTyTVuyRttb23WSt8MFpQYueG1Apump`
- bundles over the line: blocked 20, ran 0, dumped 18, flat 1, open 1 (saving losses: keep it)
- falling knife (code): blocked 15, ran 5, dumped 9, flat 1, open 0 (mixed)
  - ran: KolMas up to 1.87x  
    CA `3hZDcUFZLUUj6wyUmharAmySu5X7NhhXdddbCXvdpump`
  - ran: GOAT up to 1.51x  
    CA `6bctRewKLjwwx8GqeRB1iywLgQz2HZGVjKKMNouZpump`
  - ran: ZQASH up to 1.59x  
    CA `67xChm6KNRBuWXrW74Xarp3VayzYgC4x2Eiug9qpump`
- other: blocked 13, ran 5, dumped 8, flat 0, open 0 (mixed)
  - ran: Botfeed up to 1.71x  
    CA `fWsEuMB9H9ftjhfexUq3RAdH62nJHAuNDdJN3Dspump`
  - ran: Elf up to 1.56x  
    CA `CJNHNXpCSNfaFXnyTsV4kyugbC3YkEyjiqqs45K8pump`
  - ran: log(x)ball up to 3.01x  
    CA `D6mm4f4r5dJQqxqpXWuRVMqbuyBjhw3Ywhdex84spump`
- falling knife / no higher low: blocked 8, ran 2, dumped 5, flat 1, open 0 (saving losses: keep it)
  - ran: RIFFLE up to 2.23x  
    CA `CNXbwB4ZeT2FepTyTVuyRttb23WSt8MFpQYueG1Apump`
  - ran: STACK up to 1.79x  
    CA `4qz4JjW7zv8mr1PT3o7szqSce72gFz8vuAaZMBQstack`
- dev share over 1%: blocked 8, ran 1, dumped 6, flat 0, open 1 (saving losses: keep it)
  - ran: STAMPED up to 1.57x  
    CA `6jWn6hCQSzDHG7FvQ7sLYiWN5xExsKMW3qLj529bpump`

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
Trencher: The meta is fresh holiday and Zcash launches on pump.fun and pumpswap, while older names are bleeding out. Three themes show up across several movers: (1) Christmas/winter cats and frost (Christmas Inu CI at $12.7k cap and $47.6k 5m, Frosty Tech at $19.4k cap and $41.6k 5m, Christmas Cat already -19% on thin flow). Today is Dec 25, so this theme has a built-in expiry. (2) Zcash, where Zec Client (ZC, $17k cap, $27k 5m, 52% buys, +363% 1h) is rising while ZecTerminal (ZECT, 40h old, $461 5m) is dead. (3) Classic Pepe, where Pepe++ ($149k cap on pumpswap, $14.9k 5m, 63% buys, +145% 1h) is the strongest tape with real buyers. Fading: the dog-charity "Help Somebody" cluster (wobbles -51%, DOGEHELP -99%), the Stupid Inu pair, JellyStocks -70%, and SLIDE -76% on $645 5m. The crawler's SLIDE figures ($35k cap, $22k 5m) don't match scan ($9k cap, $645 5m), so I used scan numbers and treated the crawler as unverified; the Trump/memecoin headlines have no mover in the trenches. Setups to research now: Pepe++ fits the MIGRATED screen (pumpswap, cap above $30k, 5m above $10k, under 12h) at conviction about 4 pending holder, dev and bundle checks, with initials at 2x and a stop near -30% from entry. Zec Client is a New Pairs-style pump.fun launch, so research only and don't chase its +363%. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- Pepe++: $216,236 1h vol, $149,016 mcap, +145% 1h  
  CA `B47DbJqBipHYEVUfhTiRaa8huYAaAHbnYWEvcpLLpump`
- STUPIDINU: $160,886 1h vol, $1,421 mcap, -98% 1h  
  CA `9YimK9GJTQFwXrG8riFg8VayK9BBQ1P4uPFRXSQRpump`
- STUPIDINU: $54,606 1h vol, $15,123 mcap, -6% 1h  
  CA `Hg49fZCemYB3uSuHyaD3fWeLP6TANdNXa1ke4cLSGx4S`
- CI: $47,638 1h vol, $12,680 mcap, +615% 1h  
  CA `2EzC2xfEaXzLJqSz24HNbn3ZZk6pvuV65XRNeWVbpump`
- FROSTY: $41,631 1h vol, $19,410 mcap, +709% 1h  
  CA `HfvKLuzB1CwxMufAYFNGj1amKucmgsXT42ChoQaZpump`
