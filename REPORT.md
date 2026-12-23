# Trencher live report

Updated 2026-12-23T04:13:46Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 273 routine calls and 0 plan-limit hits in 48h
- Watch log: 71 coins being followed, 3061 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 04:13Z: 8 coins, 6 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 04:12Z GCAT (MIGRATED, $50,794 mcap, $99,164 5m vol): PASS at conviction 2, PASS — up 107% in 5 minutes at 12x hourly pace, no printed higher low, and the prior high is only 1.19x away. A spike in a 23-copy cat field, not a setup (V1, V6).  
  CA `8U4XNuWgReMshBmEME4QmSdPh5h8scgMv5CwBjqopump`
- 04:09Z SYRUP (DIP, $158,248 mcap, $3,682 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.27x the hour's pace, under 0.6x)  
  CA `R5cJa46bYHMYrX1uCapJoHths1Y5Pd1uDtxbYZSyrUp`
- 04:03Z zSDOGE (MIGRATED, $133,882 mcap, $211,089 5m vol): PASS at conviction 3, PASS: zSDOGE is up 155% in 5 minutes at 12x its hourly pace, with no higher low and no X presence. That's a chase on a fading Santa copy (V1, V6).  
  CA `tbPW8K3kE7KLEqgysmEWLDsG7SWqK5DBnSNjTvzpump`
- 03:55Z zANT (DIP, $214,882 mcap, $3,737 5m vol): PASS at conviction 2, PASS: zANT is a DIP with no catalyst, and its AI-name theme is fading at 0.85x pace across 23 copies. Blocker: "dead story" (V1, V6).  
  CA `6beEYCVeDAYhyPJYDt6rXz7KUEfhsTyUh5aAxUmaP4Bv`
- 03:42Z ZEPE (MIGRATED, $196,435 mcap, $128,791 5m vol): PASS at conviction 3, PASS: too new and chasing a spike. Nine minutes off the bond, 5m volume at 5.1x pace, +195% on the hour, and no printed higher low yet. Come back if it bases above the hourly low. (V1, V6)  
  CA `AN9ueLD6PrfSH7XmREs27kqU9WY6hgxZjXe7Ybnzpump`
- 03:30Z SOLG (DIP, $149,887 mcap, $18,391 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.49x the hour's pace, under 0.6x)  
  CA `GBrutL3SuQDybAhd8qgJjw3csKuYnkUh81hmENVcpump`
- 03:30Z LICET (MIGRATED, $132,856 mcap, $7,974 5m vol): PASS at conviction 2, PASS: chasing spike. LICET is up 26% in 5 minutes, 7.5x its hourly pace, with 40 buys vs 61 sells and no printed higher low. Its site is 10 hours old, shows no GitHub, and doesn't show this CA (V1, V6, V13).  
  CA `2T7JCN57FrKQK9wjw4ECuDKmDk86tnwxtv4C69dqpump`
- 03:23Z SYRUP (DIP, $245,033 mcap, $5,029 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.44x the hour's pace, under 0.6x)  
  CA `R5cJa46bYHMYrX1uCapJoHths1Y5Pd1uDtxbYZSyrUp`
- 03:17Z ZSHIB (DIP, $175,502 mcap, $3,437 5m vol): PASS at conviction 3, PASS: a copycat in the anonymous-name vamp field, and the leader is zANT, not ZSHIB. No catalyst. Holders are clean, but the story is not the original (V1, V3, V13).  
  CA `2uVrGFAKNZZrytXra3X5dN22CM15tBFpCucZnr2f1krv`
- 03:10Z zANT (DIP, $163,687 mcap, $5,038 5m vol): PASS at conviction 3, PASS: theme pace is 0.14x and the AI-name story is fading, so this bottom buy has no narrative behind it. Blocker "dead story" (V1, V6).  
  CA `6beEYCVeDAYhyPJYDt6rXz7KUEfhsTyUh5aAxUmaP4Bv`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 52, ran 7, dumped 42, flat 2, open 1 (saving losses: keep it)
  - ran: Grem up to 1.61x  
    CA `6RLLf386kpDSMNdNhDVwktqjjAVknh4m7xQ7hhBGpump`
  - ran: COLONY up to 1.79x  
    CA `8CkvUyhuGPnJj8pdMMhDEc7UkEbajSjLUTytvWMhpump`
  - ran: GENESIS up to 1.71x  
    CA `BANFfoQ4ByZx4gg6UxDECq4TU6QEFkgVtMYQZ2sPboot`
- RugCheck danger: blocked 40, ran 9, dumped 30, flat 0, open 1 (saving losses: keep it)
  - ran: CCAT up to 1.6x  
    CA `5NXzbLD9bU61gjW7DLCsFcMWATRd93W4LS3vAUH17f7u`
  - ran: perc up to 2.03x  
    CA `GymTazm3UBy1nCUdSotzeAzY1m7cYwyiopANVNnRpump`
  - ran: FUC up to 1.92x  
    CA `8th2zQafLRm6nF3GDBVN8xpJnL1q69uj4hhLyf9Lpump`
- flow below pace: blocked 32, ran 4, dumped 26, flat 1, open 1 (saving losses: keep it)
  - ran: OBLIT up to 1.52x  
    CA `6tnF34oy1V414TLG5ESR7k1JpfVVgtUe2BgCVFh2rKgR`
  - ran: Grinch up to 1.57x  
    CA `FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler`
  - ran: dih up to 2.2x  
    CA `B1xp3Ymh1HuHNwHB7R5p6k8tH7an5fMLbgVQKZrjmPsU`
- near the high / chasing: blocked 24, ran 5, dumped 16, flat 0, open 3 (saving losses: keep it)
  - ran: VIBE up to 1.53x  
    CA `7zfznA1pK9PgfnTKVwLWcDHepUCJxstzGuEWHkCtpump`
  - ran: AUTON up to 1.95x  
    CA `6suWE1RP6pAGy7p2B2UrHrc31jfcQXCTTsZ5tCgXp6Bn`
  - ran: BREED up to 1.61x  
    CA `CMc7YYT1hLreuSAbkZtLNHp6M5bunXsZxiZ5vM6qpump`
- falling knife (code): blocked 19, ran 3, dumped 14, flat 0, open 2 (saving losses: keep it)
  - ran: StonksC up to 1.53x  
    CA `4gPWqezqdqyoQpUJ51iPoxw34dSXKDN46ZEcaohKpump`
  - ran: MUNARA up to 1.94x  
    CA `6TgoFJeHY1ATAh1ZJPa5AGYBnJqJj22Vecra9g6hpump`
  - ran: SOLG up to 1.67x  
    CA `GBrutL3SuQDybAhd8qgJjw3csKuYnkUh81hmENVcpump`
- too new / sniping: blocked 18, ran 3, dumped 15, flat 0, open 0 (saving losses: keep it)
  - ran: Pochi up to 1.81x  
    CA `5V79wChtK6v789e9RjR3fVn87kuVdf5tExjJ1WwGpump`
  - ran: WNFT up to 1.99x  
    CA `3keZZF8saAmZGijh18n45kzTxk8BhhsoG2dV3wn6wNFT`
  - ran: ZEPE up to 1.63x  
    CA `AN9ueLD6PrfSH7XmREs27kqU9WY6hgxZjXe7Ybnzpump`
- dev share over 1%: blocked 12, ran 1, dumped 10, flat 1, open 0 (saving losses: keep it)
  - ran: Ball up to 1.67x  
    CA `3U3iUYmSwStDGDEMDmyE8K7BDzNqFCeujJmnFQobpump`
- falling knife / no higher low: blocked 9, ran 0, dumped 7, flat 0, open 2 (saving losses: keep it)
- thin 5m volume: blocked 8, ran 0, dumped 6, flat 2, open 0 (saving losses: keep it)
- bundles over the line: blocked 8, ran 1, dumped 5, flat 1, open 1 (saving losses: keep it)
  - ran: SO up to 1.6x  
    CA `BHLERutKH1b6LGKBF6C6hMCWpR85miWuD5AoL3rQpump`

## Daily review (2026-12-22, claude-opus-5-5)
Nothing has a positive after-cost edge. All 208 settled coins average -14.5% net, and every setup and stage lands between -13% and -15%. That is a firm negative: with these bracket outcomes the standard error on 208 coins is about 2 points, and even before the 9.3% cost the gross is about -5%. So costs are not the only problem. The coins themselves lose under a 1.5x/-20% plan. There is no would-buy result to judge, because the routine model logged zero would-buys. It passed on all 90 coins that cleared the checklist, and those 90 did no better than the 118 the checklist failed (-14.4% vs -14.6%; 12.2% vs 18.6% reached 2x, which is within noise at n=90/118). The top-runner list has the same coins showing clashing outcomes elsewhere in the logs, so treat the big multiples as unverified until the price data is checked.
- finding: Overall (n=208): 19.7% reached 1.5x, 74.5% hit -20%, median peak 1.27x, 15.9% touched 2x, avg net -14.5% after a 9.3% avg round-trip cost. The gross is about -5.2%, which matches 19.7%×50 − 74.5%×20.
- finding: Break-even math for the simple plan: you need about 28.6% of coins to reach 1.5x before -20% just to break even before costs, and about 42% after the 9.3% cost. We see 19.7%. No bucket in this report comes close.
- finding: By setup, all overlap and all lose: MIGRATED n=145, 18.6% ran, -14.9%. DIP n=27, 22.2% ran, -13.2%. FINAL_STRETCH n=36, 22.2% ran (22.2% touched 2x), -14.0%. A rough 95% band at n≈30 is ±9 points, so the 1–2 point gaps mean nothing.
- finding: By stage: checklist_failed n=118 (19.5% ran, median peak 1.34x, 18.6% touched 2x, -14.6%) vs brain_passed n=90 (20.0% ran, median peak 1.21x, 12.2% touched 2x, -14.4%). The coins the brain looked at and passed on were no better than the ones the checklist threw out, and slightly worse on peaks. It is a coin flip on whether the checklist adds anything over random selection inside the market filter.
- finding: would_buy n=0. The routine model's buy selection cannot be judged at all for this period.
- idea to test: Exit grid, not entry: rerun every settled coin with take-profit {1.3, 1.5, 2.0, sell initials at 2x then trail 30%} × stop {-20, -30, -40, hard floor -60}, ordered by the path. Report net after per-coin cost. This is the cheapest test and the most likely place to find movement, given median peak 1.27x and 74.5% stopped.
- idea to test: Cost cap: est_round_trip_cost_pct ≤ 5 (i.e. deeper pools) vs > 5. If the 9.3% average is skewed by thin pools, this shows whether a liquid subset has a gross edge worth chasing.
- idea to test: Young migrated: setup=MIGRATED AND age_hours ≤ 1 AND mcap 50k–250k AND checklist passed, vs other MIGRATED. Prompted by Pilly and CC, so expect it to fall back toward the base rate.
- idea to test: Final stretch with real flow: setup=FINAL_STRETCH AND 5m volume ≥ $10k AND buy_ratio ≥ 0.55 AND flow_ratio (5m vs 1h pace) ≥ 1.0, vs the rest of FINAL_STRETCH (V1).
- idea to test: DIP depth: setup=DIP AND drawdown 40–55% AND flow_ratio ≥ 1 vs drawdown 55–75%. This tests the house 70% rule against the guide's 40–50% normal correction.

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
Not quiet. Two movers have real flow: ZEPE (Zcash Pepe, $224k mcap, $86k 5m, 91% buys, +235% 1h, about 12 min old) and zSDOGE (Anonymous Santa Doge, $140k mcap, $219k 5m, 68% buys, about 6 min old). Three themes show up. (1) Zcash/privacy names: ZEPE is the live one, while ZECC spiked to $75k 1h volume and is now -99% with zero 5m volume, and ZECLANA is -31%. That is the usual copycat-cluster fade (V1, V6), and the web's ZEC trending supports the theme, not the copies. (2) Santa spin-offs: zSDOGE is hot, but Wifmas (+7% on $899 5m) and SHIBMAS (-31%) are not, so it is one coin, not yet a cluster. (3) Animal/pepe/shib names are fading: ZSHIB -18%, Pnut -59%, Goonman -31%, and zANT is flat on $2.5k 5m. Setups to research, not chase: ZEPE and zSDOGE are both new-pair age, so no buy at current prices (V1). If either pulls back and holds volume, it is a conviction-5 probe at most, after holder, dev and bundle checks and a check that it is the original and not a vamp. Invalidation: 5m buy ratio under 50% or 5m volume halving. I ignored the crawler's ZECC ($12.4k 5m), SOLG, ZOLC and BORO figures because they don't match scan_movers. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- zSDOGE: $218,555 1h vol, $139,725 mcap, +166% 1h  
  CA `tbPW8K3kE7KLEqgysmEWLDsG7SWqK5DBnSNjTvzpump`
- SYRUP: $164,692 1h vol, $160,279 mcap, -32% 1h  
  CA `R5cJa46bYHMYrX1uCapJoHths1Y5Pd1uDtxbYZSyrUp`
- GCAT: $101,274 1h vol, $54,186 mcap, +121% 1h  
  CA `8U4XNuWgReMshBmEME4QmSdPh5h8scgMv5CwBjqopump`
- zANT: $50,916 1h vol, $215,993 mcap, +69% 1h  
  CA `6beEYCVeDAYhyPJYDt6rXz7KUEfhsTyUh5aAxUmaP4Bv`
- Pnut: $39,058 1h vol, $8,690 mcap, -59% 1h  
  CA `HcS5jSJdz4tTkbVCyUsNrxoeYKYwyFfKDwpqgh4Apump`
