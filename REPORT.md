# Trencher live report

Updated 2026-12-15T19:20:35Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 234 routine calls and 0 plan-limit hits in 48h
- Watch log: 59 coins being followed, 3529 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 19:19Z: 3 coins, 3 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 19:17Z GRIPD (FINAL_STRETCH, $16,624 mcap, $32,537 5m vol): PASS at conviction 2, PASS: chasing spike. GRIPD is up 602% in 5 minutes at 12x its hourly pace, and it's a 5-minute-old launch with no catalyst. Blocker "chasing spike". (V1, V6)  
  CA `CRNpZsMKmf4YkgZKp2Q2XNKBt6ba6XukFRpeDKNpump`
- 19:05Z ZAZU (MIGRATED, $76,036 mcap, $65,969 5m vol): PASS at conviction 2, PASS — chasing spike: 5m up 27% on 5x hourly pace, nine minutes old, in a 24-copy zazu field with no printed higher low. Not a pullback (V1, V6).  
  CA `7M4JXANsFVBB7MwF3BGE13Fr86k1nTAb2oKZvTDBSXaC`
- 19:04Z LUCI (MIGRATED, $31,323 mcap, $2,972 5m vol): PASS at conviction 3, PASS: LUCI is a 22-copy vamp field with a $3k 5m flow that's under pace, no printed higher low, and an AI-artist LARP on a day-old domain. Blocker: flow below pace (V1, V6, V13).  
  CA `FkpP5ZotzSiL36F752hxMEjaxJWFrx9rmk23k7MNpump`
- 18:59Z FINU (MIGRATED, $333,684 mcap, $8,446 5m vol): PASS at conviction 3, PASS — Frog Inu is a 1.2x-from-peak copy in a 16-coin ticker field, 5m flow at 0.23x its hourly pace, and its site shows "CA TBA" on a day-old domain. Blockers: flow below pace, target too close, crowded meta, no CA on site (V1, V3, V13).  
  CA `AhkqDUmmfxzZnMbmVV54UsQPu6nvtJQMro3jmSQJpump`
- 18:52Z Squirrel (MIGRATED, $106,993 mcap, $8,160 5m vol): PASS at conviction 3, PASS: 5m flow at 0.21x hourly pace, down 43% in the last 5 minutes, and no printed higher low. Falling knife with no live flow. (V1, V6)  
  CA `3qzJwTTzDrHKxb4WNy9j7R24vhTqJL8CzK6PVz3Kpump`
- 18:43Z F2F (MIGRATED, $72,803 mcap, $6,231 5m vol): REJECT, Top 10 hold 26.5% ex-pool (>25%) (V13)  
  CA `9nnQQJ37VpHzbNpJCq2D37wF3sPkio2PkrS5fuxNpump`
