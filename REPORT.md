# Trencher live report

Updated 2026-12-21T21:08:11Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 228 routine calls and 0 plan-limit hits in 48h
- Watch log: 75 coins being followed, 3194 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 21:07Z: 8 coins, 6 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 21:03Z SOLCPAD (FINAL_STRETCH, $12,136 mcap, $5,018 5m vol): REJECT, Top 10 hold 27.3% ex-pool (>25%) (V13)  
  CA `BFns8ai1wxohWY37UpaAeogu5XM1uMw7CYJkMJJ7MLH`
- 20:54Z CC (MIGRATED, $459,156 mcap, $5,360 5m vol): PASS at conviction 3, PASS: flow below pace. 5m volume is $5.4k at 0.09x the hour's pace, and CC has no printed higher low after a spike that fell about 70%. Blockers: flow below pace, no higher low, too new, theme pace 0.09x. (V1, V6, V13)  
  CA `9BZAnpKoFDupGcKTXL8ktgrgzbCV66ox5RfVV9kkpump`
- 20:52Z CATEMAS (MIGRATED, $103,712 mcap, $6,535 5m vol): PASS at conviction 3, PASS: CATEMAS is the leader of a 14-copy cat field, but its 5m flow is 0.46x the hourly pace and the project site doesn't show this CA. Blocker: flow below pace. (V1, V3, V13)  
  CA `FZL3AouZkYyf8NpaiCSx8YzxXvVEzCv6KD8zkUXPpump`
- 20:43Z BTCC (MIGRATED, $120,717 mcap, $38,048 5m vol): REJECT, RugCheck danger: Creator history of rugged tokens  
  CA `HEcxX8qg8bYmjD1W9ViRxuo1U39mtffGXL4xygCdpump`
- 20:42Z testicle (MIGRATED, $486,084 mcap, $3,681 5m vol): PASS at conviction 2, PASS — sellers are hitting it at the high: 18 buys vs 134 sells in 5m, 5m volume $3.7k, and it sits 3% off its peak. Chasing with no flow, in a 16-copy field. (V1, V6, V13)  
  CA `4TyZGqRLG3VcHTGMcLBoPUmqYitMVojXinAmkL8xpump`
- 20:42Z Cheesemas (MIGRATED, $310,868 mcap, $7,987 5m vol): PASS at conviction 2, PASS: chasing a spike, 5m flow at 0.33x pace, and the site shows "CA: TBA". Blockers: "chasing", "chasing spike", "flow below pace". Farm-shaped cheese copy (V1, V6, V13).  
  CA `FBd45nfNeVd5nS2FAns6jrZRcKuCj1dgrCcTQx6Cpump`
- 20:39Z RECORD (MIGRATED, $42,826 mcap, $17,969 5m vol): REJECT, Top 10 hold 27.5% ex-pool (>25%) (V13)  
  CA `AXtHErAN5QxPNVvvSDad39evw89h26NeaG11Lmt3pump`
- 20:31Z BANTHROPIC (MIGRATED, $2,033,395 mcap, $12,068 5m vol): PASS at conviction 3, PASS: mid-range entry, target too close, and no catalyst for a bottom buy. BANTHROPIC is 38% above its printed higher low and only 1.38x to its own peak. (V1, V6)  
  CA `A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump`
- 20:30Z PUMPC (MIGRATED, $93,550 mcap, $89,663 5m vol): REJECT, RugCheck danger: Creator history of rugged tokens  
  CA `G4phVYCj88BXCjSekc7gN9MyKshAFeu2WxkBHatgpmpc`
