# Trencher live report

Updated 2026-12-02T04:18:22Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 361 routine calls and 20 plan-limit hits in 48h
- Watch log: 99 coins being followed, 4247 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 04:17Z: 4 coins, 3 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 04:13Z POINTLESS (MIGRATED, $242,121 mcap, $51,517 5m vol): REJECT, Dev holds 38.4% (>1%) (V13, V17)  
  CA `BZ3tMRgBkNaTCD52qLLAd8WFtMUnm7eR3vn5PXJWpump`
- 04:10Z APPLE (FINAL_STRETCH, $18,084 mcap, $27,133 5m vol): PASS at conviction 3, PASS — 22-copy APPLE vamp field, a 9.8% bundle cluster sits inside it, and the coin is 9 minutes old with no socials. Split crowd. Blocker: "split crowd" (V1, V3, V13).  
  CA `3gFVLUysp8cujGsa9FW6iympwiVmLs41uNEDaKt5pump`
- 03:57Z jdvanish (FINAL_STRETCH, $16,028 mcap, $3,643 5m vol): REJECT, Top 10 hold 28.2% ex-pool (>25%) (V13)  
  CA `2NUD1H529kqQZ7iBbYWiZ9s7PX2MGwJ4S5Ds7qQMpump`
- 03:57Z R.I.P-Buffett (MIGRATED, $192,220 mcap, $4,046 5m vol): PASS at conviction 2, PASS: chasing, flow below pace, no higher low, and a copy in a 17-coin Buffett field whose leader is BUFFET. This is a spike, not a setup (V1, V6, V13).  
  CA `9dAgTkaZueD6FvNebDPSJEzG3dUSLcYLoKUgPKJVpump`
- 03:50Z BUFFET (MIGRATED, $393,416 mcap, $18,679 5m vol): PASS at conviction 2, PASS: flow below pace. BUFFET's 5m volume is 0.22x its hourly pace and its theme is at 0.21x across 21 copies. It's under an hour old and still bleeding off a $1.33M spike with no printed higher low. (V1, V6)  
  CA `8Gk4uEN4gNWmfvgRXaryy2irZ8cRG6ainR7MHd26pump`
- 03:46Z CatBoy (MIGRATED, $1,752,598 mcap, $3,773 5m vol): PASS at conviction 3, PASS. CatBoy is a $1.75M coin with 5m flow at 0.27x its hourly pace, sellers ahead of buyers, and no printed higher low. Blocker: flow below pace. Nothing here to chase. (V1, V6)  
  CA `7u5N2a6aRjL3EpmvFp5LL7dNBHqeC6EAhZ6MMsUspump`
