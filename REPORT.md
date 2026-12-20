# Trencher live report

Updated 2026-12-20T20:39:35Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 197 routine calls and 0 plan-limit hits in 48h
- Watch log: 45 coins being followed, 3172 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 20:39Z: 8 coins, 6 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 20:37Z RUNES (MIGRATED, $225,867 mcap, $9,753 5m vol): REJECT, Top 10 hold 26.7% ex-pool (>25%) (V13)  
  CA `Bc7KjEZYsECE3hRap6srVfdHEDneQtQn1bxQewEUETCH`
- 20:19Z FROGBOY (MIGRATED, $159,933 mcap, $20,424 5m vol): PASS at conviction 3, PASS. FROGBOY is at its peak after a +614% hour and a +35% last 5m candle, with 5m flow at 0.81x pace and no printed higher low. That's a spike I'd be buying into. Blocker: "chasing spike" (V1, V6).  
  CA `6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump`
- 19:52Z CBUCKS (DIP, $2,894,501 mcap, $5,731 5m vol): REJECT, Top 10 hold 26.2% ex-pool (>25%) (V13)  
  CA `DtcicPCKTKeAh7TDEzTym3hXeoHAoMiBdYJhMYxZpump`
- 19:52Z RUNES (MIGRATED, $198,132 mcap, $10,082 5m vol): PASS at conviction 3, PASS: RUNES is 9% off its 24h peak and 1.10x to that peak, inside a 27-copy runes field. Chasing a run, no room (V1, V6, V13).  
  CA `Bc7KjEZYsECE3hRap6srVfdHEDneQtQn1bxQewEUETCH`
- 19:43Z π (FINAL_STRETCH, $17,674 mcap, $18,101 5m vol): PASS at conviction 2, PASS: chasing spike, 5m sells outnumber buys, and no story behind a single-coin π pump. Blocker "chasing spike" (V1, V6).  
  CA `3fYberGZwidR31PWiMFjaBC4JoppAzscv6ASxwwapump`
- 19:34Z FROGBOY (MIGRATED, $31,076 mcap, $5,948 5m vol): PASS at conviction 2, PASS — flow below pace and the theme is dead: 5m at 0.49x the hourly pace, and the frogboy theme runs at 0.07x across 21 coins. Blocker: "flow below pace" with "no catalyst" stacked on top. (V1, V6)  
  CA `6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump`
- 19:14Z AUTONOMOUS (no setup, $28,886 mcap, $46,401 5m vol): REJECT, No setup fits: not Final Stretch, not a migrated runner, not a healthy dip  
  CA `6WQwF9Yp1qHitTJf3q3qCiMhnEhd5fChyQCq7yftpump`
- 19:12Z CLARUS (MIGRATED, $45,022 mcap, $4,051 5m vol): REJECT, Top 10 hold 27.1% ex-pool (>25%) (V13)  
  CA `AJjZtSLsqVTPdVVBWnjLvEjiPxSYgNEUf3bxisWKtT5U`
- 19:06Z RUNES (MIGRATED, $132,243 mcap, $7,456 5m vol): PASS at conviction 3, PASS: RUNES is a 2x-in-an-hour pump at mid-range with no printed higher low under the entry, flow at 0.94x pace, a 26-copy ticker field, and no catalyst. Blocker: "mid-range" and "flow below pace" (V1, V6, V13).  
  CA `Bc7KjEZYsECE3hRap6srVfdHEDneQtQn1bxQewEUETCH`
