# Trencher live report

Updated 2026-12-24T14:18:41Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 264 routine calls and 0 plan-limit hits in 48h
- Watch log: 45 coins being followed, 3204 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 14:18Z: 1 coins, 1 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 14:15Z Honke (MIGRATED, $80,168 mcap, $25,198 5m vol): PASS at conviction 3, PASS: Honke is down 70% from its $270k peak and still falling (5m -32%, 1h -45%), with no printed higher low and no catalyst. Blockers: "no higher low" and "no catalyst" on a bottom buy. (V1, V6)  
  CA `3hW85qbGH2b6niVUiMe67ffqQTBux45WuBEq8N6apump`
- 14:00Z ZOGE (MIGRATED, $1,166,344 mcap, $2,391 5m vol): PASS at conviction 3, PASS — ZOGE is 5% off its 24h high after a 13% 5m candle at 10x hourly pace, the first resistance is 1.05x away, and it's above $1M. Blockers: "chasing spike", "target too close", "big cap, no room". Wait for a retrace and a printed higher low. (V1, V6)  
  CA `61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4`
- 13:54Z BIT (no setup, $26,400 mcap, $1,476 5m vol): REJECT, No setup fits: not Final Stretch, not a migrated runner, not a healthy dip  
  CA `569Km53Gy6mgr5fvDAfFJS7WP2gnk6C5df1LzB92Dbit`
- 13:32Z Waterbear (no setup, $29,901 mcap, $3,817 5m vol): REJECT, No setup fits: not Final Stretch, not a migrated runner, not a healthy dip  
  CA `G28GnkWB4ngs9fZCfcYy41wNn2M773hXaoBmJyanSTNK`
- 13:32Z STABLEHOUSE (MIGRATED, $33,536 mcap, $20,439 5m vol): PASS at conviction 2, PASS — 8 minutes old, 5m volume at 3.95x its hourly pace right after a spike, no printed higher low, no catalyst, and the site is a rent-relief charity that shows another CA. Too new, chasing spike, dead story. (V1, V3, V6)  
  CA `GBGzjc6aSt57xhsrG9Kp5j3P1Tj715eToqnHxzEqpump`
- 13:30Z Honke (MIGRATED, $189,785 mcap, $16,946 5m vol): PASS at conviction 3, PASS — 8% off a $207k peak after a 5x run off the hourly low, in a 16-copy field with no story on the radar. Chasing (V1, V6).  
  CA `3hW85qbGH2b6niVUiMe67ffqQTBux45WuBEq8N6apump`
- 13:26Z ZECT (MIGRATED, $138,062 mcap, $3,286 5m vol): REJECT, Top 10 hold 27.0% ex-pool (>25%) (V13)  
  CA `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump`
- 13:17Z wCOIN (FINAL_STRETCH, $12,571 mcap, $20,069 5m vol): PASS at conviction 3, PASS — 3-minute-old copy in a 20-coin "wrapped" field, up 7x off its $2k hourly low on a +418% 5m candle, no X, no site, no printed higher low. Spike, not structure (V1, V6, V13).  
  CA `5RijPopPVnWHNjhN6zg8oh4wRc5W6tivbPNzFKAwpump`
- 13:07Z CBUCKS (DIP, $4,044,536 mcap, $4,655 5m vol): REJECT, Top 10 hold 26.0% ex-pool (>25%) (V13)  
  CA `DtcicPCKTKeAh7TDEzTym3hXeoHAoMiBdYJhMYxZpump`