- 03:44Z Inu (DIP, $49,991 mcap, $4,116 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.21x the hour's pace, under 0.6x)  
  CA `CDJjWMg3kLBimVRZZWswDb4WPTs4k1f1DyFMkaNqbonk`
- 03:11Z R.I.P-Buffett (MIGRATED, $59,490 mcap, $14,514 5m vol): PASS at conviction 2, PASS: chasing, vamp field, too new. Buffett clone 3.7% off a 0.3h-old peak, not the field leader. (V1, V13)  
  CA `9dAgTkaZueD6FvNebDPSJEzG3dUSLcYLoKUgPKJVpump`
- 03:06Z OFFCUT (DIP, $66,714 mcap, $2,393 5m vol): PASS at conviction 3, PASS: no catalyst, no printed higher low, 5m flow under $10k with sellers ahead. Blocker: "no catalyst" and "no higher low". A 1.3-day-old domain with no CA is a farm sign (V3, V13).  
  CA `Debu7uyAvPXCugLVR9p8UPfhnP3iMiEw63dJJfBNpump`
- 03:06Z SICLA (DIP, $767,572 mcap, $6,178 5m vol): PASS at conviction 3, PASS: SICLA is a 67%-off DIP with no printed higher low, no catalyst, and a theme at 0.99x pace on a dead SI story. Blockers: "no higher low", "no catalyst", "theme under 1x". (DIP rules, V1, V13)  
  CA `9FCtZNTw99wDGQ7yMqyL3nMW53c15c8xAxfphnAEpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- too new / sniping: blocked 38, ran 7, dumped 30, flat 0, open 1 (saving losses: keep it)
  - ran: Retard up to 1.73x  
    CA `4CwyVzRtVc1oVJvADFhDkgr947MPH4USrEeUT3UZpump`
  - ran: CHRISTMAS up to 1.87x  
    CA `AvvmGvMrjKxNfoYoRW6Fk1XkFisEMkrZvujgdvfhpump`
  - ran: Decembear up to 1.59x  
    CA `6FigcSZhV5S5i75V51d13DPnZsmzmLmDVHgzYu1Jpump`
- top 10 over 25%: blocked 31, ran 6, dumped 22, flat 1, open 2 (saving losses: keep it)
  - ran: PUMPLIFE up to 1.55x  
    CA `VA7CMNchpvwUbbixKWUWUBnPMLLhVa2yCeYokcqpump`
  - ran: ILLAMA up to 1.96x  
    CA `DLeZWYiNT27fkdb9EiccG1zVeiiL7JwZtmXKXmyLpump`
  - ran: EMMA up to 1.51x  
    CA `5uuSiadvZCPZtCzy78ufJD8yw1hxH2JEDp1ychUHpump`
- flow below pace: blocked 27, ran 7, dumped 19, flat 0, open 1 (saving losses: keep it)
  - ran: INFINITE up to 1.53x  
    CA `daKZvBEvEvtnX5nhHjoNiuSTWQu5EFWBEJDPkZnm7or`
  - ran: ILLAMA up to 1.96x  
    CA `DLeZWYiNT27fkdb9EiccG1zVeiiL7JwZtmXKXmyLpump`
  - ran: FI up to 1.54x  
    CA `MASNGHCenfnpkNqeZjDLFVUeHAwvLW2EYxcbppppump`
- near the high / chasing: blocked 25, ran 3, dumped 19, flat 2, open 1 (saving losses: keep it)
  - ran: CASHBULL up to 1.56x  
    CA `DpbR6Z5anp3rTGsjYBkUCbZjHb1T3W2SMjrsZrKppump`
  - ran: Nailong up to 1.59x  
    CA `7B7QjGuTRFQmYanVUo4pPgk5RViZ9WyCgo2QjsGxpump`
  - ran: RIPBUFFETT up to 1.86x  
    CA `DS9sHSUWFmmgA7kGCAcx4dGebiejMJezttowTxykpump`
- falling knife (code): blocked 24, ran 4, dumped 20, flat 0, open 0 (saving losses: keep it)
  - ran: DUCK up to 1.69x  
    CA `7jx6yAoM1EpShvFTeS6YsVAq9Myr3LWGapQERQgHpump`
  - ran: PURRPS up to 1.8x  
    CA `GbuhekGvycxR6e5wCwMx9s8VwrZJt67UXDcT1M5Epump`
  - ran: SI up to 2.8x  
    CA `1CzTFc8HJrp3nsxwFySjiycHATyZAsJVkJnsALkpump`
- other: blocked 21, ran 6, dumped 13, flat 1, open 1 (saving losses: keep it)
  - ran: OHSHIT up to 2.04x  
    CA `Gxnwtfd6txHR5bVmCKcuLGUeFf8iaWu7fCuWU8cxpump`
  - ran: Haruka  up to 3.35x  
    CA `DLesGgM3CobABAg8PfVYu94ZPQo16Sq5pKhe4SkGpump`
  - ran: snowfall up to 2.16x  
    CA `CNKLwx7pgAvigMfFrpFySHqrERnTLwxtejCuZDoXpump`
- bundles over the line: blocked 16, ran 2, dumped 11, flat 2, open 1 (saving losses: keep it)
  - ran: XSTR up to 2.39x  
    CA `AYjZuRK1sdEBE4NhvsD9vrh4FCJVyTWnjvBJGLUtpump`
  - ran: PEELY up to 1.61x  
    CA `83SMZA7f53mqsrM11NMpSeshSj6dtczdrdCk6Whapump`
- RugCheck danger: blocked 15, ran 5, dumped 10, flat 0, open 0 (saving losses: keep it)
  - ran: SUMI up to 2.46x  
    CA `A8S9fxEkm1Fy17HUT13xNnKvUuSDk5JMn4XkNgfgpump`
  - ran: Winston up to 2.35x  
    CA `7SmWoBpeb1TmAqDsFy5zQkU1nvEJsGu16S3cbDFUpump`
  - ran: DI up to 1.6x  
    CA `FA2cSNtL4W3dgbWK6NXuVzwJAtfNdRJnPEX5BFznpump`
- falling knife / no higher low: blocked 11, ran 2, dumped 5, flat 4, open 0 (saving losses: keep it)
  - ran: Neil up to 2.03x  
    CA `J3RDKatNJZ8EB53TCW9x8QnedH92NE5zhm1um3Kgpump`
  - ran: XmAss up to 2.07x  
    CA `C3JAbNhxgfW2fvLmTubdGTYMHmUmzdQSYW2CFYfUpump`
- thin 5m volume: blocked 8, ran 2, dumped 4, flat 2, open 0 (saving losses: keep it)
  - ran: NPC up to 1.62x  
    CA `F1oKTHQRzRmJY9RwbQysxYZTYteRc4mW8iAix43tpump`
  - ran: boofet up to 1.58x  
    CA `72kEGEqtb7qib2j1YmQGLDkmYtroXL6fGTXNJDnXpump`

## Daily review (2026-12-01, claude-opus-5-5)
Nothing has a positive after-cost edge. All 193 settled coins average -11.0% net on the simple plan, and every setup and every stage is negative. Before costs the price result is about -1.1% (−11.0 net plus 9.9 cost), so it is basically zero. The roughly 10% round-trip cost on a $10 buy is what loses the money, and it fits the $18.83 fees vs $6.96 price split from the 22 real trades. With 193 samples the overall loss is solid (about −11 ± 4 at 95%), but splits under n=40 (DIP 23, FINAL_STRETCH 34) are noise. The routine model made zero would-buys in 24h, so its buys can't be compared with its passes. The coins it passed on ran a bit more often than the ones the checklist failed (23.5% vs 18.3%), but net was the same (−10.8 vs −10.4), and that 5-point gap is within noise.
- finding: Break-even math: with 1.5x take-profit, −20% stop and 9.9% cost, a winner nets about +40 and a loser about −30, so you need about 43% winners. Observed: 20.2% ran and 61.7% dumped (n=193). No setup gets within 20 points of that.
- finding: MIGRATED (n=136): 21.3% ran, 59.6% dumped, median peak 1.2x, net −10.0%. It's the biggest bucket and is costs-bound like everything else.
- finding: FINAL_STRETCH (n=34) is the worst: 79.4% dumped, net −16.6%, hit 2x 11.8%. Consistent with V1's warning that most never bond.
- finding: DIP (n=23) has the best net, −8.8%, and the highest median peak at 1.31x, but only 4.3% hit 2x (1 coin). Small dips, rarely runners. n is too small to rank it above MIGRATED.
- finding: All 5 top runners are MIGRATED coins aged under 15 minutes at log time (1 to 15 min), mcap $32k–$403k: INFINITE 12.96x, LMSM 6.66x, geeg 5.40x, PEGE 4.43x, INFINITE (second CA) 3.79x. The model passed on 4 of them and the checklist blocked the fifth. This is the right tail picked after the fact. The 'too new / sniping' block (33 coins, 7 ran, 25 dumped) shows young coins mostly die too.
- idea to test: Fresh migration: setup=MIGRATED AND age_hours ≤ 0.25 AND 30k ≤ mcap ≤ 250k AND checklist passed. Compare net against all MIGRATED under both exit plans. This idea comes from the survivor list, so it has to stand up on the full week, not just the top 5.
- idea to test: Exit plan variant: on MIGRATED, sell at 2x (or sell half at 2x and trail the rest) with a −20% stop, versus the 1.5x/−20% plan. Use the order of high and low in the samples, not just max_x. Break-even needs about 25% of coins hitting 2x before the stop.
- idea to test: Cost gate: only count coins whose estimated round-trip cost is ≤ 5–6% (liquidity or pool depth as the proxy). Check whether the cheap-to-trade part of the pool has a positive net. If even that part is negative, the problem is the $10 size, not coin selection.
- idea to test: Drop FINAL_STRETCH entirely (setup != FINAL_STRETCH). Check whether the remaining pool's net improves on the week's data (24h result: −16.6% vs −10.0%).
- idea to test: V6 recon floor: setup=MIGRATED AND mcap ≥ 70k AND 5m volume ≥ 10k versus mcap 30–70k. Tests whether the guide's $70k floor separates outcomes.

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
Not quiet. The scan has real money in a Warren Buffett cluster: BUFFET ($435k cap, $256k 5m, 72% buys, +294% in 1h) and R.I.P-Buffett ($59k cap, $14.5k 5m, +96%) are pulling volume, while the copies are dying: BUFFETT is -99.7% at a $2k cap with $7 of 5m volume, Buffettpad has 0% buys, and Post Quantum Bitcoin is -81%. The second live theme is dog and animal names: CatBoy ($2.0M cap, $50k 5m, +83% in 1h, but 50/50 buys) and Inu ($30k cap, $48k 5m, 65% buys, only minutes old), while Amazon Inu and Useful Coin are dead. Setups to research: BUFFET only as a pullback candidate, and only if it holds 5m volume after the spike. Confirm it is the original against the other Buffett CAs, set the stop under the pre-pump base, and cap conviction until holder and bundle checks clear. CatBoy is probe-size at most, since 50% buys means no buying pressure yet. The Trump dinner and record-low headlines are not showing up in the trenches (no $TRUMP-named mover). The crawler's ChristmAss, Forever, MUNGER, OKCAT and Fortnite Inu claims do not appear in this scan, so they are unverified and not setups.

## Moving most in its scans, last 30 min (1h volume)
- BUFFET: $1,039,726 1h vol, $393,416 mcap, +256% 1h  
  CA `8Gk4uEN4gNWmfvgRXaryy2irZ8cRG6ainR7MHd26pump`
- POINTLESS: $611,668 1h vol, $253,206 mcap, +161% 1h  
  CA `BZ3tMRgBkNaTCD52qLLAd8WFtMUnm7eR3vn5PXJWpump`
- R.I.P-Buffett: $84,399 1h vol, $192,220 mcap, +459% 1h  
  CA `9dAgTkaZueD6FvNebDPSJEzG3dUSLcYLoKUgPKJVpump`
- APPLE: $64,668 1h vol, $16,752 mcap, +234% 1h  
  CA `3gFVLUysp8cujGsa9FW6iympwiVmLs41uNEDaKt5pump`
- PWC42: $40,720 1h vol, $15,722 mcap, -56% 1h  
  CA `FWbLDtgFR2cQr6JnZLwnLs3PZfGZKVe6sXPdPPxCBuqQ`
