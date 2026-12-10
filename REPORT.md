# Trencher live report

Updated 2026-12-10T22:26:48Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 274 routine calls and 0 plan-limit hits in 48h
- Watch log: 76 coins being followed, 3813 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 22:26Z: 4 coins, 4 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 22:26Z billy (MIGRATED, $30,870 mcap, $14,248 5m vol): REJECT, Top 10 hold 27.5% ex-pool (>25%) (V13)  
  CA `GFpXf5zsmttPZMZV7rAwdGSFZy8RaJ8C5qSaVcipump`
- 22:15Z RI (FINAL_STRETCH, $14,490 mcap, $11,766 5m vol): PASS at conviction 3, PASS — chasing spike on a 16-minute-old copy in a 17-coin field with no story behind it. Blocker: "chasing spike." (V1, V6, V13)  
  CA `BMDLWFshKuNVvb4wXehg8fmtZfJNxQt7ERQerMCKP2i3`
- 22:13Z RTM (MIGRATED, $32,479 mcap, $11,459 5m vol): PASS at conviction 2, PASS: chasing, too new, split crowd. A 1.5-minute-old copy of a 4-way same-ticker field, 8% off a peak it just printed. Wait. (V1, V3, V6)  
  CA `2bXX7QQeKv4SeRF21MMvoD7AvJW2yjtTcRxjcSrvpump`
- 22:09Z ABTC (MIGRATED, $136,364 mcap, $2,577 5m vol): PASS at conviction 3, PASS: flow below pace (0.76x hourly), the site doesn't show this CA, and ABTC is not the leader of a 15-copy vamp field. Farm-shaped. (V1, V3, V13)  
  CA `4KGCCawpRfFJVPDZMw2EDFL1dHxAvsqysPeTXiVxpump`
- 22:01Z QLAUDIA (MIGRATED, $569,292 mcap, $2,929 5m vol): PASS at conviction 2, PASS: split crowd. QWOJAK leads the quantum field with $32.7k 5m against QLAUDIA's $2.9k, and 14 to 18 copies share the theme. Fallen 35% from a pump spike with no printed higher low, sellers at 36% on 5m, and the narrative is fading, not rising (V1, V6, V13).  
  CA `5EvEufqrXMHktjVvsZEG1RJPq13tTJvrxvCqRATgpump`
- 22:01Z NOVA (MIGRATED, $34,421 mcap, $5,520 5m vol): PASS at conviction 3, PASS — vamp field, not the leader. CDkC carries $51k on the 5m and this one has $5.5k. Flow is 0.86x pace and the last 5m is down 30% with no confirmed higher low. Blockers: "not leader", "flow below pace", "no catalyst". (V1, V3)  
  CA `AnAL9QQBFE3QiAnVDUXFUSutaNXei4msP6sV1npQpump`
- 21:52Z QWOJAK (MIGRATED, $183,451 mcap, $32,739 5m vol): REJECT, RugCheck danger: Creator history of rugged tokens  
  CA `yQu9tKYHQqeKAXiyvJARzvpbmcZdUHq9KPB3mHGpump`
- 21:51Z NYX (FINAL_STRETCH, $12,631 mcap, $4,028 5m vol): PASS at conviction 2, PASS. Blocker: chasing spike. NYX is up 105% in 5m and 482% in 1h, 25 minutes old, with a website 2 hours old and no GitHub. That's a launch bleeding off its spike, not a Final Stretch setup (V1, V6).  
  CA `B6GkH2zLDyFiJRDkQZaYoaR6ZKzYbxrVa9CMKmHrpump`
- 21:46Z . (FINAL_STRETCH, $13,114 mcap, $41,253 5m vol): PASS at conviction 2, PASS: a coin named "." with no story, about 9 minutes old, that spiked +485% in an hour and dropped 32% in the last 5 minutes. No printed higher low, and nothing on the radar explains it (V1, V6, V13).  
  CA `AyZdsP5cb5NvJm6pAJw5Ca3ZUSiEDC1tmNf6pVzYpump`