- 18:51Z YESNO (FINAL_STRETCH, $16,178 mcap, $44,183 5m vol): PASS at conviction 3, PASS: chasing spike. YESNO is 4 minutes old, up 143% on the 5m at 12x hourly pace, with no story on the radar and no printed higher low. Revisit only after a retrace (V1, V6).  
  CA `3ccQ584ekGssfdDKocZoXCNXq3Wr48ysNH5N1Ctkpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 45, ran 3, dumped 38, flat 2, open 2 (saving losses: keep it)
  - ran: Stonkuals up to 1.53x  
    CA `31xDYosnrGU9dnXTiNVzo66EMvAobkeVhztXsFsoJGHM`
  - ran: Demy up to 1.69x  
    CA `2ypT9oPiBSYydfgXry1CjRYF2xy2ydQDCTTGYmwZpump`
  - ran: Flywheel up to 1.57x  
    CA `8QDZr3GrfCaw1QRdvpqRhYo8aM2B33TsvvF6Xjovpump`
- RugCheck danger: blocked 35, ran 6, dumped 27, flat 2, open 0 (saving losses: keep it)
  - ran: Holdmas up to 1.94x  
    CA `2RWBihWuRHwtDvxygDGkKwRc8n6CF2AeMK4kKBW8pump`
  - ran: RUCKUS up to 1.72x  
    CA `9uNx3spzxySEvdqaBcVjuB46weTAruskQUKVkxyXpump`
  - ran: 2he up to 1.59x  
    CA `HsQifVrJe9Ce67yPUGr7veBYLoi8mxRSt28LoveAnime`
- near the high / chasing: blocked 28, ran 4, dumped 23, flat 1, open 0 (saving losses: keep it)
  - ran: SHRINK up to 2.3x  
    CA `5ic6BDbu4eQXJ1UdkNbMbHqPTX1t2asa8QDkPX2Dpump`
  - ran: goldcoin up to 1.96x  
    CA `8MWLRQLobnBeY95fW6yaBsgoiAZad57aDWCcQUHTpump`
  - ran: ZENITH up to 1.56x  
    CA `EmDa8Z6BSGAQfBpJxcJ4EeMjioXsaTE6xm6KnQFCpump`
- too new / sniping: blocked 22, ran 4, dumped 18, flat 0, open 0 (saving losses: keep it)
  - ran: 1B up to 1.54x  
    CA `4cpRQyQ9fLPKMNdceSR4o8it8ixGpySuDZLd1LnHpump`
  - ran: MERSE up to 1.7x  
    CA `4cHgcC9GaPKP2Q7jDYizUXJngZxk9mmmKgy8zCbxpump`
  - ran: Q48 up to 1.73x  
    CA `3BsakLoKJq8sNyXL3rtETH38apYusuN3jG9pd9KTpump`
- flow below pace: blocked 18, ran 6, dumped 12, flat 0, open 0 (saving losses: keep it)
  - ran: ANGELS up to 1.65x  
    CA `DoxqufJmcBrdXMkNPKTjdAxtcnBaogJjm4qr6Ay7pump`
  - ran: INUTILITY up to 1.56x  
    CA `595qbnYgrnwHDSrCN9FbX2u8LQD8BKEaAgeEQfnTUUx8`
  - ran: INSTAR up to 1.55x  
    CA `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump`
- other: blocked 15, ran 4, dumped 11, flat 0, open 0 (saving losses: keep it)
  - ran: SILAS up to 2.3x  
    CA `8zCwscwWUcPCjFDFBEgbyeYRptuEsCf5HbWEpYkkpump`
  - ran: WEWO up to 1.76x  
    CA `2TFz3WsTiQaaHfh2Pnj2VVoBRid1tkRDVJCZfPdKpump`
  - ran: Ultimate up to 5.39x  
    CA `9x3Tp6iHm9R7qkcjqb6t1QcVfNJPM1KxYYVLaK3hpump`
- bundles over the line: blocked 11, ran 0, dumped 9, flat 1, open 1 (saving losses: keep it)
- thin 5m volume: blocked 9, ran 2, dumped 4, flat 2, open 1 (saving losses: keep it)
  - ran: RATTLE up to 1.62x  
    CA `AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump`
  - ran: SANTAMOUSE up to 1.56x  
    CA `F64mz8r4YeykNwdVzMU8uLQJkHrDPjLNJnxi13W9JQxr`
- dev share over 1%: blocked 7, ran 0, dumped 4, flat 3, open 0 (saving losses: keep it)
- falling knife / no higher low: blocked 6, ran 2, dumped 3, flat 1, open 0 (mixed)
  - ran: BAWK up to 1.51x  
    CA `8J1rJYZN5S3zhFqm19mMY3pB7gW3CjJ3CM6VxczGpump`
  - ran: ANGELS up to 1.65x  
    CA `DoxqufJmcBrdXMkNPKTjdAxtcnBaogJjm4qr6Ay7pump`

## Daily review (2026-12-20, claude-opus-5-5)
Nothing has a proven after-cost edge yet. Only FINAL_STRETCH came out positive (+0.9% net, n=28). With results that mostly land near +40% or -30%, the 95% band on that average is roughly ±13 points, so it could easily be zero or negative. Under the simple plan, round-trip costs average 9.5% on a $10 buy, which needs about a 42% hit rate at 1.5x just to break even. FINAL_STRETCH hit 42.9%, so it is sitting on break-even, not beating it. The routine model made zero would-buys in 24h, so its buy calls can't be judged. The 61 coins it looked at and passed on did better than the 108 that failed the checklist (37.7% vs 18.5% ran, -3.0% vs -12.2% net), but they still lost money. That gap is only about 1.6 standard errors, and it comes from one day of one market. Passing on everything was roughly right on average, though it also passed on INSTAR (16.6x).
- finding: All 169 settled coins: 25.4% ran, 62.1% dumped, median peak 1.26x, net -8.9% after an average 9.5% cost. Before costs the plan is about flat (+0.6%), so costs account for the whole loss. That matches the live record: $18.83 of the $25.79 loss was fees and slippage.
- finding: FINAL_STRETCH (n=28): 42.9% ran, 25.0% hit 2x, median peak 1.53x, net +0.9%. It's the only setup above zero, but it's within noise and right at the break-even hit rate for this exit (~42%).
- finding: MIGRATED (n=111): 25.2% ran, 14.4% hit 2x, net -8.4%. This is two-thirds of the sample and it looks just like the overall average: no edge as currently filtered.
- finding: DIP (n=30): only 10.0% ran, 73.3% dumped, net -19.6%. It's the worst setup by a wide margin, and the costs (9.4%) don't explain it: it loses about 10% even before costs.
- finding: Coins the brain saw and passed (n=61): 37.7% ran, net -3.0%. Checklist failures (n=108): 18.5% ran, net -12.2%. The checklist plus brain stage does sort coins, but not into profit. Would-buys: n=0.
- idea to test: R1 Final stretch, clean: setup==FINAL_STRETCH AND checklist passed AND brain stage reached. Report net % with a bootstrap 95% interval on the full week's data, deduplicated by contract address. Only treat it as real if the interval's lower bound is above 0 with n≥80.
- idea to test: R2 Retire DIP as built: setup==DIP. Test whether ANY subset (for example drawdown 40–55% AND 5m volume ≥ 1h pace/12 AND buy ratio >0.55) gets net above -5%. If nothing does, drop the setup for the week's replay.
- idea to test: R3 Exit variant on the same coins: sell 50% at 2.0x and trail the rest at -30% from peak, versus the current all-out at 1.5x. Compare net % per coin. FINAL_STRETCH hit 2x 25% of the time, and the current exit throws away the tail (INSTAR, HUG, fibonacci).
- idea to test: R4 Cost gate: est_round_trip_cost_pct ≤ 5% (or rerun the replay at $25 and $50 sizes). Check whether low-cost pools perform differently. At 9.5% cost no plausible win rate survives, so size and cost is the first thing to fix, not entry selection.
- idea to test: R5 Confirmation entry: enter only if price at log time + 5 min ≥ logged price AND 5m buy ratio >0.5. Otherwise skip. Measure net against immediate entry on the same coins. 62% of coins dump, so a cheap delay filter may cut losers.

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
Not quiet, but it's a fast-fade meta. The rising theme is fresh pump.fun animal and mascot launches: PENGUIN (0.1h old, $6.7k mcap, $16k 5m, 61% buys, +224% 1h), FROGBOY ($30k mcap, $5k 5m, 55% buys) and DOGEMAS. The same animal theme is fading once it's old: POPCAT (16h, $131 5m) and DOGEMAS ($245 5m) have dead 5m volume. Joke and gag names are bleeding, with 5m volume in the hundreds against 1h volume in the tens of thousands: FLATULENCE, SLOP, YESNO (31% buys, sellers in control) and simulations.run. Fresh 0.1-0.2h spikes (pi at +656%, SolOS at +401%, h0ld3r) sit on young pump.fun curves with 42% buys on pi and SolOS, which reads as pre-bond dump and bundle risk, not a trend to chase. Setups to research only, with bundle, holder and dev checks still to run: RUNES (pumpswap, $203k mcap, $10.1k 5m, 65% buys, 2.5h old) is the cleanest on volume, and PENGUIN is the freshest animal play. The crawler's KISS and SATOSHI figures don't match the scan (KISS is $11.8k mcap with $810 5m, and SATOSHI isn't in the movers), so I'm ignoring them, and its Trump headlines have no Trump coin behind them in the movers.

## Moving most in its scans, last 30 min (1h volume)
- FROGBOY: $302,542 1h vol, $156,002 mcap, +597% 1h  
  CA `6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump`
- RUNES: $116,308 1h vol, $223,806 mcap, +15% 1h  
  CA `Bc7KjEZYsECE3hRap6srVfdHEDneQtQn1bxQewEUETCH`
- AUTONOMOUS: $40,791 1h vol, $9,034 mcap, -60% 1h  
  CA `6WQwF9Yp1qHitTJf3q3qCiMhnEhd5fChyQCq7yftpump`
- MeiMei: $39,250 1h vol, $8,487 mcap, +374% 1h  
  CA `FKAeAPwyao6DquYz3QLNYkWEfPRac7b13CwPnjC8pump`
- π: $31,337 1h vol, $2,031 mcap, -90% 1h  
  CA `3fYberGZwidR31PWiMFjaBC4JoppAzscv6ASxwwapump`