- 13:01Z PAIR (MIGRATED, $88,736 mcap, $25,018 5m vol): PASS at conviction 3, PASS — PAIR is down 74% from a $338k peak, dropped 30% on the 5m, has no printed higher low, and is one of 15 copies in a vamp field. Blockers: "no higher low", "falling knife", "split crowd", "bottom buy: narrative not rising". (V1, V6, V13)  
  CA `efqTwkdmewkW26CbrvMXuxBZSKcum2bjeiHHtvrpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 55, ran 6, dumped 46, flat 2, open 1 (saving losses: keep it)
  - ran: MONA up to 1.58x  
    CA `2RvAgfPhjdj5UB4ogGpJjae5HWRs5gDV2XaDdmmDpump`
  - ran: LUG up to 1.51x  
    CA `2k8vHoj9Es3mGPbQPGo6PScupuLQ5B8mPQoLxxbApump`
  - ran: SOL2 up to 2.15x  
    CA `779FRQj4tHYm6FX1SZ7iAzAgGWwzsgjdYcTmxDQ5pump`
- RugCheck danger: blocked 34, ran 7, dumped 24, flat 2, open 1 (saving losses: keep it)
  - ran: Fartmas up to 1.54x  
    CA `BFa5vaBZVYFAmozv4bCBVZUX3GMXahTNG3aaQT79pump`
  - ran: ROBO up to 2.04x  
    CA `12cM3EE5NFfJie8kQvwAv1NokXq5PqW3HBccFPjKpump`
  - ran: ICEFROG up to 1.81x  
    CA `8LLRMDqzLQ2QSJRLfhND349W5D6TWhsLgtvkZEhUpump`
- flow below pace: blocked 33, ran 5, dumped 27, flat 1, open 0 (saving losses: keep it)
  - ran: dih up to 2.2x  
    CA `B1xp3Ymh1HuHNwHB7R5p6k8tH7an5fMLbgVQKZrjmPsU`
  - ran: ZOLC up to 2.13x  
    CA `9kKg62fQUWWki7ZWEMHvuepFUzHmLtd1VXjGuV16pump`
  - ran: zSDOGE up to 1.58x  
    CA `tbPW8K3kE7KLEqgysmEWLDsG7SWqK5DBnSNjTvzpump`
- too new / sniping: blocked 32, ran 3, dumped 29, flat 0, open 0 (saving losses: keep it)
  - ran: PEPINA up to 2.77x  
    CA `HwpJsTbqmqhYEbXYjd5MuovGkwKhn3bgGKZev39Wpump`
  - ran: Life up to 1.61x  
    CA `hEAJSHWd7vXguqCodM1LahTqakZyGLma7ouvZwWpump`
  - ran: Zclassic up to 1.77x  
    CA `GA8v1o5FMpfBmxReMVN9X4suiE99YGkSbTwqCwiZCASH`
- near the high / chasing: blocked 26, ran 3, dumped 21, flat 1, open 1 (saving losses: keep it)
  - ran: Gryphain up to 1.63x  
    CA `Gryphainr6joFxhFcTY2xzT3kXsa7TXifY7z5JtV114W`
  - ran: ZOLC up to 2.13x  
    CA `9kKg62fQUWWki7ZWEMHvuepFUzHmLtd1VXjGuV16pump`
  - ran: KEKIUS up to 2.38x  
    CA `3NB4NWyVC3zDyQzGmDeBWnwY4hZ9vLH6eUwcy3urpump`
- falling knife (code): blocked 23, ran 3, dumped 20, flat 0, open 0 (saving losses: keep it)
  - ran: MUNARA up to 1.94x  
    CA `6TgoFJeHY1ATAh1ZJPa5AGYBnJqJj22Vecra9g6hpump`
  - ran: KolMas up to 1.87x  
    CA `3hZDcUFZLUUj6wyUmharAmySu5X7NhhXdddbCXvdpump`
  - ran: GOAT up to 1.51x  
    CA `6bctRewKLjwwx8GqeRB1iywLgQz2HZGVjKKMNouZpump`
- falling knife / no higher low: blocked 16, ran 2, dumped 12, flat 1, open 1 (saving losses: keep it)
  - ran: ZEPE up to 1.64x  
    CA `AN9ueLD6PrfSH7XmREs27kqU9WY6hgxZjXe7Ybnzpump`
  - ran: zSDOGE up to 1.58x  
    CA `tbPW8K3kE7KLEqgysmEWLDsG7SWqK5DBnSNjTvzpump`
- bundles over the line: blocked 13, ran 2, dumped 8, flat 3, open 0 (saving losses: keep it)
  - ran: Shoggoth up to 2.14x  
    CA `2SdS1R8DnK3DFeSWNubNyhotyyK4K6LfhsLZ7uQ3pump`
  - ran: JYNX up to 1.6x  
    CA `23Hgu9qrgp9F7RVEmedgZvd43RApjWMKjEP3wEG5pump`
- thin 5m volume: blocked 9, ran 2, dumped 7, flat 0, open 0 (saving losses: keep it)
  - ran: $PASS up to 1.5x  
    CA `8Y2x8vgv9qvqN3qPSw2cLxF8mtQGhw3zWtq68xmxpump`
  - ran: Ladder up to 1.6x  
    CA `4MXBHE2wsq96Yb8AWfTALkBnj61SrU69dKJQFNm5pump`
- other: blocked 9, ran 3, dumped 6, flat 0, open 0 (saving losses: keep it)
  - ran: Botfeed up to 1.71x  
    CA `fWsEuMB9H9ftjhfexUq3RAdH62nJHAuNDdJN3Dspump`
  - ran: Elf up to 1.56x  
    CA `CJNHNXpCSNfaFXnyTsV4kyugbC3YkEyjiqqs45K8pump`
  - ran: BIT up to 4.09x  
    CA `569Km53Gy6mgr5fvDAfFJS7WP2gnk6C5df1LzB92Dbit`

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
The meta is fresh launches with plain utility-style names, not one story. The coins with real 5m money are under 2h old: Stablehouse ($20.4k 5m, 58% buys, 6 min old), wCOIN "Wrapped Coin" ($20k 5m, 63% buys, still on pump.fun at a $12.6k cap), and Honke ($17.5k 5m, 59% buys, but +131% in 1h). Zcash/privacy is the second theme: ZECT (ZecTerminal, 4.3h, $132k cap) has 57% buys and $3.7k 5m, under the $10k bar, and it matches the crawler's Zcash and privacy-coin mentions, so it's building slowly rather than spiking. Christmas is fading: Rudolph is -85% with $25 in 5m, Santa is 130h old and dead on 5m, and SNOWBAG has 78% buys on only $393. Animals are split: Waterbear has $4.2k 5m at 60% buys on Raydium, while COVID-19 is dead at 25% buys. REC and "Coin" each lost about half after their hour of volume, so the plain-name cluster is cooling. Setups to research now: Honke as a MIGRATED pullback only (no entry at +131%; wait for a 40-50% dip with 5m volume holding, then run holder, dev and bundle checks); Stablehouse as a watch for 30-60 minutes, since it is 6 minutes old and too young to trade; ZECT as a watch until 5m clears $10k. The crawler's PAIR and SPC figures are not in this scan, so I did not use them. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- Honke: $303,739 1h vol, $73,362 mcap, -49% 1h  
  CA `3hW85qbGH2b6niVUiMe67ffqQTBux45WuBEq8N6apump`
- STABLEHOUSE: $151,040 1h vol, $4,949 mcap, -80% 1h  
  CA `GBGzjc6aSt57xhsrG9Kp5j3P1Tj715eToqnHxzEqpump`
- wCOIN: $90,861 1h vol, $4,381 mcap, +81% 1h  
  CA `5RijPopPVnWHNjhN6zg8oh4wRc5W6tivbPNzFKAwpump`
- Coin: $64,355 1h vol, $6,106 mcap, -75% 1h  
  CA `8Mj78rHoJvoWF8Z97Ug1BwKqunZq6ySvxn6LgsEGpump`
- REC: $47,148 1h vol, $12,381 mcap, +396% 1h  
  CA `2BEoKML4qyhZun4fKHmsvgeBmk3kLkqzwqscMabLpump`