- 18:33Z Looksmaxing (DIP, $171,079 mcap, $2,753 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.09x the hour's pace, under 0.6x)  
  CA `2d4fEzEMtyiTHvGt54aMEAgeUJ7pkt2Bq1wVtmm7pump`
- 18:27Z ISO (DIP, $91,359 mcap, $8,106 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.50x the hour's pace, under 0.6x)  
  CA `isouatHtvGjStvKwcXfDdveDsFvBD1JpYh3DzQGGnKc`
- 18:26Z HACK (MIGRATED, $184,391 mcap, $3,212 5m vol): REJECT, Hack story ("hack" in the name or ticker): these tend to go down, owner rule  
  CA `WCv2LGZ7ySWhsEUuVzRzDQrN5qB1WaPZg4KLXRhHACK`
- 18:23Z TWOX (MIGRATED, $41,119 mcap, $30,168 5m vol): REJECT, Top 10 hold 28.0% ex-pool (>25%) (V13)  
  CA `y85yLcKLJZZbCWbCmKTJh6AGzLkt9KNeP6xwEvQpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 56, ran 5, dumped 48, flat 2, open 1 (saving losses: keep it)
  - ran: RUNE up to 1.63x  
    CA `BviYtfn4ZEvqvuPf5DVsyzDuEU8mFNipLAfasFStpump`
  - ran: SMY up to 1.69x  
    CA `CRzK94rxyp56is5izhPBt8mxRRoAuVHL4SCaTWxezhSq`
  - ran: XDOGE up to 1.91x  
    CA `8FaDLCNcAhaXX56ExXn3FKvNavN9y8q3UDbMmFg2pump`
- too new / sniping: blocked 31, ran 4, dumped 27, flat 0, open 0 (saving losses: keep it)
  - ran: ELON up to 2.12x  
    CA `AeQofNN41VhTLzXg3akv6fYWiHPHfmoknwKwfEPjMqX7`
  - ran: HAMX up to 1.52x  
    CA `HWAZ8ny55YTUpwWCKWUZd4V8QbemXQPWS4vPFT3Upump`
  - ran: DYOR up to 1.55x  
    CA `AyeHrMgTup734ppVUgh4nDowLeMjkzCdK7X6auSMpump`
- near the high / chasing: blocked 28, ran 4, dumped 21, flat 2, open 1 (saving losses: keep it)
  - ran: Vibed up to 1.52x  
    CA `3maK8amcCxaCg21BBdMyJeBjcUcWcLDzMNmAG8nupump`
  - ran: GCAT up to 2x  
    CA `4F3GzggqKquHDUkVXCqv6L1Mp9RjpyrdK4tsmp9Ypump`
  - ran: CONDUIT up to 1.75x  
    CA `59NoRcEBYdDHiEADvQHwLd94R48KLwJPouCwjEDcpump`
- flow below pace: blocked 28, ran 5, dumped 17, flat 3, open 3 (saving losses: keep it)
  - ran: SI-01 up to 2.16x  
    CA `BgbZcbdbcdfigFtdqQjYzBSoJMUY8akNhdRMStzPpump`
  - ran: Snowloop up to 2.05x  
    CA `6exBe7DWtZrpJvwELS6tHFkp42LXY5qisxVeCZBipump`
  - ran: BDOG up to 1.72x  
    CA `Ft6GmRyPbmxEY5hmsGzXdrm4iB2AQXTmEMDoDD7QETCH`
- RugCheck danger: blocked 19, ran 4, dumped 13, flat 1, open 1 (saving losses: keep it)
  - ran: BCAT up to 1.54x  
    CA `8M8o86wSg5Gsx3VjhmMcBBeWF8cfTKj6b3gD2kDspump`
  - ran: SPCX6900 up to 1.6x  
    CA `4E3XK82sBVgxxPSSQuZh4MLEG9wVH9CJiQ7LDw8tpump`
  - ran: BI up to 1.67x  
    CA `DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump`
- falling knife (code): blocked 15, ran 2, dumped 12, flat 0, open 1 (saving losses: keep it)
  - ran: BROK up to 2.06x  
    CA `2eqFvLZTCUNxNPSKVdcpjFPuudvP44fHSQVJHyVgETCH`
  - ran: BERD up to 2.01x  
    CA `3NbKpTQhGQQfX4P3xXKxt4tkc55iBR8GKLimgvFnym2S`
- other: blocked 14, ran 3, dumped 11, flat 0, open 0 (saving losses: keep it)
  - ran: GIN up to 1.85x  
    CA `3GLVUd1bJk1LwmBkyuLmBQijpMZtPvNjNZF9qDVqpump`
  - ran: ASTRA up to 2.03x  
    CA `AgM8fMcxRcUoJ2qrRJrhfG7jzX841YbmnQmbjkx7pump`
  - ran: ORBIT up to 2.2x  
    CA `CeiRGoyAim3QTDctJyTEMxxXWQ6rE3JjQ9YwYVCTpump`
- falling knife / no higher low: blocked 13, ran 1, dumped 11, flat 1, open 0 (saving losses: keep it)
  - ran: SATOSHI up to 1.5x  
    CA `ByCrFtB4K6pcNgyAtuXkRiCSR9u8KPsb3WSWmLjtxRaH`
- bundles over the line: blocked 11, ran 1, dumped 8, flat 2, open 0 (saving losses: keep it)
  - ran: ZERGING up to 1.53x  
    CA `BQHRuZixm7GNyYrzVwf92tayDs1kC54dQB6LoryTpump`
- thin 5m volume: blocked 7, ran 1, dumped 5, flat 1, open 0 (saving losses: keep it)
  - ran: BOX up to 1.74x  
    CA `CggcHtuXYwMpHywaQLb5HMfedX3Ww7nEe5yntgBfU1Mc`

## Daily review (2026-12-15, claude-opus-5-5)
No bucket has a positive edge after costs. All 212 settled coins average -8.0% net on the simple plan, and the best bucket, MIGRATED (n=140), is still -6.7%. Before costs everything sits around zero: about +1.2% overall and +2.4% for MIGRATED. The estimated ~9.2% round trip on a $10 buy wipes that out. Per-coin outcomes swing about ±30%, so the standard error is roughly 2–2.5 points at n=140–212 and about 5 points at n=35. That makes "negative after costs" a fairly safe call for MIGRATED and for the sample overall. It doesn't prove that no edge exists anywhere, especially since duplicate coins shrink the real sample. The second question can't be answered: the routine model made zero would-buys, so there's nothing to compare against the coins it passed on. The coins it researched and passed on did no better on net than checklist failures (-7.2% vs -8.5%, which is noise). They did hit 2x far more often (23.3% vs 10.1%).
- finding: Costs decide the result. avg_cost_pct is 9.1–9.5% in every bucket, and gross before costs is between -2.4% and +2.4%. The simple plan risks about 20% to make 50%, with ~12% of coins flat. At that payoff, breaking even after a 9.2% round trip needs about 38% of coins to hit 1.5x first. All coins: 25.9%. MIGRATED: 28.6%. Even if costs were halved, you'd still need about 32%.
- finding: MIGRATED, n=140: 28.6% ran, 62.1% dumped, median peak 1.28x, 15.7% hit 2x, net -6.7%. It's the least bad setup. Gross is about +2.4%, inside one standard error of zero.
- finding: FINAL_STRETCH, n=37: 24.3% ran, 70.3% dumped (the highest), 16.2% hit 2x, net -11.9% (the worst). A -20% stop on bonding-curve coins runs straight into the pre-bond dump (V1). The setup produces tails, but the stop gets you out before them.
- finding: DIP, n=35: 17.1% ran, 54.3% dumped, only 8.6% hit 2x, net -9.4%. It dumps less but rarely runs. Most of these dips just drift.
- finding: Checklist versus brain: checklist_failed (n=139) 23.7% ran, 10.1% hit 2x, net -8.5%. brain_passed (n=73) 30.1% ran, 23.3% hit 2x, net -7.2%. The 2x gap is the one difference that looks real (z about 2.6). The checklist seems to pick coins with fatter upside, but the simple plan caps at 1.5x, so that upside never reaches net.
- idea to test: Cost filter first: setup=MIGRATED AND checklist passed AND est_round_trip_cost_pct ≤ 5 AND mcap between 70k and 11M AND 5m volume ≥ $10k (V6 range). Tests whether deeper pools turn the roughly +2.4% gross into a positive net. If net is still negative, MIGRATED has no edge at $10 size.
- idea to test: Exit variant on the same coins, to capture the fat tail: for checklist-passed coins (brain_passed plus any would-buys), sell 50% at 2x, trail the rest with a 35% drop from peak, hard stop -30%, time stop 6h. Compare with the simple plan coin by coin. Only adopt it if the gain survives costs on n ≥ 150 unique CAs.
- idea to test: FINAL_STRETCH stop test: setup=FINAL_STRETCH AND bond progress ≥ 60% AND 5m volume ≥ $10k AND buy ratio ≥ 0.55. Test stops of -20% vs -35%, plus a 45-minute stall exit. If no version is positive after costs, drop the setup.
- idea to test: Young migrated coins: setup=MIGRATED AND age_hours ≤ 1 AND checklist passed AND flow ratio (5m vs 1h pace) ≥ 1.5 AND buy ratio ≥ 0.6. Matches the age profile of the top runners. Check it against the 84% dump rate of the too-new skips before trusting it.
- idea to test: Tighter DIP: setup=DIP AND drawdown from high between 40% and 60% AND 5m volume ≥ its 1h pace AND buy ratio ≥ 0.55. Set no-drawdown-cap DIPs aside as a control. If net is still below -5% on the week's data, drop DIP.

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
The meta in the movers is young PumpSwap and pump.fun launches with animal-pun and twin/number names: Squirrel (SpaceX Squirrel, $82k cap, $10k 5m, 85% buys), Frog Inu (FINU, $332k cap, +1348% 1h) and Two Xs (TWOX, $16k cap, $9.2k 5m, 59% buys). ZAZU ($70k cap, $68k 5m, under 3h old) is a churn outlier that needs a farm check before anyone reads it as organic (V13). The lane is fading in places: TwoIdiots (TWO) is down 99% on the hour with zero 5m volume, and Translan, The Real Finding Nemo (SMALLFRY, an animal name, -69%) and LUCI are bleeding, so this is a hours-long rotation, not a multi-day trend (V1, V5). The Trump dinner and gala headlines are news, not what's trading; none of the Trump names appear in the movers, so I'm not anchoring on them. Setups to research, not chase: Squirrel and TWOX, and only on a pullback that holds 5m volume with buyers stepping back in (V1). Treat Squirrel's 85% one-sided buy ratio as a bundle warning until holder and bundle checks clear. Discrepancy: the crawler summary lists TWO at $118k cap and $48k 5m, plus Looksmaxing, Riley Walz and Solence, none of which are in scan_movers; the scan says TWO is a $1k cap with $0 5m, so I'm using the scan and treating the rest as unverified.

## Moving most in its scans, last 30 min (1h volume)
- Squirrel: $467,022 1h vol, $82,132 mcap, +49% 1h  
  CA `3qzJwTTzDrHKxb4WNy9j7R24vhTqJL8CzK6PVz3Kpump`
- FINU: $443,198 1h vol, $331,866 mcap, +1348% 1h  
  CA `AhkqDUmmfxzZnMbmVV54UsQPu6nvtJQMro3jmSQJpump`
- TWOX: $284,591 1h vol, $27,542 mcap, -44% 1h  
  CA `y85yLcKLJZZbCWbCmKTJh6AGzLkt9KNeP6xwEvQpump`
- ZAZU: $161,560 1h vol, $69,770 mcap, +207% 1h  
  CA `7M4JXANsFVBB7MwF3BGE13Fr86k1nTAb2oKZvTDBSXaC`
- Jimmy: $75,308 1h vol, $11,521 mcap, +188% 1h  
  CA `G79juUbtBn5RtKEMczWrZ3V6s5dPLHaZ61hvv3zp4HN5`