- 20:27Z MISANTHROPIC (MIGRATED, $118,146 mcap, $2,779 5m vol): REJECT, LP only 76% burned/locked (V2, V3, V6)  
  CA `BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 52, ran 5, dumped 42, flat 2, open 3 (saving losses: keep it)
  - ran: Flywheel up to 1.57x  
    CA `8QDZr3GrfCaw1QRdvpqRhYo8aM2B33TsvvF6Xjovpump`
  - ran: InkLaunch up to 1.74x  
    CA `r2Z2VGeERXqCkx8XfSVsyZs6mYPWKujUNLa3STgXink`
  - ran: OPENFACE up to 2.95x  
    CA `Er9NvZiLxsS2AHp15esdGd6s7Mbf2Tut9sBWm4AEpump`
- RugCheck danger: blocked 33, ran 9, dumped 22, flat 2, open 0 (saving losses: keep it)
  - ran: 2he up to 1.59x  
    CA `HsQifVrJe9Ce67yPUGr7veBYLoi8mxRSt28LoveAnime`
  - ran: NIKUMARU up to 1.5x  
    CA `3DhMm1CVK2tfd5MGAi8nB8Ssec6hswXcfEVyzvf1pump`
  - ran: DOGEMAS up to 1.51x  
    CA `6FtgofvgAMYyAJvNn6M5R5rVqnnffHBhcsfCX2Sopump`
- near the high / chasing: blocked 31, ran 7, dumped 23, flat 1, open 0 (saving losses: keep it)
  - ran: goldcoin up to 1.96x  
    CA `8MWLRQLobnBeY95fW6yaBsgoiAZad57aDWCcQUHTpump`
  - ran: ZENITH up to 1.56x  
    CA `EmDa8Z6BSGAQfBpJxcJ4EeMjioXsaTE6xm6KnQFCpump`
  - ran: Sage up to 1.77x  
    CA `AKd6SohQNhrcmiuw46zdz98qooQYUSDs1aqJT6jypump`
- flow below pace: blocked 23, ran 4, dumped 17, flat 0, open 2 (saving losses: keep it)
  - ran: SANTABALLS up to 1.64x  
    CA `GwNxtDhjTk8Mzz2mjGccKKf2V2GvC3YVJHRFpiWCpump`
  - ran: SANTAMOUSE up to 1.56x  
    CA `F64mz8r4YeykNwdVzMU8uLQJkHrDPjLNJnxi13W9JQxr`
  - ran: testicle up to 1.7x  
    CA `4TyZGqRLG3VcHTGMcLBoPUmqYitMVojXinAmkL8xpump`
- too new / sniping: blocked 20, ran 2, dumped 17, flat 0, open 1 (saving losses: keep it)
  - ran: v up to 1.68x  
    CA `4kUbi5kcYwtFbjRpnZk1KgiygpLy86ejktUaFWZ9pump`
  - ran: Pochi up to 1.81x  
    CA `5V79wChtK6v789e9RjR3fVn87kuVdf5tExjJ1WwGpump`
- other: blocked 13, ran 2, dumped 11, flat 0, open 0 (saving losses: keep it)
  - ran: Ultimate up to 5.39x  
    CA `9x3Tp6iHm9R7qkcjqb6t1QcVfNJPM1KxYYVLaK3hpump`
  - ran: MIMIC up to 1.85x  
    CA `FWjF4NC9E4ekUoPXWAR1jJ7HcEcwhExGDTgC1ytdpump`
- bundles over the line: blocked 9, ran 1, dumped 6, flat 2, open 0 (saving losses: keep it)
  - ran: SO up to 1.6x  
    CA `BHLERutKH1b6LGKBF6C6hMCWpR85miWuD5AoL3rQpump`
- thin 5m volume: blocked 8, ran 1, dumped 6, flat 1, open 0 (saving losses: keep it)
  - ran: SANTAMOUSE up to 1.56x  
    CA `F64mz8r4YeykNwdVzMU8uLQJkHrDPjLNJnxi13W9JQxr`
- falling knife (code): blocked 5, ran 0, dumped 5, flat 0, open 0 (saving losses: keep it)
- dev share over 1%: blocked 5, ran 0, dumped 5, flat 0, open 0 (saving losses: keep it)

## Daily review (2026-12-21, claude-opus-5-5)
Nothing has a positive after-cost edge. Every setup and every stage lost money under the simple plan. The best bucket was coins the brain reviewed and passed (n=66, -9.0% net), and right behind it was MIGRATED (n=88, -9.9%). Costs average 9.3% per round trip on a $10 buy, so the simple plan needs about 42% of coins to reach 1.5x before -20% just to break even. The best bucket managed 28.8% (95% CI roughly 18–40%) on one day of one meta. That shortfall is clear even with this few samples. The one hopeful sign is in the tails, and that is too thin and too duplicated to trust yet. I can't answer whether the routine model's would-buys beat the coins it passed on, because it made zero would-buy calls in 24h. All 66 coins it reviewed were PASS. Coins that passed the checklist did beat coins that failed it (ran 28.8% vs 18.2%, net -9.0% vs -15.0%), so the filter separates something, but the survivors still lose after costs.
- finding: Overall (n=154): 22.7% ran, 72.1% dumped, median peak 1.31x, average net -12.4% after an average 9.3% cost. Plugging the run/dump split into the simple plan gives about -11.6%, which matches the reported -12.4%. The math is sound and the plan simply loses.
- finding: FINAL_STRETCH is the worst setup: n=37, 18.9% ran, 81.1% dumped, net -16.4%, cost 9.6%. 81% hit -20% first, which fits the guide's warnings about the pre-bond dump and that most coins never bond (V1).
- finding: DIP: n=29, 17.2% ran, only 10.3% ever hit 2x, net -15.0%, median peak 1.22x. Buying the dip did not work in this window. Bounces were too small to pay for costs.
- finding: MIGRATED is the least bad: n=88, 26.1% ran, 25.0% hit 2x, net -9.9%. That is still about 15 points short of the ~42% breakeven for the 1.5x/-20% plan.
- finding: Nearly every coin that reached 1.5x also reached 2x: overall 22.7% vs 20.1%, MIGRATED 26.1% vs 25.0%. If hit_2x is measured before the -20% stop (unverified), a 2x target on MIGRATED works out to about breakeven: 0.25×90.8 − 0.75×29.2 ≈ +0.8%. That is the only near-zero number in the set, and it depends on how hit_2x is defined.
- idea to test: R1 MIGRATED low-cap: setup=MIGRATED AND 30k ≤ mcap ≤ 60k AND checklist=pass. Report n, run rate and net under three exits: the simple plan, a 2x target with a -20% stop, and selling initials at 2x then a trailing stop (e.g. 35% off the high). The tails only matter under the trailing exit.
- idea to test: R2 exit-only test: keep entries fixed at brain_passed and compare the simple plan with initials at 2x plus a trailing stop. This checks whether the losses come from the exit cap rather than the entries.
- idea to test: R3 drop the weak setups: exclude setup=FINAL_STRETCH and setup=DIP, then check whether MIGRATED alone gets closer to zero over the full week. Keep the drop only if both setups stay below -10% on at least 100 samples each.
- idea to test: R4 cost gate: est_round_trip_cost_pct ≤ 5%. Costs are about 9% on average and decide the result. Check whether low-cost pools (usually deeper liquidity, higher mcap) keep the MIGRATED run rate.
- idea to test: R5 age split inside MIGRATED: age < 1h vs 1–6h vs 6–12h. SOLC was logged at 0.04h and Cheese at 5.3h, so the sweet spot is unknown.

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
Meta: the Christmas cheese/Santa cluster is the main thing getting volume and buyers. Chad Cheese (CC, $216k cap, $94k 5m, 67% buys), Cheesemas ($248k cap, $25k 5m, 92% buys) and Degen Santa ($61k cap, $46k 5m but only 34% buys, so sellers are already hitting it) all ride it. Christmas is four days out and the 1h moves are already +111% to +265%, so this is rising but late. The second theme is "PUMP" naming: PUMPILLIONS ($102k cap, $15k 5m, 88% buys) and Pump Classic (PUMPC, $126k cap, $26k 5m, 76% buys), and PUMPC has at least three contract addresses, one a $1k dead copy and one at $11k cap with $59k 5m, which is a wash or bundle flag, so the right-token check comes first. Fading: sub-1h launches already down 90%+ (CATMAS, Roost, PVE falling), AGENTBAY -65%, and FROGBOY at 26h bleeding. The crawler's Anthropic-riff and Roost $14.4k numbers don't match the scan (no Anthropic coins in the scan, Roost at $29 5m), so I used the scan and the Anthropic fade is unverified. Setups to research, not buy yet: a CC pullback that holds with 5m volume back above $10k; Cheesemas on a pullback once the cheese copies are sorted and the original is confirmed; PUMPILLIONS only after holder and bundle checks, since 88% buys on a $100k cap is a bundle flag until proven otherwise. Not quiet: six coins clear the $10k 5m bar. No hack, exploit or drain names in the movers.

## Moving most in its scans, last 30 min (1h volume)
- CC: $692,902 1h vol, $459,730 mcap, +480% 1h  
  CA `9BZAnpKoFDupGcKTXL8ktgrgzbCV66ox5RfVV9kkpump`
- Cheesemas: $284,692 1h vol, $305,505 mcap, +62% 1h  
  CA `FBd45nfNeVd5nS2FAns6jrZRcKuCj1dgrCcTQx6Cpump`
- PUMPC: $232,972 1h vol, $1,092 mcap, -99% 1h  
  CA `Ciy5Y1DWDg5Xh8wEUkzzd6fzKih37Eye5LHvLGAepump`
- CATEMAS: $171,448 1h vol, $106,578 mcap, +124% 1h  
  CA `FZL3AouZkYyf8NpaiCSx8YzxXvVEzCv6KD8zkUXPpump`
- RECORD: $158,812 1h vol, $42,100 mcap, +76% 1h  
  CA `AXtHErAN5QxPNVvvSDad39evw89h26NeaG11Lmt3pump`