- 21:39Z NOVA (DIP, $138,531 mcap, $55,854 5m vol): PASS at conviction 2, PASS. Falling knife in a 12-copy "nova popstar" vamp field, no printed higher low, no catalyst, and the project's own site doesn't show this CA. Blocker: "no catalyst / dead story" (owner bottom-buy rule, V1, V3, V13).  
  CA `CDkCZXKBotDXhUPZT6U9q47m25rzTEkbAESpyZxipump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 60, ran 10, dumped 44, flat 2, open 4 (saving losses: keep it)
  - ran: TITCOIN up to 1.6x  
    CA `DrwU1kpogCaEXETzfJUSuqCdBYNqCaJPnUyD6DoCRvZG`
  - ran: REVBTC up to 1.68x  
    CA `F46b9KbV7XJLYgcPkxXbcrYVVqgm8J9cgUqF9Mbppump`
  - ran: SPATE up to 1.61x  
    CA `MoHJTmimimWxwHWiPBK7NP4KZ9iqJS3kQMUaWbapump`
- flow below pace: blocked 35, ran 7, dumped 25, flat 1, open 2 (saving losses: keep it)
  - ran: AMEP up to 1.55x  
    CA `GEYjEhRHQcvxU1qPoa4TvpE1NACGhQ5oBK4TfMUcpump`
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: TYRION up to 1.51x  
    CA `3spcDfg8zPgWVaZRMdqdzkkvgUsMgpVktFA1vz6Xpump`
- too new / sniping: blocked 30, ran 12, dumped 17, flat 0, open 1 (mixed)
  - ran: Tailed up to 2.82x  
    CA `EqYLjp6VnVh1iMe6kiauLtQxRK112irzeuJdfMTApump`
  - ran: Cloudfart up to 1.81x  
    CA `FcE74BhsrixNsSBszAbsDJoogSgmBxf3zYR8ctSJpump`
  - ran: Engrave up to 1.81x  
    CA `5Xj6mbahDa2cBVs37GZ1EchDfSqALBwcTdXDW8vSpump`
- near the high / chasing: blocked 25, ran 4, dumped 18, flat 1, open 2 (saving losses: keep it)
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: QC up to 1.98x  
    CA `9bjzgPbgjgmKV7XAf3vaYwwvGDPFPbbR48avTi8Z2bTh`
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
- RugCheck danger: blocked 22, ran 3, dumped 16, flat 2, open 1 (saving losses: keep it)
  - ran: AMERICA up to 1.51x  
    CA `7EK4WVCMmr5pRhfCSnDb7uXzseFKL8Yf48grRvCupump`
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: QNTS up to 1.73x  
    CA `BBMpZ9mse6hiG2SyWVBSgZFwNqRQSoZ8PaarMzvZpump`
- bundles over the line: blocked 14, ran 2, dumped 11, flat 1, open 0 (saving losses: keep it)
  - ran: TOEVID19 up to 1.7x  
    CA `DJV8XfdDBUBtJbLL4ihkEg3aWgzFqB9ienufYbYpqmSC`
  - ran: Netunyehu up to 1.65x  
    CA `6nrFaPDmeEaBkckP7kN1eERvJJJJM6cFnaUHgsrZpump`
- falling knife (code): blocked 14, ran 3, dumped 11, flat 0, open 0 (saving losses: keep it)
  - ran: SHRINCS up to 2.31x  
    CA `4r4ohWwRwi4hnb69BbKuE3yH7P63RtVCywA6CrARpump`
  - ran: bob up to 1.59x  
    CA `A3H3i6NApqJhuW17dXV6jdfKcJPmrRdz9dyAufWBXqnD`
  - ran: BITPE up to 1.72x  
    CA `4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump`
- other: blocked 13, ran 3, dumped 9, flat 1, open 0 (saving losses: keep it)
  - ran: FomoPay up to 2.02x  
    CA `Agp5NRZeR3HVKq2zTfd2HWwMR7H8tJRwk4zet2Jmpump`
  - ran: 401P up to 1.55x  
    CA `4qVQGS7ebgknk1KuJi7RW9Fdtm1UKVUv54a63Uyvpump`
  - ran: Soul up to 1.57x  
    CA `ADEapem5SXduKzGhzYYfh89fXwGFC8Tk27tUTihLpump`
- falling knife / no higher low: blocked 10, ran 1, dumped 5, flat 3, open 1 (saving losses: keep it)
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
- thin 5m volume: blocked 7, ran 1, dumped 5, flat 1, open 0 (saving losses: keep it)
  - ran: smol up to 1.59x  
    CA `DjX2YyVube5P5mRWj6pn22AHMxV3KExyJGGA9fgWpump`

## Daily review (2026-12-10, claude-opus-5-5)
No edge after costs yet. All 172 settled coins average -5.8% net on the simple plan (1.5x take-profit / -20% stop) against a 9.5% average round-trip cost. No setup or stage comes out positive. Before costs, the coins that passed the checklist (+6.3%), FINAL_STRETCH (+6.3%) and MIGRATED (+4.9%) are slightly positive, so cost is what's killing these trades, not entries. That is the same story as the 22 real trades, where $18.83 of the $25.79 loss was fees and slippage. The routine model made zero would-buys out of 86 reviews, so there is nothing to compare against the coins it passed on. The real comparison is checklist-pass (-3.2%) vs checklist-fail (-8.5%). With n=86 per arm and outcomes spread across roughly -30% to +40%, that 5pp gap is about one standard error, which is noise. DIP is the only result that looks real, and it says don't trade DIP.
- finding: Costs are bigger than any signal. Average round-trip cost is about 9.5% on every setup (9.5-9.7%). Before costs: all +3.7%, MIGRATED +4.9%, FINAL_STRETCH +6.3%, checklist-pass +6.3%, checklist-fail +1.0%, DIP -10.7%. After costs, every bucket is negative.
- finding: DIP is bad: n=17, 5.9% ran (1 coin), 70.6% dumped, 0% hit 2x, median peak 1.21x, net -20.2%. It is the worst bucket by far, and 0/17 hitting 2x is hard to blame on noise. It matches the earlier note that dips with fading volume are falling knives.
- finding: MIGRATED: n=107, 31.8% ran, 57.0% dumped, 24.3% hit 2x, median peak 1.36x, net -4.6%. It's the biggest bucket and closest to break-even after FINAL_STRETCH.
- finding: FINAL_STRETCH: n=48, 37.5% ran, 62.5% dumped, 27.1% hit 2x, median peak 1.30x, net -3.4%. Highest run rate and highest dump rate together, so the outcomes are all-or-nothing.
- finding: The checklist helps a little and the sample can't confirm it. Pass: n=86, 34.9% ran, net -3.2%. Fail: n=86, 26.7% ran, net -8.5%. The 5.3pp gap is within about 1 standard error at this n.
- idea to test: Drop DIP: setup == DIP -> skip. Check it holds on the full week (need n >= 50 DIP to call it closed). If it gets kept in any form, test only drawdown 40-55% with 5m volume >= 1h pace and buy ratio >= 0.55, and expect it to fail.
- idea to test: Cost gate: skip when estimated round-trip cost for the planned size > 5%. Equivalently, require liquidity above whatever level gives <= 5% cost. Break even before costs is about +5-6%, so this decides whether anything can work. Report net by cost bucket (<5%, 5-10%, >10%).
- idea to test: Size test: recompute net_pct at $25 and $50 buy sizes. If cost is mostly a fixed per-trade fee, larger size lowers cost %. If it is pool slippage, it won't. Every "is there an edge" answer depends on which one it is.
- idea to test: Two exit plans side by side on the same price paths: (a) current 1.5x / -20%; (b) sell half at 2x, stop -30%, rest on a trailing 35% from peak, with time stop at 6h. 22.7% hit 2x and the tail reaches 10-24x, so a 1.5x cap may be giving away the only edge. Count the loss when both levels are crossed between samples, as now.
- idea to test: MIGRATED by mcap band: setup == MIGRATED AND checklist == pass. Compare mcap 30-70k vs 70k-11M (V6 floor). Also compare age_hours <= 2 vs 2-12. Require 5m volume >= $10k in both.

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
Trencher on the scan_movers read (paper only, not financial advice). The meta is sub-2-hour pump.fun and Meteora launches with caps of $7k to $145k that spiked 200 to 950% in the last hour (NACRE, THOU, NYX, Owed, Hashd). Two smaller clusters ride the dog/fart jokes (Caesar, fartball) and one Bitcoin riff (ABTC), and both are fading or thin on 5m volume. Quantum OS (-77% 1h, $147 5m), Caesar (-63%), SHT and TAILWATCH are dead or fading. Trump, quantum and fed names from the web do not appear in the movers, so I am not treating them as confirmed. The web summary disagrees with the scan on ABTC (5m $52.8k vs $2.9k in the scan) and fartball (cap $13k vs $19k, 1h +599% vs +3%), so I trust the scan numbers. Setups to research, not buy: NOVA "nova popstar" CDkC (about $140k cap, $51k 5m, 55% buys) has the cleanest 5m flow, but a second NOVA at $25k means vamp check first. Hashd (7.4k cap, $33.6k 5m, 53% buys) is only worth a look if its bundle and holder checks come back clean given the extreme turnover. ABTC 4KGC only on a pullback that gets 5m back above $10k with buyers above 50%. Owed's 38% buy ratio says sellers are in control, so it is a pass for now.

## Moving most in its scans, last 30 min (1h volume)
- GIVE: $98,248 1h vol, $21,775 mcap, -26% 1h  
  CA `EK5V53zfai2FY6Y9n2hUQzEFKHHBPzUnxTCgHoovBAGS`
- NOVA: $77,159 1h vol, $34,121 mcap, +77% 1h  
  CA `AnAL9QQBFE3QiAnVDUXFUSutaNXei4msP6sV1npQpump`
- RI: $63,749 1h vol, $13,906 mcap, +491% 1h  
  CA `BMDLWFshKuNVvb4wXehg8fmtZfJNxQt7ERQerMCKP2i3`
- HASHD: $58,852 1h vol, $1,748 mcap, -21% 1h  
  CA `7wm1QLeBW9x3KLDneCMuSc8fQMhXoQ9cPZ6eVTiepump`
- ABTC: $39,975 1h vol, $130,535 mcap, -11% 1h  
  CA `4KGCCawpRfFJVPDZMw2EDFL1dHxAvsqysPeTXiVxpump`
