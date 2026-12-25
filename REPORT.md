# Trencher live report

Updated 2026-12-25T03:40:24Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 238 routine calls and 0 plan-limit hits in 48h
- Watch log: 75 coins being followed, 3085 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 03:39Z: 3 coins, 2 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 03:30Z JESUS (MIGRATED, $515,143 mcap, $5,742 5m vol): PASS at conviction 3, PASS: JESUS is 8% off its high on 0.62x pace with no printed higher low, and the site shows no CA. Chasing a copy-field leader. (V1, V6, V3)  
  CA `2CWbZQxKoGrYcodNjyPChfqpZX439jy3WL3bhR8Spump`
- 03:10Z COINCHAIN (DIP, $43,344 mcap, $2,605 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.32x the hour's pace, under 0.6x)  
  CA `Fe6XZdd3f7Rnhearryg5n65cixrT1DJ9N9weifiWpump`
- 03:06Z wobbles (DIP, $56,001 mcap, $7,152 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.28x the hour's pace, under 0.6x)  
  CA `FEw2LaQKPiMrChS651CzPk7bFU3tesmx77UJupmkpump`
- 03:02Z PS5 (MIGRATED, $77,817 mcap, $5,433 5m vol): REJECT, Bundles: 10 linked wallet cluster(s) hold 100.0% of supply (>20%) (V17)  
  CA `7sXZc1tBTaB8KFh1v6itLvCw7T7m1nvCUFhEnRh8pump`
- 02:57Z SANTAKEK (MIGRATED, $619,974 mcap, $7,249 5m vol): REJECT, LP only 33% burned/locked (V2, V3, V6)  
  CA `8865ANu2VuLRhA7ECGLVjg4UAwTCEbuqQ9mUQ1Jpump`
- 02:46Z call (DIP, $61,701 mcap, $71,517 5m vol): PASS at conviction 2, PASS — apeandcall ("call") is a bundled copy in a 20-coin vamp field, not the leader, and it's 55% off a peak 18 min ago with no printed higher low. Blocker: "no higher low" plus "split crowd" (V1, V3, V13).  
  CA `3jFx8YhymiZmqdJVTnU1pBsuzTWTLfyzoS8YNajPpump`
- 02:44Z JESUS (MIGRATED, $391,574 mcap, $11,605 5m vol): PASS at conviction 3, PASS: JESUS flow is at 0.24x its hourly pace, the entry is 79% above the last higher low, and it's one of 20 copies with a website that shows "CA TBA" on a 2-hour-old domain (V1, V3, V6).  
  CA `2CWbZQxKoGrYcodNjyPChfqpZX439jy3WL3bhR8Spump`
- 02:36Z COOLMOON (DIP, $158,457 mcap, $8,703 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.20x the hour's pace, under 0.6x)  
  CA `3UzZUFmLnkcp2cZF3PzXQPCPj3TfDpDHGB36dYekpump`
- 02:25Z COINCHAIN (DIP, $47,247 mcap, $10,826 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.35x the hour's pace, under 0.6x)  
  CA `Fe6XZdd3f7Rnhearryg5n65cixrT1DJ9N9weifiWpump`
- 02:20Z wobbles (MIGRATED, $130,009 mcap, $54,103 5m vol): REJECT, Top 10 hold 29.1% ex-pool (>25%) (V13)  
  CA `FEw2LaQKPiMrChS651CzPk7bFU3tesmx77UJupmkpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 49, ran 4, dumped 41, flat 4, open 0 (saving losses: keep it)
  - ran: Wifmas up to 1.55x  
    CA `BMCgdcUDUX4LMhsRoaHy1Z1MsePzMVAJzDttgE81pump`
  - ran: Christmas up to 2.14x  
    CA `3gBsjiKtDyftVgf9SQH7vpgMVFYuZG65SWdzL8y9pump`
  - ran: RESIST up to 2.38x  
    CA `2u6j2HGmT6GvkLYNXnahSakb224FPLjThZyQfXUbznfc`
- too new / sniping: blocked 34, ran 5, dumped 29, flat 0, open 0 (saving losses: keep it)
  - ran: PEPINA up to 2.77x  
    CA `HwpJsTbqmqhYEbXYjd5MuovGkwKhn3bgGKZev39Wpump`
  - ran: Life up to 1.61x  
    CA `hEAJSHWd7vXguqCodM1LahTqakZyGLma7ouvZwWpump`
  - ran: Zclassic up to 1.77x  
    CA `GA8v1o5FMpfBmxReMVN9X4suiE99YGkSbTwqCwiZCASH`
- flow below pace: blocked 31, ran 4, dumped 25, flat 1, open 1 (saving losses: keep it)
  - ran: zSDOGE up to 1.58x  
    CA `tbPW8K3kE7KLEqgysmEWLDsG7SWqK5DBnSNjTvzpump`
  - ran: CLANKER up to 1.65x  
    CA `F8mgpdnore7BpgzNuQPizTfasCGpmYW1YwSiybeVvqGK`
  - ran: NICHOLAS up to 1.63x  
    CA `Cy5LN1GxraWVjVM9f43no4XVu31wdokJFCbbJtFFpump`
- RugCheck danger: blocked 30, ran 6, dumped 21, flat 1, open 2 (saving losses: keep it)
  - ran: ICEFROG up to 1.81x  
    CA `8LLRMDqzLQ2QSJRLfhND349W5D6TWhsLgtvkZEhUpump`
  - ran: ZOLC up to 1.53x  
    CA `HB2dpKwaJteUxvCSnHRqRqtny1z5n4pDbkX8SW1wpump`
  - ran: KEKIUS up to 1.64x  
    CA `6JoK3xvAc9xn5Tg3yG55kAherNwhTkTER84nyUFzpump`
- near the high / chasing: blocked 22, ran 2, dumped 19, flat 1, open 0 (saving losses: keep it)
  - ran: KEKIUS up to 2.38x  
    CA `3NB4NWyVC3zDyQzGmDeBWnwY4hZ9vLH6eUwcy3urpump`
  - ran: RIFFLE up to 2.23x  
    CA `CNXbwB4ZeT2FepTyTVuyRttb23WSt8MFpQYueG1Apump`
- falling knife (code): blocked 20, ran 2, dumped 16, flat 1, open 1 (saving losses: keep it)
  - ran: KolMas up to 1.87x  
    CA `3hZDcUFZLUUj6wyUmharAmySu5X7NhhXdddbCXvdpump`
  - ran: GOAT up to 1.51x  
    CA `6bctRewKLjwwx8GqeRB1iywLgQz2HZGVjKKMNouZpump`
- bundles over the line: blocked 17, ran 3, dumped 11, flat 2, open 1 (saving losses: keep it)
  - ran: Shoggoth up to 2.14x  
    CA `2SdS1R8DnK3DFeSWNubNyhotyyK4K6LfhsLZ7uQ3pump`
  - ran: JYNX up to 1.6x  
    CA `23Hgu9qrgp9F7RVEmedgZvd43RApjWMKjEP3wEG5pump`
  - ran: PS5 up to 1.89x  
    CA `7sXZc1tBTaB8KFh1v6itLvCw7T7m1nvCUFhEnRh8pump`
- falling knife / no higher low: blocked 16, ran 4, dumped 10, flat 2, open 0 (saving losses: keep it)
  - ran: ZEPE up to 1.64x  
    CA `AN9ueLD6PrfSH7XmREs27kqU9WY6hgxZjXe7Ybnzpump`
  - ran: zSDOGE up to 1.58x  
    CA `tbPW8K3kE7KLEqgysmEWLDsG7SWqK5DBnSNjTvzpump`
  - ran: RIFFLE up to 2.23x  
    CA `CNXbwB4ZeT2FepTyTVuyRttb23WSt8MFpQYueG1Apump`
- other: blocked 9, ran 3, dumped 5, flat 0, open 1 (mixed)
  - ran: Botfeed up to 1.71x  
    CA `fWsEuMB9H9ftjhfexUq3RAdH62nJHAuNDdJN3Dspump`
  - ran: Elf up to 1.56x  
    CA `CJNHNXpCSNfaFXnyTsV4kyugbC3YkEyjiqqs45K8pump`
  - ran: log(x)ball up to 3.01x  
    CA `D6mm4f4r5dJQqxqpXWuRVMqbuyBjhw3Ywhdex84spump`
- dev share over 1%: blocked 9, ran 0, dumped 9, flat 0, open 0 (saving losses: keep it)

## Daily review (2026-12-24, claude-opus-5-5)
Nothing has a positive after-cost edge. All 207 settled coins net -10.5% under the simple plan, and every setup and stage is negative. The best bucket is DIP at -5.8%, but that is only 23 coins. Before costs the plan comes out about -1%, so the estimated 9.4% round-trip cost on a $10 buy is what turns it into a real loss. That matches the Nov 3 pause, where fees and slippage were $18.83 of the $25.79 lost. To break even with a +50% target and a -20% stop at 9.4% cost, about 42% of coins have to hit the target first. Overall 25.6% did, with a 95% range of roughly 20–32%, and DIP's 30.4% on 23 coins has a range of about ±19 points. So nothing is close, and one day of correlated Christmas-meta coins can't prove an edge in either direction. The would-buy question can't be answered: the routine model made zero BUY calls in 24h. The 75 coins it passed on did worse (16% ran, -17.9% net) than the 132 the checklist rejected (31.1% ran, -6.3% net). That backs its passes, but it also means clearing the checklist did not pick out better coins.
- finding: Costs decide the result. Average round-trip cost is 9.4% on every setup (9.3–9.6%). Overall net is -10.5%, so the plan is about -1% before costs. Even a perfect filter can't win at $10 with these costs unless its hit rate gets to about 42%.
- finding: All coins: n=207, 25.6% hit +50% before -20%, 70.5% hit the stop first, median peak 1.24x, net -10.5%. The typical coin that passes the market filters peaks around +24% and then falls.
- finding: MIGRATED: n=147, 25.9% ran, net -10.2%. It is 71% of the sample, so it is basically the baseline.
- finding: FINAL_STRETCH: n=37, 21.6% ran, 78.4% dumped, net -14.4%. Worst setup, which fits V1: most coins never bond and the pre-bond dump is common.
- finding: DIP: n=23, 30.4% ran, 60.9% dumped, net -5.8%. Best setup, but only 13% hit 2x and the sample is too small to tell apart from MIGRATED.
- idea to test: Cost gate: setup any AND est_round_trip_cost_pct <= 5. Test whether coins with deep pools and cheap trades have a hit rate that clears their own breakeven, which is (20+cost)/70. This is the most likely lever because costs are nearly the whole loss.
- idea to test: Exit bracket, not a filter: replay all logged coins with sell-initials at 2x and the rest on a trailing or 6h exit, stop -20% or -25%. Breakeven for a 2x target with a -20% stop at 9.4% cost is about 25% of coins hitting 2x first. Measure hit-2x-before-stop, not peak 2x. The 20.3% that peaked at 2x is an upper bound.
- idea to test: DIP-only: setup=DIP AND drawdown_from_high between 40% and 70% AND flow_ratio (5m vs 1h pace) >= 1.0 AND buy_ratio >= 0.55. Needs about 60+ coins before the ran share can be told apart from 30% vs 42%.
- idea to test: Drop FINAL_STRETCH unless mcap >= 80% of bond AND 5m volume >= $10k AND buy_ratio >= 0.55 (V1). Otherwise exclude it, since it is the worst setup at -14.4%.
- idea to test: Find out why checklist rejects beat checklist passes: split checklist_failed into soft-only failures (flow below pace, near the high, thin 5m volume, too new) and hard-line failures (top10, dev, bundles, RugCheck). Compare each with brain_passed on net %. Never loosen the hard lines, but if soft-only rejects beat passes, the soft checks are cutting out momentum.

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
Meta is holiday names plus sub-two-hour pump.fun launches with heavy buy ratios, and the holiday part is fading into Christmas, which is tomorrow. Movers: XMAS COOLMOON ($155k cap, 75% buys, but 5m pace of about $111k/h vs $536k 1h), Santa Kekius ($618k cap, 66% buys, 5m pace below hourly), JESUS (0.99 buy ratio, $392k cap, 1h old, but 5m pace about $139k/h vs $576k 1h), and apeandcall ($67k cap, 0.8h old, 60% buys, $67.8k 5m vs $404k 1h, the only one whose 5m pace is above its hourly). Christmas Coin and Santa Claus are near dead, and the Help Somebody and Kekius Maximus names are a copy cluster with no volume, so I'm ignoring them. Research now: apeandcall first (conviction not set until holder, dev and bundle checks run; stop at a -30% loss from entry, no initials yet), and a JESUS first pullback only if 5m volume holds and buy ratio stays above about 0.6. Late holiday buyers are the exit liquidity here (V1, V5). The crawler's JESUS, COOLMOON and SANTAPEPE numbers don't match scan_movers, so I used scan_movers; this is paper only and not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- call: $208,705 1h vol, $6,106 mcap, -91% 1h  
  CA `3jFx8YhymiZmqdJVTnU1pBsuzTWTLfyzoS8YNajPpump`
- JESUS: $99,886 1h vol, $506,641 mcap, -1% 1h  
  CA `2CWbZQxKoGrYcodNjyPChfqpZX439jy3WL3bhR8Spump`
- COINCHAIN: $97,891 1h vol, $43,448 mcap, -52% 1h  
  CA `Fe6XZdd3f7Rnhearryg5n65cixrT1DJ9N9weifiWpump`
- COOLMOON: $52,686 1h vol, $1,204 mcap, -99% 1h  
  CA `3UzZUFmLnkcp2cZF3PzXQPCPj3TfDpDHGB36dYekpump`
- FLUX: $37,949 1h vol, $10,149 mcap, -39% 1h  
  CA `Etcu3LRN6ryNMzpUr6DDwSgsXXXt13N85dxVsXHZEaHC`
